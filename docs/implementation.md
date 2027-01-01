# Current Implementation

This describes the compatibility-restored implementation in `mod/`. The immutable Workshop snapshot records the previously published payload.

## Important Source Files

- `mod/init.script`: loads sub-scripts and spawns the merchant on `enter_hub`.
- `mod/scripts/npcs.script`: speaker, dialogue, created/copied NPC, sprite, and Loner-linked trader setup.
- `mod/scripts/trades.script`: stock, reputation gates, quantities, and selected global item-value changes.
- `mod/scripts/quests.script`: currently a placeholder (`--none`).
- `mod/npcs/s_hunter_cyclops_idle.png`: custom idle sprite.
- `mod/meta.ini`: version `v2.0.1`; the published payload before it was `v2.0.0`. `workshop_id=3472098846` was added on 2026-10-28; the published payload lacked it.

## Important Flows and Event Hooks

1. Initialization executes NPC, trade, and quest scripts.
2. `npcs.script` creates `LM_speaker`, dialogue choices, NPC `LM`, and trader `LM_trader`.
3. `trades.script` adds the catalog and mutates selected vanilla item values.
4. On `enter_hub`, `LM` is spawned at `(720, 1290)` and assigned the speaker and trader.
5. `LM_trader` is assigned to `Loners`; the fourth `TraderAddItem` argument gates stock by the player's relationship with that trader faction.

## Intent / Invariant Mapping

| Intent or invariant | Implementation mechanism |
| --- | --- |
| Alternate rare-item acquisition | Large `TraderAddItem` catalog |
| Meaningful gating | Per-item reputation arguments plus vanilla trading economy |
| Location near Conductor | `NpcSpawn("LM", 720, 1290)` on `enter_hub` |
| Loner-linked progression | `TraderSetFaction("LM_trader", "Loners")` makes item gates use Loner relationship |
| Distinct character | Custom speaker, name, questions, and sprite |

## State and Persistence

No custom file-backed state is used. Reputation persistence relies on the vanilla faction system.

## Vanilla Dependencies

- NPC/template: `barman`
- Every item ID listed in `trades.script`
- NPC, speaker, trader, faction, sprite, item-value, and `enter_hub` APIs

All referenced vanilla item IDs were found in the captured current static game data on 2026-10-06.

## Custom IDs

- NPC: `LM`
- Speaker: `LM_speaker`
- Trader: `LM_trader`
- Sprite: `s_hunter_cyclops_idle`

## Cross-Mod Collision Surfaces

- Short/generic IDs, especially `LM`, can collide globally.
- The `enter_hub` hook shares an event surface with other mods.
- `ItemSetPriceValue` changes global values for `armor_natale`, `armor_killa_2`, `backpack_santa`, `grenade_christmas`, and `santa_ak`.
- Other mods may modify the same vanilla items, trader systems, Barman template, or hub area.

## Legacy / Workaround Mechanisms

- `NpcCopy("LM", "barman")` creates `LM` from the Barman definition. Mod API 3 requires the destination ID to be new, so `NpcCreate("LM")` must not precede it. The published payload had that call commented out; restoring it in `d61cd53` was a regression, removed on 2026-10-28. The copy resets the speaker to `no_speaker` and does not include the separately created trader, so the speaker and trader are assigned afterwards.
- `TraderSetMoney("LM_trader", true)` retains the published value because the current API documentation describes a `Real` amount but also uses `true` in its official example; the runtime coercion is unresolved.
- The Workshop troubleshooting advice recommends Steam file verification or reinstall for missing/corrupt files; that advice is historical, not a proven code fix.

## Known Implementation Debt

- `quests.script` remains an empty placeholder.
- Repeated hub entry relies on engine spawn semantics; duplicate handling is not explicit.
- Catalog maintenance is manual and tightly coupled to vanilla IDs.

## Catalog Selection (2026-12-31, Game 1.5.2)

Rule: add combat gear from game updates only when no vanilla trader sells it and it otherwise needs repeated boss, hostile-faction, event, or airdrop farming. Consumables, luxury trade goods, books, quest items, and gear already sold by vanilla traders stay out. Gates follow comparable existing entries. Vanilla prices are unchanged.

| Reputation | Added items |
| --- | --- |
| 600 | `grenade_chemical` |
| 700 | `armor_ghillie`, `mod_silencer_762x51_ghillie`, `ammo_12x70_buckshot_ap`, `ammo_545x39_bp` |
| 800 | `ppsh_41_rot`, `hunt12` |
| 850 | `armor_rotking` |
| 900 | `armor_horizon`, `armor_boss_condo`, `val_heavy`, `mod_val_heavy_handguard_tactical`, `mod_m1a_handguard_ghillie` |
| 950 | `fn2000`, `ak_74_voss`, and the FN2000 stocks (`skeleton`, `tan`, `exo`) and handguards (`heatsink`, `emitter`, `tactical`) |
| 1000 | `armor_horizon_boss`, `nw_krampus_gift` |

Official patch notes date most of these to the Armoury (2025-09), Rotking (2025-11), Phantom (2026-06), and Nuclear Winter (2026-12) updates. The Dvornik items (`hunt12`, `armor_boss_condo`) are not named in the notes; treating them as recent additions is an inference. Static checks only; the new entries have not been runtime-tested.

## Trader Overhaul (2026-12-31, Game 1.5.2)

- The player sees one merchant. `scripts/faction_stock.script` defines `LM_green` and `LM_crimson`, copies of `LM` with their own speaker and Loner-linked trader. All three spawn on `enter_hub`; the two not on show wait at (1050, 1400) and (1090, 1400), inside the solid block east of the tracks. Picking a stock in conversation swaps which one stands at (720, 1290) by setting the instances' positions. Since 2.0.3: `NpcTeleport` and `NpcKeepActive` work on the co-op host only, so guests could not switch stock. Hub NPCs that talk are separate on every machine and not synced (`__coop_hubnpc_synced` in the game code), so each player has their own choice. The waiting spots are within 480 x 270 pixels of the merchant, so they are awake while the player stands there without `NpcKeepActive`. The conversation closes, so the player talks again to trade.
- This needs Mod API 5. It uses documented functions plus mod-named variables on the NPC instances. An earlier version used two visible smugglers.
- Stock rule: items only that faction's trader sells and `LM` does not. Left out: quest items, consumables, and attachments worth less than 2,000 (factory parts).
- The gates in this section were replaced by the scale below.

### Shop page capacity

The engine lays out each trader page on a grid 8 cells wide and 11 high, first fit in script order, and silently drops items that do not fit. A simulation using the game's sprite sizes reproduced all 133 saved item positions exactly. It showed that the previous commit's `ak_74_voss` did not fit; rifles are now ordered so that all ten do. The `LM` rifle page is full (80 of 88 cells, no room for another rifle). Re-check capacity whenever stock is added.

Static checks and the layout simulation pass. NPC appearance, positions, dialogue, and trading are not runtime-tested.

## Own Reputation and Gate Scale (2026-12-31, Game 1.5.2)

`scripts/reputation.script` creates the faction `Legendary Merchant` on `enter_hub`; all three stocks belong to it. It must not be created while scripts load: mods load at the main menu, where no faction exists yet.

- Starts at 0 in every save, also in saves that used Loner gates before. The value is stored per save slot in FileData (`lm_3472098846_reputation`) and put into the faction on `enter_hub`.
- Raised by buying (base value x 0.0003), selling (base value x 0.000075) and completed quests: +10 for a daily quest (IDs `daily_quest_0` to `daily_quest_14`), +5 for any other. About 3.3 million roubles of purchases, or 100 daily quests, reach 1,000.
- The engine uses the NPC's faction, not the trader's, for two things: trade reputation goes to the faction in the NPC definition, and shop locks compare against the faction of the NPC instance. The definition is `All Friend`, so trades no longer raise Loner reputation and a standing of 0 cannot make him hostile. The instance switches to `Legendary Merchant` only while his shop is open. This sets the undocumented instance variable `faction`.
- The game's reputation screen has a fixed faction list, so the merchant's greeting shows the value.

Gates (304 items) follow role and performance, not vanilla trader levels:

| Role | Measure |
| --- | --- |
| Ammunition | Penetration: (pen - 25) x 20. Late gates for chemical 7.62x25, AP buckshot, Horizon 5.45, .50 BMG |
| Weapons | Damage rate, best round's penetration, magazine, recoil, within pistol/SMG, shotgun, rifle and marksman groups |
| Armor | Class, then pierce resistance, environmental resistance, weight, passive effect |
| Backpacks, headsets | Carry weight and handling, night vision quality |
| Stocks, grips, handguards, barrels, brakes | Ergonomics + recoil reduction + accuracy + damage |
| Magazines | Capacity against the weapon's standard size |
| Suppressors, scopes | Calibre and recoil, magnification |
| Keys, grenades | Value of the area opened, damage and effect |

A part for one or two weapons opens at most 250 above its weapon, and parts of weapons at 700 or more at most 150 below it.

| Reputation | 0-199 | 200-399 | 400-599 | 600-799 | 800-999 | 1000 |
| --- | --- | --- | --- | --- | --- | --- |
| Items | 89 | 94 | 49 | 42 | 25 | 5 |

`mod_pistol_50bmg_handguard` (2.0.4) has no stats but opens two attachment slots on the .50 BMG pistol. In game 1.5.2 it exists only in `w_mod.json`, in no loot list and at no trader. Its gate is 750, the lowest the rule above allows for a part of a 900 weapon.

Static checks only; reputation gain, saving and slot separation are not runtime-tested.

## Conversation and Repeatable Job (2026-12-31, Game 1.5.2)

`scripts/dialogue.script` gives all three stocks the same five choices: `Trade - <stock>`, `Any work for me?`, `Show me other gear.`, questions, `Bye.` The first line names the stock on show.

- Stock choice and jobs open the engine's `PickerOpen` screen. The stock already on show is locked: swapping a merchant with himself would move him out of sight.
- The stock tiles show characters with the crystal backpack. Legendary uses the merchant's own hand-drawn sprite. `npcs/lm_stock_green.png` and `npcs/lm_stock_crimson.png` are composed from the game's `s_ga_cyclops_idle`, `s_cc_cyclops_idle` and `s_item_backpack_end_game_game` the way the engine draws an NPC's backpack: behind the body, one pixel lower on the second frame. `LM_green` and `LM_crimson` use the same two sprites, so the merchant changes suit with the stock.
- The greeting shows a line per reputation tier (0, 200, 600, 1000) and the value. The engine copies greetings to an NPC when it is created, so the script also updates the undocumented instance array `text_hello`.
- After a stack is handed over the jobs screen opens again while another stack can be handed over, with the reputation in its title. Otherwise it stays closed. There is no message window.
- Mods can raise the cigarette stack limit. Until 2.0.2 a stack of more than five was never taken and the job ended with a message; since 2.0.3 any stack is used and the rest is given back.
- The job reads the bag only. The API can change the stash only by rewriting a whole page, which resets the fire mode of guns on it and cuts stacks above the item's limit, so stash cigarettes are left alone on purpose.
- Job: a full stack (5) of `blue_cigarettes` from the bag gives +75, without limit until reputation is full. No vanilla trader sells them; they are rare or epic loot worth 25,000 a stack. Fourteen stacks reach 1,000, against about 3.3 million roubles of purchases.
- It is not a native quest and does not appear in the PDA. The engine records a completed mod quest for good with no way to reset it, and keeps quest offers per NPC ID, so the three stocks could not share one.

Static checks only.
