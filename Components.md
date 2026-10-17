# Components

Every engine component, what it's for, which systems use it, and how to write native scripts. For the rules behind them (components are data, behaviour lives in systems, frame order), see [Scene, ECS and systems](Scene-and-ECS). This page lives only in the wiki; it describes the code as of October 18, 2026.

Engine components live in `Hydro/src/Hydro/Scene/Components/Components.h`, except `NativeScriptComponent`, which is in `Scene/ScriptableEntity.h`.

## At a glance

| Component | What it is | Saved (`.hyscene` / `.hyprefab`) | Copied on Play | Inspector |
| --- | --- | --- | --- | --- |
| `TagComponent` | The entity's name | Yes | Yes | Name field at the top |
| `IDComponent` | The entity's `UUID` | Yes | Yes (same UUID) | Shown read-only |
| `TransformComponent` | Position, rotation, scale | Yes | Yes | Yes |
| `SpriteRendererComponent` | A coloured quad | Yes | Yes | Yes |
| `CameraComponent` | A camera the game can look through | Yes | Yes | Yes |
| `NativeScriptComponent` | C++ scripts attached to the entity | No | Bindings only (new instances) | No |

"Copied on Play" means `Scene::Copy` takes it into the runtime scene (the `CopyableComponents` list, plus Tag, ID and script bindings).

## Which systems use what

| System | Runs in | Reads | Writes |
| --- | --- | --- | --- |
| Native scripts | `Scene::OnUpdateRuntime` (play mode only) | `NativeScriptComponent` | Whatever the scripts touch |
| Engine systems | `Scene::OnUpdateEditor` (also called at runtime) | — | — (none yet; transform propagation goes here) |
| Primary camera lookup | `Scene::GetPrimaryCameraEntity` | `CameraComponent` | — |
| Sprite submission | `SceneRenderer::SubmitSprites` (from `RenderEditor` / `RenderRuntime`) | `TransformComponent` + `SpriteRendererComponent` | `Renderer2D` (quads) |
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
| `Color` | `1, 1, 1, 1` | RGBA, alpha-blended |
| `TilingFactor` | `1` | Saved and editable, but **not used yet**: sprites have no texture |

- Drawn as a 1×1 quad shaped by the entity's `TransformComponent`. Without one it isn't drawn (the inspector adds a transform when you add a sprite).
- Drawn in registry order with no depth test and no sorting, so later sprites draw over earlier ones regardless of Z.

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

### NativeScriptComponent

A list of C++ scripts for one entity. Each entry holds a factory function and, once the game runs, the script instance (on the heap). See [Native scripts](#native-scripts) below.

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

### Binding a script

Scripts are bound in C++, in your application (for example in a layer's `OnAttach`, or right after loading a scene):

```cpp
Hydro::Entity cube = scene->CreateEntity("Cube");
cube.AddComponent<Hydro::TransformComponent>();
cube.AddComponent<Hydro::SpriteRendererComponent>(glm::vec4(0.9f, 0.4f, 0.2f, 1.0f));
cube.AddComponent<Hydro::NativeScriptComponent>().Bind<Spin>();
```

### When scripts run

| Moment | What happens |
| --- | --- |
| Bind | Only the factory is stored. Nothing runs |
| First `Scene::OnUpdateRuntime` | Each script is created (`new`), gets its `Entity`, then `OnCreate` runs, then `OnUpdate` |
| Every later runtime frame | `OnUpdate(deltaTime)` |
| `Scene::DestroyEntity` | `OnDestroy` for that entity's scripts, then the entity goes |
| The scene is destroyed | `OnDestroy` for every script |

In Oxygen this means scripts run **only in play mode**:

- **Play** copies the scene. The copy gets the script bindings but not the instances, so every script starts fresh with `OnCreate`.
- **Pause** stops calling `OnUpdate`. **Step** runs one frame.
- **Stop** destroys the copy, so every script gets `OnDestroy`. The editor scene's entities were never touched.

A script bound to the editor scene is created and run only in play copies. The bindings in the editor scene itself never get instances.

## Limitations (for now)

**Scripts**

- **Not saved.** Scripts are bound with a function pointer, and there's no name → script registry yet, so `NativeScriptComponent` isn't written to `.hyscene` / `.hyprefab`. A saved and reloaded scene loses its scripts; re-bind them in code ([#43](https://github.com/joelnl74/Hydro/issues/43)).
- **No editor UI.** The inspector doesn't show scripts, and you can't add one from the editor.
- **No structural changes in callbacks.** Don't add or remove `NativeScriptComponent`s (and avoid destroying entities) from inside `OnCreate`/`OnUpdate`: the script system is iterating over them ([#40](https://github.com/joelnl74/Hydro/issues/40)). Collect what to change and do it after the scene update.
- **Few helpers.** `ScriptableEntity` has `GetComponent` and `GetEntity` only; there's no input, `FindEntity` or `Destroy` helper yet.

**ECS**

- `Scene::m_Registry` is public and the editor reads it directly; there's no `GetEntityByUUID` and no `View<Ts...>()` wrapper yet (Roadmap S1).
- No parent/child hierarchy or cached world matrix (S3, E4).
- `Entity` doesn't check that its handle is valid or that a component exists before `GetComponent` (E6); a stale `Entity` crashes.
- Old EnTT version (`has`, `each`); the upgrade is Roadmap E2.
- No system scheduler: the order is fixed by hand (`OnUpdateRuntime` → `OnUpdateEditor` → application systems → render submission, E5).
- One component list only for play mode (`CopyableComponents`). Saving (`EntitySerializer`) and the inspector still list components by hand (E4).
- Raw registry entities (made with `registry.create()` instead of `CreateEntity`, like the galaxy stars) have no Tag or ID: they aren't listed, saved or copied on Play. The application copies its own if it needs to.
- Sprites have no textures (so `TilingFactor` does nothing) and no draw order beyond registry order.
- Each window that shows the scene submits all its sprites again (two windows = twice the work).

## Adding a component

1. Add a plain struct with defaults to `Components.h` (engine) or to your application (game-only data, like `GalaxyStar`).
2. Use it from a system: a function over `registry.view<...>()`, called from `Scene::OnUpdateEditor` / `OnUpdateRuntime` (engine) or your layer (game).
3. If it should be saved: add it to `EntitySerializer::Serialize` and `Deserialize`, with defaults for missing keys.
4. If it should survive into play mode: add it to `CopyableComponents` in `Components.h`.
5. Show it in Oxygen's inspector (`InspectorWindow::DrawComponents` and the **Add Component** menu).
6. Add it to this page and to `docs/SceneAndECS.md`.
