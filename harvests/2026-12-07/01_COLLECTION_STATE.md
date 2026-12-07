# Harvest 2026-12-07 — 01 Collection state

**Harvesting into:** Ka0s WoW Addon Standard **v2.126.0 (2026-12-04)** — `standards/STANDARDS.md:1`, HEAD
`a390e6c` (the merge of `feat/2026-12-04-add-tradecraft`). `bash scripts/check-standard.sh` passes all eight
checks on that HEAD (cr-bytes, gitattributes, citations 2652, sections 32, anti-patterns #1–#131, version-stamps,
links across 46 docs, libka0s-counts 30 majors / 110 files at `LibKa0s v1.128.0`).
**Previous harvest:** `harvests/2026-11-06/`, which harvested into **v2.101.0** and released **v2.102.0**.
Twenty-five minor releases (v2.102.0 through v2.126.0) have landed between the two runs.

**Measured against two versions, on purpose stated once.** The five read-only sweeps ran while the local
checkout was at **v2.125.0** (`e2437dd`, 2026-12-01); `origin/master` was already at v2.126.0, four commits
ahead. The checkout was fast-forwarded before this bundle was written, and every finding that reaches
`02_FINDINGS.md` as *live* was re-checked by grep against the v2.126.0 text of `standards/`. Findings v2.126.0
already discharged are marked **settled-by-date (v2.126.0)**: the TradeCraft roster row, the LibKa0s recount to
thirty majors across one hundred and ten files, `LibKa0s-Recipes-1.0`'s library-stack-§7 row, clients-§11's
`ForeverDB_Full` / `LoadFull()` rule (with anti-pattern #130), and the open-evolutions *ForeverDB beyond the
adapter's first version* entry. Every repo was read from its working tree under
`/mnt/d/Profile/Users/Tushar/Documents/GIT/` and none was written to.

---

## Repos read

**Twenty-four repos.** Twenty-one addons (the twenty that were rostered at v2.125.0 plus Ka0s TradeCraft,
rostered by v2.126.0 at `standards/ADDONS.md:38`); one library, LibKa0s; two documentation-and-tooling repos,
WowAddonStandards and dev-copilot. The addons: AbsorbTracker, AuraMaster, BankLedger, CharacterLedger,
CombatTrail, ConsumableMaster, DropWatcher, ItemSearch, KickCD, LibKa0sSkinTester, LootHistory, MultiMeters,
OutfitterReborn, PanelMaster, PartyFrameEnhanced, PremadeGroupsFilterExtension, PrettyChat, QuickComms,
RangeMaster, TradeCraft, WhatGroup.

"Audit (std)" is the newest `docs/audits/<date>/` bundle and the standard version its `01_CURRENT_STATE.md`
measured. "LibKa0s" is the `Bundles [LibKa0s](…) vX` provenance line in the repo's `CLAUDE.md`; "Kit" the
highest revision `tests/_kit/README.md` names. "Quirks stamp" is the `BEGIN VENDORED` stamp in each quirks
file the repo carries (both catalogs are unchanged since v2.117.0, so every stamp carries today's text).

| Repo | Clients | Newest audit (std) | # audits | Newest review | # reviews | Quirks files (stamp) | LibKa0s | Kit |
|---|---|---|---|---|---|---|---|---|
| AbsorbTracker | Retail · Forever | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 7 | both (v2.124.0) | v1.124.1 | 68 |
| AuraMaster | Retail · Forever | 2026-10-07 (v2.76.1) | 3 | 2026-10-07 | 3 | both (v2.124.0) | v1.124.1 | 68 |
| BankLedger | Retail · Forever | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | both (v2.124.0) | v1.124.1 | 68 |
| CharacterLedger | Forever | 2026-11-28 (v2.122.0) | 2 | 2026-11-28 | 2 | forever (v2.124.0) | v1.124.1 | 68 |
| CombatTrail | Retail · Forever | **never audited** | 0 | 2026-11-10 (generic profile) | 1 | both (v2.124.0) | v1.124.1 | 68 |
| ConsumableMaster | Retail · Forever | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | both (v2.124.0) | v1.124.1 | 68 |
| DropWatcher | Retail · Forever | 2026-11-28 (v2.122.0) | 3 | 2026-11-28-2 | 5 | both (v2.124.0) | v1.124.1 | 68 |
| ItemSearch | Forever | 2026-11-28-2 (v2.122.0) | 2 | 2026-11-28-2 | 2 | forever (v2.124.0) | v1.124.1 | 68 |
| KickCD | Retail · Forever | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | both (v2.124.0) | v1.124.1 | 68 |
| LibKa0sSkinTester | Retail · Forever | **never audited** | 0 | **never reviewed** | 0 | both (v2.124.0) | v1.124.1 | 68 |
| LootHistory | Retail · Forever | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | both (v2.124.0) | **v1.128.0** | **71** |
| MultiMeters | Retail | 2026-10-07 (v2.76.1) | 4 | 2026-10-07 | 3 | midnight (v2.124.0) | v1.124.1 | 68 |
| OutfitterReborn | Retail · Forever | 2026-11-29 (v2.122.0) | 2 | 2026-11-29 | 3 | both (v2.124.0) | v1.124.1 | 68 |
| PanelMaster | Retail · Forever | 2026-10-07 (v2.76.1) | 7 | 2026-10-07 | 6 | both (v2.124.0) | v1.124.1 | 68 |
| PartyFrameEnhanced | Retail · Forever | 2026-10-07 (v2.76.1) | 3 | 2026-10-07 | 2 | both (v2.124.0) | v1.124.1 | 68 |
| PremadeGroupsFilterExtension | Retail | 2026-10-10 (v2.78.0) | 2 | 2026-10-10 | 2 | midnight (v2.124.0) | v1.124.1 | 68 |
| PrettyChat | Retail · Forever | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | both (v2.124.0) | v1.124.1 | 68 |
| QuickComms | Retail · Forever | 2026-10-25 (v2.88.0) | 2 | 2026-11-11 | 2 | both (v2.124.0) | v1.124.1 | 68 |
| RangeMaster | Retail · Forever | 2026-11-18 (v2.113.0) | 1 | 2026-11-18 | 1 | both (v2.124.0) | v1.124.1 | 68 |
| TradeCraft | Forever | 2026-12-07 (**v2.126.0**) | 3 | 2026-12-07 | 3 | forever (v2.126.0) | **v1.127.0** | **70** |
| WhatGroup | Retail | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | midnight (v2.124.0) | v1.124.1 | 68 |
| LibKa0s | library | 2026-10-07 (v2.76.1) | 5 | 2026-11-28 | 6 | — | **v1.128.0** is the newest tag (`d01233d9`, merge `e61a8c7c`, 2026-12-07), kit 71 | — |
| dev-copilot | doc/tooling | 2026-10-07 (v2.76.1) | 1 | 2026-10-07 | 1 | — | — | — |
| WowAddonStandards | doc/tooling | 2026-10-07 (v2.76.1) | 1 | 2026-10-07 | 1 | — | — | — |

Corpus: **97 audit bundles and 86 review bundles** (DpsRace excluded). Ten audits and fifteen reviews are dated
after 2026-11-06, and each was read in full by sweep B (named in `03_EVIDENCE.md`, Part B, header).

**Age of the audit corpus.**
- **Eleven addons, LibKa0s and both documentation-lane repos were last audited at v2.76.1, fifty minor
  releases behind v2.126.0.** The eleven: AbsorbTracker, AuraMaster, BankLedger, ConsumableMaster, KickCD,
  LootHistory, MultiMeters, PanelMaster, PartyFrameEnhanced, PrettyChat, WhatGroup. PremadeGroupsFilterExtension
  was last audited at v2.78.0 and QuickComms at v2.88.0.
- **The skinning series (v2.89.0+), both quirks catalogs, clients-§10/§11 and window chrome have never been
  audited in fifteen of the twenty-one addons:** the eleven above, PremadeGroupsFilterExtension, QuickComms,
  CombatTrail and LibKa0sSkinTester. Only six addons were audited after 2026-11-06: CharacterLedger, DropWatcher,
  ItemSearch, OutfitterReborn, RangeMaster, TradeCraft.
- **CombatTrail and LibKa0sSkinTester have never been audited.** LibKa0sSkinTester has never been reviewed;
  CombatTrail's one review (2026-11-10) ran as `profile=generic` and read neither the WoW overlay nor the standard
  (`CombatTrail/docs/reviews/2026-11-10/01_FINDINGS.md:7,9`).
- A finding below that rests on "no audit filed it" is a finding about the collection as of those dates. B-01
  (fourteen addons carrying an uncancelable timer) is the sharpest example: it arrived with the 2026-10-29
  skinning rollout, after every one of the fourteen was last audited.

**`X-Standard` carries no version, by design** (documentation-§6's three-place reference: 21/21 TOCs read
`## X-Standard: https://github.com/tusharsaxena/WowAddonStandards`, 21/21 README badges unlinked, no CLAUDE.md
names a version), so "how far behind" is read only from the quirks stamp and the newest audit.

**Vendored payload integrity (category 8).** Every addon's `libs/LibKa0s/` and `tests/_kit/` match, byte for
byte, `git archive` of the tag its provenance line names; the only differences sit under `media/icons/` and
`media/sounds/callout/`, and each matches the repo's `LibKa0s icons:` / `LibKa0s sounds:` declaration. Local
modifications: **0 of 21.** Nineteen addons vendor **v1.124.1** (four tags and three kit revisions behind:
everyone except LootHistory at v1.128.0 / kit 71 and TradeCraft at v1.127.0 / kit 70). v1.124.1's secret-compare
fix reached all twenty-one, so no shipped fix is stranded. Every addon wires `test_toc_paths` (21/21, kit ≥ 68).

---

## Roster drift

**Rostered at v2.126.0:** twenty-one addons (the twenty-one listed above), one library (LibKa0s), two
documentation-and-tooling repos (WowAddonStandards, dev-copilot) — `standards/ADDONS.md`.

**On disk:** all twenty-one addon folders, LibKa0s, WowAddonStandards and dev-copilot; also `DpsRace/`,
`Ka0sAddonsCommonTasks/` (deliberately outside the rotation) and unrelated folders.

- **Rostered but absent: none.**
- **On disk but unrostered — TradeCraft, settled-by-date (v2.126.0).** The sweeps found it unrostered in the
  local v2.125.0 checkout although LibKa0s v1.127.0 cut a major and ForeverDB minor 5 for it and
  `LibKa0s/docs/releasing.md:896-897` names it as a consumer (sweep D's D-14). v2.126.0, four commits ahead
  (`30e9b26`, `ddc109b`, merge `a390e6c`), adds its row as the roster's third `Forever` addon. All three
  TradeCraft audits (2026-12-04, 2026-12-04-v0.2.0, 2026-12-07) measured v2.126.0.
- **Retired and excluded — DpsRace.** Retired 2026-11-19 and merged into CombatTrail; the folder is still on
  disk (it still carries the B-01 timer at `DpsRace/core/SkinSetup.lua`), and it is out of every count here.
- **Clients vs quirks files: no drift.** All fifteen `Retail · Forever` addons carry both
  `docs/midnight-quirks.md` and `docs/forever-quirks.md`; the three `Retail` addons (MultiMeters,
  PremadeGroupsFilterExtension, WhatGroup) carry `docs/midnight-quirks.md` alone; the three `Forever` addons
  (CharacterLedger, ItemSearch, TradeCraft) carry `docs/forever-quirks.md` alone and no retired
  `midnight-quirks.md`. Thirty-six quirks files in all, every one with both markers.

---

## The issue store (category 6 input)

Pre-fetched with `gh issue list --json` for twenty-three repos (the twenty-one addons, LibKa0s,
WowAddonStandards): **111 closed `state:will-not-do`** and **106 open `state:triaged`**, 217 in all; no fetch
error. Every refusal made in two or more repos was made at `severity:low`; nothing was declined across repos at
medium or high.

**WowAddonStandards' own open issues (three, incorporated at the owner's request, none commented on or closed):**
- **#30**, *options-ui and open-evolutions still say a PageBanner takes one act* — `state:untriaged`,
  `severity:medium` — <https://github.com/tusharsaxena/WowAddonStandards/issues/30> → P-12 (a). Its secondary
  ask (record the v2.125.0 recount in a version) is settled-by-date by v2.126.0's changelog entry.
- **#11**, *Proposal: a rule for chat an addon sends on the player's behalf* — `state:triaged`, `severity:low` —
  <https://github.com/tusharsaxena/WowAddonStandards/issues/11> → P-03.
- **#10**, *slash-commands-§7: name one-shot third-party registrations among the stand-down survivors* —
  `state:untriaged`, `severity:low` — <https://github.com/tusharsaxena/WowAddonStandards/issues/10> → P-06 (a).

**Sweep status.**
- **LibKa0sSkinTester — never swept by `issue-audit`.** One issue (#1, `state:untriaged`), no done, will-not-do
  or triaged decision: labeled, but with no decision history.
- **OutfitterReborn — no sweep record.** #4 `state:triaged` (critical, a bug) and #1–#3 untriaged; no done or
  will-not-do. Triaged once; never swept.
- **PremadeGroupsFilterExtension** carries done decisions but zero will-not-do and zero triaged.
- No repo is left with no `state:` labels at all (on 2026-11-06 LibKa0sSkinTester and Outfitter had none).

---

## Standard version harvested into

**v2.126.0 (2026-12-04).** Any proposal accepted from `04_PROPOSALS.md` lands in the next release after it;
v2.126.0's changelog entry moves verbatim to the top of `standards/CHANGELOG.md` in the same change
(`05_RIPPLE_PLAN.md`).
