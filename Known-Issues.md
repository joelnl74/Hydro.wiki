# Known issues

Open bugs and gaps on `main` once [PR #27](https://github.com/joelnl74/Hydro/pull/27) is merged, from the [October 2026 code review](Code-Review-2026-10). When you fix one, remove its row in the same pull request.

## Open

| Priority | Where | Problem | Suggested fix |
| --- | --- | --- | --- |
| High | `VulkanDescriptorBuilder::BindImage` | The texture binding is a 32-element array, but the pool reserves only 2 descriptors and only element 0 is written. 32 heap-allocated image infos leak per call. | Size the pool for 32 × frames in flight; write all 32 slots (white texture as filler) or use partially-bound descriptors; keep the infos in a member vector. |
| High | `Renderer3D` | The pipeline layout (stride 40) doesn't match `Vertex` (36 bytes). Missing texcoords are read out of bounds. `viking.obj` is loaded at startup but never drawn. | Match the layout to `Vertex`; guard `texcoord_index == -1`; don't load a mesh in `Renderer::Init`. |
| High | `VulkanPipeline` | `Topology`, culling, depth, wireframe and line width in `PipelineSpecification` are ignored. No alpha blending. A null `descriptorSet` is dereferenced. | Map every spec field into the create info; enable blending for 2D; build the layout from an optional list of set layouts. |
| High | `Hydro/premake5.lua` | The `configurations:Distribution` filter never matches the `Dist` configuration, so Dist builds get no `HY_DIST`, no optimisation and no shaderc/SPIRV-Cross links. | Rename the filter to `Dist`. |
| Medium | `VullkanTexture` | Each upload does 3 submits, each followed by `vkQueueWaitIdle`. Memory comes from raw `vkAllocateMemory` instead of VMA. It ignores `TextureProperties`. | One upload command buffer; VMA; take `ImageSpecification` + `TextureProperties`. |
| Medium | `VulkanCheckResult` | Logs failures but never asserts, so execution continues after a failed call. | Add `HY_CORE_ASSERT` and assert in Debug. |
| Medium | `Camera` | `SetPosition`/`SetRotation` have no effect; members are uninitialised. No `GLM_FORCE_DEPTH_ZERO_TO_ONE`. | View = inverse(transform), recalculated in the setters; define the GLM flags in premake. |
| Medium | Delta time | Scripts get `0.0f`. The application loop doesn't pass frame time to `Scene::OnUpdate`. | Time the frame in `Application::Run` and pass it through `Layer::OnUpdate`. |
| Medium | Events | `Event::Handled` is never checked. `MouseButtonEvent` stores an `int`, and `KeyTypedEvent` stores a codepoint as a `KeyCode`. | Stop propagation on `Handled`; use proper types. |
| Medium | `Window::SetVSync` | Calls `glfwSwapInterval`, which does nothing without a GL context. | Forward to `VulkanSwapChain::SetVSync` and recreate. |
| Medium | Scene scripts | Adding a `NativeScriptComponent` from inside a script's `OnCreate`/`OnUpdate` invalidates the reference being iterated. | Defer structural changes until after the script system. |
| Medium | Shutdown | `EventDispatcher` is never deleted, `Log::Shutdown` is never called, and the editor's `SceneRenderer` leaks. | Delete them in `Application::ShutDown`; use `Scope<SceneRenderer>`. |
| Medium | Scene | `SceneRenderer::RenderScene` uses an owning group, not a view. `Scene::m_Registry` is public. There's no `DestroyEntity`. | See the [Roadmap](Roadmap) (S1, E3). |
| Low | `VulkanDescriptorBuilder` | Pool sizes are appended per binding instead of summed. `Begin()` hard-codes 2 frames. | Sum per type; use `MAX_FRAMES_IN_FLIGHT`. |
| Low | `UUID` | `UUID(long)` is declared but never defined, and `long` is 32-bit on Windows. | `UUID(uint64_t)`, defined. |
| Low | `Base.h` | `BIT(x)` has no parentheses around `x`. | `(1u << (x))`. |
| Low | Vendored EnTT / VMA | Old APIs (`registry.has`, `each`, `VmaStats`). | Pin versions and plan the upgrade. |
| Low | `compile.bat` | Hard-coded Vulkan SDK path. | Use `%VULKAN_SDK%`, or compile at runtime with shaderc. |
| Low | `VulkanRenderCommandBuffer`, `VulkanBuffer` | Unused since PR #27. | Delete them. |
| Low | `VulkanSwapChain` | The present render pass isn't rebuilt if the surface format changes on recreate (rare, e.g. toggling HDR). | Compare formats in `Recreate`. |
| Low | `HierachyWindow.cpp` | The entity name is passed to `TreeNodeEx` as a format string, so a `%` in a name breaks it. | Pass `"%s", name`. |
| Low | `VulkanRendererContext` | `VkInstance` and the device are `static` members. | Pass the context explicitly. |
| Low | Warnings | Unused locals in `WindowsWindow.cpp` / `VulkanPipeline.cpp`; `-Wreorder` in `VertexBufferElement` and `TransformComponent`. | Clean up. |

## Recently fixed

| Fixed in | Issue |
| --- | --- |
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
