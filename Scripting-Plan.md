# Scripting plan

Planned November 1, 2026. Status: **done Nov 1, 2026** (SC1 to SC9; SC8 (c) leaves the field camera's static state for the camera-zone work). How to write scripts now: [Scripting](Scripting).
- **Basis:** a review of every game script in `Game/src/Scripts` (7,242 lines, after the data conversion D4 / D5), two rounds of outside feedback, and the decisions in [Decisions](#decisions).
- **Purpose:** steps SC1 to SC7 make the engine safe for a large script refactor. SC8 is the refactor and SC9 its documentation.
- **Checked against:** `dev/content-definitions` (d18bfba plus uncommitted work).
- **Issues:** none filed yet; one per step, see [GitHub issues](#github-issues).

## Why

The game works, but its scripts are hard to change.

| Problem | Where |
| --- | --- |
| Three scripts do most of the game, each with several jobs | `BattleScript` (~2,200 lines: rules, flow, input, HUD, menus, popups, effects, camera, layout); `MvpDirectorScript` (interaction, prompt, banner, fades, rest, the inventory's model and menu, sign and NPC routing); `ShrineQuestScript` (quest flow, conversations, waking slimes, a cutscene, the marker) |
| Rules call presentation | `BattleScript::HitEnemy` computes damage, then shows the popup and message, reveals weaknesses and plays particles itself: the rules can't be tested or reused without the scene |
| Run state lives in statics with different reset rules | `BattleState`, `MvpDirectorScript::s_Inventory` (inside a script), `QuestLog`, `DioramaDirectorScript::s_LastPreset`, `DioramaView`, `VillageState`: all survive Stop and Play; "a new run" is `SceneTransition::GetDepth() == 0` in two places; the party is started from two `OnCreate`s |
| Saved names can't change | A renamed script class breaks scenes; a renamed property loses its value ([#143](https://github.com/joelnl74/Hydro/issues/143)); a renamed data type breaks its files |
| Wiring by strings | 75 global tag lookups to the entities `build_game_ui.py` makes; three `dynamic_cast` scans to find another script |
| Small helpers copied | `Find(scene, tag)` ×4, key edges ×4, UI alpha ×4, `SetPosition` ×3, `Alive`, `SetSprite`, bar fill, `Child`, `PlayEffect`, random, `ShowMessage` ×2 each |
| Hardcoded battle kinds | `EnemyKind { Slime, Wisp }`, `Revealed[3][3]`, per-kind enemy sprites in the scene, `HeroCount = 1`, two fixed skill slots, the plain attack in code |
| Dead code | `VillageScripts.h` (928 lines, nothing uses it); four of the five scripts in `ExampleScripts.h` (the fifth, `CameraFollowScript`, runs in every field scene) |

**Worth keeping as patterns:**
- `QuestLog`: plain state, a `Revision` that views compare, and a queue for one-off events.
- `DialogueScript`: a small view others open.
- `BattleScript::Present`: one-way from state to entities.
- Content properties that default to the data files.
- `DioramaDirectorScript`: a base class with a subclass per scene.

## The model

```
 Data (definitions, tables)      what is authored: heroes, enemies, abilities, items, dialogue, lighting
        │ read by
        ▼
 State (on the game session)     what changes while playing: HP, inventory, quest progress, learned abilities
        │ read by                        ▲ changed by
        ▼                                │
 Rules (pure functions)  ──result──►  Script (on an entity) ◄── input, physics events, UI events
                                         │            │
                                         ▼            ▼
                                    Views (UI)     Events (one-off) ──► Feedback (popups, shakes, banners)
```

| Layer | What | Where | Never |
| --- | --- | --- | --- |
| Data | Definitions (one authored thing) and tables (many rows of one kind) | `Game/src/Data/`, `Assets/Data/` | Runtime state |
| State | Plain C++ that changes while playing, owned by the game session (SC2) | `Game/src/State/` | `Scene`, `Entity`, UI, input; pointers to content (it refers by row or handle, so it can be saved) |
| Rules | Pure functions: data, state (read) and a `Random&` in, a result out; unit-tested | `Game/src/Rules/` | Entities, UI, effects, cameras, statics |
| Scripts | Orchestrate: input, physics, UI events in; rules called; state changed; views and events out | `Game/src/Scripts/Common/` (reusable), `Game/src/Scripts/<Area>/` (one area or scene) | Rule maths inline; another script's internals |
| Views | Show state on a UI subtree; turn UI events into intents | `Game/src/Views/` (reusable view classes and view scripts), `Game/src/Scripts/<Area>/` (a view only one area uses) | Changing state; rules |
| Feedback | Things that happen once: popups, flashes, particles, shakes, sounds | Next to their view | Being called from a rule |

## Decisions

### The rules for game scripts

1. **Authored content belongs in data.**
   - Anything to tune, translate, reference or balance is a definition or a row, read through a property that defaults to the file.
   - Flow (quest steps, battle phases) stays in code until there's a story or cutscene system.
   - The UI's own words wait for a text table.
2. **Run state belongs to the game session.** Never in a script class, never in a static.
3. **Rules don't depend on presentation.** They return results (`HitResult { Damage, Weak, Resisted, Critical, Broke, Defeated }`). They don't create entities, edit UI, play effects or move cameras.
4. **Scripts orchestrate.**
   - Split a class when it owns several distinct responsibilities; a description that needs "and" twice is the test.
   - ~500 lines is a reason to look, not a rule: a cohesive 650-line state machine beats six tiny classes that talk to each other.
5. **Views present state.**
   - A view is a plain class owned by one script by default: `Bind(Entity root)` finds its parts with `FindChild`, and `Present(...)` writes them.
   - It's a **view script** on its canvas when several scripts use it, or when it has its own update and input (the dialogue box, the message banner, the screen fade, the quest tracker); others wire it with `ComponentRef<T>`.
   - Views never change state.
6. **Events are for things that happened once, not for the current truth.**

   | | Where it goes |
   | --- | --- |
   | Persistent truth | State |
   | A calculation | A rule's result |
   | A one-off occurrence (damage taken, shield broken, item used, quest started) | An event |
   | A local, direct operation | A function call on a reference or a same-entity script |

   The queue stays small; it's not a bus that unrelated systems talk through.
7. **Three ways to reach another object:**

   | Situation | Use |
   | --- | --- |
   | A dependency known while authoring the scene or prefab | `ComponentRef<T>` or `EntityRef`, set in the editor (SC4) |
   | An entity known only at runtime (a collision's `other`, a picked target, a ray's hit), or a sibling on your own entity | `TryGetComponent<T>()` (SC3) |
   | Systems that shouldn't know each other | State and events |

   A reference graph spanning the game (battle → HUD → party → quests → inventory) means the state is in the wrong place.
8. **Serialized names are an API.** Script classes, properties, data types and fields are what files save; rename only with a former name (SC1).
9. **References for dependencies, paths for internals.**
   - `ComponentRef<T>` for another object's script or component.
   - `EntityRef` for the entity itself.
   - `FindChild(path)` only inside what one view or prefab owns.
   - No global tag lookups.
   - `Required` is checked in the editor and CI; the code still handles `nullptr`.
10. **Change tracking where it helps.**
    - State shown by a retained view (inventory, quest log, party) may expose a `Revision`.
    - Then its fields are private and every changing method bumps it.
    - Not every state class needs one.
11. **The engine's conventions apply.**
    - None of the suffixes `System`, `Service`, `Handler`, `Helper`, `Controller` or `Module`.
    - State is named for what it holds, rules `<Area>Rules`, view classes `<Name>View`, scripts `<Name>Script`.
    - No `!`, braces everywhere, `m_` members, `namespace Hydro`.

### Where files go

The test is who uses the file:
- Used by more than one area or scene: it goes in the shared folder for its kind.
- Used by exactly one: it goes in that area's folder.
- When a second area needs a file, move it to the shared folder. A move changes no saved name, because scenes save the class name, not the path.

```
Game/src/
  Data/                 data types (shared by definition)
  State/                run state on the session: Party, Inventory, QuestLog, BattleHandoff, RpgSession
  Rules/                pure rules and their results: BattleRules, ItemRules
  Views/                reusable views: view classes (InteractPromptView, Letterbox) and view scripts
                        (DialogueScript, MessageBannerScript, ScreenFadeScript, QuestTrackerScript)
  Scripts/
    Common/             reusable behaviour scripts: DioramaWalkScript, CameraFollowScript, DioramaCamera,
                        DioramaDirectorScript (the lighting base) and FieldSceneScript (the scene template's)
    Battle/             the battle only: BattleScript, BattleStage, BattleHudView, BattleMenuView, BattleFeedback
    Field/              the field scenes' gameplay: FieldDirectorScript, EnemyChaseScript, InventoryView
    ShrineGlade/        one scene: ShrineGladeScript (its light), ShrineQuestScript, TreeAwakening
    FarmVillage/        FarmVillageScript
    Interiors/          InteriorScript
    Examples/           compiled examples for the scripting page (SC9)
    Tests/              test scripts (UIGridCheckScript, UIMessageCheckScript)
```

An area folder holds only what's specific to it. It may use the shared folders, never another area's folder: if two areas need the same thing, it's shared.

### Engine decisions (from the code)

| Question | Decision | Why |
| --- | --- | --- |
| Where does run state live? | One game session object per game (`RpgSession` here), owned by the engine from Play to Stop (in the Runtime, start to quit) | Statics survive Stop and Play; nothing knows when a run starts |
| Is the session a service locator? | No. It holds run state and run-scoped game infrastructure (party, inventory, quests, hand-off, run flags, the event queue); rendering, input, assets, audio and scenes keep their engine APIs | Keeps it small and its purpose clear |
| What does an `EntityRef` / `ComponentRef<T>` save? | The target entity's UUID; `T` comes from the declaration | Entities already refer to each other by UUID (parent, UI navigation); renaming a script never breaks a reference to it |
| How are references remapped? | `Scene::RemapEntityReferences`: inside a copied subtree or prefab → the copy, outside → unchanged; Play copies keep UUIDs | One rule for every entity reference |
| Several scripts of one type on an entity? | **Never** (two `BattleScript`s on one entity is an error). The same class, that is: two subclasses of one base may share an entity, and a lookup by the base then warns | The editor already refuses; no file has one; so a reference needs no binding ID |
| Where does `ComponentRef::Get()` look, and is it cached? | In the owning script's own scene, every call; no pointer cache | Several scenes exist on the scene stack; a removed script would leave a cached pointer dangling; the lookup is a hash map plus a short list |
| Script creation order | Create every new instance and apply its properties, then call the `OnCreate`s; no `OnStart` hook yet | In `OnCreate` another script exists with its properties set (its own `OnCreate` may not have run) |
| When is the event queue cleared? | Double-buffered on the session: pushed in frame N, read in N + 1, then dropped; swapped at the start of the script stage | Physics callbacks (after scripts) reach every reader; no reader depends on script order; a suspended scene misses events, and what must survive a scene change is state |
| Game systems in the ECS stages? | Not now: stages stay plain calls; revisit with `HY_COMPONENT` (A6) | Avoid turning the refactor into an ECS redesign |
| Replace `NativeScriptComponent`? | No | One component with a list of scripts works; SC3 and SC4 build on it |
| Stable generated IDs instead of names in files? | No | Names keep YAML readable; former names cover renames |
| Game DLL hot reload? | Later (E7), after measuring the `.h` / `.cpp` split | |

## Steps

| Step | What | Done when |
| --- | --- | --- |
| **SC1** Former names ([#143](https://github.com/joelnl74/Hydro/issues/143)). **Done Nov 1, 2026** ([Scene, ECS and systems](Scene-and-ECS#former-names-and-kept-values-sc1-nov-1-2026)); the inspector also lists kept values with a **Drop** button. Former names are a bridge for one rename: delete them once the files are saved | `HY_SCRIPT(FormerName("..."))`, `HY_PROPERTY(FormerName("..."))`, `HY_DATA(FormerName(...))` and `FormerName` on data fields (several allowed). Loading accepts old names, and a data field takes its value from a kept unknown key with an old name; saving writes the current name. The generator fails on a former name that clashes with a current or former name of the same kind. Also keeps the saved values of an unregistered script, so saving doesn't drop them (the rest of #143) | Renaming `MvpDirectorScript` to `FieldDirectorScript`, a property, a data type and a field loads every scene and data file, keeps every value and saves the new names |
| **SC2** Game session. **Done Nov 1, 2026** ([Scene, ECS and systems](Scene-and-ECS#play-mode)): `GameSession` (engine), `RpgSession` with the battle state, quest log, inventory and last light preset (`Game/src/State/`), registered by `RegisterGame()`; the scripts' reset code is gone | The game registers one session type. The engine creates it when Play starts, destroys it on Stop (in the Runtime it lives from start to quit), and calls `OnStart` / `OnStop`; it survives scene changes. `GameSession::Get<RpgSession>()` | Stop then Play starts with an empty quest log and the starting inventory, with no reset code in any script |
| **SC3** `GetComponent` for scripts. **Done Nov 1, 2026** ([Scene, ECS and systems](Scene-and-ECS#scripts)): `ScriptLookup` (by `dynamic_cast` on the instances, so a base class finds its subclasses), `AddComponent` / `RemoveComponent` refuse a script type; the three `dynamic_cast` scans are gone | `Entity::GetComponent<T>()`, `HasComponent<T>()`, `TryGetComponent<T>()` (new: a pointer or `nullptr`) and `GetComponents<T>()` accept a script type (looked up in `NativeScriptComponent` by `std::type_index`). Creation order: all new instances and their properties first, then the `OnCreate`s. Outside Play, script lookups return `nullptr` and `HasComponent` means "bound" | The three `dynamic_cast` scans are gone; `OnCreate` finds another entity's script |
| **SC4** References. **Done Nov 1, 2026** ([Scene, ECS and systems](Scene-and-ECS#script-reflection-hy_script--hy_property-oct-28-2026)): one property type (`EntityRef`) for both, `HY_PROPERTY(Required)` also for assets and rows, `MvpDirectorScript::Dialogue` as the first `ComponentRef<DialogueScript>` (falls back to the tag while unset). Checked by tests: the generator, saving and reading, `Apply`, refused duplicates. Still to see in the editor: the picker, dragging, and the done-when below | `EntityRef` and `ComponentRef<T>` as one reference kind: saved as a UUID, `Required`, remapped by `RemapEntityReferences`. The inspector picker lists compatible entities only, dragging an entity onto the field assigns it, and a missing one shows in the warning colour. `Get()` resolves per call in the owner's scene. One script of a type per entity (`Bind<T>()` and **Add Script** refuse a second; loading warns and keeps the first). `Entity::FindChild("A/B/C")`, `Scene::FindEntityByTag` | A field director with `ComponentRef<DialogueScript>` set in the editor opens the box; a prefab instance's reference points at its own child; duplicating an entity keeps references inside it |
| **SC5** Project validation. **Done Nov 1, 2026**: `scripts/validate_project.py` (Python with PyYAML, reads the code through the reflection generator; warnings for kept values and former names) in `scripts/check.sh` and CI; the current project is clean | A tool, without a GPU, that checks every scene, prefab and data file: unknown scripts and properties (former names count); values of the wrong type; broken or empty `Required` references; `ComponentRef<T>` to an entity without `T`; a script bound twice; broken asset handles; broken data references (`Data::Validate`). It runs in `scripts/check.sh` and CI | CI fails on a scene that names a missing script, and on a broken reference |
| **SC6** Convention linter (with SC5). **Done Nov 1, 2026**: `scripts/lint_conventions.py`; the 80 missing braces and 75 `m_camelCase` members it found in `Hydro/src` were fixed, and `Physics2D` became a class of static functions (it was a nested namespace) | A script in `scripts/check.sh` and CI for `!`, missing braces, other namespaces, `m_` naming; also that an area folder includes no other area's files | Runs clean on `Game/src` and `Hydro/src`; CI fails on a new `!` |
| **SC7** Battle data and levels. **Done Nov 1, 2026**: as below, with a few look fields on `EnemyDefinition` (`Animations`, `IdleClip`, `FloatHeight`, `FieldSpeed`, glow and smoke colours) so a new enemy needs no code; abilities a level teaches are known but get no command until the battle has a skill list (SC8e); enemies' weighted `Abilities` aren't used yet (SC8d); level ups are lines in the battle's message box | `CombatStats`, `HeroDefinition` (one file per hero), `EnemyDefinition` and `EncounterDefinition` (tables), the plain attack as an ability row; `Combatants.hytable` split into `Characters/Miko.hydef` and `Enemies.hytable`; generic enemy slots in the Battle scene; an **Encounter** property on the field slimes (default: today's). **Levels**: experience from enemies (`EnemyDefinition::Experience`), a level curve, stats from `Base` + `GrowthPerLevel`, abilities from `Learns` | The battle plays the same at level 1; a new enemy is a row and an encounter, no code or scene change; winning gives experience, a level up raises stats and teaches the abilities its `Learns` names |
| **SC8** Script refactor. **(a), (b), (d), (f), (g) done Nov 1, 2026; (e) started** ((e): `BattleEffects.h` and `BattleText.h` split out; the stage camera, HUD and command menu stay in `BattleScript` until the [Menu plan](Menu-Plan)'s M2 rebuilds the battle menu, so the menu is split once, into its new shape; (g): `ShrineQuestScript` keeps the flow, `Scripts/ShrineGlade/TreeAwakening.h` and `Views/LetterboxView.h` hold the rest; (f): `FieldDirectorScript`, former name `MvpDirectorScript`, the four scenes re-saved under the new name; its views are plain classes the director owns, `InventoryView`, `InteractPromptView`, `MessageBannerView` and `ScreenFadeView`, rather than scripts on their canvases, so no scene changed; `Rules/ItemRules.h`): the files are in their folders (header-only for now), the village scripts deleted, `Scripts/Examples/` has the trigger zone and spawner (`TriggerZoneScript`, `SpawnerScript`), `Rules/BattleRules.h` with `Tools/DataTests/GameRulesTest.cpp`. `Scripts/Field/` and `Scripts/Battle/` are shared folders (the linter allows them). (c): the run state is on the session; `DioramaView` (the field camera) stays static for now, as the camera-zone work changes it | In order: (a) move files without behaviour changes, as `.h` + `.cpp`, into the folders of [Where files go](#where-files-go); (b) delete `VillageScripts.h` and the unused examples, and rewrite the trigger zone and the spawner as examples; (c) run state onto the session; (d) `BattleRules` and tests (the Diorama RPG's J1); (e) split the battle's presentation; (f) split the field director; (g) split the quest flow and the cutscene. Tag lookups become references as each script is split, set by the UI builder. Small engine APIs come in when (e) to (g) need them: `Input::WasKeyPressed`, `UI::SetAlpha` / `SetFill` / `SetColor`, a seeded `Random`, tweens and timers (G6); the event queue when the first split needs it | Every field scene and the battle play as before; no run state in statics; no global tag lookups |
| **SC9** Scripting page and examples. **Done Nov 1, 2026**: [Scripting](Scripting) (mirrors `docs/Scripting.md`; the Scriptable entity page now points there), each rule with a real, compiled file from the game or `Scripts/Examples/`; `FieldDirectorScript`'s former name removed once the scenes were saved | `docs/Scripting.md` (mirrored), replacing the [Scriptable entity](Scriptable-Entity) page; examples as compiled files in `Game/src/Scripts/Examples/` | Each rule above has an example a reader can open |

SC1 comes first, before any rename. SC2 to SC4 are independent of each other. SC5 and SC6 follow them, because they check what those add. SC7 needs only SC1; SC8 needs SC1 to SC6.

### SC7: the battle data

| What | Asset | Why |
| --- | --- | --- |
| Every ability | `Abilities.hytable` (`AbilityDefinition`), with the plain **Attack** and a description | Every combatant's attack is data |
| Each hero | `Characters/<Hero>.hydef` (`HeroDefinition`) | Few heroes, each with a lot of data, edited one at a time |
| Every enemy | `Enemies.hytable` (`EnemyDefinition`) | Many, balanced side by side |
| Which enemies fight together | `Encounters.hytable` (`EncounterDefinition`) | Replaces `EnemyKind` and the fixed encounter |

```cpp
HY_DATA() struct CombatStats { int MaxHP = 10; int MaxMP = 0; int Attack = 5; int Magic = 0; int Speed = 5; };

HY_DATA(Table, DisplayField(Name)) struct AbilityDefinition
{
    std::string Name; std::string Description;
    DamageType Type = DamageType::None; int Cost = 0; float Power = 1.0f; bool Heals = false;
    std::string Clip = "Punch"; bool Approach = true;
};

HY_DATA() struct LearnedAbility { int Level = 1; DataRowRef Ability; };

HY_DATA(Definition, DisplayField(Name)) struct HeroDefinition
{
    std::string Name; std::string ShortName; CombatStats Base; CombatStats GrowthPerLevel;
    DamageType WeaponType = DamageType::Blunt; DataRowRef BasicAttack;
    std::vector<DataRowRef> StartingAbilities; std::vector<LearnedAbility> Learns;
    std::string IdleClip = "BattleIdle"; std::string ItemClip = "BattleIdle";
};

HY_DATA() struct EnemyAbility { DataRowRef Ability; float Weight = 1.0f; };

HY_DATA(Table, DisplayField(Name)) struct EnemyDefinition
{
    std::string Name; std::string ShortName; AssetHandle Animations;
    CombatStats Stats; int Shield = 0; std::vector<DamageType> Weak; std::vector<DamageType> Resist;
    DataRowRef BasicAttack; std::vector<EnemyAbility> Abilities;
    int Experience = 0;                                  // given to the party when it is defeated
};

HY_DATA(Definition) struct LevelCurve { std::vector<int> ExperienceToLevel; };  // Characters/LevelCurve.hydef: [0] = level 2, ...

HY_DATA(Table) struct EncounterDefinition { std::vector<DataRowRef> Enemies; };
```

- **Scope:**
  - This is the game's battle data, not a Hydro ability framework: only the fields the battle reads.
  - Effects, status, gold and drops, portraits and target kinds come when the battle has them.
  - Levels come with SC7 (decided): experience per enemy and one shared level curve.
- **Data and state:**
  - Data is the starting point. `Party` on the session holds each hero's definition, level, experience, current HP and MP, and learned abilities.
  - The battle holds each enemy's HP and shield, and what the party has revealed per enemy row.

### SC8: what splits

| Today | Becomes |
| --- | --- |
| `BattleScripts.h` | `State/Party.h`, `State/BattleHandoff.h`; `Rules/BattleRules.h` (`ResolveHit`, `ResolveHeal`, `IsBroken`, `TurnOrder`, `ChooseEnemyAction`, experience and level ups); `Scripts/Battle/`: `BattleScript` (phases, input, results, events; saved name kept), `BattleStage` (camera, layout, actors), `BattleHudView`, `BattleMenuView`, `BattleFeedback` (popups, effects, particles, shake); `Scripts/Field/EnemyChaseScript` |
| `MvpScripts.h` | `State/Inventory.h`, `Rules/ItemRules.h`; `Scripts/Field/FieldDirectorScript` (former name `MvpDirectorScript`: interaction and routing), `Scripts/Field/InventoryView`; `Views/`: `InteractPromptView`, `MessageBannerScript`, `ScreenFadeScript` |
| `QuestScripts.h` | `State/QuestLog.h`; `Views/QuestTrackerScript`, `Views/Letterbox`; `Scripts/ShrineGlade/`: `ShrineQuestScript` (flow only), `TreeAwakening` |
| `DialogueScripts.h` | `Views/DialogueScript` (view script, referenced with `ComponentRef<DialogueScript>`) |
| `ShrineScripts.h`, `DioramaCamera.h` | `Scripts/Common/`: `DioramaWalkScript`, `DioramaCamera` (its statics to the session or its own script), `DioramaDirectorScript`, `FieldSceneScript`; `Scripts/ShrineGlade/ShrineGladeScript`, `Scripts/FarmVillage/FarmVillageScript`, `Scripts/Interiors/InteriorScript` |
| `ExampleScripts.h`, `VillageScripts.h`, `UICheckScripts.h` | `Scripts/Common/CameraFollowScript`; `Scripts/Examples/` (the trigger zone and the spawner, rewritten); the rest deleted; `Scripts/Tests/` |

### Later (after SC8 has been used)

- `HY_COMPONENT` game components and game systems (A6): an `InteractableComponent` instead of the "Npc …" / "Sign …" / "Chest" tags.
- A headless test runner: load a scene, step frames with recorded input, check state (A2).
- UI rows from prefabs instead of the builder's fixed "Item 0" to "Item 19".
- Find usages, and **Change ID...** offering to update references.
- The game as a DLL with hot reload (E7).

## Open points

None blocking SC1. Decided Nov 1, 2026:
1. Levels come with SC7.
2. The linter (SC6) goes in with SC5.
3. The names and folders are fine, with reusable code in the shared folders and only area-specific code in area folders ([Where files go](#where-files-go)).
4. The village scripts are deleted, and the trigger zone and the spawner are rewritten as examples.

## How it was reviewed

- **Review (Nov 1):** every script read; the findings above.
- **First feedback:**
  - former names first, and validation earlier;
  - the session must not become a service locator;
  - `GetComponent` for local relationships only;
  - `EntityRef` for dependencies and paths for internals;
  - revisions optional, events narrow;
  - `HY_COMPONENT` later;
  - the ability schema game-specific;
  - the line count as a smell.

  All taken.
- **Second feedback (`ComponentRef<T>`):**
  - authored references versus runtime queries versus state and events;
  - one reference system;
  - `Required` as validation;
  - the editor picker and drag;
  - the question of several of one type on an entity.

  All taken. On duplicates, the decision is "never".
- **Changed by us:** no cached pointer in `Get()` (a removed script would dangle), and resolving in the owner's scene (the scene stack has several).

## GitHub issues

One issue per step, SC1 to SC9; SC1 continues [#143](https://github.com/joelnl74/Hydro/issues/143). Not filed yet.
