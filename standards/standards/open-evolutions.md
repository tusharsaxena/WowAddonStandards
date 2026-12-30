> Part of the **[Ka0s WoW Addon Standard](../STANDARDS.md)** — the split standard. Cross-references use the `filename-§N` form (see the index's section map).

## Open evolutions

Items recorded for future versions of this standard:

- ~~**Ka0s-Core sibling addon.**~~ **Settled, and settled the other way.** The AceGUI panel scaffold, the slash dispatcher, the debug console and the test-harness scaffolding are all extracted — as `LibKa0s-Options-1.0`, `LibKa0s-Slash-1.0`, `LibKa0s-DebugLog-1.0` and the shared `testkit/`, on top of `LibKa0s-Core-1.0`. They are a **vendored library**, not a sibling addon, because library-stack-§6 forbids requiring another addon to be installed. What remained open was the Schema runtime and the Compat templates, and at `LibKa0s v1.55.0` both moved: `LibKa0s-Compat-1.0` shipped as a **narrow** major, with the wide extraction measured and rejected (library-stack-§7's module table carries the measurement), and `LibKa0s-Schema-1.0` shipped the schema runtime's **portable half**, with the host half — root resolution and the write's announcement — staying per addon. Migration-stamp ownership, which neither major touches, was ruled at v2.65.0 without a library (below).
- **Shared luacheckrc base.** A `Ka0s-luacheckrc.lua` symlinked into every addon.
- **Shared vendored libs.** Once monorepo'd, vendor each lib once at the repo root and share it across addons rather than duplicating `libs/` per addon.
- ~~**Shared test scaffolding.**~~ **Shipped** as `testkit/` in the LibKa0s repo, vendored to each addon's `tests/_kit/` — the framework, the sandboxed loader and the universal WoW/Ace mock base (testing-§1).
- **Multi-zone profile model adoption** for group-context addons.
- ~~**Object pool standard** packaged as a copyable micro-lib.~~ **Shipped**, and not as a copyable micro-lib — as `LibKa0s-Pool-1.0`, in both the array and keyed shapes (library-stack-§7). A copyable micro-lib was the wrong answer for the same reason the pool needed doing at all: four copies shipped across two addons and one of them never returned anything to the free list, which a fifth copy would not have caught either.
- **Further `LibKa0s` modules.** `LibKa0s` is now the sanctioned path for shared Ka0s-owned code (library-stack-§7), and its per-module-major layout makes each addition independent and purely additive. Shipped so far: the secret-safe/printer seams (Core), the client-fact reader (Env), the widget pool (Pool), the item primitives (Item), the shared media catalog (Media), the flat dropdown, copy window, reorder list and drag handle (Widgets), the debug console and, from `LibKa0s v1.60.0`, the diagnostics-report helper (DebugLog), the slash dispatcher (Slash), the options toolkit (Options), the perf harness (Perf), the minimap/broker launcher (Launcher) and the stand-down latch (Lifecycle), from `LibKa0s v1.55.0` the version-variant readers and secret guards (Compat), the bus stand-down record and strict message catalog (Bus) and the schema runtime's portable half (Schema), and from `LibKa0s v1.75.0` the flat search box and test-mode strip (Widgets), the bonus ids of a link (Item), the stateless LibCustomGlow driver (Glow) and the in-game simulator's core (Sim), from `LibKa0s v1.77.0` the settings-panel Keybindings tab and the one strata tooltip (Options), from `LibKa0s v1.78.0` the skin engine (Skin) and the Skin tab (Options), from `LibKa0s v1.79.0` the alert-toast shell (Toast), from `LibKa0s v1.84.0` the Insights chart renderers (Charts), and from `LibKa0s v1.86.0` the icon browser (IconBrowser), with the row context menu (Widgets) and the opt-in toast stack (Toast) after it, from `LibKa0s v1.95.0` the spec and role reader (Role), from `LibKa0s v1.96.0` the centered countdown and call-out (Callout), from `LibKa0s v1.99.0` the waypoint arrow (WaypointArrow), from `LibKa0s v1.105.0` the tooltip placers (Tooltip), with the title-bar mark strip and the data bar (Widgets), from `LibKa0s v1.114.0` the ForeverDB reader (ForeverDB), from `LibKa0s v1.119.0` the upgrade verdict engine (Verdict), from `LibKa0s v1.121.0` the toast feed (Feed), from `LibKa0s v1.123.0` the content block for a tooltip the client owns (TooltipBlock), with the icon chooser row (Options) and the unlock anchor's placement and free drop (Widgets), and from `LibKa0s v1.127.0` WoW Forever's recipe table (Recipes), with ForeverDB minor 5's Full-aware lookups (ForeverDB), and from `LibKa0s v1.129.0` one export surface for every table view (Export), and from `LibKa0s v1.137.0` the frame stepper (Stepper), with the loading state and the search box's clear mark (Widgets), the open timer (DebugLog) and the ForeverDB load scheduler (ForeverDB), and from `LibKa0s v1.148.0` the shared index (Stepper), the heatmap (Charts), the sample marker and the tool window scale (Widgets) and the saved index store and source rules (ForeverDB) — **thirty-two majors across one hundred and forty files** (recounted at the v1.151.0 tag, the v1.148.0 tag's one hundred and thirty-eight plus `WidgetsSaveBox.lua` and `OptionsSaveBox.lua`; recounted at the v1.148.0 tag (`6e7b6354`), the v1.141.0 tag's one hundred and thirty plus `StepperIndex.lua`, `ForeverDBStore.lua`, `ForeverDBSources.lua`, `ChartsHeatmap.lua`, `WidgetsMarker.lua`, `WidgetsToolScale.lua`, `OptionsDefaultLine.lua` and `OptionsWindowTab.lua`; recounted at the v1.141.0 tag (`93ce128f`), the v1.137.0 tag's one hundred and twenty-two plus v1.138.0's `CoreIcon.lua`, `TooltipBlockRoles.lua`, `WaypointArrowProvider.lua`, `SkinPaintTitle.lua`, `WidgetsReorderPool.lua` and `WidgetsVirtualBand.lua`, v1.139.0's `ExportChat.lua` and v1.141.0's `ForeverDBSpots.lua`; recounted at the v1.137.0 tag, the v1.134.0 release branch's thirty-one and one hundred and fifteen plus `Stepper`'s one and one, `ForeverDBCreatures.lua` (v1.136.0), `ForeverDBLoad.lua`, `WidgetsSearchBox.lua`, `WidgetsLoading.lua`, `WidgetsVirtualList.lua` and `DebugLogTiming.lua`; recounted at the v1.134.0 release branch, the v1.129.0 tag's one hundred and thirteen plus `WidgetsFramePick.lua` (v1.132.0) and `WidgetsFade.lua` (v1.134.0); recounted at the v1.129.0 tag, the v1.127.0 tag's thirty and one hundred and ten plus `Export`'s one and two and `IconBrowserLease`'s file; recounted at the v1.127.0 tag, the v1.124.0 tag's twenty-nine and one hundred and seven plus `Recipes`' one and three, library-stack-§7), plus the non-code `media/` payload. The three candidates this entry used to name each moved, and each only in part. **`Compat`: a narrow major shipped; the wide extraction was measured and rejected** — the nine `core/Compat.lua` copies hold 2820 lines (`wc -l */core/Compat.lua` over the collection), of which the absorbed members occupy 248 (330 with the two `core/Secrets.lua` seams), summed from the per-member `file:line` spans in `Ka0sAddonsCommonTasks` `docs/2026-09-22-SUITE_STANDARDS_AND_LIBKA0S_SWEEP/3b-specs/compat.md`, §1 *Measurements* (commit `79ed441`), each span counted `end − start + 1`: the nine copies' rows sum to 248 and the two `Secrets.lua` rows to 82 (library-stack-§7), and the rest is single-consumer, content-free or disagreed-on. **The bus: the stand-down record and the catalog shipped**; the untracked host factory stays host code (architecture-§4). **`Schema`: the portable half shipped**; root resolution and announcement stay per addon, and **migration stamps were ruled at v2.65.0 in the standard's template, not in a library** (below). What the collection still duplicates beyond those is what each major's API document lists under what it leaves out. Each is its own decision, adopted on its own schedule — deliberately **not** a lockstep migration, and deliberately not a `Ka0s-Core` addon (library-stack-§6 forbids requiring another addon).
  - **Recorded rejections, LibKa0s#46–#58 (2026-10-22).** Each line names the bar it failed (library-stack-§7's bars 1–3, frequency alone, or a correctness disagreement) and the trigger that reopens it; none carries an API sketch, so no later nomination is anchored to one. The full record of each is the issue's closing comment or the API document of the major it would have joined. Bar 1 is a **SHOULD** since v2.109.0, waived only by the owner's ruling of a suite-wide component, so a bar-1 rejection below reopens on a second consumer or on such a ruling, and on nothing else.
    - **#49 chat sender.** No content: the fallback rung is unreachable on every admitted client. Re-check when the send API moves again and the second rung becomes reachable, or a third addon sends chat through the API with the same resolution. **The second trigger fired at the 2026-12-07 harvest** — a third same-resolution copy, Combat Trail `core/Compat.lua:715-718`, beside DropWatcher's and MultiMeters' — and the re-check found the premise unchanged: the fallback rung is still unreachable, so the seam stays one host line, now bound by events-frames-taint-§11 (v2.127.0). No promotion was ruled; the trigger is re-armed on *the send API moves again* alone (harvest 2026-12-07, P-03).
    - **#49 tooltip line reader and duration decoder.** Bar 1, one consumer. Re-check when a second addon reads tooltip lines with the same first-answer semantics, or decodes a whole localized duration sentence. *Vote (harvest 2026-12-07, E2-11):* five readers now, Ka0s Character Ledger the newest, and their semantics still disagree, so the rejection holds.
    - **#49 restriction tracker.** Bar 3: a same-author copy under ten days old, its edges already diverged. Re-check when at least two of these hold: a third addon, not a copy, needs a restriction answer set; the two copies converge on one announce edge and one answer set; 12.2 ships with no change to `Enum.AddOnRestrictionType`, the event payload or the chat-blocking classification.
    - **#49 the four restriction readers.** Guards: promotion removes no host line. Re-check when a non-copy addon needs the absent and secret answers and the three readers reconcile.
    - **#49 GlobalString-to-pattern compiler.** Bar 1, the consumers disagree (positional mapping, anchoring). Re-check when a locale or a positional GlobalString breaks one of the non-positional copies.
    - **#49 / #51 loot-line parser.** Correctness disagreement (crafting and refund lines). Re-check when the consumers agree in writing on which line kinds are receipts.
    - **#50 mixed grid composer.** Bar 1, one consumer, and the issue's premise is gone. Re-check when a second addon ships a fixed row set crossed with setting columns of different maker types; re-run the census whenever an addon joins the roster.
    - **#51 the other item reads** (LinkDetail/BetterLink, IdentityKey/SameItem, EffectiveItemLevel, ItemLevelAt/QualityAt, QualityOf, the Wowhead URL). Bar 1, a single consumer, or disagreeing semantics, or a simulator bypass. Re-check per read when a second addon needs it with the same semantics.
    - **#52 flat checkbox.** Bar 1, no consumer. Re-check when a second standalone window hand-builds one beside a `Dropdown`.
    - **#52 exported flat skin.** High frequency, low content, and the themes disagree. Re-check when a third flat control outside the library copies the literals.
    - **#48 shared tone table.** False premise. Re-check only on a new nomination that shows two test markers needing the same tones with the same meaning.
    - **#53 exporting the step constants.** Superseded by the Sim-private step panel (the library's step-panel spike took outcome B). Re-check when a second consumer can take the renderer with no edit to its suites.
    - **#54 "safety rules enforced by the library".** Now a host contract in preview-mode. Re-check only when a library-level hook can see a host's sends, saved writes or world without the host routing them, which no addon framework offers.
    - **#56 IconStyle.** Bars 1 and 2: every consumer means something different. Re-check when two hosts converge on one icon look with the same semantics.
    - **#56 glow lifecycle and signature layer.** Bars 1–3: disagreeing no-op policies, and it writes LibCustomGlow's private state. Re-check when two hosts share one change-detection key, or LibCustomGlow publishes a supported burst suppression.
    - **#56 `GLOW_STYLES` / `GLOW_KNOBS` defaults and catalogs.** Profile-owned, and the hosts disagree. Re-check when a fourth host copies the knob table, or the ranges drift apart.
    - **#56 `O.GlowGroup`.** No canonical glow block in options-ui. Re-check when options-ui gains one, or two hosts converge on one glow row layout.
    - **#56 LibSharedMedia `"Solid"` registration.** Frequency alone: one line at four sites. Re-check when an addon registers `"Solid"` with a different texture.
    - **#58 key-binding helper.** See launcher-§6. Re-check when two addons' binding buttons diverge in a correctness way after the rollout.
    - **#47 the lizard shape detector and the sanitizer rewrite.** Zero instances, and the rewrite under-counts CCN. Re-check at the first authored file that crashes `lizard` on that shape.
    - **#55 picker-credit helper.** `all` is reserved to one addon. Re-check when a second addon ships a player-facing icon chooser, and so earns `all`. **Trigger met (harvest 2026-11-06, F9-04):** QuickComms and Outfitter Reborn both declare `LibKa0s icons: all`, both ship a player-facing icon chooser on `LibKa0s-IconBrowser-1.0`, and each hand-writes the credit block. Re-check now.
  - **Votes from the 2026-11-06 harvest** (`harvests/2026-11-06/02_FINDINGS.md`, category 1 and 2; every repo count is as measured on 2026-11-06). None is a nomination with an API sketch; each is evidence for the next promotion pass to weigh against library-stack-§7's bars:
    - **A keyed combat-end queue** (`Run(key, fn)`, latest wins, replayed on `PLAYER_REGEN_ENABLED`): four copies — Outfitter Reborn `core/SecureQueue.lua`, PartyFrameEnhanced `core/PartyFrameEnhanced.lua`, QuickComms `modules/SendEngine.lua`, WhatGroup `modules/Frame.lua` — that differ on error isolation, ordering and the stand-down clear (F1-01).
    - **A coalesced refresh** (one run per burst): about six copies over four timer APIs; LootHistory `core/Util.lua` records a shipped freeze when the stand-down canceled the timer, a correctness cost a Lifecycle-aware library member would remove (F1-02).
    - **`PlainString` / `PlainNumber`** (secret-safe): Combat Trail (`core/Secrets.lua`, carried in with its race mode), QuickComms, DropWatcher (twice) and Outfitter Reborn, the last a same-author copy of the first (F1-03).
    - **A Name-Realm key**: five shapes; BankLedger and LootHistory keep the hyphen and write `Unknown`, DropWatcher strips it, so two addons that join on the key disagree (F2-03, a correctness split).
    - **Class color by `classFile`**: seven re-implementations; DropWatcher reads `C_ClassColor` first, against the library's ruling (F2-04).
    - **The slash `format` hook drops the library's color decode**, so AuraMaster and ConsumableMaster copy the library's color branch (F2-05, a library fix).
    - **Testkit gaps**: chat capture copied into fourteen repos; `tests/mock_menu.lua` in twelve (about 1,300 lines, eleven distinct), whose own header says it lives outside the kit; deep-equal and deep-copy re-implemented while the kit's `__deepcopy` is private (F1-05).
  - **Votes from the 2026-12-07 harvest** (`harvests/2026-12-07/02_FINDINGS.md`, category 2; counts as measured that day). Evidence for the next promotion pass, not nominations:
    - **A keyed combat-end queue**: five copies now, Ka0s Character Ledger the newest (E2-01).
    - **`PlainString` / `PlainNumber`**: **ten repos, thirty-four definitions**, now the strongest single-member candidate, with a semantic split recorded — Combat Trail and Outfitter Reborn answer through an `IsSealed` test, Ka0s Character Ledger returns a boolean — that a library member would have to settle first (E2-03).
    - **A coalesced refresh**: six copies or more (E2-02).
    - **A Name-Realm key**, narrowed: Compat minor 4 absorbed the AceDB character-key shape, so what is left is a Compat `RecordKey(name, realm)` in the normalized-hyphen shape (E2-09).
    - **Class color by `classFile`**: still seven (E2-10).
    - **Testkit**: chat capture is **absorbed** (kit revision 22), six hand captures left as adoption debt; `tests/mock_menu.lua` in **twelve** addons plus the library's own `tests/mock_menu.lua`, so its "one module reads it" premise is false collection-wide; deep-equal in five, deep-copy in six, `__deepcopy` still private (E2-05).
    - **A GCD-suppression alpha curve** (new candidate): ConsumableMaster and KickCD carry it line for line, which clears bar 1; ConsumableMaster#26 (medium) declined it only for branch scope (C-04).
- **A per-addon adoption command.** Still open, and now broader than when it was written: adoption spans thirty-two majors rather than one, and most of the newer ones **delete files the addon owns** rather than only adding a descriptor — which is harder to script safely and more valuable to keep identical across addons. `LibKa0s/docs/adoption-prompt.md` carries the per-addon survey and hazards in the meantime.
  - **Vote (harvest 2026-12-07, P-06 c).** `core/SkinSetup.lua` is now in **twenty-one of twenty-one** addons, 13,735 lines, with `NS.ApplySkinIgnore` identical in fifteen and `NS.ApplySkinChoice` in fourteen, and a defect (B-01) spread through that copy unaudited: the skin notice's combat retry, a `C_Timer.After` the stand-down cannot cancel, carried by fourteen (slash-commands-§7). *Stated cost:* `O.SkinNotice` already answers `combat` and promises "No timer", so the library can own the combat-end retry on its own tracked edge and the host glue stops carrying one; the Skin host-factory line of *Further `LibKa0s` modules* is the same vote.
  - **Vote (harvest 2026-11-06, F2-01).** The skinning rollout's host glue: seventeen `core/SkinSetup.lua` files, 11,779 lines, with about twenty identically named functions in fifteen or sixteen of them — the shape a host factory on `LibKa0s-Skin-1.0`, or this command, would remove.
- ~~**Migration-stamp ownership.**~~ **Ruled at v2.65.0** (savedvariables-§1). The collection held
  **five incompatible schema-migration variants** across eight repos, disagreeing on who writes
  `schemaVersion` (the runner, or each step), whether it is stamped per step or once at the end, whether
  a failed step still stamps, and what a missing step does. The divergence is why a shared runner was
  rejected (library-stack-§7, anti-patterns #55), and the resolution is the ruling rather than a library.
  The hard case it had to decide was AceDB's defaults merge: a declared `schemaVersion` default is
  backfilled onto a legacy account that stored none, and `removeDefaults` strips a stored stamp equal to
  its default at logout. The ruling: defaults declare `schemaVersion = 0`, `NS.SCHEMA_VERSION` is the
  runner's target, the runner alone advances the stamp and only past a step that returned without
  raising, a profile-scoped step runs for every stored profile (or idempotently per profile on
  `OnProfileChanged` against a per-profile stamp) and is never gated by the account-wide stamp alone, and
  every step is idempotent against a fresh default profile. The worked cases were **PanelMaster**, whose
  declared default masked legacy accounts until it stopped seeding the stamp (`febf108`);
  **LootHistory**, which held the default at 1 while its runner stamps to 8, the reason living only in a
  comment; and **WhatGroup**, whose default of `NS.SCHEMA_VERSION` AceDB would strip at every logout, so
  its first real migration would have been skipped for every existing user. Each converges on the
  template in its own follow-up, with a red-first migration test.
- **What `performance-§12`'s re-check trigger should do with a window-bounded ticker.** §12 grants the
  no-combat-path exemption on criterion **(a)** — no `OnUpdate`, no repeating ticker, no event handler
  doing more than occasional work in combat — and its re-check trigger re-arms the **full** wiring MUST
  on *"the first `OnUpdate` handler, repeating ticker, or in-combat event handler doing real work"*.
  Note the asymmetry: *in-combat* qualifies only the event-handler arm. A repeating ticker re-arms the
  wiring unconditionally, however it is gated.

  WhatGroup hit this on 2026-08-06 and it is the first real test of the trigger. A teleport-cooldown
  countdown in its popup needs a 1-second timer; the timer is a single handle, armed only while the
  popup is **both** open and showing a live cooldown, replaced rather than stacked, and canceled from
  the frame's `OnHide`, from the top of the configure path, and by the tick that reaches zero. Per tick
  it costs one `C_Spell.GetSpellCooldown` and one `SetText`. On the letter of the trigger that ends the
  exemption, so the addon owes a `core/PerfSetup.lua`, a `perf` verb, a second SavedVariables global, a
  suspend/resume contract, a `tests/perf.lua` and a `docs/perf-analysis/` store — to account for a timer
  the player starts by opening a window and stops by closing it. Criteria **(b)** and **(c)** did not
  change: the buckets would still read `0.000`, which performance-§3 calls a lie in every report, and
  `suspend` would still make a capture addon miss the capture. Only (a) broke.

  It is recorded there as a **ratified deviation in its own right** rather than resolved locally, which
  is the correct handling under documentation-§3 but is also the tell that the rule needs a ruling: an
  addon meeting the *spirit* of (a) exactly — no hot path, no unbounded work — should not have to carry
  a register row for it. The decision this needs is what the boundary actually is, and it is not
  obvious. *"Gated on a visible frame"* is the intuitive line and is too loose (an addon can keep a
  window open through a raid boss). *"Never runs in combat"* is too strict and unenforceable, since a
  player can open a popup mid-pull. Candidate shape: a ticker at 1Hz or slower, bounded by a frame the
  **player** opened, doing O(1) work per tick, stays inside (a) and is recorded as a one-line note on
  the existing exemption row rather than a new deviation — with the wiring re-armed the moment any of
  those three properties stops holding. Whatever is decided, the trigger should say which of its three
  arms are qualified by combat and which are not, because the current asymmetry reads as an oversight
  and the next reader will not know whether it was one.

  *Second instance (harvest 2026-12-07, C-03):* PanelMaster#31 holds a ratified performance-§1 row for a
  player-bounded 10 Hz ticker, the same shape at ten times the rate, so the boundary question now has
  two answers in two registers.

- **A collapsed-group key convention.** Two addons independently key a table's collapsed-group state as
  `mode .. "\001" .. rawValue`. It is load-bearing — changing the format silently resets every user's
  collapsed groups — and is currently written down nowhere. Too small to be a library (it is one
  concatenation); the right home is a naming/convention line, if a third addon grows grouped tables.

- **The options surface and the shared icon catalog.** library-stack-§8 deliberately stops at the
  addon's own user-facing windows and leaves the settings panel alone. The reason is ownership rather
  than taste: those widgets are `LibKa0s-Options-1.0`'s, so a mark on a Defaults button or a page
  header is a **library** change that lands in every addon at once, and doing it per addon would mean
  every host reaching into the panel a library builds — exactly what options-ui exists to prevent.
  What to settle before it moves: which controls genuinely benefit (a reset, a copy-from, a page
  header's category mark) versus which are labels that should stay labels; whether the descriptor
  gains a per-row `icon` field or the library picks marks by row type; and whether a host may override
  one, given that the panel is the surface a user compares across addons least often and the strip of
  a main window most. Do it as one library minor with a screenshot of every affected page, not as a
  rolling adoption.

- **Whether an unlock anchor has to be the library's handle.** `LibKa0s-Widgets-1.0` ships two drag
  surfaces and the standard mandates one of them. options-ui-§18 requires `ReorderList` wherever the
  **order** of a list is the setting, and four addons consume it (as measured on 2026-10-10). `DragHandle` — the labeled strip a
  player drags to move a positionable frame, with its geometry published as `DRAG_HANDLE` — is
  required nowhere, and four addons consume it while eight do not. The extraction bar was already
  met before the module existed: two addons had hand-built the same widget down to the same 18px
  strip, the same 2px gap and the same centered gold label, which is library-stack-§7's bar 1 — two
  consumers with the same semantics — stated in the library's own voice. So the open question is not
  whether the surface belongs in the library, which is settled, but whether it earns a **rule** of
  §18's kind and where that rule would live: §18 is scoped to list ordering and does not reach a
  frame-move handle, and standalone-windows governs the window chrome the library owns rather than
  the anchor a player drags.
  - **Vote (harvest 2026-11-06, F1-04).** Frame position save and restore is written fourteen times in thirteen addons, and the stored field is spelled two ways: `relPoint` in six, `relativePoint` in four, AuraMaster both. A library anchor would pick one spelling; until then a migration is owed wherever two spellings meet.

  What would settle it is what the eight non-consumers actually draw. A handle that is genuinely
  absent — an addon with nothing positionable — is a different answer from a fifth hand-built strip,
  and only the second makes this the shape library-stack-§9 describes, where the count of callers is
  not what decides. Cross-check preview-mode before writing it: the unlock anchor is the affordance an
  addon's lock/unlock state is expressed through, so a handle rule and the preview rules must agree
  about when the strip is on screen.

  From `LibKa0s v1.82.0` the library's handle re-measures its title in its own font on every skin
  repaint, so it fits under every shipped skin (skinning-§4, *Text width is skin-invariant*), and a
  `LibKa0s` issue checks every addon's anchors once the faces and sizes are frozen (the run of
  2026-10-30, below). Re-check this question when that issue closes.

  *Vote (harvest 2026-12-07, E2-04):* `DropRecord` (`WidgetsDragPlace.lua:175`, `LibKa0s v1.123.0`) saves a drop
  under `relPoint`, which settles the field's spelling in the library's favor; `relativePoint`
  (AuraMaster, KickCD, MultiMeters, PartyFrameEnhanced) is now four of sixteen.

- **The schema write seam's name and call style (recorded, not ruled).** The standard names the seam
  twice and two ways. architecture-§5 reads *"one helper: `NS.Schema:Set(path, value)`"* — a colon
  method on `NS.Schema`; slash-commands-§3's descriptor example reads `set = function(path, v)
  NS.SetByPath(path, v) end` and calls that *the single write seam* — a free function. The
  collection held both, and three more, when this was recorded. Measured on 2026-09-23 (each citation
  below is pinned to the commit read that day) as the function each of the eleven addons' Options
  and Slash descriptors bind as `set` (`git -C <repo> grep -nE -A3 '^\s*set\s*=' --
  settings/OptionsSetup.lua settings/Slash.lua`), the seam is spelled five ways, one of them
  colon-called: **`NS.Schema:Set`** in BankLedger, LootHistory and PanelMaster (`git -C <repo> grep
  -oE 'NS\.Schema:Set\b' -- '*.lua' ':!libs' | wc -l`: 63, 103 and 41); **`NS.SetByPath`** in
  AbsorbTracker, AuraMaster, MultiMeters and PartyFrameEnhanced; a dot-called **`NS.Schema.Set`** in
  PrettyChat (defined `PrettyChat@bc9669c0b1:settings/Schema.lua:636`); a dot-called
  **`Helpers.Set(path, value, opts)`** in WhatGroup (defined `WhatGroup@d7f95edead:settings/Schema.lua:451`,
  bound `WhatGroup@d7f95edead:settings/OptionsSetup.lua:195` and
  `WhatGroup@d7f95edead:settings/Slash.lua:233`; 55 call sites, `git -C WhatGroup grep -hoE 'Helpers\.Set\(' -- '*.lua'
  ':!libs' | wc -l`); and a dot-called **`Helpers.SetAndRefresh(path, value)`** in ConsumableMaster
  and KickCD (bound at `ConsumableMaster@189e2e5f3f:settings/OptionsSetup.lua:260` and
  `ConsumableMaster@189e2e5f3f:settings/Slash.lua:524`, `KickCD@b7c9223280:settings/OptionsSetup.lua:162`
  and `KickCD@b7c9223280:settings/Slash.lua:378`; defined `KickCD@b7c9223280:settings/Panel_Render.lua:273`). Two of those
  hosts carried a second name beside the bound one. ConsumableMaster also published a colon
  `KCM.Schema:Set` (`ConsumableMaster@189e2e5f3f:settings/Panel.lua:1069`) that forwards to
  `Helpers.SetAndRefresh`. KickCD's `Helpers.Set(path, section, value)`
  (`KickCD@b7c9223280:settings/Panel.lua:380`) was the store writer beneath its seam, called from
  `KickCD@b7c9223280:settings/Panel_Render.lua:263`, and was bound by neither descriptor. `LibKa0s-Schema-1.0`'s member is **`inst.Set(path, value,
  instanceId)`, dot-called**, and it can be nothing else: the Options and Slash descriptors take their
  seam **as a value** and call `d.set(row.path, value)`, and a colon member cannot be handed over as
  one. The library therefore picks neither name, and a host binds whichever it has — `NS.SetByPath =
  inst.Set`, or a one-line colon wrapper — so no call site moves when it adopts. What needs deciding
  is whether architecture-§5 and slash-commands-§3 converge on one spelling and which, and whether a
  colon-called `NS.Schema:Set` stays a sanctioned shape now that the shared member cannot be one.
  Until it is decided, each host keeps the name it has, and neither citation is a finding against it.
- **Whether the settings panel's live-refresh subscription is setup or feature (recorded, not
  ruled).** slash-commands-§7 lists *"the settings-category registration and the panel body"* among
  what survives a stand-down, and *"every event, message and bucket registration"* among what goes.
  A panel's subscription to its own refresh message sits between the two, and the collection read
  it both ways when this was recorded (each citation below is pinned to the commit read on
  2026-09-23). **Kept live, as part of the panel body:** BankLedger names *"the panel body with its
  own live-refresh target"* as setup (`BankLedger@0aae6b6221:core/BankLedger.lua:137`; the target at
  `BankLedger@0aae6b6221:settings/Panel.lua:165`), and LootHistory (`LootHistory@dbcde6180b:settings/Panel.lua:154`),
  AuraMaster (`AuraMaster@e93bf279b1:settings/OptionsSetup.lua:395`) and PanelMaster
  (`PanelMaster@eb4b4a8423:settings/PanelEditor.lua:1441-1444`, pinned as the panel body at
  `PanelMaster@eb4b4a8423:tests/test_disabled.lua:49`) built theirs on an untracked factory the stand-down
  does not reach. **Taken down, as feature:** ConsumableMaster argues that every publisher of its three panel
  messages is itself a stood-down path, so a live subscription would listen for messages that can no
  longer be sent (`ConsumableMaster@189e2e5f3f:settings/OptionsShim.lua:252-261`), and MultiMeters
  built its profile-refresh receiver on its tracked factory
  (`MultiMeters@d17a8f83ba:settings/Profiles.lua:121`), and KickCD unregistered its Spells page's
  messages in `Spells.StandDown` and re-armed them on stand-up
  (`KickCD@b7c9223280:settings/Spells.lua:1422-1437`). `LibKa0s-Bus-1.0` does not decide
  it: a host picks by building the receiver on the tracked `bus:NewTarget()` or on its own untracked
  factory (architecture-§4). The natural home for a ruling is slash-commands-§7's survivor list.
  Until it is ruled, each host keeps the reading it has, and neither reading is a finding against it:
  a panel's subscription to its own refresh message left live across a stand-down is not filed under
  slash-commands-§7's *What MUST stand down*, and one taken down is not filed either.
- **Whether a runtime-critical major that calls nothing in Core should floor on it (recorded, not
  ruled).** Fourteen of the thirty `LibKa0s` majors floor on `LibKa0s-Core-1.0` without calling a member
  (library-stack-§7), so that a partial payload leaves every module absent rather than a mixed set.
  `LibKa0s-Schema-1.0` is one of them (`Options` left the set at `LibKa0s v1.77.0`, when it began
  reading Core's `SafeRegisterEvent`, `Charts` joined it at `LibKa0s v1.84.0`, `Callout` at `LibKa0s v1.96.0`, `WaypointArrow` at `LibKa0s v1.99.0`, `ForeverDB` at `LibKa0s v1.114.0`, `Verdict` at `LibKa0s v1.119.0` and `Recipes` at `LibKa0s v1.127.0`; `Callout` left it at `LibKa0s v1.100.0` and `WaypointArrow` at `LibKa0s v1.101.0`, when each began reading Core's `ClassColor`, and `Launcher` left it at `LibKa0s v1.105.0`, when it began calling Core's `RegisterSettingsOpener`), and so is
  `LibKa0s-Compat-1.0`, and the feature runtime
  reaches both while neither calls a Core member (`grep -l 'local NEEDS_CORE' LibKa0s/*.lua` in
  the library; no Core read in `Compat.lua` or `Schema.lua` beyond the floor). Schema's seam is read
  on a repaint pass; Compat's readers and guards are built for hot paths, and KickCD called
  its own `NS.Compat.GetSpellCooldown` (`KickCD@b7c9223280:modules/IconGrid_Render.lua:381`) from a
  0.1 s `C_Timer.NewTicker` (`KickCD@b7c9223280:modules/IconGrid_Render.lua:961`) when this was
  recorded (2026-09-23), the call an adopter routes through the major. Without the floor, a
  payload missing `Core.lua` would lose the panel and the CLI and keep settings and spell reads. The
  question is for every runtime-critical major, not for Schema alone.
  **Reading A, keep the floor:** the fall-together property (the whole payload loads or none of it
  does), which options-ui-§1's composed-content ruling rested on through v2.64.0, and whole-folder
  vendoring (anti-pattern #48) makes a Core-less payload a defect rather than a state to design for;
  library-stack-§7 might then state the floor as a rule for every major.
  **Reading B, no floor for such a major:** a runtime-critical major that calls nothing in Core
  declares none, so a payload missing `Core.lua` still keeps settings and spell reads. Schema minor 1
  and Compat minor 1 floor today, as the majority convention does; that is the current state, not a
  ruling between the two readings.
- **Whether an adopted major needs a full library-absent stub (recorded, not ruled).** library-stack's
  *Ship payload vs adoption* has each setup file degrade to a stub when its major is absent;
  slash-commands-§1 requires the Slash stub to carry every member the addon calls, and testing-§8's
  stub-surface parity case pins each adopted module's stub against the live surface. Libraries are
  vendored and committed, and `.pkgmeta` declares no `externals:` block (library-stack-§3, packaging), so
  a no-lib package has no external to strip and packaging never produces a library-less install; some
  addons, PrettyChat among them, also set `enable-nolib-creation: no`. A major still goes absent
  through a **load or floor failure**: a module that misses its `LibKa0s-Core-1.0` floor, or raises at
  load against a drifted client API, does not register, and its stub is what answers. The cost is not
  small. PrettyChat's 2026-10-07 review (`PrettyChat docs/reviews/2026-10-07/01_FINDINGS.md`, F-008) counted about 758 lines of stubs across
  its setup files, `settings/Slash.lua` and `settings/Schema.lua`, the last re-implementing
  `Set`, `SetMany` and `BulkRun`, plus the parity suite that keeps them honest. The question: given that
  a major goes absent only through such a failure, should an adopted major still need a full
  member-answering stub plus a parity case, or would a one-line refusal at the addon's entry points
  (the slash command, the settings panel, the feature's enable) be enough? A refusal is cheaper and
  cannot drift from the live surface, but it gives up the partial function a stub keeps, such as host
  verbs that still answer. No rule changes until this is ruled: the stubs and parity cases stay
  required, and a host carrying a full stub is not a finding.
  - **Vote (harvest 2026-12-07, E2-08).** `SplitPath` has twenty-three definitions in twenty-one repos despite `Schema.SplitPath`; a `HostSchemaStub` of 162 identical lines sits in the three newest addons (Ka0s Search Master, Ka0s Character Ledger, Ka0s TradeCraft), copied from one another, and `NEW_ADDON_CONTEXT.md` does not carry it.
  - **Vote (harvest 2026-11-06, F2-02, F5-09).** Seventeen Schema stubs under five host-object names, each with its own `SplitPath` and deep copy; PrettyChat's review F-008 measures 758 lines of stubs for an install the packager cannot produce; and the Slash stub's help row has failed slash-commands-§1 in five repos over time (two live: DropWatcher and PremadeGroupsFilterExtension `settings/Slash.lua`).
- ~~**A library context menu, `W.ContextMenu`.**~~ **Shipped.** `LibKa0s-Widgets-1.0` minor 21 ships `W.ContextMenu`, dismissed on `GLOBAL_MOUSE_DOWN` with no click catcher, and minor 23 (`LibKa0s v1.87.0`) adds cascading submenus; library-stack-§7's Widgets row names it from v2.102.0. Closed by the 2026-11-06 harvest (F8-03), which found the member shipped while this entry still called it future.
- **A StaticPopup lift-while-shown helper (recorded, not ruled).** QuickComms lifts a borrowed
  Blizzard confirmation above its own `DIALOG` band while it is shown and restores the recorded
  strata on hide (`ModalWindow.LiftConfirm`), the one strata switch frame-layering-§4 allows.
  PremadeGroupsFilterExtension may need the same, pending an in-client confirmation. Promote the
  helper into `LibKa0s` if a second addon confirms the case in the client.
- **A guarded `LevelOf(frame, fallback)` (recorded, not ruled).** A frame-level read made secret-safe
  and forbidden-frame-safe, answering the fallback when the level cannot be read (frame-layering-§1,
  host-matched surfaces; events-frames-taint-§8). One consumer, AuraMaster, so it stays local.
  Re-check when a second addon reads another addon's or Blizzard's frame levels under the same guard.
- **A `strata` option on the library's tool windows and copy window (recorded, not ruled).** A
  `strata` field on the `LibKa0s-DebugLog-1.0` and `LibKa0s-Perf-1.0` descriptors and on
  `LibKa0s-Widgets-1.0` `CopyWindow`, default unchanged, with the console's copy window opening one
  strata above whatever the console uses, for an addon whose own surface sits at `DIALOG` or above
  (QuickComms' dial, PremadeGroupsFilterExtension's surface at `FULLSCREEN`). Both cases are
  developer-facing, so it is not in `LibKa0s v1.77.0` (STRATA_MODEL LK-05, Ka0sAddonsCommonTasks
  `docs/2026-10-24-KEYBINDS_LAYOUT_STRATA/`); until then such an addon says in its layers table's
  comment that the surface can cover the console (debug-logging, frame-layering-§5). Re-check when a player-facing surface of an addon sits at `DIALOG` or
  above and its console is covered in the client.
- ~~**A `PageBanner` that takes several acts.**~~ **Shipped, and closed at v2.127.0** (tusharsaxena/WowAddonStandards#30).
  `O.PageBanner{ acts = { … } }` has taken acts since OptionsTabs minor 13 (`LibKa0s v1.84.0`, capped at
  three) and takes up to four from OptionsTabs minor 18 (`LibKa0s v1.124.0`, `MAX_BANNER_ACTS`);
  options-ui-§14 now says so. The trigger, a second addon's band, had fired: KickCD
  (`settings/Panel_Render.lua:146`) and LootHistory (`settings/PanelToasts.lua:226`) both use it. As
  recorded at v2.88.0: a band holding a picker plus enable, link and copy acts drew one `O.PageHeader`
  block (U-08(d), Ka0sAddonsCommonTasks `docs/2026-10-24-KEYBINDS_LAYOUT_STRATA/`), which stays
  compliant.
- ~~**Gating a swatch on its feature's own switch (deferred, owner call CALL-05).**~~ **Ruled at
  v2.122.0, by the owner's narrow reading of 2026-11-28** (WowAddonStandards#17, which settles #13):
  `disabledIf` on a color row is forbidden only while a companion is on whose swatch is still read
  (its alpha, under class color, anti-pattern #74); a color row wholly unread while a condition holds,
  its feature's own switch off among them, **MAY** be dimmed (options-ui-§17, options-ui-§22). The
  proposal as recorded at v2.88.0 (U-13): allow gating a swatch on its feature's on/off row, never on
  its class-color companion; the owner deferred it to
  <https://github.com/tusharsaxena/WowAddonStandards/issues/13>.
  - **Vote (harvest 2026-11-06, F5-01).** QuickComms (QC-18) and AuraMaster (AM-03) each hold a ratified `## Documented deviations` row against options-ui-§17 for exactly this; WowAddonStandards#13 is open.
- **Flow-engine seams for host blocks (recorded, not ruled).** An after-subgroup hook, a
  before-group hook, a schema `note` row drawn dim and full width and skipped by `/list`, and a
  Position-block composer (U-14). Not ruled at v2.88.0: every change that wanted one landed on
  existing seams (two `RenderRows` slices, an after-group `TextRow`, a host-drawn position block),
  and the flow engine's file is at its re-check trigger, so a seam there is a peel. Re-check with the
  first layout that cannot be expressed on today's seams.
- **A library line naming what is account-wide (recorded, not ruled).** An optional library-drawn
  line above the AceDBOptions group listing what is account-wide, from a descriptor field (U-15).
  Not ruled at v2.88.0: it fell below the run's confidence threshold and one addon asked for it.
  Re-check when a second addon asks for it.
- ~~**The collection's skin rollout.**~~ **Shipped.** `skinning` (v2.89.0) binds an addon from its
  adoption. The first run converted LootHistory as the prototype, Ka0s Skin Tester adopted at its
  creation, and the rollout run (Ka0sAddonsCommonTasks `docs/2026-10-29-SKINNING_ROLLOUT/`, branch
  `feat/2026-10-29-skinning-rollout`) adopted the fourteen other roster addons on `LibKa0s v1.80.0`
  under the owner rulings of 2026-10-29: **O2**, skinning-§6's one-time HUD style reset kept; **O3**,
  the first-run skin picker shown to every player; **O4**, PremadeGroupsFilterExtension's own
  EllesmereUI bridge retired for the library's `eui` source, its saved choice migrated and its
  ratified register row (library-stack-§6) retired with it. The run merged on 2026-10-29 and
  `v1.80.0` is tagged. Each addon is bound from the commit that adopted, as skinning-§8 says.
- ~~**The skinning rollout's library follow-ups.**~~ **Shipped.** The rollout left nine
  `LibKa0s` follow-ups and one open call. The follow-up run (Ka0sAddonsCommonTasks
  `docs/2026-10-30-SKIN_LIBRARY_FOLLOWUPS/`, branch `feat/2026-10-30-skin-library-followups` in
  every repo it touches) fixes them in `LibKa0s v1.81.0` and re-vendors every adopted addon onto it,
  each deleting the workarounds the release makes unnecessary. The owner's rulings of 2026-10-30
  that change the standard are ruled at v2.92.0: the tab is labeled **Skin** (skinning-§3); the stock
  look under Ka0s Default is retired with `opts.stockDefault`, the stock look being the WoW Default
  skin, while the Scope's *Ignore settings panel* stays and defaults to on (skinning-§1,
  skinning-§3, skinning-§4); *Ignore fonts* covers the HUD (skinning-§6); every custom library widget
  is skinned and obeys the Scope, which covers the settings panel and nothing else for the panel
  half and every string for the fonts half (skinning-§1, skinning-§3); and every skin has a HUD face
  of its own (skinning-§4). The rest are library fixes with no rule to change: the close button
  restores the art's own tint, `Skin.ResetToSkin` leaves an absent bool companion a bool, the drag
  handle's tooltip and the library's other tooltip lines take the skin's tooltip colors, the `q.*`
  tokens match the client's quality colors exactly, `Skin:DrawsKey(owner)` is public, and the
  first-run picker's title reads "Choose a skin" with the addon's name on its own line above the
  dropdown. These rules bind an adopted addon from its re-vendor of `v1.81.0`. The run merged on
  2026-10-30, `v1.81.0` is tagged, and the owner's smoke pass is recorded in its bundle.
- **Skin fonts and the owner's feedback (in progress, recorded).** The owner's batch of 2026-10-30,
  given after the follow-ups' smoke pass (Ka0sAddonsCommonTasks `docs/2026-10-30-SKIN_FONTS_AND_FEEDBACK/`,
  branch `feat/2026-10-30-skin-fonts-feedback` in every repo it touches), ships in `LibKa0s v1.82.0`
  and re-vendors every adopted addon onto it. Its rulings that change the standard are ruled at
  v2.93.0: three new faces ship (Prototype, Expressway and Fira Sans Medium) and the unused ones,
  Inter among them, leave the payload, under a license rule that ships a non-OFL face only on a
  recorded owner ruling naming it, as the owner's rulings name Prototype and Expressway
  (library-stack-§8); each skin's faces are named (skinning-§4); text width and HUD sizes are
  skin-invariant, measured with the outline on (skinning-§4); an enabled button reads as enabled in
  every skin (skinning-§4); a skin change resets the overrides, and the *Font outline* choice joins
  the Skin tab (skinning-§3, skinning-§6); every font setting is the whole block, its flags following
  the skin by default (options-ui-§16); `/<slash> skin` is reserved (slash-commands-§2,
  skinning-§3); a HUD display may go unmarked in test mode and carries no simulation marker
  (preview-mode; reversed in v2.110.0, where a HUD display shows the strip on its top edge); sections a choice does not use are hidden (options-ui-§22); and displayed strings
  keep to the characters every shipped face draws (localization-§7). Its `LibKa0s` issues, filed
  after the release: the conditional-sections sweep across every addon (options-ui-§22,
  `LibKa0s#67`; it landed per addon on `feat/2026-10-31-findings-remediation`, with fixes in Aura
  Master, the race addon Combat Trail has since absorbed, Drop Watcher, KickCD and Quick Comms, and the issue closes at that run's
  merge), the anchor-width check across every addon (above) and the real Friz Quadrata measurement
  (next entry).
  These rules bind an adopted addon from its re-vendor of `v1.82.0`, tagged locally and not yet pushed. Re-check when the
  run merges: close this entry.
- ~~**WoW Default's sizes against real Friz Quadrata.**~~ **Settled by the run below.** On the owner's
  client `Fonts/FRIZQT__.TTF` is byte-identical to Ka0s Prototype, so the face WoW Default drew could
  not be measured. `LibKa0s v1.83.0` ships real Friz Quadrata as `Ka0s Friz Quadrata TT` and the skin
  draws it, so its sizes and character coverage are measured like every other skin's (skinning-§4,
  localization-§7). The owner's client file is left alone.
- **Font pickers and skin faces (in progress, recorded).** The owner's batch of 2026-10-31
  (Ka0sAddonsCommonTasks `docs/2026-10-31-FONT_PICKERS_AND_SKIN_FACES/`, branch
  `feat/2026-10-31-font-pickers-skin-faces` in every repo it touches, stacked on the run above) ships
  in `LibKa0s v1.83.0` and re-vendors every addon onto it. Its rulings at v2.94.0: every media picker
  previews its entries (options-ui-§23, anti-pattern #109); the font override label reads
  *Skin's default* and the default outline is *HUD text only* (skinning-§3); six skins change face and
  a font override of a Ka0s face scales to Prototype's width (skinning-§4); faces no skin names stay
  in the payload and font license and credit text leaves every README (library-stack-§8,
  documentation-§1 item 12). These rules bind from the re-vendor of `v1.83.0`, tagged locally and not
  yet pushed. Re-check when the run merges: close this entry.
- **Full skinning (in progress, recorded).** The owner's goal of 2026-11-01, change the skin and every Ka0s addon changes with it (Ka0sAddonsCommonTasks `docs/2026-11-01-FULL_SKINNING/`, branch
  `feat/2026-11-01-full-skinning` in every repo it touches), ships in `LibKa0s v1.85.0` and re-vendors every addon onto it. Its rulings at v2.97.0: every surface follows the skin, with a closed list of exceptions and a named cause for every typed value (skinning-§9, anti-pattern #110); HUD colors follow the skin and existing profiles migrate once, reversing the rollout's decision X4 (skinning-§6); the settings panel stays stock by default and every element supports skins. Its ruling at v2.98.0 (smoke round 6, 2026-11-03): the skin picker previews the addon, entering its test, unlock, window or console mode over a hidden main surface, with a toggling eye and a restore on every close, through the library's `spec.preview` (skinning-§10, anti-pattern #111). Its ruling at v2.99.0 (the round 6 follow-up, 2026-11-04): every addon with an in-game simulator shows a session-only *Sim mode* checkbox in Master controls next to *Test mode*, on the launcher's own `isSimMode` / `toggleSim` pair (options-ui-§15, anti-pattern #112). These rules bind from the re-vendor of `v1.85.0`, tagged locally and not yet pushed. Re-check when the run merges: close this entry.
- ~~**A public route to the `Ka0sMedia_*` types.**~~ **Settled by the one-picker ruling of
  2026-11-01.** A window asks `lib.__MediaWidgetType(kind)`, documented in the library's Options API
  document from `LibKa0s v1.84.0`, and no addon vendors SharedMediaWidgets (options-ui-§23).
- **Ka0s Default's split tokens (recorded, not ruled).** Where two call sites drew one role in two
  colors before skins, Ka0s Default keeps both values as two tokens, so that adopting changes no
  pixel; the list is in `LibKa0s` `docs/api/Skin`. Each pair is a candidate to merge into one token
  in the rollout, which is a visible change to Ka0s Default and so a standard change first
  (standalone-windows, *The Ka0s window edge*). Re-check pair by pair as the rollout reaches the
  addons that draw them.
- ~~**The WoW Forever client (recorded, not ruled).**~~ **Ruled in v2.103.0, by the owner's decision of
  2026-11-07.** The collection supports Retail and WoW Forever from one codebase, each addon declaring
  what it ships in the roster's **Clients** column (clients). The *WoW Forever* skin stays a look usable
  on Retail (skinning-§4), and is not the client; from v2.104.0 it is the Forever client's default skin
  (skinning-§2). The `SetDesaturation` gap that made this "not
  supported" (LibKa0s#44) is the library's to close for the clients it supports; the standard no longer
  waits on it.
- **The Forever-only load gate (open, verify at the first `Forever` smoke).** clients-§9's pair, `## AllowLoadGameType: camelot` and `## ExcludeLoadGameType: standard`, mirrors the Retail-only pair from the wiki's directive and game-type names; no Forever-only addon has shipped yet. Ka0s Skill Master's first owner smoke checks that the Forever client lists and loads it and the Retail client does not list it. Re-check then: close this entry, or correct toc-file-§3 if either client disagrees.
- **A per-client bindings shape (open, v2.113.0).** clients-§4 promises a WoW Forever player no trace of a Retail-only feature, but the client lists every `<Binding>` in a root `Bindings.xml` on every client that loads the addon, so a Retail-only key's line can list on Forever even with its button, row and label gated (LibKa0s#78, M-4). One addon closes the gap with a client-suffixed bindings file that the client prefers and reads alone, recorded as a documented deviation; whether WoW Forever reads the Retail-suffixed name too is unverified. Decide a rule (a per-flavor bindings file, its names and the test that holds the pair in step) once the WoW Forever key list has been checked in game, or record the gap as accepted.
- **CurseForge tagging of a two-number Interface line (open, verify at the first port).** packaging
  assumes the packager tags one file for both clients from `## Interface: <retail>, <forever>`. The first
  `Retail · Forever` addon to release verifies that on CurseForge before any other relies on it.
- **A pre-clear hook on `RenderTabbedSchema`'s tab switch (recorded, library-first).** The strip's `onSelect` runs `O.ClearScroll(ctx)` and re-enters `O.RenderTabbedSchema` directly, so no host code runs before the clear. Two addons decline adoption for exactly that: ConsumableMaster#41 (the Macro Bar's Buttons tab) and MultiMeters#53 (the Columns page) each hold a live reorder handle that goes back into AceGUI's process-wide pool, still parented, if the clear runs before the host cancels the drag; both pin the behavior in a test. KickCD#23 declines for a neighbor: `disabledNotice` heads the rows instead of replacing them, and the strip is inert only through a private field. What would unblock all three is a library change (an `opts.beforeClear(ctx)` hook, a notice that replaces the rows, and the strip's buttons returned to the host), not a standard change. Re-check when `LibKa0s-Options-1.0` ships the hook (`harvests/2026-11-06/02_FINDINGS.md`, F6-02). Still absent at `LibKa0s v1.128.0`, with no new evidence (harvest 2026-12-07, C-05).
- ~~**Chat an addon sends on the player's behalf.**~~ **Ruled at v2.127.0 as events-frames-taint-§11** (tusharsaxena/WowAddonStandards#11). Recorded at the 2026-11-06 harvest (F5-03) with DropWatcher's "(no rule yet)" register row and QuickComms' callouts; its trigger, a third addon sending chat, fired when Combat Trail's share and MultiMeters' export joined them (four senders on two mechanisms, harvest 2026-12-07, P-03). The rule settles the combat question the four disagreed on by the payload — a message built from a value that can be secret is not sent while it can be — and keeps DropWatcher's `InChatMessagingLockdown` gate valid.
- **A moved `LibKa0s` tag (recorded, owner-first).** `LibKa0s v1.85.0` was re-cut after it was pushed (`550ef68`), and fourteen addons re-vendored on 2026-11-04 under an unchanged `v1.85.0` provenance string; two (KickCD, PartyFrameEnhanced) wrote a `-recut` re-vendor bundle and twelve did not. DropWatcher once vendored a branch tip labeled v1.87.0 (`b2726c7`). The provenance line names a tag and no commit, so a moved tag is invisible to every check, though the kit's `vendor_sync.lua` compares bytes. Re-cuts have been owner-directed, so whether a pushed tag may move is the owner's ruling first, and a provenance line that names the commit is the cheap half either way (`harvests/2026-11-06/02_FINDINGS.md`, F8-06). *Update (harvest 2026-12-07, D-11):* re-cut tags were re-copied in nineteen repos after 2026-11-06 (`v1.95.0`, `v1.105.0`, `v1.109.0`, `v1.113.0`); from `v1.124.0` the library cuts a patch tag instead of moving one, which removes the case going forward without ruling on the old tags.
- **Kit gates the audits keep asking for (recorded, library-first).** Checks that `AUDIT.md` performs by reading and that recur because nothing runs them. Each is a testkit change in `LibKa0s` first, then a sentence in the section it serves naming the gate (`harvests/2026-11-06/02_FINDINGS.md`, F4-02, F4-04, F10-02–F10-05; `harvests/2026-12-07/`, P-13). As of the 2026-12-07 harvest:
  - **Shipped in part:** toc-file-§5's **path** gate, `test_toc_paths.lua` (kit revision 68), wired in twenty-one of twenty-one addons; the load-bearing **annotation** half is still read by the audit alone.
  - **No live instance:** the library-absent Slash stub's help row (slash-commands-§1); DropWatcher and PremadeGroupsFilterExtension are clean.
  - **Still absent:** `.pkgmeta`'s ignores under `media/logos/` (QC-20, AM-35, AM-40), and "a re-vendor commit implies a bundle" (audit-review-history) in `vendor_sync.lua`, which **SHOULD** key on the commit touching `libs/LibKa0s/`, not on its subject line (ConsumableMaster `20f4c60`, D-15).
  - **New candidates:** a `test_lintconfig` suite carrying the four checks twelve private copies share, the top-level-`ignore` ban among them (E10-01, lint, v2.127.0); `test_sample_names`, fifteen private copies (E10-02, anti-pattern #128); a mechanical `test_doc_shape`, thirteen private copies (E10-03); the glyph guard as a suite, since Combat Trail, Ka0s Search Master and Ka0s Skin Tester never call it (E10-05); the kit defaulting `MockClient` to `forever` from a Forever-only TOC, which Ka0s Search Master, Ka0s Character Ledger and Ka0s TradeCraft each pin by hand in `tests/client_pin.lua` (E1-07); a quirks-block integrity case, with `/dev-copilot:wow-revendor-standards` writing the block's body hash into the `BEGIN VENDORED` marker, because one addon rewrote quoted evidence inside its block and another dropped the block, and no suite noticed (B-06); a `Kit.assertStandDown(opts)` helper for slash-commands-§7's conformance steps 1–6, five repos (B-08, folding 2026-11-06's F4-05); the mock recording `RegisterCallback` / `UnregisterCallback`, so step 1's callback half stops being hand-written (slash-commands-§7, v2.127.0); and the re-vendor-bundle votes of DropWatcher and Ka0s Search Master (B-09).

  Re-check at the next kit revision.
- **A shared DB2 reader for seed validation (recorded, home decided, extraction open).** clients-§10 leaves each repo's generator its own. LibKa0s#91 surveyed whether the build pin, the per-build cache, the bundle writer, the offline replay and the rulings file belong in one shared helper, and closed on 2026-11-16 with the loop and its rules shared (clients-§10 and `/dev-copilot:wow-validate-seeds`, which reads each repo's `docs/validate-seeds.md`) and the code not: the per-repo scripts each carry their own copy of the wago.tools download, the cache and the Lua reader. Extracting that copy into the `dev-copilot` plugin (`scripts/wago.py`) is dev-copilot#1, still open at the 2026-12-07 harvest, when thirteen repos carried 18,759 lines of `tools/seeds/`, each with its own `fetch_table` (E2-13). The ForeverDB evidence source (v2.121.0) took the plugin route from the start, as `scripts/foreverdb.py`, and LibKa0s's own contract, for `Compat`'s per-client assumptions and the kit's client globals, is LibKa0s#93. Re-check when dev-copilot#1 lands: then a sentence in clients-§10 names the shared reader.
- **ForeverDB beyond the adapter's first version (recorded, library-first, v2.121.0).** `LibKa0s-ForeverDB-1.0` first read only the base `ForeverDB` addon. Its siblings `ForeverDB_Full` (global `ForeverDBFull`) and `ForeverDB_Locales` (`ForeverDBLocale`) hold the wider data set and the translated names. **Full is read now (v2.126.0):** from ForeverDB minor 4 (`LibKa0s v1.117.0`) `Spots`, and from minor 5 (`LibKa0s v1.127.0`) `ItemSources`, `VendorPrice` and `SkinnedFrom`, read it while it is loaded, and only `LoadFull()` loads it (clients-§11); the memory Full adds while loaded is unmeasured until a capture records it. Reading `ForeverDB_Locales` is still a later minor of the library. Two things are unverified until the first consumer ships: that CurseForge shows a `.pkgmeta` `optional-dependencies` entry for `forever-db` as a relationship without making it a required install, and the memory the load adds in the client (about 12 MB on disk). Re-check at the first release of an addon that reads it (LibKa0s#105), then correct clients-§11 if either answer differs.
- **An out-of-combat capture window (recorded, library-first, LibKa0s#5, v2.127.0).** `LibKa0s-Perf-1.0` arms only on combat (performance-§7), and the real cost of BankLedger and LootHistory is out of combat: a bank session, a mail sweep. performance-§12 now asks an exempt addon's page to name such work and how it was last measured (BankLedger#9 declined a capture "until the library grows a non-combat window mode"). When Perf ships a window bounded by something else (a bank session, an explicit stop), §12's criterion (b) no longer holds for such an addon, and each exemption gets a re-check (harvest 2026-12-07, P-04).
- **Resize coalescing in `Core.MakeResizable` (recorded, library-first).** An additive `layout` field, coalesced to one call per rendered frame while the grip is held, beside a `redraw` run once on release. Combat Trail (`modules/Sizing.lua:88`) and Ka0s Character Ledger (`modules/Chrome.lua:769`) each wrote the same ~60 lines to meet standalone-windows' *Resizing* MUST. Re-check when the field ships; standalone-windows' "one shared helper per addon" then becomes "the library's coalesced arms". A `LibKa0s` issue is still to be filed (harvest 2026-12-07, D-04).
- **A retired-face map in `LibKa0s-Media-1.0` (recorded, library-first).** Nine byte-identical `NS.RetireFonts` (AbsorbTracker, BankLedger, DropWatcher, LootHistory, PanelMaster, PartyFrameEnhanced, PremadeGroupsFilterExtension, QuickComms, WhatGroup) stand against library-stack-§8's "a saved choice naming a face that did leave needs no migration", which is true only of a face retired with no successor. When Media publishes the map and a `RetireFaces(t)`, §8's sentence becomes "a face retired to a successor is migrated through the library's map in the host's migration runner; one retired with no successor needs no migration" — a minor then, the nine replacing the local function. A `LibKa0s` issue is still to be filed (harvest 2026-12-07, E1-05).
- **A first-run preset picker (recorded).** AuraMaster `settings/PresetPicker.lua`, RangeMaster `settings/Presets.lua` and LootHistory `settings/ToastPresetPicker.lua` (with `modules/FarmOffer.lua`), 1,882 lines, copied with attribution. Re-check at a fourth addon, or when Options or Widgets offers a picker shell (harvest 2026-12-07, E1-06).
- **A library-absent load builder in the kit (recorded, library-first).** `Loader.degraded(opts)`, returning `ns, printed, mocks` with `libs/LibKa0s` left out, for testing-§8's library-absent MUST: ten distinct `tests/degraded_env.lua` (AbsorbTracker, AuraMaster, BankLedger, Ka0s Search Master, LootHistory, PanelMaster, PartyFrameEnhanced, RangeMaster, Ka0s Character Ledger, Ka0s TradeCraft), the stated cost in LootHistory `tests/degraded_env.lua:8-10`. When it ships, testing-§8 names it (harvest 2026-12-07, E2-12, E10-04).
- **Splitting the creature index's unsplittable steps (recorded, library-first, v2.136.0).** performance-§14 asks a stepped build to keep each step within 5 ms. At `LibKa0s v1.137.0` the stepped creature index build (`ForeverDBCreatures.PrepareIndexesStep`) measured about 38 steps over `LibKa0s`'s invented large fixture, the largest about 7.4 ms: within the kit's fail line of twice the budget, over the budget itself. Two builds take a step each that a step cannot split, the item-to-quests index and the creature-name index's `table.sort` (LibKa0s `docs/automated-tests/20261219-222452/ANALYSIS.md`). Re-check when the library next touches `ForeverDBCreatures.lua`, or when an in-game `[TIMING]` or long-frame line names an index step.
- **A shared scheduler for large loads other than ForeverDB (recorded, v2.136.0).** performance-§14 routes ForeverDB through `LibKa0s-ForeverDB-1.0`'s scheduler and asks any other large LoadOnDemand dependency's own loader to keep the same rules by hand. No roster addon loads another large LoadOnDemand dependency at v2.136.0 (Ka0sAddonsCommonTasks `docs/2026-12-19-PERF_LOADS_WINDOWS/01_AUDIT.md`: the only large LoadOnDemand loads are Ka0s Search Master's and Ka0s TradeCraft's, both ForeverDB). Re-check at the first that does: a second consumer of the same moments is the case for a generic scheduler in the library.
- **The load check reads the library's load functions (recorded, library-first, v2.136.0).** performance-§14, *What the check covers*, reaches calls into `LibKa0s-ForeverDB-1.0`'s load functions (`LoadFull()`, `Available()`, a lookup while `IsLoaded()` is false) and host wrappers of them (Ka0s TradeCraft's `Classify:LoadSources` and `NS.ForeverDB.LoadFull`). It also wants a legitimate load at login, such as Ka0s Aura Master's `Blizzard_AuraContainer`, recorded with its reason. The kit's `test_foreverdb_loads.lua` (kit revision 78) reads only `*LoadAddOn` calls on ForeverDB parts, so the audit reads the rest by hand meanwhile (Ka0sAddonsCommonTasks `docs/2026-12-19-PERF_LOADS_WINDOWS/01_AUDIT.md` §6, S-6). Re-check at the next kit revision: when the check reads those calls, the hand read in AUDIT.md retires, and the `docs/performance.md` records move into `tests/foreverdb_loads_allow.lua`.
