# 3D renderer MVP plan

Started October 25, 2026 (final implementation checks added the same evening); revised the same day with the review in "Hydro 3D Renderer MVP Plan V2", then with render features instead of rendering modes, then with eight review corrections and a codebase check of M0, M1 and S1 ([Codebase check](#codebase-check-m0-m1-s1)). **Approved for implementation** (October 25, 2026). Checked against the working copy on disk. It expands Roadmap R3, R9, R13, R19, RA1–RA4, RA7, RA10 and the [Diorama RPG](https://github.com/joelnl74/Hydro/blob/main/docs/DioramaRPG.md) engine items H3, H4 and the first slice of H5 into one ordered package. Platform: **Windows, Vulkan 1.3.** Tracking: one GitHub issue per step ([Issues](#github-issues)).

**Status (Oct 26, 2026): done.** Every step was built in MSVC and checked in the editor, and the package was merged into `main` in [#129](https://github.com/joelnl74/Hydro/pull/129); the step issues are closed. Sun shadows followed straight after ([After the MVP: sun shadows](#after-the-mvp-sun-shadows), [#130](https://github.com/joelnl74/Hydro/issues/130)); next is the [Post-processing plan](Post-Processing-Plan) (HDR, bloom, emissive sprites, render profiles).

After each merged step, update this page with what actually shipped and anything that differed, as the [Physics plan](Physics-Plan) does.

## Goal

**The smallest renderer that can build the Diorama RPG's "Shrine Glade":** textured static meshes standing on the XY ground, upright pixel-art sprites intersecting them per pixel through one shared depth buffer, the tilted diorama camera, and simple directional, point and spot lighting. A playable mixed 2D/3D diorama, not a general-purpose 3D engine.

**Convention:** right-handed, **Z-up**, ground on XY, **1 unit = 1 metre**. glTF (Y-up) is converted exactly once, at import.

### Done when

1. Orin walks behind and in front of a mesh house and a mesh bridge; upright sprite trees hide him **per opaque pixel** and show what is behind through their transparent pixels. No Y-sort script; correct with the perspective and the orthographic diorama camera.
2. A ledge, stairs, a cliff wall and a bridge are built from engine shapes; a Blender `.glb` prop shows textured, at the right size and the right way up.
3. A sun, the existing lantern point lights and a spot light over the inn's door light **meshes and upright sprites** with the 3D preset; windows and lanterns are emissive. The spot lights surfaces; a visible beam is not required.
4. The top-down village and battle scenes (2D preset) match their baseline screenshots, or every difference is looked at and accepted.
5. Play/Stop, resizing the views, shader hot reload, mesh wireframe and switching camera projection run clean under the validation layers on Windows.
6. Clicking in the Editor window selects what is drawn under the mouse, through cut-out transparency, without stalling a frame.
7. A slow camera pan over the mixed scene stays coherent; pixel shimmer is measured and accepted or reduced before sign-off.

### Not in this package

Shadows (R14, H6; done right after, see [After the MVP: sun shadows](#after-the-mvp-sun-shadows)), HDR and post (R16, H7; the [Post-processing plan](Post-Processing-Plan)), the frame graph (RA6), the low-resolution world (H8), PBR and IBL (R12, R15), skinned meshes (R20), async uploads (RA5), bindless textures, culling, instancing and LODs (R18), mipmaps and texture compression (R17), a full material system (a material editor, shader graphs, several shading models; R11: the MVP has one Standard material and minimal material assets, M4a–M4b), special shaders such as water and foliage sway (H9), FBX, a cooked mesh format (RT8; nothing would read it before the runtime, RT1), and macOS (no MoltenVK path or testing; `dev/mac-support` is not kept in step).

## Where the code is

Verified on disk, October 25, 2026.

| Fact | What it means |
| --- | --- |
| `VulkanRendererContext` asks for `VK_API_VERSION_1_2`; `VulkanPhysicalDevice` reads features with `vkGetPhysicalDeviceFeatures` only | A queried and enabled 1.3 feature chain comes first (RA10) |
| `PipelineSpecification` holds a `VkRenderPass`; it has `DepthTest`/`DepthWrite`, but no target has depth | Pipelines from attachment formats (RA2); targets with optional depth (RA1) |
| `VulkanRenderPass` is one colour image per frame in flight; `Renderer2D` keeps a 1×1 compatibility pass | Replaced by `RenderTarget` in small steps |
| `ImageFormat` has `DEPTH32F`/`DEPTH24STENCIL8`, `VulkanImage::IsDepthFormat` exists | Depth images are easy to add, but cost memory and bandwidth: only views that need them get one |
| `RenderView` is implemented inside `Renderer2D.cpp` (68 KB); `Renderer.h`, `Renderer2D.h`, `RenderView.h` include `vulkan.h` | Moved out so 2D and 3D record into the same view (RA7) |
| Three host-visible buffer classes; no storage buffers or push constants | One buffer class, explicit descriptor lifetimes (RA3, RA4) |
| `Renderer3D` is an empty placeholder; `tinyobjloader` is vendored and unused | Only the static mesh path is built; `tinyobjloader` is removed (M5) |
| `SpriteRendererComponent::Facing`, `Light2DComponent::Height`, Z-up and `DioramaView` exist (H1, H2) | Kept as they are, with their saved data |
| 2D lighting is a screen-space light buffer multiplied over the view | Becomes the 2D light-buffer render feature; forward lighting is a second feature |
| The MVP scene's HUD (prompts, inventory menu, labels) is world-space Billboard sprites that follow the camera (`DioramaView::OnScreen`); there is no runtime UI yet | With shared depth and forward lighting it would be hidden by walls and lit; it needs the overlay feature (M3) |
| There is no way to save what a view renders ([#99](https://github.com/joelnl74/Hydro/issues/99), MF14) | Every before/after comparison in this plan needs it first (step 0) |

## Rules decided before M1

### Render features and presets

Decided October 25, 2026, after comparing Unity URP (renderer features injected at render pass events), Unreal (the Render Dependency Graph), Godot 4 (compositor effects at callback points), Bevy (render graph nodes added by plugins) and Frostbite (FrameGraph). The engine has **no rendering modes** named after a kind of game. It has **render features** that are checked once and then add their passes to the frame, like layers that are validated before use:

```cpp
// A piece of the frame (sprites, the 2D light buffer, depth, meshes, forward lights, the overlay,
// later shadows and post). Checked and set up when the render graph is built, never per frame.
class RenderFeature
{
public:
	virtual ~RenderFeature() = default;
	virtual const char* GetName() const = 0;

	// Problems with the settings, the other features or the GPU, reported like validation messages.
	// An error leaves this feature out of the graph; a warning keeps it.
	virtual void Validate(const RenderGraphContext& context, RenderValidation& out) const = 0;

	// Declares the attachments it needs (depth, entity ID, its own targets) and adds its passes at
	// named stages, each with the resources it reads and writes by name ("SceneColor", "Depth",
	// "LightBuffer", "EntityID"). Each pass records only its own work; it may skip itself on frame
	// data (no lights this frame), never on settings.
	virtual void Setup(RenderGraphBuilder& builder) = 0;
};
```

**Stages** a pass is added at, in order: `BeforeScene` (the 2D light buffer), `Opaque` (opaque meshes, cut-out sprites), `Translucent` (sorted sprites, particles, decals), `AfterLighting` (the 2D light composite), `Overlay` (HUD sprites, editor outlines), `Debug` (gizmos). Within a stage, passes run in feature order, with one exception: **translucent things are never drawn by their features directly.** Each feature adds items to the view's **one translucent list** (sprites, particles, blob shadows, decals, later translucent meshes and water), each with a sort key and its submission order. One translucent pass at the `Translucent` stage sorts the list once and draws it, switching pipelines (sprite, particle, shadow, mesh) where the item type changes. The list is sorted by one of **two policies**, chosen by `SpriteSorting`:

- **`SortOrder` (2D preset):** exactly today's `SceneRenderer` order, kept bit for bit: `SortOrder` first, then flat sprites by Z, then standing sprites and particle emitters from far to near along the camera.
- **`ViewDepth` (3D):** items are grouped into categories drawn in this order: **ground decals** (flat sprites, blob shadows; by `SortOrder`, then submission order), then **world translucents** (sprites, particles, later translucent meshes; back to front by **camera-space depth** of the item's pivot, with `SortOrder` only breaking ties or forming explicit layers, never a global primary key), then **overlays** (HUD; by `SortOrder`). A translucent effect with a high `SortOrder` must not draw over a nearer translucent sprite just because of its number.

Either way, two features' transparent draws interleave correctly instead of one feature drawing all of its own on top of the other's.

**The render graph** (`RenderGraph`, built by `RenderGraphBuilder`): a **fixed-stage RenderGraph v1**. It is deliberately small: a fixed list of stages, passes appended in order, attachments declared up front. It has no dependency tracking between passes, no automatic barriers or resource scheduling, no transient resources, no pass culling, no plugin system and no graph editor; the dependency-aware frame graph (RA6 proper) is planned later, before shadows and post-processing, when passes start reading each other's output. What v1 does: validate every enabled feature, collect their passes in stage order, work out the view's attachment layout from what the features declared (`RenderTargetSpecification`: depth only if a feature asked for it), and fetch the pipelines from the pipeline cache. It is rebuilt only when the view's settings change: scene open, Play, a settings edit, shader hot reload, a view becoming an editor view. **Each pass declares what it reads and writes**, by resource name. Resources are either **produced** in the graph (written by an earlier pass this frame: the light buffer, later shadow maps) or **imported** (made outside it: the view's target images, which ImGui, captures and picking read after the graph; sprite and mesh textures from the asset manager). v1 only checks the declarations: reading a produced resource that no earlier pass writes is a validation error; imported resources are declared as imported and never flagged. The dependency-aware graph (v2, below) uses the same declarations to order passes and insert barriers, so features written now don't change then. Each frame just runs the pass list. Layout transitions stay hand-written in v1 (no automatic barriers), in a small fixed set of places, each checked under validation:

| Transition | Where |
| --- | --- |
| Scene colour → ImGui sampling (same command buffer, before the present pass) | `VulkanRenderTarget::End` (to `SHADER_READ_ONLY_OPTIMAL`) |
| Scene colour → capture copy | `VulkanImageReadback::Record` (to `TRANSFER_SRC` and back) |
| Entity ID → picking copy (M7) | `VulkanRenderTarget::End`, then `VulkanImageReadback::Record` |
| 2D light buffer → composite | The light target's `End`, before the scene pass begins |
| Depth across opaque, cut-out and translucent | None needed: all three are drawn inside the view's one rendering pass. Only a pass that begins rendering again (none in the MVP) would use `DepthLoad = Load` |

**Three kinds of rebuild**, kept apart so none of them waits for the GPU:

- **Pass-list rebuild** (the view's effective settings changed: scene open, Play/Stop, a settings edit): features are validated and set up again; images and pipelines are kept when their layouts don't change.
- **Target recreation** (resize, or a feature now needs another attachment): new images; the old ones go through the deletion queue. Pending captures keep their already-copied pixels; pending picking requests for the old size are dropped (M7).
- **Pipeline invalidation** (shader hot reload, wireframe, a new attachment layout): new pipelines from the cache or built again; the old ones go through the deletion queue. Descriptor sets follow the persistent / per-frame rules (M2).

**Validation** messages go to the Console and the Render Settings window, with the feature's name. An invalid feature is left out and the frame still draws, like a validation layer reporting instead of crashing. The rules in the MVP:

- `Meshes` without `Depth = Shared`: **error**, the Meshes feature is left out.
- A scene with `MeshComponent`s while `Meshes` is off: **warning** (nothing is drawn for them).
- `Lighting = Forward` without `Depth = Shared`: **warning**.
- A setting whose feature isn't built yet (forward lighting before M6, meshes before M4): **error**, "not implemented yet". So the 3D preset is only fully valid once M6 lands; until then scenes that use shared depth set `Lighting = None` (S1) or keep the light buffer.

**Settings** pick the features:

```cpp
enum class DepthMode : uint8_t { Off = 0, Shared };                  // shared by sprites and meshes
enum class SpriteSortMode : uint8_t { SortOrder = 0, ViewDepth };    // painter's order, or along the camera
enum class LightingMode : uint8_t { None = 0, LightBuffer2D, Forward };
enum class SpriteAlphaDefault : uint8_t { Translucent = 0, Cutout }; // for sprites without their own AlphaMode

// Which render features a view uses. Project default in the .hyproj; a scene may override it.
struct RenderFeatureSettings
{
	DepthMode Depth = DepthMode::Off;
	SpriteSortMode SpriteSorting = SpriteSortMode::SortOrder;
	LightingMode Lighting = LightingMode::LightBuffer2D;
	SpriteAlphaDefault DefaultSpriteAlpha = SpriteAlphaDefault::Translucent;
	bool Meshes = false; // MeshComponents are drawn; needs Depth = Shared
};
```

The existing `RendererSettings` options (`Lighting` on/off, `LightFalloff`, `LightBands`, `Shadows`) stay where they are as live switches, read by the light features.

**Presets** fill the settings; single toggles can still be changed afterwards:

| Setting | 2D (default; today's frame) | 3D |
| --- | --- | --- |
| Depth | Off | Shared |
| Sprite sorting | Sort order, then Z | View depth (for translucent sprites; solid ones use the depth buffer) |
| Lighting | 2D light buffer | Forward (directional, point, spot) |
| Default sprite alpha | Translucent | Cut-out |
| Meshes | Off (a validation warning if the scene has any) | On |
| Flat roads, decals, blob shadows | Painter's order | Depth test on, depth write off, decal order and a small offset |
| HUD overlay sprites | Drawn last | Drawn last, unlit, no depth test |

The diorama look (pixel-art sprites in 3D) is the **3D preset plus the scene's content and camera**; it is not an engine setting. Later features a diorama project would turn on (low-resolution world H8, tilt-shift depth of field H7, pixel snapping) are toggles any project can use. The 2D path is not legacy: pure 2D games keep it. If forward lighting can later reproduce the 2D light buffer's look (checked with captures), the light buffer may be reimplemented on it; that is an internal change, not a removed option.

**Where the settings live:**

- **Project:** `ProjectConfig::RenderFeatures`, saved in the `.hyproj`. A project without the key loads as the 2D preset, so every existing project draws as today.
- **Scene:** `SceneRenderSettings { bool OverrideProject; RenderFeatureSettings Features; }`, saved in the scene and copied on Play, because one project mixes them (the village stays 2D, the Shrine Glade is 3D). A scene without it uses the project's.
- **Camera (later):** an override on a camera, for a 2D UI camera over a 3D scene.
- **Render profile asset (later):** a saved feature set that scenes and new projects can share.
- **Editor-only features** come from the view, not the settings: the entity-ID attachment and debug lines exist on the Editor window's view only.

**Render graph roadmap.** The graph grows in steps, each one with the first feature that needs it; features keep the same interface (`Validate`, `Setup`, declared reads and writes) throughout.

| Version | When | Adds | First features that need it |
| --- | --- | --- | --- |
| **v1: fixed stages** | Now (M1c) | Features validated once; passes at fixed stages with declared reads and writes (checked, not scheduled); one sorted translucent list; rebuilt only when settings change | Sprites, 2D light buffer, depth, meshes, forward lights, overlay, editor ID, debug lines |
| **v2: dependency-aware** (RA6) | With shadows (R14), the first time a pass reads another pass's output | Passes ordered from their reads and writes (stages become hints), barriers and layout transitions inserted automatically, temporary images created and reused per frame, passes whose output nobody reads dropped | Cascaded shadow maps for the main light, spot and point shadows; then HDR, tonemapping, bloom and depth of field (R16, H7) |
| **v3: advanced** | Only when performance asks for it | Temporary images sharing memory, compute running beside drawing, recording passes on several threads (RA13) | GPU particles and culling (V12, R18), clustered lights, ambient occlusion, TAA |

How a later feature plugs in, for example shadows: `Validate` checks for a main directional light and a supported depth format; `Setup` adds a shadow pass writing "ShadowMap" before `Opaque`; the forward-lighting feature declares it reads "ShadowMap", and v2 orders and synchronises the two. Post-processing is the same: an HDR feature makes "SceneColor" 16-bit float, and bloom, depth of field and tonemapping each read the previous result. The rest of the higher-end list (low-resolution world, volumetric fog, reflection probes, IBL precompute that runs once) are features a project or scene turns on.

**Not in the MVP:** a plugin system or registry for game-defined features, automatic resource scheduling, and any render-graph editor or viewer. The feature list is fixed engine code; a registry can be added later if a game needs its own pass.

**The cost:** toggles multiply the combinations. Validation catches the ones that make no sense, and each preset has baseline captures; other combinations are allowed but tested less.

### Frame recording and ownership

- The **view** owns its target, size, camera data and submission lists; `Renderer2D` and `Renderer3D` add draws to it and own no attachments.
- Data written by the CPU per frame exists once per frame in flight (as today). Nothing an in-flight command buffer reads is written or freed; old images, pipelines, layouts and descriptor pools go through the deletion queue. No `Renderer::WaitIdle` on resize or hot reload.
- With shared depth, depth is cleared once per view and frame, then kept (load op **LOAD**) through every later section that uses it.
- What runs in a frame is the view's pass list, built from its render features; no other code decides it.

### Attachments and pipelines

- Colour (the view's current format), optional `DEPTH32F`, optional `R32_SINT` entity ID.
- Entity ID only on the **Editor window's** view (not the Game window, not a runtime). Cleared to -1, never blended.
- **What writes an ID:** every sprite and mesh drawn for an entity, **opaque, cut-out and translucent alike**, unless its entity is marked not pickable. Particles, light and blob-shadow quads, debug lines and editor outlines never write one. So in the 2D preset, where every sprite is translucent, sprites are still selectable.
- Translucent pickable draws write the ID with blending off on that attachment, for every pixel they don't discard. Their shader discards only pixels with alpha exactly 0, which leaves the colour output identical (those pixels add nothing under alpha blending), so 2D captures don't change. The translucent list is drawn back to front, so the nearest visible sprite's ID is the one left under the mouse.
- Non-pickable translucent items (particles, effects) use a pipeline whose ID write mask is 0, so they don't hide what is behind them. Each translucent item carries a `Pickable` bit; the translucent pass switches between the two pipelines when it changes (particles come per emitter, so the switches are few).
- Pipelines come from a small **pipeline cache keyed by the attachment layout** (colour formats in order, depth format, sample count) plus the pipeline's own state. Views with and without an ID attachment get their pipelines from the cache on first use; there are no hand-written variants.
- Every attachment gets an explicit `VkRenderingAttachmentInfo` (load and store ops). Dynamic rendering does no layout transitions or synchronisation by itself: `RenderTarget` does them with `vkCmdPipelineBarrier2`.
- Pipelines that must not write the ID set that attachment's colour write mask to 0. Cut-out shaders `discard` before depth or ID is written.

### Colour and materials

- Base-colour and emissive textures are sRGB; data textures are linear. Tint and emission parameters are linear.
- Sample, light in linear space, write through the target's conversion (the view target is sRGB, as today). No tone mapping or gamma change in the 2D preset.
- Nearest filtering by default for pixel art; an explicit material or import setting can ask for linear.
- `AlphaMode` is separate from `Facing`.

## Order of work

```
0   View capture (#99, part)           baseline screenshots of the village, battle and MVP scene
M0  Vulkan 1.3 feature chain
M1a RenderTarget and image lifetime
M1b Dynamic-rendering pipelines, 2D moved over
M1c RenderView out of Renderer2D; render features + RenderGraph v1 (the 2D features)
S1  Spike: the depth feature; a box, an upright sprite and a cut-out tree   <- stop here if it fails
M1d Entity-ID feature (Editor view)
M2  VulkanBuffer, push constants, descriptor lifetimes
M3  Cut-out and translucent sprites, decal rule, HUD in the overlay feature, shimmer test
M4a ShaderLibrary: shaders by name, one watcher, hot reload drops only the pipelines that use a shader
M4  Mesh feature: meshes, built-in shapes, MeshComponent, the Standard material (unlit), Renderer3D
M4b Minimal material assets (.hymat): shared Standard materials by handle
M5  Static glTF import (cgltf)
M6  Forward-lighting feature: directional, point, spot; SceneEnvironment
M7  Click-to-select, debug-lines feature, labels, stats
```

M1a–M1d are separate PRs under one issue; M2 may be split too. Every PR: `scripts/check.sh`, an MSVC Debug build at `/W4` with validation on, and, when it touches the 2D path, captures compared with the baseline from step 0, including the light composite, particles, the HUD and the Editor and Game windows at different sizes. 0 differing pixels is the goal; a changed capture is investigated, and a baseline is only replaced when the change is understood and intended, never silently.

**Exit gate for each step:** it works under validation, the 2D captures still match (or the differences are accepted), and the checks listed for it are tested. RenderGraph v1 is not grown into a dependency-aware frame graph during the MVP.

### 0. View capture ([#113](https://github.com/joelnl74/Hydro/issues/113), split from [#99](https://github.com/joelnl74/Hydro/issues/99))

The comparison tool for everything after it. The runtime half of #99 (RT1, `--screenshot`) stays with the runtime.

**Status (Oct 25, 2026):** built and tested in the editor (a 1280×720 capture from the menu came out right); on branch `dev/view-capture`. Left: confirm two captures of the same paused frame compare equal, take the baselines, merge. The description below is what shipped.

- `RenderView::RequestCapture(path)` / `IsCapturePending()`: right after the view's pass, `Renderer2D` records a copy of the view's colour image into a host-visible buffer for that frame in flight (`VulkanImageReadback`); the next time the same frame index is rendered its fence has signalled, and the pixels are written as a PNG with `ImageWriter::WritePNG` (stb_image_write, vendored in `Hydro/vendor/stb/include`). No `SubmitImmediate`, no wait. Alpha is written opaque; the encode runs on the main thread (a short hitch).
- Oxygen: a **Capture** menu in the Game and Editor windows' menu bars, **F9** (Game view) and **Shift+F9** (Editor view); not F12, which Windows reserves for debuggers. Files go to `<project>/.hydro/captures/<scene>_<view>_<yyyymmdd-hhmmss-mmm>.png` (`.hydro/` is git-ignored); the Console logs each one.
- **Fixed Size (1280 x 720)**, on by default: for the captured frame the view and its camera's viewport (the scene's for the Game view, the editor camera's for the Editor view) are set to 1280×720, so captures don't depend on the window layout; the window shows that one frame stretched. (The first draft said "a temporary view of that size"; resizing the existing view for one frame does the same with less code.) Pause first, so animation and particles are still.
- `scripts/compare_captures.py a.png b.png [--out diff.png] [--tolerance N]`: differing pixel count, largest difference and where, a diff image (Pillow); exit code 0 when they match. Golden-image CI (#74) can use it later.
- Baselines before M1: `StatueVillage` (top-down, dusk and the V diorama view), `Battle`, `MVP` at 1280×720, paused, stored outside git (`.hydro/captures/baseline/`), listed on [Test bed](Test-Bed#baseline-captures).
- Done when: the same paused scene captured twice gives identical files, and the compare script reports 0 differences.

### M0. Vulkan 1.3 device features (RA10, R3)

- `apiVersion` 1.3. Query with `VkPhysicalDeviceFeatures2` → `VkPhysicalDeviceVulkan12Features` → `VkPhysicalDeviceVulkan13Features`; enable the same chain at device creation (base features in `VkPhysicalDeviceFeatures2::features`).
- Required: `dynamicRendering`, `synchronization2`. Optional, enabled when present and used: `samplerAnisotropy`, `fillModeNonSolid`, `wideLines`, `descriptorIndexing`.
- `RendererCapabilities` reports what was enabled and limits that matter (`maxPushConstantsSize`, sampled images per stage, depth formats); a missing required feature is a fatal log that names it. Wireframe is greyed out without `fillModeNonSolid`.
- Done when: the Windows GPU starts and logs its features; baseline captures are unchanged.

### M1a. RenderTarget and image lifetime (RA1)

**Status (Oct 25, 2026):** M1a and M1b were done together on branch `dev/render-targets` (one PR, separate commits; the user's choice so that the 2D views test the target straight away). Built in MSVC and tested in the editor: a capture of the MVP scene is pixel-identical to the one taken before the change. What shipped: `VulkanRenderTarget` (`Platform/Vulkan`) from a `RenderTargetSpecification` (`Renderer/RenderTarget.h`), explicit load ops in a `RenderTargetBeginInfo`, tracked layouts, depth in `DEPTH_STENCIL_ATTACHMENT_OPTIMAL` (not `DEPTH_ATTACHMENT_OPTIMAL`, which would need `separateDepthStencilLayouts`). The stress test below was replaced by real use in M1b.

```cpp
struct RenderTargetSpecification
{
	uint32_t Width = 1;
	uint32_t Height = 1;
	std::vector<ImageFormat> ColorFormats = { ImageFormat::SRGB };
	ImageFormat DepthFormat = ImageFormat::None; // DEPTH32F when the Depth feature is on
	bool EntityID = false;                       // R32_SINT, Editor view only (M1d)
	std::string DebugName;
};
```

- `RenderTarget` (resource, `Scope`, frees through the deletion queue) on `VulkanImage`; one image set per frame in flight, as `VulkanRenderPass` has. Document the ownership in [Architecture](Architecture#vulkan-ownership).
- `ImageFormat::R32I`; depth attachment usage and layouts; transfer-source usage (capture, ID readback).
- Resize makes a new set of images and retires the old one through the deletion queue; a zero-size (minimised) view records nothing.
- Explicit attachment descriptions (clear, load, store) and transitions for rendering, sampling and transfer. A `Begin`/`End` helper may exist, but load and store ops are parameters, not hidden.
- Done when: a stress test resizes colour and depth targets every frame for a minute with no validation errors.

### M1b. Dynamic-rendering pipelines and the 2D path (RA2, R3, R4)

- `PipelineSpecification`: `ColorFormats` and `DepthFormat` instead of `RenderPass`, through `VkPipelineRenderingCreateInfo`; push-constant ranges (used from S1 on). The pipeline cache keyed by attachment layout moved to M1d: until then every target kind has one layout, so there is nothing to cache.
- Move the quad, line, light, shadow and composite passes one by one; delete `Renderer2D`'s compatibility pass and `VulkanRenderPass` after the last caller.
- The swapchain pass (ImGui, presentation) **keeps its `VkRenderPass`**: the vendored ImGui (1.89 WIP) Vulkan backend takes a render pass in `ImGui_ImplVulkan_Init` and has no dynamic-rendering option. It moves when ImGui is upgraded (a separate task). Mixing a render pass for the present pass with dynamic rendering for the offscreen passes is valid Vulkan 1.3.
- Blend states, sprite order, the light composite and the presented colours stay the same.
- Done when: the village, battle and MVP captures match the baseline; Play/Stop, resize and hot reload are clean under validation.

### M1c. RenderView out of Renderer2D; render features and the fixed-stage RenderGraph v1 (RA7)

- `RenderView` moves to `Renderer/RenderView.*`, its Vulkan state to `Platform/Vulkan`; `GetImGuiTexture()` returns `ImTextureID` (A7 for this header). Each view owns its target, lists, camera data and its built `RenderGraph`.
- `RenderFeature`, `RenderGraphBuilder`, `RenderGraph`, `RenderValidation`, per-pass declared reads and writes (validated: nothing reads a resource no earlier pass writes) and the per-view translucent list, as described in [Render features and presets](#render-features-and-presets). Kept minimal: fixed stages, no dependency tracking, no registry, no editor.
- The first features turn today's fixed `Renderer2D::RecordView` order into passes: **Sprites** (cut-out sprites at `Opaque`, the others into the view's translucent list, drawn by the one translucent pass), **LightBuffer2D** (light pass at `BeforeScene`, composite at `AfterLighting`) and **Overlay** (today's overlay draws). Together they are the 2D preset.
- `RenderFeatureSettings` in `ProjectConfig` (missing = 2D preset) and `SceneRenderSettings` in `SceneSerializer` (missing = use the project's), copied on Play. **Render Settings** gets a Rendering section (project defaults), and a scene settings panel gets the override: a preset dropdown, the toggles and the current validation messages.
- The graph is rebuilt when the view's effective settings change, never per frame.
- Done when: 2D captures match the baseline; switching Lighting between None and LightBuffer2D rebuilds the graph and draws correctly; an invalid combination shows a validation message and the frame still draws; Editor and Game windows at different sizes share no state.

**Status (Oct 25, 2026): done.** Built in MSVC and checked in the editor by the user (captures match, lighting switch, validation messages, both windows). Two fixes after the first build: MSVC wants lambda captures for `constexpr` locals (replaced by the enum values), and ImGui's secondary viewports asked for a UNORM swapchain while being drawn with the main SRGB pipeline (`VUID-vkCmdDrawIndexed-renderPass-02684` when a window is dragged out; the vendored backend now asks for the main window's SRGB format first). What it has:
- `Renderer/RenderFeatures.h` (`RenderFeatureSettings` with `Preset2D` / `Preset3D` / `GetPresetName`, `SceneRenderSettings`, `RenderValidationMessage`), `Renderer/RenderGraph.*` (stages, declared reads/writes, builder, feature interface, graph with validation + stage sort + read checks), `Renderer/RenderFeatureSerializer.*`.
- `RenderView.cpp` split out; `RenderView.h` has no Vulkan (returns `ImTextureID`); the GPU state is `RenderViewData` in `Platform/Vulkan/VulkanRenderViewData.h`. `RenderViewSpecification::EditorView` (set on the Editor window's view).
- `Renderer2D::RecordView` records through the view's graph: BeforeScene outside the target, then Opaque to Debug inside it. Features: LightBuffer2D, Sprites, Overlay; Depth, Meshes and ForwardLighting only validate (errors/warnings naming S1, M4, M6). Cut-out and ViewDepth warn "not implemented yet (M3)": in the 2D preset every sprite is still in the one translucent list in submission order, so captures should match.
- Project default `RendererSettings::Features` (`.hyproj`, missing = 2D preset); scene override `Scene::Get/SetRenderSettings` (`.hyscene` only when overriding, copied on Play); `SceneRenderer::GetEffectiveRenderFeatures`. Render Settings window: **Rendering (project)** and **Rendering (scene)** sections with the preset combo, the toggles and the live validation messages (the scene panel is in the Render Settings window rather than a separate scene settings window).

### S1. Spike: shared 2D/3D depth (blocking)

The most important requirement, proven before meshes, buffers and importers are built.

- The **Depth** feature (shared depth attachment, cleared once) and a temporary spike feature. A test area (a corner of the MVP scene, with `Depth = Shared`, `Lighting = None` and `DefaultSpriteAlpha = Cutout`; forward lighting doesn't exist until M6): a hard-coded box in the existing host-visible vertex buffer on the XY ground, transformed by push constants; Orin as an upright cut-out sprite walking in front of and behind it; a cut-out tree with large transparent areas; a road decal next to the box; the V and O camera keys.
- Minimal shaders (an unlit cut-out sprite variant and an unlit box); no `MeshComponent`, importer, lighting of any kind or editor work. Temporary code is marked and removed in M4.
- Done when: occlusion is right per pixel in both projections, the road never draws over the box, there is no depth flicker, and 2D-preset captures match. **If it fails, fix the depth architecture before going on.**

**Status (Oct 25, 2026): passed.** Built in MSVC and checked in the editor by the user: in both projections Orin is hidden behind the box and covers it in front, the tree's leaves cover it with holes where the tree is transparent, the road never draws over it (also where it runs under the box), Orin walking into the box is cut per pixel, and switching the override off gives back the 2D frame. Seen on the way: in a top-down view the box covers standing sprites, because they lie flat at z = 0 while the box has height; scenes with meshes are meant for the tilted camera (M3/M4 decide whether a top-down 3D scene needs a rule). The unlit box looks almost white (its colour is linear); cosmetic, the spike goes in M4. What it has:
- The **Depth** feature: `DEPTH32F` in the view's target (error when the GPU can't use it), cleared once per view and frame, kept through all stages (one rendering pass). The temporary **DepthSpike** feature draws `Renderer2D::DrawSpikeBox` boxes (push-constant transform, `spike_box.vert/.frag`) at Opaque; `SceneRenderer` makes one per entity tagged `S1 Depth Box`.
- Sprites get a `SpriteDrawMode` from `SceneRenderer` (`Renderer2D::SetSpriteDrawMode`): ground decals (flat sprites before the first standing item), cut-outs (standing sprites when `DefaultSpriteAlpha = Cutout`; `sprite_cutout.frag`, alpha < 0.5 discarded) and translucent (the rest). Order: boxes → decals → cut-outs → translucent → composite → overlay (no depth test). Ignored without shared depth, so the 2D preset is unchanged.
- Depth pipeline variants built once from the quad pipeline's specification (translucent/decal, overlay, cut-out, composite, box) and rebuilt after a shader reload or wireframe change. The pipeline cache keyed by attachment layout is still M1d.
- `fragment.frag` and `sprite_cutout.frag` share `sprite_common.glsl` (`#include`).
- Test area in `MVP.hyscene`, west of the start view (so `mvp.png` doesn't change): `S1 Depth Box` at (-17.3, -1.2), 2.2 x 1.2 x 0.9; `S1 Road 0-4` (dirt, flat, partly under the box); `S1 Tree tree_round_02` in front of the box's right side. Switched on with the scene override (Depth = Shared, Lighting = None, Cut-out).
- **Finding for M3:** ground decals are drawn **before** the cut-out sprites, not after them as the `ViewDepth` category list says. In a top-down view standing sprites lie on the ground plane, so a decal at the same depth drawn after them passes `LESS_OR_EQUAL` and covers them. M3 keeps decals first (or offsets them) when it builds the translucent list.
- Known limits of the spike: the box has no collider (Orin can walk into it, which also shows the per-pixel intersection); world-space HUD sprites (`UI *` billboards) are depth tested until M3 gives the HUD its no-depth category; the 3D preset still reports forward lighting as not implemented (M6).

### M1d. Entity-ID attachment (RA1, ED1 prerequisite)

- The **EntityID** feature, on the Editor window's view only, declares the `R32_SINT` attachment (cleared to -1). Sprites and meshes write their entity's ID as in [Attachments and pipelines](#attachments-and-pipelines): opaque, cut-out and translucent, except non-pickable items; discarded pixels write nothing; particles, light and shadow quads and debug lines don't write it. `QuadVertex` gets an `int EntityID` (-1 for quads without an entity), a `ShaderDataType::Int` vertex attribute (`VK_FORMAT_R32_SINT`).
- **Shader rules:** the ID travels as a `flat` `int` varying and is written to an `int` fragment output (`layout(location = 1) out int`) on the `R32_SINT` attachment, which is never blended (`VulkanPipeline` already disables blending on integer attachments). Cut-out shaders `discard` before anything is written; translucent pickable sprites discard only alpha exactly 0. The same shaders serve views without the ID attachment (an output with no attachment is ignored); pipelines for both layouts come from the **pipeline cache keyed by attachment layout**, added here.
- Check both variants: the Editor view (with ID) and the Game view (without) under validation.
- No readback yet (M7).
- Done when: a RenderDoc capture shows the right IDs, -1 behind a tree's transparent pixels, sprite IDs in a 2D-preset scene, no IDs from particles; the Game window has no ID attachment; 2D-preset captures still match.

**Status (Oct 25, 2026): done.** Built in MSVC and checked by the user. The first build showed that two colour attachments with different blend states need the `independentBlend` device feature (`VUID-VkPipelineColorBlendStateCreateInfo-pAttachments-00605`); it is now enabled with the optional features, reported in `RendererCapabilities::IndependentBlend`, and the `EntityID` feature reports an error without it. What it has:
- The **EntityID** feature (Editor view only; `CreateRenderFeatures(settings, editorView)`) asks for the `R32_SINT` attachment; the graph recreates the target with it. Sprite passes declare `EntityID` among their writes in that view.
- `QuadVertex::EntityID` (`int32`, -1 = none; `ShaderDataType::Int`), set with `Renderer2D::SetEntityID`; `SceneRenderer` sets each sprite's entity and -1 for emitters and after the sprites. `QuadDraw::Pickable` splits draws where that changes.
- Shaders: a `flat int` varying, `layout(location = 1) out int` in `fragment.frag` and `sprite_cutout.frag`; the translucent shader discards alpha exactly 0 (colour unchanged), the cut-out shader under 0.5.
- **Pipeline cache keyed by attachment layout** (`GetViewPipeline` / `BuildViewPipeline`, key: kind, colour formats, depth format, writes ID). It replaces S1's fixed set of depth pipelines; the plain 2D layout keeps the `Init` pipelines, so Game-view captures can't change. Non-pickable draws (particles, lines), the overlay, the composite and the spike box use the ID attachment's write mask 0 (`PipelineSpecification::WriteIntegerAttachments`). Cleared on shader reload and wireframe changes.
- Not done (as planned): readback and selection (M7); a per-entity "not pickable" switch (no component field yet).

### M2. Buffers, push constants and descriptor lifetimes (RA3, RA4, [#34](https://github.com/joelnl74/Hydro/issues/34), [#62](https://github.com/joelnl74/Hydro/issues/62))

```cpp
enum class BufferUsage : uint8_t { Vertex, Index, Uniform, Storage, Staging };
enum class BufferMemory : uint8_t { GpuOnly, HostVisible };

struct BufferSpecification
{
	BufferUsage Usage = BufferUsage::Vertex;
	BufferMemory Memory = BufferMemory::HostVisible;
	size_t Size = 0;
	std::string DebugName;
};
```

- `VulkanBuffer` on VMA: host-visible buffers persistently mapped and flushed when needed (#62); GPU-only buffers filled through a staging buffer and `VulkanDevice::SubmitImmediate`, at load time only.
- Move the vertex, index and uniform users over one at a time; delete the old classes last.
- Push constants: object transform (64 bytes) and an entity/material index, within the queried limit and the 128 bytes Vulkan guarantees.
- Sets: **0 = frame/view** (camera, lights), **1 = material**; per-object data in push constants.
- **GPU data layout:** every uniform and storage struct states its rule (`std140` for uniforms, `std430` for storage buffers) and is written with `vec4`-sized fields (a `glm::vec3` is followed by a `float` that uses the padding, never by another `vec3`); its C++ mirror has `static_assert`s on `sizeof` and `offsetof`, so a C++ and GLSL mismatch fails the build instead of shading wrong.
- `DescriptorLayoutCache`, a **persistent allocator** for long-lived sets (materials) and a **per-frame allocator** for sets used one frame, reset only when that frame's fence has signalled. A material never keeps a set from the per-frame pools; a reloaded texture updates or replaces its persistent set through the deletion queue.
- Done when: 2D runs on the new buffers unchanged; the S1 box uses a GPU-only buffer; repeated Play/Stop and hot reload show no descriptor errors.

Split in two (Oct 25, 2026): **M2a** buffers, push constants and the GPU data layout rules; **M2b** the descriptor layout cache and the persistent / per-frame set allocators.

**M2a status (Oct 25, 2026): done.** Built in MSVC and checked by the user (captures, the S1 box, no validation errors). What it has:
- `Renderer/Buffer.h` (`BufferSpecification`, `BufferUsage`, `BufferMemory`) and `Platform/Vulkan/VulkanBuffer.*`: HostVisible buffers persistently mapped, `SetData` copies and flushes (#62); GpuOnly buffers filled at creation through a staging buffer, a copy and a memory barrier in `SubmitImmediate`. `PerFrameBuffers` / `CreatePerFrameBuffers` for per-frame data.
- Every user moved over: the views' camera uniforms, quad batches and light vertices (HostVisible, per frame), the quad index buffer and the S1 box's vertices and indices (GpuOnly). `VulkanVertexBuffer`, `VulkanIndexBuffer` and `VulkanUniformBuffer` are deleted; the vertex layout types moved to `VulkanVertexLayout.h`.
- `Platform/Vulkan/VulkanGPUData.h`: the layout rules (std140 uniforms, std430 storage and push constants, vec4-sized fields), `UniformBufferObject` and `ObjectPushConstants` (transform, entity ID, material index; 80 bytes, for M4) with `static_assert`s on sizes and offsets; `QuadVertex` asserted against its vertex layout. Set 0 = frame / view, set 1 = material (M4), per-object data in push constants.

**M2b status (Oct 25, 2026): done.** Built in MSVC and checked by the user (day, dusk and night captures, Play/Stop, no validation errors). What it has:
- `Platform/Vulkan/VulkanDescriptors.*`: `VulkanDescriptorAllocator` (Init / Shutdown with the renderer). The **layout cache** (`GetLayout`: one layout per distinct binding list, kept until shutdown); **persistent sets** from growable pools of 64 sets with `FREE_DESCRIPTOR_SET_BIT`, freed one by one through the deletion queue (a live-set count asserts at shutdown that none leaked); **per-frame sets** from pools per frame in flight, reset in `Renderer::BeginFrame` right after the frame's fence.
- `VulkanDescriptorBuilder` keeps its API but owns no layout or pool any more: layout from the cache, sets from the persistent pools.
- First per-frame user: the 2D light composite's input set, made every frame for that frame's light buffer image (it replaced a per-view builder). `VulkanPipeline::BindDescriptorSet(cmd, index, VkDescriptorSet)` binds such a set.
- Materials (M4) will use persistent sets in set 1; a reloaded texture updates or replaces its set through the deletion queue.

### M3. Depth-aware sprites (H3)

```cpp
enum class AlphaMode : uint8_t
{
	Cutout = 0,
	Translucent
};
```

- `SpriteRendererComponent::AlphaMode` (saved; missing = the view's `DefaultSpriteAlpha`, which is translucent, today's behaviour, in the 2D preset). The Sprites feature with shared depth: **Cutout** = alpha test (0.5), depth test and write, no blending; **Translucent** = depth test, no write, alpha blending, drawn through the view's translucent list. Particles, glows and water are translucent. Existing 2D scenes are not converted.
- The cut-out shader and the ID output use the same threshold. `regrade.clean_alpha` stays part of the art workflow.
- **Flat ground sprites and decals with shared depth:** depth test on, depth write off, a small depth offset, and their `SortOrder` as the decal order. Ground that should block things is built as geometry.
- **HUD overlay:** a `SpriteRendererComponent::Overlay` flag (or a sorting layer once D9 exists) puts a sprite in the Overlay feature's pass: drawn last, unlit, without depth test, so the prototype prompts and menus stay on top until runtime UI (U1–U7) replaces them. `facing.py` marks the `UI *` sprites.
- `VillageYSort` is no longer needed in scenes with view-depth sorting; 2D scenes keep it.
- Camera motion test: slow pan, zoom and projection switch over the S1 area, captured; shimmer and pixel-size changes are written down. Low-resolution rendering stays H8; only a minimal fix if it blocks.
- Done when: Orin, card houses, trees, decals and the HUD are right in the diorama test; 2D-preset captures match.

**Status (Oct 25, 2026): done.** Built in MSVC and checked by the user in the diorama test: Orin is hidden behind the bench, bushes, inn and trees by depth alone, the trees cover the inn per pixel, and the prompts (HUD sprites) stay on top and undarkened. What it has:
- `SpriteAlphaMode { Default, Cutout, Translucent }` on `SpriteRendererComponent` (a `Default` value was added so that "missing = the view's DefaultSpriteAlpha" can be stored; saved only when not Default), with an inspector row. Cut-outs: alpha test 0.5, depth test and write, **no blending** (the shader writes alpha 1). Translucent: depth test, no write, blending, in the sort order.
- **View-depth sorting** (`SpriteSorting = ViewDepth`): flat sprites first (SortOrder, Z), then everything standing back to front by its pivot's distance along the camera's view direction (`CameraBasis::Position` / `Forward`), SortOrder only breaking ties. The SortOrder policy is unchanged.
- **Decals:** flat sprites (all of them with view-depth sorting) are decals unless marked Cut-out: depth test, no write, a small depth bias towards the camera (`PipelineSpecification::DepthBiasConstant / Slope`, a `Decal` view pipeline kind), drawn before the cut-outs in SortOrder.
- **HUD:** `SpriteRendererComponent::Overlay` (saved when on, inspector checkbox): `SceneRenderer::SubmitOverlaySprites` draws them in the overlay pass after the unlit particles, in SortOrder, unlit, without depth test, in both presets; they write their entity IDs (overlay draws can be pickable now). The 24 `UI *` sprites of `MVP.hyscene` are marked (by hand: `facing.py` isn't in the repository). This changes the 2D MVP scene on purpose: its prompts and menus are no longer darkened at night.
- The "view-depth sorting is not implemented" warning is gone; "cut-out sprites need Depth = Shared" stays.
- Camera motion test (pan, zoom, projection switch over the S1 area): for the user to run and write down; low-resolution rendering stays H8.

### Shaders and materials in the MVP (decided October 25, 2026)

Checked against the Shrine Glade: through phase 2 (blockout) and the lighting of phase 3, every surface is "texture times tint, plus emission, optionally cut out": tiled grass, dirt, stone and cliff rock on the shapes, wood and plaster on the inn and the bridge, emissive glass in the windows and lanterns, cut-out railings and leaves. So the MVP has **one material type, Standard** (unlit in M4, lit in M6, the same material), and no material graph, shading models or PBR. What it does need is workflow: a shader library so new shaders don't each bring their own reload code, and materials that are shared, because the glade uses six to eight surfaces across dozens of shapes. Water (scrolling UVs, depth tint, a shoreline) and foliage sway are H9, after the MVP; the stream stays a flat animated sprite until then. The shader and material system is refined when a scene needs more variants.

### M4a. ShaderLibrary (RA7 part)

- `ShaderLibrary` (Renderer subsystem part, `Init`/`Shutdown` with `Renderer2D`): `Load(name, vertexPath, fragmentPath)` / `Get(name)` returns the compiled shader; names like `"Sprite"`, `"SpriteCutout"`, `"Light"`, `"Shadow"`, `"Composite"`, later `"Mesh"`. One `FileWatcher` per shader, polled in one place.
- Hot reload: a changed shader is compiled again; when it compiles, every pipeline built from it is rebuilt or dropped from the view pipeline cache (each pipeline records the shader names it uses), the others are kept. A shader that doesn't compile leaves the old one drawing (as today).
- Renderer2D's six shaders move onto it; their hand-written watchers and reload functions go. The engine shader folder (A8) stays where it is.
- Done when: editing each shader with hot reload on rebuilds only its pipelines, under validation; captures unchanged.

**Status (Oct 25, 2026):** code written in the user's working copy, passes the GCC syntax check; needs an MSVC build. What it has: `Platform/Vulkan/VulkanShaderLibrary.*` (Init / Shutdown with the renderer; `Load`, `Get`, `ReloadChanged`). Renderer2D's shaders are loaded by name (`Sprite` required at Init, `Light`, `Composite`, `Shadow` optional at Init, `SpriteCutout` and `SpikeBox` on first use); its six members with their own watchers and the two reload helpers are gone. A changed shader rebuilds only its own pipeline and the cached view pipelines of that shader (the cache knows each kind's shader); a wireframe change still rebuilds all. Instead of each pipeline recording its shader names, the view pipeline kind maps to its shader, which is enough while every kind has one shader. Built in MSVC and run by the user before M4 started.

### M4. Meshes, built-in shapes, the Standard material, unlit (R9, H4)

- `Mesh` resource: GPU-only vertex and index buffers, sub-meshes with a material slot each, local bounds. Vertex: position, normal, UV, colour (tangents with normal maps, later).
- `MeshFactory`: plane, box, ramp, stairs (step count), cylinder; Z-up, metres, consistent winding and normals, UVs in world units so textures tile at the sprites' pixels per unit.
- `MeshComponent`: a built-in shape (with its sizes) or a mesh asset handle, per-sub-mesh `MaterialData`, `CastShadows` kept for H6. Saved, in `CopyableComponents`, the inspector and **Add Component**.
- `MaterialData`, the **Standard** material's parameters: albedo handle, optional emissive texture handle, tint, tiling, emission colour and intensity, alpha cut-off, filter (nearest by default). Opaque and cut-out only. Inline on the `MeshComponent` in M4; M4b adds material assets.
- A runtime `Material` built from `MaterialData`: its persistent descriptor set in **set 1** (M2b), its uniform data as a std140 struct with `static_assert`s (M2a). Kept in a cache keyed by the data, so shapes with the same material share one set. A reloaded texture replaces the set through the deletion queue.
- The **Meshes** feature is on when `RenderFeatureSettings::Meshes` is set (validation error without `Depth = Shared`; a warning when a scene has meshes but the setting is off) and adds the mesh pass at `Opaque`. `Renderer3D` is a part of `Renderer` (`Init`/`Shutdown` from `Renderer::Init`) that adds draws to the view: `BeginScene(view, camera)`, `DrawMesh(mesh, subMesh, material, transform, entityID)`, `EndScene`. `SceneRenderer` submits `MeshComponent`s; draws sorted by pipeline and material, roughly front to back.
- Unlit first: `albedo * tint + emission`, with the colour rules above. The S1 temporary code is removed.
- Wireframe when `fillModeNonSolid` is available.
- Done when: the glade's ledge, stairs, cliff, a house body and the bridge are built from shapes and Orin and the trees intersect them correctly; mesh and draw counts are logged.

**Status (Oct 26, 2026):** code written in the user's working copy, passes the GCC syntax check and glslang; needs an MSVC build and the editor check ([Test bed](TestBed.md#features), the Meshes (M4) row). What it has:
- `Renderer/Mesh.*` (`MeshVertex` 48 bytes, `SubMesh`, `MeshData`, `Mesh` with GPU-only buffers in `MeshBuffers`, `Platform/Vulkan/VulkanMeshData.h`) and `Renderer/MeshFactory.*` (plane, box, ramp, stairs, cylinder; a test harness found no wrongly wound triangles).
- `MeshComponent` (shape, size, steps, segments, materials, `CastShadows`) and `MaterialData` in `Components.h`; saved, copied on Play, an inspector **Mesh** section and **Add Component > Mesh**. Mesh asset handles wait for M5.
- `Renderer3D` rewritten: the Standard material cache (uniform buffer and persistent set 1 per distinct material; a new set when a texture is loaded), the shape cache, its own pipeline cache (attachment layout, entity-ID write, wireframe; dropped when the `Mesh` shader reloads), the Meshes pass at Opaque (`RecordMeshes`, sorted by pipeline, material, front to back), eviction after 120 unused frames, statistics in the Stats window. `PipelineSpecification::DescriptorSetLayouts` lets a pipeline take layouts without sets.
- `SceneRenderer::SubmitMeshes` in both views; a warning once when a scene has meshes but the Meshes feature or shared depth is off.
- `mesh.vert` / `mesh.frag` (unlit: `albedo * tint + emission`, alpha cut-off).
- The S1 spike is gone (`DrawSpikeBox`, the `DepthSpike` feature, the `SpikeBox` pipeline kind, `spike_box.vert/.frag`). Its test area in `MVP.hyscene` became the mesh test: a cobble block, stairs, a dirt ramp and a pillar next to the road and the tree.
- Not yet: the glade pieces themselves (built in the scene with these shapes once checked), editing more than the material slots the shape has.

### M4b. Minimal material assets

- `AssetType::Material`: a `.hymat` file (YAML) with the `MaterialData` fields and a handle, through the asset registry and `.hymeta` conventions textures use; a project tile; a **New Material** item; inspector editing when it is selected (the fields and texture pickers as in M4).
- `MeshComponent` takes a material handle per sub-mesh, with inline `MaterialData` as the fallback when there is none. Editing a material asset changes every mesh that uses it at once.
- M5's importer creates one `.hymat` per glTF material next to the model (stable handles in the model's `.hymeta`), instead of inline data.
- Not in it: a material editor window, previews, other material types.
- Done when: one stone material on a ledge, stairs and a cliff changes all three when edited, survives a scene reload and a rename.

**Status (Oct 26, 2026):** M4 was checked in the editor by the user (occlusion against Orin and the tree in both projections, wireframe in both views, 8 mesh draws = 4 per view). M4b code written in the user's working copy, passes the GCC syntax check; needs an MSVC build and the editor check ([Test bed](TestBed.md#features), the Meshes row). What it has:
- `Renderer/Material.*`: `MaterialData` moved here from `Components.h`, and `MaterialAsset` (`AssetType::Material`, `.hymat`), editable data (`SetData`). `Renderer/MaterialSerializer.*`: the file (handle first, `Material:` with `Type: Standard`) and the fields as YAML, shared with inline slots.
- The asset layer: the type, its extension, handle in the file, loaded by `AssetManager::GetAsset<MaterialAsset>` with its textures.
- `MeshComponent::Materials` holds `MeshMaterialSlot`s: an asset handle plus the inline settings as the fallback (scenes from M4 still load: their slot fields are read as the inline settings). `SceneRenderer` resolves the asset with `GetLoadedAsset`.
- Editor: the mesh slot's **Asset** field (pick or drop a material; the fields then edit the shared asset; X detaches and keeps the look), **Save as Material Asset** (into `Assets/Materials`); a selected `.hymat` is edited in the inspector; edits apply at once and the file is written once no field is active. Project window: **New Material**, swatch tiles (orange strip), drag a material onto the field.
- Test scene: `Assets/Materials/Cobble.hymat`, used by the mesh test block, stairs and pillar; the ramp keeps an inline material.
- Not in it (as planned): a material editor window, previews, undo, other material types.

### M5. Static glTF import (AS6 slice)

- `AssetType::Mesh` for `.gltf` and `.glb`, with the registry, `.hymeta` and handle conventions textures use.
- **cgltf** (single C header, MIT) fills an engine-side `ImportedModel`; only that becomes engine assets. Import settings in the `.hymeta`: scale, `ConvertYUpToZUp` (on), generate normals when missing.

```cpp
struct ImportedNode
{
	std::string Name;
	glm::mat4 LocalTransform{ 1.0f };
	int32_t Parent = -1;
	std::vector<uint32_t> Children;
	std::vector<uint32_t> MeshIndices;
};

struct ImportedModel
{
	std::vector<ImportedNode> Nodes;
	std::vector<ImportedMesh> Meshes;
	std::vector<ImportedMaterial> Materials;
	std::vector<ImportedTexture> Textures;
};
```

- **One model file = one `Mesh` asset = one `MeshComponent`.** The importer flattens the glTF's selected scene (its `scene`, else scene 0; other scenes are reported and ignored) into one `Mesh`: every (node, primitive) pair becomes a sub-mesh, its vertices transformed by the node's world transform and the import conversion, with its own material slot. Each sub-mesh records its source: `SourceNode` (index and name) and `SourcePrimitive`. The `ImportedModel` keeps the whole node tree, so an "import as hierarchy" option (one entity per node, with S3) can be added later without re-reading the file differently. A mesh used by several nodes is duplicated per node (no instancing in the MVP).
- The axis and unit conversion is one transform applied once; normals use the inverse transpose; a negative determinant flips the winding.
- Imported: positions, normals, UVs, colours, indices, sub-meshes and material slots, base colour, emissive, alpha mask; each glTF material becomes a `.hymat` asset (M4b). `BLEND`, metallic-roughness and unknown extensions log a warning and fall back to what is supported.
- **Textures.** External image files are ordinary texture assets with their own handles. Embedded images (GLB buffer views, data URIs) are extracted once, **byte for byte in their source format**: the extension comes from the image's `mimeType` (`image/png` → `.png`, `image/jpeg` → `.jpg`), never assumed. Formats `stb_image` can't decode (`KHR_texture_basisu`/KTX2, `EXT_texture_webp`) are reported and the material uses its colour factor. Extracted files go to `<model>.textures/<imageIndex>_<name>.<ext>` next to the model and become normal texture assets.
- **Stable references:** the model's `.hymeta` records glTF image index → texture handle and material index → slot. A re-import (or a changed GLB) reuses those handles, so materials and scenes keep their references, and a renamed model keeps its folder's handles. When the asset system gets sub-assets, embedded images can become sub-assets of the model (decoded straight from the GLB) with the same handles.
- Skins, animations and morph targets are ignored with a log line.
- Project window: a mesh tile; dragging a `.glb` into the Editor window creates an entity with a `MeshComponent`.
- `tinyobjloader` is removed (unused). Later, **ufbx** fills the same `ImportedModel` for FBX and OBJ, with skeletons and animation; Assimp and the Autodesk FBX SDK are not used. Until then FBX models are converted to GLB with Blender (a batch script), Godot's FBX2glTF, or UnityGLTF for models whose materials live in a Unity project. Bought models stay out of the public repository (a local, git-ignored folder).
- Importers are editor-only; a cooked mesh format comes with the runtime (RT8).
- Done when: a Blender well or shrine with several materials and child nodes imports the right way up and size, looks right, and survives a rename and a scene reload.

**Status (Oct 26, 2026):** M4b was checked in the editor by the user, and M5 with the Shrine Glade too (rendering and import work; the Wisp's battle didn't start because the walking player has no physics body, fixed: `EnemyChase` also starts it on touch distance at the same height). M5 code written in the user's working copy, passes the GCC syntax check; needs an MSVC build and the editor check ([Test bed](TestBed.md#features), the Models row). What it has:
- cgltf v1.14 vendored (`Hydro/vendor/cgltf`), replacing tinyobjloader in the premake files and `check.sh`.
- `Renderer/MeshImporter.*`: `ImportedModel` (nodes, meshes and primitives, materials, images; `ImportedImage`, since `ImportedTexture` is the texture importer's), `Import`, `Flatten`, `GetImportTransform`; `Renderer/MeshAssetImport.cpp`: `ImportAsset` (extracted images, a `.hymat` per material, the mapping); `Renderer/MeshImportSerializer.*`: the `.hymeta` `MeshImport` section. `Mesh` is an `Asset` (`AssetType::Mesh`, `.gltf` / `.glb`) with its material slots.
- `MeshComponent::Model`; slots the component doesn't have use the model's own materials. Saved (`ModelHandle`), imported at scene load.
- Editor: a Model field on the Mesh component, a slot list named after the model's materials (**Choose materials here** / **Use the model's materials**), the model's import settings with **Apply** in the inspector, cube tiles in the Project window, drop a model into the Editor window.
- Checked offline with a harness over `Import` + `Flatten` on the Shrine Glade's two models: Z-up, the right size, front towards -Y, 0 wrongly wound triangles (also with the mirrored roof slope, and with generated normals), data-URI and external images.
- The test scene is new: the **Shrine Glade** (`ShrineGlade.hyscene`, `scripts/shrine_glade/`), the plan's target scene in its first form, with the imported shrine and six stone lanterns among terraces, retaining walls and stairs made of built-in shapes, and the MVP's sprites, characters and interactions. It is the 3D test bed from now on.
- Not yet: import as hierarchy, a re-import when a `.gltf`'s `.bin` or images change, the Project window's "re-import" for many models.

### M6. Forward lighting and environment (H5 first slice, R13 part)

- **Directional:** `DirectionalLightComponent { Color, Intensity, IsMainLight }`, direction from the transform. `Scene::GetMainLight()`: the flagged one, else the first in entity order; more than one flagged logs a warning.
- **Point:** `Light2DComponent::Point`; its world position is (`Translation.x`, `Translation.y`, `Translation.z + Height`): Z is up, and `Height` lifts the light above the entity (a lantern's glass above its post). Checked in the scenes on October 25, 2026: all 41 lights in `StatueVillage` and all 9 in `MVP` have `Translation.z = 0`, so their world height is their `Height` and nothing moves. Saved values and the 2D light buffer unchanged.
- **Spot:** `Light2DComponent::Spot` with `InnerAngle`, `OuterAngle`, `Radius` as range, direction from the transform (local -Z by default, so a lamp over a door points down). Checked in the code: `TransformComponent::Rotation` is a `vec3` of Euler angles in radians, turned into a full 3D rotation with `glm::quat(Rotation)` in `GetTransform()`, saved as a `vec3` and edited in degrees in the inspector, so no component change is needed: direction = `glm::quat(Rotation) * (0, 0, -1)`. Aiming by numbers is clumsy until the M7 cone gizmo exists. Inner ≤ outer is enforced. Forward lighting only; the light-buffer cone is Roadmap D1 ([#89](https://github.com/joelnl74/Hydro/issues/89)).
- **Ambient:** `Light2DComponent::Global` lights become the hemisphere ambient under forward lighting, so existing scenes switched to the 3D preset keep their mood; `SceneEnvironment` (saved per scene: sky and ground ambient colours, fog colour, start and end) overrides it when set.
- The **ForwardLighting** feature (validation warning without shared depth) uploads the lights and switches the sprite and mesh pipelines to their lit variants. Up to 64 point and spot lights per view in a per-frame storage buffer (std430, one struct: position, range, colour, intensity, direction, cos inner, cos outer, type); overflow keeps the nearest 64 to the camera and logs once. The directional light and ambient are in the frame uniform.
- Shading: wrapped (half-Lambert) diffuse for meshes; upright sprites use a camera-facing normal with wrap, so they aren't black when lit from behind; emissive added after. Falloff from `RendererSettings::LightFalloff` (smooth or banded) in one shared GLSL include used by the 2D light shader too.
- Linear distance fog from `SceneEnvironment`.
- Blob shadows are translucent, depth-tested ground decals that darken.
- Stats: active lights, draws, frame time; no clustering until it is needed.
- Done when: the glade at dusk has a sun, lanterns lighting walls and Orin, a spot's cone on the wall and ground by the inn's door, glowing windows and fog; 2D-preset captures match.

**Status (Oct 26, 2026):** M6 and M7 done together in one pass (the user's choice), in the user's working copy; passes the GCC syntax check and glslang; needs an MSVC build and the editor check ([Test bed](TestBed.md#features), the M6 and M7 rows; the glade is the Shrine Glade, whose door spot light stands in for the inn's). What it has: `Renderer/Lighting.h` (`SceneEnvironment`, `ForwardLight`, `SceneLighting`, `MaxForwardLightsPerView` = 64); `DirectionalLightComponent` and `Light2DType::Spot` (`InnerAngle`, `OuterAngle`), saved, copied, in the inspector; `Scene::GetMainLight`, `Scene::Get/SetEnvironment` (saved as `Environment:` when overridden; Render Settings > Environment (scene)); `SceneRenderer::SubmitForwardLighting`; `Renderer2D::SetSceneLighting` and `UploadLighting` (`FrameLightingUniform` std140 144 bytes at set 0 binding 2, `GPULight` std430 64 bytes in a storage buffer at binding 3, `static_assert`s; nearest 64 kept); lit pipeline variants (`Lit` in the view pipeline key; `fragment_lit.frag`, `sprite_cutout_lit.frag`, `mesh.frag` lit when the view is); `lighting.glsl` and `light_falloff.glsl` (shared with `light.frag`); forward blob shadows as decals; Stats: forward-lit views, lights, dropped. The Shrine Glade builder gives the scene a dusk sun, environment and fog and the door spot light. Checked in the editor by the user (lit dusk scene in the Game view). Fix after the first run: fog was measured from the camera, so the top-down editor view (camera high above) was fogged out; it is now measured from where the camera's view meets the ground (`FogOrigin`), and the glade's dusk was darkened with smaller, brighter lantern pools. Not done: per-light culling or clustering (not needed at 8 lights); spot lights in the light buffer (D1).

### M7. Editor picking, 3D debug, diagnostics (ED1, R19 part, RA12 part)

- `RenderView::RequestEntityIDReadback(x, y)`: copy one pixel of the ID attachment into a per-frame-in-flight host buffer; read it when that frame's fence has signalled and apply it to the request it belongs to. Each request records its view, the scene and a generation counter (bumped on scene open or close, Play/Stop and a target resize) and the click's pixel; a result is **discarded** when the generation no longer matches or a newer click on the same view came after it. Never blocks.
- Mouse to pixel: window position, DPI scale, view size, Y direction; clicks outside are ignored.
- Translucent sprites are selectable (they write IDs, M1d); particles and effects are not, and clicks pass through them. Gameplay hover and targeting use physics or CPU raycasts later; the Game view and runtimes have no IDs.
- The **DebugLines** feature (Editor view): depth-tested lines: the selection's bounds, point radius, spot cone, sun direction ([#104](https://github.com/joelnl74/Hydro/issues/104), D21). Debug lines never write IDs.
- Debug names on every new GPU object, `vkCmdBeginDebugUtilsLabelEXT` per pass, mesh, triangle and draw counts in Stats; GPU timestamps per pass, read without blocking.
- Done when: clicking a mesh or a sprite selects it in both projections and in a 2D-preset scene, a click made just before Stop or a resize selects nothing instead of a wrong entity, clicking through a tree's leaves or a particle effect selects what is behind, nothing stalls, and a RenderDoc capture has named passes.

**Status (Oct 26, 2026):** done with M6 (see its status). What it has: `RenderView::RequestEntityIDReadback` / `TakeEntityIDResult` / `InvalidateEntityIDRequests` (request and generation stamped per frame-in-flight slot; resize bumps the generation); `Renderer2D::RecordPick` / `ResolvePicks` (one pixel through `VulkanImageReadback`, never waits); Oxygen `EditorLayer::UpdateClickSelection` (press and release under 4 px, not with Alt or during a drag; ImGui image pixels scaled to the view's; invalidated whenever the drawn scene changes); the `DebugLines` feature (Editor view, `RenderStage::Debug`, depth tested with shared depth, never writes IDs) with `Renderer2D::BeginDebugLines` / `DrawLine3D` / `EndDebugLines`, used by `SceneRenderer::SubmitSelectionDebugLines` (mesh bounds, point range circles, spot cone, sun arrow); per-pass labels ("View <name>", then each pass) and timestamps (`ExecuteStage`, `GetPassTimings`, the Stats window's **Passes**); `VK_EXT_debug_utils` enabled whenever available. Not done: debug names on GPU objects (`vkSetDebugUtilsObjectNameEXT`); the mouse position is ImGui's (already DPI-scaled by the backend), so a high-DPI monitor should be checked once.

## After the MVP: sun shadows

Built October 26, 2026, right after M7 ([#130](https://github.com/joelnl74/Hydro/issues/130), merged in #129; Roadmap R14 slice, Diorama RPG H6). Checked in the editor by the user in the Shrine Glade. Details: [Architecture](Architecture#sun-shadows).

- **Render features:** `Shadows` (Off / Sun) and `SpriteShadows` (None / AsDrawn / FaceSun), so each game chooses how sprites cast; the 3D preset has Sun + FaceSun. Validation errors without forward lighting or shared depth.
- **The map:** one `DEPTH32F` map per view for the main light, `RendererSettings::SunShadowMapSize` square, fitted around what the camera looks at (`ShadowDistance`), texel-snapped; soft (3 x 3 PCF) or hard texel steps (`SoftSunShadows`).
- **The pass:** `SunShadows` at `BeforeScene`, like the light buffer: meshes with `CastShadows` (alpha cut like their material) and cut-out standing sprites with `CastShadows`. FaceSun stands a copy of each sprite on its feet facing the sun (the Octopath way); the drawn sprite looks itself up on that copy (`QuadVertex::ShadowPosition`), so it never shadows itself.
- **Differences from this plan:** render graph v2 (RA6) was not needed: the shadow pass is one more hand-written transition (`RenderTargetSpecification::SampledDepth`), as for the light buffer. No cascades, spot or point shadows yet (R14 stays open for those).

## Codebase check (M0, M1, S1)

Checked against the code on October 25, 2026, before implementation. **No blockers**; three findings change the details of a step:

| Step | Finding in the code | Effect |
| --- | --- | --- |
| M0 | `VulkanDevice` enables features through `VkDeviceCreateInfo::pEnabledFeatures` (a plain `VkPhysicalDeviceFeatures`); the only device extension is `VK_KHR_swapchain` | The feature chain goes in `pNext` (`VkPhysicalDeviceFeatures2` → 1.2 → 1.3 features) and `pEnabledFeatures` becomes null; the existing anisotropy, wireframe and wide-line checks move into the chain. No new extensions are needed |
| M0 | `VulkanShader` compiles for `shaderc_env_version_vulkan_1_2` | Valid on a 1.3 device; can stay |
| M0 | The GPU's supported Vulkan version isn't logged anywhere yet (only its name, in Stats) | M0 logs it at startup; a GPU without 1.3 stops with a clear message. Not expected on current Windows drivers |
| M1b | Vendored ImGui is 1.89 WIP; `ImGuiLayer` calls `ImGui_ImplVulkan_Init(&init_info, swapChain.GetRenderPass())` and the backend has no dynamic-rendering option | The swapchain / ImGui pass keeps its `VkRenderPass`; only the offscreen passes move to dynamic rendering (M1b updated) |
| M1b | No engine pipeline targets the swapchain (ImGui builds its own) | `PipelineSpecification::RenderPass` can be removed outright |
| M1a | `VulkanImage` already creates depth images with a depth-aspect view (`IsDepthFormat`); colour attachments now have `TRANSFER_SRC` (step 0) | `RenderTarget` builds on it unchanged |
| S1 | `DioramaView` sets near planes 0.5 (perspective) and 0.1 (orthographic), far = distance + 200 | Enough `DEPTH32F` precision for cards and walls; the 2D camera's orthographic near/far of -1..1 is only used with depth off |
| S1 | Upright and billboard sprites are built in world space by `SceneRenderer` (real 3D positions, H1) | Depth testing works on them directly; no sprite geometry change |
| M1d | `QuadVertex` has no entity ID | Adds an `int EntityID` vertex attribute (M1d updated) |
| M6 | `TransformComponent::Rotation` is full 3D (Euler, `glm::quat`) | Spot lights need no transform change (M6 updated) |

## Draw categories

| Draw | Depth test | Depth write | Blending | Entity ID |
| --- | --- | --- | --- | --- |
| Opaque mesh | On | On | Off | Editor view |
| Cut-out mesh or upright sprite | On | On | Off | Editor view, kept pixels |
| Translucent sprite | On | Off | On | Editor view, visible pixels (unless not pickable) |
| Particle, effect | On | Off | On | No |
| Ground decal (a sprite) | On | Off | On | Editor view, visible pixels |
| Blob shadow | On | Off | On | No |
| HUD overlay sprite | Off | Off | On | Editor view, visible pixels |
| Debug lines and gizmos | Per overlay | Off | As needed | No |

Depth: `DEPTH32F`, cleared to 1.0, compare `LESS_OR_EQUAL` (forward Z; reverse Z later, on purpose).

## Picking

Compared on October 25, 2026; the ID attachment was chosen for the editor.

| Way | Good | Bad |
| --- | --- | --- |
| **ID attachment** (chosen) | Matches exactly what is drawn (depth, cut-out alpha, billboards, later sway and skinning) with no extra code per feature; one path for sprites and meshes; box selection reads a rectangle | One extra attachment written per frame in the Editor view; the answer arrives a frame or two later; translucent draws need a rule |
| Picking pass on click | No cost when not clicking | A second set of draws to keep in step; the editor redraws every frame anyway |
| CPU raycast | No GPU work, instant, works in a runtime | Must copy what the shaders do, needs CPU copies of meshes and textures and a BVH |
| Physics raycast | Free once colliders exist | Only collider shapes, only entities with colliders |

## Tests

Each row is a repeatable check, with a capture or a log line.

| Check | Result | From |
| --- | --- | --- |
| Village and battle (2D preset) | Match the baseline captures | M0 on |
| Editor and Game views at different sizes | Right targets, no stale descriptors | M1c |
| Fast resize, minimise, restore | No validation errors | M1a, M1b |
| Hot reload while drawing | Old pipeline used until its frames finish | M1b, M7 |
| Orin behind a wall, through a tree's leaves | Right per pixel, no sort script | S1, M3 |
| Road decal next to a wall | Never draws through it | S1, M3 |
| Perspective and orthographic | Same occlusion | S1, M3 |
| Particles over meshes | Depth-tested, blended, no holes | M3 |
| HUD in diorama | Always on top, unlit | M3 |
| Slow pan and zoom | Shimmer written down and accepted | S1, M3 |
| Stairs and bridge shapes | Z-up, normals, winding, tiling | M4 |
| Multi-node `.glb`, renamed | Right transforms, colours, size; references survive | M5 |
| A mesh in a scene without depth | Validation warning, not drawn | M4 |
| An invalid feature combination (`Meshes` without depth) | Validation error, feature left out, frame still draws | M1c, M4 |
| Two features' translucent items overlapping | Interleaved by the one sorted list | M3 |
| A high-`SortOrder` translucent effect behind a nearer translucent sprite (view-depth sorting) | The sprite is drawn over it | M3 |
| 2D-preset translucent order | Bit-for-bit today's order (captures match) | M1c, M3 |
| C++ and GLSL struct layouts | `static_assert`s on size and offsets pass | M2, M6 |
| Click a sprite in a 2D-preset scene, click through a particle effect | Sprite selected; effect never selected | M7 |
| The 41 placed point lights | Unchanged with the light buffer, right heights with forward lighting | M6 |
| Door spot light | A cone on the wall and ground | M6 |
| Play/Stop many times | No leaks or validation errors | Every step |

## Risks

| Risk | What we do |
| --- | --- |
| 2D looks different after the refactor | The 2D preset rebuilds today's pass list; baseline captures from step 0; small M1 PRs |
| M1 grows into a rewrite | Four PRs, each limited to its boundary |
| Decals and cards fight in depth | S1 before meshes, the decal rule, the camera test |
| Images, descriptors or pipelines freed while in flight | Deletion queue, persistent vs per-frame descriptors |
| glTF transforms or orientation wrong | Keep nodes, a reference cube with children, one conversion |
| Colours washed out or too dark | The colour rules before M4; 2D presentation unchanged |
| Two lighting paths drift | One shared falloff include |
| Pixel shimmer under camera motion | Measured in S1 and M3; H8 if it blocks |
| 64 forward lights too slow | Count and benchmark; clustering later |
| macOS drifts | Out of this package; revisit with the KHR extensions |

## Decisions

Made October 25, 2026.

| Topic | Decision |
| --- | --- |
| Platform | Windows, Vulkan 1.3 core; no macOS work in this package |
| Coordinates | Z-up, XY ground, 1 unit = 1 m; glTF converted once |
| Rendering setup | Render features, validated once and built into a fixed-stage `RenderGraph` v1 (no dependency tracking; the full frame graph later); presets 2D and 3D; project default, scene override, camera later; no engine modes named after a kind of game |
| Depth | Forward Z, `DEPTH32F`, clear 1.0, `LESS_OR_EQUAL` |
| Comparison | View capture to PNG and a compare script first (#99, part) |
| Spike | S1 after M1c, before M1d and M2 |
| Pipelines | A cache keyed by attachment layout, no hand-written variants |
| Descriptors | Persistent and per-frame allocators |
| Pixel art | Nearest, no mips; camera-motion test |
| Meshes | Opaque and cut-out only |
| Lighting | Two features: the 2D light buffer and forward directional, point and spot; Global lights as ambient under forward |
| HUD | Overlay sprites until runtime UI |
| Entity IDs | Editor view only; every entity's sprite or mesh writes its ID (translucent ones too), particles and effects don't; attachment in M1d, readback in M7 |
| glTF | cgltf, nodes kept; ufbx later for FBX/OBJ; `tinyobjloader` removed |
| Cooked meshes | Not in this package (RT8) |
| Frame order | Explicit code; frame graph later |

## GitHub issues

Label: **3D renderer**. All closed (done, merged in #129). Sun shadows: [#130](https://github.com/joelnl74/Hydro/issues/130) (closed).

| Step | Issue |
| --- | --- |
| 0. View capture and compare script (split from #99) | [#113](https://github.com/joelnl74/Hydro/issues/113) |
| M0. Vulkan 1.3 feature chain | [#114](https://github.com/joelnl74/Hydro/issues/114) |
| M1. Render targets, dynamic rendering, `RenderView`, render features and `RenderGraph` v1, entity ID (PRs M1a–M1d) | [#115](https://github.com/joelnl74/Hydro/issues/115) |
| S1. Shared-depth spike | [#116](https://github.com/joelnl74/Hydro/issues/116) |
| M2. Buffers, push constants, descriptors | [#117](https://github.com/joelnl74/Hydro/issues/117) |
| M3. Depth-aware sprites, decals, HUD overlay | [#118](https://github.com/joelnl74/Hydro/issues/118) |
| M4a. ShaderLibrary | under [#119](https://github.com/joelnl74/Hydro/issues/119) |
| M4. Meshes, the Standard material, unlit `Renderer3D` | [#119](https://github.com/joelnl74/Hydro/issues/119) |
| M4b. Minimal material assets | under [#119](https://github.com/joelnl74/Hydro/issues/119) |
| M5. Static glTF import | [#120](https://github.com/joelnl74/Hydro/issues/120) |
| M6. Forward lighting and environment | [#121](https://github.com/joelnl74/Hydro/issues/121) |
| M7. Picking, debug lines, labels, stats | [#122](https://github.com/joelnl74/Hydro/issues/122) |

## Sources

- [Vulkan dynamic rendering](https://docs.vulkan.org/features/latest/features/proposals/VK_KHR_dynamic_rendering.html)
- [Vulkan descriptor sets](https://docs.vulkan.org/spec/latest/chapters/descriptorsets.html)
- [glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [Unity URP: custom renderer features](https://docs.unity3d.com/Manual/urp/renderer-features/create-custom-renderer-feature.html)
- [Unreal Engine: Render Dependency Graph](https://dev.epicgames.com/documentation/unreal-engine/render-dependency-graph-in-unreal-engine)
- [Godot 4: The Compositor](https://docs.godotengine.org/en/4.4/tutorials/rendering/compositor.html)
- [Bevy: RenderGraph](https://dev-docs.bevyengine.org/bevy/render/render_graph/struct.RenderGraph.html)
- [FrameGraph: Extensible Rendering Architecture in Frostbite (GDC 2017)](https://www.gdcvault.com/play/1024612/FrameGraph-Extensible-Rendering-Architecture-in)
