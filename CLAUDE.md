# CLAUDE.md

Guidance for AI agents working in this repository.

## What this repo is

The **house standard** for the Ka0s World of Warcraft addon collection, plus the four **process
playbooks** the `dev-copilot` plugin consumes — `AUDIT.md`, `AUTOMATED_TESTS.md`, `NEW_ADDON.md` and
`PERF_ANALYSIS.md`. It contains **documents only**, plus one on-demand check script,
`scripts/check-standard.sh`. No addon source code lives here.

Addon audits do **not** run here. An addon's compliance auditing and new-addon scaffolding happen
**in that addon's own repo**, driven by a plugin skill that reads the playbook from here. This repo is
audited and reviewed too (it is in `standards/ADDONS.md`'s documentation-and-tooling table), and it
keeps **its own** frozen `docs/audits/<YYYY-MM-DD>/` and `docs/reviews/<YYYY-MM-DD>/` stores
(documentation-§8, audit-review-history):

- **`AUDIT.md`** (root) — the step-by-step spec for `/dev-copilot:wow-standards-audit`. An addon audits
  **itself**, writing a dated `docs/audits/<YYYY-MM-DD>/` bundle inside **its own** repo.
- **`AUTOMATED_TESTS.md`** (root) — the step-by-step spec for `/dev-copilot:wow-automated-tests`. An addon
  records **itself**, writing a frozen `docs/automated-tests/<YYYYMMDD-HHMMSS>/` bundle inside
  **its own** repo.
- **`NEW_ADDON.md`** (root) — the step-by-step spec for `/dev-copilot:wow-new-addon`. Scaffolds a new addon
  that is born compliant.
- **`PERF_ANALYSIS.md`** (root) — the step-by-step spec for `/dev-copilot:wow-perf-analysis`. An addon
  records **its own** in-game captures, writing a frozen `docs/perf-analysis/<YYYYMMDD-HHMMSS>/`
  bundle inside **its own** repo.

All four are **thin orchestrators**: they say *how* the process runs and defer all substance to the
canonical docs under `standards/`. The plugin lives in a separate repo
(<https://github.com/tusharsaxena/dev-copilot>) and is updated there to consume these files.

The in-scope repos are listed in **`standards/ADDONS.md`** (the roster) and live in their own sibling
repositories under `/mnt/d/Profile/Users/Tushar/Documents/GIT/`, in **three** tables, one per repo
kind: the addons; the **Ka0s-owned library repos**, audited against library-stack-§7's applicability
lists; and the **documentation-and-tooling repos**, audited against documentation-§8's. **This repo is
in that third table.** **Do not modify those repos from here.**

## Layout

```
AUDIT.md                          -- PLAYBOOK: /dev-copilot:wow-standards-audit (per-addon self-audit)
AUTOMATED_TESTS.md                -- PLAYBOOK: /dev-copilot:wow-automated-tests (per-addon test record)
NEW_ADDON.md                      -- PLAYBOOK: /dev-copilot:wow-new-addon (scaffold, born compliant)
PERF_ANALYSIS.md                  -- PLAYBOOK: /dev-copilot:wow-perf-analysis (per-addon in-game capture bundle)
README.md                         -- repo overview + what you can do here
CLAUDE.md                         -- this file
DEPENDENCIES.md                   -- toolchain contract (documentation-§7); git, plus bash and the text tools for the check script; why the rest is absent
docs/ARCHITECTURE.md              -- how this repo is put together + the deviation register (documentation-§3, reduced by §8)
LICENSE
.gitattributes                    -- line-ending policy: the non-client canonical body, LF (line-endings-§2/§5)
standards/                        -- THE STANDARD (living, canonical). Everything supports STANDARDS.md.
  README.md                       -- what's in standards/ + how to rebuild the standard
  EXECUTIVE_SUMMARY.md            -- one-page TL;DR of the standard
  STANDARDS.md                    -- THE STANDARD: index/entry point + the Sections map + the current changelog entry (canonical)
  CHANGELOG.md                    -- every earlier changelog entry, newest first (history, not normative; not in Sections)
  standards/                      -- the standard's sections, one unnumbered file each (layout.md, ...)
  NEW_ADDON_CONTEXT.md            -- new-addon scaffolding pack (NEW_ADDON.md's detail); fetched, never stored
  INDUSTRY_RESEARCH.md            -- research foundation: patterns from 10 reference addons
  ADDONS.md                       -- THE ROSTER: editable list of in-scope addons (standards-process input)
  _raw/_industry/                 -- per-addon raw research reports (evidence for INDUSTRY_RESEARCH.md)
harvests/                         -- frozen collection-harvest bundles, one <YYYY-MM-DD>/ per pass; never edited after the fact
docs/audits/                      -- this repo's OWN frozen self-audit bundles, one <YYYY-MM-DD>/ per run (audit-review-history)
docs/reviews/                     -- this repo's OWN frozen review bundles, one <YYYY-MM-DD>/ per run (audit-review-history)
media/logos/                      -- the Ka0s collection logo art (an addon README displays no logo: documentation-§1)
scripts/check-standard.sh         -- on-demand mechanical gate for the standard's own invariants (LF, executable; not a hook)
```

An addon's audit and review runs live under **that addon's** own `docs/audits/<date>/` and
`docs/reviews/<date>/` (see `AUDIT.md`, and audit-review-history of the standard), not in this
repo. The `docs/audits/` and `docs/reviews/` stores in **this** repo hold only this repo's own
documentation-lane audits and reviews (documentation-§8 applies audit-review-history unchanged),
frozen like any other.

The addon-shaped rules that do **not** bind this repo are granted by the standard itself, in
**`documentation-§8`** — this is a **documentation-and-tooling repo**, and §8 carries its three
applicability lists. Do **not** restate those exemptions as local deviation rows; §8 **SHOULD NOT**s
exactly that, and the three rows this repo used to carry are what prompted the section. Anything that
is genuinely a deviation still goes in `docs/ARCHITECTURE.md` → `## Documented deviations`, which
remains the single home: a deviation not in it is not ratified.

Read order for a newcomer: `README.md` → `standards/STANDARDS.md` → the playbooks (`AUDIT.md`,
`NEW_ADDON.md`, `AUTOMATED_TESTS.md`, `PERF_ANALYSIS.md`) → the rest as needed.

## Conventions

- **`standards/ADDONS.md` is the roster.** It is a **standards-process input** (which addons the
  standard codifies for, and whose current state feeds the next refresh). To change collection scope,
  edit that one file. Don't hard-code the addon list elsewhere; point at `standards/ADDONS.md`.
- **`standards/STANDARDS.md` is canonical.** When docs conflict, it wins. It is the **index/entry
  point**: the normative rules are split into one file per section under `standards/standards/`
  (unnumbered topic names — `layout.md`, `architecture.md`, …), and `STANDARDS.md` carries the
  front matter, the reading guide, the **Sections** map, **Related documents** and the **current**
  changelog entry only. It is **living**: every substantive change bumps the version + date in its
  header and writes that release's entry in its `## Changelog` section, which follows Related
  documents; on the next release the previous entry moves verbatim to the top of
  `standards/CHANGELOG.md`, which holds every earlier entry newest first and is listed under Related
  documents, never under Sections. `standards/CHANGELOG.md` is not at a repo root, so
  documentation-§1/§3's root `CHANGELOG.md` ban does not reach it. When you add, split, or reorder a
  section, update the Sections list in `STANDARDS.md`.
- **Reference sections by `filename-§N` — always.** A whole section is its **bare filename**
  (`architecture`, `audit-review-history`); a subsection is **`filename-§N`** (`architecture-§5`,
  `options-ui-§10`), where `N` is that section's **local** number. The old global `§N.M` numbering is
  retired — do **not** reintroduce it. Preserve these refs when editing, in every doc and in the
  `dev-copilot` plugin.
- **Eleven section files have no numbered subsections and take the bare filename only
  (documentation-§6).** Measured by `grep -c '^### [0-9]' standards/standards/<file>` returning 0, they
  are: `anti-patterns`, `audit-review-history`, `compat`, `lint`, `naming-cheatsheet`,
  `open-evolutions`, `packaging`, `preview-mode`, `public-api`, `standalone-windows`,
  `versioning-git`. **Any** `filename-§N` against one of them is out-of-range by construction and a
  **MUST** fix, whatever the number — an unnumbered `###` heading is not a section number. Where a
  specific passage matters, name its heading in words (*standalone-windows, "The Ka0s window edge"*).
  This repo's own prose is held to the rule it publishes; if one of the eleven ever gains numbered
  subsections, it leaves the list in the same change.
- **The playbooks are thin orchestrators.** `AUDIT.md`, `NEW_ADDON.md`, `AUTOMATED_TESTS.md` and
  `PERF_ANALYSIS.md` describe process and point
  into `standards/` (`STANDARDS.md` as the audit checklist; `NEW_ADDON_CONTEXT.md` as the scaffold
  pack; the `performance` section as the record schema and capture protocol). Keep the *substance* in `standards/`; don't duplicate rules into the playbooks — they drift.
- **Industry research is a standards-process input, not an audit step.** The reference-addon research
  (`standards/INDUSTRY_RESEARCH.md` + `standards/_raw/_industry/`) is a living foundation for
  `STANDARDS.md`; see `standards/README.md` for the rebuild process.
- **Audits are per-repo and frozen.** A `/dev-copilot:wow-standards-audit` run writes a frozen dated
  `docs/audits/<YYYY-MM-DD>/` bundle (`01_CURRENT_STATE` … `05_EXECUTION_PLAN`, with stable per-repo
  deviation-ID prefixes) into the **audited repo**: an addon's audit goes in that addon's repo, and
  this repo's own documentation-lane audit goes in this repo's `docs/audits/`. Reviews follow the
  same rule under `docs/reviews/<YYYY-MM-DD>/`. No bundle is ever edited after the fact. See
  `AUDIT.md` for the structure.
- **Cross-references** use plain relative paths. From `standards/` to a root playbook: `../AUDIT.md`.
  From root to a standard doc: `standards/STANDARDS.md`. Within `standards/`, docs reference each
  other and `ADDONS.md` by bare name.

## Git workflow

- **Default-branch work by default** (versioning-git). Work lands on `master` unless the owner directs
  a changeset to be isolated or it spans several repos; then it goes on `feat/<YYYY-MM-DD>-<topic>`,
  the same name in every repo it touches, merged into `master` with `--no-ff` on the owner's go-ahead
  and then deleted, with any worktree or stash the run created. Pushing a feature branch at an
  owner-authorized checkpoint is the only push without a direct request; merging, tagging and
  releasing wait for the owner.

## Editing rules

- **This repo ships nothing to the WoW client, so it pins LF (`line-endings-§2`).** Its root
  `.gitattributes` carries the **non-client** canonical body — `* text=auto eol=lf`, the `*.sh` and
  `*.py` shebang carve-outs (`line-endings-§3`), binaries marked `binary` — byte-identical to
  `line-endings-§5`'s non-client body. Write LF here. Do not reach for the `dev-copilot` plugin's CRLF
  behavior: the hook reads `git check-attr eol` and follows whatever the repo declares, and what this
  repo declares is LF. The standard it publishes binds it — a standards repo that does not follow its
  own rule is the one thing that discredits the rule. If a file arrives CRLF anyway, that is a
  straggler, not a local convention: `rm <path> && git checkout -- <path>`, then count the bytes
  with `tr -dc '\r' < <path> | wc -c` — it must be `0` here. Not `file <path>`: it reports nothing
  about line terminators for JSON or for any binary, so it passes files it never examined
  (`line-endings-§7`).
- **Run `bash scripts/check-standard.sh` before committing a change to the standard**, and fix
  whatever it reports. It must exit `0`. It checks CR bytes, the `.gitattributes` body, `filename-§N`
  citation ranges, the Sections list, anti-pattern numbering, the version stamps, relative `.md`
  links and, with a `../LibKa0s` checkout beside it, the library counts library-stack-§7 states; `DEPENDENCIES.md` lists the checks and how the script itself is verified. It is deliberately
  **not** a commit hook (see *The two checkpoints*, below). A passing run does not prove the
  documents agree in meaning, so read for that as well. If you change the script, rerun its
  injected-defect checks from `DEPENDENCIES.md` in a throwaway clone.
- Keep documents internally consistent. A change to the standard usually ripples into
  `standards/EXECUTIVE_SUMMARY.md` and `standards/NEW_ADDON_CONTEXT.md`, and sometimes the root
  `README.md` / the playbooks. Update all affected docs together, and bump the standard's version +
  changelog (the new entry in `STANDARDS.md`, the previous one moved to `standards/CHANGELOG.md`).
- **Write in US English.** The standard mandates it for addons (`localization-§5`), and these documents
  follow their own rule: `color`, `gray`, `behavior`, `center`, `canceled`, `-ize`/`-ization` — never
  `colour`, `grey`, `behaviour`, `centre`, `cancelled`, `-ise`/`-isation`. Two exemptions: Blizzard /
  third-party symbols are reproduced verbatim, and `standards/_raw/_industry/` is frozen research
  evidence quoting external addons — leave its wording alone.
- **Never state a doc-set count without naming its members.** A bare count ("root ships three docs")
  is the shape that goes stale silently and gets mis-propagated. Always write the count *and* the
  list. As of v2.154.1 the sets are: **repo root** — exactly three docs plus `LICENSE`: a full
  `README.md`, a stub `CLAUDE.md`, and `DEPENDENCIES.md` (documentation-§1/§2/§7), and **never a
  `CHANGELOG.md`**, which is forbidden at an addon root and required at a Ka0s-owned **library**
  root (documentation-§1/§3, library-stack-§7); the **`docs/` canonical trio** — `ARCHITECTURE.md`,
  `testing.md`, `smoke-tests.md`, where `ARCHITECTURE.md` carries ten mandated sections ending in
  `## Documentation map` (the per-addon doc register) and `## Documented deviations` (the single home
  of a ratified deviation); the **verification-and-record docs** — `test-cases.md`, `performance.md`,
  `perf-analysis/README.md`, `automated-tests/README.md`, `automated-tests/RESULTS.md`, of which the
  first, second, fourth and fifth are unconditional and `perf-analysis/README.md` is required only while
  the performance harness is wired, so an addon holding a recorded performance-§12 exemption ships
  four; and **Tier 1** — `scope.md`, `module-map.md`, `schema.md`, `settings-panel.md`,
  `data-flow.md`, `common-tasks.md`, all six unconditional and under exactly those names, with Tier 2
  (`slash-dispatch.md`, `midnight-quirks.md`, `forever-quirks.md`, `compat-layer.md`, `message-bus.md`, `profiles.md`,
  `debug.md`, `known-limitations.md`, `taint.md`, and since v2.127.0 `forever-probes.md`, required while a Forever port carries an unanswered probe;
  `perf-analysis/README.md` is a Tier 2 member too, its trigger stated under the
  verification-and-record docs above) required per stated trigger and recorded as *Not applicable* in the map when the
  trigger has not fired, except that since v2.68.0 the `docs/debug.md` trigger has fired in every
  addon (the diagnostics dump is a debug surface beyond the default console), so `docs/debug.md` is
  never *Not applicable*, and since v2.117.0 the two quirks files are triggered per client by the
  roster's **Clients** value: `docs/midnight-quirks.md` carries the Retail catalog, client-quirks, as a
  vendored block and is required when Clients includes Retail (client-quirks-§1), and
  `docs/forever-quirks.md` carries the Forever catalog, forever-quirks, and is required when Clients
  includes Forever (forever-quirks-§1), so a dual-client addon carries both, a Forever-only addon only
  `docs/forever-quirks.md` (its `docs/midnight-quirks.md` is a retired name), and a Retail-only or
  port-pending addon only `docs/midnight-quirks.md` (from v2.102.0 to v2.116.0 `docs/midnight-quirks.md`
  was required in every addon), and Tier 3 free-form (documentation-§3).
  `docs/automated-tests/RESULTS.md` is generated, one file overwritten in place — its single-path
  git history is the trend line — and a full run bundle is produced at **release**, never as a
  commit gate (automated-tests-§4/§6). **`docs/complexity.md` was retired in v2.19.0**; if you see
  one in an addon, it is pre-adoption, not a doc to sync.
- **The two checkpoints gate differently, on purpose (v2.21.0).** A **commit** is gated on `lint` +
  the harness and nothing else (testing-§4, unchanged) — a threshold on every commit is routed
  around with `--no-verify`, after which it protects nothing. The **tag** is gated on all four
  suites plus `suites.complexity.warnings == 0`, i.e. zero functions above CCN 15
  (automated-tests-§3, *The release gate*). The runner's exit code is unchanged, because the same
  vendored script is the commit gate; the release gate is evaluated
  from the run's `manifest.json`, for an addon by the pre-release run
  (`/dev-copilot:wow-automated-tests release=X.Y.Z`, then releasing-§2.B4, with `/dev-copilot:bump-version`
  refusing without that ready result, since v2.151.0) and for a library by `/dev-copilot:bump-version`, and a `skip` blocks as NOT EVALUATED rather than reading as a
  pass. Don't restate this as "perf and complexity never gate" without saying which checkpoint.
- Don't invent compliance claims. Findings are evidence-backed (`file:line` citations); keep new
  claims sourced the same way.
