# Harvest 2026-12-07 — 06 Outcome

Fourteen proposals went to the owner on 2026-12-07. **Thirteen were accepted, several with an option chosen, and one
(P-14) was answered "keep as is".** Nothing was deferred or rejected outright. The standard went from **v2.126.0
(2026-12-04)** to **v2.127.0 (2026-12-07)**, a **minor**: P-03, P-06a, P-09b, P-10 and P-11 can make a previously
compliant addon non-compliant. The owner also asked, mid-run, that the three open WowAddonStandards issues join the
batch. #10, #11 and #30 each matched a proposal already drafted (P-06a, P-03, P-12), and all three proposals were accepted.

The working tree was fast-forwarded from v2.125.0 to `origin/master` (v2.126.0, `a390e6c`) before any edit, so the
harvest lands on the live standard. That release had already rostered Ka0s TradeCraft and recounted `LibKa0s`. It
settled the unrostered-TradeCraft drift and sweep D's D-01, D-02, D-09-count and D-14 by date (`03_EVIDENCE.md` header).

## The owner's decisions

| Proposal | Decision | Reading or option chosen |
|---|---|---|
| P-01 — client-quirks (Retail) | **Accepted** | every entry **except Q-R5** (range readers in combat, unmeasured), which goes to the watch list |
| P-02 — forever-quirks (Forever) | **Accepted** | all, Q-F4 included because Q-R2 landed; the new *Classes, specs and spell ranks* section is **appended as §6**, not inserted, so a citation of forever-quirks-§5 keeps its meaning (a change from the 04 draft, made at the interview) |
| P-03 — chat sent as the player | **Accepted** | combat clause **(c)**: refuse a message built from a value that can be secret, while it can be; `InChatMessagingLockdown` alone meets the lockdown clause. Closes WowAddonStandards#11 |
| P-04 — performance-§12 "in combat" | **Accepted** | — |
| P-05 — localization-§1 vs events-frames-taint-§8 | **Accepted** | **Reading A**: §8 yields; a localized line is formatted once at the call site through `L[...]` |
| P-06a — slash-commands-§7 callback registries | **Accepted** | Closes WowAddonStandards#10 |
| P-06b — slash-commands-§7 timer MUST | **Accepted** | **Reading A**: the rule is right; `C_Timer.After` named as the breaking shape, and the 14 `core/SkinSetup.lua` copies are audit debt |
| P-06c — SkinSetup extraction | **Accepted** as an open-evolutions vote | — |
| P-07 — same-day re-run | **Accepted** | a new folder, `<date>-2/`, `-3/`; bundles already written stay frozen |
| P-08 — `docs/superpowers/` | **Accepted** | **Option 1, report once** |
| P-09 — packaging | **Accepted, both parts** | (a) the carve-out widened to its reason; (b) `CLAUDE.md` and `DEPENDENCIES.md` in the template, MUST |
| P-10 — lint template | **Accepted** | — |
| P-11 — `probe` and the probe sheet | **Accepted** | **top-level `probe`** reserved (`debug probe` an alias); **`docs/forever-probes.md` codified** as Tier 2 |
| P-12 — library description | **Accepted, all seven** | the #47 timing sentence included (at adoption, not at the re-vendor). Closes WowAddonStandards#30 |
| P-13 — open-evolutions | **Accepted** | — |
| P-14 — never-cited MUSTs | **Keep as MUSTs** | line-endings-§4, launcher-§4, savedvariables-§5, testing-§15, frame-layering-§2, debug-logging-§13 and options-ui-§23 stay normative: uncited because they work. **The next harvest MUST NOT re-ask on the same evidence**; a citation search that resolves the pre-August global §N.M numbering, or one of the seven failing in a bundle, reopens it |

## The ripple, discharged item by item

Common to the release: `standards/STANDARDS.md` front matter → v2.127.0 (2026-12-07) **applied**; the v2.127.0
changelog entry **applied**; the displaced v2.126.0 entry moved verbatim to the top of `standards/CHANGELOG.md`
**applied** (diffed against HEAD: identical); `EXECUTIVE_SUMMARY.md` current pointer, Tier 2 list and chat-sends bullet
**applied**; `NEW_ADDON_CONTEXT.md` version line and templates **applied**; `README.md` Status **applied**; `CLAUDE.md`
"As of" line and Tier 2 members **applied**; `bash scripts/check-standard.sh` → exit 0, eight checks, 2,722 citations,
`libka0s-counts` ok against `LibKa0s v1.128.0` with every restatement agreeing **applied**. `standards/ADDONS.md` —
no roster change, **not applicable**. Anti-pattern range #1–#131 unchanged and `CLAUDE.md`'s eleven-file list unchanged
(no numbered subsection added to an unnumbered file) — **not applicable**.

- **P-01.** client-quirks-§2 (Q-R1, Q-R2, Q-R6's nil sentence), §3 (Q-R7, Q-R8), §4 (Q-R4), §5 (Q-R3), §6 (two new
  probes, the game-menu taint path and a truth test on a secret; leads added to the `string.format` and restriction
  payload bullets) **applied**; Q-R4 cites options-ui-§9 (*Registration timing*), correcting the draft's §10;
  `STANDARDS.md` blurb **applied**.
- **P-02.** forever-quirks §1 (probe-sheet wording), §2 table (measured rows, builds 70888 and 71139), §3 (Q-F1, Q-F2,
  Q-F3, Q-F4), §4 (Q-F7), §5 (the combat probe narrowed to the pet GUID, Q-F8, and 16 one-repo bullets appended, the
  bank set counted as one witness), a new §6 (Q-F5, Q-F6), and the SkillMaster lines renamed (quoted error text left
  verbatim) **applied**. Both catalogs cite across on the aura and formatter entries **applied**. `STANDARDS.md` blurb
  **applied**. The §1 bullet was corrected from "MAY live in" to "lives in … while any probe is unanswered" to agree
  with documentation-§3's Tier 2 trigger **applied**.
- **P-03.** events-frames-taint-§11 (appended) **applied**; preview-mode's no-send contract pointer **applied**; testing-§15
  conformance sentence **applied**; open-evolutions: the chat entry retired into §11, the #49 chat-sender trigger
  recorded as fired with no promotion **applied**; `AUDIT.md` chat-sender check **applied**; `NEW_ADDON_CONTEXT.md`
  checklist line **applied**; blurb and `EXECUTIVE_SUMMARY.md` **applied**. The library-stack Compat row and a LibKa0s
  issue were only for promoting the sender — **not applicable**.
- **P-04.** performance-§12 **applied**; open-evolutions out-of-combat capture entry **applied**. `NEW_ADDON.md`,
  `NEW_ADDON_CONTEXT.md` and `AUDIT.md` do not use the phrase (grep) — **not applicable**.
- **P-05.** events-frames-taint-§8 paragraph and localization-§1 pointer **applied**. Reading B's items — **not
  applicable**.
- **P-06.** slash-commands-§7 (registrations stand down, the cannot-undo exception, the `C_Timer.After` sentence,
  conformance steps 1, 6 and 9) **applied**; `AUDIT.md` stand-down check **applied**; `NEW_ADDON_CONTEXT.md` stand-down
  line **applied**; open-evolutions SkinSetup vote **applied**.
- **P-07.** audit-review-history and `AUDIT.md:37` **applied**; `NEW_ADDON_CONTEXT.md` sentence **applied**.
- **P-08.** documentation-§3 *The shape of `docs/superpowers/`* and `AUDIT.md` check (g) **applied**.
- **P-09.** packaging template, MUST and carve-out **applied**; `AUDIT.md` packaging check (`git ls-files`, two doc
  lines) **applied**; `NEW_ADDON_CONTEXT.md` `.pkgmeta` template **applied**.
- **P-10.** lint template and MUST NOT **applied**; `NEW_ADDON_CONTEXT.md` `.luacheckrc` **applied**; `AUDIT.md` lint
  finding **applied**; open-evolutions kit suite **applied**.
- **P-11.** slash-commands-§2 `probe` **applied**; debug-logging-§15 (the probe is a report) **applied**;
  documentation-§3 Tier 2 row **applied**; `AUDIT.md` probe check and Tier 2 list **applied**; `CLAUDE.md` and
  `EXECUTIVE_SUMMARY.md` Tier 2 lists **applied**. savedvariables (naming `db.global.probe`) — optional, already named
  in slash-commands-§2 — **not applicable**.
- **P-12.** options-ui-§14 PageBanner **applied** (and the open-evolutions entry closed as shipped); library-stack-§7
  Compat row (six names checked in `LibKa0s/Compat.lua` at v1.128.0) and the at-adoption paragraph **applied**;
  anti-pattern #48 count **applied**; frame-layering-§6 Feed `d.strata` **applied**; testing-§15 `afterSuite`
  **applied**; `scripts/check-standard.sh` `libka0s-counts` widened, verified in a throwaway clone (every injected
  defect red on its own check, `skip` with no sibling, the index's changelog excluded by design) **applied**;
  `DEPENDENCIES.md` and `docs/ARCHITECTURE.md` descriptions **applied**.
- **P-13.** open-evolutions votes, five new library-first entries, *Kit gates* rewritten (the TOC-path gate marked
  shipped) **applied**. Filing the LibKa0s issues the entries name (resize coalescing, the retired-face map) is outside
  this repo — recorded as "still to be filed".
- **P-14.** No touch; the changelog says so under "Not changed".

## Rollout debt

**No accepted proposal needs a `LibKa0s` change first.** The library-first items are open-evolutions entries, not
rules. **Every addon** needs `/dev-copilot:wow-revendor-standards` to carry v2.127.0, and each then needs a
`/dev-copilot:wow-standards-audit`. Fifteen of the 21 addons have not been audited since v2.89.0's skinning rules
(`01_COLLECTION_STATE.md`).

**Catalog re-vendor.**

- **Retail catalog (P-01):** the 18 addons whose Clients value includes Retail: AbsorbTracker, AuraMaster, BankLedger,
  CombatTrail, ConsumableMaster, DropWatcher, KickCD, LibKa0sSkinTester, LootHistory, MultiMeters, OutfitterReborn,
  PanelMaster, PartyFrameEnhanced, PremadeGroupsFilterExtension, PrettyChat, QuickComms, RangeMaster, WhatGroup.
- **Forever catalog (P-02):** the 18 addons whose Clients value includes Forever: the 15 `Retail · Forever` addons
  (AbsorbTracker, AuraMaster, BankLedger, CombatTrail, ConsumableMaster, DropWatcher, KickCD, LibKa0sSkinTester,
  LootHistory, OutfitterReborn, PanelMaster, PartyFrameEnhanced, PrettyChat, QuickComms, RangeMaster) and the 3
  `Forever` addons (CharacterLedger, ItemSearch, TradeCraft).
- **No quirks file is missing or misplaced** (category 3). Twelve own sections still restate catalog entries (the
  P-05-of-2026-11-06 prune), and the re-vendor prunes them.

| Proposal | Repos it makes non-compliant (2026-12-07) | What each needs |
|---|---|---|
| P-03 | DropWatcher, MultiMeters, CombatTrail (ChatSender senders) and QuickComms (secure macro, comment owed) — each to be measured against the new clauses (length refusal, `SAY`/`YELL` from a timer, the secret-value refusal, test-mode print) | audit, then fix per §11 |
| P-06a | TradeCraft (TC-16, a registration the conformance test cannot see) | stand the registration down, or gate it on the latch under the cannot-undo exception |
| P-06b | AbsorbTracker, AuraMaster, BankLedger, CombatTrail, ConsumableMaster, KickCD, LootHistory, MultiMeters, PanelMaster, PartyFrameEnhanced, PremadeGroupsFilterExtension, PrettyChat, QuickComms, WhatGroup (`core/SkinSetup.lua` skin-notice `C_Timer.After` retry; OutfitterReborn keeps it as a fallback) | a cancelable `C_Timer.NewTimer` canceled at stand-down |
| P-09b | ItemSearch, CharacterLedger, TradeCraft | add `CLAUDE.md` and `DEPENDENCIES.md` to `.pkgmeta` ignores |
| P-10 | ItemSearch, CharacterLedger, TradeCraft | remove the top-level `ignore` from `.luacheckrc`, fix what surfaces |
| P-11a | BankLedger, KickCD, LootHistory | add the top-level `probe` verb (`debug probe` may stay as an alias) |
| P-11b | none: BankLedger, DropWatcher, KickCD and LootHistory already keep the sheet; every other Forever addon with an unanswered probe owes one | — |
| P-07, P-08 | none (looser or clarifying) | — |
| P-01, P-02, P-04, P-05, P-12, P-13 | none | re-vendor only |

**Per-repo audit debt found by this harvest** (not standard changes; for each repo's next audit):

- LibKa0sSkinTester has never had a WoW audit or review, and has never been swept by `/dev-copilot:issue-audit`.
  CombatTrail has never had a WoW audit, and its one review ran under the generic profile. OutfitterReborn has no
  issue-audit sweep record.
- ConsumableMaster `docs/midnight-quirks.md:351` still describes closing the SettingsPanel in combat
  (anti-pattern #88), which its code no longer does. CombatTrail's `core/Secrets.lua:10` contradicts its own Forever
  probe. AuraMaster reads the bare `GetWeaponEnchantInfo` on Forever, where it does not exist. RangeMaster files two
  Forever measurements in its Retail file.
- WhatGroup#7, #9, #10 and #11 have empty Rationale and evidence fields. WhatGroup#24 cites the out-of-range
  `compat-§1`.
- BankLedger lists `.gitignore` in `.pkgmeta` but has no `.gitignore`. CombatTrail, ItemSearch and LibKa0sSkinTester
  never call the glyph guard. Six repos still capture chat by hand beside the kit's `M.__printed`.
- ItemSearch carries host copies of the Recipes major (`core/RecipeReagentsForever.lua`, `core/GatherNodes.lua`,
  ItemSearch#8), owed at adoption.
- Nineteen addons are on `LibKa0s v1.124.1` (kit 68), four releases behind v1.128.0.

**Issues.** WowAddonStandards#10, #11 and #30 are resolved by v2.127.0. Per the run's rules they are left open. Closing
them is the owner's call, at or after landing.
