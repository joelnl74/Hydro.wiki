# Roadmap

Next steps for the scene, ECS, editor, rendering, 2D, animation, core systems, runtime, assets, physics, audio and runtime UI, with status as of November 1, 2026. New work follows the [Coding conventions](Coding-Conventions).

## Recommended next steps

### Now (Oct 29, 2026): after the Jolt MVP, HDR and script reflection

Review of Oct 26-29 (PRs #138, #139). Suggested order, small fixes first:

1. ~~**Quick fixes**~~ done Oct 29 (uncommitted at the time of writing): script values on duplicate [#141](https://github.com/joelnl74/Hydro/issues/141), the dangling start scene [#160](https://github.com/joelnl74/Hydro/issues/160), bloom drawn flag and freed levels [#156](https://github.com/joelnl74/Hydro/issues/156) [#157](https://github.com/joelnl74/Hydro/issues/157), the per-frame collider rebuild and kinematic mass [#148](https://github.com/joelnl74/Hydro/issues/148) [#149](https://github.com/joelnl74/Hydro/issues/149), trigger exit on destroy [#150](https://github.com/joelnl74/Hydro/issues/150), `check.sh` paths [#163](https://github.com/joelnl74/Hydro/issues/163).
2. **Restore the scene builders or drop them from the docs** [#161](https://github.com/joelnl74/Hydro/issues/161) and rewrite the Test bed page for the field scenes [#162](https://github.com/joelnl74/Hydro/issues/162): every later step tests in these scenes.
3. ~~**Script reflection V2**~~ done Oct 29 (uncommitted at the time of writing): vectors, strings, asset handles [#144](https://github.com/joelnl74/Hydro/issues/144), `HY_PROPERTY` arguments [#145](https://github.com/joelnl74/Hydro/issues/145), live edits [#146](https://github.com/joelnl74/Hydro/issues/146), registration in `OnInit` [#147](https://github.com/joelnl74/Hydro/issues/147), generator [#142](https://github.com/joelnl74/Hydro/issues/142). Kept values and rename aliases [#143](https://github.com/joelnl74/Hydro/issues/143) followed Nov 1, 2026 as the scripting plan's SC1.
4. **Entity hierarchy, then the runtime UI MVP** ([#95](https://github.com/joelnl74/Hydro/issues/95) -> [#164](https://github.com/joelnl74/Hydro/issues/164)): the new `UI*` components need parents for layout. Bitmap pixel font, canvas with integer scaling, anchored rects, image / text / button, keyboard navigation; rebuild the inventory and battle menus and a dialogue box on it.
5. **Terrain MVP** [#155](https://github.com/joelnl74/Hydro/issues/155) for the V9 re-stage (independent of 4, can run alongside).
6. **Editor undo / redo** [#165](https://github.com/joelnl74/Hydro/issues/165): the field scenes are edited by hand now, so this is the biggest workflow win.
7. **Jolt completion**: 3D collision events [#152](https://github.com/joelnl74/Hydro/issues/152), moving platforms [#153](https://github.com/joelnl74/Hydro/issues/153), WC4–WC7 and rigid bodies [#154](https://github.com/joelnl74/Hydro/issues/154).
8. ~~**Definitions and data tables**~~ done Nov 1, 2026 (D1 to D5, uncommitted at the time of writing; the [Definitions and data tables plan](Definitions-Plan)): `HY_DATA` types and the canonical serializer [#168](https://github.com/joelnl74/Hydro/issues/168), the `.hydef` / `.hytable` assets and `Data::Get` [#169](https://github.com/joelnl74/Hydro/issues/169), editing in the inspector [#170](https://github.com/joelnl74/Hydro/issues/170), and the game's content as data: items, every NPC's and sign's words, quests, the errand's lines, combatants, abilities and each scene's light presets [#171](https://github.com/joelnl74/Hydro/issues/171) [#172](https://github.com/joelnl74/Hydro/issues/172).
9. **The scripting upgrade** (Nov 1, 2026; the [Scripting plan](Scripting-Plan)): the engine work that makes a large script refactor safe, then the refactor. In order: ~~former names for scripts, properties, data types and fields, SC1~~ done Nov 1, 2026 ([#143](https://github.com/joelnl74/Hydro/issues/143)); ~~the game session that owns run state from Play to Stop, SC2~~ done Nov 1, 2026; ~~`GetComponent` for scripts and the creation order, SC3~~ done Nov 1, 2026; ~~`EntityRef` / `ComponentRef<T>` properties and one script of a type per entity, SC4~~ done Nov 1, 2026; ~~project validation and a convention linter in CI, SC5 and SC6~~ done Nov 1, 2026; ~~the battle's data and levels, SC7~~ done Nov 1, 2026. Then SC8 splits `BattleScript`, `MvpDirectorScript` and `ShrineQuestScript` into state, rules, views and scripts, and deletes the village scripts. SC9 is the scripting page with compiled examples (done Nov 1, 2026: [Scripting](Scripting); the scripting plan is complete). After SC8: loot tables (done Nov 1, 2026: `Loot.hytable`) and the [Menu plan](Menu-Plan) (done Nov 1, 2026, M1 to M5): an Octopath-style field menu (Inventory, Quests, Character, Abilities, Equipment tabs), the battle's Abilities and Items sub-menus with 8 ability slots, and equipment in six slots (Weapon, Off-hand, Head, Body, two Accessories). Then (Nov 1, 2026): the second party member, Orin Kenshi, joins in the countryside quest (the leyline to the ancient tree); the battle and the menus handle a party of two. Next: his real art (`docs/OrinArtBrief.md`), the city's field UI, and the quest's next step in the city.
10. Then: audio (Roadmap Audio, nothing yet), tests and CI [#74](https://github.com/joelnl74/Hydro/issues/74) (the generator's `--check` and scene round trips), the diorama look: depth of field [#135](https://github.com/joelnl74/Hydro/issues/135), pixel stability [#136](https://github.com/joelnl74/Hydro/issues/136), grading [#137](https://github.com/joelnl74/Hydro/issues/137).


Updated October 20, 2026, now that RAII and the deletion queue (A3, A4) are in. Every GPU object frees itself and nothing waits for the GPU mid-frame, so render targets, pipelines and descriptor sets can be replaced freely. That makes this the cheapest time to rework the render pipeline (R3, RA1–RA4) before 3D, 2D lighting and post-processing are built on it.

### 3D renderer MVP (Oct 25, 2026)

The plan for the first 3D renderer is the [3D renderer MVP plan](Renderer-3D-MVP-Plan): the smallest renderer that builds the Diorama RPG's Shrine Glade (meshes and upright pixel-art sprites in one depth buffer, directional, point and spot lights), Windows and Vulkan 1.3 only. The frame is built from **render features** (sprites, 2D light buffer, depth, meshes, forward lights, overlay, editor ID and debug lines) that are validated once and then add their passes to a per-view fixed-stage `RenderGraph` v1 (no dependency tracking; the full frame graph, RA6, comes later), with **2D** and **3D** presets chosen per project and overridden per scene; the 2D preset reproduces today's frame, so the 2D scenes don't change. There are no engine modes named after a kind of game: the diorama look is the 3D preset plus the scene's content. Label **3D renderer**; one issue per step, in this order:

0. View capture to PNG and a compare script, then baseline captures ([#113](https://github.com/joelnl74/Hydro/issues/113), split from #99)
1. M0 Vulkan 1.3 feature chain ([#114](https://github.com/joelnl74/Hydro/issues/114), RA10, R3)
2. M1a–M1c `RenderTarget`, dynamic rendering, `RenderView` out of `Renderer2D`, render features and `RenderGraph` v1 with the 2D features ([#115](https://github.com/joelnl74/Hydro/issues/115), RA1, RA2, RA7)
3. S1 shared-depth spike, the depth feature: a box, Orin and a cut-out tree ([#116](https://github.com/joelnl74/Hydro/issues/116)); stop and fix the depth design if it fails
4. M1d entity-ID attachment ([#115](https://github.com/joelnl74/Hydro/issues/115)), M2 buffers, push constants and descriptor lifetimes ([#117](https://github.com/joelnl74/Hydro/issues/117), RA3, RA4)
5. M3 depth-aware sprites, decals and the HUD overlay ([#118](https://github.com/joelnl74/Hydro/issues/118), H3) → M4a `ShaderLibrary` → M4 meshes, the Standard material and unlit `Renderer3D` → M4b minimal material assets (`.hymat`) ([#119](https://github.com/joelnl74/Hydro/issues/119), R9, R11 slice) → M5 glTF import ([#120](https://github.com/joelnl74/Hydro/issues/120), AS6) → M6 forward lighting ([#121](https://github.com/joelnl74/Hydro/issues/121), R13) → M7 click-to-select and debug ([#122](https://github.com/joelnl74/Hydro/issues/122), ED1, R19)

**Status (Oct 26, 2026):** done and merged into `main` ([#129](https://github.com/joelnl74/Hydro/pull/129)); the step issues are closed. Sun shadows followed ([#130](https://github.com/joelnl74/Hydro/issues/130)).

### Post-processing for the 3D look (Oct 26, 2026)

Next for the 3D renderer: the [Post-processing plan](Post-Processing-Plan) (R16, Diorama RPG H7), on branch `dev/hdr`. Warm lamps, candles and spells glowing against cool shade while the pixel art stays crisp. Decided: `RGBA16F` scene colour in the 3D preset only, manual exposure and the **Khronos PBR Neutral** tonemap (keeps the palette), restrained bloom with a soft threshold, emissive sprites, HUD and debug lines after the tonemap; the look is **per scene**, shareable through **render profile** assets (`.hyrender`). In this order:

1. P1 HDR scene colour, exposure, Neutral tonemap, the output pass for HUD and debug lines ([#131](https://github.com/joelnl74/Hydro/issues/131)): **done**, merged in #138 (Oct 28)
2. P2 bloom ([#102](https://github.com/joelnl74/Hydro/issues/102)): **done**, merged in #138 (Oct 28); follow-ups [#156](https://github.com/joelnl74/Hydro/issues/156), [#157](https://github.com/joelnl74/Hydro/issues/157) fixed Oct 29
3. P3 emissive sprites and particles ([#132](https://github.com/joelnl74/Hydro/issues/132)): merged in #138; open: the 2D light buffer darkens emission (#87), HUD sprites and unlit particles don't bloom ([#159](https://github.com/joelnl74/Hydro/issues/159))
4. P4 per-scene look and render profiles ([#133](https://github.com/joelnl74/Hydro/issues/133)): written, checked in the editor (Oct 27)
5. P5 Shrine Glade tuning, captures and performance, alongside the others ([#134](https://github.com/joelnl74/Hydro/issues/134)): Day / Dusk / Night profiles, emission and placeholders written (Oct 27); captures left

After it, by value for the diorama look: depth of field focused on the player ([#135](https://github.com/joelnl74/Hydro/issues/135)), pixel stability or a low-resolution world ([#136](https://github.com/joelnl74/Hydro/issues/136)), colour grading and a LUT ([#137](https://github.com/joelnl74/Hydro/issues/137)).

### 3D world collision and character movement (Oct 27, 2026)

The Shrine Glade and Farm Village walk on `DioramaGround`: the top of built-in shapes, or a model's bounding box. That cannot follow a curved bridge, a slope or a cave floor, which the V9 re-stage needs. The [World collision plan](World-Collision-Plan) promotes the Jolt work (P9–P14) from "Later" to here: 3D ground and collision, a capsule character controller with stairs and slopes, interpolation, 3D queries and triggers, and an occlusion fade for foreground meshes and sprites. Decided: **Jolt** behind `PhysicsEngine` (Box2D stays for 2D games), collision opt-in per entity, stairs as ramp collision, `_COL` / `_WALK` proxy nodes in glTF models, interaction by queries, occlusion as a render feature with no physics. In this order:

1. WC0 Jolt spike on a throwaway branch: builds under MSVC, a character walks up a ramp (decides Jolt or a hand-written controller)
2. WC1 `PhysicsWorld3D`, collider components, collision from built-in shapes, collider outlines
3. WC2 character controller with interpolation; migrate both field scenes; delete `DioramaGround`
4. WC3 model collision proxies; WC4 3D queries and triggers, interaction on queries; WC5 occlusion fade (needs no physics, can run alongside); WC6 layer matrix, settings and scene warnings; WC7 NPCs and followers

**Status (Oct 29, 2026):** WC0–WC3 done and merged in #139 (`PhysicsWorld3D`, 3D collider components, `CharacterBodyComponent` on `CharacterVirtual`, `_COL` / `_WALK` proxies, `Raycast`, `OverlapSphere`, character triggers); open: [#152](https://github.com/joelnl74/Hydro/issues/152), [#153](https://github.com/joelnl74/Hydro/issues/153), WC4–WC7 [#154](https://github.com/joelnl74/Hydro/issues/154), bugs [#148](https://github.com/joelnl74/Hydro/issues/148)–[#151](https://github.com/joelnl74/Hydro/issues/151).

Do WC0 now, and WC1–WC3 before the V9 re-stage; the current scenes migrate almost for free, so author collision only for the new V9 terrain.

### Suggested order for the 2D game track (Oct 25, 2026)

For making a 2D game with what exists today (the village and battle test bed show the gaps), in this order:

1. **Particles and VFX (V1–V5).** Cheapest big visual gain: hits, dust, pickups, spells, ambience. Additive blending, lit views and the quad batch already exist; see [Particles and VFX](#particles-and-vfx).
2. **Audio (AU1–AU4).** The largest missing piece of game feel; the battle has no hit or UI sounds.
3. **Runtime text and UI (U1, U2, U4, U6).** The battle draws HP bars and commands as quads; damage numbers, dialogue and menus need text first.
4. **Tilemaps (D8).** The village is about 700 hand-placed entities; a tile palette and painting tools cut level-building time the most.
5. **Camera tools and juice (D11, V7, AN2).** Shake, hit-stop, follow with dead zone, tweens.
6. **Undo / redo (ED4) and the standalone runtime (RT1, RT2, RT6).** Undo before the levels get big; the runtime before the first playable build.

### Now: unblocked

1. **Build, validate and clean up warnings (A1).** Regenerate the projects, build Debug at `/W4` in MSVC, fix the warnings, then set `FatalWarnings = true`. Run with validation on: Play/Stop, resize the Editor and Game windows, toggle wireframe, hot-reload a shader, change and remove sprite textures while playing. These release GPU objects through the deletion queue now (A3), so validation is the real test of it. Make `VK_CHECK_RESULT` assert in Debug ([#35](https://github.com/joelnl74/Hydro/issues/35)).
2. **Tests and CI (A2).** A doctest project and a GitHub Actions Debug build, so the renderer and asset refactors below are checked.
3. **Quick wins.** Delete the dead files (`DeltaTime.h`, `LayerController.*`, `ContentWindow.h`, and the emptied `VullkanTexture.*`, `VulkanBuffer.*`, `VulkanRenderCommandBuffer.*`), fix `BIT(x)`, `LayerStack` owns `Scope<Layer>` (A9).
4. **Render pipeline foundation (R3, RA1–RA3).** Decide on Vulkan 1.3 (dynamic rendering + synchronization2; every desktop GPU with a driver from 2022 or later has it, check on [gpuinfo.org](https://vulkan.gpuinfo.org)). Then:
   - Dynamic rendering replaces `VkRenderPass`/`VkFramebuffer` in `VulkanRenderPass`, `VulkanSwapChain` and `VulkanPipeline`, and removes `Renderer2D`'s 1×1 compatibility render pass.
   - A `RenderTarget` with a spec (colour attachments, depth, entity ID; RA1). Depth is needed for 3D, the entity-ID attachment for click-to-select (ED1).
   - Descriptor layout cache and a growing per-frame allocator (RA3, R7), with set 0 = frame/camera, 1 = material, 2 = object.
5. **Safer entities (S1, E6).** `GetEntityByUUID`, `DuplicateEntity`, a private registry with `View<Ts...>()`, `Entity` asserts. This unblocks keeping the selection across Play/Stop, duplicating, and scripts finding entities.
6. **Editor workflow (ED1–ED3).** Transform gizmo (done Oct 27, 2026), Ctrl+D, focus on selection: these can start now. Click-to-select needs the entity-ID attachment from step 4.

### Next: builds on the above

7. **Asset system (AS1–AS5).** `AssetHandle`, registry and `AssetManager`. Started (Oct 24, 2026): every texture, scene, prefab and sprite animation set has a handle, sprites and animators reference their texture and `.hyanim` by handle (components and scenes), the project's start scene is a handle, and the editor moves and deletes assets through the manager so handles survive; scenes and prefabs load by path with their handle in the file. This unblocks most of what follows: texture import settings (D5), sprite sheets and atlases (D3), materials (R11), meshes (AS6, R9), fonts (U1) and audio clips (AU2). Steps on [Architecture](Architecture#asset-system).
8. **2D shapes and debug lines (D2, R5).** Lines, circles and rect outlines in `Renderer2D`. Physics debug draw, the editor grid and gizmo outlines all use them.
9. **`SystemContext` and stages (A5), then 2D physics (P1–P7).** Box2D behind `PhysicsEngine` + `PhysicsWorld2D`, with a fixed timestep.
10. **Sprite sheets, then 2D animation (D3, D4, D6, D7).** Sheets as a texture sprite mode, `.hyanim` clips, `SpriteAnimatorComponent`, the texture import panel, the Sprite Editor and the Animation window are in (Oct 23, 2026, on file paths until the asset system). Left: delivering animation events (AN6), then an animator state machine that 3D reuses later (AN5).
11. **Runtime and builds (RT1–RT2, RT6, RT8).** A `Runtime` executable that presents a `RenderView` without ImGui, **File > Build**, then a cooked asset format so the runtime doesn't parse PNG/FBX/YAML.
12. **Hierarchy (S3) and scripts (E7).** `RelationshipComponent` with world transforms; a game module DLL with reload and script fields in the inspector.

### Later: 3D and the bigger systems

13. **3D after the MVP.** The first slice (depth, meshes, glTF, directional/point/spot lights, picking) is the [3D renderer MVP plan](Renderer-3D-MVP-Plan) above. Done (Oct 26, 2026), with sun shadows (R14 slice). Next: the [Post-processing plan](Post-Processing-Plan) (R16), then depth of field, pixel stability and grading (#135–#137) → more of R14 (cascades, spot and point shadows) → cube maps, skybox and IBL (R15) → PBR (R12, only if a game needs it; the diorama look uses wrapped diffuse). The fixed-stage render graph v1 with hand-written transitions carried the shadow pass; the dependency-aware frame graph (RA6) comes when post-processing chains get longer than bloom and the tonemap.
14. **Skeletal animation (AN1–AN6).** After meshes, reusing the animator from step 10.
15. **3D physics (P9–P14).** Jolt behind the same `PhysicsEngine` API as Box2D. Moved up: it is now the [World collision plan](World-Collision-Plan) (WC0–WC7), above.
16. **2D lighting (D1).** Global and point lights, smooth or banded falloff and blob shadows are in (Oct 24, 2026; still needs an MSVC build and a GPU test). Left: unlit/emissive layers, sprite normal maps, spot lights and real shadow casters, which want render targets and sprite materials (RA1, RA6, R11). The gaps found by the `StatueVillage` demo are listed with implementation notes on the [Missing features](Missing-Features) page (#87–#104); start with MF14 (runtime screenshots) so the next lighting changes can be compared with the reference.
17. **Runtime UI (U1–U7), audio (AU1–AU4) and the systems under [More engine systems](#more-engine-systems).** Physics, UI text and audio are independent of each other once assets exist: pick the order by what the first game needs.

## Feature overview

What a 2D/3D engine is usually expected to have, and where Hydro is. **Have** = usable today, **Partly** = started, **Planned** = on this page.

| Area | Feature | Status | Roadmap |
| --- | --- | --- | --- |
| Core | Subsystem lifecycle, layers, log, time, events, input polling | Have | [Core](#core-engine-systems) |
| Core | Action-mapped input, gamepads | Planned | C1 |
| Core | Job system, profiler, frame allocator | Planned | C3, C5, C6 |
| Scene | ECS (EnTT), UUIDs, scenes and prefabs (YAML), play mode | Have | [Scene](#scene), [ECS](#ecs) |
| Scene | Hierarchy, nested/overridable prefabs, additive scenes | Planned | S3, G3, G4 |
| Scripting | Native C++ scripts by name | Have | E1, E7 |
| Scripting | Script fields (`HY_PROPERTY`: `bool`, `int`, `float`) | Have (V1, Oct 28) | E7, [#144](https://github.com/joelnl74/Hydro/issues/144) |
| Scripting | Game DLL reload; a managed language (C# or Lua) | Planned | E7, G1 |
| Scripting | Former names (`FormerName`) for scripts, properties, data types and fields; saved values of removed properties kept | Have (Nov 1) | [Scripting plan](Scripting-Plan) SC1 |
| Scripting | ~~A game session~~ (SC2, done Nov 1, 2026), ~~`GetComponent` for scripts~~ (SC3, done), ~~`EntityRef` / `ComponentRef<T>` properties~~ (SC4, done), ~~project validation and the linter~~ (SC5, SC6, done) | Done Nov 1, 2026 (an MSVC build and the editor checks are still to do) | [Scripting plan](Scripting-Plan) SC2–SC6 |
| Game data | Definitions and data tables (`HY_DATA`, `.hydef`, `.hytable`, inspector editing) | Have (Nov 1) | [Definitions plan](Definitions-Plan) |
| Editor | Editor/Game windows, inspector, project window, console, themes | Have | [Editor](#editor-oxygen) |
| Editor | Picking, gizmos, undo/redo, sprite and texture editors | Planned | ED1–ED4, D4, D5 |
| Rendering | Vulkan frame loop, render views, batched textured sprites, hot-reloaded shaders | Have | [Rendering](#rendering) |
| Rendering | Depth, meshes, materials, PBR, lights, shadows, cube maps, post-processing | Planned | R9–R20 |
| 2D | Sprites, sort order, alpha blending | Have | R5 |
| 2D | Shapes, sprite sheets, animation, 2D lights and blob shadows | Have | [2D](#2d) |
| 2D | Atlases, tilemaps, spot and freeform lights | Planned | [2D](#2d) |
| VFX | Particles, trails, screen shake and flash, hit effects, weather | Planned | [Particles and VFX](#particles-and-vfx) |
| 2D | 2D lights (global, point; smooth or banded) and blob shadows | Partly (Oct 24, 2026) | D1 |
| Animation | Sprite animation, tweens, skeletal animation, state machines | Planned | [Animation](#animation) |
| Physics | Box2D (2D) | Have | [Physics](#physics-box2d) |
| Physics | Jolt (3D): world collision, character controller, queries | Have (MVP, WC0–WC3, Oct 28); WC4–WC7 open [#154](https://github.com/joelnl74/Hydro/issues/154) | [Physics 3D](#physics-3d-jolt), WC0–WC7 |
| Rendering | Occlusion fade for foreground meshes and sprites | Planned: WC5 | R21 |
| Audio | miniaudio, sources, listener, mixer groups | Planned | [Audio](#audio) |
| UI | In-game text, canvas, widgets | Planned | [Runtime UI](#runtime-ui) |
| Assets | Texture loading by path | Partly | [Assets](#assets) |
| Assets | Handles, registry, importers (glTF, FBX), cooked format, packs | Planned | AS1–AS8, RT8 |
| Runtime | Standalone executable, build from the editor | Planned | [Runtime](#runtime) |
| Platform | Windows (MSVC) | Have | — |
| Platform | Linux build | Planned | G11 |

## Recently added (October 27–29, 2026)

| Area | What |
| --- | --- |
| Scripting | Script reflection V1: `HY_SCRIPT()` / `HY_PROPERTY()`, `Tools/ReflectionGenerator` (pre-build step), `bool` / `int` / `float` fields in the inspector, saved per binding ([#96](https://github.com/joelnl74/Hydro/issues/96)); scripts registered under their class names |
| Physics 3D | Jolt MVP (#139): `PhysicsEngine` Jolt setup, `PhysicsWorld3D`, box / sphere / capsule / cylinder / mesh colliders, `CharacterBodyComponent` (stairs, slopes, ledges), model collision proxies (`_COL`, `_WALK`), `Physics3D::Raycast` / `OverlapSphere`, character triggers; both field scenes walk on it |
| Rendering | HDR scene colour, exposure, PBR Neutral tonemap, bloom, emissive sprites, render profiles (`.hyrender`) and the scene Look (#138) |
| Test bed | Farm Village (medieval village kit), Battle with the shrine maiden |

## Recently added (October 25–27, 2026)

| Area | What |
| --- | --- |
| 3D renderer | The [3D renderer MVP](Renderer-3D-MVP-Plan), merged in #129: Vulkan 1.3, render targets and dynamic rendering, render features and `RenderGraph` v1 with 2D and 3D presets, shared depth with cut-out and translucent sprites, meshes and built-in shapes, the Standard material and `.hymat`, glTF import, forward directional, point and spot lights with a scene environment, click-to-select and 3D debug lines |
| Shadows | Sun shadows for the main light: meshes and cut-out sprites cast, sprites as drawn or facing the sun (#130, R14 slice) |
| Test bed | The Shrine Glade, the 3D test scene ([Test bed](Test-Bed#shrine-glade)) |
| Editor | Transform gizmo (ImGuizmo) in the Editor window: Move / Rotate / Scale, Local / World, Ctrl snaps (ED2) |
| Docs | The [World collision plan](World-Collision-Plan): 3D ground, character controller, interaction and occlusion for the diorama scenes |

## Recently added (October 21–25, 2026)

| Area | What |
| --- | --- |
| Systems | `SystemContext` and the numbered stages in `Scene::OnUpdateRuntime`: scripts, physics, sprite animation, transforms (A5, E5). Structural changes made from a script (`DestroyEntity`, `RemoveScript(s)`) are deferred to the end of the stage, scripts run from a snapshot of the entities, and `~Scene` is safe (#40) |
| Entities | `Entity` asserts and has `IsValid()` and const overloads; `Scene::GetEntityByUUID`, `DuplicateEntity`, `IsPendingDestroy` (E6, S1 partly) |
| Assets | `AssetHandle`, the `AssetRegistry` and the `AssetManager` subsystem with `.hymeta` sidecars; textures, scenes, prefabs and `.hyanim` are referenced by handle (AS1–AS3, AS5) |
| 2D | Lines, circles and rectangles in `Renderer2D` (D2); sprite sheets, the Sprite Editor and texture import settings (D3–D5); `SpriteAnimatorComponent` with `.hyanim` clips and an Animation window (D6); global and point 2D lights and blob shadows (D1, partly) |
| Physics | Box2D v3.1.1 as a static library, `PhysicsWorld2D` stepping at a fixed 60 Hz (at most 4 steps a frame), `Rigidbody2DComponent`, box and circle colliders, saved and copied on Play (P1–P4, P6). Collision and trigger events reach scripts as `OnCollisionEnter/Exit` and `OnTriggerEnter/Exit`. `Physics2D::SetLinearVelocity/GetLinearVelocity/HasBody`. Bodies are made at runtime for spawned entities. Collider outlines in the Editor window (P7, editor only). Details and what differs from the plan: [Physics plan](Physics-Plan) |
| Editor | Hierarchy search, focus on selection, collider outline overlay |
| Test bed | The village's **Slime Field** zone on the east side of the map (slimes that wander, chase and return), and a turn-based **Battle** scene with its own art and script; the scene stack (`SceneTransition::Push/Pop`) that switches between them. See [Test bed](Test-Bed) |
| Docs | New page [Scriptable entity](Scriptable-Entity) (lifecycle, every hook, what scripts may call); [Components](Components) rewritten for the current components |

## Recently added (October 18–24, 2026)

| Area | What |
| --- | --- |
| 2D lighting and shadows (Oct 24) | `Light2DComponent` (global, point) and `Shadow2DComponent` (blob); `Renderer2D::DrawLight` / `DrawGlobalLight` / `DrawShadow`; a per-view RGBA16F light buffer pass (lights additive, shadows darken) multiplied over the scene (`BlendMode::Multiply2x`, `Darken`); `RendererSettings::Lighting`, `LightFalloff` (smooth or banded), `LightBands`, `Shadows` in **Render Settings**; curves in hot-reloaded `light.frag` / `shadow.frag` (D1) |
| Roadmap (Oct 20) | New sections: [Feature overview](#feature-overview), [Render pipeline abstraction](#render-pipeline-abstraction-vulkan), [2D](#2d), [Animation](#animation), [Physics 3D](#physics-3d-jolt), [More engine systems](#more-engine-systems); Rendering extended with materials, PBR, lights, shadows, cube maps and post (R11–R20) |
| RAII and deletion queue (Oct 20) | `Renderer::SubmitResourceFree`: GPU objects free themselves after the frames in flight, so nothing waits for the GPU mid-frame (hot reload, wireframe toggle, view resize, dropping textures). Every Vulkan wrapper frees in its destructor; owners hold `Scope`s and hand out references. Dead `VullkanTexture`, `VulkanBuffer`, `VulkanRenderCommandBuffer` and `Renderer3D` code removed (A3, A4) |
| StatueVillage scene (Oct 24) | `StatueVillage` (Sandbox project): a 60 x 36 tile moonlit village around a statue plaza (5 houses with lit windows, market stall, well, notice board, garden, pond with a stone rim and a bridge, 14 lamps and bollards, 2 torches, 9 villagers walking waypoint loops with 4-direction walk cycles, the Player) built only from existing features: sprites, animator, global and point lights, blob shadows, native scripts. The art and the scene are generated by `scripts/statue_village/gen_village.py` (pixel art drawn in code, organic roads baked into one ground texture). Not yet run in the engine; compare a screenshot with the reference to see what the renderer lacks ([Missing features](Missing-Features)). |
| Playable test scene (Oct 24) | `LightingTest` (Sandbox project): dusk village with ground textures, decal edges, lights and shadows, and a `Player` (`Player.png`: idle and walk rows for four facings, `Player.hyanim`) walked with WASD (`VillagerWalk`, `YSort`) while the camera follows (`CameraFollow`); press Play. A starting point to keep improving |
| Textured sprites (Oct 20) | `Texture2D` (`ImageSpecification` + `TextureProperties`, VMA, `LoadFromFile` shares by file), `SpriteRendererComponent::Texture` saved as a path, inspector texture field (pick or drop from the Project window), 32 texture slots per draw call with a new draw when they run out, texture stats; white texture made in code |
| Cameras | `Camera` (clip space handled once: `*_ZO` depth, Y flip), `SceneCamera` + `CameraComponent` (saved, primary camera), `EditorCamera` (orbit, pan, zoom, 2D mode) |
| Scene | `OnUpdateRuntime` / `OnUpdateEditor` / `OnViewportResize`, `GetPrimaryCameraEntity`, `Scene::Copy` with `CopyableComponents` |
| Rendering | `RenderView` (several offscreen views per frame, each with its own camera), `Renderer2D::BeginScene(view, ...)` / `EndScene`, views instead of an owning group |
| Editor | Separate **Editor** and **Game** windows; **Play / Pause / Step / Stop** in the top bar; typed input fields in the inspector; **Console** window with the engine and client log |
| Scripts | `ScriptRegistry`: scripts saved by name, several per entity, added and removed in the inspector; example scripts Spin and Bob |
| Docs | [Components](Components) page; `docs/` and the mirrored pages updated |
| Editor settings | **View > Editor Settings**: theme (Hydro, Dark, Light, Classic), sizes, colours and font scale, saved to `EditorSettings.yaml` (Oxygen only) |
| Editor look (Oct 19) | The Hydro theme family (Hydro, Abyss, Glacier) built from one accent colour; Open Sans fonts (`ImGuiLayerSpecification`); the menu-bar droplet and waterline; icon play controls; play-mode tint. Editor Settings got pages for play mode, the editor camera (`EditorCameraSettings`), the console, startup (reopen last project/scene) and autosave |
| Tooling (Oct 19) | `.clang-format`, `.editorconfig`, `.gitattributes`, `/W4` with vendored code excluded, `FatalWarnings` switch; GCC warnings fixed. The agreed architecture changes are A1–A12 below |

## Scene

| ID | Item | Status |
| --- | --- | --- |
| S1 | `DestroyEntity`, `DuplicateEntity`, `GetEntityByUUID`; make the registry private and expose `View<Ts...>()` | Partly (Oct 2026): `DuplicateEntity` and `GetEntityByUUID` are done. Left: the private registry with `View<Ts...>()` ([#42](https://github.com/joelnl74/Hydro/issues/42)) |
| S2 | `OnUpdateRuntime(dt)` / `OnUpdateEditor(dt, camera)` / `OnViewportResize`; render camera from a primary `CameraComponent` | Done (Oct 18, 2026): `Scene::OnUpdateRuntime(dt)` (scripts + engine systems), `OnUpdateEditor(dt)` (engine systems only), `OnViewportResize`, `GetPrimaryCameraEntity`. Render submission stays in `SceneRenderer`, so the editor camera goes to `SceneRenderer::RenderEditor(camera)` and `RenderRuntime()` draws through the primary `CameraComponent` |
| S3 | Hierarchy: `RelationshipComponent` + world-transform propagation with a dirty flag; real tree and properties panel in the editor | Partly (Oct 29, 2026), H1a + H1b of the [Hierarchy and UI plan](Hierarchy-and-UI-Plan): `RelationshipComponent`, the entity list kept in depth-first order (`SceneHierarchy`), `SetParent` / `MoveEntity` keeping world positions, subtree destroy and duplicate, load repair, validation; `WorldTransformComponent` resolved every frame without a dirty flag (the plan replaces the dirty flag), `Get/SetWorldTransform`; H2: rendering, lights, particles, 2D and 3D physics and the gizmo use world transforms, so children follow their parent. H3: the Hierarchy window is a tree (fold, drag to reparent / reorder, create child, unparent) and prefabs keep their children. Left: lamps and lanterns in the test bed (H4). [Missing features](Missing-Features) MF10: #95 |
| S4 | Serialization of Tag, ID, Transform, Sprite, Camera | Done: scenes (`.hyscene`) and prefabs (`.hyprefab`) as YAML, including `CameraComponent` |
| S5 | Play mode: copy the editor scene into a runtime scene on Play and discard it on Stop | Done (Oct 18, 2026): `Scene::Copy`; Oxygen's Play / Pause / Step / Stop in the top bar; separate Editor (editor camera) and Game (primary camera) windows |

## ECS

| ID | Item | Status |
| --- | --- | --- |
| E1 | Scripts as data: `ScriptableEntity` + `NativeScriptComponent` holding factories and heap instances | Done (PR #27) |
| E2 | Upgrade EnTT (`all_of`/`any_of`, `view`, construction/destruction signals) | Open |
| E3 | Views instead of owning groups (`SceneRenderer::RenderScene`) | Done (Oct 18, 2026): `SceneRenderer` submits sprites from a view |
| E4 | Components: `CameraComponent`, textured sprites, `MeshComponent`, cached world matrix; one component type list for serialization, editor and scene copy | Partly: `CameraComponent`; textured sprites (Oct 20, 2026; by path until AS3); `CopyableComponents` is the list `Scene::Copy` uses (Oct 18, 2026). Serialization and the editor don't use it yet; the component registry (A6) replaces it |
| E5 | Ordered systems: scripts → physics → transform propagation → render submission | Done (Oct 2026): `SystemContext` and numbered stages in `Scene::OnUpdateRuntime`: scripts, physics, sprite animation, transforms. There is no registered scheduler; applications can't add stages yet. See [Scene, ECS and systems](Scene-and-ECS) |
| E6 | Safe handles: `Entity` asserts the handle is valid and the component exists | Done (Oct 2026): asserts, `IsValid()`, const overloads of `GetComponent` / `HasComponent` |
| E7 | User scripts: `ScriptRegistry` (save scripts by name, add them in the editor), then a game module DLL with script reload, then script fields in the inspector (see [Components](Components#where-scripts-go-next)) | Partly: `ScriptRegistry` done (Oct 18, 2026); script fields V1 done (Oct 28, 2026: `HY_SCRIPT` / `HY_PROPERTY`, [#96](https://github.com/joelnl74/Hydro/issues/96)); game module DLL open See [Missing features](Missing-Features) MF11: #96 Hook list: [Scriptable entity](Scriptable-Entity). |

## Editor (Oxygen)

| ID | Item | Status |
| --- | --- | --- |
| ED1 | Click-to-select in the Editor window (needs the entity-ID attachment, R4) | Open |
| ED2 | Transform gizmo (ImGuizmo) for translate / rotate / scale | Done (Oct 27, 2026): ImGuizmo vendored in `Hydro/vendor/ImGuizmo`, compiled into Oxygen only. W / E / R / Q and **Move / Rotate / Scale** in the Editor window's menu bar, T or **Local / World**, Ctrl snaps (steps in Editor Settings > Editor Camera). Edit mode only, one entity, no undo yet (ED4) |
| ED3 | Duplicate (Ctrl+D), focus on selection (F), keyboard shortcuts for Play / Stop | Partly: focus on selection and hierarchy search are done. Ctrl+D and the Play / Stop shortcuts are not confirmed; check the editor |
| ED4 | Undo / redo (command stack for inspector edits, create/delete) | Open |
| ED5 | Editor and Game windows, play controls, Console, typed inspector fields, script UI | Done (Oct 18, 2026) |
| ED6 | Project window: thumbnails for textures, create/rename/delete assets | Partly: browse, open scenes, drag prefabs, images and `.hyanim`, delete; image thumbnails (small copies cached in `.hydro/thumbnails`, Oct 24, 2026); the window lists the registry; prefab and `.hyanim` tiles show the first animation frame; inspect / open images and `.hyanim`; Create Sprite Animation |
| ED7 | Editor look and preferences: themes, fonts, play-mode tint, camera/console/startup/autosave settings | Done (Oct 19, 2026). Next: icon font for buttons and the hierarchy, recent-projects list, keyboard shortcut settings, runtime font rebuild (needs the ImGui upgrade) |

## Rendering

| ID | Item | Status |
| --- | --- | --- |
| R1 | Per-frame resources (command buffer, fence, semaphores, vertex buffers, UBO, colour target) | Done (PR #26, PR #27) |
| R2 | One command buffer per frame: offscreen pass → swapchain pass with ImGui → present | Done (PR #27) |
| R3 | Dynamic rendering and synchronization2 (Vulkan 1.3); depth attachment | Open. Easier now that every resource frees itself (A3); see RA1 **Decided (Oct 25, 2026): Vulkan 1.3, Windows only.** Planned in the [3D renderer MVP plan](Renderer-3D-MVP-Plan) (M0 #114, M1 #115) |
| R4 | Framebuffer abstraction with a spec and `Resize()`; entity-ID attachment for click-to-select | Partly: `RenderView` (spec, `SetSize`), several per frame (Oct 18, 2026). No depth or entity-ID attachment; `VulkanRenderPass` is one colour image. Replaced by `RenderTarget` (RA1) Planned: `RenderTarget` with depth and the entity-ID attachment, [3D renderer MVP plan](Renderer-3D-MVP-Plan) M1 (#115) |
| R5 | Renderer2D: `BeginScene(camera)`, sprites, lines, circles, texture slots, alpha blending, stats | Partly: unlimited batching and stats (PR #26), alpha blending, clear colour and wireframe from `RendererSettings`, `BeginScene(view, camera)` / `EndScene` into `RenderView`s (Oct 18, 2026); texture slots with texture flushes, `DrawQuad(transform, texture, tiling, tint)` (Oct 20, 2026); sprite sort order (`SpriteRendererComponent::SortOrder`, then Z, sorted in `SceneRenderer`). Lines, circles and rects are done (D2) |
| R6 | Honour every `PipelineSpecification` field; pipeline cache; layouts from SPIR-V reflection; runtime shader compilation with shaderc | Partly: every field is applied, shaders compile at runtime with shaderc and hot reload. No pipeline cache or reflection yet (RA2) |
| R7 | Growing per-frame descriptor allocator; set 0 = per-frame data, set 1 = material | Open (RA3) Planned: persistent and per-frame allocators, [3D renderer MVP plan](Renderer-3D-MVP-Plan) M2 (#117) |
| R8 | `SceneCamera` and `EditorCamera`; depth range and Y flip handled once, in the camera | Done (Oct 18, 2026) |
| R9 | 3D path: mesh asset, `MeshComponent`, depth testing, an unlit then a basic lit shader | Done (Oct 26, 2026): shared depth, `Mesh`, built-in shapes, `MeshComponent`, the Standard material and `.hymat` assets, glTF import ([3D renderer MVP plan](Renderer-3D-MVP-Plan) S1, M4, M4b, M5; #116, #119, #120) |
| R10 | GPU debugging: debug messenger, object names, pass labels, timestamps | Partly: messenger (PR #27) and 2D-pass timestamps (PR #26). See RA12 |
| R11 | **Materials**: `Material` asset (shader + parameter block + textures) and material instances; set 1 per material; sprites can take a material too (custom 2D shaders, 2D lighting) | Open (needs AS1, RA3) See [Missing features](Missing-Features) MF15: #100 |
| R12 | **PBR**: metallic-roughness (glTF's model), Cook-Torrance GGX, normal, occlusion and emissive maps, linear workflow on an HDR target | Open (needs R11, R16) |
| R13 | **Lights**: `DirectionalLightComponent` (the **main light**: one per scene drives the sun, shadows and sky), `PointLightComponent`, `SpotLightComponent`; lights in a storage buffer; forward first, clustered (Forward+) when light counts grow | Partly (Oct 26, 2026): `DirectionalLightComponent` (main light), point and spot lights (`Light2DComponent`) in a forward pass, up to 64 per view in a storage buffer ([3D renderer MVP plan](Renderer-3D-MVP-Plan) M6, #121). Left: clustered culling when light counts grow |
| R14 | **Shadows**: cascaded shadow maps for the main light, spot-light shadow maps, point-light cube shadows; PCF filtering; shadow settings per light | Partly (Oct 26, 2026): one shadow map for the main light, texel-snapped, soft (PCF) or hard; meshes and cut-out sprites cast, sprites as drawn or facing the sun ([#130](https://github.com/joelnl74/Hydro/issues/130), [Architecture](Architecture#sun-shadows)). Left: cascades, spot and point shadows |
| R15 | **Cube maps and environment**: `TextureCube` (six faces, or an equirectangular HDR converted with a compute shader), skybox, image-based lighting (irradiance map, prefiltered specular, BRDF LUT), reflection probes later | Open (`TextureType::TextureCube` and `ImageSpecification::Layers` exist; `VulkanImage` makes 2D images only) |
| R16 | **HDR and post-processing**: `RGBA16F` scene target, exposure, tonemapping (ACES or AgX), bloom, colour grading LUT, FXAA/SMAA (TAA later), vignette; a post-process stack on the camera | Planned: [Post-processing plan](Post-Processing-Plan): HDR, exposure, PBR Neutral (not ACES/AgX), bloom, emissive sprites, per-scene looks and render profiles instead of a camera component (#131, #102, #132, #133, #134); depth of field #135 (written Oct 31, 2026: plan P6, needs the editor check), grading and LUT #137. FXAA/SMAA, vignette later |
| R17 | **Texture quality**: mipmaps (`TextureProperties::GenerateMips`, blit chain), anisotropic filtering, compressed textures (BC7/BC5 through KTX2, cooked) | Open (`GenerateMips` exists but isn't applied) |
| R18 | **Culling and instancing**: frustum culling per view, instanced mesh draws, LOD selection later; GPU-driven culling much later | Open |
| R19 | **Debug and editor rendering**: line renderer for 3D, wire boxes and spheres, an infinite editor grid, light and camera icons, selection outline | Open (needs D2 lines) |
| R20 | **Skinned meshes**: joint indices and weights in the vertex layout, bone matrices in a storage buffer, skinning in the vertex shader | Open (with AN3, AN4) |
| R21 | **Occlusion fade**: `OccluderComponent` marks foreground meshes and sprites (torii roof, tree canopy, house wall); a camera-to-player test fades them, with a screen-door dither for meshes and alpha for sprites; needs no physics | Open: [World collision plan](World-Collision-Plan#steps) WC5 |

### Tasks

**Foundation (R3, R4, R7; details in [Render pipeline abstraction](#render-pipeline-abstraction-vulkan))**
- [ ] Decide on Vulkan 1.3; enable `dynamicRendering` and `synchronization2` through a feature chain in `VulkanDevice` (RA10)
- [ ] `RenderTarget` from a `RenderTargetSpecification` (colour formats, depth format, entity-ID `R32_SINT`), one set of images per frame in flight, `Resize`; `RenderView` owns one
- [ ] Pipelines take attachment formats instead of a `VkRenderPass`
- [ ] Depth attachment on scene views; 2D keeps depth test off, 3D turns it on
- [ ] Entity-ID attachment written by the quad shader; `RenderView::ReadEntityID(x, y)` (copy one pixel to a host buffer, read a frame later) for ED1

**3D path (R9, R11–R13)**
- [ ] `Mesh` asset (vertex + index buffers in GPU memory, sub-meshes with a material each), imported from glTF (AS6)
- [ ] `MeshComponent { AssetHandle Mesh; std::vector<AssetHandle> Materials; }` + submission in `SceneRenderer` (opaque front to back, transparent back to front)
- [ ] `Renderer3D::BeginScene(view, camera)` / `DrawMesh(mesh, material, transform)` / `EndScene`, recorded in the same view as 2D (3D first, 2D on top, or sorted by layer)
- [ ] Push constants for the object transform (RA2); camera in set 0
- [ ] `Material` asset: shader handle, parameters (`std::vector<std::byte>` laid out from reflection), texture handles; `MaterialInstance` overrides; default material
- [ ] `DirectionalLightComponent { Color, Intensity, IsMainLight }`; `Scene::GetMainLight()` picks the flagged one, else the first
- [ ] `SceneEnvironment` (per scene, saved): skybox, ambient colour/intensity, fog
- [ ] Lambert/Blinn-Phong shader first, then PBR (R12)

**PBR, environment and post (R12, R15, R16)**
- [ ] PBR shader following [LearnOpenGL PBR](https://learnopengl.com/PBR/Theory) and [Filament's material model](https://google.github.io/filament/Filament.html); test with the [glTF sample models](https://github.com/KhronosGroup/glTF-Sample-Assets)
- [ ] Scene target `RGBA16F`; tonemap pass to the view's `SRGB` image ([ACES fit](https://knarkowicz.wordpress.com/2016/01/06/aces-filmic-tone-mapping-curve/) or AgX)
- [ ] `TextureCube` (6 layers, `VK_IMAGE_VIEW_TYPE_CUBE`); equirect HDR → cube in a compute shader (needs RA14)
- [ ] Skybox pass; IBL: irradiance convolution, prefiltered environment mips, BRDF LUT ([LearnOpenGL IBL](https://learnopengl.com/PBR/IBL/Diffuse-irradiance), Sascha Willems' `pbribl` sample)
- [ ] Bloom ([physically based bloom](https://learnopengl.com/Guest-Articles/2022/Phys.-Based-Bloom)), FXAA, colour grading; `PostProcessComponent` on the camera

**Lights and shadows (R13, R14)**
- [ ] `PointLightComponent { Color, Intensity, Radius }`, `SpotLightComponent { Color, Intensity, Range, InnerAngle, OuterAngle }`; packed into a per-frame storage buffer (RA4)
- [ ] Light limit and stats; later clustered light culling ([clustered shading](https://www.aortiz.me/2018/12/21/CG.html))
- [ ] Shadow pass per light as frame graph passes (RA6): [cascaded shadow maps](https://learnopengl.com/Guest-Articles/2021/CSM) for the main light, single maps for spots, cube maps for points; PCF

**Quality and debug (R17–R19)**
- [ ] Mip generation with `vkCmdBlitImage` at upload; `samplerAnisotropy` from capabilities
- [ ] Frustum culling of meshes per view; instancing for repeated meshes
- [ ] Debug line batch for 3D (shared with D2 lines); [infinite grid shader](https://bgolus.medium.com/the-best-darn-grid-shader-yet-727f9278b9d8) in the Editor window

**Docs and links:** [vkguide.dev](https://vkguide.dev) (modern Vulkan 1.3 engine guide: dynamic rendering, descriptor allocators, GPU-driven), [Sascha Willems' Vulkan samples](https://github.com/SaschaWillems/Vulkan) (`pbr`, `pbribl`, `shadowmappingcascade`, `deferred`), [Khronos Vulkan Samples](https://github.com/KhronosGroup/Vulkan-Samples), [glTF 2.0 spec](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html).

## Render pipeline abstraction (Vulkan)

From a pass over `Platform/Vulkan` and `Renderer/` on October 20, 2026, after RAII. What works well and stays: resources are RAII through the deletion queue, specs describe creation ([Resource creation](Resource-Creation)), per-frame resources are explicit, one command buffer per frame. What will get in the way of 3D, 2D lighting and post-processing:

- **The frame is hard-coded.** `Renderer::RenderFrame` calls `Renderer2D::Render`, then the swapchain pass. 3D, shadows, a lighting pass or post need passes that read each other's images, with barriers and layout changes between them; today each `VulkanRenderPass` sets those up for its one fixed case.
- **Render targets are colour-only.** `VulkanRenderPass` holds one colour image per frame in flight, with a fixed format and no depth, and pipelines must be built against a `VkRenderPass`, which is why `Renderer2D` keeps a 1×1 compatibility render pass.
- **`Renderer2D` does too much** (≈35 KB): batching, the `RenderView` implementation, ImGui texture registration (`imgui_impl_vulkan.h`), shader hot reload and pipeline rebuilds. A 3D renderer would have to copy or reach into it.
- **Descriptors are hand-built per object.** Each `VulkanDescriptorBuilder` owns a pool, a layout and one set per frame; the texture array is fixed at 32, so the shader picks a texture with a `switch`. Layouts are written in C++, not read from the shaders.
- **Buffers are three classes with one memory type.** Vertex, index and uniform buffers are separate host-visible classes; there are no storage buffers (needed for lights, instances, bones), no GPU-only buffers with staging, no push constants.
- **Uploads block.** `VulkanDevice::SubmitImmediate` submits and waits for each one-off upload. Since Oct 20, 2026 it waits on its own fence, so the GPU keeps working on the frames in flight, but the CPU still stalls while a texture uploads.
- **Vulkan leaks out.** `Renderer.h` and `Renderer2D.h` include `vulkan.h` (`VkCommandBuffer` in the present callback, `VkDescriptorSet` from `Renderer2D::GetImGuiTexture`). `RenderView.h` is clean since M1c (Oct 25, 2026).
- **One sampler per image.** `VulkanImage` creates its own sampler; images can't be 3D, arrays or cubes yet.

| ID | Item | Status |
| --- | --- | --- |
| RA1 | **Render targets**: `RenderTarget` (spec: colour attachments with formats, optional depth, optional entity ID, size, per-frame images, `Resize`) replacing `VulkanRenderPass`; with dynamic rendering (R3) no `VkRenderPass`/`VkFramebuffer` objects and no compatibility pass | Open Planned: [3D renderer MVP plan](Renderer-3D-MVP-Plan) M1a (#115) |
| RA2 | **Pipelines**: built from attachment formats; a `VkPipelineCache` saved next to the executable; layouts from [SPIRV-Reflect](https://github.com/KhronosGroup/SPIRV-Reflect) (sets, bindings, push constants); push constants in `PipelineSpecification`; a compute pipeline | Open Planned (formats, push constants, a pipeline cache keyed by attachment layout; no SPIRV-Reflect yet): [3D renderer MVP plan](Renderer-3D-MVP-Plan) M1b (#115) |
| RA3 | **Descriptors**: a layout cache (same bindings → same layout), a growing per-frame descriptor allocator reset each frame (R7), a set-frequency convention (0 frame/camera, 1 material, 2 object). Later **bindless** textures ([descriptor indexing](https://docs.vulkan.org/samples/latest/samples/extensions/descriptor_indexing/README.html), core in 1.2): one big texture array, removes the 32-slot `switch` and texture flushes | Open Planned: [3D renderer MVP plan](Renderer-3D-MVP-Plan) M2 (#117) |
| RA4 | **Buffers**: one `VulkanBuffer` with a usage (vertex, index, uniform, storage, staging) and memory (GPU-only, or host-visible persistently mapped through VMA, [#34](https://github.com/joelnl74/Hydro/issues/34)); a per-frame linear upload buffer for dynamic data (C6) | Open Planned: [3D renderer MVP plan](Renderer-3D-MVP-Plan) M2 (#117) |
| RA5 | **Uploads**: an upload context that batches copies into one submit per frame (staging ring, fence or timeline semaphore), so textures and meshes upload without waiting; a transfer queue later; the base for async asset loading (AS8) | Open |
| RA6 | **Frame graph**: passes declare the images and buffers they read and write; the graph orders them, inserts synchronization2 barriers and layout transitions, and creates transient targets. Start small: an ordered list of passes with declared inputs/outputs ([FrameGraph, GDC 2017](https://www.gdcvault.com/play/1024612/FrameGraph-Extensible-Rendering-Architecture-in), [render graphs and Vulkan](https://themaister.net/blog/2017/08/15/render-graphs-and-vulkan-a-deep-dive/)) | Open Planned in steps (see the [3D renderer MVP plan](Renderer-3D-MVP-Plan#render-features-and-presets), render graph roadmap): **v1** fixed stages, passes declare reads and writes (checked only), in M1c (#115); **v2** dependency-aware (ordering from reads/writes, automatic barriers, temporary images, culling) with shadows (R14), before post; **v3** memory aliasing, async compute, multithreaded recording (RA13) when needed |
| RA7 | **Split `Renderer2D`**: `RenderView` implementation into `Renderer` (views shared by 2D and 3D), `ShaderLibrary` (named shaders, hot reload for all of them, engine shader folder: A8), ImGui texture registration into `ImGuiLayer` (removes `imgui_impl_vulkan.h` from `Renderer2D`, A7) | Open Planned (the `RenderView` part): [3D renderer MVP plan](Renderer-3D-MVP-Plan) M1c (#115) |
| RA8 | **No Vulkan in `Renderer/` headers** (A7): engine-facing `RenderTarget`, `Shader`, `Pipeline`, `Buffer`, `Texture2D`/`TextureCube` types with their Vulkan data in `Platform/Vulkan` (as `Texture2DData` does); `RenderView::GetImGuiTexture()` returns `ImTextureID`; the present callback gets an opaque command list | Open |
| RA9 | **No static Vulkan handles**: instance and device passed through `VulkanRendererContext&` instead of statics ([#50](https://github.com/joelnl74/Hydro/issues/50)); `VulkanDevice` and `VulkanSwapChain` move to `Init`/`Shutdown` | Partly (Oct 20, 2026): the instance and device are members of `VulkanRendererContext`, reached with `Renderer::GetVulkanDevice()` and `Renderer::GetRendererContext()` ([#50](https://github.com/joelnl74/Hydro/issues/50)). Left: `VulkanDevice` and `VulkanSwapChain` to `Init`/`Shutdown` |
| RA10 | **Device features and capabilities**: one feature chain (dynamic rendering, synchronization2, timeline semaphores, descriptor indexing, `samplerAnisotropy`, `fillModeNonSolid`, `wideLines`), required vs optional, reported in `RendererCapabilities` | Partly: `RendererCapabilities` has wireframe and wide lines Planned: [3D renderer MVP plan](Renderer-3D-MVP-Plan) M0 (#114) |
| RA11 | **Images and samplers**: `VulkanImage` for 2D, arrays, cubes and 3D (`Layers`, `TextureType`), mips; a sampler cache keyed by `TextureProperties` | Open |
| RA12 | **Debugging**: `DebugName` in every spec → `vkSetDebugUtilsObjectNameEXT`; `vkCmdBeginDebugUtilsLabelEXT` per pass; GPU timestamps per pass in Stats (C5); optional [RenderDoc in-app API](https://renderdoc.org/docs/in_application_api.html) capture key | Partly: messenger, 2D timestamp + light/shadow/composite timestamps |
| RA13 | **Multithreaded recording**: secondary command buffers (or one command pool per thread) per pass, recorded on the `JobScheduler` (C3) | Open (later) |
| RA14 | **Shaders**: compute stage (`ShaderType` is vertex/fragment only), `#define` permutations, a shader cache of compiled SPIR-V keyed by source hash; precompiled `.spv` in `Dist` (RT7) | Partly: shaderc at runtime, `#include`, hot reload of the quad shader |

### Tasks

Suggested order: RA10 → RA1 + RA2 (with R3) → RA3 → RA4 + RA5 → RA7 + RA8 → RA6 (before shadows and post) → the rest when needed. Since Oct 25, 2026 the 3D renderer MVP plan does a fixed-stage RenderGraph v1 together with RA7 (M1c); RA6 proper stays before shadows and post.

- [ ] `VulkanDevice`: feature chain (`VkPhysicalDeviceVulkan13Features` etc.), required/optional lists, fill `RendererCapabilities`
- [ ] `RenderTargetSpecification { Width, Height, std::vector<ImageFormat> ColorFormats, ImageFormat DepthFormat, bool EntityID, std::string DebugName }`; `RenderTarget` with `Begin(cmd, frame, clear)` / `End` via `vkCmdBeginRendering`, layout transitions with `vkCmdPipelineBarrier2`
- [ ] `PipelineSpecification`: `ColorFormats`, `DepthFormat` instead of `RenderPass`; `PushConstants` ranges; delete `Renderer2D`'s compatibility pass
- [ ] `VulkanSwapChain` presents with dynamic rendering too (no present render pass, no framebuffers)
- [ ] `DescriptorLayoutCache` and `DescriptorAllocator` (pools of growing size, reset per frame in flight); `VulkanDescriptorBuilder` uses both
- [ ] `VulkanBuffer { Usage, Memory, Size }` replacing the three buffer classes; storage buffers; persistent mapping
- [ ] `UploadContext`: staging ring, records copies, one submit per frame, signals when done; `VulkanImage`/`Mesh` uploads go through it
- [ ] Move `RenderView` out of `Renderer2D.cpp`; `Renderer2D` and `Renderer3D` both record into a view
- [ ] `ShaderLibrary::Load(name, spec)` / `Get(name)`; engine shaders from an engine resources folder (A8); every loaded shader watched for hot reload. Partly (Oct 25, 2026, 3D renderer MVP M4a): `VulkanShaderLibrary` with `Load` / `Get` / `ReloadChanged`, every Renderer2D shader on it; the engine shader folder (A8) is still open
- [ ] `ImGuiLayer::RegisterImage(...)` → `ImTextureID`; `Renderer2D` stops including `imgui_impl_vulkan.h`
- [ ] Frame graph v1: `RenderGraph::AddPass(name, setup, execute)`; reads/writes; barrier generation; transient targets; dump to the log or an editor window
- [ ] `VulkanImage`: cube and array images, mip chain; `SamplerCache`
- [ ] Debug names and labels everywhere; timestamps per pass

## 2D

Sprites with textures, sort order and alpha blending work (R5). This section is everything else a 2D game and its workflow need. Asset-backed items (sheets, atlases, animations, tile palettes) need the asset system (AS1–AS3) first.

| ID | Item | Status |
| --- | --- | --- |
| D1 | **2D lighting**: `Light2DComponent` (global, point, spot, freeform), normal maps on sprites, a light pass into an accumulation target multiplied over the scene, shadow casters (`ShadowCaster2DComponent`), light layers | Partly (Oct 24, 2026): global and point `Light2DComponent`, a light buffer pass multiplied over the view, smooth or banded falloff (`RendererSettings`), blob shadows (`Shadow2DComponent`), hot-reloaded `light.frag` / `shadow.frag`. Not yet built with MSVC or run on a GPU. Left: spot and freeform lights, normal maps, unlit/emissive layers, real shadow casters, half-resolution buffer (the rest needs RA1, RA6, R11) See [Missing features](Missing-Features) MF2, MF3, MF18: shadow casters #88, spot/offset/cookie #89, normal maps #103 |
| D2 | **Shapes**: lines, circles (SDF quad: fill, thickness, fade), rectangle outlines, rounded rectangles, polygons; `CircleRendererComponent`, `LineRendererComponent`; `Renderer2D::DrawLine/DrawCircle/DrawRect`; also used for debug draw | Done: `DrawLine`, circles and rects in `Renderer2D` (used for the collider overlay). `CircleRendererComponent` and `LineRendererComponent` don't exist yet |
| D3 | **Sprite sheets and texture atlases**: a `Sprite` asset is a texture + UV rect + pivot + pixels-per-unit; grid and alpha-based slicing; an atlas packer at import/cook time (many sprites → one texture, fewer texture flushes) | Partly (Oct 23, 2026): sprite mode `Multiple` on `Texture2D` (import config in `<image>.hymeta`: named `SpriteRegion`s with pivot, pixels per unit, colour key), `SpriteSlicer` grid + auto-detected grid, `Renderer2D::DrawQuad(transform, texture, TextureRect)`, `SpriteRendererComponent::SpriteIndex` + flip. Left: handles (AS1–AS4), the atlas packer See [Missing features](Missing-Features) MF7: #85 |
| D4 | **Sprite settings editor**: a Sprite Editor window: slice a sheet (grid / automatic), name sprites, set pivots and nine-slice borders, edit the physics outline | Partly (Oct 23, 2026): `SpriteEditorWindow` slices (grid, detect grid, manual), row names, per-sprite name / rect / pivot. Left: nine-slice borders, physics outline, dragging rectangles on the image |
| D5 | **Texture settings editor**: texture import settings in the inspector: filter (nearest for pixel art), wrap, sRGB, mipmaps, max size, compression, pixels-per-unit, sprite mode (single / multiple); **Apply** re-imports | Mostly (Oct 23, 2026): `TextureImportPanel` in the inspector (sprite mode, pixels per unit, filter, wrap, colour space, colour key; Apply re-imports into the open scenes). Left: mipmaps, max size, compression |
| D6 | **2D animations**: `SpriteAnimation` asset (frames, per-frame duration, loop / once / ping-pong, events), `SpriteAnimatorComponent` (clip, speed, playing), a system in `OnUpdateRuntime`; preview in the editor | Mostly (Oct 23, 2026): `SpriteAnimationSet` (`.hyanim`: named clips, per-frame duration, Once / Loop / PingPong, FlipX, events saved), `SpriteAnimatorComponent`, `UpdateSpriteAnimations` after scripts, `SpriteAnimator::Play/Stop/Pause/Resume/IsPlaying`, inspector section; Oxygen's `VillagerWalkScript` + `Villagers.hyscene`. Playback grouped as `SpriteAnimatorState` (Oct 25, 2026; reset when the game starts, read through `SpriteAnimator`). Animation window (`SpriteAnimationWindow`: clips, frames, durations, loop, flip, events, preview, sprite picker; saving reloads animators). Left: delivering events (AN6) See [Missing features](Missing-Features) MF22: #77, #78 |
| D7 | **2D animation engine setup**: one animation core shared with 3D (AN1): clips with tracks, an `Animator` with a state machine (states, transitions, parameters: bool, float, int, trigger), property tracks (any component field: colour, position, scale), events to scripts | Open (with AN1, AN5) See [Missing features](Missing-Features) MF22: #78 |
| D8 | **Tilemaps**: `Tileset`/tile palette asset, `TilemapComponent` (grid, chunks of tiles, batched draw), tile painting in the Editor window (brush, fill, erase, picker), rule tiles for autotiling, tilemap colliders (Box2D chain shapes) | Open See [Missing features](Missing-Features) MF6: #92 |
| D9 | **Sorting layers**: named sorting layers in project settings + order in layer (today: `SortOrder` + Z); Y-sorting for top-down games | Partly: `SortOrder`; `YSortScript` sorts a moving sprite by its Y (Oct 24, 2026), a built-in per-layer option is left See [Missing features](Missing-Features) MF5: #91 |
| D10 | **Pixel-perfect rendering**: pixels-per-unit, integer scaling of a low-resolution target, snapping, nearest filtering, letterboxing | Open (needs D5, RT2) |
| D11 | **2D camera tools**: follow with dead zone and smoothing, bounds, screen shake, parallax layers | Open See [Missing features](Missing-Features) MF12: #97 |
| D12 | **2D particles**: emitter component, CPU first through `Renderer2D` (C11), texture-sheet animation, additive blending (`BlendMode::Additive` exists) | Open See [Missing features](Missing-Features) MF16: #101 Expanded into [Particles and VFX](#particles-and-vfx) (V1–V12). |
| D13 | **Nine-slice sprites**: borders from D4, drawn as nine quads; used by sprites and UI images (U4) | Open |
| D14 | **2D skeletal animation** (later): bones and skinned sprites, or the [Spine runtime](https://esotericsoftware.com/spine-runtimes) (needs a Spine licence for users) | Open (later) |
| D15 | **2D editor workflow**: the editor camera's 2D mode with a grid and snapping, drag a sprite from the Project window to create an entity, a rect tool for size and pivot, sprite thumbnails, alt-drag to duplicate | Partly: 2D camera mode, drop images onto a sprite's texture |
| D16 | **Ground and texture blending**: today every ground texture is a hard-edged rectangle, so plazas, roads and grass meet in visible straight cuts (seen in the `LightingTest` scene). Soft transitions between surfaces: (a) a per-sprite edge fade (alpha mask or feathered border in the shader), (b) terrain painting with a splat map (blend 2–4 tiling textures by a painted weight map), (c) autotile transition tiles from the tilemap (D8 rule tiles: edge, corner and inner-corner variants), plus decals (alpha-blended dirt patches, paths, grass tufts) laid over the ground. Start with (a) and decals: they need only a sprite shader option or a mask texture; (b) and (c) come with tilemaps | Open (needs R11 sprite materials for (a), D8 for (c)) See [Missing features](Missing-Features) MF6: #92 |
| D17 | **Emissive / unlit sprites**: lamp glass, windows and fire must not be darkened by the light buffer. A per-sprite `Emission` value; unlit quads drawn after the composite | Open (MF1, [#87](https://github.com/joelnl74/Hydro/issues/87)) |
| D18 | **Sprite size and pivot**: native size from pixels / PPU, a pivot for Single sprites, per-axis `TilingFactor` | Open (MF8, [#93](https://github.com/joelnl74/Hydro/issues/93)) |
| D19 | **Light animation and time of day**: `LightFlicker2DComponent` and a `TimeOfDay2DComponent` instead of a director script | Open (MF4, [#90](https://github.com/joelnl74/Hydro/issues/90)) |
| D20 | **Waypoint paths**: `WaypointPath2DComponent` and a follower system | Open (MF13, [#98](https://github.com/joelnl74/Hydro/issues/98)) |
| D21 | **Light, shadow and path gizmos** in the Editor window (needs D2) | Open (MF19, [#104](https://github.com/joelnl74/Hydro/issues/104)) |

### Tasks

**Shapes and lines (D2)**
- [ ] Line batch in `Renderer2D` (own vertex buffer and pipeline, `PrimitiveTopology::Lines`), `DrawLine(p0, p1, colour)`, `DrawRect(transform, colour)`
- [ ] Circle batch: quad + SDF fragment shader (`Thickness`, `Fade`), `DrawCircle(transform, colour, thickness, fade)`; [2D SDF functions](https://iquilezles.org/articles/distfunctions2d/) for rounded rects and more shapes
- [ ] `CircleRendererComponent`, `LineRendererComponent`; saving, copy, inspector
- [ ] Use it: physics collider outlines (P7), selection outline, camera bounds in the Editor window

**Sprite sheets, atlases and editors (D3–D5, D13)**
- [ ] Texture import settings in the asset registry (`TextureImportSettings { Filter, Wrap, SRGB, GenerateMips, MaxSize, PixelsPerUnit, SpriteMode }`); inspector page for a selected texture; re-import on Apply
- [ ] `Sprite` asset (texture handle, rect in pixels, pivot, borders); a sheet's sprites as sub-assets of its texture
- [ ] `SpriteRendererComponent` takes a sprite handle (texture + UVs) as well as a plain texture; `Renderer2D::DrawQuad` takes UV min/max
- [ ] Sprite Editor window: grid slicing (cell size, offset, padding), automatic slicing by alpha islands, pivot and border handles, names
- [ ] Atlas packing at cook time (RT8) with [stb_rect_pack](https://github.com/nothings/stb) or a MaxRects packer; sprites remap their UVs
- [ ] Nine-slice drawing for sprites with borders

**Animation (D6, D7)**
- [ ] `SpriteAnimation` asset: list of sprite handles with durations, loop mode, events (frame → name)
- [ ] `SpriteAnimatorComponent { AssetHandle Animation; float Speed; bool PlayOnStart; }` + runtime state (time, frame), not saved
- [ ] Animation system stage after scripts (A5); script API `Play(name)`, `IsPlaying()`, `OnAnimationEvent(name)`
- [ ] Editor: an Animation window to build a clip from selected sprites and preview it
- [ ] Then the shared `Animator` state machine (AN5), with sprite animation as one track type

**Tilemaps (D8)**
- [ ] `Tileset` asset (texture + tile size, per-tile collision and properties); `TilemapComponent` (cell size, chunks of 16×16 tile indices)
- [ ] Batched chunk drawing (one cached vertex buffer per chunk, rebuilt when edited)
- [ ] Tile palette window and paint tools in the Editor window; undo (ED4)
- [ ] Rule tiles (neighbour rules → tile); tilemap collider built from solid tiles as chain shapes (P2)

**Lighting (D1)**
- [x] `Light2DComponent { Type (Point, Global), Color, Intensity, Radius }`, saved, copied on Play, in the inspector (Oct 24, 2026). Left: `InnerAngle` / `OuterAngle` (spot), per-light `Falloff`
- [x] Light pass: each light drawn into a per-view light target (additive), then multiplied over the scene colour; smooth or banded falloff from **Render Settings** (Oct 24, 2026)
- [ ] MSVC build and a validation-layer run of the light, shadow and composite passes
- [ ] Normal-mapped sprites ([normal-mapped 2D lighting](https://github.com/mattdesl/lwjgl-basics/wiki/ShaderLesson6))
- [ ] Unlit layer / emissive sprites (a flag on the sprite, or drawn after the composite); light layers
- [ ] Half-resolution light buffer option; light culling per tile when the light count grows
- [x] Blob shadows: `Shadow2DComponent`, drawn into the light buffer after the lights (Oct 24, 2026)
- [ ] Shadow casters from sprite outlines or colliders ([2D shadows](https://github.com/mattdesl/lwjgl-basics/wiki/2D-Pixel-Perfect-Shadows) or geometry shadows)

**Ground and texture blending (D16)**
- [ ] Soft edges for tiled ground sprites: a feather width on `SpriteRendererComponent` (or an edge mask texture) so a ground quad fades into what is under it; needs a sprite shader option (R11)
- [x] Decal sprites, first pass (Oct 24, 2026): `LightingTest` lays `Decal_GrassFringe` and `Decal_DirtFringe` strips (2 x 1 units, rotated and alternately flipped) along the plaza and road edges. Left: a decal sort layer (D9), rock, puddle and leaf decals, and placing decals with a brush in the editor
- [ ] Splat-map terrain: a `TerrainComponent` with 2–4 tiling layers and a painted weight map, blended in one shader; a paint brush in the Editor window
- [ ] Transition tiles for tilemaps: edge and corner variants chosen by neighbour rules (D8), so grass meets cobble or dirt without a hard cut
- [ ] Make the `LightingTest` scene use it (plaza, roads and grass edges), and a tileable texture that has no visible repeat (a larger variation texture or noise-based tint)

**Camera, layers and workflow (D9–D11, D15)**
- [ ] Sorting layers list in project settings; `SpriteRendererComponent::SortingLayer`; Y-sort option per layer
- [ ] Pixel-perfect camera option: reference resolution, pixels-per-unit, integer upscale with letterbox
- [ ] `CameraFollowComponent` (target, dead zone, damping, bounds) and a shake helper for scripts
- [ ] Editor grid + snapping in 2D mode; drag a texture or sprite into the Editor window to create a sprite entity

## Particles and VFX

Visual effects for a 2D game: particles, sprite and screen effects, and the "juice" around hits and pickups. Alpha-blended particles need nothing new from the renderer: the quad batch, sort order, lit views and `SpriteAnimationSet` frames already exist. Two parts of V4 do need small `Renderer2D` work: `BlendMode::Additive` is only used by the light pass today (the quad pipeline is alpha only), and a lit view multiplies everything by its light buffer, so glowing particles need an unlit path. Effects that need materials or post-processing (V7 part, V8 part) wait for R11 and R16.

**Agreed design (Oct 25, 2026)** — the physics pattern, applied to particles:
- `ParticleEmitter2DComponent` holds settings only; the live particles and playback state are in a per-scene `ParticleSimulation2D` owned by `Scene` ([component state rule](Scene-and-ECS#where-runtime-state-lives-component-state-rule) 3), like `PhysicsWorld2D`.
- `UpdateParticles(Scene&, const SystemContext&)` is stage 5, after Transforms. It also runs while editing, but then only advances the emitters the editor previews.
- Effects are prefab entities (`Vfx::Play` returns the entity; creating entities during a stage is allowed; one-shots destroy themselves after the view loop). Prefabs are loaded and cached by `AssetManager` (by `AssetHandle`, no file read per spawn). No separate non-entity effect path and no particle-specific spawn queue.
- Facades `Particles2D` (emitter control) and `Vfx` (effects), like `Physics2D`. Blend (`Alpha` / `Additive`) and lighting (`Lit` / `Unlit`) are separate settings; glow never depends on point lights.
- The emissive path (after-composite bucket vs. stamping particles into the light buffer) is decided by a spike: a firefly passing behind a roof.

**Order of work** (the IDs stay; this is the order): step 0 docs and the component state rule (done Oct 25, 2026) → step 1 `SpriteAnimatorState` (done Oct 25, 2026) → V1 component (done Oct 25, 2026) → V2 system, alpha only (done Oct 25, 2026; `Particles2D` and code-made battle effects came with it) → prefabs as loaded assets (done Oct 25, 2026) → V5 `Particles2D` / `Vfx` and one-shots (`Vfx::Play` done Oct 25, 2026) → V6 editor preview → V4 premultiplied alpha + additive, then the unlit spike, fireflies and embers, then optional per-emitter lights → V3 curves.

| ID | Item | Status |
| --- | --- | --- |
| V1 | **`ParticleEmitter2DComponent`** (settings only): rate over time and bursts; lifetime, start/end colour and size, speed and angle ranges, gravity, damping, rotation and angular velocity; emitter shape (point, circle, box, cone); world space first (local space when a real effect needs it, with S3); max particles; duration, looping, play on start, seed; texture or sheet sprite, blend, lighting and sort order. Saved, copied on Play, inspector section | Done (Oct 25, 2026): `ParticleEmitter2DComponent` (settings only), saved with defaults and clamping, in `CopyableComponents`, inspector section and **Add Component**. Point / circle / box shapes (a cone is a point with a narrow spread); local space later. Nothing draws until V2 |
| V2 | **Particle simulation**: `UpdateParticles` as stage 5 after Transforms (A5), live state in a per-scene `ParticleSimulation2D` (recycled buffer per emitter, no allocation per frame), drawn in the sprite sort order through a `Renderer2D::DrawQuad(position, size, rotation, ...)` fast path; sprite-sheet animation over a particle's life later; particles, emitters, dropped emissions and CPU time in Stats | Done (Oct 25, 2026): `ParticleSimulation2D` + `UpdateParticles` (stage 5), lit emitters in the sprite sort, unlit ones after the lighting (overlay), fast `DrawQuad`, soft-dot texture, Scene-tab stats; village chimney smoke and torch embers. Left: sprite-sheet animation over a particle's life, culling |
| V3 | **Over-lifetime curves**: size, colour, speed and alpha as small curves or gradients (start/end first), noise or turbulence, collision with a ground plane or the Box2D world later | Open |
| V4 | **Lighting interplay**: an emissive option (particles drawn unlit so fire and sparks stay bright in a dark scene), per-emitter light (a point light that follows the emitter and fades with it), and a light flicker helper for torches (the village's torches are the first user) | Open (needs D1 lit view, done). Overlaps D17 (emissive sprites) and D19 (light flicker and time of day) |
| V5 | **Spawning effects from scripts and prefabs**: an effect is a prefab with emitters (and optionally a light, sound and animation); `Vfx::Play(prefab, position)` / `PlayAttached(prefab, entity)` creates it and destroys it when its emitters have finished (one-shot) or on `Stop`; a pool for repeated effects | Partly (Oct 25, 2026): prefabs load as `Prefab` assets, `PrefabSerializer::Instantiate(scene, prefab)` without reading the file, `Vfx::Play(scene, prefab, position)` (one-shot, returns the entity), `Particles2D` emitter control; the village's crate dust uses it. Left: `PlayAttached`, `Stop`, lights and sounds in effects, a pool, battle effects as prefabs |
| V6 | **Editor**: the emitter previews in the Editor window when selected (play / pause / restart), a **Particle** inspector with curves, a few built-in presets (smoke, sparks, dust, hit, heal, rain, snow, fireflies, fire), live editing during Play | Open |
| V7 | **Screen effects and juice**: camera shake (with decay), screen flash and fade, hit-stop (a short time-scale dip on the scene clock, which also needs a scene time scale), slow motion. Distortion, bloom and vignette need post-processing (R16) | Open (shake and fade can start now; shares D11) |
| V8 | **Sprite effects**: hit flash (tint override on a sprite for N ms), squash and stretch, blink, and floating damage numbers (needs text, U1). Outline, dissolve and palette swap need sprite materials (R11) | Open (the tint override can start now) |
| V9 | **Trails and ribbons**: `TrailRendererComponent` drawing a fading strip behind a moving entity (sword swings, projectiles), plus line-based effects such as lightning from `DrawLine` | Open |
| V10 | **Weather and ambience**: rain, snow, falling leaves, fog layers, wind; screen-space emitters that follow the camera; day/night tint through the global light (the village director already drives lights) | Open (after V1–V2) |
| V11 | **Effect graph (later)**: an editor for modules (spawn, velocity, forces, colour over life) that compiles to the CPU system, then a GPU path | Open (later) |
| V12 | **GPU particles (later)**: compute simulation and indirect draw for 100k+ particles; needs compute pipelines (RA14), storage buffers (RA4) and a frame graph step (RA6) | Open (later) |

### Tasks

**Emitter and system (V1–V3)**
- [x] `ParticleEmitter2DComponent` with defaults (settings only; a preset is just a component value, so no `ParticleEmitterSettings` struct); `EntitySerializer`, `CopyableComponents`, inspector and **Add Component** entries
- [x] `ParticleSimulation2D` (owned by `Scene`, cleared on runtime start and stop) + `UpdateParticles(Scene&, const SystemContext&)` as stage 5: emission accumulators, bursts once per loop, swap-remove dead particles, fixed random seed option; destroys finished one-shots after the view loop
- [x] Draw in the sprite sort (each emitter is one entry, its particles drawn together) through a `DrawQuad` fast path; a soft-dot default texture made in code
- [ ] Additive (V4): premultiplied quad pipeline with a per-vertex additive value, textures premultiplied at import; screenshot check of existing scenes before and after
- [ ] Culling: skip emitters outside every camera's view; caps per emitter and per scene (constants first; a `ParticleSettings` in `ProjectConfig` only if it must be tuned per project)
- [x] Stats: live particles, emitters, reserved slots, dropped particles, update time (Stats window, Scene tab)

**Effects from scripts (V5)**
- [x] Prefabs as loaded assets: `AssetManager` loads `AssetType::Prefab` into a cached template; instantiate from an `AssetHandle` without reading the file
- [ ] (partly done Oct 25, 2026: `Vfx::Play`) `Vfx` facade in the style of `Physics2D`: `Vfx::Play(scene, prefab, position)` returns the new entity, `PlayAttached`, `Stop`; finished one-shots (`DestroyWhenFinished`) destroy themselves; scripts load their effect handles in `OnCreate`
- [x] Emitter control from scripts: `Particles2D::Play/Stop/Burst(entity, count)`, `IsPlaying`, `GetAliveCount` (scripts never write runtime state) (Oct 25, 2026)
- [ ] Use it in the test bed: slime hit sparks and a puff when a slime dies (done in the battle, Oct 25, 2026, made in code until prefabs), torch embers and chimney smoke (done), dust under the player, fireflies in the village at night

**Editor (V6)**
- [ ] Preview while selected in the Editor window, without entering Play: `UpdateParticles` in `OnUpdateEditor` advances only preview instances held by `ParticleSimulation2D`; Play / Pause / Restart / Clear in the inspector; preview never changes saved data
- [ ] Preset menu on the component; **Save as prefab** keeps a tuned effect
- [ ] Gradient and curve widgets (ImGui) for V3

**Juice (V7–V9)**
- [ ] Scene time scale on `SystemContext` (hit-stop, slow motion, pause for dialogue), with scripts able to opt out
- [ ] `CameraShake` helper (trauma-based, [Squirrel Eiserloh's "Juicing your cameras with math"](https://www.youtube.com/watch?v=tu-Qe66AvtY)), fade and flash overlay quads in the Game view
- [ ] `SpriteRendererComponent` tint override with a timer (hit flash) driven by a small system or script helper
- [ ] Trail renderer batch (triangle strip) and a lightning helper

**Later (V11, V12)**
- [ ] Effect graph and GPU simulation once compute pipelines and the frame graph exist

**Links:** [Unity Shuriken particle module list](https://docs.unity3d.com/Manual/ParticleSystemModules.html) and [Godot GPUParticles2D](https://docs.godotengine.org/en/stable/tutorials/2d/particles_2d.html) (the feature sets to compare against), [Game Feel (Swink)](http://www.game-feel.com/) and the talk "Juice it or lose it" for what to prioritise.

## Animation

One animation core for 2D and 3D: clips sample tracks, an animator blends and switches clips, and systems write the results into components. Sprite animation (D6) is the first user; skeletal animation builds on the same clips and animator.

| ID | Item | Status |
| --- | --- | --- |
| AN1 | **Animation core**: `AnimationClip` asset with tracks (float, vec2/3/4, quaternion, sprite frame, event), keyframes with step / linear / cubic interpolation, sampling at a time | Open |
| AN2 | **Property animation and tweens**: tracks that target a component field by name (from the component registry, A6); `Tween` helpers for scripts (move to, fade, scale with easing functions) | Open (needs A6 for property tracks; tweens can start now) |
| AN3 | **Skeleton**: `Skeleton` asset (bone hierarchy, bind pose, inverse bind matrices) and skinned meshes imported from glTF/FBX (AS6); `SkinnedMeshComponent` | Open (needs AS6, R9) |
| AN4 | **Skinning**: joints and weights in the vertex layout, a bone-matrix storage buffer per skinned mesh, skinning in the vertex shader (R20); compute skinning later | Open |
| AN5 | **Animator**: playback, cross-fade, blend trees (1D and 2D, e.g. idle/walk/run), a state machine with parameters and transitions, layers with bone masks, root motion | Open |
| AN6 | **Animation events** to scripts (`OnAnimationEvent(name)`), footstep sounds through audio (AU3) | Open |
| AN7 | **Inverse kinematics** (two-bone, look-at, foot placement), later | Open (later) |
| AN8 | **Editor**: animation preview in the inspector, a timeline/dope-sheet window for clips, a graph editor for animator state machines ([imgui-node-editor](https://github.com/thedmd/imgui-node-editor)) | Open |

### Tasks

**Core (AN1, AN2)**
- [ ] `AnimationClip { Duration, Loop, std::vector<Track> }`, `Track { Target, Type, Keys }`, `Sample(time, out)`; binary in the cooked format (RT8)
- [ ] `Tween` script helpers with [easing functions](https://easings.net) (`EaseInOutQuad`, `EaseOutBack`...)
- [ ] Property tracks resolved through the component registry (A6)

**Skeletal (AN3–AN5)**
- [ ] Import skins and animations from glTF with [fastgltf](https://github.com/spnda/fastgltf) or [cgltf](https://github.com/jkuhlmann/cgltf); FBX with [ufbx](https://github.com/ufbx/ufbx) (AS6)
- [ ] `Skeleton` and joint palette; `SkinnedMeshComponent { Mesh, Skeleton, Materials }`
- [ ] Animation stage after scripts: sample → blend → local poses → model-space matrices → upload to the bone buffer
- [ ] GPU skinning in the vertex shader; bounds for culling
- [ ] Animator state machine shared with 2D (D7): `AnimatorController` asset, `AnimatorComponent`, script API `SetFloat/SetBool/SetTrigger`
- [ ] Consider [ozz-animation](https://github.com/guillaumeblanc/ozz-animation) (MIT; sampling, blending, IK, compression) instead of writing sampling and blending by hand

**Docs and links:** [glTF skins and animations](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#skins), [LearnOpenGL skeletal animation](https://learnopengl.com/Guest-Articles/2020/Skeletal-Animation), [Sascha Willems' `gltfskinning` sample](https://github.com/SaschaWillems/Vulkan).

## Core engine systems

Subsystems follow [Subsystems](Subsystems): explicit `Init` / `Shutdown` called by `Application`, at the positions planned there.

| ID | Item | Status |
| --- | --- | --- |
| C1 | **Input**: action maps (named actions bound to keys, mouse and gamepad buttons, axes), pressed/released this frame, gamepads through GLFW. `Input` becomes a subsystem after `Window` when it gains state | Open (`Input` is a stateless polling facade today) See [Missing features](Missing-Features) MF9: #94 |
| C2 | **Events**: stop propagation on `Handled`, typed `Dispatch<T>`, proper button/codepoint types ([#38](https://github.com/joelnl74/Hydro/issues/38)) | Open |
| C3 | **Jobs**: `JobScheduler` (thread pool + job graph) after `Time`, for asset loading, physics and culling | Open |
| C4 | **File system**: one place for paths (project, assets, engine resources, user data), file watching for every asset (shaders already use `FileWatcher`) | Partly: `Project` paths, `FileWatcher` |
| C5 | **Profiling**: CPU scopes (`HY_PROFILE_SCOPE`) per system and per subsystem, GPU timestamps per pass, shown in Stats; optional Tracy | Partly: `Time` frame phases, 2D-pass GPU time, light/shadow/composite GPU time |
| C6 | **Memory**: frame (linear) allocator for per-frame data, allocation tracking in Stats | Open |
| C7 | **Error handling**: `HY_CORE_VERIFY`, `VK_CHECK_RESULT` asserting in Debug ([#35](https://github.com/joelnl74/Hydro/issues/35)), crash log flush | Partly: `HY_CORE_ASSERT` |
| C8 | **Configuration**: engine/user settings file next to the project (window size, vsync, last project), command-line options | Partly: `.hyproj` with renderer settings |
| C9 | **Runtime application**: see [Runtime](#runtime) | Open |
| C10 | **Animation**: sprite-sheet animation component and system, tweening helpers for scripts | Moved: sprite animation is D6, tweens AN2, the shared core [Animation](#animation) |
| C11 | **Particles**: 2D particle emitter component, CPU first (batched through `Renderer2D`), GPU later | Open (see [Particles and VFX](#particles-and-vfx); GPU particles need compute, RA14) |
| C12 | **Threading (future optimization)**: a render thread next to the main / game thread. The game thread polls events, builds the UI, updates the scene and ends with an extract step that fills a frame packet (views, draw lists, lights, matrices, ImGui draw data); the render thread records, submits and presents the previous frame's packet; workers (C3) take physics, culling, animation, particles and asset decoding. One frame of extra latency. Needs C3 and C5 first; not needed yet (about 3 ms of CPU per frame in release, the rest is vsync) | Open, later ([#166](https://github.com/joelnl74/Hydro/issues/166)) |

### Tasks

**Input (C1)**
- [ ] `InputAction` asset/struct: name, bindings (key, mouse button, gamepad button), axis bindings (two keys or a stick)
- [ ] Per-frame state: `IsPressed`, `WasPressedThisFrame`, `WasReleasedThisFrame`, `GetAxis`
- [ ] Gamepads through `glfwGetGamepadState`; connect/disconnect events
- [ ] Turn `Input` into a subsystem (`Init` after `Window`) once it keeps state; update [Subsystems](Subsystems)
- [ ] Input only reaches the game when the Game window is focused (editor) or always (runtime)

**Events (C2, [#38](https://github.com/joelnl74/Hydro/issues/38))**
- [ ] `Application::OnEvent` stops walking layers when `e.Handled`
- [ ] `EventDispatcher::Dispatch<T>(fn)` helper
- [ ] `MouseButtonEvent` stores `MouseButton`; `KeyTypedEvent` stores a `uint32_t` codepoint

**Jobs (C3)**
- [ ] `JobScheduler` subsystem after `Time`: worker threads, `Submit(fn)`, `Wait(handle)`, a counter-based dependency
- [ ] First users: texture decoding and scene loading off the main thread

**Profiling and errors (C5, C7)**
- [ ] `HY_PROFILE_SCOPE(name)` macro writing into a per-frame list, shown in Stats as a tree
- [ ] GPU timestamps per `RenderView` pass (today: one for all 2D passes)
- [ ] Optional Tracy build switch in premake
- [ ] `HY_CORE_VERIFY`; `VK_CHECK_RESULT` asserts in Debug ([#35](https://github.com/joelnl74/Hydro/issues/35)); flush the log on a crash

**Config (C8)**
- [ ] `EngineConfig` (`hydro.yaml` next to the executable / in the user folder): last project, window size and position, editor layout file
- [ ] Command line: `--project <path>`, `--scene <path>`, `--validation`

**Threading (C12, [#166](https://github.com/joelnl74/Hydro/issues/166))**: later, after C3 and C5
- [ ] Stats window: the fence / acquire wait as its own row ("Wait: GPU / vsync"), out of "Render 2D (CPU)" and "Extra ImGui windows"; "Limited by" based on it
- [ ] `SceneRenderer` split into extract (game thread, writes a frame packet) and draw (render thread, reads only the packet); `Renderer2D` submissions go into the packet
- [ ] Render thread: fence wait, acquire, record, submit, present, platform windows; two packets in flight
- [ ] Resource creation and resizes from the game thread through a command queue the render thread drains; the deletion queue keys on the render thread's frames
- [ ] ImGui draw data copied into the packet; platform windows rendered on the render thread (needs the ImGui upgrade)
- [ ] Captures, picking and GPU timestamps returned one frame later; a single-threaded setting for debugging
- [ ] Workers: Jolt's job system, culling, animation and particles on the `JobScheduler`; multithreaded recording (RA13) when a frame needs it

**Animation and particles (C10, C11)**
- [ ] Sprite animation: see [2D](#2d) (D6) and [Animation](#animation)
- [ ] `ParticleEmitterComponent` (rate, lifetime, start/end colour and size, velocity range) + a CPU particle system drawing through `Renderer2D`

## Runtime

A third project next to `Hydro` and `Oxygen`: the game as players run it. It links the engine and the game's scripts, but no editor code and no ImGui windows.

| ID | Item | Status |
| --- | --- | --- |
| RT1 | `Runtime` project (premake, executable): an `Application` subclass with a `RuntimeLayer` that opens a `.hyproj` (path from the command line or next to the executable), loads its start scene, calls `OnUpdateRuntime` every frame and `SceneRenderer::RenderRuntime` into one `RenderView` | Open See [Missing features](Missing-Features) MF14: #99 |
| RT2 | Present a `RenderView` to the swapchain without ImGui: a full-screen pass in `Renderer` (`Renderer::SetPresentView(view)`) that samples the view's image; the view follows the window size, and `Scene::OnViewportResize` gets the window size | Open See [Missing features](Missing-Features) MF14: #99 |
| RT3 | Window options for the game: title from the project, start size, fullscreen / borderless / windowed, vsync from `RendererSettings`, cursor mode; saved in the project (`ProjectConfig.Runtime`) | Open |
| RT4 | Scripts in the runtime: the same `ScriptRegistry` registration as the editor (the game's scripts in a shared static library, later the game module DLL from E7) | Open |
| RT5 | Scene switching from scripts (`SceneManager::LoadScene("Level2")` style: load by asset handle, swap at the end of the frame) | Partly (Oct 2026): `SceneTransition::Push("Name")` / `Pop()` record a request that the host applies after the frame. Oxygen implements the stack (`EditorLayer::ProcessSceneTransition`); the scene is found by name, not by handle, and the standalone runtime doesn't exist yet |
| RT6 | **Build an executable** from the editor (**File > Build**): copy the runtime executable (renamed to the game), `shaderc_shared.dll` (or precompiled `.spv`), the project file and its assets into an output folder. First version copies source assets; RT8–RT10 replace that with cooked data | Open (needs RT1, RT2) |
| RT7 | Shipping config (`Dist`): no validation layers, no shader hot reload, logs to file only, assets later packed into one archive | Partly: `Dist` turns off validation and hot reload |
| RT8 | **Own runtime asset format** (cooked assets): the editor imports source files (PNG, glTF, FBX, WAV, YAML scenes) and the build writes engine-ready binaries: textures as KTX2 with mips and BC compression, meshes as vertex/index blobs in the engine's layout, animations and skeletons as sampled tracks, scenes and prefabs as binary (or kept YAML at first), shaders as SPIR-V. Each file has a small header (magic, type, version, asset handle). The runtime only reads cooked files, so stb_image, ufbx/fastgltf, yaml-cpp (optionally) and shaderc stay out of `Dist` | Open (needs AS1–AS3) |
| RT9 | **Asset packs**: cooked assets bundled into one or a few `.hypak` files (table of contents: handle → offset, size, compression), [LZ4](https://github.com/lz4/lz4) or [zstd](https://github.com/facebook/zstd) per entry, memory-mapped reads; only assets reachable from the scenes in the build are included | Open (needs RT8) |
| RT10 | **Build settings and pipeline**: a **Build Settings** window (scenes in the build and the start scene, configuration, output folder, game name, icon, window defaults); build steps: validate → cook changed assets (cached by source hash) → pack → copy the runtime and DLLs → write the runtime project file → optionally run the game; a command-line build (`Oxygen --build <project>`) for CI | Open (needs RT6) |

### Tasks

**RT1: the `Runtime` project**
- [ ] `Runtime/premake5.lua` (ConsoleApp in Debug/Release, WindowedApp in Dist), add to the workspace; links `Hydro`
- [ ] `RuntimeApplication : Application` with `RuntimeLayer`; window title from the project
- [ ] `RuntimeLayer::OnAttach`: `Project::Load(path)`, apply `Renderer::SetSettings`, load the start scene with `SceneSerializer`, create one `RenderView`
- [ ] `RuntimeLayer::OnUpdate`: `scene->OnUpdateRuntime(dt)`, then `SceneRenderer::RenderRuntime(view)`
- [ ] `OnDetach`: destroy the scene (scripts get `OnDestroy`), the view, `Project::Close()`
- [ ] Clear error on screen / in the log when the project or start scene is missing

**RT2: present a view without ImGui**
- [ ] `Renderer::SetPresentView(RenderView*)`: in the swapchain pass, draw a full-screen triangle sampling the view's image (small blit pipeline + shader)
- [ ] Don't create the ImGui layer in the runtime (or make it optional, for a debug overlay)
- [ ] Window resize → `view.SetSize` + `scene->OnViewportResize`
- [ ] Letterbox option for a fixed aspect ratio

**RT3–RT4: window and scripts**
- [ ] `ProjectConfig.Runtime`: window mode (windowed / borderless / fullscreen), start size, cursor visible/locked; read by `RuntimeApplication`
- [ ] Move game scripts into a `GameScripts` static library (or the E7 DLL) used by both Oxygen and Runtime; one `RegisterScripts()` entry point

**RT5–RT7: scenes, builds, shipping**
- [ ] `SceneManager` (or `Scene` helper) to request a scene change from a script; applied at the end of the frame
- [ ] **File > Build** in Oxygen: pick an output folder, copy `Runtime.exe` (renamed to the project name), DLLs, `.hyproj`, `Assets/`, shaders
- [ ] `Dist`: log to file only, no validation, no hot reload; later precompiled `.spv` and an asset pack

**RT8–RT10: cooked assets, packs and the build pipeline**
- [ ] `AssetCooker` (editor only) with one cooker per asset type: `Texture → .hytex` (KTX2 via [KTX-Software](https://github.com/KhronosGroup/KTX-Software), BC7/BC5 or [Basis Universal](https://github.com/BinomialLLC/basis_universal)), `Mesh → .hymesh`, `Skeleton`/`AnimationClip → .hyanim`, `Scene → .hyscene` (binary later), shaders → `.spv`
- [ ] Common header `{ Magic 'HYAS', AssetType, Version, AssetHandle, DataSize }`; a loader per type in the runtime, chosen by `AssetType`
- [ ] Cook cache in the project's `Library/` folder keyed by source hash + import settings, so builds only re-cook what changed (also speeds up editor loads)
- [ ] `AssetManager` reads either the registry + source files (editor) or the pack's table of contents (runtime) behind the same `GetAsset<T>(handle)`
- [ ] Pack writer/reader (`.hypak`), compression per entry, dependency walk from the build's scenes
- [ ] Build Settings window (saved in the project), **File > Build** and **Build and Run**, progress and errors in the Console; `--build` command line for CI (A2)

## Assets

| ID | Item | Status |
| --- | --- | --- |
| AS1 | `AssetManager` subsystem (after `Renderer`): `AssetHandle` (UUID), load/unload, reference counting, per-type importers | Partly (Oct 24, 2026): `AssetManager`, `AssetHandle`, `Asset` base, scan; texture and animation-set loading, cache, `TextureImporter`; components hold handles. Other types, reference-counted unloading and importers next |
| AS2 | Asset registry file per project (handle → path, type, import settings), so moving a file keeps references | Done (Oct 24, 2026), as files + sidecars: scenes and prefabs keep their handle in their first line, images in `<file>.hymeta`; the registry is rebuilt by scanning, so moves in Explorer keep references |
| AS3 | Asset types: texture, font, sound, scene, prefab, shader; components reference assets by handle (sprite texture, text font, audio clip) | Partly (Oct 24, 2026): sprite textures and animation sets are `AssetHandle` in the components and saved as `TextureHandle` / `AnimationsHandle` (old path keys are still read); the project's start scene is a handle. Fonts, sounds, shaders and a prefab-instance → source link are not |
| AS4 | Hot reload for every asset type through `FileWatcher` (shaders already reload) | Partly: shaders A texture re-imports when its file or `.hymeta` changes the next time it is requested. |
| AS5 | Editor: Project window thumbnails, drag assets onto component fields, import settings in the inspector | Done: thumbnails (cached in `.hydro/`), drag images onto a sprite's texture field (by handle), import settings in the inspector, rename and delete through the manager |
| AS6 | **Model import**: glTF 2.0 with [fastgltf](https://github.com/spnda/fastgltf) (or [cgltf](https://github.com/jkuhlmann/cgltf)) as the main format; FBX with [ufbx](https://github.com/ufbx/ufbx) (single file, MIT) or [Assimp](https://github.com/assimp/assimp) (many formats, heavy); OBJ through the vendored tinyobjloader. Produces mesh, material, texture, skeleton and animation assets as sub-assets of the model file, with import settings (scale, axis conversion, tangents) | Open Planned (glTF with cgltf, static only; ufbx for FBX later; `tinyobjloader` removed): [3D renderer MVP plan](Renderer-3D-MVP-Plan) M5 (#120) |
| AS7 | **Robust loading**: missing or broken assets give a placeholder (magenta texture, error mesh) and a log entry instead of dropping the reference; dependency tracking (material → textures), reference-counted unloading, an asset browser of what's loaded in Stats | Open |
| AS8 | **Async loading**: decode and upload on the `JobScheduler` (C3) with the upload context (RA5); `GetAsset` returns a placeholder until ready; loading screens and streaming use it (G3) | Open |
| AS9 | **Definitions and data tables**: `.hydef` (one record) and `.hytable` (rows by a lasting ID) of reflected `HY_DATA` types, `DataView` / `DataTableView`, `Data::Get`, validation, inspector editing; Unity's ScriptableObjects and Unreal's Data Assets and Data Tables. Plan: [Definitions and data tables plan](Definitions-Plan) | Planned (Oct 30, 2026): [#168](https://github.com/joelnl74/Hydro/issues/168)–[#172](https://github.com/joelnl74/Hydro/issues/172) |

### Tasks

Recommended order; the reasons and details are on [Architecture](Architecture#asset-system). Code that references a texture today is marked `TODO(assets)` (search for it).

- [x] `Texture2D` resource from `ImageSpecification` + `TextureProperties` on VMA; `Texture2D::LoadFromFile` (stb_image), shared by file while alive (Oct 20, 2026)
- [x] Interim: `SpriteRendererComponent::Texture` is a `Ref<Texture2D>`, saved as a path relative to the asset folder; inspector field and drag from the Project window (Oct 20, 2026)
- [x] `AssetHandle` (`UUID`) and `AssetType` enum in `Asset/Asset.h`; `Asset` base with `GetType()`; `Texture2D` derives from it (Oct 24, 2026)
- [x] Asset registry, decided differently (Oct 24, 2026): handles stored in the files (`Handle:` first line of scenes and prefabs, `<image>.hymeta` sidecars) instead of one `AssetRegistry.hyr`; `AssetRegistry` in memory, rebuilt by scanning at project open and when the Project window's folder changes; copies get a new handle, missing files keep theirs
- [x] `AssetManager` subsystem after `Renderer`: `Init`/`Shutdown` from `Application`, `OnProjectOpened(assetDirectory)` / `OnProjectClosed` from the editor, `Rescan`, `ImportAsset` (scene and prefab saving use it), `FindHandle`, `GetMetadata`, `IsAssetHandleValid` (Oct 24, 2026)
- [x] Texture slice (Oct 24, 2026): `GetAsset<T>(handle)` (synchronous; scene loading and the editor only), `GetLoadedAsset<T>(handle)` (no disk access, no logging; the one render code will call), `ReloadAsset<T>`, `GetLoadState`; `TextureImporter` (decodes, applies the `.hymeta`; no GPU); strong cache until the project closes (no unloading until reference counting, AS7), reloaded when the file, its `.hymeta` or its path changed; a failed reload keeps the last good texture; `Texture2D::LoadFromFile` asks the manager for project files. Still open: one internal file source for packs
- [ ] Importers: scene, prefab (the texture importer is done); later font and audio clip
- [x] Scenes and `.hyanim` files save texture / animation set handles and load by handle first, so renames and moves are followed (Oct 24, 2026)
- [x] Components store handles (Oct 24, 2026): `SpriteRendererComponent::Texture` and `SpriteAnimatorComponent::Animations` are `AssetHandle`; `SceneRenderer` and `UpdateSpriteAnimations` resolve with `GetLoadedAsset` (null → white / skipped); `EntitySerializer` saves only `TextureHandle` / `AnimationsHandle` and still reads the old `Texture` / `Animations` path keys (imports the file); scene loading preloads what it references; the inspector and the reimport callbacks work on handles. Still open: textures made in code can't be referenced by a component
- [x] Scenes and prefabs by handle (Oct 24, 2026): `AssetManager::MoveAsset` (file with its `.hymeta`, or a folder) and `DeleteAsset` (handle kept, marked missing) used by the Project window; `ProjectConfig::StartScene` is an `AssetHandle` saved as `StartSceneHandle` (an old `StartScene: <path>` is migrated when the project opens); `EntitySerializer` no longer includes `Project.h`. Not done: a prefab instance → source prefab link (nothing would read it before apply / revert exists)
- [x] Editor on handles (Oct 24, 2026): `AssetPicker` (searchable popup of one asset type with image thumbnails, typed drop target, clear) replaces the file dialogs for a sprite's texture, an animator's `.hyanim` and the Animation window's sheet; drag and drop carries the asset's handle; the Project window renames images, animation sets and prefabs too (`MoveAsset`), and the windows that remember a path follow a rename or let go of a deleted file; an image's import settings were already in the inspector. Right after: small cached thumbnails (`ThumbnailManager`), a registry-based Project window, and first-frame previews on prefab and animation tiles. Still open: files from outside the project (put them in the asset folder first)
- [ ] Hot reload: `FileWatcher` per loaded file → re-import into the same handle; old images freed through the deletion queue (A3)
- [ ] Later: async loading on the `JobScheduler` (C3) with a placeholder (AS8); asset pack for `Dist` (RT9)
- [ ] Model importer (AS6): fastgltf first; meshes, materials and textures as sub-assets; then ufbx for FBX
- [ ] Placeholders and error assets (AS7); keep the reference (handle) when a file is missing so saving doesn't drop it
- [ ] Cooked formats and packs for the runtime: see [Runtime](#runtime) RT8–RT10

## Physics (Box2D)

2D physics with [Box2D](https://github.com/erincatto/box2d) (v3, C API). It follows the planned names: a `PhysicsEngine` subsystem after `ScriptEngine`, and one `PhysicsWorld2D` (a Box2D world) per runtime scene.

| ID | Item | Status |
| --- | --- | --- |
| P1 | Add Box2D as a submodule; `PhysicsEngine` subsystem (`Init` / `Shutdown`), `PhysicsWorld2D` created on Play from the runtime scene and destroyed on Stop | Done (differently): Box2D v3.1.1 is built as a static library; `PhysicsEngine` is a subsystem started after `AssetManager`, and `PhysicsWorld2D` (in `Physics/`) is owned by the runtime scene. Gravity and the timestep are constants for now, not project settings |
| P2 | Components: `Rigidbody2DComponent` (static / dynamic / kinematic, fixed rotation, gravity scale, damping), `BoxCollider2DComponent`, `CircleCollider2DComponent` (offset, size/radius, density, friction, restitution, sensor), later polygon/capsule/chain | Done for rigidbody, box and circle. Polygon, capsule and chain shapes are left |
| P3 | Fixed timestep (e.g. 60 Hz with an accumulator) in `Scene::OnUpdateRuntime`: scripts → physics step → write body transforms back to `TransformComponent`. Frame order and docs updated | Done: 60 Hz, at most 4 steps a frame, in stage 2 |
| P4 | Contacts and triggers: begin/end events delivered to scripts (`OnCollisionBegin/End`, `OnTriggerBegin/End`) after the step, never during it | Done, with the names `OnCollisionEnter/Exit` and `OnTriggerEnter/Exit` (see [Scriptable entity](Scriptable-Entity)) |
| P5 | Queries for scripts: raycast, overlap box/circle; apply force / impulse / set velocity through a small `Rigidbody2D` script API | Partly: `Physics2D::HasBody`, `SetLinearVelocity`, `GetLinearVelocity`. Raycast, overlaps, force and impulse are left |
| P6 | Saving and play copy: physics components in `EntitySerializer` and `CopyableComponents`; inspector UI | Done |
| P7 | Debug draw: collider outlines in the Editor window (lines in `Renderer2D`, needs R5 line rendering); physics stats in Stats | Partly: outlines in the Editor window (**Overlays > Collider Outlines**). Not in the Game window; no physics stats |
| P8 | Joints (distance, revolute, prismatic, weld, mouse) and collision layers/masks | Open |

### Tasks

**Setup (P1)**
- [ ] Add `erincatto/box2d` (v3) as a submodule under `Hydro/vendor/box2d`; premake static-lib project, link from `Hydro`
- [ ] `PhysicsEngine` subsystem (after `ScriptEngine` in the planned order): global settings (gravity default, velocity/position iterations → sub-steps)
- [ ] `PhysicsWorld2D` (one `b2WorldId`) owned by the runtime scene: created in `PlayScene` / runtime start, destroyed with the scene

**Components and bodies (P2, P6)**
- [ ] `Rigidbody2DComponent { Type, FixedRotation, GravityScale, LinearDamping, AngularDamping }` + a runtime-only body id (not saved, not copied)
- [ ] `BoxCollider2DComponent { Offset, Size, Density, Friction, Restitution, IsSensor }`, `CircleCollider2DComponent { Offset, Radius, ... }`
- [ ] Create bodies and shapes for every rigidbody when the physics scene starts; destroy them with the entity (`DestroyEntity`) or the scene
- [ ] Saving in `EntitySerializer`, `CopyableComponents`, inspector sections and **Add Component** entries

**Stepping (P3)**
- [ ] Fixed timestep in `OnUpdateRuntime`: accumulate `dt`, step at 1/60 s (max N steps per frame)
- [ ] Before stepping: push kinematic/teleported transforms into Box2D; after: write body position/angle into `TransformComponent` (rotation.z)
- [ ] Update the frame order in `docs/SceneAndECS.md`: scripts → physics → engine systems → render submission

**Contacts and scripting (P4, P5)**
- [ ] Read Box2D contact and sensor events after each step; deliver `OnCollisionBegin/End(Entity other)` and `OnTriggerBegin/End` to scripts on both entities
- [ ] `Rigidbody2D` script helpers: `ApplyForce`, `ApplyImpulse`, `SetLinearVelocity`, `GetLinearVelocity`
- [ ] Queries: `Physics2D::Raycast(from, to)` → first hit entity + point + normal; `OverlapBox`, `OverlapCircle`

**Debug and extras (P7, P8)**
- [ ] Collider outlines in the Editor window (needs line drawing in `Renderer2D`, R5); a toggle in the Editor's View menu
- [ ] Stats: body count, contact count, step time
- [ ] Collision layers (category/mask bits) per collider; joints later

## Physics 3D (Jolt)

3D physics with [Jolt Physics](https://github.com/jrouwe/JoltPhysics) (MIT, C++17, multithreaded, used in shipped games and Godot). Alternatives: [PhysX 5](https://github.com/NVIDIA-Omniverse/PhysX) (BSD-3, heavier), Bullet (older). **Planned next:** the [World collision plan](World-Collision-Plan) (WC0–WC7, Oct 27, 2026) turns P9–P14 into steps for the Diorama RPG's walkable scenes: WC0 spike, WC1 static world and debug draw (P9, P10, P13), WC2 character controller and interpolation (P11, P14), WC3 model proxies (P10), WC4 queries and triggers and WC6 layers (P12). It sits behind the same `PhysicsEngine` subsystem as Box2D: one `PhysicsWorld2D` per runtime scene runs a 2D world, a 3D world, or both, with the same fixed timestep (P3) and the same script callbacks (P4).

| ID | Item | Status |
| --- | --- | --- |
| P9 | Add Jolt as a submodule (premake static lib); `PhysicsWorld3D` (a `JPH::PhysicsSystem`) created with the runtime scene; Jolt's job system on the `JobScheduler` (C3) or its own thread pool at first | Done (Oct 28, #139) except the job system (single-threaded) |
| P10 | Components: `RigidbodyComponent` (static / dynamic / kinematic, mass, damping, axis locks), `BoxColliderComponent`, `SphereColliderComponent`, `CapsuleColliderComponent`, `MeshColliderComponent` (convex or static triangle mesh, from the mesh asset) | Partly: the collider components incl. `MeshColliderComponent` done (Oct 28); `RigidbodyComponent` open ([#154](https://github.com/joelnl74/Hydro/issues/154)) |
| P11 | Character controller (`JPH::CharacterVirtual`): move and slide, slopes, steps, ground detection; `CharacterControllerComponent` | Done as `CharacterBodyComponent` / `CharacterBody` (Oct 28); riding moving bodies [#153](https://github.com/joelnl74/Hydro/issues/153) |
| P12 | Shared physics API for 2D and 3D: collision layers and a layer matrix in project settings, `PhysicsMaterial` asset (friction, restitution), raycasts, shape casts and overlaps, triggers | Open |
| P13 | Debug draw through Jolt's `DebugRenderer` into the 3D line batch (R19) | Open |
| P14 | Interpolate rendered transforms between fixed steps (2D and 3D), so motion is smooth at any frame rate | Open (2D bodies are not interpolated yet) |

### Tasks

- [x] `Hydro/vendor/JoltPhysics` submodule, premake project (`USE_SSE4_2`, `JPH_DEBUG_RENDERER` in Debug)
- [ ] Broad-phase layers (static, moving) and object layers from the project's collision layers
- [ ] Bodies created for every `RigidbodyComponent` when the physics scene starts; transforms written back after each step
- [ ] Contact listener ([#152](https://github.com/joelnl74/Hydro/issues/152)) → `OnCollisionBegin/End`, `OnTriggerBegin/End` after the step (same as P4)
- [ ] `Physics::Raycast`, `SphereCast`, `OverlapSphere` with layer masks (`Raycast`, `OverlapSphere` done; `SphereCast` [#154](https://github.com/joelnl74/Hydro/issues/154))
- [ ] Character controller component and a sample first-person script
- [ ] Debug draw toggle in the Editor's View menu; body count and step time in Stats

**Docs and links:** [Jolt documentation](https://jrouwe.github.io/JoltPhysics/), [Jolt samples](https://github.com/jrouwe/JoltPhysics/tree/master/Samples), [Fix your timestep](https://gafferongames.com/post/fix_your_timestep/) (for P3 and P14).

## Audio

| ID | Item | Status |
| --- | --- | --- |
| AU1 | `AudioEngine` subsystem (after `AssetManager`) on [miniaudio](https://miniaud.io) (single header, WAV/MP3/FLAC; OGG via stb_vorbis): device, mixer, `Init` / `Shutdown` | Open |
| AU2 | `AudioClip` asset (decoded or streamed), `AudioSourceComponent` (clip, volume, pitch, loop, play on start, spatial), `AudioListenerComponent` (on the camera by default) | Open |
| AU3 | Audio system in `OnUpdateRuntime`: start/stop sources with play mode, 2D panning/attenuation from transforms; script API (`Play`, `Stop`, `PlayOneShot`) | Open |
| AU4 | Mixer groups (master, music, SFX, UI) with volumes saved in the project; editor preview of clips | Open |

### Tasks

- [ ] Add miniaudio (single header) under `Hydro/vendor/miniaudio`; one `.cpp` with `MINIAUDIO_IMPLEMENTATION`
- [ ] `AudioEngine` subsystem (after `AssetManager`): `ma_engine` init/shutdown, master volume, device lost handling
- [ ] `AudioClip` asset: path, stream vs decode, loaded through the asset manager
- [ ] `AudioSourceComponent { Clip, Volume, Pitch, Loop, PlayOnStart, Spatial, MinDistance, MaxDistance }` + runtime-only sound handle
- [ ] `AudioListenerComponent` (default: on the primary camera)
- [ ] Audio system in `OnUpdateRuntime`: start `PlayOnStart` sources when play begins, update positions for spatial sources, stop everything on Stop
- [ ] Script API: `Play()`, `Stop()`, `PlayOneShot(clip)`, `SetVolume`
- [ ] Mixer groups (Master / Music / SFX / UI) with volumes in `ProjectConfig`; a small Audio window in Oxygen
- [ ] Inspector: clip field with a preview play button

## Runtime UI

In-game UI (not the editor's ImGui): screen-space canvases drawn after the scene, built from entities and components so they are saved, copied on Play and edited in the inspector.

| ID | Item | Status |
| --- | --- | --- |
| U1 | **Text**: FreeType (with msdfgen/msdf-atlas-gen for sharp scaling) → `Font` asset with a glyph atlas texture; `Renderer2D::DrawString`; kerning, line breaks, alignment, UTF-8 | Bitmap fonts in (UI2, Oct 30, 2026: `Font` asset from BMFont `.fnt` files, `TextLayout` with UTF-8, wrapping, kerning, alignment; drawn as quads, no new shader; `scripts/fonts/make_bmfont.py`). FreeType / MSDF later (smooth scaling, CJK) |
| U2 | **Canvas**: `CanvasComponent` (screen space overlay / world space, reference resolution and scale mode), drawn into the view after the scene with its own orthographic camera | Screen space in (UI1, Oct 29, 2026: `UICanvasComponent` with integer / fractional / constant scaling, sort order, visibility; drawn after the tonemap through `Renderer2D::BeginScreenOverlay`); World canvases pinned to an entity at a constant size in (UI6, Oct 30, 2026: prompts, enemy info); canvases on surfaces in the world later |
| U3 | **Layout**: `RectTransformComponent` (anchors, pivot, size, offsets) resolved by a UI layout system; later horizontal/vertical/grid layout groups | Rects in (UI1: `UIRectComponent` → `UIResolvedRectComponent` by `Scene::ResolveUILayout`); vertical and horizontal layout groups in (UI4, Oct 30, 2026: `UILayoutGroupComponent`, resolved rects only, hidden rows close the gap, fit content); grids and weights later |
| U4 | **Visuals**: `UIImageComponent` (texture, colour, nine-slice), `UITextComponent` (font, size, colour, alignment) | Done for the MVP (UI1 images with nine-slice, #81; UI2 text with alignment, wrap and a typewriter count) |
| U5 | **Interaction**: UI event system (hover, press, click, drag, focus) from `Input` in the Game window / runtime; draw order decides who gets the click | Keyboard in (UI3a, Oct 30, 2026: `UIInteraction` focus with Auto / Explicit navigation and key repeat, Submit / Cancel, `ScriptableEntity::OnUIEvent` bubbling up the hierarchy, `UI::CapturesInput` for modal canvases, the `UI` facade); pointer in (UI3b, Oct 30: hit testing through each canvas's scale, hover after real movement, press / release / abort, input modality). Drag, wheel and gamepad later |
| U6 | **Widgets**: button, toggle, slider, scrollbar/scroll view, input field, dropdown; callbacks to scripts | Partly: buttons (UI3a), a vertical scroll view with clipping, a scrollbar thumb and focus following (UI6, Oct 30, 2026), focus-only elements (cursors). Toggle, slider, input field, dropdown, wheel / drag scrolling open |
| U7 | Editor: create UI entities, edit rect transforms in the Editor window, preview in the Game window | Partly (UI1: Create UI menu, inspector sections with anchor presets, the Game window previews the UI while editing); dragging rects later |

### Tasks

**Text (U1)**
- [ ] Add FreeType (and msdf-atlas-gen + msdfgen for MSDF) as submodules; premake projects
- [ ] `Font` asset: load a TTF, bake an MSDF atlas for a character set (ASCII + Latin-1, extendable), keep glyph metrics and kerning
- [ ] Text shader (MSDF, sharp at any size) and a text batch in `Renderer2D`: `DrawString(text, font, transform, colour)`
- [ ] UTF-8 decoding, line breaks, alignment (left/centre/right), wrapping width
- [ ] Use it in the editor first: entity names in the Editor view (optional) and a frame-time overlay in the runtime

**Canvas and layout (U2, U3)**
- [ ] `CanvasComponent { RenderMode (ScreenSpace / WorldSpace), ReferenceResolution, ScaleMode, SortOrder }`
- [ ] Screen-space canvases drawn after the scene into the same `RenderView` with an orthographic pixel camera
- [ ] `RectTransformComponent { AnchorMin, AnchorMax, Pivot, AnchoredPosition, SizeDelta }`; a layout system resolving rects parent → child (needs S3 hierarchy)
- [ ] Layout groups (horizontal, vertical, grid) and content-size fitting

**Visuals (U4)**
- [ ] `UIImageComponent { Texture, Colour, NineSlice borders }`
- [ ] `UITextComponent { Text, Font, Size, Colour, Alignment, Wrap }`

**Interaction and widgets (U5, U6)**
- [ ] UI event system: hit-test rects in reverse draw order with the mouse (Game window or runtime window), track hover/pressed/focused entity
- [ ] `ButtonComponent` (normal/hover/pressed colours, `OnClick` → script callback by name)
- [ ] `ToggleComponent`, `SliderComponent` (min, max, value, fill + handle), `ScrollViewComponent` (mask + content offset), `InputFieldComponent` (text, caret, selection), `DropdownComponent`
- [ ] Keyboard/gamepad navigation between selectable widgets

**Editor (U7)**
- [ ] **Create > UI > Canvas / Text / Image / Button / Slider** in the hierarchy
- [ ] Draw and drag rect transforms in the Editor window; anchor presets in the inspector

## More engine systems

Systems a general 2D/3D engine usually grows that aren't covered above. None is urgent; they are listed so they get a place in the architecture (subsystem position, components, editor window) before code depends on their absence.

| ID | Item | Notes | Status |
| --- | --- | --- | --- |
| G1 | **Managed scripting**: C# through .NET hosting ([hostfxr](https://learn.microsoft.com/en-us/dotnet/core/tutorials/netcore-hosting)) or Mono, or Lua through [sol2](https://github.com/ThePhD/sol2); a `ScriptEngine` subsystem, bindings for entities, components, input, physics | Native scripts first (E7); choose once the native API is stable | Open (later) |
| G2 | **Save games**: a `SaveSystem` that saves chosen components or script data to slots, with a version number and migration | Builds on the serializers | Open |
| G3 | **Scene management**: load scenes by handle (RT5), additive scenes, a persistent scene for managers, async loading with a loading screen, streaming of large levels later | Needs AS1 | Open |
| G4 | **Prefab system v2**: instances linked to their prefab asset, per-instance overrides, apply/revert, nested prefabs, variants | Prefabs are copies today | Open |
| G5 | **Gameplay messaging**: an event bus for game events (separate from window events), entity signals, script-to-script calls by name | | Open |
| G6 | **Timers and coroutines** for scripts (`WaitForSeconds`, `Invoke(after)`), driven by the scene's clock and pause | | Open |
| G7 | **Developer console and CVars**: named variables (`r.vsync`, `phys.debug`) settable from a console, the command line and config files; an in-game debug overlay (stats, console) in non-Dist runtime builds | Ties into C8 and the Console window | Open |
| G8 | **Localization**: string tables per language, a `LocalizedText` reference for UI text, font fallbacks for CJK | Needs U1 | Open |
| G9 | **Navigation and AI**: grid A* for 2D, navmesh with [Recast & Detour](https://github.com/recastnavigation/recastnavigation) for 3D; `NavAgentComponent`; behaviour trees or state machines (could share the animator's graph code) | | Open (later) |
| G10 | **Networking**: transport ([GameNetworkingSockets](https://github.com/ValveSoftware/GameNetworkingSockets) or ENet), replicated components, client/server play mode in the editor | Large; only if a game needs it | Open (later) |
| G11 | **Platforms**: Linux build (premake `gmake2`/CMake, GLFW and Vulkan are already portable; `VK_USE_PLATFORM_WIN32_KHR` and `WindowsUtilities` need platform files), Steam Deck | | Open |
| G12 | **Player settings menu support**: resolution, window mode, quality presets (shadows, AA, render scale), audio volumes, key rebinding saved per user | Uses C1, RT3, AU4 | Open |
| G13 | **Crash handling**: minidumps on Windows, log flush, a crash dialog in the editor (C7) | | Open |
| G14 | **Editor extensibility**: custom inspectors for components and scripts, editor-only scripts/tools, menu items registered by the game module, custom asset importers | Builds on A6 and E7 | Open |
| G15 | **Editor quality of life**: multi-select, copy/paste of entities between scenes, hierarchy search, snapping settings, scene view bookmarks, play-mode state kept per window | With ED1–ED4 | Open |
| G16 | **Profiler window**: CPU scopes and GPU passes as a timeline, memory per category; [Tracy](https://github.com/wolfpld/tracy) as an optional backend (C5) | | Open |
| G17 | **Terrain and large worlds (3D)**: heightmap terrain with splat materials, foliage instancing, world partition, later | After R12, R18 | Open (later) |
| G18 | **Video and splash**: a splash/logo screen for builds; video playback much later | | Open (later) |

## Architecture and code quality

Agreed on October 19, 2026 after reviewing the engine and editor against the [Coding conventions](Coding-Conventions). The reasons are on [Architecture](Architecture#agreed-changes). Order: **A1 + A2** (tooling, CI) → **A3 + A4** (deletion queue, RAII, `Scope`; done Oct 20, 2026) → **A5** (`SystemContext`, done); the rest when you touch the area.

| ID | Item | Status |
| --- | --- | --- |
| A1 | Tooling: `.clang-format`, `.editorconfig`, `.gitattributes`; `/W4` for `Hydro` and `Oxygen` with vendored code excluded; warnings as errors once clean | Partly (Oct 19, 2026): the files, `/W4`, external include dirs and the `FatalWarnings` switch are in; the GCC `-Wall -Wextra` warnings are fixed. Left: an MSVC build at `/W4`, its remaining warnings, then `FatalWarnings = true` |
| A2 | Tests and CI: doctest project, GitHub Actions build | Open |
| A3 | RAII for the six wrappers with `Destroy()`, plus a per-frame deletion queue (`Renderer::SubmitResourceFree`) | Done (Oct 20, 2026): every Vulkan resource frees itself through the queue; no `Destroy()` and no mid-frame `Renderer::WaitIdle` left |
| A4 | `Scope` instead of `Ref` for owned GPU objects (17 members); users get `T&` | Done (Oct 20, 2026): no `Ref<Vulkan...>` members left; `Renderer::GetVulkanDevice()`, `GetRendererContext()`, `GetPhysicalDevice()` and `GetVulkanSwapChain()` return references |
| A5 | `SystemContext` + ordered stage list in `Scene` (Scripts → Physics → Transforms → Render submission); finishes E5 | Done (Oct 2026) |
| A6 | Component registry (name, save/load, inspector draw); finishes E4's "one list" | Open |
| A7 | No Vulkan in `Renderer/` headers; `RenderView` returns an `ImTextureID` | Partly (Oct 25, 2026, M1c): `RenderView.h` is clean and returns an `ImTextureID`; `Renderer.h` and `Renderer2D.h` still include `vulkan.h` (the plan is RA7, RA8) |
| A8 | No asset paths in the engine: white texture made in code, engine resources folder or shader library (needed by RT1) | Partly (Oct 20, 2026): white texture made in code |
| A9 | `LayerStack` owns `Scope<Layer>`; `VK_CHECK_RESULT` asserts ([#35](https://github.com/joelnl74/Hydro/issues/35)); typed dispatch + `Handled` ([#38](https://github.com/joelnl74/Hydro/issues/38), C2); `Entity` asserts (E6) | Partly: `Entity` asserts are in; the rest is open |
| A10 | Naming: `m_PascalCase` members, PascalCase spec fields, misspelled names, `enum class` | Open |
| A11 | Const and ownership in signatures; `"Hydro/..."` include paths | Partly (Oct 19, 2026): vendored headers (`entt.hpp`, `stb_image.h`, `tiny_obj_loader.h`) come through include directories instead of `vendor/` paths |
| A12 | Remove global and static handles ([#50](https://github.com/joelnl74/Hydro/issues/50)); one memory path through VMA with persistently mapped dynamic buffers ([#34](https://github.com/joelnl74/Hydro/issues/34)) | Partly (Oct 20, 2026): every engine buffer and image is allocated through VMA (the raw `vkAllocateMemory` path went with `VullkanTexture`). the static instance and device are gone (Oct 20, 2026, RA9). Left: persistent mapping (RA4) |

Done earlier: split `VulkanSwapChain` (PR #27); explicit frame loop with real delta time (`Time`); explicit startup and shutdown (`Init` / `Shutdown`, see [Subsystems](Subsystems)); the `.hyproj` project file with Render and Project Settings windows; `LayerController` → `LayerStack`.

### Tasks

**Tooling (A1)**
- [x] `.clang-format` at the root (tabs, Allman, indented `namespace Hydro`, sorted includes, no column limit); `DisableFormat` in `Hydro/vendor` and `vendor`
- [x] `.editorconfig`: CRLF, tabs, UTF-8; 2 spaces for YAML, `.hyscene`, `.hyprefab`, `.hyproj`
- [x] `.gitattributes`: LF in git, CRLF on checkout, binaries marked
- [x] premake: `warnings "Extra"` (`/W4`), vendored headers through `ExternalIncludeDirs` (`Dependencies.lua`; works with the bundled premake 5.0.0-beta1), vendored sources and `imgui_impl_*` with warnings off
- [x] `FatalWarnings` switch in the root `premake5.lua` (`flags { "FatalCompileWarnings" }`, `/WX`)
- [x] Fix the GCC `-Wall -Wextra` warnings (`-Wreorder` in `VertexBufferElement`, unused locals and parameters, missing switch cases)
- [ ] Run `git add --renormalize .` once and commit the line-ending normalisation on its own
- [ ] Build Debug and Release in MSVC, fix the remaining `/W4` warnings (expect conversions, C4244/C4267)
- [ ] Set `FatalWarnings = true`
- [ ] Optional: `/permissive-`, then `clang-tidy` with a small check list (`modernize-use-override`, `readability-implicit-bool-conversion` off)

**Tests and CI (A2)**
- [ ] `HydroTests` console project (doctest, `vendor/doctest` submodule) linking `Hydro`; no window or Vulkan needed for the first tests
- [ ] Tests: `UUID` uniqueness and YAML round trip; scene and prefab save → load round trip; `Scene::Copy` keeps UUIDs and copies `CopyableComponents`; `ScriptRegistry` add/find/create by name; `EditorSettingsSerializer` loads a file with missing keys
- [ ] `.github/workflows/build.yml`: `windows-latest`, checkout with submodules, install the Vulkan SDK (a Vulkan SDK setup action), run premake `vs2022`, `msbuild` Debug, run `HydroTests`
- [ ] Build badge in `README.md`; CI must pass before merging

**RAII and deletion queue (A3, A4)**
- [x] `Renderer::SubmitResourceFree(std::function<void()>)`: frees tagged with the frame number, run after the fence wait `MAX_FRAMES_IN_FLIGHT` frames later, after a swapchain rebuild and at `Shutdown` (Oct 20, 2026)
- [x] Buffers: `VulkanVertexBuffer`, `VulkanIndexBuffer`, `VulkanUniformBuffer` get destructors that submit their frees; delete their copy operations; remove `Destroy()` (Oct 20, 2026)
- [x] Pipeline and descriptors: `VulkanPipeline`, `VulkanDescriptorBuilder`; shader hot reload swaps pipelines without `Renderer::WaitIdle` (Oct 20, 2026). `VulkanImage` and `VulkanRenderPass` free through the queue too, so `RenderView` resizes don't wait either
- [x] Textures: sprites use `Texture2D` on `VulkanImage` (VMA, `ImageSpecification` + `TextureProperties`, RAII); `VullkanTexture` and `Renderer3D`'s dead code that used it are gone ([#34](https://github.com/joelnl74/Hydro/issues/34)) (Oct 20, 2026)
- [x] Owners hold these in `Scope<T>` (17 `Ref<Vulkan...>` members) and pass `T&` to users (Oct 20, 2026)

**Systems (A5) and components (A6)**
- [ ] `SystemContext { DeltaTime, FixedDeltaTime, FrameIndex, IsPlaying }` in `Scene/`
- [ ] Systems take `(Scene&, const SystemContext&)`; `Scene` runs a fixed stage list: Scripts → Physics → Transforms → Render submission
- [ ] `OnUpdateRuntime` / `OnUpdateEditor` build the context and run the stages; update the frame-order table in [Scene, ECS and systems](Scene-and-ECS)
- [ ] `ComponentRegistry`: per component a name, `Serialize` / `Deserialize`, `DrawInspector`, registered once
- [ ] `EntitySerializer`, `Scene::Copy` and the inspector's draw and "Add Component" menu loop over the registry

**Engine boundaries (A7, A8)**
- [ ] `RenderView::GetImGuiTexture()` returns `ImTextureID` (done in M1c, as is `RenderView.h`); `Renderer.h`, `Renderer2D.h` stop including `vulkan.h` (forward-declare or move to `Platform/Vulkan`)
- [x] `Renderer2D` creates its 1×1 white texture in code (Oct 20, 2026)
- [ ] Engine shaders in an engine resources folder (copied next to the executable) or a `ShaderLibrary` keyed by name; no `assets/` paths in `Hydro`

**Smaller fixes (A9)**
- [ ] `LayerStack` stores `Scope<Layer>`; `PushLayer` takes ownership; no raw `new`/`delete` (21 today)
- [ ] `VK_CHECK_RESULT` asserts in Debug ([#35](https://github.com/joelnl74/Hydro/issues/35))
- [ ] `EventDispatcher::Dispatch<T>` and propagation stops on `Handled` ([#38](https://github.com/joelnl74/Hydro/issues/38))
- [ ] `Entity::GetComponent` / `AddComponent` / `RemoveComponent` assert (E6)

**Naming, const and includes (A10, A11)**
- [ ] Members to `m_PascalCase`: `m_format`, `m_renderPass`, `m_commandBuffer`, `m_layoutBinding`, `m_poolSizes`. Partly: `m_UniformBuffers`, `m_VmaAllocations`, `m_Memory` (Oct 20, 2026)
- [ ] Spec fields to PascalCase: `ShaderInformation::path` / `shaderStage` / `shaderType` (keep one of the stage/type pair). Partly: `PipelineSpecification::Shader` (Oct 20, 2026)
- [ ] Rename `HierachyWindow` → `HierarchyWindow`, `heigth` → `height`, `GetPipeLine` → `GetPipeline` (`VullkanTexture` was deleted instead)
- [ ] `typedef enum class` → `enum class` (`KeyCodes.h`, `Input.h`)
- [x] `VulkanDescriptorBuilder::BindBuffer` / `BindImage` take `const Ref<T>&` (or `T&` after A4): `BindBuffer(const VulkanUniformBuffer&)`, `BindImage` takes the view and sampler (Oct 20, 2026)
- [ ] `explicit` on single-argument constructors; `const` overloads of `Entity::GetComponent` / `HasComponent`
- [ ] `"Hydro/..."` include paths instead of `"../Scene/..."`
- [x] Vendored headers through include directories (`<entt.hpp>`, `<stb_image.h>`, `<tiny_obj_loader.h>`)
