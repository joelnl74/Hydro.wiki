# Roadmap

Next steps for the scene, ECS, editor, rendering, core systems, runtime, assets, physics, audio and runtime UI, with status as of October 18, 2026. New work follows the [Coding conventions](Coding-Conventions).

## Recommended next steps

Updated October 18, 2026, after cameras, play mode, render views, the script registry and the Console landed. In order:

1. **Build and validate.** A lot changed without an MSVC build: build Debug, run with validation on, press Play/Stop, resize the Editor and Game windows, toggle wireframe and hot-reload a shader. Make `VK_CHECK_RESULT` assert in Debug first, so failures stop at the call (see [Known issues](Known-Issues)).
2. **Safer entities (S1, E6).** `GetEntityByUUID`, `DuplicateEntity`, a private registry with `View<Ts...>()`, and `Entity` asserts. This unblocks keeping the selection across Play/Stop, duplicating in the editor, and scripts finding other entities.
3. **Editor workflow (ED1–ED3).** Click-to-select in the Editor window (entity-ID attachment, R4), a transform gizmo (ImGuizmo: Hydro's premake already has a filter for `vendor/ImGuizmo`, add it as a submodule), Ctrl+D duplicate and focus-on-selection. The biggest day-to-day improvement for building scenes.
4. **Textured sprites (R5, E4).** `VullkanTexture` through VMA with `ImageSpecification` + `TextureProperties` (Medium issue), a texture asset in `SpriteRendererComponent` (so `TilingFactor` means something), and sprite sort order.
5. **Hierarchy (S3).** `RelationshipComponent`, world transforms with a dirty flag, a real tree in the Hierarchy window.
6. **Scripts, next steps (E7).** A game module DLL with script reload, then script fields shown in the inspector and saved.
7. **Runtime (RT1–RT4).** A `Runtime` application with no editor: it opens a project, loads its start scene, runs `OnUpdateRuntime` and draws the primary camera full screen. It needs a pass that draws a `RenderView` straight to the swapchain instead of through ImGui. This is the first build of a game you can hand to someone.
8. **Assets (AS1–AS3).** An `AssetManager` with handles and an asset registry, so textures, fonts, sounds and scenes are referenced by ID instead of path. Textured sprites, fonts and audio all build on it.
9. **2D physics (P1–P5).** Box2D behind a `PhysicsEngine` + per-scene `PhysicsScene`, rigidbody and collider components, a fixed timestep, collision callbacks for scripts. Fits right after play mode, which already copies the scene.
10. **Runtime UI (U1–U6).** FreeType text first (needed by everything else), then canvas + rect transforms, then widgets (button, slider, toggle, input field) and layout.
11. **Audio (AU1–AU4).** An `AudioEngine` on miniaudio, sounds as assets, audio source/listener components.
12. **Rendering foundation (R3, R7), then 3D (R9).** Decide on Vulkan 1.3 (dynamic rendering, synchronization2), add depth, a growing descriptor allocator, then meshes.

Physics, UI text and audio are independent of each other once assets (8) exist; pick the order by what the first game needs.

Quick wins to slot in any time: delete the dead files (`DeltaTime.h`, `LayerController.*`, `VulkanRenderCommandBuffer`, `VulkanBuffer`, `Renderer3D`'s unreachable code), fix `BIT(x)`, clear the compiler warnings.

## Recently added (October 18, 2026)

| Area | What |
| --- | --- |
| Cameras | `Camera` (clip space handled once: `*_ZO` depth, Y flip), `SceneCamera` + `CameraComponent` (saved, primary camera), `EditorCamera` (orbit, pan, zoom, 2D mode) |
| Scene | `OnUpdateRuntime` / `OnUpdateEditor` / `OnViewportResize`, `GetPrimaryCameraEntity`, `Scene::Copy` with `CopyableComponents` |
| Rendering | `RenderView` (several offscreen views per frame, each with its own camera), `Renderer2D::BeginScene(view, ...)` / `EndScene`, views instead of an owning group |
| Editor | Separate **Editor** and **Game** windows; **Play / Pause / Step / Stop** in the top bar; typed input fields in the inspector; **Console** window with the engine and client log |
| Scripts | `ScriptRegistry`: scripts saved by name, several per entity, added and removed in the inspector; example scripts Spin and Bob |
| Docs | [Components](Components) page; `docs/` and the mirrored pages updated |

## Scene

| ID | Item | Status |
| --- | --- | --- |
| S1 | `DestroyEntity`, `DuplicateEntity`, `GetEntityByUUID`; make the registry private and expose `View<Ts...>()` | Open |
| S2 | `OnUpdateRuntime(dt)` / `OnUpdateEditor(dt, camera)` / `OnViewportResize`; render camera from a primary `CameraComponent` | Done (Oct 18, 2026): `Scene::OnUpdateRuntime(dt)` (scripts + engine systems), `OnUpdateEditor(dt)` (engine systems only), `OnViewportResize`, `GetPrimaryCameraEntity`. Render submission stays in `SceneRenderer`, so the editor camera goes to `SceneRenderer::RenderEditor(camera)` and `RenderRuntime()` draws through the primary `CameraComponent` |
| S3 | Hierarchy: `RelationshipComponent` + world-transform propagation with a dirty flag; real tree and properties panel in the editor | Open |
| S4 | Serialization of Tag, ID, Transform, Sprite, Camera | Done: scenes (`.hyscene`) and prefabs (`.hyprefab`) as YAML, including `CameraComponent` |
| S5 | Play mode: copy the editor scene into a runtime scene on Play and discard it on Stop | Done (Oct 18, 2026): `Scene::Copy`; Oxygen's Play / Pause / Step / Stop in the top bar; separate Editor (editor camera) and Game (primary camera) windows |

## ECS

| ID | Item | Status |
| --- | --- | --- |
| E1 | Scripts as data: `ScriptableEntity` + `NativeScriptComponent` holding factories and heap instances | Done (PR #27) |
| E2 | Upgrade EnTT (`all_of`/`any_of`, `view`, construction/destruction signals) | Open |
| E3 | Views instead of owning groups (`SceneRenderer::RenderScene`) | Done (Oct 18, 2026): `SceneRenderer` submits sprites from a view |
| E4 | Components: `CameraComponent`, textured sprites, `MeshComponent`, cached world matrix; one component type list for serialization, editor and scene copy | Partly: `CameraComponent`; `CopyableComponents` is the list `Scene::Copy` uses (Oct 18, 2026). Serialization and the editor don't use it yet |
| E5 | Ordered systems: scripts → physics → transform propagation → render submission | Partly: the order is documented in [Scene, ECS and systems](Scene-and-ECS); there's no scheduler yet |
| E6 | Safe handles: `Entity` asserts the handle is valid and the component exists | Open |
| E7 | User scripts: `ScriptRegistry` (save scripts by name, add them in the editor), then a game module DLL with script reload, then script fields in the inspector (see [Components](Components#where-scripts-go-next)) | Partly: `ScriptRegistry` done (Oct 18, 2026) |

## Editor (Oxygen)

| ID | Item | Status |
| --- | --- | --- |
| ED1 | Click-to-select in the Editor window (needs the entity-ID attachment, R4) | Open |
| ED2 | Transform gizmo (ImGuizmo) for translate / rotate / scale | Open |
| ED3 | Duplicate (Ctrl+D), focus on selection (F), keyboard shortcuts for Play / Stop | Open |
| ED4 | Undo / redo (command stack for inspector edits, create/delete) | Open |
| ED5 | Editor and Game windows, play controls, Console, typed inspector fields, script UI | Done (Oct 18, 2026) |
| ED6 | Project window: thumbnails for textures, create/rename/delete assets | Partly: browse, open scenes, drag prefabs, delete |

## Rendering

| ID | Item | Status |
| --- | --- | --- |
| R1 | Per-frame resources (command buffer, fence, semaphores, vertex buffers, UBO, colour target) | Done (PR #26, PR #27) |
| R2 | One command buffer per frame: offscreen pass → swapchain pass with ImGui → present | Done (PR #27) |
| R3 | Dynamic rendering and synchronization2 (Vulkan 1.3); depth attachment | Open (needs a decision on requiring Vulkan 1.3) |
| R4 | Framebuffer abstraction with a spec and `Resize()`; entity-ID attachment for click-to-select | Partly: `RenderView` (spec, `SetSize`), several per frame (Oct 18, 2026). No entity-ID attachment |
| R5 | Renderer2D: `BeginScene(camera)`, sprites, lines, circles, texture slots, alpha blending, stats | Partly: unlimited batching and stats (PR #26), alpha blending, clear colour and wireframe from `RendererSettings`, `BeginScene(view, camera)` / `EndScene` into `RenderView`s (Oct 18, 2026) |
| R6 | Honour every `PipelineSpecification` field; pipeline cache; layouts from SPIR-V reflection; runtime shader compilation with shaderc | Partly: every field is applied, shaders compile at runtime with shaderc and hot reload. No pipeline cache or reflection yet |
| R7 | Growing per-frame descriptor allocator; set 0 = per-frame data, set 1 = material | Open |
| R8 | `SceneCamera` and `EditorCamera`; depth range and Y flip handled once, in the camera | Done (Oct 18, 2026): `Camera::Perspective`/`Orthographic` use `*_ZO` and flip Y; front face is counter-clockwise; the viewport image is no longer flipped in ImGui |
| R9 | 3D path: mesh asset, `MeshComponent`, depth testing, basic lit shader | Open |
| R10 | GPU debugging: debug messenger, object names, pass labels, timestamps | Partly: messenger (PR #27) and 2D-pass timestamps (PR #26) |

## Core engine systems

Subsystems follow [Subsystems](Subsystems): explicit `Init` / `Shutdown` called by `Application`, at the positions planned there.

| ID | Item | Status |
| --- | --- | --- |
| C1 | **Input**: action maps (named actions bound to keys, mouse and gamepad buttons, axes), pressed/released this frame, gamepads through GLFW. `Input` becomes a subsystem after `Window` when it gains state | Open (`Input` is a stateless polling facade today) |
| C2 | **Events**: stop propagation on `Handled`, typed `Dispatch<T>`, proper button/codepoint types ([#38](https://github.com/joelnl74/Hydro/issues/38)) | Open |
| C3 | **Jobs**: `JobScheduler` (thread pool + job graph) after `Time`, for asset loading, physics and culling | Open |
| C4 | **File system**: one place for paths (project, assets, engine resources, user data), file watching for every asset (shaders already use `FileWatcher`) | Partly: `Project` paths, `FileWatcher` |
| C5 | **Profiling**: CPU scopes (`HY_PROFILE_SCOPE`) per system and per subsystem, GPU timestamps per pass, shown in Stats; optional Tracy | Partly: `Time` frame phases, 2D-pass GPU time |
| C6 | **Memory**: frame (linear) allocator for per-frame data, allocation tracking in Stats | Open |
| C7 | **Error handling**: `HY_CORE_VERIFY`, `VK_CHECK_RESULT` asserting in Debug ([#35](https://github.com/joelnl74/Hydro/issues/35)), crash log flush | Partly: `HY_CORE_ASSERT` |
| C8 | **Configuration**: engine/user settings file next to the project (window size, vsync, last project), command-line options | Partly: `.hyproj` with renderer settings |
| C9 | **Runtime application**: see [Runtime](#runtime) | Open |
| C10 | **Animation**: sprite-sheet animation component and system, tweening helpers for scripts | Open |
| C11 | **Particles**: 2D particle emitter component, CPU first (batched through `Renderer2D`), GPU later | Open |

## Runtime

A third project next to `Hydro` and `Oxygen`: the game as players run it. It links the engine and the game's scripts, but no editor code and no ImGui windows.

| ID | Item | Status |
| --- | --- | --- |
| RT1 | `Runtime` project (premake, executable): an `Application` subclass with a `RuntimeLayer` that opens a `.hyproj` (path from the command line or next to the executable), loads its start scene, calls `OnUpdateRuntime` every frame and `SceneRenderer::RenderRuntime` into one `RenderView` | Open |
| RT2 | Present a `RenderView` to the swapchain without ImGui: a full-screen pass in `Renderer` (`Renderer::SetPresentView(view)`) that samples the view's image; the view follows the window size, and `Scene::OnViewportResize` gets the window size | Open |
| RT3 | Window options for the game: title from the project, start size, fullscreen / borderless / windowed, vsync from `RendererSettings`, cursor mode; saved in the project (`ProjectConfig.Runtime`) | Open |
| RT4 | Scripts in the runtime: the same `ScriptRegistry` registration as the editor (the game's scripts in a shared static library, later the game module DLL from E7) | Open |
| RT5 | Scene switching from scripts (`SceneManager::LoadScene("Level2")` style: load by asset handle, swap at the end of the frame) | Open |
| RT6 | Build / package from the editor (**File > Build**): copy the runtime executable, `shaderc_shared.dll` (or precompiled `.spv`), the project file and its assets into an output folder | Open |
| RT7 | Shipping config (`Dist`): no validation layers, no shader hot reload, logs to file only, assets later packed into one archive | Partly: `Dist` turns off validation and hot reload |

## Assets

| ID | Item | Status |
| --- | --- | --- |
| AS1 | `AssetManager` subsystem (after `Renderer`): `AssetHandle` (UUID), load/unload, reference counting, per-type importers | Open |
| AS2 | Asset registry file per project (handle → path, type, import settings), so moving a file keeps references | Open |
| AS3 | Asset types: texture, font, sound, scene, prefab, shader; components reference assets by handle (sprite texture, text font, audio clip) | Open |
| AS4 | Hot reload for every asset type through `FileWatcher` (shaders already reload) | Partly: shaders |
| AS5 | Editor: Project window thumbnails, drag assets onto component fields, import settings in the inspector | Partly: drag prefabs and scenes |

## Physics (Box2D)

2D physics with [Box2D](https://github.com/erincatto/box2d) (v3, C API). It follows the planned names: a `PhysicsEngine` subsystem after `ScriptEngine`, and one `PhysicsScene` (a Box2D world) per runtime scene.

| ID | Item | Status |
| --- | --- | --- |
| P1 | Add Box2D as a submodule; `PhysicsEngine` subsystem (`Init` / `Shutdown`), `PhysicsScene` created on Play from the runtime scene and destroyed on Stop | Open |
| P2 | Components: `Rigidbody2DComponent` (static / dynamic / kinematic, fixed rotation, gravity scale, damping), `BoxCollider2DComponent`, `CircleCollider2DComponent` (offset, size/radius, density, friction, restitution, sensor), later polygon/capsule/chain | Open |
| P3 | Fixed timestep (e.g. 60 Hz with an accumulator) in `Scene::OnUpdateRuntime`: scripts → physics step → write body transforms back to `TransformComponent`. Frame order and docs updated | Open |
| P4 | Contacts and triggers: begin/end events delivered to scripts (`OnCollisionBegin/End`, `OnTriggerBegin/End`) after the step, never during it | Open |
| P5 | Queries for scripts: raycast, overlap box/circle; apply force / impulse / set velocity through a small `Rigidbody2D` script API | Open |
| P6 | Saving and play copy: physics components in `EntitySerializer` and `CopyableComponents`; inspector UI | Open |
| P7 | Debug draw: collider outlines in the Editor window (lines in `Renderer2D`, needs R5 line rendering); physics stats in Stats | Open |
| P8 | Joints (distance, revolute, prismatic, weld, mouse) and collision layers/masks | Open |

## Audio

| ID | Item | Status |
| --- | --- | --- |
| AU1 | `AudioEngine` subsystem (after `AssetManager`) on [miniaudio](https://miniaud.io) (single header, WAV/MP3/FLAC; OGG via stb_vorbis): device, mixer, `Init` / `Shutdown` | Open |
| AU2 | `AudioClip` asset (decoded or streamed), `AudioSourceComponent` (clip, volume, pitch, loop, play on start, spatial), `AudioListenerComponent` (on the camera by default) | Open |
| AU3 | Audio system in `OnUpdateRuntime`: start/stop sources with play mode, 2D panning/attenuation from transforms; script API (`Play`, `Stop`, `PlayOneShot`) | Open |
| AU4 | Mixer groups (master, music, SFX, UI) with volumes saved in the project; editor preview of clips | Open |

## Runtime UI

In-game UI (not the editor's ImGui): screen-space canvases drawn after the scene, built from entities and components so they are saved, copied on Play and edited in the inspector.

| ID | Item | Status |
| --- | --- | --- |
| U1 | **Text**: FreeType (with msdfgen/msdf-atlas-gen for sharp scaling) → `Font` asset with a glyph atlas texture; `Renderer2D::DrawString`; kerning, line breaks, alignment, UTF-8 | Open (needs AS1, R5 textures) |
| U2 | **Canvas**: `CanvasComponent` (screen space overlay / world space, reference resolution and scale mode), drawn into the view after the scene with its own orthographic camera | Open |
| U3 | **Layout**: `RectTransformComponent` (anchors, pivot, size, offsets) resolved by a UI layout system; later horizontal/vertical/grid layout groups | Open |
| U4 | **Visuals**: `UIImageComponent` (texture, colour, nine-slice), `UITextComponent` (font, size, colour, alignment) | Open |
| U5 | **Interaction**: UI event system (hover, press, click, drag, focus) from `Input` in the Game window / runtime; draw order decides who gets the click | Open |
| U6 | **Widgets**: button, toggle, slider, scrollbar/scroll view, input field, dropdown; callbacks to scripts | Open |
| U7 | Editor: create UI entities, edit rect transforms in the Editor window, preview in the Game window | Open |

## Design improvements

| Item | Status |
| --- | --- |
| RAII for every GPU object, plus a per-frame deletion queue | Partly: `VulkanImage`, `VulkanRenderPass`, uniform buffers |
| Split `VulkanSwapChain` | Done (PR #27) |
| Remove global and static handles | Open |
| One memory path through VMA, with persistently mapped dynamic buffers | Open |
| Keep Vulkan behind the platform layer (Renderer2D still includes the ImGui Vulkan backend) | Open |
| One error strategy: `HY_CORE_ASSERT` / `HY_CORE_VERIFY` | Partly: `HY_CORE_ASSERT` exists (`Core/Assert.h`); no `VERIFY`, and `VK_CHECK_RESULT` doesn't assert yet |
| One event path, with `Handled` stopping propagation | Open |
| Explicit frame loop with real delta time | Done: the `Time` subsystem; `Layer::OnUpdate` and scripts get `Time::GetDeltaTime()` |
| Explicit startup and shutdown: every subsystem has `Init` / `Shutdown`, called by `Application` in a fixed order and reversed on exit | Done (see [Subsystems](Subsystems)) |
| Project file with settings: `.hyproj` (YAML) holds the name, asset folder, start scene and render settings; Render Settings and Project Settings windows in Oxygen | Done |
| Layers owned by the stack (`Scope<Layer>`) | Open |
| No asset paths inside the engine; shader library | Open |
| Naming fixes (`VullkanTexture`, `HierachyWindow`, `heigth`) | Open. `LayerController` → `LayerStack` done; naming rules in [Subsystems](Subsystems#naming-subsystems) |
| Self-contained headers; EnTT on the include path | Partly |
| Stricter compiler settings (`/W4 /permissive-`) | Open |
