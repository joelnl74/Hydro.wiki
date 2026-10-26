# Missing engine features

What the `StatueVillage` lighting demo (Oct 24, 2026) needed that the engine does not have yet. The scene was built only from existing features (ECS, scripts, sprites, animator, global and point lights, blob shadows), so every item below is something that was worked around in a script, a Python generator or by hand. It has not been run in the engine yet: once there is a real screenshot, compare it with the reference image and re-rank this list.

Each item has a GitHub issue (or an existing one) and a [Roadmap](Roadmap) ID. When one is built, remove it here and tick the Roadmap row.

## Summary

| ID | Feature | Priority | Roadmap | Issue |
| --- | --- | --- | --- | --- |
| MF1 | Emissive / unlit sprites | Medium | D1, D17 | [#87](https://github.com/joelnl74/Hydro/issues/87) (2D light buffer); forward-lit sprites: done in [Post-processing plan](Post-Processing-Plan) P3 ([#132](https://github.com/joelnl74/Hydro/issues/132), Oct 27, 2026: `EmissionColor` / `EmissionIntensity` on sprites, `EmissionIntensity` on particle emitters) |
| MF2 | Real 2D shadow casters | Medium | D1 | [#88](https://github.com/joelnl74/Hydro/issues/88) |
| MF4 | Light animation and time of day | Medium | D19 | [#90](https://github.com/joelnl74/Hydro/issues/90) |
| MF5 | Sorting layers and a Y-sort mode | Medium | D9 | [#91](https://github.com/joelnl74/Hydro/issues/91) |
| MF6 | Tilemaps and terrain blending | Medium | D8, D16 | [#92](https://github.com/joelnl74/Hydro/issues/92) |
| MF10 | Entity hierarchy | Medium | S3 | [#95](https://github.com/joelnl74/Hydro/issues/95) |
| MF11 | Script fields in the inspector | Medium | E7 | [#96](https://github.com/joelnl74/Hydro/issues/96) |
| MF14 | Runtime player and screenshot capture | Medium | RT1, RT2 | [#99](https://github.com/joelnl74/Hydro/issues/99) |
| MF22 | Animation events and a sprite state machine | Medium | D6, D7 (#77, #78) | #77, #78 |
| MF3 | Spot lights, light offset and cookies | Low | D1 | [#89](https://github.com/joelnl74/Hydro/issues/89) |
| MF7 | Sprite atlas packing for single textures | Low | D3 (#85) | #85 |
| MF8 | Sprite size, Single-texture pivot and per-axis tiling | Low | D18 | [#93](https://github.com/joelnl74/Hydro/issues/93) |
| MF9 | Input pressed / released this frame | Low | C1 | [#94](https://github.com/joelnl74/Hydro/issues/94) |
| MF12 | 2D camera follow and bounds | Low | D11 | [#97](https://github.com/joelnl74/Hydro/issues/97) |
| MF13 | Waypoint path follower | Low | D20 | [#98](https://github.com/joelnl74/Hydro/issues/98) |
| MF15 | Sprite materials and animated shaders | Low | R11 | [#100](https://github.com/joelnl74/Hydro/issues/100) |
| MF16 | 2D particles | Low | D12 | [#101](https://github.com/joelnl74/Hydro/issues/101) |
| MF17 | Bloom and glow | High (planned) | R16 | [#102](https://github.com/joelnl74/Hydro/issues/102), [Post-processing plan](Post-Processing-Plan) P2 (3D preset) |
| MF18 | Normal maps on sprites | Low | D1 | [#103](https://github.com/joelnl74/Hydro/issues/103) |
| MF19 | Editor gizmos for lights, shadows and paths | Low | D21 | [#104](https://github.com/joelnl74/Hydro/issues/104) |
| MF20 | Light culling and a half-resolution light buffer | Low | R18 | Roadmap R18 |
| MF21 | In-game text and debug HUD | Low | U1 | Roadmap U1 |

## What worked without engine changes

Global and point lights as a per-view light buffer, blob shadows, `Multiply2x` compositing, sprite sheets with pivots, `.hyanim` clips, native scripts for the day/dusk/night presets, flicker, camera follow and the waypoint NPC, and the GPU timing of the light, shadow and composite passes in the Stats window.

## The features

### MF1. Emissive / unlit sprites

**Priority:** Medium · **Roadmap:** D1, D17 · **Issue:** [#87](https://github.com/joelnl74/Hydro/issues/87)

**Gap.** The light buffer is multiplied over everything, so lamp glass, lit windows, fire and the torch flame get darkened at night. The scene fakes them with extra point lights and a hidden brazier.

**How to implement.** Add `SpriteRendererComponent::Emission` (0 = lit, 1 = unlit; saved, copyable, inspector). `Renderer2D::DrawQuad` takes a flag; unlit quads go to a second batch that is drawn into the view's colour target after the composite (alpha blend, same sort key among themselves). Cheaper alternative: write an emission mask into the scene target's alpha and let `composite` do `mix(lit, colour, mask)`; pick this only if sorting between lit and unlit sprites matters.

**Touches.** `Components.h`, `EntitySerializer`, inspector, `SceneRenderer`, `Renderer2D` (new batch + `RecordComposite`)

### MF2. Real 2D shadow casters

**Priority:** Medium · **Roadmap:** D1 · **Issue:** [#88](https://github.com/joelnl74/Hydro/issues/88)

**Gap.** `Shadow2DComponent` is a hand-placed blob under each object (137 in the scene). Nothing is cast from a light, so moonlight and lamp pools never throw shadows of walls, trees or the statue.

**How to implement.** `ShadowCaster2DComponent` (local polygon or box points, `Light2D::CastShadows`). Give the light pass a depth-stencil attachment. Per shadow-casting light: clear stencil, draw the occluder edges extruded away from the light into the stencil, then draw the light quad with stencil == 0. For one global directional light (moon) use projected sprite shadows instead: shear the sprite quad along the light direction and draw it with `BlendMode::Darken`. Do the projected shadows first, they need no stencil.

**Touches.** `Renderer2D::RecordLightPass`, `RenderViewData` (stencil), `light.frag`, new component + serializer/inspector, `RendererSettings::Shadows`

### MF3. Spot lights, light offset and cookies

**Priority:** Low · **Roadmap:** D1 · **Issue:** [#89](https://github.com/joelnl74/Hydro/issues/89)

**Gap.** `Light2D` has no Offset, so a lamp's light is a separate entity placed by hand at the lamp head. No cone lights for windows or the doorway.

**How to implement.** Add `Offset` (Vec2), `Type::Spot` (inner and outer angle, direction from the transform's Z rotation) and `Cookie` (texture handle) to `Light2D`. `light.frag` multiplies the falloff by a smoothstep on the angle and samples the cookie by the light-space UV. The quad already covers the radius.

**Touches.** `Components.h`, `EntitySerializer`, `light.frag`, `Renderer2D`, inspector

### MF4. Light animation and time of day

**Priority:** Medium · **Roadmap:** D19 · **Issue:** [#90](https://github.com/joelnl74/Hydro/issues/90)

**Gap.** Flicker, the Day/Dusk/Night presets and the lamp switch-on are all done by `VillageDirectorScript` by tag-name lookup. Every lit game would copy that script.

**How to implement.** `LightFlicker2DComponent` (Amplitude, Speed, Seed, noise or sine) applied at submission in `SceneRenderer` as a multiplier, so the saved `Intensity` is never mutated. `TimeOfDay2DComponent` on the ambient light entity: a list of keys (time, colour, intensity) and a current time; the lamps use `Light2D::NightOnly` (intensity scaled by a night factor). Later the key list becomes an asset (AS).

**Touches.** `Components.h`, `SceneRenderer`, a system in `OnUpdateRuntime` for the clock, serializer/inspector

### MF5. Sorting layers and a Y-sort mode

**Priority:** Medium · **Roadmap:** D9 · **Issue:** [#91](https://github.com/joelnl74/Hydro/issues/91)

**Gap.** Y-sorting is a script on every moving sprite and a `round(4 * tile y)` bake on static ones, because `SortOrder` is a plain int.

**How to implement.** Named sorting layers in `ProjectConfig` plus `SpriteRendererComponent::SortLayer`. A project setting `SortMode { Order, YAxis }`; in `YAxis` mode `SceneRenderer` builds the key `(layer, order, -feet y)` from the transform and the sprite pivot, so no script is needed. Replaces `YSortScript` and `VillageYSortScript`.

**Touches.** `ProjectConfig`/`ProjectSerializer`, project settings window, `SceneRenderer`, `Components.h`

### MF6. Tilemaps and terrain blending

**Priority:** Medium · **Roadmap:** D8, D16 · **Issue:** [#92](https://github.com/joelnl74/Hydro/issues/92)

**Gap.** The ground is one baked 1920x1152 texture made by a Python script, plus ~50 separate prop textures. There is no way to paint or change it in the editor.

**How to implement.** `Tileset` (sprite sheet + tile list) and `TilemapComponent` (chunks of 16x16 tile indices, batched into `Renderer2D` as one draw per chunk and texture). Editor brush, fill, erase and picker in the Editor window. Rule tiles (edge, corner, inner corner) cover grass-to-dirt transitions; decals cover paths. Needs the atlas work (MF7) to stay at one texture per tileset.

**Touches.** new `Scene/Tilemap*`, `SceneRenderer`, editor tool, serializer; see Roadmap D8

### MF7. Sprite atlas packing for single textures

**Priority:** Low · **Roadmap:** D3 (#85) · **Issue:** #85

**Gap.** The scene uses ~60 single-sprite textures. Each takes a slot, and `Renderer2D` starts a new draw after 32, so the batches split.

**How to implement.** Already tracked in #85: an import or cook step that packs sprites into atlases and rewrites UVs, with the sprite keeping its own handle.

**Touches.** `TextureImport`, asset registry, `Renderer2D`

### MF8. Sprite size, Single-texture pivot and per-axis tiling

**Priority:** Low · **Roadmap:** D18 · **Issue:** [#93](https://github.com/joelnl74/Hydro/issues/93)

**Gap.** Quad size comes from the transform scale, so every placement needed `scale = pixels / PPU` computed outside the engine. Single textures are always centre-pivoted (feet-pivoted props needed an offset), and `TilingFactor` is one float, so only square quads tile.

**How to implement.** `SpriteRendererComponent::SizeMode { Transform, Native }`: Native uses texture pixels / PixelsPerUnit as the base size. Honour `DefaultPivot` for Single sprite mode (it is only read for Multiple). `TilingFactor` becomes a `glm::vec2` in `DrawQuad`, the quad vertex and `Components.h` (a migration reads a float as both axes).

**Touches.** `TextureImport`, `Components.h`, `Renderer2D::DrawQuad`, `quad.vert/frag`, serializer

### MF9. Input pressed / released this frame

**Priority:** Low · **Roadmap:** C1 · **Issue:** [#94](https://github.com/joelnl74/Hydro/issues/94)

**Gap.** `Input::IsKeyPressed` is level-only, so scripts (`VillageDirectorScript`, the camera) keep their own previous-state booleans for every key.

**How to implement.** `Input` records key and mouse state per frame: `IsKeyDown` (edge), `IsKeyUp` (edge), `IsKeyHeld`. Update it once per frame from `Application` after `Window::OnUpdate`. This is the first part of C1; action maps can follow.

**Touches.** `Input`, `Application`

### MF10. Entity hierarchy

**Priority:** Medium · **Roadmap:** S3 · **Issue:** [#95](https://github.com/joelnl74/Hydro/issues/95)

**Gap.** The street lamps, windows and torch each have a sprite entity and a separate light entity. Moving one by hand leaves the other behind.

**How to implement.** `RelationshipComponent` (parent, first child, next sibling as `UUID`) with world-transform propagation and a dirty flag; the light and shadow components read the world position. Hierarchy panel with drag to reparent. Prefabs then carry the lamp as one unit.

**Touches.** see Roadmap S3

### MF11. Script fields in the inspector

**Priority:** Medium · **Roadmap:** E7 · **Issue:** [#96](https://github.com/joelnl74/Hydro/issues/96)

**Gap.** Scripts are configured by entity-tag conventions (`Walker <Name>`, `Waypoint <Name> n`, `Light Lamp ...`). That is fragile and cannot be edited in the inspector.

**How to implement.** A `Fields` list on `NativeScriptComponent` (name, type: float, int, bool, string, vec2/3/4, colour, `Entity`) that the script registers in `ScriptRegistry::Register`, saved per instance, drawn in `DrawComponents`, and pushed into the script before `OnCreate`.

**Touches.** `ScriptableEntity.h`, `ScriptRegistry`, `EntitySerializer`, inspector

### MF12. 2D camera follow and bounds

**Priority:** Low · **Roadmap:** D11 · **Issue:** [#97](https://github.com/joelnl74/Hydro/issues/97)

**Gap.** `VillageCameraScript` follows the player, clamps to the map and handles zoom keys by hand.

**How to implement.** `CameraFollow2DComponent` (Target `UUID`, Smoothing, DeadZone, Bounds rectangle, Zoom limits) and a system after scripts and before the render submission. Bounds clamp uses the viewport aspect from `Scene::GetViewportAspectRatio()`.

**Touches.** `Components.h`, new system, serializer/inspector

### MF13. Waypoint path follower

**Priority:** Low · **Roadmap:** D20 · **Issue:** [#98](https://github.com/joelnl74/Hydro/issues/98)

**Gap.** NPC walking is a script that finds waypoint entities by tag. There is no way to see or edit the path.

**How to implement.** `WaypointPath2DComponent` (points in local space, speed, pause, ping-pong or loop) plus `WaypointFollower2DComponent`, and a system in `OnUpdateRuntime` that moves the entity and writes a facing direction for the animator (needs MF22). The editor draws the path (MF19).

**Touches.** `Components.h`, new system, serializer/inspector

### MF14. Runtime player and screenshot capture

**Priority:** Medium · **Roadmap:** RT1, RT2 · **Issue:** [#99](https://github.com/joelnl74/Hydro/issues/99)

**Gap.** No engine screenshot of the scene could be made, so it was compared with the reference only through an offline mockup. There is no way to compare the renderer with a reference image automatically.

**How to implement.** (a) `Runtime` executable that opens a `.hyproj` and a scene from the command line (RT1). (b) `Renderer::ReadbackView(RenderView&)` that copies the view's image to a host buffer through `VulkanDevice::SubmitImmediate` and returns RGBA8 pixels. (c) `--screenshot out.png --frames N` on the runtime and a Capture button in the Game window. (b) also gives the CI tests (#74) golden-image checks.

**Touches.** `Renderer`, `VulkanDevice`, `RenderView`, new `Runtime` project

### MF15. Sprite materials and animated shaders

**Priority:** Low · **Roadmap:** R11 · **Issue:** [#100](https://github.com/joelnl74/Hydro/issues/100)

**Gap.** Water is 86 animated tiles. A scrolling or rippling shader, reflections of the statue and lamps and wind sway on trees are not possible: sprites only have the one quad shader.

**How to implement.** `Material` asset (shader + parameter block + textures; R11) that a sprite can reference. `Renderer2D` batches by material, with per-batch uniform data and a `Time` value. Start with one 'water' material that scrolls UVs and distorts with a noise texture.

**Touches.** `Renderer2D`, `SpriteRendererComponent`, asset system

### MF16. 2D particles

**Priority:** Low · **Roadmap:** D12 · **Issue:** [#101](https://github.com/joelnl74/Hydro/issues/101)

**Gap.** Fireflies, chimney smoke and torch sparks are missing from the scene.

**How to implement.** `ParticleEmitter2DComponent` (rate, lifetime, start/end size and colour, velocity cone, texture sheet), simulated on the CPU in a system and drawn through `Renderer2D::DrawQuad` with additive blending. GPU particles only if a profile asks for them.

**Touches.** `Components.h`, new system, `Renderer2D`

### MF17. Bloom and glow

**Priority:** Low · **Roadmap:** R16 · **Issue:** [#102](https://github.com/joelnl74/Hydro/issues/102)

**Gap.** Lamps have no halo. The light buffer is already RGBA16F, but the scene colour target is not HDR, so bloom has nothing to threshold.

**How to implement.** HDR scene colour target, a bright-pass, a separable blur on a mip chain, and an add in the composite. Controlled by a `Bloom` section in `RendererSettings`. Part of the R16 post-process stack.

**Touches.** `Renderer2D`, `RenderViewData`, `RendererSettings`, `RenderSettingsWindow`

### MF18. Normal maps on sprites

**Priority:** Low · **Roadmap:** D1 · **Issue:** [#103](https://github.com/joelnl74/Hydro/issues/103)

**Gap.** The reference scene's stone and roofs read as 3D under the lamp light. Flat sprites cannot do that.

**How to implement.** Sprite normal texture slot. The 2D pass writes a second colour attachment (view-space normals); the light shader reads it and uses `dot(N, L)`. Needs the multiple render targets from RA1 and doubles the sprite texture slots, so do it after MF7.

**Touches.** `RenderViewData`, `Renderer2D`, `light.frag`, `SpriteRendererComponent`

### MF19. Editor gizmos for lights, shadows and paths

**Priority:** Low · **Roadmap:** D21 · **Issue:** [#104](https://github.com/joelnl74/Hydro/issues/104)

**Gap.** A light's radius, a shadow's size and offset and a waypoint path can only be read as numbers in the inspector. Tuning the scene meant guessing and reloading.

**How to implement.** After D2 (lines and circles): draw the selected entity's light radius, the shadow rectangle and the waypoint path in the Editor window, with drag handles for the radius and size.

**Touches.** `Renderer2D` shapes (D2), `EditorLayer`, Editor window

### MF20. Light culling and a half-resolution light buffer

**Priority:** Low · **Roadmap:** R18 · **Issue:** Roadmap R18

**Gap.** All 17 lights and 137 shadows are drawn every frame. Cheap here, but a bigger scene will not be.

**How to implement.** Measure first: the Stats window now shows light, shadow and composite GPU ms. Then cull lights and shadows against the camera rectangle in `SceneRenderer`, and add a `LightBufferScale` setting (1, 1/2) to `RendererSettings`.

**Touches.** `SceneRenderer`, `RendererSettings`, `Renderer2D`

### MF21. In-game text and debug HUD

**Priority:** Low · **Roadmap:** U1 · **Issue:** Roadmap U1

**Gap.** Preset and toggle status is only logged to the Console; nothing can be shown over the scene in play mode.

**How to implement.** U1: FreeType font asset and `Renderer2D::DrawString`. Then a small debug overlay for scripts.

**Touches.** see Roadmap U1

### MF22. Animation events and a sprite state machine

**Priority:** Medium · **Roadmap:** D6, D7 (#77, #78) · **Issue:** #77, #78

**Gap.** The walker picks Walk/Idle and Up/Down clips by hand in `WaypointWalkScript`, and footstep sounds or lamp effects have no hook.

**How to implement.** Already tracked in #77 (events to scripts) and #78 (animator state machine with parameters).

**Touches.** `SpriteAnimator`, `SpriteAnimation`

## Open issues checked against the code (Oct 24, 2026)

All 28 issues that were open before this pass (#35 to #85) were read and their claims searched for in `main`. None is fixed. Notes:

| Issue | Status |
| --- | --- |
| #83 Project window thumbnails | Partly done: `ThumbnailBaker` / `ThumbnailManager` exist and the asset picker uses them; the Project window does not |
| #68 RenderView ImGui textures | Still valid, harmless while the editor makes two views once; thumbnails, previews or more Game windows would hit it |
| #85, #82, #77, #78 | Valid; commented with what `StatueVillage` needed |
| #73, #74 | Valid; the new scripts, GPU timers and scene are still unbuilt in MSVC |
| All others | Valid, unchanged |

New issues from this page: #87 to #104.
