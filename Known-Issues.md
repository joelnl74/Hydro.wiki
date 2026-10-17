# Known issues

Open bugs and gaps, from the [October 2026 code review](Code-Review-2026-10) and later work. When you fix one, remove its row in the same pull request.

## Open

| Priority | Where | Problem | Suggested fix |
| --- | --- | --- | --- |
| High | `VulkanDescriptorBuilder::BindImage` | The texture binding is a 32-element array, but the pool reserves only 2 descriptors and only element 0 is written. 32 heap-allocated image infos leak per call. | Size the pool for 32 × frames in flight; write all 32 slots (white texture as filler) or use partially-bound descriptors; keep the infos in a member vector. |
| High | `Renderer3D` | The pipeline layout (stride 40) doesn't match `Vertex` (36 bytes). Missing texcoords are read out of bounds. `viking.obj` is loaded at startup but never drawn. | Match the layout to `Vertex`; guard `texcoord_index == -1`; don't load a mesh in `Renderer::Init`. |
| Medium | `VullkanTexture` | Each upload does 3 submits, each followed by `vkQueueWaitIdle`. Memory comes from raw `vkAllocateMemory` instead of VMA. It ignores `TextureProperties`. | One upload command buffer; VMA; take `ImageSpecification` + `TextureProperties`. |
| Medium | `VulkanCheckResult` | Logs failures but never asserts, so execution continues after a failed call. | Add `HY_CORE_ASSERT` and assert in Debug. |
| Medium | `Camera` | `SetPosition`/`SetRotation` have no effect; members are uninitialised. No `GLM_FORCE_DEPTH_ZERO_TO_ONE`. | View = inverse(transform), recalculated in the setters; define the GLM flags in premake. |
| Medium | Events | `Event::Handled` is never checked. `MouseButtonEvent` stores an `int`, and `KeyTypedEvent` stores a codepoint as a `KeyCode`. | Stop propagation on `Handled`; use proper types. |
| Medium | Scene scripts | Adding a `NativeScriptComponent` from inside a script's `OnCreate`/`OnUpdate` invalidates the reference being iterated. | Defer structural changes until after the script system. |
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
| Low | `Core/DeltaTime.h`, `Core/LayerController.h/.cpp` | `DeltaTime.h` is unused since the `Time` subsystem; `LayerController` files are forwarding stubs left by the rename to `LayerStack`. | Delete them. |
| Low | `VulkanDevice`, `VulkanSwapChain` | Set up in the constructor (+ `Create`) instead of `Init`, unlike the other renderer parts. | Move to `Init` / `Shutdown` (see [Subsystems](Subsystems#known-gaps)). |
| Low | Warnings | Unused locals in `WindowsWindow.cpp` / `VulkanPipeline.cpp`; `-Wreorder` in `VertexBufferElement` and `TransformComponent`. | Clean up. |

## Recently fixed

| Fixed in | Issue |
| --- | --- |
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
