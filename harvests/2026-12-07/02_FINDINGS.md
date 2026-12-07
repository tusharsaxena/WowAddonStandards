# Harvest 2026-12-07 — 02 Findings

Every finding of this run, by category, with its repo count and its filter outcome:

- **live**: survives all three filters and goes to `04_PROPOSALS.md` (the P-number is named);
- **settled-by-date**: today's standard (**v2.126.0**) already changed the rule; the version is named;
- **vote:\<entry\>**: a duplicate of an `open-evolutions` entry, recorded as new evidence for it;
- **below-bar**: one repo and no stated cost; goes to the watch list at the end;
- **audit-debt**: a single repo failing a clear rule. Not a harvest finding; named so the next audit picks it up.

Every *live* finding was re-checked by grep against the v2.126.0 text of `standards/` on 2026-12-07; the sweeps
themselves read v2.125.0 (`01_COLLECTION_STATE.md`). Full citations and verbatim excerpts are in
`03_EVIDENCE.md`: Part A quirks (Q-*, D1–D7), Part B corpus (B-*), Part C issues (C-*), Part D library (D-*),
Part E patterns (E*), Part F the three open WowAddonStandards issues. Repo abbreviations follow the sweeps: AT
AbsorbTracker, AM AuraMaster, BL BankLedger, CL CharacterLedger, CT CombatTrail, CM ConsumableMaster, DW
DropWatcher, IS ItemSearch, KC KickCD, LKST LibKa0sSkinTester, LH LootHistory, MM MultiMeters, OR
OutfitterReborn, PM PanelMaster, PFE PartyFrameEnhanced, PGFE PremadeGroupsFilterExtension, PC PrettyChat, QC
QuickComms, RM RangeMaster, TC TradeCraft, WG WhatGroup.

---

## Category 1 — Convergent patterns

| ID | Finding | Repos | Outcome |
|---|---|---|---|
| E1-01 | The lint template and `NEW_ADDON_CONTEXT.md:1409` carry a top-level `ignore = {"212/self","212/event"}` that 18 addons removed (12 gate the removal with a private `tests/test_lintconfig.lua`, 3,399 lines); the 3 newest copied the template. Stated cost: AT removed four lines and got 32 findings, 19 real (`AbsorbTracker/tests/test_lintconfig.lua:13-22`). Verified live: `lint.md:12-15` | 21 (18 without: AT, AM, BL, CT, CM, DW, KC, LKST, LH, MM, OR, PM, PFE, PGFE, PC, QC, RM, WG; 3 with: IS, CL, TC) | **live** → P-10 |
| E1-02 | `.pkgmeta` ignores `CLAUDE.md` and `DEPENDENCIES.md` in 18 addons; the packaging template (`packaging.md:9-31`) and `NEW_ADDON_CONTEXT.md:1430-1452` name neither, and packaging's strong form binds only **dot**-entries, so the 3 newest ship both to players. Verified live (`grep -c` 0 in IS, CL, TC) | 21 (18 vs IS, CL, TC) | **live** → P-09 (b) |
| E1-03 | An in-game client probe in 8 addons, two placements: top-level `probe` (CL, CT, TC, CM, QC) and `debug probe` (BL, KC, LH); `probe` is not reserved (`slash-commands.md:40`) and debug-logging never mentions one | 8 | **live** → P-11 (a) |
| E1-04 | `docs/forever-probes.md` (owner-run sheet; `Result:` line with date and build; "an agent never fills a result") in 4 addons, against forever-quirks-§1's template that puts "its probe tables" inside `docs/forever-quirks.md` (`forever-quirks.md:59`); CL follows the template | 4 (BL, DW, KC, LH) +1 (CL) | **live** → P-11 (b) |
| E1-05 | `NS.RetireFonts` + `RETIRED_FONTS = { ["Ka0s Friz Quadrata TT"] = "Ka0s Ubuntu" }`, byte-identical, against library-stack-§8's "a saved choice naming a face that did leave needs no migration" (`library-stack.md:574`); LibKa0s `Media.lua` publishes no retired-face map | 9 (AT, BL, DW, LH, PM, PFE, PGFE, QC, WG) | **live**, library-first → P-13 (new entry) |
| E1-06 | A first-run preset picker window copied from AM into RM and LH ("shaped as AuraMaster's", "Modeled on Ka0s Aura Master's"), 1,882 lines with identical `fontString` / `stack` / `toggleLock` helpers; no standard or library mention | 3 (AM, RM, LH) | **live**, library-first → P-13 (new entry) |
| E1-07 | Each Forever-only addon pins the kit profile by hand in `tests/client_pin.lua` (3 distinct copies), though the kit already reads the TOC's clients (`testkit/client_globals.lua`) | 3 (IS, CL, TC) | **live**, library-first → P-13 (*Kit gates*) |
| D-04 | Resize coalescing (standalone-windows, *Resizing*: "at most one layout pass per rendered frame") hand-built around `Core.MakeResizable`, whose `onResize` fires every tick (`LibKa0s/LibKa0s/Core.lua:862-865`); two independent ~60-line helpers | 2 (CT `modules/Sizing.lua:88`, CL `modules/Chrome.lua:769`) | **live**, library-first → P-13 (new entry) |
| C-04 | GCD-suppression alpha curve, a line-for-line copy; hoisting declined only for branch scope (ConsumableMaster#26, **medium**), trigger "a third addon"; clears library-stack-§7 bar 1 today. No open-evolutions mention (grep `GCD` empty) | 2 (CM, KC) | **vote:** *Further `LibKa0s` modules* → P-13 |
| E2-01 | Keyed combat-end queue `Run(key, fn)`: 5 copies (CL `modules/SecureOverlay.lua:76` new); only OR drops a waiting key | 5 (OR, QC, PFE, WG, CL) | **vote:** *Further `LibKa0s` modules* (was 4) → P-13 |
| E2-02 | Coalesced refresh on four timer APIs; TC `modules/TreeView.lua:814` new | ≥6 | **vote:** *Further `LibKa0s` modules* → P-13 |
| E2-03 | `PlainString` / `PlainNumber`: 34 definitions (DW alone 15); semantic split: CT and OR refuse on `IsSealed`, CL returns a boolean | 10 (BL, CT, DW, IS, LH, MM, OR, QC, CL, TC) | **vote:** *Further `LibKa0s` modules* (Compat), was 4; now the strongest single-member candidate → P-13 |
| E2-05 | Testkit: chat capture **absorbed** (kit `M.__printed`, rev 22) with 6 hand captures left (AT, BL, LH, MM, PFE, RM: adoption debt); `mock_menu.lua` 12 addons / 11 distinct / 1,271 lines, plus LibKa0s's own `tests/mock_menu.lua:10` "one module reads it" (false collection-wide); deep-equal 5, deep-copy 6 | 6 / 12 / 5 / 6 | **vote:** *Further `LibKa0s` modules* (testkit) → P-13 |
| E2-13 | `tools/seeds/*.py`, each with its own wago.tools `fetch_table`; 18,759 lines; `dev-copilot/scripts/wago.py` still absent (dev-copilot#1 open) | 13 (CT, CM, DW, IS, KC, LH, OR, PC, QC, RM, CL, WG, TC) | **vote:** *A shared DB2 reader for seed validation* → P-13 |

## Category 2 — Divergent patterns

| ID | Finding | Repos | Outcome |
|---|---|---|---|
| E2-04 | Stored position field `relPoint` vs `relativePoint`; the library chose `relPoint` (`LibKa0s/LibKa0s/WidgetsDragPlace.lua:175`, `DropRecord`, v1.123.0); `relativePoint` holders (AM, KC, MM, PFE) are now the minority | 16 | **vote:** *Whether an unlock anchor has to be the library's handle* (record that `DropRecord` settles the name) → P-13 |
| E2-07 | `core/SkinSetup.lua` host glue: **21 files, 13,735 lines** (was 17 / 11,779); identical `NS.ApplySkinIgnore` ×15, `NS.ApplySkinChoice` ×14; no host factory in `Skin.lua`. B-01's defect spread through this copy | 21 | **vote:** *A per-addon adoption command* / Skin host factory, now with a stated cost (B-01) → P-06 (c), P-13 |
| E2-08 | `SplitPath` defined 23 times in all 21 addons although `Schema.SplitPath` ships (`LibKa0s/LibKa0s/Schema.lua:97`); `HostSchemaStub` 162 identical lines in IS, CL, TC, absent from `NEW_ADDON_CONTEXT.md` | 21 | **vote:** *Whether an adopted major needs a full library-absent stub* (was 17) → P-13 |
| E2-09 | Name-Realm: Compat minor 4 absorbed the AceDB shape (`CharacterKey`/`RealmKey`, 8 adopters); the stored **hyphen** record key is still host-built | 6+ (BL, LH, QC, DW, CT, OR; PGFE stubs the AceDB form) | **vote:** *Further `LibKa0s` modules*, narrowed to a Compat `RecordKey` → P-13 |
| E2-10 | Class color by `classFile`; library `ClassColor(unit, standIn)` (`Core.lua:464`) is still unit-only; CL new | 7 (BL, DW, KC, LH, PFE, RM, CL) | **vote:** *Further `LibKa0s` modules* → P-13 |
| E2-11 | Tooltip line readers; CL new; only LH guards `RETRIEVING_ITEM_INFO` | 5 (CM, LH, CL, DW, OR) + LibKa0s `VerdictReads.lua:188` | **vote:** the #49 tooltip-line-reader rejection's trigger ("a second addon … with the same first-answer semantics"): semantics still disagree, the rejection holds → P-13 |
| E2-12 | `tests/degraded_env.lua`: **10 distinct copies** (was 3), 323 lines, of what testing-§8 MUSTs ("actually loading the addon with the module missing"); stated cost `LootHistory/tests/degraded_env.lua:8-10` | 10 (AT, AM, BL, IS, LH, PM, PFE, RM, CL, TC) | **live**, library-first → P-13 (new entry; promotes 2026-11-06 F2-07) |

## Category 3 — Client quirks (both catalogs)

Every quirk names the client it was measured on and the catalog it routes to. Both catalogs are unchanged since
v2.117.0, so v2.126.0 settles none of these. "Retail" = 12.x; "Forever" = 1.60.1 with the build named.

| ID | Finding | Client measured | Catalog | Repos | Outcome |
|---|---|---|---|---|---|
| Q-R1 | While auras are secret (every combat, open world included) `GetAuraDataByIndex`, `GetUnitAuras`, `GetAuraSlots` **raise** for tainted code ("Auras cannot be accessed when secret while tainted"); `UNIT_AURA`'s `addedAuras` arrives secret. client-quirks has no aura-read entry (grep `ShouldAurasBeSecret` empty), which is why forever-quirks-§3 cites "the family" | Retail 12.1.0 (120100), 7,500 calls | client-quirks-§2 | 2: AM (measured, deepest), OR; + QC (source only), CM | **live** → P-01 |
| Q-R2 | `C_StringUtil` formatter instances' `FormatNumber` refuses a secret (`AllowedWhenUntainted`); `AbbreviateNumbers` (`AllowedWhenTainted`) takes one | Retail 12.1.5 (owner's screenshot 2026-11-13) | client-quirks-§2 | 2: MM (deepest), CT | **live** → P-01 |
| Q-R3 | An addon-supplied font loads lazily: text drawn before the load is blank and measures 0/nil until rewritten; a shown frame loads it; `PLAYER_ENTERING_WORLD` fires under the loading screen, `LOADING_SCREEN_DISABLED` at its end | Retail 12.1 (A/B, 2026-09-27) | client-quirks-§5 | 3: AM (deepest), RM, DW (code) | **live** (one-repo on 2026-11-06) → P-01 |
| Q-R4 | A boot-time touch of Blizzard's secure surface (`StaticPopupDialogs` write at file load, `SecureActionButtonTemplate` at login, `UISpecialFrames` insert at login) taints the GameMenu buttons; Logout raises `ADDON_ACTION_FORBIDDEN … 'callback()'`. Mechanism contradicted by LH's source read (`docs/farm.md:178`, menu callbacks rebuilt on every show) | Retail, not stamped | client-quirks-§4 + §6 | 2: WG (deepest), LKST; contra LH | **live** (behavior) + §6 probe (mechanism) → P-01 |
| Q-R5 | `CheckInteractDistance` / `C_Item.IsItemInRange` blocked for insecure code in combat on an unattackable unit; range answers can arrive secret | Retail, **not measured** (generated docs 12.1.5 build 70783) | client-quirks-§4 | 3: RM (deepest), DW, PFE | **live, weak** → P-01 (optional) |
| Q-R6 | A **non-boolean** secret may be compared with `nil`; whether a truth test (`if s then`, `s or 0`) is safe is contested: MM says it raises, PFE and KC branch `if name then` in shipped combat paths | Retail | client-quirks-§2 + §6 | 5: MM (deepest), CT, OR, PFE, KC | **live** (`== nil`) + **contested** (truthiness → §6) → P-01 |
| Q-R7 | Restriction scope: auras, meter values and GUIDs readable out of combat inside a dungeon / between pulls of a key; secrecy follows the Combat type | Retail 12.1.0 | client-quirks-§3 (`ADDON_RESTRICTION_STATE_CHANGED` entry) | 2: AM (measured), MM; DW and PFE generalize the other way, unmeasured | **live** (patch deepening) → P-01 |
| Q-R8 | `GUILDBANKFRAME_CLOSED` registers and never fires too, not only `_OPENED` (`client-quirks.md:143` names `_OPENED` only) | Retail 12.0.7 | client-quirks-§3 | 1: BL, the entry's own Source | **live** (deepens from its Source repo) → P-01 |
| Q-F1 | In combat the meter values are secret (plain by combat end + 2 s); cast spell IDs and castGUIDs stay plain; meter `creatureName` secret. Resolves three of forever-quirks-§5's four "not measured" items | Forever build 70888 | forever-quirks-§3; §5 bullet shrinks to the pet GUID | 1: CT | **live**: §1's one-repo engine bar (mirrors client-quirks-§2) → P-02 |
| Q-F2 | The aura read raises at every index **in combat** and reads plain out of combat: §3's "the combat edge is assumed" (`forever-quirks.md:104,114`) becomes measured; every in-combat `UNIT_AURA` has the full-update shape | Forever build 71139 | forever-quirks-§3 | 1: CT | **live** (patch) → P-02 |
| Q-F3 | A frame anchored to `GameTooltip` answers a secret width; arithmetic on it raises (21× per hover). Flips a forever-quirks-§2 row from *assumed* to *measured* | Forever build 70888 | forever-quirks-§3 + §2 table | 1: CL | **live**: one-repo engine bar → P-02 |
| Q-F4 | Formatter instances raise on a secret; `AbbreviateNumbers`, `FloorToNearestString`, `RoundToNearestString`, `TruncateWhenZero` take it | Forever build 70888 | forever-quirks-§3 | 1: CT | **live if Q-R2 is accepted** (engine bar); otherwise a forever-quirks-§5 one-repo bullet → P-02 |
| Q-F5 | One class-wide spec (`GetSpecializationInfo` → pseudo spec 1485 "Hunter", no icon); talent trees are `C_Traits` groups; `GetNumTalentTabs` / `GetTalentTabInfo` absent | Forever build 70862 (probe) + DB2 wowf 1.60.1 | forever-quirks (new subsection) | 2: CT (deepest), KC (DB2); DW repeats unsourced | **live**: new-to-Forever, two-repo bar → P-02 |
| Q-F6 | Every spell rank is its own spell ID (Kick 1766-1769); whether a superseded rank still answers known / in range is not measured | Forever DB2 wowf 1.60.1 | forever-quirks (same new subsection) | 2: KC (deepest), RM | **live, weak** → P-02 |
| Q-F7 | A surname cannot hold a hyphen (owner, 2026-11-24) | Forever | forever-quirks-§4 | 1: LH | **live** (a fact under the owner-ruled §4) → P-02 |
| Q-F8 | `C_DamageMeter` player source carries no `amountPerSecond` **in combat either** (§5 says "out of combat", `forever-quirks.md:178-179`) | Forever build 70888 | forever-quirks-§5 | 1: CT | **live** (patch) → P-02 |
| Q-C1 | AM contradicts itself on `ADDON_RESTRICTION_STATE_CHANGED`'s 2nd arg (`midnight-quirks.md:286` "(type, active)" vs `docs/debug.md:290` an enum 0/1/2) | Retail | client-quirks-§6 | 1 | a **lead** for the existing §6 probe, not a resolution → P-01 note |
| Q-C2 | `string.format("%d", secret)` answers a secret string | Forever build 70888 (measured); Retail unmeasured | forever-quirks-§5 one-repo list | 1: CT | **below-bar**; a lead (only) for client-quirks-§6's specifier probe → P-02 §5 list |
| — | forever-quirks still names **"SkillMaster" 8 times** (`forever-quirks.md:17,100,106,111,116,169,172,175`); the repo was renamed Ka0s Character Ledger in v2.122.2 (`b83f039`). Two of the eight (`:100` "the error as SkillMaster's …", `:111` "tainted by 'SkillMaster'") are quoted client error text and stay verbatim (B-06 shows what a blind rename does) | — | forever-quirks | WowAddonStandards | **live** (patch) → P-02 |
| — | ~18 one-repo Forever findings sit in addons' own sections but are **not listed** in forever-quirks-§5, which forever-quirks-§1 requires ("listed in §5 as one repo, awaiting a second"); two more are Forever measurements misfiled in RM's `midnight-quirks.md` (talented `maxRange`, 0-0 melee range) | Forever | forever-quirks-§5 | CL, CT, OR, RM, KC, DW, LH/BL (one witness), TC, IS | **live** (patch, §1 compliance) → P-02 |

**Open probes measured this pass.** Partly resolved: forever-quirks-§5 *Secret values in combat on Forever*
(Q-F1). Resolved: forever-quirks-§3's assumed aura combat edge (Q-F2). Still open: all three client-quirks-§6
probes (`string.format`: only the Forever lead Q-C2; restriction payload: the internal lead Q-C1; `SetAllPoints`
on a secure button: OR smoke row O11 still owed, `OutfitterReborn/docs/known-limitations.md:138`). Nothing this
pass contradicts a catalog entry; OR's 2026-11-06 contradiction of events-frames-taint-§8 (F3-10) is gone.

**Rollout debt found by the quirks sweep (audit-debt, not harvest findings).**
- **D2 — own sections restate the block**, against client-quirks-§1's "MUST NOT restate": 12 repos (DW, KC, PFE,
  CM, AT, MM, OR, plus BL, LH, AM, WG, and the unknown-event raise in AT, AM, BL, CM, LH, MM, PFE, WG). This is
  the P-05 prune of 2026-11-06, still owed.
- **D3 — "Interface line — track both clients' builds" filed as a quirk** (TOC guidance): AT `:326`, PM `:255`,
  PFE `:406`, PC `:248`, QC `:292`.
- **D4** — CM `midnight-quirks.md:351` describes a `SettingsPanel` close the code no longer does (anti-pattern #88).
- **D6** — CT `core/Secrets.lua:10` lists `NumericRuleFormatter:FormatNumber` as accepting a secret; its own probe
  and MM measured the refusal.
- **D7** — AM `modules/EmptyWatch.lua:227-228` reads bare `GetWeaponEnchantInfo` on Forever, where forever-quirks-§5
  records it absent: degrades to nil, no crash, never answers on Forever.

## Category 4 — The audit and review corpus

| ID | Finding | Repos | Outcome |
|---|---|---|---|
| B-01 | The skin notice's combat retry is an uncancelable `C_Timer.After(NOTICE_RETRY, …)` inside `NS.MaybeShowSkinNotice` that survives `/x disable` and calls `O.SkinNotice(nil, store, true)`, which can write `db.global.skinNotice` while disabled. Found and fixed independently three times (OR-03, RM-04, DW review F-001); **present today in 14 addons** (re-verified by grep 2026-12-07; OR keeps it only as a fallback when AceTimer is absent). No audit since the 2026-10-29 rollout reached the 14 | 3 found (OR, RM, DW); 14 carry it (AT, AM, BL, CT, CM, KC, LH, MM, PM, PFE, PGFE, PC, QC, WG) | **live**: category-7 MUST failure → P-06 (b); extraction vote → P-06 (c) |
| B-06 | The vendored quirks block is guarded by nothing: a rename sweep edited 9 lines inside the markers and falsified a quoted client error (CL SM-13, `1fe01ec`); a doc commit dropped the block whole and "no suite noticed" (RM-01, `a756304`) | 2 + stated cost | **vote:** *Kit gates the audits keep asking for* (new item) → P-13 |
| B-08 | The ten-step `tests/test_disabled.lua` walk is hand-written and incomplete in every addon audited since v2.102.0 that has one (steps 1/5 `T_on`/`F_on`, `-- red under:` comments); recurs at two dates in DW and CL (DRW-04, SM-02) | 5 (DW, CL, RM, OR, TC) + IS review F-009 | **vote:** *Kit gates the audits keep asking for* (a `Kit.assertStandDown` helper; folds 2026-11-06 F4-05) → P-13 |
| B-09 | Re-vendor commits with no bundle, v1.120.0, same day (DRW-16, IS-22) | 2 (DW, IS) | **vote:** *Kit gates* (`vendor_sync.lua` item) → P-13 |
| B-10 | TOC comments naming deleted files (DRW-12) | 1 | **settled-by-date** v2.125.0 (`test_toc_paths`, kit 68, 21/21); the *Kit gates* entry still lists the annotation half and does not say the path half shipped → P-13 update |
| B-11 | Six upstream notes from the 11-28/11-29 runs plus CL's roster row | 4 | **settled-by-date** v2.122.0–v2.124.0 (WowAddonStandards #15–#29) |
| B-12 | documentation-§5/§6 drift still in **6 of 6** post-11-06 audits (SM-04 "all 5 have rotted", DRW-07, IS-21, OR-11/12, RM-07, TC-10/12) | 6 | settled by owner decision (2026-11-06 P-04, Reading B); metric only. A kit prose check would be a new *Kit gates* line if teeth are wanted |
| B-13 | documentation-§3 hub size: new over-cap hubs (DRW-03 856, SM-15 580, OR-14 458); 15 of 21 hubs over 400 lines | 3 | **declined 2026-11-06 (F4-03 / P-06); not re-proposed on the same evidence** |
| B-14 | 2026-11-06 F4-06 re-measured: architecture-§5 named state 2 of 6 (RM-05, SM-14), down from 9 | 2 | below-bar |
| B-15 | Register-row triggers that fire on unrelated edits (DRW-11 "the next options-ui-§17 edit" fired twice; SM-17(a)) | 2, different shapes | below-bar (watch) |
| B-17 | Single-repo items: TC-04 / TC-21 (a release record committed in the bump commit measures the commit before it, three TC audits in four days — worth a look by `/dev-copilot:bump-version`'s owner); TC-17/18/19/20/22; IS-25 (kit limit unfiled); SM-16 | 1 each | **audit-debt** |

## Category 5 — Standard-internal tensions and silences

| ID | Finding | Repos | Outcome |
|---|---|---|---|
| B-02 | **Contradiction.** localization-§1 (`localization.md:35`) asks to route the whole sentence with a format placeholder; events-frames-taint-§8 (`:196-204`) makes pre-formatting outside the trigger set a SHOULD NOT and says prefer `print("count", n)`. A translatable chat line can satisfy only one. Neither section names the other. Pre-formatted `NS.Print` sites in 19 of 21 addons (AT 5, AM 2, BL 3, CT 18, DW 38, IS 8, LKST 10, LH 16, MM 7, OR 10, PM 3, PFE 5, PGFE 11, PC 18, QC 16, RM 4, CL 11, WG 10, TC 20; CM and KC have no `NS.Print`); AT's §8 finding recurs at four audit dates | 19 | **live, ambiguous** → P-05 |
| B-03 | slash-commands-§7 names event, message and bucket registrations and `hooksecurefunc`, and **no callback registry** (`EventRegistry`, another addon's registry, `TooltipDataProcessor`); verified live (grep `RegisterCallback`/`EventRegistry` in `slash-commands.md` empty). Two Medium defects (PFE-12, TC-16 + TC-16a) and two repos arguing into a survivor class the text forbids generalizing (PGFE C-37, IS review). WowAddonStandards#10 (`severity:low`, untriaged) asks for the one-shot survivor class | 4 (PFE, PGFE, IS, TC) + #10 | **live** → P-06 (a); promotes 2026-11-06 F5-02 off the watch list |
| B-04 | **Contradiction.** `AUDIT.md:37` says on a same-day re-run "either append to that run or start tomorrow's"; audit-review-history (`audit-review-history.md:5`) says "a re-run is a **new** folder — **never** edit a prior run". Practice invented two suffixes: `-2` (IS audits+reviews 11-28-2, DW reviews 11-28-2) and `-v0.2.0` (TC 12-04-v0.2.0) | 3 (IS, DW, TC); 5 bundles | **live** → P-07 |
| B-05 | documentation-§3's `docs/superpowers/` shape (`documentation.md:409-418`) has no terminal state for a mismatched pair written **after** v2.102.0: "not renamed" forbids the only fix, so the SHOULD recurs (CL SM-08 at 11-10 and 11-28) and one audit offered the forbidden rename | 2 (CL, RM) | **live** → P-08 |
| B-07 | packaging's v2.124.0 self-ignoring-cache carve-out (`packaging.md:45`) argues from "never tracked, so absent from any checkout", but scopes to a dot-directory with its own `.gitignore` reading `*`; an untracked, git-ignored `.claude/` (DRW-17 NOT IGNORED), a line outliving its directory (OR-08 FALSE CLAIM, after fixing the opposite at 11-04), and a nested `.superpowers/sdd/.gitignore` (TC-22) fall outside | 3 (DW, OR, TC) | **live** → P-09 (a) |
| B-16 | frame-layering-§4 silent on a draggable preview stand-in (DRW-15, U-2, never filed) | 1 | below-bar (watch) |
| — | Checked and still settled: library-stack-§1 vs §3 (KC A-1, PC-52); toc-file-§5 vs layout-§1 (WowAddonStandards#2, v2.34.0); line-endings-§7 vs documentation-§8 (v2.77.0); testing-§11 skip vs kit FAIL (`LibKa0s/testkit/vendor_sync.lua:693`) | — | settled |

## Category 6 — Accepted deviations in the issue store

| ID | Finding | Repos | Outcome |
|---|---|---|---|
| C-01 | **Chat sent as the player — the open-evolutions trigger fired.** The entry (`open-evolutions.md:364`) counts two senders and re-checks "when a third addon sends chat"; four ship today on two mechanisms: the API through a Compat seam (DW `core/Compat.lua:118`, MM `core/Compat.lua:912-915`, CT `core/Compat.lua:715-718`) and a secure macro the player's click runs (QC `modules/SendEngine.lua:14-16`). The #49 chat-sender rejection's own trigger ("a third addon sends chat through the API with the same resolution", `open-evolutions.md:15`) fired too: CT is the third same-resolution `ChatSender`. The senders disagree on combat: CT (`modules/Share.lua:208-212`) and MM (`modules/Export.lua:29`) refuse in combat; WowAddonStandards#11's draft (`severity:low`, triaged) has no combat clause | 4 (DW, MM, CT, QC) + #11 | **live** → P-03 |
| C-02 | performance-§12's exempt page answers "nothing measurable" (`performance.md:378`), but BL's real costs are bursty and out of combat (a ~1600-slot reconcile, an O(n) stats pass + ~20 sorts); BL#9's decline re-checks on "a non-combat window mode", which LibKa0s#5 asks for, naming BL and LH; BL already narrowed the phrase locally (`docs/performance.md:7`). No open-evolutions entry (grep "out of combat" empty) | 2 + library (BL, LH, LibKa0s#5) | **live** (patch) → P-04 |
| C-03 | PanelMaster#31 ratifies a performance-§1 deviation for a 10 Hz ticker the player bounds, re-checking on "§12 gaining a bounded-cost clause"; the open entry names only WG | 2 (WG, PM) + 3 other §12 declines (BL#9, LH#22, PC#10) | **vote:** *What performance-§12's re-check trigger should do with a window-bounded ticker* → P-13 |
| C-05 | `RenderTabbedSchema` still has no pre-clear hook at v1.128.0 (CM#41, MM#53, KC#23) | 3 | **vote:** *A pre-clear hook on `RenderTabbedSchema`'s tab switch* (no new evidence) |
| C-06 | "Withdraw the ratified performance-§12 exemption: declined" ×4 | 4 | settled (2026-11-06 F6-01, v2.102.0) |
| C-07 | `X-Wago-ID` declined | 3 | settled (F6-03; `toc-file.md:23,30`) |
| C-08 | Core window chrome declined | 3 | settled (F6-04) |
| C-09 | Per-major "no domain" adoption declines (Widgets ×6, Item ×7, Pool ×5, Compat ×4, Bus ×3, CL ×4); 4 of 6 Widgets declines share one cause (LibKa0s#10, `Widgets.Dropdown` lacks the AceGUI protocol) | 10 | settled (F6-05/06; adoption, not rule refusals) |
| C-10 | Options helper declines (`RestoreAllDefaults`, `ConsoleCheckbox`, `LIST_GROUP_ORDER`) | 3 | settled (F6-05) |
| C-11 | `RenderGrid` declined for library gaps (AT#23 spacer, KC#11 `parent`) | 2 | settled-by-date (library, v1.66.0 OptionsWidgets 34); AT#23 owes a re-check (adoption) |
| C-12 | toc-file-§5 vs layout-§1 order (WowAddonStandards#2, medium) | 1 | settled-by-date v2.34.0 |
| C-13 | Drag-written geometry needed an architecture-§5 row (PM#51, medium) | 1 | settled-by-date v2.82.0 (`architecture.md:155-156`) |
| C-14 | Stop graying color pairs (QC#11) | 1 | settled-by-date v2.122.0 (`options-ui.md:501`) |
| C-15 | RESULTS.md generated vs hand prose (LibKa0s#25) | 1 | settled (`M1-STD-07`) |
| C-16 | layout-§1 1500-line cap, not split (MM#46) | 1 | settled (`layout.md:74` census) |
| C-17 | WowAddonStandards #3 #4 #5 | 1 | settled |
| C-18 | localization-§5 vs a Ka0s-owned asset filename (`minimise`, LibKa0s#22, register row) | 1 | below-bar (watch) |
| C-19 | standalone-windows footer vs not writing onto unowned frames (LibKa0s#132, medium); TC re-parented and retired its row | 1 | below-bar (library-first) |
| C-20 | Smoke checks marked `Result: Passed (… provisional: not yet run in the client …)` (DW#15, 10 lines in `docs/smoke-tests.md`); no standard rule on a smoke result line | 1 | below-bar (watch) |
| C-21 | Feature demand triaged in 3+ repos, no rule asked: share-string import/export (AM#9, QC#12, RM#9, + LH#18, LibKa0s#122 — the strongest library watch item), Edit Mode, party/raid units, third-party frame providers, show/hide fade | 2–5 | below-bar |
| C-22 | Translation triaged, not done (PM#26, PFE#9, LibKa0s#6) | 3 | settled by design (localization-§3 terminal state 2) |
| C-23 | Retail ports blocked on data (IS#1, TC#2, CT#4 #8) | 3 | settled (clients-§4/§9 gating as written) |
| C-AD | WG#7 #9 #10 #11 empty `### Rationale`; CM#17 and WG#5 "Reason inferred"; WG#24 cites `compat-§1` (out of range: compat is unnumbered); RM#15 options-ui-§16 gap; PM#24 superseded by `PanelMaster/docs/ARCHITECTURE.md:474` | 1 each | **audit-debt** |
| F-30 | WowAddonStandards#30 (`severity:medium`, untriaged): options-ui-§14 and open-evolutions say `PageBanner` takes one act; the library has shipped `acts` since OptionsTabs minor 13 (cap 4 from minor 18). Same finding as D-03 | — | **live** → P-12 (a) |

## Category 7 — MUSTs many repos fail (both readings, with counts)

| ID | Rule | Count | Outcome |
|---|---|---|---|
| 7-1 | slash-commands-§7 ("every timer, ticker and `OnUpdate` is canceled"). Cited in the newest audit of 14 of 19 audited addons; **14 addons breach it in code today** through B-01's retry | 14 | **live, ambiguous** → P-06 (b), both readings |
| 7-2 | documentation-§5 (docs stay in sync): cited in 20 of 22 newest audits; 6 of 6 since 11-06 | 20 | settled by owner decision (Reading B, 2026-11-06); not re-argued |
| 7-3 | packaging strong form: 3 of 6 post-11-06 audits (DW, OR, TC), all untracked directories | 3 | **live** → P-09 (a) (Reading B, wrong scope) |
| 7-4 | audit-review-history re-vendor bundle MUST: 2 of 6 (DW, IS) | 2 | vote: *Kit gates* (B-09) |
| 7-5 | documentation-§3 400-line hub SHOULD: 15 of 21 hubs over (AT 631, AM 792, BL 903, CM 827, DW 597, KC 661, LH 873, MM 766, PM 525, PFE 675, PGFE 585, PC 522, QC 630, RM 441, WG 615) | 15 | declined 2026-11-06; reported for the record only |
| 7-R | **Never cited in 97 audits + 86 reviews, and carried by the library or kit:** line-endings-§4, launcher-§4, savedvariables-§5, testing-§15, frame-layering-§2, debug-logging-§13, options-ui-§23. Tentative for rules older than ~2026-08 (the July audits cite the retired global numbering) | 7 rules | **live, question** → P-14 |

## Category 8 — LibKa0s ↔ standard drift

| ID | Finding | Repos | Outcome |
|---|---|---|---|
| D-01 | `LibKa0s-Recipes-1.0` undescribed; counts 29/107 vs 30/110; dependency sentence 26/29 and 13/26 vs 27/30 and 14/27 | LibKa0s, TC, IS | **settled-by-date (v2.126.0)**: `library-stack.md:86,99,148,164`, `STANDARDS.md` blurb, `EXECUTIVE_SUMMARY.md:64`, `NEW_ADDON_CONTEXT.md:1467`, `open-evolutions.md:13,44` all read thirty / one hundred and ten / twenty-seven |
| D-02 | clients-§11 and the ForeverDB row said the adapter reads the base alone; `LoadFull()` has loaded `ForeverDB_Full` since v1.117.0 | IS, TC | **settled-by-date (v2.126.0)**: clients-§11's `LoadFull()` MUST, anti-pattern #130, the ForeverDB row, the open-evolutions entry (Full shipped; Locales open) |
| D-03 | options-ui-§14 (`options-ui.md:387`) says `O.PageBanner` draws "at most one `action`"; `acts` shipped in v1.84.0 (OptionsTabs 13), cap 4 from v1.124.0 (`MAX_BANNER_ACTS`, `OptionsTabs.lua:868`); two consumers (KC `settings/Panel_Render.lua:146`, LH `settings/PanelToasts.lua:226`); the open-evolutions entry's trigger ("a second addon's band", `open-evolutions.md:251-256`) fired. = WowAddonStandards#30 | 2 + LibKa0s + #30 | **live** (patch) → P-12 (a); closes the open evolution |
| D-05 | Compat minor 6 (v1.110.0) bank and container readers (`ContainerGroups`, `CanViewCharacterBank`, `NumPurchasedBankTabs`, `BankerKind`, `UnreadyBankContainers`) undescribed; the Compat row (`library-stack.md:94`) stops at minor 4 | 3 (BL `core/Compat.lua:129`, LH `core/CompatClient.lua:233`, OR `core/Compat.lua:855`) | **live** (patch) → P-12 (b) |
| D-06 | frame-layering-§6's Feed row says `HIGH` and omits Feed 5's `d.strata` (v1.126.0) (`frame-layering.md:119`) | 1 (LH, recorded deviation) | below-bar alone; folded into P-12 (e) as a library-description patch |
| D-07 | Kit 71's `Kit.run{ afterSuite = fn }` (release per suite before the leak gate) not named in testing-§15 (grep `afterSuite` empty) | 1 (LH) | below-bar alone; folded into P-12 (f) |
| D-08 | When a host's original of a member **moved into** the library becomes anti-pattern #47: `library-stack.md:125` ("`SearchBox`, `TestStrip` and `Item.BonusIDsFromLink` … once an addon carries v1.75.0, a hand-built copy … is #47 as written": at re-vendor) vs `:135-143` (binds "when it adopts"). For Recipes, v2.126.0's row settles it ("Adopted on each Forever addon's own schedule and required of none", `library-stack.md:99`); the general default and the two-tables-two-builds drift (IS `core/RecipeReagentsForever.lua` build 70938 vs the library's 71139) remain | IS (+ past: LH→Feed, BL→Item) | **partly settled-by-date (v2.126.0)**; the general default → P-12 (c) as an optional clarification |
| D-09 | `check-standard.sh`'s `libka0s-counts` reads 3 places; the count **failure** is settled-by-date (v2.126.0, all 8 checks pass). The **coverage gap is live**: anti-pattern #48 still says "Nineteen of LibKa0s's twenty majors — every one except `Core` itself —" (`anti-patterns.md:54`), stale since twenty majors and contradicted by library-stack-§7's "twenty-seven of the thirty" floor on Core; no check reads it | WowAddonStandards | **live** (patch) → P-12 (d) |
| D-10 | Kit 68's `toc_paths.lua` shipped the first of the four *Kit gates* items; the entry still says "Four checks … Re-check at the next kit revision" | LibKa0s + 21 | **vote / update:** *Kit gates* → P-13 |
| D-11 | Re-cut tags re-copied in 19 repos since 11-06 (v1.95.0, v1.105.0, v1.109.0, v1.113.0); provenance lines name no commit; since v1.124.0 the library cuts a patch tag instead | 19 | **vote:** *A moved `LibKa0s` tag* → P-13 |
| D-12 | Consumer vendored-copy drift | 21 | none (0 local modifications) |
| D-13 | Members the standard prescribes that the library removed | — | none |
| D-14 | TradeCraft unrostered | TC | **settled-by-date (v2.126.0)** (`ADDONS.md:38`) |
| D-15 | Re-vendor folded into a feature commit (CM `20f4c60`), byte-identical | 1 | below-bar; note: audit-review-history already keys the bundle MUST on the commit touching `libs/LibKa0s/`, not its subject (index blurb), so a gate must too |
| — | "Further `LibKa0s` modules" lists Recipes as shipped; "ForeverDB beyond…" says Full shipped | — | **settled-by-date (v2.126.0)** (`open-evolutions.md:13,368`) |
| — | LibKa0s#126 ("Re-vendor the other consumers to v1.122.0") stale by tag; #129 (CONSUMERS.md stamped v1.109.0), #130 (adoption-prompt.md stops at v1.78.0) | LibKa0s | library housekeeping, not a standard item |

## Category 9 — Conventions

| ID | Finding | Repos | Outcome |
|---|---|---|---|
| E9-01 | File-path header comment: 13 addons at 100%, 4 above 85% | 21 | settled (documentation-§9 SHOULD); laggards are audit-debt: AT 12/31, BL 16/46, LH 22/107, PM 3/32 |
| E9-02 | Section banners `-- ── X` 21/21, `-- -----` 16, `-- ===` 2 | 21 | below-bar (no cost) |
| E9-03 | `enable-nolib-creation: no` in `.pkgmeta` (AT, AM, CM, PFE, PC, RM) | 6 | below-bar (packager default; no cost) |
| E9-04 | `<Major>Setup.lua`, split `enUS_<Topic>.lua`, `docs/seed-research/`, `docs/validate-seeds.md`, `docs/superpowers/research/`, `.pytest_cache`, `tools/`; `vetoedFromResetAll` (12) and `Diagnostics.lua` `identity` (12) come from the context pack | many | settled (layout-§1, localization-§6, documentation-§3, clients-§10, packaging v2.124.0) |
| E9-05 | `Bindings_Mainline.xml` | 1 (CT) | vote: *A per-client bindings shape* (no growth) |
| E9-06 | BL `.pkgmeta:7` lists `.gitignore` with no `.gitignore` in the repo | 1 | audit-debt (packaging: "an entry binds only when the entry exists") |

## Category 10 — Tooling gaps

| ID | Finding | Repos | Outcome |
|---|---|---|---|
| E10-01 | No kit gate for lint's "no blanket ignore"; 12 private `test_lintconfig.lua` | 12 | **live** with E1-01 → P-10 (+ *Kit gates* item, P-13) |
| E10-02 | No kit gate for preview-mode's sample-name rule (anti-pattern #128); 15 private `test_sample_names.lua` (1,492 lines); 6 addons with none (BL, IS, LH, OR, WG, TC) | 15 | **live**, library-first → P-13 (*Kit gates*) |
| E10-03 | No kit gate for documentation-§1/§3 doc shape; 13 private `test_doc_structure.lua` / `test_docs.lua` (4,205 lines) | 13 | **live**, library-first → P-13 (*Kit gates*) |
| E10-04 | testing-§8 MUSTs a real library-absent load and the kit ships no builder (= E2-12) | 10 | **live**, library-first → P-13 |
| E10-05 | The glyph guard is an opt-in helper (`testkit/glyphs.lua`), not a suite; 3 repos never call it | 3 (CT, IS, LKST) | **live**, library-first → P-13 (*Kit gates*); + audit-debt ×3 |
| E10-06 | = D-09: `libka0s-counts` covers 3 of the places the count is restated; anti-pattern #48 stale and unchecked | WowAddonStandards | **live** → P-12 (d) |
| E10-07 | packaging's strong check covers only root **dot**-entries; non-dot dev docs escape every check (= E1-02) | 3 shipping | **live** → P-09 (b) |
| E10-08 | *Kit gates* re-measured: toc-file-§5 path gate shipped (kit 68, 21/21); Slash-stub help row: no live instance (DW, PGFE clean); `.pkgmeta` `media/logos/` and "re-vendor implies bundle" still absent | — | **vote** (partial close) → P-13 |
| B-06 | Quirks-block integrity gate (category 4) | 2 + cost | **vote:** *Kit gates* → P-13 |

---

## Watch list (below bar)

**Retail quirks, one repo or not independent:** AT `SetBackdrop` no-op on an unchanged table (`midnight-quirks.md:275-284`); BL `QueryGuildBankTab` / `GetGuildBankMoney()` 0 when closed (`:288-299`); LH `Enum.ItemBind` mis-reports item 278014, `…_UNTIL_EQUIP` globals nil (`:273,284`), collapsed currency headers hide children (`:316`; CL's Forever source-only version not combined), `CHALLENGE_MODE_START` no re-fire on zone-back (`modules/Attribution.lua:408`); MM `sourceDisplayType` None for enemies (`:332-349`), glide events boolean arg1 (`:389-393`); PFE `UnitIsUnit` on a compound token always secret (`:267,324`; RM, KC defensive only), `UnitExists` compound token secret (`:310-312`); KC `GetSpellInfo().castTime` secret in combat (`:377`), `Mixin` not `setmetatable` on a widget (`:368`); WG `SetItemRef` fall-through (`:255,344`; AM's `_dev` log is the same investigation), `CastSpellByID` protected (`:415`), AceGUI width 0 in a Settings canvas (`:295-310`); AM `SetOwner` under `DisableUntrustedLayoutScriptsTemplate` (`:396-399`), Edit Mode buff frame `Hide()` (`:777`), Slug outline black (`:957`), no `CreateFontString` sublevel (`:961`), auto-sized padding (`:554-562`); CM stored macro icon over `#showtooltip` (`:311`, ruled trivial 2026-11-06); BL default font lacks ▲▼ (`:354`, debug-logging-§2 sanctions the workaround); QC secret `GetRaidTargetIndex` (`:256-264`, source).

**Forever quirks, one repo** (listed into forever-quirks-§5 by P-02, as §1 requires): CL tainted
`ToggleCharacter("PaperDollFrame")` taints `CharacterFrame:OnShow` (`forever-quirks.md:392-401`, 70888; a Forever
witness for events-frames-taint-§10), `ToggleCharacter("SkillFrame")` silent, the tab is `SkillsFrame`
(`:385-391`); CT `curve:Evaluate(secret)` raises (`:302-309`, 70888), `string.format("%d", secret)` secret string
(`:292-293`), pet folded into the owner's meter source (`:232-262`), EnemyDamageTaken keyed by `sourceCreatureID`
(`:273-285`); OR ammo slot a reference, `GetInventoryItemsForSlot(0)` empty (`:208-216`); RM nameplate on WORLD
strata level 100 (`:205-214`), talented `maxRange` (filed in `midnight-quirks.md:284-289`), 0-0 melee always in
range (filed in `midnight-quirks.md:266-282`); KC class ids skip 6 and 10 (`:210`, source), `notInterruptible`
nilable (`:218`, source); DW `lootListKey` replaces `lootListID` (`:205`); LH + BL bank-as-bags / keyring / late
bank / no `GetCoinTextureString` (one witness: shared port research and rulings; probe results empty); LH, TC, IS
`TooltipDataProcessor` on Forever (unmeasured); DW vs RM which talent event fires (both unmeasured); IS's 3 and TC's
~14 probes (nothing measured).

**Other:** B-15 register triggers; B-16 frame-layering-§4 preview stand-in; TC-04 release-record timing; C-18
Ka0s asset names vs localization-§5; C-19 LibKa0s#132; C-20 provisional smoke results; C-21 share-string codec;
D-15 subject-line re-vendor; E2-06 generator `--check` (AM, OR, PM); E9-02, E9-03; `minimapStore()` written twice
per repo in 11 repos (harmless).

## Per-repo audit debt

| Repo | Debt |
|---|---|
| AbsorbTracker | B-01 timer; D2 restatements, D3 Interface section; E9-01 headers 12/31; events-frames-taint-§8 sites outside its register row (4 audit dates); E2-05 hand chat capture; AT#23 RenderGrid re-check |
| AuraMaster | B-01; D2; D7 bare `GetWeaponEnchantInfo` on Forever; Q-C1 internal contradiction |
| BankLedger | B-01; D2; E9-01 16/46; E9-06 `.gitignore` line with no file; E2-05 (25 test files) |
| CharacterLedger | SM-08 superpowers pair (P-08); SM-02 conformance walk; E1-01/E1-02 template defects (P-09, P-10) |
| CombatTrail | **never audited; review generic**; B-01; D6 `Secrets.lua:10` contradiction; E10-05 no glyph guard |
| ConsumableMaster | B-01; D2; D4 stale `SettingsPanel` text; CM#17 reason inferred |
| DropWatcher | DRW-04 conformance walk; DRW-16 re-vendor bundle; DRW-17 packaging; D2; C-20 provisional smoke results |
| ItemSearch | IS-22 re-vendor bundle; IS-25 unfiled kit limit; E1-01/E1-02; E10-05 no glyph guard |
| KickCD | B-01; D2 |
| LibKa0sSkinTester | **never audited, never reviewed, issue store never swept**; does not carry B-01; E10-05 no glyph guard |
| LootHistory | B-01; D2; E9-01 22/107; E2-05 |
| MultiMeters | B-01; D2; E2-05 |
| OutfitterReborn | OR-08 packaging flap; OR-10b conformance walk; D2; **issue store never swept** |
| PanelMaster | B-01; D3; E9-01 3/32; PM#24 closable |
| PartyFrameEnhanced | B-01; D2, D3; E2-05 |
| PremadeGroupsFilterExtension | B-01; audited at v2.78.0 (48 minors back); `CLAUDE.md:24` snapshot line |
| PrettyChat | B-01; D3 |
| QuickComms | B-01; D3 |
| RangeMaster | RM-01 dropped quirks block (fixed); RM-03 conformance walk; Forever findings misfiled in `midnight-quirks.md` |
| TradeCraft | TC-16/16a callback registries (P-06); TC-22 packaging; TC-04/TC-21 release record; E1-01/E1-02 |
| WhatGroup | B-01; D2; WG#7 #9 #10 #11 empty rationale, WG#5 inferred, WG#24 `compat-§1` |
| WowAddonStandards | anti-pattern #48 stale count (P-12 d); forever-quirks "SkillMaster" (P-02) |
