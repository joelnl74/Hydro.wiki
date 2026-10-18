# Roadmap

Next steps for the scene, ECS, editor and rendering, with status as of October 18, 2026. New work follows the [Coding conventions](Coding-Conventions).

## Recommended next steps

Updated October 18, 2026, after cameras, play mode, render views, the script registry and the Console landed. In order:

1. **Build and validate.** A lot changed without an MSVC build: build Debug, run with validation on, press Play/Stop, resize the Editor and Game windows, toggle wireframe and hot-reload a shader. Make `VK_CHECK_RESULT` assert in Debug first, so failures stop at the call (see [Known issues](Known-Issues)).
2. **Safer entities (S1, E6).** `GetEntityByUUID`, `DuplicateEntity`, a private registry with `View<Ts...>()`, and `Entity` asserts. This unblocks keeping the selection across Play/Stop, duplicating in the editor, and scripts finding other entities.
3. **Editor workflow (ED1–ED3).** Click-to-select in the Editor window (entity-ID attachment, R4), a transform gizmo (ImGuizmo: Hydro's premake already has a filter for `vendor/ImGuizmo`, add it as a submodule), Ctrl+D duplicate and focus-on-selection. The biggest day-to-day improvement for building scenes.
4. **Textured sprites (R5, E4).** `VullkanTexture` through VMA with `ImageSpecification` + `TextureProperties` (Medium issue), a texture asset in `SpriteRendererComponent` (so `TilingFactor` means something), and sprite sort order.
5. **Hierarchy (S3).** `RelationshipComponent`, world transforms with a dirty flag, a real tree in the Hierarchy window.
6. **Scripts, next steps (E7).** A game module DLL with script reload, then script fields shown in the inspector and saved.
7. **Rendering foundation (R3, R7), then 3D (R9).** Decide on Vulkan 1.3 (dynamic rendering, synchronization2), add depth, a growing descriptor allocator, then meshes.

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
