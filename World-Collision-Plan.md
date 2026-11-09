# World collision plan: 3D ground, character movement, interaction and occlusion

Planned October 27, 2026. Status (Oct 29, 2026): **WC0–WC3 built and merged** (PR #139: Jolt in `PhysicsWorld3D`, the 3D collider components, `CharacterBodyComponent` on `CharacterVirtual`, `_COL` / `_WALK` model proxies, `Physics3D::Raycast` / `OverlapSphere`, character triggers; both field scenes walk on it). Open: WC4 `SphereCast`, WC5 occlusion fade, WC6 layer matrix settings and `Water` / `Occluder` layers, WC7 NPCs and character-vs-character, leftover 2D footprints ([#154](https://github.com/joelnl74/Hydro/issues/154)); 3D collision events ([#152](https://github.com/joelnl74/Hydro/issues/152)); moving platforms ([#153](https://github.com/joelnl74/Hydro/issues/153)); bug [#151](https://github.com/joelnl74/Hydro/issues/151) (#148–#150 fixed Oct 29). The component is called `CharacterBodyComponent` in code (this page says `CharacterControllerComponent`). Originally: It rewrites an outside review of the Diorama RPG's walking and collision (written as if for Unity) for how Hydro is actually built, checked against `dev/hdr` on October 27, 2026. It continues the [Physics plan](Physics-Plan) (Box2D, done) with the 3D half that the Roadmap already had as [Physics 3D (Jolt)](Roadmap#physics-3d-jolt) (P9–P14), and promotes that work from "Later" to "Next".

Where the plan names API from a library (Jolt), the names are from memory: pin a release tag in WC0 and check every call against that tag's headers before coding, as the Physics plan did for Box2D.

## Decision

The overworld is a **3D gameplay world with 2D character visuals**. Ground, walls, stairs, bridges and slopes are real 3D collision; the player and NPCs are capsules moved by a character controller; sprites are only what you see.

| Part | Decision |
| --- | --- |
| Library | **Jolt Physics** (MIT, C++17), behind the existing `PhysicsEngine` subsystem. Box2D stays for 2D games. A hand-written capsule controller is the fallback if the WC0 spike fails |
| World | Ground on XY, **Z up**, metres (as everywhere in Hydro). Gravity is -Z |
| Characters | `CharacterVirtual` (Jolt's kinematic character): move and slide, slopes, steps, ground sticking. A capsule that never depends on the animation frame |
| Ground height | From the collision world, not from bounding boxes. `DioramaGround` goes away |
| Stairs | Visible steps, **ramp collision** underneath |
| Bridges, slopes, terrain | Authored in Blender with a separate simple collision mesh |
| Scenery | Simple shapes (box, sphere, capsule, cylinder) or `_COL` / `_WALK` proxy nodes in the model; never the render mesh by default |
| Collision is opt-in | An entity collides only if it has a collider component. Tree crowns, banners and foliage never block by accident |
| Interaction | Queries (overlap, facing, line of sight), not collision callbacks |
| Occlusion | A **render feature**, separate from collision: `OccluderComponent`, no physics bodies needed |

## Where Hydro is today

| Fact (verified in source) | What it means |
| --- | --- |
| `DioramaGround` (in `ShrineScripts.h`) reads every `MeshComponent` each time it is asked and returns the top of the highest built-in shape, or a model's **bounding box**. Shapes may turn about Z only. Its own comment says "a collision system replaces it" | Right for terraces, boxes and stairs. It cannot follow a curved bridge, a slope or a cave floor: the ground would be flat at the model's highest point |
| `DioramaWalkScript` moves the player over that ground: one step at a time, sliding along walls, at most 0.35 m up or down, easing the height. It is blocked by other entities' `BoxCollider2D` **as boxes** (not simulated by Box2D), and only those at about its own height | A working but 2D-only stand-in. No capsule, no slopes, no real stairs |
| `Box2D` runs in `PhysicsWorld2D` (stage 2, 60 Hz, at most 4 steps a frame, **no interpolation**). Jolt is not in the project | 3D collision does not exist yet |
| Interaction is in `MvpDirector` (`MvpScripts.h`): the nearest prompt within 1.7 m and within 1 m of the player's height. It never touches colliders | Already independent of collision. Lacks a facing test and line of sight |
| There is **no occlusion fade** for foreground meshes or sprites | New work |
| Sprites with `SpriteFacing::Upright` stand on their position and face the camera; the diorama camera (`DioramaView`) is perspective, tilted 50 degrees, field of view 25 | The entity's position is the character's feet and the capsule's base. No separate visual object is needed |
| Blob shadows (`Shadow2DComponent`) and sun shadows exist | Character grounding in the picture is already solved |
| The imported glTF keeps its node names (`ImportedNode::Name`) and `Mesh` keeps its bounds | A `_COL` / `_WALK` naming convention can be read by the importer |
| The Shrine Glade and the Farm Village are **generated** by Python (`scripts/shrine_glade/build.py`, `scripts/diorama_rpg/`) | Collision is added in the generators, then the scenes are regenerated: never hand-edited |

## Why now

The V9 art direction re-stages the Shrine Glade and builds the Farm Village around natural land shelves, a diagonal path, a curved stone bridge, water and later caves. Every one of those breaks bounding-box ground. Built-in shapes (box, ramp, stairs, cylinder) can collide as exactly what they are, so the **current** scenes move to the new system almost for free; only the new V9 terrain needs authored collision.

## Rules

1. **Gameplay shape is not the visual shape.** Stairs: steps to look at, a ramp to walk on. A torii: two pillar colliders. A tree: a trunk collider and an occluder. A river: a trigger plus bank colliders.
2. **The capsule is the character.** Hair, sleeves, weapons and animation frames never change collision.
3. **Components are data; behaviour lives in systems.** No `Update` on a component and no collision logic in game scripts beyond "say where I want to go".
4. **Collision, interaction and occlusion are three systems.** A thing may have all three (a torii) as three separate components.
5. **Jolt types stay in `Physics/*.cpp`.** Headers and components use engine types only, as with Box2D.
6. **No second way of doing something.** `DioramaGround` and the `BoxCollider2D` footprint blocking are deleted when the controller replaces them, not kept beside it.
7. **Keep the Shrine Glade playable after every step.** Small, separate changes.

## Design

### Components (plain data, all in `Components.h`)

Each is saved in `EntitySerializer` (defaults for missing keys), added to `CopyableComponents`, shown in the inspector with **Add Component**, and added to the wiki [Components](Components) page.

| Component | Fields (first version) | Notes |
| --- | --- | --- |
| `BoxColliderComponent`, `SphereColliderComponent`, `CapsuleColliderComponent`, `CylinderColliderComponent` | Offset, size or radius and height, `Layer`, `IsTrigger` | Scale applied when the body is made (as the 2D ones). No rigidbody means a static body |
| `MeshColliderComponent` | `Layer` | On an entity with a `MeshComponent`. A **built-in shape** collides as itself (`Stairs` as a ramp, `Plane` as a thin slab, `Cylinder` as a cylinder). A **model** collides only through its `_COL` (convex, solid) and `_WALK` (static triangles, walkable) nodes, which are not drawn. No such nodes means no collision |
| `CharacterControllerComponent` | Radius, Height, `MaxSlopeDegrees`, `StepHeight`, `Layer` | One per character. Runtime state (the Jolt character, last ground) is kept inside `PhysicsWorld3D`, never in a saved or copied component |
| `OccluderComponent` | `MinOpacity`, `FadeSpeed`, margin | Render-side only (see WC5) |

`PhysicsLayer` is an engine enum: `World`, `Player`, `Npc`, `Trigger`, `Water`, `Occluder`. Which layers meet which is a fixed matrix first and a project setting later (P12, WC6). Triggers never block; the character only treats `World` as ground.

Rigidbodies (`RigidbodyComponent`, dynamic bodies) are not needed here and stay in P10 for later.

### Runtime

- `PhysicsWorld3D` (`Physics/`) is the 3D counterpart of `PhysicsWorld2D`: one Jolt world per running `Scene`, created in `Scene::OnRuntimeStart` beside the 2D one, destroyed with the scene. Bodies are made for every entity with a collider; entities spawned later get theirs at the start of the next step (same rule as 2D).
- `PhysicsEngine` starts Jolt's globals (allocator, factory, type registration) in `Init` and releases them in `Shutdown`; Jolt's job system comes from its own thread pool until the `JobScheduler` (C3) exists.
- Stage 2 (Physics) steps both worlds at 60 Hz. A script **sets the desired velocity** in stage 1, the same pattern as `Physics2D::SetLinearVelocity`:

```cpp
CharacterController::Move(entity, glm::vec3 desiredVelocity);   // metres per second, world space
CharacterController::GetGround(entity);                          // grounded, ground entity, normal, slope
```

- The step moves the character (stairs, slopes, sticking to the floor) and writes the result to `TransformComponent::Translation`.
- **Interpolation is part of this plan, not later.** The camera follows the player; at 144 Hz a 60 Hz position stutters. `PhysicsWorld3D` keeps the previous and current character position and writes the blend by the step accumulator, so a frame without a step still moves. (P14 for the 2D bodies reuses it.)
- Queries (WC4): `Physics3D::Raycast`, `SphereCast`, `OverlapSphere` with a layer mask, returning entity, point and normal. Triggers deliver `OnTriggerEnter/Exit(Entity other)` to scripts after the step, the same API as 2D.

### Stairs and slopes

`MeshShape::Stairs` collides as a ramp over its whole run, so walking is smooth, the camera does not bob, and diagonal approaches work. The visible steps are unchanged. The character's `StepHeight` and `MaxSlopeDegrees` handle small lips and where walking stops being allowed. Imported stair or bridge models do the same with a `_WALK` node.

### Models

The importer reads node names. A node ending in `_COL` becomes convex collision, one ending in `_WALK` becomes static triangle collision for walkable surfaces (bridges, terrain, cave floors). Both are skipped when drawing. Blender authoring is then: one `.glb` with the pretty mesh and its proxies beside it. Examples: `Torii_Main`, `Torii_Pillar_L_COL`, `Torii_Pillar_R_COL`; `Bridge_Stone`, `Bridge_Stone_WALK`.

### Occlusion

`OccluderComponent` marks a mesh or a sprite that may stand between the camera and the player (torii roof, tree canopy, a house wall). Each frame the camera-to-player segment is tested against the occluders' world bounds (with a margin). A hit fades the occluder towards `MinOpacity`, a miss restores it, eased by `FadeSpeed`, several at once. For **meshes** the fade is a screen-door dither in the mesh fragment shader (no sorting, still writes depth, keeps the pixel look); for **sprites** it is the colour alpha. Shadows ignore the fade. It uses no physics, so it can be built before, or without, Jolt. Whether the fade value fits in the spare room of `ObjectPushConstants` (80 bytes) is checked in WC5.

### Debug

Outlines come from component data, like the 2D collider outlines, so they work in edit mode: boxes, spheres, capsules, cylinders and proxies through `Renderer2D::DrawLine3D` (the editor's depth-tested debug lines). While playing: the character capsule, its ground normal, the desired velocity, the interaction radius and the occluder segment. Toggle with **Overlays > Collider Outlines**.

## Steps

| Step | What | Done when | Roadmap |
| --- | --- | --- | --- |
| **WC0** Spike | On a throwaway branch (`dev/jolt-spike`): Jolt as a premake static library, `PhysicsEngine::RunSelfTest` extended with a floor, a box and a `CharacterVirtual` walking up a ramp | Debug and Release link under MSVC at `/W4` (Jolt is an external include), the self test passes, build time noted. If not, the fallback is a hand-written capsule controller and this plan changes | P9 |
| **WC1** Static world and debug draw | Jolt at the pinned tag as a submodule, `PhysicsWorld3D` beside `PhysicsWorld2D`, the four collider components, `MeshColliderComponent` for built-in shapes, outlines in the Editor window | The Shrine Glade's terraces, walls, stairs, lanterns and trees have collision, and the outlines show it. Play / Stop twice leaves no leaked world | P9, P10, P13 |
| **WC2** Character controller | `CharacterControllerComponent`, `CharacterController`, fixed step with interpolation. `DioramaWalkScript` keeps its input and animation and gives up `CanStand` and the height easing. Both field scenes migrate. `DioramaGround` and the 2D footprint blocking are deleted | The player walks the Shrine Glade and the Farm Village: stairs smooth, no jitter at 60 and 144 Hz, no snagging, blocked by walls and trees, stops on stairs, diagonal approach works | P11, P14 |
| **WC3** Model proxies | The importer reads `_COL` and `_WALK` nodes, which are not drawn; `MeshColliderComponent` on models; the torii's pillars and the sacred tree's trunk | A model with a `_WALK` bridge can be walked over its arch; the torii can be walked through between its pillars | P10 |
| **WC4** Queries and triggers | `Physics3D::Raycast` / `SphereCast` / `OverlapSphere`, 3D triggers with `OnTriggerEnter/Exit`. `MvpDirector` finds prompts with a query, a facing test and line of sight; scene exits become triggers | The sign, the chest, the elder and the exit work as before; a prompt behind a wall does not show; selection of the best prompt is stable | P12 |
| **WC5** Occlusion fade | `OccluderComponent`, the segment test, dithered fade (meshes), alpha fade (sprites), preview in the editor | The torii fades only when it hides the player and recovers every time; two occluders at once work; no material or draw leaks; looks the same at Day, Dusk and Night | R21 |
| **WC6** Layers, settings, validation | The layer matrix as a project setting and a settings page; scene warnings (stairs with no ramp, trigger on `World`, character without a controller, collider on foliage) | The warnings show in the editor for a deliberately broken scene | P12 |
| **WC7** NPCs and followers | NPCs and the party follower on the same controller; waypoint walking through it | The village's people walk on stairs and the follower keeps up | P11 |

WC0 first because it is a day of work and decides everything after it. WC5 depends on nothing before it and can run alongside WC1–WC2.

## Order against other work

1. Finish [Post-processing](Post-Processing-Plan) P5 (the Shrine Glade captures), which is nearly done.
2. **WC0 now.** Cheap, and it settles the one real risk.
3. WC1–WC3 before the V9 re-stage of the Shrine Glade and the Farm Village slice. The current scenes cost almost nothing to migrate (built-in shapes carry their own collision), so author collision only for the **new** V9 terrain, not for layouts that are about to change.
4. WC5 beside them: the re-stage wants foreground framing (a roof, a tree) and the torii.
5. WC4 and WC6 when the first full route is walkable; WC7 with the opening slice.

## What changed from the outside review

| The review said | Hydro |
| --- | --- |
| Unity `CharacterController` or `MeshCollider` | Not available: Hydro has no 3D collision. Jolt's `CharacterVirtual` and shapes, behind `PhysicsEngine` |
| `PlayerRoot` with a `VisualRoot` child, `IInteractable` interface, components with `Update` | Hydro has no hierarchy yet and components are data. The entity position is the feet; behaviour is in systems and scripts; interaction is already in `MvpDirector` |
| X/Z movement | Hydro is Z up: X/Y movement, Z is height |
| Shadow strategy, blob shadows | Done (`Shadow2DComponent`, sun shadows) |
| Camera framing | Done (`DioramaView`); camera blockers are out of scope |
| "Current torii fade is too dominant, tune it" | There is no such fade in Hydro: it is built new (WC5) |
| Layer list `Ground`, `WorldBlocking`, ... | `PhysicsLayer` with a matrix, as P12 already planned |
| Naming `*_VIS`, `*_COL`, `*_TRG`, `*_OCC` | Only `*_COL` and `*_WALK` inside a model; triggers and occluders are components |
| Scene order Shrine, Village, Road, Cave | Kept, but the V9 plan builds the Farm Village slice first; collision follows that |
| Rendering after collision | Collision work goes **beside** the renderer's remaining steps, not in front of them |

## Risks and open points

- **Jolt on MSVC.** Every project that includes Jolt headers needs the same defines (debug renderer, profiling, object stream) and the same runtime; keeping Jolt in `Physics/*.cpp` limits that to Hydro. A premake project for a few hundred sources is new work; WC0 measures it.
- **Two physics worlds.** A scene can have both, and a body is in one of them. Field scenes use 3D only; the battle scene uses none. Box2D scenes (the 2D village, the Slime Field) are untouched.
- **Interpolation.** Scripts read the blended position, one step behind the simulation. Fine for walking; note it for anything that needs exact contact.
- **Generated scenes.** The Python generators must emit the new components; the old `BoxCollider2D` footprints are dropped from the 3D scenes in WC2.
- **Authoring cost.** Every V9 model needs proxies. Rule of thumb: a few boxes for buildings and trunks, one `_WALK` mesh per bridge or slope.
- **Open:** whether the capsule radius should be one project-wide value or per character (default: per character, 0.25 m radius, 1.4 m height as a starting point, tuned on doorways, stairs and the sacred path).
- **Open:** whether NPCs need pathfinding (a navmesh) later; not planned.

## Not in this plan

Rigid-body physics, ragdolls, vehicles and joints in 3D (P10, P12 later); moving platforms; swimming; camera collision and blockers; a navmesh; the collision authoring tools beyond the outlines and warnings above.

## Files touched

| Step | Files |
| --- | --- |
| WC0 | `Hydro/vendor/JoltPhysics` (submodule) and its premake project, `Dependencies.lua`, root `premake5.lua`, `Physics/PhysicsEngine.*` |
| WC1 | `Physics/PhysicsWorld3D.*`, `Physics/PhysicsEngine.*`, `Scene/Scene.cpp` (start and stop), `Components.h`, `EntitySerializer.cpp`, `CopyableComponents`, `InspectorWindow.cpp`, `EditorLayer.cpp` (outlines), `docs/SceneAndECS.md`, `docs/Subsystems.md`, `docs/CodeMap.md`, wiki Components |
| WC2 | `Physics/CharacterController.*`, `PhysicsWorld3D.*`, `Oxygen/src/Scripts/ShrineScripts.h` (`DioramaWalkScript`, `DioramaGround` removed), `VillageScripts.h`, `scripts/shrine_glade/build.py`, `scripts/diorama_rpg/`, `docs/TestBed.md` |
| WC3 | `Renderer/MeshImporter.*` (skip and keep proxy nodes), `Renderer/Mesh.*`, `Physics/PhysicsWorld3D.*` |
| WC4 | `Physics/Physics3D.*`, `Oxygen/src/Scripts/MvpScripts.h`, `Scripts/ShrineScripts.h` |
| WC5 | `Components.h`, `Renderer/SceneRenderer.*`, `Renderer/Renderer3D.*`, `mesh.frag` and `VulkanGPUData.h` (push constants), inspector |
| WC6 | `ProjectConfig` and `ProjectSerializer.cpp`, `ProjectSettingsWindow.*`, validation in `SceneRenderer` / `EditorLayer.cpp` |
| WC7 | `Oxygen/src/Scripts/` (NPC and follower scripts) |

Every step also follows the `docs/` rules (`namespace Hydro` only, no `!`, braces everywhere, `m_PascalCase`), updates `docs/CodeMap.md`, adds a row to "Names we checked" in `docs/Subsystems.md` for each new name (`PhysicsWorld3D`, `CharacterController`, `Physics3D`), and regenerates the wiki with `scripts/regen_wiki.py`. Each step ends with `scripts/check.sh` and an MSVC Debug build with validation on.

## GitHub issues to open (one per step)

1. WC0: Jolt spike (build, self test, character on a ramp)
2. WC1: `PhysicsWorld3D`, collider components, `MeshColliderComponent`, collider outlines
3. WC2: character controller with interpolation; migrate the Shrine Glade and Farm Village; remove `DioramaGround`
4. WC3: `_COL` and `_WALK` proxy nodes in the glTF importer
5. WC4: 3D queries and triggers; interaction and exits on queries
6. WC5: `OccluderComponent` and dithered fade (R21)
7. WC6: layer matrix, project settings, scene validation warnings
8. WC7: NPCs and followers on the controller
