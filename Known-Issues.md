# Known issues

Open bugs and gaps, from the [October 2026 code review](Code-Review-2026-10) and later work (updated October 27, 2026). When you fix one, remove its row in the same pull request.

## Open

| Priority | Where | Problem | Suggested fix |
| --- | --- | --- | --- |
| Medium | `VulkanCheckResult` | Logs failures but never asserts, so execution continues after a failed call. | Add `HY_CORE_ASSERT` and assert in Debug. |
| Medium | Events | `Event::Handled` is never checked. `MouseButtonEvent` stores an `int`, and `KeyTypedEvent` stores a codepoint as a `KeyCode`. | Stop propagation on `Handled`; use proper types. |
| Medium | Scene | `Scene::m_Registry` is public; the editor reads it directly. | See the [Roadmap](Roadmap) (S1). |
| Low | Vendored EnTT / VMA | Old APIs (`registry.has`, `each`, `VmaStats`). | Pin versions and plan the upgrade. |
| Low | `VulkanSwapChain` | The present render pass isn't rebuilt if the surface format changes on recreate (rare, e.g. toggling HDR). | Compare formats in `Recreate`. |
| Low | Dead files | `Core/DeltaTime.h` is unused since the `Time` subsystem; `Oxygen/src/EditorWindows/ContentWindow.h` is empty. | Delete them and regenerate the projects (`scripts/Win-GenProjects.bat`). |
| Low | `VulkanDevice`, `VulkanSwapChain` | Set up in the constructor (+ `Create`) instead of `Init`, unlike the other renderer parts. | Move to `Init` / `Shutdown` (see [Subsystems](Subsystems#known-gaps)). |
| Low | Oxygen demo galaxy | The 50k stars are created in the first scene, then the project's start scene replaces it, so the stars are gone and only the saved "Galaxy" entity remains. | Create the stars after the start scene loads (or from a script/system once they can be saved). |
| Low | `RenderView` | Its ImGui textures stay in ImGui's descriptor pool until ImGui shuts down (the vendored ImGui has no `RemoveTexture`), and a scene shown in two windows is submitted twice. | Upgrade ImGui; later, submit once and draw into several views. |
| Low | Warnings | `/W4` is on since Oct 19, 2026 and the GCC `-Wall -Wextra` warnings are fixed, but MSVC hasn't built at `/W4` yet: expect conversion warnings (C4244/C4267) and warnings in files GCC couldn't check (`WindowsWindow.cpp`, `VulkanShader.cpp`, the ImGui layer). | Fix them, then set `FatalWarnings = true` (Roadmap A1). |
| Low | Engine assets | `Renderer2D` loads `assets/shaders/vertex.vert`, `fragment.frag`, `light.frag`, `shadow.frag`, `composite.vert` and `composite.frag` from the application's folder, so a game without those files can't start (the white texture is made in code since Oct 20, 2026). | Engine resources folder or shader library (Roadmap A8). |
| Medium | Sprite textures | Saved by asset handle (with the path as fallback), but components still hold a `Ref<Texture2D>` and `EntitySerializer` loads textures itself; a texture missing at load is dropped when the scene is saved again; scenes from before handles only gain them when re-saved; sampling options (nearest for pixel art) aren't saved; loading is synchronous. | `AssetHandle` + asset registry + `AssetManager` (Roadmap AS1–AS5, steps on [Architecture](Architecture#asset-system)). |
| Low | Texture cache | The `AssetManager` keeps every texture it loaded until the project closes; nothing is unloaded before that, because scenes refer to textures by handle. After a rename a texture already held keeps its old `GetPath()` until it is loaded again. | Reference-counted unloading (Roadmap AS1/AS7, steps on [Architecture](Architecture#asset-system)). |
| Low | Scene switching | Only Oxygen applies `SceneTransition` requests (`EditorLayer::ProcessSceneTransition`). A standalone runtime has to implement the same stack, or `Push` / `Pop` from a script does nothing there. A suspended scene keeps its physics world allocated. | Part of the runtime (Roadmap RT1, RT5). |
| Low | Physics | Components are read once when a body is made: changing a collider, body type or scale during play does not change the live body. Collider outlines show only in the Editor window. No interpolation between the 60 Hz steps, no raycasts, no force or impulse helpers. | See [Physics plan](Physics-Plan#whats-left) and Roadmap P5, P7, P14. |
| Medium | Diorama walking (`DioramaGround`, `DioramaWalkScript`) | The ground under the player is the top of built-in shapes or a model's **bounding box**, and blocking is 2D box footprints: no capsule, no slopes, no curved bridges or caves, and a model's highest point is its ground everywhere. Fine for today's terraces and stairs, not for the V9 re-stage. | Jolt world collision and a character controller: [World collision plan](World-Collision-Plan) (WC1–WC2). |
| Low | `LayerStack` | Owns layers through raw `new`/`delete`. | `Scope<Layer>` (Roadmap A9). |
| Medium | 2D lighting | Not built with MSVC or run on a GPU yet: only g++ syntax and shader checks (`scripts/check.sh`) have passed, so the light buffer pass, composite and shadow pass are untested with validation layers. | MSVC `/W4` build, then a run with validation on a scene with a global light, point lights and shadows (with Roadmap A1). |
| Low | 2D lighting | The whole view is lit: the clear colour and every sprite. There is no unlit layer, emissive sprite, normal map or spot light. With only point lights everything else is black, and the editor view is dark too. | Light layers / sprite materials (Roadmap D1, R11); for now add a global light or switch **Lighting** off in **Render Settings**. |
| Low | 2D shadows | Only blob shadows (`Shadow2DComponent`): not cast from lights, tiles, walls or other sprites, and they darken ambient light too. | Shadow casters from sprite outlines or colliders (Roadmap D1). |
| Low | 2D lighting | The light buffer is full resolution; at most 1024 lights and 1024 shadows per view and frame (the rest are dropped with one warning). | Half-resolution option; light culling and a storage buffer (RA4, R13). |
| Low | ImGui platform windows | The deletion queue only waits on the main frame's fence. Windows dragged outside the main window are submitted separately by ImGui, so after a `RenderView` resize such a window's previous submission could in theory still sample the old image. Not seen in practice. | Render platform windows through `Renderer` (with the ImGui upgrade). |
| Medium | `StatueVillage` | The scene and its regenerated art (Oct 24, 2026) were checked offline only: an MSVC build and a run in the editor are still needed, then a screenshot against the reference. Lit windows and lamp glass are darkened by the light buffer like any sprite (no emissive layer, MF1). The old pack sprites (`StatueVillage/Sheets/`, `Terrain/Pond_Edge_*`, and the pack-named files in `Buildings/`, `Characters/`, `Nature/`, `Props/`) are no longer used. | Run it; delete the unused pack files. |
| Low | `StatueVillage` ground | The terrain is one 1920x1152 texture baked by `scripts/statue_village/gen_village.py` (there is no tilemap), so it is edited by changing the script, not in the editor. ~50 separate textures load for the props (no atlas for Single sprites, #85). | A tilemap component (#92) and an atlas import (#85). |
| Medium | Engine features | The `StatueVillage` demo needed 22 things the engine does not have (emissive sprites, shadow casters, sorting layers, tilemaps, script fields, screenshot capture ...), each worked around in a script or by hand. | See [Missing features](Missing-Features) and issues #87–#104. |

## Recently fixed

| Fixed in | Issue |
| --- | --- |
| Oct 26, 2026 (#129) | Host-visible buffers ([#62](https://github.com/joelnl74/Hydro/issues/62)): `VulkanBuffer` keeps them persistently mapped and flushes after `SetData`; per-frame data in `PerFrameBuffers` (3D renderer MVP, M2a) |
| Oct 21–25, 2026 | Script safety (#40): scripts run from a snapshot of the entities; `DestroyEntity`, `RemoveScript` and `RemoveScripts` called from a script are deferred to the end of the stage, so a script can destroy its own entity; `~Scene` is safe. `Entity` asserts when the handle or component is missing and has `IsValid()`. The hierarchy selection survives Play and Stop (re-selected by UUID with `Scene::GetEntityByUUID`) |
| Oct 24, 2026 | `StatueVillage` art: the cut-out pack sprites (holes in tree foliage, missing wood on the market stall, see-through pixels in the house roofs, a pond without a stone rim) are replaced by a clean pixel-art set drawn in code by `scripts/statue_village/` (binary alpha, no fringe); the roads wander, the plaza edge is irregular, and every villager walks a 4-direction waypoint loop. |
| Found fixed Oct 24, 2026 | `BIT(x)` is parenthesised (`(1u << (x))`, [#45](https://github.com/joelnl74/Hydro/issues/45)); `compile.bat` uses `%VULKAN_SDK%` ([#47](https://github.com/joelnl74/Hydro/issues/47)); the `Core/LayerController.*` stubs and `Platform/Vulkan/VulkanCommandBuffer.*` are gone |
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
