> Part of the **[Ka0s WoW Addon Standard](../STANDARDS.md)** — the split standard. Cross-references use the `filename-§N` form (see the index's section map).

## Releasing an addon

A release takes one addon from its default branch to a tagged version that CurseForge builds and players
download. This section is the process: what a release is (releasing-§1), the checklist of blockers and
warnings that must be read before any version moves (releasing-§2), how the new version number is
proposed (releasing-§3), the order of the steps (releasing-§4), what happens after the tag
(releasing-§5) and what to do when a release turns out broken (releasing-§6). It is the owner's rulings
of 2026-12-24 on LibKa0s#166, eleven of them, plus the four-suite release gate that already stood
(automated-tests-§3, *The release gate*), as the owner's rulings of 2026-12-28 changed them: one run
that fixes as well as checks, and one yes that names every step from the bump to the tag (v2.151.0).

Four commands carry it, and none keeps its own copy of the list, so a check added here is a check they
run on their next invocation:

- **`/dev-copilot:wow-release-checklist`** reads releasing-§2 **from this file at runtime**, evaluates
  every check and records the answer. It changes nothing but its record and the attempt file
  (releasing-§2, *The record*).
- **`/dev-copilot:wow-pre-release`** fixes what is routine, puts everything else in one list for the
  owner, and runs the checklist last (releasing-§2, *What pre-release fixes and what it asks*).
- **`/dev-copilot:wow-release`** asks once, then goes from the bump to the tag, running the checklist
  again before it tags (releasing-§4).
- **`/dev-copilot:bump-version`**, for an addon, only bumps, and refuses without a ready result
  (releasing-§4, *Ready*).

Each run of the checklist writes its record to the addon's own
`docs/pre-release-checklist/<YYYY-MM-DD>/` bundle, never to GitHub issues. versioning-git keeps the
semver rule and the git workflow, packaging keeps `.pkgmeta`; both point here for everything between a
green default branch and a published file.

### 1. A release is one addon, with its own version (MUST, owner ruling 1 of 2026-12-24)

- **Each addon ships on its own, with its own version.** A release is one addon's: one repo, one version
  bump, one tag, one CurseForge file. Releasing one addon never obliges another to release, and no addon
  waits for another to be ready.
- **Versions move independently from 2.1.0.** Ka0s 2.0.0 (2026-12-13) and 2.1.0 (2026-12-17) shipped
  every roster addon on the same day at the same number. Those were the **last joint releases**. From
  2.1.0 each addon's number moves on its own (releasing-§3), and an addon **MUST NOT** take a number to
  match another addon's or a collection-wide number, its first release excepted (next item).
- **A first release MAY start at the collection's current number** (owner ruling of 2026-12-28). An addon
  with no `<X.Y.Z>-release` tag has no released number to move from, so the owner names its first one
  (releasing-§2), and that number **MAY** be the highest version any roster addon has released (in
  December 2026, 2.2.0). It is an option, not a default: `0.1.0`, `1.0.0` or another number stays as
  good. From its second release on, the addon's number moves on its own like every other.
- **The tag** is `<X.Y.Z>-release` on the addon's default branch (the form every addon's 2.0.0 and 2.1.0
  tags used), pushed only on the owner's ask (releasing-§4).
- **Shared upstreams still release first.** A LibKa0s tag or a standard version does not release any
  addon, but releasing-§2.B2 and releasing-§2.B3 make the next release of each addon re-vendor to it
  first.

### 2. The pre-release checklist (MUST, owner rulings 2 to 9)

Every release answers every check below. A **blocker** (`B`) that is not met stops the release: no
version bump, no tag. A **warning** (`W`) is reported and stops nothing; the owner reads it and decides.

**Stable ids.** Each check is cited by its id, `releasing-§2.B<n>` or `releasing-§2.W<n>`. An id never
changes meaning: a new check takes the next free number in its list, and a retired check leaves its
number unused, as the ids in an addon's `docs/smoke-tests.md` do. Adding, retiring or re-wording a check is a
change to this standard, with its version bump.

**Terms the checks use.**

- **`<tag>`**: the addon's last release tag, `git tag --list '*-release' --sort=-v:refname | head -1`
  in the addon's repo. An addon with no release tag yet has no `<tag>`: every smoke row counts as new
  (B8), the schema check (B10) and the version proposal (releasing-§3) do not apply, and the first
  version is the owner's, asked in pre-release's one list and kept in the attempt file.
- **The newest LibKa0s tag**: `git ls-remote --tags --refs https://github.com/tusharsaxena/LibKa0s 'v*'`,
  highest by version order. It reads the remote and changes nothing locally.
- **The current standard version**: the version in the title line of `standards/STANDARDS.md` on the
  standard repo's default branch as pushed (*Ka0s WoW Addon Standard (vX.Y.Z, date)*).
- **The repo slug**: the repository URL in the addon's `ADDONS.md` row, never a name typed from memory.
- **A smoke check, and new since `<tag>`.** A check in `docs/smoke-tests.md` is cited by the id that
  opens it in bold (`**INSTALL-1.**`, or the first cell of a table row). A check is **new since `<tag>`**
  when its id is in the file at HEAD and not in `git show <tag>:docs/smoke-tests.md`, or when the line
  that opens it is an added line of `git diff <tag>..HEAD -- docs/smoke-tests.md`. A check whose only
  change since `<tag>` is an edited `Result:` line is not new.
- **A `Result:` line's state.** Each `Result:` line of a check is read case-insensitively, after an
  optional client label (`Retail:` or `Forever:`, B7), and has exactly one of four states:
  - **cleared**: the text starts with `pass`, `passed`, `owner reported pass` or `ruled passed`. A run in
    game is written `pass (owner, <YYYY-MM-DD>)`; the shapes the roster's files already hold
    (`pass (owner-marked <YYYY-MM-DD>)`, `Passed (owner, <YYYY-MM-DD>)`, `Owner reported pass,
    <YYYY-MM-DD>`) are cleared too. The owner's ruling without a run is written
    `ruled passed (owner, <YYYY-MM-DD>)`. A line written from v2.138.0 **MUST** carry the date it was run
    or ruled; the line's date is the first `YYYY-MM-DD` on it. B8 reads the state only; B7 reads the
    date as well.
  - **failed**: the text starts with `fail` or `failed`.
  - **retired**: the text starts with `retired` or `superseded`. A retired check is counted by neither
    B8 nor W1.
  - **blank**: anything else, an empty line, `owed`, `pending`, `not run` or any other text included.
  A check is cleared only when every one of its `Result:` lines is cleared or retired.
- **Evaluated by.** There are two moments. **`check`** is before the bump, and most checks are settled
  there, the four-suite battery (B4) and the test and sim re-look (B15) included. **`after bump`** is
  once the bump commit is on the default branch and pushed. A check that reads what the bump writes can
  only pass then: the new version number (B12), and the CurseForge page (B14), because its description
  is a copy of the merged README and the bump adds the Version History row (owner ruling of
  2026-12-26). Before its moment such a row is reported *owed*, not passed, and it does not stop the
  bump. A check evaluated only at `check` is not read again after the bump: the re-check carries its state
  over from the ready record the bump rested on, because nothing it reads in the tree may have changed
  since, and a LibKa0s tag or a standard version that lands in between waits for the next release. **B12
  and B14 are the only rows that may be `owed`, and only before the bump. After the bump no blocker may be
  `owed`**: one that is blocks the tag. The run is told which moment it is; it never infers it from the
  TOC, because an addon can be bumped and never tagged. (Through v2.150.0 there was a third moment,
  `bump`, for B4's battery and B15.)

**The report.** The checklist is **read-only apart from its record and the attempt file** (owner ruling 9
of 2026-12-24, amended 2026-12-25 and 2026-12-28; the rule binds the checklist, not the pre-release run
around it). It changes nothing on GitHub or CurseForge, **never files a GitHub issue** for a finding,
an owed item or a deferral, and never bumps, tags or pushes, nor commits unless it is asked to. For
each addon it reports every id with one of `pass`, `block`, `warn`, `owed` (B12 or B14 before the
bump), `n/a` (with the reason the check does not apply) or `not evaluated` (a tool or a network read
failed). A blocker the owner waived (*Waivers*, below) keeps its state, `block`, with the waiver beside
it, and does not stop the release. **A blocker that is `not evaluated` blocks**, as a skipped suite does
(automated-tests-§3): an unmeasured check is not a passed one. Each line carries its evidence: the
command run and what it printed, or the `file:line` read. The report ends with the proposed version
(releasing-§3) and the verdict, *ready* or *blocked* with the blockers left:

- *ready* before the bump means every blocker is `pass`, `n/a` or waived, B12 and B14 excepted, which
  may be `owed`; after the bump it means every blocker is `pass`, `n/a` or waived, with no exception.
- **The verdict is *blocked* while a question that changes files or blocks the release is open** (*The
  record*, below), whatever the rows say.

**What pre-release fixes and what it asks (owner rulings of 2026-12-28).** `/dev-copilot:wow-pre-release`
brings the addon up to date, audits it, repairs it, records the battery and runs the checklist last. It
commits locally, on the changeset's branch, each step its own green commit; the owner's running it is
the ask for those commits and for nothing more. It **MUST NOT** push, merge, bump, tag, write to
CurseForge, file a pre-release finding as a GitHub issue, or write a smoke check's result.

| Fixed without asking | Put in the one list |
|---|---|
| the re-vendors of LibKa0s and the standard | which new library features to adopt |
| an Interface number it is sure of | an Interface number it is not sure of |
| seeds a stored ruling already decides (clients-§10) | seeds nobody has ruled on |
| | debug lines and diagnostics sections to add, merge or remove (B18, W7) |
| the test and sim data (preview-mode) | a sim gap that would change drawing, storage or a setting |
| docs and README drift with one right answer | a claim it cannot confirm, a comment citation, a missing section |
| | every code change: from the audit, a failing suite, a function above CCN 15, a missing upgrade test (B10) |
| | the first version, when the addon has no `<tag>` |

- **One stop at most.** The whole chain runs, then the owner sees one list, each item with its evidence
  and a recommendation, and beside it what only they can do in game. Their answers are applied in a
  second pass. A question the second pass raises is saved and reported at the end, never a second stop.
- **Silence is never a yes.** An item left unanswered stays open or is recorded as *leave*, which means
  "not in this release" and nothing more. *Leave* does not close an item that blocks the release. For a finding
  of B13 or B16 it is recorded only when the owner said it about that finding.
- **It ends** ready, with what only the owner can clear, or stopped at a named step. The same command
  run again goes on from there.

**The record (MUST, owner ruling of 2026-12-25).** Each run of the checklist writes the report, and
everything behind it, to a dated bundle in the addon's own repo,
`docs/pre-release-checklist/<YYYY-MM-DD>/`, named for the run's local date:

- `00_SUMMARY.md`: the addon, the run's date and moment, the standard version, HEAD and its branch, the
  last tag with its date and the commits since, the verdict, the proposed version, and the next open
  step of releasing-§4 with the command that clears it.
- `01_CHECKLIST.md`: every id in the fetched list, in order, with its state and its evidence, and the
  long lists (smoke ids, files, commits) under the table.
- `02_OWED.md`: everything that stands between this tree and the release, grouped by who owes it: the
  smoke rows the owner runs or rules (each id with its `file:line` and why it counts), an in-game load
  check or capture, each open question of the attempt file, a fix still to make (each doc or README
  finding of B13 and B16 with its `file:line`) with the command for it, the warnings the owner decides
  on, the version for the owner to confirm, and the rows `owed` until after the bump, the CurseForge
  apply (B14) among them with its command and the step of releasing-§4 that runs it.
  "Nothing owed." when nothing is.
- `03_VERSION.md`: the version proposal (releasing-§3), each commit since `<tag>` that set a level with
  its level and reason, and any level the diff raised or lowered from the commit words.
- `facts.json`: the mechanical facts the check computed, verbatim.
- `result.json` (v2.151.0): the same answer for a tool to read, and what *Ready* (releasing-§4) is judged
  from: the moment, the verdict, the commit evaluated, the standard and LibKa0s versions, the state of
  every id, the version with its release notes, the battery it relied on, the audit rows it found closed
  (B17), and copies of the waivers and questions the verdict rested on.

**The attempt file (v2.151.0).** One living file sits beside the dated folders,
`docs/pre-release-checklist/attempt.json`. It holds what has to outlast a run until the release tag: the
questions put to the owner and their answers, the version or release notes the owner chose, the waivers,
and the Interface numbers confirmed. It is committed with the work that raised it, so a run cut off
before the owner answers loses nothing. `/dev-copilot:wow-update` keeps its questions there too. A
question is open until it is answered **and** any work the answer asks for is done; one that blocks the
release closes only when the work is done or, where *Waivers* allows, when the owner waives it. The file
ends with the release: once a release tag contains it, the next attempt starts a new one. Only the
owner's word goes in as an answer, a chosen version or a waiver.

**When a record is committed, and when it freezes.** The battery's bundle is committed first and the
record after it, because the runner refuses a release run on a dirty tree (automated-tests-§6); the bump
is a third commit (releasing-§4). A second run on the same day rewrites that day's folder whole,
committed or not: the check is re-run until it is clean (releasing-§4), and the record is of the tree as
it stands now. The record a bump rested on stays readable in git, in the bump commit's own tree. A run on
a later day writes a new folder and leaves the older ones as they are. A folder freezes when a release
tag is cut on a commit that carries it, and is never edited afterwards (a run later that same day writes
`<YYYY-MM-DD>-2/`). Until then it is the release attempt's working record, and an item owed lives in its
`02_OWED.md`, **never in a GitHub issue**. (The 2026-12-24 run filed one "Owed before the next release"
issue per addon; the owner closed all twenty-one on 2026-12-25 and ruled that the bundle replaces them.)
The bundle is dev-only (`docs/` is ignored by `.pkgmeta`, packaging), and documentation-§3's
*Documentation map* names the store once as a directory.

**Waivers (v2.151.0).** The owner **MAY** waive two blockers and no other: **B11** (the in-game capture)
and **B17** (one open audit deviation, named by its id; never the row as a whole, so a deviation found later
still blocks). A waiver is the owner's own word, recorded in the
attempt file with its **date and its reason**, and it ends with the release tag: the next release asks
again. Smoke rows (B7, B8) are never waived, only run in game or ruled by the owner. Every other blocker
is met or it blocks.

#### Blockers

- **releasing-§2.B1 — Released from a clean, current default branch.** The release is cut from the
  default branch, with nothing uncommitted and nothing on the remote the checkout lacks. It is read in
  two halves. *Evidence, check:* `git status --porcelain -- . ':!docs/pre-release-checklist/'` prints
  nothing (the check's own record is not dirt), and, after a `git fetch`, the branch, which **MAY** be
  the changeset's feature branch, holds everything on the remote's default branch:
  `git rev-list --count HEAD..origin/<default>` prints `0`. That half alone makes the row `pass` before
  the bump. *Evidence, after bump:* the same, and `git branch --show-current` names the default branch
  with nothing unpushed (`git rev-list --count origin/<default>..HEAD` prints `0`). *Evaluated by:*
  check, and again after bump.
- **releasing-§2.B2 — The vendored LibKa0s is the newest tag (ruling 2).** *Evidence:* the version on the
  root `CLAUDE.md` provenance line, `Bundles [LibKa0s](…) vX.Y.Z (MIT).` (documentation-§2,
  library-stack-§7), equals the newest LibKa0s tag; the payload byte-identity test (testing-§11) passes
  in the commit gate (B4), which proves the payload is that tag's. *Fix:* `/dev-copilot:wow-update` (its
  `wow-revendor-libka0s` step), which pre-release runs first. *Evaluated by:* check.
- **releasing-§2.B3 — The standard reference is current (ruling 2).** *Evidence:* all three places of
  documentation-§6 are present (the TOC `## X-Standard:` line, the README standard badge and `CLAUDE.md`'s
  `## Standards compliance (read first)`; their absence is anti-pattern #34), and every vendored
  quirks block's opening comment, `<!-- BEGIN VENDORED: quirks catalog vX.Y.Z …` in
  `docs/midnight-quirks.md` and `<!-- BEGIN VENDORED: forever quirks catalog vX.Y.Z …` in
  `docs/forever-quirks.md`, names the current standard version. *Fix:*
  `/dev-copilot:wow-update` (its `wow-revendor-standards` step). *Evaluated by:* check.
- **releasing-§2.B4 — The four-suite battery passes.** Two gates, both before the bump. *Evidence, the
  commit gate:* exactly as the addon's `CLAUDE.md` writes it (typically `lua tests/run.lua`, the same under
  `KA0S_KIT_CLIENT=forever` for a dual-client addon, and `~/.claude/dev-copilot/bin/ka0s-bounded luacheck .`
  at 0 warnings and 0 errors), run again at HEAD by every checklist run, and it passes; it writes no
  file. *Evidence, the battery:* the newest release run for the proposed version,
  `docs/automated-tests/<run>/manifest.json`, shows all four suites at `pass` (a `perf` skip only for one
  of the two reasons automated-tests-§3 sanctions, said in the release notes) and
  `suites.complexity.warnings` at `0` (no function above CCN 15), with `blindFiles` at `0`
  (automated-tests-§3, *The release gate*). **The battery counts only while it still covers the tree**:
  every file changed between its commit and HEAD is under `docs/`, or is `README.md`, `CLAUDE.md` or
  `DEPENDENCIES.md`. Once the TOC carries the battery's version, tagged or not, other files **MAY** differ
  too, when replacing the old version number with the new one in the battery's copy gives exactly the file
  at HEAD. Any other difference (`libs/`, `tests/` and the TOC included) means the battery is run again.
  *Evaluated by:* check, and again after bump.
- **releasing-§2.B5 — Each Interface number is current (ruling 5).** *Evidence:* the TOC's
  `## Interface:` line has the shape the roster's Clients value asks for (toc-file-§3); its Retail number
  is the current Live Retail interface, the number `/dev-copilot:wow-bump-interface` determines (when
  the check cannot determine it, the row is `not evaluated`, which blocks, and names the number to
  confirm; the owner's confirmed number, passed to the check as an argument or read from the attempt
  file, is then the evidence); its Forever number is the one in clients-§1's table; and the README's Interface badges show the same numbers (documentation-§1). *Fix:*
  `/dev-copilot:wow-update` (its `wow-bump-interface` step). *Evaluated by:* check.
- **releasing-§2.B6 — Each client's quirks catalog is current (ruling 5).** *Evidence:* every quirks file
  the roster's Clients value requires exists, `docs/midnight-quirks.md` when Clients includes Retail
  (client-quirks-§1) and `docs/forever-quirks.md` when it includes Forever (forever-quirks-§1), and its
  vendored block carries the current standard version (the same stamp B3 reads). A file for a client
  the addon does not ship is a retired name and is reported here too. *Fix:*
  `/dev-copilot:wow-update` (its `wow-revendor-standards` step). *Evaluated by:* check.
- **releasing-§2.B7 — A dual-client addon loads cleanly on each client (ruling 5).** Applies when the
  roster's Clients value is `Retail · Forever`; `n/a` otherwise. *Evidence:* `docs/smoke-tests.md` has a
  check that the addon loads with no Lua error at login and after `/reload` (naming its clients, as
  clients-§6 asks of every dual-client check), with one result per client in one of two shapes: one
  `Result:` line holding a part per client, each opening with the client's name and a colon
  (`Result: Retail: pass (owner, <YYYY-MM-DD>); Forever: pass (owner, <YYYY-MM-DD>)`), or one
  `Result (Retail):` and one `Result (Forever):` line. Each client's result is cleared (*A `Result:`
  line's state*, above) and its date is on or after `<tag>`'s date, `git log -1 --format=%cs <tag>`,
  so this release's build was loaded on both clients. A cleared result with no date does not meet B7.
  *Evaluated by:* check.
- **releasing-§2.B8 — No smoke debt since the last release (ruling 3).** *Evidence:* the smoke checks
  new since `<tag>` (*A smoke check, and new since `<tag>`*, above), each read at HEAD. Every one
  **MUST** be cleared (*A `Result:` line's state*, above), run in game or ruled by the owner, recorded
  either way. A check with a blank or failed `Result:` line, or with no `Result:` line, blocks. Older
  checks are W1. *Evaluated by:* check.
- **releasing-§2.B9 — No open critical or high bug (ruling 4).** *Evidence:* `gh issue list --repo <slug>
  --state open --label bug --label severity:critical` and the same with `severity:high` (the labels of
  audit-review-history, *Pending-audit decisions live in GitHub issues*) both list nothing. Medium and
  low bugs, and enhancements, are W2. When `gh` cannot be reached the row is `not evaluated`, and blocks.
  *Evaluated by:* check, and again after bump.
- **releasing-§2.B10 — A changed SavedVariables schema has an upgrade test (ruling 6).** Applies when the
  schema changed since `<tag>`: `NS.SCHEMA_VERSION` holds a different value at HEAD than at `<tag>`, or a
  migration step was added (savedvariables-§1); read from `git diff <tag>..HEAD` over the files that
  define them. `n/a` otherwise. *Evidence:* a test in `tests/` seeds a store stamped with `<tag>`'s
  schema version and shaped like `<tag>`'s defaults (read with `git show <tag>:<defaults file>`), runs
  the migration runner and asserts the player's stored values arrive at their new paths, and it passes
  in B4. A schema change with no such test blocks. *Evaluated by:* check.
- **releasing-§2.B11 — Changed hot paths have a fresh in-game capture (ruling 7).** Applies when the diff
  from `<tag>`, or from the newest capture where that is later, to HEAD changes **hot-path code**: an
  `OnUpdate` handler, a combat event handler (the combat log, `UNIT_SPELLCAST_*`, `UNIT_AURA` and their
  kind) or a tooltip fill. A handler that runs only while a debug or diagnostic mode is on (a debug log's
  long-frame watch, a probe, a perf run's panel) is **not** hot-path code, in the addon's own files or in
  a vendored library alike: no player runs it in normal play (run lead, 2026-12-25, under the owner's
  ruling 7). The newest capture is the newest `docs/perf-analysis/<YYYYMMDD-HHMMSS>/` bundle
  (performance-§8), dated by its commit (`git log -1 --format=%H -- docs/perf-analysis/<stamp>`). The
  check lists the changed files and the hot-path handlers they touch; whether a change touches a hot path
  is judged from the diff; a change to a debug-only handler is judged `n/a` by naming its gate (the
  handler set only while the mode is on and cleared when it goes off). *Evidence:* a perf analysis bundle
  committed after the last such change (captured by the protocol of performance-§7, recorded by
  `/dev-copilot:wow-perf-analysis`). `n/a` when no hot path changed (the offline suite in B4 is then
  enough) and for an addon holding the performance-§12 exemption. *Evaluated by:* check.
- **releasing-§2.B12 — The version is named everywhere (ruling 8).** *Evidence:* the TOC `## Version:`,
  the top row of the README's `## Version History` (with its date) and any code constant or README badge
  carrying the version (versioning-git) all name the new version; a Ka0s-owned library also names it
  in its root `CHANGELOG.md` heading (library-stack-§7). *Evaluated by:* after bump.
- **releasing-§2.B13 — The docs have not drifted (ruling 8).** Covers every document but the README's
  shape, which is B16. *Evidence:* `/dev-copilot:sync-docs`'s
  analysis, run over the tree **in report-only form**, finds nothing to change: the check reads the
  sync-docs spec and runs its analysis (count claims, command parity, dead exports, comment citations,
  a doc that misdescribes the code) and lists each finding with its `file:line`, editing nothing, so
  the check edits no document. A finding about the README's shape is reported under B16, not here.
  sync-docs itself has no report-only mode; when its analysis cannot be run that way, the row is
  `not evaluated`, which blocks. Any finding blocks until `/dev-copilot:sync-docs` is run and its
  changes committed, which pre-release does, **or the owner ruled on it**: a finding put to them in the
  one list and answered *no* or *leave* is listed with that answer and its date and does not block, while
  its evidence stays the same. After the bump the check reads only the files changed since the last clean
  read. *Evaluated by:* check, and again after bump.
- **releasing-§2.B14 — The CurseForge project matches the repo (ruling 8).** Applies when the addon is
  published on CurseForge, which is read from its TOC: a TOC at HEAD carries the `## X-Curse-Project-ID:`
  field (toc-file-§1: published means the project exists, and the field goes in when it is created). `n/a`
  when no TOC carries it, citing the comment that stands where the field would go (Ka0s Skin Tester's `#
  X-Curse-Project-ID: never published on CurseForge (...)`; run lead, 2026-12-25, under the owner's
  standing instruction). *Evidence, check:* `docs/curseforge.json` exists; without it the row is `block`. With it the row
  is `owed` until after the bump, even when the page matches today's README: the bump's Version History
  row is not on it yet (owner ruling of 2026-12-26). *Evidence, after bump:*
  `/dev-copilot:wow-update-curseforge-project check` (which writes nothing to CurseForge) shows no
  difference in the description or the settings, read after the last save and with nothing unpushed. When
  the page was not read, the row is `not evaluated`, which blocks the tag. *Fix:* the same command's
  `apply`, run once the bump commit is on the default branch and pushed (releasing-§4 step 6).
  *Evaluated by:* check (the file), after bump (the page).
- **releasing-§2.B15 — The test and sim data were re-looked at.** *Evidence:* the release run's
  `docs/automated-tests/<run>/ANALYSIS.md` records the re-look at the test-mode data and the simulator
  scenarios (versioning-git; preview-mode, *Kept current at every release*). Pre-release runs the
  re-look before the battery. **A P1 row the re-look left open blocks**, whatever the answer in the
  section says: wrong or unsafe sample data does not ship. *Evaluated by:* check.
- **releasing-§2.B16 — The README passes the README skill's check (owner ruling of 2026-12-25).**
  *Evidence:* `/dev-copilot:wow-readme check`, run over the addon read-only (it edits nothing), reports
  no finding against the README's shape (documentation-§1: the H1 and badges, the section order, the
  `## Usage` sub-sections and word budgets of item 5 and anti-pattern #148, no numbered list, no
  bundled-library inventory, the credits); the check lists each finding with its `file:line` and
  carries it in its record's `02_OWED.md`. A finding the owner answered *no* or *leave* is listed and does not
  block, as in B13. When the skill cannot be run, the row is `not evaluated`,
  which blocks. *Fix:* `/dev-copilot:wow-readme apply`, its changes committed, which pre-release does.
  *Evaluated by:* check.
- **releasing-§2.B17 — No open MUST deviation of Medium grade or above in the newest audit (v2.151.0).**
  *Evidence:* the newest `docs/audits/` bundle (the last in `ls -v` order), named with the standard
  version it audited against, and each of its MUST rows graded Medium or higher with its state. The grade
  is read from each row, because audits lay it out differently; Low and Info rows are W6. Audit bundles
  are frozen, so a row's state is read from the tree, not the bundle. A row is **closed** when a commit
  after the audit has a subject that starts with the row's id **and** the check reads the lines the row
  cites at HEAD and finds the rule met; the commit is the evidence. A commit that names the id and leaves
  the rule broken closes nothing. A row of `## Documented deviations` (documentation-§3) or a waiver
  (*Waivers*, above) closes it too. Otherwise it is **open**, and blocks. No audit bundle is `not
  evaluated`. Fixing a row does not call for a new audit. *Fix:* the owner accepts the row in pre-release's
  one list, and `/dev-copilot:wow-apply-fixes` makes the change. *Evaluated by:* check.
- **releasing-§2.B18 — The log can explain a bug, and no debug line is unsafe (v2.151.0, LibKa0s#173).**
  Every main functional flow of debug-logging-§8 leaves a trace, including why it ended in nothing. No line
  is **unsafe**: none formats, joins or compares a value that may be secret outside the library's safe path
  (debug-logging-§4), none builds or prints anything while logging is off, and none writes personal data no
  bug report needs, such as a BattleTag or the text of a private message (debug-logging-§14's *Nothing is
  redacted* stands for what a maintainer needs, character and realm names included). *Evidence:* the newest
  `docs/debug-coverage/<date>/` bundle of `/dev-copilot:wow-debug-coverage` has no open row of either kind.
  A row is closed by the change, read at HEAD in the lines it cites, or, for a missing trace, by the owner's
  ruling recorded in `docs/debug.md` (debug-logging-§8, *Not traced on purpose*). The bundle counts while no
  Lua the check reads has changed since, comments, sample data and the version number aside, and
  debug-logging reads as it did for that bundle; otherwise, and with no bundle, the row is `not
  evaluated`. *Fix:* the owner approves the row in pre-release's one list, and the same command builds it.
  *Evaluated by:* check.

#### Warnings

- **releasing-§2.W1 — Older smoke debt (ruling 3).** Smoke checks that are not new since `<tag>` and
  are not cleared: a blank or failed `Result:` line (*A `Result:` line's state*, above), or none.
  *Evidence:* the ids, their states and their count, read from `docs/smoke-tests.md` at HEAD minus the
  checks B8 covers.
- **releasing-§2.W2 — Open lesser bugs and enhancements (ruling 4).** *Evidence:* `gh issue list --repo
  <slug> --state open` with `--label bug` and `severity:medium` or `severity:low`, and with
  `--label enhancement`; counts and titles.
- **releasing-§2.W3 — Screenshots older than the look (ruling 8).** The newest commit touching
  `media/screenshots/` is older than a commit since `<tag>` that changes what a player sees (draw code,
  skin tokens, a layout, a settings page). *Evidence:* `git log -1 --format=%cs -- media/screenshots/`
  against the visual commits since `<tag>`, which the check names. *Fix:*
  `/dev-copilot:wow-screenshot-showcase`.
- **releasing-§2.W4 — Nothing for players changed.** Every commit since `<tag>` touches only paths
  `.pkgmeta` ignores (packaging), so the release would ship the same package under a new number.
  *Evidence:* `git diff --name-only <tag>..HEAD` against `.pkgmeta`'s `ignore:` list.
- **releasing-§2.W5 — Seed lists checked against an older game build (v2.151.0).** A flavor in the addon's
  `docs/validate-seeds.md` contract was last validated against a build older than its client's newest live
  one (clients-§10). `n/a` for an addon with no contract. *Evidence:* the contract's own status per
  flavor, with both builds. *Fix:* `/dev-copilot:wow-validate-seeds`.
- **releasing-§2.W6 — Open MUST deviations graded Low (v2.151.0).** The rows of the newest audit that B17
  would block on were they graded Medium: a MUST row graded Low or Info that is open by B17's test.
  *Evidence:* the ids and their count.
- **releasing-§2.W7 — Noise in the debug output, and small gaps (v2.151.0).** The open rows of B18's bundle
  that do not block: a line per item, frame or event where one summary per pass would do
  (debug-logging-§9), a line the library already writes (debug-logging-§4), a diagnostics section nobody
  would read, and a missing trace or report field outside a main flow. *Evidence:* the rows with their
  `file:line`, and the bundle's line counts. *Fix:* `/dev-copilot:wow-debug-coverage fix`.

### 3. The version proposal (MUST, owner ruling 10)

The checklist **proposes** the next version. The owner confirms it in `/dev-copilot:wow-release`'s one
question (releasing-§4 step 3), and `/dev-copilot:bump-version` takes the confirmed number. A number the
owner names instead is kept in the attempt file and stands over the proposal until the tag; the battery
(B4) and the record then have to name it. Nobody picks a number to match another addon's, except that a first release MAY
start at the collection's current number (releasing-§1).

- **Read from the changes since `<tag>`.** The check reads `git log --no-merges <tag>..HEAD` and the diffs
  behind it, starting from `<tag>`'s version (the TOC `## Version:` at `<tag>`).
- **Major** for a breaking change: a stored setting removed or renamed with no migration step carrying the
  player's value (savedvariables-§1), a slash verb or option removed or renamed with no alias, or a
  removed or changed `NS.API.v1` member (public-api).
- **Minor** for anything new a player can use: a feature, a setting or settings row, a slash verb or
  option, a skin token or look a player can choose, a newly supported client.
- **Patch** for fixes only: bug fixes, a re-vendor or an Interface bump with no new player-facing
  surface, wording.
- **The highest level found wins**, and the proposal names the commits that set it, so the owner can see
  why. Semver's definitions stay versioning-git's; this is how they are read from a commit range.

### 4. The order of operations (MUST)

1. **Run `/dev-copilot:wow-pre-release <addon>`.** It starts with the update, first because everything
   after it is measured on the updated tree: LibKa0s through `/dev-copilot:wow-revendor-libka0s`, then the
   standard through `/dev-copilot:wow-revendor-standards`, each its own commit (versioning-git) with its
   re-vendor bundle (audit-review-history), then the Interface numbers. Smoke checks a re-vendor adds join
   B8. Then the audit, the accepted fixes, the seeds, the debug check (B18), the test and sim re-look (B15), the
   docs (B13), the README (B16), the four-suite battery for the proposed version (B4) and the checklist, whose record it
   commits (releasing-§2, *What pre-release fixes and what it asks*).
2. **The owner clears their list:** the in-game smoke rows they run or rule (B7, B8), a capture (B11), the
   open bugs (B9), the questions left open. Then pre-release runs again; steps whose result still holds are
   skipped. Each run rewrites the day's record, whose `02_OWED.md` is the list still to clear.
3. **One yes, in `/dev-copilot:wow-release <addon>`** (owner ruling of 2026-12-28). It asks once, showing
   the version and why that number, the release notes as the Version History row will read, the warnings,
   the CurseForge rows that will change, and steps 4 to 9 by name, the merge, the pushes, the tag and the
   tag push among them. **A yes that names those steps is the owner's ask for exactly those steps**, and
   for nothing else (versioning-git). The owner **MAY** say yes and keep the tag push back. It covers one
   run: a stop ends it, and going on is a new question that lists the steps left.
4. **Bump, in one commit of its own,** `Release X.Y.Z`, with `/dev-copilot:bump-version X.Y.Z`. It refuses
   unless the addon is ready (*Ready*, below), then writes the version (B12) and rolls the README's
   Version History forward, and changes nothing else. A version that was bumped and never tagged is not a
   second row: the next bump retitles that row.
5. **Merge and push the bump.** When the release was cut on a feature branch, its `--no-ff` merge brings
   the bump onto the default branch; then the default branch is pushed, without the tag (versioning-git).
6. **Sync the CurseForge page.** `/dev-copilot:wow-update-curseforge-project apply` reads the default
   branch as merged and pushed, so the description it writes is the release README, Version History
   row included (owner ruling of 2026-12-26). It changes only what the yes showed; a new difference is
   left alone and stops the tag at step 7. When a logo upload writes its hash into
   `docs/curseforge.json`, that commit is pushed before step 7. This clears B14.
7. **Re-check, and push its record.** The checklist runs again as `after bump`, with the version and notes
   of the ready record, and every row is `pass`, `warn` or `n/a`, or a blocker the owner waived; none is
   `owed`. Its record is committed on the default branch (it is the only change) and pushed, so the tag
   carries it.
8. **Tag.** `/dev-copilot:wow-tag-release` creates `<X.Y.Z>-release` on the default branch's head once step
   7 is clean and pushed: the record commit of step 7, which follows the bump commit or the `--no-ff` merge
   that brought it onto the default branch (where the 2.1.0 tags sit). A re-check blocked by anything but the
   CurseForge page (B14) goes back to step 1.
9. **Push the tag,** by its name. CurseForge builds the file from it.

**Ready (MUST).** Steps 4 and 8 go ahead only on a ready result, judged by one tested helper from the
committed `result.json` and the tree, never from what a chat said. **Before the bump** all of these hold:
the newest record is committed, is of the `check` moment and reads *ready*; the tree is clean; nothing but
`docs/pre-release-checklist/` changed since the commit it evaluated; the branch still holds everything on
origin's default branch, read now (B1); the newest LibKa0s tag, the standard's
version and the open critical and high bugs, read again now, still give the same answer; the battery names
this version and still covers the tree (B4); and the attempt file has no open question that changes files
or blocks the release. **After the bump** the record is of the `after bump` moment with no blocker `owed`,
the tree, battery and question conditions hold again, and HEAD is the default branch as pushed. Anything
else refuses, naming every reason.

**Only on the owner's ask.** No merge, push or tag happens that no yes named. Two commands create or push a
release tag, `/dev-copilot:wow-tag-release` run by hand, which asks first, and `/dev-copilot:wow-release`
through it, on the yes of step 3. No other tool tags. A release done step by step by hand asks at each of
steps 5, 7, 8 and 9 instead.

### 5. After the tag (MUST, owner ruling 11)

`/dev-copilot:wow-release` prints these two as its next steps; it does neither.

- **Confirm the build.** Run `/dev-copilot:wow-curseforge-journal <addon>`, whose first step is
  `/dev-copilot:wow-curseforge-releases`. Its journal run (in
  `Ka0sAddonsCommonTasks/journal/curseforge/`, never in the addon) records the new file and confirms
  CurseForge built it: the file is there under the tag, with its release type and the game versions of
  every client the roster's Clients value names. A file that is missing, or tagged for the wrong game
  versions, is a broken release (releasing-§6).
- **Close what the release fixed.** Each open issue that a commit since `<tag>` fixes is closed with
  `state:done` and a comment naming the version (audit-review-history, *Pending-audit decisions live in
  GitHub issues*). GitHub writes keep the owner's authorization.

### 6. The hotfix path (MUST, owner ruling 11)

- **A broken release gets a patch release.** When a release turns out broken (CurseForge did not build
  it, it fails to load, or it ships a regression), the fix ships as **X.Y.Z+1**, through the whole of
  releasing-§2 and releasing-§4. The checklist is not waived for a hotfix: its smoke rows, its battery
  and its version naming are what make the next tag trustworthy.
- **Never re-tag.** A pushed tag is never moved, deleted or recreated, and a version number is never
  reused for a different build.
- **A hotfix carries the fix.** When other work has landed on the default branch since the broken tag,
  the proposal reads it too (releasing-§3); the owner decides whether it ships with the fix under that
  proposal or waits for the next release.

### 7. The Ka0s-owned library and the documentation repos

- **LibKa0s** releases by its own `docs/releasing.md`: per-file LibStub minors, the bump commit, the
  record commit, then the `vX.Y.Z` tag on the owner's ask (library-stack-§7). releasing-§2's checks
  apply to it where it has what they read (B1, B4, B8, B9, B12, B13); B2 and B3 do not, because it is
  the upstream they measure against. It has no pre-release run and no record of this section's kind, so
  `/dev-copilot:bump-version` still runs the whole four-suite gate itself there, before it edits anything,
  and nothing it does waits for a ready result.
- **WowAddonStandards and dev-copilot** release as their own `CLAUDE.md` says; this section does not bind
  them (documentation-§8).
