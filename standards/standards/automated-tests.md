> Part of the **[Ka0s WoW Addon Standard](../STANDARDS.md)** — the split standard. Cross-references use the `filename-§N` form (see the index's section map).

## Automated test records

Four out-of-game suites answer four different questions about an addon — does it lint, does it pass,
what does it cost, where is it getting hard to change — and before this section each one recorded its
answer somewhere else, in a different shape, on a different schedule. `luacheck` and the harness left
no record at all beyond a transient console; the offline perf runner wrote into a store shared with
in-game captures; `lizard` wrote a single hand-curated markdown file. Nothing could answer *"what did
this addon look like on the day we shipped 1.4.2"* without three archaeology passes, and nothing could
answer *"which of these moved between two releases"* at all.

This section makes the **record** normative, not the tools. What runs is unchanged. Where the results
land, in what shape, and what may fail a run — that is what is specified here.

### 1. The bundle (MUST)

- **MUST** record every run under **`docs/automated-tests/<YYYYMMDD-HHMMSS>/`** — one directory per
  run, **frozen once written**, never edited afterwards (audit-review-history applies the same rule to
  audits and reviews, for the same reason: an amended record is no longer evidence).
- **MUST** stamp the directory in **local time**, not UTC. A record is read by the person who ran it,
  usually minutes later, and a folder name that disagrees with their clock costs a mental conversion
  on every glance. The manifest's `startedAt` carries an explicit UTC **offset** (`2026-08-04T17:03:11+05:30`),
  so the instant stays unambiguous once the record outlives the machine that produced it — local for
  reading, offset for arithmetic. Note that "local" is the *machine's* timezone: a host left on
  `Etc/UTC` stamps UTC and is behaving correctly, so a developer expecting their own wall clock sets
  the system timezone rather than the runner.
- **MUST** carry, per run, one file per suite that produced output, plus a machine-readable manifest:

  ```
  docs/automated-tests/
    README.md                     -- what this is and how to run it
    RESULTS.md                    -- the trend line; overwritten in place (§4)
    <YYYYMMDD-HHMMSS>/
      manifest.json               -- every suite's status and counts (§3)
      ANALYSIS.md                 -- the write-up (§5)
      lint.txt                    -- luacheck output
      tests.txt                   -- harness output
      test-cases.md               -- the generated inventory as it stood for this run
      perf.txt / perf.json        -- offline scenario output + its record
      complexity.txt              -- lizard output, measured over the sighted shadow (§3)
  ```

- **MUST** name suite files for the suite, not the tool, so a future tool swap does not rename the
  artifact and break every reader.
- **MUST NOT** prune. Bundles are cumulative; the collection keeps them all, because the question a
  record answers is asked long after the run and usually about a version nobody expected to revisit.
- The directory sits under `docs/`, which every `.pkgmeta` already ignores — adopting this needs **no**
  packaging change.

### 2. The runner is vendored, not per-addon (MUST)

- **MUST** run the suites through **`tests/_kit/run-automated-tests.sh`**, vendored whole-folder from
  `LibKa0s`'s `testkit/` exactly as the rest of the kit is (testing-§1, library-stack-§7). It is
  byte-identical in every addon and the existing vendoring gate enforces that; an addon-side copy is a
  fork nobody knows about, and the next re-vendor reverts it silently.
- **MUST NOT** edit the vendored copy, and **MUST NOT** re-implement the runner locally "just for this
  addon". A runner that differs per addon produces bundles that cannot be compared across the
  collection, which is most of what the bundle is for.
- **MUST** carry the `*.sh` carve-out that `line-endings-§3` already requires of this repo's
  `.gitattributes`:

  ```gitattributes
  *.sh text eol=lf
  ```

  The requirement is **unconditional** and belongs to `line-endings`, not to this section: it binds
  **both** repo kinds — the CRLF-pinned client-bound repos and the LF-pinned ones, where the line is
  redundant and mandatory anyway. Through v2.23.0 this bullet read *"carve shell scripts out of a
  CRLF-pinned repo"*, which presumed a pin no section stated and which a repo could satisfy by not
  pinning at all — one repo did exactly that, arriving at the carve-out with no rule above it.
  `line-endings-§1/§2` now state the rule, and this bullet restates the exception only as it bears on
  the vendored runner. The rationale is written once, at `line-endings-§3`, and is not repeated in
  normative voice here; the consequence for **this** section is that without the line the vendored
  runner is broken on **every** checkout rather than in one contributor's, failing identically for
  everyone — which reads as *"the script is wrong"* and sends the reader to the wrong repo.
- **MUST** satisfy the rest of `line-endings` too, since a `.gitattributes` holding this carve-out and
  no pin is explicitly **not** compliance (`line-endings-§1`).
- **MUST** end re-vendoring by setting the executable bit **in the git index**, not in the working
  tree:

  ```sh
  git update-index --chmod=+x tests/_kit/run-automated-tests.sh
  ```

  `cp` does not reliably carry the executable bit, and the mode that survives a **clone** is the one
  git recorded — `git ls-files -s` must report **`100755`**, not `100644`. **`chmod +x` is not
  sufficient and, in this collection, does nothing at all**, which is the trap: every repo here sits on
  a **WSL DrvFs** mount that reports *every* file as `rwxrwxrwx`, so `ls -l` shows the bit already set
  and a `chmod` appears to succeed; and every repo has **`core.fileMode=false`**, so git ignores the
  working tree's mode even when it does change. Both signals a reader would trust are therefore silent
  about the real state, and the instruction that used to close this bullet — `chmod +x …` — failed
  identically in **9 of 9 repos**, every one of them recording `100644` while every working tree
  claimed the file was executable.
- **MUST** assert the recorded mode mechanically rather than remembering it: the repo's
  **vendored-payload gate** — the consumer-side gate of testing-§11, or `tests/test_kitsync.lua` in the
  library repo — **MUST** assert that `run-automated-tests.sh` is recorded as `100755`. Nine identical
  failures against an explicit MUST is what a rule with no test looks like, and this is the one
  property of the payload that no amount of reading the working tree can confirm.

### 3. What gates, and what only records (MUST)

This is the section's load-bearing rule, and it is a deliberate refusal to do the obvious thing.

- **`lint`** (`luacheck .`) and **`tests`** (`lua tests/run.lua`) are **gating**. They answer
  *is it correct*, they are deterministic, and testing-§4 already makes them the green commit gate.
- **`perf`** (`lua tests/perf.lua`) and **`complexity`** (`lizard`, measured through the kit's
  sanitized shadow: *The complexity gate is sighted* below) are **recorded — they never fail a
  run and never gate a commit**. They answer *what does it cost* and *where is it getting hard to
  change* — questions whose answers are read, compared and argued with, not thresholded. At the
  **release** they do gate, and that is a separate checkpoint evaluated by a separate actor: see *The
  release gate* below.

**MUST NOT** fail a **run**, or block a **commit**, on a perf or complexity result. `performance-§9` and `performance-§10` already
say this for each tool separately, and the reason survives consolidation intact: a threshold that
fails a run teaches everyone to reach for `--no-verify`, after which the gate protects nothing and the
habit remains. Folding these two into a red/green battery because they now live beside two suites that
*are* gates would reverse both rules by accident, which is precisely the drift a consolidated record
makes easy. They contribute `amber` — a signal — never `red`.

**MUST** record a missing tool as a **skip**, with its reason, and **MUST NOT** record it as a pass or
a failure. An absent `luacheck`, `lizard` or Lua 5.1 means the suite did not run; it does not mean the
addon is clean and it does not mean the addon is broken. A green run that silently measured nothing is
worse than a red one, because it is believed.

**Exactly two `skipReason` values are sanctioned for `perf`**, and both describe *nothing to run* rather
than *nothing measured*: **(1)** the addon ships no `tests/perf.lua`; **(2)** the addon holds a recorded
**no-combat-path exemption** (performance-§12), which is why it ships no `tests/perf.lua`. The second is
the more informative of the two and **MUST** be recorded when it applies, naming `performance-§12`, so a
reader of the bundle can tell a ratified exemption from a suite somebody forgot to write. Neither
sanctions a silent skip: both are still written into the run's `skipReason` and both still surface in
the release notes.

Verdicts: **`red`** — a gating suite failed. **`amber`** — a gating suite was skipped, or `perf` failed
its own deterministic assertions. **`green`** — gating suites passed and nothing went unmeasured
without saying so.

#### The complexity gate is sighted (MUST)

`lizard` reads Lua through a reader that is not a Lua reader, and where it loses its place it drops
**the whole function** from its table without a word: the function is not listed, its CCN is never
compared with 15, and the run reports *"no function above CCN 15"* over code it never measured.
Measured with **`lizard` 1.24.0** on 2026-10-01, comparing each repo's `function` keyword tokens
(strings and comments stripped) with the functions `lizard` listed, about **1,600 functions went
unmeasured across the collection**, and **29** of them were above CCN 15 in six repos while every
one of those repos' records said *"None"* (WowAddonStandards#6). A guard against one cause in one
addon left it blind in eight files to the others. The blind spots, each measured against 1.24.0:

| Hazard | What `lizard` 1.24.0 does | A line that loses its function |
|---|---|---|
| `#`, the length operator | reads it as a C **preprocessor** line, which swallows the rest of the line, `end` included | `local function len(t) return #t end` |
| bare `it` | its Lua reader inherits a **Ruby-like** reader, and `it` enters that reader's RSpec state wherever it stands, field and method names included | `for _, it in ipairs(t) do`, `x.it`, `x:it()` |
| bare `class`, `module`, `begin` | open a Ruby block that wants an `end`, bare or after `:`, never after `.` | `{ class = "?" }`, `local module = m`, `x:begin()` |
| `unless` | opens a Ruby block wherever it stands, field names included | `{ unless = 1 }`, `u.unless` |
| a `while` or `for` header that **spans lines** before its `do` | opens one block for the line break and another for the `do`, so the function never closes | `while a` ⏎ `or b do` |
| a function literal in a `for`/`while` header's table, on one line or positional | is not listed. Inside a function its body folds into the enclosing function's CCN, so it is counted, but not as a function, and parity flags the file | `for _, p in ipairs({ function() end }) do` |
| a **keyed** function literal (`K = function … end`) in a `for`/`while` header's table constructor that **spans lines** | **raises** (`TypeError`) and aborts the run. Nothing after it is measured, at file scope or inside a function (a **crashed** run, below) | `for name, fn in pairs({` ⏎ `  A = function() f() end,` ⏎ `}) do g(name, fn) end` |

The last row is not a blind spot. The kit's sanitizer does not rewrite it, because renaming the
header keyword would drop the loop's own decision point and under-count the enclosing function, which
is the unsafe direction for a ceiling. The remedy for the last two rows is in the source: hoist the table to a
named local. Ka0s Premade Groups Filter Extension's `RegionTags.lua` was the measured instance,
hoisted in `10350bc`. What decides between those two rows is the **shape of the line**, not its scope.

None of these is a defect in the addon: `#t` and `{ class = ... }` are ordinary Lua, and rewriting
some 2,800 hazard lines across the collection to suit one tool's reader would be churn that the next
blind spot undoes. **The fix is in the measurement**, and it is the kit's (from **LibKa0s test-kit
revision 35, LibKa0s v1.66.0**):

- **MUST** measure complexity through the vendored runner's **sighted shadow**, never by running
  `lizard` over the tree directly. The runner copies every file the fixed invocation would read
  (performance-§10) through the kit's `lizard_sighted.lua` into a temporary directory — `#` becomes
  a space, the Ruby-reader words are renamed (`it_`, `class_`, …), `function a:b(x)` becomes
  `function a.b(self, x)` so a method is listed under its own name, and, from kit revision 83
  (`LibKa0s v1.148.0`), puts `_ ` before a `while` or `for` header that spans lines, which keeps its
  line numbers and its decision points, and strings, comments and every
  line break are copied byte for byte — and runs the same command there, so `complexity.txt`'s paths
  and line numbers are the real files'. The command a reader would run by hand,
  **`bash tests/_kit/run-automated-tests.sh --suite complexity`**, is the one every gate line, every
  playbook and every `CLAUDE.md` quotes (with `--no-bundle` to check without writing a record);
  the raw `lizard -l lua ...` line is the blind one.
- **MUST** treat a **function-count parity mismatch** as complexity **not passing**. The sanitizer
  is a heuristic and the next blind spot will not be on its list, so parity is what makes the shadow
  safe: the runner counts the `function` tokens in every shadow file and compares them with the
  `function_cnt` `lizard` reports for it, and a file where the two differ is a file whose functions
  went unmeasured. The run then records `suites.complexity.status` as **`fail`** and
  **`suites.complexity.blindFiles`** as the number of such files (0 on a sighted run), names them
  on the console and opens `RESULTS.md`'s watch list with **Not sighted — complexity did not pass**.
- **MUST** treat a run in which `lizard` **raised**, or was stopped by the kit's bound, as complexity
  **not passing**. This is what *complexity pass* already means, stated for the case that looked like
  one: a run that measured nothing reliable is not a pass. A crashed run is not a blind file:
  - **Blind:** `lizard` parsed the file and under-listed it. The remedy is a sanitizer rule or a hoist.
  - **Crashed:** `lizard` refused a file and measured nothing reliable.

  Function rows stream before the traceback, so a crashed run's `complexity.txt` can hold some `@`
  rows. They are partial and in walk order, not a measurement.

  From **LibKa0s test-kit revision 41 (LibKa0s v1.75.0)** the runner:
  1. keeps `lizard`'s stderr out of the footer parse, and accepts the footer only in its exact shape
     (a `Traceback` on stderr invalidates it even after a well-formed footer);
  2. records `suites.complexity.status` as **`fail`**;
  3. sets every CCN figure, the maximum included, to **0** in `manifest.json`, so no figure measured
     over part of the tree enters the trend (`RESULTS.md` and the console print them as
     `n/a (lizard raised)`);
  4. skips parity, which a crash would otherwise report as "blind in every file";
  5. before removing its shadow, retries each file singly with the same flags to **name** the file or
     files `lizard` raised on. The count goes in **`suites.complexity.crashedFiles`** (0 on a measured
     run; absent from a kit older than 41). The names go on the console and in `RESULTS.md`'s first
     watch-list line, **Not measured — lizard raised**.

  A bounded stop (timeout or memory cap) is the same `fail`, named as the bound, with no per-file
  retry. An exit of 1 with a valid footer and an empty stderr is **not** a crash: `lizard` 1.24.0
  exits 1 whenever it warns. Like a blind file, a crashed run is amber, never red: it blocks the
  release and never a commit.
- That `fail` is **amber, never red**, and it **MUST NOT** block a commit: everything above about
  perf and complexity holds unchanged. **At the release it blocks the way a `skip` does**, because a
  CCN claim over files `lizard` could not read is the same unmeasured claim as one where `lizard`
  never ran (*The release gate* below). The remedy is in the source, not the tool: a `blindFiles`
  above 0 names the files, and hoisting a function literal out of a `for ... in` header into a local
  is the usual one.
- **MUST** record the suite as a **skip**, never a raw run, when the shadow cannot be built (no Lua
  interpreter, no `lizard_sighted.lua` beside the runner, no `mktemp`): `lizard` alone is blind in
  Lua, and a raw run would be a pass that measured less than it says.
- **MUST** wire the kit's gate for the sanitizer, `{ name = "test_lizard_sighted", dir =
  "tests/_kit/" }`, in `tests/run.lua`, as every kit suite is declared (testing-§9); from kit
  revision 35 `Kit.assertSuiteInventory` fails the harness until it is wired.
- A repo whose vendored kit predates revision 35 cannot meet this section: its complexity record is
  **unsighted**, and the remedy is the re-vendor, never a local scanner. A per-addon hazard guard is
  a twelfth local copy of what is now a kit gate — the drift testing-§9 names — and one built for
  `#` alone is the one that left an addon blind in eight files to the rest (anti-patterns #92).
- **Every function the sighted suite newly reports above CCN 15 was there before**, unseen. It is
  not a regression to bisect; it is a release blocker to refactor (performance-§11) or rule on, and
  the first sighted run's watch-list entries are recorded as *newly measured*, not *newly crossed*.
  Method names change once, from `a` to `a.b`, and a carried disposition does not follow a renamed
  entry: re-rule it.
- `lizard` stays "any recent" (documentation-§7): parity, not a pinned version, is what notices a
  reader change. The blind spots above are named against 1.24.0 so a reader can reproduce them; a
  future version that loses a different construct shows up as a `blindFiles` count, not a quiet pass.

#### What a complexity warning means: CCN above 15, and nothing else (MUST)

`suites.complexity.warnings` counts **functions above CCN 15**, and no other `lizard` finding. From
LibKa0s test-kit revision 35 the runner passes `lizard` **`-L 1500`**, so its function-length
threshold is layout-§1's **1500-line file cap** rather than its default 1000. A function cannot be
longer than the file that holds it, so in any file the cap binds a length warning cannot fire, and
function length is governed by **layout-§1 alone** (its cap and its 1000–1500 on-notice band).
`lizard`'s default parameter threshold of 100 is not a count a Lua function reaches.

- **MUST NOT** read a length-only `lizard` warning as a complexity finding, or split a function to
  clear one. The first sighted run over `LibKa0s` listed two closures that wrap their whole file
  (`lib.__AttachIdList`, 1165 lines at CCN 1, and `lib.__AttachWidgets`, 1040 lines at CCN 6) and
  refused the `v1.66.0` release on them under the default threshold; both files sit inside the cap,
  so the finding duplicated layout-§1 and named nothing hard to change.
- **MUST NOT** re-tune `-L` (or add any other flag) per repo: the flag is the kit's, and
  performance-§10's *exact invocation* includes it.
- A kit older than revision 35 runs without `-L 1500`; it is already unsighted and owes the re-vendor
  (above), so a length warning on such a record is read the same way, as no complexity finding.

#### The release gate: all four, and it is not the commit gate (MUST)

Everything above is about **the run**, and about **commits**. A **release** is a different checkpoint
with a different failure mode, and there all four suites gate.

- **MUST NOT** cut a release — bump the version, roll `## Version History`, tag — unless the release run's
  `manifest.json` shows **all four** suites at `pass`, and `suites.complexity.warnings` at **0**.
  Concretely: `lint` pass (which already means **zero warnings and zero errors**, since `luacheck`
  exits non-zero on either), `tests` pass with zero failures, `perf` pass, and `complexity` pass with
  **no function above CCN 15** and **`blindFiles` at 0** — a sighted run, since a parity mismatch is
  itself a `fail` (*The complexity gate is sighted* above) — and a run on which `lizard` did not raise
  (`crashedFiles` at 0 where the field exists), since a crashed run is a `fail` too.
- **MUST** treat a **skip** as a gate that did **not pass**. A release claiming zero CCN > 15 on a run
  where `lizard` never executed is an unmeasured claim, and automated-tests-§3's own rule — a skip is
  never a pass — is what makes it one. The remedy is to install the tool and re-run, not to read the
  skip as clean. The one narrow exception is `perf` skipped because the addon **ships no
  `tests/perf.lua`**: nothing was there to run, which is a different fact from a scenario that failed
  or a tool that was missing, and it **MUST** be stated as such in the release notes. That exception
  covers both of §3's sanctioned `perf` skip reasons, including the **performance-§12 exemption** — an
  exempt addon's release notes name the exemption rather than the bare absence, because *"this addon
  brackets nothing and here is the ratified reason"* is the sentence a reader needs; the skip still
  **MUST** be said out loud either way.
- **MUST NOT** move this gate to commit time, and **MUST NOT** change the runner's exit code to
  implement it. `performance-§9`/`§10` and automated-tests-§3's `never gating` are retained **verbatim
  and deliberately**, and the runner stays exactly as specified — the same script is the commit gate
  (testing-§4), so a threshold added inside it would land on every commit. The release gate is
  evaluated by the **release command**, reading the manifest the run already writes. For an addon that is
  the pre-release run (v2.151.0): `/dev-copilot:wow-automated-tests release=X.Y.Z` judges the manifest,
  `/dev-copilot:wow-release-checklist` answers releasing-§2.B4 from it, and `/dev-copilot:bump-version`
  refuses without that ready result. For a Ka0s-owned library it stays `/dev-copilot:bump-version` itself
  (releasing-§7).

**Why this is consistent with the rule it appears to reverse.** The argument against thresholding perf
and complexity is an argument about **commit** gates specifically: a gate on every commit is routed
around with `--no-verify`, after which it protects nothing and the habit remains. A release has no
such escape hatch — it is infrequent, deliberate, already the moment the addon is looked at whole
(performance-§10), and the one point where an unmeasured claim becomes a claim made **to users**.
Between commits the numbers stay advisory and argued with, which is what keeps them honest; at the tag
they have to be true. Shipping a release with a known failing test or an unmeasured complexity number
is not a judgment call the release notes can absorb.

- **MUST** report **every** failed gate, not the first one. A release blocked for a lint error that
  turns out to also have four failing tests and a CCN 62 function has been stopped once and should be
  understood once — a gate that stops at the first failure produces three more rounds of the same
  interruption.
- **MUST NOT** bump, tag or push anything when a gate fails. A partial bump — the TOC moved, the tag
  not cut — is worse than a clean refusal, because the next run starts from a state nobody chose.

### 4. `RESULTS.md` — the trend line (MUST)

- **MUST** maintain **`docs/automated-tests/RESULTS.md`**: **one** file, **overwritten in place**,
  never dated and never a directory, carrying one row per run across **all four** suites.
- The **git history of that single path is the trend line**. This is the same rule `performance-§10`
  applied to the complexity report and the same reason: a dated pile scatters across files the one
  comparison the record exists to make. Consolidating the *evidence* into per-run bundles is only safe
  because this file keeps the *comparison* on one path.
- **MUST** carry, per row: the run stamp (linking its bundle), the addon version, the verdict, and
  each suite's headline figures — lint warnings/errors and files checked, tests
  **passed/skipped/total**, perf status, and for complexity **both totals and averages**: NLOC,
  functions, avg NLOC/function, avg CCN, max CCN and the warning count. An average without its total,
  or a total without its average, cannot be read across a change in size.
- The perf cell **MUST** carry the frame-budget count where the addon's `tests/perf.lua` prints budget lines (performance-§13, v2.136.0): from kit revision 78 (`LibKa0s v1.137.0`) the runner counts each `budget: <name> <kind> <ok|OVER>` line, writes `pass (budgets K/M)` in the cell and `suites.perf.budgets = { checked, over }` in `manifest.json`, and adds a *Frame budgets* table to the bundle's Perf section. A breach exits `tests/perf.lua` 1, so it reads as `perf` not passing, which automated-tests-§3's release gate refuses and no commit gate sees. A run that printed no budget line keeps revision 77's cell, which is right for an addon with no window and a finding for one that draws a window.
- The `tests` column **MUST** carry the **skipped** figure alongside passed and total, and **MUST NOT**
  fold a skip into either. A case that could not run — the sibling checkout a vendored-payload gate
  needs is absent, say (testing-§11) — is neither a pass nor a failure, and a trend line that reports
  `41/41` on a run where two cases never looked is claiming coverage that was not exercised. Same rule
  as this section's suite-level one, one level down: a skip is recorded as a skip, never as a pass.
- **MUST** distinguish a suite that was **not selected** from one that was **skipped**. A subset run
  whose row reads `0/0` for tests is indistinguishable from a full run that found no tests, and the
  trend line carries that forever. Not-selected and tool-absent are different facts about why a
  number is missing, and both are different from zero.
- **MUST** carry, per row, the **commit SHA** the run measured and whether the tree was **clean** at
  that SHA. A results row without its SHA is a claim about a tree nobody can identify: its figures can
  be read but not reproduced, not bisected, and not attributed to the change that moved them, and the
  trend line this file exists to be stops being a trend line, because two rows whose numbers differ no
  longer say what happened between them. On 2026-09-07 the newest bundle was behind the tree it was
  read against in **ten of ten** reviewed repositories, by margins that moved the very figures the row
  carries: `AbsorbTracker`'s newest row recorded 508 tests and 7997 NLOC against a tree running 547 and
  8903. Going stale between releases is expected — §6 makes the release the checkpoint that refreshes
  this file — but staleness is only legible *as* staleness once the row names the commit it measured.
  The short SHA and a clean/dirty mark are enough in the table; the full value goes in the manifest.
  **The two cells arrive with the kit revision that emits them**, and this **MUST** binds from each
  repo's first run on it: **LibKa0s test-kit revision 25 (LibKa0s v1.55.0)**. The vendored runner
  (`tests/_kit/run-automated-tests.sh`) fixes the header, and through revision 24 it emits no
  commit cells at all, so a repo whose vendored kit predates revision 25 owes the **re-vendor** and
  not a hand-typed column — both cells are generated, on the boundary stated below, and typing them
  by hand is the drift that boundary exists to prevent.
- **MUST NOT** record a run from a **dirty** tree without marking the row as such. A dirty tree is not
  a commit, so the SHA printed beside the figures names bytes that are not the bytes that were
  measured, and the run cannot be reproduced from its own record by anyone, including the person who
  made it. The collection paid for this at a **release**: `LibKa0s`'s v1.25.0 release bundle stamps its
  version against a sha whose tree cannot be checked out, and to every later reader it is
  indistinguishable from a reproducible run. Marked, a dirty row is still worth keeping — it is an
  experiment, honestly labeled. Unmarked, it is the one row in the file that cannot be checked.
- **MUST** record both facts in the run's **`manifest.json`** as well, as a `git` object carrying the
  full `sha`, the `branch` and a boolean `dirty`, on the same footing as the `gates` object below: the
  row is what a person reads, and the manifest is what the release command and every later tool parse.
- A row written before the runner emitted these cells **MUST NOT** be migrated to *clean*, and
  **MUST NOT** be reconstructed from git archaeology either. Widening the table
  carries every earlier row forward with both cells **unknown**, which is a third fact and not the
  first — unknown is what the record actually holds about those runs. It is the rule the two bullets
  above already apply to a missing figure: a skip is recorded as a skip and never as a pass, and
  not-selected is not zero. A runner that cannot widen the table says so and leaves the file alone,
  as the column-set bullet below already requires.
- **The generated lead-in MUST name the checkpoint for each suite, not merely the verdict.** The
  prose the runner writes above the table is not decoration — it is the sentence eight repos quote
  back — and *"perf and complexity never fail a run"* is true and, standing alone, misleading, because
  it reads as *"these two never gate anything"* while §3's release gate says otherwise. The emitted
  text **MUST** state, per suite:
  - **`lint`** and **`tests`** — gate the **run** and gate the **commit** (testing-§4);
  - **`perf`** and **`complexity`** — never fail a run and never block a commit; they are recorded;
  - the **tag** — gated on **all four** suites at `pass` plus **zero** functions above **CCN 15**
    (§3, *The release gate*), evaluated by the release command from the run's `manifest.json`, where a
    **`skip` is NOT EVALUATED rather than a pass**.
  A verdict without its checkpoint is the half-truth this bullet exists to end, and because the lead-in
  is **runner-generated**, one addon cannot fix its own copy — testing-§1 forbids editing the vendored
  kit. The fix lands in the kit and reaches every repo on its next re-vendor.
- The manifest **MUST** carry the same fact in machine-readable form: a **`gates`** object naming both
  checkpoints per suite rather than a bare `gating` boolean, which cannot express *"not at commit, yes
  at the tag"* and is what let the generated prose drift. The legacy boolean **MAY** be retained for
  one revision for readers that still key on it, and **MUST NOT** be the field a new reader consults.
- **MUST NOT** silently recreate the file when its column set has changed. Rewriting the header
  drops every previous row — the one thing a trend line must never do. A runner that cannot append
  says so and leaves the file alone.

**What is generated and what is authored — the one boundary.** Everything in `RESULTS.md` is the
runner's output: the header, the lead-in, every table row and every figure in it — the commit SHA and
the clean/dirty mark included, which the runner reads from git and nobody types — both watch-list
tables' entries, and the standing section for each suite. **The watch list's `Disposition` column is
the one authored cell in the file**, and nothing else in it is ever hand-edited (documentation-§3).

- The runner **MUST** carry a disposition forward verbatim while its entry is unchanged — the same
  function at the same location in the functions table, the same file in the same band in the band
  table — and **MUST** leave the cell **blank** where the entry is new. A blank disposition is the
  file telling its owner that something crossed and nobody has ruled on it yet. A runner that invents
  a disposition, or drops one that still applies, destroys the only judgment the file carries.
- The standing sections are **generated from the run's own `manifest.json`** and the rows already in
  the table, not written as an essay. Everything this section asks them to say is a fact the record
  already holds — a case count that has not moved across the last several runs, what the lint config
  excludes and over how many files, whether the addon ships a `tests/perf.lua` at all — and that is
  precisely what makes the requirement producible instead of decorative.
- An owner who disagrees with a generated sentence fixes the **runner**, never the file. testing-§1
  forbids editing the vendored kit, so the fix lands in `LibKa0s` and arrives on the next re-vendor;
  a local correction is silently reverted by that re-vendor and the record is stale again.

**The case this boundary was written for.** documentation-§3 called `RESULTS.md` "generated, never
hand-edited" while this section **MUST**'d a per-entry disposition and a standing section per suite —
narrative the vendored runner has never emitted. The result was not a compromise but a stall: nobody
could produce the file correctly, and the record went stale in **ten of ten** repositories.
`MultiMeters@a34854537e:docs/automated-tests/RESULTS.md:30` carried a hand-written watch list headed
*"Current as of `20260809-195454`"* reporting **"None. `lizard` reports 0 warnings"** at `:34`, while
the newest row of the table directly above it (`:23`, run `20260825-103437`) recorded **19**;
`LibKa0s@e1b9993109:docs/automated-tests/RESULTS.md:50` opened its test-suite section with **"499
cases"** against a suite that ran 764. Both are honest attempts at a rule that could not be satisfied. A rule that
mandates prose no tool produces, in a file no one is allowed to write, is not a rule — it is a stall,
and what it costs is the trend line the whole section exists to keep.

- **MUST** carry the current complexity **watch list** below the table, as **two tables with header
  rows**: warned functions (Function / CCN / Location / Disposition), and files by `layout-§1` band
  (**Band** / File / LOC / Disposition). **The rows are generated** from the run's own `lizard`
  output — an entry is there because a threshold was crossed on this run, never because somebody
  remembered it — and each carries a one-line disposition: *accepted and why*, *peel next*, or
  *already tracked as `<deviation-id>`*. The disposition is the authored half, on the boundary stated
  above: the runner carries it forward while its entry is unchanged and leaves it blank when the
  entry is new, so anything that **newly** crossed since the previous run arrives as an empty cell
  that names itself as owed. A watch list whose newly-crossed entries are still blank at the next
  release has performed the ritual and skipped the point.
- **A run that did not measure says so in the watch list's first line.** A parity mismatch opens it
  with **Not sighted — complexity did not pass** (§3); a run in which `lizard` raised opens it with
  **Not measured — lizard raised**, naming the crashed files, from kit revision 41. A crashed run's
  trend-row CCN cells read `n/a`, never a figure measured over part of the tree, and the watch list
  below the line is the last measured one, carried rather than regenerated.
- **MUST NOT** carry an entry as *accepted* indefinitely. A disposition is a decision with a shelf
  life (performance-§10): an entry accepted across **three consecutive release runs** is either fixed
  or converted into a tracked deviation with an ID and an owner, and the watch list then points at the
  tracker. Left alone, "accepted" is the disposition every entry drifts into, and a list where
  everything is accepted costs maintenance and carries no signal (anti-patterns #53).
- The band is a **column, not a heading**. Two bands exist today (1000–1500 on notice, over the 1500
  cap) and the standard may add or move one; a column absorbs that, whereas a heading per band makes
  every addon's record need restructuring when it changes. It also keeps a file that moved between
  bands on one line in the diff rather than two.
- **The band table is the generated observation; `layout-§1`'s cap census is the authored
  disposition, and the two MUST agree.** This table carries **both** bands, because both are
  measurements and the runner takes them on every run. The over-cap band is *also* the subject of the
  census `layout-§1` mandates in each repo's engineer-context hub, which records which of the three
  terminal states each breach sits in — a judgment no tool can make. Neither document replaces the
  other and neither may contradict it: an over-cap file in this table with no census row is the
  unremarked breach `layout-§1` refuses, and a census row for a file this table no longer reports
  over the cap is a decision about a file nobody has. For an over-cap entry this table's
  `Disposition` cell **points at** the census row rather than ruling a second time, which keeps one
  authored judgment on one path. The **1000–1500 band is dispositioned here and only here**, since
  `layout-§1` keeps no heading for it.
- **MUST** carry a short standing section for each of the **other three** suites as well — test
  suite, lint, perf — **generated from the same manifest** as the table, on the boundary stated
  above, so that the requirement has a producer rather than an aspiration. The complexity watch list
  existed first and it is easy to leave it the only prose, but a record whose only narrative is about
  complexity teaches the reader that the other three suites are just pass/fail lights. They are not: a suite count that has not moved in six
  releases, a lint config with a broad exclusion, and an addon with no perf scenarios at all are
  each worth a sentence that the table cannot carry.

### 5. `ANALYSIS.md` — the write-up (MUST at release, SHOULD otherwise)

- **MUST** write **`<bundle>/ANALYSIS.md`** for every **release** run, and **SHOULD** write one for any
  run whose verdict is not `green` or whose numbers moved.
- **MUST NOT** be backfilled into a bundle that was frozen without one. A bundle is evidence (§1),
  and writing today's reading into a directory stamped weeks ago fabricates a record that nobody can
  detect as fabricated a year later. The gap is closed **forward**: the next run in that repository
  writes its analysis and notes, once, how many earlier bundles carry none. Across the collection on
  2026-09-07 that was **35 of 93** bundles — most of them runs for which this section only ever asked
  the SHOULD, which is why the number is a note and not a backlog.
- **MUST** follow the uniform prompt in the root **`AUTOMATED_TESTS.md`** playbook, so every addon's
  write-up has the same shape and two addons' analyses can be read against each other.
- **MUST**, on a **release** run, carry a `## Preview and simulation data` section recording the
  release-time re-look at the test-mode data and simulator scenarios (preview-mode,
  *Kept current at every release*). The section is release-only: a non-release run omits it.
- **MUST** link each suite's artifact from the row that reports it, so a reader gets from a figure to
  the evidence in one click, and **MUST** report `complexity` with **totals and averages both** —
  every field of `lizard`'s footer, which `manifest.json` records. A total that rose because the addon
  grew is a different fact from an average that rose because it got denser, and only the second is a
  complexity signal; totals alone make a growing addon look like a degrading one every release, until
  nobody reads the row.
- **MUST** be evidence-backed against the bundle it sits in — a claim about a number cites the file in
  the same directory that carries it. The analysis is frozen with its evidence; if the reading was
  wrong, the *next* run's analysis says so, and this one stands as what was believed at the time.

### 6. The checkpoint: release, plus whenever it helps

- **MUST** produce a full four-suite bundle as part of **every release**, for the version about to be
  released, on the commit the release is cut from and **before** the bump (releasing-§4). The manifest
  records the version, so a release bundle identifies itself. The bundle is a commit of its own, ahead
  of the pre-release record and the bump, because the runner refuses `--release` on a dirty tree. (Through
  v2.150.0 it rode in the bump commit. A Ka0s-owned library keeps its own order, releasing-§7.)
- **MUST** hold until the tag. After the bundle's commit only documents may change (`docs/`, `README.md`,
  `CLAUDE.md`, `DEPENDENCIES.md`), and the bump **MAY** replace the old version number with the new one in
  other files and change nothing else in them. Any other change means a new battery (releasing-§2.B4).
  Suites read documents too, so the commit gate, lint and the harness, runs again at HEAD each time the
  checklist does, the last time after the bump.
- A battery that refused the release is committed as well, because a refusal is a record. One version can
  therefore have more than one release bundle: the last one before the bump commit is the release's, and
  together they are **one** release run for the shelf life of a watch-list disposition (performance-§10).
- **MUST NOT** gate commits on the full bundle. The green gate stays what testing-§4 defines — lint and
  the harness — and the fast path for that is `--suite lint --suite tests --no-bundle`, which writes
  nothing.
- **The release itself IS gated on all four**, on the bundle this checkpoint produces
  (automated-tests-§3, *The release gate*). The two checkpoints are deliberately different: commits are
  gated on the two deterministic suites, the tag is gated on all four plus zero CCN > 15.
- **MAY** run any subset at any time (`--suite complexity`, say, while deciding where to refactor).
  Subset runs are ordinary and expected; the record is cheap and the alternative is measuring without
  keeping the answer.

### 7. What this replaces

- **`docs/complexity.md` is retired.** Its content is the `complexity.txt` in each bundle; its
  trend-line role and its watch list are `RESULTS.md`'s (§4). An addon adopting this section deletes
  the file rather than leaving a second, staler copy of the same numbers — two reports of one
  measurement diverge, and the reader cannot tell which is current.
- **`docs/perf-analysis/` narrows to in-game captures only.** Offline scenario runs are produced by the
  runner and belong in the bundle with the rest of the run. In-game captures **cannot** be produced by
  a script — a human runs `/<slash> perf` in a live client and exports the record — so they keep the
  standing cumulative store `performance-§8` defines, and its `README.md` says plainly that it is the
  in-game half. A directory written only by hand and a directory written only by a script are
  different things and are not merged.
