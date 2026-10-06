# Current Implementation

This describes the compatibility-restored implementation in `mod/`. The immutable Workshop snapshot records the previously published payload.

## Important Source Files

- `mod/init.script`: loads sub-scripts and spawns the merchant on `enter_hub`.
- `mod/scripts/npcs.script`: speaker, dialogue, quest attachment, created/copied NPC, sprite, and Loner-linked trader setup.
- `mod/scripts/trades.script`: stock, reputation gates, quantities, and selected global item-value changes.
- `mod/scripts/quests.script`: currently a placeholder (`--none`).
- `mod/npcs/s_hunter_cyclops_idle.png`: custom idle sprite.
- `mod/meta.ini`: published version `v1.1.0`; it does not contain a Workshop ID.

## Important Flows and Event Hooks

1. Initialization executes NPC, trade, and quest scripts.
2. `npcs.script` creates `LM_speaker`, dialogue choices, `q1`, NPC `LM`, and trader `LM_trader`.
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

No custom file-backed state is used. Quest and reputation persistence rely on vanilla systems.

## Vanilla Dependencies

- NPC/template: `barman`
- Quest target and map: `wolf`, `map_FOREST`
- Every item ID listed in `trades.script`
- NPC, speaker, trader, quest, faction, sprite, item-value, and `enter_hub` APIs

All referenced vanilla item IDs were found in the captured current static game data on 2026-10-06.

## Custom IDs

- NPC: `LM`
- Speaker: `LM_speaker`
- Trader: `LM_trader`
- Quest: `q1`
- Sprite: `s_hunter_cyclops_idle`

## Cross-Mod Collision Surfaces

- Short/generic IDs, especially `LM` and `q1`, can collide globally.
- The `enter_hub` hook shares an event surface with other mods.
- `ItemSetPriceValue` changes global values for `armor_natale`, `armor_killa_2`, `backpack_santa`, `grenade_christmas`, and `santa_ak`.
- Other mods may modify the same vanilla items, trader systems, Barman template, or hub area.

## Legacy / Workaround Mechanisms

- `NpcCreate("LM")` precedes the documented `NpcCopy("LM", "barman")` sequence; the copy supplies vanilla NPC behavior but not the separately created trader configuration.
- `TraderSetMoney("LM_trader", true)` retains the published value because the current API documentation describes a `Real` amount but also uses `true` in its official example; the runtime coercion is unresolved.
- The Workshop troubleshooting advice recommends Steam file verification or reinstall for missing/corrupt files; that advice is historical, not a proven code fix.

## Known Implementation Debt

- `quests.script` is empty while quest `q1` is embedded in `npcs.script`.
- `q1` is generic and its text/rewards are not explicitly configured here.
- Repeated hub entry relies on engine spawn semantics; duplicate handling is not explicit.
- The `meta.ini` file omits `workshop_id` despite being the published payload.
- Catalog maintenance is manual and tightly coupled to vanilla IDs.
