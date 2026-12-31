# Legendary Merchant

## Concept

Provide a reputation-gated merchant who makes rare, faction, boss, and event equipment purchasable without repetitive target farming.

## Sales Points

- Converts luck-heavy rare-item grinding into a money-and-reputation progression path.
- Offers a broad late-game catalog in one discoverable location.
- Keeps powerful items expensive and gated rather than giving them away.

## Intended Player Experience

Players meet an exceptional retired hunter near the Conductor, build a reputation with the hunter through trade and quests, and gradually unlock hard-to-find equipment. The merchant should reduce meaningless repetition without erasing progression.

## Gameplay / Functional Loop

1. Find the merchant outside the bunker near the Conductor.
2. Raise the merchant's own reputation, from 0, by trading with him, finishing quests, or bringing him stacks of blue cigarettes, a job that can be repeated without limit.
3. Spend rubles on increasingly rare items as reputation gates are met.
4. Use the catalog as an alternative to repeated boss or faction farming.

## Core Features

- Custom merchant NPC, dialogue, sprite, and trader inventory.
- Large catalog of keys, armor, backpacks, ammunition, weapons, magazines, attachments, and grenades.
- Reputation requirements per item and selected value adjustments.
- The merchant can put out Green Army or Crimson Corporation exclusives through dialogue, so joining one side does not lock out the other side's gear.

## Core Invariants

- The merchant provides an alternate acquisition route for rare items, not free access.
- Stronger and rarer items remain meaningfully gated by price and reputation.
- The merchant remains accessible near the Conductor, outside the bunker interior.
- Ordinary vanilla progression remains useful because every finished quest also raises the merchant's reputation.
- Catalog changes are balance/content decisions; accidental omissions or stale IDs are not product requirements.

## Balance and Progression

The historical promise is “more reasonable and balanced prices,” not universally cheap items. Current reputation gates range from zero for a basic consumable to 1,000 for exceptional items. Several event-item base values are deliberately adjusted. The 2026-12-31 overhaul replaced the published gates with a 0 to 1,000 scale of the merchant's own reputation, set by each item's role and performance. Stock quantities are unchanged.

## Current Implementation Summary

The mod creates an NPC, copies the vanilla Barman NPC data, applies a custom sprite and dialogue, creates `LM_trader` in a faction of its own, populates its stock, and spawns `LM` from the `enter_hub` hook. See [docs/implementation.md](docs/implementation.md).

## Known Limitations

- The game's reputation screen lists only its own factions, so the merchant's reputation is shown through his dialogue.
- The catalog requires manual maintenance as vanilla content changes.
- Public reports include the mod not appearing, inability to interact, and a cross-mod `s_numbers` sprite error; causes are not fully established.

## In-game language support

The merchant, stock labels, dialogue, reputation tiers and repeatable cigarette job use the game language. After changing languages, reload the mods or restart the game to rebuild the registered dialogue and NPC names. Faction IDs and saved reputation stay unchanged. API 5 loads the 14 catalogs in [mod/lang](mod/lang), with English fallback. Version 2.0.2 includes these translations. The catalogs passed static checks and the maintainer confirmed in-game localization on ZERO Sievert 1.5.2.

## Compatibility

The merchant holds 156 items plus 75 Green Army and 72 Crimson exclusives. All IDs exist in Steam build `27653889` (Game 1.5.2). Earlier static inspection confirmed the original 133 catalog item IDs in Game 1.4.6, Mod API 3, Steam build `26249078`. The three traders now share the merchant's own reputation. `NpcCopy` alone creates the merchant, as Mod API 3 requires; an earlier added `NpcCreate` call was a regression and has been removed. A user reported success on ZERO Sievert 1.2.70, but that is not a maintainer Windows runtime verification. See [docs/compatibility.md](docs/compatibility.md).

## Current Milestone

**Compatibility Restoration** — restore the intended published behavior on the current ZERO Sievert version before redesigning or expanding features.

## Future Direction

- **Compatibility Hardening:** verify loading, interaction, spawn behavior, reputation gates, catalog entries, and mixed-mod load orders on Windows.
- **Feature Evolution:** expanded quests and new catalog items remain possible future ideas, not current requirements.

## Steam Workshop

- Workshop ID: `3472098846`
- [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3472098846)
- [Immutable Workshop snapshot](docs/reference/workshop/2026-10-06/metadata.md)
- [Workshop documentation index](WORKSHOP.md)
