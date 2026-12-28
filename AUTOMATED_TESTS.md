# Automated test records — the playbook

**The step-by-step spec for `/dev-copilot:wow-automated-tests`.** An addon records **itself**: the run and
its bundle are written into the **addon's own** repo under `docs/automated-tests/`, never here.

This file is a **thin orchestrator**. The normative rules — what a bundle contains, what gates, what
`RESULTS.md` is — are `standards/standards/automated-tests.md`'s, and this playbook defers to it. What
lives here is the *process*: how a run is driven, and the **uniform analysis prompt** that makes two
addons' write-ups readable against each other.

Read `standards/STANDARDS.md` and follow its Sections list to the `automated-tests` section before
running this. Do not re-derive the rules from this file.

---

## Step 1 — Run

From the addon repo root:

```sh
tests/_kit/run-automated-tests.sh                              # all four suites, writes a bundle
tests/_kit/run-automated-tests.sh --release X.Y.Z              # a release run, on a clean, committed tree (see Step 5)
tests/_kit/run-automated-tests.sh --suite complexity           # a subset
tests/_kit/run-automated-tests.sh --suite lint --suite tests --no-bundle   # the green gate, writes nothing
```

**A `Retail · Forever` addon runs the battery under both kit profiles** (`clients-§6`, `testing-§2`). The
vendored kit picks its client profile from `KA0S_KIT_CLIENT=retail|forever`, and **retail is the default**,
so every command above is the Retail run. Read the addon's **Clients** value in `standards/ADDONS.md`
first. For `Retail · Forever`, run the full battery as above, then run the headless suite as Forever and
carry the result into `ANALYSIS.md`'s Headline and Suites:

```sh
KA0S_KIT_CLIENT=forever tests/_kit/run-automated-tests.sh --suite tests --no-bundle
```

A suite green on one profile and red on the other is a `red` record, and the profile that failed is
named. A `Retail` or `Retail (port pending)` addon runs the default profile only. A `Forever` addon runs
every command above with `KA0S_KIT_CLIENT=forever` set, and never on the default profile (`clients-§6`):

```sh
KA0S_KIT_CLIENT=forever tests/_kit/run-automated-tests.sh      # a Forever-only addon's full battery
```

If the runner fails with `bad interpreter` or a `\r`-shaped syntax error, it arrived CRLF: the repo's
`.gitattributes` is missing `*.sh text eol=lf`, or has it and was never renormalized. The rule and the
fix are one hop away at `line-endings-§3`/`§6` — do not edit the vendored script.

The runner is **vendored** (`automated-tests-§2`). If it is missing, the addon has not adopted the
section yet — say so and stop; do not hand-roll a substitute, and do not run the four tools
individually and assemble a bundle by hand. A bundle whose provenance is "an agent ran some
commands" is not the artifact the standard defines.

The runner writes the bundle and the whole of `RESULTS.md` — the table row, both watch-list tables and
the four standing sections (`automated-tests-§4`, *the one boundary*). Two things are still yours:
`ANALYSIS.md`, which is Step 2, and the watch list's **Disposition** column, which is Step 3 and is the
one authored cell in the record.

## Step 2 — Write `<bundle>/ANALYSIS.md`

Use the template below **verbatim in structure**. Every claim cites a file in the same bundle.

Two standing rules:

- **Do not fabricate a number.** Every figure comes from `manifest.json` or a suite artifact in this
  bundle. If a suite was skipped, the analysis says what was not measured and why — a write-up that
  reads as complete over a run that measured three of four suites is the failure mode this whole
  section exists to prevent.
- **Do not soften a skip into a pass.** "luacheck unavailable" is not "lint clean". The same rule
  applies one level down, at the **case**: a test case that could not run reports a **skip** carrying
  its reason (`Kit.skip`, testing-§11), and it is folded into neither the passed figure nor the
  failed one (testing-§5, automated-tests-§4).

```markdown
# Analysis — <YYYYMMDD-HHMMSS>

- **Addon:** <name> <version>
- **Verdict:** <green|amber|red>
- **Commit:** <sha> (<branch>)<, dirty> 
- **Previous run:** <stamp of the row above this one in RESULTS.md, or "none — this is the first">

## Headline

<Two or three sentences. What a reader needs if they read nothing else: did it pass, did anything
move since the previous run, and is there anything to act on.>

## Suites

Every row links its artifact, so a reader can get from a figure to the evidence in one click. A
skipped suite links nothing — there is no artifact — and says what was not measured.

| Suite | Status | Result | Artifact | Moved since <previous run> |
|---|---|---|---|---|
| lint | | <warnings> warnings / <errors> errors in <files> files | [`lint.txt`](lint.txt) | |
| tests | | <passed> passed, <skipped> skipped, <failed> failed, <total> total | [`tests.txt`](tests.txt) · [`test-cases.md`](test-cases.md) | |
| perf | | <scenarios> scenarios, budgets <within>/<checked> | [`perf.txt`](perf.txt) · [`perf.json`](perf.json) | |
| complexity | | see below | [`complexity.txt`](complexity.txt) | |

**Complexity is reported in full**, because a single figure cannot be compared across a change in
size. Give every field of `lizard`'s footer — totals *and* averages — plus the two derived counts:

| Metric | Value |
|---|---|
| Total NLOC | |
| Functions | |
| Avg NLOC / function | |
| Avg CCN | |
| Max CCN | |
| Avg tokens / function | |
| Warnings (CCN > 15) | |
| Warning rate (`Fun Rt` / `nloc Rt`) | |
| Files in the 1000–1500 band | |
| Files over the 1500 cap | |
| Blind files (parity mismatch) | |
| Crashed files (lizard raised) | |

The averages are the point. A **total** that rose because the addon grew is a different fact from an
**average** that rose because it got denser, and only the second is a complexity signal — reporting
totals alone makes a growing addon look like a degrading one, every release, until nobody reads the
row. Every value comes from `manifest.json`'s `suites.complexity`, which records all eight footer
fields and, from kit revision 35, `blindFiles`.

**A `blindFiles` above 0 is complexity not passing**, whatever the warnings count says: those files'
functions went unmeasured, because `lizard` was still blind in them after the kit's sanitized shadow
(automated-tests-§3, *The complexity gate is sighted*). Name every file the console listed and what
the usual fix is (a function literal hoisted out of a `for ... in` header). A run on a kit older than
revision 35 is **unsighted**: say so in the paragraph, since its figures undercount by however many
functions `lizard` dropped. The first sighted run after the re-vendor reports functions above CCN 15
that were always there: call them **newly measured**, not regressions.

**A `crashedFiles` above 0 is complexity not passing.** `lizard` raised on the files named, so the
run's CCN figures are 0 in the manifest and `n/a` in the row. Partial `@` rows in `complexity.txt`
that stream before the traceback are not a measurement. The usual fix is to hoist a keyed function
literal out of a multi-line `for`/`while` header table into a named local. A manifest without the
field came from a kit older than 41, where a crash read as "blind in every file"
(automated-tests-§3, *The complexity gate is sighted*).

For each suite that is not a clean pass, one short paragraph: what the output says, and whether it is
a regression, a pre-existing condition, or a skip.

## What moved

<Per-suite deltas against the previous run, or "First run — nothing to diff against; every figure
below is a baseline reading" if there is none. A number that did not move is worth one line saying
so; silence reads as "not checked".>

## Complexity watch list

<Two tables, both WITH HEADER ROWS — see Step 3 for the exact shape. Functions: Function / CCN /
Location / Disposition. Files: Band / File / LOC / Disposition, band as a column so more bands than
today's two render uniformly. "None." rather than dropping a heading.>

## Preview and simulation data

<Release runs only; omit this section on a non-release run. Written from the re-look the pre-release
ran, read from its newest `docs/test-sim/<date>/` bundle (preview-mode, *Kept current at every release*):
- **Answer:** Current | Refreshed | Deferred | Not applicable
- **Asked:** <date>, by `/dev-copilot:wow-pre-release` | by hand
- **Files reviewed:** <test-mode data; simulator scenarios; their suites>
- **Commits since the previous release touching them:** <count>
- **Note:** <the commits for Refreshed; the reason and issue for Deferred; why, for Not applicable; any P1 row left open, which blocks the release (releasing-§2.B15)>>

## Actions

<Numbered, or "None." Each action names the file and what would change. An action with no owner in
the addon's own tracking — a deviation ID or a review finding — says that it is new here.>
```

## Step 3 — Rule on the watch list

The runner writes everything below the table as well as the table itself: both watch-list tables from
its own `lizard` output, and a standing section per suite from the manifest. **Exactly one cell in the
file is yours** — the watch list's **Disposition** (`automated-tests-§4`, *the one boundary*). The
runner carries a disposition forward while its entry is unchanged and leaves it **blank** when the
entry is new, so this step is: read the blanks, and rule on each one.

Do not re-write a generated sentence. If one is wrong the fix is in the kit — `LibKa0s`, reaching this
repo on its next re-vendor — and a local correction is reverted silently by that re-vendor
(`testing-§1`). Through the standard's v2.38.0 this step said the prose below the table was the
reader's; it was, in ten of ten repositories, prose nobody could keep current, which is what the
boundary ended.

What the four generated sections carry, so you can tell a wrong one from an unfamiliar one:

### `## Test suite`

Case count and what it covers. The section says so when: the count has **not moved** across several
runs (a suite that stopped growing while the addon did is a coverage gap, and the table cannot show
it); a whole area is covered only by in-game smoke tests; or the count jumped and it is worth saying
why. Name the generated inventory (`test-cases.md`) as the authority.

### `## Lint`

Clean or not, over how many files, and **what the config excludes**. A `0/0` row means nothing
without knowing what was in scope — a `.luacheckrc` with a broad `exclude_files` can make an addon
permanently green over half its source, and that is invisible in the table.

### `## Perf`

The scenarios and what they pin. **Frame budgets** (performance-§13, from kit revision 78): when
`tests/perf.lua` prints `budget:` lines, read `manifest.json`'s `suites.perf.budgets` and the bundle's
*Frame budgets* table, and say how many checks ran, which went `OVER` and by what figure (a ceiling
breach is a deterministic regression; a wall-clock breach is judged against twice the budget, so it is
real on any machine), and the largest ms per window against its budget. An addon that draws a window and
printed no budget line has not measured performance-§13, and the write-up says so in those words rather
than reading the perf pass as covering it. Name the deterministic count each check holds (widgets,
frames, rows, binds, API calls); a check that passed on ms alone protects nothing in the client, since
the headless mocks understate a frame's cost, and the write-up says so (performance-§13). A breach
makes `perf` fail, which blocks the release (automated-tests-§3); it is never a commit gate. A permanent `skip` is a standing fact about the addon, not a
transient tooling gap, and it should read as one. Two reasons are sanctioned (automated-tests-§3),
and the write-up says **which**, because they mean different things:

- the addon ships **no** `tests/perf.lua` — the run is silent about runtime cost, and
  `performance-§9`'s zero-overhead evidence does not exist for this addon;
- the addon holds a recorded **performance-§12 no-combat-path exemption** — it brackets nothing by
  design, the reason is ratified in its `## Documented deviations` register, and the skip is cited
  to that row rather than left to read as an unmeasured addon.

### `## Complexity watch list`

Two tables, both with headers — a bare row of pipes with no header line does not render as a
table at all, it renders as literal pipes.

**Functions `lizard` warned on:**

```markdown
| Function | CCN | Location | Disposition |
|---|---|---|---|
| `name` | 21 | `path/File.lua` | **Peel next / Accepted — why / Already tracked as `<id>`** |
```

**At a release, the functions table reads "None." by construction** — the release gate is all four
suites plus **zero functions above CCN 15** (`automated-tests-§3`), so a bundle produced for a tag
that passed cannot have a warned function in it. A non-empty functions table in a release bundle means
the gate was not run or not honored, and that is the finding. Between releases the table is ordinary
and its dispositions are read normally.

A disposition is a decision with a shelf life, not a label that renews itself. An entry carried as
**Accepted** across **three consecutive release runs** is either fixed or converted into a tracked
deviation with an ID and an owner — after which the disposition reads *Already tracked as `<id>`*
and the argument is not re-had every release. A watch list where everything is accepted costs
maintenance and carries no signal, and one too long to read in a single pass is itself the finding:
that is a backlog, and a backlog needs scheduling (automated-tests-§4, performance-§10,
anti-pattern #53).

When reading these numbers, remember `lizard` counts every `and`/`or` short-circuit as a decision.
In Lua that means a run of `t.k = rec.k or D.k` defaulting lines scores high with no visible
branching at all, so a large CCN usually means *this function defaults or guards a lot of fields*
rather than *this function has tangled control flow* — and the two want different fixes
(performance-§10). What a refactor triggered by this list may and may not do is performance-§11.

**Files by `layout-§1` band** — the band is a **column**, not a heading, so any number of bands
renders uniformly and sorts together. Today's bands are `1000–1500 (on notice)` and `> 1500 (over
cap)`, but the standard may add or move one, and a column absorbs that without restructuring every
addon's record:

```markdown
| Band | File | LOC | Disposition |
|---|---|---|---|
| 1000–1500 (on notice) | `tests/test_x.lua` | 1256 | accepted — case count, not tangle |
| > 1500 (over cap) | `settings/Schema.lua` | 2893 | already tracked as `<id>` |
```

The band table counts what `layout-§1`'s cap **binds**: every authored `.lua` the repo tracks,
`tests/` included — which is why the example's first row is a suite file and is not a mistake.
`libs/`, `tests/_kit/` and **generated non-shipping data** are the carve-outs, so a committed
generated table is not a row here however long it is; if one appears, the runner is counting
something the cap does not reach.

Anything that **newly** crossed since the previous run arrives with an **empty** Disposition, which is
the file saying it is owed one. `None.` where a table would be empty — an empty watch list is a
**result**, not a reason to drop the heading.

The runner carries a still-true disposition forward rather than making you re-argue it, so a watch
list that reads differently every release means somebody has been editing the generated half.

## Step 4 — Normalize what you authored

The runner normalizes the bundle to whatever `.gitattributes` declares, but it does that **as its
last act** (`normalize_eol "$OUT"/* "$RESULTS"`). Everything Steps 2 and 3 write lands *after* that:
`ANALYSIS.md` does not yet exist when the runner sweeps the bundle, and the **Disposition** cells
you edit re-open a `RESULTS.md` the runner had already normalized. Both therefore arrive carrying
whatever terminator your editor used, and in a repo pinned `* text=auto eol=crlf` that is a bare LF
the `eol` suite fails on — a red gate caused by the record of a green run.

So, after the last edit of Steps 2 and 3 and **before** you commit:

```sh
git check-attr text eol -- docs/automated-tests/RESULTS.md <bundle>/ANALYSIS.md
```

and give each file the terminator that answers back. Content **MUST NOT** change — this is a
terminator fix and nothing else, so `git diff --stat` after it should show only the lines you
actually authored.

Do not fix this by editing the runner to sweep again: the runner has exited by the time these files
are written, and `tests/_kit/` is vendored — see the hard rules below.

## Step 5 — Release runs

A release run is `--release X.Y.Z`, which stamps the manifest with the version about to be released. For
an addon it is made in the pre-release run, **before** the version is bumped, and committed on its own
ahead of the pre-release record (`automated-tests-§6`, `releasing-§4`). In that run,
`/dev-copilot:wow-automated-tests release=X.Y.Z`:

1. **Tries first.** All four suites run without a bundle, so a red suite is found before anything is
   recorded. Every failure is reported, not the first: each failing case, function above CCN 15, blind
   file and crashed file is a question for the owner, and no bundle is written for them.
2. **Waits while the tree is about to change.** With an open question that would change files, or with no
   version, it stops after the trial.
3. **Records once.** With everything else committed, because the runner refuses `--release` on a dirty
   tree, it runs `--release X.Y.Z`, judges the release gate from the manifest (`automated-tests-§3`),
   writes `ANALYSIS.md` and the watch list, and commits the bundle, a refusing one included. A dual-client
   addon's Forever pass follows, as in Step 1.

The release run holds while only documents, or the version number itself, change after it
(`automated-tests-§6`). A Ka0s-owned library's is made by `/dev-copilot:bump-version` in its own order
(`releasing-§7`). Either way it:

- **MUST** carry an `ANALYSIS.md` (`automated-tests-§5`).
- **MUST** carry the `## Preview and simulation data` section in that `ANALYSIS.md` (preview-mode,
  *Kept current at every release*).
- **MUST** have its verdict reported to the user before they say yes to the release — a `red` or
  `amber` release run is a decision point, not a footnote.

## Step 6 — Report

Print, in chat:

- One line per suite: name — status — headline figure — **and the checkpoint, not the verdict alone**
  (automated-tests-§4). `lint` and `tests` gate **the run and the commit**; `perf` and `complexity`
  gate **neither**; the **tag** is gated on all four at pass plus zero functions above CCN 15,
  evaluated by the release command (automated-tests-§3) from this run's `manifest.json`, where a `skip` is **NOT
  EVALUATED** rather than a pass. A bare `(recorded, non-gating)` is the half-truth this replaces —
  it is true of the commit and false of the tag, and it is what teaches a reader that a complexity
  number never matters.
- The verdict, and the bundle path.
- Anything that newly crossed a threshold, with its disposition.
- `blindFiles`, and every blind file the run named, when it is above 0: complexity did not pass.
- `crashedFiles`, and every file named, when it is above 0: complexity did not pass.
- Any suite that was **skipped**, with what is missing and its install hint. Never let a skip pass
  silently: the whole point of recording skips is that they are visible.

## Hard rules

- **Never edit a frozen bundle.** A bundle is evidence (`automated-tests-§1`). If a reading was wrong,
  the *next* run's analysis says so; this one stands as what was believed at the time.
- **Never edit the vendored runner** (`tests/_kit/`). A kit problem is fixed in `LibKa0s` and
  re-vendored; a local patch is reverted silently by the next re-vendor.
- **Never make this run itself gate on perf or complexity**, and never report a run as failed because
  of them. They are measured and recorded (`automated-tests-§3`); a complexity warning count does not
  fail a run and must not be presented as one. The **release** is gated on all four plus zero CCN > 15,
  but that gate is judged from this run's `manifest.json` by the release command (automated-tests-§3) — never by
  the runner, whose exit code stays unchanged because the same script is the commit gate.
- **Never commit a bundle artifact on the wrong line terminator.** `ANALYSIS.md` and the
  `RESULTS.md` rows you author are written after the runner's own normalization pass and are not
  covered by it (Step 4). A repo whose `eol` suite is red because of its own test record is a
  self-inflicted gate failure.
- **Never hand-write a number into a bundle.** Everything in it came from a tool. A hand-edited record
  is worse than an absent one, because it reads as measured.
