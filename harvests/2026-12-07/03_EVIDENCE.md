# Harvest 2026-12-07 — 03 Evidence

The verbatim excerpts and citations the findings in `02_FINDINGS.md` rest on. Parts A–E are the five read-only
sweeps of this run, kept as their agents wrote them on 2026-12-07; Part F is the three open WowAddonStandards
issues as `gh issue list --json` returned them. Citations of the form `Repo path:line` are to the working trees
on 2026-12-07 and are historical from the day after: pin them with the repos' heads on that date
(`01_COLLECTION_STATE.md`).

**Read the sweeps against v2.126.0.** The sweeps resolved their findings against the local checkout at
**v2.125.0**; the checkout was fast-forwarded to **v2.126.0** before this bundle was written. Where a sweep calls
something *live* that v2.126.0 settled, `02_FINDINGS.md` says so and wins: D-01 (Recipes and the 30 / 110
recount), D-02 (`ForeverDB_Full` / `LoadFull()`), D-09's count **failure** (its coverage gap stays live), D-14
(TradeCraft unrostered), Part E's "check-standard.sh FAILS today" headline, and Part B's "TradeCraft (unrostered)"
labels. Part D's D-08 citation `library-stack.md:124` is line 125 at v2.126.0; its `:134-143` is `:135-143`.

Where one quirk was written up several times, Part A quotes every version and marks the deepest (the
*Evidence* list under each Q-R / Q-F heading names the deepest first).

---

# Part A — Client quirks, both catalogs (category 3)


**Read.** Both catalogs in full: `standards/standards/client-quirks.md` (Retail, 240 lines) and
`standards/standards/forever-quirks.md` (Forever, 183 lines), plus events-frames-taint-§2, §8 and §10.
I also read the 2026-11-06 harvest's quirk evidence (03_EVIDENCE Part A and its one-repo watch table)
and 06_OUTCOME (P-05).

**The 21 repos.** These are the 20 rostered addons plus TradeCraft: AbsorbTracker, AuraMaster,
BankLedger, CombatTrail, ConsumableMaster, DropWatcher, ItemSearch, KickCD, LibKa0sSkinTester,
LootHistory, MultiMeters, OutfitterReborn, PanelMaster, PartyFrameEnhanced,
PremadeGroupsFilterExtension, PrettyChat, QuickComms, RangeMaster, CharacterLedger, WhatGroup and
TradeCraft.

**The 36 quirks files.** Every file carries both markers. I extracted only the text below
`<!-- END VENDORED -->`, about 3,500 own-section lines in all.
- 18 `docs/midnight-quirks.md`: AbsorbTracker, AuraMaster, BankLedger, CombatTrail, ConsumableMaster,
  DropWatcher, KickCD, LibKa0sSkinTester, LootHistory, MultiMeters, OutfitterReborn, PanelMaster,
  PartyFrameEnhanced, PremadeGroupsFilterExtension, PrettyChat, QuickComms, RangeMaster, WhatGroup.
- 18 `docs/forever-quirks.md`: AbsorbTracker, AuraMaster, BankLedger, CharacterLedger, CombatTrail,
  ConsumableMaster, DropWatcher, ItemSearch, KickCD, LibKa0sSkinTester, LootHistory, OutfitterReborn,
  PanelMaster, PartyFrameEnhanced, PrettyChat, QuickComms, RangeMaster, TradeCraft.

**Other sources.** Comment and code greps over core/, modules/ and settings/ (libs/ and tests/_kit/
excluded), the Compat and Secrets modules where a finding pointed at them, the four
`docs/forever-probes.md` files (BankLedger, DropWatcher, KickCD, LootHistory), and DropWatcher's
Forever port research.

**Could not read.** Nothing was blocked.

**Standing note.** The local WowAddonStandards checkout is at v2.125.0, but `origin/master` is already
at **v2.126.0** (`a390e6c`, which adds TradeCraft to the roster as a Forever addon). v2.126.0 does not
touch either catalog or events-frames-taint (`git diff e2437dd origin/master`). So TradeCraft counts
as **rostered upstream**: its quirks block is stamped v2.126.0 and every other addon's v2.124.0. Both
stamps carry the same catalog text, because neither catalog has changed since v2.117.0.

---

## 0. Rollout debt (not harvest findings)

| # | Debt | Repos |
|---|---|---|
| D1 | **The files match Clients in every repo.** All 15 Retail · Forever addons carry both files: AbsorbTracker, AuraMaster, BankLedger, CombatTrail, ConsumableMaster, DropWatcher, KickCD, LibKa0sSkinTester, LootHistory, OutfitterReborn, PanelMaster, PartyFrameEnhanced, PrettyChat, QuickComms, RangeMaster. The 3 Retail addons carry `midnight-quirks.md` only: MultiMeters, PremadeGroupsFilterExtension, WhatGroup. The 3 Forever addons carry `forever-quirks.md` only, with no retired `midnight-quirks.md`: ItemSearch, CharacterLedger, TradeCraft. | none missing or misplaced |
| D2 | **Own sections restate behaviors the block already carries**, against client-quirks-§1 ("MUST NOT restate"). This is the P-05 prune (sync-docs) that the 2026-11-06 harvest left owed. Worst cases: DropWatcher `midnight-quirks.md:260-271` (secret boolean, realm, enum renumbering, restriction state, `|4` grammar), KickCD `:300-323,343-364,376` (the DurationObject table, zeroed object, notInterruptible split, empowered casts, suppressed `UNIT_SPELLCAST_SUCCEEDED`), PartyFrameEnhanced `:253-372`, ConsumableMaster `:256-274,288-301`, AbsorbTracker `:252-302`, MultiMeters `:261-273,324-330,395-400`, OutfitterReborn `:262-292`. The unknown-event raise is restated in 8: AbsorbTracker, AuraMaster, BankLedger, ConsumableMaster, LootHistory, MultiMeters, PartyFrameEnhanced, WhatGroup. | 12: the ten above plus AuraMaster and WhatGroup (`OpenToCategory`, combat state) |
| D3 | **An "Interface line — track both clients' builds" section sits inside the own quirks section.** It is TOC guidance, not a quirk. | 5: AbsorbTracker `:326`, PanelMaster `:255`, PartyFrameEnhanced `:406`, PrettyChat `:248`, QuickComms `:292` |
| D4 | **Stale quirks text.** ConsumableMaster `midnight-quirks.md:351` says `Helpers.SetRenderer`'s panel `OnShow` "closes `SettingsPanel`" in combat. That is anti-pattern #88. The code no longer does it: no `SettingsPanel:Close` or `HideUIPanel(SettingsPanel)` anywhere in settings/, core/ or modules/. So this is doc drift, not live code. | ConsumableMaster |
| D5 | **forever-quirks still names "SkillMaster" 8 times**, as its Source, in the §5 bullets and in its *Why*. The repo was renamed Ka0s Character Ledger in v2.122.2 (`b83f039`). Patch fix in the standard. | WowAddonStandards |
| D6 | **CombatTrail contradicts itself.** `core/Secrets.lua:10` lists "NumericRuleFormatter:FormatNumber" among the things a secret may be handed. Its own Forever probe (`forever-quirks.md:287-291`) and MultiMeters (Q-R2) measured that it refuses one. | CombatTrail |
| D7 | **A knock-on bug from a §5 finding.** AuraMaster ships on Forever but reads the bare `GetWeaponEnchantInfo` (`modules/EmptyWatch.lua:227-228`). forever-quirks-§5 (CharacterLedger) records that this global does not exist on Forever. The read degrades to nil ("not knowable"), so nothing crashes, but on Forever the empty-enchant prediction never answers. | AuraMaster |

---

## 1. Findings table

Outcome values: **live**; **live-patch** (a deepening, no rule change); **below-bar** (watch list);
**settled** (already cataloged); **contested** (goes to an open-probe list).

| ID | Finding | Client measured | Routed to | Repos | Outcome | Lands |
|---|---|---|---|---|---|---|
| Q-R1 | While auras are secret (every combat, the open world included), the aura readers **raise** for tainted code. This covers `GetAuraDataByIndex`, `GetUnitAuras` and `GetAuraSlots`: "Auras cannot be accessed when secret while tainted". The `UNIT_AURA` payload's `addedAuras` arrives secret. | Retail | Retail | 2: AuraMaster (measured, deepest), OutfitterReborn. Also QuickComms (source only), ConsumableMaster (handles it; cites the Forever catalog) | **live** | client-quirks-§2 (new entry) |
| Q-R2 | `C_StringUtil` number-formatter instances refuse a secret: `FormatNumber` is `AllowedWhenUntainted`. `AbbreviateNumbers` (`AllowedWhenTainted`) takes one, with an optional `CreateAbbreviateConfig`. | Retail | Retail | 2: MultiMeters (deepest on Retail), CombatTrail (Retail screenshot) | **live** | client-quirks-§2 (new entry) |
| Q-R3 | An addon-supplied font file loads lazily. Text drawn in it before the load is blank and measures 0 or nil, and stays blank until it is written again. Drawing on a **shown** frame loads the font. `PLAYER_ENTERING_WORLD` fires while the loading screen is still up, and `LOADING_SCREEN_DISABLED` fires when it ends. | Retail | Retail | 3: AuraMaster (measured 2026-09-27, deepest), RangeMaster, DropWatcher (code) | **live** (was one-repo on 2026-11-06) | client-quirks-§5 (new entry) |
| Q-R4 | A touch on Blizzard's secure surface during boot taints the GameMenu buttons, and Logout then raises `ADDON_ACTION_FORBIDDEN … 'callback()'`. Seen with a `StaticPopupDialogs` write at file load, a `SecureActionButtonTemplate` created at login, and a `UISpecialFrames` insert at login. | Retail | Retail | 2: WhatGroup (deepest), LibKa0sSkinTester. The mechanism is contradicted by LootHistory's source read | **live** (behavior); mechanism → §6 | client-quirks-§4 (new entry) + §6 |
| Q-R5 | Range readers in combat. `CheckInteractDistance` and `C_Item.IsItemInRange` are blocked for insecure code in combat on a unit the player cannot attack (the 10.2 rule), and range answers (`CheckInteractDistance`, `UnitInRange`) can arrive secret. | Retail | Retail | 3: RangeMaster (deepest, docs-cited), DropWatcher, PartyFrameEnhanced (`UnitInRange` secret) | **live**, weak (*not measured*) | client-quirks-§4 (new entry) |
| Q-R6 | A **non-boolean** secret may be tested against `nil`. Five repos build on this. Whether a *truth test* (`if s then`, `s or 0`) on one is safe is contested between repos. | Retail | Retail | 5: MultiMeters (deepest), CombatTrail, OutfitterReborn, PartyFrameEnhanced, KickCD | **live** (the `== nil` half) + **contested** (truthiness) | client-quirks-§2 (sentence in "A secret boolean…") + §6 probe |
| Q-R7 | Restriction scope. Values are readable out of combat inside a dungeon or key: auras between pulls (with the Map type still active) and meter values and GUIDs between packs. Secrecy follows the Combat type. | Retail | Retail | 2: AuraMaster (measured 12.1.0), MultiMeters | **live-patch** | client-quirks-§3, the `ADDON_RESTRICTION_STATE_CHANGED` entry |
| Q-R8 | `GUILDBANKFRAME_CLOSED` registers and never fires either (12.0.7), not only `_OPENED`. | Retail | Retail | 1: BankLedger, which is the entry's own Source | **live-patch** (deepens the entry from its Source repo) | client-quirks-§3, silent-event entry |
| Q-F1 | In combat on Forever the **meter values are secret** (plain again by combat end + 2 s), while **cast spell IDs and castGUIDs stay plain**. The meter's `creatureName` is secret in combat. | Forever 1.60.1 (70888) | Forever | 1: CombatTrail | **live**: one-repo engine bar (mirrors client-quirks-§2); **resolves most of the forever-quirks-§5 probe** | forever-quirks-§3 (new entry); §5 bullet shrinks to the pet GUID |
| Q-F2 | The aura read raises **in combat** on Forever, every index and every filter walk, and reads plain out of combat. That makes §3's "combat edge is assumed" a measured edge. | Forever (71139) | Forever | 1: CombatTrail | **live-patch** (deepens a §3 entry) | forever-quirks-§3, the `GetBuffDataByIndex` entry |
| Q-F3 | A frame anchored to `GameTooltip` answers a **secret width** on Forever, and arithmetic on it raises. | Forever (70888) | Forever | 1: CharacterLedger | **live**: one-repo engine bar (mirrors client-quirks-§2 "secret geometry"). Flips a forever-quirks-§2 row from *assumed* to *measured* | forever-quirks-§3 (new entry) + §2 table |
| Q-F4 | The client number formatters raise on a secret from addon code; `AbbreviateNumbers`, `FloorToNearestString`, `RoundToNearestString` and `TruncateWhenZero` take it. | Forever (70888) | Forever | 1: CombatTrail | **live if Q-R2 is accepted** (one-repo engine bar); otherwise below-bar, listed in §5 | forever-quirks-§3 |
| Q-F5 | On Forever a class has **one class-wide spec**: `GetSpecializationInfo` answers a pseudo spec named for the class (Hunter 1485, no icon). The talent trees are `C_Traits` groups, and `GetNumTalentTabs` / `GetTalentTabInfo` are absent. | Forever (70862) | Forever | 2: CombatTrail (in-game probe, deepest), KickCD (DB2 `ChrSpecialization`). DropWatcher repeats the fact without naming a source | **live**: new-to-Forever, 2-repo bar | forever-quirks (new subsection, §5 renumbers) |
| Q-F6 | On Forever **every spell rank is its own spell ID** (Kick 1766-1769). Whether a superseded rank still answers known or in range is not measured. | Forever (DB2 wowf 1.60.1) | Forever | 2: KickCD (deepest), RangeMaster. AuraMaster's spell rulings list per-rank IDs too | **live**, weak | same new forever-quirks subsection |
| Q-F7 | Forever names: a surname cannot hold a hyphen (the owner, 2026-11-24). | Forever | Forever | 1: LootHistory | **live-patch** (a fact under the owner-ruled §4) | forever-quirks-§4 |
| Q-F8 | Forever `C_DamageMeter`: the player source carries no `amountPerSecond` **in combat either** (`dps nil`). §5 says "out of combat". | Forever (70888) | Forever | 1: CombatTrail | **live-patch** (deepens a §5 bullet) | forever-quirks-§5 |
| Q-C1 | **Contradiction inside AuraMaster** on `ADDON_RESTRICTION_STATE_CHANGED`'s second argument. `midnight-quirks.md:286` records "`(type, active)`"; `docs/debug.md:290` logs `active=<0|1|2> (Enum.AddOnRestrictionState: 0 inactive, 1 active, 2 activating)`. | Retail | Retail | 1 | **lead** for the existing client-quirks-§6 probe (not a resolution) | client-quirks-§6 |
| Q-C2 | `string.format("%d", secret)` returns a secret string on Forever (measured). KickCD records `:format("%.1f", secret)` raising on Retail. MultiMeters lists `string.format` as permitted. | Forever (measured) / Retail (unmeasured) | Forever, as one-repo | 1 Forever | **below-bar**; not in forever-quirks-§5. A **lead** for client-quirks-§6's specifier probe. It cannot resolve that probe, which is a Retail probe | forever-quirks-§5 list |

Nothing this pass contradicts a catalog entry. OutfitterReborn's earlier contradiction of
events-frames-taint-§8 (F3-10, 2026-11-06) is gone: `midnight-quirks.md:266-268` now says `..`
"propagates the secretness".

**Open probes measured.**
- **Partly resolved:** forever-quirks-§5, *Secret values in combat on Forever* (Q-F1).
- **Resolved:** the combat edge assumed in forever-quirks-§3's aura entry (Q-F2).
- **Still open:** all three client-quirks-§6 probes.
  - `string.format`: no Retail measurement, only the Forever lead (Q-C2).
  - The restriction payload: one internal lead (Q-C1).
  - `SetAllPoints` on a secure button: OutfitterReborn's smoke row O11 is still owed
    (`docs/known-limitations.md:138`, `docs/smoke-tests.md:88`).

---

## 2. Live findings: evidence and drafted entries

### Q-R1. Aura readers raise for tainted code while auras are secret (Retail)

**Evidence**
- AuraMaster `docs/midnight-quirks.md:276-285` (deepest; measured): "Measured in-game, client 12.1.0
  (120100), 2026-09-18 … `ShouldAurasBeSecret()` answered true in **every** combat context, the open
  world included … `C_UnitAuras.GetAuraDataByIndex`, `GetUnitAuras` and `GetAuraSlots` **raised on every
  call** (7,500 calls, 0 readable ids) with *"Auras cannot be accessed when secret while tainted by
  '<addon>'"* … The `UNIT_AURA` payload table itself arrived plain, but its `addedAuras` was secret".
- OutfitterReborn `modules/States.lua:14`: "While an add-on restriction is active the aura getters raise,
  so they are not called at all and every aura state reads false." Also `tests/test_secrets_states.lua:101`:
  "The mock's getters raise while restricted, as the client's do since 12.1."
- QuickComms `docs/midnight-quirks.md:279-288` (source only, both clients):
  "`SecretWhenAurasRestricted = true` on the event as a whole … `GetAuraCasterGUID` and
  `GetAuraDataByAuraInstanceID` are secret while the unit's auras are restricted."
- Already measured on Forever by 2 repos (forever-quirks-§3; CombatTrail `forever-quirks.md:330-332`).
  That §3 entry cites "client-quirks-§2, the secret-value family" as its Retail entry because the Retail
  catalog has no aura-read entry to cite.

**Why it is live.** The 2026-11-06 harvest held this as AuraMaster-only (03_EVIDENCE watch table:
"`ShouldAurasBeSecret()` true in every combat context; by-index aura APIs raise"). OutfitterReborn now
writes it up independently, so the bar is met.

**Drafted entry** (client-quirks-§2, after the secret-geometry entry):

> **While auras are secret, the aura readers raise rather than answer.** `C_Secrets.ShouldAurasBeSecret()`
> answers true in every combat context, the open world included, and while it does,
> `C_UnitAuras.GetAuraDataByIndex`, `GetUnitAuras` and `GetAuraSlots` raise "Auras cannot be accessed when
> secret while tainted by '<addon>'" on every call; the `UNIT_AURA` payload arrives, but its `addedAuras`
> is secret, so no aura id reaches addon code that way either. Out of combat every route reads, inside a
> dungeon between pulls too. *Measured:* 12.1.0 (120100), 2026-09-18, 7,500 calls. *Cost:* a scan that
> guards the return with `issecretvalue` never reaches the guard; the raise takes the whole pass down.
> *Do:* ask `ShouldAurasBeSecret` (or the restriction) before any aura read, `pcall` the read and treat a
> failure as "secret now", keep the last plain result, and catch up after combat; display auras in combat
> only through Blizzard's own engine. *Source:* AuraMaster `docs/midnight-quirks.md`, "Aura data is secret,
> and in 12.1 it is secret wholesale"; two repos (harvest <date>).

forever-quirks-§3's aura entry then cites this entry as its *Retail entry:*.

**Bump class.** Minor. An addon that reads auras in combat without a guard becomes non-compliant. The
fix is the guard plus a post-combat catch-up.

### Q-R2. Number-formatter instances refuse a secret; `AbbreviateNumbers` takes it (Retail)

**Evidence**
- MultiMeters `modules/Format.lua:455-462` (deepest on Retail): "THE FORMATTER INSTANCES REFUSE A
  SECRET. `FormatNumber` is documented `AllowedWhenUntainted` and addon code is always tainted, so every
  secret cell used to pay a raised, caught error … AbbreviateNumbers itself is `AllowedWhenTainted` and
  takes a cached `CreateAbbreviateConfig` object". Also `docs/compat-layer.md:216-218`.
- CombatTrail `docs/midnight-quirks.md:253-256` (Retail): "the owner's screenshot, 2026-11-13: mid-fight
  the HUD's live Damage read `24M` (the plain `AbbreviateNumbers` table …) and its live DPS `363477`
  (`FloorToNearestString`), so neither client formatter served a secret there either."
- Forever counterpart: CombatTrail `docs/forever-quirks.md:287-293`, which measured the raise text
  "Secret values are only allowed during untainted execution for this argument" from `FormatNumber`.

**Drafted entry** (client-quirks-§2):

> **The `C_StringUtil` number formatters refuse a secret; `AbbreviateNumbers` takes it.** A formatter
> instance (`CreateAbbreviatedNumberFormatter`, `CreateNumericRuleFormatter`) is documented
> `AllowedWhenUntainted`, and its `:FormatNumber(n)` raises on a secret from addon code; `AbbreviateNumbers`
> is `AllowedWhenTainted` and formats one, and takes a `CreateAbbreviateConfig` object for its ladder.
> Without a config it drops decimals from 10M up ("24M"). *Measured:* the owner's in-combat screenshot,
> 2026-11-13 (12.1.5). *Cost:* a raise per secret cell per refresh, caught or not, and a display that falls
> back to a bare figure. *Do:* format a plain value with the instance and a secret one with
> `AbbreviateNumbers` (a config trusted only after it renders known plain values exactly); never divide or
> round a meter value in Lua. Handing a formatter to an engine binding (an aura engine's
> `SetApplicationCount`) is not this case: the engine calls it untainted. *Source:* MultiMeters
> `modules/Format.lua`, the formatter-instance header; two repos (harvest <date>).

**Bump class.** Minor. A secret handed to `FormatNumber` becomes a named failure; the fix is the
routing above.

### Q-R3. Addon fonts load lazily (Retail)

**Evidence**
- AuraMaster `docs/midnight-quirks.md:587-594` and `:602-614` (deepest; measured 2026-09-27): "WoW loads
  an addon-supplied font file … lazily: text first drawn in it before the load completes comes out empty,
  and stays empty until it is written again … Drawing text in the font on a **hidden** frame does not load
  it; drawing on a **shown** frame does." The A/B result: "**only Ka0s Prototype text ever blanked**".
  The loading-screen part is at `:637-639`: "`PLAYER_ENTERING_WORLD` is not that end: the client fires it
  while the loading screen is still up, and fires `LOADING_SCREEN_DISABLED` when it ends".
- RangeMaster `modules/Style.lua:104-105`: "an estimate from the size (a font that has not loaded yet
  measures 0)."
- DropWatcher `modules/CompactGroup.lua:515-516` and `modules/WindowGroup.lua:804-805`: "A piece's width …
  or nil while its font is not loaded."

**Drafted entry** (client-quirks-§5, after the template-less `FontString` entry):

> **An addon-supplied font file loads lazily, and text drawn before it loads stays blank.** A font a
> media pack or the addon registers (any path outside `Fonts\`) is loaded on first use; text first drawn in
> it before the load completes draws empty and measures 0 or nil, and stays empty until it is written
> again. Drawing on a hidden frame does not load it; drawing on a shown frame does. `PLAYER_ENTERING_WORLD`
> fires while the loading screen is still up; `LOADING_SCREEN_DISABLED` marks its end. *Measured:* an A/B
> with a cold `Cache`, 2026-09-27 (12.1). *Cost:* a label written once (an engine-written aura name, a
> one-shot layout width) stays blank or mis-sized for its whole life. *Do:* prime every addon font on a
> shown off-screen frame before drawing in it, prime again after `LOADING_SCREEN_DISABLED`, and treat a 0
> or nil width as "not yet" (estimate from the size) rather than as fact. *Source:* AuraMaster
> `docs/midnight-quirks.md`, "An addon font loads lazily"; three repos (harvest <date>).

**Bump class.** Patch, as reference data. It becomes minor only if the harvest makes priming a MUST,
which is not proposed here.

### Q-R4. A boot-time secure-surface touch taints the GameMenu buttons (Retail)

**Evidence**
- WhatGroup `docs/midnight-quirks.md:394-401` (deepest): "**Anything you do at PLAYER_LOGIN that touches
  Blizzard's secure surface taints Blizzard's GameMenu callbacks.** That taint surfaces as
  `ADDON_ACTION_FORBIDDEN ... 'callback()'` when the player clicks the GameMenu's Logout button … 1.
  **Creating a `SecureActionButtonTemplate` Button** … 2. **`tinsert(UISpecialFrames, …)`**". Line 403
  retracts settings registration as a cause: "a misdiagnosis".
- LibKa0sSkinTester `settings/Schema.lua:526-532`: "writing to `_G.StaticPopupDialogs` at file-load was
  tainting Blizzard's GameMenu callbacks (every click on Logout / Settings / Macros fired
  ADDON_ACTION_FORBIDDEN)". Also `settings/OptionsSetup.lua:319-323`: "Blizzard's GameMenu / Logout
  flows can dispatch a settings canvas's OnShow inside a secure-execute chain, and creating AceGUI
  frames there was tripping ADDON_ACTION_FORBIDDEN".
- **Contradicting mechanism.** LootHistory `docs/farm.md:178` (wow-ui-source@ab5cb850): "the game menu
  rebuilds its Log Out and Exit callbacks on every show". WhatGroup's explanation, that the closures are
  built once at boot, does not fit this.

**Drafted entry** (client-quirks-§4):

> **An addon's write to Blizzard's secure surface during boot can taint the game menu's buttons.** A
> `StaticPopupDialogs` entry written at file load, a `SecureActionButtonTemplate` created at login, or a
> `UISpecialFrames` insert at login has made Logout (and Settings, Macros) raise
> `ADDON_ACTION_FORBIDDEN … 'callback()'`, attributed to the addon, on a fresh `/reload` with no use of the
> addon. Registering a settings category at login does not (options-ui-§10 keeps that at login). *Measured:*
> not stamped; reproduced and fixed in two repos (WhatGroup INSTALL-3/4). *Cost:* the player cannot log
> out from the menu, and the error names the addon. *Do:* create popups, secure buttons and
> `UISpecialFrames` entries on first use, not at load; build a settings canvas's body on the frame after
> its `OnShow`, not inside it. Why the taint reaches the menu is contested (§6). *Source:* WhatGroup
> `docs/midnight-quirks.md`, "Lazy popup and secure button"; two repos (harvest <date>).

Also add a §6 bullet. **The game menu's taint path:** two repos describe callbacks captured once at
boot, and one reads Blizzard's source as rebuilding them on every show. A probe that touches the surface
*after* the menu has been shown once would settle it.

**Bump class.** Minor if worded as a MUST (a `StaticPopupDialogs` write at file load becomes
non-compliant; the fix is lazy registration). Patch if kept as catalog reference data.

### Q-R5. Range readers in combat (Retail; weak)

**Evidence**
- RangeMaster `docs/midnight-quirks.md:258-265` (deepest): "`C_Item.IsItemInRange` and
  `CheckInteractDistance` are blocked for insecure code in combat on a friendly or other unattackable
  unit (the 10.2 rule); hostile units are fine. *Measured:* not measured; Blizzard's generated docs for
  Retail 12.1.5 (build 70783) and LibRangeCheck-3.0's `InCombatLockdownRestriction`."
- DropWatcher `docs/midnight-quirks.md:279`: "`CheckInteractDistance` is not to be called by addon code
  in combat, and its answer may be secret." Also `core/Compat.lua:623` ("A secret answer is out of
  range").
- PartyFrameEnhanced `docs/midnight-quirks.md:329`: "`UnitInRange` can answer a secret boolean in
  combat."

**Drafted entry** (client-quirks-§4):

> **Range checks are refused or secret in combat.** `CheckInteractDistance` and `C_Item.IsItemInRange` are
> blocked for insecure code in combat on a unit the player cannot attack (`ADDON_ACTION_BLOCKED`); on a
> hostile unit they answer. `UnitInRange` and `CheckInteractDistance` can answer secret in combat.
> *Measured:* not measured; Blizzard's generated API documentation, 12.1.5 (build 70783). *Cost:* a blocked
> action per check, or a secret compared. *Do:* in combat, ask spell range only on a unit `UnitCanAttack`
> says no to; read a secret range answer as out of range, or hand it to `SetAlphaFromBoolean`. *Source:*
> RangeMaster `docs/midnight-quirks.md`, item and interact checks; three repos (harvest <date>).

**Bump class.** Patch, as reference data.

### Q-R6. A non-boolean secret may be tested against nil; truthiness is contested (Retail)

**Evidence for `== nil`** (five repos)
- MultiMeters `docs/ARCHITECTURE.md:250-253` (deepest): "a **non-boolean** secret may still be tested
  for nil-ness, which is why `== nil` appears everywhere a truth test would be natural — `value or 0` is a
  truth test and raises; `value == nil and 0 or value` does not." Also `core/Secrets.lua:318-319`.
- CombatTrail `core/Secrets.lua:12-13`: "A NON-boolean secret may be tested for nil-ness".
- OutfitterReborn `core/Secrets.lua:12`, the same sentence.
- PartyFrameEnhanced `docs/midnight-quirks.md:270-271`: "Nil-ness of a return is never secret either,
  which is what makes `if name then` and the stale-bar check safe". Also `modules/CastBars.lua:228-229`
  (`if not UnitCastingInfo(el.unit) …`).
- KickCD `docs/midnight-quirks.md:349`: "a plain truthy check on the API's `name` return (safe, even when
  secret)".

**The contradiction.** MultiMeters says a truth test on a non-boolean secret raises. PartyFrameEnhanced
and KickCD rely on `if name then` working on a possibly secret string, in shipped combat paths.

**Drafted text.** First, a sentence appended to client-quirks-§2, "A secret boolean cannot be tested at all":

> A **non-boolean** secret (a string, a number, a table) may be compared with `nil` (`v == nil`,
> `v ~= nil`): nil-ness is never secret, and five repos build iteration and stale checks on it.

Then a client-quirks-§6 bullet:

> **A truth test on a non-boolean secret.** One repo records `value or 0` raising on a secret number; two
> branch `if name then` on a possibly secret cast name in shipped combat paths. Probe `if s then`, `not s`
> and `s or 0` in combat on a secret string (a cast name) and a secret number (`UnitHealth`). Until then
> compare with `nil`.

**Bump class.** Patch.

### Q-R7. Restriction scope: readable out of combat inside a dungeon (Retail; patch)

**Evidence**
- AuraMaster `docs/midnight-quirks.md:285-289` (measured 12.1.0): "Out of combat every route read every
  id and name, inside a dungeon between pulls too … Type `4` went active on entering a dungeon and did
  not clear, yet auras stayed readable there out of combat."
- MultiMeters `docs/midnight-quirks.md:324-326`: "Secrecy keys off `Combat`, not `ChallengeMode`.
  Between packs in a key the values and the GUIDs are fully readable".
- The opposite phrasing appears in DropWatcher `:260` and PartyFrameEnhanced `:255-256` ("combat,
  instances, encounters, PvP"). These are unmeasured generalizations.

**Drafted text.** Append to client-quirks-§3's `ADDON_RESTRICTION_STATE_CHANGED` entry, after "gone
active on entry and not cleared":

> — yet auras, meter values and GUIDs stayed readable out of combat inside the dungeon and between packs
> of a key; secrecy followed the Combat type (AuraMaster, MultiMeters).

**Bump class.** Patch.

### Q-R8. `GUILDBANKFRAME_CLOSED` is silent too (Retail; patch)

**Evidence.** BankLedger `docs/midnight-quirks.md:256-257`: "`GUILDBANKFRAME_OPENED` is a **valid name
that registers without complaint and never fires** on 12.0.7. So is `GUILDBANKFRAME_CLOSED`." Also
`modules/Ledger.lua:819`.

**Drafted text.** In client-quirks-§3, change "`GUILDBANKFRAME_OPENED` registers and never fires" to
"`GUILDBANKFRAME_OPENED` and `GUILDBANKFRAME_CLOSED` register and never fire".

**Bump class.** Patch.

### Q-F1. Secret values in combat on Forever: meter secret, casts plain (Forever)

**Evidence.** CombatTrail `docs/forever-quirks.md:264-271`: "*Client:* Forever (1.60.1, build 70888).
*Measured:* `/ct probe`, four solo Hunter fights, 2026-11-11: at combat+5s the player's source total read
secret, and by afterCombat+2s plain; every cast heard in combat (22 in one fight, 11 of them the pet's; 23
in a pet-only fight) had a plain spell ID and a plain castGUID … Whether the pet's GUID is secret in
combat is still not measured." Also `:247-249`: "in combat every row's name is `<secret>`".

**What it resolves.** forever-quirks-§5 still says: "Whether meter values, cast spell IDs, castGUIDs and
a pet's GUID are secret in combat on Forever is not measured". Three of those four are now measured.

**Drafted entry** (forever-quirks-§3):

> **In combat the damage meter is secret and the casts are not.** *Client:* Forever (1.60.1, build 70888).
> *Measured:* `/ct probe`, four solo fights, 2026-11-11: five seconds into combat the player source's
> `totalAmount` read secret, and two seconds after combat plain; every `UNIT_SPELLCAST_*` heard in combat
> (the player's and the pet's) carried a plain spell ID and a plain castGUID; every meter spell row's
> `creatureName` read secret. *Cost:* arithmetic or a comparison on a live meter value raises; a pet row
> cannot be told from the owner's in combat. *Do:* client-quirks-§2's rule for every meter value in combat;
> cast IDs may be keyed and compared. *Retail entry:* client-quirks-§2, the secret-value family. *Source:*
> CombatTrail `docs/forever-quirks.md`, "In combat on WoW Forever, the meter is secret and the casts are
> not"; promoted under §1's one-repo bar for an engine behavior.

The §5 bullet shrinks to: "Whether a pet's GUID is secret in combat on Forever is not measured."
Retail's catalog does not claim cast IDs are secret, so "casts plain" contradicts nothing.

**Bump class.** Patch.

### Q-F2. The aura read raises in combat and reads plain out of combat (Forever; patch)

**Evidence.** CombatTrail `docs/forever-quirks.md:311-334` (build 71139, `/ct diagnostics`, 2026-11-26):
`walks complete=5 incomplete=6 raised=280`, read as "Every in-combat walk raised at every index … The 5
complete walks are the out-of-combat ones … the auras on at the pull are read plain, and the only fades
logged sit at a death (out of combat)". It also records that every in-combat `UNIT_AURA` arrived with
the full-update shape.

**Drafted text.** In forever-quirks-§3's `GetBuffDataByIndex` entry, replace "(the combat edge is
assumed; …)" with:

> CombatTrail measured the edge (build 71139, 2026-11-26): `GetAuraDataByIndex` raised at every index in
> combat and read plain out of combat, and every in-combat `UNIT_AURA` carried the full-update shape, so no
> added or removed list was there to read instead.

**Bump class.** Patch.

### Q-F3. A tooltip-anchored frame answers a secret width on Forever (Forever)

**Evidence.** CharacterLedger `docs/forever-quirks.md:380-384` (build 70888, measured 2026-11-12): "The
row tooltip's bar, anchored to a `GameTooltipTextLeftN` line with `SetWidth(200)`, answered `GetWidth()`
as a secret number, and `Bar:Layout` raised 'attempt to perform arithmetic on a secret number value
(execution tainted by 'CharacterLedger')' on every hover (21x)."

The Retail mirror is client-quirks-§2, "A frame handed a secret has secret geometry": "a tooltip showing
hidden information has secret geometry". DropWatcher's Retail write-up of the same thing
(`midnight-quirks.md:261`) is a restatement and should be pruned (D2).

**Drafted entry** (forever-quirks-§3):

> **A frame anchored to `GameTooltip` can answer a secret width.** *Client:* Forever (1.60.1, build 70888).
> *Measured:* the owner's errors, 2026-11-12: a bar anchored to a `GameTooltipTextLeftN` line after
> `SetWidth(200)` answered `GetWidth()` secret, and the layout raised "attempt to perform arithmetic on a
> secret number value" on every hover. *Cost:* a raise per hover; the bar stops laying out. *Do:*
> client-quirks-§2's rule: never read geometry back from a frame under a tooltip; keep the width you set.
> *Retail entry:* client-quirks-§2, secret geometry. *Source:* CharacterLedger `docs/forever-quirks.md`,
> "The character panel and secret geometry"; promoted under §1's one-repo bar for an engine behavior.

In forever-quirks-§2's table, the row "a secret cannot be a table key; … secret geometry" splits:
secret geometry becomes **measured** (§3, build 70888), and the other two stay *assumed*.

**Bump class.** Patch.

### Q-F4. Number formatters on Forever (Forever; depends on Q-R2)

**Evidence.** CombatTrail `docs/forever-quirks.md:287-300` (build 70888): "In combat (secret): both
`CreateAbbreviatedNumberFormatter` and `CreateNumericRuleFormatter` instances raise 'Secret values are
only allowed during untainted execution for this argument' from `FormatNumber`, while
`AbbreviateNumbers`, `C_StringUtil.FloorToNearestString`, `RoundToNearestString`, `TruncateWhenZero` and
`string.format("%d")` each answer a secret string."

**Drafted entry** (forever-quirks-§3, only once Q-R2 is in):

> **The number-formatter instances refuse a secret here too.** *Client:* Forever (1.60.1, build 70888).
> *Measured:* `/ct probe`'s formatter trial, 2026-11-11, in combat: both instances' `FormatNumber` raised
> "Secret values are only allowed during untainted execution for this argument"; `AbbreviateNumbers`,
> `C_StringUtil.FloorToNearestString`, `RoundToNearestString` and `TruncateWhenZero` each answered a secret
> string. *Do:* client-quirks-§2's routing. *Retail entry:* client-quirks-§2, the number formatters.
> *Source:* CombatTrail `docs/forever-quirks.md`; one-repo bar.

**Bump class.** Patch.

### Q-F5. One class-wide spec; the talent trees are `C_Traits` groups (Forever; new to Forever)

**Evidence**
- CombatTrail `docs/forever-quirks.md:215-226` (deepest; in game): "*Measured:* `/ct probe`'s
  talent-tree lines, 2026-11-10, out of combat, on a Hunter. `GetNumTalentTabs` and `GetTalentTabInfo`
  are absent. `GetSpecialization` answers 1 and `GetSpecializationInfo` a class-wide pseudo spec (ID 1485,
  name 'Hunter', no icon) whatever the points. The classic trees are C_Traits' groups … with the points
  spent per group from `C_Traits.GetGroupCurrencyInfo`".
- KickCD `docs/forever-quirks.md:209` (DB2, independent of CombatTrail): "`ChrSpecialization` carries one
  class-named row per class (1482 Mage ... 1491 Warrior; 1493 is the pet spec); the three talent trees are
  talent groups with no spec id."
- DropWatcher `docs/forever-quirks.md:202` states the same fact. Its research
  (`docs/superpowers/research/2026-11-13-forever-port/04_DW_FOREVER_EXPOSURE.md:33`) tags 1485 "measured"
  without naming a source, so I do not count it as a third independent repo.
- Not included: which talent event fires. DropWatcher asserts `TRAIT_CONFIG_UPDATED` and
  `CHARACTER_POINTS_CHANGED`; RangeMaster `forever-quirks.md:222-224` says "unknown". Neither measured
  it.

**Drafted entry.** A new forever-quirks subsection, "Classes, specs and spell ranks", placed before the
open probes. §5 renumbers to §6; the ripple is client-quirks-§6's first bullet and forever-quirks-§1's
"listed in §5".

> **A class has one class-wide spec, and its talent trees are trait groups.** *Client:* Forever (1.60.1,
> build 70862). *Measured:* the owner's probe, 2026-11-10, a Hunter: `GetSpecialization` answered 1 and
> `GetSpecializationInfo` a pseudo spec named for the class (1485, "Hunter", no icon) whatever the points;
> `GetNumTalentTabs` and `GetTalentTabInfo` are absent; the three classic trees are `C_Traits` groups of the
> active config (`C_Traits.GetGroupDisplayInfoByTreeID`, points from `GetGroupCurrencyInfo`). The DB2
> `ChrSpecialization` (wowf 1.60.1) carries one class-named row per class, 1482-1491, and 1493 for pets.
> *Cost:* a table keyed by Retail spec ids finds no row; a per-spec record files every fight of a class
> under one spec. *Do:* key class data by class (and by tree where it matters); read the trees through the
> trait groups behind feature detection in the compat family, never `GetSpecializationInfo` on Forever.
> *Source:* CombatTrail `docs/forever-quirks.md`, the talent-tree entry; KickCD `docs/forever-quirks.md`,
> "One spec per class"; two repos (harvest <date>).

**Bump class.** Patch, as reference data.

### Q-F6. Every spell rank is its own spell ID (Forever; new to Forever; weak)

**Evidence**
- KickCD `docs/forever-quirks.md:212` (deepest): "Kick is 1766-1769, Earth Shock seven ids, Pummel 6552
  and 6554; whether a superseded rank stays known is unknown. A higher rank can cost far more". Also
  `core/SpellRanks.lua:17`.
- RangeMaster `docs/forever-quirks.md:215-221`: "**On WoW Forever a spell has one ID per rank.** Whether a
  rank-1 ID still answers `C_SpellBook.IsSpellKnown` and `C_Spell.IsSpellInRange` once a higher rank is
  learned is unknown … resolve every seed to the current rank by name at rebuild".

**Drafted entry** (same new subsection):

> **Every spell rank is its own spell ID.** *Client:* Forever (DB2 wowf 1.60.1). *Measured:* the DB2 spell
> tables (Kick 1766-1769, Pummel 6552 and 6554); whether a superseded rank still answers
> `C_SpellBook.IsSpellKnown` or `C_Spell.IsSpellInRange` is *not measured*. *Cost:* a seed list keyed by
> one rank reads not-learned, or never in range, once the next rank is trained, and a higher rank's cost
> differs. *Do:* store one row per ability and resolve it live to the highest known rank (by a rank table,
> or by `C_Spell.GetSpellInfo(name).spellID`), refreshed on `SPELLS_CHANGED` and `LEARNED_SPELL_IN_SKILL_LINE`.
> *Source:* KickCD `docs/forever-quirks.md`, "Every rank is its own spell id"; RangeMaster; two repos
> (harvest <date>).

**Bump class.** Patch.

### Q-F7 and Q-F8. Forever patches

- **Q-F7.** LootHistory `docs/forever-quirks.md:216`: "A surname cannot hold a hyphen: the game does not
  allow one (the owner, WoW Forever, 2026-11-24)." Add one sentence to forever-quirks-§4. It is why a
  realm cut on `-` finds nothing on Forever.
- **Q-F8.** CombatTrail `docs/forever-quirks.md:268-269`: "The source table carries no `amountPerSecond`
  on Forever either (`dps nil`), so the live DPS comes from the session's local row." In forever-quirks-§5,
  change "nil out of combat" to "nil in and out of combat (70888)".

---

## 3. Below bar: the watch list

### Forever, one repo

The last column says whether forever-quirks-§5 already lists the finding, as §1 requires.

| Finding | Repo:cite | In §5? |
|---|---|---|
| A tainted `ToggleCharacter("PaperDollFrame")` taints `CharacterFrame:OnShow` ("attempt to compare a secret number value" in `TextStatusBar.lua`). The fix is a secure `/click CharacterMicroButton`. This is a Forever witness for events-frames-taint-§10, which the Retail catalog does not carry, so it is new-to-Forever-catalog. | CharacterLedger `forever-quirks.md:392-401` (70888) | **no** |
| `ToggleCharacter("SkillFrame")`, the 1.12 name, silently does nothing; the tab is `SkillsFrame`. | CharacterLedger `:385-391` | **no** |
| `curve:Evaluate(secret)` raises "Secret values are only allowed during untainted execution". | CombatTrail `:302-309` (70888) | **no** |
| `string.format("%d", secret)` answers a secret string (lead for client-quirks-§6). | CombatTrail `:292-293` | **no** |
| The pet is folded into its owner's meter source, with a second Auto Attack row and `creatureName` "" vs the pet's name. | CombatTrail `:232-262` | **no** |
| The EnemyDamageTaken view has one row per enemy, keyed by `sourceCreatureID`, with no `sourceGUID`. | CombatTrail `:273-285` | **no** |
| Every in-combat `UNIT_AURA` has the full-update shape. | CombatTrail `:323-329` (71139) | **no** (folded into Q-F2) |
| The ammo slot is a reference; `GetInventoryItemsForSlot(0)` fills nothing. | OutfitterReborn `forever-quirks.md:208-216` (2026-11-28) | **no** |
| A nameplate sits on WORLD strata at level 100. | RangeMaster `:205-214` (2026-11-20) | **no** |
| `GetSpellInfo().maxRange` reports the talented range (41 at Hawk Eye 3/3). | RangeMaster `midnight-quirks.md:284-289` (Forever measurement filed in the Retail file) | **no** |
| A 0-0 melee spell answers in range from any distance (Raptor Strike, Attack). | RangeMaster `midnight-quirks.md:266-282` (2026-11-19/24, Forever case filed in the Retail file) | **no** |
| Class ids skip 6 and 10; a `1..GetNumClasses()` loop loses Druid. | KickCD `forever-quirks.md:210` (source) | **no** |
| `notInterruptible` is documented nilable. | KickCD `:218` (source) | **no** |
| `lootListKey` replaces `lootListID` (interface files only). | DropWatcher `forever-quirks.md:205` | **no** |
| The bank is bags (`CharacterBankTab_1..9`, 6-14); the warband bank is locked; `Keyring` (-1) is live; the bank loads late; there is no bare `GetCoinTextureString`. **These are not two independent witnesses.** LootHistory and BankLedger share one port research and one set of rulings (`Ka0sAddonsCommonTasks/docs/2026-11-22-LOOTHISTORY_BANKLEDGER_FOREVER_PORT`, R1/R5/R6/R8), and LootHistory's claim (`forever-quirks.md:202-203`) that BankLedger "is the second repo a harvest needs" does not survive that. OutfitterReborn's bank-enum entry reads the kit's enum (LibKa0s#101). Every probe Result line in both `forever-probes.md` files is empty, except the keyring-to-bank move (owner, 2026-11-24). | LootHistory `:209-215`, BankLedger `:207-214`, OutfitterReborn `:202-207` | **no**. List as one witness, unmeasured |
| Whether Forever's `TooltipDataProcessor` exists and takes the Item and Currency post calls. ItemSearch's mock asserts "which WoW Forever carries" with no measurement. | LootHistory `:218` (#34), TradeCraft `:296-301`, ItemSearch `tests/mock_tooltip_data.lua:12` | **no** |
| Which talent event fires on Forever (DropWatcher vs RangeMaster, both unmeasured). | DropWatcher `:202`, RangeMaster `forever-quirks.md:222-228` | **no** |
| ItemSearch's 3 probes (auction deposits, English node names, `LoadAddOn` of ForeverDB). TradeCraft's ~14 Professions-window probes. Nothing measured. | ItemSearch `:202-210`, TradeCraft `:202-352` | n/a (probes) |

**Misfiling.** RangeMaster puts two Forever-measured findings (talented range, the 0-0 melee spell) in
`midnight-quirks.md`. Under forever-quirks-§1 they belong in `forever-quirks.md`.

### Retail, one repo (or a second witness that is not independent)

- **AbsorbTracker** `midnight-quirks.md:275-284`: `SetBackdrop` is a no-op on an unchanged table
  identity. Still one repo.
- **BankLedger** `:288-299`: guild tabs need `QueryGuildBankTab`; `GetGuildBankMoney()` answers 0 when
  closed.
- **LootHistory** `:273,284`: `Enum.ItemBind` mis-reports item 278014; the `…_UNTIL_EQUIP` globals can be
  nil.
- **LootHistory** `:316`: currency headers that are collapsed hide their children. CharacterLedger
  `forever-quirks.md:303-307` describes the same trap on Forever, but from source only and on the other
  client, so the two are **not combined**.
- **LootHistory** `modules/Attribution.lua:408`: `CHALLENGE_MODE_START` does not re-fire on a zone-back.
  This is an instance of the client-quirks-§3 class.
- **MultiMeters** `:332-349`: enemies report `sourceDisplayType` None; the PvP dummy reports None plus
  WARRIOR. Also `:389-393`: the glide events carry a boolean in arg1.
- **PartyFrameEnhanced** `:267,324`: `UnitIsUnit` on a compound token is always secret. RangeMaster
  `modules/Anchors_Nameplate.lua:21` and KickCD `tests/test_debug_secrets.lua:72` treat it as possibly
  secret only defensively. Promote if a code comment counts as a write-up.
- **PartyFrameEnhanced** `:310-312`: `UnitExists` on a compound token can be secret.
- **KickCD** `:377`: `C_Spell.GetSpellInfo().castTime` is fully secret in combat.
- **KickCD** `:368`: use `Mixin`, never `setmetatable`, on a widget.
- **WhatGroup** `:255,344`: `SetItemRef` falls through for an unregistered link type. AuraMaster's
  `_dev/PLAN-2026-09-12-arch5-kit.md:212-215` logs the same investigation, so it is not independent.
- **WhatGroup**: `CastSpellByID` is protected (`:415`); AceGUI gets width 0 in a Settings canvas
  (`:295-310`).
- **AuraMaster**: `GameTooltip:SetOwner` refused under `DisableUntrustedLayoutScriptsTemplate`
  (`:396-399`); the Edit Mode buff frame's `Hide()` does not stick (`:777`); Slug outline is always black
  (`:957`); `CreateFontString` takes no sublevel (`:961`); auto-sized font padding (`:554-562`).
- **ConsumableMaster** `:311`: a stored macro icon overrides `#showtooltip`. Ruled trivial on 2026-11-06
  (Q28).
- **BankLedger** `:354`: the default font lacks ▲▼. debug-logging-§2 already sanctions the workaround.

### Contradictions to note, with no catalog change

- **Talent event on Forever:** DropWatcher vs RangeMaster (above). Neither measured.
- **CombatTrail internal drift:** `core/Secrets.lua:10` vs its own Forever probe (D6).
- **AuraMaster internal drift:** the restriction payload shape (Q-C1). Treat it as a lead.

---

## 4. Settled: already cataloged, so no action beyond the D2 prune

These own-section entries repeat a catalog entry and are no deeper than it:
- Secret booleans, `GetSpellCooldownDuration` objects, `notInterruptible`, empowered casts and the
  suppressed `UNIT_SPELLCAST_SUCCEEDED`: KickCD, which is itself the Source of most of these. KickCD's
  DurationObject table already is the catalog's measurement.
- The `party3pet` GUID and mount-state lag: MultiMeters.
- `Activating` before enforcement: MultiMeters, DropWatcher.
- Forbidden aura buttons, `CastingBarFrameTemplate`, `GetAlpha` after `SetAlphaFromBoolean`, and
  `UNIT_HEALTH` / `UNIT_NAME_UPDATE` on compound tokens: PartyFrameEnhanced.
- `|4` grammar and NBSP, and `GET_ITEM_INFO_RECEIVED` on cached items: ConsumableMaster, DropWatcher.
- `RETRIEVING_ITEM_INFO`: LootHistory.
- Realm spelling and enum renumbering: DropWatcher.
- The secure-anchor refusal: WhatGroup. Its §6 contest is still open.
- Escape proxy: WhatGroup.
- Secret geometry: AuraMaster (its Source), MultiMeters, DropWatcher.
- The combat-start lockdown gap: AbsorbTracker, KickCD, LootHistory, AuraMaster. events-frames-taint-§2
  holds it.
- `OpenToCategory`'s numeric ID: AbsorbTracker, ConsumableMaster, KickCD, WhatGroup. options-ui-§2
  holds it.
- The unknown-event raise: 8 repos (D2). events-frames-taint-§1 holds it.
- QuickComms `:256-264`, the secret `GetRaidTargetIndex` and `SetRaidTarget` restrictions (source, both
  clients). One repo, unmeasured; below bar, not new.

## 5. Count summary

- **Live:** 10 findings.
  - 6 Retail: R1, R2, R3, R4, R5, and R6's `== nil` half.
  - 4 Forever: F1 and F3 as engine mirrors, F5 and F6 as new-to-Forever entries.
  - F4 is conditional on R2.
- **Live-patch:** 5 (R7, R8, F2, F7, F8).
- **Contested, new §6 bullets:** 2 (R6 truthiness, R4 mechanism).
- **Probe leads:** 2 (Q-C1, Q-C2).
- **Below bar:** about 40 (§3).
- **Rollout debt:** 7 items (§0).

**Highest value.** Q-F1 and Q-F2 replace a Forever open probe and an assumed edge with measurements.
Q-R1 fills the Retail entry that forever-quirks-§3 has had to cite as "the family".

---

# Part B — The audit and review corpus (categories 0, 4, 5, 7)


**What was read.** 24 repos: the 20 rostered addons, TradeCraft (unrostered on local `master`), LibKa0s,
dev-copilot and WowAddonStandards. **97 audit bundles and 86 review bundles** on disk (DpsRace excluded).
**10 audits and 15 reviews are dated after the 2026-11-06 harvest**, and every one of them was read in full:
- Audits: CharacterLedger 11-10 and 11-28, RangeMaster 11-18, DropWatcher 11-28, ItemSearch 11-28 and
  11-28-2, OutfitterReborn 11-29, TradeCraft 12-04, 12-04-v0.2.0 and 12-07.
- Reviews: CombatTrail 11-10, QuickComms 11-11, RangeMaster 11-18, CharacterLedger 11-10 and 11-28,
  DropWatcher 11-28 and 11-28-2, ItemSearch 11-28 and 11-28-2, OutfitterReborn 11-29, LibKa0s 11-28, and
  TradeCraft 12-04, 12-04-v0.2.0 and 12-07.

The older corpus was mined with greps: the section-citation matrix per repo and date, tension keywords, and
`C_Timer.After` and stand-down survivors. For that history I relied on the 2026-11-06 harvest's
`03_EVIDENCE.md` rather than re-reading every older bundle. The previous harvest's `02_FINDINGS.md` and
`06_OUTCOME.md` were read, along with the 2026-09-22 C7-F08, the full `open-evolutions.md` list,
WowAddonStandards issues #1 to #30, and the v2.124.0 and v2.125.0 changelog entries.

**Things to know before reading.**
- **`origin/master` of WowAddonStandards is at v2.126.0 (2026-12-04, `a390e6c`, the TradeCraft roster row,
  LibKa0s v1.127.0), one release ahead of the local `master` (v2.125.0, `e2437dd`).** All three TradeCraft
  audits measured v2.126.0. I resolved every finding against local v2.125.0, as COMMON says. Where
  v2.126.0 matters, it is noted.
- The July audits cite the retired global `§N.M` numbering. The "never cited" list in category 7 is
  therefore tentative for rules that existed before about 2026-08.
- CombatTrail's only review (11-10) ran as `profile=generic`, so no WoW overlay was read and the pinned
  standard was not read either (`CombatTrail/docs/reviews/2026-11-10/01_FINDINGS.md:7`, `:9`).

---

## (0) Collection state

`X-Standard` is **not versioned anywhere, by design.** Every TOC reads
`## X-Standard: https://github.com/tusharsaxena/WowAddonStandards` (21/21). Every README badge is the
unlinked `![Standard](…Ka0s-WoW_Addon_Standard-yellow)` (21/21), and no CLAUDE.md "Standards compliance"
section names a version. That is documentation-§6's three-place reference
(`WowAddonStandards/standards/standards/documentation.md:606`). So "how far behind v2.125.0" can only be
read from two places:
- **(a) the vendored quirks block stamp:** `v2.124.0` in 20 of 21 addons, and `v2.126.0` in TradeCraft;
- **(b) the newest audit's measured version**, given in the table below.

The only stale version strings in CLAUDE.md are historical prose: BankLedger, ConsumableMaster and
PanelMaster ":v2.17.0 deleted it", and PremadeGroupsFilterExtension (PGFE) `CLAUDE.md:24` "newest
compliance snapshot … (standard v2.78.0)". PGFE's line is true of its newest audit, which itself sits 47
minors back.

The LibKa0s latest tag is **v1.128.0** (`git -C LibKa0s tag`). "Kit" below is the highest kit revision
`tests/_kit/README.md` names. Every addon wires `test_toc_paths` (21/21).

| Repo | Newest audit (measured vs) | # audits | Newest review | # reviews | Quirks stamp | LibKa0s provenance (`CLAUDE.md` line) | Kit |
|---|---|---|---|---|---|---|---|
| AbsorbTracker | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 7 | v2.124.0 ×2 | v1.124.1 (:47) | 68 |
| AuraMaster | 2026-10-07 (v2.76.1) | 3 | 2026-10-07 | 3 | v2.124.0 ×2 | v1.124.1 (:36) | 68 |
| BankLedger | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | v2.124.0 ×2 | v1.124.1 (:49) | 68 |
| CharacterLedger | 2026-11-28 (v2.122.0) | 2 | 2026-11-28 | 2 | v2.124.0 (Forever) | v1.124.1 (:43) | 68 |
| CombatTrail | **never audited** | 0 | 2026-11-10 (generic profile) | 1 | v2.124.0 ×2 | v1.124.1 (:61) | 68 |
| ConsumableMaster | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | v2.124.0 ×2 | v1.124.1 (:61) | 68 |
| DropWatcher | 2026-11-28 (v2.122.0) | 3 | 2026-11-28-2 | 5 | v2.124.0 ×2 | v1.124.1 (:48) | 68 |
| ItemSearch | 2026-11-28-2 (v2.122.0) | 2 | 2026-11-28-2 | 2 | v2.124.0 (Forever) | v1.124.1 (:46) | 68 |
| KickCD | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | v2.124.0 ×2 | v1.124.1 (:44) | 68 |
| LibKa0sSkinTester | **never audited** | 0 | **never reviewed** | 0 | v2.124.0 ×2 | v1.124.1 (:41) | 68 |
| LootHistory | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | v2.124.0 ×2 | **v1.128.0** (:60) | **71** |
| MultiMeters | 2026-10-07 (v2.76.1) | 4 | 2026-10-07 | 3 | v2.124.0 (Retail) | v1.124.1 (:62) | 68 |
| OutfitterReborn | 2026-11-29 (v2.122.0) | 2 | 2026-11-29 | 3 | v2.124.0 ×2 | v1.124.1 (:47) | 68 |
| PanelMaster | 2026-10-07 (v2.76.1) | 7 | 2026-10-07 | 6 | v2.124.0 ×2 | v1.124.1 (:61) | 68 |
| PartyFrameEnhanced | 2026-10-07 (v2.76.1) | 3 | 2026-10-07 | 2 | v2.124.0 ×2 | v1.124.1 (:42) | 68 |
| PremadeGroupsFilterExt. | 2026-10-10 (v2.78.0) | 2 | 2026-10-10 | 2 | v2.124.0 (Retail) | v1.124.1 (:52) | 68 |
| PrettyChat | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | v2.124.0 ×2 | v1.124.1 (:47) | 68 |
| QuickComms | 2026-10-25 (v2.88.0) | 2 | 2026-11-11 | 2 | v2.124.0 ×2 | v1.124.1 (:47) | 68 |
| RangeMaster | 2026-11-18 (v2.113.0) | 1 | 2026-11-18 | 1 | v2.124.0 ×2 | v1.124.1 (:38) | 68 |
| WhatGroup | 2026-10-07 (v2.76.1) | 8 | 2026-10-07 | 6 | v2.124.0 (Retail) | v1.124.1 (:50) | 68 |
| **TradeCraft** (unrostered locally; rostered on `origin/master` `ADDONS.md:38`) | 2026-12-07 (**v2.126.0**) | 3 | 2026-12-07 | 3 | v2.126.0 (Forever) | **v1.127.0** (:48) | **70** |
| LibKa0s | 2026-10-07 (v2.76.1) | 5 | 2026-11-28 | 6 | — | — | — |
| dev-copilot | 2026-10-07 (v2.76.1) | 1 | 2026-10-07 | 1 | — | — | — |
| WowAddonStandards | 2026-10-07 (v2.76.1) | 1 | 2026-10-07 | 1 | — | — | — |

**What the table says.**
- **Eleven addons, LibKa0s and both documentation-lane repos were last audited at v2.76.1: 49 minor
  releases unmeasured.** The eleven addons are AbsorbTracker, AuraMaster, BankLedger, ConsumableMaster,
  KickCD, LootHistory, MultiMeters, PanelMaster, PartyFrameEnhanced, PrettyChat and WhatGroup. PGFE was
  last audited at v2.78.0 and QuickComms at v2.88.0.
- The whole skinning series (v2.89.0+), both quirks catalogs, clients-§10/§11 and window chrome have
  **never been audited in 15 of the 21 addons**: the eleven above, PGFE, QuickComms, CombatTrail and
  LibKa0sSkinTester.
- Only 6 addons have been audited since the 2026-11-06 harvest: CharacterLedger, DropWatcher, ItemSearch,
  OutfitterReborn, RangeMaster and TradeCraft.
- CombatTrail and LibKa0sSkinTester have **never been audited**. LibKa0sSkinTester has **never been
  reviewed**, and CombatTrail's one review was generic.
- 19 of 21 addons vendor **v1.124.1, four tags behind**. LootHistory (v1.128.0) and TradeCraft (v1.127.0)
  are the exceptions.

---

## Findings table

| ID | Finding | Repos | Outcome | Lands in |
|---|---|---|---|---|
| B-01 | The skin notice's combat retry is an uncancelable `C_Timer.After(NOTICE_RETRY, …)` that survives `/x disable` and can write `db.global.skinNotice` while disabled. Three runs found it independently and fixed it locally. It is **present today in 14 addons** | 3 found (OR, RM, DW). 14 carry it today | **live** (collection-wide MUST failure, from copied host glue) | slash-commands-§7. A library-first retry. Vote: *A per-addon adoption command* / *Further LibKa0s modules* |
| B-02 | **Contradiction.** localization-§1 says to route the whole sentence with a format placeholder. events-frames-taint-§8 says not to pre-format at a call site and to prefer `print("count", n)`. Following the first is the second's SHOULD NOT | Code: 19 of 21 addons. Audits: AT ×4 dates | **live** | events-frames-taint-§8 / localization-§1 |
| B-03 | slash-commands-§7 lists event, message and bucket registrations and `hooksecurefunc`. It names **no callback registry**: `EventRegistry`, another addon's registry, or `TooltipDataProcessor`. One repo failed to unregister one that it could have (two cases). Two argued their way into a survivor class that does not exist. The conformance census cannot see any of them | 4 (PFE, PGFE, IS, TC) | **live**. Promotes F5-02 off the watch list. Vote on WowAddonStandards#10 | slash-commands-§7 |
| B-04 | **Contradiction.** `AUDIT.md:37` says to "append to that run" on a same-day re-run. audit-review-history (line 5) says "a re-run is a **new** folder — **never** edit a prior run". Practice invented a third form, a suffixed folder | 3 (IS, DW, TC); 5 bundles | **live** | audit-review-history, `AUDIT.md` |
| B-05 | documentation-§3's `docs/superpowers/` shape has no terminal state for a mismatched pair written **after** v2.102.0. The files "are history and are not renamed", so the SHOULD recurs at every audit, and one audit offered the forbidden rename as the fix | 2 (CL, RM) | **live** | documentation-§3 |
| B-06 | The vendored quirks block is guarded by nothing. A rename sweep edited inside the markers and falsified quoted evidence (CL). A doc commit dropped the block whole and "no suite noticed" (RM) | 2 + stated cost | **live**, tooling. Vote: *Kit gates the audits keep asking for* | client-quirks-§1, forever-quirks-§1 |
| B-07 | packaging's strong form flaps on untracked, git-ignored agent-tooling directories. A present-but-empty `.claude/` gives NOT IGNORED. A line that outlived its directory gives FALSE CLAIM. A nested `.superpowers/sdd/.gitignore` is missed. v2.124.0's reason for the self-ignoring-cache carve-out covers all three, but its scope does not | 3 (DW, OR, TC) | **live** | packaging |
| B-08 | The ten-step `tests/test_disabled.lua` walk is hand-written per addon. It is incomplete in every addon audited since v2.102.0 that has one, and recurs at two dates in two repos. Steps 1 and 5 (`T_on`/`F_on`) and the `-- red under:` comments are the usual holes | 5 (DW, CL, RM, OR, TC) | **live**, library-first. Vote: *Kit gates the audits keep asking for* (and F4-05) | slash-commands-§7, testkit |
| B-09 | Re-vendor commits with no bundle (v1.120.0, twice on one day) | 2 (DW, IS) | **vote:** *Kit gates the audits keep asking for* (`vendor_sync.lua` item) | — |
| B-10 | TOC comments naming deleted files (DRW-12) | 1 | **settled-by-date** v2.125.0 (`test_toc_paths`, kit 68, wired 21/21). F4-02's *missing-annotation* half is still ungated, and the open-evolutions entry (`open-evolutions.md:366`) does not say which half shipped | open-evolutions (patch) |
| B-11 | Six upstream notes from the 11-28/11-29 runs (H1 brand, per-client table vs hub cap, self-ignoring caches, AUDIT CRLF greps, "Slash Commands" case, size-only font row), plus CL's roster row | 4 | **settled-by-date** v2.122.0–v2.124.0 (issues #15–#29) | — |
| B-12 | F4-01 re-measured after P-04: every one of the 6 post-11-06 audits still reports a documentation-§5/§6 drift; CL's 5 in-repo citations had **all** rotted | 6 | settled by owner decision (P-04, Reading B). A metric only | — |
| B-13 | F4-03 hub size: new over-cap hubs since (DRW-03 856, SM-15 580, OR-14 458). The excess is now also *Tooltip placement* (CL, DW) and *Frame layering* (OR), not only *Skins* | 3 | **declined 2026-11-06, MUST NOT re-propose on the same evidence.** Reported for the owner only | — |
| B-14 | F4-06 re-measured. architecture-§5 named state: 2 of 6 post-11-06 audits (RM-05, SM-14), down from 9. events-frames-taint-§8 pre-formatting: 0 of 6 filed, but present in code in 19 of 21 (feeds B-02) | — | re-measured. architecture-§5 is below bar | — |
| B-15 | Register-row triggers that fire on any unrelated edit. DRW-11's "the next options-ui-§17 edit" fired twice on edits that did not touch placement. SM-17(a)'s trigger "fired in substance" | 2, different shapes | below-bar (watch) | audit-review-history |
| B-16 | frame-layering-§4 is silent on a draggable preview stand-in (DRW-15, U-2, never filed) | 1 | below-bar (watch) | frame-layering-§4 |
| B-17 | Single-repo items: TC-19 companion test (owner's call); TC-04 (a release record committed in the bump commit measures the commit before it); IS-25 (kit limit unfiled); TC-17 / TC-18 / TC-20 / TC-21 / TC-22; SM-16 (register table broken by blank lines) | 1 each | **audit-debt** | — |

---

## (4a) A deviation that recurs within one repo (the fix never sticks)

**4a-1. AbsorbTracker, events-frames-taint-§8 pre-formatting: four audit dates, three IDs, and a register
row that keeps being outgrown.**
- `AbsorbTracker/docs/audits/2026-08-04/02_DEVIATIONS.md:32` AT-35 (MUST then): "17 sites".
- `…/2026-08-05/02_DEVIATIONS.md:29` "AT-35 *(recurs from 2026-08-04)*".
- `…/2026-09-08/02_DEVIATIONS.md:50` AT-68: "A register row's own evidence has gone stale, **inside this
  cycle**".
- `…/2026-09-23/02_DEVIATIONS.md:66` AT-78: "Three pre-formatting sites fall outside the register row's
  scope".
- `…/2026-10-07/02_DEVIATIONS.md:55` AT-78: "*Recurs, with new evidence.* The three sites filed on
  2026-09-23 are fixed. **One new site formats outside the register row's scope**".
- Today, `NS.Print(` with `..` or `:format(` in the argument occurs 5 times in AbsorbTracker
  `core/ modules/ settings/` (a crude single-line grep).

*Why it never sticks.* There is no tooling: the standard itself says "nothing checks it (`.luacheckrc` sees
none of these sites)" (`events-frames-taint.md:196-200`). There is no terminal state either: the register
row names files, and every new chat line lands outside it. The deeper cause is B-02: the house localization
SHOULD *produces* these sites.

**4a-2. CharacterLedger SM-08, documentation-§3 `docs/superpowers/` shape: the rule makes the finding
permanent.**
- `CharacterLedger/docs/audits/2026-11-10/02_DEVIATIONS.md:35` SM-08.
- `…/2026-11-28/02_DEVIATIONS.md:32`: "Recurs, unchanged … The owner's option, as recorded on 2026-11-10:
  leave as is, or rename."
- The rule itself (`documentation.md:414-415`): "Files already in the store are history and are **not**
  renamed."

*Why it never sticks.* There is no way to fix it: the only fix is forbidden. This is B-05.

**4a-3. DropWatcher DRW-04 and CharacterLedger SM-02, the slash-commands-§7 conformance walk: narrowed at
every run, never closed.**
- `DropWatcher/docs/audits/2026-10-14/02_DEVIATIONS.md:63`: "misses step 10 and parts of steps 6-8".
- `…/2026-11-28/02_DEVIATIONS.md:50`: "step 5 checks one frame, not `F_on` (narrowed)".
- `CharacterLedger/docs/audits/2026-11-10/02_DEVIATIONS.md:29` SM-02: "Missing: step 1's `T_on`/`F_on`
  baseline; the `-- red under:` comment on steps 3 and 6; step 5 …".
- `…/2026-11-28/02_DEVIATIONS.md:28`: "Recurs, narrowed … Step 8 drives only two of the seven bindings".

*Why it never sticks.* There is no fix direction a kit can carry. The walk is ten hand-written steps, and
the kit ships a helper for step 10 only (`Kit.assertLatchHoldOrder`, kit revision 39, F4-05). This is B-08.

**4a-4, for completeness (already decided).**
- DRW-03 hub size, at 10-14 and 11-28: declined (F4-03).
- DRW-07 and SM-04 count and citation drift: F4-01 / P-04.
- TC-04, a release record that misses HEAD: three TradeCraft audits in four days
  (`TradeCraft/docs/audits/2026-12-04/02_DEVIATIONS.md` TC-04, then `…/2026-12-04-v0.2.0/…` "**Recurs**",
  then TC-21 on 12-07). The v0.2.0 instance is structural. The record was committed in the bump commit
  `688364b` but "measured `9181b09`, the commit **before** the bump", and two later commits changed what
  ships. One repo, so audit-debt, but worth a look by whoever owns `/dev-copilot:bump-version`'s record
  step.

---

## (4b) The same deviation across many repos

**4b-1 = B-01 (live).** The skin-notice combat retry is an uncancelable timer: **3 independent finds, 14
repos carrying it today.** Evidence block below.

**4b-2 = B-08 (live).** The conformance walk is incomplete: 5 repos post-11-06. F4-08 was marked "settled
v2.81.0" in the last harvest. Every repo born or audited since v2.81.0 still ships the walk partial, so the
*rule text* is settled but the *practice* is not.

**4b-3 = B-03 (live).** Callback registries outside the §7 list: 4 repos.

**4b-4 = B-07 (live).** packaging dot-entry flapping: 3 of the 6 post-11-06 audits.

**4b-5 = B-09 (vote).** Re-vendor bundle missing for v1.120.0:
- DropWatcher DRW-16 (`DropWatcher/docs/audits/2026-11-28/02_DEVIATIONS.md:166`);
- ItemSearch IS-22 (`ItemSearch/docs/audits/2026-11-28-2/02_DEVIATIONS.md`, IS-22 row).

Same day, same tag, and the repos are siblings. This is exactly the fourth gate in *Kit gates the audits
keep asking for* (`open-evolutions.md:366`). Count it as a vote.

**4b-6 = B-12 (metric).** documentation-§5/§6 drift in **6 of 6** post-11-06 audits:
- CharacterLedger SM-04 (`…/2026-11-28/02_DEVIATIONS.md:29`, "all 5 have rotted"), SM-13a, SM-13b;
- DropWatcher DRW-07 (`:64`);
- ItemSearch IS-21;
- OutfitterReborn OR-11 and OR-12;
- RangeMaster RM-07;
- TradeCraft TC-10 and TC-12 (12-04).

**Date filter.** All six were measured at or after v2.102.0 (P-04's extension of §6's forms), so none is
settled-by-date. P-04 made the forms *available*, and drift continued at the same rate. Not re-proposed:
the owner chose Reading B on 2026-11-06. If the owner wants teeth, the natural tool is a kit prose check
that counts present-tense in-repo `path:line` in live docs. The kit already has `prose_coverage.lua` and
`test_prose.lua`. That would be a new *Kit gates* line, library-first.

---

## (5) Standard-internal contradictions and punts

All quotes are from today's local text (v2.125.0).

**5-1 = B-02. localization-§1 against events-frames-taint-§8 (both SHOULDs). Live and unresolved.**
- `WowAddonStandards/standards/standards/localization.md:35`: "concatenating a routed fragment with an
  unrouted one (`L["Scale"] .. ": " .. v`) leaves the sentence unroutable for a translator, so route the
  whole sentence with a format placeholder instead."
- `WowAddonStandards/standards/standards/events-frames-taint.md:161`: call sites MUST NOT "feed chat/debug
  args through `..` / `tostring` / `table.concat` before the shared printer — **within the scope stated
  below**".
- `events-frames-taint.md:196,203`: "**Outside the trigger set it is a SHOULD** … Prefer
  `print("count", n)` over `print(("count %d"):format(n))` so that day costs nothing."
- The printer joins its arguments and does not format them (`events-frames-taint.md:163`: "emits
  `print("message")` — the shared printer prepends the tag and secret-stringifies every argument").

So a translatable chat line *must* be `NS.Print(L["…%s…"]:format(x))`. That is pre-formatting, and the
translatable sentence cannot be built inside the seam. Neither section mentions the other: a grep of §8 for
`NS.L`, `locali` and `translat` finds nothing.

Evidence the collection resolved it toward localization:
- `DropWatcher/core/DropWatcher.lua:288` `NS.Print(NS.L["Inspecting %d group members, one at a time."]:format(n))`.
- `TradeCraft/core/WaypointSetup.lua:100` `NS.Print(L["You have reached %s."]:format(…))`.
- A crude count finds pre-formatted `NS.Print` sites in 19 of 21 addons: AT 5, AM 2, BL 3, CT 18, DW 38,
  IS 8, LKST 10, LH 16, MM 7, OR 10, PM 3, PFE 5, PGFE 11, PC 18, QC 16, RM 4, CL 11, WG 10, TC 20.
  ConsumableMaster and KickCD have no `NS.Print` call at all.
- C7-F08 (2026-09-22) settled the *scale* argument. It did not raise this contradiction.

Two readings, **not chosen**:
- **(A) The rule is wrong.** §8's SHOULD exempts a localized format string whose arguments are all
  addon-owned, and the "Prefer `print("count", n)`" advice gains "unless the line is localized". Patch.
- **(B) The seam is incomplete.** The shared printer gains a format form, `NS.Printf(fmt, ...)` or
  `NS.Print(fmt, ...)` when `fmt` has `%`. It stringifies each argument through the secret-safe
  stringifier, *then* formats, so a translator's sentence and the guard both live in the seam. This is a
  LibKa0s Core printer-factory change first, and minor for the standard (call sites migrate as a SHOULD).

**5-2 = B-04. `AUDIT.md` against audit-review-history on a same-day re-run. Live.**
- `WowAddonStandards/AUDIT.md:37`: "if a folder for today already exists, either append to that run or
  start tomorrow's — never overwrite a prior run."
- `standards/standards/audit-review-history.md:5`: "a re-run is a **new** folder — **never** edit a prior
  run."

"Append" is an edit of a frozen bundle. Practice took neither branch:
- `ItemSearch/docs/audits/2026-11-28-2/` and `ItemSearch/docs/reviews/2026-11-28-2/`;
- `DropWatcher/docs/reviews/2026-11-28-2/`;
- `TradeCraft/docs/audits/2026-12-04-v0.2.0/` and `TradeCraft/docs/reviews/2026-12-04-v0.2.0/`.

That is two suffix spellings across three repos. The standard names no suffix, while the re-vendor store
does name its own (`<date>-v<tag>`).

**5-3 = B-05. documentation-§3 `docs/superpowers/` against its own grandfather clause. Live.**
- `documentation.md:409-415`: "a new file in it is named by its date and topic … A plan is paired with its
  spec by the shared `<topic>`. Files already in the store are history and are **not** renamed."

A pair written *after* the rule that mismatches (CL `plans/2026-11-10-skill-master-v1.md` against spec
topic `skill-master`; RM `plans/2026-11-18-rangemaster-v0.1.0.md` against `specs/2026-11-18-rangemaster-design.md`)
can never be fixed. The fix directions punted or contradicted the rule:
- `CharacterLedger/docs/audits/2026-11-10/04_TECHNICAL_DESIGN.md:65`: "This is the owner's call. Either
  `git mv` the plan … or leave them";
- `…/2026-11-28/02_DEVIATIONS.md:32`: "The owner's option … leave as is, or rename";
- `RangeMaster/docs/audits/2026-11-18/02_DEVIATIONS.md:34`: "Both files are history and are **not**
  renamed … Close as noted."

**5-4 = B-03. slash-commands-§7's enumerations miss callback registries. Live.**
- `slash-commands.md:211`: "Every event, message and bucket registration the addon owns is actually
  UNREGISTERED. Every `RegisterEvent`, `RegisterUnitEvent`, `RegisterMessage`, `RegisterBucketEvent` and
  raw `frame:RegisterEvent` …"
- `:214`: "The **one sanctioned exception is a hook that cannot be undone.** `hooksecurefunc` has no
  un-hook … An addon **MUST NOT** generalize the `hooksecurefunc` carve-out to anything that has a real
  unregister."

A grep of slash-commands.md for `RegisterCallback`, `EventRegistry`, `callback registr` and `third-party`
finds nothing. The four cases, in date order:
- **PFE-12**, `PartyFrameEnhanced/docs/audits/2026-09-23/02_DEVIATIONS.md:34` (Medium): "registers
  `EventRegistry:RegisterCallback("EditMode.Exit", …)` … The callback has a real unregister and is never
  undone." Fixed since: `PartyFrameEnhanced/modules/Providers.lua:381,383`.
- **PGFE**, WowAddonStandards#10 (open, `state:untriaged`, from PGFE review C-37):
  "`EllesmereUI.RegisterSkin(..., onFacade)` has no matching unregister … the standard has no survivor
  class for it."
- **ItemSearch**, `ItemSearch/docs/reviews/2026-11-28/01_FINDINGS.md:143`: "The tooltip post call
  (`TooltipDataProcessor.AddTooltipPostCall`, which has no remove) is gated in its body … That is the
  sanctioned one-way-hook case." This is the very generalization `:214` forbids, argued because no class
  exists.
- **TC-16**, `TradeCraft/docs/audits/2026-12-07/02_DEVIATIONS.md:27` (Medium): "`H:Hook` registers
  `HoldingsChanged` on Loot History's API and `BagCacheUpdate` / `MailCacheUpdate` on Syndicator's registry
  … Nothing unregisters them". Its dependent **TC-16a** (`:39`): "`tests/test_disabled.lua` installs no Loot
  History or Syndicator registry, so steps 3, 6 and 11 read a registration set that cannot contain TC-16's
  callbacks".

**5-5 = B-07. packaging's carve-out reason against its scope. Live.** `packaging.md:45`: "**A self-ignoring
tool cache owes no line (v2.124.0).** A root dot-directory that a tool writes with its own `.gitignore`
reading `*` … is never tracked, so it is not *present in the repo* in this bullet's sense: no checkout the
packager builds from contains it. … A dot-directory with no such file of its own, or one that is tracked, is
still bound."

The reason, untracked and so absent from any checkout, covers an untracked, git-ignored `.claude/` and a
`.superpowers/` whose `*` file sits one level down. The scope excludes both.
- `DropWatcher/docs/audits/2026-11-28/02_DEVIATIONS.md:179-190` (DRW-17): "`NOT IGNORED — .claude` … an
  empty `.claude/` exists (gitignored at `.gitignore:12`)".
- `OutfitterReborn/docs/audits/2026-11-29/02_DEVIATIONS.md:42` (OR-08): "`FALSE CLAIM — .claude ignored, no
  such directory`. The `.claude` line is the fix for the 2026-11-04 OR-08, and it has outlived the
  directory."
- `TradeCraft/docs/audits/2026-12-07/02_DEVIATIONS.md:33` (TC-22): "It is untracked and git-ignored … the
  self-ignoring-cache exemption does not apply because the `*` file is one level down".

The same repo fixed one direction and failed the other at the next audit (OR-08, 11-04 then 11-29).

**Punts that resolved upstream (settled-by-date, B-11).**
- DW U-1 to U-6 (`DropWatcher/docs/audits/2026-11-28/02_DEVIATIONS.md:216-223`).
- IS-24, "options-ui-§5 vs options-ui-§21 (*Case*)", and IS-17's "size-only, face owned by another frame"
  (`ItemSearch/docs/audits/2026-11-28-2/02_DEVIATIONS.md:33,40`).
- IS-12 and IS-15, and CL SM-18.

All of these became issues #15 to #29 and were ruled in v2.122.0 to v2.124.0 within two days. **The
upstream-note loop works.** What it misses are the notes nobody files:
- DRW U-2 (B-16);
- SM-17(b)'s promised LibKa0s issue, "Eleven days on, no LibKa0s issue matches";
- IS-25's kit limit, "No LibKa0s issue is filed for it yet".

**Checked and already settled.** library-stack-§1 vs §3 (KickCD A-1, PrettyChat PC-52) is settled by
`library-stack.md` "Mandatory means mandatory *when used*". toc-file-§5 vs layout-§1 is #1/#2, done.
dev-copilot U-1 (line-endings-§7 vs documentation-§8) was scoped in v2.77.0. DW review F-012 (testing-§11
skip vs the kit's FAIL) is fixed in the kit: `LibKa0s/testkit/vendor_sync.lua:693` "as a SKIP carrying its
reason … or it is there and cannot resolve the tag". The open issue #30 ("PageBanner takes one act"
against the library's `acts` cap of 4) is a standard-vs-library drift for sweep D/category 8, not
standard-internal.

---

## (7) MUSTs many repos fail: both readings, with counts

**7-1. slash-commands-§7 ("the disabled state is total").**
- *Audits.* It is cited in the newest audit of **14 of the 19** audited addons: AT, AM, DW, IS, KickCD,
  MM, OR, PM, PFE, PGFE, QC, RM, CL and TC. It is not cited in BL, CM, LH, PC or WG. Some citations are
  compliance notes; IS's newest is mostly a "covered" note.
- *Measured in code today.* The NOTICE_RETRY timer (B-01) puts **14 addons** in breach of `:215`'s "Every
  timer, ticker and `OnUpdate` is canceled … not left armed to wake up and find a flag".

Two readings:
- **(A) The collection is non-compliant.** The rule is clear, the library contract agrees ("No timer: a
  stand-down must leave nothing armed", `LibKa0s/LibKa0s/OptionsSkinPicker.lua:1329`), and three repos
  fixed it in a few lines.
- **(B) The rule is wrong, or at least over-absolute.** A one-shot retry whose body re-checks
  `NS.IsStoodDown()` costs one 5-second timer in combat. The standard grants the "gate the body" escape
  only to `hooksecurefunc`. Against (B): the gated body still calls `O.SkinNotice(nil, store, true)`, which
  can write SavedVariables while disabled, and step 6's "zero SavedVariables writes" forbids that.

**7-2. documentation-§5 ("docs stay in sync").** It is cited in **20 of 22** newest audits. Only RangeMaster
(filed under §6) and TradeCraft's 12-07 audit (12-04 filed TC-12 under §6) lack it. The readings were put
to the owner on 2026-11-06, and Reading B ("the rule's shape produces the drift") was chosen. The
post-choice re-measure (B-12) is 6 of 6. Reported, not re-argued.

**7-3. packaging, strong form.** It fails in **3 of the 6** post-11-06 audits: DW, OR and TC.
- **(A) Non-compliant.** Each fix is one line.
- **(B) Wrong scope.** All three are untracked directories that cannot reach a package (B-07).

**7-4. audit-review-history, re-vendor bundle MUST.** It fails in **2 of the 6**: DW and IS.
- **(A) Non-compliant.**
- **(B) The MUST lacks its gate.** That is the open-evolutions entry already.

**7-5. documentation-§3, the 400-line hub SHOULD.** It is not a MUST and was declined, but for the record,
**15 of 21** hubs are over 400 lines today: AT 631, AM 792, BL 903, CM 827, DW 597, KickCD 661, LH 873,
MM 766, PM 525, PFE 675, PGFE 585, PC 522, QC 630, RM 441 and WG 615. Within them, `## Skins` is past 60
lines in 12. No proposal (F4-03 decline).

**Retirement as a question (tentative).** These have no citation in any of the 97 audit and 86 review
bundles. They are MUST or long-standing, and look trivially satisfied, mostly because the library or kit
carries them:
- `line-endings-§4` (binary types marked `binary`): satisfied by the byte-identical canonical body that
  `test_eol` checks.
- `launcher-§4` (the icon is the addon's own logo): carried by the Launcher major.
- `savedvariables-§5` (`== nil`, not `or`; since v2.20.0).
- `testing-§15` (bounded runs; since v2.59.0): carried by the kit runner.
- `frame-layering-§2` (edit-mode chrome).
- `debug-logging-§13` (the console draws the collection's marks): library-drawn.
- `options-ui-§23` (one media picker): library-drawn.

The optional or reference sections (`architecture-§6/§7`, `library-stack-§2`, `options-ui-§4`,
`savedvariables-§3`, `frame-layering-§6`) are uncited by nature. The newest sections (`clients-§1/§5/§7/§8`,
`client-quirks-§2–§6`, `forever-quirks-§2–§5`, `skinning-§2/§4/§5/§8`, `debug-logging-§15`) are too young
to judge. **Question for the owner:** should a MUST that only the library or kit can break be restated as
"carried by `LibKa0s`/the kit" (reference), so an audit stops grading it?

---

## Evidence blocks and draft changes for LIVE findings

### B-01: the skin notice's combat retry survives the stand-down (14 addons)

**Found and fixed three times:**
- `OutfitterReborn/docs/audits/2026-11-04/02_DEVIATIONS.md:26` OR-03 (Medium): "The skin-notice retry is a
  raw `C_Timer.After(NOTICE_RETRY, …)` … No stand-d[own]…". Closed by 11-29: "Both on `NS.addon`'s
  AceTimer" (`…/2026-11-29/02_DEVIATIONS.md:63`).
- `RangeMaster/docs/audits/2026-11-18/02_DEVIATIONS.md:29` RM-04 (Medium): "re-asks through an
  uncancelable `C_Timer.After(NOTICE_RETRY, …)` 5 s poll … fires into the stood-down addon, which then
  calls `O.SkinNotice(nil, noticeStore, true)` and may write `db.global.skinNotice`".
- `DropWatcher/docs/reviews/2026-11-28-2/01_FINDINGS.md:52-70` F-001: "a timer outlives `/dw disable` …
  That is a SavedVariables write while disabled. No suite reaches `NS.MaybeShowSkinNotice`".

**Present today**, each `_G.C_Timer.After(NOTICE_RETRY, function()` inside `NS.MaybeShowSkinNotice`:
- AbsorbTracker/core/SkinSetup.lua:369
- AuraMaster/core/SkinSetup.lua:475
- BankLedger/core/SkinSetup.lua:585
- CombatTrail/core/SkinSetup.lua:562
- ConsumableMaster/core/SkinSetup.lua:644
- KickCD/core/SkinSetup.lua:521
- LootHistory/core/SkinSetup.lua:573
- MultiMeters/core/SkinSetup.lua:680
- PanelMaster/core/SkinSetup.lua:440
- PartyFrameEnhanced/core/SkinSetup.lua:406
- PremadeGroupsFilterExtension/core/SkinSetup.lua:384
- PrettyChat/core/SkinSetup.lua:405
- QuickComms/core/SkinSetup.lua:602
- WhatGroup/core/SkinSetup.lua:402

OutfitterReborn keeps it only as a fallback when AceTimer is absent (`OutfitterReborn/core/SkinSetup.lua:415`).
DropWatcher, ItemSearch, RangeMaster, CharacterLedger, TradeCraft and LibKa0sSkinTester do not carry it.
The stood-down branch writes, as `AbsorbTracker/core/SkinSetup.lua:361-363` shows:
`if NS.IsStoodDown and NS.IsStoodDown() then … O.SkinNotice(nil, noticeStore, true)`.

**Why the corpus missed it.** The code arrived with the 2026-10-29 skinning rollout. None of the 14 has
been audited since the rollout: 11 were last audited on 10-07, PGFE on 10-10 and QuickComms on 10-25, and
CombatTrail never (section 0).

**Draft.**
- *Standard (patch, no rule change):* slash-commands-§7 gains one sentence after `:215`: "`C_Timer.After`
  returns no handle, so a callback that can fire after a stand-down **MUST NOT** be armed through it; arm it
  on AceTimer, which `CancelAllTimers` takes, or wait for a tracked combat-end edge." *Reason:* the
  rule already forbids the shape, but three independent runs had to rediscover that `After` is the one
  timer API with no cancel. The copy that spread it is host glue, which no audit reached.
- *Library-first (vote: **Further `LibKa0s` modules** / **A per-addon adoption command**):* `O.SkinNotice`
  already answers `combat` and its contract says "No timer". The library could own the combat-end retry on
  its own tracked edge, so the host glue stops carrying a retry at all.
- *Rollout debt:* 14 addons. Fix: OR's AceTimer shape, or DW's `NS.SkinPickerCombatEnd` edge, plus a
  `test_disabled` case that drives `MaybeShowSkinNotice` in combat and stands the addon down.

### B-02: localization-§1 against events-frames-taint-§8

The quotes and counts are in 5-1.

**Draft (two readings; the owner picks):**
- **(A), patch.** Add to §8's "Outside the trigger set" paragraph: "A localized line is the exception to
  *prefer `print("count", n)`*: `NS.Print(L["…%s…"]:format(x))` with every argument addon-owned is the form
  localization-§1 asks for and is compliant; in the trigger set the argument still goes through the
  stringifier first." *Reason:* the two SHOULDs cannot both hold for a translatable sentence, and 19 addons
  already chose translation.
- **(B), minor, library-first.** The shared printer gains a format form that stringifies each vararg
  secret-safely and then calls `string.format`. §8 then reads "format inside the seam, never at the call
  site", and localization-§1's placeholder sentence points at it. *Reason:* it keeps both guarantees in one
  seam.

### B-03: callback registries in slash-commands-§7

The evidence is in 5-4.

**Draft (minor).** In slash-commands-§7's "What MUST stand down", after `:211`:
- "**Every callback registration on a registry that offers an unregister** — `EventRegistry:RegisterCallback`,
  a `CallbackRegistryMixin`, another addon's API or `CallbackHandler` registry, `LibSharedMedia`'s
  `RegisterCallback` — **MUST** be unregistered on stand-down and re-registered on stand-up, exactly like an
  event."
- Widen `:214`'s exception from "`hooksecurefunc`" to "**a registration the API gives no way to undo**
  (`hooksecurefunc`, `TooltipDataProcessor.AddTooltipPostCall`, a third-party one-shot such as
  `EllesmereUI.RegisterSkin`)". Its body MUST gate on the latch and write, print and show nothing while stood
  down, and stand-up applies what it skipped (WowAddonStandards#10's wording).
- Conformance step 1's `R_on` "includes every callback registration the addon made", which needs the kit's
  mock to record `RegisterCallback` and `UnregisterCallback` (library-first).

*Reason:* two Medium defects (PFE-12, TC-16) came from the list's silence, and two repos argued into a
survivor class the text forbids generalizing. *Bump:* minor. TradeCraft fails today (TC-16, open). PFE is
already compliant (`Providers.lua:383`).

### B-04: same-day re-run folders

The evidence is in 5-2. **Draft (patch).**
- `AUDIT.md:37` becomes: "if a folder for today already exists, write the new run to `<YYYY-MM-DD>-2/`
  (then `-3`, …); never write into a prior run."
- audit-review-history adds the same sentence for `docs/reviews/`, and decides on the `-v0.2.0` label form:
  either allowed as `<date>-<label>` or folded into `-N`.

*Reason:* "append" contradicts the frozen-bundle rule, and three repos already invented two spellings that a
newest-bundle reader must parse. *Bump:* patch (no addon fails; the two spellings exist). This is an owner
call between `-N` only and `-N` or `-<label>`.

### B-05: `docs/superpowers/` has no terminal state

The evidence is in 5-3. **Draft (patch).** Add to documentation-§3's superpowers paragraph: "A pair that
breaks the shape is reported **once**, by the first audit after it is written, as a SHOULD the next pair
fixes; from then it is history like any older file, and an audit does not file it again." `AUDIT.md`'s
superpowers check reads only files newer than the previous audit's date. *Reason:* a SHOULD whose only fix is
forbidden recurs forever (SM-08 at two dates) and pushes auditors to offer the forbidden rename.

### B-06: the vendored quirks block is unguarded

- `CharacterLedger/docs/audits/2026-11-28/02_DEVIATIONS.md` SM-13 row: "The rename commit `1fe01ec` rewrote
  9 lines between `BEGIN VENDORED …` and `END VENDORED` … a quoted client error now reads "tainted by
  'CharacterLedger'" … No suite checks the block."
- `RangeMaster/docs/audits/2026-11-18/02_DEVIATIONS.md` RM-01 row: "carries **no vendored client-quirks
  block** … dropped by `a756304` "docs: full doc set for v0.1.0"; no suite noticed."
- The rule, `client-quirks.md:62`: "**never edited inside the markers**", "under the same discipline as
  `libs/LibKa0s/`". The libs folder has testing-§11's vendor-sync gate. The block has nothing.

**Draft (patch + library/plugin first).** Add a fifth item to *Kit gates the audits keep asking for*:
- `/dev-copilot:wow-revendor-standards` writes the body's hash into the `BEGIN VENDORED` marker;
- a kit case asserts that each required quirks file holds exactly one marker pair, per the roster's Clients
  value, and that the body still hashes to its stamp.

*Reason:* both defects falsified or erased evidence silently. One sentence in client-quirks-§1 names the
gate once it ships.

### B-07: packaging flaps on untracked agent-tooling directories

The evidence is in 5-5. **Draft (patch, loosening).** Widen v2.124.0's carve-out from "own `.gitignore`
reading `*`" to the property it argues from: "a root dot-directory that git does not track and that a
`.gitignore` excludes — its own, a nested one, or the repo's — is not present in the repo for the strong
form; it **MAY** carry an ignore line and **NEED NOT**, and an ignore line for one that is absent from disk is
not a false claim."

`AUDIT.md` check (b) tests `git ls-files` / `git check-ignore`, not the disk. *Reason:* the packager builds
from git, and three repos took a Low finding on directories that tools create and delete between runs. One
of them fixed it and failed the opposite check at the next audit.

### B-08: the hand-written conformance walk

- `DropWatcher/docs/audits/2026-11-28/02_DEVIATIONS.md:50-62` DRW-04: "step 5 requires every frame in
  `F_on` … case 2 asserts only the main window".
- `CharacterLedger/docs/audits/2026-11-28/02_DEVIATIONS.md:28` SM-02: "Step 8 drives only two of the seven
  bindings".
- `RangeMaster/docs/audits/2026-11-18/02_DEVIATIONS.md` RM-03 row: "no `-- red under:` comment on steps 3,
  6 or 10 … step 1 captures `R_on` only, no `T_on` or `F_on`; step 5 … has no assertion".
- `OutfitterReborn/docs/audits/2026-11-29/02_DEVIATIONS.md:37` OR-10b: "the overlay is never in `R_on`, and
  step 3's empty-set assertion (`:162`) cannot go red on OR-10".
- `TradeCraft/docs/audits/2026-12-07/02_DEVIATIONS.md:39` TC-16a.
- `ItemSearch/docs/reviews/2026-11-28/01_FINDINGS.md` F-009: "step 6 stops checking SavedVariables writes
  after the unconditional fires".

**Draft (library-first; vote on *Kit gates*, folding F4-05).** The kit ships `Kit.assertStandDown(opts)`,
which drives steps 1 to 6 generically from the mock: `R_on`, `T_on` and `F_on`, the empty registration and
timer sets, every `F_on` frame hidden, and every `R_on` event fired with zero writes, prints and shows. The
addon supplies only its seams (lifecycle, enable path, combat-entry event). slash-commands-§7 then says
"steps 1–6 **MAY** be the kit's helper", the way step 10 already leans on `Kit.assertLatchHoldOrder`.

*Reason:* every audit since v2.102.0 of an addon with the suite found holes in the same generic steps. The
steps are mechanical, and a hand-written walk is how 4a-3 recurs. *Bump:* patch for the standard (a MAY)
once the kit ships it.

---

## Dedup ledger (against open-evolutions and the 2026-11-06 harvest)

| This sweep | Prior item | Result |
|---|---|---|
| B-01 | F2-01 (SkinSetup host glue, 17 files), *A per-addon adoption command*, *Further LibKa0s modules* | new defect class. The extraction entries get a vote with a stated cost |
| B-02 | C7-F08 (2026-09-22, scale settled), F4-06 | **new angle** (the localization contradiction was never raised) |
| B-03 | F5-02 (watch list), WowAddonStandards#10 (open) | promoted: 4 repos |
| B-06, B-08, B-09 | *Kit gates the audits keep asking for* (`open-evolutions.md:366`), F4-05 | votes plus two new gate items |
| B-10 | F4-02 / P-07 kit gate | half shipped (v2.125.0, `test_toc_paths`); the entry still lists the annotation half as wanted and does not mention the shipped half |
| B-12 | F4-01 / P-04 (accepted, Reading B) | metric only |
| B-13 | F4-03 / P-06 (**declined**) | not re-proposed |
| B-14 | F4-06 ("re-measure") | re-measured |
| F5-01 swatch gating | ruled (open-evolutions:257, #13, #17) | settled |
| F5-03 chat on the player's behalf | open-evolutions:364, #11 open | DW register row still cites it (DRW-09: "the standard still has no addon-sent-chat rule"). Nothing new |

## Watch list (carried forward)

- B-15: register triggers that fire on unrelated edits (DRW-11, SM-17a).
- B-16: frame-layering-§4 and preview stand-ins (DRW-15).
- TC-04's structural release-record timing.
- CombatTrail needs a WoW-profile review and a first audit. LibKa0sSkinTester needs both.

---

# Part C — Accepted deviations in the issue store (category 6)


**Read.** Pre-fetched JSON for 23 repos (21 addons including unrostered TradeCraft, plus LibKa0s and WowAddonStandards):
**111 closed `state:will-not-do`** (wnd) and **106 open `state:triaged`** (tri), 217 in all. No `.err` file was non-empty.
I read every body that cites a rule or names a library or standard change in full. Live checks used `gh issue list`
(read-only) on four repos, and I re-checked the current standard (v2.125.0), `standards/CHANGELOG.md`, open-evolutions,
`harvests/2026-11-06/02_FINDINGS.md` (F6-01…F6-07) and `06_OUTCOME.md`, plus the code and docs of the repos named below.

**Severity spread.** wnd: low 104, medium 5 (ConsumableMaster#26, MultiMeters#15, PanelMaster#24, PanelMaster#51,
WowAddonStandards#2), high 2 (MultiMeters#16, #25, both plain bugs). tri: low 88, medium 17, critical 1 (OutfitterReborn#4, a bug).
**Every rule or adoption refused in two or more repos was refused at `severity:low`.** The collection has declined
nothing at medium or high across repos. The read: the refusals say "not worth its cost here" and never "the rule is wrong".

**Scope split.**
- wnd: 89 standards or library items. 22 are out of scope (plain features or bugs): AbsorbTracker#16 #22, AuraMaster#5 #8,
  BankLedger#4, CombatTrail#7, ConsumableMaster#14 #18 #19, LootHistory#18, MultiMeters#15 #16 #25, PanelMaster#4 #16
  #17 #18 #25, PartyFrameEnhanced#1, PrettyChat#1 #5 #8.
- tri: 21 standards or library items, 85 out of scope. The 21 are WowAddonStandards#11; LibKa0s#3 #5 #6 #65 #76 #98 #121 #122
  #126 #127 #132; RangeMaster#15; PanelMaster#26; PartyFrameEnhanced#9; ItemSearch#1 #8; DropWatcher#15; CombatTrail#4 #8;
  TradeCraft#2.

**Sweep status.** The F6-07 counts have changed:
- **LibKa0sSkinTester** has 1 issue (#1, `state:untriaged`) and no done, wnd or tri decision. It is labeled now but has
  **never been swept**: no issue-audit decision history.
- **OutfitterReborn** has #4 `state:triaged` (critical) and #1–#3 untriaged, with no done or wnd. It has been triaged once
  and has **no sweep record**.
- **PremadeGroupsFilterExtension** has done decisions but 0 wnd and 0 tri.
- No repo is left with no `state:` labels at all.

---

## Findings

| ID | Finding | Repos | Outcome | Lands at |
|---|---|---|---|---|
| C-01 | **Chat sent as the player: the open-evolutions re-check trigger has fired.** The entry counts two senders and says to re-check "when a third addon sends chat". Four ship today, along two mechanisms. WowAddonStandards#11 (tri) asks for the rule. The #49 chat-sender rejection's own trigger ("a third addon sends chat through the API with the same resolution") also fired: CombatTrail carries the third same-resolution `ChatSender`. The senders also disagree: CombatTrail and MultiMeters refuse in combat, and the #11 draft has no combat clause | 4: DropWatcher, MultiMeters, CombatTrail, QuickComms (+ WowAddonStandards#11) | **live** | events-frames-taint, new §N after §5; open-evolutions (retire two entries) |
| C-02 | **performance-§12 exempts an addon with no combat path, but the bursty out-of-combat costs such addons do have go unmeasured.** §12's prescribed one-screen page answers "nothing measurable". BankLedger's decline names real out-of-combat costs (a ~1600-slot reconcile, an O(n) stats pass plus ~20 sorts) and makes the re-check "the library grows a non-combat window mode (an arm bounded by a bank session)". LibKa0s#5 (tri) asks for exactly that mode and names BankLedger and LootHistory. Open-evolutions has no entry for it | 2 + library: BankLedger, LootHistory, LibKa0s#5 | **live** (patch) | performance-§12 wording; open-evolutions new entry, library-first |
| C-03 | Perf harness declined in 5 repos at low: BankLedger#9, LootHistory#22, PrettyChat#10, WhatGroup#7 (all four now §12-exempt) and PanelMaster#31. PanelMaster ratifies a **performance-§1 deviation, not §12**, for a 10 Hz ticker whose cost the player bounds. Its re-check is "§12 gaining a bounded-cost clause". That is a second instance, after WhatGroup, for the open entry, which names only WhatGroup | 5 | **vote: *What performance-§12's re-check trigger should do with a window-bounded ticker*** (add PanelMaster) | open-evolutions |
| C-04 | GCD-suppression alpha curve: a line-for-line copy in two addons. Hoisting it was declined (ConsumableMaster#26, **medium**) only because of branch scope, and the decline sets its own trigger at "a third addon". library-stack-§7 bar 1 asks for two consumers with the same semantics, and this pair clears it today. Still exactly 2 copies, checked by grep | 2: ConsumableMaster, KickCD | **vote: *Further LibKa0s modules*** (add to the "Votes" list as a bar-1-cleared candidate) | open-evolutions |
| C-05 | `RenderTabbedSchema` has no pre-clear hook (ConsumableMaster#41, MultiMeters#53, KickCD#23). Still absent at LibKa0s **v1.128.0**: grep for `beforeClear`/`onTabSwitch`/`preClear` over `*.lua` is empty | 3 | **vote: *A pre-clear hook on RenderTabbedSchema's tab switch*** (no new evidence; F6-02) | — |
| C-06 | Same refusal in 4 repos: "Withdraw the ratified performance-§12 exemption: declined" (BankLedger#15, LootHistory#29, PrettyChat#14, WhatGroup#18) | 4 | **settled** — F6-01, applied as P-04 in v2.102.0 | — |
| C-07 | `X-Wago-ID` declined (ConsumableMaster#17, PrettyChat#7, WhatGroup#5) | 3 | **settled** — F6-03; toc-file.md:23,30 "optional; only if listed on Wago" | — |
| C-08 | Core window chrome declined (BankLedger#5, LootHistory#19, PanelMaster#27) | 3 | **settled** — F6-04 | — |
| C-09 | Per-major "no domain" declines. Widgets ×6 (AbsorbTracker#26, ConsumableMaster#28, KickCD#12, PanelMaster#43, PrettyChat#11, WhatGroup#12). Item ×7 (AbsorbTracker#27, ConsumableMaster#30, KickCD#14, MultiMeters#20, PanelMaster#45, PrettyChat#12, WhatGroup#13). Pool ×5 (AbsorbTracker#28, ConsumableMaster#31, PanelMaster#46, PrettyChat#13, WhatGroup#14). Compat ×4 (AbsorbTracker#31, BankLedger#20, PanelMaster#53, PrettyChat#16). Bus ×3 (AuraMaster#20, PrettyChat#17, WhatGroup#21). Plus CharacterLedger#5 #14 #15 #16. LibKa0s#10 (wnd) shows 4 of the 6 Widgets declines share one cause: `Widgets.Dropdown` lacks the AceGUI widget protocol | 10 | **settled** — F6-05/F6-06; adoption declines, not rule refusals. library-stack-§7 requires none of these majors (BankLedger#20 cites it). Still evidence for *A per-addon adoption command* | — |
| C-10 | Options helper declines: `RestoreAllDefaults`/`InlineButtonPair` (BankLedger#10, PanelMaster#30, WhatGroup#9 #10), `ConsoleCheckbox` (BankLedger#6, PanelMaster#28), `LIST_GROUP_ORDER` (BankLedger#7, PanelMaster#29) | 3 | **settled** — F6-05 | — |
| C-11 | `RenderGrid` declined for library gaps: an unconditional row spacer (AbsorbTracker#23) and no `parent` param (KickCD#11) | 2 | **settled-by-date (library)** — LibKa0s v1.66.0 (2026-10-01), OptionsWidgets minor 34 added `parent` + `opts.gap` (`LibKa0s/CHANGELOG.md:6570`, `LibKa0s/LibKa0s/OptionsFlow.lua:282-288`). AbsorbTracker#23's premise is gone, so a re-check is owed there (adoption, not a standard item) | — |
| C-12 | toc-file-§5 vs layout-§1 gave contradictory orders (WowAddonStandards#2, **medium**, the only standard-internal contradiction filed as an issue) | 1 | **settled-by-date** — v2.34.0 (2026-08-26, `c5d086a`). layout.md:60 now states `libs → locales → core → defaults → modules → settings`, "the same order the TOC's `#` section headers express (toc-file-§5)"; toc-file.md:131 matches | — |
| C-13 | Drag-written geometry needed an architecture-§5 register row (PanelMaster#51, **medium**) | 1 | **settled-by-date** — v2.82.0 (2026-10-17): architecture.md:155-156 "Named non-setting state MAY be written outside the helper … geometry only a drag or a resize determines" | — |
| C-14 | Stop graying color pairs under options-ui-§17 / anti-pattern #74 (QuickComms#11) | 1 | **settled-by-date** — v2.122.0 (2026-11-28, WowAddonStandards#17): options-ui.md:501 names QuickComms's 11 pairs and makes its row unnecessary | — |
| C-15 | documentation-§3 "RESULTS.md generated, never hand-edited" vs automated-tests MUSTing hand prose (LibKa0s#25) | 1 | **settled** — `M1-STD-07` (`2330596`) gave RESULTS.md one rule | — |
| C-16 | layout-§1 1500-line cap: the decision not to split (MultiMeters#46). The 15 breaches are remarked, not moved | 1 | **settled** — layout.md:74 census with three terminal states covers "remarked" | — |
| C-17 | Annotating every TOC line, linting 308 test files in one step, backfilling ANALYSIS.md into frozen bundles (WowAddonStandards#3 #4 #5) | 1 | **settled** — each was answered by amending the standard (toc-file-§5 denominator; lint template; automated-tests MUSTs ANALYSIS.md only for release runs) | — |
| C-18 | localization-§5 vs a **Ka0s-owned** asset filename. `lib.ICONS` keeps `minimise` because the key builds the texture path to `media/icons/minimise.tga` in every vendored tree (LibKa0s#22). The §5 exception list covers "Blizzard and third-party symbols … atlas/texture paths" only (localization.md:160-162), so LibKa0s carries a register row (`LibKa0s/CLAUDE.md:75`) | 1 | **below-bar** — one repo, handled by its row, no recurrence. Watch: if a second Ka0s asset name trips the gate, extend the exception to "a Ka0s-owned asset's on-disk name" | localization-§5 |
| C-19 | standalone-windows footer MUST vs not writing onto unowned frames. LibKa0s's pixel watch post-hooks `SetScale` on every ancestor, Blizzard frames included (LibKa0s#132, tri, medium). TradeCraft (unrostered) first ratified a deviation, then **re-parented the window to UIParent and retired it**: `TradeCraft/docs/taint.md:38-47` "LibKa0s#132 stays open as a library issue and gates nothing here" | 1 (unrostered) | **below-bar** — library-first; no consumer blocked today | — |
| C-20 | Smoke checks recorded `Result: Passed (owner, 2026-11-05, provisional: not yet run in the client; #15)` "so the pending list stays clean" (DropWatcher#15). 10 lines in `DropWatcher/docs/smoke-tests.md` (e.g. :2247, :2255, :3828). The standard has no rule on the result line of an in-game smoke check (grep of testing.md / audit-review-history.md for "provisional", "Result:", "sign-off" is empty) | 1 | **below-bar** — the "reads as coverage, provides none" shape (testing-§12 wording), but one repo. Watch for a second | testing / audit-review-history |
| C-21 | Triaged in 3+ repos, not done, **features with no rule asked**. Share-string import/export: AuraMaster#9, QuickComms#12, RangeMaster#9 (+ LootHistory#18 wnd, LibKa0s#122 table export). Edit Mode: AbsorbTracker#5, RangeMaster#12 (the standard never says "Edit Mode"). Party/raid units: AuraMaster#1, CombatTrail#1, RangeMaster#11. Third-party frame providers: PartyFrameEnhanced#2, RangeMaster#10 (library-stack-§6 already governs). Show/hide fade: LibKa0s#98, PanelMaster#8 | 2–5 | **below-bar** — feature demand, not a rule too expensive to meet. The share-string codec is the strongest library-promotion watch item (3 consumers asking, none built) | — |
| C-22 | Translation triaged, not done (PanelMaster#26, PartyFrameEnhanced#9, LibKa0s#6) | 3 | **settled (by design)** — localization-§3's terminal state 2 "English-only, recorded" (localization.md:54) is compliant | — |
| C-23 | Retail ports blocked on data or feature (ItemSearch#1, TradeCraft#2, CombatTrail#4 #8) | 3 | **settled** — the per-client gating clients-§4/§9 prescribe, used as written | — |

**Audit-debt (single repo, not harvest findings):**
- **WhatGroup#7, #9, #10, #11** are decision records with an **empty `### Rationale`** and an empty evidence hash
  ("decided ."). Migrated from the retired LEDGER, they carry nothing for a reader.
- **ConsumableMaster#17** and **WhatGroup#5** record "Reason inferred — no explanation given".
- **WhatGroup#24** cites `compat-§1`. `compat` has no numbered subsections (`grep -c '^### [0-9]' compat.md` = 0), so the
  ref is out of range in the issue body.
- **RangeMaster#15** (tri) is a known options-ui-§16 "From skin" gap.
- **PanelMaster#24** (deferred performance-§1–§4) is superseded by the ratified §1 row at `PanelMaster/docs/ARCHITECTURE.md:474`
  and could be closed.

---

## C-01 — Chat sent on the player's behalf (live)

**Evidence.**
- `WowAddonStandards/standards/standards/open-evolutions.md:364`: "DropWatcher's register carries a row marked "(no rule yet)" and its issue #11 is open; QuickComms sends callouts by design. Two addons are not yet a rule; re-check when a third addon sends chat, or either one's register row is challenged"
- `WowAddonStandards/standards/standards/open-evolutions.md:15`: "**#49 chat sender.** … Re-check when the send API moves again …, or a third addon sends chat through the API with the same resolution."
- WowAddonStandards#11 (tri, low), https://github.com/tusharsaxena/WowAddonStandards/issues/11: "The standard has no rule for chat an addon **sends**. … Two roster addons now send: MultiMeters … and Ka0s Drop Watcher … Each wrote its own rules down, and they agree".
- `DropWatcher/docs/ARCHITECTURE.md:578`: "| (no rule yet) chat sent by an addon | The addon whispers and posts to group chat on the player's behalf".
- `DropWatcher/core/Compat.lua:118`: "C_ChatInfo.SendChatMessage, then the bare global (deprecated in 11.2.0)."
- `MultiMeters/core/Compat.lua:912-915`: `function Compat.ChatSender()` … `return _G.SendChatMessage`. `MultiMeters/modules/Export.lua:710`: "RULE TWO — THE HARDWARE EVENT. Since patch 8.2.5 SendChatMessage on SAY, YELL and CHANNEL is only permitted from inside a hardware event". `:29`: "WHY THE WHOLE THING IS A REFUSAL IN COMBAT".
- `CombatTrail/core/Compat.lua:715-718`: `function Compat.ChatSender()` … `if info and type(info.SendChatMessage) == "function" then return info.SendChatMessage end` / `local bare = SendChatMessage`. This is the third same-resolution copy. `CombatTrail/modules/Share.lua:208-212`: `if fighting() then return refuseInCombat() end` / `local send = NS.Compat.ChatSender()` … `pcall(send, text, channel, nil, target)`.
- `QuickComms/modules/SendEngine.lua:14-16`: "Send buttons …: SecureActionButtonTemplate … Arm writes type=macro and the baked line as macrotext". This is the second mechanism: a secure macro the player's click runs.

**Proposed change.** Add a subsection to events-frames-taint after §5, *Chat an addon sends as the player*. It applies to any
addon that puts text in a chat channel as the player:
- **MUST** reach `SendChatMessage` through one Compat seam that resolves `C_ChatInfo.SendChatMessage`, else the deprecated
  global, and call it under `pcall`, so a refusal is a reported failure and never a Lua error.
- **MUST** send only from a player's act: a click, a key, or a timer draining what a click queued.
- **MUST NOT** send SAY, YELL or CHANNEL from a timer, because since 8.2.5 those need a hardware event.
- **MUST** refuse rather than truncate a message over 255 bytes.
- **MUST** respect the chat lockdown and the combat restriction by queueing or refusing out loud, never dropping silently.
- **SHOULD** pace multi-line sends.
- **MUST** print instead of sending under test mode or the simulator (preview-mode).
- A secure-macro sender (`type=macro`, `macrotext`) meets the first three by construction and says so.

The reason: four addons send today, each with privately written rules. They already disagree on combat (CombatTrail and
MultiMeters refuse in combat; the #11 draft has no combat clause). A chat line sent wrongly is player-visible and can be
silently dropped by the server, which is the failure the hardware-event rule describes. In the same change, retire
open-evolutions:364 and decide the #49 chat-sender line (:15): with three same-resolution copies, promotion to
`LibKa0s-Compat-1.0` is due unless the "fallback rung unreachable" objection still holds.

**Bump: minor.** DropWatcher, MultiMeters, CombatTrail and QuickComms each need a check against the clauses. DropWatcher's
"(no rule yet)" row retires or becomes a named deviation.

## C-02 — performance-§12 and out-of-combat cost (live, patch)

**Evidence.**
- `WowAddonStandards/standards/standards/performance.md` §12 ("What it does NOT suspend"): the exempt page states "that the addon brackets nothing … The question *"how much does this addon cost?"* still gets an answer; the answer is *"nothing measurable, and here is why we know"*."
- BankLedger#9 (wnd, low), https://github.com/tusharsaxena/BankLedger/issues/9: "This addon's real costs are bursty and out-of-combat: Reconcile's ~1600-slot rescan (`modules/Ledger.lua:519, 532-536`) and `Database:Stats`' O(n) pass plus ~20 sorts … **Revisit only if** the library grows a non-combat window mode (an arm bounded by a bank session)".
- `BankLedger/docs/performance.md:7`: "the answer to *how much does this addon cost?* is **nothing measurable while you are fighting**". The repo already narrowed §12's phrase locally.
- LibKa0s#5 (tri, low), https://github.com/tusharsaxena/LibKa0s/issues/5: "BankLedger and LootHistory are out-of-combat addons — the current combat-gated protocol has nothing to measure for them … An out-of-combat variant is what makes Perf adoptable across the whole collection".
- open-evolutions.md has no match for "out-of-combat" or "out of combat".

**Proposed change.**
1. In §12, change the exempt page's prescribed answer to "nothing measurable **in combat**". Require the page to name any
   bursty out-of-combat work the sweep found and how it was last measured. BankLedger already does this, citing
   `GetAddOnCPUUsage` deltas from its 2026-07-27 review.
2. Add an open-evolutions entry, *An out-of-combat capture window (library-first, LibKa0s#5)*. The trigger: when
   `LibKa0s-Perf-1.0` ships a window bounded by something other than combat (a bank session, an explicit stop), §12's
   criterion (b) no longer holds for addons like BankLedger, and the exemption gets a re-check.

The reason: an exemption whose stated answer is "nothing" for an addon that runs a 1600-slot rescan is a claim the record
cannot back. The repo whose numbers are on the table has already corrected the wording.

**Bump: patch.** Wording, plus a ledger entry. No addon becomes non-compliant, because existing exempt pages that say
"nothing measurable" stay acceptable until a re-check.

---

# Part D — LibKa0s and the standard; consumer vendored copies (category 8)


**Read:** LibKa0s at `master` = tag **v1.128.0** (`d01233d9`/merge `e61a8c7c`, 2026-12-07, clean tree); `tests/majors.lua` at v1.123.0, v1.124.0, v1.128.0; `LibKa0s/LibKa0s.xml` at v1.124.0 and v1.128.0; CHANGELOG v1.124.0–v1.128.0; `docs/api/README.md` plus the current `members-*.json` of all 30 majors; `docs/releasing.md` (Consumers table); 20 open LibKa0s issues. Standard: library-stack (§7), options-ui-§14, clients-§11, frame-layering-§6, standalone-windows (*Resizing*), toc-file-§5, testing-§15, open-evolutions. Consumers: all 20 rostered addons plus TradeCraft (**unrostered**). Each one's `libs/LibKa0s/` and `tests/_kit/` diffed (`diff -rq`) against `git archive <tag>` of the tag its CLAUDE.md names, and its git log since 2026-11-06 for commits touching those paths. The harvest's previous findings (2026-11-06 F8-01..F8-06) were read to dedup.
**Could not read:** nothing. LootHistory's checkout is on branch `docs/2026-12-07-toast37-signoff` (one modified file, `docs/smoke-tests.md`). Its `master` names the same tag (v1.128.0), so the result holds either way.

## 0. `bash scripts/check-standard.sh` (read-only run, exit 1)

```
ok   cr-bytes: no tracked file carries a CR
ok   gitattributes: .gitattributes matches line-endings-§5's LF body
ok   citations: 2642 filename-§N citations resolve
ok   sections: 32 section files, all listed
ok   anti-patterns: #1–#131 contiguous, index agrees
ok   version-stamps: v2.125.0, 2026-12-01 restated in all four places
ok   links: relative .md links resolve across 46 live docs
FAIL libka0s-counts: standards/standards/library-stack.md says 'ships **twenty-nine LibStub majors across one hundred and seven files' (29 majors, 107 files); ../LibKa0s v1.128.0 ships 30 and 110
FAIL libka0s-counts: standards/STANDARDS.md says 'twenty-nine majors across one hundred and seven files' (29 majors, 107 files); ../LibKa0s v1.128.0 ships 30 and 110
FAIL libka0s-counts: standards/EXECUTIVE_SUMMARY.md says 'twenty-nine LibStub majors across one hundred and seven files' (29 majors, 107 files); ../LibKa0s v1.128.0 ships 30 and 110
check-standard: FAILED
```

The F10-01 gate from the last harvest works: it caught the drift. It covers only three places, though. The same stale count also appears at open-evolutions.md:13 ("twenty-nine majors across one hundred and seven files") and :44 ("adoption spans twenty-nine majors"), library-stack.md:147 and :163 ("twenty-six of the twenty-nine majors"), and NEW_ADDON_CONTEXT.md:1467, and the script reads none of those (finding D-09).

## 1. Library vs prose — what moved since the standard's last catch-up

The standard counts at **v1.124.0** (29 majors, 107 files). The library is at **v1.128.0**: **30 majors, 110 files**.

| Tag | Date | What shipped | In the standard? |
|---|---|---|---|
| v1.124.1 | 12-02 | WidgetsDragPlace 2, Feed 4.6.5.2.3.2, Callout 7: every number reader asks `issecretvalue` first. Fix only, no member change | n/a (no rule surface) |
| v1.125.0 | 12-04 | Feed 4.7.6.3.3.3: `layout.countEdge`, `style.iconZoom/iconAlpha/iconBorderFromSkin`, `style.barAlpha`. Additive style keys | no (descriptor keys; the standard does not enumerate them) |
| v1.126.0 | 12-04 | WidgetsHeader 4 `btn:SetTint/GetTint`; **Feed 5 `d.strata`** | no. frame-layering-§6 still says Feed = `HIGH` (D-06) |
| v1.127.0 | 12-04 | **ForeverDB 5** (Full-aware `ItemSources/SkinnedFrom/VendorPrice/VendorPriceAt`, `origin`, `vendorInfo`); **new major `LibKa0s-Recipes-1.0`** (`Recipes`, `RecipesForever`, `GatherNodes`: `Build/Get/ByReagent/ByMade/GatherNode/Count`); DebugLogDiagnostics 16; kit 69, 70 (`mock_recipes.lua`) | **no**. "Recipes" appears nowhere in `standards/` (D-01). ForeverDB row frozen at minor 1 (D-02) |
| v1.128.0 | 12-07 | Feed 5.8.7.3.3.3 `style.glowThickness/glowIntensity`; **kit 71 `Kit.run{ afterSuite = fn }`**, run before the leak gate measures each suite | no (D-07) |

**Older gaps the v2.125.0 catch-up missed** (each shipped before v1.123.0):
- **ForeverDB minors 2–4** (v1.115.0–v1.117.0): `SearchItems`, `QuestsForItem`, `RewardFrom`, `StartsQuest`, `SkinnedFrom`, `Object`, `WorldToMap`, `VendorPriceAt`, `FullStatus`, `LoadFull`, `FullCost`. None of these 11 functions is named in the standard. The row still says the adapter reads the base alone (D-02).
- **Compat minor 6** (v1.110.0): `ContainerGroups`, `CONTAINER_PATTERNS_BY_CLIENT`, `CanViewCharacterBank`, `NumPurchasedBankTabs`, `BankerKind`, `UnreadyBankContainers` (LibKa0s `docs/api/README.md:166`). The Compat row (library-stack.md:94) stops at minor 4. Three addons consume them: BankLedger `core/Compat.lua:129`, LootHistory `core/CompatClient.lua:233`, OutfitterReborn `core/Compat.lua:855` (D-05).
- **`O.PageBanner{ acts }`** (OptionsTabs minor 13, v1.84.0, `3ff30a38`; cap raised to 4 at minor 18, v1.124.0). The standard still says the banner takes one action (D-03).

**Members the standard tells addons to call that the library no longer has (the worse direction).** I checked every backticked `W.`/`O.`/`S.`/`D.`/`Core.`/`Sim.`/`Kit.`/… member in twelve sections (library-stack, options-ui, standalone-windows, skinning, preview-mode, debug-logging, slash-commands, testing, launcher, frame-layering, performance, clients) against the library and kit source at v1.128.0. Two hits, and both are correctly described as removed or rejected: `O.__releaseChrome` (library-stack.md:160, "The first removal") and `O.GlowGroup` (library-stack.md:100, "rejected in LibKa0s#56"). **No removed member is prescribed.** The one stale description of *behavior* is options-ui-§14's "at most one `action`" (D-03): it tells authors to build by hand what the library ships.

**Inter-module dependencies.** `Recipes.lua:39-41` floors on Core minor 1 (`local NEEDS_CORE = 1`) and calls no Core member. Its secondaries read Compat at call time (`RecipesForever.lua:49`, `GatherNodes.lua:41`). So library-stack.md:163's "Twenty-six of the twenty-nine majors floor on Core … thirteen of those twenty-six gate on it without calling a single member" becomes **27 of 30**, and **14 of 27** gate without calling a member, with `Recipes` joining the set.

## 2. Consumer drift — vendored copies vs their tags

| Repo | Vendored tag | Kit rev | Behind newest (v1.128.0 / kit 71) | `libs/LibKa0s` code vs tag | `tests/_kit` vs tag |
|---|---|---|---|---|---|
| AbsorbTracker, AuraMaster, BankLedger, CharacterLedger, CombatTrail, ConsumableMaster, DropWatcher, ItemSearch, KickCD, LibKa0sSkinTester, MultiMeters, OutfitterReborn, PanelMaster, PartyFrameEnhanced, PremadeGroupsFilterExtension, PrettyChat, QuickComms, RangeMaster, WhatGroup (19) | v1.124.1 | 68 | 4 releases (v1.125.0–v1.128.0), 3 kit revisions | identical | identical |
| TradeCraft (unrostered) | v1.127.0 | 70 | 1 release, 1 kit revision | identical | identical |
| LootHistory | v1.128.0 | 71 | current | identical | identical |

- **Local modifications: none (0 of 21).** Every non-media difference is zero. The only differences are under `media/icons/` and `media/sounds/callout/`, and each one matches the repo's `LibKa0s icons:` / `LibKa0s sounds:` declaration, as pruned by the tag's `tools/prune-icons.lua` (library-stack-§8, *The sound subset*). Only CombatTrail declares callout voices. No addon has extra files beyond the tag. **No anti-pattern #45 debt.**
- **History since 2026-11-06.** Every commit that touched `libs/LibKa0s` or `tests/_kit` and is not titled as a re-vendor was checked. They touch `media/icons` only (e.g. AbsorbTracker `0c4392d` GLYPH-01, CombatTrail `338dc41`, DropWatcher `1706c61`), apart from two exceptions. ItemSearch `58e7d55` is its scaffold. ConsumableMaster `20f4c60` (2026-11-08) is a re-vendor v1.93.0 → v1.94.0 folded into a feature commit ("LibKa0s v1.94.0 re-vendored" in the body, `Compat.lua`/`Skin.lua` changed), byte-identical to the tag, not a fork. That shape would hide from open-evolutions' proposed "a re-vendor commit implies a bundle" gate if the gate keys on the subject line. Below-bar note on that entry.
- **Cause analysis:** there is no drift, so there is no cause to report. The one recurring host-side shape that fills a library gap is D-04, the resize coalescer, and it lives outside `libs/`.
- **What the 19 at v1.124.1 lack.** Feed style keys (consumers: LootHistory, LibKa0sSkinTester), `SetTint`, ForeverDB 5 (consumer ItemSearch; TradeCraft already has it), Recipes (ItemSearch's adoption, ItemSearch#8), the DebugLog report's Recipes line, kits 69–71 (mocks, `afterSuite`). No fix that needs shipping out is pending: v1.124.1's secret-compare fix reached all 21. LibKa0s#126 ("Re-vendor the other consumers to v1.122.0") is stale by tag name.
- **Re-cut tags (vote).** Since 2026-11-06, 19 of the 21 repos re-copied **re-cut** tags. All except ItemSearch and TradeCraft did, 3–7 re-copy commits each: v1.105.0 and v1.109.0 in 18 repos, v1.113.0 in PartyFrameEnhanced, v1.95.0 in QuickComms. Examples: AbsorbTracker `f2350d1` "RV-AT: Re-copy the test kit from the re-cut v1.105.0 tag (LibKa0s LK-FIX-1)"; AbsorbTracker `9fd8dfb` "FU-RV-AT: Re-copy Compat.lua (minor 5) and Sim.lua (minor 4) from the re-cut v1.109.0"; PartyFrameEnhanced `590086f` "Re-vendor LibKa0s's re-cut v1.113.0"; QuickComms `48c8d25` "Re-vendor the re-cut v1.95.0 tag". The provenance line still names no commit (AbsorbTracker CLAUDE.md:47 "Bundles [LibKa0s](…) v1.124.1 (MIT)."). Since v1.124.0 the library has cut a patch tag (v1.124.1) instead of re-cutting, which is the practice the entry wants. **vote: "A moved `LibKa0s` tag".**

## 3. Host-side re-implementations of a shipped member (adoption debt)

| Host copy | Library member | Status |
|---|---|---|
| ItemSearch `core/RecipeReagentsForever.lua` (1025 lines, "Build: 1.60.1.70938") + `core/GatherNodes.lua` (55 lines) + `tools/seeds/recipes.py` | `LibKa0s-Recipes-1.0` (`RecipesForever.lua` 817 lines, "Build: 1.60.1.71139"; `GatherNodes.lua` header: "Moved from Ka0s Item Search's core/GatherNodes.lua … the rows are unchanged") | Tracked: ItemSearch#8 "Adopt LibKa0s-Recipes-1.0 in place of the local recipe and gather-node tables"; LibKa0s `docs/releasing.md:897` "Ka0s Item Search keeps … until it adopts the major". The two generated tables are already at **different client builds**: drift by construction while both exist |
| CombatTrail `modules/Sizing.lua:88` `Sizing.MakeResizable`, CharacterLedger `modules/Chrome.lua:769` `C.MakeResizable` | none. Core's `MakeResizable` runs `onResize` on every tick (`Core.lua:862-865`) | Not adoption debt. It is a **missing library feature** (D-04) |
| OutfitterReborn `core/ItemSetup.lua:47`, BankLedger `core/CoreSetup.lua:146`, LootHistory `core/CoreSetup.lua:85`, ItemSearch/TradeCraft `core/ForeverDBSetup.lua:46-49` | Item, Core, ForeverDB | Degradation stubs behind `if Item then … else` (OutfitterReborn `ItemSetup.lua:12-13`: "the documented duplication a degrade stub carries"). Sanctioned, not debt |

**Does "owed at adoption" cover the Recipes case?** Only by inference. library-stack-§7, *What a re-vendor owes and what adoption owes* (library-stack.md:134-143) is scoped to "Every rule v2.113.0 adds for a surface of `LibKa0s v1.105.0`" and closes with the general "Once an addon has adopted a feature … a host copy beside the library's is #47". The v1.75.0 paragraph (library-stack.md:124) applies the opposite default: "once an addon carries v1.75.0, a hand-built copy of any of them is #47 as written". So for a member *moved out of* a host (Recipes from ItemSearch, earlier `Feed` from LootHistory, `ItemIDFromLink` from BankLedger), the standard does not say whether the host's original copy becomes #47 at the **re-vendor** or at **adoption**. ItemSearch at v1.124.1 owes nothing yet. Its first re-vendor to ≥v1.127.0 meets the ambiguity. D-08.

## Findings

| ID | Finding | Repos | Outcome | Lands at |
|---|---|---|---|---|
| D-01 | `LibKa0s-Recipes-1.0` (v1.127.0, 3 files) is undescribed. The counts are 29/107, the truth is 30/110. The dependency sentence is 26/29 and 13/26, the truth is 27/30 and 14/27 | LibKa0s + TradeCraft (consumer), ItemSearch (source) | **live** (patch) | library-stack-§7 table, *The modules*, *Inter-module dependencies*; STANDARDS.md blurb; EXECUTIVE_SUMMARY; open-evolutions :13/:44; NEW_ADDON_CONTEXT:1467 |
| D-02 | clients-§11 and library-stack-§7's ForeverDB row say the adapter reads the base alone and that `Available()` is the only loader. Since v1.117.0 `LoadFull()` loads `ForeverDB_Full`, and two addons call it on their own policy | ItemSearch, TradeCraft (+LibKa0s) | **live** (minor) | clients-§11; library-stack-§7 ForeverDB row; open-evolutions "ForeverDB beyond the adapter's first version" (partly discharged) |
| D-03 | options-ui-§14 says `O.PageBanner` "draws the picker and at most one `action`" and routes multi-act bands to `O.PageHeader`. The library has shipped `acts` since v1.84.0 (cap 4 from v1.124.0), and two addons use it. The open-evolution's re-check trigger ("a second addon's band") has fired | KickCD, LootHistory (+LibKa0s) | **live** (patch: describes shipped behavior, removes no compliant shape) / closes open-evolution "A `PageBanner` that takes several acts" | options-ui-§14 |
| D-04 | Resize coalescing (standalone-windows *Resizing*: "at most one layout pass per rendered frame", full redraw once on release) is hand-built per addon around `Core.MakeResizable`, whose `onResize` fires every tick. Two independent helpers do the same job | CombatTrail, CharacterLedger (DpsRace origin, excluded) | **live**, library-first (no rule change; a candidate additive Core field) | library-stack-§7 / standalone-windows *Resizing* "One shared helper per addon (SHOULD)" → library |
| D-05 | Compat minor 6's bank and container readers are undescribed in the Compat row | BankLedger, LootHistory, OutfitterReborn | **live** (patch) | library-stack-§7 Compat row |
| D-06 | frame-layering-§6's Feed row says `HIGH (lib.STRATA)` and does not mention `d.strata` (Feed 5) | LootHistory (one consumer, recorded deviation) | below-bar (one repo, no stated cost). Fold into D-01's patch | frame-layering-§6 |
| D-07 | Kit 71's `afterSuite` (release per suite before the leak gate) is not named in testing-§15 | LootHistory (`tests/run.lua`, `tests/suite_release.lua`) | below-bar. Fold into D-01's patch | testing-§15 |
| D-08 | It is unclear whether a host's original of a member *moved into* the library becomes #47 at the re-vendor or at adoption. library-stack.md:124 says re-vendor, :134-143 says adoption | ItemSearch (Recipes, ItemSearch#8); past: LootHistory→Feed, BankLedger→Item | **live** (patch, a clarification) | library-stack-§7 *What a re-vendor owes and what adoption owes* |
| D-09 | `check-standard.sh`'s `libka0s-counts` reads 3 of the 8 places that state the count | WowAddonStandards | **live** (patch, tooling; DEPENDENCIES.md lists the checks) | scripts/check-standard.sh |
| D-10 | Kit 68's `toc_paths.lua` (LibKa0s#112) ships the first of the four gates the open-evolution asks for (toc-file-§5, already ruled at toc-file.md:133). The entry still says "Four checks … Re-check at the next kit revision" | LibKa0s + all 21 consumers carry kit ≥68 | **vote/update: "Kit gates the audits keep asking for"** (patch: mark one of four shipped) | open-evolutions |
| D-11 | Re-cut tags were re-copied in 19 repos since 2026-11-06 (v1.95.0, v1.105.0, v1.109.0, v1.113.0). Provenance lines name no commit | 19 repos | **vote: "A moved `LibKa0s` tag"** | open-evolutions |
| D-12 | Consumer vendored-copy drift | 21 repos | none (0 local modifications; media prunes match each repo's declarations) | — |
| D-13 | Members the standard prescribes that the library removed | — | none | — |
| D-14 | TradeCraft is unrostered, yet LibKa0s v1.127.0 cut a major and ForeverDB 5 for it, and LibKa0s `docs/releasing.md:896-897` names it as a consumer | TradeCraft | audit-debt (roster; standards/ADDONS.md) | standards/ADDONS.md |
| D-15 | Re-vendor folded into a feature commit (ConsumableMaster `20f4c60`), byte-identical | ConsumableMaster | below-bar (note on "Kit gates …": key the bundle gate on content, not the subject line) | — |

## Evidence and drafts for LIVE findings

### D-01 — Recipes major undescribed; counts
- `LibKa0s:tests/majors.lua` (v1.128.0) lists 30 majors. Row 13: `major = "LibKa0s-Recipes-1.0"`, files `Recipes, RecipesForever, GatherNodes`. `LibKa0s.xml` v1.124.0→v1.128.0 diff: `> Recipes.lua > RecipesForever.lua > GatherNodes.lua`.
- `LibKa0s:CHANGELOG.md:38ff` "the new `LibKa0s-Recipes-1.0` key **1.1.1** (Recipes minor 1, RecipesForever minor 1, GatherNodes minor 1) … `Build()`, `Get(spell)`, `ByReagent(item)`, `ByMade(item)` … `GatherNode(name)` and `Count()`, every one lazy".
- `LibKa0s:LibKa0s/Recipes.lua:39-41` `local NEEDS_CORE = 1` / `if not core or (core.MINOR or 0) < NEEDS_CORE then return end`. No other `core.` use.
- `WowAddonStandards:standards/standards/library-stack.md:86` "ships **twenty-nine LibStub majors across one hundred and seven files**"; `:163` "**Twenty-six of the twenty-nine majors** floor on `LibKa0s-Core-1.0` … **thirteen of those twenty-six** gate on it without calling a single member".
- Consumer: `TradeCraft` imports `LibKa0s-Recipes-1.0`; `LibKa0s:docs/releasing.md:897` "Ka0s TradeCraft is the consumer it is cut for".

**Draft (patch).** Add a library-stack-§7 table row: `LibKa0s-Recipes-1.0` | `Recipes.lua`, `RecipesForever.lua`, `GatherNodes.lua` | WoW Forever's recipe table and the hand-curated gathering-node skills (from `LibKa0s v1.127.0`, moved from Item Search with its generator `tools/seeds/recipes.py`). It has lazy lookups `Get`, `ByReagent`, `ByMade`, `GatherNode`, `Count`, and builds once on the first ask. `RecipesForever.lua` is generated (clients-§10), and a re-frozen table is a new `DATA_MINOR` and a release. It floors on Core minor 1, calls no member, and reads Compat at call time. Recount everywhere: 30 majors and 110 files, `Recipes` three files, 27 of 30 floor on Core, 14 of 27 MINOR-only. Reason: a major the standard does not name is one an author cannot find and will re-implement. The last harvest recorded this exact miss (F8-01, IconBrowser). Bump: patch.

### D-02 — ForeverDB_Full is read and loaded; clients-§11 says it is not
- `WowAddonStandards:standards/standards/clients.md:190` "**MUST** load it only when a feature first asks, never at login: the adapter's `Available()` is the only call that loads it"; `:196` "ForeverDB's two sibling addons, `ForeverDB_Full` and `ForeverDB_Locales`, are not read by the adapter's first version; reading them is a later minor of the library (open-evolutions)."
- `library-stack.md:98` "It reads the base `ForeverDB` addon alone (`ForeverDB_Full` and `ForeverDB_Locales` are a later minor, open-evolutions)"; the lookups listed are minor 1's seven.
- `LibKa0s:LibKa0s/ForeverDB.lua:37-38` "ONLY caller of C_AddOns.LoadAddOn("ForeverDB"), once a session. ForeverDB_Full loads only when a host calls LoadFull(), its one caller of C_AddOns.LoadAddOn("ForeverDB_Full")"; `:57` "ForeverDB_Locales is not read." `docs/api/README.md:223` minor 4 (v1.117.0) "`VendorPriceAt` … `FullStatus`, `LoadFull`, `FullCost`".
- `ItemSearch:modules/ItemSearch.lua:30-33` "LibKa0s's LoadFull() is its one loader; WHEN is this file's policy, the `fullDB` setting: "window" (the default) loads it on the Item Search window's first open … never in combat"; `:197` `local ok, reason = FDB.LoadFull()`.
- `TradeCraft:modules/TreeView.lua:40` "(NS.ForeverDB.LoadFull), once a session each. Never in combat"; `:86` `local ok, reason = NS.ForeverDB.LoadFull()`.

**Draft (minor).** clients-§11: "`Available()` loads the base addon and `LoadFull()` loads `ForeverDB_Full`. Each is the only caller of its `LoadAddOn`. Both **MUST** be reached only from a feature's first ask, never from file load or login. A `LoadFull()` **MUST NOT** run in combat (the ~12 MB load is a hitch), and its timing is the addon's stated setting or policy. Once Full is loaded, from whatever source, the source lookups read its uncapped rows (minor 5). `ForeverDB_Locales` is still unread." Add Full's size to the performance-page bullet. Update the ForeverDB row to minor 5's surface. Narrow the open-evolution to Locales plus the two unverified items. Reason: the rule as written makes both consumers non-compliant on paper, for using the library's own sanctioned loader. Bump: minor, because the no-combat clause is new. Both consumers already comply (each says "never in combat").

### D-03 — PageBanner acts
- `WowAddonStandards:standards/standards/options-ui.md:387` "`O.PageBanner` draws the picker and at most one `action`. A band holding the picker and further acts on one row is one `O.PageHeader` block … A banner arm taking several acts is an open evolution, not ruled at v2.88.0."
- `open-evolutions.md:251-256` "a `PageBanner{ acts = { ... } }` arm would keep the picker library-drawn beside them … Re-check when a second addon's band needs it."
- `LibKa0s:LibKa0s/OptionsTabs.lua:868` `local MAX_BANNER_ACTS  = 4`; `:997-998` `if #acts > MAX_BANNER_ACTS then print(("PageBanner: %d acts given, the band holds %d."):format(...))`; first shipped `3ff30a38` "LK-M2-59: Add … banner acts" (v1.84.0); cap 3→4 at OptionsTabs 18 (v1.124.0, CHANGELOG "ruling U-08d's cap (`MAX_BANNER_ACTS`, minor 13) moves from 3 to 4").
- `KickCD:settings/Panel_Render.lua:146` `acts = bandActs(ctx.unit),`; `LootHistory:settings/PanelToasts.lua:226` `acts = bannerActs(),`.

**Draft (patch).** Replace the bullet with: "`O.PageBanner{ acts = {…} }` draws the picker and up to four acts on the band's one row, in equal cells (`MAX_BANNER_ACTS`, OptionsTabs minor 18). A fifth is not drawn, and the host is told. A page with more acts than that takes the `General` escape above." Close the open-evolution as *Shipped* (v1.84.0, two consumers). Reason: the standard routes authors to a hand-built `PageHeader` band for a shape the library draws, which is the duplication #47 exists to stop. Bump: patch (a `PageHeader` band stays compliant).

### D-04 — The resize coalescer belongs in Core
- `LibKa0s:LibKa0s/Core.lua:862-865` "onResize … run on mouse-up after sizing and on every OnSizeChanged … It runs every size tick: relayout here, never persist."
- `CombatTrail:modules/Sizing.lua:8-10` "NS.MakeResizable (LibKa0s-Core-1.0) runs a window's onResize on every OnSizeChanged, and while the grip is dragged that is every frame. A window whose relayout is a full redraw … then falls behind the cursor."; `:88` `function Sizing.MakeResizable(frame, opts)` (size/layout/redraw/done/canResize, "at most once a frame").
- `CharacterLedger:modules/Chrome.lua:752-756` "The one resize helper (standalone-windows, Resizing): every resizable window hands it its cheap layout and its full redraw. A size change only marks the layout dirty, and one pass runs on the next rendered frame … The full redraw and the save run once, on the grip's release (LibKa0s's onResizeStop)."; `:769` `function C.MakeResizable(frame, spec)`.
- `WowAddonStandards:standards/standards/standalone-windows.md:132` "**Size changes MUST be coalesced to at most one layout pass per rendered frame.**"; `:135` "**One shared helper per addon (SHOULD).**"
- Other `MakeResizable` callers have no coalescing marker: BankLedger `modules/Browser.lua:1112`, DropWatcher `modules/Window.lua:429`, ItemSearch `modules/ItemSearchWindow.lua:590`, LootHistory `modules/Browser.lua:777`, MultiMeters `modules/Window_Frame.lua:423`. Unverified whether each one's `onResize` is cheap enough to need it.

**Draft (no rule change; library-first).** File a LibKa0s issue for an additive `MakeResizable` field, e.g. `layout` (coalesced to one call per rendered frame while the grip is held) beside `redraw` (once on release, before `onResizeStop`). Then standalone-windows *Resizing* changes "one shared helper per addon" to "the library's coalesced arms, or a host helper written before it adopts". This clears bar 1: two independent consumers with the same semantics, and the rule already mandates the semantics, so bar 3 is pre-tested. Reason: the standard requires every resizable window to coalesce, and the two addons that do it wrote the same ~60 lines. That is the duplicated helper the library exists to hold. Bump: none now. Patch later, when the field ships.

### D-05 — Compat minor 6 undescribed
- `LibKa0s:docs/api/README.md:166` "**`Compat.lua` 6** (the container groups and bank readers: `ContainerGroups`, `CONTAINER_PATTERNS_BY_CLIENT`, `CanViewCharacterBank`, `NumPurchasedBankTabs`, `BankerKind`, `UnreadyBankContainers`; LibKa0s#101". Shipped v1.110.0.
- `library-stack.md:94` (Compat row) ends its member list at "from `LibKa0s v1.94.0` (Compat minor 4) … `RegionalNames`, `UnitCharacterName`, `CharacterKey` and `RealmKey`".
- Consumers: `BankLedger:core/Compat.lua:129` `Compat.ContainerGroups = CompatLib and CompatLib.ContainerGroups or containerGroupsStub`; `LootHistory:core/CompatClient.lua:233` `Compat.BankerKind = CompatLib and CompatLib.BankerKind or function(interactionType)`; `OutfitterReborn:core/Compat.lua:855` `local read = CompatLib and CompatLib.BankerKind`.

**Draft (patch).** Append to the Compat row: "and, from `LibKa0s v1.110.0` (Compat minor 6, LibKa0s#101), the per-client container groups and bank readers `ContainerGroups`, `CanViewCharacterBank`, `NumPurchasedBankTabs`, `BankerKind`, `UnreadyBankContainers`". Reason: three addons read the bank through it. A fourth that cannot find it in the standard writes a fifth bag-ID ladder.

### D-08 — When a moved-out host original becomes #47
- `library-stack.md:124` "`SearchBox`, `TestStrip` and `Item.BonusIDsFromLink` need no sentence of their own: once an addon carries v1.75.0, a hand-built copy of any of them is #47 as written."
- `library-stack.md:134` "Every rule v2.113.0 adds for a surface of `LibKa0s v1.105.0` therefore **binds an addon when it adopts the feature**, not when it re-vendors the tag"; `:143` "Once an addon has adopted a feature, the rule binds every site of it, and a host copy beside the library's is #47."
- `ItemSearch:core/GatherNodes.lua` (55 lines) vs `LibKa0s:LibKa0s/GatherNodes.lua:1-3` "Moved from Ka0s Item Search's core/GatherNodes.lua … the rows are unchanged"; `ItemSearch:core/RecipeReagentsForever.lua` "Build: 1.60.1.70938" vs `LibKa0s:LibKa0s/RecipesForever.lua` "Build: 1.60.1.71139"; ItemSearch#8.

**Draft (patch).** Add one sentence to *What a re-vendor owes and what adoption owes*: "A shape **moved into** the library from a host (the source addon's own copy) is owed at **adoption**, which the source addon tracks as an issue the release names. Until then the copy is not #47, but the two **MUST NOT** both be regenerated (a generated table frozen twice at two builds is drift by construction): the host freezes its copy at the library's move." Reason: this states the default that :124 and :134 currently imply in opposite directions, and ItemSearch's first re-vendor to ≥v1.127.0 hits it.

### D-09 — The check's count coverage
- Script output above (3 FAIL lines, all three places). Unchecked places stating the same count: `open-evolutions.md:13` "**twenty-nine majors across one hundred and seven files**", `:44` "adoption spans twenty-nine majors", `library-stack.md:147` and `NEW_ADDON_CONTEXT.md:1467` "twenty-six of the twenty-nine majors", `library-stack.md:163`.

**Draft (patch, tooling).** Extend `libka0s-counts` to every spelled-out "N majors" and "N of the M majors" under `standards/` except `CHANGELOG.md` and the `STANDARDS.md` changelog entry. List the added places in DEPENDENCIES.md and rerun the injected-defect check. Reason: the gate turned a fifth recount drift from silent to loud, but only in three of the eight places the drift lands.

## Dedup summary
- Votes: **"A moved `LibKa0s` tag"** (D-11, 19 repos, 4 re-cut tags since the entry was written); **"Kit gates the audits keep asking for"** (D-10: one of four shipped, so the entry needs an update; D-15 note); **"ForeverDB beyond the adapter's first version"** (D-02: the Full half shipped at v1.117.0, Locales still open).
- Closes: **"A `PageBanner` that takes several acts"** (D-03, shipped v1.84.0, two consumers).
- "Further `LibKa0s` modules": add Recipes (from v1.127.0) to the shipped list (part of D-01).
- "Whether an adopted major needs a full library-absent stub": no new evidence. The stubs seen (ItemSearch/TradeCraft `ForeverDBSetup.lua:46-49`, OutfitterReborn `ItemSetup.lua`) are the sanctioned shape.
- LibKa0s open issues relevant: #129 (CONSUMERS.md stamped v1.109.0), #130 (adoption-prompt.md stops at v1.78.0), both related to "A per-addon adoption command"; #126 stale by tag. None duplicates D-04, so a new issue is needed.

---

# Part E — Patterns (categories 1, 2, 9, 10)


**What was read.** 21 addon repos: the 20 rostered addons plus **TradeCraft (UNROSTERED, has a TOC; included and flagged)**.
DpsRace is excluded. Per repo I read `core/`, `modules/`, `settings/`, `defaults/` and `locales/`, plus `tests/` minus
`tests/_kit/`, `tools/`, the `docs/` listing, and the root files (`.pkgmeta`, `.luacheckrc`, `.gitignore`, `Bindings*.xml`).
`libs/` was skipped. For comparison I read LibKa0s at `v1.128.0-1-ge61a8c7c`: `LibKa0s/LibKa0s/*.lua`, the
`testkit/` gate list and `tests/mock_menu.lua`.

**How it was measured.**
- `^local function` name census over the source dirs: 5,000+ definitions.
- A normalized-body hash scan over every `function` of 4 or more lines, keeping hashes found in 3 or more repos: 57 clusters.
- File census of `tests/`, `tools/` and `docs/`, plus `.pkgmeta` and `.gitignore` entry census.
- `bash scripts/check-standard.sh` run in WowAddonStandards.

**Not read.** The issue stores, and the audit and review bundles beyond spot greps (other sweeps own those).
Helper scripts are in `/tmp/claude-1000/s/833972246836/scratchpad/E/`.

**Headline.** The three newest addons are ItemSearch, CharacterLedger and TradeCraft. They were scaffolded from the
standard's own templates and from each other, and they diverge from the other 18 at exactly the places where
`NEW_ADDON_CONTEXT.md` and the section templates lag behind collection practice. Two examples are the `.luacheckrc`
top-level `ignore` and the `.pkgmeta` lines for `CLAUDE.md` and `DEPENDENCIES.md`. Second headline: `check-standard.sh`
**FAILS today**, because LibKa0s v1.128.0 ships 30 majors in 110 files against the standard's stated 29 and 107. It also
checks only 3 of the 8 places that restate the count.

---

## Summary table

| ID | Finding | Repos | Outcome | Lands in |
|---|---|---|---|---|
| E1-01 | Lint template contradicts practice: 18/21 have **no top-level `ignore`** and 12 gate that with a private test; the lint template and NEW_ADDON_CONTEXT carry `ignore = {"212/self","212/event"}`, and the 3 newest copied it | 21 (18 vs 3) | **live** | lint (template + MUST NOT bullet), NEW_ADDON_CONTEXT `.luacheckrc` |
| E1-02 | `.pkgmeta` ignores `CLAUDE.md` + `DEPENDENCIES.md` in 18/21; the packaging template and NEW_ADDON_CONTEXT list neither, so the 3 newest ship both to players | 21 (18 vs 3) | **live** | packaging template + bullet, AUDIT.md check (a) |
| E1-03 | An in-game client probe (`modules/Probe.lua` + a `probe` verb) in 8 repos, in two placements (top-level `probe` ×5, `debug probe` ×3); `probe` is not reserved | 8 | **live** (pick one) | slash-commands-§2, debug-logging-§15 |
| E1-04 | `docs/forever-probes.md` (owner-run sheet, `Result:` line, date + build, "an agent never fills a result") in 4 repos, against forever-quirks-§1's template that puts "probe tables" inside `docs/forever-quirks.md` | 4 (+1 follows the template) | **live** (codify or forbid) | documentation-§3 Tier 2/3, forever-quirks-§1 |
| E1-05 | `NS.RetireFonts` + `RETIRED_FONTS` migration, byte-identical in 9 repos, against library-stack's "a saved choice naming a face that did leave needs no migration" | 9 | **live**, LIBRARY change then a standard sentence | library-stack (fonts bullets); LibKa0s-Media |
| E1-06 | First-run **preset picker** window copied from AuraMaster into RangeMaster and LootHistory ("shaped as AuraMaster's", "Modeled on Ka0s Aura Master's"), 1,882 lines, identical helpers | 3 | **live, library-first** → new open-evolutions entry | open-evolutions; LibKa0s-Widgets/Options |
| E1-07 | `tests/client_pin.lua`: each Forever-only addon pins the kit profile itself (3 distinct copies) | 3 | **live, library-first** (kit reads the TOC) | clients-§6/§9, testing-§1 |
| E2-01 | Keyed combat-end queue | 5 (was 4) | **vote** — *Further LibKa0s modules* | — |
| E2-02 | Coalesced refresh | ≥6 (unchanged, TradeCraft new) | **vote** — *Further LibKa0s modules* | — |
| E2-03 | `PlainString` / `PlainNumber` | **10 repos, 34 definitions** (was 4) | **vote** — *Further LibKa0s modules* (Compat), now with a semantic split | — |
| E2-04 | Frame position `relPoint` vs `relativePoint` | 16 | **vote** — *Whether an unlock anchor has to be the library's handle*; the library has **picked `relPoint`** (`DropRecord`, v1.123.0) | — |
| E2-05 | Testkit: chat capture **absorbed** (kit `M.__printed`); `mock_menu.lua` still 12 copies plus one in LibKa0s's own `tests/`; deep-equal 5 repos, deep-copy 6 | 6 / 12 / 5 / 6 | chat: **adoption debt**; menu/deep-*: **vote** — *Further LibKa0s modules* (testkit) | — |
| E2-06 | Generator `--check` modes | 3 (AM, OR, PM), unchanged | below-bar (watch list holds) | — |
| E2-07 | `core/SkinSetup.lua` host glue | **21 files, 13,735 lines** (was 17, 11,779) | **vote** — *A per-addon adoption command* / Skin host factory | — |
| E2-08 | Schema library-absent stub: `SplitPath` | **23 definitions in all 21 repos** (was 17); `HostSchemaStub` 162 identical lines ×3 newest | **vote** — *Whether an adopted major needs a full library-absent stub* | — |
| E2-09 | Name-Realm key | Library **partly absorbed** (Compat minor 4 `CharacterKey`/`RealmKey`, AceDB `"Name - Realm"` shape); the host record key `"Name-Realm"` (hyphen, normalized realm) is still built in 6+ repos | **vote** — *Further LibKa0s modules* (Compat), narrowed | — |
| E2-10 | Class color by `classFile` | 7 (CharacterLedger new); library `ClassColor(unit, standIn)` is still unit-only | **vote** — *Further LibKa0s modules* | — |
| E2-11 | Tooltip line readers | 5 (was 4) + an internal reader in LibKa0s `VerdictReads.lua` | **vote** — LibKa0s#49 list | — |
| E2-12 | Test fixture homes: `tests/degraded_env.lua` | **10** (was 3), 10 distinct, stated cost | **live, library-first** → see E10-04 | testing-§8 |
| E2-13 | Seed tooling: `tools/seeds/*.py`, each with its own `fetch_table` wago.tools downloader | 13 repos, 18,759 lines | **vote** — *A shared DB2 reader for seed validation* (dev-copilot#1 still open: no `scripts/wago.py`) | — |
| E9-01 | File-path header comment | 13 at 100%, 4 above 85% | settled: documentation-§9 (SHOULD); laggards are audit debt | — |
| E9-02 | Section banners: `-- ── X` in 21/21, `-- -----` in 16, `-- ===` in 2 | 21 | below-bar (no cost) | — |
| E9-03 | `enable-nolib-creation: no` in `.pkgmeta` | 6 | below-bar (the packager default; no cost) | — |
| E9-04 | `<Major>Setup.lua` seams, split `enUS_<Topic>.lua`, `docs/seed-research/`, `docs/validate-seeds.md`, `docs/superpowers/research/`, self-ignoring `.pytest_cache`, `tools/` | many | settled: layout-§1, localization-§6, documentation-§3, clients-§10, packaging (v2.124.0) | — |
| E9-05 | `Bindings_Mainline.xml` (per-client bindings) | 1 (CombatTrail) | **vote** — *A per-client bindings shape* (no growth) | — |
| E9-06 | BankLedger lists `.gitignore` in `.pkgmeta` but has no `.gitignore` | 1 | audit-debt (packaging: "an entry binds only when the entry exists") | — |
| E10-01 | No kit gate for lint's "no blanket ignore"; 12 private copies, 3,399 lines | 12 | **live** with E1-01: kit suite | lint; LibKa0s testkit |
| E10-02 | No kit gate for preview-mode's sample-name rule (anti-pattern #128); 15 private copies | 15 | **live, library-first** | preview-mode, *Sample characters*; testkit |
| E10-03 | No kit gate for documentation-§1/§3 doc shape; 13 repos wrote their own | 13 | **live, library-first** | documentation-§1/§3; testkit or AUDIT.md |
| E10-04 | testing-§8 MUSTs a real library-absent load, and the kit ships no builder; 10 copies | 10 | **live, library-first** | testing-§8; kit `loader.lua` |
| E10-05 | The glyph guard is an opt-in call, not a kit suite; 3 repos never wire it | 3 (CT, IS, LSkT) | **live** (kit suite) + audit debt ×3 | localization (the *Guarded* bullet) |
| E10-06 | `check-standard.sh libka0s-counts` reads 3 of 8 restatements; it fails today (30/110), and anti-patterns #48's "Nineteen of LibKa0s's twenty majors" is stale and unchecked | WowAddonStandards | **live** (script change) | `scripts/check-standard.sh`, anti-patterns #48 |
| E10-07 | packaging's strong check covers only root **dot**-entries; non-dot dev docs (`CLAUDE.md`, `DEPENDENCIES.md`) escape every check | 3 shipping | **live** with E1-02 | AUDIT.md check (a) |
| E10-08 | Re-measure of open-evolutions *Kit gates the audits keep asking for*: toc-file-§5 path gate **shipped** (kit rev 68, `test_toc_paths.lua` vendored in 21/21); Slash-stub help row: no live instance (DW, PGFE clean); `.pkgmeta` `media/logos/` and "re-vendor implies bundle" gates are still absent | — | **vote** (partial close) | open-evolutions |

---

## Live findings: evidence and draft changes

### E1-01 + E10-01. The lint template carries the blanket `ignore` the collection has removed

**Count.** No top-level `ignore` in **18** repos: AbsorbTracker, AuraMaster, BankLedger, CombatTrail, ConsumableMaster,
DropWatcher, KickCD, LibKa0sSkinTester, LootHistory, MultiMeters, OutfitterReborn, PanelMaster, PartyFrameEnhanced,
PremadeGroupsFilterExtension, PrettyChat, QuickComms, RangeMaster, WhatGroup. A top-level `ignore` in **3**:
ItemSearch, CharacterLedger, TradeCraft, the three newest.

A private gate, `tests/test_lintconfig.lua`, sits in **12** repos as 12 distinct copies of 3,399 lines in total:
AbsorbTracker, AuraMaster, BankLedger, ConsumableMaster, KickCD, LibKa0sSkinTester, LootHistory, MultiMeters,
PanelMaster, PrettyChat, RangeMaster, WhatGroup. The kit has no such suite.

- `WowAddonStandards/standards/standards/lint.md:12-15`: `ignore = {` / `"212/self",   -- unused argument self` / `"212/event",  -- unused argument event`
- `WowAddonStandards/standards/NEW_ADDON_CONTEXT.md:1409`: `ignore = { "212/self", "212/event" }`
- `ItemSearch/.luacheckrc:7`, `CharacterLedger/.luacheckrc:7`, `TradeCraft/.luacheckrc:7`: `ignore = { "212/self", "212/event" }`
- `CombatTrail/.luacheckrc:13`: `-- NO TOP-LEVEL \`ignore\`: a blanket reaches every file, including the ones with no business producing`
- `PartyFrameEnhanced/.luacheckrc:10`: `-- No top-level \`ignore\`: an entry there reaches every file.`
- `AbsorbTracker/tests/test_lintconfig.lua:120`: `test("lintconfig: .luacheckrc sets no top-level ignore", function()`
- **Stated cost**, `AbsorbTracker/tests/test_lintconfig.lua:13-22`: `the entries LOOKED narrow and were not, because a top-level \`ignore\` reaches every file whatever it names. Removing the four lines reported thirty-two findings, and nineteen of them were not conventions at all`

**Draft change.** In lint, delete the top-level `ignore` block from the template. Replace it with a comment and an
example `files["core/<Addon>.lua"] = { ignore = { "212/self" } }` stanza. Sharpen the **MUST NOT** bullet: "A top-level
`ignore` is a blanket whatever codes it names, because it reaches every file; a receiver a calling convention forces
goes in a per-file stanza."

*Reason.* The template contradicts the rule printed three bullets below it. Eighteen repos have already removed the
block, and AbsorbTracker measured what it hid: 32 findings, 19 of them real. A template is what a new addon copies, so
the three addons scaffolded since copied the defect.

Mirror the change in `NEW_ADDON_CONTEXT.md`. The gate belongs in the kit as a `test_lintconfig` suite with the four
checks the 12 copies share; until it ships, open-evolutions *Kit gates* names it.

**Bump: minor.** ItemSearch, CharacterLedger and TradeCraft become non-compliant. The fix is to move `212/self` and
`212/event` into per-file stanzas, or to fix the code.

### E1-02 + E10-07. Dev docs at the root are shipped unless `.pkgmeta` names them

**Count.** `- CLAUDE.md` and `- DEPENDENCIES.md` are in `.pkgmeta` in **18** repos: AbsorbTracker, AuraMaster,
BankLedger, CombatTrail, ConsumableMaster, DropWatcher, KickCD, LibKa0sSkinTester, LootHistory, MultiMeters,
OutfitterReborn, PanelMaster, PartyFrameEnhanced, PremadeGroupsFilterExtension, PrettyChat, QuickComms, RangeMaster,
WhatGroup. Both are absent in **3**: ItemSearch, CharacterLedger, TradeCraft.

- `WowAddonStandards/standards/standards/packaging.md:9-31`: the template names neither file. Its strong check at
  `:45` binds "Every root dotfile and dot-directory", so a non-dot file is outside every check.
- `WowAddonStandards/standards/NEW_ADDON_CONTEXT.md:1431-1452`: the same template, the same gap.
- `AbsorbTracker/.pkgmeta:23-28`: `CLAUDE.md and DEPENDENCIES.md are developer documentation; README.md and LICENSE stay, because players do read those.`
- `CombatTrail/.pkgmeta:13-14`: `- CLAUDE.md        # contributor brief` / `- DEPENDENCIES.md  # contributor toolchain`
- `QuickComms/.pkgmeta:17`: `- CLAUDE.md        # contributor documentation; README.md and LICENSE ship`
- `ItemSearch/.pkgmeta:5-17`: the template verbatim, with no `CLAUDE.md` or `DEPENDENCIES.md` line.

**Draft change.** packaging gains two unconditional template lines (`- CLAUDE.md`, `- DEPENDENCIES.md`) and a
**MUST**: "a root doc that is not for players is ignored; `README.md` and `LICENSE` ship".

*Reason.* documentation-§1/§2/§7 fix the root at exactly three docs plus `LICENSE`, so the packager's view of the root
is fully known. Eighteen addons already keep the two developer docs out of the download. The template is the only
reason three addons ship an agent brief and a toolchain contract to players.

`AUDIT.md` check (a) gains the matching line: `grep -qE '^\s*- (CLAUDE|DEPENDENCIES)\.md' .pkgmeta`.

**Bump: minor.** ItemSearch, CharacterLedger and TradeCraft each owe two lines.

### E1-03. A client probe exists in 8 addons under two verb placements

**Count.** 8 repos.
- Top-level `probe` (5): CharacterLedger, CombatTrail, TradeCraft, ConsumableMaster, QuickComms.
- `debug probe` sub-verb (3): BankLedger, KickCD, LootHistory.
- `modules/Probe.lua` (6): BankLedger, CharacterLedger, CombatTrail, KickCD, LootHistory, TradeCraft. ConsumableMaster
  has `core/SeedProbe.lua` instead.

Output also varies: debug console, JSON for the owner, `db.global.probe`, or a separate SavedVariable
(`ConsumableMasterProbeDB`).

- `CharacterLedger/settings/Slash.lua:56`: `{"probe",       L["Report the client's skill and stat API as JSON, to send to the author"],`
- `CombatTrail/settings/Slash.lua:79`: `{ "probe",       L["Check what this client reports for the meter, casts and your pet"],`
- `TradeCraft/settings/Slash.lua:64`: `{"probe",       L["Print what this client offers TradeCraft"], function() NS.Probe.Run() end},`
- `ConsumableMaster/settings/Slash.lua:318`: `{"probe",         "Seed probe — record item data for the seed lists; try \`/cm probe seed\`",`
- `QuickComms/settings/Slash.lua:75`: `{"probe",    L["Record where you are, your role and the client's emotes, ...`
- `BankLedger/settings/Schema.lua:1074`: `elseif arg == "probe" then` (under `debug`); `LootHistory/settings/Schema.lua:1427`: `if arg == "probe" then`
- `KickCD/core/KickCD.lua:503-504`: `-- The WoW Forever port's probe (MKF-KC-16, modules/Probe.lua): records client facts into` / `-- db.global.probe until stopped.`
- `TradeCraft/modules/Probe.lua:3`: `written to the debug console (debug-logging-§15)`
- Standard: `slash-commands.md:40` reserves `help … debug … skin`, and `probe` is absent. `grep -i probe debug-logging.md` returns nothing.

**Draft change.** In slash-commands-§2, add `probe` to the reserved sub-verbs: "the in-game check of what this client
offers the addon; read-only; its report goes to the console per debug-logging-§15". Pick one placement. Top-level
matches 5 of 8 and the reserved-verb list. `debug probe` stays allowed as an alias. A probe that records across a
session stores under `db.global.probe`, never in a new SavedVariable (savedvariables).

*Reason.* Eight addons built the same tool for the same job: answering the questions a port cannot settle from source.
A player or the owner who types `/xx probe` in one addon and `/yy debug probe` in the next is the per-addon divergence
the reserved list exists to prevent.

**Bump: minor.** BankLedger, KickCD and LootHistory owe a top-level alias. ConsumableMaster's separate SavedVariable
would need a register row or a move.

### E1-04. `docs/forever-probes.md`, an undocumented sheet, against the template's "probe tables" home

**Count.** 4 repos keep `docs/forever-probes.md`: BankLedger (127 lines), DropWatcher (240), KickCD (144), LootHistory
(200). All four use the same shape: owner-run, a `Result:` line with date and client build, and "an agent never fills a
result". CharacterLedger follows the template instead: its probe "corrects the 'assumed (1.12)' rows in
docs/forever-quirks.md". ConsumableMaster has `docs/seed-probe.md` for its seed probe.

- `BankLedger/docs/forever-probes.md:7-8`: `record the answer on its \`Result:\` line with the date and the client build. These are the owner's to run; an agent never fills a result.`
- `KickCD/docs/forever-probes.md:9-10`, `LootHistory/docs/forever-probes.md:9-10`: `These are the owner's to run. An agent never fills a \`Result:\` line.`
- `DropWatcher/docs/forever-probes.md:6-8`: the same contract.
- `CharacterLedger/modules/Probe.lua:3-4`: `... corrects the "assumed (1.12)" rows in docs/forever-quirks.md.`
- Standard: `forever-quirks.md:59`: `… the addon's own Forever quirks: one no second repo has met, its probe tables, its measured API shapes …`. `grep forever-probes` over `standards/` returns nothing.

**Draft change. Decision needed: codify or fold.**
- *Codify (recommended by count):* documentation-§3 Tier 2 gains `docs/forever-probes.md`, triggered while a Forever
  port carries an unanswered probe. It holds one entry per probe: the verb, what to read, the code's safe default, and a
  `Result:` line only the owner fills, with date and build. forever-quirks-§1's template then points there instead of
  saying "its probe tables".
- *Fold:* amend nothing, and the four repos move their sheets into `## <Addon>-specific quirks`.

*Reason.* Four ported addons separated *open questions* from *recorded quirks* in the same way, and the vendored-block
file is the wrong home for a growing worksheet. Today the standard's template says the opposite of what four repos do.

**Bump:** patch to codify (no addon fails), minor to fold (4 repos move a file).

### E1-05. `NS.RetireFonts`: one migration, 9 byte-identical copies, and a sentence that says none is needed

**Count.** `function NS.RetireFonts(t)` with the host table `RETIRED_FONTS = { ["Ka0s Friz Quadrata TT"] = "Ka0s Ubuntu" }`,
the same 9-line body in 9 repos:

| Repo | Location |
|---|---|
| AbsorbTracker | `core/Database.lua:248` |
| BankLedger | `:307` |
| DropWatcher | `:297` |
| LootHistory | `:249` |
| PanelMaster | `:219` |
| PartyFrameEnhanced | `:150` |
| PremadeGroupsFilterExtension | `:54` |
| QuickComms | `:19` |
| WhatGroup | `:33` |

- `AbsorbTracker/core/Database.lua:245-246`: `-- The shipped faces LibKa0s retired, each to its successor (R3-FRIZ; LibKa0s R3-L7).` / `local RETIRED_FONTS = { ["Ka0s Friz Quadrata TT"] = "Ka0s Ubuntu" }`
- `AbsorbTracker/core/Database.lua:421`: `return type(p) == "table" and NS.RetireFonts(p) > 0` (a migration stamp)
- Standard: `library-stack.md:573-574`: `A saved choice naming a face that did leave needs no migration, because an unknown face already falls back to the skin's default.`
- LibKa0s `Media.lua` publishes no retired-face map (`grep -i retire` returns nothing).

**Draft change (LIBRARY first).** `LibKa0s-Media-1.0` publishes the retired-to-successor map and a pure
`Media.RetireFaces(t) -> n`. The standard's fonts bullet trails it: "a face the library retires **to a successor** is
migrated through the library's map in the host's migration runner (savedvariables), never through a host table; a face
retired with no successor needs no migration."

*Reason.* Nine copies of one table mean the next retirement is nine edits, or eight and a miss. The standard's current
sentence is true only for a face with no successor, and the owner ruled a successor for this one.

**Bump: minor** once the library ships. The 9 repos replace the local function, as adoption debt.

### E1-06. The first-run preset picker, copied twice from AuraMaster

**Count.** 3 repos, 1,882 lines: AuraMaster `settings/PresetPicker.lua` (785 lines), RangeMaster `settings/Presets.lua`
(672), LootHistory `settings/ToastPresetPicker.lua` (425). LootHistory `modules/FarmOffer.lua` reuses the same skeleton.

The body hash finds identical `fontString` and `stack` helpers at:
- `AuraMaster/settings/PresetPicker.lua:423`, `:625`
- `LootHistory/settings/ToastPresetPicker.lua:169`, `:299`
- `LootHistory/modules/FarmOffer.lua:137`, `:226`
- `RangeMaster/settings/Presets.lua:354`, `:507`

`toggleLock` also appears in all three.

- `RangeMaster/settings/Presets.lua:20`: `-- THE PRESET PICKER is a window of its own, shaped as AuraMaster's (below)`
- `LootHistory/settings/ToastPresetPicker.lua:4-5`: `Modeled on Ka0s Aura Master's settings/PresetPicker.lua; where the spec's table and that file differ, the spec wins.` (spec dated 2026-12-04, so this copy is days old)
- Standard and library: no hit for `preset picker` or `PresetPicker` (only the *skin* picker, `OptionsSkinPicker`).

**Draft.** This is a new open-evolutions entry: "A first-run preset picker (recorded, library-first)". Three addons hold
copies; the library owns the skin picker and not the general one. Re-check when a fourth addon ships presets, or when
`LibKa0s-Options` or `-Widgets` offers a picker shell. **Bump: patch.**

### E1-07. Forever-only addons each pin the kit profile by hand

**Count.** 3 repos, 3 distinct files: `ItemSearch/tests/client_pin.lua`, `CharacterLedger/tests/client_pin.lua`,
`TradeCraft/tests/client_pin.lua`.
- `TradeCraft/tests/client_pin.lua:1-4`: `pins the vendored kit's client profile to WoW Forever ... so a bare \`lua tests/run.lua\` ... run as the one client this addon ships on`
- Standard: `clients.md:81`: `a \`Forever\` addon \`KA0S_KIT_CLIENT=forever\` on every run, the commit gate included`. The kit
  already reads the TOC's clients (`testkit/client_globals.lua`, `clientsFromToc`).

**Draft (LIBRARY first).** The kit's `MockClient` defaults to `forever` when the root TOC's `## Interface` is
Forever-only. clients-§6 then drops "on every run" for the environment variable. Record it under open-evolutions
*Kit gates*. **Bump: patch.**

### E2-12 + E10-04. The library-absent load builder: 10 copies of what testing-§8 requires

**Count.** `tests/degraded_env.lua` in 10 repos, 10 distinct copies of 323 lines in total: AbsorbTracker, AuraMaster,
BankLedger, ItemSearch, LootHistory, PanelMaster, PartyFrameEnhanced, RangeMaster, CharacterLedger, TradeCraft. The
prior harvest's F2-07 counted 3.
- `AbsorbTracker/tests/degraded_env.lua:1-6`: `builds a SECOND addon environment with LibKa0s absent ... the only honest way to exercise those stubs is a real load without the library`
- **Stated cost**, `LootHistory/tests/degraded_env.lua:8-10`: `two suites now need the same environment and a second copy of the builder is a second thing to keep in step.`
- Standard: `testing.md:165`: `**MUST** verify the degraded path by actually loading the addon with the module missing`; `:189`: `by **feeding the loader a deliberately partial file list**`.

**Draft (LIBRARY first).** The kit's `loader.lua` gains `Loader.degraded(opts)`, returning `ns, printed, mocks` with
`libs/LibKa0s` left out. testing-§8 then names it, as testing-§11 already names kit surfaces. This promotes the F2-07
watch item. **Bump: patch** (the copies become adoption debt, not a breach).

### E10-02. Sample-name guard: 15 private copies of one anti-pattern check

**Count.** `tests/test_sample_names.lua` in 15 repos, 15 distinct copies of 1,492 lines: AbsorbTracker, AuraMaster,
CombatTrail, ConsumableMaster, DropWatcher, KickCD, LibKa0sSkinTester, MultiMeters, PanelMaster, PartyFrameEnhanced,
PremadeGroupsFilterExtension, PrettyChat, QuickComms, RangeMaster, CharacterLedger. 6 repos have no guard: BankLedger,
ItemSearch, LootHistory, OutfitterReborn, WhatGroup, TradeCraft.
- `AbsorbTracker/tests/test_sample_names.lua:4-7`: `every named sample person an addon draws ... comes from LibKa0s-Sim-1.0 ... never from a list or literal the addon keeps.`
- Standard: `anti-patterns.md:157` (#128 *An addon's own sample-name list*); preview-mode *Sample characters* rule 6.

**Draft (LIBRARY first).** A kit suite `test_sample_names` that scans tracked source outside `libs/`, `tests/` and
`media/` and the frozen stores, with a declared allow list. Name it in preview-mode. **Bump: patch.**

### E10-03. Doc-shape gates: 13 repos each wrote documentation-§1/§3 as code

**Count.** 13 repos.
- `tests/test_doc_structure.lua` (6): KickCD, LibKa0sSkinTester, LootHistory, MultiMeters, PrettyChat, WhatGroup.
- `tests/test_docs.lua` (7): AbsorbTracker, AuraMaster, BankLedger, CombatTrail, PanelMaster, RangeMaster, TradeCraft.

Together they hold 4,205 lines. The shared checks are README section order and the *Reporting a bug* text (8 repos),
"no numbered list" (5), and ARCHITECTURE's ten sections (7).
- `WhatGroup/tests/test_doc_structure.lua:162`: `test("docs/ARCHITECTURE.md carries the ten sections documentation-§3 names", function()`
- `LootHistory/tests/test_doc_structure.lua:67`: `{ pattern = "^Reporting a bug$",      required = true,  name = "## Reporting a bug" },`
- `AbsorbTracker/tests/test_docs.lua:112`: `test("README.md carries no numbered list", function()`; `AUDIT.md:103` performs the same grep by reading.

**Draft (LIBRARY first).** A kit `test_doc_shape` suite for the mechanical half: README H2 order, the fixed bug-report
body, no numbered list, and ARCHITECTURE's ten headings. Repos keep their own repo-specific cases. Name it in
documentation-§3 and in open-evolutions *Kit gates*. **Bump: patch.**

### E10-05. The glyph guard is opt-in, and 3 repos never call it

**Count.** `Kit.assertDisplayGlyphs` is called in 18 repos. It is missing in 3: CombatTrail, ItemSearch,
LibKa0sSkinTester (grep over `tests/` minus `_kit` finds no call).
- `localization.md:438`: `an addon's suite calls it on the strings its footer, panel and tooltip tests already build.`
- `LibKa0s/testkit/glyphs.lua:1-2`: `the display-glyph guard (kit revision 45)`, a helper and not a suite, unlike
  `test_skin_values.lua`.

**Draft.** Make it a kit suite run over tracked source, as `test_skin_values` already is, so wiring is not a choice.
Until then the three repos are audit debt against localization's *Guarded* bullet. **Bump: patch** (library change).

### E10-06. `check-standard.sh` checks 3 of 8 restatements of the LibKa0s count

**Run today.** `bash scripts/check-standard.sh` returns:
`FAIL libka0s-counts: standards/standards/library-stack.md says 'ships **twenty-nine LibStub majors across one hundred and seven files' (29 majors, 107 files); ../LibKa0s v1.128.0 ships 30 and 110`.
The same failure comes back for `STANDARDS.md` and `EXECUTIVE_SUMMARY.md`. The check works: this is the **fifth**
recount drift. Recounting is category 8's job, not this sweep's.

**The gap.** `check_libka0s_counts` (`scripts/check-standard.sh:289-291`) reads only `library-stack.md`, `STANDARDS.md`
and `EXECUTIVE_SUMMARY.md`. The count is also restated at:
- `open-evolutions.md:13` (`twenty-nine majors across one hundred and seven files`) and `:44` (`twenty-nine majors rather than one`)
- `library-stack.md:147` and `NEW_ADDON_CONTEXT.md:1467` (`twenty-nine majors refuse to register without Core`)
- `anti-patterns.md:54` (#48): **`Nineteen of LibKa0s's twenty majors — every one except \`Core\` itself — \`return\` before \`LibStub:NewLibrary\``**.
  That one is stale by nine majors and no check sees it.

**Draft.** Widen the check to grep every `(NUMW) (LibStub )?majors` phrase in `standards/` (excluding `CHANGELOG.md`)
and require each one to equal the manifest. Where a claim is a different count, either compute it or have the prose
name it without a number (CLAUDE.md's doc-set rule: "never state a count without naming its members"). Fix #48's
number in the same change. **Bump: patch** (tooling plus a stale-count fix).

---

## Votes (re-measured prior items)

- **E2-01, keyed combat-end queue: 5 repos (was 4).**
  - `OutfitterReborn/core/SecureQueue.lua:73`: `function Q.Run(key, fn)`
  - `QuickComms/modules/SendEngine.lua:327`: `function SE.RunOrQueue(key, fn)`
  - `PartyFrameEnhanced/core/PartyFrameEnhanced.lua:62`: `function NS.RunSecure(key, fn)`
  - `WhatGroup/modules/Frame.lua:296`: `function NS.FrameQueueForCombatEnd(key, fn)`
  - **New:** `CharacterLedger/modules/SecureOverlay.lua:76`: `function SO:AfterCombat(key, fn)`
  - Still divergent: only OutfitterReborn drops a waiting key when the same key runs out of combat (`if waiting[key] then drop(key) end`, `:75`).
  - LibKa0s has no equivalent; `PLAYER_REGEN_ENABLED` appears only in `OptionsCombat.lua` and `WidgetsDragHandle.lua`.
  - Vote: *Further `LibKa0s` modules*.
- **E2-02, coalesced refresh: ≥6.** Four timer APIs still in use:
  - a pending flag, `AbsorbTracker/modules/Timer.lua:54`
  - AceTimer, `BankLedger/modules/Insights.lua:706` and `QuickComms/settings/Editors.lua:109`
  - `C_Timer.NewTimer(0, …)`, `DropWatcher/modules/Window.lua:599`
  - an `NS.After` handle, `LootHistory/core/Util.lua:332`
  - **New:** AceTimer, `TradeCraft/modules/TreeView.lua:814`
  - Vote: *Further `LibKa0s` modules*.
- **E2-03, `PlainString`/`PlainNumber`: 10 repos, 34 definitions (was 4).** The repos are BankLedger, CombatTrail,
  DropWatcher, ItemSearch, LootHistory, MultiMeters, OutfitterReborn, QuickComms, CharacterLedger, TradeCraft.
  DropWatcher alone has 15 file-local copies, for example `core/Compat.lua:87`, `core/CompatLoot.lua:22`,
  `modules/LootFeed.lua:141`.
  - **Semantic split, new:** `CombatTrail/core/Secrets.lua:81` and `OutfitterReborn/core/Secrets.lua:78` refuse on
    `IsSealed` (inaccessible). The rest refuse on `IsSecret` only (`QuickComms/core/Compat.lua:63`).
    `CharacterLedger/core/Compat.lua:437` returns a **boolean** (`return not isSecret(v) and type(v) == "number"`), not the value.
  - LibKa0s Compat ships `IsSecret`/`CanAccess`/`IsSafeKey` but no `Plain*`.
  - Vote: *Further `LibKa0s` modules* (Compat). It is now the strongest single-member candidate.
- **E2-04, frame position.** In stored defaults, `relPoint` is used by AuraMaster, CombatTrail, ConsumableMaster,
  KickCD, QuickComms and RangeMaster (`RangeMaster/defaults/Profile.lua:78`). `relativePoint` is used by AuraMaster,
  KickCD, MultiMeters and PartyFrameEnhanced (`MultiMeters/defaults/Profile.lua:218`, `PartyFrameEnhanced/defaults/Profile.lua:62`).
  - Code-only `relPoint`: AbsorbTracker, CharacterLedger, PanelMaster, LibKa0sSkinTester, WhatGroup.
  - **New:** the library chose: `LibKa0s/LibKa0s/WidgetsDragPlace.lua:175`: `return { point = point, relPoint = point, x = ox - ax, y = oy - ay }`.
  - The 4 `relativePoint` holders are now the minority against both the library and 11 repos.
  - Vote: *Whether an unlock anchor has to be the library's handle*. Suggest the entry record that `DropRecord` settles the field name.
- **E2-05, testkit.**
  - Chat capture is **absorbed**: `LibKa0s/testkit/mock_record.lua:403-424` (`M.__recordPrint`, `M.__printed`, kit rev 22).
    It is used in 12 repos. Hand captures remain in 6 (adoption debt): AbsorbTracker (`tests/test_optionssetup.lua`),
    BankLedger (25 test files, e.g. `tests/test_panel.lua`), LootHistory (`tests/test_widgets.lua`), MultiMeters and
    PartyFrameEnhanced (`tests/wow_mock.lua`), RangeMaster (`tests/test_perf.lua`).
  - `mock_menu.lua`: 12 addons with 11 distinct copies (AbsorbTracker, AuraMaster, ConsumableMaster, KickCD,
    LibKa0sSkinTester, LootHistory, MultiMeters, PanelMaster, PartyFrameEnhanced, PrettyChat, RangeMaster, WhatGroup;
    1,271 lines), plus LibKa0s's own unshipped `tests/mock_menu.lua:10`: `Repo-local rather than in the kit: one module reads it.`
    That premise is false collection-wide.
  - Deep-equal in 5 repos: `AuraMaster/tests/test_presets_data.lua:252`, KickCD ×5 (`tests/test_units.lua:271`),
    LootHistory ×3, `OutfitterReborn/tests/test_em_sync.lua:85`, `RangeMaster/tests/test_bandsets.lua:616`.
  - Deep-copy in 6 repos (BankLedger, ConsumableMaster, DropWatcher, KickCD, OutfitterReborn, PanelMaster). The kit's
    `M.__deepcopy` (`mock_base.lua:288`) is still private, and only KickCD reaches for it.
  - Vote: *Further `LibKa0s` modules* (testkit).
- **E2-07, SkinSetup: 21/21 repos, 13,735 lines.** Identically named locals: `storedKey` 20, `storedIgnore` 18,
  `pickerDue`/`pickerClosed`/`noticeGlobal` 17, `dropPickerDeferral` 13, `releaseByCallback` 10. Identical bodies:
  `NS.ApplySkinIgnore` in 15 (e.g. `AbsorbTracker/core/SkinSetup.lua:529`) and `NS.ApplySkinChoice` in 14 (`:557`).
  `LibKa0s/LibKa0s/Skin.lua` exports only `IsFromSkin`, `ResetToSkin` and `FollowOnce`, so no host factory exists.
  Vote: *A per-addon adoption command* / Skin host factory.
- **E2-08, library-absent stubs.** `SplitPath` is defined in all 21 repos (23 definitions, e.g.
  `AbsorbTracker/settings/Schema.lua:99`), even though LibKa0s exports `Schema.SplitPath`
  (`LibKa0s/LibKa0s/Schema.lua:97`). The `NS.Meta` fallback has identical bodies in 18 `core/EnvSetup.lua`.
  `HostSchemaStub` is 162 identical lines in `ItemSearch/settings/Schema.lua:13`, `CharacterLedger/settings/Schema.lua:13`
  and `TradeCraft/settings/Schema.lua:13`, and is absent from NEW_ADDON_CONTEXT, so the newest addons copy each other.
  Vote: *Whether an adopted major needs a full library-absent stub*.
- **E2-09, Name-Realm.** The library absorbed the AceDB shape: `LibKa0s/LibKa0s/Compat.lua:442` (`CharacterKey`) and
  `:461` (`RealmKey`), adopted in 8 repos. Hosts still build the stored **hyphen** key themselves:
  `BankLedger/core/Util.lua:10-12`, `LootHistory/core/Util.lua:19`, `QuickComms/core/Compat.lua:783`,
  `DropWatcher/core/CompatClient.lua:76`, `CombatTrail/modules/Share.lua:239`,
  `OutfitterReborn/modules/Triggers_Params.lua:329`. PremadeGroupsFilterExtension stubs the AceDB form
  (`core/Compat.lua:34`, `" - "`). Vote, narrowed: *Further LibKa0s modules*, a Compat `RecordKey(name, realm)` in the
  normalized-hyphen shape.
- **E2-10, class color by classFile: 7.** BankLedger (`modules/LedgerTable.lua:503`), DropWatcher
  (`core/Compat.lua:707`, `C_ClassColor` first), KickCD (`settings/Spells_Header.lua:57`), LootHistory
  (`core/CompatTooltip.lua:216`), PartyFrameEnhanced (`modules/Element.lua:373`), RangeMaster
  (`settings/BandSets.lua:534`), and **CharacterLedger** (`modules/Window.lua:631`, new). The library
  `ClassColor(unit, standIn)` (`Core.lua:464`) still takes no classFile. Vote.
- **E2-11, tooltip readers: 5.** ConsumableMaster (`core/TooltipCache.lua:723`), LootHistory (`core/Compat.lua:326`),
  CharacterLedger (`core/Compat.lua:305`, new), DropWatcher, OutfitterReborn, plus LibKa0s's internal
  `VerdictReads.lua:188`. Only LootHistory guards `RETRIEVING_ITEM_INFO`. Vote on LibKa0s#49's list.
- **E2-13, seed tooling: 13 repos with `tools/seeds/` and their own `fetch_table`.** CombatTrail, ConsumableMaster,
  DropWatcher, ItemSearch, KickCD, LootHistory, OutfitterReborn, PrettyChat, QuickComms, RangeMaster, CharacterLedger,
  WhatGroup, TradeCraft; 18,759 lines. Examples: `CombatTrail/tools/seeds/seeds.py:334`
  `def fetch_table(table: str, build: str, cache_dir: Path) -> Path:`, `WhatGroup/tools/seeds/teleports.py:166` (returns
  a tuple), `TradeCraft/tools/seeds/matcats.py:115` (no cache dir). `dev-copilot/scripts/` has no `wago.py`. Vote: *A
  shared DB2 reader for seed validation*.
- **E10-08, *Kit gates the audits keep asking for*.** The toc-file-§5 **path** half shipped (`testkit/test_toc_paths.lua`,
  kit rev 68, present in all 21 vendored kits). The load-bearing-annotation half is still read-only. No live instance of
  the Slash-stub help row: DropWatcher and PremadeGroupsFilterExtension `settings/Slash.lua` no longer have the em-dash
  `FormatRow`. Still absent: a `.pkgmeta` `media/logos/` gate and "re-vendor implies bundle" in `vendor_sync.lua`. Suggest
  the entry record the partial close, and add E10-01, E10-02, E10-03, E10-05 and E1-07 as candidates.

## Below-bar, settled and audit debt

- **Below-bar.**
  - E2-06 generator `--check` (AuraMaster `tools/spell-research`, OutfitterReborn `tools/rekey-locales.lua`, PanelMaster
    `tools/artwork/*.py`): none runs inside the green gate, and there is no stated cost.
  - E9-02 banner styles.
  - E9-03 `enable-nolib-creation: no` (AbsorbTracker, AuraMaster, ConsumableMaster, PartyFrameEnhanced, PrettyChat, RangeMaster `.pkgmeta:3-6`).
  - `minimapStore()` accessor, written twice per repo in 11 repos (`core/LauncherSetup.lua` plus `settings/Schema.lua`
    or `General.lua`, e.g. `QuickComms/core/LauncherSetup.lua:16`, `QuickComms/settings/Schema.lua:63`). It is
    three lines and harmless.
- **Settled.**
  - E9-01: documentation-§9 already SHOULDs the self-naming header. Laggards as audit debt: AbsorbTracker 12/31 files,
    BankLedger 16/46, LootHistory 22/107, PanelMaster 3/32.
  - E9-04: `<Major>Setup.lua` (layout-§1 `:22`), split locales (localization-§6), docs stores (documentation-§3 `:401-418`),
    `.pytest_cache` (packaging, v2.124.0). `vetoedFromResetAll` (12) and `modules/Diagnostics.lua` `identity` (12) come
    from NEW_ADDON_CONTEXT's template, so they are convergence by design.
  - There are no `.github/` workflows in any addon, consistent with packaging `:49`.
  - All 12 addons with `Bindings.xml` run `Kit.assertBindingsXml`.
- **Audit debt.**
  - BankLedger `.pkgmeta:7` lists `.gitignore` with no `.gitignore` in the repo (E9-06).
  - CombatTrail, ItemSearch and LibKa0sSkinTester never call the glyph guard (E10-05).
  - Six repos still hand-roll chat capture (E2-05).

---

# Part F — The open WowAddonStandards issues (incorporated at the owner's request)

Fetched 2026-12-07 (`issues/WAS.open.json`). None was commented on or closed by this run. Bodies verbatim.

## WowAddonStandards#30 — options-ui and open-evolutions still say a PageBanner takes one act

https://github.com/tusharsaxena/WowAddonStandards/issues/30 · `enhancement`, `state:untriaged`, `severity:medium`


#### Description
`standards/options-ui.md:387` says `O.PageBanner` draws the picker and at most one action, and that a banner arm taking several acts is an open evolution, not ruled at v2.88.0. `standards/open-evolutions.md:251` still records "A PageBanner that takes several acts (recorded, not ruled)".

#### Motivation
The library is ahead of both passages. `O.PageBanner` has taken `acts` since OptionsTabs minor 13 (capped at 3), and LibKa0s v1.124.0 (OptionsTabs minor 18) raises the cap to 4.

#### Proposed behavior
Restate the rule to match the library and close the open evolution. Because this changes a rule and closes an evolution, it needs a standard version bump.

Related, from the same pass: library recounts have usually shipped as a standard patch release (v2.123.3 for Feed, v2.121.1 for Verdict). This run corrected the counts with no version or changelog entry, so a patch release (for example v2.125.1) could record them.

#### Acceptance criteria
- options-ui.md describes `acts` with a cap of four.
- The open-evolutions entry is closed, citing the library minor.
- A standard version is cut.

Source: Ka0sAddonsCommonTasks `docs/2026-12-01-REVENDOR_LIBKA0S_V1_124/99_REPORT.md` (LibKa0s v1.124.0 re-vendor run, found by its sync-docs pass and left undone by design).

## WowAddonStandards#11 — Proposal: a rule for chat an addon sends on the player's behalf

https://github.com/tusharsaxena/WowAddonStandards/issues/11 · `enhancement`, `state:triaged`, `severity:low`


#### Summary

The standard has no rule for chat an addon **sends**. events-frames-taint-§5 covers formatting chat that arrives; nothing covers whispers or group messages sent on the player's behalf. Two roster addons now send: MultiMeters (meter exports to a chosen channel, `modules/Export.lua`) and Ka0s Drop Watcher (asks, offers and announces, `modules/Asks.lua`). Each wrote its own rules down, and they agree; Drop Watcher records the gap as a `(no rule yet)` row in its `## Documented deviations`.

#### Where

- The standard: events-frames-taint, after §5 (or a new section if the rule grows).
- Evidence: `DropWatcher modules/Asks.lua` and design spec §9 (`docs/superpowers/specs/2026-10-10-drop-watcher-v1-design.md`); `MultiMeters modules/Export.lua`, the "RULE ONE — THE FLOOD" and "RULE TWO — THE HARDWARE EVENT" comments and `Export.NeedsHardwareEvent`.

#### Proposed change

A new subsection, "Chat sent by an addon", along these lines:

> If your addon sends chat (SendChatMessage) for the player:
> - **MUST** send through one Compat seam that resolves `C_ChatInfo.SendChatMessage`, else the deprecated global (compat), and **MUST** call it inside `pcall`, so a refusal is a reported failure and never a Lua error.
> - **MUST** send only on a player's action: a click, or a timer draining what a click queued. Never unprompted.
> - **MUST NOT** send SAY, YELL or CHANNEL from a timer: since 8.2.5 they need a hardware event (SAY and YELL are exempt inside instances; CHANNEL never is). WHISPER, PARTY, RAID and INSTANCE_CHAT may be sent from a timer.
> - **MUST** keep each message within 255 bytes and refuse, not truncate, a longer one.
> - **MUST** respect the 12.0 chat lockdown (`InChatMessagingLockdown`, the restriction state): queue and say so, or refuse and say so; never drop silently.
> - **SHOULD** pace multi-line sends (about one line a second, ChatThrottleLib's budget as the reference), print one confirmation line per send, and guard against repeating the same message to the same person.
> - **MUST** print instead of sending in test mode (preview-mode).

#### Tests

A conformance line in the testing section's shape: the sender stubbed to raise leaves the addon running and the send marked failed; a SAY send from a timer is refused; a 256-byte message is refused; a send under lockdown is queued or refused with a printed reason.

#### Found by

Ka0s Drop Watcher's v1 design spec §14, and its 2026-10-11 standards audit (`DropWatcher docs/audits/2026-10-11/02_DEVIATIONS.md`, DRW-02).

**Severity:** `low`, rated by impact (a new rule for the standard). This is not a repo's audit-carried deviation, so the "-> high" row does not apply. Re-rate it if you disagree.

---
*Drafted by DW-63 of the Drop Watcher v1 plan (`docs/superpowers/plans/2026-10-10-drop-watcher-v1/`), design spec §14.*

## WowAddonStandards#10 — slash-commands-§7: name one-shot third-party registrations among the stand-down survivors

https://github.com/tusharsaxena/WowAddonStandards/issues/10 · `enhancement`, `state:untriaged`, `severity:low`


#### Summary

slash-commands-§7 lists what may survive a stand-down. That list does not cover a one-shot registration with a third-party addon that cannot be undone. An addon that has one either deviates in practice or has to argue its way in.

#### Where (file:line)

- The standard: slash-commands-§7, the stand-down survivor list.
- Evidence: `PremadeGroupsFilterExtension modules/EUISkin.lua:382-395`. `EllesmereUI.RegisterSkin(..., onFacade)` has no matching unregister. Its callback body gates itself on the stand-down latch.

#### Repro

Stand the addon down (disable it) after EllesmereUI loads. The skin registration stays in EllesmereUI's registry, and the standard has no survivor class for it.

#### Proposed change

Add to the §7 survivor list:

> a one-shot registration with a third-party addon that cannot be undone (e.g. a skin or callback registry); its body must gate itself on the latch and do nothing visible or persistent while stood down, and the stand-up must retry anything it skipped.

Add a matching line to the conformance tests: while stood down, firing the registered callback writes no SavedVariables, prints nothing and shows nothing, and stand-up applies what it skipped.

#### Tests

The conformance-test line above, in the standard's disabled-suite shape.

#### Found by

`PremadeGroupsFilterExtension docs/reviews/2026-10-10/06_CONSOLIDATED_FINDINGS.md` C-37 (the 2026-10-10 audit and review of Ka0s Premade Groups Filter Extension).

**Severity:** `low`, rated by impact (a wording enhancement to the standard). This is not a repo's audit-carried deviation, so the "-> high" row does not apply. Re-rate it if you disagree.

