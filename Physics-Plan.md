# Physics plan: Box2D and its prerequisites

Planned October 24, 2026; most of it was built by October 25, 2026 (see [Status](#status) and [What changed from the plan](#what-changed-from-the-plan)). The rest of this page is the original plan, kept for the reasoning; where it differs from the code, the tables below win. It expands Roadmap P1–P8 and the three prerequisites under them (A5, #40, S1), checked against the working copy on disk (not GitHub `main`), because the wiki Roadmap is behind the code in places (see [What the Roadmap has wrong](#what-the-roadmap-has-wrong)).

**3D collision and character movement** continue in the [World collision plan](World-Collision-Plan) (Jolt, Oct 27, 2026). This page stays the Box2D plan.

Box2D API names below are from v3.1. Pin a release tag, not `main`, and check each call against that tag's headers before coding.

## Status

As of October 25, 2026, against the code on disk.

| Step | Status |
| --- | --- |
| A. `SystemContext` and stages | Done |
| B. Safe script stage (#40) | Done: snapshot iteration, deferred `DestroyEntity` / `RemoveScript(s)`, safe `~Scene` |
| C. `GetEntityByUUID`, `Entity` checks | Done (the registry is still public, #42) |
| D. Lines, rects, circles | Done |
| E. Box2D core | Done: Box2D v3.1.1, `PhysicsEngine`, `PhysicsWorld2D`, the components, fixed step, saving and copying on Play |
| E2. Contacts and the script API | Done for events and velocity. Raycast, overlaps, force and impulse are left |
| F. Debug draw and editor | Partly: collider outlines in the Editor window. No physics settings page, no stats rows, no **Fit to sprite** |

## What changed from the plan

| Plan | Code |
| --- | --- |
| `OnCollisionBegin/End`, `OnTriggerBegin/End` | `OnCollisionEnter/Exit(Entity other)`, `OnTriggerEnter/Exit(Entity other)` |
| `OnFixedUpdate(float)` before each step | Not added. Scripts run once per frame in `OnUpdate`; use velocity changes, which are safe at any rate |
| `RuntimeBody2DComponent` holding a body id | Not used; the body handles are kept inside `PhysicsWorld2D` |
| `Scene/Physics/PhysicsWorld2D.*` | `Physics/PhysicsWorld2D.*`, with `Physics2D` helpers beside it |
| `PhysicsSettings` in `ProjectConfig` (gravity, timestep, sub-steps, debug draw) | 60 Hz and at most 4 steps a frame; there is no physics settings page |
| `Rigidbody2D::Apply*` and `Physics2D::Raycast` | Only `Physics2D::HasBody`, `SetLinearVelocity` and `GetLinearVelocity` (all take an `Entity`) |
| Interpolation | Not done: rendering shows the last step's position |
| Box2D needs `/experimental:c11atomics` on MSVC | Wrong: it builds as a C17 static library from `Hydro/vendor/box2d.premake5.lua` with no such flag |
| `PhysicsEngine` after `ScriptEngine` | After `AssetManager` (there is no `ScriptEngine`) |

## What's left

- Raycast and overlap queries; force, impulse and teleport helpers.
- Project-level physics settings (gravity, timestep, debug draw) and a settings page.
- Edits made in the inspector during Play do not reach live bodies (components are read once when a body is made).
- Collider outlines in the Game window; physics rows in Stats.
- Interpolation between fixed steps (P14), collision layers and masks, joints (P8).
- Automated tests for the step accumulator and the event dispatch (A2).
- The code written on October 21–25 was never compiled by the assistant that wrote it; build with validation on and run the checklist under [Testing](#testing).

## Where the code is on October 24, 2026, before the work

| Fact (verified in source) | Why it matters for physics |
| --- | --- |
| `Scene::OnUpdateRuntime(dt)` runs scripts, then `UpdateSpriteAnimations(m_Registry, dt)`, then `OnUpdateEditor`. No `SystemContext`, no stage list | Physics needs a fixed-step slot between scripts and animation (A5) |
| The script loop iterates `view<NativeScriptComponent>` and, inside it, `range-for` over `Scripts` | A script that spawns an entity with a script, binds another script, or removes one invalidates the iteration (#40) |
| `DestroyEntity` is immediate: it calls `OnDestroy`, then `m_Registry.destroy`. `RemoveScript(s)` is immediate too | A script destroying its own entity deletes the instance whose `OnUpdate` is on the stack. A collision callback that destroys a bullet does the same |
| `DuplicateEntity` already exists; `GetEntityByUUID` does not. `Entity` has no validity check beyond `!= null`, no asserts, no `const` overloads | Contacts and scripts need to hold an entity across frames safely |
| `Scene::Copy` copies the types in `CopyableComponents` and script bindings; `DuplicateEntity` uses the same list | Runtime-only physics state must not be in a copyable component, or a duplicated bullet would share its parent's body |
| `Application::Init` ends: 6 `AssetManager`, 7 ImGui, 8 client. No `ScriptEngine` exists (only `ScriptRegistry`) | `PhysicsEngine` goes after `AssetManager`; the doc's "after `ScriptEngine`" can't be followed literally |
| `ProjectConfig` holds `RendererSettings`; settings are saved in `.hyproj`, missing keys keep defaults | `PhysicsSettings` follows the same path |
| `Renderer2D` has no `DrawLine` / `DrawCircle`. Lights and shadows exist | Collider debug draw needs D2 first |
| `EditorLayer::PlayScene` does `Scene::Copy` + `Init`; `StopScene` drops the copy; Step passes the real frame `dt` | Physics can be created lazily on the first runtime update (like scripts) and torn down by the scene's destructor, so no editor change is needed to start |
| `UUID` already has `std::hash` | A UUID → entity map is straightforward |
| Vendored libraries are premake projects included from the root `premake5.lua` (GLFW, imgui, yaml-cpp); root is `architecture "x86_64"` | Box2D gets a premake project; the macOS/ARM branch will need the SIMD flags revisited |

## Defaults I will use unless you say otherwise

1. **Units.** 1 world unit = 1 metre, +Y up, default gravity (0, −9.81). Body angle is `TransformComponent::Rotation.z` in radians. Physics reads and writes `Translation.xy` and `Rotation.z` only; Z stays the sort/lighting depth.
2. **Fixed step.** 60 Hz, at most 4 steps per frame (the rest of the time is dropped, so a hitch can't spiral). Both live in `PhysicsSettings`.
3. **`OnFixedUpdate(float)` on `ScriptableEntity`**, called before each physics step. Box2D forces last one step, so `ApplyForce` from a per-frame `OnUpdate` is applied unevenly at 144 Hz. Impulses and velocity changes are fine from `OnUpdate`.
4. **Collider size is multiplied by `abs(transform scale)` when the body is created.** Changing scale during play does not resize the shape in v1.
5. **A collider without a `Rigidbody2DComponent` is a static body.** One box and one circle per entity in v1.
6. **Script events carry only the other entity** in v1: `OnCollisionBegin/End(Entity other)`, `OnTriggerBegin/End(Entity other)`. Contact points and normals come later with hit events.
7. **Body handles live in a runtime-only component**, not in the saved or copyable ones.

## Order of work

```
A  SystemContext + stages (A5) ──► B  #40: safe script stage ──► C  GetEntityByUUID, Entity checks (S1)
                                                                     │
D  Lines/rects/circles (D2) ─────────────────────────────────────────┼──► F  Debug draw + editor
                                                                     ▼
                                              E  Box2D core (P1–P3, P6) ──► E2 Contacts + script API (P4, P5)
```

A, B and C are separate PRs and change no gameplay; D is independent and can run beside them. E needs A, B and C. Each step ends with `scripts/check.sh` and an MSVC Debug build (`/W4`, validation on).

### A. `SystemContext` and stages (A5)

- `Scene/SystemContext.h`: `DeltaTime`, `FixedDeltaTime`, `FrameIndex`, `IsPlaying`.
- `UpdateSpriteAnimations(Scene&, const SystemContext&)` replaces `(entt::registry&, float)`. Move the script loop into `UpdateScripts(Scene&, const SystemContext&)`.
- `OnUpdateRuntime(dt)` builds the context (`FrameIndex` from `Time::GetFrameCount()`) and calls the stages as numbered, plain function calls, the way `Application::Init` is written: **1 Scripts → 2 Physics → 3 Animation → 4 Transforms**. `OnUpdateEditor` builds a context with `IsPlaying = false` and runs only Transforms. Promote this to a registered list only if applications need their own stages.
- Done when: behaviour is identical (the Villagers scene animates the same; `UpdateGalaxy` in Oxygen still works with its old signature, migrated when touched). Update the frame-order table in `docs/SceneAndECS.md`, mark A5 / E5 done.

### B. Safe script stage (#40)

1. **Snapshot, don't iterate the live view.** Copy the entities with a `NativeScriptComponent` into a scratch vector, then for each: skip if `valid` is false, the component is gone, or it is pending destroy. Per entity, loop by index over the count taken before the loop and re-fetch the component each time (a script may `Bind` another one; it starts next frame, like scripts on spawned entities).
2. **Defer destruction while a stage runs.** A `m_StageDepth` counter is raised by the Scripts and Physics stages. While it is above zero, `DestroyEntity`, `RemoveScript` and `RemoveScripts` queue a command and return. The queue is applied right after the stage (and after each physics step's event dispatch). `IsPendingDestroy(Entity)` lets scripts check. Outside a stage (editor hierarchy, inspector) they stay immediate.
3. `~Scene` raises the counter and discards the queue while it calls `OnDestroy`, so a script that destroys things in `OnDestroy` can't corrupt the teardown.
4. Done when: a test script that (a) destroys its own entity, (b) spawns a prefab with a script, (c) removes its own script, (d) binds a second script, runs 1,000 frames with no crash under the debug allocator and validation. Update `docs/SceneAndECS.md` (remove the #40 warning, document "spawned entities start next frame, destroyed entities disappear at the end of the stage"), close #40.

### C. Entity safety (S1, E6, part)

- `Scene::GetEntityByUUID(UUID)` returns an empty `Entity` if absent, backed by `unordered_map<UUID, entt::entity>` kept in `CreateEntityWithUUID` and the destroy path; assert on a duplicate UUID. `Scene::Copy` already goes through `CreateEntityWithUUID`.
- `Entity::IsValid()` (registry says valid and not pending destroy); `GetComponent` asserts `HasComponent`; `const` overloads of `GetComponent` / `HasComponent`.
- Not in this step: making `m_Registry` private (#42). It touches the editor widely; do it afterwards as its own PR.
- Known catch: `GetEntityOrder` also adopts raw-registry entities that gained an `IDComponent` without `CreateEntity`; the UUID map won't see those until the registry is private. Document it under Known gaps.
- Also fixes the "selection cleared on Play/Stop" gap: the editor can re-select by UUID.

### D. Lines and shapes (D2)

`Renderer2D::DrawLine(p0, p1, colour)`, `DrawRect(transform, colour)`, and `DrawCircle(centre, radius, colour)` as a segmented line loop for now (the SDF circle can replace it later without changing callers). Own pipeline with `PrimitiveTopology::Lines`, a per-frame vertex buffer like the quad batch, drawn after sprites and before the light pass or in a pass of its own (decide with the lighting code open: lines should not be darkened by `RendererSettings::Lighting`). Stats: line count. Done when the editor can draw a rect and a circle over the scene at any zoom.

### E. Box2D core (P1–P3, P6)

**Build.** `Hydro/vendor/box2d` as a submodule at a pinned tag, `Hydro/vendor/box2d/premake5.lua` as a static C library (like yaml-cpp's), `include "Hydro/vendor/box2d"` in the root `premake5.lua`, an `IncludeDir["box2d"]` and `ExternalIncludeDirs` entry in `Dependencies.lua`, `links { "box2d" }` in `Hydro/premake5.lua`. Risks: Box2D v3 is C17 and uses C11 atomics, which MSVC needs `/experimental:c11atomics` for (check the pinned tag's `CMakeLists.txt` for the exact flags); its SIMD option (AVX2 vs SSE2 vs NEON) must match the compile flags, which matters for the macOS branch.

**Subsystem.** `PhysicsEngine` (`Init` / `Shutdown`, static, `s_Data`), started in `Application::Init` after `AssetManager` and before ImGui, with matching numbered comments in `Shutdown`, plus the two order tables in `docs/Subsystems.md`. Box2D has little global state, so it stays thin: route Box2D's assert to `HY_CORE_ASSERT` and the log, set the length unit, hold `PhysicsSettings`. Add a `FramePhase::Physics` so the cost shows in Stats.

```cpp
struct PhysicsSettings            // live; saved in ProjectConfig::Physics
{
	glm::vec2 Gravity{ 0.0f, -9.81f };
	float FixedTimestep = 1.0f / 60.0f;
	uint32_t MaxStepsPerFrame = 4;
	uint32_t SubStepCount = 4;
	bool DebugDraw = false;       // collider outlines in the Editor window
};
```

**Components** (plain data, saved in `EntitySerializer` both directions with defaults, added to `CopyableComponents`, inspector section and **Add Component** entries):

```cpp
enum class Rigidbody2DType : uint8_t { Static = 0, Dynamic, Kinematic };

struct PhysicsMaterial2D
{
	float Density = 1.0f;
	float Friction = 0.3f;
	float Restitution = 0.0f;
};

struct Rigidbody2DComponent
{
	Rigidbody2DType Type = Rigidbody2DType::Dynamic;
	bool FixedRotation = false;
	bool IsBullet = false;            // continuous collision for fast projectiles
	float GravityScale = 1.0f;
	float LinearDamping = 0.0f;
	float AngularDamping = 0.0f;
};

struct BoxCollider2DComponent
{
	glm::vec2 Offset{ 0.0f, 0.0f };
	glm::vec2 Size{ 1.0f, 1.0f };     // full width and height at scale 1
	PhysicsMaterial2D Material;
	bool IsSensor = false;
};
// CircleCollider2DComponent: Offset, Radius = 0.5f, Material, IsSensor.

// Runtime only: not saved, NOT in CopyableComponents (a duplicated entity must not share a body).
struct RuntimeBody2DComponent
{
	uint64_t BodyId = 0;              // b2StoreBodyId; the Box2D header stays out of Components.h
};
```

**`PhysicsWorld2D`** (`Scene/Physics/PhysicsWorld2D.*`; Box2D included only in the `.cpp`), owned by `Scene` as a `Scope`, created lazily in the first Physics stage (the way script instances are created on the first update) and destroyed in `~Scene` after the scripts' `OnDestroy`. It owns the `b2WorldId`, the accumulator, and the per-body "last written" transform.

**The Physics stage:**

1. Create bodies for entities with a `Rigidbody2DComponent` or collider and no `RuntimeBody2DComponent` (covers entities spawned during play). Body user data = the `entt::entity` value; the shape's sensor/event flags come from `IsSensor`.
2. Teleports: if an entity's transform differs from what physics last wrote, `SetTransform` and wake it (this is how scripts move kinematic bodies or respawn things).
3. Accumulate `dt`; for up to `MaxStepsPerFrame` steps: call `OnFixedUpdate` on scripts, `b2World_Step(world, FixedTimestep, SubStepCount)`, dispatch that step's contact events (Phase E2), apply the deferred commands.
4. Write each awake body's position and angle back into its `TransformComponent` (and remember them for step 2).
5. Reconcile: bodies whose entity lost its rigidbody and collider components are destroyed. `DestroyEntity`'s real implementation destroys the entity's body first.

Dynamic bodies are driven by physics: scripts should change velocity or apply impulses, not write `Translation`.

**Done when:** a scene with a static floor and a dynamic ball and box falls, bounces and stacks; Play → Stop → Play twice leaves no leaked world (Box2D's assert on world count, or a debug log of live worlds); saving and reloading keeps all fields; a duplicated rigidbody during play gets its own body; Pause freezes physics and Step advances one fixed step (see risks).

### E2. Contacts, queries and the script API (P4, P5)

- `ScriptableEntity` gains `OnFixedUpdate(float)`, `OnCollisionBegin(Entity other)`, `OnCollisionEnd(Entity other)`, `OnTriggerBegin(Entity other)`, `OnTriggerEnd(Entity other)` (all empty by default; hooks keep the `On...` naming).
- After each step, read begin/end contact and sensor events once, resolve both shapes to entities through the body user data, skip pairs where either entity is pending destroy, and call the hooks on every live script of both entities. Box2D only reports events (nothing runs during the step), which is what makes destroying entities inside the callbacks safe once B is done.
- Static helpers in the style of `SpriteAnimator`, plain functions over the entity:
  `Rigidbody2D::ApplyImpulse / ApplyForce / SetLinearVelocity / GetLinearVelocity / SetAngularVelocity` and `Physics2D::Raycast(Scene&, from, to, RaycastHit2D&)` returning entity, point and normal, then `OverlapBox` / `OverlapCircle`. Unknown or body-less entities are ignored (and logged once), like `SpriteAnimator`.
- Done when: a trigger zone logs begin/end, a bullet script destroys itself in `OnCollisionBegin` without a crash, a raycast from a script hits the floor. Add example scripts next to `SpinScript` / `BobScript` (a bouncing ball, a bullet, a trigger zone).

### F. Debug draw and editor (P7, part of P6)

- Collider outlines in the Editor window (box = `DrawRect`, circle = `DrawCircle`, offset and scale applied; green for static, blue for dynamic, yellow for sensors), toggled by `PhysicsSettings::DebugDraw` and a View-menu item. Draw from the component data, so it also works in edit mode.
- Project Settings page for `PhysicsSettings`; body, contact and step-time rows in the Stats window.
- Inspector: **Fit to sprite** button on collider sections; during play, edits to type, gravity scale and damping are pushed to the live body.
- Step button: pass one `FixedTimestep` as the frame time so it always advances exactly one physics step.

### Later (not in this package)

Collision layers and masks (P8, with a project layer table); joints; interpolation between fixed steps (P14); tilemap chain colliders (needs D8); hit events with contact point and normal; Box2D multithreading through `JobScheduler`; a physics material asset.

## Files touched

| Step | Files |
| --- | --- |
| A | `Scene/SystemContext.h` (new), `Scene/Scene.*`, `Scene/SpriteAnimator.*`, `docs/SceneAndECS.md`, Roadmap A5/E5 |
| B | `Scene/Scene.*`, `Scene/ScriptableEntity.h` (no API change), example script for the test, `docs/SceneAndECS.md`, Known-Issues #40 |
| C | `Scene/Scene.*`, `Scene/Entity.h`, `docs/SceneAndECS.md`, `EditorLayer.cpp` (re-select after Play/Stop) |
| D | `Renderer/Renderer2D.*`, line shader(s) in `Oxygen/assets/shaders`, `RendererStatsWindow.cpp`, `docs/CodeMap.md` |
| E | `Hydro/vendor/box2d` + premake, `Dependencies.lua`, `Hydro/premake5.lua`, root `premake5.lua`, `Physics/PhysicsEngine.*`, `Physics/PhysicsWorld2D.*`, `Application.cpp`, `Project.h` + `ProjectSerializer.cpp`, `Components.h`, `EntitySerializer.cpp`, `InspectorWindow.cpp`, `Time.*` (`FramePhase`), `docs/Subsystems.md`, `docs/CodeMap.md`, wiki Components |
| E2 | `ScriptableEntity.h`, `Scene.cpp`, `Physics/Physics2D.*`, `Oxygen/src/Scripts/ExampleScripts.h` |
| F | `EditorLayer.*`, `SceneRenderer.*` or the editor draw path, `ProjectSettingsWindow.*`, `StatsWindow.*`, `InspectorWindow.cpp` |

Every step also follows the `docs/` rules: `namespace Hydro` only, no `!`, braces everywhere, `m_PascalCase`, regenerate the wiki with `scripts/regen_wiki.py`.

## Testing

The A2 doctest project doesn't exist yet. If it lands first, these are pure-logic units worth testing without a window or GPU: the fixed-step accumulator (extract it as a small `FixedTimestep` class), the deferred-command queue, the UUID map, and the component YAML round trip. Until then, a manual checklist per step, run with validation on: bouncing ball, stack of 20 boxes, trigger zone, a bullet destroying itself on contact, Play/Stop twice, duplicate during play, pause and step, resize the Game window while playing, and save/reload the scene.

## Risks and open points

- **Box2D on MSVC and macOS.** C17 + C11 atomics + SIMD flags; try the premake project in a throwaway branch first, on Windows and on the M1.
- **Hitches.** `Time` clamps delta at 0.1 s and the step cap drops the rest; a long pause in the debugger won't spiral.
- **Fixed rate vs render rate.** Without interpolation (P14), a 60 Hz step on a 144 Hz display shows visible stutter on moving bodies. Decide whether to pull interpolation into this package; it needs the previous transform kept per body.
- **Scale changes during play** don't resize shapes (default 4).
- **Entity order and collisions on spawn.** Bodies for spawned entities are created at the start of the next Physics stage, so a bullet spawned in `OnUpdate` first collides one stage later.
- **`EnTT` version.** The plan avoids creation/destruction signals (not reliable in the vendored version) and uses an explicit hook in the destroy path plus a reconcile pass instead; `exclude<>` in views is assumed available (check once, it is old API).
- **Wiki and docs drift.** Update the Roadmap while doing this (below).

## What the Roadmap had wrong

Found on October 24, 2026. All three were fixed in the Roadmap on October 25, 2026.

- **S1:** `DuplicateEntity` is done; only `GetEntityByUUID`, the private registry and `Entity` checks remain.
- **AS1–AS5 / D3 / D6 / D1:** the code has `AssetHandle`, `AssetManager` (a subsystem started after the renderer), sprite sheets and slicing, `SpriteAnimatorComponent`, `Light2DComponent` and `Shadow2DComponent`; the Roadmap still lists them as open.
- **Subsystem order:** `docs/Subsystems.md` puts `PhysicsEngine` after `ScriptEngine`, which doesn't exist; the table should say "after `AssetManager`".

## GitHub issues to open (one per step)

1. A5: `SystemContext` and the stage calls in `Scene`
2. #40: safe script stage (snapshot iteration, deferred destroy/remove) — already open, link this plan
3. S1: `GetEntityByUUID`, `Entity::IsValid`, asserts and `const` overloads
4. D2: `DrawLine` / `DrawRect` / `DrawCircle` in `Renderer2D`
5. P1–P3, P6: Box2D, `PhysicsEngine`, 2D physics components, fixed step, saving
6. P4–P5: contact callbacks, rigidbody and raycast script API
7. P7: collider debug draw and physics editor settings
