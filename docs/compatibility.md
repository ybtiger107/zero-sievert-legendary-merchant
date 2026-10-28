# Compatibility Audit

Static audit snapshot: 2026-10-06, re-audited 2026-10-28. No maintainer Windows runtime result is claimed.

## Game Baseline

- Last statically inspected build: `25269476` (`_game-baseline/steamapps/appmanifest_1782120.acf`, installed 2026-10-06).
- The enemy AI rewrite (2026-10-16) and its follow-up (2026-10-27, NPC weapon handling, looting, and overlay/Workshop upload fixes) were released after that baseline and have not been inspected locally. Copied-Barman NPC behavior under the new AI is unknown.

## Verified Compatible (Static)

- Before restoration, repository `mod/` matched the captured installed Workshop payload; the immutable snapshot preserves that evidence.
- All vanilla IDs referenced by the current trade catalog are present in captured current game data.
- Core dependencies `barman` and `armor_loner_cyclops` are present.
- Steam hosted the `v1.1.0` payload and its public description/catalog at capture time.
- The current API defines `TraderAddItem` faction levels against the trader's faction, and the current faction identifier is `Loners`.
- `TraderCreate` defaults to faction `All Friend`; copying `barman` copies NPC data, not the separately created trader.

## Compatibility Restoration Changes

- Added the documented `NpcCreate` step before copying `barman`.
- Assigned `LM_trader` to `Loners`, restoring the intended reputation model for all existing gates without changing quantities or thresholds.
- Removed orphaned `q1`; it had no name, description, reward, trade requirement, or reference outside its speaker attachment.

## Suspicious / Needs Investigation

- The published `meta.ini` lacked `workshop_id`; multiple historical users reported the mod not appearing in the mod list. No causal link is established.
- Users reported inability to interact; the Workshop advises file verification, but causality is unproven.
- A reported `s_numbers` sprite crash was attributed by the author to another mod, likely Floating Damage; reproduce the exact load order.
- `TraderSetMoney("LM_trader", true)` is retained from the published payload. The API describes `money` as a `Real` amount while its official example also passes `true`; coercion and actual purchasing capacity require runtime verification.
- Generic custom IDs and global vanilla price mutations create collision risk. Existing published IDs remain unchanged because current documentation does not establish that renaming them is persistence-safe.
- Spawning on every `enter_hub` event has no explicit duplicate guard.

## Windows Runtime Test Required

- Workshop discovery and local discovery on a clean current installation.
- Merchant spawn position, single-instance behavior, interaction, sprite, dialogue, trade pages, trader money, Loner reputation gain, and every reputation gate.
- Save/load behavior, including saves that had accepted the removed orphan quest.
- Every catalog category, especially content added after release and the AA-12 drum magazine.
- Clean load plus combinations with Floating Damage and other trader/NPC mods.

## Cross-Mod Compatibility Risks

- Global IDs: `LM`, `LM_speaker`, `LM_trader`.
- Shared `enter_hub` hook and hub coordinates.
- Global price changes to five vanilla items.
- Copied Barman behavior and shared vanilla catalog IDs.

## Content / Update Debt

- Review requests for new medkits, boss weapons, grenades, ammunition, magazines, flashlight, and ghillie equipment as feature decisions—not compatibility fixes.
- Reconcile the Workshop claim of an AA-12 drum magazine with the exact current catalog entry and in-game label.
- Record the tested ZERO Sievert build after Windows validation.

## External Runtime Evidence

A user comment dated 2026-06-04 PDT reported the mod working on ZERO Sievert 1.2.70. This is useful evidence but not a controlled maintainer test.

## 2026-10-28 Audit Findings

| ID | Severity | Location | Finding | Origin | Status |
| --- | --- | --- | --- | --- | --- |
| LM-1 | P2 | `mod/meta.ini` | `workshop_id` was missing. The official "Updating Workshop Mods" page requires it to update an existing item, so the next upload could have created a duplicate Workshop item. | Published | Fixed (`workshop_id=3472098846`, CRLF preserved) |
| LM-2 | P2 | `mod/scripts/npcs.script:18` | The restoration enabled `NpcCreate("LM")`, which the author had commented out in the published payload. It matches the documented sequence, but the author's reason for disabling it is unknown. | Restoration | Open: verify interaction and trading (issue #1) |
| LM-3 | P2 | `mod/init.script:12-16` | `NpcSpawn` runs on every `enter_hub` (new game, load, raid return) with no duplicate guard. A new Hub room probably prevents duplicates, but this is unverified. | Published | Open: issue #1 |
| LM-4 | P2 | NPC template `barman` | The copied NPC's behavior under the October AI rewrite is untested. | External change | Open: issue #1 |
| LM-5 | P3 | `mod/scripts/npcs.script:30` | `TraderSetMoney(..., true)` passes a Boolean where the documentation specifies a Real (its example also passes `true`). | Published | Open: runtime check |
| LM-6 | P3 | `mod/scripts/trades.script` | 133 unique `TraderAddItem` entries and 5 value overrides; all IDs exist in build `25269476`. Quantities and gates are byte-identical to the Workshop payload. | — | Verified statically |

Release readiness: not ready. Issue #1 must pass on the current Windows build first.
