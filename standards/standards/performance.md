> Part of the **[Ka0s WoW Addon Standard](../STANDARDS.md)** — the split standard. Cross-references use the `filename-§N` form (see the index's section map).

## Performance instrumentation & measurement

Every Ka0s addon **MUST** be able to answer *"how much does this addon cost, and is this cost even ours?"* on demand, in a live client, in a form the user can paste back. That question cannot be answered from WoW's built-in Addon Profiler alone: the profiler bills a **shared** library's dispatch frame to whichever addon created it, so enabling and disabling addons moves the blame around, and the first-alphabetical Ace addon in an install absorbs cost that belongs to its siblings. The only trustworthy answer comes from an A/B on the **same fight** with load order and shared-frame ownership held fixed — which is what the harness this section mandates provides.

**Adoption strength.** **MUST** for the **wiring** — vendor the instrumentation lib, create one instance at load, expose the `perf` verb, declare `<Addon>PerfDB`, implement the `suspend`/`resume` contract. **SHOULD** for **coverage** — which hot paths get buckets is genuinely addon-specific, and some addons have almost no hot path. MUST on the wiring is what makes captures comparable across the collection and makes *"run `/<slash> perf` and send me the JSON"* true of **any** Ka0s addon. The wiring MUST has exactly **one** exit, and it is narrow, evidenced and recorded rather than local: an addon that runs no code while the player is in combat may claim the **no-combat-path exemption** (performance-§12), which suspends the wiring but not the whole-folder vendoring, the reserved `perf` verb, `docs/performance.md`, or the release-notes skip line.

**Budgets and large loads (v2.136.0).** Two later sections answer a different question from the harness's: not *what does this addon cost over a fight* but *does any single frame it causes hitch*. performance-§13 sets the owner's frame budgets for windows, transitions and stepped work, and performance-§14 sets when a large data dependency may load. Both bind from the addon's re-vendor of `LibKa0s v1.137.0`, which ships the pieces they name, and neither is suspended by the no-combat-path exemption: a window opens out of combat too.

### 1. The instrumentation lib

The measurement harness is a **Ka0s-owned shared library**, not per-addon code. Addons **MUST NOT** hand-roll a private probe.

- **MUST** vendor **`LibKa0s-Perf-1.0`** (the `Perf` module of `LibKa0s`) under `libs/LibKa0s/`, listed directly in the TOC's `# Libraries` section after Ace3 (toc-file-§4, library-stack-§7). This bullet holds even under performance-§12's exemption: the ship folder is vendored whole or not at all (anti-patterns #48), so an exempt addon still carries `Perf.lua`; what it drops is the instance below, not the file.
- **MUST** create **one instance per addon at load**, from a descriptor, and stash it on the namespace — resolved **silently**, then guarded: `local lib = LibStub and LibStub("LibKa0s-Perf-1.0", true)`, and `NS.Perf = lib:New(descriptor)` only `if lib`. A bare `LibStub(major)` **raises** when the major is absent, and the silent form without the guard indexes `nil` — either one errors on exactly the path the next bullet exists to make survivable. In its own core file (`core/PerfSetup.lua`), positioned in the TOC **before** any module that takes `local Perf = NS.Perf` as a load-time upvalue.
- **MUST** degrade rather than error when the lib is absent: the setup file falls back to a stub carrying every member the addon actually calls (the hot-path gate field, the bracket sink, and whatever the slash layer and the show-decision ladder touch) so a missing diagnostics harness cannot break the addon's own function. A stub that omits a member the slash layer calls is not a fallback — it is a crash moved to a rarer code path.
- **MUST NOT** share a frame between instances. Every frame the harness creates — the sampler, the step panel — belongs to the calling host. A lib-level shared frame reproduces the exact attribution pathology the harness exists to defeat: the measuring instrument corrupting the attribution it was built to fix (anti-patterns #44).
- The lib depends on **LibStub and `LibKa0s-Core-1.0`** — for secret-safe stringification and the shared window skin — and on **no addon framework**: no AceEvent, AceTimer, or AceGUI. The Ace-free half is the property to preserve when extending it, not an accident, because it is what lets the harness be adopted by addons that are not on the Ace substrate. The Core dependency costs nothing there, since Core is vendored in the same whole-folder copy and depends on LibStub alone; it is declared as a **minimum minor floor**, and Perf refuses to register at all when the floor is unmet rather than running half-wired (library-stack-§7).

### 2. The bracket idiom (MUST)

Instrumentation lives at the addon's own entry points, as a gated bracket around the work. There are
**two** sanctioned shapes, and which applies is decided by the region's **exits**, not by taste.

**Shape A — the inline bracket. For a single-exit region. This is the default.**

```lua
local Perf = NS.Perf                                    -- load-time upvalue, not an NS lookup

local function doRepaint()
    local t0 = Perf.on and debugprofilestop()
    -- ... the work ...
    if t0 then Perf.Note("repaintPass", debugprofilestop() - t0) end
end
```

With capture off this costs **one upvalue read, one field read and one boolean test** — **no call**, no
table lookup through `NS`, no allocation. That is the same gating discipline the debug sink follows
(debug-logging-§4), and it is why this shape is the default on anything running per frame or per
combat-log event.

**Shape B — the `P.Open(key)` / `P.Close(key)` pair. For a multi-exit region.**

```lua
local Perf = NS.Perf                                    -- the same load-time upvalue

local function handleEvent(unit)
    Perf.Open("absorbEvent")
    if not NS.Units[unit] then Perf.Close("absorbEvent"); return end   -- every exit closes
    -- ... the work ...
    Perf.Close("absorbEvent")
end
```

`Open` **MUST** take the bucket key. A slot with no identity cannot be matched to its `Close`, cannot
be reported when it leaks, and cannot name a parent for a bracket opened inside it (performance-§3).

**State the pair's cost honestly.** Shape B is **not** free when capture is off: it costs **two real Lua
calls, plus the boolean test inside each**, against Shape A's **none**. Any claim that the pair costs
"one boolean test and nothing else" is false, and a docstring saying so is a defect to fix rather than a
description to trust. What the pair buys is that a region with four exits does not repeat
`if t0 then Perf.Note(...) end` at four of them — which is exactly where the unclosed-exit bug comes
from in practice.

- **MUST** use one of these two shapes, not a third. Shape A on a single-exit region; Shape B where the
  region has **two or more exits** and repeating the inline close at each is what would go wrong.
- **MUST NOT** use Shape B on a per-frame or per-event hot path whose dormant cost must be exactly one
  boolean test. Where a multi-exit region is also a hot path, restructure it to a single exit and use
  Shape A: two calls per frame is a cost you chose, not one the idiom owes you.
- **MUST** take the **load-time upvalue** (`local Perf = NS.Perf`) in **both** shapes. A per-call
  `NS.Perf` lookup is a table lookup on the hot path and defeats the gate whichever shape wraps it.
- **MUST** close a Shape B bracket on **every** exit — early returns and error paths included. An
  unclosed bracket is a defect the library reports, not a silent undercount (performance-§3).
- **MUST** keep the gate a plain **boolean field** on the instance and the sink a plain **dot-callable** function. A colon method, a metatable `__index`, or an accessor on the hot path defeats the point.
- **MUST NOT** allocate, concatenate, format, or call anything else inside a bracket while capture is off. Building a label, a table, or a string "ready for when capture starts" is an unconditional cost paid on every frame forever (anti-patterns #43).
- **MUST** treat the offline runner's zero-overhead scenario (performance-§9) as the **required evidence** for this rule. The claim "instrumentation is free when off" is not a comment; it is a measured, committed number.
- **MUST** add `debugprofilestop` to `.luacheckrc`'s `read_globals` (lint) — the bracket call sites are addon code and are linted, even though the lib under `libs/` is not.

### 3. Bucket declaration, including nesting (MUST)

Buckets are **declared in the descriptor**, in report order, and a bucket that runs inside another **declares its parent**:

```lua
buckets = {
    { key = "absorbEvent" },                          -- the event handler
    { key = "repaintPass" },                          -- one coalesced pass over every unit
    { key = "paintBar",   within = "repaintPass" },   -- per bar, inside the pass
    { key = "appearance", within = "repaintPass" },
},
```

- **MUST** declare every bucket the addon brackets, so the report renders in a stable, meaningful order rather than `pairs()` order.
- **MUST** declare nesting with `within` rather than explaining it in prose. A reader — human or agent — comparing two captures months apart cannot be expected to know which totals overlap.
- **MUST NOT** sum a parent bucket and its children. Nested totals are not disjoint; the parent already contains the child's time. The report labels this structurally, and a bucket set with no nesting says nothing rather than printing a hollow disclaimer.
- **SHOULD** bracket the addon's real hot paths and nothing else: the event handler that fires per combat-log event, the coalesced repaint/render pass, and the per-item work inside it. Bracketing a settings read that runs twice a session adds a row that will always read `0.000`.
- A bucket that no bracket ever reaches is a **lie in every report**. The addon's own test suite **MUST** pin that each declared bucket is actually reached (testing, performance-§9).

**A declared `within` MUST be verifiable.** The descriptor above is a **claim about where the work
runs**, written once and then read months later beside numbers it is supposed to explain. Until now
nothing checked it, so a wrong `within` was indistinguishable from a right one — and a wrong one is
worse than no declaration, because a reader who trusts it subtracts the wrong parent's time.

- The record **MUST** carry **observed** containment beside the declared value. Containment is supplied
  at the **recording** call — `Perf.Note(key, ms, parentKey)` — and defaults to the declared parent when
  the third argument is omitted. The report then distinguishes three states per nested bucket:
  *observed inside `<parent>`*, *declared `<parent>`, not observed*, and *declared `<x>` but observed
  inside `<y>`* — the last being a defect in the descriptor or in the call site, and reported as one.
- The library **MUST NOT** assert containment it did not observe. A nesting note for a parent that was
  never observed **MUST** say the parent is declared and unobserved rather than stating the containment
  as fact, and it **MUST** refuse the note outright where declared and observed disagree.
- A Shape B bracket **MUST** be closed on every exit (performance-§2). An unclosed bracket is not a
  small undercount to be absorbed silently — the region's time is missing from the parent it was inside,
  so **every** derived figure in that capture is wrong by an unknown amount. The library reports the
  leak; the addon fixes the exit.
- **Do not "fix" a wrong `within` by deleting it.** Dropping the declaration where the work genuinely is
  nested substitutes one false claim (wrong parent) for another (no nesting, so the totals are
  disjoint), and the second is harder to spot because nothing contradicts it. Correct it to the parent
  the work actually runs inside, and pass that parent at the call site so the record can confirm it.

### 4. The `perf` slash verb (MUST)

`perf` is a **reserved verb** in every Ka0s addon (slash-commands-§2).

- **MUST** dispatch through the addon's own ordered `NS.COMMANDS` table like every other verb (slash-commands-§3), with the mandated cyan tag on its output (slash-commands-§4).
- **MUST NOT** be registered by the library. The lib exposes a command entry point that **returns lines**; the host prints them through its shared printer (events-frames-taint-§8). This keeps the addon's slash surface schema-driven and owned by the addon, and keeps the lib usable by third parties who do not follow the Ka0s command pattern.
- **MUST** make a bare `/<slash> perf` the **entry point to a run**, not merely a status line: it prints the current phase and opens the guided step panel. A capture protocol whose first step is a command you have to already know is a protocol nobody follows.
- **SHOULD** drive the run from a **clickable step panel** that offers only the next legal step. Ordering matters — arming the second measurement window before the pull, or reloading mid-run, silently ruins a capture — and a numbered list printed to chat scrolls away the moment combat starts. A panel that cannot be operated out of order cannot be operated wrongly.
- The panel is the lib's, styled by the host: the addon **MAY** pass a decoration hook for chrome the library does not draw (debug-logging-§12).
- **The panel resizes on width only, for the session (from `LibKa0s v1.64.0`).** It opens at today's width, which is also its minimum, and widens from a bottom-right grip; the step rows stretch with it, and its height stays fixed because its row count is. The width is kept on the panel for the session only and a `/reload` restores the default. It is the library's session state, as the console's size is: the addon **MUST NOT** save it (debug-logging-§1).
- **The panel closes with the same mark as the debug console (MUST).** They are the two windows a user opens together in the same session, so a `×` on one beside the shared `close` icon on the other is the most visible drift the collection can produce. From `PerfPanel.lua` minor 4 (LibKa0s v1.10.2) the library gets this right on its own — a host that passes **no** decoration hook gets the mark, because the panel hands `addonName or name` to `Core.MakeCloseButton`. A host that **does** pass one owns the corner and therefore owns this rule: it **MUST** build the control through the addon's single `MakeCloseButton` wrapper (standalone-windows), never with a bare two-argument call. A decoration hook that exists **only** to draw a close button **SHOULD** be deleted in favor of the library's path, which is now the shorter way to the same button (anti-patterns #65).

### 5. `<Addon>PerfDB` — the capture ring (MUST)

- **MUST** declare a **second top-level SavedVariables global**, `<Addon>PerfDB`, in the TOC (toc-file-§1, toc-file-§2) and hand its **name** to the lib in the descriptor. This is the one sanctioned non-AceDB SV global (savedvariables-§4).
- **MUST** keep it **outside the AceDB tree**. A capture ring inside the profile tree is copied by "copy profile", wiped by "reset profile", and swaps out from under a running capture on a profile switch — none of which is wanted from a diagnostics store.
- **MUST** be a bounded ring (a small number of most-recent captures, default 10). These are diagnostic snapshots read by hand, not telemetry.
- **MUST** be declared in `.luacheckrc`'s `globals` with a comment, like the addon's own SV global (lint).

### 6. The suspend / resume host contract (MUST)

The lib owns the state and the announcement; the **host** owns what "inert" means. Both halves of this contract have cost a real capture when broken. A feature verb refused during the suspended arm says so with its own line, `Not available during a performance capture.`, and never with the disabled line's `/<slash> enable` (slash-commands-§7, *Which refusal, by hold*).

**This contract is no longer perf's alone, and the machinery it describes is the collection's stand-down seam.** slash-commands-§7 makes the **disabled** state total and builds it on exactly this — the same unregistration, the same cancellation, the same show-decision gate — because every addon already ships it here and disable had simply declined to use it. Suspend and disable are therefore **two named holds on one latch** (`LibKa0s-Lifecycle-1.0`, library-stack-§7), not two teardown paths: the harness takes the `perf` hold rather than calling the host's inert routine directly, and **releasing one hold MUST NOT stand up an addon the other is still holding down**. Everything below is unchanged in force; what changes is that *resume* means **release this hold and re-evaluate**, never a bare stand-up. A player can disable the addon during a suspended arm, and re-enable it there too, so the trap is reachable rather than theoretical.

- **MUST** make the addon **inert without a `/reload`**: unregister its event frames, cancel any queued work, and stop producing output. Reloading or disabling an addon **shifts shared-frame ownership**, which is precisely the confound that makes the built-in profiler useless for this question — so the measurement's independent variable has to be *"does our code run?"* and nothing else.
- **MUST** enforce visibility **at the source** — a suspended check inside the addon's own show-decision ladder — rather than by imperatively hiding frames. Hidden frames come back: a combat transition, a target swap, or a settings change re-shows a bar behind suspend's back, and the suspended arm then measures the addon still working.
- **MUST** restore from **current state** on resume, not from a snapshot taken at suspend time: rebuild per-unit event registrations from the enabled set as it is now, so a setting changed while suspended comes back correctly.
- **MUST NOT** persist the suspended flag. It is session-only; a suspended addon that stays suspended across a `/reload` is indistinguishable from a broken one.
- **MUST** resume **before** saving or reporting when a run ends. The second measurement arm leaves the addon inert, and with no manual resume verb the only other way back is a `/reload` — so an error in persistence or formatting **MUST NOT** be able to strand the addon dead for the rest of the session.

### 7. The capture protocol (MUST)

A capture is two **combat-gated windows** over comparable fights, differing only in whether the addon's code runs:

1. **Clean arm first** — the addon under test plus the stock UI, everything else disabled. This is the measurement that says what the addon costs.
2. **Suspend as the finer second arm** — same session, same fight, same load order, addon inert.

- **MUST** open and close each window on the **player's combat state**, not on a timer and not on the combat *events*. Suspend unregisters the addon's event frames, so the suspended arm would never see `PLAYER_REGEN_DISABLED` fire; the harness polls the cheap unit-combat call on a frame that exists only during a run (events-frames-taint-§2).
- **MUST NOT** compare arms taken with different addon sets, or across a `/reload`. Both change shared-frame ownership, and the resulting delta describes the environment rather than the addon.
- **SHOULD** run both arms at the same target, back to back, somewhere with no other players. Combat gating makes the arms equal in **duration**; it cannot make them equal in **environment**. A busy city square is not a repeatable arm, and a delta whose sign is backwards (the suspended arm reading *slower*) is the tell that the environment moved.
- **MUST** read the **bucket figures** as the addon's cost, and treat the frame-time delta as **unresolved** below the harness's measured run-to-run spread. A per-frame delta is a difference of two noisy aggregates; the buckets measure the addon's own code directly.
- **SHOULD** capture and store the run's context — character, spec, level, zone, group size — with the record. A capture read back weeks later is uninterpretable without knowing whether it was a solo dummy or a 20-man.

### 8. Record schema, and the perf analysis bundle in `docs/perf-analysis/` (MUST)

> **Scope, as of `automated-tests`:** this directory is the **in-game** capture store. Offline runs
> are produced by the vendored runner and land in that run's bundle under
> `docs/automated-tests/<run>/` with the rest of the suites. In-game captures cannot be produced by
> a script — a human runs the `perf` verb in a live client and exports the record — so they keep the
> standing cumulative store described here, and its `README.md` says so plainly.

> **The store's shape changed in v2.29.0, and its name with it.** It was `docs/perf-runs/`, a flat
> pile of `<YYYY-MM-DD>-ingame-<label>.json` records whose interpretation lived somewhere else — or,
> far more often, nowhere. A record and its reading are one artifact: this section already says an
> interpretation without its record is an assertion, and the converse turned out to matter as much —
> a record nobody read is a number in a directory. The store is now **`docs/perf-analysis/`**, one
> **frozen dated bundle per capture**, carrying the record *and* its reading together. The flat
> naming is retired. **A directory still named `docs/perf-runs/` is a deviation.**

- **MUST** emit records in the **library's versioned record schema**, whose field-by-field contract lives with the lib. The addon does not define the shape; one reader handles a record from any Ka0s addon, which is the point.
- **MUST** stamp the emitting addon and its version into the record, so a record identifies itself outside the file it came from.
- **MUST** commit an **in-game** capture worth keeping as a bundle under **`docs/perf-analysis/<YYYYMMDD-HHMMSS>/`**, stamped in **local time from the record's own timestamp** — when the capture happened, not when it was written up, so a run analyzed a week later still sorts against its neighbors. The bundle carries exactly three artifacts: **`report.md`** (what the client printed, including the run's lifecycle log), **`dump.json`** (the record) and **`ANALYSIS.md`** (the write-up). The directory is **standing and cumulative** — not tied to one investigation — so captures compare across addon versions.
- **MUST** commit `dump.json` **byte for byte as the client emitted it** — one line, keys as sorted, figures as encoded. The library emits sorted keys so that two records diff cleanly; pretty-printing, re-keying or rounding destroys exactly that property, and a hand-touched record is worse than an absent one because it reads as measured.
- **MUST** keep a `README.md` in that directory documenting the bundle naming and its three artifacts, a schema summary, a pointer to the lib's canonical contract, how a capture is taken in this addon's own slash verb, the fact that offline runs live in `docs/automated-tests/` (automated-tests-§7), and an **index of the captures taken so far**. It is the one file in the store that is rewritten; the bundles are frozen.
- **MUST** treat committed records as **evidence**: the raw capture outlives the write-up that interprets it, and an interpretation without its record is an assertion.
- **MUST** write `ANALYSIS.md` in the bundle, following the uniform prompt in the root **`PERF_ANALYSIS.md`** playbook, so every addon's write-up has the same shape and two addons' captures can be read against each other. It **MUST** be evidence-backed against the bundle it sits in — a claim about a number cites the file in the same directory that carries it — and it is frozen with that evidence; if the reading was wrong, the *next* capture's analysis says so.
- **MUST NOT** report a frame-time delta inside the harness's resolution floor as a null result. `fps.deltaMsPerFrame` is a difference of two noisy aggregates, unresolved below roughly 0.5 ms/frame on a 60–80 s arm; "no measurable impact" written from an unresolved delta is a statement about the instrument dressed as a statement about the addon (§7). The **buckets** are the addon's cost.
- **SHOULD** still open a `docs/investigations/<YYYY-MM-DD>-<topic>/` bundle when a capture is one input to a **wider question** — several captures, offline runs and profiler output argued together. The per-capture reading belongs in that capture's own `ANALYSIS.md`; an investigation cites it rather than restating it, and dated investigation bundles are frozen once written (audit-review-history).

### 9. The offline scenario runner (`tests/perf.lua`)

> **Invocation, as of `automated-tests`:** the vendored runner drives this as its `perf` suite and
> records the output in the run bundle. Running it directly stays supported and unchanged; what the
> runner adds is that the result is *kept*. It remains outside the green gate either way.

A second, **offline** harness measures what a live client cannot measure repeatably: allocation and call counts per iteration of a hot path.

- **MUST** live at `tests/perf.lua`, run as `lua tests/perf.lua`, and stay **outside the green gate** (testing-§4). It is a measurement tool, not a test of correctness, and it is not run before every commit.
- **MUST NOT** assert on **wall-clock time**, with **one** exception (v2.136.0): the frame-budget checks of performance-§13, made through the kit's `perf_budget.lua`, which judge the largest ms of a scenario against its budget **times a machine factor** (`PB.FACTOR`, 2) and only beside deterministic ceilings on the same scenario. A hand-written `assert(ms < n)` is still forbidden. Timings vary with the machine, the CPU governor, and what else is running; an assertion on them is a flake generator that trains people to ignore the suite, which is why the one exception judges against twice the budget and is read at the release, not at a commit.
- **MUST** assert only on **deterministic quantities** — API call counts and bytes allocated per iteration, isolated by a full collect either side of the measured loop — save the factor-judged budget checks above.
- **MUST** ship a **zero-overhead scenario** that runs the addon's hottest bracketed path with capture **off** and pins that it allocates no more than the same path with the instrumentation absent. This is the evidence performance-§2 requires; without it, "free when off" is an unverified claim.
- **SHOULD** keep the scenarios per-addon. They are about that addon's own hot paths, so they stay in the addon rather than moving into the shared lib.
- Scenario output **SHOULD** state plainly that timings are for orientation only — compare scenarios within a run, never across machines.

### 10. Complexity reporting (MUST ship; refreshed at release)

> **Superseded in part by `automated-tests`.** The measurement, the fixed invocation, the release
> checkpoint and the watch-list discipline below are all unchanged and still normative. What moved
> is **where the output lands**: the raw report is `complexity.txt` in each run bundle
> (automated-tests-§1), and the watch list plus the trend line are
> `docs/automated-tests/RESULTS.md`, one file overwritten in place (automated-tests-§4). **A
> standalone `docs/complexity.md` is retired** (automated-tests-§7). Read every rule below with
> `docs/complexity.md` replaced by that pair — including the single-path rule, which `RESULTS.md`
> now carries and which is exactly why the trend line did not move into the dated bundles.

The complexity report is the collection's standing answer to *"where is this addon getting hard to change?"* — and its value is almost entirely in the **difference between two releases**. One report is a page of numbers nobody acts on; the same path showing a function that went from CCN 9 to CCN 24 since the last tag is a finding with a name attached. That is why this section fixes three things that a bare "run `lizard` sometimes" left open: **the path**, **the exact invocation**, and **the moment it is regenerated**. Two reports produced by different invocations are not comparable, and a report nobody regenerates is a fossil that reads like a fact.

- **MUST** commit the report at **`docs/complexity.md`** — one file, **overwritten in place**, never dated and never a directory. The **git history of that single path is the trend line**; a `docs/complexity/<YYYY-MM-DD>.md` pile would scatter across files the one comparison the report exists to make. It is a required topic-detail doc (documentation-§3).
- **MUST** generate it with this exact invocation, run from the repo root:

  ```bash
  lizard -l lua -L 1500 -x "./libs/*" -x "./tests/_kit/*" .
  ```

  **It is run by the vendored runner over the kit's sighted shadow, never over the tree by hand**
  (automated-tests-§3, *The complexity gate is sighted*, from LibKa0s test-kit revision 35): the
  invocation's one addition is `-L 1500`, which sets `lizard`'s function-length threshold to
  layout-§1's file cap (automated-tests-§3, *What a complexity warning means*), and `lizard` reads
  Lua blind over `#` and a handful of Ruby keywords and drops whole functions without a word, so the command a gate line or a reader quotes is
  `bash tests/_kit/run-automated-tests.sh --suite complexity`, which runs this line in the shadow
  and fails the suite on any function-count parity mismatch. The two exclusions are the **vendored** trees — `libs/` and the shared harness at `tests/_kit/` are not this addon's surface (library-stack-§7, testing-§1), and including them swamps the addon's own numbers with library code that no consumer may edit. The addon's **own** `tests/` are measured: a test file that has become as tangled as the module it covers is exactly the signal this report is for. Do not add flags, do not re-tune thresholds per addon, and do not narrow the path to a subfolder — a locally "improved" invocation produces a report that cannot be diffed against the one before it, which costs more than any flag gains.
- **MUST** carry a generated-file header naming the tool version, the date, the command and the standard version, so a reader can tell staleness from a glance and reproduce the run without guessing:

  ```markdown
  # Complexity report

  <!-- GENERATED — do not hand-edit. Regenerate per performance-§10. -->

  - **Generated:** <YYYY-MM-DD>
  - **Tool:** lizard <version>
  - **Command:** `lizard -l lua -L 1500 -x "./libs/*" -x "./tests/_kit/*" .` (over the sighted shadow)
  - **Standard:** v<X.Y.Z>
  ```
- **MUST** carry a **`## Watch list`** above the raw output, naming every function `lizard` warned on (CCN > 15; the length threshold is `-L 1500`, layout-§1's file cap, so a length warning cannot fire, and `lizard`'s default parameter threshold of 100 is not a count a Lua function reaches) and every file in layout-§1's **1000–1500 LOC on-notice band**, each with a one-line disposition — *accepted and why*, *peel next*, or *already tracked as `<deviation-id>`*. The raw table alone gets skimmed; a short list with dispositions is what actually gets read, and it is what makes the next release's diff meaningful. An empty watch list is a **result** — write "None." rather than dropping the heading.

#### Reading a Lua complexity number (the `and`/`or` tax)

`lizard` counts every `and` and `or` short-circuit as a decision, and in Lua that is where most of a
function's score comes from. This is not a detail — it decides whether the number means anything and
what the fix is, and an agent that does not know it will read the report exactly backwards.

- A run of twelve `t.k = rec.k or D.k` field-defaulting lines is **CCN 13 with no visible branching at
  all**. So is a stack of `if not x then return end` guards, and so is a `(a == b) and x or y` render
  ternary. A high number in Lua usually means *this function defaults or guards a lot of fields*, not
  *this function has tangled control flow* — and the two want completely different fixes.
- Read the number against the body before acting on it. A 40-branch `Sanitize` that is one flat list
  of `or` defaults is mechanical to fix and was never hard to read; a 19-branch function with four
  nested loops and an early return in each is the one that actually needs care. The metric ranks them
  the other way around.
- **MUST NOT** "fix" a score by rewriting `x = a or b` as `if a ~= nil then x = a else x = b end`.
  That is the same decision count, three times the lines, and it is the tell that the report is being
  gamed rather than read (anti-patterns #52). The fix for repeated defaulting is a **data table plus
  one loop** (performance-§11), which removes the decisions instead of respelling them.

#### A disposition is a decision with a shelf life

- **MUST NOT** let *accepted* become permanent by default. A disposition records a decision taken at
  a moment; it does not renew itself. An entry carried as "accepted" across **three consecutive
  release runs** **MUST** be either fixed, or converted into a tracked deviation with an ID and a
  named owner (audit-review-history) — at which point the watch list points at the tracker rather
  than re-litigating it every release.
- The failure this prevents is not hypothetical and it is quiet. A collection-wide sweep in 2026-08
  found **86 functions over CCN 15 across nine repos**, essentially all of them carrying a standing
  "accepted" disposition — one addon had 20, another 20, another 14. Every one had been a reasonable
  call in isolation. Together they made the watch list unreadable: the next genuinely alarming
  function would have arrived into a list of eighty-six and been indistinguishable from them, which is
  the same as having no watch list while paying to maintain one (anti-patterns #53).
- **SHOULD** keep the list short enough to read in one pass. When it is not, that is itself the
  finding — a watch list that no longer fits on a screen has stopped being a watch list and become a
  backlog, and a backlog needs scheduling, not another disposition line.

#### The checkpoint: release, not commit

- **MUST NOT** gate commits on it. (The **release** is gated on it — zero functions above CCN 15 at the tag, evaluated by the release command from the run's manifest, never by the runner: automated-tests-§3, *The release gate*. Between commits and that tag it stays a report.) It is a **report**, read when deciding where to refactor — a threshold that fails a build turns a useful signal into an obstacle to route around, and cyclomatic complexity is a hint rather than a verdict. A pre-commit complexity gate is the fastest way to teach a collection to reach for `--no-verify`, after which the gate protects nothing and the habit remains.
- **MUST** regenerate the report and review its diff **as part of every release** — in the same change that bumps the version and rolls the README's `## Version History` forward (versioning-git, documentation-§1), **before** the tag. This is the checkpoint: releases are already the moment the addon is looked at whole, they are infrequent enough that the diff carries signal, and the regenerated report lands in the release commit where the trend line stays readable.
- **MUST** record, in that release's watch list, any function that **newly crossed** a `lizard` threshold or any file that **newly entered** the 1000–1500 band since the previous report, with its disposition. Degradation that is noticed and knowingly accepted is a decision; degradation that is regenerated over in silence is the report failing at its only job.
- **SHOULD** regenerate mid-cycle when a change is what pushes a function over — recording it with the change that caused it is worth more than rediscovering it at release, when the author has moved on and the cause is one commit among thirty.
- `lizard` is an optional local dev tool, like `luacheck` (see DEPENDENCIES.md, documentation-§7). **Absent tooling means the report is stale, not that the addon is non-compliant** — but the staleness **MUST** be visible: leave the previous report committed with its original header (which dates itself), and say so in the release notes rather than deleting the file or hand-editing its numbers. A hand-edited complexity report is worse than an absent one, because it reads as measured.

### 11. Acting on a complexity finding (MUST when you act; the report itself never gates)

performance-§10 governs the **measurement**. This governs the **response** — the refactor a watch-list
entry eventually triggers — because a behavior-preserving refactor undertaken to move a number is the
single easiest way to ship a regression with nothing red to say so. Nothing here obliges an addon to
act on any particular finding; it constrains what acting looks like once you do.

**The permitted shapes.** A complexity refactor **MUST** be one of these four, in this order of
preference. They are the ones that remove decisions rather than relocating them:

1. **Module-level table-driven dispatch** replacing an `if`/`elseif` chain.
2. **A named file-local helper** extracted for a self-contained block — where the block has a name a
   reader would recognize.
3. **A data table plus one loop** replacing repeated field defaulting or validation. This is the fix
   for the `and`/`or` tax (performance-§10) and it is the one that applies most often.
4. **Splitting a builder** that assembles N independent sub-parts into N small builders.

**What the refactor MUST NOT do:**

- **MUST NOT** move a body wholesale into one helper so the wrapper scores well. A helper whose name
  does not describe a thing a reader would recognize — `part2`, `doTheRest`, `handleEverythingElse` —
  is metric-gaming, and it makes the code worse in exchange for a number (anti-patterns #52).
- **MUST NOT** allocate per call. A dispatch or defaults table introduced by a refactor **MUST** be
  built once at file load, at module level. Building it inside the function converts a complexity
  problem into an allocation problem, and on a per-frame or per-row path that is a strictly worse
  trade than the branches it replaced (performance-§2, anti-patterns #43).
- **MUST NOT** change behavior, including fixing a bug noticed along the way. A behavior change hidden
  inside a large mechanical refactor is unreviewable — the diff is all noise and the one line that
  matters looks like the rest of it. Record what you found, land the refactor, fix it in its own
  change.
- **MUST NOT** drop a comment that records **why**, especially one documenting a past bug. Those lines
  are the most valuable text in a mature addon and a refactor is the most common way they are lost:
  the code they explain moves, and the comment stays behind attached to nothing.

**Verify against something (MUST).** A refactor of code with no test is not verifiable, and "the suite
still passes" means nothing when the suite never covered the function.

- **MUST** pin current behavior with a **characterization test** before refactoring a warned function
  that has no coverage, and run it **against the unrefactored code** first (testing-§13). A test
  written after the refactor asserts the new behavior and proves only that the new code does what the
  new code does.
- **MUST** treat chat output strings, event registrations, SavedVariables keys and shapes, and slash
  output as the contract. These are what a user and a sibling addon actually see, and none of them are
  covered by "it still loads".

### 12. When the wiring does not apply — the no-combat-path exemption (MUST qualify, MUST record)

The *Adoption strength* above makes the **wiring** an unconditional MUST, and for an addon with a hot
path that is right. For an addon that runs **no code while the player is in combat** it is not: the
capture protocol opens its windows on the player's combat state (performance-§7), so every declared
bucket reads `0.000` by construction — which performance-§3 itself calls *a lie in every report* — and
`suspend` (performance-§6) makes the addon inert for exactly the window it was supposed to record. The
wiring MUST'd in the abstract produces, in that addon, a `perf` verb dispatching into an instance with
nothing to say and a `<Addon>PerfDB` nothing ever writes. This section is the narrow, recorded exit.

**The qualifying test (MUST).** An addon is exempt only when criterion **(a)** holds **and** it names
whichever of **(b)** or **(c)** applies:

- **(a) — no combat path.** The addon has **no `OnUpdate` handler, no repeating ticker, and no event
  handler doing more than occasional work while the player is in combat.** This **MUST** be proven by a
  **committed whole-repo sweep** of `RegisterEvent` / `SetScript("OnUpdate"` / `C_Timer`, naming the
  per-event work for each hit. The sweep is the evidence; the claim without it is an assertion, and it
  is the half most likely to have quietly stopped being true.
- **(b)** — the two arms cannot differ: every declared bucket would read `0.000` by construction.
- **(c)** — `suspend` would suppress the data the addon exists to record.

**What the exemption suspends.** For a qualifying addon these stop being MUSTs:

- performance-§1's instance and its `core/PerfSetup.lua` setup file;
- performance-§4's `perf` **verb registration**;
- performance-§5's `<Addon>PerfDB` SavedVariables global (so the addon declares **one** SV global, not
  two — toc-file-§2, savedvariables-§4);
- performance-§6's suspend/resume contract;
- performance-§9's `tests/perf.lua` offline runner, **unless** the addon draws a window, has a
  transition (a test or sim mode start included), runs stepped work, has a settings page of its own
  building (performance-§13) or has a report verb past performance-§13's thresholds. In that case performance-§13's budget
  scenarios survive the exemption (v2.136.0), and `tests/perf.lua` ships carrying them. It owes no
  zero-overhead scenario, because there is no bracket to measure it against. A window opens out of
  combat, so "nothing measurable in combat" says nothing about its first open (performance-§13,
  *Neither exit from the harness suspends them*);
- documentation-§3's `docs/perf-analysis/README.md`, and with it the `docs/perf-analysis/` store itself
  (performance-§8) — there are no in-game captures to keep.

**What it does NOT suspend.** All four of these survive the exemption, and three of them are the ones an
addon is most likely to drop by mistake:

- **Whole-folder vendoring of `libs/LibKa0s/`** (library-stack-§7, anti-patterns #48). The addon still
  consumes Core, DebugLog, Slash and Options out of the same ship folder; the folder is copied whole or
  not at all, save `media/icons/` and `media/sounds/`, pruned to their declarations (library-stack-§7), and dropping
  `Perf.lua` because this section no longer applies is the partial re-vendoring the anti-pattern
  names.
- **`perf` stays a reserved verb** (slash-commands-§2). It is reserved so it can never mean anything
  else in any Ka0s addon; an exempt addon simply does not register it.
- **`docs/performance.md` stays required** (documentation-§3) and shrinks to a **one-screen page**
  stating that the addon brackets nothing, which of (b)/(c) applies, and where the sweep lives. The
  question *"how much does this addon cost?"* still gets an answer; the answer is *"nothing measurable
  **in combat**, and here is why we know"* (v2.127.0). The page **MUST** also name any bursty
  out-of-combat work the sweep found (a bank scan, a mail sweep, a rebuild on login) and how it was last
  measured (a `GetAddOnCPUUsage` delta, a review's timing), or say there is none. *Why:* the harness
  arms only on combat (performance-§7), so "nothing measurable" was true of the window and false of the
  addon: the exempt addons whose real cost is out of combat said nothing about it (harvest 2026-12-07,
  P-04; open-evolutions, *An out-of-combat capture window*). A page written before v2.127.0 stays
  acceptable until its next edit or re-check, and "there is none" satisfies the sentence.
- **`automated-tests-§3`'s `perf: skip` release-notes line stays.** The exemption is why there is no
  `tests/perf.lua`; it is not permission to let the skip read as measured.

**The re-check trigger (MUST).** The exemption is **conditional on (a) still being true**. The first
`OnUpdate` handler, repeating ticker, or in-combat event handler doing real work **re-arms the full
wiring MUST**, and the recorded entry **MUST** say so in those words. An exemption without its trigger
is a permanent opt-out, and the change that ends it is exactly the change nobody will re-read this
section during.

**Recorded once, in the register (MUST).** The exemption is claimed **once**, as a row in the addon's
`## Documented deviations` register in `docs/ARCHITECTURE.md` (documentation-§3), citing
`performance-§12` as the Rule, the sweep commit as the Why, and the trigger above as the Re-check
trigger. It **MUST NOT** be re-argued per audit: an audit reads the register first and records a
ratified entry as accepted with its id (audit-review-history). A decline reasoned only in a
issue-audit GitHub issue is **not** an exemption — the issue may hold the reasoning and the row may
cite it, but a deviation not in the register is not ratified.

**Not exempt by default.** A new addon scaffolds **with** the wiring (NEW_ADDON_CONTEXT.md): it has no
sweep yet, and it does not know what it will grow into. The exemption is claimed from evidence, after
the fact, or not at all.

### 13. Frame budgets and window open time (MUST from the re-vendor, v2.136.0)

**The source.** LibKa0s#149 and the owner's rulings of 2026-12-19 (Ka0sAddonsCommonTasks
`docs/2026-12-19-PERF_LOADS_WINDOWS/00_OVERVIEW.md`). Ka0s Item Search's (now Search Master's) NPC Search froze the client
for 5 to 7 s on its first open (2026-12-18): a 0.9 s index build in one frame, stacked on a
ForeverDB_Full load. Nothing in the standard said how long a frame may take, so nothing caught it. The
harness (performance-§1 to §8) measures cost over a fight; it does not see a single long frame on a
window's open, and a window opens out of combat.

**The budgets (MUST).** Every frame an addon causes, in a handler it owns (an `OnShow`, a click, a
hover, a key, an event, a timer, an `OnUpdate`), keeps within:

| What | Budget |
|---|---|
| Any single frame, after a window's first open | ≤ 16 ms |
| A window's first open in a session (after `/reload`) | ≤ 50 ms |
| A **transition** (below) | ≤ 16 ms |
| One step of stepped work | ≤ 5 ms |

- **Transitions are in scope.** A top tab or side tab switch, a sub-view, a fold or unfold, a filter
  or sort change that repaints a list, and a back or forward step in a window's history are each a
  transition, measured the same way as an open: the first time in a session, later times, and the
  largest single frame.
- **A test or sim mode start is a transition (MUST).** Turning test mode on (the unlock preview
  included), starting a simulator scenario, and turning either off are transitions, held to 16 ms. A
  sample history or a test layout that cannot be built in that frame is built in steps behind
  `W.LoadingState`, or once and kept. *Why:* the audit of 2026-12-19 found the two worst single
  frames outside the ForeverDB loads here: Ka0s Combat Trail's sample history (73 to 103 ms, 20 MB)
  and Ka0s Aura Master's test FULL (58.5 ms) (Ka0sAddonsCommonTasks
  `docs/2026-12-19-PERF_LOADS_WINDOWS/01_AUDIT.md` §6, S-4).
- **Settings pages and report verbs are in scope (MUST).** "Any frame the addon causes" includes the
  addon's settings pages and its report verbs, not only its windows:
  - A settings page's first draw in a session is held to the first-open budget.
  - A tab or section switch on a page, and a picker's open (the skin picker, a font picker), are
    transitions.
  - A slash verb that writes a report (the diagnostics dump, a list, a test report, a `status`) is
    held to the frame budget in the frame it runs in.
  - A long console report is written in steps (*The techniques*, below), never all in the verb's frame.

  *Why:* the audit found settings tabs re-rendering whole (Ka0s Aura Master's Spell categories tab,
  192 widgets a click), a font preload in a settings tab's frame (20 to 150 ms estimated, Ka0s Panel
  Master) and a 394-line report written in one frame (Ka0s Pretty Chat) (01_AUDIT.md §6, S-1).
- **Never stacked on the login, world-entry or regen frame (MUST).** The client already runs every
  addon's own work in the frames of `PLAYER_LOGIN`, `PLAYER_ENTERING_WORLD` (after every loading
  screen) and `PLAYER_REGEN_ENABLED` (every addon's deferred combat work), so an addon **MUST NOT**
  add a build there that no player action asked for:
  - a window or surface built ahead of its first show;
  - a showroom, sample or preview painted at `OnEnable`;
  - an apply-all run in the frame of every loading screen's `PLAYER_ENTERING_WORLD`;
  - a load or an index warm deferred out of combat and replayed in the regen frame.

  Such work goes through the library's idle queue, `Stepper.WhenIdle(key, fn)` (Stepper minor 1,
  `LibKa0s v1.137.0`): `IDLE_DELAY` (5) seconds after `PLAYER_ENTERING_WORLD`, out of combat, one
  job a frame, once a session. If it is long it is stepped as well. The idle queue runs a key once a
  session, anchored on the first world entry, so work owed after every loading screen (an apply-all)
  is either made once a session or started at least a frame after that screen's
  `PLAYER_ENTERING_WORLD`, through a stepper or `C_Timer.After(0, ...)`. Work deferred out of combat
  starts at least a frame after `PLAYER_REGEN_ENABLED`, through a stepper (paused in combat by
  default) or `C_Timer.After(0, ...)`. The library's own login work follows the same rule on opt-in
  through the Options descriptor: `fontPreload = "idle"` for the LibSharedMedia font preload and
  `skinPickerWarm = "idle"` for the skin picker's faces (*The techniques*). Measured cases: Ka0s Quick
  Comms' first surfaces built at login (31 to 38 ms), Ka0s Skin Tester's showroom in `OnEnable`, Ka0s
  Multi Meters' window builds, Ka0s Aura Master's font-primer apply-all after every loading screen,
  and Ka0s TradeCraft's and Ka0s Search Master's loads in the regen frame (01_AUDIT.md §6, S-2;
  performance-§14).
- **The figures are the library's.** `LibKa0s-DebugLog-1.0` publishes them as `FRAME_BUDGETS`
  (`{ FRAME = 16, OPEN = 50, TRANSITION = 16, STEP = 5 }`) and the kit as `PB.BUDGETS`, and
  `LibKa0s-Stepper-1.0` carries the step budget as `BUDGET_MS`. An addon **MUST NOT** restate them
  as constants of its own, so the owner can move a figure in one place.
- **Work that does not fit is stepped, never squeezed.** A build that cannot finish inside its budget
  **MUST** run in steps through `LibKa0s-Stepper-1.0` (`Stepper:New{ name, step, budget, combat,
  lifecycle, onDone }`): one step a frame, never in the caller's frame, paused in combat by default,
  canceled at the stand-down (`st:Cancel()` from the host's stand-down; slash-commands-§7) and never
  in a frame a large load ran in (`Stepper.SkipFrame`, `Hold`, `Release`; performance-§14). A host
  stepper of its own owes the same contract and is anti-pattern #47 once the library's fits.
- **A view that waits shows that it waits.** A pane or list waiting on a load or a stepped build
  **MUST** show what it already has and a `W.LoadingState(parent, { owner, text })` meanwhile, and
  hide it in the repaint that has the rest: never an empty view, and never a hand-rolled "Loading..."
  or "Reading ..." note beside the library's.
- **A wider budget is a recorded decision.** A scenario **MAY** judge a window or transition against
  a wider budget (the check's `spec.budget`) only with a `## Documented deviations` row in
  `docs/ARCHITECTURE.md` naming the window, the figure and why it cannot meet the owner's.

**The techniques (SHOULD).** This is the menu LibKa0s#149 drew from the NPC Search fixes. Choose from
it per window; it is not a list to apply wholesale. Where the library ships the piece (`LibKa0s
v1.137.0`, the M2b round of 2026-12-20), the addon **SHOULD** use it rather than hand-roll the same:

- **Time-slice** builds across frames (the stepper above).
- **Never stack work** in the frame of a large load (performance-§14) or of login, world entry or regen
  (above).
- **Show partial data first** and repaint once, with the loading state.
- **Pack** index entries (one number an entry where the shape allows; NPC Search's indexes fell to a
  third).
- **Build lazily and cache**, with explicit invalidation named beside the cache.
- **Paint only the visible rows first**: a list over a row pool made once.
  - The library's piece is `W.VirtualList(parent, { rowHeight, bind, count, create, owner, ... })`
    (WidgetsVirtualList minor 1). Its pool holds the viewport's rows, each made once in `create` and
    bound in `bind(row, index, vl)` on a scroll, a count change or a refresh.
  - `vl:Stats()` answers rows built and binds, which a scenario holds exact.
  - On a settings page it is built on a fixed-height `SimpleGroup`'s `content`.
- **Keep built settings tabs.** `O.RenderTabbedSchema`'s `opts.keep = true` (OptionsTabbed minor 4,
  Options minor 42) keeps the body a tab click leaves and re-shows it with its values refreshed, making
  no widget.
  - `O.ViewSwitch(ctx, fn)` keeps tabs across a host's own rail or section switch.
  - `O.ForgetTabs(ctx)` drops kept bodies when a tab's content changes without a structural refresh.
  - Any other `ClearScroll` (a profile, skin or schema change) lets every kept body go.
  - Only a page whose tabs redraw faithfully opts in.
- **Refresh only what is on screen.** `RefreshAllPanels`, `RefreshScalars` and `RefreshPanel` mark a
  hidden page dirty and render it once on its next show (Options minor 42, stated in its docs/api). A
  host wrapper that re-checks `IsShown` or keeps a private dirty flag around them is deleted. Use
  `RefreshScalars` or `RefreshPanel(ctx, false)` where only values moved.
- **Repaint only what is shown.** From Skin minor 20, `Skin:Repaint(owner)` paints the recorded
  frames visible now, and a hidden one paints on its next `OnShow`. A host that measures a hidden
  frame's painted text after a skin change calls `Skin:PaintPending(owner, frame)` first.
- **Pre-warm in idle time** after login, out of combat, behind a setting where it costs memory, through
  `Stepper.WhenIdle(key, fn)`, with `Stepper.RunIdle(key)` as the fallback when a player opens the view
  first. The library's opt-ins are the Options descriptor's `fontPreload = "idle"` (the LibSharedMedia
  faces, OptionsScroll minor 14 and OptionsMedia minor 6) and `skinPickerWarm = "idle"` (the skin
  picker's faces, OptionsSkinPickerQueue minor 4; the key itself is Options minor 42).
- **Write long reports in steps.** The DebugLog descriptor's `stepReports = true` (DebugLog minor 26)
  writes a `D:Report` longer than `REPORT_SYNC_LINES` (100) a step a frame. Each step writes at most
  `REPORT_STEP_LINES` (50) lines within the 5 ms step budget. The host calls `D:CancelReport()` from
  its stand-down.
- **Ask a search for the rows it shows.** ForeverDB's `SearchItems`, `SearchNPCs` and `SearchQuests`
  keep only the best `limit` hits and scan the last query's hits when the new query holds it
  (ForeverDB minor 8, ForeverDBCreatures minor 2). A host passes the rows it draws as `limit`, not
  `math.huge`.
- **Avoid collector spikes**: reuse tables, and no closure per row.
- **Debounce** search input. `W.SearchBox` debounces typing by default (`opts.debounce`, default
  `W.SEARCH_BOX.DEBOUNCE`, 0.15 s). Enter, the clear mark and a host's `SetText` act at once, and
  `W.SearchFlush(box)` applies a pending change now. A host timer behind `onChange` is dropped, or kept
  alone with `debounce = 0`. The Autocomplete's provider is already asked once a burst
  (`AUTOCOMPLETE.DEBOUNCE`).

**Measured offline (MUST).** Every addon that draws a window ships, in `tests/perf.lua`, one
scenario for each window's first open, one for a full repaint, one for each transition (a test or sim
mode start included), and one for each stepped build, through the kit's frame-budget helpers
(`tests/_kit/perf_budget.lua`, kit revision 78, `LibKa0s v1.137.0`), loaded with `dofile`. The same
holds for the settings pages and report verbs above:
- a scenario for the first draw and a tab switch of each settings page **of the addon's own
  building**: a page whose tab carries a host-built list, maker or custom widget. That phrase means the
  same wherever this standard uses it. A page drawn wholly by the library's renderer from a schema owes
  no scenario here, because LibKa0s's own `tests/perf.lua` measures it, and it does not lift the
  performance-§12 exemption;
- a `B:frame` scenario for each report verb whose output can pass `REPORT_SYNC_LINES` or whose
  collection walks SavedVariables.

`docs/performance.md` names the pages and verbs it measured. The kit's helpers:

- `PB.new{ counters }` makes the run, `B:open`, `B:repaint`, `B:transition` and `B:frame` (each
  `B:check(kind, name, fn, spec)`) time a scenario, `B:stepped(name, step, spec)` times stepped
  work by its largest step, and `B:finish()` closes the run.
- Each check carries **ceilings** on its deterministic figures (`spec.ceilings`: bytes, client API
  calls counted through `PB.countCalls(mocks)`, rows built) or **exact** figures (`spec.exact`), judged
  strictly, and its largest ms judged against the budget times `PB.FACTOR` (2). `KA0S_PERF_FACTOR`
  **MAY** widen the factor on a slow machine; nothing narrows it below 1. This is the one wall-clock
  judgment performance-§9 sanctions.
- **The counts carry the check, not the ms (MUST).** The headless mocks understate a frame's and an
  AceGUI widget's cost by two to thirty times (01_AUDIT.md §6, S-5), so a scenario that passes on ms
  alone protects nothing in the client. Each check **MUST** hold at least one deterministic count as a
  ceiling or exact figure, beyond bytes, through the run's or the check's `counters`. Examples: widgets
  acquired, frames created, rows built, rows bound (a virtual list's binds), faces loaded, lines
  written, steps taken, client API calls. The ms stays a factor-scaled check against the budget. An
  audit's measured widget or frame count is a ready-made ceiling.
- A ceiling is the measured figure plus a small margin (about 2%), with the measured figures and the
  date in a comment beside it, so a later run can tell a regression from a margin.
- Data the scenario needs is invented: never a ForeverDB, QuestieDB or other GPL row (clients-§11,
  anti-pattern #129).
- A window the headless harness cannot drive is named in `docs/performance.md` with the reason, and
  measured in game instead.
- An addon with no window, no transition, no stepped work, no settings page of its own building and
  no report verb past the thresholds above owes no budget scenario, and its `docs/performance.md` says
  so in one sentence.
- **Neither exit from the harness suspends them (MUST).** An addon holding the performance-§12
  no-combat-path exemption that draws a window still owes its scenarios (performance-§12, *What the
  exemption suspends*). So does an addon whose `## Documented deviations` register declines or defers
  the performance-§1 harness wiring. Both exits are about cost over a fight. A window opens out of
  combat, and that is the frame this section measures (01_AUDIT.md §6, S-1).

**Measured in game (SHOULD).** Each window's open and each transition **SHOULD** be bracketed by the
debug console's open timer (`LibKa0s-DebugLog-1.0`, DebugLogTiming minor 1): `local t =
D:OpenTimer(label, "open")` (or `"transition"`), `t:Mark(part)` between the parts of the work, and
`t:Done()`, which writes one `[TIMING]` line through the gated sink with the ms, the parts, the heap
move, `(first)` on the label's first use in the session and `(over the N ms budget)` past it. The
addon's diagnostics report **SHOULD** list `{ "timing", D.TimingSection }` among its sections
(debug-logging-§14), and `D:WatchLongFrames(true)` names any frame past 100 ms while debug logging is on,
with the host's last work from `D:TimingNote(what)`. These lines are the owner's smoke evidence: a
smoke row in `docs/smoke-tests.md` names the window and the line to read, with its result left blank
for the owner.

**A release check (MUST).** `B:finish()` exits 1 on any breach, so a scenario over budget or over a
ceiling is `perf` not passing, which blocks the tag under automated-tests-§3's release gate and never a
commit (testing-§4). The vendored runner counts each `budget: <name> <kind> <ok|OVER>` line into
`manifest.json`'s `suites.perf.budgets` (`{ checked, over }`) and the `RESULTS.md` Perf cell
(`pass (budgets K/M)`; automated-tests-§4). A release whose perf suite printed no budget line from an
addon that draws a window has not measured this section, and its `ANALYSIS.md` says so.

### 14. Large data loads (MUST from the re-vendor, v2.136.0)

**The source.** LibKa0s#150 and the owner's rulings of 2026-12-19 (Ka0sAddonsCommonTasks
`docs/2026-12-19-PERF_LOADS_WINDOWS/00_OVERVIEW.md`). Measured offline over the real data on
2026-12-18, ForeverDB's base addon costs about 0.5 s and 128 MB in one frame, and ForeverDB_Full about
0.85 s and 210 MB. Ka0s Item Search (now Search Master) loaded the base in the frame after the first item hover and Full
on its window's first open, so each showed as a hitch the player felt.

**What is large.** A **large dependency** is a LoadOnDemand data addon (ForeverDB, ForeverDB_Full,
ForeverDB_Locales, any other), an embedded data file, or a SavedVariables table the addon walks or
indexes, whose load or build measures past the 5 ms step budget (performance-§13).

**When a large dependency may load (MUST).**

- **ForeverDB loads through the library's scheduler.** From `LibKa0s v1.137.0`
  (`LibKa0s-ForeverDB-1.0`, key 8.1.1, `ForeverDBLoad.lua`), a host states its wish once, at
  `OnEnable`, with `ScheduleLoad{ host, moment, full, delay }`. The base's default moment is
  **`"idle"`**: `LOAD_DELAY` (5) seconds after `PLAYER_ENTERING_WORLD`, out of combat, **once a
  session, shared by every addon** (owner ruling 2 of 2026-12-19; the memory it costs is accepted).
  `"use"` and `"never"` are the values a setting offers where memory is the trade-off; across hosts
  the strongest wish wins (`LoadMoment()`, idle over use over never), so two addons never each pay
  for a load. ForeverDB_Full stays the host's own policy, given as the `full` moment through the
  same gate (clients-§11).
- **Never on a hover's, key's or tooltip's frame.** A handler that needs the data and finds it
  unloaded (`IsLoaded()` false) **MUST NOT** make the call that loads it, a lookup included: it asks
  `RequestLoad{ host, full, onDone }`, paints from what it has, and repaints in `onDone`, which runs
  a frame after the load. The same holds for a window's open: its first paint never waits on the
  load in its own frame.
- **Never in combat.** The scheduler waits for `PLAYER_REGEN_ENABLED` and loads on the frame after.
  A host **MUST NOT** route around it, and its own combat deferral for the load is deleted at
  adoption.
- **Never in the login, world-entry or regen frame.** A large load, or a build over loaded data, never
  runs in the frame of `PLAYER_LOGIN`, `PLAYER_ENTERING_WORLD` or `PLAYER_REGEN_ENABLED` (performance-§13,
  *Never stacked on the login, world-entry or regen frame*). The scheduler's idle moment and its
  post-combat load already keep out of them. A load of the addon's own that was deferred out of combat
  starts at least a frame after the regen event. Ka0s TradeCraft's and Ka0s Search Master's loads in the
  regen frame are the measured cases (01_AUDIT.md §6, S-2).
- **Never by the addon's own `LoadAddOn`.** An addon **MUST NOT** call `LoadAddOn`,
  `C_AddOns.LoadAddOn` or any alias of them on a ForeverDB part (clients-§11). For any **other** large
  LoadOnDemand dependency, until a library scheduler covers it, the addon's own loader keeps the same
  rules: idle after login or on a player's ask through a later frame, never in combat, and
  `Stepper.Hold(key)` while the load is pending and `Stepper.Release(key)` in its frame, so no stepper
  steps in it.

**Builds over loaded data are stepped (MUST).** An index or derived table built over loaded data,
or over an addon's own large SavedVariables, whose build measures past 5 ms runs in steps through
`LibKa0s-Stepper-1.0` (performance-§13), **never in the load's own frame**: the scheduler's load calls
`Stepper.SkipFrame()`, and a step that would have landed in that frame waits for the next.
`ForeverDBCreatures.PrepareIndexesStep` is the worked example. For an addon's own data the addon
**SHOULD** also split hot from cold SavedVariables and prune history to a cap.

**Login timers that walk SavedVariables are combat-gated (MUST).** A timer armed at login or world
entry that walks or rewrites the addon's SavedVariables (a prune, a backfill, a migration sweep, a
rebuild) **MUST NOT** run in combat, however cheap it measures today:
- it runs through `Stepper.WhenIdle(key, fn)`, which waits for `PLAYER_REGEN_ENABLED`;
- or through a stepper paused in combat (the default);
- or it checks `InCombatLockdown()` when it fires and re-arms for after combat.

A login can land mid-fight (a `/reload` in a raid, a disconnect), and a table that grows with play
outgrows its first measurement. The measured cases are Ka0s Bank Ledger's, Ka0s Drop Watcher's and
Ka0s Loot History's prune and backfill timers, all under 4 ms when audited and none combat-gated
(01_AUDIT.md §6, S-3).

**Time and memory in diagnostics (MUST).** The addon's diagnostics report (debug-logging-§14) shows
each large load's time and memory. For ForeverDB the library prints `LoadLine()` under its
`ForeverDB:` line once a host has asked for a moment or a load was made (DebugLogDiagnostics minor
18), and the host suppresses nothing. A large load of the addon's own prints one line of the same
shape: `<what> load: moment=<moment>; <ms> ms +<MB> MB (<via>)`. `docs/performance.md` records each
large dependency's size on disk, its moment and, once measured, the memory it adds (clients-§11).

**Declared in `DEPENDENCIES.md` (MUST).** The runtime section (documentation-§7) carries a **`Large
data`** row for each large dependency: its name, size on disk, the memory it adds once loaded
(measured, or *unmeasured*), its moment and the setting that picks it, what loads it (the library's
scheduler or the addon's own loader) and its combat rule. An addon with none says `Large data: none`
there.

**The static check (MUST).** The vendored kit's `test_foreverdb_loads.lua` (kit revision 78) is listed
in `tests/run.lua` as `{ name = "test_foreverdb_loads", dir = "tests/_kit/" }`. It fails on any
`*LoadAddOn` call naming a ForeverDB part, or a computed name in a file naming ForeverDB, in tracked
`.lua` outside `libs/` and `tests/`; comments, definitions, mentions in strings and other addons'
loads are not findings. An excused file is a row in `tests/foreverdb_loads_allow.lua` carrying a
`path` and a `reason`, and a row with neither, or a stale row, fails. Declining the suite is a
`## Documented deviations` row under `performance-§14`.

**What the check covers (MUST).** A bare `LoadAddOn` is not the only way a load lands on the wrong
frame. The rule reaches every call that loads, and so does the check:
- `LoadAddOn` and its aliases;
- the library's load functions, which are `LibKa0s-ForeverDB-1.0`'s `LoadFull()` and `Available()`
  (each loads when its part is not loaded) and a lookup that loads (`ItemSources` and its kin while
  `IsLoaded()` is false);
- a host wrapper of any of those. Ka0s TradeCraft's `Classify:LoadSources` and `NS.ForeverDB.LoadFull`
  are the measured cases; only they and Ka0s Search Master load today (01_AUDIT.md §6, S-6).

Called from a hover, a key, a tooltip, a window's open, a login path or the regen frame, each is the
same finding as a bare `LoadAddOn`. `ScheduleLoad` and `RequestLoad` are the sanctioned calls, and so
is a lookup made only after `IsLoaded()` answered true.

A load that is legitimate where it stands is a recorded exception, never a silent pass. The record
names the file, the call and why that frame is right. The measured case is Ka0s Aura Master's
`Blizzard_AuraContainer` load at login: a small Blizzard_ addon its containers need before the first
aura, not a large dependency. Where the kit sees the call, the record is a
`tests/foreverdb_loads_allow.lua` row with that `reason`. Where it does not yet see it, the record is a
line in `docs/performance.md`, because an allowlist row that excuses nothing fails as
stale. It moves into the allowlist in the re-vendor that brings a kit which reads the call.

Kit revision 78 reads only `*LoadAddOn` calls on ForeverDB parts. Until the kit reads the library's
load functions and host wrappers (open-evolutions, *The load check reads the library's load
functions*), the audit greps each tracked `.lua` outside `libs/` and `tests/` for them (`LoadFull`,
`Available(`, `RequestLoad`, `LoadAddOn`, and every call into the ForeverDB major that answers data,
such as `ItemSources`, `Search*` and `Vendor*`, not behind `IsLoaded()`) and reads each caller's frame by hand (AUDIT.md). A caller on
a wrong frame is a MUST finding (anti-pattern #138). A `LoadAddOn` on a login path with no record is a
finding too.

**An offline scenario (SHOULD).** An addon that builds over large data **SHOULD** carry a
`B:stepped` scenario (performance-§13) over a large **invented** fixture that asserts the rows exact
and the largest step within budget times the factor. `LibKa0s`'s own `tests/perf.lua`, over
`tests/fixture_fdb_large.lua`, is the worked example. Its largest creature-index step measured 7.4 ms
at `LibKa0s v1.137.0`, inside the factor and over the 5 ms budget; that is recorded in its release
`ANALYSIS.md` as owed work (open-evolutions, *Splitting the creature index's unsplittable steps*), not
as compliance.
