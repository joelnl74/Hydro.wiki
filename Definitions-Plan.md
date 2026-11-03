# Definitions and data tables plan

Planned October 30, 2026. Status: **done Nov 1, 2026 (D1 to D5, uncommitted at the time of writing)**. Where the build differs from the plan:
- The game's types are in `Game/src/Data/`, not `Oxygen/src/Game/Data/`.
- NPC dialogue is found through `Npcs.hytable` by the name after `Npc ` in the entity's tag (with a `Default` row), instead of an `NpcScript` on every NPC, so no scene changed.
- Signs, quests, the errand's lines and each scene's light presets became data too.
- The battle's `Combatants.hytable` is one table; the [Scripting plan](Scripting-Plan)'s SC7 splits it into hero definitions and enemy and encounter tables.

Issues issues [#168](https://github.com/joelnl74/Hydro/issues/168) to [#172](https://github.com/joelnl74/Hydro/issues/172). Checked against `dev/ui-system` (1eb9c1f plus uncommitted work) on October 30, 2026. The plan went through two reviews (an architecture and editor UX review, then final feedback); what was taken from them and what was changed is in [Changes from the reviews](#changes-from-the-reviews).

This turns the [Diorama RPG](https://github.com/joelnl74/Hydro/blob/main/docs/DioramaRPG.md)'s H14 ("data assets for combatants, abilities, items and encounters, a YAML type in the asset manager") and J2 ("data files") into one engine feature. It is Hydro's equivalent of Unity's ScriptableObjects and Unreal's Data Assets and Data Tables.

## Why

Game content is hardcoded in C++:

| Content | Where it is now |
| --- | --- |
| NPC dialogue | `GetNpcLines(name)` in `MvpScripts.h`: one `if (name == "Farmer")` block per NPC, matched on the tag after `Npc ` |
| Items | The list in `MvpDirectorScript::OnCreate` (`s_Items`): name, description, count, HP, MP |
| Heroes and enemies | `HeroDefinition` / `EnemyDefinition` and `GetHero` / `GetEnemy` in `BattleScripts.h` |
| Messages, prompts | `GetMvpText` (`MvpLabel`) |
| Light presets | `DioramaScenePreset` tables in each director script |

Every new NPC, line or item means editing C++, rebuilding and restarting. Interiors (the inn already has three NPCs) and more villages will multiply this. Data also has to be addressable by a lasting ID before saves (J5) can store "has 2 Potions, talked to the Elder".

## The model in one picture

```text
HY_DATA / HY_ENUM (C++ structs and enums, game side)
        |
        v
DataTypeRegistry  (fields, kinds, metadata; filled by the reflection generator)
        |
        v
DataSerializer    (YAML <-> instance, unknown keys kept, Version)
        |
        +----------------------+
        v                      v
DefinitionAsset          DataTableAsset
one record (.hydef)      many rows by ID (.hytable)
AssetHandle              AssetHandle + row ID (DataRowRef)
        |                      |
        +----------+-----------+
                   v
       Data API (Data::Get, GetRow, GetTable, Validate)
                   |
        +----------+-----------------------------+
        v                                        v
  Runtime scripts                      Editor: one field renderer for definitions,
                                       table rows, nested structs and list entries;
                                       pickers; validation
```

**Guiding rule:** definitions behave like assets, tables behave like collections, and a table row uses the same inspector as a definition. They are two storage shapes over one reflection, serialization, validation and editor system, never two frameworks.

## Decisions

| Part | Decision | Why |
| --- | --- | --- |
| Two asset kinds | **Definition** (`.hydef`): one record. **Data table** (`.hytable`): many rows of one type, keyed by a row ID | Some content is "open this specific thing" (a dialogue, a hero, a shop); some is "show me all of them" (items, abilities, text). Tables-only would make picking a dialogue "pick table, then row" |
| Storage is an authoring choice | The same `HY_DATA` type can live in a definition or in a table. A type's complexity doesn't decide its storage | A future game with hundreds of simple enemies can use `Enemies.hytable` without changing `EnemyDefinition` |
| Extensions | `.hydef` and `.hytable`, plus the root key (`Definition:` / `DataTable:`) checked when loading | Readable in the Project window, in search and in Git; asset type from the extension, like every other Hydro asset |
| Data types | C++ structs marked `HY_DATA(...)` with `HY_PROPERTY` fields; enums marked `HY_ENUM()`; read by the existing reflection generator into a `DataTypeRegistry` keyed by the type's name. `HY_DATA` is already a reserved, empty macro in `ReflectionMacros.h` | One reflection system for scripts and data; no hand-written registration |
| Which types can be created | `HY_DATA()` alone: a helper type, only used inside other types (`DialogueLine`, `ShopEntry`). `HY_DATA(Definition)`, `HY_DATA(Table)` or both: the type appears under **Create > Definition** and/or **Create > Data Table**. The generator accepts exactly these tokens (`Definition`, `Table`, `DisplayField(field)`) and rejects anything else with the file and line | Creation menus must not fill up with helper structs, and the marker says exactly which shapes a type is meant for. A narrow syntax keeps the generator a scanner, not a C++ parser |
| Display field | `HY_DATA(Table, DisplayField(Name))` names the field the row list and pickers show. Default: a string field called `Name`. When there is none, or it is empty, the row ID is shown. Editor-only: it changes no saving, identity or validity | A table doesn't otherwise know which field is a row's name; lists show "Potion" with `ID: Potion` under it |
| Field kinds | Today's `HY_PROPERTY` kinds (bool, int, float, vec2/3/4, string, asset handle) plus **enum** (saved by name), **nested struct**, **list** (`std::vector<T>`) and **row reference** (`DataRowRef`) | What items, dialogue, shops and combatants need; nothing more in v1 |
| Engine and game | Hydro has the mechanism: registry, serializer, assets, `DataRowRef`, validation, field renderer, pickers. The game's types (`DialogueDefinition`, `ItemDefinition`, combatants, shops) live in `Oxygen/src/Game/Data/` | Hydro knows structs, enums, lists, references and validation, never HP, items or dialogue, so it stays usable for other games |
| Row IDs | A row ID is the row's **lasting identity**, not its name. Short PascalCase (`Potion`, `IronSword`): the table already namespaces it (`Items:Potion`). Changing an ID is a migration (the editor asks first), not a rename; the display name is an ordinary field, edited freely | Scenes, chests, shops, other rows and saves will refer to rows by ID |
| Row order | Means nothing to gameplay. Rows are written sorted by ID. Where order matters (shop stock, an inventory's sort), it is stored explicitly (a list of `DataRowRef`) | Editor sorting and re-saving can never change behaviour, and Git diffs stay small |
| Version | Every file has `Version: 1` from the start. A file with a newer version than the build knows is loaded read-only (an error, never written back) | A clear migration path when the format changes, and an older build can't overwrite newer data |
| Canonical files | The serializer writes **canonical YAML**: `Handle`, then the root section with `Version`, `Type`, then `Values` or `Rows`; inside a record, fields in declaration order; rows sorted by ID; enums by name. Original formatting (whitespace, quoting, blank lines) is not kept. **YAML comments are not preserved in v1**: data and unknown keys survive an editor save, comments don't | Stable, small Git diffs without building a format-preserving YAML editor. Comments in hand-edited files are lost on the next editor save; notes belong in a field (a `Notes` string) if they matter |
| Unknown fields | Kept in the file when it is saved again, warned about once, and shown by validation | Renaming a field in C++ never destroys data. Kept is not migrated: until `FormerName` ([#143](https://github.com/joelnl74/Hydro/issues/143)) exists, the renamed field reads its default, which validation makes visible |
| Runtime access | `Data::Get<T>(handle)` and `Data::GetRow<T>(ref)` return a **`DataView<T>`** (one record); `Data::GetTable<T>(handle)` returns a **`DataTableView<T>`** (the rows, by ID). Both hold a reference to the asset that owns the data, and are empty (with a warning, once) when the asset is missing, the row is gone or the type is wrong | One record and a collection are different things to a caller. Reloading never invalidates a view in use (see [Lifetime](#lifetime-and-live-editing)); scripts never cast, read type names or touch YAML |
| Object lifetime | The registry handles each type's construction, destruction, copy and move through type-erased functions the generator writes (`new T`, `delete`, copy-assign), never raw memory copies | Data types hold `std::string`, `std::vector` and nested structs; treating them as plain bytes would corrupt memory |
| What scripts store | Handles and `DataRowRef`s, never views; they look data up when they use it | Edits show up on the next use, even in Play mode |
| Immutable at runtime | Views are `const`. Counts, flags and "talked to" are game state (J5's `GameState`), not data. Editing a definition in Play mode edits the asset, as with materials | Data is content; the game's progress lives elsewhere |
| Validation | Part of the architecture from D2: `Data::Validate(asset)` returns messages with a **severity** and a field path (`Stock[2].Item`). **Errors:** malformed file, newer version, missing asset, wrong definition type, missing table, missing row, wrong row type, unknown enum name, duplicate row ID. **Warnings:** unknown (kept) field, value outside its `Range` (kept as written, not clamped), empty display field. Duplicate row IDs are caught while the YAML is read, before rows go into the map, so a duplicate can't silently replace the first | Data-driven content breaks quietly; validation makes it visible in the editor instead of the log. Files are also edited by hand, so the inspector's range limits aren't enough on their own |
| Editor scope (v1) | Definitions and tables are edited **in the inspector**: definition fields; for a table, a row list (add, duplicate, delete, change ID, search) above the selected row's fields. Lists: add, remove, move up / down. Nested structs: foldouts. Filtered pickers that show names, not handles. A validation line | Enough to author all of D4 and D5. A dedicated table window, column sorting, CSV and a spreadsheet grid wait until they are needed |
| Saving in the editor | Fields edit the loaded asset in memory; the file is written once no field is being edited (the materials pattern); the editor's own write doesn't trigger a reload | No noisy writes while typing a dialogue line, and no reload under the text box |
| Not now | Spreadsheet grid, CSV import / export, localisation (string tables), dialogue choices, conditions and events, inheritance between definitions, "where is this row used" before deleting | Each can come later without changing the files |

### Lifetime and live editing

Two facts about the `AssetManager` (checked in `AssetManager.h`) make this simple:

- A changed file is only read again **inside a `GetAsset` call**. Nothing reloads in the background or halfway through a frame.
- A reload replaces the cached object, and **holders of the old object keep it**.

So a `DataView<T>` (and a `DataTableView<T>`) holds a reference to its asset alongside the pointer, and stays valid as long as it exists, even when the file reloads. The rule for scripts is short: keep the handle or `DataRowRef`, ask again when you need the data, and don't keep a view between frames (it would keep showing the old version, not crash). This contract is written as a comment on the view types themselves, not only here:

```cpp
// A DataView keeps its source asset alive, so it stays safe to read when the asset is reloaded.
// A view kept across a reload still shows the old data: store the AssetHandle or DataRowRef for
// anything long-lived, and look it up again when you need the current data.
```

The live-editing loop is then: play, talk to the Elder, change his second line in the inspector, talk again, and the new line shows. The inspector edits the loaded asset directly, so the next `Data::Get` sees it at once; the file is written afterwards.

## Where Hydro is today

| Fact (checked in the source) | What it means |
| --- | --- |
| `AssetType` ends at `Font`; new types are appended (`Asset.h`) | `AssetType::Definition` and `AssetType::DataTable` are appended, with `.hydef` and `.hytable` |
| Files Hydro writes keep their handle on a `Handle:` first line (scenes, prefabs, `.hymat`, `.hyrender`) | Definitions and tables do too, so they need no `.hymeta` sidecar |
| `AssetManager::GetAsset<T>` loads, caches and reloads a changed file; holders of a replaced object keep it | Live editing and safe views come almost for free |
| `HY_PROPERTY` has 8 value kinds (`ScriptPropertyType`); the generator parses `HY_SCRIPT` classes only | The generator learns `HY_DATA` structs, `HY_ENUM` enums, lists, nested structs and row references |
| `ScriptProperty::AssetFilter` filters pickers by `AssetType` | A second filter, the data type's name, narrows a picker to one type |
| `InspectorWindow` draws reflected script fields (`DrawScriptPropertyField`); material assets are edited in memory and written once no field is active | The data field renderer grows from the first; saving follows the second |
| `HY_DATA` and `HY_REFLECT` are already defined, empty, in `ReflectionMacros.h` | The name was reserved for this |
| There is no `Oxygen/src/Game/` folder yet | It is created for the game's data types (the Diorama RPG plan's J1 already names it) |

## How it is used

### Declaring types (game side)

```cpp
// Oxygen/src/Game/Data/DialogueDefinition.h
HY_DATA()
struct DialogueLine
{
	HY_PROPERTY(Tooltip("Who says it; empty = the dialogue's speaker"))
	std::string Speaker;
	HY_PROPERTY(Tooltip("The text; wraps in the dialogue box"))
	std::string Text;
};

HY_DATA(Definition)
struct DialogueDefinition
{
	HY_PROPERTY(Tooltip("The name shown on the box"))
	std::string Speaker;
	HY_PROPERTY(Asset(Texture2D), Tooltip("Optional portrait"))
	AssetHandle Portrait = 0;
	HY_PROPERTY()
	std::vector<DialogueLine> Lines;
};
```

```cpp
// Oxygen/src/Game/Data/ItemDefinition.h
HY_ENUM()
enum class ItemKind : uint8_t { Consumable, Equipment, KeyItem, Material };

HY_DATA(Table, DisplayField(Name))
struct ItemDefinition
{
	HY_PROPERTY()
	std::string Name;
	HY_PROPERTY()
	std::string Description;
	HY_PROPERTY()
	ItemKind Kind = ItemKind::Consumable;
	HY_PROPERTY(Asset(Texture2D))
	AssetHandle Icon = 0;
	HY_PROPERTY(Range(0, 999))
	int RestoreHP = 0;
	HY_PROPERTY(Range(0, 999))
	int RestoreMP = 0;
	HY_PROPERTY(Tooltip("Can be used from the field inventory"))
	bool UsableInField = false;
};
```

```cpp
// Later: order is data, not table order
HY_DATA()
struct ShopEntry
{
	HY_PROPERTY(DataRow(ItemDefinition))
	DataRowRef Item;
	HY_PROPERTY(Tooltip("-1 = the item's own price"))
	int PriceOverride = -1;
};

HY_DATA(Definition)
struct ShopDefinition
{
	HY_PROPERTY()
	std::string DisplayName;
	HY_PROPERTY()
	std::vector<ShopEntry> Stock;
};
```

### The files

`Assets/Data/Dialogue/Innkeeper.hydef`:

```yaml
Handle: 7104338611223409153
Definition:
  Version: 1
  Type: DialogueDefinition
  Values:
    Speaker: Innkeeper
    Portrait: 0
    Lines:
      - Text: Welcome to the Golden Sheaf. Warm yourself by the hearth, the stew's nearly ready.
      - Text: The bed by the window is made up. Rest whenever you like.
      - Speaker: Patron
        Text: Best stew this side of the mountain!
```

`Assets/Data/Items.hytable` (rows written sorted by ID):

```yaml
Handle: 5530912287741200231
DataTable:
  Version: 1
  Type: ItemDefinition
  Rows:
    IronSword:
      Name: Iron Sword
      Description: A plain blade from the village smithy.
      Kind: Equipment
    Potion:
      Name: Potion
      Description: A bitter brew of the shrine's herbs. Restores 25 HP.
      Kind: Consumable
      RestoreHP: 25
      UsableInField: true
```

### Using it from scripts

```cpp
HY_SCRIPT()
class NpcScript : public ScriptableEntity   // on every NPC (replaces matching the tag "Npc <Name>")
{
public:
	HY_PROPERTY(Asset(Definition, DialogueDefinition), Tooltip("What this NPC says"))
	AssetHandle Dialogue = 0;
};

// The interaction director, when the player talks to it:
const DataView<DialogueDefinition> dialogue = Data::Get<DialogueDefinition>(npc.Dialogue);
if (dialogue.IsValid())
{
	m_Dialogue->Open(*dialogue);
}

// Every item, e.g. for a shop's debug list (row order means nothing; sort if order matters):
const DataTableView<ItemDefinition> items = Data::GetTable<ItemDefinition>(itemsTable);
if (items.IsValid())
{
	for (const auto& [id, row] : items.Rows())
	{
		HY_INFO("{}: {}", id, row.Name);
	}
}

// A chest gives a table row:
HY_PROPERTY(DataRow(ItemDefinition))
DataRowRef Item;
HY_PROPERTY(Range(1, 99))
int Count = 1;

const DataView<ItemDefinition> item = Data::GetRow<ItemDefinition>(chest.Item);
if (item.IsValid() == false)
{
	return; // warned once: the row is gone or the table is missing
}
```

### In the editor

- **Create:** Project window **Create > Definition > Dialogue** makes `New Dialogue.hydef` and starts renaming it; the type is chosen at creation and doesn't change. **Create > Data Table > Item** makes `New Item Table.hytable`. Only types marked `Definition` / `Table` are listed, under their display names.
- **A definition** selected in the Project window shows its fields in the inspector: lists with add, remove and move up / down per entry, nested structs as foldouts, enum combos, pickers, and a validation line at the top (`Valid`, `2 warnings` or `1 error, 2 warnings`, unfolding into field paths).
- **A table** shows a search box and the row list (the display field, with the ID under it), the row actions (add with a free ID such as `NewItem2`, duplicate, delete with a confirmation, **Change ID...** with a warning that references and saves use it), then the selected row's fields, drawn by the same renderer as a definition.
- **Pickers** show names, never handles: a definition picker lists the definitions of the property's type; a row picker lists the rows of every table of that type, grouped by table. A broken reference shows inline as `Missing: MegaPotion` with a warning mark.
- **On entities** it reads as content: `NpcScript > Dialogue [Innkeeper]`, `ChestScript > Item [Potion], Count [3]`.
- Project window icons tell definitions and tables apart (polish; not needed for D3).

## Steps

| Step | What | Done when |
| --- | --- | --- |
| **D1** [#168](https://github.com/joelnl74/Hydro/issues/168) Types and serialization | `HY_DATA(...)` (helper, `Definition`, `Table`, `DisplayField`; nothing else accepted) and `HY_ENUM` in the generator; `DataTypeRegistry` (name, display name, creatable shapes, display field, construct / destruct / copy / move, fields with kind, metadata and offset); field kinds enum, struct, list, row reference; `DataRowRef`; `DataSerializer` (YAML to an instance and back, `Version`, canonical output, unknown keys kept, rows sorted by ID, duplicate IDs caught while reading, range checks) | `generate_reflection.py --check` passes. A headless round trip of a `DialogueDefinition` with three lines and a two-row `ItemDefinition` table writes canonical YAML, and loading and saving that output again is byte-identical. An unknown key survives and is reported; a duplicate row ID and an out-of-range value are reported; unsupported `HY_DATA` arguments fail the generator with the file and line |
| **D2** [#169](https://github.com/joelnl74/Hydro/issues/169) Assets and the data API | `AssetType::Definition` / `DataTable` (`.hydef`, `.hytable`) and their loaders; `DataView<T>`, `DataTableView<T>`; `Data::Get`, `GetRow`, `GetTable`; type checks with one warning each; `Data::Validate` with the v1 checks; `HY_PROPERTY(Asset(Definition, T))` and `DataRow(T)` with the data-type filter on `ScriptProperty` | A script property set to `Innkeeper.hydef` resolves; a file edited in a text editor shows on the next `Data::Get`; a view taken before the reload still reads the old data safely; moving or renaming the file keeps the reference; asking for an `ItemDefinition` from a dialogue file returns an empty view and warns once |
| **D3** [#170](https://github.com/joelnl74/Hydro/issues/170) Editor | **Create > Definition / Data Table** by type; the data field renderer (all kinds, recursive); the definition inspector; the table inspector (search, row list, add, duplicate, delete, change ID, selected row); filtered definition and row pickers; the validation line; writing once no field is active without reloading its own write | In the editor: create `Assets/Data/Dialogue/Elder.hydef`, add three lines, move one up, save, reopen: identical. Create `Items.hytable`, add, duplicate and re-ID rows; a chest's `Item` picker lists them by name; deleting a referenced row shows `Missing: ...` on the chest |
| **D4** [#171](https://github.com/joelnl74/Hydro/issues/171) Test bed | `Oxygen/src/Game/Data/` with `DialogueDefinition` and `ItemDefinition`; a dialogue file for every NPC (Elder, Farmer, Gatherer, Barmaid, Blacksmith, Innkeeper, Patron); `NpcScript` on each NPC; `DialogueScript::Open(const DialogueDefinition&)`; `Items.hytable` replacing the hardcoded list (the inventory keeps row IDs and counts); chests give a row; `GetNpcLines` and the item list deleted; rows in `docs/TestBed.md` | In Play: talk to the Elder, change his second line in the inspector, talk again: the new line, no restart. A Potion used in the inn is still used outside. A chest set to Hi-Potion gives a Hi-Potion |
| **D5** [#172](https://github.com/joelnl74/Hydro/issues/172) Battle data (with J1) | `CombatantDefinition` (heroes and enemies, one file each), `Abilities.hytable`; `HeroDefinition` / `EnemyDefinition` in `BattleScripts.h` replaced | The battle plays the same with its stats in files |

D1 to D3 are engine work; D4 and D5 are game work in the test bed. D4 is the point where it starts saving time.

## Changes from the reviews

### Draft 2: the architecture and editor UX review

The review *Hydro Definitions & Data Tables: Architecture and Editor UX* agreed with every open point of draft 1. Taken from it:

- **Version in every file**, **row IDs as lasting identity**, **row order without meaning** (rows sorted by ID on save), **validation as part of the architecture**, its five must-fix items.
- **Helper types versus creatable types**: draft 1 would have listed `DialogueLine` under Create.
- **One field renderer** for definitions, rows, nested structs and list entries; pickers that show names; inline missing references; type chosen at creation.

Changed from it, and why:

| Review | This plan | Why |
| --- | --- | --- |
| Return a borrowed `const T*`, valid until the asset reloads | Return a `DataView<T>` (pointer plus the asset's reference) | In Hydro reloads only happen inside `GetAsset`, and a replaced object lives on while referenced, so a view that holds the reference is always safe for the cost of one `Ref`. A documented rule is weaker than one the type enforces |
| Root types maybe inferred from registration, or a separate `HY_DATA_ASSET()` | `HY_DATA()` for helpers, `HY_DATA(Definition)` / `HY_DATA(Table)` for creatable types | One macro; the arguments say which create menus a type appears in and still allow both shapes for one type |
| "Rename display name" as a table operation | A `DisplayField` per type; the display name is an ordinary field | A table can't otherwise know which field is a name, and editing a field needs no special operation |
| Prefixed IDs (`item_potion`, `weapon_iron_sword`) as an option | Short PascalCase IDs (`Potion`, `IronSword`) | The table already namespaces its rows (`Items:Potion`); PascalCase matches the rest of Hydro |
| A dedicated table editor (toolbar, sorting, Ctrl+D, remembered selection, a separate stable-ID dialog) in D3 | The table in the inspector: search, row list, add / duplicate / delete / change ID, selected row | Each extra is small, but together they double D3 for a one-person team; the inspector version authors everything D4 and D5 need. A table window can follow |
| Avoid disruptive reloads while text is being edited | The inspector edits the loaded asset; the editor's own write is recorded so it doesn't trigger a reload | Names the mechanism that prevents the problem |
| Code examples with `if (!item)` | `IsValid() == false`, braces | Hydro's code rules (no `!`) |

### Draft 3: the final feedback on draft 2

The feedback kept every decision of draft 2 and asked for small, implementation-level changes. All were taken:

| Feedback | Change | Why |
| --- | --- | --- |
| "Byte-identical round trip" is too strict | D1's test: canonical output, then load and save again is byte-identical | Requiring the original formatting back would mean writing a format-preserving YAML editor |
| Comments | Stated: YAML comments don't survive an editor save in v1 | Hand-edited files are expected; the limit should be known, not discovered |
| Range checks only in the inspector | Validation warns about values outside `Range`, kept as written | Files are edited by hand too |
| Duplicate row IDs could vanish in parsing | Caught while reading the YAML, before rows go into the map (an error) | A map would silently keep one of the two |
| One view type for a record and a table | `DataView<T>` for one record, `DataTableView<T>` for a table | Clearer to callers; same ownership rule |
| Non-trivial C++ types in data | Type-erased construct, destruct, copy and move in the registry | Strings, lists and nested structs can't be copied as bytes |
| Lifetime contract only in this document | Written as a comment on the view types | Callers read the header, not the plan |
| Narrow `HY_DATA` syntax | Only `Definition`, `Table`, `DisplayField(field)`; anything else is a generator error | Keeps the generator predictable |
| Field order | Declaration order, part of the canonical format | Stable diffs and tests |
| Severity | Errors and warnings, counted in the validation line | Not every problem is equally serious |
| `DisplayField` empty | Falls back to the row ID; editor-only | Never an empty row label |
| Reference index | Stays out of D3 (already deferred) | |

Added beyond the feedback: a file with a **newer `Version`** than the build knows is loaded read-only and reported as an error, so an older build can never overwrite newer data.

## Open points

None blocking D1. Later, when needed: `FormerName` / `FormerIds` for renamed fields and row IDs ([#143](https://github.com/joelnl74/Hydro/issues/143)), a reference index ("used by" before deleting a row), a table window with columns for flat types, CSV import / export, a `Text.hytable` and localisation, dialogue choices and conditions once `GameState` (J5) exists.

## Files touched

| Step | Files |
| --- | --- |
| D1 | `Tools/ReflectionGenerator/generate_reflection.py` (`HY_DATA`, `HY_ENUM`, lists, structs, row references), `Oxygen/src/Generated/GeneratedDataReflection.cpp` (new output), `Scene/Scripting/ReflectionMacros.h` (docs for the new macros and arguments), new `Data/DataType.*` (`DataTypeRegistry`, field descriptions), `Data/DataSerializer.*`, `Data/DataRowRef.h` |
| D2 | `Asset/Asset.h` + `.cpp` (types, extensions), `Asset/AssetManager.cpp` (loaders, first-line handle scan), new `Data/DefinitionAsset.*`, `Data/DataTableAsset.*`, `Data/Data.h` (`DataView`, `Data::Get` and friends), `Data/DataValidation.*`, `Scene/Scripting/ScriptProperty.h` (data-type filter, `DataRow` kind) |
| D3 | `Oxygen/src/EditorWindows/ProjectWindow.cpp` (Create menus), new `Oxygen/src/EditorWindows/DataFieldRenderer.*`, `InspectorWindow.cpp` (definition and table sections), `AssetPicker.*` (data-type filter, row picker) |
| D4 | new `Oxygen/src/Game/Data/DialogueDefinition.h`, `ItemDefinition.h`, a new `NpcScript`, `Oxygen/src/Scripts/MvpScripts.h`, `DialogueScripts.h`, `Oxygen/project/Assets/Data/...`, the field scenes and the inn (NPCs get `NpcScript`, through the builders where they exist), `docs/TestBed.md` |
| D5 | `Oxygen/src/Game/Data/CombatantDefinition.h`, `AbilityDefinition.h`, `BattleScripts.h`, `Assets/Data/Combatants/`, `Abilities.hytable` |

Every step follows the `docs/` rules (`namespace Hydro`, no `!`, braces everywhere, `m_PascalCase`), updates `docs/CodeMap.md`, `docs/ResourceCreation.md` (the two new assets) and `docs/Architecture.md` (asset system), adds the new names (`DataTypeRegistry`, `DataSerializer`, `DefinitionAsset`, `DataTableAsset`, `DataView`, `DataTableView`, `DataFieldRenderer`) to "Names we checked" in `docs/Subsystems.md`, and ends with `scripts/check.sh`, the generator's `--check` and an MSVC Debug build.

## GitHub issues (one per step)

1. [#168](https://github.com/joelnl74/Hydro/issues/168) D1: `HY_DATA` data types: reflection (enums, structs, lists, row references) and the canonical YAML serializer
2. [#169](https://github.com/joelnl74/Hydro/issues/169) D2: Definition and data table assets (`.hydef`, `.hytable`), `DataView` / `DataTableView` and `Data::Get`, validation, filtered properties
3. [#170](https://github.com/joelnl74/Hydro/issues/170) D3: Editor: create and edit definitions and data tables in the inspector, pickers, validation line
4. [#171](https://github.com/joelnl74/Hydro/issues/171) D4: Test bed: dialogue definitions for every NPC, the items table, `NpcScript`
5. [#172](https://github.com/joelnl74/Hydro/issues/172) D5: Battle data: combatant definitions and the abilities table (with J1)
