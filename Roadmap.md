# Roadmap

Next steps for the scene, ECS, editor, rendering, core systems, runtime, assets, physics, audio and runtime UI, with status as of October 20, 2026. New work follows the [Coding conventions](Coding-Conventions).

## Recommended next steps

Updated October 20, 2026, after the architecture and code-style review ([Architecture and code quality](#architecture-and-code-quality)). In order:

1. **Build, validate and clean up warnings (A1).** Regenerate the projects, build Debug at `/W4` in MSVC and fix what it reports, then set `FatalWarnings = true`. Run with validation on: Play/Stop, resize the Editor and Game windows, toggle wireframe, hot-reload a shader, change and remove sprite textures while playing. These now release GPU objects through the deletion queue instead of waiting for the GPU (A3), so validation is the real test of it. Make `VK_CHECK_RESULT` assert in Debug, so failures stop at the call.
   - **Tests and CI (A2).** A doctest project and a GitHub Actions Debug build, so every later refactor is checked.
   - ~~**Deletion queue, RAII and `Scope` (A3, A4).**~~ Done (Oct 20, 2026).
   - **`SystemContext` and stages (A5).** Before physics adds the first fixed-step system.
2. **Safer entities (S1, E6).** `GetEntityByUUID`, `DuplicateEntity`, a private registry with `View<Ts...>()`, and `Entity` asserts. This unblocks keeping the selection across Play/Stop, duplicating in the editor, and scripts finding other entities.
3. **Editor workflow (ED1–ED3).** Click-to-select in the Editor window (entity-ID attachment, R4), a transform gizmo (ImGuizmo: Hydro's premake already has a filter for `vendor/ImGuizmo`, add it as a submodule), Ctrl+D duplicate and focus-on-selection. The biggest day-to-day improvement for building scenes.
4. **Textured sprites (R5, E4).** Partly done (Oct 20, 2026): `Texture2D` on VMA with `ImageSpecification` + `TextureProperties`, `SpriteRendererComponent::Texture`, 32 texture slots per draw with texture flushes, `TilingFactor`. Left: sprite sort order; the texture reference becomes an asset handle with step 8.
5. **Hierarchy (S3).** `RelationshipComponent`, world transforms with a dirty flag, a real tree in the Hierarchy window.
6. **Scripts, next steps (E7).** A game module DLL with script reload, then script fields shown in the inspector and saved.
7. **Runtime (RT1–RT4).** A `Runtime` application with no editor: it opens a project, loads its start scene, runs `OnUpdateRuntime` and draws the primary camera full screen. It needs a pass that draws a `RenderView` straight to the swapchain instead of through ImGui. This is the first build of a game you can hand to someone.
8. **Assets (AS1–AS5).** An `AssetManager` with handles and an asset registry, so textures, fonts, sounds and scenes are referenced by ID instead of path. Sprites already have textures (by path, marked `TODO(assets)`); fonts and audio build on it. The steps are on [Architecture](Architecture#planned-asset-system) and in the [Assets](#assets) tasks.
9. **2D physics (P1–P5).** Box2D behind a `PhysicsEngine` + per-scene `PhysicsScene`, rigidbody and collider components, a fixed timestep, collision callbacks for scripts. Fits right after play mode, which already copies the scene.
10. **Runtime UI (U1–U6).** FreeType text first (needed by everything else), then canvas + rect transforms, then widgets (button, slider, toggle, input field) and layout.
11. **Audio (AU1–AU4).** An `AudioEngine` on miniaudio, sounds as assets, audio source/listener components.
12. **Rendering foundation (R3, R7), then 3D (R9).** Decide on Vulkan 1.3 (dynamic rendering, synchronization2), add depth, a growing descriptor allocator, then meshes.

Physics, UI text and audio are independent of each other once assets (8) exist; pick the order by what the first game needs.

Quick wins to slot in any time: delete the dead files (`DeltaTime.h`, `LayerController.*`, `ContentWindow.h`, and the emptied `VullkanTexture.*`, `VulkanBuffer.*`, `VulkanRenderCommandBuffer.*`), fix `BIT(x)`.

## Recently added (October 18–20, 2026)

| Area | What |
| --- | --- |
| RAII and deletion queue (Oct 20) | `Renderer::SubmitResourceFree`: GPU objects free themselves after the frames in flight, so nothing waits for the GPU mid-frame (hot reload, wireframe toggle, view resize, dropping textures). Every Vulkan wrapper frees in its destructor; owners hold `Scope`s and hand out references. Dead `VullkanTexture`, `VulkanBuffer`, `VulkanRenderCommandBuffer` and `Renderer3D` code removed (A3, A4) |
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
| E4 | Components: `CameraComponent`, textured sprites, `MeshComponent`, cached world matrix; one component type list for serialization, editor and scene copy | Partly: `CameraComponent`; textured sprites (Oct 20, 2026; by path until AS3); `CopyableComponents` is the list `Scene::Copy` uses (Oct 18, 2026). Serialization and the editor don't use it yet; the component registry (A6) replaces it |
| E5 | Ordered systems: scripts → physics → transform propagation → render submission | Partly: the order is documented in [Scene, ECS and systems](Scene-and-ECS); there's no scheduler yet. Next: `SystemContext` and a stage list (A5) |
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
| ED6 | Project window: thumbnails for textures, create/rename/delete assets | Partly: browse, open scenes, drag prefabs and images (onto a sprite's texture), delete |
| ED7 | Editor look and preferences: themes, fonts, play-mode tint, camera/console/startup/autosave settings | Done (Oct 19, 2026). Next: icon font for buttons and the hierarchy, recent-projects list, keyboard shortcut settings, runtime font rebuild (needs the ImGui upgrade) |

## Rendering

| ID | Item | Status |
| --- | --- | --- |
| R1 | Per-frame resources (command buffer, fence, semaphores, vertex buffers, UBO, colour target) | Done (PR #26, PR #27) |
| R2 | One command buffer per frame: offscreen pass → swapchain pass with ImGui → present | Done (PR #27) |
| R3 | Dynamic rendering and synchronization2 (Vulkan 1.3); depth attachment | Open (needs a decision on requiring Vulkan 1.3) |
| R4 | Framebuffer abstraction with a spec and `Resize()`; entity-ID attachment for click-to-select | Partly: `RenderView` (spec, `SetSize`), several per frame (Oct 18, 2026). No entity-ID attachment |
| R5 | Renderer2D: `BeginScene(camera)`, sprites, lines, circles, texture slots, alpha blending, stats | Partly: unlimited batching and stats (PR #26), alpha blending, clear colour and wireframe from `RendererSettings`, `BeginScene(view, camera)` / `EndScene` into `RenderView`s (Oct 18, 2026); texture slots with texture flushes, `DrawQuad(transform, texture, tiling, tint)` (Oct 20, 2026). Left: lines, circles, sort order |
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

**Animation and particles (C10, C11)**
- [ ] `SpriteAnimationComponent` (frames from a sprite sheet, frame time, loop) + system in `OnUpdateRuntime`
- [ ] `ParticleEmitterComponent` (rate, lifetime, start/end colour and size, velocity range) + a CPU particle system drawing through `Renderer2D`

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

## Assets

| ID | Item | Status |
| --- | --- | --- |
| AS1 | `AssetManager` subsystem (after `Renderer`): `AssetHandle` (UUID), load/unload, reference counting, per-type importers | Open |
| AS2 | Asset registry file per project (handle → path, type, import settings), so moving a file keeps references | Open |
| AS3 | Asset types: texture, font, sound, scene, prefab, shader; components reference assets by handle (sprite texture, text font, audio clip) | Open. Interim (Oct 20, 2026): `Texture2D` exists and sprites hold a `Ref<Texture2D>` saved as a path, marked `TODO(assets)` |
| AS4 | Hot reload for every asset type through `FileWatcher` (shaders already reload) | Partly: shaders |
| AS5 | Editor: Project window thumbnails, drag assets onto component fields, import settings in the inspector | Partly: drag prefabs and scenes; drag images onto a sprite's texture field (by path) |

### Tasks

Recommended order; the reasons and details are on [Architecture](Architecture#planned-asset-system). Code that references a texture today is marked `TODO(assets)` (search for it).

- [x] `Texture2D` resource from `ImageSpecification` + `TextureProperties` on VMA; `Texture2D::LoadFromFile` (stb_image), shared by file while alive (Oct 20, 2026)
- [x] Interim: `SpriteRendererComponent::Texture` is a `Ref<Texture2D>`, saved as a path relative to the asset folder; inspector field and drag from the Project window (Oct 20, 2026)
- [ ] `AssetHandle` (`UUID`) and `AssetType` enum in `Asset/Asset.h`; `Asset` base with `GetType()`; `Texture2D` derives from it
- [ ] `AssetRegistry` file per project (`Assets/AssetRegistry.hyr`, YAML): handle → relative path, type, import settings (texture: filter, wrap, sRGB); rebuilt by scanning the asset folder when the project opens, existing files keep their handle
- [ ] `AssetManager` subsystem after `Renderer` (`Init`/`Shutdown` from `Application`; the application tells it which project opened): `GetAsset<T>(handle)` → `Ref<T>` (loaded on first use, cached), `ImportAsset(path)` → handle, `IsAssetHandleValid`; takes over `LoadFromFile`'s sharing. Update [Subsystems](Subsystems)
- [ ] Importers: texture (stb_image → `Texture2D`), scene, prefab; later font and audio clip
- [ ] `SpriteRendererComponent::Texture` becomes `AssetHandle`; `SceneRenderer` resolves it (null → white); `EntitySerializer` saves the handle, still reads old `Texture: <path>` keys (imports the file), and stops including `Project.h`
- [ ] Project window: registered assets with thumbnails (ImGui texture per `Texture2D`), drag handles; texture import settings in the inspector (nearest filtering for pixel art)
- [ ] Hot reload: `FileWatcher` per loaded file → re-import into the same handle; old images freed through the deletion queue (A3)
- [ ] Later: async loading on the `JobScheduler` (C3) with a placeholder; asset pack for `Dist` (RT7)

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

### Tasks

**Setup (P1)**
- [ ] Add `erincatto/box2d` (v3) as a submodule under `Hydro/vendor/box2d`; premake static-lib project, link from `Hydro`
- [ ] `PhysicsEngine` subsystem (after `ScriptEngine` in the planned order): global settings (gravity default, velocity/position iterations → sub-steps)
- [ ] `PhysicsScene` (one `b2WorldId`) owned by the runtime scene: created in `PlayScene` / runtime start, destroyed with the scene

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
| U1 | **Text**: FreeType (with msdfgen/msdf-atlas-gen for sharp scaling) → `Font` asset with a glyph atlas texture; `Renderer2D::DrawString`; kerning, line breaks, alignment, UTF-8 | Open (needs AS1, R5 textures) |
| U2 | **Canvas**: `CanvasComponent` (screen space overlay / world space, reference resolution and scale mode), drawn into the view after the scene with its own orthographic camera | Open |
| U3 | **Layout**: `RectTransformComponent` (anchors, pivot, size, offsets) resolved by a UI layout system; later horizontal/vertical/grid layout groups | Open |
| U4 | **Visuals**: `UIImageComponent` (texture, colour, nine-slice), `UITextComponent` (font, size, colour, alignment) | Open |
| U5 | **Interaction**: UI event system (hover, press, click, drag, focus) from `Input` in the Game window / runtime; draw order decides who gets the click | Open |
| U6 | **Widgets**: button, toggle, slider, scrollbar/scroll view, input field, dropdown; callbacks to scripts | Open |
| U7 | Editor: create UI entities, edit rect transforms in the Editor window, preview in the Game window | Open |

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

## Architecture and code quality

Agreed on October 19, 2026 after reviewing the engine and editor against the [Coding conventions](Coding-Conventions). The reasons are on [Architecture](Architecture#agreed-changes). Order: **A1 + A2** (tooling, CI) → **A3 + A4** (deletion queue, RAII, `Scope`; done Oct 20, 2026) → **A5** (`SystemContext`) before physics; the rest when you touch the area.

| ID | Item | Status |
| --- | --- | --- |
| A1 | Tooling: `.clang-format`, `.editorconfig`, `.gitattributes`; `/W4` for `Hydro` and `Oxygen` with vendored code excluded; warnings as errors once clean | Partly (Oct 19, 2026): the files, `/W4`, external include dirs and the `FatalWarnings` switch are in; the GCC `-Wall -Wextra` warnings are fixed. Left: an MSVC build at `/W4`, its remaining warnings, then `FatalWarnings = true` |
| A2 | Tests and CI: doctest project, GitHub Actions build | Open |
| A3 | RAII for the six wrappers with `Destroy()`, plus a per-frame deletion queue (`Renderer::SubmitResourceFree`) | Done (Oct 20, 2026): every Vulkan resource frees itself through the queue; no `Destroy()` and no mid-frame `Renderer::WaitIdle` left |
| A4 | `Scope` instead of `Ref` for owned GPU objects (17 members); users get `T&` | Done (Oct 20, 2026): no `Ref<Vulkan...>` members left; `Renderer::GetRendererContext()`, `GetVulkanDevice()`, `GetPhysicalDevice()` and `GetVulkanSwapChain()` return references |
| A5 | `SystemContext` + ordered stage list in `Scene` (Scripts → Physics → Transforms → Render submission); finishes E5 | Open |
| A6 | Component registry (name, save/load, inspector draw); finishes E4's "one list" | Open |
| A7 | No Vulkan in `Renderer/` headers; `RenderView` returns an `ImTextureID` | Open |
| A8 | No asset paths in the engine: white texture made in code, engine resources folder or shader library (needed by RT1) | Partly (Oct 20, 2026): white texture made in code |
| A9 | `LayerStack` owns `Scope<Layer>`; `VK_CHECK_RESULT` asserts ([#35](https://github.com/joelnl74/Hydro/issues/35)); typed dispatch + `Handled` ([#38](https://github.com/joelnl74/Hydro/issues/38), C2); `Entity` asserts (E6) | Open |
| A10 | Naming: `m_PascalCase` members, PascalCase spec fields, misspelled names, `enum class` | Open |
| A11 | Const and ownership in signatures; `"Hydro/..."` include paths | Partly (Oct 19, 2026): vendored headers (`entt.hpp`, `stb_image.h`, `tiny_obj_loader.h`) come through include directories instead of `vendor/` paths |
| A12 | Remove global and static handles ([#50](https://github.com/joelnl74/Hydro/issues/50)); one memory path through VMA with persistently mapped dynamic buffers ([#34](https://github.com/joelnl74/Hydro/issues/34)) | Partly (Oct 20, 2026): every engine buffer and image is allocated through VMA (the raw `vkAllocateMemory` path went with `VullkanTexture`). Left: static instance/device handles, persistent mapping |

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
- [ ] `RenderView::GetImGuiTexture()` returns `ImTextureID`; `Renderer.h`, `Renderer2D.h`, `RenderView.h` stop including `vulkan.h` (forward-declare or move to `Platform/Vulkan`)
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
