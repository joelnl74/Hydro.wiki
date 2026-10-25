# Components

Every engine component, what it's for, which systems use it, and how to attach native scripts. For the rules behind them (components are data, behaviour lives in systems, frame order), see [Scene, ECS and systems](Scene-and-ECS). For writing scripts (lifecycle, every hook, what a script may call) see [Scriptable entity](Scriptable-Entity). This page lives only in the wiki; it describes the code as of October 25, 2026.

Engine components live in `Hydro/src/Hydro/Scene/Components/Components.h`, except `NativeScriptComponent`, which is in `Scene/ScriptableEntity.h`.

## At a glance

| Component | What it is | Saved (`.hyscene` / `.hyprefab`) | Copied on Play | Inspector |
| --- | --- | --- | --- | --- |
| `TagComponent` | The entity's name | Yes | Yes | Name field at the top |
| `IDComponent` | The entity's `UUID` | Yes | Yes (same UUID) | Shown read-only |
| `TransformComponent` | Position, rotation, scale | Yes | Yes | Yes |
| `SpriteRendererComponent` | A coloured, optionally textured quad; a sprite of a sheet | Yes (texture by handle, sprite by name) | Yes (shares the texture) | Yes: colour, texture (pick or drop), tiling or sprite, flip |
| `SpriteAnimatorComponent` | Plays named clips on the sprite | Yes (`.hyanim` handle, start clip, play on start, speed; not the play state) | Yes (shares the set; play state starts fresh) | Yes: animations (pick or drop), start clip, play on start, speed |
| `CameraComponent` | A camera the game can look through | Yes | Yes | Yes |
| `Light2DComponent` | A 2D light: global (ambient) or point | Yes | Yes | Yes: type, colour, intensity, radius |
| `Shadow2DComponent` | A soft blob shadow under the entity | Yes | Yes | Yes: offset, size, strength |
| `Rigidbody2DComponent` | Makes the entity a Box2D body (static, dynamic or kinematic) | Yes | Yes | Yes: type, fixed rotation, bullet, gravity scale, damping |
| `BoxCollider2DComponent` | A rectangle that collides or senses overlaps | Yes | Yes | Yes: offset, size, material, sensor |
| `CircleCollider2DComponent` | A circle that collides or senses overlaps | Yes | Yes | Yes: offset, radius, material, sensor |
| `ParticleEmitter2DComponent` | Emits 2D particles (settings only; the particles live in the scene's `ParticleScene`) | Yes (every setting) | Yes | Yes: emission, particles at birth, over lifetime, look, light, cleanup |
| `NativeScriptComponent` | C++ scripts attached to the entity | Yes, by registered name | Bindings only (new instances) | Yes: list, remove, **Add Script** |

"Copied on Play" means `Scene::Copy` takes it into the runtime scene (the `CopyableComponents` list, plus Tag, ID and script bindings). `DuplicateEntity` uses the same list.

## Which systems use what

| System | Runs in | Reads | Writes |
| --- | --- | --- | --- |
| Native scripts | `Scene::OnUpdateRuntime`, stage 1 (play mode only) | `NativeScriptComponent` | Whatever the scripts touch |
| Physics | `Scene::OnUpdateRuntime`, stage 2: `PhysicsScene::Step` at a fixed 60 Hz, then `DispatchPhysicsEvents` | `Rigidbody2DComponent`, the colliders, `TransformComponent` | `TransformComponent` of dynamic bodies; the collision and trigger hooks of scripts |
| Sprite animation | `UpdateSpriteAnimations`, `Scene::OnUpdateRuntime` stage 3, after physics (play mode only) | `SpriteAnimatorComponent` | `SpriteAnimatorComponent` (play state), `SpriteRendererComponent` (`Texture`, `SpriteIndex`, `FlipX`) |
| Engine systems | `Scene::OnUpdateEditor` (also called at runtime) | — | — (none yet; transform propagation goes here) |
| Primary camera lookup | `Scene::GetPrimaryCameraEntity` | `CameraComponent` | — |
| Sprite submission | `SceneRenderer::SubmitSprites` (from `RenderEditor` / `RenderRuntime`) | `TransformComponent` + `SpriteRendererComponent` | `Renderer2D` (textured quads) |
| Light submission | `SceneRenderer::SubmitLights` | `TransformComponent` + `Light2DComponent` | `Renderer2D` (`DrawLight` / `DrawGlobalLight`; a view with a light is drawn lit) |
| Shadow submission | `SceneRenderer::SubmitShadows` | `TransformComponent` + `Shadow2DComponent` | `Renderer2D` (`DrawShadow`; only shows in lit views) |
| Game camera | `SceneRenderer::RenderRuntime` | `CameraComponent` + `TransformComponent` of the primary camera | `Renderer2D` (view-projection) |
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
- Refer to other entities by `UUID` (or `Entity`), never by pointer. There's no `Scene::GetEntityByUUID` yet (Roadmap S1).

### TransformComponent

| Field | Default | Meaning |
| --- | --- | --- |
| `Translation` | `0, 0, 0` | World position, in world units (not pixels) |
| `Rotation` | `0, 0, 0` | Euler angles in **radians** (the inspector shows degrees) |
| `Scale` | `1, 1, 1` | Size; a sprite is 1×1 units at scale 1 |

- `GetTransform()` returns `translate * rotate * scale`.
- Used by sprites (their quad), and by cameras (position and rotation only; a camera ignores scale).
- Positions are world positions: there is no parent/child hierarchy yet (Roadmap S3).

### SpriteRendererComponent

| Field | Default | Meaning |
| --- | --- | --- |
| `Color` | `1, 1, 1, 1` | RGBA, multiplies the texture; alpha-blended (alpha below 1 is see-through) |
| `Texture` | `nullptr` | `Ref<Texture2D>`; null draws a plain coloured quad (the white texture). Sprites using the same file share one texture |
| `TilingFactor` | `1` | How many times the texture repeats across the quad (the sampler wraps). Single textures only |
| `SortOrder` | `0` | Higher draws on top; equal values: lower Z first |
| `SpriteIndex` | `0` | Which of the texture's sprites to draw: the whole image for a Single texture, the first sprite of a sheet. A playing Sprite Animator sets it |
| `FlipX`, `FlipY` | `false` | Mirror the image horizontally / vertically |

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
| `Type` | `Point` | `Point` lights the area around the entity; `Global` lights the whole view equally (the ambient colour) |
| `Color` | white | Linear RGB |
| `Intensity` | `1` | Multiplies `Color`; above 1 over-brightens, up to 2x the sprite's colour |
| `Radius` | `5` | Point only: how far the light reaches, in world units |

- A view that gets at least one light is drawn lit: the lights go into a light buffer that is multiplied over the scene. Views without lights are drawn as before. **Render Settings > Lighting** switches it on and off and picks a smooth or banded falloff (the curve is `assets/shaders/light.frag`, hot reloaded).
- Global lights add up to the ambient colour. With only point lights, everything they don't reach is black, and the editor view is dark too: add a global light.
- A point light is placed by the entity's transform. Lights are drawn through the camera like sprites, so give the light the Z of the sprites it lights.
- See [Architecture](Architecture#2d-lighting) for how the passes work.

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
- The bodies live in a Box2D world made when the game starts (`Scene::OnRuntimeStart`; `PhysicsScene`), stepped at 60 Hz. Components are read **once**, when the body is made: changing a collider or body field during play does not change the live body. Entities spawned during play get a body at the start of the next physics step.
- Dynamic bodies are moved by the simulation: set their velocity (`Physics2D::SetLinearVelocity`), don't write their transform. Static bodies are never synced from the transform.
- Collision and trigger events reach scripts as `OnCollisionEnter/Exit` and `OnTriggerEnter/Exit` ([Scriptable entity](Scriptable-Entity#every-function-you-can-override)). See [Test bed](Test-Bed#collision-layout) for how the village uses them, and turn on **Overlays > Collider Outlines** in the Editor window to see the shapes.

### ParticleEmitter2DComponent

Emits 2D particles at the entity's position while the game runs. **Settings only** ([component state rule](Scene-and-ECS#where-runtime-state-lives-component-state-rule) 3): the live particles and playback state live in the scene's `ParticleScene`, simulated by `UpdateParticles` (stage 5, after transforms). Add it with **Add Component > Particle Emitter 2D**; nothing shows while editing (previews are Roadmap V6).

- **From scripts:** `Particles2D::Play(entity)` (from the start of a loop, `BurstCount` included), `Stop(entity, clear = false)`, `Burst(entity, count)`, `IsPlaying`, `GetAliveCount`. A one-shot effect can also be made in code: create an entity, add a transform and an emitter with `Looping` off, `Rate` 0, a `BurstCount` and `DestroyWhenFinished` (the battle's hit sparks do this, `Scripts/BattleScripts.h`).
- **Drawing:** lit emitters are sorted with sprites by `SortOrder` (then Z) and drawn as a group; **Unlit** emitters are drawn after the lighting, on top of every sprite. `Additive` still draws alpha-blended until Roadmap V4. No texture = a soft round dot.

| Group | Fields (defaults) | Meaning |
| --- | --- | --- |
| Emission | `PlayOnStart` (on), `Looping` (on), `Duration` (1 s), `Rate` (10 / s), `BurstCount` (0), `MaxParticles` (64, at most 4096), `Seed` (0) | `BurstCount` particles at the start of every loop, then `Rate` per second; `Seed` 0 = new random pattern each playback, any other value = the same pattern every time |
| Shape | `Shape` (`Point`), `ShapeSize` (0.5, 0.5) | `Point`, `Circle` (radius `ShapeSize.x`) or `Box` (`ShapeSize` width x height), around the entity's position. A cone is a `Point` with a narrow `Spread` |
| At birth | `Lifetime` (0.5–1 s), `Speed` (1–2), `Direction` (90°, up), `Spread` (30° either side), `StartSize` (0.1–0.2), `StartRotation` (0), `AngularVelocity` (0) | Ranges are `FloatRange` (Min, Max): each particle picks a value between them. Saved as `[Min, Max]` |
| Over lifetime | `StartColor` (white), `EndColor` (white, alpha 0), `EndSizeScale` (1), `Gravity` (0, 0), `Drag` (0), `Turbulence` (0) | Colour and size go from start to end over each particle's life (curves are V3). `Turbulence` is a random push, for wandering fireflies |
| Look | `Texture` (0 = soft dot), `SpriteIndex`, `Blend` (`Alpha` / `Additive`), `Lighting` (`Lit` / `Unlit`), `SortOrder` (0) | Sorted with sprites by `SortOrder`. Unlit + Additive = emissive (V4) |
| Light | `LightRadius` (0 = none), `LightIntensity` (1), `MaxLights` (0) | Optional point lights on the youngest particles (V4). Glow never depends on this |
| Cleanup | `DestroyWhenFinished` (off) | One-shot effects: the entity is destroyed once it stopped emitting and no particles are left (V5) |

- World space: a particle stays where it was emitted when the entity moves.
- Loading clamps values that would break the simulation (negative rate or lifetime, Min above Max, more than 4096 particles); missing keys keep the defaults.

### NativeScriptComponent

A list of C++ scripts for one entity. Each entry holds its registered name, a factory function and, once the game runs, the script instance (on the heap). Saved as `NativeScriptComponent: { Scripts: [Spin, Bob] }`. See [Native scripts](#native-scripts) below.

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
3. **Script fields.** Let a script describe its editable variables (name, type, pointer offset, e.g. with a small `HY_SCRIPT_FIELD(m_Speed)` macro). Store their values per entity in the `NativeScriptComponent` entry, show them in the inspector, save them with the scene, and copy them into the instance before `OnCreate`.
4. **Later, a managed or embedded language** (C# with Mono/.NET hosting, or Lua) behind a `ScriptEngine` subsystem, if C++ scripts become too slow to iterate on. Steps 1–3 carry over: names, per-entity fields and the same component.
