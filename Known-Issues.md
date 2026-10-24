# Known issues

Open bugs and gaps, from the [October 2026 code review](Code-Review-2026-10) and later work. When you fix one, remove its row in the same pull request.

## Open

| Priority | Where | Problem | Suggested fix |
| --- | --- | --- | --- |
| Medium | `VulkanCheckResult` | Logs failures but never asserts, so execution continues after a failed call. | Add `HY_CORE_ASSERT` and assert in Debug. |
| Medium | Events | `Event::Handled` is never checked. `MouseButtonEvent` stores an `int`, and `KeyTypedEvent` stores a codepoint as a `KeyCode`. | Stop propagation on `Handled`; use proper types. |
| Medium | Scene scripts | Adding or removing a `NativeScriptComponent`, binding another script to the same entity, or destroying an entity from inside a script's `OnCreate`/`OnUpdate` invalidates what the script system is iterating. | Queue structural changes and apply them after the script system. |
| Medium | Scene | `Scene::m_Registry` is public; the editor reads it directly. | See the [Roadmap](Roadmap) (S1). |
| Low | `Base.h` | `BIT(x)` has no parentheses around `x`. | `(1u << (x))`. |
| Low | Vendored EnTT / VMA | Old APIs (`registry.has`, `each`, `VmaStats`). | Pin versions and plan the upgrade. |
| Low | `compile.bat` | Hard-coded Vulkan SDK path. | Use `%VULKAN_SDK%`, or compile at runtime with shaderc. |
| Low | `VulkanSwapChain` | The present render pass isn't rebuilt if the surface format changes on recreate (rare, e.g. toggling HDR). | Compare formats in `Recreate`. |
| Low | Dead files | `Core/DeltaTime.h` is unused since the `Time` subsystem; `Core/LayerController.h/.cpp` are forwarding stubs left by the rename to `LayerStack`; `Oxygen/src/EditorWindows/ContentWindow.h` is empty. `Platform/Vulkan/VulkanCommandBuffer.*` were emptied on Oct 20, 2026 (one-off uploads moved to `VulkanDevice::SubmitImmediate`) but the files still need deleting. | Delete them and regenerate the projects (`scripts/Win-GenProjects.bat`). |
| Low | `VulkanDevice`, `VulkanSwapChain` | Set up in the constructor (+ `Create`) instead of `Init`, unlike the other renderer parts. | Move to `Init` / `Shutdown` (see [Subsystems](Subsystems#known-gaps)). |
| Low | Oxygen demo galaxy | The 50k stars are created in the first scene, then the project's start scene replaces it, so the stars are gone and only the saved "Galaxy" entity remains. | Create the stars after the start scene loads (or from a script/system once they can be saved). |
| Low | Play mode | The hierarchy selection is cleared on Play and Stop. | Re-select by UUID once `Scene::GetEntityByUUID` exists (S1). |
| Low | `RenderView` | Its ImGui textures stay in ImGui's descriptor pool until ImGui shuts down (the vendored ImGui has no `RemoveTexture`), and a scene shown in two windows is submitted twice. | Upgrade ImGui; later, submit once and draw into several views. |
| Low | Warnings | `/W4` is on since Oct 19, 2026 and the GCC `-Wall -Wextra` warnings are fixed, but MSVC hasn't built at `/W4` yet: expect conversion warnings (C4244/C4267) and warnings in files GCC couldn't check (`WindowsWindow.cpp`, `VulkanShader.cpp`, the ImGui layer). | Fix them, then set `FatalWarnings = true` (Roadmap A1). |
| Low | Engine assets | `Renderer2D` loads `assets/shaders/vertex.vert` and `fragment.frag` from the application's folder, so a game without those files can't start (the white texture is made in code since Oct 20, 2026). | Engine resources folder or shader library (Roadmap A8). |
| Medium | Sprite textures | Saved by asset handle (with the path as fallback), but components still hold a `Ref<Texture2D>` and `EntitySerializer` loads textures itself; a texture missing at load is dropped when the scene is saved again; scenes from before handles only gain them when re-saved; sampling options (nearest for pixel art) aren't saved; loading is synchronous. | `AssetHandle` + asset registry + `AssetManager` (Roadmap AS1–AS5, steps on [Architecture](Architecture#asset-system)). |
| Low | Texture cache | The `AssetManager` keeps every texture it loaded until the project closes; only `UnloadUnused()` (called by the Project window after thumbnails) frees ones nobody holds. After a rename a texture already held keeps its old `GetPath()` until it is loaded again. Animation sets still use their own cache. | Reference-counted unloading and animation sets through the manager (Roadmap AS1, steps on [Architecture](Architecture#asset-system)). |
| Low | `LayerStack` | Owns layers through raw `new`/`delete`. | `Scope<Layer>` (Roadmap A9). |
| Low | ImGui platform windows | The deletion queue only waits on the main frame's fence. Windows dragged outside the main window are submitted separately by ImGui, so after a `RenderView` resize such a window's previous submission could in theory still sample the old image. Not seen in practice. | Render platform windows through `Renderer` (with the ImGui upgrade). |

## Recently fixed

| Fixed in | Issue |
| --- | --- |
| Oct 20, 2026 | Vulkan device access ([#50](https://github.com/joelnl74/Hydro/issues/50)): the instance and device are members of `VulkanRendererContext` (no statics); backend code reaches the device with `Renderer::GetVulkanDevice()` instead of `Renderer::GetRendererContext().GetVulkanDevice()`, and `VulkanAllocator::Init` takes the instance as a parameter. One-off uploads (texture pixels, the ImGui font atlas) go through `VulkanDevice::SubmitImmediate`, which waits on its own fence instead of `vkQueueWaitIdle`; `VulkanCommandBuffer` and the public upload-pool getter are gone. `Renderer` and `Renderer2D` read the cached GPU properties instead of querying them again |
| Oct 20, 2026 | RAII and deletion queue (Roadmap A3, A4): `Renderer::SubmitResourceFree` frees GPU objects after the frames in flight; `VulkanVertexBuffer`, `VulkanIndexBuffer`, `VulkanUniformBuffer`, `VulkanDescriptorBuilder` and `VulkanPipeline` free themselves in their destructor (no more `Destroy()`); `VulkanImage` and `VulkanRenderPass` free through the queue; no `Ref<Vulkan...>` members left. Shader hot reload, the wireframe toggle and `RenderView` resizes no longer call `Renderer::WaitIdle` mid-frame. `Renderer2D`'s `TexturesInFlight` is gone (the queue keeps images alive). Dead code removed: `VullkanTexture`, `VulkanBuffer`, `VulkanRenderCommandBuffer`, `Renderer3D`'s unreachable code |
| Oct 20, 2026 | Sprites had no textures: `SpriteRendererComponent::Texture` (`Ref<Texture2D>`), 32 texture slots per draw with a new draw call when they run out, textures kept alive until the GPU is done; `TilingFactor` works; the quad shader honours vertex alpha; images were going to be upside down (texture coordinates fixed); the white texture is made in code |
| Oct 19, 2026 | Compiler warnings: `-Wreorder` in `VertexBufferElement`, unused locals in `VulkanPipeline`, `VulkanUniformBuffer`, `VullkanTexture` and `VulkanAllocator::DumpStats` (now logged), unhandled enum values in `ShaderDataTypeToVulkanFormat` (integer and bool attributes now have formats); vendored headers come through include directories |
| Oct 18, 2026 (found during the doc check) | `VulkanDescriptorBuilder`: the 32-slot texture array is sized in the pool and every slot is written; image infos live in a member vector; `Begin` uses `MAX_FRAMES_IN_FLIGHT` |
| Oct 18, 2026 (found during the doc check) | `UUID` takes a `uint64_t`; the hierarchy passes names as `"%s"`; `Renderer3D`'s vertex layout matches `Vertex` and it no longer loads a mesh at startup |
| Oct 18, 2026 | Native scripts weren't saved: `ScriptRegistry` names them, and scenes/prefabs store the names ([#43](https://github.com/joelnl74/Hydro/issues/43)) |
| Oct 18, 2026 | `Camera` setters did nothing and the depth range was OpenGL's: replaced by `Camera` projections (`*_ZO`, Y flip), `SceneCamera`/`CameraComponent` and `EditorCamera` |
| Oct 18, 2026 | `SceneRenderer` used an owning group; it now uses a view |
| Oct 18, 2026 | `Window::SetVSync` did nothing: vsync is now `RendererSettings::VSync` and recreates the swapchain |
| Oct 18, 2026 | Shutdown leaks: `EventDispatcher`, `Log`, the editor's `SceneRenderer`, and the active project are now released explicitly |
| Oct 18, 2026 | Scripts got a delta time of 0: `Time::GetDeltaTime()` is passed through `Layer::OnUpdate` |
| Oct 2026 | `VulkanPipeline` ignored topology, culling, depth, wireframe, line width and blending |
| Oct 2026 | Dist builds didn't match the `configurations:Dist` premake filter |
| PR #26 | Index buffer uploaded at half size |
| PR #26 | Renderer2D quad limit and flushing mid-frame (batches are allocated on demand) |
| PR #26 | Editor viewport target stretched (target now follows the panel size) |
| PR #26 | One offscreen image and vertex buffer shared by both frames in flight |
| PR #27 | Swapchain resize leaked the render pass, pools, buffers, semaphores, fences and sampler |
| PR #27 | Validation and the debug messenger were never enabled |
| PR #27 | `VulkanImage` used layout enums as flags and never uploaded file images |
| PR #27 | 2D pass and ImGui pass weren't synchronised (now one command buffer) |
| PR #27 | Native scripts held dangling pointers |
| PR #27 | `PushOverlay` popped; ImGui never shut down; layers were detached after the device was destroyed |
| PR #27 | GPU selection required a discrete GPU and ignored present support |
| PR #27 | VSync ignored; 0×0 swapchain on minimise |
