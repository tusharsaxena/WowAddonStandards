# Standards Audit — Playbook

**Invoked by `/dev-copilot:wow-standards-audit`.** This is the step-by-step spec for auditing **one addon
repo** against the Ka0s WoW Addon Standard. It runs **inside the addon's own repository** and writes
its output there — this `WowAddonStandards` repo holds only the rules and this playbook, never an
addon's audit results.

The rules being audited against are canonical in
[`standards/STANDARDS.md`](standards/STANDARDS.md) (its section files and the `anti-patterns`
list). This playbook says *how to run the audit and where to put the results*; the standard says
*what to check*.

## What an audit is

A **read-only** compliance measurement: it snapshots the addon, measures it against the then-current
standard, catalogs every deviation with evidence, and produces a remediation **plan**. An audit
**never modifies addon code** — remediation is a separate, follow-up engagement that executes the
plan this audit writes: the owner accepts rows, by hand or in `/dev-copilot:wow-pre-release`'s one list,
and `/dev-copilot:wow-apply-fixes` makes them, one commit per row with the row's id opening the subject.
Each row therefore carries its rule's strength and its impact grade, which releasing-§2.B17 and W6 read.

Each run is a **frozen, point-in-time snapshot**. A new audit never edits an old one — it drops a new
dated folder beside it.

## Output structure

Everything lands under the audited addon's own repo, in a single dated folder under `docs/`:

```
<REPO_ROOT>/docs/audits/<YYYY-MM-DD>/
  01_CURRENT_STATE.md      -- snapshot of the addon against the standard (what it does today)
  02_DEVIATIONS.md         -- gap report: every deviation, each with a stable ID (see below)
  03_EVIDENCE.md           -- compliance evidence, file:line citations backing each finding
  04_TECHNICAL_DESIGN.md   -- remediation design (how to close the gaps)
  05_EXECUTION_PLAN.md     -- ordered remediation steps (what to change, in what order)
```

The folder is **flat** — one addon per repo, so there are no per-addon subfolders. `<YYYY-MM-DD>` is
the run date. **If a folder for today already exists, the new run goes to `<YYYY-MM-DD>-2/`** (then
`-3/`, and so on) — never write into, append to or overwrite a prior run (audit-review-history,
v2.127.0). Bundles already written under another suffix stay as written: they are frozen.

### Deviation IDs

Each deviation in `02_DEVIATIONS.md` gets a **stable ID** with a short per-addon prefix (2–3 letters
from the addon name, e.g. `AT-*` for Absorb Tracker, `CM-*` for Consumable Master). IDs are the
shared key between `02_DEVIATIONS.md` and the remediation plans (`04_TECHNICAL_DESIGN.md` /
`05_EXECUTION_PLAN.md`) — **keep them stable across runs**: a deviation that persists keeps its ID.
Assign the addon a prefix on its first audit and reuse it thereafter.

## Steps

1. **Resolve the standard.** Read the canonical rules from `standards/STANDARDS.md` in the
   `WowAddonStandards` repo (the addon's TOC `## X-Standard:` URL points here). Use the current
   version — note it (e.g. "audited against v1.0.0") in `01_CURRENT_STATE.md` so the run is reproducible.
   - **Switch rule sets on the repo's KIND, and there are THREE.** Resolve the kind first; it decides
     which rule set the whole run is graded against, and getting it wrong manufactures findings the
     standard never meant. Say in `01_CURRENT_STATE.md` which kind you resolved and which list you
     used. The kinds and their discriminator (`documentation-§8`):

     | Kind | Discriminator | Audit against |
     |---|---|---|
     | **Addon** | has a `.toc` | the addon rule set — every section |
     | **Ka0s-owned library repo** | no `.toc`, but ships a client-bound Lua payload addons vendor into `libs/` | **library-stack-§7's** applicability lists |
     | **Documentation-and-tooling repo** | no `.toc` **and** no vendored payload | **documentation-§8's** applicability lists |

     `standards/ADDONS.md` names which repos are which, in its three tables; it is the authority when
     the discriminator is ambiguous. **This used to say that a repo with no `.toc` IS a library repo,
     which was false** for `WowAddonStandards` and the plugin repo (then `wow-addon`, now
     `dev-copilot`) — both have no `.toc` and vendor nothing, and both were consequently graded
     against a rule set written for a Lua payload.

     Measuring a **library** against the addon sections is noise (`documentation-§1`'s player
     README, `documentation-§3`'s `docs/` trio **and its whole topic-detail tier model**,
     `toc-file`, `options-ui`, `slash-commands`, `preview-mode`, `launcher`, `savedvariables`,
     `packaging`). A library has no settings canvas, no in-game pipeline and no minimap button, so
     Tier 1's `settings-panel.md` and `data-flow.md` are not missing docs there — they are
     inapplicable. Measuring a **documentation-and-tooling repo** against either of the other two is
     worse: it has no Lua at all, so `lint`, `testing`, `performance` and `automated-tests` have no
     instance, and `documentation-§8` reduces `ARCHITECTURE.md` to five sections rather than ten.
     **Do not file a finding for an absent `docs/testing.md`, an absent test suite or a near-empty
     `DEPENDENCIES.md` in such a repo** — §8 grants each one, and re-filing it is the duplication
     that section exists to end.
2. **Create the run folder.** `<REPO_ROOT>/docs/audits/<today>/`. Never edit an existing run's folder.
3. **Snapshot current state** → `01_CURRENT_STATE.md`. Walk the addon section by section (layout,
   TOC, libraries, patterns, settings, slash, debug, tests, performance, packaging, **`.gitattributes`**
   (`line-endings` — record the pin verbatim, or record that the file is absent), the root doc set
   — `README.md`, the `CLAUDE.md` stub and `DEPENDENCIES.md` (documentation-§1/§2/§7) — and `docs/`)
   and record what it does now, citing files.
   - **The cheap README/`CLAUDE.md` checks belong in this walk**, because each is a one-line grep
     and each is invisible to every suite: the license, standard and tests badges are **links**, to the
     repo's `LICENSE`, the standards repo and `docs/automated-tests/RESULTS.md`, and the other badges are
     not (documentation-§1 #2; v2.151.0; a bare one is a Low deviation, and a link to a file the repo does
     not have is one too); the badge row is two lines split by a `<br>` line after
     the published-version badge, with one `![Interface](…)` badge per client (documentation-§1 #2); the README shows **no logo image** under its title or
     badge row — no `![…](media/logos/…)` line and no `<img>` (documentation-§1, anti-pattern #79); the
     README carries **no bundled-library inventory**
     — no `## Libraries` / `## Bundled libraries` / `## Libraries and credits` /
     `## Credits and libraries` heading and no library roll-call in the intro prose, with any
     surviving `## Credits` holding external credit only (documentation-§1, anti-pattern #58), and,
     reading root `CLAUDE.md`'s `LibKa0s icons:` line for which icon sets ship: where it ships a `gi:`
     icon (`all` included), a `## Credits` crediting Game-icons per documentation-§1 item 12 (the set's
     name, CC BY 3.0, <https://game-icons.net>, the shipped marks' authors, a modified-marks
     statement; missing is a **MUST** finding), each shipped MIT set (Open Iconic, Phosphor) named
     with author, license and link (missing is a **SHOULD** finding), and no credit line for a set
     the prune removed; the README carries **no font license or font credit text**, in `## Credits`
     or anywhere else (documentation-§1 item 12, v2.94.0, read `grep -inE 'font|OFL' README.md`; a
     Ka0s-owned library's root README is held to the same); the
     README carries **no numbered list** — `grep -nE '^[[:space:]]*[0-9]+[.)][[:space:]]' README.md`
     is empty outside a fenced code block, because CurseForge's description page does not render one
     and every list there is a `- ` bullet list (v2.72.0; a hit is a documentation-§1 **MUST**
     failure); the README's `## Usage` **names the skin verb** — `grep -n 'skin' README.md` finds the
     addon's real `/<slash> skin` inside the Usage section, in prose that says it opens the skin
     picker, and in no table row (documentation-§1 item 5, v2.100.0; missing in an addon that has
     adopted skins is a **MUST** failure); the README's `## Usage` is in **`###` feature
     sub-sections within its word budgets** (documentation-§1 item 5, v2.141.0): count the whole
     section with `sed -n '/^## Usage/,/^## /p' README.md | grep -v '^#' | wc -w` and each
     sub-section's body the same way, headings excluded (the closing configuration line counts
     toward the whole section only); then walk the shape against anti-pattern #148 and item 5,
     which are the full list. Each of these is a **MUST** finding: a whole section over 1500 words
     or a sub-section over 300; a Usage over about 300 words with no `###` heading; text between
     `## Usage` and the first `###`; a first sub-section that is not the first-run path; a
     catch-all, numbered, emoji or task-phrase heading; a table of contents; a table; and a missing
     closing configuration line. The fix is the plugin's README skill, `/dev-copilot:wow-readme`
     (`/dev-copilot:sync-docs` runs it); and
     the **LibKa0s provenance line is in root `CLAUDE.md`**, not `README.md` (documentation-§2 item 6,
     anti-pattern #59 — see the step-6 `diff -r` evidence).
   - **Look in the right place for the shared subsystems.** The debug console, the options toolkit,
     the slash dispatcher, the performance harness and the test framework are **not** the addon's
     code — they are `LibKa0s` modules (library-stack-§7). What the addon owns is a **descriptor**
     and a **degradation stub** per module, in its own setup file: `core/CoreSetup.lua`,
     `core/DebugLogSetup.lua`, `settings/OptionsSetup.lua`, the slash descriptor (in the addon's
     slash file), `core/PerfSetup.lua`, and `tests/_kit/` for the harness. Snapshot **those**, not a
     search for a hand-built console.
4. **Measure against every section + anti-pattern.** Go through each section of the standard and the
   `anti-patterns` list. For each MUST/SHOULD it fails or partially meets, record a deviation.
   Step 5's impact table governs every grade this step files; no check below hard-codes a grade
   that overrides it.
   - **Check the documentation shape against documentation-§3's tier model — it is a directory
     listing, so measure it rather than reading prose.** Seven checks, and all seven are mechanical:
     (a) **Tier 1 present**, under exactly those names — `scope.md`, `module-map.md`, `schema.md`,
     `settings-panel.md`, `data-flow.md`, `common-tasks.md`; a missing one is a MUST failure.
     (b) **Tier 2 accounted for** — for each of `slash-dispatch.md`, `midnight-quirks.md`, `forever-quirks.md`,
     `compat-layer.md`, `message-bus.md`, `profiles.md`, `debug.md`, `perf-analysis/README.md`,
     `known-limitations.md`, `taint.md`, `forever-probes.md` (v2.127.0: Clients includes Forever and
     a probe is unanswered; a sheet whose `Result:` line was filled by anyone but the owner is a
     MUST deviation), evaluate
     the trigger **against the code** (count `NS.COMMANDS`, count distinct messages, count the lines
     of the hub's Known Limitations and Taint Notes sections, count the shims
     a **present** compat family (`core/Compat.lua` plus any `core/Compat<Topic>.lua`) publishes, summed
     across the family with documentation-§3's own grep — it is a count now, not a
     judgment; an absent `core/Compat.lua` counts zero, and is itself a finding only if the addon makes a
     deprecated or version-variant call outside `LibKa0s`'s majors, per compat's applicability condition) and require either the doc or a *Not applicable* row carrying that trigger. The two quirks files are triggered by the roster's **Clients** value, not by the code (v2.117.0): `midnight-quirks.md` is required when Clients includes Retail (`Retail · Forever`, `Retail`, `Retail (port pending)`) and carries the Retail catalog, client-quirks; `forever-quirks.md` is required when Clients includes Forever (`Retail · Forever`, `Forever`) and carries the Forever catalog, forever-quirks. A dual-client addon carries both, a `Forever` addon `forever-quirks.md` alone (a `midnight-quirks.md` there is a retired name, documentation-§3, a MUST fix), and a Retail or port-pending addon `midnight-quirks.md` alone, with a *Not applicable* row for `forever-quirks.md`. For each file the addon owes, check that its vendored block is present, whole and stamped with the right catalog, that nothing inside its markers differs from the standard version the stamp names (a local edit is a MUST deviation, client-quirks-§1, forever-quirks-§1), and that the addon's own section does not restate a behavior the block carries and files each finding under the client it was measured on (a Forever measurement in `midnight-quirks.md`'s own section of a dual-client addon belongs in `forever-quirks.md`). An addon adopted before v2.117.0 owes this split on its next touch: grade a missing `forever-quirks.md` or a Forever-only `midnight-quirks.md` by step 5's table like any other missing or retired doc. An own-section entry that **contradicts** the block is filed against whichever side is wrong — the addon's doc, or the standard, by a note for the next harvest. In the same pass, a present-tense in-repo `path:line` citation or an undated hand count of the repo's own tree in any live doc is a SHOULD deviation (documentation-§6); report the count of each with the grep, not a per-site list.
     An absent doc whose trigger **has** fired is a MUST failure; an absent doc with a fired trigger
     *and* a "Not applicable" row is worse, because the row asserts something false — grade it above
     the bare omission.
     (c) **`## Documentation map` present in `docs/ARCHITECTURE.md`** and covering **every** `.md`
     under `docs/` in exactly one table, with no row pointing at a file that does not exist. The
     frozen and generated stores are **out of scope** and are named as directories once each rather
     than enumerated bundle by bundle. **Which stores those are is `documentation-§3`'s list, read
     from there rather than copied** — open it and exclude every directory it names before you count.
     The list is not restated here on purpose: it was centralized precisely because ten repos each
     keeping their own copy produced four different directory lists, and a playbook carrying one more
     copy would drift the same way and take every audit with it. Miss the re-vendor store alone and a repo
     files twenty-five to thirty-six unregistered `.md` files that are not findings. Orphans
     and dangling rows are both findings, and this is the check that makes them findable at all.
     The register has **four tables**, in order: Required, Conditional, **Verification and record**,
     Addon-specific (documentation-§3). The fourth is not optional and not a spare tier — it holds
     exactly `testing.md`, `smoke-tests.md`, `test-cases.md`, `performance.md`,
     `automated-tests/README.md` and `automated-tests/RESULTS.md`, six rows in every addon in every
     state, and `perf-analysis/README.md` is **not** among them: it carries a Tier 2 trigger, so it
     registers in `### Conditional` in both of its states. A hub with three tables is the finding;
     a hub whose extra table is this one, under this heading, is compliant, and a note justifying it
     against the old three-table MUST is what gets deleted. **One exception, and it runs both ways:
     `ARCHITECTURE.md`'s own row.** Registering the hub in its own map is a **MAY**, and an audit
     **MUST NOT** file its presence *or* its absence — the two failure modes the register exists to
     catch cannot exist for the file that carries the register, and the collection is split over a
     row that changes nothing (six addons carry it and five do not, as measured on 2026-10-07).
     (d) **Non-canonical filenames** — `data-model.md`, `saved-variables.md`, `pipeline.md`,
     `capture-pipeline.md`, `override-pipeline.md`, `settings-system.md`, `wow-quirks.md`,
     `slash-commands.md`, `debug-console.md` and the like are Tier 1/2 content under a per-repo name.
     File as **one rolled-up finding** naming each file and its canonical target, not one finding per
     file — the fix is a single `git mv` sweep and per-site enumeration only inflates the tally.
     (e) **Retired docs** — a surviving `file-index.md` or `conventions.md` (retired v2.23.0), a
     surviving `complexity.md` (retired v2.19.0), or a surviving **`docs/perf-runs/`** directory
     (retired v2.29.0). The store is `docs/perf-analysis/`, one frozen `<YYYYMMDD-HHMMSS>/` bundle
     per capture carrying `report.md`, `dump.json` and `ANALYSIS.md`; a directory still named
     `docs/perf-runs/`, and any flat `<YYYY-MM-DD>-ingame-<label>.json` record in it, is a deviation
     against **performance-§8**. File it **once** for the directory, naming the records it holds and
     that each still owes an `ANALYSIS.md` — not one finding per record, since the fix is a single
     migration.
     (f) **Hub shape** — a mandated `ARCHITECTURE.md` section past ~60 lines that has not spilled to
     its canonical topic doc, or a file past ~400 lines. Report the shape and the line count; do
     **not** argue the arithmetic, and do not file a 412-line hub whose sections have all spilled.
     The spill target is documentation-§3's, one per content section (Event Subscriptions to
     `data-flow.md`, Taint Notes to `taint.md`, Known Limitations to `known-limitations.md`, and the
     four older ones); Overview and the two registers never spill. A spilled Settings Schema keeps
     its naming obligations, now met in `docs/schema.md`: read the names there, and file a list
     split between the hub and `schema.md` rather than complete in one of them.
     (g) **The `docs/superpowers/` shape, once per pair** (documentation-§3, *The shape of
     `docs/superpowers/`*, v2.127.0). Read only the store files **newer than the previous audit's
     date** (the newest `docs/audits/<date>/` folder; every file when there is none): a spec not named
     `specs/<YYYY-MM-DD>-<topic>-design.md`, a plan not named `plans/<YYYY-MM-DD>-<topic>.md`, or a
     plan whose `<topic>` matches no spec, is a SHOULD deviation the **next** pair fixes. A pair an
     earlier audit already reported, or one older than that audit, is history and is not filed again,
     and the fix is **never** a rename: files in the store are not renamed.
   - **Check the line-ending policy by running the commands, not by reading the file
     (`line-endings`).** Five checks, all mechanical, and the last one is the one that fails in
     practice:

     ```sh
     # (a) present at the repo root
     test -f .gitattributes || echo "MISSING — line-endings-§1"

     # (b) the pin matches the repo's KIND. A repo with a .toc, or one shipping a client-bound
     #     libs/ payload, is client-bound and pins CRLF; a repo with neither pins LF. Step 1 resolved
     #     the repo's kind against those same two questions, so the discriminator is in hand --
     #     and a documentation-and-tooling repo is exactly the 'neither' case, pinning LF.
     #     (b) to (d) strip CR first: a client-bound repo's .gitattributes is itself CRLF, and a
     #     pattern ending in `$` never matches a line ending in `\r`, so a correct file would print
     #     nothing and read as missing.
     tr -d '\r' < .gitattributes | grep -n '^\* text=auto eol=\(crlf\|lf\)$'

     # (c) the shebang carve-outs, both mandatory in BOTH kinds (line-endings-§3)
     tr -d '\r' < .gitattributes | grep -nE '^\*\.(sh|py) text eol=lf$'

     # (d) binaries marked (line-endings-§4)
     tr -d '\r' < .gitattributes | grep -c ' binary$'

     # (e) does the WORKING TREE actually agree with the declared pin? ONE number.
     # the path arrives as "$1" (positional), never spliced into the script text
     git ls-files -z | xargs -0 -n1 sh -c '
       p=$1; set -- $(git check-attr text eol -- "$p" | sed "s/.*: //")
       [ "$1" = unset ] && exit                      # binary: git converts nothing here
       cr=$(tr -dc "\r" < "$p" | wc -c); lf=$(tr -dc "\n" < "$p" | wc -c)
       case "$2" in crlf) [ "$lf" -gt 0 ] && [ "$cr" -ne "$lf" ] && printf "%s\n" "$p";;
                    lf)   [ "$cr" -gt 0 ] && printf "%s\n" "$p";; esac' _ 2>/dev/null | wc -l
     ```

     A file carrying **only** the `*.sh` carve-out with no pin above it is **not** compliance — it is
     the near-miss `line-endings-§1` names explicitly, and it reads in review as a repo that has been
     handled. Compare the body against the canonical one for the repo's kind (`line-endings-§5`);
     that check is a diff, not a reading — and it is a diff over the **body**, because since v2.39.0
     a repo vendoring a binary no extension rule can reach **MAY** carry a `line-endings-§5 appendix`
     below it. Run the three lines §5 specifies: `diff` the first *n* lines against the canonical
     file (85 client-bound, 86 non-client), then read what is left. A repo whose vendored kit does not
     hold `*.webp binary` yet owes the body without it (84 and 85 lines), and that absence files
     nothing (`line-endings-§5`, *When a line joins the body*). Nothing, or a block whose first
     non-blank line is exactly `# --- line-endings-§5 appendix ---`, is **compliant** and files
     nothing — neither a §5 finding nor a register row, and a row written for one before the rule
     existed is retired by bringing the block into that shape. Anything else in the tail, or an entry
     spliced into the body where it reads best, is the finding: the second moves every line after it
     and turns a one-hunk diff into a file nobody can compare. **Report (e) as ONE rolled-up finding** — *"N tracked files
     disagree with the declared pin"* — carrying the command above so the number can be reproduced,
     and **never** enumerate the files: the fix is a single `git add --renormalize .` plus a
     re-checkout, and a per-file tally inflates the count for one action. A correct `.gitattributes`
     over an unrenormalized tree is the failure (e) exists to catch, and it was **measured in four of
     the eleven repos** when the check was last corrected (`line-endings-§1`), so (e) earns its place.
     Grade by impact per step 5 — config-and-hygiene, so **Low** or **Info** — while still naming the
     MUST it fails. **Expect this count to be far lower than a pre-v2.28.1 audit bundle reported for
     the same repo**: the old command counted every binary and every JSON file as a stray. A frozen
     bundle is never edited, so say so in the finding rather than letting the two numbers sit
     unexplained side by side. **And check that (e) has an owner in the repo**: `line-endings-§7`
     MUSTs the vendored gate in every repo that runs a suite, `tests/_kit/test_eol.lua` (LibKa0s test-kit revision 15), which asks
     this same question over the whole tracked set on every run of the suite. A repo whose kit
     predates 15 has no gate and (e) is the audit's alone, and so does a suite-less
     documentation-and-tooling repo, which §7 scopes out of the gate; a repo that has the gate, reports green
     and still fails (e) here is a **gate** finding, not a file finding, and it outranks the strays
     it missed.
   - **Check the package ignore list by listing the repo's dot-entries, not by reading `.pkgmeta`
     (`packaging`).** Three mechanical checks. (b) is the one auditors skip; (c) is the one the
     playbook itself could not see until v2.63.0, so no bundle has ever reported it:

     ```sh
     # A root dot-directory git does not track -- no `git ls-files` entry under it, and nothing
     # under it that a .gitignore (its own, a nested one, or the repo's) leaves visible -- owes no
     # line (packaging, v2.124.0, widened to its reason in v2.127.0). Ask git, never `[ -d ]`.
     untracked_ignored() {
       [ -z "$(git ls-files -- "$1" | head -1)" ] \
         && [ -z "$(git ls-files --others --exclude-standard -- "$1" | head -1)" ]
     }

     # (a) the named dev-only entries are ignored. CLAUDE.md and DEPENDENCIES.md are unconditional
     #     (v2.127.0: the root docs that are not for players). FOUR entries are conditional --
     #     `tools`, `media/screenshots`, `.claude` and `.superpowers`: the ignore is owed only by a
     #     repo that HAS the folder (and, for the two dot-directories, tracks it).
     entries=".luacheckrc .pkgmeta .gitignore .gitattributes docs tests _dev CLAUDE.md DEPENDENCIES.md"
     [ -d tools ] && entries="$entries tools"
     [ -d media/screenshots ] && entries="$entries media/screenshots"
     for e in .claude .superpowers; do
       [ -e "$e" ] && ! untracked_ignored "$e" && entries="$entries $e"
     done
     for e in $entries; do
       grep -q "^  - $e\b" .pkgmeta || echo "NOT IGNORED — $e"
     done

     # (b) EVERY root dot-entry present in the repo is accounted for. The enumeration in (a) goes
     #     stale the moment a new tool writes a new dot-directory; this one cannot. An untracked,
     #     git-ignored dot-directory is skipped -- unless tracked.
     for e in .[!.]*; do
       [ -e "$e" ] || continue
       [ "$e" = .git ] && continue
       [ -d "$e" ] && untracked_ignored "$e" && continue
       grep -q "^  - $e\b" .pkgmeta || echo "UNACCOUNTED — $e"
     done

     # (c) the mirror of (a)'s gate: `tools` ignored while the folder is absent. (a) drops it the
     #     moment `[ -d ]` fails, so the false line its own comment warns about is the one case
     #     neither (a) nor (b) can reach. Since v2.127.0 a `.claude` or `.superpowers` line for a
     #     directory absent from disk is NOT a false claim (packaging), so (c) reads `tools` alone.
     for e in tools; do
       [ -d "$e" ] && continue
       grep -q "^  - $e\b" .pkgmeta && echo "FALSE CLAIM — $e ignored, no such directory"
     done
     ```

     `.git` is the one entry the packager never sees and never needs a row; everything else that (b)
     prints is either an ignore-list line the repo owes or a justification comment beside it. File
     **one** finding carrying the full list rather than one per entry — the fix is a handful of
     lines in a single file. The consequence is player-facing and concrete: a multi-file agent
     tooling directory inside the packaged AddOn, which is what (b) was added for after five addons
     shipped one and prose alone had already failed to stop it.

     (a)'s two unconditional doc lines (v2.127.0) fire, at that version, in the three addons
     scaffolded from the template before it named them — Ka0s Search Master, Ka0s Character Ledger
     and Ka0s TradeCraft; grade a miss by step 5's table (a player-facing download carrying an
     agent brief and a toolchain contract) inside the same single finding.

     (c) costs nothing at package time — an ignore line for an absent path never changes a
     downloaded byte — which is exactly why no build ever contradicts it and why it survives. What
     it costs is a reader, who cannot tell a forward declaration from a mistake, and two audits have
     now filed this gap from opposite directions: one for omitting a present directory, one for
     naming an absent one. Grade it **Info**, roll it into the same single packaging finding as (a)
     and (b), and quote the line. At v2.63.0 it fires in **two** of the eleven addons and prints
     **three** lines — one repo names `.claude` alone, the other names both `.claude` and
     `.superpowers` — so a run that prints nothing here is the expected result in the other nine
     rather than a check that failed to run. A **commented-out** line is not a hit and must not be
     read as one: `#   - tools` is an absent entry carrying its own explanation, which is the shape
     `packaging`'s template teaches. The v2.63.0 counts above predate v2.127.0, which took `.claude`
     and `.superpowers` out of (c).
   - **Check where an authored generator lives (`layout-§1`, v2.61.0).** A generator **this repo authors** and commits — a `.py`, a `.sh`, or a Lua script that writes a tracked file rather than being loaded — **MUST** sit under `tools/`, **MUST NOT** appear in the TOC or any test load list, and **MUST** be `.pkgmeta`-ignored; in a Ka0s-owned library repo with no `.pkgmeta` (library-stack-§7) read that last condition as *excluded from the vendored payload* and check the payload instead. Find the candidates rather than trusting the folder to be complete — `git ls-files '*.py' '*.sh'` plus any tracked Lua outside the load lists — because the failure mode this check exists for is a generator sitting beside the data it writes, which is where one naturally ends up and is exactly what the rule now forbids. **Then classify each hit before filing any of them, because most hits are not findings.** Drop anything under `libs/` or `tests/_kit/`: those arrive by whole-folder copy and are not authored here (`layout-§1`'s first carve-out), and the vendored test runner alone would otherwise return a hit in every repo that vendors the kit. Then drop anything that is not a **generator** — a git hook and a wrapper script write no tracked file at all, and a test runner writes only a dated *record* of a run under `docs/automated-tests/` — nothing resolves against it and a re-run adds a bundle rather than rewriting one. The rule binds the program that produces committed **content**, not every script in the tree. What is left is the candidate set, and it is normally empty. File the placement as the finding; the generated **output** is not moved and is still governed by §1's generated-data carve-out on its own three conditions. The one instance known at ratification, Pretty Chat's splitter, named in the v2.61.0 changelog as owing the move, has since moved to `tools/split_globalstrings.py` and is compliant; no known instance stands. A new one is filed as an ordinary `layout-§1` finding, not as a ratified deviation, until the repo either moves it or registers a row. The non-Lua generator's three habits (fail loudly and non-zero, write beside a source file rather than over it, name the interpreter in `DEPENDENCIES.md`) are a **SHOULD** — grade a miss accordingly and never as a MUST.
   - **Check `Bindings.xml` if the addon has one (`layout-§1`, `toc-file-§4`, v2.80.0).** It **MUST** be named exactly `Bindings.xml` and sit at the addon root beside the TOC; it **MUST NOT** appear in the TOC (`grep -n 'Bindings' *.toc` returns nothing) or in `.pkgmeta`'s `ignore:` list; and its `<Binding>` elements **MUST** carry no Lua beyond what the client requires (a `CLICK` binding, on a secure or a plain named button, carries none), with the `BINDING_HEADER_*` / `BINDING_NAME_*` labels assigned in a module. A key-binding file anywhere else is never read by the client and is filed as a defect, not a layout choice. Any other loose file at the root remains a `layout-§1` finding as before.
   - **Check the over-cap census and the gate that reads it (`layout-§1`).** The cap is not audited
     by counting lines any more — counting was what let four repos in one cycle each answer the
     scope question differently. Read the **census** instead: the engineer-context hub carries a
     heading named exactly `Files over the 1500-line cap`, one row per over-cap authored file naming
     the path, the line count and which of the three terminal states it sits in. An **absent
     heading** is the MUST failure, and it is the one to file first, because a clean repo owes the
     heading with "Nothing is over the cap today" — an empty census is a result and an absent one is
     indistinguishable from a census nobody wrote. Then reconcile it against the tree in both
     directions, which is the same assertion the kit's gate makes:
     `git ls-files '*.lua' | grep -v -e '^libs/' -e '^tests/_kit/' | xargs wc -l` — **and then
     subtract the repo's declared generated-data exemptions, because that pipeline subtracts only the
     vendored carve-out and `layout-§1` has two.** Run as written it returns a 23,842-line generated
     dump that §1 exempts at its generator rather than at its output, and filing that as an over-cap
     breach is a **MUST** failure reported against a repo doing exactly what the rule says. Take the
     exemptions from what the repo **declares** — a census row dispositioned as exempt, and the
     carve-out the gate is handed through its opts table — never from a guess at a path, because the
     carve-out turns on three conditions (generated rather than authored, loaded by nothing, excluded
     from the package) that no filename states. A file **claimed** exempt with any of the three untrue
     is itself the finding, and it is the one to file instead. What survives both subtractions is the
     authored over-cap set, and it is that set the census is reconciled against in both directions:
     every file in it appears in the census, every census row names a path that still exists and is
     still over the cap, and every over-cap row carries a terminal state. A row whose breach has gone
     is a decision about a file nobody has; file it. An exempt file is **not** in the set and owes no
     terminal state; where a repo records one in the census anyway, the exempt disposition is a
     record, not a breach, and **MUST NOT** be read as a missing terminal state.
     Last, check the gate itself is **wired**:
     `tests/_kit/test_layout_cap.lua`, declared by path in the suite list
     (`{ name = "test_layout_cap", dir = "tests/_kit/" }`), not a hand-written local copy of it —
     five repos wrote their own at 232, 221, 209, 380 and 206 lines, no two byte-identical, and a
     repo carrying both its own and the kit's declaration is the shadowing `testing-§9` forbids. The
     kit's gate lands **from LibKa0s test-kit revision 25 (LibKa0s v1.55.0)**; a repo whose vendored
     kit predates that revision owes the re-vendor, not a hand-written suite, and the missing wiring
     is not yet a finding against it.
   - **Check every re-vendor commit has its bundle (`audit-review-history`).** Mechanical, and it is
     a comparison of two listings rather than a judgment. **Both listings come from the payload, not
     from a name** — the commit subject is not mandated to carry the tag and a grandfathered
     bare-dated bundle folder does not carry it either, so a check that reads either as a tag source
     both misses re-vendors and invents unrecorded ones:

     ```sh
     horizon=$(ls -1 docs/revendor | sort | head -1 | cut -c1-10)   # the store's first bundle

     # tags vendored — read off the payload at each commit that touched libs/LibKa0s/ or tests/_kit/
     git log --since="$horizon 00:00" --format=%H -- libs/LibKa0s tests/_kit | while read -r c; do
       git show "$c:CLAUDE.md" 2>/dev/null |
         grep -oE 'Bundles \[LibKa0s\]\([^)]*\) v[0-9]+\.[0-9]+\.[0-9]+' |
         grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+' | head -1
     done | sort -uV > /tmp/vendored.txt

     # tags recorded — a span folder (two tags in its name) records every tag on its 01_DELTA.md
     # line 1; a single-tag folder records its name's tag; a bare-dated folder, its line 1's last tag
     for b in docs/revendor/*/; do
       n=$(basename "$b" | grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+' | wc -l)
       if [ "$n" -ge 2 ]; then
         head -1 "$b/01_DELTA.md" | grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+'
       else
         t=$(basename "$b" | grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+' | head -1)
         [ -n "$t" ] || t=$(head -1 "$b/01_DELTA.md" | grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+' | tail -1)
         [ -n "$t" ] && echo "$t"
       fi
     done | sort -uV > /tmp/recorded.txt

     grep -vxF -f /tmp/recorded.txt /tmp/vendored.txt               # vendored, in scope, unrecorded
     ```

     **The trigger is the commit that touches `libs/LibKa0s/` or `tests/_kit/`.** `versioning-git`
     makes the re-vendor commit a **MUST** and its standing alone only a **SHOULD**, so a folded
     re-vendor — the shape the bulk sweeps actually took, and the shape this convention lapsed
     under — is compliant and must still be found. `git log -- libs/LibKa0s tests/_kit` finds it; a
     `grep` over subjects does not. **And
     the tag comes from root `CLAUDE.md`'s `Bundles [LibKa0s](…) vX.Y.Z` provenance line at that
     commit** (documentation-§2 item 6, library-stack-§7), which rolls in the same commit as the copy.
     Measured across the ten stores on disk on 2026-09-22, every in-scope commit resolved a tag this
     way and none was lost to a subject that named no version.

     **On the recorded side, read a bare-dated bundle's tag out of the bundle.** `audit-review-history`
     grandfathers the bare-dated folders rather than renaming them, and most stores hold some (as
     measured on 2026-10-07, twenty-eight of 225 bundles, across ten of the eleven stores). Each names its tag
     in the first line of its `01_DELTA.md`; a check that compared raw folder names would file every
     one of them as an unrecorded tag — a finding against nearly every repo for records that exist, in the
     very repos the no-rename rule promised not to disturb. Never file one without opening the
     bundle. **A consolidated span bundle** (`docs/revendor/<YYYY-MM-DD>-v<A>-v<B>/`, defined in
     `audit-review-history`) names two tags in its folder and every tag it covers on line 1 of its
     `01_DELTA.md` — `Delta: LibKa0s v<A> -> v<B> (span: v<A> v<...> v<B>)` — so the loop reads
     every tag on that line, never the folder's first tag alone; the single-tag and bare-dated
     branches are unchanged.

     **The `--since` bound is `"$horizon 00:00"`, never the bare date.** Git fills a bare date's time
     of day from the clock, so `--since="2026-09-12"` run at 15:00 means *since 15:00 that day* and
     silently drops the re-vendor commits made on the horizon's own morning — the day the store
     opened, which is exactly the day a re-vendor is most likely to have happened. **And the log
     walks `tests/_kit` beside `libs/LibKa0s`**: a kit-only re-vendor rolls the provenance line too,
     and a walk over the library folder alone misses it and misreads the next bundle's base.

     **Scope it to commits at or after the repo's oldest bundle** — re-vendor commits older than the
     store predate the convention and a check that files them reports a number nobody can act on;
     a repo with no store yet is measured from its next re-vendor. A tag vendored with no bundle
     naming it and no `## Documented deviations` row saying why is a finding, graded by step 5 like
     every other: an unrecorded re-vendor is doc-only, so **Low**, and the entry names the
     `audit-review-history` MUST it fails. File it as
     **one** rolled-up finding carrying the commands and the count, never a per-tag enumeration:
     the convention lapsed collection-wide at once, nine stores stopping at LibKa0s v1.34.0 against
     a library at v1.54.2 and nineteen to thirty-one unrecorded tags apiece, so the honest remediation
     is one consolidated bundle naming the span it covers rather than a folder per tag recording
     deliberation that never happened.
   - **Check every bus message name is a constant, and check its casing (`architecture-§4`,
     `naming-cheatsheet`).** Two greps, both mechanical:
     `grep -rnE '(Send|Register)Message\("Ka0s_' --include='*.lua' . | grep -v -e '/libs/' -e '/tests/_kit/'`
     returns the literals typed at call sites, and every hit outside the one file that declares the
     constants is a MUST failure — the reason is that a misspelled literal is not an error anywhere,
     so a publisher's typo is a message nobody receives and a subscriber's is a subscription that
     never fires, with nothing red to say so. Then
     `grep -rnoE '"Ka0s_[A-Za-z]+_[A-Za-z0-9_]+"' --include='*.lua' . | grep -v -e '/libs/' -e '/tests/_kit/'`
     and read the `<Event>` tail: **PascalCase** is the MUST and a SCREAMING_SNAKE tail is the
     finding, which is the constant's key casing leaking into the wire string. A module-scoped
     exported constant is a **compliant** home for a message that module owns, so do not file one as
     a missing table; what is filed is a literal at a call site. An addon that publishes no `Ka0s_`
     message at all is outside the rule — record *Not applicable* and file nothing.
   - **Check the event-registration block survives one retired name (`events-frames-taint-§1`).**
     Modern retail **raises** on a name the client does not know rather than ignoring it, so a bare
     loop over a name list turns one retired event into a silently deaf addon: the throw aborts the
     loop and every registration after it goes unbound, with no visible error unless the player has
     script errors switched on. Find the registration sites and read the shape. Registration
     isolated per event through one `pcall`ed helper is the MUST — from LibKa0s v1.56.0 that helper
     is `LibKa0s-Core-1.0`'s `SafeRegisterEvent` family, with the host's Core stub carrying one-rung
     `pcall` bodies, so a host on v1.56.0 or later that keeps a private loop is the finding; a recorded list of rejected names,
     reachable by the player through the reserved `debug` verb or the debug console, is the second
     MUST, because a deaf event nobody can see is the same silence one layer down. A bare loop with
     neither is the finding. `C_EventUtils.IsEventValid` in front of the `pcall` is the SHOULD and
     never a substitute for it — grade its absence accordingly, and grade its presence **alone** as
     the MUST failure it is.
   - **Check every Blizzard hook names a function the UI source still has (`events-frames-taint-§9`,
     v2.101.0).** Code only, `libs/` and `tests/_kit/` excluded:
     `grep -rnE 'hooksecurefunc|HookScript' --include='*.lua' . | grep -v -e '/libs/' -e '/tests/_kit/'`.
     For each hit, look the hooked function (or the frame and script) up in
     <https://github.com/Gethe/wow-ui-source> on the `live` branch, or in a
     `/console exportInterfaceFiles code` export of the addon's interface version, and cite what you
     found as `wow-ui-source@<sha>:path:line` in `03_EVIDENCE.md`. A hook on a function absent there
     is the finding, graded by what it breaks (`hooksecurefunc` on a missing global raises at load).
     Never confirm a symbol from memory. An existing doc that cites no pin is not a finding: the
     section commenced with v2.101.0 and owes no retrofit.
   - **Check no hook drives a Blizzard handler that writes Blizzard state (`events-frames-taint-§10`,
     anti-pattern #131, v2.124.0).** In the bodies the previous check found, and in the addon's own
     click handlers and timers, list every call to a Blizzard global function (a `Blizzard_*` or
     FrameXML name, typically `*_OnClick`, `*_Hide`, `*_Show`, `*_Update`). For each, read the callee
     in the UI source at the addon's interface version and file the call when it writes a Blizzard
     frame's fields or a Blizzard table, citing the written field `wow-ui-source@<sha>:path:line`. A
     deferred call is still the finding. A getter that writes nothing is not.
   - **Check chat the addon sends as the player (`events-frames-taint-§11`, v2.127.0).** Grep the
     addon's own Lua for `SendChatMessage`, `C_ChatInfo.SendChatMessage` and `macrotext`; no hit is
     the expected result in most addons and files nothing. For each sender, check every clause of
     §11 in turn: one Compat seam called inside `pcall`; sends only on a player's act (an opt-in
     automatic send is not one and waits for a click, v2.128.0); no `SAY`,
     `YELL` or `CHANNEL` from a timer; a 255-byte limit that refuses rather than truncates; the
     chat lockdown and restriction state answered out loud (a gate on `InChatMessagingLockdown`
     meets it); no message built from a value that can be secret, while it can be; print instead of
     send under test mode and the simulator; and the suite's conformance cases. A secure-macro
     sender meets the seam, player-act and hardware-event clauses by construction, says so in a
     comment, and is checked on the rest. File one finding per sender naming the clauses it fails.
   - **Check the TOC's position annotations (`toc-file-§5`).** At every position in the listing
     (`# Core`, `# Defaults`, `# Modules`, `# Settings` and any other group), every line whose
     position is **load-bearing** under toc-file-§5's positional test — (a) a file-scope read of
     something a file **in the same `#` section** (or one the section order does not pin) published,
     or (b) a row appended to a **TOC-ordered table** whose order matters, such as a handler on a
     **shared event** — **MUST** carry a comment at the line naming what resolves, or the table and
     what must come first. Read every listed file for file-scope reads and for appends to ordered
     tables (the `modules/` and `settings/` files as much as the seam files and `core/Constants.lua`)
     to establish which positions actually are load-bearing rather than trusting the comments to be
     complete; a `modules/` or `settings/` line whose only load-time reads are of `core/` members is
     conventional, not load-bearing, and is not a MUST row; an unannotated or `Conventional`-labeled
     (b) position **is** one; an
     unannotated load-bearing line is the MUST failure, and a load-bearing line annotated only as
     *"order matters"* without naming what resolves is the same failure in weaker form. A TOC that
     annotates its load-bearing lines but never marks a **conventional** position fails the SHOULD,
     not the MUST — grade it accordingly. Do **not** file the within-`core/` sequence itself as a
     deviation: dependency-correct order with its load-bearing positions declared is compliant,
     whatever the sequence (`layout-§1`).
   - **Check every path a TOC comment names (`toc-file-§5`, v2.125.0).** Where the addon vendors
     test-kit revision 68 (`LibKa0s v1.123.0`)+, `tests/run.lua` declares
     `{ name = "test_toc_paths", dir = "tests/_kit/" }` and the suite is green; a missing
     declaration or a red suite is the finding. On an older kit, read each comment line of the
     root `.toc` for a `core\`, `modules\` or `settings\` path and confirm it with
     `git ls-files`; a stale one there is a re-vendor item, not a finding.
   - **`## IconTexture` MUST name the addon's own logo (`toc-file-§1`, `layout-§4`).** Read the
     field. An **absent** field is a finding against **`toc-file-§1`'s MUST** — the field is required
     and there is nothing there to point anywhere. A field that is **present and points at the wrong
     thing** — a **Blizzard icon path** (`Interface\Icons\…`) or a **numeric file id** — is
     **anti-pattern #82**, which is about where the field points and so has no instance when the
     field is absent. Then check the file the path names actually exists at
     `media/logos/<addon>.logo.128.tga` and is the right artifact, because the wrong one draws
     nothing and raises nothing: `file media/logos/*.tga` is **not** evidence here — read the TGA
     header instead (byte 2 is the image type, **2** = uncompressed and **10** = RLE; bytes 12-13
     and 14-15 are width and height, both **128**; byte 16 is the bit depth, **32**). An RLE or
     non-128 file at the right path is the same finding in its subtler form. The **landing-page**
     logo is a different, larger file in the same folder and is **not** a finding for being neither
     128 nor uncompressed (`options-ui-§5`).
   - **Read the addon's Clients value first, and apply the check set for it (`clients`, v2.103.0).**
     `standards/ADDONS.md`'s **Clients** column is the single source of truth for what the addon ships
     today; read the row before anything below that touches the TOC, detection, a feature or a seed list,
     and never infer the value from the code. Then apply the checks the table under that column defines:
     - **`Retail · Forever`:** the TOC carries `## Interface: <retail>, <forever>` and no load-gating line
       (`toc-file-§3`); no `WOW_PROJECT_*` read and no interface-number comparison outside
       `LibKa0s-Compat-1.0` (`grep -rnE 'WOW_PROJECT_|GetBuildInfo' --include='*.lua' .`, `libs/` and
       `tests/_kit/` excluded; the one exception is the compat-family file (`core/Compat*.lua`) carrying
       the library-absent stub for `IsForever()`, `IsRetail()` and `ClientKey()`, clients-§3, v2.128.0;
       anti-patterns #113, #114, #117); every per-client feature carries a `clients`
       declaration or a `Compat.ForClient` gate at registration and none is registered and then hidden
       (`clients-§4`, #115) and `docs/ARCHITECTURE.md` carries the per-client feature table (or
       `docs/module-map.md` does, where *Module Map* has spilled, documentation-§3); seed lists are
       two lists picked once through `ClientKey()` (`clients-§5`, #116); the suite is green under both kit
       profiles (`KA0S_KIT_CLIENT`, `clients-§6`) and `docs/smoke-tests.md` covers both clients; the README
       H1's `(Retail and Forever)`, `[wow]` badges (Retail and Forever, one each) and supported-clients line name both (`documentation-§1`).
     - **`Retail`:** one number plus exactly `## AllowLoadGameType: standard` and
       `## ExcludeLoadGameType: camelot` (`toc-file-§3`); no Forever branch, seed list or `forever` token;
       the reason it is Retail-only recorded in the README and `docs/ARCHITECTURE.md` (`clients-§2`).
     - **`Forever`:** `## Interface: 16001` plus exactly `## AllowLoadGameType: camelot` and
       `## ExcludeLoadGameType: standard` (`toc-file-§3`, `clients-§9`); no Retail branch (`IsRetail()`,
       `ClientKey() == "retail"`), no Retail seed list and no `clients = { "retail" }` declaration; the
       suite green under `KA0S_KIT_CLIENT=forever` and the smoke file covering Forever plus the
       not-listed-on-Retail check (`clients-§6`); the README H1's `(Forever)`, `[wow]` badge and supported-clients
       line name Forever alone (`documentation-§1`); the reason it is Forever-only recorded in the README and
       `docs/ARCHITECTURE.md` (`clients-§2`).
     - **`Retail (port pending)`:** one number and **no** load-gating line. Do **not** flag the missing
       dual-client shapes. **Do** flag a new Retail-only feature added with no `clients = { "retail" }`
       declaration (`clients-§8`).
     A row that disagrees with the TOC (a dual-client TOC on a pending row, a gate on a pending row) is a
     finding against `clients-§2`; say which of the two to correct from the code's shipped state.
     Under any value, an addon that ships a seed list derives or re-validates each list against its own
     client's DB2 (`clients-§10`, a SHOULD, v2.111.0): look for a dated bundle under `docs/` naming a
     pinned build of that client's product (`wow` or `wowf`) and the rulings applied, or a line in
     `docs/ARCHITECTURE.md` saying how the list is maintained instead; having neither is the SHOULD
     failure only. A Forever list derived by filtering the Retail one is still `clients-§5`'s MUST (#116).
     A contract that names ForeverDB as evidence (`clients-§10`, v2.121.0) does so for the `forever` flavor
     only and for server-side facts only, pins one tag per run, and its bundles carry no ForeverDB rows: a
     `raw/` of ForeverDB files, a dump or a fixture copied from the install is a MUST finding (#129).
     An addon whose feature reads an external data addon (`clients-§11`, v2.121.0): `grep -rnE
     '_G\.ForeverDB|_G\[.ForeverDB.\]|(^|[^-A-Za-z0-9_"])ForeverDB *(\.[A-Za-z_]|\[)|LoadAddOn\(.ForeverDB'
     --include='*.lua' --exclude-dir=libs --exclude-dir=tests .` finds nothing (the addon's code reads no
     `ForeverDB` global and loads it nowhere; its `LibKa0s-ForeverDB-1.0` lookups, a user-facing string
     naming ForeverDB and the suite's `mock_foreverdb` setup are all allowed hits of a plain `ForeverDB`
     grep), and the TOC names it in `## OptionalDeps`; it is never in `## Dependencies` or `.pkgmeta`'s
     `required-dependencies` (an `optional-dependencies` entry is a MAY); no lookup runs from a file load,
     `OnInitialize`, `OnEnable` or a login event; the feature is declared `clients = { "forever" }` (or
     gated by `Compat.ForClient`) and says in its row or tooltip that it needs ForeverDB; the suite
     covers it on the kit's `mock_foreverdb` presets and proves it absent under the Retail profile; and
     `docs/performance.md` records the data addon's size and its load moment. Any miss is a MUST finding
     (#130; a copied row, #129). A `Forever` roster row is the exception for two of those (v2.122.0):
     its TOC gate (`clients-§9`) is the registration gate, so no `clients = { "forever" }` declaration
     and no Retail-profile absence case are owed, and their absence is not a finding. **From the addon's
     re-vendor of `LibKa0s v1.137.0` (v2.136.0, `performance-§14`)** the moment is the library
     scheduler's: grep `ScheduleLoad` and confirm one call at `OnEnable` stating the host's wish (idle by
     default, the `full` moment from the host's own setting), and that every hover, key, tooltip or
     window-open path that reaches a lookup checks `IsLoaded()` first and asks `RequestLoad` instead of
     loading in its own frame; a host's own combat deferral or `PLAYER_REGEN_ENABLED` retry for the load
     is deleted. An addon still on an older tag is graded against the first-use rule.
   - **Frame budgets, large loads and search boxes (v2.136.0, from the addon's re-vendor of `LibKa0s
     v1.137.0`; `performance-§13`, `performance-§14`, standalone-windows, *Search boxes clear with the
     library's mark*).** List every window the addon draws and every transition in it (a top or side
     tab, a sub-view, a fold, a filter or sort repaint, a history step), and every stepped build. For
     each, find its scenario in `tests/perf.lua` made through `tests/_kit/perf_budget.lua` (`B:open`,
     `B:repaint`, `B:transition`, `B:stepped`) with ceilings, and run the file through the bounded
     runner: a missing scenario, a breach (`budget: ... OVER`, exit 1), a hand-written wall-clock
     assertion, a budget restated as the addon's own constant, or a wider `spec.budget` with no
     `## Documented deviations` row is a MUST finding (#137). Read each window's open path for a build
     that does not fit run in one frame instead of through `LibKa0s-Stepper-1.0`, and for an empty
     view or a hand-rolled "Loading..." note where `W.LoadingState` belongs (#137). The open timer
     (`D:OpenTimer`) and the diagnostics `timing` section are SHOULDs. For large data, confirm
     `DEPENDENCIES.md`'s runtime section has a `Large data` row per large dependency or `Large data:
     none`, the diagnostics report shows each large load's time and memory, every build over loaded
     data is stepped and never in the load's frame, and `{ name = "test_foreverdb_loads", dir =
     "tests/_kit/" }` is in `tests/run.lua` (or a register row declines it); a miss is #138. For each
     search box in a window or HUD display, confirm it is `lib.SearchBox` with its clear mark
     (`box.clear`), that no button or link of the addon's own only empties it (a whole-view reset is
     not one), and that settings-page boxes pass `panel = true`; a miss is #139. Budgets are measured
     offline; the in-game `[TIMING]` lines are the owner's smoke, never yours to mark.
     Folded in before the release (`performance-§13`, `performance-§14`): the same scenarios are owed
     for each settings page of the addon's own building (a host-built list, maker or custom widget) on
     its first draw and tab switch, for each report verb that can pass
     `REPORT_SYNC_LINES` or walks SavedVariables, and for each test or sim mode start; each check holds
     at least one deterministic count beyond bytes (widgets, frames, rows, binds, API calls), and a
     check on ms alone is #137. An addon holding the performance-§12 exemption, or a register row
     against the performance-§1 wiring, still owes its window scenarios (#137). Read the handlers of
     `PLAYER_LOGIN`, `PLAYER_ENTERING_WORLD` and `PLAYER_REGEN_ENABLED`, and `OnEnable`, for a build
     no player action asked for (a surface built ahead of its show, a showroom or sample painted, an
     apply-all, a deferred load replayed) that does not go through `Stepper.WhenIdle` or a later frame
     (#137; a load there, #138). List the timers armed at login that walk or rewrite SavedVariables (a
     prune, a backfill, a migration sweep) and confirm each is combat-gated; one that is not is #138.
     The kit's `test_foreverdb_loads.lua` (kit revision 78) reads only `*LoadAddOn` calls, so grep each
     tracked `.lua` outside `libs/` and `tests/` for `LoadFull`, `Available(`, `RequestLoad`,
     `LoadAddOn` and every ForeverDB data call (`ItemSources`, `Search*`, `Vendor*` and the rest) not
     behind `IsLoaded()`, and read each caller's frame by hand: a call into the library's load functions or a
     host wrapper of them from a hover, key, tooltip, open, login or regen frame is #138, and a
     legitimate load at login with no record (an allowlist row, or a `docs/performance.md` line where
     the kit cannot see it yet) is #138 too. A search box with an addon timer behind `onChange` as well
     as the box's own debounce is a SHOULD finding (standalone-windows, *Typing is debounced by the
     box*).
   - **Save boxes (v2.154.0, from the addon's re-vendor of `LibKa0s v1.151.0`; standalone-windows,
     *Typed text is saved on Enter or Save, and the box shows whether it is*; `options-ui-§36`,
     anti-pattern #151).** List every one-line text box the addon builds: grep its own `.lua` for
     `"EditBox"`, `InputBoxTemplate`, `OnEditFocusLost`, `OnEnterPressed` and `SaveBox`. Set aside the
     kinds the part exempts, naming which. For each box left, confirm it is `W.SaveBox`, a row drawn by
     the library's maker or an `O.SaveBox`; that nothing stores or wipes on focus lost, hide or refresh;
     that a box showing more than one subject binds a key naming the subject; that the profile handler
     calls `O.DropSaveDrafts()` on a change, a copy and a reset (a text row with no path, or a path that
     does not name its instance, and no `draftKey` is a SHOULD finding); that no separate Add
     button sits beside an add box; and that its headless cases and smoke row exist. A hand-rolled box
     with a `## Documented deviations` row is compliant. A miss is a MUST finding (#151); on an older
     tag it is a re-vendor item.
   - **`X-Curse-Project-ID` on an unpublished addon is not a deviation (`toc-file-§1`).** If the
     field is absent and the TOC carries a comment in its position saying the addon is not published
     yet, that is **compliant** — record it as such and file nothing. A placeholder, invented, or
     borrowed id **is** a finding, and a serious one: the packager uploads to whatever project the
     id names. An absence with no comment is the SHOULD failure only.
   - **Read the deviation register before filing anything.** `docs/ARCHITECTURE.md`'s
     `## Documented deviations` is the **single** home of a ratified decision (documentation-§3), and
     `audit-review-history` binds this run **three** times, and the first two point in opposite
     directions on purpose. A gap matching a register row is recorded as **accepted, citing that
     row's rule and Decided date** — never re-filed as an open MUST failure, or the same ratified
     decline returns every cycle. Any row whose **cited rule the standard has since changed** is
     reported, so the register cannot quietly accumulate entries for behavior the standard now
     mandates. And **every row's re-check trigger is evaluated against the tree in front of you, and
     every evidence id the row cites is resolved** — the audit deviation id to a bundle under
     `docs/audits/`, the review finding id to one under `docs/reviews/`, the issue number to this
     repo's own issue store. A trigger that has **already fired** ended the deviation on the day it
     came true and the row is now asserting a live deviation that is not one; an id that resolves to
     nothing reads as evidence and leads to none. Both are as mechanical as the rule check above, and
     they catch the case it cannot: a row whose rule still exists, still says what the row claims,
     and stopped being true months ago. A reasoning trail in a issue-audit issue or an
     earlier bundle is not a substitute: a deviation with no register row is not ratified, and a
     `state:will-not-do` issue with no row is itself a finding.
   - **`docs/pending/LEDGER.md` is retired and its presence is a finding.** The durable store of
     issue-audit decisions is **GitHub issues on this addon's own repo**, status carried as a
     `state:done` / `state:will-not-do` (closed) / `state:triaged` / `state:untriaged` (open)
     **label**, alongside a `severity:` label — `audit-review-history`. A surviving `LEDGER.md`, or a
     `docs/pending/` directory holding one, is reported with the deferrals it still holds, since
     those are the rows that owe an open `state:triaged` issue; `done` and `wont-do` rows are
     terminal and migrate nowhere. Read issues with the **`gh` CLI subcommands**
     (`gh issue list --json number,title,state,labels` and a `--label` filter) — **never**
     `gh api graphql`. **A surviving `[status]` title prefix is its own finding** (anti-pattern #62):
     the labels are the store and the prefix is a stale second copy of it. An issue carrying no
     `state:` label at all is the ordinary stray the write commands repair, not a deviation.
   - **Consuming the library is the compliant state; hand-rolling is the deviation.** An addon that
     builds `NS.DebugLog`, `NS.Helpers`, its dispatcher or its harness from a LibKa0s descriptor is
     **compliant** and **MUST NOT** be flagged for "not implementing" what those sections describe —
     the sections describe behavior the library supplies. The deviation to raise is the opposite one:
     an addon carrying its own console window, widget makers/flow engine, dispatcher/parser or test
     framework, or a locally patched `libs/LibKa0s/` copy, is **anti-pattern #47**. **Not** #47,
     from v2.64.0 and until a later version of this standard makes adopting them a requirement
     (library-stack-§7): a host's own spell ladder, secret guard, bus stand-down record or schema
     seam, the shapes `LibKa0s-Compat-1.0`, `LibKa0s-Bus-1.0` and `LibKa0s-Schema-1.0` carry from
     `LibKa0s v1.55.0`. Nor, from v2.86.0, is a host's own LibCustomGlow-1.0 start/stop code or its
     own simulator in an addon that has not adopted `LibKa0s-Glow-1.0` or `LibKa0s-Sim-1.0` (shipped
     from `LibKa0s v1.75.0` and required of none, library-stack-§7): a non-adopter is not a finding.
     An addon that **has** adopted `Glow` but keeps a host start/stop table beside it, or has adopted
     `Sim` and keeps a parallel host simulator, is #47; so is a hand-built `SearchBox`, `TestStrip`
     or itemString bonus walk in an addon on `LibKa0s v1.75.0`+. A simulator first shipped on
     `LibKa0s v1.75.0` or later and not on `LibKa0s-Sim-1.0`, or an adopted `Sim` beside a private
     session, seam, timeline or step panel, is #47 (preview-mode, *The in-game simulator*). Nor is a library-absent stub of a
     shape options-ui-§1 names (the check below). Vendoring only part of the library — some files of a multi-file major, or a dependent
     module without `Core.lua` — is **anti-pattern #48**.
   - **Check the vendoring is whole.** `libs/LibKa0s/` is the library repo's whole ship folder and
     the TOC lists its packaged `libs\LibKa0s\LibKa0s.xml` once, in `# Libraries` after Ace3
     (toc-file-§4/§5). A TOC listing individual `LibKa0s` `.lua` files, or a folder missing files the
     ship folder has, is a deviation even when the addon currently works — the majors it does not use
     today are not the ones that will break. The two exceptions are `media/icons/` and
     `media/sounds/`, which hold the addon's declared subsets (next checks), and from
     `LibKa0s v1.138.0` a third, the WoW Forever data files (the Forever check below).
   - **Check the Forever data opt-in matches its declaration** (library-stack-§7, *The Forever data
     opt-in*; anti-pattern #95; v2.137.0, from the addon's re-vendor of `LibKa0s v1.138.0`). Read the `LibKa0s forever:`
     line under the sounds line, or under the icons line where there is none — **no line means
     `no`** — and the tag's `LibKa0s/LibKa0sForever.xml`. With `yes`, every file it lists and the XML
     itself are in `libs/LibKa0s/`, byte-identical, and the TOC lists
     `libs\LibKa0s\LibKa0sForever.xml` on the line directly after `libs\LibKa0s\LibKa0s.xml`. With
     `no` or no line, none of them is present and the TOC does not list it. Then grep the addon's own
     code for `LibKa0s-ForeverDB-1.0` and `LibKa0s-Recipes-1.0`
     (`grep -rnE 'LibKa0s-(ForeverDB|Recipes)-1\.0' --include='*.lua' . | grep -v '/libs/' | grep -v '/tests/_kit/'`):
     a hit under `no` is #95, because the reader silently gets `nil`; `yes` with no hit is dead
     weight, a SHOULD finding (the section's **SHOULD NOT**). A file or TOC line that does not match the declaration is #95 too. `yes` in a
     Retail-only addon (clients) is a **MUST** finding (the section's **MUST NOT**). A
     malformed line, a second line, or a line out of position is a **MUST** finding naming it
     (testing-§11). Below the tag the files still load through `LibKa0s.xml`, and there is nothing to
     grade.
   - **Check the sound subset matches its declaration** (library-stack-§7, *The sound subset*;
     anti-pattern #95). Read the `LibKa0s sounds:` line directly under the `LibKa0s icons:` line —
     **no line means `none`** — and list `libs/LibKa0s/media/sounds/` recursively. The files present
     **MUST** be exactly every file of each declared pack (`callout/<voice>/`, its license and credits
     files included), and nothing at all for `none` or no line. Where the addon adopts
     `LibKa0s-Callout-1.0` and offers a bundled voice, its declaration names that pack.
   - **Check the icon subset matches its declaration** (library-stack-§7, *The icon subset*;
     anti-pattern #95). Read the `LibKa0s icons:` line under root `CLAUDE.md`'s `Bundles` line and
     list `libs/LibKa0s/media/icons/` recursively. The files present **MUST** be exactly the declared
     icons plus the attribution files of each set that has one (`LICENSE-open-iconic.txt`;
     `phosphor/LICENSE-phosphor.txt`; `game-icons/LICENSE-game-icons.txt` and
     `game-icons/AUTHORS.txt`). Then grep the addon's own source for every icon name it passes
     `NS.Icon` / `Media.Icon`, add the icons the library draws on its behalf at the bundled tag
     (`close`, `copy`, `clear` for an addon wiring the debug console with its `addonName`; `info` for
     an `Options` id list with no `helpIcon`), and cite `file:line` for any name drawn but not
     declared. The declaration includes the library-drawn names the addon's wired surfaces use
     (`close, copy, clear` with the debug console; `info` with an id list without `helpIcon`), plus
     every name the host itself passes to a library widget (for example a `TestStrip` mark); the
     library-drawn set is closed at those four (library-stack-§7, *The library-drawn set is closed*),
     so a library-drawn name outside it is an upstream finding against the library, not the addon.
     An `all` declaration **MUST** name a player-facing chooser that exists: cite the file
     that offers the player the catalog, or record `all` without one as #95. A repo with **no** line
     is pre-adoption while it vendors a tag before the declaration-aware gate: record it as a
     re-vendor item, not a deviation; from that gate's tag on, the missing line is #95.
   - **Check no stub mirrors a removed `__` member** (library-stack-§7, *A documented-internal `__`
     member with no consumer is not contract*). A library-absent stub that still mirrors a `__` member
     the bundled tag removed (from `LibKa0s v1.75.0`, `O.__releaseChrome`; from `LibKa0s v1.84.0`,
     `lib.__PatchLSM30Border`) is a finding, cited `file:line`: the member is dead and the stub line
     is removed at re-vendor. So is a consumer call to a removed member, which raises. A consumer call
     to a documented, live `__` member (`__MediaWidgetType`, `__IsCombatLocked`, `__AttachCompose`,
     `__panels`) is **not** a finding: those remain contract.
   - **Check the shared media is used, not duplicated** (library-stack-§8, layout-§3). The face and
     the textures under `libs/LibKa0s/media/` are present in **every** addon whether or not it wires
     `LibKa0s-Media-1.0`, and every catalog icon is one declaration away — which makes both halves of
     this check mechanical:
     - **A private copy is a deviation** (anti-pattern #63). List the addon's own `media/` tree: a
       `fonts/` or `textures/` entry that also exists under `libs/LibKa0s/media/`, or an `icons/`
       entry the library's catalog (`MediaIcons.lua`, `Media.lua`) names, is a second copy, and the
       monospace face is the usual one because it predates the library payload. What legitimately
       remains is the logo and the screenshots.
     - **A one-off mark where the catalog has one is the commoner deviation.** Grep the addon's own
       source for `SetText` on a control (`"X"`, `"\226\156\150"`, `"Copy"`, `"Clear"`), for
       `SetAtlas`, and for texture paths under `Interface\` that are not the shared payload; cross
       them against the module's `ICONS` catalog. Cite `file:line` and name the catalog entry that
       should have been used.
     - **Check the seam exists and is fed the folder name.** `core/MediaSetup.lua` (or wherever the
       addon wires it) passes the addon's own first vararg, loads **before** any file resolving a
       shipped path at load time, and makes one `RegisterLSM` call. A value that merely *happens* to
       equal the folder name — a frame-name prefix, a hand-typed constant, the DebugLog descriptor's
       `name` field — is a deviation even where it currently produces the right string.
     - **Check the console was told.** The `LibKa0s-DebugLog-1.0` descriptor carries `addonName`
       (debug-logging-§13). A console whose copy and clear draw marks while its close draws `×` is
       anti-pattern #64 in the wrapper beneath it, not a host defect — check the vendored payload's
       version before writing it up against the addon.
     - **Run the close-button grep. This is a MUST and it is mechanical:**

       ```sh
       grep -rn 'MakeCloseButton(' --include='*.lua' . | grep -v '/libs/' | grep -v '/tests/'
       ```

       Every line must be either the **one** wrapper definition in the addon's `LibKa0s-Core-1.0`
       setup file (`NS.MakeCloseButton = function(parent, onClick) return lib.MakeCloseButton(parent,
       onClick, addonName) end`), its degraded twin, a **call to that wrapper**, or — under a decline
       ratified in the register — the **one host factory** and calls to it. Anything else is
       a deviation: a direct `lib.MakeCloseButton(...)`, a `Core.MakeCloseButton(...)`, or — the
       measured shape — `NS.DebugLog.MakeCloseButton(frame, api.Hide)` inside a perf-panel decoration
       hook, which reaches the same three-argument function and supplies no name
       (standalone-windows, debug-logging-§12, performance-§4, anti-pattern #65).

       **Check for a decline ratified in the register before you write the row.**
       standalone-windows makes a reasoned decline of the wrapper a **terminal** compliant
       state on four conditions: the host's own windows only (never the console, its copy
       window or the perf panel), the same catalog `close` mark resolved through `NS.Icon`,
       exactly one host factory with every title bar reaching it, and a row in
       `docs/ARCHITECTURE.md` naming the section, the date and a re-check trigger. All four
       hold — file nothing, and record in `01_CURRENT_STATE` that the decline was checked
       against them. The first three hold and the row is missing — the deviation is the
       **missing register row** (`audit-review-history`), **not** a MUST breach against each
       title bar, and its cure is one row rather than a set of rewritten close controls a
       player would watch change for nothing. The measured case is BankLedger: three host title bars
       behind one factory, `B:MakeCloseButton` (BankLedger `modules/Browser.lua`), and a fourth close control on a copy window the library
       draws, which is the library's under condition 1 and not part of the decline.

       **File it on the grep, not on a screenshot.** The omission draws a perfectly good button and
       raises nothing, so it is invisible to lint, to the suite and to a smoke test that only checks
       the window opens. Severity is at least **medium**: it is a visible cross-window inconsistency
       in the surface a user compares between addons. If the addon carries **no** wrapper at all but
       builds close controls, the deviation is the missing wrapper, and every call site is evidence
       for it rather than a separate row — unless the four conditions above are met, in which case the
       decline is compliant and the only possible row is the register's.
     - **Check the perf panel's decoration hook earns its place.** From `PerfPanel.lua` minor 4
       (LibKa0s v1.10.2) the library draws the panel's close control with the host's own name, so a
       `decorate` hook whose entire body is a close button is a second copy of library behavior that
       can fall behind it — and did. Report it as a **low**-severity simplification: delete the hook.
       A hook drawing chrome the library does not draw is not a deviation.
     - **Not a deviation:** an addon on a LibKa0s tag older than v1.9.0 has no catalog to draw from.
       Say which tag it carries (root `CLAUDE.md`'s provenance line) and file the adoption as a
       re-vendor item rather than as a styling gap.
   - **Check the launcher — one object, three behaviors, one row** (`launcher`). New in v2.52.0;
     the 2026-09-16 pre-adoption sweep found no addon carrying it, and the collection has since
     adopted it. Verify the one object below and file what you find; an addon that has not adopted
     records the gap once, as one finding, not as five.
     - **One object.** Grep for `LibStub("LibDataBroker-1.1")` and `LibStub("LibDBIcon-1.0")` outside
       `libs/`, and read what the hits do: `:Register` **MUST** be handed the object `:NewDataObject`
       returned, so the button and the broker row are drawn from one object. Two objects, or a button
       with its own `OnClick` beside a broker object with a second one, is anti-pattern #81 — and the
       tell is **two click implementations**, not a call count. A second `:NewDataObject(` or
       `:Register(` line is a finder for that, never the finding on its own.
     - **The clicks and the options menu** (`launcher-§2`, rewritten in v2.67.0). Read the addon's
       `LibKa0s` tag first: on a tag older than **v1.58.0** (Launcher minor 4) the library still
       dispatches the retired rungs, so the gap is a **blocked** re-vendor item, not a click finding.
       On v1.58.0 or later, left-click **MUST** open the settings panel and right-click **MUST** open
       the library's options menu, on every addon. Read `ADDONS.md`'s **Launcher menu entries**
       column for this addon, then the launcher descriptor: it passes `isEnabled` + `setEnabled`
       always, and `isLocked` + `toggleLock`, `isTestMode` + `toggleTestMode`, `isWindowShown` +
       `toggleWindow` exactly for the entries the column lists. Where the column and the code
       disagree, decide which is wrong from the addon's Master-controls rows and its primary window
       (standalone-windows) and file against whichever lost. Each toggle **MUST** call the same
       handler the slash verb or window toggle calls — a body that re-implements the write, the
       refusal or the combat rule beside that handler is a copy, and **anti-pattern #81**. So is an
       `OnClick` assigned by the host, a `MenuUtil` / `EasyMenu` / dropdown-menu call of the host's
       own for the launcher (grep outside `libs/`), or a descriptor still passing the retired
       `onClick` / `leftClickLabel`.
     - **The visibility row.** The Master-controls **`Minimap button`** row stores at
       `minimap.hide` and the same `minimap` table is what `:Register` is handed. A second key
       (`minimap.show`, `showMinimapIcon`, `minimapButton`) is anti-pattern #81; so is a seed or
       backfill writing the whole `minimap` table over that row (`architecture-§5`). LibDBIcon's own
       `minimapPos` writes are the library's and are **not** a finding. **The row's path**, which is
       its CLI name, reads `<root>.minimap.shown` with `get`/`set` closures inverting onto the stored
       `minimap.hide` (`launcher-§3`, new in v2.65.0). A row still declared at `…minimap.hide` is a
       finding from the addon's first release after v2.65.0, and the fix owes no migration. A `shown`
       default added to quiet the boot defaults check is anti-pattern #81; the check skips that row and
       resolves `minimap.hide` instead (`architecture-§5`'s closure-backed exemption).
     - **No reset reaches the row** (`launcher-§3`, new in v2.54.0). The button's shown/hidden state
       **MUST** survive both *Reset all settings* and the page-scoped **Defaults** button, so read
       **both** resets rather than reasoning from where the table is stored — the global scope is
       **not** the protection and never was. Two shapes fail. An addon with **no `profile` section**
       resets by emptying its account-wide store wholesale (`options-ui-§12`), which takes `minimap`
       with it. And any addon whose page **Defaults** button walks the Master-controls rows carrying
       a `default` rewrites `minimap.hide` along with them. The fix, and what a compliant addon
       shows, is that one row vetoed out of the walk (`skipRestoreAll`, `options-ui-§1`) or carved
       out of the wholesale wipe. Either reset reaching it is **anti-pattern #83**.
     - **The broker label.** The LDB object's `label` **MUST** be the addon's brand name in plain
       text — **`Ka0s <Name>`** (`launcher-§1`). An ad-hoc spelling with the brand dropped, the
       folder name, or the TOC's `## Title` (which may carry color escapes) is **anti-pattern #84**.
       The tell is a `label` field wired to `GetAddOnMetadata(..., "Title")`, or a literal whose
       spelling differs from the addon's own README H1, read with its `(<Clients>)` suffix taken off
       and `Ka0s ` put back first (documentation-§1, v2.130.0).
     - **No broker toggle.** A setting that enables or disables the broker object is a finding
       (`launcher-§1`). The minimap button's row is the only visibility control.
     - **The status tooltip** (`launcher-§1`, new in v2.66.0). Read the addon's `LibKa0s` tag
       (root `CLAUDE.md`'s provenance line) first: on a tag older than **v1.57.0** (Launcher minor 3)
       the library draws no status block, so the gap is a **blocked** re-vendor item, not a tooltip
       finding. On v1.57.0 or later, read the launcher descriptor: it passes `isLocked` where the
       addon has a lock, and `isTestMode` where it has a test mode (per `ADDONS.md`'s column; the
       `leftClickLabel` v2.66.0 asked for is retired in v2.67.0); a state the addon has and does not
       pass is a finding, and so is
       one passed for a state it does not have. Then grep the addon's code outside `libs/` for
       `OnTooltipShow` and read its `onTooltipShow`: an assignment to the LDB object's own
       `OnTooltipShow`, or host lines that draw a title, a version, a status line or a
       `Left-click:` / `Right-click:` hint, is **anti-pattern #89**. Host lines that add nothing
       while the addon is disabled are fine; anything that hides the whole tooltip while disabled
       is #89.
     - **The Show window key binding** (`launcher-§6`, new in v2.86.0). For a row whose `ADDONS.md`
       column lists *Show window*, check:
       1. A root `Bindings.xml` holds a `CLICK <button>:LeftButton` line, with no `default` attribute
          and no Lua, `category="BINDING_HEADER_<FOLDERUPPER>"` on **every** `<Binding>` and no
          `header` (from the addon's first release after v2.88.0; before it, `category="ADDONS"` with
          `header` on the first line only was the shape), and the Show window line first.
       2. The button is created in a module as a plain `Button`, not a secure template, registered
          `AnyDown`, and its `OnClick` reaches the same function the descriptor's `toggleWindow`
          calls. Grep both and compare; a copy of the body is #81 and #96.
       3. `BINDING_HEADER_<FOLDERUPPER>` and the `BINDING_NAME_…` label are assigned in that module,
          the label through `L`; the header at file scope from the brand constant, the labels per
          `launcher-§6` (`Toggle <window>`, no brand), and `NS.BINDINGS` lists the file's binding
          names in order.
       4. The press reaches the toggle's handler and refuses as the `toggle` verb does (read the
          handler or the helper): it toggles and writes nothing while stood down, and never prints the
          disabled line under the `perf` hold alone (`slash-commands-§7`).
       5. `tests/test_disabled.lua` step 8 covers the press, the README's `## Usage` names the
          binding and both places to set it (Options → Keybindings → `Ka0s <Name>`, and General →
          Keybindings), and `docs/settings-panel.md`'s launcher row names the binding.
       6. The binding test calls `Kit.assertBindingsXml` (from the addon's first re-vendor of
          `LibKa0s v1.77.0`).

       A missing binding is a MUST finding from the addon's first release after v2.86.0; any defect
       above is anti-pattern #96, and so is a category still `ADDONS` after the addon's first release
       past v2.88.0.
   - **Check `/<slash> enable` and `/<slash> disable` exist and are aliases** (`slash-commands-§2`).
     Both **MUST** be entries in `NS.COMMANDS`, and both **MUST** write the Master-controls *Enable*
     row's stored path through the addon's single write seam. A handler setting a local, a module
     flag or a second stored key instead is the finding — the tell is a `get` on the enable path
     that can disagree with what the verb last did. Re-use of either verb for a module, feature or
     unit is a finding in its own right: the verbs are reserved collection-wide.
   - **Check the client probe's spelling and home (`slash-commands-§2`, v2.127.0).** Where the addon
     ships an in-game client probe, `probe` **MUST** be a top-level entry in `NS.COMMANDS`
     (`/<slash> debug probe` may stay as an alias), its read-out **MUST** go through `D:Report`
     (debug-logging-§15), and anything it records **MUST** live under `db.global.probe`: a probe
     only reachable as `debug probe`, or one writing a SavedVariables global of its own, is the
     finding. An addon with no probe owes nothing, and `probe` used for anything else is a finding
     in its own right.
     - **The disabled state is TOTAL, and this is now the heaviest check in the step**
       (`slash-commands-§7` for the stand-down; the slash surface is `slash-commands-§2`'s, restored
       verbatim in v2.57.0 — do not audit against v2.56.0's narrowed text). Follow the enable path
       from the write seam to what it actually does, and file a **MUST** failure for each of these:
       - **A draw gate.** The flag read only as a rung in a show-ladder, or by handlers that
         early-return while still registered. The tell is a grep the auditor can run: every
         `RegisterEvent`, `RegisterUnitEvent`, `RegisterMessage`, `RegisterBucketEvent` and raw
         `frame:RegisterEvent` in the addon's own Lua, against the unregistration the disable path
         performs. **Anything registered and not unregistered is the finding** — an early return is
         not a stand-down, because the addon still pays the dispatch. One registration is not filed
         either way while open-evolutions records it as open: a settings panel's subscription to its
         own refresh message (slash-commands-§7). Callback registrations get the same treatment
         (v2.127.0): grep `RegisterCallback`, `EventRegistry`, `AddTooltipPostCall` and any other
         addon's registration API; one on a registry that offers an unregister and is not
         unregistered is the finding, except AceDB's profile callbacks and a latch's own
         re-evaluation callbacks, which are setup and stay (v2.128.0), and one the API cannot
         undo (`hooksecurefunc`, `AddTooltipPostCall`, a third-party one-shot) is compliant only when its body gates on the
         latch, writes, prints and shows nothing while stood down, and stand-up applies what it
         skipped. Timers, tickers and `OnUpdate`
         scripts get the same treatment, and so does any SavedVariables write reachable from a game
         event while disabled (combat entry is the one that bites). A `C_Timer.After` whose callback
         can run after a stand-down is a timer the stand-down cannot cancel, and is the finding
         whatever its body checks (v2.127.0), unless it is a settings-surface timer that only
         completes the player's own drag or layout pass and writes and prints nothing outside the
         panel beyond the player's own write (v2.128.0, *What MUST survive*); the per-addon
         `core/SkinSetup.lua` skin-notice retry
         (`C_Timer.After(NOTICE_RETRY, …)` in `NS.MaybeShowSkinNotice`) is the known instance, its
         fix a cancelable `C_Timer.NewTimer` or AceTimer handle canceled at stand-down.
       - **A second teardown path.** A disable that does not go through the same latch the perf
         harness's suspend takes a hold on, so the addon carries two mechanisms for *inert*
         (`performance-§6`, anti-pattern #85). A resume or an enable that stands the addon up
         without re-evaluating the other hold is the same finding.
       - **The slash surface.** **Every** verb answers while disabled — `config` and the bare
         `/<slash>` open the panel, the schema CLI reads and repairs, `debug`, `perf` and
         `diagnostics` run.
         v2.56.0 narrowed this to `enable` and `help`; **v2.57.0 reversed that**, so an audit
         that finds a full command surface on a disabled addon has found CONFORMANCE, not a
         finding. The only refusal is slash-commands-§2's feature-verb **SHOULD**, and an addon
         that declines a SHOULD owes no deviation row. **Do not confuse this with the
         stand-down**: the surface tells you nothing about whether the addon is inert, which is
         what the checks above measure. **The findings here are the other direction**: a disabled
         addon that refuses `config`, the bare `/<slash>`, `version`, `debug`, `diagnostics`, `perf`
         or any schema-CLI verb fails slash-commands-§2's MUST — the v2.56.0 shape, and exactly what LibKa0s
         v1.40.0's Slash minor 12 shipped, so an addon still vendoring v1.40.0 fails it by
         construction. Where a feature verb is refused, it is refused on **one** line in
         *The refusal line*'s shape and reaches no write seam. Under the `perf` hold alone it
         is refused with `Not available during a performance capture.` instead. A refusal that
         picks the disabled line from a bare stood-down check, and so tells a player mid-capture
         to run `/<slash> enable`, is a finding (*Which refusal, by hold*). Unregistering the chat command,
         dropping the `COMMANDS` table or the dispatcher remains a failure for the original reason:
         the verb that turns it back on goes with them.
       - **The launcher.** A left-click that no longer opens the panel while disabled; a right-click
         menu whose *Locked* / *Test mode* / *Show window* entries are live while disabled, or whose
         *Enabled* entry is not; any click that writes SavedVariables while disabled other than
         ticking *Enabled* (`launcher-§2`, `slash-commands-§7`).
       - **The key binding.** A press that toggles, writes, or answers differently from the `toggle`
         verb while stood down, or prints the disabled line under the `perf` hold alone
         (`launcher-§6`, `slash-commands-§7`).
       - **The conformance suite.** `tests/test_disabled.lua` present, listed in `tests/run.lua`, and
         asserting on the **registration set** rather than on a handler's return
         (`slash-commands-§7`, *The conformance test every addon ships*). A suite that would pass against a draw gate is a finding in its own
         right (`testing-§12`). Then **walk the section's ten steps against the suite**, in order,
         citing the `file:line` of the assertion that covers each; a step with no assertion, or one
         only partly covered, is a finding. Presence and the registration-set assertion alone do not
         pass the suite — the 2026-10-11 DropWatcher audit graded it on those two and missed step 10
         outright and steps 6, 7 and 8 in part. The step numbers are slash-commands-§7's; read the
         step text there rather than from this list, which only names what each step's evidence is:
         1. **Baseline** — `R_on`, `T_on` and `F_on` captured from the recording mocks, and `R_on`
            asserted non-empty.
         2. **Disable** — through the single write seam, never a direct teardown call.
         3. **Registration set empty** — by count **and** by name, carrying a `-- red under:` comment.
         4. **No timer** — no timer, ticker or `OnUpdate` armed now or for the rest of the run.
         5. **Frames hidden** — every frame in `F_on`.
         6. **Unconditional fires** — every event in `R_on`, the combat-entry event by name, with zero
            SavedVariables writes, zero printer calls and zero frame shows, **and** an assertion that
            each fire reached a handler (`__fireUnconditional`'s returned count, at least 1 per
            event), carrying a `-- red under:` comment. A step 6 that discards the return is a
            `testing-§12` finding: it passes against a harness that dispatched nothing.
         7. **The slash surface** — **every** `NS.COMMANDS` row dispatched through the real
            dispatcher, not a sample; `diagnostics` in both forms (the diagnostics-dump check below).
         8. **The launcher and the key binding** — `LeftButton` opens the panel with zero writes and
            zero shows; `RightButton` opens the menu with *Enabled* live and every other entry grayed,
            writing nothing; and, where launcher-§6's binding ships, the button's `OnClick` while
            disabled (zero writes and shows, the refusal line where the addon refuses) and under the
            `perf` hold alone (no toggle, the perf line where the addon refuses).
         9. **Re-enable** — the registration set equals `R_on` again, plus the cycle with one setting
            changed while disabled.
         10. **The latch** — both hold orders (`perf` then `disabled`, and the reverse), carrying a
             `-- red under:` comment.
       History: the 2026-09-16 pre-adoption sweep found **eleven of eleven addons failing this** —
       107 survivors across the collection — and the collection has since adopted the latch. Verify
       the latch and the suite as above and file what the checks find; a clean addon owes no row.
       Adoption is **overdue**, not blocked: `LibKa0s-Lifecycle-1.0` ships from LibKa0s **v1.40.0**, and
       **v1.42.0** (Slash minor 14) is the floor — an addon vendoring an older tag has not adopted,
       because its dispatcher refuses verbs slash-commands-§2 keeps live (`slash-commands-§7`,
       *Adopting it*).
     - **`lock` / `unlock` are a MAY** (`slash-commands-§8`). Their absence is **not** a finding and
       owes no register row. Where they exist, check only that both write the *Lock frame* row's
       stored path through the single write seam and hold no state of their own. Whether they
       refuse while disabled is slash-commands-§2's feature-verb **SHOULD**, not a finding either
       way. **Do not** file Multi Meters' `/mm lock on|off` against §8 — its master-lock
       semantics hold a ratified deviation row, and §8 does not reach it.
   - **Check the diagnostics dump: two forms, no alias, live while disabled, built on the library**
     (`debug-logging-§14`, `slash-commands-§2`; new in v2.68.0). Read the addon's `LibKa0s` tag
     (root `CLAUDE.md`'s provenance line) first: on a tag older than **v1.60.0** (DebugLog minor 14
     with `DebugLogDiagnostics.lua`, Slash minor 16) the helper does not exist, so a missing report
     is a **blocked** re-vendor item, not an overdue one. On v1.60.0 or later, check each of these:
     1. `grep -n '"diagnostics"' settings/*.lua core/*.lua` hits **exactly one** `COMMANDS` row, and
        the `debug` handler tests `diagnostics` before its other words (`on`, `off`, the window
        toggle, the usage fallback).
     2. `grep -rniE '"(diag|dump|dx)"' settings core modules` is empty in `COMMANDS`, in the `debug`
        word tables and in the Slash descriptor's `aliases`. A hit that is a **separate topic dump**
        (debug-logging-§4's MAY), not another name for the report, is noted, not filed.
     3. `diagnostics` answers while disabled: the host passes no `liveVerbs` (the Slash minor 16
        default), or builds its `liveVerbs` on `SlashLib.LIVE_VERBS`. A hand-written list that omits
        `diagnostics` is the finding. `tests/test_disabled.lua` dispatches **both** forms.
     4. Both forms reach `NS.DebugLog:RunDiagnostics`, and no `:Clear()` is reachable from the
        addon's sections module.
     5. The run turns debug logging on for the session (v2.71.0; the library does it from
        **v1.64.0**, and an older tag leaves the flag alone, which is a re-vendor item, not a
        finding). `grep -n 'SetEnabled' settings/*.lua core/*.lua modules/*.lua` shows no host call
        wrapped around `RunDiagnostics` in either form's handler, and no hit in the sections
        module. `grep -n 'diagnosticsEnablesLogging' core/*.lua` is empty (the default) or sets it
        to `false`, in which case `docs/debug.md` says the addon opts out. The kit's contract suite
        asserts the enable, the opt-out and the already-on cases; a suite still asserting that the
        flag stays off after a default run is the finding.
     6. The DebugLog stub answers `RunDiagnostics` with the library-absent line (debug-logging-§7);
        the degradation-stub check below covers the member's presence.
     7. `README.md` carries `## Reporting a bug` between `## Troubleshooting` and
        `## Issues and feature requests`, with the three bullets and the closing note verbatim for
        this addon's slash (documentation-§1). The v2.68.0–v2.71.0 numbered form (`1.` `2.` `3.`) is
        the documentation-§1 numbered-list finding, not a missing section.

     **Grading.** A missing form, an alias, a gated sink, a `Clear()` before the report, a report
     refused while disabled, a run that turns logging off, a host `SetEnabled` around the run, a
     section that touches the flag, or a missing README section is a **MUST** failure and
     **anti-pattern #90**; an opt-out that `docs/debug.md` does not state is a debug-logging-§14
     documentation finding. A host-written line buffer, marker set or per-section `pcall` on a vendor
     of v1.60.0 or later is **#47 and #90**. **Applicability:** the check runs in the addons only.
     A Ka0s-owned library repo is audited against library-stack-§7's list, and a
     documentation-and-tooling repo against documentation-§8's, which already exempts
     debug-logging.
   - **Check the library's own debug lines: the sink passed, no duplicate, the console's gates**
     (`debug-logging-§4`, *The library's own lines*, `debug-logging-§8`, `debug-logging-§9`; new in
     v2.73.0). Read the addon's `LibKa0s` tag first: on a tag older than **v1.65.0** (Slash minor 18,
     Options minor 27, Launcher minor 5, Lifecycle minor 3, DebugLog minor 18 with
     `DebugLogGates.lua`) the fields and the gates do not exist, so every item below is a **blocked**
     re-vendor item, and a host's own edge or refusal line is correct until then. On v1.65.0 or
     later, check each of these:
     1. `grep -rn 'LibKa0s-\(Slash\|Options\|Launcher\|Lifecycle\)-1.0' --include='*.lua' . | grep -v
        '/libs/\|tests/_kit/'` finds the four setup sites. Each descriptor passes `debug` — the gated
        sink or a forwarder onto it, never `NS.DebugLog:Add` and never the printer. A descriptor that
        takes the field and is not given it is the finding.
     2. The Launcher descriptor passes `debugAtEnable` onto the console's `DebugAtEnable`.
     3. **No duplicate.** Read the host's Lifecycle `standDown` / `standUp` callbacks for an
        `NS.Debug` line that restates the edge (the hold, the hold set) and nothing more; grep the
        slash layer for a refusal the dispatcher already logs, including a match on the disabled
        gate's chat line (`DISABLED_LINE_FORMAT`, a `DisabledLine` hook); read the setters the combat
        lock guards for a host line restating `<what> refused (in combat)`. A host line adding what
        the library's cannot know (which modules stood down, what a flush replayed) is not one.
     4. **Change gates.** Grep the addon's own Lua for a hand-rolled *log once* or *log on change*
        helper — a memo of the last summary compared before `NS.Debug`, a `DebugOnce`, `DebugSteady`
        or `DebugQuiet` the addon defines itself. Each is noted against `DebugChanged` /
        `DebugOnce`; one kept with no `onClear` in the DebugLog descriptor is noted the same way,
        because a Clear leaves it silent over an empty console.
     5. **State lines at enable.** A dependency or mode line written through `NS.Debug` from
        `OnEnable` never lands (the flag is off at login); it is noted against `DebugAtEnable`.
     6. A DebugLog stub under `Kit.assertSurfaceParity` carries `DebugOnce`, `DebugChanged`,
        `DebugForget` and `DebugAtEnable` or names them in its `ignore` list; the degradation-stub
        check below covers every member the addon calls.

     A flow with no trace that `docs/debug.md` lists under `## Not traced on purpose`, dated and with a
     reason, is the owner's ruling and not a finding (debug-logging-§8, v2.151.0). Where the addon has a
     `docs/debug-coverage/` bundle, read its open rows first; it walks every flow.

     **Grading.** Items 1 and 3 are debug-logging-§4 **MUST** failures; items 2, 4 and 5 are its
     **SHOULD**s and the §8 / §9 SHOULDs, filed as such. Step 5's impact table sets the grade: a
     missing library line is a diagnosis gap in a support read, not a player-facing defect.
     **Applicability:** the check runs in the addons only, like the diagnostics check above.
   - **Check the write paths against `architecture-§5` by grep, then classify every hit.** Grep the
     addon's own Lua (never `libs/` or `tests/_kit/`) for assignments into the stored tree —
     `db.profile`, `db.global`, `db.char` and the local aliases the files bind them to — and for
     `table.insert`, `table.remove` and `wipe` on stored tables. Every hit outside the write helper is
     exactly one of six things, and the class decides the finding:
     (a) a **schema-row write** — a fixed or instance-relative path a row addresses, whole-section
     writes included, and a field that is also a key included — is a MUST failure wherever it sits,
     **inside a registry writer included**;
     (b) a **structural registry write** — the collection passes all three of architecture-§5's tests,
     and the write is membership or an item on its closed identity-and-bookkeeping list (order, id
     counter, storage key, stamped id, frame name, a lookup-key name no row addresses, the seeding
     sentinel, the current-member pointer) — is compliant only inside the one writer `docs/ARCHITECTURE.md` → Settings Schema
     names for that registry, or `docs/schema.md` names when that section has spilled and links
     there (documentation-§3); a hit in a panel file or a slash handler is filed against the writer (anti-pattern #78),
     never as a demand that membership route through the helper. A collection the helper already takes
     whole at one normalized path fails test (3); it is a value, its writes are helper writes, and it
     files nothing;
     (c) the **load pass** is compliant when its entry points (the runner, the profile-prepare function)
     are reachable only from initialization and the AceDB profile callbacks and are named beside the
     writer; a slash verb or panel control that calls an entry point is a finding, while the writer's
     own reset verb calling a seed routine the load pass shares is not;
     (d) **wholesale replacement** by the options-ui-§12 global reset or AceDB's profile swap / copy is
     compliant and files nothing;
     (e) **named non-setting state** (architecture-§5) — geometry only a drag or a resize determines,
     saved on drag-stop, on hide or at logout, which no control sets and no row addresses (a position
     on a registry member included; a drag's write to a row path is (a)), a remembered view, learned
     or recorded data the addon builds itself, and a vendored library's own writes into a table the
     addon hands it — is **compliant when named** and files nothing: `docs/ARCHITECTURE.md` →
     Settings Schema, or the `docs/schema.md` it has spilled to and links, gives its storage key, its one owner module and every function that writes it,
     wherever each lives. A named writer outside the owner module is compliant and is **not** a
     finding. **Unnamed, it is a doc-only MUST failure, Low**, and so is a writer the naming leaves
     out; the remedy is the naming sentence, never a register row. The load pass, and an accessor
     that lazily creates an empty container, are not writers. Apply the guards before filing (e): a
     control that chooses the value (a slider, an X/Y field, a slash verb taking the value) makes it
     a preference, which is (f), while a reset to the shipped default, a capture of what is on screen
     and a value the addon derives (a duplicate's offset, a template backfill, a copy keeping the
     target's own value) do not; an entry the player authors is not learned data, and a set the
     player adds ids to is (b) or a value, never (e); the addon's own write into a library's table
     outside the load pass (a seed, a backfill) is the addon's; a whole-table write over a row path
     is (a) **and** is listed as a writer of any (e) state it covers until it is fixed; geometry is
     the addon's **own** frames only, so a saved size of a `LibKa0s` debug console, copy window or
     perf step panel is never (e) and is a debug-logging-§1 MUST NOT finding however it is named; a
     reset that clears learned data, a per-entry delete and a prune driven by a retention row are the
     owner's operation and belong in the naming;
     (f) anything else — a preference the player sets that no row addresses, on a member or not (a
     position a control also sets included), a list over a fixed member set with no row — needs its
     `Documented deviations` row; a preference with neither a row nor a register row is a missing row.
     Apply architecture-§5's three tests before filing (b): a list over a fixed member set the player
     only reorders is a **value**, and belongs to (a) or (f). A registry with **no named writer** is a
     doc-only MUST failure, Low. A register row whose only content is a named registry bypassing the
     helper is **stale** since v2.43.0 — file its retirement as compliant under the register's second
     MUST (audit-review-history), because the cited rule has changed, and under the third as well where
     the row's own trigger names WowAddonStandards#7; not the registry. A row whose only content is (e)
     state is **stale since v2.44.0** on the same footing: file the naming sentence as the fix and the
     row's retirement with it. A row that mixes (e) state with (f) state narrows to its (f) part.
   - **Check frame layering (`frame-layering`, v2.88.0).** Code only, `libs/` and `tests/_kit/`
     excluded. Run and classify:
     (a) `grep -rn 'SetFrameStrata("' --include='*.lua' core modules settings`: any hit is
     anti-pattern #99, except the single named local an addon with one explicit strata call **MAY**
     use (frame-layering-§5).
     (b) `grep -rnE 'SetFrameLevel\([0-9]' --include='*.lua' core modules settings` (absolute) and
     `grep -rnE 'SetFrameLevel\([A-Za-z_.]+:GetFrameLevel\(\)' --include='*.lua' core modules settings`;
     any hit of the first kind is #99; read each hit of the second kind: a sibling base, not the
     band owner, is #99 (frame-layering-§3).
     (c) An addon that sets any strata or level has `NS.Constants.LAYERS` in `core/Constants.lua`
     with the stack comment, and `docs/ARCHITECTURE.md` points at it rather than copying it. A
     frameless addon calls none of `SetFrameStrata`, `SetFrameLevel`, `SetToplevel` or `Raise` and
     **SHOULD** pin that with a static test (frame-layering-§5).
     (d) A text, mark or veil region created on a frame that also gets a `Cooldown` or
     `BackdropTemplate` child is #100 (frame-layering-§3).
     (e) Every movable window calls `SetToplevel(true)`, in its frame-layering-§1 tier; one that does
     not is #103 (frame-layering-§4).
     (f) A transient popup with a full-screen sibling at `SetAllPoints(UIParent)`, with no
     `GLOBAL_MOUSE_DOWN` dismissal, or not clamped, is #104 (frame-layering-§4).
     (g) A player strata row offering values above `HIGH` that shipped after v2.88.0, or whose
     tooltip is not `O.StrataTooltip(<its values>)` (from the addon's first re-vendor of
     `LibKa0s v1.77.0`), is #102 (frame-layering-§1).
     (h) Library tool windows toplevel, menus clamped and the IdList suggestion list closed at
     combat start come from `LibKa0s v1.77.0`; an addon on an earlier tag files a re-vendor item,
     not an addon deviation (frame-layering-§6).
     (i) Documented exceptions (the secure fixed point, the event-raised notice) need a call-site
     comment and a `## Documented deviations` row; read the register before filing
     (frame-layering-§1).
     Rendering, ties and reachability are confirmed only by the owner's in-client smoke (`/fstack`),
     never by this read. The rules apply from each addon's first release after v2.88.0
     (frame-layering-§7).
   - **Check skinning (`skinning`, v2.89.0).** Code only, `libs/` and `tests/_kit/` excluded. First
     decide adoption: `grep -rn 'RegisterOwner(' --include='*.lua' core modules settings`. **No hit:
     not adopted, not a finding.** File nothing under (b) to (k), (m) or
     anti-pattern #107, #110, #111 or #150; grade the addon's look against the Ka0s Default values
     the rescoped rules state (skinning-§7), and run (a) and (l) only. With a hit, run all of them:
     (a) From the addon's first re-vendor of `LibKa0s v1.78.0`, adopted or not, the Options
     degradation stub answers `AppearanceTab` and `AppearanceRows` and the surface-parity case
     covers them (skinning-§3, options-ui-§1); a stub missing them is the addon's finding, a vendor
     older than v1.78.0 is not.
     (b) The registration passes the file's own first vararg as the owner, at file load, in one setup
     file with a stub (skinning-§1).
     (c) The literal grep outside the seam:
     `grep -rnE 'Set(TextColor|ColorTexture|VertexColor|BackdropColor|BackdropBorderColor|Gradient|Font|FontObject)\(' --include='*.lua' core modules settings`.
     Read each hit: a literal value, or a constants-table entry, painting a frame the addon draws is
     #107; a facade primitive, a `S.Color` / `S.Token` read, or a call inside the skin setup file is
     not. A library factory that takes an owner called without one is #107 too (skinning-§1).
     From the addon's re-vendor of `LibKa0s v1.80.0`, read the `tokens` table its registration
     declares and every `opts.tokens` it passes: an owner token's literal `default` and `skins`
     values in the setup file are not #107, while a color value in `opts.tokens`, or an own color
     painted with a library token whose Ka0s Default value differs from the one it drew before
     (snapped rather than declared), is (skinning-§1).
     From the addon's re-vendor of `LibKa0s v1.81.0`: `grep -rn 'stockDefault' --include='*.lua' core modules settings`
     returns nothing (the stock look is the WoW Default skin); every library widget the addon places
     on a settings page passes `panel = true` (`S.Text`, the Widgets constructors), and a settings-page
     surface the addon paints from tokens is gated on `Skin:GetIgnore(owner)`. Each miss is #107
     (skinning-§1).
     (d) The Skin tab is on the General page, labeled `Skin` (its key stays `Appearance`), immediately
     before `Keybindings` (last where there is none), drawn by `O.AppearanceTab` or
     `O.AppearanceRows`; a hand-built picker is #47. The profile defaults store *Ignore settings
     panel* on and *Ignore fonts* off (skinning-§3).
     From the addon's re-vendor of `LibKa0s v1.82.0`: the profile defaults store `skin.outline`
     (`hud` from its re-vendor of `v1.83.0`, `all` before it), through the write seam like the Scope; the `COMMANDS` table carries a `skin` row directly
     after `config` whose handler reaches `O.SkinVerb` (`NS.RunSkinVerb`), with no alias and no
     hand-built window (#47), no `liveVerbs` the host passes lists `skin` (it is refused while
     disabled), and the Options stub answers `SkinVerb`; nothing in the addon's own code
     writes the skin choice for a player's pick around the library's chooser, so the font and texture
     overrides reset on a skin change. Each miss is a **MUST** finding against skinning-§3
     (slash-commands-§2 for the verb). The reset buttons, the outline dropdown and its gray state
     under *Ignore fonts*, and the reset itself are the owner's in-client smoke.
     (e) The choice is two values stored in the profile, defaulting to `ka0s`, written only through
     the write seam (`opts.set` and the tab's `spec.set` name it), and re-applied through
     `Skin:SetChoice` on a profile switch, copy or reset (skinning-§2).
     (f) The TOC lists `EllesmereUI` in `## OptionalDeps:` and never in `## Dependencies:`;
     `grep -rn 'EllesmereUIDB' --include='*.lua' core modules settings` returns nothing, unless a
     ratified `## Documented deviations` row predating the provider covers it (skinning-§5,
     library-stack-§6).
     (g) An addon with a HUD carries the one-time per-profile reset of its saved HUD style values in
     its migration runner, and its font, border and bar groups take the `fromSkin` companion. From
     its re-vendor of `LibKa0s v1.81.0`, a HUD face the addon resolves itself goes through
     `S.Resolve`, so *Ignore fonts* reaches it, and falls back on nil to the element's stored pick, else
     its default; one resolved around the seam, or one that hands a nil face to `SetFont`, is #107
     (skinning-§6). From its re-vendor of `LibKa0s v1.82.0`: every HUD element drawing the skin's face
     sizes its text through `S.HudFontSize`, and its degraded facade answers `HudFontSize`; every font
     setting stores its flags, its *Font flags* row offering *From skin* as the default and resolved
     by the library, and a stored flag still at the addon's previous default after the re-vendor
     (no one-time migration step moved it to *From skin*) is a finding too, since only a flag the
     player picked is kept (skinning-§6). A bypass is #107; a missing flags row or stored flag is
     options-ui-§16.
     (h) From the same re-vendor, read the addon's own fixed widths (`SetWidth` on a label or column
     holding text, a truncation length): each fits its longest string under Ka0s Default with the
     outline on (skinning-§4). A width the addon sizes from a measured string is compliant; whether
     it fits in every skin is the owner's in-client smoke.
     (i) From the addon's re-vendor of `LibKa0s v1.85.0`, every surface follows the skin
     (skinning-§9, v2.97.0). `tests/run.lua` declares `test_skin_values` and `test_skin_switch` with
     `dir = "tests/_kit/"` and sets `Kit.skinValues` and `Kit.skinSwitch`; a suite undeclared, or
     reported as its one declared skip, is #110. Read `Kit.skinValues.rows`: each row names a `cause`
     on skinning-§9's list of exceptions, or the plan item that ruled on it, and a `why` that says
     why the skin never reaches the value. Read `Kit.skinSwitch.surfaces` against the addon's
     windows and HUD, because coverage is the declaration: a painted surface missing from the list is
     #110. For an addon with a HUD, every HUD color and shadow that is not a class or meaning color
     has a `<key>FromSkin` or `fontShadowFromSkin` companion defaulting `true` in the AceDB defaults
     and on the row, and its reader goes through the skin while it is on (skinning-§6); a class or
     meaning color with a companion is a finding too. Its one per-profile step calls
     `Skin.FollowOnce` with the profile root, the record `skin.fullSkinReset` has a `false` default
     no Defaults path can put back, and the keys list no font size, no class or meaning color and
     neither `skin.ignorePanel` nor `skin.ignoreFonts` (#110). A host with no HUD owes no step and
     records why. Grade a settings-page surface with the Scope cleared: one that stays stock is #110
     whatever the default hides, and nothing writes `skin.ignorePanel`. From the addon's re-vendor of
     `LibKa0s v1.108.0` (skinning-§9, *Every option default follows the skin*, v2.116.0): read the
     addon's AceDB defaults and its composer calls. Every texture, font, flags, shadow or color
     option whose default is the addon's own value has a `<key>FromSkin` companion (or *From skin*
     value) defaulting `true`, on the row and in the defaults, and is drawn through the skin while
     on; each `fromSkin = false` or part opt-out cites the ruling that keeps the element on its own
     look; a value the addon wrote into profiles at an old default moves once through its own step
     calling `Skin.ResetToSkin`. Read `Kit.skinSwitch.surfaces` for `expect = "texture"` on every
     data fill or skin-art Texture, a ruling beside each `hold`, and `clear = true` only on a bar
     drawn clear; read `Kit.skinValues.rows` for a kit `category` where a row's value draws no look.
     A preview stand-in keeps the look of the frame it imitates (skinning-§9, *Preview stand-ins*);
     one painted from the skin is #110.
     (j) From the addon's re-vendor of `LibKa0s v1.85.0`, the skin picker's preview (skinning-§10,
     v2.98.0). Run `grep -rn 'onPreview\|preview *=' --include='*.lua' core modules settings` and read
     the spec the addon hands `O.SkinPicker`, `O.SkinNotice` and `O.SkinVerb`: it passes
     `spec.preview` and no `onPreview`, and its `mode` is the one `standards/ADDONS.md`'s *Skin
     picker preview* column records for the addon. Read `enter` and `exit`: each reaches the same
     handler the addon's `test` or `unlock` verb, launcher entry and Master-controls row use, never a
     frame `Show`, a direct lock call or a raw SavedVariables write; `isActive` reads the same state,
     and `isShown`, where passed, reads the main surface. A one-shot `onPreview`, a missing
     `spec.preview` on an addon whose column is not `none`, a mode that disagrees with the column, or
     a seam bypass is #111. An addon recorded `none` passes neither. Whether the picker enters, the
     eye toggles and each close route restores is the owner's in-client smoke.
     (k) A selected entry reads apart (skinning-§4, v2.120.0). Find every dropdown and menu the
     addon draws: `grep -rn 'Dropdown(\|Menu(\|textSel' --include='*.lua' core modules settings`.
     A `W.Dropdown` passes from the addon's re-vendor of `LibKa0s v1.113.0`; a menu the addon
     builds itself, on any tag, draws its selected row in `W.SelectedColor(owner)` (from
     `LibKa0s v1.113.0`: Ka0s Default's gold in every skin, the skin's `menu.textSel` only where
     the gold sits under 20 CIEDE2000 off its `menu.text`; never the raw `menu.textSel` token,
     which outside Ka0s Default is the skin's accent) and the rest in `menu.text` (or their
     meaning colors), a preset row such as `Character: Current` included, with no typed gold and
     no class or quality color left on the selected row. A selection marked by a highlight bar
     alone, a selected row in the skin's accent rather than the gold, or a selected row keeping a
     value color, is #127. A client menu (`MenuUtil`) and AceGUI's settings-page pullout are not
     graded. How it reads in each skin is the owner's in-client smoke.
     (l) Game icon art is cropped 0.08 through the library (skinning-§11, v2.137.0). Unlike (b) to
     (k) and (m), this binds **adopted or not**, from the addon's re-vendor of `LibKa0s v1.138.0`; below that
     tag a 0.07 crop is a re-vendor item, not a finding. Run
     `grep -rnE 'SetTexCoord\(|:64:64:|ICON_ZOOM|ICON_CROP|iconZoom|[Zz]oom' --include='*.lua' core modules settings`
     and read each hit with what it draws. An item, spell, profession or class icon (a numeric file
     id, an `Interface\Icons\` path, a `GetItemIcon`, `C_Item.GetItemIconByID`,
     `C_Spell.GetSpellTexture` or `GetSpellTexture` result) drawn through `lib.SetIcon`,
     `lib.CropIcon`, `S.IconBorder`, `S.SquareIcon` with `crop = true` or Widgets' `W.IconText` is compliant; one drawn with a hand-written
     `SetTexCoord` constant, a private crop constant, `|T` markup on a 64 grid, or no crop at all, is
     #140. Then list every `SetTexture` and `|T` site that takes icon art and has no crop beside it,
     where the texture is not then cropped by one of those routes (an `S.SquareIcon` with `crop`, an
     `S.IconBorder` on it): each is #140 too. A `z` above 0.08 is compliant. A player zoom setting: its default is 0.08 or
     more, its reader draws game icon art through `lib.IconFloor`, and a slider labeled in percent
     starts at 8%; a miss is #140. Art skinning-§11 keeps whole (a Ka0s glyph, an atlas, a raid or
     world marker, a coin, a ready-check mark, a sprite or ink-box piece, a nine-slice or seam
     piece, a `WHITE8X8` swatch, the player's own artwork, a mirrored GlobalString, the logo) is
     drawn whole; a crop on it is #140, an `S.IconBorder` edge on it without `zoom = false` included. How the crop looks is the owner's in-client smoke.
     (m) Figure boxes have one look (skinning-§12, v2.144.0). List every small box that shows one
     figure and its label: `grep -rnE 'Card\(|:card\(|setCard\(|[Kk]pi' --include='*.lua' core modules`,
     then follow each local wrapper to its callers, and check the HUD and the summary windows for a box
     no hit names. Each is `S.Card` with no `opts.tokens` and no figure in `opts.title`; its label
     comes first in `text.muted`, its figure under it in `text.highlight`, a last line in `text.muted`
     or, for money per time, `sem.gold`; a one-line chip has the muted label, then the value in
     `text.body`. A miss is #150, and an audit is the moment a box shipped before v2.144.0 is owed.
     Not findings: a meaning color on the figure (read what the color says), a player's color setting
     whose companion defaults to the skin, any size, and what skinning-§12 says is not a figure box
     (list panels, whole panes, callouts, badges, buttons, item cards, text cards). A stat card
     `LibKa0s-Charts-1.0` draws the old way is a re-vendor item. List each box judged and why.
     How each skin looks, the live switch and the EllesmereUI provider are confirmed only by the
     owner's in-client smoke, never by this read (skinning-§8).
   - **Check display characters (`localization-§7`, v2.93.0).** Code only, `libs/` and `tests/_kit/`
     excluded, owed from the addon's next release after v2.93.0. Run
     `grep -rnP '[^\x00-\x7F]' --include='*.lua' core modules settings locales` and
     `grep -rnE '\\[12][0-9]{2}' --include='*.lua' core modules settings locales` (the decimal byte
     escapes most glyphs are written in), and read each hit inside a string literal, comments ignored.
     A character outside localization-§7's safe set in a string the addon paints in a skinned face is a
     **MUST** finding, unless it is drawn in its own `FontString` pinned to the monospace face, or the
     string is game data, chat output or test data. A suite that builds such strings and never calls
     the kit's glyph guard is a **SHOULD** finding. Whether a face draws a character is the guard's
     to say, not the auditor's.
   - **Check the settings panel's CONTENT against `options-ui`, from the schema rather than from the
     screen.** Twelve checks. Each is a read of the schema array or a grep, none needs judgment, and
     all twelve are invisible to lint and to the headless suite — which is how every one of them
     shipped. Do them in this order; the first changes what the rest are counting.
     - **(a) Every page draws a tab strip (options-ui-§13).** List the addon's settings pages and,
       per page, the distinct `group` values in declaration order. A page with **no** `group` values,
       or whose builder calls the untabbed renderer, is a MUST failure — **including** a page with
       exactly one section, which draws a one-tab strip. The exempt pages are those the host does
       not render through the flow engine, and today that is **two** of them, both exempt: the
       AceConfig-drawn **Profiles** sub-page, and the **landing page**, whose body is the library's
       `BuildLandingPage` handed in as `buildMain` (options-ui-§5) — a logo, a tagline and one Label
       per `COMMANDS` row, declaring no
       `group` at all. Neither is a finding, and the landing page in particular is **mandated** in
       that shape: do not file its missing strip. Read the renderer as well as the pages: a fallback
       to the untabbed form below some
       tab count is the finding even on a page that currently has enough tabs to dodge it, and so is
       an early return that skips the strip for some state (an empty list, a mirrored or linked
       unit). Report the **page → tab list**, before and after, as the evidence.
     - **(b) The General page's first tab is exactly `Master controls` (options-ui-§15).** Compare
       the first distinct `group` on the General page against that literal string. Then read the rows
       filed under it, in declaration order, against the canonical set — enable, general visibility,
       master scale, master opacity, lock frame, debug console, minimap button, test mode,
       reset position, reset all settings.
       They **MUST** be a subsequence of that list, and every canonical row the addon has the state
       for **MUST** be present. A canonical row sitting under a different tab is a finding against
       **§15**, not against the tab it is in. An addon that draws no positionable frame — proven by a
       whole-repo `SetMovable` sweep, not assumed — legitimately omits exactly master scale, master
       master opacity, lock frame and reset position; record that as compliant and file nothing.
       Then read the composed words (options-ui-§15, v2.88.0): no assignment to `.label` or
       `.tooltip` on a row or button `MasterControls` returned, and no `labels` key in its spec
       (`grep -n 'MasterControls' settings/*.lua`, then read each call site and the code after it).
       A rewrite is anti-pattern #106 from the addon's first release on `LibKa0s v1.77.0`, a
       re-vendor item before it. A multi-frame addon's *Lock frame* keeps its name. Where *Lock
       frame* is omitted (every frameless addon, and a framed one passing `omit.locked`), *Minimap
       button* sits beside *Debug console* rather than in the first column, and *Test mode*, where
       present, opens its own line: options-ui-§15's frameless packing, the composer's layout from
       that same release, so a host that hand-places these rows is the finding.
       **Test mode is required in every addon with a positionable display** — proven by the same
       whole-repo `SetMovable` sweep that proves a frameless addon — **unless unticking Lock frame
       already shows the display with its placeholder content** (for a display made entirely of
       player-authored content, the player's content with its edit chrome, preview-mode, v2.129.0),
       in which case Lock frame is the switch and a Test mode row, a `test` verb or a state argument
       on `unlock` would be the finding (a one-shot value hold at `/<slash> debug hold <value>
       [secs]` is not, `options-ui-§15`). Otherwise its absence, a test mode that is only a one-shot
       verb, its switch drawn as a button or hand-written, a test mode that survives the start of
       combat or can be started during it, or, from v2.129.0, a test mode or unlocked view that a
       stored visibility rule keeps hidden out of combat, is anti-pattern #80. A
       frameless addon omits the row and is compliant.
       **Sim mode is required in every addon with an in-game simulator** (options-ui-§15, v2.99.0):
       `grep -rn 'RunVerb\|isSimMode' --include='*.lua' core modules settings` finds the `sim` verb
       and the launcher's `isSimMode` / `toggleSim`; the addon's `MasterControls` spec then passes the
       same pair, so the composer draws *Sim mode* next to *Test mode* (next to *Lock frame* where
       unlocking is the preview). Read the pair: the toggle is the handler `/<slash> sim` and the
       launcher call, never a copy, and the accessor reads the live window and session together
       (`sim:IsPanelShown() or sim:IsActive()`, or the host's equivalent, v2.100.0), so nothing is
       stored; the toggle, while that accessor answers true, stops a running session and hides the
       window, and otherwise does what the bare verb does; and the host re-reads the box and the
       launcher on the sim window's show and hide as well as on its session listener. A missing row,
       a hand-written one, a button, a copy of the handler, a stored value, or an accessor that reads
       the session alone is anti-pattern #112. An addon with no simulator draws no row and is
       compliant. That the box follows a window or session opened or closed elsewhere, and that a
       refused start leaves it unticked, is the owner's in-client smoke.
       **Then check the marker** (`preview-mode`, v2.86.0). With the explicit test mode on, every
       display drawing sample data shows a visible, localized text marker, and it stays visible in
       every layout option the display offers in which the sample data shows: header off, compact.
       A display minimized with its header hidden shows no sample data and owes none. Read the code
       path that hides the header or title and confirm the marker does not ride it. Placeholder
       content whose visible text names the test is a marker. An addon whose test mode is the
       unlocked view owes no marker under this rule. **Which rule binds depends on the vendored
       tag** (preview-mode, *Where the strip sits*, v2.110.0). On `LibKa0s v1.103.0`+ every window
       and every **HUD display** (bars, icons, grids, containers and HUD text with no window chrome)
       drawing test or simulated data carries `Widgets.TestStrip`, placed through its docking:
       in a window directly under the title bar, full width, above tabs, a filter bar and the body,
       with everything below the title bar moved down by `TEST_STRIP.HEIGHT`; on a HUD display on its
       top edge, outside it, flipping under its bottom edge when the top would leave the screen. A
       window or HUD display with no strip is #97; a strip anywhere else (the measured shape: between
       a filter bar and the body), or one the host anchors itself (a `SetPoint` on the strip in host
       code), is #118. Read it from code: the strip's constructor call and its dock option, and no
       host `SetPoint` on it. On that tag, also read `preview-mode`'s widenings: a HUD display whose
       drag handle shows with the mode's marker word ending its label is marked by the handle
       (unlocked from v2.114.0; locked with its drag refused from v2.129.0, while a locked handle
       that still accepts a drag is #97); a toast or a transient call-out carries the mode's tag in
       its own text instead of a strip (v2.129.0); a test-mode flavor or a one-shot preview wears the
       amber strip naming itself (from the addon's first release after v2.129.0); and a window or
       panel the test mode alone puts on screen owes the marker even while it draws live data
       (v2.129.0). Below that tag the v2.109.0 reading holds and the move is a re-vendor
       item, not a finding (a strip the host already places where the rule puts it, under the
       title bar or on a HUD display's top edge, is compliant): a HUD display **MAY** go unmarked, a filter-bar window not using
       `Widgets.TestStrip` on `LibKa0s v1.75.0`+ is a **SHOULD** finding (standalone-windows), and a
       window with no filter bar may mark the mode with a title badge. Under either reading a
       window, whatever the addon calls it, is bound, an unlocked drag strip's tag is not this
       marker, and a host-built copy of the strip is #47. With the strip shown, confirm that the header
       carries no word for the same mode, and that the word does come back when the window is
       minimized or degraded (no Widgets library) where it has those states (`preview-mode`, *One
       marker per mode on screen*, v2.87.0); the word said twice is #97. On `LibKa0s v1.134.0`+ the
       minimized word on a window that folds through `W.Fold` is the fold's own marker (`preview-mode`,
       *A minimized window keeps a marker*, v2.133.0): the fold's spec carries `marker = { mode = ... }`
       and the host calls `fold:RefreshMarker()` where its mode changes
       (`grep -rnE 'modeBadge|marker *= *\{|RefreshMarker' --include='*.lua' core modules settings`);
       a hand-built folded word (a `modeBadge` FontString, a mode suffix on the title) is a
       preview-mode finding on that tag and a re-vendor item below it. A window behind a host fold
       (`minimize.get` and `onClick`, ruling D1) keeps its own word and is not graded here. A simulator host whose
       window carries a test strip and does not mark its session with a sim-flavor strip
       (`kind = "sim"`, `LibKa0s v1.76.0`) is a **SHOULD** finding below `LibKa0s v1.103.0` and a
       **MUST** finding (#97) on it, where a HUD display drawing simulated data owes the sim strip
       too. A missing, hover-only or layout-hidden marker is #97. Behavior is confirmed only by the
       owner's in-client smoke, never by the auditor.
       **Then check the footer** (standalone-windows, *The footer* and *Window chrome geometry*,
       v2.110.0), on every window that draws a band along its bottom edge carrying a status line.
       On `LibKa0s v1.103.0`+ it is built with `Widgets.Footer`: find each footer's construction and
       confirm it is the library's call, that the host draws no fill texture, divider or font strings
       of its own for it, that its height is the library's 24 px rather than a number of the host's,
       and that the body's bottom inset reads `FOOTER.HEIGHT`. A grep for named constants alone
       misses a literal, so read the code as well. First list the names
       (`grep -rnE 'FOOTER_H|footerH|FOOTER_HEIGHT' --include='*.lua' . | grep -v '/libs/' |
       grep -v '/tests/'`: every hit is a local read of the library's `FOOTER.HEIGHT`, never a
       number). Then list every height and bottom anchor the host's window code sets
       (`grep -rnE 'SetHeight\(|SetSize\(|"BOTTOM(LEFT|RIGHT)?"' --include='*.lua' . | grep -v '/libs/' |
       grep -v '/tests/'`) and read each hit on a footer frame or on the body above it: the
       footer frame is never given a height of the host's (a `SetHeight(22)` or a `SetSize` with a
       literal height on it is #118), and the body's bottom anchor offset is `FOOTER.HEIGHT` or a
       sum built from it, never a raw number (a `SetPoint("BOTTOMRIGHT", f, "BOTTOMRIGHT", -1, 23)`
       or a local `= 24` it reads is #118). Then confirm that a resize grip sits
       in the footer's bottom-right corner. A hand-built footer, a filled band, another height or a
       grip outside the corner is #118 (and a host copy beside the library's is #47). Below that tag
       a footer is a re-vendor item, not a finding. That it looks right under each skin is the
       owner's in-client smoke.
       **Then check tooltip placement** (standalone-windows, *Tooltip placement*; launcher-§7;
       v2.112.0), on every window, HUD display, open dropdown menu the addon draws, and the minimap
       button. Settings pages in Blizzard's Settings canvas and any tooltip whose placement the
       client's own code decides are out of scope and are not graded (owner ruling of 2026-11-15,
       v2.112.1): an entry of a menu the client's menu system draws (`MenuUtil.CreateContextMenu`,
       the launcher's options menu, a dropdown on the client's templates), its tooltip placed by
       `MenuUtil.SetTooltip`, and lines added to a tooltip the client anchors. List every anchor
       the addon's own code sets
       (`grep -rnE 'SetOwner\(|ANCHOR_|GetCursorPosition' --include='*.lua' . | grep -v '/libs/' |
       grep -v '/tests/'`), and classify each hit by the element it serves. A body element (a row,
       a card, a control inside one, a HUD bar or icon) is compliant when the tooltip is placed
       beside the whole window group (a docked companion panel included, a HUD's whole display),
       right when it fits and else left, its top level with the element, 2 px out. A chrome element
       (title bar, strip, tab, filter bar or toolbar and its controls, footer line or mark,
       resize grip, a modal's controls; anything else is body) is compliant when it is attached
       and centered, 2 px above it, and below it only without room above (v2.113.0); before the
       addon adopts the placers, a host tooltip centered 2 px below a top-chrome control, v2.112.0's
       side, is compliant too. Any `ANCHOR_CURSOR` or `ANCHOR_CURSOR_RIGHT`, a cursor-following `OnUpdate`, a
       corner anchor (`ANCHOR_RIGHT`, `ANCHOR_TOPRIGHT`, `ANCHOR_TOPLEFT` or a mirror) on a chrome
       control, or a body tooltip owned by the row at a flat anchor that lands on the window is #119.
       That holds on any `LibKa0s` tag, because the rules bind now and only the library route waits.
       The surface is `LibKa0s-Tooltip-1.0` (`LibKa0s v1.105.0`), and moving onto it is owed at the
       addon's **adoption**, not its re-vendor (v2.113.0, library-stack-§7, *What a re-vendor owes
       and what adoption owes*): before the addon adopts it, a host placement that already matches
       the rules is compliant and the open LibKa0s#92 adoption is reported, not graded; once it has
       adopted (it calls `PlaceBeside` / `PlaceAttached`), a host placer beside the library's is
       #47. A minimap button's tooltip left to LibDBIcon-1.0's own `getAnchors` is compliant below
       `LibKa0s v1.105.0`, whose launcher adds the gap itself. Where it actually opens on screen is
       the owner's in-client smoke (the `docs/smoke-tests.md` line the section requires; its
       absence is a finding).
       **Then check TooltipBlock's line roles** (library-stack-§7, *TooltipBlock's line roles and
       rules*; v2.137.0, SHOULD, from `LibKa0s v1.138.0`). Where the addon calls
       `LibKa0s-TooltipBlock-1.0` (`grep -rn 'NewBlock\|HookType' --include='*.lua' . | grep -v '/libs/'`),
       read how its lines are colored and sized: through the block's roles and its rules is
       compliant; a tone or size table of the addon's own (a `TONES` or `SIZES` map, `gtip.*` tokens
       picked per line at the call site) or one-pixel dividers hung by hand beside the block's rules
       is a **SHOULD** finding. A meaning color on a line (an item quality, a gain or loss) is not.
       From `LibKa0s v1.146.0`, a block that opens with a title and divider of its own instead of
       `block:Header` is a **SHOULD** finding too (library-stack-§7, *The shared header*; v2.146.0).
       From `LibKa0s v1.147.0`, so is a header or a closing key hint without the library's small gap
       (`block:Header`, `block:Hint`), or with a blank line of the addon's own there
       (library-stack-§7, *The small gaps*; v2.149.0).
       Character Ledger, Search Master, Loot History and TradeCraft owe it from their re-vendor of the
       tag (ruling R16); any other addon at its adoption.
       **Then check the v2.113.0 adoption rules, each only where the addon has adopted its
       feature** (library-stack-§7, *What a re-vendor owes and what adoption owes*). Read adoption
       from code: `D:Report` / `:Report(` calls for the report seam, `HeaderButtons(` for the
       title-bar strip, `Sim.Sample` / `SAMPLE` for the sample characters, `extraEntries` on the
       launcher descriptor. Where it is not adopted, list the open adoption issue (LibKa0s #79,
       #86, #87, #92) in `02_DEVIATIONS.md` as owed-at-adoption, with no severity, and grade
       nothing under that rule. Where it is: every multi-line report goes through `Report` with
       one chat pointer and none prints to chat, and no `DevTools_Dump` call remains
       (`grep -rn 'DevTools_Dump' --include='*.lua' . | grep -v '/libs/'`), the stub carries
       `Report` and `Serialize`, and the suite carries debug-logging-§15's cases; every window's
       marks read extras · settings · close through the strip, with a settings mark unless the
       window is a companion (`companion = true`, v2.119.0) or a `settingsOptOut` reason is passed, each window's `owner` equals the launcher's `name`, every
       title-bar control carries a tooltip, and every one rests in `icon.tint` and lights `text.link`
       (the close `close.hot`), a state toggle keeping its state colors; where the addon has adopted
       skins and the floors (LibKa0s#82, #84), every list's section headers paint `list.header.bg`,
       no owner token for a band, a hover or a stripe defaults fainter than the library's, every
       footer button keeps its glow and hovers by the skin's tokens (a plain one's label in
       `btn.hover`, a primary one's fill in `btnPrimary.hoverBg` with its label kept), and no
       owner token for a title-bar or footer-button hover, a primary's `hoverBg` included, sits
       under 20 ΔE00 off its rest in any skin (standalone-windows, *Title-bar controls* and
       *The footer*);
       every shipped sample identity follows preview-mode's rules 1 to 5 (no real realm, no
       real-looking `Name-Realm` pair, `Sample`/`Mock` names, never through `L`); from the
       addon's re-vendor of `LibKa0s v1.113.0`, rule 6 (v2.120.0): every named sample person comes
       from `Sim.Sample` or `Sim.SampleCrowd`, and
       `grep -rnE '"(Sample|Mock)[a-z]+' --include='*.lua' . | grep -v '/libs/\|^\./tests/'` finds no
       person the addon types itself, read each hit (a guild name the library's rows do not carry
       is not one); an own list or a library-absent copy of the library's rows is #128, and below
       that tag it is a re-vendor item, LibKa0s#104; at most two
       `extraEntries`, each a verb's own handler, no duplicate of a built-in entry and no settings
       shortcut, listed in `ADDONS.md`'s launcher column. A re-vendor to `LibKa0s v1.105.0` alone
       is never a finding under any of them; the re-vendor's own items (stub members, loader lines,
       `settings` on the icons line) are checked as re-vendor items.
       **Then check which marks each window owes** (standalone-windows, *Which marks a window
       owes* and *The drag strip's marks*; v2.115.0, owner rulings of 2026-11-19), on every window
       header, on any `LibKa0s` tag, and on every HUD drag strip from the addon's re-vendor of
       `LibKa0s v1.107.0` (below); a hand-built unlock strip owes the same settings mark or waiver
       row on any tag from v2.128.0. Name the primary windows from `ADDONS.md`'s launcher
       column (the *Show window* parenthesis, and every display the *Locked* entry moves) and read
       each header's construction (`HeaderButtons(` and any hand-built title bar): a primary window
       carries the close, the settings mark and a lock mark whose click reaches the same seam as
       `/<slash> lock` and the launcher's *Locked* entry; every other window carries the close. Then
       read every footer and bottom button row: a close, settings, lock, minimize, collapse or
       resize-toggle control there is #121 (the corner resize grip is not one). A missing mark or a
       footer window control is graded only where the addon's `docs/ARCHITECTURE.md` →
       `## Documented deviations` carries no row naming the window and the mark; with a row it is a
       ratified waiver, and without one the finding is the missing row (#120). Where the addon
       vendors `LibKa0s v1.107.0`+, every `DragHandle` draws the settings mark, any close it passes
       (`onClose`) hides or disables its display, and no host `tooltipPlace` hook places the strip's
       own tooltip (`grep -rn 'tooltipPlace' --include='*.lua' . | grep -v '/libs/'`): a strip
       breaking any of these with no register row is #122. The close itself is optional from
       v2.125.0 (owner ruling Q5 of 2026-12-01), so a `DragHandle` with no `onClose` is not a
       finding. Below that tag the strip is a re-vendor item.
       Then, where a display has adopted the anchor's place spec (`grep -rn 'place *= *{'
       --include='*.lua' . | grep -v '/libs/'`, `LibKa0s v1.123.0`+), check it against
       standalone-windows, *The unlock anchor* (v2.125.0): an `extent` that measures the
       display, no `side` override against the growth without a reason in a comment, the test
       strip docked with `dock = "anchor"`, an `onDrop` that saves the record as given, and
       no `snap` unless the host chose it. A display not yet on the place spec is not graded
       under it.
       Then read every unlock strip's right-click (v2.118.0): where the addon vendors
       `LibKa0s v1.111.0`+, a `DragHandle` passes no `onRightClick`, or one that calls the same
       function as its settings mark (`grep -rn 'onRightClick' --include='*.lua' . | grep -v '/libs/'`,
       then compare each with the spec's `settings` / `onSettings`); on any tag, an unlock strip the
       addon draws itself calls its settings mark's function on a right-click. A strip that ignores a
       right-click while it carries a gear, or opens another target than the gear, with no register
       row, is #123. Below `LibKa0s v1.111.0` a `DragHandle` strip that ignores it is a re-vendor item.
       Then classify every window as a companion or not (v2.119.0, standalone-windows, *A companion
       window carries no settings mark*): a companion is owned (it opens only from a control on, or
       attached to, one other frame), bound (it shows only that frame's content, closes with it and
       keeps no saved position) and not a display. Where the addon vendors `LibKa0s v1.112.0`+, every
       non-companion window's title bar carries the settings gear unless a register row waives it,
       and no companion carries one (`grep -rn 'hideOnSettings\|companion\s*=\|settingsOptOut' --include='*.lua' . | grep -v '/libs/'`,
       then read each window's opener and its saved position). A missing gear with no row, or a
       companion with a gear, is #124. Below `LibKa0s v1.112.0` both are re-vendor items. A title
       bar's right-click is not graded under #123.
       Then check the minimize mark (v2.132.0, standalone-windows, *The minimize mark*). On any tag,
       no setting, slash verb or launcher entry hides a window's title bar, always, on hover or
       until moused over (`grep -rniE 'titleBar|title ?band|show ?title' --include='*.lua' . | grep -v '/libs/'`,
       then read each hit); one that does is #133, and its removal owes a migration to shown.
       Where the addon has adopted the stock mark on `LibKa0s v1.133.0`+
       (`grep -rn 'minimize *= *{\|\.Fold(' --include='*.lua' . | grep -v '/libs/'`), list every
       window with a title bar, a HUD display with a permanent title band included, and drop the
       carve-outs (a companion, popup, dialog, confirm, copy or export box, one-row control window,
       inline attachment, always-docked window, title-less HUD display, host-specific compact view);
       each remaining window passes `spec.minimize` to `W.HeaderButtons` with one `Fold`, or a
       host fold behind `minimize.get` and `onClick`; its `get` / `set` read and write a profile
       key; its size write skips while folded; it passes `secure` where it hosts secure children;
       and a docked window hides the mark while docked. A breach with no register row is #133. Before
       adoption a window without the mark is an adoption item tracked by LibKa0s#139, not a finding.
       Then check the fade (v2.133.0, standalone-windows, *Fading in and out*), where the addon vendors
       `LibKa0s v1.134.0`+ (below it, a window that blinks is a re-vendor item, not a finding). List
       every standalone window the addon builds and every HUD display, and read each one's show and
       hide paths (`grep -rnE ':(Show|Hide|SetShown)\(|Fade(Show|Hide|SetShown|Toggle|Shown)\(|\.Fader\(' --include='*.lua' core modules settings`):
       each goes through `W.FadeShow` / `W.FadeHide` / `W.FadeSetShown` / `W.FadeToggle` or a
       `W.Fader`, with `W.RegisterFade(addonName, ...)` called once in `OnInitialize`; no bare `Show`
       or `SetShown` reaches a routed frame; every toggle, verb branch, launcher tick and open-state
       check on a routed frame reads `W.FadeShown` or `fader:IsShown()`, never `frame:IsShown()`; a
       display with an opacity setting passes `alpha` or calls `SetRestingAlpha`; no frame toggled
       per update tick (an aura icon, a row, a bar inside a display) is routed. Any hand-rolled fade
       (`grep -rnE 'UIFrameFade(In|Out)|CreateAnimation\("Alpha"|SetAlpha\(' --include='*.lua' core modules settings`,
       then read each hit; a resting-alpha `SetAlpha` on a frame the fader does not route is not a
       finding) is #134, and so is each breach above with no register row. How the fade looks is the
       owner's in-client smoke.
       Then check locking (v2.134.0, standalone-windows, *Locking*; frame-layering-§2), where the
       addon vendors `LibKa0s v1.135.0`+ (below it, a grip on a locked window is a re-vendor item, not
       a finding). List every resizable window (`grep -rnE 'MakeResizable|SetResizable\(|StartSizing\(' --include='*.lua' core modules settings`)
       and keep those with a lock (a lock mark, the *Lock frame* row's lock, a per-window lock). Each
       one's grip is built by `Core.MakeResizable` with `isLocked` reading the one stored lock the
       row, the verbs and the launcher write (no second flag, no hand-built grip, no `canResize` alone
       refusing a press while the grip shows); the lock's one handler calls `grip:Sync()` or
       `Core.SyncResizeGrips(addonName)`, and every route that writes the lock (lock mark, *Lock frame*,
       `lock` / `unlock`, launcher *Locked*, a profile switch, *Reset all settings*) reaches that
       handler; a fold's expand leaves a locked window's grip hidden. The suite carries the lock,
       unlock and fold-while-locked case, and `docs/smoke-tests.md` one row per such window (lock:
       the grip is gone and the corner does not resize; unlock: it is back; fold and expand while
       locked: it stays hidden). Each breach with no register row is #135; a window with no lock that
       keeps its grip is not one. That the grip hides in the client is the owner's in-client smoke.
       Then check the title text (v2.135.0, standalone-windows, *Title text*), on any tag. List every
       window title the addon sets and every title it hands a library window
       (`grep -rnE 'title *=|SetTitle\(|\.title:SetText\(|BRAND' --include='*.lua' core modules settings`,
       then read each hit; include the debug console, perf panel, sim panel, copy or export
       descriptors and every icon browser: grep `IconChooser\(|\.Lease\(` too, since a chooser spec
       with no `title` falls back to the branded settings `parentTitle`). Each reads the bare name, `<Name> · <View>`, or the name with its existing sim
       or test word, from the plain-name constant (`BRAND_SHORT`) or a localized bare string, never
       `Ka0s <Name>` and never the `BRAND` constant; and `BRAND` still feeds the places the brand
       stays (the settings category and page headers, `BINDING_HEADER_<FOLDERUPPER>`, the launcher
       `label`, the console's `brandName`), with the TOC `## Title` still branded. The suite carries a
       case per titled window asserting the bare name, and `docs/smoke-tests.md` a row reading each
       title bar. A branded title, or a brand dropped from a place that keeps it, with no register row
       is #136; a missing `BRAND_SHORT` alone is a SHOULD note, not #136.
       Then check the tab strips (v2.143.0, standalone-windows, *A window's tab strip draws no line
       under it*), on any tag. List every tab strip in the addon's own windows, those inside a tab's
       body included (`grep -rnE 'Skin\.Tab\(|SetTabSelection|underline' --include='*.lua' core modules`),
       and every thin line (`grep -rnE 'Divider\(|SetHeight\(1\)' --include='*.lua' core modules`), then
       read where each line is anchored: judge by what is drawn, not by the variable's name. A line
       along a strip's bottom edge with no register row is #149. The selected tab's own underline, a
       filter bar's or column header's own look, and the settings panel's hairlines (options-ui, the
       library's) are not.
       **Then check the simulator** (`preview-mode`, *The in-game simulator*, v2.86.0), where the
       addon ships one (a `sim` slash verb, or a `Sim:New` / `NewSeam` call). Read each from code:
       built on `LibKa0s-Sim-1.0` when first shipped on `LibKa0s v1.75.0`+ (the adoption check
       above); `NewSeam` called in a setup file loaded straight after the compat family, and no
       module capturing a `Compat` member in a local
       (`grep -nE 'local [A-Za-z_]+ *= *[A-Za-z_.]*Compat\.[A-Za-z]'`); the
       descriptor's `refusal` refusing while stood down (by hold, slash-commands-§7), while the
       explicit test mode is on (not while an unlock-is-preview display is unlocked, where the
       session's data replaces the placeholder until stop, v2.129.0), and in combat, an instance or a group (an instance or group refusal waived under
       preview-mode's stated condition, named in a comment at the check and in the sim spec, is
       compliant, v2.129.0); every outward member (chat, whisper,
       addon message, trade) in `opts.guarded`; no write to the SavedVariables tables from a
       simulated event's path, and no position store (`d.panel` carries no `store`); every module the
       session touches registering an `OnStopGuarded` or `OnStop` cleanup, and every timer inside
       the simulation a `sim:After`; the session marked on screen by the major's step panel, built
       pinned (`close = "session"` or `close = false`) where no strip is certain to stay up for the
       whole session (preview-mode, v2.129.0), the host never reaching the panel's frame, and shown
       on every start
       (v2.120.0): from the addon's re-vendor of `LibKa0s v1.113.0` (on any tag for a simulator
       the addon runs itself), read every start route, `sim start <scenario>`, the panel's Start,
       the launcher's *Sim mode* entry, the Master-controls checkbox and any host `sim:Start`
       call, for a `HidePanel` after it or a start that bypasses the session's own; a start that
       plays with the panel hidden is #126, and below that tag a re-vendor item, and, below `LibKa0s v1.103.0`,
       no simulation anchor, badge or strip over a HUD display other than a sim strip the host
       already docks where preview-mode's HUD rule puts it, which is compliant there and not
       graded (#97, v2.93.0; v2.112.2), while on that tag
       each HUD display drawing simulated data carries the docked sim strip, the step panel staying
       (preview-mode, *Where the strip sits*, v2.110.0); a single `sim` feature-verb row, the launcher's *Sim mode* entry
       and the Master-controls *Sim mode* checkbox on one handler, and no key binding for it
       (v2.99.0; the checkbox is the Master-controls check above, #112); host
       fields on the host's own table, never on the library instance; and a suite that asserts
       `seam:Unwrapped()` is empty. Each missing one is a **MUST** finding against preview-mode; an
       unmarked session is #97 as well. Behavior is the owner's in-client smoke.
       **Then check the release re-look** (`preview-mode`, *Kept current at every release*,
       v2.87.0). Find the newest release bundle: the newest `docs/automated-tests/*/manifest.json`
       whose `release` is not null (from v2.151.0 it is made before the bump, so it MAY name a version not
       yet tagged). If that release is the addon's first after v2.87.0 or a later
       one, its `ANALYSIS.md` **MUST** carry `## Preview and simulation data` with one of the four
       answers and a list of the files reviewed. A missing section, a missing answer, or *Not
       applicable* in an addon that has a test mode or a simulator is a **MUST** finding against
       preview-mode. *Deferred* with no reason is a finding; *Deferred* with a reason is compliant,
       and two consecutive *Deferred* answers **SHOULD** be raised as a **low** finding. Releases
       before v2.87.0 owe nothing and are never backfilled (automated-tests-§5). Whether the data
       is actually current is the owner's judgement, and the auditor does not re-rule it.
       **Then ask for the migration.** `General visibility` is a four-value dropdown, and an addon
       that shipped a *show only in combat* **boolean** at that path has changed the stored type. A
       row whose type changed with **no** raised `NS.SCHEMA_VERSION` and **no** migration step in
       `Database.lua`'s runner (savedvariables) is a finding in its own right, graded at least
       **medium**: the panel reads a stored `true` as an unrecognized dropdown value on every
       existing install, so the addon silently loses a setting the player already made. The
       migration is `true` → `inCombat`, `false` → `always`. Cite the runner's `file:line` and the
       version it raised the target to as the evidence that it exists; adopting the *name* `Master controls`
       moved a `group` and needs no migration, and the two must not be confused for each other.
     - **(c) Every color row has its class-color companion beside it (options-ui-§17).** Grep the
       schema for color rows and, for each, require its companion — a `Use class color` bool or a
       color-mode dropdown whose values include `class` — as the **next** row in declaration order,
       so it lands in the right-hand column. Then check the declaration: the color row carries
       `classColorSource` (the companion need not), and its value is checked against what the
       drawing code actually means
       (cite the `file:line` where the render path decides whose class it reads — a control stored
       under a per-unit path that draws the player's own spells is `player`). Finally read the
       resolver: one function, the stored alpha used under both modes, a resolved class ahead of the
       skin's color, and an unresolvable class falling through to the skin's color while *Use the
       skin's color* is on, else the stored swatch (v2.119.0; `Core.FollowColor` from `LibKa0s v1.112.0`).
       Then read each preview, unlock, test and sim path that draws a unit-scoped color for an absent
       unit: it resolves its stand-in's class (`standIn`), and a live surface repaints on its unit's
       change. A break of either is #125 (options-ui-§17, *The precedence* and *A preview shows a class*). A literal gray or white fallback is at least **medium**
       — it is user-visible and reads exactly like the setting not working. Palette-definition
       swatches (one color per statistic, per rarity, per category) are exempt and are the only
       exemption.
     - **(d) No `disabledIf` on a color row while it is still read (options-ui-§17).** One grep over
       the schema files, then read each hit's condition. A `disabledIf` that holds while the row's
       class-color companion is on is a finding (#74), because the row is still read for its alpha, so
       graying it tells the player something untrue. A condition under which no part of the swatch is
       read (its feature's own switch off, another drawer replacing the surface, a companion that
       supplies the whole color) is allowed from v2.122.0; cite the read that proves it unread.
     - **(e) Ordering is a drag (options-ui-§18).** One grep for the paired chat-scroll arrow art in
       a settings file:

       ```sh
       grep -rn 'ScrollUp-Up\|ScrollDown-Up' --include='*.lua' settings/ | grep -v '/libs/'
       ```

       Any hit over a stored array is a finding, and so is a `MoveUp`/`MoveDown`-shaped handler or a
       numeric position field. Where the shared reorder list **is** used, check the split instead: a
       consumer drawing its own row fill, border or handle, a control placed left of the handle, a
       list of unequal row heights, or a drag that can cross a fixed section boundary is the finding.
     - **(f) No hand-written font, border or bar group (options-ui-§16).** Grep the settings files for
       the media picker controls (`Ka0sMedia_Font`, `Ka0sMedia_Border`, `Ka0sMedia_Statusbar`, and a
       leftover `LSM30_*` name for the same kind): on an
       addon whose vendored library carries the composers, the grep is a **finder, not the
       finding**: a hit is a deviation when the rows around it **reproduce a mandated block**,
       which is what its *companions* tell you — a font copy carries size, flags, shadow or the
       color pair, a border copy carries thickness and color, a bar copy carries opacity and
       color. A media row standing alone with **none** of its block's companions is not a
       hand-written group, and the addon-wide **broadcast meta row** — one *All surfaces* control
       whose `onChange` fans out over the composed groups — is the named exempt shape
       (options-ui-§16). Audit it against §16's five bounds instead: one row per media kind, its
       own scope-naming subgroup and label, a write through the single seam into paths that are
       themselves composed, no companions of its own, and per-surface composed groups behind it.
       Then read each real group's rows in declaration order against the canonical order. Two
       shapes, graded differently: a **reordered** group is low (convention), a **missing** mandated
       row — no border thickness, no bar opacity — is at least low and is reported with the
       **literal it should have replaced**, cited at the render path's `file:line`, because that
       number is the thing a player can see and cannot reach. While in the same files, check that a
       tab mixing control types carries a `subgroup` heading per group, and that no hand-rolled
       colored `Label` is standing in for the shared `Heading`.
     - **(g) One chrome block above the strip, and it is not boxed twice (options-ui-§14).** Per
       page, list what the builder draws into the chrome band and what it declares as schema rows.
       Then the mechanical test: **a page-wide control declared inside a `group` is in the scroll,
       and is the finding — unless that group is the page's FIRST tab and is named `General`.**
       Page-wide means it applies to every tab — the page's picker for the instance it edits, and
       the acts that apply to that instance whole: create, enable, unlock, copy, reset, delete.
       Report it with the tab it currently hides under, because a control that vanishes when the
       player clicks a different tab is what they actually see.

       **The `General` first tab is compliant, and has three conditions to check rather than one**
       (options-ui-§14, v2.40.0). A page whose acts would not fit beside the picker on one band row
       MAY draw them there instead, so verify: the band still carries the **picker** (and the create
       control, where the page has one); the `General` tab is **first**, because the escape rests
       entirely on the page opening there; and **no page-wide control is drawn on any other tab**,
       since acts split across the band and a tab are worse than either shape alone. A `General` tab
       that is not first, or a band left as a bare divider because the picker moved into it, is the
       finding. Do not file the tab itself — that was the rule until v2.40.0 and it was wrong about
       a page carrying six acts. On a page with a **nav rail** (options-ui-§13), read the three conditions with *rail entry* for *tab*: `General` is the rail's first entry, the band spans the rail and the strip, and a rail entry carrying a picker is a second picker and the finding. Two findings share
       this check: a page drawing **two** chrome blocks (a banner plus a separate control band — the
       picker belongs *inside* the one block), and a **second box** around the band's contents. The
       second is one grep over the same builder: an `InlineGroup`, a backdropped `SimpleGroup`, or a
       hand-drawn border wrapping the band's controls is **anti-pattern #72** — the band is already
       delimited by its divider and the content panel's top edge. Delete the box, keep the controls.
     - **(h) A wrapped strip's geometry does not move with the selection (options-ui-§13).** Two
       reads, no live client needed. First, in the vendored library, find the number the strip packs
       its **wrapped rows** by and confirm it is taken from the **unselected** state and cached once
       — a pitch read off "whichever tab was drawn first", or off the selected tab's art, font or
       backdrop, is the finding whether or not this addon currently has a page that wraps, because
       it becomes visible the day a label is added. Note that the row pitch and `TAB_H` are two
       different quantities (options-ui-§8) and that reading the band off `TAB_H` alone is not the
       same defect. Second, the suite — and which suite depends on who draws the strip. A strip
       the library draws (`O.TabStrip`, `O.RenderTabbedSchema`) is pinned by the **library's**
       suite, and the addon **MUST NOT** duplicate that case (options-ui-§13, testing-§8): its
       absence from the addon's suite is compliant and is **not** filed, while a copy of it there is
       the finding. Only a strip the host draws itself owes a case in the addon's suite asserting
       the reserved band **and every row's y offset** are identical for every value of the
       selection. Check what it runs against — a harness that answers **one** height for every
       atlas cannot fail the case, so it is green against nothing and is reported as a **missing**
       case, not a passing one (testing-§12). Name the mutation the case dies under.
     - **(i) A secondary strip lives in the scroll, a nav rail is a first level, and there is no third level (options-ui-§13).**
       Where a page divides one primary tab's content with a second strip, confirm three things from
       the builder: it is drawn as ordinary page content rather than pinned into the chrome band;
       its selection is kept **per primary tab** so returning to a category returns to the subject
       you were on; and that selection is session state, never written to the profile — a stored
       secondary selection is a finding against the same rule that forbids storing the primary one.
       Then check no third level exists, in either of its two shapes: a strip nested inside a
       secondary tab, and a `subgroup` heading used to fake one, which is a finding against
       options-ui-§7's rule that a subsection wanting its own tab should be given one. Where a page draws a **nav rail**, count it as a level: a secondary strip on a railed page is a third level and the finding. Confirm the rail's selection and each entry's active tab are session state (a stored rail entry or per-entry tab is a finding against the same rule), that a rail click is refused in combat by the library with no host guard, and that the page's Defaults restores the active rail entry's rows and nothing wider or narrower.
     - **(j) The landing body is the library's, and nothing is left on a pooled AceGUI frame
       (options-ui-§5, options-ui-§19, anti-pattern #93).** Two greps over the addon's own code,
       vendored `libs/` and `tests/_kit/` excluded. First, the descriptor's `buildMain`: it **MUST**
       call `BuildLandingPage`, and a host function that draws its own logo, tagline or command list
       — an `addLogo`, a `BuildMainContent` that creates a `SimpleGroup` or `Label` for the logo, a
       `LOGO_SIZE` / `GAP_AFTER_*` constant — is a finding against options-ui-§5 (and #47), whether or
       not it currently leaks; a `logoSize` other than 300 is a finding against the same section.
       Second, `grep -nE '\.(frame|content)(:|\)|,)'` over the settings and module files, then read
       every hit that is an AceGUI widget's `.frame` or `.content` passed to `CreateTexture`,
       `CreateFontString`, `CreateLine`, `CreateMaskTexture`, `CreateFrame(…, parent)`, `SetScript` or
       `HookScript`, or passed to `SetParent` by an addon-owned frame (`x:SetParent(widget.frame)`):
       each one **MUST** be undone in that widget's `"OnRelease"` callback (a reparented frame
       re-homed to an addon-owned park frame, `ClearAllPoints`, `Hide`), and a park done only by the
       page renderer before `ClearScroll` is a finding, belt-and-braces beside the `"OnRelease"` is
       not. There **MUST** be exactly one `"OnRelease"` per widget (a second `SetCallback` replaces
       the first) and none on a widget a library maker returned. Anchoring a Blizzard frame **to** a
       widget frame, or reading its size, is not a hit, and neither is the opposite direction,
       `widget.frame:SetParent(addonFrame)`, which AceGUI's own `Release` resets. Report each hit as
       `file:line` with the widget type and whether its release undoes it. A hand-rolled landing body is one root; a leak inside it is
       its dependent, not a second finding.
     - **(k) The Keybindings tab (options-ui-§20, v2.88.0).** For an addon with a root
       `Bindings.xml`: the General page's last tab is `Keybindings`, drawn by `O.KeybindingsTab` /
       `O.KeybindRows` and passed `NS.BINDINGS`; a missing tab, or one that is not the last, is the
       finding. No `AceGUI:Create("Keybinding")`, `SetBinding(`, `SaveBindings` or `KeybindListener`
       in the addon's own code:
       `grep -rnE 'Create\("Keybinding"\)|SetBinding\(|SaveBindings|KeybindListener' --include='*.lua' . | grep -v -e /libs/ -e /tests/`.
       A hit outside a documented secure override-binding path is anti-pattern #98; `SetBindingClick`
       does not match. The General page's Defaults tooltip ends with `O.KEYBINDS_UNCHANGED`
       (**SHOULD**). Owed from the addon's first release on `LibKa0s v1.77.0` or later; before that
       tag it is a re-vendor item, not a panel deviation.
     - **(l) The settings vocabulary and shape (options-ui-§7, §13, §14, §16, §21, §22, v2.88.0).** Each
       hit is a finding against the section named, owed from the addon's next release after
       v2.88.0. Over `settings core modules locales`: `grep -rnE '\((in px|in seconds|sec|s)\)'`
       (§21 units); `grep -rnE '"[^"]*\bMax [a-z]'` (§21 limits);
       `grep -rnE 'label *= *"[^"]*[Aa]lpha'` (§21 opacity);
       `grep -rnE '(group|subgroup|label) *= *"[^"]* & '` (§21 joining); a settings location written
       with '->' or a triangle glyph, or a multiplier tooltip naming bare *General > Master
       controls* in an addon that also has a General tab or rail entry (§21 location strings); a
       button whose `onClick` raises `StaticPopup_Show` and whose text does not end in '…', *Reset
       all settings* excepted (§21); a builder-drawn `Section` or `Heading` over a non-row act, or a
       `subgroup` restating its tab (§7); a row drawn on one page whose `page`/`panel` stamp names
       another page while either page's Defaults tooltip is silent about it (§14, MUST); a band
       whose height changes with the selection (§14, MUST, read from the host's band code). SHOULD
       findings, graded low: a disclosed cross-page stamp that could be re-stamped (§14); a one-line
       tab other than the exempt ones, a strip over eight labels (six on a rail page) (§13); a bar
       surface split over several tabs (§16). Case is read, not grepped: Title Case in a row label,
       tab label or heading is a §21 finding. From the addon's next release after v2.93.0: a group of
       rows that describes one value of a style, mode or kind selector and is drawn (dimmed or not)
       while no selector picks that value is a §22 finding, as is a host `onChange` that re-renders the
       page to hide rows in place of `shownWhen`; read each dropdown whose values own row groups. From
       the addon's re-vendor of `LibKa0s v1.82.0`, a font setting carrying fewer than the whole Font
       block (face, size, color and class color, flags, shadow) is a §16 finding.
     - **(m) Every media picker previews its entries (options-ui-§23, anti-pattern #109, v2.94.0;
       one picker from v2.95.0).** From the addon's re-vendor of `LibKa0s v1.83.0`, adopted or not.
       Code only, `libs/` and `tests/_kit/` excluded:

       ```bash
       grep -rnE '(:|LSM\.)(List|HashTable)\(|LSMValues\(' \
         --include='*.lua' core modules settings
       ```

       The kind is often a variable, and rows usually take their keys from `O.LSMValues` or
       `H.LSMValues`, so the finder matches the calls rather than a literal kind; follow a helper to
       the rows it feeds. A hit on a list that holds no media keys is not a finding. Read each hit: a
       key list feeding a row whose `dialogControl` is a `Ka0sMedia_*` type is compliant,
       and one feeding a row with no `dialogControl`, a plain `Dropdown` or a `LibKa0s-Widgets-1.0`
       flat dropdown, on a settings page or in a window, is #109. So is a hand-built pull-out over those keys. A key
       list used to resolve or validate a value, with no picker drawn from it, is not a finding. How
       the rows look is the owner's in-client smoke.

       From the addon's re-vendor of `LibKa0s v1.84.0`, `Ka0sMedia_*` is the only picker, and any
       hit here is #109: a row naming `LSM30_*` (it draws the picker, but the name is the finding),
       an `AceGUI:Create("LSM30_*")`, or a vendored SharedMediaWidgets:

       ```bash
       grep -rn 'LSM30_' --include='*.lua' core modules settings
       ls -d libs/AceGUI-3.0-SharedMediaWidgets
       ```

       An addon's own window that creates the picker from `lib.__MediaWidgetType(kind)` is
       compliant. On an older vendor all of this is a re-vendor item, not a finding.
     - **(n) The Window tab (options-ui-§24, anti-pattern #134, v2.133.0).** From the addon's re-vendor
       of `LibKa0s v1.134.0`. The General page carries a tab whose `group` is exactly `Window`, and
       its rows are the `O.FadeRows{ base = ..., toolScale = true }` returns, in that order, with no
       label or tooltip rewritten (no `strings` beyond a translation) and the keys in the profile's
       defaults. The fourth row, *Tool window scale*, needs `LibKa0s v1.148.0`: below it a missing
       row is a re-vendor item, and from it a missing row, a fade `source` that does not answer
       `toolScale`, or a host that scales a library tool window itself is a §24 deviation (an export
       dialog that follows Master scale passes `scale` in its descriptor). The addon calls `W.RegisterFade(addonName, ...)` over the same table:

       ```bash
       grep -rnE 'FadeRows|FadeDefaults|RegisterFade|ToolScale|toolScale' --include='*.lua' core defaults settings
       ```

       A missing tab, hand-written fade rows, keys stored outside the profile, or rows drawn with no
       `RegisterFade` is #134. The '(s)' in the slider labels is the library's and is not a §21
       finding. The tab's place (after *Master controls* and the addon's own schema-drawn tabs,
       before *Skin* and *Keybindings*) is a SHOULD. On an older vendor all of this is a re-vendor
       item, not a finding.
     - **(o) Settings coverage and the register (options-ui-§25 to §30, anti-patterns #141 to #144,
       v2.138.0).** Find the addon's newest coverage bundle: the newest `docs/settings/*/` whose
       `04_PLAN.md` has a `Lenses:` line naming `coverage`, or, with none, the newest older
       `docs/settings-coverage/*/`:

       ```bash
       grep -lE '^\**Lenses:.*coverage' docs/settings/*/04_PLAN.md; ls -d docs/settings-coverage/*/
       ```

       With none, coverage has not run: an uncovered element is a **coverage item**, listed in the report
       for the next `/dev-copilot:wow-settings` run, never a #141 finding (§25,
       *Commencement*). With one, read its gap list and the owner's rulings and confirm each ruled gap
       landed: a gap ruled *setting* is a row at the path the ruling names, and a gap ruled *fixed* is
       a row in the register. Then read the register itself: `docs/settings-panel.md` ends in a section
       headed exactly `## Fixed by design` (LibKa0s: `docs/fixed-by-design.md`) holding one table with
       the six columns of §27; a row with an empty *Why* or *Re-open when* cell, a *Why* of taste
       ("looks better", "nobody asked"), or a color or texture literal `Kit.skinValues` already allows
       repeated there is a §27 finding. An element the bundle ruled and the tree no longer covers is
       #141. Whatever the coverage state, check every setting added after v2.138.0 (`git log -p` over
       the schema and defaults files since the addon's first commit on v2.138.0 or later): its
       default reproduces the code it replaced and a test asserts it (§26, #142); its label, tooltip,
       schema path with the same default in the defaults and on the row, `docs/schema.md` line, range
       and units, harness test, smoke row with a blank Result, `onChange` that applies live (or the
       'Applies after a /reload.' tail) and settings-tree line are all present (§28, #144); and,
       where it is read on a hot path (an `OnUpdate`, a combat or unit event, a tooltip fill, a
       per-row paint), it is cached and refreshed by the profile callback and the write seam (§29,
       #143). One grep finds the uncached reads to classify:

       ```bash
       grep -rnE 'db\.profile\.|:Get(Color|Font|Texture)\(' --include='*.lua' modules core | grep -v -e '/libs/' -e '/tests/_kit/'
       ```

       A hit inside a hot-path handler body is #143; a hit in a refresh or `onChange` is the cache.
       A new setting stored in `char` or `global` with no 'Per character: ...' or 'Account-wide: ...'
       tooltip opening is a §30 finding, and *Advanced* placed anywhere but last among the page's
       own schema-drawn tabs (on the General page: after *Master controls* and the other tabs, and
       directly before *Window*, *Skin* and *Keybindings*, §24) is a §30 SHOULD finding.
     - **(p) The panel review (options-ui-§31 to §35, anti-patterns #145 to #147, v2.138.0).** Find
       the newest `docs/settings/*/` bundle whose `Lenses:` line names `words`, or, with none, the newest older
       `docs/settings-review/*/` one. With neither, the review is not yet
       done: list the tabs and rows that would draw a finding as **review items**, never as #145,
       #146 or #147 findings, except for a tab, section, row or label added after v2.138.0, which
       binds from the start. With one, confirm its shape (§35, v2.151.0): `01_INVENTORY.md`,
       `02_FINDINGS.md`, `03_PROPOSAL.md` and `04_PLAN.md`, the last with its `Status:` and `Lenses:`
       lines, each finding citing a rule in `filename-§N` form and ending in one of the owner's rulings in
       `04_PLAN.md`; a fix made with no ruling is a §35 finding. An older `docs/settings-review/` bundle
       is a single `findings.md` with its `Status:` line, compliant as it stands. A bundle never
       needs screenshots, so a missing `captures/` folder or capture checklist is not a finding, and
       one left from v2.138.0 is history, not an open step. Then confirm each finding ruled *fix*
       landed. Read the schema for what binds today: a `group` or subsection named for a module,
       file, key or path, or one of *Misc*, *Other*, *Miscellaneous*, *Extra*, *More*, *Settings*,
       *Options* (#145); a row with no tooltip, a tooltip with no 'Default: <value>.' where §32 asks
       for it, tails out of §32's order, a number with no unit in its label, or a dependent row with
       no `disabledIf`/`shownWhen` and no 'Needs ...' tail (#146); a label or tooltip in a form the
       glossary's *Not* column lists (#147):

       ```bash
       grep -rnE '"[^"]*\b(Alpha|Transparency|Max [A-Za-z]|Frequency|Toggle |Enabled|Border size|Gap)\b' --include='*.lua' settings locales
       ```

       Classify every hit before filing: a composed row's library text is never the host's finding
       (§32, §33), and a gap in it is filed on `LibKa0s`. A section over 12 rows or a tab over 6
       sections with no reason recorded in a settings bundle is a §34 SHOULD finding (no anti-pattern).
       A row label over §35's 40-character budget, counted on the resolved enUS string with its
       parenthesis, is a SHOULD finding against §6 (§35's one layout proxy, no anti-pattern).
     - **Not a deviation:** an addon on a LibKa0s tag that predates the composers, the reorder
       widget or the mandatory strip has nothing to adopt yet. Say which tag it carries (root
       `CLAUDE.md`'s provenance line) and file the adoption as a re-vendor item rather than as a
       panel deviation.
     - **File the strip and the tab rules as one root with dependents** (step 5's rule). An addon
       that has not adopted the tabbed page at all fails (a), (b), the heading half of (f), and
       (g), (h) and (i) — which have nothing to attach to on a page with no strip — as consequences
       of one decision; six roots would sextuple a single finding. The dependents are still listed
       under the root, because the remediation order is theirs.
   - **Check nothing closes Blizzard's settings window in combat, and no host builds a second
     page-level lock (options-ui-§2, options-ui-§13, anti-pattern #88).** Grep the addon's own code,
     vendored copies excluded:
     `grep -rnE 'SettingsPanel|HideUIPanel|ToggleGameMenu|OpenToCategory' --include='*.lua' . | grep -v -e '/libs/' -e '/tests/_kit/'`.
     Classify every hit. A call behind the open function's `InCombatLockdown()` refusal is the
     compliant open gate; a `HideUIPanel` of the addon's own frame is not this rule. A close, hide,
     commit or category switch of Blizzard's settings window reachable while `InCombatLockdown()` —
     from an `OnShow`, a `PLAYER_REGEN_DISABLED` handler, anywhere — is a MUST failure. Then look
     for a second **page-level** lock beside the library's: the host's own cover, an
     `InCombatLockdown()` guard in a tab callback, a page builder or `OnShow` that refuses to render
     in combat, or a close of its own is a finding against options-ui-§13 (tabs) or §2, and the fix
     is to delete it. A setter-level `InCombatLockdown()` gate on a setter that creates, destroys or
     rebuilds frames is **not** a finding, even when only the settings page reaches it: it sits
     under §2's SHOULD, because the library cannot refuse every host-owned callback (a reorder drag
     already in flight when combat starts). The lock
     itself is the library's from LibKa0s **v1.46.0**; an addon on an earlier tag files it as a
     re-vendor item, not as a panel deviation.
     **The same grep answers a second question, so classify each `OpenToCategory` hit twice**
     (options-ui-§2). The open is the library's, and a host **MUST NOT** wire a second one beside it
     — a second place for the ID capture, the ordering constraint and the `pcall` to drift. The one
     carve-out is the **page jump**: a combat-gated open against an ID the host recorded for one of
     its **own** subcategories, to land the player on a named page. Confirm both halves of the
     carve-out before clearing a hit — the ID is a subcategory's and the call is combat-gated — and
     confirm the ID is the integer `:GetID()` returned at registration (or the **second** return of
     `AceConfigDialog:AddToBlizOptions`), never the category object, the frame, or a string written
     over `category.ID`. The string form is the one to look for hardest: it raises nothing and the
     open silently becomes a no-op.
   - **Check the degradation stub covers every member the addon calls.** For each setup file, list
     the members the addon reaches on the library instance (grep the call sites) and confirm the
     library-absent branch answers **all** of them; a stub missing one is not a fallback, it is a
     crash moved to a rarer code path (performance-§1). Three things not to misread as inconsistency:
     (a) the **Options** stub is deliberately **load-completing rather than member-answering** — its
     job is to let the settings page files finish loading (they call members like the shared-media
     value provider inside schema-row literals at file load), so it publishes real-enough load-time
     members and no-ops the rest, and it is **correct** that it does not print an honest line per
     member the way the other stubs do; (b) a stub that deliberately omits a member, with the reason
     written down, is a decision, not a gap — read the comment before raising it; (c) the other
     stub shapes options-ui-§1 names are not anti-pattern #47. A **runtime-completing** stub, for a
     major whose own API document's degradation section prescribes one (today
     `LibKa0s-Schema-1.0` alone, which the feature runtime and host writers both reach), completes
     stored reads and writes, logs no per-write debug line and keeps no console-only count (its
     refusals and `Validate`'s one honest line are part of the shape). `LibKa0s-Compat-1.0`'s **reader arm** answers the
     absent value its API document's absent table gives, with no line, and copies nothing. Its
     **guard arm** re-implements the one-rung `IsSecret` / `CanAccess` / `IsSafeKey` body.
     `LibKa0s-Bus-1.0`'s **untracked-target stub** (its API document's *Worked example*) keeps
     `NewTarget` handing out a private, untracked AceEvent target, answering `nil` only when
     `AceEvent-3.0` is itself absent, hands `Catalog`'s table back, and records and prints nothing.
     A Bus stub whose `NewTarget` answers `nil` while AceEvent is present is not that shape (no
     consumer carries one at v2.64.0): it gets the member-coverage check above like any stub, and
     the report names the receivers it leaves unregistered on the degraded load. On a
     runtime-completing stub or a guard arm, check the comment citing the major's API document,
     and check that the stub logs no per-write line and keeps no count only the debug console
     reads (the bulk bracket's tally, the profile-reset count: debug-logging-§10). A stub's own
     state, such as a latch stub's hold count, is not such a count. options-ui-§1's list is not
     exhaustive: a stub for a major no section rules on yet, such as the collection's
     `LibKa0s-Lifecycle-1.0` stubs, gets the member-coverage check above and nothing from (c).
5. **Catalog deviations** → `02_DEVIATIONS.md`. One row/entry per gap, carrying five things: the **ID**;
   the **section violated**, written as `filename-§N` (documentation-§6 — and by **bare filename**
   for the eleven section files that carry no numbered subsections); the **impact grade**; a **one-line
   description**; and the **fix direction**.

   **Grade by impact, not rule strength.** The grade answers *what can go wrong, and to whom* — never
   *was the word MUST or SHOULD*. A MUST is a statement about how firmly the standard holds a rule; it
   is not a prediction about consequences, and grading the two as if they were the same thing is what
   produces an audit whose High list is mostly documentation.

   | Grade | What earns it |
   |---|---|
   | **High** | Something a **user**, their **SavedVariables**, or their **session** can hit **today**: a crash or Lua error on a reachable path, corrupted or silently dropped saved data, a feature that stops working until `/reload`, a user-visible wrong value, a taint or combat-lockdown failure. |
   | **Medium** | Reachable, but degraded rather than broken — a fallback that is worse than it should be, a wrong or missing message on a path users do reach, a real defect gated behind an uncommon action. |
   | **Low** | Not reachable by a user in the current code: a latent risk, a structural or convention gap, a doc or config file that is wrong. |
   | **Info** | Observation, or a decision recorded elsewhere and confirmed here. |

   A **doc-only or config-only failure is Low or Info even when the rule it fails is a MUST** — and the
   entry **MUST still name that MUST**, so the grade never reads as the rule being optional. A missing
   `## Documented deviations` heading is a MUST failure and it is Low: no user can reach a heading. Say
   both.

   Where a section states its own **applicability condition** or names a **terminal compliant state**
   (architecture-§4, localization-§3, events-frames-taint-§1, events-frames-taint-§8, layout-§1,
   performance-§12), check the condition **before** grading — an addon outside a rule's scope is
   compliant, not deviant, and is not an entry at all. `events-frames-taint-§1`'s carve-out is the
   newest of these and the one most easily misgraded: a private `CreateFrame("Frame")` whose **only**
   job is `RegisterUnitEvent` for a named unit, held on the module or `NS` rather than in a closure,
   unregistered in the module's disable path and re-used across a disable/enable cycle, is
   **compliant** and is not an entry. A frame that misses any of the three conditions, a
   general-purpose private-frame factory, or a frame that has picked up a second job is the entry.
   Its second carve-out, the **boundary watcher**, works the same way: in an addon that embeds **no**
   AceEvent-3.0 at all, one lazily created private frame for non-unit boundary events
   (`PLAYER_REGEN_DISABLED`/`_ENABLED`), fully unregistered on stand-down and listed in
   `## Event Subscriptions`, is **compliant** and takes no register row; the same frame in an addon
   that embeds AceEvent is the entry. architecture-§4's threshold is the other one most easily
   misgraded: the AceAddon object's own event handlers are not a feature module, so a shell that
   registers events and calls its one feature module directly is below it.
   `layout-§1`'s three terminal states work the same way: an over-cap file carrying an issue, a
   ratified row or a scheduled peel is compliant, and what is filed is a breach nothing remarks on.

   **One root, derived dependents listed under it.** Where several observations follow from a **single
   unadopted subsystem or single upstream cause**, file **one root deviation** and list the rest as
   dependents shaped `derived from <ID>`. Dependents are **excluded from the headline tally** and from
   the MUST count. Without this rule one declined subsystem inflates into a dozen rows, the headline
   number stops meaning anything, and the actual decision — adopt the subsystem or record why not — is
   buried among its consequences.

   A dependent **graduates** to a root of its own when **any** of these holds, and the graduation is
   stated in the entry:
   - the root is **closed or accepted** and the dependent survives it;
   - the dependent is reachable by a user **independently** of the root — it would still be a defect if
     the subsystem were adopted tomorrow;
   - the dependent's own impact grade is **higher** than the root's. A High never hides under a Low.

   Report both numbers, never one: the **headline tally** (roots only) and the **total including
   dependents**. A tally whose basis is not stated is the failure this rule exists to prevent.
6. **Back every finding with evidence** → `03_EVIDENCE.md`. `file:line` citations that prove each
   deviation (and each compliance claim). Don't assert without a citation.
   - **Mechanical checks belong here — run, not reasoned about.** Record the command and its real
     output: `luacheck .`, `lua tests/run.lua`, and — for every **Ka0s-owned** vendored library
     (library-stack-§7) — **`diff -r <LibRepo>/<Lib> <Addon>/libs/<Lib>`**, proving the vendored copy
     has not drifted from its source repo. For `LibKa0s` that is
     **`diff -r <LibKa0sRepo>/LibKa0s <Addon>/libs/LibKa0s`** over the **whole folder** (every module,
     not just the ones the addon calls) — where under `media/icons/` the only lines allowed are
     `Only in <LibKa0sRepo>/…` for icons the addon did not declare, and under `media/sounds/` only
     the same lines for voice packs it did not declare, the declared sets checked by step 4's
     icon-subset and sound-subset checks — plus
     **`diff -r <LibKa0sRepo>/testkit <Addon>/tests/_kit`** for the vendored test harness — which
     lives under `tests/`, never `libs/`, because it must not ship. Both **MUST** be empty, the first
     outside `media/icons/` and `media/sounds/`. Diff against the **tag the addon's root `CLAUDE.md` names** — the
     provenance line `Bundles [LibKa0s](…) vX.Y.Z (MIT).` (documentation-§2 item 6) — which is the
     same ref the repo's own vendored-payload gate resolves. **The line missing from `CLAUDE.md`, or
     still sitting in `README.md`, is itself a finding** (anti-pattern #59): since LibKa0s v1.8.1 /
     testkit revision 9 `tests/_kit/vendor_sync.lua` reads `CLAUDE.md` with no fallback, so that
     repo's gate is red. This check exists because drift is otherwise **invisible**: the library's
     suite passes against the library, the addon's suite passes against the stale copy, and **both
     repos stay green** while the two diverge (anti-pattern #45). A non-empty diff is the evidence
     for a #45 deviation; a *missing* file on the addon side is the evidence for **#48**. If the
     sibling library repo is not present on the machine, mark the check **not run** and say so —
     never infer it from the code looking reasonable, and never quietly skip it.
   - **Read the `.luacheckrc` before you quote the `0/0`: since v2.39.0 the test tree is in scope
     (`lint`).** A `0 warnings / 0 errors` line says nothing until you know what it was run
     over. `exclude_files` **MUST** narrow to `tests/_kit/` — the vendored kit, linted in its own
     repo — and nothing wider; a config still excluding bare `tests/` is the finding, and it is the
     finding even where the run is green, since across the collection that exclusion was hiding 308
     test files against 329 source files. The harness global belongs in a `files["tests/"]` stanza
     and **MUST NOT** sit in top-level `read_globals`, where it is a permission the addon's own
     shipped source can reach for. And a tree turned on behind a blanket `ignore` is worse than the
     exclusion it replaced: report the ignore list with the count it suppresses. **A top-level
     `ignore` is a blanket whatever codes it names** (v2.127.0), `212/self` and `212/event`
     included, because it reaches every file: any top-level `ignore` table is the finding, and the
     fix is a per-file stanza for each forced receiver. At v2.127.0 it fires in the three addons
     scaffolded from the old template — Ka0s Search Master, Ka0s Character Ledger, Ka0s TradeCraft.
   - **The complexity gate is sighted, and the kit that sights it is revision 35 or later
     (automated-tests-§3, *The complexity gate is sighted*; v2.74.0).** Read `Kit.VERSION` at the top
     of `tests/_kit/framework.lua`: below **35** the repo's complexity record is **unsighted** —
     `lizard` alone drops whole functions over `#` and its Ruby-like reader's bare `it`, `class`,
     `module`, `begin` and `unless`, so a recorded *"no function above CCN 15"* is an unmeasured claim
     — and the finding is a **re-vendor item**, never a local fix. On 35 or later check four things:
     `{ name = "test_lizard_sighted", dir = "tests/_kit/" }` is declared in `tests/run.lua`; the
     newest bundle's `manifest.json` carries `suites.complexity.blindFiles` and it is **0** (above 0,
     complexity did not pass, and a release cut on that run is a release-gate **MUST** failure) and,
     on kit 41 or later, `suites.complexity.crashedFiles` is **0** (above 0, `lizard` raised;
     complexity did not pass, and the watch list's first line names the file); no
     local hazard scanner (a `#`-on-a-keyword-line case in the repo's own lint-config or prose suite)
     stands in for the kit's gate (anti-pattern #92, testing-§9); and no gate line in root
     `CLAUDE.md`, `docs/testing.md` or `DEPENDENCIES.md` quotes the raw `lizard -l lua ...` command
     where `bash tests/_kit/run-automated-tests.sh --suite complexity` belongs. A repo's first sighted
     run reports functions above CCN 15 that were always there; they are release blockers owed a
     refactor or a ruling, not regressions.
   - **The complexity report is measured, not read.** Run the complexity suite from the repo root
     through the vendored runner, writing nothing —
     **`bash tests/_kit/run-automated-tests.sh --suite complexity --no-bundle`**, which runs the
     standard's fixed invocation over the sighted shadow and prints the warnings, the maximum CCN, the
     function count and any blind files — and compare the result
     against the **latest run bundle's `complexity.txt`** and the watch list in
     **`docs/automated-tests/RESULTS.md`** (automated-tests-§1/§4; `docs/complexity.md` was retired in
     v2.19.0 — an addon still carrying one is pre-adoption, and that is the finding). Record the
     **drift**: which functions crossed a `lizard` threshold or which files entered layout-§1's
     1000–1500 LOC band since the latest bundle, and how stale that bundle's stamp dates it. Never run
     `lizard` over the tree by hand: it is blind in Lua, and its numbers undercount what the runner
     measures. Run the runner **verbatim** — a locally "improved" invocation produces numbers that cannot be compared with
     the recorded run, which is the whole point of the check. A record whose numbers no longer match
     the code is stale (anti-pattern #51); a hand-edited one is worse, because it reads as measured.
     **Staleness is only legible once a row names the commit it measured** (automated-tests-§4), so
     read the newest row's commit cell and its clean/dirty mark first: compare the SHA against
     `git rev-parse HEAD`, and count the distance with `git rev-list --count <sha>..HEAD`. A row with
     no commit cell at all is a **pre-rule** row and is carried forward as *unknown*, which is a fact
     about the record rather than a finding against the addon; what is filed is a repo whose runner
     has been re-vendored at the revision that emits the cells and whose next run still wrote none,
     and a row recorded from a **dirty** tree that is not marked as such. The checkpoint is
     **release, not commit**, so a stale record is a finding about the release process — never a
     reason to flag the addon for failing to gate commits on complexity. If
     `lizard` is not installed on the machine, mark the check **not run** and say so — never reason
     the numbers out from reading the code, and never quietly skip it.
   - **Read the watch list as a decision record, not an inventory.** Count the entries whose
     disposition is **Accepted**, and check the previous runs' `RESULTS.md` rows in git history for how
     many consecutive release runs each has carried that disposition. Three or more is a deviation
     (anti-pattern #53): the entry is owed either a fix or a tracked deviation ID. A watch list where
     **every** entry reads "accepted", or one too long to read in a single pass, is the finding
     regardless of any individual entry's merit — that is a backlog wearing a watch list's clothes.
     Note also that `lizard` counts every `and`/`or` short-circuit as a decision, so a high CCN in Lua
     is usually dense **defaulting or guarding** rather than tangled control flow (performance-§10);
     say which it is when reporting a warned function, because the two carry different risk.
   - **A complexity refactor is audited against performance-§11, not just against the number.** Where
     the diff since the last audit contains refactors driven by the watch list, check for the shapes the
     standard forbids: a body dumped into one helper whose name describes nothing a reader would
     recognize (anti-pattern #52), a dispatch or defaults table built **inside** the function rather
     than at module level — a per-call allocation traded for branches, and worse on any per-frame path
     (#43) — an untested function refactored with no characterization test pinning its prior behavior
     (testing-§13), and `t.k = stored.k or D.k` introduced over fields whose stored `false`/`""`/empty
     set is a user choice (savedvariables-§5, anti-pattern #54).
   - **Check the retention default (savedvariables-§6, v2.153.0).** Where a player-facing setting deletes
     recorded history by age, its default is 90 days, and an addon whose old default was 30 has the
     migration step that moves a stored 30 and no other value. A rebuildable cache, a cap by count and a
     summary kept past its raw records are not findings.
   - **Check the release record against the releasing section (releasing, v2.138.0).** Releases cut
     before v2.138.0 are not re-audited. For each release tag since (`git tag --list '*-release'
     --sort=-v:refname`), check what the tree can show: the tag has the `<X.Y.Z>-release` form and
     sits on the bump commit, or on the `--no-ff` merge that brings it onto the default branch, or
     (from v2.142.0) on the commit that records the post-bump re-run of the check (releasing-§4
     step 7), and
     the tree of the bump commit holds the release run's `docs/automated-tests/<run>/` bundle, its
     manifest naming that version (releasing-§4, automated-tests-§6), and, for a release cut from v2.140.0,
     the pre-release record `docs/pre-release-checklist/<date>/` of the run that cleared it, its
     `00_SUMMARY.md` reading *ready* (releasing-§2, *The record*). Up to v2.150.0 all three are one commit;
     from v2.151.0 they are three, battery, record, bump, and the tag's own tree holds an after-bump
     record with no blocker `owed` and any waiver dated, with a reason, on B11 or one named audit
     deviation (B17) only; the version moved by the level releasing-§3 reads from the commits since the
     previous tag, and was not set to match another addon, a first release excepted, which MAY start at
     the collection's current number (releasing-§1, v2.148.0); the vendored LibKa0s and the quirks blocks
     were current at the tag (releasing-§2.B2, B3, B6, read with `git show <tag>:CLAUDE.md` and the quirks
     files at the tag); every smoke check new between the two tags was cleared at the tag, by
     releasing-§2's *A `Result:` line's state* (B8, `git show <tag>:docs/smoke-tests.md`); a schema change
     between the two tags has its upgrade test (B10); and the version is named in the TOC, the README's
     Version History and every constant (B12). A tag that was moved or recreated, or a version number
     reused for a different build, is a releasing-§6 MUST failure (`git ls-remote --tags origin` against
     the local tags). Do not run `/dev-copilot:wow-pre-release` or `/dev-copilot:wow-release-checklist`
     from an audit: pre-release runs this audit as one of its own steps, so it would loop, the checklist
     is a release step that reads the network and writes its own record, and the audit reports the record,
     not a fresh verdict.
   - **Evidence for a shared-subsystem finding cites the descriptor, not the behavior.** The
     compliance claim for e.g. the debug console is `core/DebugLogSetup.lua:<line>` showing the
     `LibStub("LibKa0s-DebugLog-1.0")` lookup, the descriptor fields, and the stub branch — plus the
     `diff -r` line proving the vendored module is the real one. Do **not** cite the library's own
     source as if it were the addon's implementation, and do not re-audit the library here: it is
     audited in its own repo.
7. **Design the remediation** → `04_TECHNICAL_DESIGN.md`. How to close the gaps: the modules/files to
   touch, the shape of the change, risks, and any ordering constraints. Reference deviation IDs.
8. **Plan the execution** → `05_EXECUTION_PLAN.md`. Ordered, checkable remediation steps grouped into
   sensible sprints, each step tied to its deviation ID(s). This is the hand-off to the separate
   remediation engagement.

## Hard rules

- **Read-only.** The audit produces documents only; it does not change addon code, TOC, or config.
- **Frozen runs.** Never edit a prior `docs/audits/<date>/`; a re-audit is a new dated folder.
- **Sourced findings.** Every deviation cites `file:line` evidence — no unsourced compliance claims.
- **Stable IDs.** A deviation that recurs across runs keeps its ID and prefix.
- **The standard wins.** When this playbook and `standards/STANDARDS.md` disagree on *what* to
  check, the standard is canonical; this playbook governs only *how* the run is structured.
