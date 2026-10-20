# Code review, October 2026

A full review of the engine and editor at commit `e046ee1` on `dev/ecs`: about 6,000 lines in `Hydro/src` and `Oxygen/src`, excluding the vendored ImGui backends. It found **56 issues**. What is still open is tracked on [Known issues](Known-Issues), and the follow-up work on the [Roadmap](Roadmap).

## Critical bugs

| # | Bug | Status |
| --- | --- | --- |
| 1 | Swapchain resize re-created the render pass, command pool, command buffers, semaphores, fences and sampler without destroying the old ones, then created image views and framebuffers twice | Fixed (PR #27): `VulkanSwapChain::Recreate` rebuilds only size-dependent objects |
| 2 | Validation was silently off: GLFW's extension list overwrote the debug-utils extension, so the debug messenger was never created; the layer was also enabled in Release | Fixed (PR #27) |
| 3 | `VulkanImage` used `VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL` as usage and aspect flags; the file constructor never copied pixels into the image | Fixed (PR #26 for attachments, PR #27 for file uploads) |
| 4 | Renderer2D shared one vertex buffer and one offscreen image across frames in flight, with no synchronisation to the ImGui pass; the index buffer was uploaded at half size | Fixed (PR #26 per-frame resources and index size; PR #27 one command buffer per frame) |
| 5 | Native scripts stored `this` (inside a moving EnTT pool) and the address of a stack variable | Fixed (PR #27): `ScriptableEntity` + data-only `NativeScriptComponent` |
| 6 | `Application::PushOverlay` called `PopOverlay` | Fixed (PR #27) |

## Other outcomes

- **Swapchain split.** `VulkanSwapChain` now only presents. Per-frame objects moved to `VulkanFrameContext`, the surface to `VulkanRendererContext`, and the frame loop to `Renderer` (see [Architecture](Architecture)).
- **`!` → `== false`.** Every logical-not operator in the engine and editor is replaced with `== false` / `== nullptr`, now a [coding convention](Coding-Conventions).
- **Documentation.** The architecture, resource-creation and scene/ECS rules are written down in `docs/` and this wiki, and enforced by the `hydro-engine-architecture` Claude skill.
- **Follow-up: RAII and deletion queue (Oct 20, 2026).** The review's ownership findings are closed: every Vulkan resource frees itself in its destructor through `Renderer::SubmitResourceFree`, owners hold `Scope`s, and nothing waits for the GPU mid-frame any more (Roadmap A3, A4; see [Resource creation](Resource-Creation#ownership)).
- **Verification.** Every engine and editor source file passes a GCC syntax check against Vulkan headers 1.3.296. An MSVC build and a run with validation enabled are still to be done before merging PR #27.
