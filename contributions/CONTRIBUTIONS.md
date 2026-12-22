# Community contribution log

This dataset is compiled and corrected by the people who use IRONBUILT. This file is the record of
that: every **data suggestion** from the community, who raised it, and what came of it.

It is deliberately an honest record, not a marketing one. Suggestions that were investigated and
**not** applied are listed alongside those that were, with the reason. A log that only showed
accepted reports would not be a record of what the community contributed.

**How entries get here:** a player files a data suggestion (in-app **Report Bug** → a *Game data*
category, or an issue/PR). It is verified against a source. If it holds up, the dataset is changed
and the entry is appended here with the commit that carried it. See
[`CONTRIBUTING.md`](../CONTRIBUTING.md).

**Credit and privacy:** contributors are credited by the **opt-in** *Credit name* they supply, or as
*anonymous* if they leave it blank. Reporter email addresses are used only to reply and are **never
published here**. Entries below predate the credit-name field, so they are recorded as anonymous.

A machine-readable copy of this log lives in [`log.jsonl`](log.jsonl).

---

## 2026-07

| Reported | Contributor | Area | Suggestion | Outcome |
| --- | --- | --- | --- | --- |
| 2026-07-24 | anonymous | Tyranids · Trygon (Trygon Prime) | Trygon Prime enhancement's WS/Strength buff not shown on the datasheet | **Applied.** The desc had been reworded and dropped 'characteristics', so the stat-mod parser skipped it. Restored the official pack wording; verified +1 S / WS improved by 1 now applies. (`5c4222c`) |
| 2026-07-24 | anonymous | Tyranids · Harridan | Movement wrong + missing Hover | **Applied.** Move was '20+"' (a dead 10e Aircraft convention); corrected to 14" and added Hover. Verified vs Wahapedia 11e / 40k.app. (`5c4222c`) |
| 2026-07-24 | Duck Man | Adeptus Custodes · army rule | Orks/Custodes army rules look like 10e rules | **Applied (Custodes).** Our Martial Ka'tah was the 10e *Index* version; replaced with the current Codex/11e per-unit stance rule (Dacatarai [SUSTAINED HITS 1] / Rendax [LETHAL HITS]), verified vs Wahapedia 11e + the 11e faction pack. **Orks:** no change — WAAAGH! is unchanged 10e→11e and already matches. (`fdfc770`) |
| 2026-07-24 | anonymous | Adeptus Astartes · Wulfen | Wulfen stat line is entirely missing (M/Sv/OC/etc. blank) | **Applied.** The 11e datasheet had an empty stat block; filled in M 9", T 6, Sv 4+, W 2, Ld 7+, OC 0. Verified against Wahapedia 11e. (`0e2c76a`) |
| 2026-07-24 | anonymous | Imperial Knights · Canis Rex | Missing the VEHICLE keyword | **Applied.** Added VEHICLE plus the other missing keywords (WALKER, TITANIC, TOWERING, QUESTORIS). Verified against Wahapedia 11e. (`0e2c76a`) |
| 2026-07-15 | anonymous | Aeldari · Shining Spears | Shining Spears show an *Aspect Shrine Token* ability they should not have | **Applied.** Verified against the 11e Aeldari faction pack and the library source: both list exactly seven Aspect Warrior squads for that ability, and Shining Spears is in neither. Removed. (`a6a5a58`) |
| 2026-07-15 | anonymous | Adeptus Mechanicus · Belisarius Cawl | *Canticles of the Omnissiah* is missing its rules text | **Applied.** The 11e clone had kept only the pointer paragraph and dropped the section it points at. Restored all three canticles from source. (`c1add22`) |
| 2026-07-15 | anonymous | Adeptus Mechanicus · Cybernetica Datasmith | Cannot attach a Datasmith to a Kastelan Robots unit that already has one | **Applied.** Its rule explicitly permits stacking; a missing space in the source text (`havealready`) stopped the clause parsing. Data typo fixed and the parser taught the "one or more other X models" shape. (`a6a5a58`) |
| 2026-07-15 | anonymous | Adeptus Mechanicus · Cohort Cybernetica | Four errors in how the Doctrina Imperatives and *Auto-Divinatory Targeting* are modelled | **Applied — all four correct.** Doctrines change a *characteristic* (BS/WS), not the hit roll, so they now stack with the [HEAVY] Protector grants; Conqueror's AP bonus applies to shooting as well as melee; Auto-Divinatory now sets BS to 3+. Cawl's re-roll aura added. (`58f28cf`) |
| 2026-07-15 | anonymous | Orks · Kommandos | *Slippery Git* should let its bearer lead Kommandos | **Applied.** The unlock is not in the enhancement's rules text; it is the Munitorum Field Manual's `LEADER: KOMMANDOS` line. Prompted a full MFM audit that found five further missing leader unlocks. (`4520e45`, `4735533`) |
| 2026-07-15 | anonymous | Necrons · Imotekh the Stormlord | A weapon with both a melee and a ranged profile is stacked into one entry | **Investigated — not a dataset error.** The export is correct (two entries, A3 ranged / A4 melee); the merge happens in a third-party table mod. The report did surface a genuine double-count elsewhere in the app, which was fixed. (`fba2cc3`) |
| 2026-07-15 | anonymous | Orks · Boyz | Two leaders on a 20-Boy mob does not work for Bigboss + Weirdboy | **Investigated — correctly refused.** The Boyz *Bodyguard* rule requires one of the two to be a WARBOSS, and Bigboss has no WARBOSS keyword. The report did expose a real bug next to it: the "Starting Strength of 20" gate was ignored entirely, so a 10-model mob wrongly accepted two leaders. Fixed. (`a6a5a58`) |
| 2026-07-15 | anonymous | Leagues of Votann · Einhyr Champion | No 4++ save when taking the Teleport crest | **Investigated — no change.** The 4++ comes from the *Weavefield* crest; Teleport grants Deep Strike instead, and the two are mutually exclusive. Data matches source. |
| 2026-07-15 | anonymous | Leagues of Votann · Brôkhyr | Hearthfyre Arsenal enhancements missing for the Brôkhyr | **Investigated — no change.** Three of the four are gated to *Memnyr Strategist* in the source data, which the app reflects; Graviton Vault is ungated and is offered. Re-open with a source if the printed rules differ. |

---

### Summary

| | |
| --- | --- |
| Data suggestions received | 9 |
| Applied to the dataset | 5 |
| Investigated, no change warranted | 4 |
| Distinct dataset corrections shipped | 5 |

Four of the nine were closed without a change, and two of those still uncovered real defects
elsewhere. Both outcomes are contributions.

## 2026-10-31 — Imperial Agents: Watch Captain Artemis (dev feed)

Anonymous community report: Iron Daily displayed the older melee Strength 5 profile. The supplied current datasheet screenshot and the 11th-edition Imperial Agents reference agree on T5, melee S6, Hellfire A3, 75 points, Sustained Hits 1 and a three-wound return. Corrected those fields only; retained the Agents identity and all other units. Source correction: [354fb0f5](https://github.com/IRONBUILT-LLC/ironbuilt/commit/354fb0f5). Reference: https://wahapedia.ru/wh40k11ed/factions/imperial-agents/Watch-Captain-Artemis. No change to played Daily rounds.

- 2026-11-01 — Anonymous community reporter: Agents shared Deathwatch/Grey Knights profile audit, Corvus weapons/default equipment. Reviewed source and exceptions: [app audit](https://github.com/IRONBUILT-LLC/ironbuilt/blob/6a99b0c5/docs/agents-marine-parity-20261101.md). Dev only; points, faction-specific rules and Legends preserved.

## 2026-11-05 — reviewed production data corrections

- Anonymous community reporter: A replacement for two weapons must remove both. Release of the reviewed offWith corrections from BSData wh40k-11e; app source dbabd6be and its regression test.
- Anonymous community reporter: Exaction Squad shows a Feel No Pain rule it does not have. Release of the correction verified against Wahapedia 11e and BSData wh40k-11e bf57faf; app source e42e5f2e. The medi-kit returns models and grants no Feel No Pain.
- Anonymous community reporter: E-COG model profiles must use one wound. Release of the reviewed explicit W1 plasma torch and manipulator-arm profiles; app source ccf56555, already ported to production source in b9baba80.

- 2026-11-16 — Anonymous community report: Monstrous Nemesis enhancement markup joined Monster/or and Vehicle/unit. Restored the two spaces in maintained 10e/11e source and bundles; no rule or points change. Source correction: IRONBUILT app a4a06d42.

## 2026-11-17 - Age of Sigmar October reconciliation (Dev only)

Anonymous community request: align existing AoS builder data with the official October 28, 2026 Battle Profiles and Rules Updates. Corrected 17 point entries across 14 unit types, selected champion/keyword/Ogor references, current Handbook labelling, and Mancrusher-led regiments for Matriarch's Mob/Stomper Tribe. [Data correction f4ae5f2](https://github.com/IRONBUILT-LLC/ironbuilt-data/commit/f4ae5f2943341a79475933f7955bdd928a414b9c); exact official URLs, hashes, pages and limits are in `datasets/aos-4.audit.json`. The pinned BSData baseline remains 6909c140; this is an explicit official-source overlay. Khazalite Holds, absent White Dwarf additions, full legality and play tools are not claimed. Production unchanged.

## 2026-11-30 - Ciaphas Cain Leader attachments (Dev only)

Anonymous community report: the Leader badge did not expose attachment options. Added the five 11e bodyguards documented by [Wahapedia Legends](https://wahapedia.ru/wh40k11ed/factions/astra-militarum/Ciaphas-Cain) and corroborated by New Recruit 11e. The official v1.3 card lists Leader without targets. Rules and points elsewhere are unchanged. [Data correction](https://github.com/IRONBUILT-LLC/ironbuilt-data/commit/894ae96152809b37b2e9921131da5ac91a3b7c2b).

## 2026-12-12 — reviewed 11e Codex roster corrections (Dev only)

- Community reports: restore Damned Legionnaires' Aid Unlooked For (the submitted official-app datasheet shows the restriction; [Games Workshop describes Upgrades as Enhancements](https://www.warhammer-community.com/en-gb/articles/3igubyxf/warhammer-tv-goes-to-armageddon-with-three-new-episodes/)). The app enforces this separately.
- Decimus Kill Team: restore the model-specific Tacticus/Gravis assignments documented in the [Deathwatch faction pack, pp. 26–27](https://assets.warhammer-community.com/eng_08-06_warhammer40000_faction_pack_deathwatch-z0ebavrfze-muhcibnets.pdf#page=26). The submitted app screenshot corroborates current Immovable Conquerors eligibility. A Gravis Veteran is mandatory in both legal sizes; expose both aggregate unit keywords without copying one model's tags to another. Sergeant stats unchanged pending current official confirmation.
- Iron Priest: widen only the Gift of the Iron Wolf target to Adeptus Astartes Vehicle. [Games Workshop's December preview](https://www.warhammer-community.com/en-gb/articles/xtb6voup/warhammer-40000-december-update-forces-of-the-imperium/) describes the general Chapter-target widening; the [current 11e reference](https://www.wahapedia.ru/wh40k11ed/factions/space-wolves/Iron-Priest) corroborates the specific Gift change. Timing/effects and unrelated abilities unchanged.

[Data correction](https://github.com/IRONBUILT-LLC/ironbuilt-data/commit/7f60935dfc7c49ae3db218fa9cf06e0f3c11dcc7). No change to points, Legends, historical/legacy sheets, or other manifest entries. No production release from this Dev correction.

## 2026-12-14 — Legends Leviathan Dreadnought (Dev only)

Community report: the hunter-killer missile option did not show the full set of three. The [Games Workshop Legends datasheet](https://assets.warhammer-community.com/eng_08-06_warhammer40000_faction_pack_space-marines-nd2ezs5yzn-wxe2nf2ckk.pdf#page=165) confirms three missiles. The existing toggle and stored selection are unchanged; the selected bundle now yields three One Shot profiles in the roster readout. No points or other datasheets changed.

## 2026-12-14 — Reviewed 11e datasheets and Centurion Legends (Dev only)

Scoped to Castellan chainsword Strength, Blood Angels Chaplain with Jump Pack as a separate supplement entry, Berehk's revised Heroic Intervention exception, Sydonian Skatros' Achillan Eye and the Centurion Devastator Squad's already-priced Twin Lascannon choice. Verified against the December official update or matching current 11e references; no other profiles, archived editions, or production data changed.

- 2026-12-14 — Vanguard Veteran Squad with Jump Packs (Codex, Dev only): individual pistol and Combat Shield selection no longer changes the whole squad. Specialist plasma caps and the separate Legends entry are unchanged. [Current 11e reference](https://wahapedia.ru/wh40k11ed/factions/space-marines/Vanguard-Veteran-Squad-with-Jump-Packs).

- 2026-12-14 — Orks (Dev only): [Games Workshop's current Orks rules table](https://40k-rules.warhammer-community.com/en/orks) lists Lootas for Mek as Support and both Big Mek profiles as Leaders. Added only those three missing attachment targets; Lootas' existing Legends status and Wreckas detachment rules were not changed.

- 2026-12-14 — Deathwatch: [current 11e Wahapedia Decimus card](https://wahapedia.ru/wh40k11ed/factions/space-marines/Decimus-Kill-Team). Match the Codex Kill Team Sergeant's M 6″, T 5, W 2. Gravis Veteran, equipment, keywords, and older rules variants are unchanged.

## 2026-12-19

Anonymous · T’au Empire · Tiger Shark and AX-1-0 Tiger Shark: **Applied on Dev.** Move and Objective Control now show dashes, matching the official T’au Empire faction pack (pp. 13 and 15). (`8c09451a`)

## 2026-12-20

Anonymous · Deathwatch · Talonstrike Kill Team: **Applied on Dev.** Unit-targeted Gravis stratagems are shown because the squad contains Gravis models. The Sergeant and ordinary Intercessors remain Tacticus. See the [11e datasheet](https://wahapedia.ru/wh40k11ed/factions/space-marines/Talonstrike-Kill-Team) and [mixed keywords rule 02.05.01](https://wahapedia.ru/wh40k11ed/the-rules/rules-appendix/). (`8224354c`)

Anonymous · Death Guard · Gellerpox Infected and Mutoid Vermin: **Applied on Dev as archived options.** The 11e profiles and points use the source Chaos Space Marines sheets; Death Guard use follows the older Legends conversion for agreed casual games, not current official eligibility. (`655f2f5c`)

## 2026-12-22

Anonymous · Necrons · Cursed Circlet: **Applied on Dev.** The trigger requires the bearer's unit to lose a model to that enemy's shooting attacks. [Official December faction pack, p. 9](https://assets.warhammer-community.com/eng_09-12_warhammer_40000_faction_pack_necrons-pkiznjz5rf-w2rh5jkc5r.pdf#page=9). (`e7d3c27a`)

OutbackSlayhouse · Chaos Knights · Knight Desecrator: **Applied on Dev.** Obsessive Ruthlessness is no longer limited to ranged attacks. [Official December faction pack](https://assets.warhammer-community.com/eng_09-12_warhammer_40000_faction_pack_chaos_knights-bhrr78q4tc-a8ipwgohad.pdf). (`e7d3c27a`)
