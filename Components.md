# Components

Every engine component, what it's for, which systems use it, and how to attach native scripts. For the rules behind them (components are data, behaviour lives in systems, frame order), see [Scene, ECS and systems](Scene-and-ECS). For writing scripts (lifecycle, every hook, what a script may call) see [Scriptable entity](Scriptable-Entity). This page lives only in the wiki; it describes the code as of October 25, 2026.

Engine components live in `Hydro/src/Hydro/Scene/Components/Components.h`, except `NativeScriptComponent`, which is in `Scene/Scripting/ScriptableEntity.h`.

## At a glance

| Component | What it is | Saved (`.hyscene` / `.hyprefab`) | Copied on Play | Inspector |
| --- | --- | --- | --- | --- |
| `TagComponent` | The entity's name | Yes | Yes | Name field at the top |
| `IDComponent` | The entity's `UUID` | Yes | Yes (same UUID) | Shown read-only |
| `RelationshipComponent` | The entity's parent (`UUID`); none = a root | Yes (a prefab keeps its subtree's links; its root has none) | Yes | No: drag rows in the Hierarchy window |
| `TransformComponent` | Position, rotation, scale, relative to the parent (local) | Yes | Yes | Yes |
| `WorldTransformComponent` | The transform in the world (derived from the hierarchy) | No | No (recomputed) | No |
| `SpriteRendererComponent` | A coloured, optionally textured quad; a sprite of a sheet | Yes (texture by handle, sprite by name) | Yes (shares the texture) | Yes: colour, texture (pick or drop), tiling or sprite, flip, facing, alpha mode (Default / Cut-out / Translucent: how it draws with shared depth, M3), Overlay (HUD: drawn last, unlit, no depth test), cast shadows (sun shadows), emission colour and intensity |
| `SpriteAnimatorComponent` | Plays named clips on the sprite | Yes (`.hyanim` handle, start clip, play on start, speed; not the play state) | Yes (shares the set; play state starts fresh) | Yes: animations (pick or drop), start clip, play on start, speed |
| `MeshComponent` | A static 3D mesh: a built-in shape with its sizes (M4) or an imported model (`.gltf` / `.glb`, M5), with a Standard material per slot | Yes (model handle, shape, size, steps / segments, material slots: asset handle and inline settings, cast shadows) | Yes (shares the cached mesh and material) | Yes: **Mesh** section with the model field (or the shape, size, steps / segments), the material slots (asset field or **Save as Material Asset**, or the model's own materials), albedo and emissive textures, tint, tiling, emission, alpha cut-off, filter, cast shadows |
| `CameraComponent` | A camera the game can look through | Yes | Yes | Yes |
| `Light2DComponent` | A light: global (ambient), point or spot (spot: forward lighting only) | Yes | Yes | Yes: type, colour, intensity, radius / range, height, spot angles |
| `DirectionalLightComponent` | The sun of forward lighting (M6), shining along the entity's -Z; the main light casts the sun shadows | Yes (colour, intensity, main light, cast shadows, shadow strength, distance, bias) | Yes | Yes: **Directional Light** section; **Add Component > Directional Light** |
| `Shadow2DComponent` | A soft blob shadow under the entity | Yes | Yes | Yes: offset, size, strength |
| `Rigidbody2DComponent` | Makes the entity a Box2D body (static, dynamic or kinematic) | Yes | Yes | Yes: type, fixed rotation, bullet, gravity scale, damping |
| `BoxCollider2DComponent` | A rectangle that collides or senses overlaps | Yes | Yes | Yes: offset, size, material, sensor |
| `CircleCollider2DComponent` | A circle that collides or senses overlaps | Yes | Yes | Yes: offset, radius, material, sensor |
| `ParticleEmitter2DComponent` | Emits 2D particles (settings only; the particles live in the scene's `ParticleSimulation2D`) | Yes (every setting) | Yes | Yes: emission, particles at birth, over lifetime, look, light, cleanup |
| `UICanvasComponent` | A runtime UI canvas: its elements are the descendants with a rect; covers the view, or (World) pinned to the entity's position | Yes (reference resolution, scale mode, space and world box, sort order, visible, blocks input, draw debug) | Yes | Yes: **UI Canvas** section (shows the scale at the Game view's size); **Add Component > UI > Canvas** |
| `UIRectComponent` | Where a UI element sits in its parent's rect (anchors, pivot, position, size; Y up) | Yes | Yes | Yes: **UI Rect** with anchor presets (the Transform section is hidden) |
| `UIResolvedRectComponent` | The element's rect as laid out, in canvas pixels (derived) | No | No (recomputed) | Debug builds only, read-only |
| `UIImageComponent` | An image (or flat colour) filling the rect; nine-slice borders | Yes (texture by handle, sprite by name) | Yes | Yes: texture, sprite, colour, slice borders, flip |
| `UITextComponent` | Text in the rect, in a bitmap font | Yes (font by handle) | Yes | Yes: font (pick or drop a `.fnt`), text, colour, scale, alignment, wrap, line spacing, visible characters, shadow; shows the lines it takes |
| `UILayoutGroupComponent` | Stacks its direct children vertically or horizontally (UI4) | Yes | Yes | Yes: direction, spacing, padding, child alignment, stretch across, fit content; driven children say "Driven by layout group" |
| `UIScrollViewComponent` | Scrolls its children vertically and cuts its subtree to its rect; keeps the focus in view (UI6) | Yes (scroll position, follow focus, scrollbar by UUID) | Yes (the scrollbar reference remapped) | Yes: scroll, follow focus, scrollbar picker |
| `UIFocusVisibilityComponent` | Shows the element only while its button is (or isn't) focused: cursors, highlights (UI6) | Yes | Yes | Yes: show while focused / not focused |
| `UIButtonComponent` | Makes the element focusable and pressable (keyboard from UI3a, pointer from UI3b) | Yes (Up / Down / Left / Right by UUID, only when set) | Yes (references remapped by Duplicate and prefabs) | Yes: interactable, event, tints, navigation (Explicit: pick the Up / Down / Left / Right buttons); shows its state while playing |
| `NativeScriptComponent` | C++ scripts attached to the entity | Yes, by registered name, with their `HY_PROPERTY` values | Bindings and their values on Play and Duplicate (new instances) | Yes: list, remove, **Add Script**, exposed fields |

"Copied on Play" means `Scene::Copy` takes it into the runtime scene (the `CopyableComponents` list, plus Tag, ID and script bindings). `DuplicateEntity` uses the same list.

## Which systems use what

| System | Runs in | Reads | Writes |
| --- | --- | --- | --- |
| Native scripts | `Scene::OnUpdateRuntime`, stage 1 (play mode only) | `NativeScriptComponent` | Whatever the scripts touch |
| Physics | `Scene::OnUpdateRuntime`, stage 2: `PhysicsWorld2D::Step` at a fixed 60 Hz, then `DispatchPhysicsEvents` | `Rigidbody2DComponent`, the colliders, `TransformComponent` | `TransformComponent` of dynamic bodies; the collision and trigger hooks of scripts |
| Sprite animation | `UpdateSpriteAnimations`, `Scene::OnUpdateRuntime` stage 3, after physics (play mode only) | `SpriteAnimatorComponent` | `SpriteAnimatorComponent` (play state), `SpriteRendererComponent` (`Texture`, `SpriteIndex`, `FlipX`) |
| Engine systems | `Scene::OnUpdateEditor` (also called at runtime) | — | — (none yet; transform propagation goes here) |
| Primary camera lookup | `Scene::GetPrimaryCameraEntity` | `CameraComponent` | — |
| Sprite submission | `SceneRenderer::SubmitSprites` (from `RenderEditor` / `RenderRuntime`) | `TransformComponent` + `SpriteRendererComponent` | `Renderer2D` (textured quads) |
| Light submission | `SceneRenderer::SubmitLights` | `TransformComponent` + `Light2DComponent` | `Renderer2D` (`DrawLight` / `DrawGlobalLight`; a view with a light is drawn lit) |
| Forward lighting (M6) | `SceneRenderer::SubmitForwardLighting` (views with Lighting = Forward) | `TransformComponent` + `Light2DComponent`, the main `DirectionalLightComponent`, the scene's environment | `Renderer2D::SetSceneLighting` (the lit sprite and mesh shaders) |
| Shadow submission | `SceneRenderer::SubmitShadows` | `TransformComponent` + `Shadow2DComponent` | `Renderer2D` (`DrawShadow`; only shows in lit views) |
| Mesh submission | `SceneRenderer::SubmitMeshes` (only with the Meshes feature and shared depth) | `TransformComponent` + `MeshComponent` | `Renderer3D` (`DrawMesh` per sub-mesh) |
| Game camera | `SceneRenderer::RenderRuntime` | `CameraComponent` + `TransformComponent` of the primary camera | `Renderer2D` (view-projection) |
| UI layout | `Scene::ResolveUILayout`, stage 6 in both updates, the start of the game and the start of rendering | `UICanvasComponent`, `UIRectComponent`, the hierarchy, the viewport | `UIResolvedRectComponent` |
| UI submission | `SceneRenderer::SubmitUI` (`RenderRuntime` only: the Game view) | `UICanvasComponent`, `UIResolvedRectComponent`, `UIImageComponent`, `UITextComponent` (laid out by `TextLayout`) | `Renderer2D` (screen-space overlay quads) |
| Saving / loading | `EntitySerializer` | Every saved component | Every saved component |
| Play copy | `Scene::Copy` | `CopyableComponents`, Tag, ID, script bindings | The runtime scene |
| Galaxy demo (Oxygen only) | `EditorLayer::UpdateGalaxy`, play mode | `GalaxyStar` | `TransformComponent`, `SpriteRendererComponent` |

## The components

### TagComponent

`std::string Tag`: the name shown in the hierarchy and the inspector.

- `Scene::CreateEntity(name)` adds it; an empty name becomes `"Entity"`.
- Only entities with both a Tag and an ID show up in the hierarchy, are saved, and are copied on Play.

### IDComponent

`UUID Id`: a random 64-bit ID that stays the same across saves.

- Added by `Scene::CreateEntity` (new random ID) or `CreateEntityWithUUID` (a given one, used when loading).
- Loading a scene keeps saved IDs; instantiating a prefab gives a new one, so copies never clash. `Scene::Copy` keeps them, so an entity has the same ID in the editor scene and in the play copy.
- Refer to other entities by `UUID` (or `Entity`), never by pointer. Find one with `Scene::GetEntityByUUID`.

### RelationshipComponent

`UUID Parent`: the entity's parent in the scene's hierarchy (Roadmap S3, Oct 29, 2026). An entity without the component is a root; the component is removed rather than set to 0.

- Change it only through the scene: `Scene::SetParent(child, parent)` and `Scene::MoveEntity`. They keep the scene's entity list in depth-first order (a parent first, then its whole subtree), which the hierarchy relies on. Writing `Parent` directly breaks that.
- Edited in the **Hierarchy** window: drag a row onto the middle of another to make it a child, onto its top or bottom edge for a sibling, onto Root for a root; **Create Child**, **Unparent**. The child stays where it is in the world.
- Saved as `RelationshipComponent: { Parent: <uuid> }` (roots write nothing). A prefab saves the entity with its whole subtree and keeps the links between them. Loading a scene repairs impossible parents (missing, the entity itself, a cycle) by making the entity a root, with a warning.
- Read the tree with `GetParent`, `GetChildren`, `HasChildren`, `GetSubtree`, `IsAncestorOf`, `GetDepth`. `DestroyEntity` takes the children with it.
- `TransformComponent` is relative to the parent; `WorldTransformComponent` holds the result. `Scene::SetParent` keeps the child where it is in the world by default (`keepWorldTransform`), and so does `MoveEntity`. `DuplicateEntity` copies the whole subtree.
- Rendering, lights, particles, physics and the gizmo place things by their world transform, so children follow their parent. Scripts read and write the local `TransformComponent`; for a child, use `Scene::GetWorldPosition` / `SetWorldPosition` when the position in the world matters. Physics bodies should be roots or under parents with an even scale (the inspector warns). See [Scene and ECS](Scene-and-ECS#hierarchy).

### WorldTransformComponent

`Matrix`, plus `Translation`, `Rotation` (a quaternion) and `Scale` split from it: the entity's transform in the world, its `TransformComponent` combined with every ancestor's.

- Derived data: added and removed together with the `TransformComponent` (registry signals), written only by `Scene::ResolveTransforms` (stage 4 in both updates, the start of the game, the start of rendering). Never saved, copied on Play or shown in the inspector; don't write it.
- Read it wherever the position in the world matters (the renderer, lights and particles do). Physics runs before the transforms stage, so it uses `Scene::GetWorldTransform` instead. It is as of the last `ResolveTransforms`; `Scene::GetWorldTransform(entity)` is always current, and `Scene::SetWorldTransform(entity, matrix)` places an entity in the world (it warns and returns false when the result would need shear).

### TransformComponent

| Field | Default | Meaning |
| --- | --- | --- |
| `Translation` | `0, 0, 0` | World position, in world units (not pixels) |
| `Rotation` | `0, 0, 0` | Euler angles in **radians** (the inspector shows degrees) |
| `Scale` | `1, 1, 1` | Size; a sprite is 1×1 units at scale 1 |

- `GetTransform()` returns `translate * rotate * scale`.
- Used by sprites (their quad), and by cameras (position and rotation only; a camera ignores scale).
- Positions are relative to the parent (see `RelationshipComponent`); UI elements ignore the transform and use `UIRectComponent`.

### SpriteRendererComponent

| Field | Default | Meaning |
| --- | --- | --- |
| `Color` | `1, 1, 1, 1` | RGBA, multiplies the texture; alpha-blended (alpha below 1 is see-through) |
| `Texture` | `nullptr` | `Ref<Texture2D>`; null draws a plain coloured quad (the white texture). Sprites using the same file share one texture |
| `TilingFactor` | `1` | How many times the texture repeats across the quad (the sampler wraps). Single textures only |
| `SortOrder` | `0` | Higher draws on top; equal values: lower Z first |
| `SpriteIndex` | `0` | Which of the texture's sprites to draw: the whole image for a Single texture, the first sprite of a sheet. A playing Sprite Animator sets it |
| `FlipX`, `FlipY` | `false` | Mirror the image horizontally / vertically |
| `CastShadows` | `true` | Sun shadows: a cut-out Upright or Billboard sprite casts one, as drawn or turned to face the sun (render features: Sprite shadows). Saved only when off. Turn it off for grass and flowers |
| `EmissionColor` | `1, 1, 1` | Linear RGB, multiplies the sprite's own colours for its glow (white = the texture's colours) |
| `EmissionIntensity` | `0` | The sprite glows: its colour (texture times `Color`) times `EmissionColor` times this is added after the lighting, so it stays bright at night and in shadow (flames, candles, lit windows). Above about 1 it blooms (render features HDR and Bloom). The whole sprite glows: give a torch's flame its own sprite. 0 = none; both saved only when above 0 |

- Drawn as a 1×1 quad shaped by the entity's `TransformComponent`. Without one it isn't drawn (the inspector adds a transform when you add a sprite).
- The image is stretched to the quad: set the transform's scale to the image's aspect ratio (the texture field's tooltip shows its size).
- **Setting a texture.** In the inspector click the **Texture** field to pick a PNG/JPG/TGA/BMP, or drag an image from the **Project** window onto it; **X** clears it. In code: `sprite.Texture = Texture2D::LoadFromFile(path);` (returns `nullptr` and logs if the file can't be read).
- **Saved** as `Texture: Textures/player.png`, relative to the project's asset folder (absolute if the file is outside it). Keep textures inside the asset folder so the project can move.
- Any number of different textures per frame: one draw call takes 32 (one is the white texture), and the renderer starts another draw call when it needs more ("texture flushes" in Stats).
- **Sprite sheets.** A texture whose `<image>.hymeta` says `SpriteMode: Multiple` is a sheet of named sprites ([Architecture](Architecture#sprite-sheets-and-import-settings)). The inspector then shows a **Sprite** dropdown instead of Tiling; the quad is placed by the sprite's pivot (feet for characters) and keeps the transform's scale (set it to the sprite's size in units). Saved as `Sprite: Farmer_Down_0` (by name, so re-slicing keeps it) plus `SpriteIndex` as the fallback.
- TODO(assets): `Texture` becomes an `AssetHandle` once the asset system exists ([Architecture](Architecture#asset-system)); scenes saved now keep loading.
- No depth test: sprites are drawn from low to high `SortOrder`, then lower Z first, then in the order the scene stores them.

### SpriteAnimatorComponent

| Field | Default | Meaning |
| --- | --- | --- |
| `Animations` | `0` | `AssetHandle` of the `SpriteAnimationSet` (`.hyanim` file) with the clips. Sprites using the same file share one set |
| `StartClip` | empty | Clip played when the game starts; empty = the set's `DefaultClip` |
| `PlayOnStart` | `true` | Start `StartClip` on the first runtime update; off = wait for `SpriteAnimator::Play` |
| `Speed` | `1` | Playback rate (2 = twice as fast, 0 = frozen) |
| `State` | — | Runtime playback (`SpriteAnimatorState`: clip, frame, time, ping-pong direction, playing, finished). Not saved, not shown as fields; reset when the game starts. Only `UpdateSpriteAnimations` and `SpriteAnimator` write it ([component state rule](Scene-and-ECS#where-runtime-state-lives-component-state-rule) 2) |

- Needs a `SpriteRendererComponent` (the inspector adds one, and a transform): it writes the sprite's `Texture`, `SpriteIndex` and `FlipX` every runtime frame. Nothing animates while editing; picking a start clip shows its first frame.
- **From scripts:** `SpriteAnimator::Play(GetEntity(), "WalkLeft")` (safe every frame: an already playing clip carries on), `Stop`, `Pause`, `Resume`, `IsPlaying`, `IsFinished`, `GetCurrentClip`, `GetFrameIndex`, `SetSpeed` (changes the saved `Speed`: use it in play mode). Don't write `State` from scripts. See [Scene and ECS](Scene-and-ECS#sprite-animation).
- **Setting the animations.** Click the **Animations** field to pick a `.hyanim`, or drag one from the **Project** window; **X** clears it. Saved as `Animations: Characters/Farmer.hyanim`, relative to the asset folder. Edit the clips in the **Animation** window (double-click the `.hyanim`); saving reloads every animator that plays it.
- The play state (`State`) isn't saved and `Scene::OnRuntimeStart` resets it, so a loaded scene and the play copy start fresh. While playing, the inspector shows "Playing <clip>, frame N" (read through `SpriteAnimator`).

### CameraComponent

| Field | Default | Meaning |
| --- | --- | --- |
| `Primary` | `true` | The game looks through the first camera with this set |
| `Camera.Projection` | `Orthographic` | `Perspective` or `Orthographic` |
| `Camera.PerspectiveFOV` | `45` | Vertical field of view, degrees |
| `Camera.PerspectiveNear` / `Far` | `0.01` / `1000` | Clip planes |
| `Camera.OrthographicSize` | `10` | World units visible vertically |
| `Camera.OrthographicNear` / `Far` | `-1` / `1` | Clip planes (sprites at Z = 0 sit in between) |

- `Camera` is a `SceneCamera` (`Renderer/SceneCamera.h`): plain projection settings. Where the camera is and where it points come from the entity's `TransformComponent`, and its aspect ratio comes from the scene's viewport (`Scene::OnViewportResize`; in Oxygen, the Game window's size).
- Ticking **Primary** in the inspector unticks every other camera. In code, keep it to one yourself: `GetPrimaryCameraEntity` returns the first one it finds.
- The Game window shows the primary camera; the Editor window always uses the editor's own camera. Without a primary camera the Game window says so and draws nothing.

### Light2DComponent

| Field | Default | Meaning |
| --- | --- | --- |
| `Type` | `Point` | `Point` lights the area around the entity; `Global` lights the whole view equally (the ambient colour); `Spot` lights a cone (forward lighting only) |
| `Color` | white | Linear RGB |
| `Intensity` | `1` | Multiplies `Color`; above 1 over-brightens, up to 2x the sprite's colour |
| `Radius` | `5` | Point and spot: how far the light reaches, in world units (a spot's range) |
| `Height` | `0` | Point and spot: how far above the entity the light is (a lantern's glass above its post). Forward lighting: along Z; light buffer: up the screen top-down, up the standing sprite with a tilted camera |
| `InnerAngle`, `OuterAngle` | `20`, `30` | Spot only, degrees from its axis: full light inside the inner angle, none outside the outer one (outer is kept at least inner). It points along the entity's -Z, turned by its rotation |

- A view that gets at least one light is drawn lit: the lights go into a light buffer that is multiplied over the scene. Views without lights are drawn as before. **Render Settings > Lighting** switches it on and off and picks a smooth or banded falloff (the curve is `assets/shaders/light.frag`, hot reloaded).
- Global lights add up to the ambient colour. With only point lights, everything they don't reach is black, and the editor view is dark too: add a global light.
- A point light is placed by the entity's transform. Lights are drawn through the camera like sprites, so give the light the Z of the sprites it lights.
- Under **forward lighting** (Render Settings > Lighting mode: Forward; the 3D preset) there is no light buffer: sprites and meshes are lit in their shaders by the point and spot lights (up to 64 per view, the nearest to the camera), the sun (`DirectionalLightComponent`) and the ambient: the scene's **Environment** (sky and ground colours, fog) or, without one, its Global lights.
- See [Architecture](Architecture#2d-lighting) for how the passes work, and [Forward lighting](Architecture#forward-lighting).

### DirectionalLightComponent

| Field | Default | Meaning |
| --- | --- | --- |
| `Color` | warm white `(1, 0.95, 0.85)` | Linear RGB |
| `Intensity` | `1` | Multiplies `Color` |
| `IsMainLight` | `false` | The scene's sun (`Scene::GetMainLight`) is the one marked, else the first in the scene's order; several marked logs a warning once |
| `CastShadows` | `true` | The main light's shadow map, when the render features have Shadows = Sun |
| `ShadowStrength` | `1` | 1 = no direct sun in shadow (ambient, point and spot lights still reach it); lower = lighter shadows |
| `ShadowDistance` | `24` | Metres around what the camera looks at that get shadows (the map's half width); smaller = sharper |
| `ShadowBias` | `1` | Scales how far surfaces are pushed out of their own shadow: raise it for speckled surfaces, lower it when shadows float off their casters |

- Forward lighting only (M6); the light buffer ignores it. Its light travels along the entity's -Z, turned by its rotation (rotation 0 shines straight down; the transform's position doesn't matter, the editor draws its arrow from there).
- Selecting it in the Editor view draws its direction as an arrow (M7 debug lines).
- **Sun shadows** (render features: Shadows = Sun, in the 3D preset): the main light gets a shadow map, see [Architecture](Architecture#sun-shadows). Meshes with `CastShadows` and cut-out standing sprites with `CastShadows` cast it; every lit sprite and mesh receives it.

### Shadow2DComponent

| Field | Default | Meaning |
| --- | --- | --- |
| `Offset` | `(0, 0)` | From the entity's position, in world units (0 suits a sprite whose pivot is at its feet) |
| `Size` | `(1.5, 0.5)` | Width and height of the ellipse in world units (the transform's scale is not applied) |
| `Strength` | `0.5` | 0 = none, 1 = black at the centre; it fades to nothing at the edge |

- A blob that grounds the sprite, not a cast shadow: it does not move with the lights and sprites do not shadow each other. It darkens whatever light reaches that spot, ambient included.
- Only shows in lit views (the scene needs a Light 2D), and **Render Settings > Lighting > Shadows** must be on. The softness curve is `assets/shaders/shadow.frag`, hot reloaded.

### Rigidbody2DComponent and the colliders

| `Rigidbody2DComponent` | Default | Meaning |
| --- | --- | --- |
| `Type` | `Dynamic` | `Static` never moves; `Dynamic` is moved by the simulation; `Kinematic` is moved by the game (velocity or by writing its transform), pushes dynamic bodies, is not pushed |
| `FixedRotation` | `false` | Collisions never turn it |
| `IsBullet` | `false` | Continuous collision for fast small bodies |
| `GravityScale` | `1` | Top-down games use `0` |
| `LinearDamping`, `AngularDamping` | `0` | Slow movement and turning over time; top-down bodies use a high linear damping (8 to 10) so they stop quickly |

| Collider | Fields | Meaning |
| --- | --- | --- |
| `BoxCollider2DComponent` | `Offset`, `Size`, `Material`, `IsSensor` | A rectangle in the entity's local space; offset and size are multiplied by the entity's X/Y scale when the body is made |
| `CircleCollider2DComponent` | `Offset`, `Radius`, `Material`, `IsSensor` | A circle; the larger of the X and Y scales multiplies it |
| `PhysicsMaterial2D` | `Density` (1), `Friction` (0.3), `Restitution` (0) | Shared by both colliders |

- An entity with a collider and no rigidbody is a **static** body. A **sensor** detects overlaps (trigger events) but nothing bounces off it.
- The bodies live in a Box2D world made when the game starts (`Scene::OnRuntimeStart`; `PhysicsWorld2D`), stepped at 60 Hz. Components are read **once**, when the body is made: changing a collider or body field during play does not change the live body. Entities spawned during play get a body at the start of the next physics step.
- Dynamic bodies are moved by the simulation: set their velocity (`Physics2D::SetLinearVelocity`), don't write their transform. Static bodies are never synced from the transform.
- Collision and trigger events reach scripts as `OnCollisionEnter/Exit` and `OnTriggerEnter/Exit` ([Scriptable entity](Scriptable-Entity#every-function-you-can-override)). See [Test bed](Test-Bed#collision-layout) for how the village uses them, and turn on **Overlays > Collider Outlines** in the Editor window to see the shapes.

### ParticleEmitter2DComponent

Emits 2D particles at the entity's position while the game runs. **Settings only** ([component state rule](Scene-and-ECS#where-runtime-state-lives-component-state-rule) 3): the live particles and playback state live in the scene's `ParticleSimulation2D`, simulated by `UpdateParticles` (stage 5, after transforms). Add it with **Add Component > Particle Emitter 2D**; nothing shows while editing (previews are Roadmap V6).

- **From scripts:** `Particles2D::Play(entity)` (from the start of a loop, `BurstCount` included), `Stop(entity, clear = false)`, `Burst(entity, count)`, `IsPlaying`, `GetAliveCount`. A one-shot effect can also be made in code: create an entity, add a transform and an emitter with `Looping` off, `Rate` 0, a `BurstCount` and `DestroyWhenFinished` (the battle's hit sparks do this, `Scripts/BattleScripts.h`).
- **Drawing:** lit emitters are sorted with sprites by `SortOrder` (then Z) and drawn as a group; **Unlit** emitters are drawn after the lighting, on top of every sprite. `Additive` still draws alpha-blended until Roadmap V4. No texture = a soft round dot.

| Group | Fields (defaults) | Meaning |
| --- | --- | --- |
| Emission | `PlayOnStart` (on), `Looping` (on), `Duration` (1 s), `Rate` (10 / s), `BurstCount` (0), `MaxParticles` (64, at most 4096), `Seed` (0) | `BurstCount` particles at the start of every loop, then `Rate` per second; `Seed` 0 = new random pattern each playback, any other value = the same pattern every time |
| Shape | `Shape` (`Point`), `ShapeSize` (0.5, 0.5) | `Point`, `Circle` (radius `ShapeSize.x`) or `Box` (`ShapeSize` width x height), around the entity's position. A cone is a `Point` with a narrow `Spread` |
| At birth | `Lifetime` (0.5–1 s), `Speed` (1–2), `Direction` (90°, up), `Spread` (30° either side), `StartSize` (0.1–0.2), `StartRotation` (0), `AngularVelocity` (0) | Ranges are `FloatRange` (Min, Max): each particle picks a value between them. Saved as `[Min, Max]` |
| Over lifetime | `StartColor` (white), `EndColor` (white, alpha 0), `EndSizeScale` (1), `Gravity` (0, 0), `Drag` (0), `Turbulence` (0) | Colour and size go from start to end over each particle's life (curves are V3). `Turbulence` is a random push, for wandering fireflies |
| Look | `Texture` (0 = soft dot), `SpriteIndex`, `Blend` (`Alpha` / `Additive`), `Lighting` (`Lit` / `Unlit`), `Space` (`Ground` / `View`), `SortOrder` (0), `EmissionIntensity` (0) | Sorted with sprites by `SortOrder`. `EmissionIntensity`: each particle's colour times this is added after the lighting (sparks, embers; blooms above about 1). Unlit + Additive = emissive (V4). `Space`: `Ground` (default) spreads the particles' 2D offsets over the floor (x, y); `View` spreads them over the camera's right and up, so a burst faces a tilted 3D camera (the battle's hit sparks and dust). A top-down camera draws both the same |
| Light | `LightRadius` (0 = none), `LightIntensity` (1), `MaxLights` (0) | Optional point lights on the youngest particles (V4). Glow never depends on this |
| Cleanup | `DestroyWhenFinished` (off) | One-shot effects: the entity is destroyed once it stopped emitting and no particles are left (V5) |

- World space: a particle stays where it was emitted when the entity moves.
- Loading clamps values that would break the simulation (negative rate or lifetime, Min above Max, more than 4096 particles); missing keys keep the defaults.

### MeshComponent

A static mesh drawn by `Renderer3D` into the shared depth buffer (M4 of the [3D MVP plan](Renderer-3D-MVP-Plan)). It only draws when the scene's effective render features have **Meshes** on and **Depth = Shared** (the 3D preset); otherwise the Console warns once. Shapes are Z-up, their base centred on the entity's position at z = 0; the transform's scale multiplies `Size`.

| Field | Default | Meaning |
| --- | --- | --- |
| `Model` | `0` | A model (a Mesh asset: `.gltf` / `.glb`, M5); 0 = the built-in `Shape`. Dropping a model into the Editor window makes an entity with it |
| `Shape` | `Box` | `Box`, `Plane`, `Ramp` (rises toward +Y), `Stairs`, `Cylinder` |
| `Size` | `1, 1, 1` | Width, depth, height in metres |
| `Steps` | `4` | Steps of a `Stairs` shape (saved only for stairs) |
| `Segments` | `16` | Sides of a `Cylinder` (saved only for cylinders) |
| `Materials` | one default slot | One `MeshMaterialSlot` per sub-mesh (built-in shapes have one): `Material`, a material asset's handle (`.hymat`; 0 = none), and `Inline`, the slot's own `MaterialData`, drawn when there is no asset or its file is missing |
| `CastShadows` | `true` | Drawn into the sun's shadow map when the render features have Shadows = Sun (cut out like its material) |

`MaterialData`, the Standard material: `Albedo` and `Emissive` (texture asset handles, 0 = white), `Tint` (`1, 1, 1, 1`), `Tiling` (`1, 1`: repeats per metre, the shapes' UVs are in metres), `EmissionColor` (`0, 0, 0`) and `EmissionIntensity` (`1`), `AlphaCutoff` (`0` = opaque; pixels below it are cut out), `Filter` (`Nearest`). Unlit until M6: `albedo * tint + emissive * emission`. Meshes with equal materials share one GPU material. A **material asset** (`.hymat`, M4b) holds one `MaterialData` shared by every slot that names it: pick or drop it in the slot's **Asset** field, then its fields edit the shared asset (every mesh using it changes; the file is saved when the edit is finished); clearing the field keeps the look as inline settings. A model's slots that the component doesn't have use the model's own materials (the `.hymat` files its import made), so a model with `Materials` empty looks as imported; **Choose materials here** makes a slot per material to change one. **Save as Material Asset** turns a slot's inline settings into `Assets/Materials/<entity name>.hymat`; the Project window has **New Material**.

### Runtime UI components

Added Oct 29, 2026 (UI1 of the [Hierarchy and UI plan](Hierarchy-and-UI-Plan), #164); the rules are in [Scene, ECS and systems](Scene-and-ECS#runtime-ui). A canvas is an entity with `UICanvasComponent`, normally a root; its elements are its descendants with a `UIRectComponent`. Elements are placed by their rect in canvas pixels (Y up), never by a transform, and drawn in hierarchy order (parents behind children) on top of everything in the Game view, after the tonemap. **Create UI** in the Hierarchy window (Canvas, Panel, Image, Text, Button) builds them; an element made with no canvas above it gets one.

**`UICanvasComponent`**

| Field | Default | Meaning |
| --- | --- | --- |
| `ReferenceResolution` | `1920, 1080` | The canvas size the layout is designed for, in canvas pixels (D5, Oct 30, 2026: the game's UI is 1920 x 1080 with smooth fonts; 480 x 270 suits pixel UI) |
| `ScaleMode` | `ScaleWithScreen` | `IntegerScale`: the largest whole multiple that fits, at least 1 (leftover space widens the canvas; a smaller view crops it). `ScaleWithScreen`: a fractional fit. `ConstantPixelSize`: 1 canvas pixel = 1 view pixel |
| `SortOrder` | `0` | Higher canvases draw on top |
| `Visible` | `true` | Hides the canvas and everything on it |
| `BlocksGameplayInput` | `false` | While visible, gameplay scripts don't get keyboard input (from UI3a) |
| `DrawDebug` | `false` | Outlines the canvas (yellow) and its rects (blue) in the Game view |
| `Space` | `Screen` | `Screen`: covers the view. `World` (UI6): a `WorldSize` box whose `WorldPivot` sits where the primary camera sees the entity, the same size on screen at any distance (labels, prompts, enemy info); hidden behind the camera |
| `WorldSize` | `320, 80` | World: the canvas in canvas pixels |
| `WorldPivot` | `0.5, 0` | World: the point of the box on the entity's position |

**`UIRectComponent`** (Unity's `RectTransform`)

| Field | Default | Meaning |
| --- | --- | --- |
| `AnchorMin`, `AnchorMax` | `0.5, 0.5` | Corners in the parent's rect, 0..1 (0,0 = bottom-left). Equal: a point; apart: a span that stretches with the parent |
| `Pivot` | `0.5, 0.5` | The point `AnchoredPosition` places, as a fraction of the rect |
| `AnchoredPosition` | `0, 0` | The pivot's offset from the anchors, canvas pixels |
| `SizeDelta` | `100, 100` | Added to the anchors' span: the size when the anchors meet, a margin when stretched |
| `Visible` | `true` | Hides the element and its subtree |

Snapped to whole canvas pixels. A nested canvas (a canvas below another) isn't supported: it isn't drawn.

**`UIResolvedRectComponent`** (derived, like `WorldTransformComponent`): `Min`, `Max` (canvas pixels), `Visible` (its own, its ancestors' and the canvas's), `Canvas` (the canvas's UUID; 0 = none), `ClipMin`, `ClipMax` (what the scroll views above it show; drawing and the pointer are cut to it). Added and removed with the rect, written only by `Scene::ResolveUILayout`; never saved or copied; don't write it.

**`UIImageComponent`**

| Field | Default | Meaning |
| --- | --- | --- |
| `Texture` | `0` | An image (0 = a flat colour). Load it before assigning; the renderer never loads |
| `SpriteIndex` | `0` | A sprite of a sheet |
| `Color` | `1, 1, 1, 1` | Tint (or the colour without a texture) |
| `NineSlice` | `0, 0, 0, 0` | Borders in texture pixels: left, bottom, right, top (#81). Corners keep their size, edges and centre stretch; in a rect smaller than the borders they shrink in proportion. All 0 = stretch the whole image |
| `FlipX`, `FlipY` | `false` | Mirror it |

**`UITextComponent`** (UI2, Oct 30, 2026)

| Field | Default | Meaning |
| --- | --- | --- |
| `Text` | empty | UTF-8; `\n` breaks a line |
| `Font` | `0` | A `Font` asset: an AngelCode BMFont `.fnt` (text format) with its page PNGs, filtered Nearest. Make one from a TTF with `scripts/fonts/make_bmfont.py`; the project has `Fonts/PixelifySans11.fnt` (OFL). Nothing is drawn without one |
| `Color` | `1, 1, 1, 1` | Tint of the (white) glyphs |
| `Scale` | `1` | Whole multiples of the font's pixels, on top of the canvas scale |
| `AlignH` | `Left` | `Left`, `Center`, `Right` within the rect's width |
| `AlignV` | `Top` | `Top`, `Middle`, `Bottom` within the rect's height |
| `Wrap` | `true` | Break lines at the rect's width, on spaces (a longer word breaks anywhere) |
| `LineSpacing` | `1` | Times the font's line height |
| `VisibleCharacters` | `-1` | -1 = all. A typewriter counts it up: the text is laid out in full, so nothing moves; spaces and line breaks don't count |
| `ShadowColor` | `0, 0, 0, 0` | A drop shadow under the glyphs (UI6); alpha 0 = none |
| `ShadowOffset` | `2, -2` | The shadow's offset in canvas pixels, Y up |

A character the font lacks draws as `?` (logged once per font). Text isn't clipped to its rect (only to scroll views). Smooth fonts (the file says `smooth=1`) want their pages filtered Linear, pixel fonts Nearest. `TextAlignH` / `TextAlignV` are `Renderer/TextLayout.h`'s enums.

**`UIScrollViewComponent`** (UI6, Oct 30, 2026): `ScrollPosition` (canvas pixels its children move up by; kept between 0 and how far the content reaches below the view; written by the layout, saved as the start), `FollowFocus` (true: the focused button inside stays whole in view), `Scrollbar` (an element outside the view, in a track, sized and moved as the thumb in its parent's rect; 0 = none). Everything below the view is drawn and hit-tested only inside its rect.

**`UIFocusVisibilityComponent`** (UI6): `Show` = `Focused` (only while the button it belongs to, itself or the nearest above, is focused or pressed) or `Unfocused` (only while it isn't).

**`UIButtonComponent`** (keyboard focus and events from UI3a, Oct 30, 2026; the tints apply to every image and text of the button's subtree, down to the next button): `Interactable` (true), `Event` (the name sent with Submit), `NormalTint`, `FocusedTint`, `PressedTint`, `DisabledTint` (applied to the entity's image and text), `Navigation` (Auto / Explicit / None), `Up`, `Down`, `Left`, `Right` (UUIDs for explicit navigation; kept inside copies by `Scene::RemapEntityReferences`).

**`UILayoutGroupComponent`** (UI4, Oct 30, 2026): places the element's direct children that have a rect (not canvases) in hierarchy order. It writes only their resolved rects; their own `UIRectComponent`s stay as authored, so removing the group puts them back.

| Field | Default | Meaning |
| --- | --- | --- |
| `Direction` | `Vertical` | `Vertical`: top to bottom; `Horizontal`: left to right |
| `Spacing` | `2` | Canvas pixels between children |
| `Padding` | `0, 0, 0, 0` | Left, bottom, right, top, inside the group's rect |
| `ChildAlignment` | `Start` | Where the stack sits when shorter than the group, and each child across it when not stretched (`Start` = top of a vertical stack's slack / left across it; left / top for a horizontal one) |
| `StretchCrossAxis` | `true` | Children fill the content across the stack; otherwise they keep their own size |
| `FitContent` | `false` | The group's rect takes the stack's length (plus padding) along its direction, around its pivot |

Hidden children take no room. Each child keeps its own size along the stack; its anchors, position and pivot are ignored while driven.

### NativeScriptComponent

A list of C++ scripts for one entity. Each entry holds its registered name, a factory function, its `Properties` (the values of the script's `HY_PROPERTY` fields for this entity, filled with the class defaults when bound) and, once the game runs, the script instance (on the heap). Saved as `NativeScriptComponent: { Scripts: [ { Name: DioramaWalkScript, Properties: { m_Speed: 3.5 } }, { Name: SpinScript } ] }` (the older list of plain names still loads). The values are pushed into the instance before `OnCreate`. See [Native scripts](#native-scripts) below.

## Native scripts

### Several scripts per entity

An entity can have only **one `NativeScriptComponent`** (EnTT stores at most one component of each type per entity), but that one component holds a **list** of scripts. So an entity can run as many scripts as you like:

```cpp
entity.AddComponent<NativeScriptComponent>()
    .Bind<PlayerMovement>()
    .Bind<PlayerHealth>();
```

To add a script to an entity that already has the component, bind to the existing one; calling `AddComponent<NativeScriptComponent>()` a second time is an error:

```cpp
if (entity.HasComponent<NativeScriptComponent>())
    entity.GetComponent<NativeScriptComponent>().Bind<Blink>();
else
    entity.AddComponent<NativeScriptComponent>().Bind<Blink>();
```

### Writing a script

Derive from `ScriptableEntity` and override any of the three hooks:

```cpp
#include "Hydro.h"

class Spin : public Hydro::ScriptableEntity
{
protected:
    void OnCreate() override
    {
        // Runs once, on the first frame the game runs.
    }

    void OnUpdate(float deltaTime) override
    {
        auto& transform = GetComponent<Hydro::TransformComponent>();
        transform.Rotation.z += m_Speed * deltaTime;
    }

    void OnDestroy() override
    {
        // Runs when the entity is destroyed, or the scene is (e.g. on Stop).
    }

private:
    float m_Speed = 1.5f; // radians per second; per-instance state lives in the script
};
```

- `GetComponent<T>()` returns one of this entity's components. For anything else use `GetEntity()`, which returns the `Entity`: `GetEntity().HasComponent<T>()`, `GetEntity().GetScene()`, ...
- `deltaTime` is in seconds (from `Time::GetDeltaTime()`).
- Don't keep the `T&` from `GetComponent` between frames, or across code that adds or removes components: EnTT moves its storage. Get it again each `OnUpdate`.

### Registering a script

Give every script a name in `ScriptRegistry`, once, before any scene that uses it is loaded. The application's `OnInit` (before pushing layers) is the place:

```cpp
virtual void OnInit() override
{
    Hydro::ScriptRegistry::Register<Spin>("Spin");
    Hydro::ScriptRegistry::Register<PlayerController>("PlayerController");

    PushLayer(new Hydro::EditorLayer());
}
```

A registered script:

- is **saved** with the scene or prefab (by name), and bound again when it's loaded;
- shows up in Oxygen's inspector under **Add Component > Script** and in the Scripts section's **Add Script** button.

Keep names stable: a scene stores the name, so renaming a registration breaks the scenes that use it. A name in a file that isn't registered (say, the script was deleted) is kept, so saving doesn't lose it, but it doesn't run; the inspector shows it in red as "not registered".

Oxygen registers these examples (`Oxygen/src/Scripts/ExampleScripts.h`): **Spin** turns an entity around Z, **Bob** moves it up and down, **VillagerWalk** walks a character with WASD or the arrow keys and plays `Walk<Facing>` / `Idle<Facing>` clips, **YSort** sorts a moving sprite by its Y (`SortOrder = round(10 - y)`), and **CameraFollow** (put it on the camera) glides after the entity tagged `Player`. Add them to a sprite and press Play; the `LightingTest` scene uses the last three. `Oxygen/src/Scripts/VillageScripts.h` adds the `StatueVillage` scene's scripts: **VillageYSort** (SortOrder from the feet), **WaypointWalk** (an entity tagged `Walker <Name>` walks a loop through `Waypoint <Name> <n> [Facing] [Seconds]` entities, e.g. `Waypoint Apron 3 Left 3.5` turns left and waits 3.5 s there, and plays `Walk<Facing>` / `Idle<Facing>` for Up, Down, Left and Right), **VillageCamera** (follows the `Player`, stays inside the map, - and = zoom) and **VillageDirector** (1/2/3 day/dusk/night, L lights, H shadows, F flicker, B statue/brazier, [ ] light radius; the status line goes to the Console).

### Binding a script

From the editor: select the entity, **Add Component > Script > Spin**. From code, by type or by name:

```cpp
Hydro::Entity cube = scene->CreateEntity("Cube");
cube.AddComponent<Hydro::TransformComponent>();
cube.AddComponent<Hydro::SpriteRendererComponent>(glm::vec4(0.9f, 0.4f, 0.2f, 1.0f));
cube.AddComponent<Hydro::NativeScriptComponent>()
    .Bind<Spin>()   // by type: saved if Spin is registered
    .Bind("Bob");   // by registered name
```

A script bound by type but never registered still runs; it just isn't saved (a warning is logged on save, and the inspector shows it as "bound in code").

To remove scripts in code use `Scene::RemoveScript(entity, index)` or `Scene::RemoveScripts(entity)`: they call `OnDestroy` on scripts that are running. The inspector's **X** button and **Remove Component** do the same.

### When scripts run

Scripts are created on the first runtime update and run in stage 1 of `Scene::OnUpdateRuntime`, before physics. The full lifecycle (creation, update order, destruction, which hooks fire when, and what is safe to call from them) is on [Scriptable entity](Scriptable-Entity). In Oxygen, scripts run **only in play mode**: Play copies the scene (bindings, not instances), Pause stops `OnUpdate`, Step runs one frame, Stop destroys the copy and every script gets `OnDestroy`.

## Limitations (for now)

**Scripts**

- **Compiled in.** Scripts are C++ built into the application and registered in code. There's no separate game module, so changing a script means rebuilding and restarting the editor (see [Where scripts go next](#where-scripts-go-next)).
- **No script fields.** A script's own variables (like `m_Speed`) aren't shown in the inspector or saved; each instance starts with its defaults.
- **Once per entity in the editor.** The inspector won't add the same script twice to one entity (code can).
- **Structural changes are deferred.** `DestroyEntity`, `RemoveScript` and `RemoveScripts` called from a script take effect at the end of the stage, so a script can destroy its own entity; entities spawned in a callback start next frame ([Scriptable entity](Scriptable-Entity#safe-structural-changes)).
- **Few helpers.** No `FindEntity` by name, no timers or coroutines, no per-step hook, no raycasts. Full list: [Scriptable entity](Scriptable-Entity#not-there-yet).

**ECS**

- `Scene::m_Registry` is public and the editor and scripts read it directly; no `View<Ts...>()` wrapper yet (Roadmap S1). `Scene::GetEntityByUUID` exists.
- No parent/child hierarchy or cached world matrix (S3, E4).
- `Entity` asserts that the handle is valid and the component exists, and has `IsValid()` for entities that may be gone.
- Old EnTT version (`has`, `each`); the upgrade is Roadmap E2.
- No registered scheduler: `SystemContext` and the numbered stages (scripts, physics, sprite animation, transforms) are fixed in `Scene::OnUpdateRuntime`; applications can't add stages yet (E5).
- One component list only for play mode (`CopyableComponents`). Saving (`EntitySerializer`) and the inspector still list components by hand (E4).
- Raw registry entities (made with `registry.create()` instead of `CreateEntity`, like the galaxy stars) have no Tag or ID: they aren't listed, saved or copied on Play. The application copies its own if it needs to.
- Sprite sheets: select the image in the Project window and set **Sprite Mode** to Multiple in the Inspector, then slice it in the **Sprite Editor**. Animations: right-click the sheet > **Create Sprite Animation**, then edit the clips in the **Animation** window.
- Sprite textures and animation sets are referenced by `AssetHandle` (saved as `TextureHandle` / `AnimationsHandle`); an old path key is still read. A missing asset draws untextured and keeps its handle. Textures load synchronously and stay cached until the project closes.
- Each window that shows the scene submits all its sprites again (two windows = twice the work).
- **2D lighting** lights the whole view: there is no unlit layer or emissive sprite, no normal maps and no spot or freeform lights. Shadows are blobs only (`Shadow2DComponent`); nothing is cast from tiles, walls or other sprites (Roadmap D1).

## Adding a component

1. Add a plain struct with defaults to `Components.h` (engine) or to your application (game-only data, like `GalaxyStar`).
2. Use it from a system: a function over `registry.view<...>()`, called from `Scene::OnUpdateEditor` / `OnUpdateRuntime` (engine) or your layer (game).
3. If it should be saved: add it to `EntitySerializer::Serialize` and `Deserialize`, with defaults for missing keys.
4. If it should survive into play mode: add it to `CopyableComponents` in `Components.h`.
5. Show it in Oxygen's inspector (`InspectorWindow::DrawComponents` and the **Add Component** menu).
6. Add it to this page and to `docs/SceneAndECS.md`.

## Where scripts go next

Recommended next steps for user scripts, in order:

1. **Script registry** — done: scripts have names, are saved with scenes, and can be added in the editor.
2. **Game module.** Move game scripts out of the editor into their own project, built as a DLL the editor loads (and the game runtime links). The module exports one function that registers its scripts with `ScriptRegistry`. This separates game code from editor code, and lets the editor unload, rebuild and reload scripts without restarting: on reload, stop play mode, unload the DLL, load the new one, and re-bind every `NativeScriptComponent` entry by name (the factories change, the names don't).
3. **Script fields** — done (V1 Oct 28, V2 Oct 29, 2026): `HY_SCRIPT()` / `HY_PROPERTY(...)` and a generator (`Tools/ReflectionGenerator`); `bool`, `int`, `float`, vectors, colours, strings and asset handles per entity, with ranges, tooltips, labels, read-only and hidden fields; live values and edits during Play. Next: enums and entity references, rename aliases ([#143](https://github.com/joelnl74/Hydro/issues/143)). See [Scene, ECS and systems](Scene-and-ECS#script-reflection-hy_script--hy_property-oct-28-2026).
4. **Later, a managed or embedded language** (C# with Mono/.NET hosting, or Lua) behind a `ScriptEngine` subsystem, if C++ scripts become too slow to iterate on. Steps 1–3 carry over: names, per-entity fields and the same component.
