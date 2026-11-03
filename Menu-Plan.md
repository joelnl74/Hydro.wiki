# Menu plan (Octopath-style field menu, battle sub-menus, equipment)

Agreed Nov 1, 2026, after SC7. **Order:** loot tables, then the [Scripting plan](Scripting-Plan)'s SC8 refactor, then this menu, built on SC8's split of the field director and the inventory view. **Status: M1 to M5 done Nov 1, 2026.** Still open: the blurred backdrop (the menu dims the scene; the engine has no blur behind UI yet), the ultimate's own slot (all 8 slots take any ability), a party of more than one hero (the pages show the first), Octopath's sort / filter of the item list.

## Look

Follow Octopath Traveler's layout (reference screenshots from the user, Nov 1, 2026), in the game's own art (ink ribbons, bronze fittings, washi paper: `scripts/ui/make_ui_art.py`), not Octopath's:

- a column of tab ribbons on the left (the selected one pushed out, a pointing-hand cursor);
- the tab's content in the middle, over a darkened, blurred backdrop of the scene;
- the party's status on the right: portrait, name, level, HP and SP / MP bars with numbers;
- a help line at the bottom ("Select a category.") with the keys.

Built by `scripts/ui/build_game_ui.py` like the rest of the game's UI.

## Field menu (Tab)

| Tab | What it does |
| --- | --- |
| Inventory | Today's item list, moved into the tab menu |
| Quests | The quest log: active and done, each with its stages and objective |
| Character | A hero's stats at its level, experience and what the next level takes, its equipment |
| Abilities | The hero's known abilities; choose which go into the battle's ability slots and in what order |
| Equipment | Change equipment per slot; the stat changes show before confirming (Octopath's equipment screen) |

## Equipment slots

Octopath's set, with the shield slot generalised: **Weapon, Off-hand** (shields, tomes, books...), **Head, Body, Accessory 1, Accessory 2**. Needs: an equipment slot and stat bonuses on items (`ItemDefinition`), what each hero has equipped in the party state, and stats = level stats + equipment.

## Battle commands

The command list becomes Octopath-style with sub-menus:

| Command | Opens |
| --- | --- |
| Attack | The target list (as now) |
| Abilities | A sub-menu of the hero's **8 ability slots** (7 core and 1 reserved for an ultimate later), set in the field menu's Abilities tab; cost and help line per ability |
| Items | A sub-menu of usable consumables from the inventory (replaces the battle's own Potion count) |
| Guard | As now |
| Run | As now |

Boost stays on its keys. More commands can come later (Octopath's Defend / Switch / Path actions are not planned).

## Steps (after SC8)

| Step | What |
| --- | --- |
| M1 | **Done Nov 1, 2026.** Party state on the session gets ability slots (8: `HeroAbilitySlots`, a learned ability takes the first empty one) and equipment (6 slots: `HeroEquipment`, `EquipPosition`); `ItemDefinition` gets `Slot` (`EquipSlot`) and `Bonus` (`CombatStats`, now `Data/CombatStats.h`); `HeroStats` adds what is worn; `Rules/PartyRules.h` (`Equip`, `Unequip`, `SetAbilitySlot`) with tests. Items: Tekko, Shrine Robe, Ward Tome, Headband and Prayer Beads (in the starting inventory), and the Iron Sword and Leather Boots as equipment. The battle's two skill buttons now show ability slots 1 and 2 |
| M2 | **Done Nov 1, 2026.** The battle's commands are Attack, Abilities, Items, Guard, Run. Abilities opens a sub-menu in the commands' place with the hero's 8 ability slots (MP costs, greyed when she can't pay, "-" when empty), so learned abilities are usable; Items lists the bag's HP/MP items with counts and spends them from the run's inventory (the `Potions` property is gone). Esc steps back: targets, then the sub-menu, then the commands. `Sub Panel` (header, 8 `Sub Command N` rows, help line) is built by `scripts/ui/build_game_ui.py battle` |
| M3 | **Done Nov 1, 2026.** `Field Menu Canvas` (replaces `Inventory Canvas`; `FieldMenuView` in `Scripts/Field/FieldMenuView.h`): the tab column on the left (`Tab 0` to `Tab 4`; the selected one gilded, with a dim cursor while the focus is in its page), the title, a page per tab (`Page <Tab>`), the party's status on the right and the help bar with keys for where the focus is. Opens on the tabs; moving over a tab shows its page, Enter or Right moves into it, Esc / Left back, Esc again closes, Tab closes from anywhere. The Inventory page is the old item list (`InventoryView`); the other four pages are placeholders. The darkened backdrop is a dim, not a blur (the engine has no blur behind UI yet) |
| M4 | **Done Nov 1, 2026.** `Page Quests` (`QuestsView`): the run's quests, unfinished first, newest first, finished ones marked "Done"; the focused one's title, state, objective (with its count) and the steps so far. `Page Character` (`CharacterView`, display only): the hero's field sprite as a portrait, name, level, experience with a bar to the next level, the five stats with what equipment adds ("(+4)  16"), and the six equipment slots. Both read the run's state when the menu opens |
| M5 | **Done Nov 1, 2026.** `Page Abilities` (`AbilitiesView`): the 8 battle slots and the known abilities; Enter on a slot, then on an ability, puts it there (swapping with the slot it was in; "Empty the slot" clears it); the battle's Abilities sub-menu follows. `Page Equipment` (`EquipmentView`): the six slots, the bag's items that fit the chosen one ("Take off" first), the stats now » with the focused choice (gold better, red worse, `BattleData::StatsWith`); Enter wears it, what was worn goes back to the bag, HP and MP are capped at any lower maximum |
