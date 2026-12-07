# Harvest 2026-12-07 — 05 Ripple plan

For each proposal, every file the change must touch, resolved by grep against the v2.126.0 tree (2026-12-07). Line
numbers are today's and move as edits land; the anchor text in each line is what to search for.

## Common to every accepted proposal (the release itself)

- **`standards/STANDARDS.md` `## Changelog` (`:104`)** — write the new release's entry; **move the v2.126.0 entry
  (`:106`) verbatim to the top of `standards/CHANGELOG.md`**, under its header paragraph (`standards/CHANGELOG.md:1-3`).
- **The version stamps `scripts/check-standard.sh`'s `version-stamps` enforces (`:211-217`), all five:**
  `standards/STANDARDS.md:1` (title version and date); `README.md` `## Status` (`:173`, "The standard is at **v2.126.0**");
  `standards/EXECUTIVE_SUMMARY.md` the `current: ` line (`:11`); `standards/NEW_ADDON_CONTEXT.md:1` ("(v2.126.0,
  2026-12-04)"); `CLAUDE.md` the "As of v2.126.0" line (`:172`). The check names four places plus the title it reads
  them against.
- **`bash scripts/check-standard.sh` exits 0** (CLAUDE.md, *Editing rules*), and the documents are read for agreement
  in meaning, which the script does not prove.
- **`standards/ADDONS.md`** — no change: no proposal moves the roster (TradeCraft's row is already at `:38`).
- **Anti-pattern range** — no proposal adds an anti-pattern; the `#1–#131` range in the index blurb (`STANDARDS.md:85`)
  and `anti-patterns.md` stays. P-12 (d) edits #48's text only.
- **Unnumbered sections stay unnumbered.** `packaging`, `lint`, `audit-review-history`, `open-evolutions`,
  `standalone-windows`, `anti-patterns`, `preview-mode` are among CLAUDE.md's eleven: cite them bare, never `-§N`.

## P-01 — client-quirks (Retail catalog)

- `standards/standards/client-quirks.md` — §2 (new Q-R1 and Q-R2 entries after the secret-geometry entry; Q-R6's
  sentence appended to "A secret boolean cannot be tested at all", `:86`); §3 (`:143` `GUILDBANKFRAME_CLOSED`; the
  `ADDON_RESTRICTION_STATE_CHANGED` entry for Q-R7); §4 (Q-R4; Q-R5 if accepted); §5 (Q-R3 after the template-less
  `FontString` entry); §6 (`:225-240`: new bullets *The game menu's taint path* and *A truth test on a non-boolean
  secret*; the Q-C1 lead in the restriction-payload bullet).
- `standards/standards/forever-quirks.md` — §3 aura entry's *Retail entry:* (`:114-115`) to Q-R1 (if P-02 lands too);
  Q-F4's pointer to Q-R2.
- `standards/STANDARDS.md` — the client-quirks blurb (`:72`) lists the subsection topics, not entries: **no change**
  unless the owner wants "aura reads" named.
- `standards/EXECUTIVE_SUMMARY.md:47` — describes the catalogs generically: **no change**.
- `standards/NEW_ADDON_CONTEXT.md` — `:1699` (20g) points at the catalogs: **no change**; version stamp only.
- `AUDIT.md` / `NEW_ADDON.md` — no change (the block is vendored whole by the plugin).
- `dev-copilot` (separate repo) — none; `/dev-copilot:wow-revendor-standards` carries the new block text.

## P-02 — forever-quirks (Forever catalog)

- `standards/standards/forever-quirks.md` — §1 (`:35` "listed in §5", `:41` "moves to §5") → §6; §2 table (`:87` row
  split: secret geometry measured); §3 (Q-F1, Q-F3, Q-F4 entries; Q-F2 at `:104-105` and `:114-115`); §4 (Q-F7);
  **new §5** *Classes, specs and spell ranks* (Q-F5, Q-F6); old §5 (`:154`) renumbered **§6**: Q-F1's bullet (`:161-163`)
  shrinks, Q-F8 (`:178-179`), the eighteen one-repo bullets; the SkillMaster attributions (`:17,106,116,169,172,175` →
  CharacterLedger; `:100,111` quoted error text kept, marked "recorded before the rename").
- `standards/standards/client-quirks.md` — §6 first bullet (`:229`, "its §5 holds the Forever open probes") → "its §6".
- `standards/STANDARDS.md` — the forever-quirks blurb (`:73`) restates "the secret values measured on build 70862 …;
  the two-word names …; open probes and one-repo findings": **update** to add the measured combat edge (builds 70888 /
  71139) and "classes, specs and spell ranks".
- `standards/EXECUTIVE_SUMMARY.md:47` — no change. `standards/NEW_ADDON_CONTEXT.md` — version stamp only.
- Repo-wide grep `forever-quirks-§5` (2026-12-07): no live hit outside `standards/CHANGELOG.md` (history, left as written)
  and a frozen Ka0sAddonsCommonTasks input — nothing else to renumber.

## P-03 — events-frames-taint-§11, chat sent as the player

- `standards/standards/events-frames-taint.md` — new `### 11. Chat an addon sends as the player` after §10 (appended, so
  §6–§10 keep their numbers).
- `standards/standards/open-evolutions.md` — retire *Chat an addon sends on the player's behalf* (`:364`); the #49
  chat-sender line (`:15`) per the owner's (i)/(ii).
- `standards/standards/testing.md` — the conformance line (#11's *Tests*), where the other conformance suites are named
  (a sentence; no new subsection unless the owner wants one).
- `standards/standards/preview-mode.md` — its no-send contract gains a pointer to events-frames-taint-§11 (grep "send").
- `standards/STANDARDS.md` — the events-frames-taint blurb (`:68`) enumerates its contents: **add** "chat an addon sends
  as the player (§11)".
- `standards/EXECUTIVE_SUMMARY.md` — add one bullet (no current mention of sent chat; `:19` covers incoming formatting
  only).
- `standards/NEW_ADDON_CONTEXT.md` — a checklist line near `:1826` ("only if the addon sends chat: §11's seam, `pcall`,
  lockdown, test-mode print").
- `AUDIT.md` — a check for addons that send (grep `SendChatMessage|ChatSender|macrotext`), beside the events checks.
- If (i) is chosen: `library-stack.md` Compat row (`:94`) after the library ships, and a LibKa0s issue first.

## P-04 — performance-§12

- `standards/standards/performance.md` — §12, the `docs/performance.md` bullet (`:376-379`).
- `standards/standards/open-evolutions.md` — new entry *An out-of-combat capture window*.
- `standards/STANDARDS.md` — the performance blurb (`:79`) names "the no-combat-path exemption" only: **no change**.
- `standards/NEW_ADDON_CONTEXT.md` — `:1104` (*Scaffold with the wiring*) and the `:1840` checklist line: check for the
  "nothing measurable" phrase (grep: absent today), so version stamp only.
- `NEW_ADDON.md:441` and `AUDIT.md:1694` mention the exemption without the phrase: no change.

## P-05 — localization-§1 vs events-frames-taint-§8

- Reading A: `standards/standards/events-frames-taint.md` §8 (`:196-204`); `standards/standards/localization.md` §1
  (`:35`, one pointer back). `standards/STANDARDS.md` events-frames-taint blurb (`:68`) names "the pre-formatting MUST
  NOT": **no change**. `NEW_ADDON_CONTEXT.md:924` already shows `NS.Print(NS.L["…%s…"]:format(…))`, which A makes
  explicitly compliant: no change.
- Reading B: the same two sections plus `library-stack.md` (Core row, `:87`-area, once the printer form ships) and
  `debug-logging` if the console's printer shares it; `NEW_ADDON_CONTEXT.md:924` rewritten to the new form; a LibKa0s
  Core minor first.

## P-06 — slash-commands-§7

- `standards/standards/slash-commands.md` — §7 (`:200`-): *What MUST stand down* (event/message/bucket list), the
  `hooksecurefunc` exception, the timer sentence, conformance step 1 and the stood-down-fire line.
- `standards/STANDARDS.md` — the slash-commands blurb (`:66`) restates "every event, message and bucket registration
  actually unregistered … every timer canceled": **update** for (a) (callback registrations; the one-shot survivor class),
  and for (b) under Reading B (the one-shot timer escape).
- `standards/NEW_ADDON_CONTEXT.md` — the `:1128` suspend comment ("unregister events, cancel queued work") and the `:1826`
  checklist line ("every event, message and bucket reg…"): **update** for (a).
- `standards/EXECUTIVE_SUMMARY.md` — no line enumerates the stand-down set: no change.
- `AUDIT.md` — the stand-down checks (`:774-830` area): add the callback-registry grep
  (`RegisterCallback|AddTooltipPostCall|EventRegistry`) for (a); for (b) Reading A a grep for `C_Timer.After` reachable
  after a stand-down.
- `standards/standards/open-evolutions.md` — (c) vote lines (P-13).

## P-07 — same-day re-run

- `AUDIT.md:37`.
- `standards/standards/audit-review-history.md` — the opening paragraph (`:5`).
- `standards/STANDARDS.md` — the audit-review-history blurb (`:82`) names the stores, not the folder naming: **add** the
  suffix rule only if option 1 or 2 is chosen.
- `standards/NEW_ADDON_CONTEXT.md` — grep `docs/audits/<` for a folder-naming sentence; version stamp otherwise.
- `dev-copilot` (separate repo): the review and audit skills' folder naming, updated there.

## P-08 — `docs/superpowers/`

- `standards/standards/documentation.md` — §3, *The shape of `docs/superpowers/`* (`:409-418`).
- `AUDIT.md` — option 1 only: the documentation check reads store files newer than the previous audit (it has no
  superpowers check today; `.superpowers` mentions at `:249-296` are the packaging check).
- `standards/STANDARDS.md` documentation blurb (`:81`): no superpowers mention: no change.

## P-09 — packaging

- `standards/standards/packaging.md` — (a) the strong-form bullet's v2.124.0 carve-out (`:45`); (b) the template
  (`:9-31`) gains `- CLAUDE.md` / `- DEPENDENCIES.md`, and a new MUST bullet.
- `AUDIT.md` — the package-ignore check (`:243-296`): (a) `git ls-files` / `git check-ignore` for `.claude`,
  `.superpowers`, and any untracked dot-directory (the `FALSE CLAIM` loop at `:276-278`); (b) the `grep -qE '^\s*-
  (CLAUDE|DEPENDENCIES)\.md'` line.
- `standards/NEW_ADDON_CONTEXT.md` — the `.pkgmeta` template (`:1430-1452`) and the passage around `:1459-1461`; the
  `:1794` checklist line.
- `standards/STANDARDS.md` — the packaging blurb (`:75`) lists the ignored entries: **update** for (b) ("the two
  developer root docs") and for (a) ("untracked, git-ignored dot-directories owe no line").
- `NEW_ADDON.md:12` names `.pkgmeta` generically: no change.

## P-10 — lint

- `standards/standards/lint.md` — the template (`:12-15`) and the *MUST NOT … blanket `ignore`* bullet (`:43`).
- `standards/NEW_ADDON_CONTEXT.md:1409` (and the template block around `:1405-1420`).
- `standards/STANDARDS.md` — the lint blurb (`:77`): add "no top-level `ignore`" if it is to be stated there.
- `AUDIT.md:1751` — the `.luacheckrc` reading step: add "a top-level `ignore` is a blanket".
- `standards/standards/open-evolutions.md` — the *Kit gates* candidate (P-13).

## P-11 — `probe`; forever-probes

- (a) `standards/standards/slash-commands.md` §2 (`:40`, *Reserved sub-verbs*); `standards/standards/debug-logging.md` §15
  (one sentence); `standards/standards/savedvariables.md` only if `db.global.probe` is to be named there;
  `standards/STANDARDS.md` slash-commands blurb (`:66`, "the reserved verb list"): **update**;
  `standards/NEW_ADDON_CONTEXT.md` reserved-verb passage (`:606-610`); `AUDIT.md` reserved-verb check (grep "Reserved").
- (b) codify: `standards/standards/documentation.md` §3 Tier 2 list; `standards/standards/forever-quirks.md:59` (template
  line); **`CLAUDE.md`'s Tier 2 member list (`:184-186`)** and **`standards/EXECUTIVE_SUMMARY.md:43`** (both name Tier 2
  members — CLAUDE.md's "never state a doc-set count without naming its members" rule applies); `AUDIT.md:127` (Tier 2
  accounted for); `standards/STANDARDS.md` documentation blurb (`:81`) if it names members (it does not today: it says
  "Tier 2 required per stated trigger"). Fold: no standard file changes.

## P-12 — library-description bundle

- (a) `standards/standards/options-ui.md` §14 (`:387`); `standards/standards/open-evolutions.md` (`:251-256` → Shipped).
  `standards/STANDARDS.md` options-ui blurb (`:60`): grep shows no `PageBanner` mention: no change.
  `NEW_ADDON_CONTEXT.md`: no `PageBanner` mention: no change.
- (b) `standards/standards/library-stack.md:94` (Compat row).
- (c) `standards/standards/library-stack.md` §7, *What a re-vendor owes and what adoption owes* (`:135-143`).
- (d) `standards/standards/anti-patterns.md:54` (#48); `scripts/check-standard.sh` `check_libka0s_counts` (`:289-291`
  list of files and patterns, plus the header comment `:24-26`); `DEPENDENCIES.md` (the check list and the injected-defect
  verification); rerun the injected-defect checks in a throwaway clone (CLAUDE.md).
- (e) `standards/standards/frame-layering.md:119` (§6 Feed row).
- (f) `standards/standards/testing.md` §15 (`:656`-).
- `standards/EXECUTIVE_SUMMARY.md:64` (the LibKa0s paragraph): no change (counts already thirty / one hundred and ten).

## P-13 — open-evolutions

- `standards/standards/open-evolutions.md` only: `:13` and the *Votes* sub-list (`:36-43`); `:15-16` (#49 lines); `:44`;
  `:63` (window-bounded ticker); `:111`; `:213`; `:363`; `:365`; `:366` (*Kit gates*, rewritten); `:367`; new entries at
  the end (resize coalescing, retired-face map, preset picker, library-absent load builder, out-of-combat window from P-04).
- `standards/STANDARDS.md` open-evolutions blurb: names no entries: no change.
- LibKa0s issues to file (outside this repo, by the owner's go-ahead): the `MakeResizable` coalesced field (D-04), the
  Media retired-face map (E1-05); no existing issue matches either.

## P-14 — never-cited rules (Reading B only)

- `standards/standards/line-endings.md` §4, `launcher.md` §4, `savedvariables.md` §5, `testing.md` §15,
  `frame-layering.md` §2, `debug-logging.md` §13, `options-ui.md` §23 — each MUST restated as "carried by `LibKa0s` /
  the kit".
- `AUDIT.md` — one sentence in the grading guidance (`:1694` area): a rule marked *carried by the library* is checked by
  the vendor-sync gate, not graded.
- `standards/STANDARDS.md` blurbs for those seven sections: check each for the MUST's restatement (grep at apply time).

## `CLAUDE.md` / `README.md` "As of" lines

- `CLAUDE.md:172` — the version in "As of v2.126.0 the sets are:" moves with every release (enforced). The doc-set lists
  in the same paragraph change only if P-11 (b) codifies `docs/forever-probes.md` (Tier 2 list, `:184-186`).
- `CLAUDE.md`'s eleven-unnumbered-files list — unchanged: no proposal adds numbered subsections to any of the eleven.
- `README.md:173` — version only.
