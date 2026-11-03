# Post-processing plan

Planned October 26, 2026, after the [3D renderer MVP](Renderer-3D-MVP-Plan) and sun shadows were merged (#129, #130). Expands Roadmap R16 and the [Diorama RPG](https://github.com/joelnl74/Hydro/blob/main/docs/DioramaRPG.md) item H7 into ordered steps. Platform: Windows, Vulkan 1.3. Branch: `dev/hdr`. Tracking: one GitHub issue per step ([Issues](#github-issues)), label **3D renderer**.

After each merged step, update this page with what actually shipped and anything that differed, as the [3D renderer MVP plan](Renderer-3D-MVP-Plan) does.

## Goal

**Warm light against cool shade, without losing the pixel art.** Lantern flames, candles, lit windows and spells glow with a soft halo at dusk and night, while the player, the ground, trees and walls stay crisp and keep the palette the Shrine Glade was painted in. Each scene has its own look (a town at dusk, a cave, a battle at night), and looks can be shared through render profiles.

Bloom adds a halo **to** a sharp image; it never blurs the image itself. Restrained and selective, not an overall haze.

### Done when

1. The village and battle scenes (2D preset) match their baseline captures: nothing in the 2D path changes.
2. The Shrine Glade at dusk and day, bloom off and on, from the same paused frame: lanterns, candles and windows glow; the walls beside them are lit by their point lights, not by the glow; Orin, the ground and the trees stay sharp.
3. HUD prompts and menus never glow or change colour; editor debug lines are still hidden behind walls; click-to-select works in the Editor and Game views.
4. Two scenes share a Dusk profile; one overrides its post-processing; everything survives save, reload, Play/Stop and rename.
5. Resizing, minimising, Play/Stop and shader hot reload run clean under validation; GPU time and memory with bloom off and on are written down.

### Not in this package

Depth of field (#135), colour grading and LUTs (#137), pixel stability and a low-resolution world (#136), auto-exposure, vignette, light shafts and volumetrics (H9), TAA and FXAA, ACES or AgX as alternatives, RenderGraph v2 (RA6), emission in the 2D light-buffer path (#87).

## Decisions

Made October 26, 2026.

| Topic | Decision |
| --- | --- |
| Look | The diorama look of Octopath Traveler as the reference, not photorealism. Order of value: local light contrast and shadows (done), depth and composition, **selective emissive bloom (this plan)**, pixel stability, then cinematic polish (depth of field, grading) |
| Scene colour | `RGBA16F` in the 3D preset (`RenderFeatureSettings::HDR`); the 2D preset keeps its 8-bit sRGB path, unchanged |
| Tonemap | The highlight roll-off of **Khronos PBR Neutral**: identity below 0.76, so the palette survives; only bright values roll off. Its toe is left out (it crushed the night scene's darks, measured Oct 27). ACES and AgX are not built (they shift hues) |
| Exposure | Manual, in EV, default 0. No auto-exposure |
| Bloom | Soft threshold (knee), downsample/upsample chain from half resolution, up to 6 levels, added in linear HDR before the tonemap |
| Emission | On sprites now: colour and intensity, default 0; added after lighting, so shadows and night don't darken a flame. Not a light: lanterns keep their point lights |
| HUD and debug | Drawn after the tonemap, unlit, never bloomed; debug lines still depth-tested against the scene |
| Where settings live | **Per scene.** A scene owns its environment and post-processing; a **render profile** asset (`.hyrender`) is an optional, shared starting point. Nothing about the look is set per project. Replaces H7's `PostProcessComponent` on the camera |
| Render graph | v1 stays: one new fixed stage, hand-written transitions as for the light buffer and the shadow map |

### Why per scene with profiles

A game made of many scenes with different moods can't share one project-wide look, and copying values between scenes drifts. Godot's `Environment` resource and Unity's volume profiles solve this the same way: the look is data a scene points at, overridable locally. Render features (depth, meshes, shadows, HDR, bloom on or off) stay separate: they decide how the frame is built and rebuild the render graph; the profile only holds values.

## The frame

```
BeforeScene     2D light buffer | sun shadow map
Scene pass      (HDR colour + the view target's depth and entity ID)
  Opaque          meshes, decals, cut-out sprites
  Translucent     the sorted translucent list
  AfterLighting   2D light composite (2D preset only)
PostProcess     (outside any pass)
  BloomPrefilter  HDR colour -> half resolution, soft threshold
  BloomDown       6 levels max, 13-tap filter
  BloomUp         tent filter, added level by level
  Tonemap         HDR + bloom * intensity -> exposure -> PBR Neutral -> the view's sRGB colour
Output pass     (the view target: colour, depth and entity ID loaded)
  Overlay         HUD sprites, unlit particles, editor outlines
  Debug           editor debug lines, depth tested
```

Without HDR (the 2D preset, or HDR off) there are no PostProcess passes and the view keeps its single pass from Opaque to Debug, exactly as today.

### Targets

- The **view target** (`RenderViewData::Target`) stays what the editor shows, captures and picks from: sRGB colour, the shared depth, the entity ID. ImGui, `RequestCapture` and click-to-select don't change.
- **Scene colour** (`RenderViewData::SceneColor`): `RGBA16F`, colour only, the view's size, one image per frame in flight. The scene pass draws into it while using the view target's depth and ID images (`VulkanRenderTarget::Begin` takes another target's colour images).
- **Bloom chain**: `RGBA16F`, half the view's size and down, per view and frame in flight; levels stop before 8 px; recreated on resize through the deletion queue.
- **Transitions** (hand-written, render graph v1): scene colour attachment -> sampled at the scene pass's end; bloom levels written -> sampled between passes; the view colour is written by the tonemap (`DontCare` load), then loaded by the output pass; depth and ID stay in their attachment layouts across both passes.

### Shaders

- `bloom_prefilter.frag`, `bloom_down.frag`, `bloom_up.frag`, `tonemap.frag`, all on `composite.vert`'s fullscreen triangle.
- Colour: linear everywhere; the sRGB conversion happens once, in the sRGB attachment's write (no manual gamma in the shaders).

## Settings

```cpp
// RenderFeatures.h: how the frame is built (rebuilds the graph).
bool HDR = false;   // 3D preset: on. Needs Lighting = Forward
bool Bloom = false; // 3D preset: on. Needs HDR

// The scene's look (P1, P2; moved into profiles in P4).
struct ScenePostProcess
{
	float Exposure = 0.0f;       // EV
	bool Bloom = true;           // a quick off switch for comparisons
	float BloomThreshold = 1.0f; // linear HDR
	float BloomKnee = 0.5f;
	float BloomIntensity = 0.05f; // tuned on the glade
	uint32_t BloomLevels = 6;
};
```

**P4, render profiles:** a `RenderProfile` asset (`.hyrender`, a handle, YAML) with an `Environment` section (sky and ground ambient, fog) and a `PostProcess` section. A scene has a profile handle (0 = none) and, per section, a source: **Profile**, **Scene** (its own values) or, for the environment only, **None** (today's fallback: Global lights as ambient, no fog). Existing scenes load with their environment as Scene values. Editing a profile changes every scene that uses it. `Scene::SetRenderProfile` lets a script switch the look at runtime (the glade's day, dusk and night).

**Emission (P3):** `SpriteRendererComponent::EmissionColor` (linear, default white) and `EmissionIntensity` (default 0), `QuadVertex::Emission`; the lit sprite shaders add `texture.rgb * emission` after lighting and before fog. Pixels the alpha test drops emit nothing. The whole sprite emits, so a torch is a body sprite and a flame sprite. Particle emitters get the same intensity.

## Order of work

```
P0  Baseline captures of the Shrine Glade (dusk, day; Game and Editor views)    (with P5)
P1  HDR scene colour, exposure, PBR Neutral tonemap, output pass for HUD/debug  #131
P2  Bloom render feature                                                         #102
P3  Emissive sprites (and particles)                                             #132
P4  Per-scene look and render profile assets                                     #133
P5  Shrine Glade tuning, captures, performance                                   #134
```

P1 and P2 can be one branch with separate commits. Every step: `scripts/check.sh`, an MSVC Debug build at `/W4` with validation, 2D captures compared with the baseline.

### P1. HDR and the tonemap (#131)

**Status (Oct 26, 2026):** code written in the user's working copy on `dev/hdr` (not committed); passes the GCC syntax check and glslang; needs an MSVC build and the editor check ([Test bed](Test-Bed), the "HDR and the tonemap" row). What it has: `RenderFeatureSettings::HDR` (in the 3D preset; saved as `HDR` in the render features), the `HDR` feature with `RenderGraphBuilder::RequireSceneColor`, stages `PostProcess` and `Resolve`, `RenderViewData::SceneColor` and `PassColorTarget`, `VulkanRenderTarget::Begin/End(..., colorTarget)`, the split recording in `RecordView`, `Renderer2D::RecordTonemap` and `tonemap.frag`, `ScenePostProcess` (`Renderer/PostProcess.h`, `Scene::Get/SetPostProcess`, saved as `PostProcess:`), Render Settings > Post-processing (scene), Stats: HDR views; the Shrine Glade builder turns HDR on. Differences from the plan: no validation rule ties HDR to forward lighting (the 2D light composite works in HDR too); the scene colour is sampled with `texelFetch` (no sampler state matters).

- `RenderFeatureSettings::HDR`, the `HDR` feature (validation: needs forward lighting), `RenderStage::PostProcess`, the output pass.
- `SceneColor` target, `VulkanRenderTarget::Begin` with borrowed colour, `tonemap.frag`, the `Tonemap` pass.
- `ScenePostProcess::Exposure` saved in the scene (`PostProcess:`), Render Settings > Post-processing (scene).
- Done when: 2D captures match; the glade with HDR on looks close to HDR off (differences written down); HUD and debug lines unchanged; picking works; resize and hot reload are clean.

### P2. Bloom (#102)

**Status (Oct 27, 2026):** code written in the user's working copy on `dev/hdr` (not committed), on top of P1; passes the GCC syntax check and glslang (push-constant blocks checked at 16 bytes with glslang's reflection); needs an MSVC build and the editor check ([Test bed](Test-Bed), the "Bloom" row). What it has: `RenderFeatureSettings::Bloom` (in the 3D preset; an error without HDR), the `Bloom` pass at PostProcess (`Renderer2D::RecordBloom`: prefilter with soft threshold and Karis average, down and up the chain, each step a short `VulkanRenderTarget` pass), `RenderViewData::BloomLevels` (up to 6, half size each, none under 8 px), `bloom_common.glsl`, `bloom_prefilter.frag`, `bloom_down.frag`, `bloom_up.frag`, the tonemap adding level 0 times `BloomIntensity / levels`; `ScenePostProcess` bloom settings (on/off, threshold 1, knee 0.5, intensity 0.6, radius 1; saved), Render Settings > Post-processing (scene) > Bloom, Stats. The glade's emission is still at most 1, so it barely blooms until P5 (or a lower threshold).

**P1 (Oct 27):** checked in the editor by the user: exposure works in stops; HDR off and on at exposure 0 differed because of PBR Neutral's toe, which was taken out (see Decisions); a push-constant block padded with a `vec3` was 28 bytes (validation error), fixed with floats.

- The `Bloom` feature (needs HDR), its three pass kinds, the chain targets, the bloom settings and a preview toggle; stats for levels and sizes.
- Done when: bloom off/on captures; no pumping or fireflies on a slow pan; tiny views clamp their levels; GPU time and memory written down.

### P3. Emissive sprites (#132)

**Status (Oct 27, 2026):** code written in the user's working copy on `dev/hdr` (not committed), on top of P2; passes the GCC syntax check and glslang; needs an MSVC build and the editor check ([Test bed](Test-Bed), the "Emissive sprites" row). What it has: `SpriteRendererComponent::EmissionColor` / `EmissionIntensity` and `ParticleEmitter2DComponent::EmissionIntensity` (saved only when above 0, in the inspector), `Renderer2D::SetEmission` (state, like `SetEntityID`), `QuadVertex::Emission` (68 bytes, `vertex.vert` location 6, flat); all four sprite shaders add colour times emission (the lit ones after lighting and shadow, before fog). The glade's `Wisp 1` emits at 1.5 as the check. Differences from the plan: the unlit sprite shaders emit too (so an unlit view or HUD sprite brightens the same way); the 2D light-buffer path still darkens it (#87).

- Component fields, serialisation, inspector; `QuadVertex::Emission`; the lit sprite shaders; particle emission.
- Done when: intensity 0 changes nothing; the glade's flames and candles glow and aren't darkened by shadow.

### P4. Render profiles (#133)

**Status (Oct 27, 2026):** code written in the user's working copy on `dev/hdr` (not committed), on top of P3; passes the GCC syntax check (Render Settings checked by hand with a stub `windows.h`, which `check.sh` skips); needs an MSVC build and the editor check ([Test bed](Test-Bed), the "Render profiles" row). What it has: `RenderProfile` (`Renderer/RenderProfile.h`: `RenderProfileData`, `RenderLookSource`, `SceneLook`; an `Asset` of type `RenderProfile`), `RenderProfileSerializer` (`.hyrender`, handle first; the environment and post-processing maps, now also used by `SceneSerializer`), the asset type, its loader and handle-in-file; `Scene::Get/SetLook`, `SetRenderProfile`, `GetRenderProfile`, `GetActiveEnvironment` / `GetActivePostProcess` (used by `SceneRenderer`), `Look:` in the scene file (the profile is loaded with the scene); Render Settings > **Look (scene)** (profile picker, **Save as profile**, a source per section, the fields of whichever values are used), a selected `.hyrender` in the inspector, Project window **New Render Profile** and a sky-over-ground tile; `RenderLookUI` (shared fields, saving an edited profile once the edit is finished). Differences from the plan: the environment's **None** stays the existing "Own environment" checkbox inside the scene's or the profile's values (not a third source); `ShrineGladeScript`'s 1/2/3 presets take the environment over for the run (switches it to the scene's own values) until P5 turns them into profiles. P3 (Oct 27): checked in the editor (the Wisp glows and blooms; bloom off and on captures).

- The asset type, serialiser, Project window tile and **New Render Profile**, the scene's handle and per-section sources, Render Settings > Look (scene) with **Save as profile**, `Scene::SetRenderProfile`.
- Done when: two scenes share a profile; a local override; save, reload, rename, Play/Stop.

### P5. The glade's look (#134)

**Status (Oct 27, 2026):** written in the user's working copy (not committed); needs the editor check ([Test bed](Test-Bed), "The glade's times of day"). Done: `ShrineGlade/RenderProfiles/Day`, `Dusk`, `Night.hyrender`; the scene uses Dusk for both sections and has HDR and Bloom saved on; `ShrineGladeScript`'s 1 / 2 / 3 switch profiles with `Scene::SetRenderProfile` (the sun and lanterns stay in the script; its colours are the fallback when a profile is missing); the lantern fire box emits at 4 (was 1.5), the shrine's alcove at 1.6 (was 1), the Wisp at 1.5 (P3); the two white placeholders (their textures went with the old assets on Oct 25) are now the old monk (`Npc Elder`, `Characters/Monk.png` from the user's sheet, `scripts/shrine_glade/import_monk.py`) and a treasure chest drawn in code, closed and open with a potion (`Chest Shrine`, `Props/TreasureChest.png`, `scripts/shrine_glade/chest.py`). `build.py` writes the profiles and the look too, but can't run until it has sprite templates again (`MVP.hyscene` was deleted), so this step edited the scene and materials directly. P4 (Oct 27): checked in the editor (save as profile, remove, add another). **Captures (Oct 27, user, 1280 x 720 Game view, plaza framing):** mean linear brightness Day 0.133, Dusk 0.091, Night 0.052; at most 0.04 % of pixels clip to white in any of them (the roll-off holds). Bloom off / on at Dusk: the frame's mean is the same (0.0902 / 0.0905), the lantern windows' surroundings are about 8 % brighter with it on: a halo, not a haze. The monk and the treasure chest show in place of the placeholders. Notes for later tuning: the lantern windows stay lit by day (their emission is a material, not switched by the preset; only the point lights go out); Night reads as a deep blue dusk rather than full night (raise its contrast or lower the sky ambient if wanted). **GPU time (Oct 27, user, Debug build, RTX 5080, the Editor and Game windows both drawing, so every pass below is the sum of two views; bloom level 0 402 x 288, i.e. a view of about 804 x 576):** Bloom 0.768 ms, Tonemap 0.017 ms, SunShadows 0.316 ms, Meshes 0.225 ms, CutoutSprites 0.053 ms, Decals 0.004 ms, Overlay 0.044 ms; the whole 2D pass 1.442 ms. Bloom is the most expensive pass, about 0.38 ms per view: eleven short dependent rendering passes (prefilter, five down, five up), each waiting for the one before, so at this size it is bound by the gaps between passes, not by pixels; it should grow little with resolution. Fine for now (2-3 % of a 60 fps frame for two views); if it matters later: fewer levels for small views, or the chain as compute dispatches into one mip-mapped image. Timings from a Debug build: a Release build will differ on the CPU side, the GPU times should be close. **Memory** (estimated from the formats): per view and frame in flight, the scene colour is 8 bytes a pixel (3.7 MB at 804 x 576, 16.6 MB at 1920 x 1080) and the bloom chain about a third of that at half size (1.2 MB / 5.5 MB), so about 10 MB per view at this size and 44 MB per view at 1080p with two frames in flight. Stats also showed "Last batch fill" as 4294948340: with two views the batch count is summed over both, and the fill (worked out from the totals) underflowed; now "Fullest batch" (`Statistics::FullestBatchQuads` in `Renderer2D.h`, the fullest single batch of any view). Left: a slow pan (bloom stability) and a tiny Game window.

- `build.py`: emission on the lantern fire boxes, candles and windows, a few glowing wisps; Dusk, Day and Night profiles used by ShrineGladeScript.
- Captures before and after each step, a slow pan and zoom, GPU time per pass, the [Test bed](Test-Bed) rows.

### P6. Depth of field (#135)

**Status (Oct 31, 2026):** code written in the user's working copy (not committed), after the package; passes the GCC syntax check and glslang (the push-constant block checked at 112 bytes with glslang's reflection) and a numpy model of the passes on a synthetic image (a sharp bar stays sharp next to a blurred background, a blurred foreground spreads over its neighbours); needs an MSVC build and the editor check ([Test bed](Test-Bed), the "Depth of field" row of `docs/TestBed.md`). What it has: `RenderFeatureSettings::DepthOfField` (in the 3D preset; an error without HDR or shared depth; saved as `DepthOfField` in the render features), the `DepthOfField` pass at PostProcess (`Renderer2D::RecordDepthOfField`) and `RenderGraphBuilder::RequireSampledDepth` (the view target's depth is left readable after the scene pass); `Renderer2D::SetViewFocus`, which `SceneRenderer` calls every frame with `CameraBasis::GetGroundFocus()` (where the view meets z = 0, the fog's origin, now shared with the fog) and the view direction; three passes per view: `dof_coc.frag` (the signed circle of confusion from the depth, `R16F` at the view's size, new `ImageFormat::R16F`), `dof_prepare.frag` (scene colour and CoC at half size), `dof_blur.frag` (a golden-angle gather blur at half size, Gustafsson 2018, at most 128 samples), shared push constants in `dof_common.glsl` / `DepthOfFieldPushConstants`; the Tonemap pass mixes the blur in before the bloom and exposure (`tonemap.frag` bindings 2 and 3). `ScenePostProcess`: `DepthOfField` (a comparison switch), `DofNearStart`, `DofFarStart`, `DofRange` (metres along the view from the focus point, in front and behind), `DofMaxRadius` (percent of the view's height); saved in scenes and `.hyrender` profiles (missing keys: the defaults). Render Settings > Rendering: **Depth of field**; Look (scene) > Depth of field; Stats: depth of field views and the blur's size. The Shrine Glade has the feature on and its Day, Dusk and Night profiles have Near start 16 m, Far start 4 / 2 / 2 m, Range 14 / 14 / 12 m, Max radius 0.5 / 0.6 / 0.6 %.

**Found while tuning:** the focus is where the view meets z = 0, not where the camera aims. With the glade's framing (70 degrees from straight down, 35 degree lens, focus lead 3 m, focus rise 2.2 m) that point is about 25 m from the camera and the maiden about 10 m in front of it on the plaza (about 14 m at 1.5 m up, 19 m at 3 m), so the near start must be at least that; on the highest terraces she can leave the sharp band. A camera focus distance (for example on the camera, set by `DioramaCamera` to the distance it aims at) would fix it; not done, it changes what the fog's origin means too.

**Known gaps:** the half-size blur is mixed in bilinearly, so a sharp object leaves about a pixel of its colour on a blurred background at its edge (a depth-aware upsample would remove it); the bokeh is a plain disc (no highlight weighting); no GPU timings yet.

## Risks

| Risk | What we do |
| --- | --- |
| The palette shifts under the tonemap | PBR Neutral, exposure 0, captures against the HDR-off frame; grading later in its own step (#137) |
| Everything glows (haze) | Threshold above 1 with a soft knee, low intensity, emission only where placed |
| Fireflies and flicker on small bright pixels | Karis average in the first downsample; check a slow pan |
| HUD or picking broken by the second pass | The output pass loads the same depth and ID images; tests for both views |
| Freed images still in flight | Every new target per frame in flight, freed through the deletion queue |
| 2D path changes | No post passes without HDR: the single-pass recording is kept |

## After this package

In order of value for the diorama look: depth of field focused on the player (#135, written: P6 above), pixel stability or a low-resolution world (#136), colour grading and a LUT (#137), then atmosphere (light shafts, weather; H9) and only what benchmarks ask for.

## GitHub issues

| Step | Issue |
| --- | --- |
| Sun shadows (done) | [#130](https://github.com/joelnl74/Hydro/issues/130) |
| P1. HDR, exposure, Neutral tonemap, output pass | [#131](https://github.com/joelnl74/Hydro/issues/131) |
| P2. Bloom | [#102](https://github.com/joelnl74/Hydro/issues/102) |
| P3. Emissive sprites | [#132](https://github.com/joelnl74/Hydro/issues/132) (the 2D light-buffer side stays [#87](https://github.com/joelnl74/Hydro/issues/87)) |
| P4. Per-scene look and render profiles | [#133](https://github.com/joelnl74/Hydro/issues/133) |
| P5. Shrine Glade tuning and captures | [#134](https://github.com/joelnl74/Hydro/issues/134) |
| P6. Depth of field (written Oct 31, needs the editor check) | [#135](https://github.com/joelnl74/Hydro/issues/135) |
| Later: pixel stability | [#136](https://github.com/joelnl74/Hydro/issues/136) |
| Later: colour grading and LUT | [#137](https://github.com/joelnl74/Hydro/issues/137) |

## Sources

- [Khronos PBR Neutral tone mapper](https://github.com/KhronosGroup/ToneMapping/tree/main/PBR_Neutral)
- [Next generation post processing in Call of Duty: Advanced Warfare (Jimenez, SIGGRAPH 2014)](https://www.iryoku.com/next-generation-post-processing-in-call-of-duty-advanced-warfare/): the downsample/upsample bloom
- [LearnOpenGL: physically based bloom](https://learnopengl.com/Guest-Articles/2022/Phys.-Based-Bloom)
- [Godot: Environment and post-processing](https://docs.godotengine.org/en/stable/tutorials/3d/environment_and_post_processing.html)
- [The style's Wikipedia article](https://en.wikipedia.org/wiki/HD-2D) and the [Octopath Traveler developer spotlight](https://www.unrealengine.com/spotlights/octopath-traveler-s-hd-2d-art-style-and-story-make-for-a-jrpg-dream-come-true?lang=ja): the effects the style relies on
