# Legendary Merchant

## Concept

Provide a reputation-gated merchant who makes rare, faction, boss, and event equipment purchasable without repetitive target farming.

## Sales Points

- Converts luck-heavy rare-item grinding into a money-and-reputation progression path.
- Offers a broad late-game catalog in one discoverable location.
- Keeps powerful items expensive and gated rather than giving them away.

## Intended Player Experience

Players meet an exceptional retired hunter near the Conductor, build Loner reputation through ordinary play and trade, and gradually unlock hard-to-find equipment. The merchant should reduce meaningless repetition without erasing progression.

## Gameplay / Functional Loop

1. Find the merchant outside the bunker near the Conductor.
2. Improve shared Loner reputation through quests, daily quests, and trade.
3. Spend rubles on increasingly rare items as reputation gates are met.
4. Use the catalog as an alternative to repeated boss or faction farming.

## Core Features

- Custom merchant NPC, dialogue, sprite, and trader inventory.
- Large catalog of keys, armor, backpacks, ammunition, weapons, magazines, attachments, and grenades.
- Reputation requirements per item and selected value adjustments.
- Two smugglers beside the merchant who sell Green Army and Crimson Corporation exclusives for Loner reputation, so joining one side does not lock out the other side's gear.

## Core Invariants

- The merchant provides an alternate acquisition route for rare items, not free access.
- Stronger and rarer items remain meaningfully gated by price and reputation.
- The merchant remains accessible near the Conductor, outside the bunker interior.
- Ordinary vanilla progression remains useful because the merchant shares Loner reputation.
- Catalog changes are balance/content decisions; accidental omissions or stale IDs are not product requirements.

## Balance and Progression

The historical promise is “more reasonable and balanced prices,” not universally cheap items. Current reputation gates range from zero for a basic consumable to 1,000 for exceptional items. Several event-item base values are deliberately adjusted. The 2026-12-31 overhaul replaced the published gates: anything a vanilla trader also sells now opens at the reputation that trader asks, and top-tier or boss gear keeps its own late gate. Stock quantities are unchanged.

## Current Implementation Summary

The mod creates an NPC, copies the vanilla Barman NPC data, applies a custom sprite and dialogue, creates a Loner-linked `LM_trader`, populates its stock, and spawns `LM` from the `enter_hub` hook. See [docs/implementation.md](docs/implementation.md).

## Known Limitations

- The independent merchant faction mentioned historically remains unimplemented; Loner reputation is used.
- The catalog requires manual maintenance as vanilla content changes.
- Public reports include the mod not appearing, inability to interact, and a cross-mod `s_numbers` sprite error; causes are not fully established.

## Compatibility

The merchant holds 156 items and the two smugglers 75 (Green Army) and 72 (Crimson). All IDs exist in Steam build `27653889` (Game 1.5.2). Earlier static inspection confirmed the original 133 catalog item IDs in Game 1.4.6, Mod API 3, Steam build `26249078`. The restoration gives the custom trader the documented Loner faction. `NpcCopy` alone creates the merchant, as Mod API 3 requires; an earlier added `NpcCreate` call was a regression and has been removed. A user reported success on ZERO Sievert 1.2.70, but that is not a maintainer Windows runtime verification. See [docs/compatibility.md](docs/compatibility.md).

## Current Milestone

**Compatibility Restoration** — restore the intended published behavior on the current ZERO Sievert version before redesigning or expanding features.

## Future Direction

- **Compatibility Hardening:** verify loading, interaction, spawn behavior, reputation gates, catalog entries, and mixed-mod load orders on Windows.
- **Feature Evolution:** an independent faction, expanded quests, and new catalog items remain possible future ideas, not current requirements.

## Steam Workshop

- Workshop ID: `3472098846`
- [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3472098846)
- [Immutable Workshop snapshot](docs/reference/workshop/2026-10-06/metadata.md)
- [Workshop documentation index](WORKSHOP.md)
