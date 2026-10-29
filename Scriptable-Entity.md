# Scriptable entity: lifecycle, events and overrides

`ScriptableEntity` (`Hydro/Scene/Scripting/ScriptableEntity.h`) is the base class of native C++ gameplay scripts. A script is behaviour for **one entity**: it is created by the scene, gets its entity, and has its virtual functions called at fixed moments of the frame. This page lists those moments, every function you can override, what a script may call, and what is not there yet. For the data side (`NativeScriptComponent`, saving, the play copy) see [Scene, ECS and systems](Scene-and-ECS#scripts) and [Components](Components).

Write a script when the logic belongs to one entity (a door, an enemy, a zone). Write an ECS system instead when the same logic runs the same way over many entities.

## A script in one screen

```cpp
HY_SCRIPT()                                        // registered as "EnemyChaseScript" by the generator
class EnemyChaseScript : public ScriptableEntity
{
public:
    HY_PROPERTY()
    float ChaseSpeed = 2.5f;                       // in the inspector, saved per entity, set before OnCreate

protected:
    void OnCreate() override                       // once, before the first OnUpdate
    {
        m_Home = GetWorldPosition();               // in the world, whatever the entity's parents
    }

    void OnUpdate(float deltaTime) override        // every frame the game runs this scene
    {
        // move, read input, look at other entities...
    }

    void OnCollisionEnter(Entity other) override   // after the physics step
    {
        if (other.HasComponent<TagComponent>() && other.GetComponent<TagComponent>().Tag == "Player")
        {
            SceneTransition::Push("Battle");
        }
    }

    void OnDestroy() override {}                   // entity or script removed, or the scene ends

private:
    glm::vec3 m_Home{ 0.0f };                      // per-instance state: plain members
};
```

`HY_SCRIPT()` / `HY_PROPERTY()` come from `Hydro/Scene/Scripting/ReflectionMacros.h`. Oxygen's pre-build step runs `Tools/ReflectionGenerator/generate_reflection.py`, which writes the registration into `Oxygen/src/Generated/GeneratedScriptReflection.cpp`; `OxygenEditorApplication::OnInit` calls `RegisterGeneratedScriptReflection()` before any scene loads.

Rules the base class gives you:

- Derive publicly, override with `override`, and keep the overrides `protected` (or `private`): they are called by the engine, not by other code.
- No constructor logic. Do your setup in `OnCreate`: the entity is not known before it.
- State is plain member variables. Only **public `HY_PROPERTY()` fields** are saved, shown in the inspector and copied to the play scene (during Play the inspector shows their live values and edits go straight into the script); every other member starts with its default in every instance (see [Not there yet](#not-there-yet)).
- A script is created with `new` through its registered factory and owned by its `NativeScriptComponent`; never delete it yourself.

## Registering and attaching

| Step | How |
| --- | --- |
| Register | Put `HY_SCRIPT()` above the class and build: it is registered under its **class name**, which is what scenes save, so don't rename the class (no aliases yet). By hand (scripts the generator can't see): `ScriptRegistry::Register<T>("Name").Property("Speed", &T::Speed)` before a scene that uses it loads |
| Expose a field | `HY_PROPERTY(...)` above a public `bool`, `int`, `float`, `glm::vec2/3/4`, `std::string` or `AssetHandle` field; its initialiser is the default; the saved key is the field name. Arguments: `Range(min, max)`, `Min`, `Max`, `Tooltip("...")`, `DisplayName("...")`, `Color`, `Asset(Texture2D)` (required for handles), `ReadOnly`, `Hidden` (list in `ReflectionMacros.h`) |
| Attach in the editor | Select the entity, **Add Component > Script > Name**, or **Add Script** on an existing Native Script section. Remove with the **X** next to it |
| Attach in a scene file | `NativeScriptComponent: { Scripts: [ { Name: EnemyChaseScript, Properties: { ChaseSpeed: 3 } }, { Name: VillageYSortScript } ] }` (YAML, in order; plain names still load) |
| Attach in code | `entity.AddComponent<NativeScriptComponent>().Bind<T>().Bind("OtherName")`; also `Bind("Name")` on an existing component |
| Several scripts on one entity | Allowed. They run in the order they were bound. The editor won't add the same script twice to one entity (code can) |
| Unregistered name in a file | Kept so the scene saves back unchanged, never runs; the inspector shows it in red |

## Lifecycle

```
Bind (editor, scene load, code)         only the factory is stored
        │
        ▼
first Scene::OnUpdateRuntime that sees the entity
        │   instance created (new), its Entity set
        ▼
OnCreate()  ──►  OnUpdate(dt)           both in that same frame
        │
        ▼
every later runtime frame:  OnUpdate(dt)   ... and after the physics step, if something touched:
                                            OnCollisionEnter / OnCollisionExit / OnTriggerEnter / OnTriggerExit
        │
        ▼
OnDestroy()   when: the entity is destroyed  |  the script is removed  |  the scene is destroyed
```

| Moment | What happens |
| --- | --- |
| **Play** (editor) | The editor scene is copied (`Scene::Copy`). The copy has the script *bindings* but no instances, so every script gets a fresh `OnCreate` on the first update |
| **First update** | Instances are created and `OnCreate` runs, then `OnUpdate` in the same call. Scripts are created in the order the script components are stored (roughly the order they were added), and an entity's scripts in the order bound. Do not rely on one entity's `OnCreate` having run before another's: look other entities up in `OnUpdate` (and cache) or tolerate their absence |
| **Every frame** | `OnUpdate(deltaTime)` with the variable frame time (`Time::GetDeltaTime()`, clamped to 0.1 s). Only while the game runs this scene |
| **Pause** | No `OnUpdate`, no physics events. The scene is still drawn |
| **Step** (while paused) | One normal runtime frame |
| **`Scene::DestroyEntity(entity)`** | During a script, physics or event stage it only **marks** the entity (it stops running at once) and the real removal happens when the stage ends. Then the entity's physics body is removed, every script's `OnDestroy` runs (the entity can still be found by UUID inside it), and the entity goes. Outside a stage (the editor's hierarchy) it happens at once |
| **`Scene::RemoveScript(entity, index)` / `RemoveScripts`** | Same deferral. The script stops running at once; at the end of the stage it is taken out of the list and its `OnDestroy` runs |
| **Scene destroyed** (Stop, or a scene popped off the scene stack) | `OnDestroy` on every live script. A stage is open, so anything `OnDestroy` asks of the scene (`DestroyEntity`, `RemoveScript`) is dropped: don't rely on it during teardown. The physics world is released too |
| **Scene pushed under another** ([Scene stack](#switching-scenes)) | The scene is **suspended**: no update, no events, no `OnDestroy`. It carries on where it was when the scene above is popped |

An entity spawned during play (`CreateEntity`, `DuplicateEntity`, a prefab) exists at once and can be used, but its scripts are created on the **next** update, and its physics body is built at the start of that frame's physics step.

## Where a script runs in the frame

`Scene::OnUpdateRuntime(dt)` runs these stages in order, each frame the game runs the scene:

| # | Stage | Script hooks called |
| --- | --- | --- |
| 0 | **UI input** | `OnUIEvent` (runtime UI: Submit, Cancel, FocusEnter, FocusExit), on the target's scripts and then its ancestors' |
| 1 | **Scripts** | `OnCreate` (first time), `OnUpdate` of every script, entity by entity |
| 2 | **Physics** | Kinematic bodies are carried to their transforms, then up to 4 fixed steps of 1/60 s; dynamic bodies are written back to their transforms. After the steps, the events collected are delivered: `OnCollisionEnter/Exit`, `OnTriggerEnter/Exit` |
| 3 | **Sprite animation** | none (what a script started with `SpriteAnimator::Play` this frame shows this frame) |
| 4 | **Transforms** | none |

Then the application's own systems (Oxygen's `UpdateGalaxy`) and the renderer. Consequences worth knowing:

- Everything a script writes in `OnUpdate` (velocity, transform of a kinematic body, a sprite colour) is picked up by the same frame's physics, animation and drawing.
- The physics hooks run **after every script's `OnUpdate`** of that frame, and several steps can contribute events to one delivery.
- Physics runs at a fixed 60 Hz; `OnUpdate` runs at the frame rate. There is no per-step hook yet; set velocities in `OnUpdate`, which is fine (a velocity persists until you change it).

## Every function you can override

All are `protected virtual` on `ScriptableEntity` and do nothing by default.

| Function | Called | Typical use | Notes |
| --- | --- | --- | --- |
| `OnCreate()` | Once per instance, on the first update the entity's scene runs, before `OnUpdate` | Read components, cache entities, set state | `GetEntity()` and `GetComponent<T>()` work. The entity can already be pending destroy (then `OnUpdate` is skipped) |
| `OnUpdate(float deltaTime)` | Every runtime frame | Input, movement, AI, timers, spawning | Seconds since last frame. Not called while paused or while the scene is suspended |
| `OnDestroy()` | The entity or the script is removed, or the scene is destroyed | Release what you took (static flags, spawned helpers), log | Don't use `GetComponent` on components that may be gone; during scene teardown scene calls are dropped |
| `OnCollisionEnter(Entity other)` | After the physics step in which two **solid** colliders started touching | Damage, pickups, battle start, sound | Both entities' scripts are called, each with the other as `other`. At least one of the two bodies must be dynamic |
| `OnCollisionExit(Entity other)` | After the step in which they stopped touching | Release a "touching" flag | Delivered like the enter event, after the step that saw the contact end |
| `OnTriggerEnter(Entity other)` | After the step in which something started overlapping this entity's **sensor** collider (or this entity moved into a sensor) | Zones, pickup areas, tripwires | Sensors can sit on static bodies. Both entities are called. A sensor does not detect another sensor |
| `OnTriggerExit(Entity other)` | After the step in which the overlap ended | Leave a zone | Pairs with `OnTriggerEnter` |
| `bool OnUIEvent(const UIEvent& event)` | Stage 0, before `OnUpdate`: the runtime UI's Submit / Cancel / FocusEnter / FocusExit for `event.Target` (a button, or a capturing canvas with nothing focused) or something below this entity | Menus: put one script on the panel or canvas and switch on `event.Name` (the button's Event) | Delivered to the target's scripts, then its parent's, and so on, until a script returns `true`. Keys are arrows / WASD, Enter / Space / Z, Esc / Backspace / X. Added Oct 30, 2026 (UI3a) |

What a physics callback may do: anything a script may do, including `DestroyEntity` (takes effect when the delivery ends). `other` is a handle to the other entity; it may be pending destroy or have no scripts, so test `other.IsValid()` and `HasComponent<T>()` before reading it. Events need `Rigidbody2DComponent` / collider components with the sensor and contact flags the engine sets itself; there is nothing to enable per script.

## What a script can use

| What | How | Notes |
| --- | --- | --- |
| Its own entity | `GetEntity()` (by value, safe to keep), `GetComponent<T>()` | `GetComponent` asserts in Debug if the component is missing: check `GetEntity().HasComponent<T>()` when unsure |
| Positions | `GetWorldPosition()`, `SetWorldPosition(p)`; for another entity `scene->GetWorldPosition(entity)`, `SetWorldPosition(entity, p)` | `TransformComponent::Translation` is relative to the entity's parent. Anything placed in the world or compared (distances, ranges, following, waypoints, cameras) uses the world functions, so the entity can sit under any parent (Oct 29, 2026). `Translation` directly only for motion relative to the parent (a bob, a spin). Cameras: `DioramaView::Apply(cameraEntity, ...)` / `PlaceInWorld` in Oxygen. `Scale` is still local: scripts assume unscaled parents |
| The scene | `Scene* scene = GetEntity().GetScene();` | Then `scene->CreateEntity`, `DuplicateEntity`, `GetEntityByUUID`, `DestroyEntity`, `RemoveScript(s)`, `IsPendingDestroy`, `GetPrimaryCameraEntity`, `GetViewportAspectRatio` |
| Other entities | By tag: loop `scene->m_Registry.view<TagComponent>()` (cache the result); by identity: keep the `UUID` and call `scene->GetEntityByUUID(uuid)` each time | `Entity::IsValid()` is false for an empty, destroyed or pending-destroy entity. Never keep a `T&` from `GetComponent` across a call that adds or removes components |
| Time | The `deltaTime` argument; `Time::GetUptime()`, `Time::GetFrameCount()` | |
| Input | `Input::IsKeyPressed(KeyCode::X)` (see `Hydro/Core/Input.h` for the rest) | Polling only: "pressed this frame" is `down && previous == false` with your own member (see the spawner). In the editor the Game window must be focused |
| Physics | `Physics2D::SetLinearVelocity(entity, v)`, `GetLinearVelocity(entity, v)`, `HasBody(entity)` | Dynamic and kinematic bodies; return `false` when the game isn't running or there is no body. Move dynamic bodies by velocity, not by writing `Translation`; kinematic bodies by writing the transform |
| Animation | `SpriteAnimator::Play(entity, "ClipName")` (safe every frame, a playing clip carries on), `Stop`, `Pause`, `Resume`, `IsPlaying`; `SpriteAnimatorComponent::Speed` | |
| Rendering settings | `Renderer::GetSettings()` / `SetSettings(settings)` | Used by the village Director for shadows |
| Switching scenes | `SceneTransition::Push("Scene")`, `SceneTransition::Pop()` | See below |
| Runtime UI | `UI::Focus(button)`, `ClearFocus(scene)`, `GetFocused(scene)`, `SetText(entity, text)`, `SetVisible(entity, bool)`, `IsVisible`, `SetInteractable`, `CapturesInput(scene)` (`Hydro/Scene/UI/UI.h`) | A script that opens a menu shows its canvas and focuses its first row; gameplay scripts that read the keyboard check `UI::CapturesInput` and ignore keys while a menu or dialogue captures them |
| Logging | `HY_INFO`, `HY_WARN` | Shown in the Console window |

### Switching scenes

`SceneTransition::Push("Battle")` asks the host to load `Assets/Scenes/Battle.hyscene` on top of the running scene; `SceneTransition::Pop()` throws the top scene away and the one below carries on exactly as it was. A script only records the request; the host (Oxygen's `EditorLayer::ProcessSceneTransition`) acts after the frame's update, so the scene is never changed in the middle of its own update. Data that must cross scenes (who started the battle, who won) lives in plain game state, like `BattleState` in `Oxygen/src/Scripts/BattleScripts.h`. The scene you leave is suspended, not destroyed: its scripts get no `OnDestroy`, and the village's slime reads the battle's result the next time its `OnUpdate` runs.

## Making structural changes safely

| You want to | Do | Why it is safe |
| --- | --- | --- |
| Destroy this entity or another | `scene->DestroyEntity(entity)` | Deferred to the end of the stage; the entity stops running at once. Keep using `this` until your callback returns, then return |
| Spawn | `scene->DuplicateEntity(original)` or `CreateEntity` | Exists at once; its scripts start next update; its body is created at the start of this frame's physics step |
| Remove a script | `scene->RemoveScript(entity, index)` | Deferred; the script stops at once |
| Add a component to any entity | `entity.AddComponent<T>()` | Allowed, but invalidates `T&` you hold for any component type |
| Bind a script during play | `AddComponent<NativeScriptComponent>().Bind<T>()` or `.Bind("Name")` | Starts on the next update |

Also: the script stage walks a **snapshot** of the entities that had scripts when it began, so spawning and destroying inside callbacks cannot corrupt the walk. Entities destroyed earlier in the same frame are skipped.

## Patterns from the test bed

Every pattern below is a real script in `Oxygen/src/Scripts`.

| Pattern | Script | What to look at |
| --- | --- | --- |
| Move by physics | `VillagerWalk` (in `ExampleScripts.h`) | Reads keys, sets the player's velocity every frame, falls back to the transform without a body |
| Trigger zone | `VillageZone` | `OnTriggerEnter/Exit(other)` filters on the tag "Player"; sets `VillageState` flags that other scripts read |
| Spawn and destroy in play | `VillageCrateSpawner` | Edge-detected key, `DuplicateEntity`, a queue of UUIDs, `DestroyEntity` of the oldest |
| State machine + collision event | `EnemyChase` | Wander / chase / return by distance; `OnCollisionEnter` starts the battle; reads `BattleState::Outcome` when the village resumes |
| Scene driven from one script | `Battle` | Finds its quads by tag in `OnCreate`, runs phases with timers in `OnUpdate`, ends with `SceneTransition::Pop()` |
| Scripts that write transforms | `BobScript`, `WaypointWalk`, `VillageYSort` | Kinematic bodies are carried to the written transform; sprites' `SortOrder` from the feet |
| Several scripts on one entity | `Player`: `VillagerWalk` + `VillageYSort` | Run in bound order, independent of each other |
| Coordinating scripts | `VillageState`, `BattleState` | Plain static data shared by the village and battle scripts; reset in `OnCreate` of the first script because a new game must forget the last run |

## Not there yet

These do not exist; plan around them.

- **No per-step hook.** There is no `OnFixedUpdate`; physics steps at 60 Hz between `OnUpdate`s. Apply velocity changes in `OnUpdate`; forces and impulses need the planned script API (Roadmap P5).
- **No enable/disable, late-update, pause or draw hooks**, and no hook when a scene is suspended or resumed on the scene stack.
- **No animation event hook** (`OnAnimationEvent`, Roadmap AN6) and no timers or coroutines (G6): use a member timer and `deltaTime`.
- **No queries from scripts** (raycast, overlap; P5) and no contact points or hit speed in collision events yet.
- **3D physics sends trigger events only.** With Jolt (3D) colliders, `OnCollisionEnter` / `OnCollisionExit` never fire, only characters raise `OnTriggerEnter` / `OnTriggerExit` (a character destroyed inside a trigger sends the trigger its exit while it is still valid; a destroyed trigger sends nothing). 2D (Box2D) bodies send all four.
- **Script fields:** no enums, entity references, arrays or nested structs yet, no `OnValidate` hook for live edits, and values of an unregistered (renamed) script are dropped when the scene loads ([#143](https://github.com/joelnl74/Hydro/issues/143)).
- **Compiled in.** A script change needs a rebuild and an editor restart; there is no game module DLL or hot reload (E7).
- **Entity lookup is manual.** No `FindEntityByName` helper: loop the `TagComponent` view and cache the result.
- **Only the editor honours `SceneTransition`.** A standalone runtime would do the same (Roadmap RT5).

## Debugging scripts

- `HY_INFO` the moments you care about (the village's scripts log zone enters and battle events); the Console window shows them.
- **Pause** then **Step** to advance one frame at a time. Hooks run on the step.
- **Overlays > Collider Outlines** in the Editor window draws every collider (yellow sensor, green static, blue dynamic, cyan kinematic): if a trigger doesn't fire, check there first that both shapes exist and overlap.
- Select the entity during play: the inspector shows the live copy's components, and its scripts. Changes are lost on Stop.
- A script that never seems to run: is its name registered, is it on an entity of the scene that is **running** (not a suspended one), is the entity destroyed or pending destroy, did `OnCreate` find what it needs?

## Adding a hook

1. Add a `protected virtual` empty function to `ScriptableEntity` (name it `On...`, document when it is called and who gets it).
2. Call it from the one place that owns the moment: the script stage for frame hooks, `Scene::NotifyScripts` (through `Scene::DispatchPhysicsEvents` for physics) for events. Never call a hook outside a stage: structural changes are only deferred while one is open.
3. `Scene` is a friend of `ScriptableEntity`, so no public API is added.
4. Add a row to the table above and to [Scene, ECS and systems](Scene-and-ECS#scripts), and a use of it to the [Test bed](Test-Bed).
