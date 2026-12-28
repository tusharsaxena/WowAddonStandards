> Part of the **[Ka0s WoW Addon Standard](../STANDARDS.md)** — the split standard. Cross-references use the `filename-§N` form (see the index's section map).

## TOC file

### 1. Required fields

The metadata block **MUST** use this **exact field order** (omit a line only when the field genuinely doesn't apply); no blank lines inside the block:

```
## Interface: <latest Retail>            -- SINGLE number; latest Retail patch (toc-file-§3)
## Title: Ka0s <Human Name>              -- prefix every Ka0s addon
## Notes: <one-line user-facing description>
## Author: add1kted2ka0s
## Version: <semver>                     -- managed by bump-version skill
## IconTexture: Interface\AddOns\<Folder>\media\logos\<addon>.logo.128.tga   -- the addon's OWN logo (toc-file-§1, layout-§4)
## SavedVariables: <Addon>DB, <Addon>PerfDB   -- settings global + diagnostics ring (toc-file-§2)
## OptionalDeps: Ace3, LibStub, CallbackHandler-1.0, LibSharedMedia-3.0
## DefaultState: enabled
## Category-enUS: <a category string the client accepts>   -- see the note below the block
## X-License: MIT
## X-Standard: https://github.com/tusharsaxena/WowAddonStandards
## X-Curse-Project-ID: <id>              -- mandatory once published on CurseForge; omitted (with a comment) before that
## X-Wago-ID: <id>                       -- optional; only if listed on Wago
## X-WoWI-ID: <id>                       -- optional; only if listed on WoW Interface
```

- **MUST** follow the field order above so every Ka0s TOC reads identically. The file listing that follows the metadata block has its own required structure (toc-file-§5). Reference implementation (in the collection): the modular tracker's TOC.
- **MUST** have `X-License: MIT`. **MUST NOT** ship "All Rights Reserved".
- **MUST** have `X-Standard:` pointing at the standards repo, declaring the addon is built to this standard.
- **MUST** have `X-Curse-Project-ID` once the addon is published on CurseForge (the collection's distribution platform). **Published means the CurseForge project exists** (owner ruling of 2026-12-10, v2.130.0): the id goes in as soon as the owner creates the project, before its first file is uploaded, in the same change as the README's published-version badge (documentation-§1). **Before** the project exists the field is **omitted**, and the omission is **compliant**: an unpublished addon **MUST NOT** carry a placeholder, invented, or borrowed id — the packager uploads to whatever project the id names, so a placeholder does not fail loudly, it publishes this addon into somebody else's project. An unpublished addon **SHOULD** carry a one-line comment where the field would go (`# X-Curse-Project-ID: not published on CurseForge yet`), in the field's own position, so the next reader sees a decision rather than an oversight. With that comment present the absence needs **no deviation-register row** — the same shape toc-file-§5 uses for a forced within-section order. Filing the absence as a deviation files a row no act of the addon can close. `X-Wago-ID` and `X-WoWI-ID` are **optional** (**MAY**) — include each only when the addon is actually listed on that platform (Wago / WoW Interface respectively); an addon that doesn't publish there simply omits the line. Keep the field **order** above regardless (Curse → Wago → WoWI).
- **MUST** set `## IconTexture:` to the addon's **own logo**, at the absolute in-game path `Interface\AddOns\<Folder>\media\logos\<addon>.logo.128.tga`. The field was *optional but encouraged*; it is now required, because that same file is also the minimap button's icon and the broker object's icon (launcher-§4), so the AddOns list, the minimap and a broker display show one identity rather than three. **MUST NOT** use a **Blizzard icon path** (`Interface\Icons\…`) or a **numeric file id**: a borrowed icon makes the addon look like something else in the one list where the player is deciding what to turn off, and a bare number says nothing to the next person reading the TOC. The file's exact format and the recipe that generates it are **layout-§4** (128×128, uncompressed 32-bit TGA), which owns shipped media; do not restate them here (**anti-pattern #82**).
- **SHOULD NOT** declare hard `Dependencies`. Use `OptionalDeps` and shim missing libs with soft fallbacks. Reference implementation (in the collection): the absorb-shield tracker ships an AceDB-missing flat-table shim and LSM-missing Blizzard fallback constants, so it loads even with no libs present.

**`Category-enUS` — the value MUST be a string the client accepts, and any list here is illustrative.**
The category set is **Blizzard's**, not this standard's, and it changes between client builds. The
normative requirement is only that the value is a category string the current client accepts, spelled
exactly as Blizzard spells it — including the ampersand and the spaces in the multi-word ones.

Commonly used, as an **illustration and not an enumeration**: `Combat`, `Group`, `Auction`, `Chat`,
`UI`, `Misc`, `Chat & Communication`, `Roleplay`, `Quests & Leveling`, `Professions`, `Map & Minimap`,
`Class`, `Unit Frames`, `Action Bars`, `Tooltip`, `Buffs & Debuffs`, `Combat Log`, `PvP`, `Data
Broker`, `Development Tools`.

An earlier version of this section listed six values as a closed set. That was the incomplete half of
the disagreement: `Chat & Communication` is a real Blizzard category, and narrowing an addon's TOC to
`Chat` to satisfy the enumeration would list it under a category Blizzard does not use. **Do not file a
deviation against a `Category-enUS` value on the strength of a list in this document** — check it
against the client.

### 2. SavedVariables naming

- **MUST** name the settings global `<Addon>DB`. Already universal in the collection.
- **MUST** declare exactly **two** SavedVariables globals in the order above **when the performance harness is wired**: `<Addon>DB` (the AceDB tree) and `<Addon>PerfDB` (the performance capture ring, performance-§5). The second is the standard's sanctioned **diagnostics global** (savedvariables-§4), a store deliberately outside the profile tree so it never rides profile copy, reset, or switch. An addon holding a recorded **no-combat-path exemption** (performance-§12) declares **one**: `<Addon>DB` alone, because nothing would ever write the ring. So: **two when wired, one when exempt, and one more only for the saved index table of savedvariables-§4**, `<Addon>IndexDB`, declared **last** and only by an addon that hands it to the library. Any other top-level global is non-compliant either way, and a `<Addon>PerfDB` declared by an exempt addon is a global nothing writes.
- **SHOULD NOT** use `SavedVariablesPerCharacter` unless the data is genuinely per-character (most Ka0s addons run profile-per-character via AceDB; that's enough).
- **MUST** declare `schemaVersion = 0` in defaults — the pre-migration floor, never the current version, which lives in `NS.SCHEMA_VERSION` (savedvariables-§1 says why and who advances the stamp). **MUST** ship a `Database.lua` migration runner even if the body is empty — schema migration is a from-day-one concern.

### 3. Clients and the Interface line

The collection supports **Retail and WoW Forever** from one codebase, both by default and one only by the owner's decision (clients-§2). Which of the two an addon ships today is its **Clients** value in the roster (`ADDONS.md`), and the value decides the TOC. Whatever the value, there is **one** TOC, `<Addon>.toc`, and **no** per-client TOC file.

- **MUST** ship a single, unsuffixed TOC. **MUST NOT** ship per-flavor TOC files (`_Mainline`, `_Classic`, `_Vanilla`) or use `enable-toc-creation` flavor fan-out.
- **`Retail · Forever`** (a ported, dual-client addon) **MUST** carry one `## Interface:` line with **two** numbers, the latest Retail patch and Forever's: `## Interface: <retail>, <forever>`, today `120105, 16001`. The line stays comma-separated in one TOC, and the client picks the number that matches it. **No** load-gating line.
- **`Retail`** (Retail-only by the owner's decision) **MUST** carry **one** `## Interface:` number, the latest Retail patch, **and** both load-gating lines, so that the Forever client never lists the addon:

  ```
  ## Interface: <retail>
  ## AllowLoadGameType: standard
  ## ExcludeLoadGameType: camelot
  ```

  Both lines are needed: the wiki warns that when at least one game type is named and none is recognized by the client, the condition counts as satisfied, so an allow-list alone is not a safe gate and the exclude line is the one that holds. `ExcludeLoadGameType` is a directive from client 12.0.0, so the Retail number must be 12.0.0 or later, which every Ka0s addon is. Spelling and values: warcraft.wiki.gg, [TOC format](https://warcraft.wiki.gg/wiki/TOC_format) (the `AllowLoadGameType` and `ExcludeLoadGameType` directives; the game types are `standard`, which is Retail, and `camelot` and `forever`, which name WoW Forever). The two directives are the only form the standard uses; the inline `[AllowLoadGameType ...]` suffix on a file line is not part of the standard.
- **`Forever`** (Forever-only by the owner's decision, clients-§9) **MUST** carry **one** `## Interface:` number, Forever's, **and** both load-gating lines, the Retail pair with the game types swapped, so that the Retail client never lists the addon:

  ```
  ## Interface: 16001
  ## AllowLoadGameType: camelot
  ## ExcludeLoadGameType: standard
  ```

  Both lines are needed for the reason the `Retail` bullet gives: on the Retail client an allow-list naming only a game type it does not recognize would count as satisfied, and `ExcludeLoadGameType: standard` is the line that holds there. `ExcludeLoadGameType` is a directive from client 12.0.0, and every live Retail client is past it. The Forever number alone does not keep the addon off Retail, because a player can load an out-of-date addon. That Retail does not list the addon is a smoke check (clients-§6), not an assumption. `camelot` is the token the standard uses for Forever in both directions (the `Retail` bullet excludes it); `forever`, its wiki synonym, is not used.
- **`Retail (port pending)`** **MUST** carry **one** `## Interface:` number and **MUST NOT** carry a load-gating line: Forever players already run some of these addons out of date, and a gate would cut them off before the port decides anything (clients-§8).
- The standard deliberately carries no literal for the Retail number, because a number written here goes stale the next patch: the collection's current value is the one its addons ship (the roster, `ADDONS.md`, lists them), and `/dev-copilot:wow-bump-interface` determines the Live value and bumps it each patch. The Forever number is `16001` (clients-§1) until Blizzard moves it.
- **MUST NOT** ship `_Mainline`/`_Classic` or `_Retail`/`_Forever` data splits by file or TOC suffix that the client loads per flavor. Data files are plain (`Spells.lua`, `Data*.lua`). The one exemption is clients-§5's seed pair: two plainly named files (`data/Seeds_Retail.lua`, `data/Seeds_Forever.lua`) or two tables in one file, **both loaded by the one TOC on both clients**, with the list chosen at runtime through `ClientKey()`. Loading is not what differs per client there; only the choice is.
- **MUST NOT** use `if WOW_PROJECT_ID == ...` ladders inline in feature code, or anywhere outside `LibKa0s-Compat-1.0`. Detection goes through the Compat API (clients-§3); a genuine cross-patch version check is a Retail-patch check and is branched in the compat family (`core/Compat.lua` or a `core/Compat<Topic>.lua`) behind a named flag (compat).
- The README `[wow]` badges (one per client, canonical templates `![Interface](https://img.shields.io/badge/<Expansion>-<X.Y.Z>-purple)` for Retail and `![Interface](https://img.shields.io/badge/Forever-<F.G.H>-brown)` for Forever, documentation-§1 #1) **MUST** show the same number or numbers as the TOC and stay in lockstep with it: bumping `## Interface:` and updating the badge is **one change**, never deferred (documentation). A `Retail · Forever` addon carries both badges, a `Retail` addon the Retail one and a `Forever` addon the Forever one (documentation-§1 #1).

### 4. File listing

- **MUST** list `.lua` files in dependency-correct order. **MUST NOT** rely on alphabetical loading.
- **MUST NOT** list `Bindings.xml`. The client reads an addon's key bindings from that file by its name and place at the root, never through the TOC (layout-§1).
- **MUST** list every vendored library **directly** in the `# Libraries` section (toc-file-§5) — one entry per library (its `.lua`, or the library's own packaged `.xml` such as `AceGUI-3.0.xml`), in dependency order. **MUST NOT** delegate library loading to an addon-authored `embeds.xml` (or any other aggregate `.xml` the TOC loads as a single line): the wrapper hides the load order from the TOC that every Ka0s addon otherwise reads identically, and splits "what loads first" across two files for no benefit at Ka0s file counts. The TOC is the single, self-documenting load-order source of truth (anti-patterns #38).

### 5. File-listing structure (after the metadata block)

The metadata block (toc-file-§1) is followed by **one blank line**, then the file listing broken into **commented sections in load order**. Every Ka0s TOC uses the same section comments so the load order is self-documenting. Reference implementation (in the collection): the modular tracker's TOC.

```
# Libraries (must load first)
libs\LibStub\LibStub.lua
libs\CallbackHandler-1.0\CallbackHandler-1.0.lua
libs\AceAddon-3.0\AceAddon-3.0.lua
...
libs\LibKa0s\LibKa0s.xml                 -- Ka0s-owned shared modules, after Ace3 (library-stack-§7)
libs\LibKa0s\LibKa0sForever.xml          -- only with "LibKa0s forever: yes." (library-stack-§7)

# Locales
locales\enUS.lua

# Core
core\Compat.lua                          -- conventional: reached through closures at call time
core\MediaSetup.lua                      -- LOAD-BEARING: publishes NS.MediaFont, which Constants
                                         -- resolves FONT_MONO from at file load
core\Constants.lua
core\State.lua
core\Util.lua
core\PerfSetup.lua                       -- LOAD-BEARING: before any module taking NS.Perf as an
                                         -- upvalue (performance-§1)
core\Database.lua                        -- conventional, as are the lines above it without a note
core\<Addon>.lua

# Defaults
defaults\Profile.lua

# Modules
modules\<Feature>.lua

# Settings (last — depend on everything else being initialized)
settings\Panel.lua
settings\...
```

- **MUST** use `#` section headers, in the order **Libraries → Locales → Core → Defaults → Modules → Settings** — the same folder load order `layout-§1` states, expressed as the headers an author is actually looking at while writing a TOC. Libraries always load **first**; settings **last**, because a settings panel depends on every module it configures already being initialized.
- **MUST** end the file with a single trailing newline.
- **A path a comment names MUST exist (v2.125.0, from test-kit revision 68, `LibKa0s v1.123.0`).** Every `core\`, `modules\` or `settings\` path that a comment line of a root `.toc` names (`#` and `##` lines alike, either slash direction) **MUST** resolve, compared case-insensitively, to a tracked file or to a folder a tracked file sits in; a `*` glob resolves when one tracked file matches. A load-order comment that names a deleted file misleads the next reader exactly where the annotations below ask them to trust it: Ka0s Drop Watcher's TOC named the deleted `modules\Gear.lua` in three load-order comments for months (audit DRW-12). The gate is the kit suite **`tests/_kit/test_toc_paths.lua`** (gate rule `toc-file-§5`), declared in `tests/run.lua` as `{ name = "test_toc_paths", dir = "tests/_kit/" }` (testing-§9's kit-directory form), with `Kit.tocPaths = { root = ... }` optional; a stale path **fails** it. It binds at the addon's re-vendor of kit revision 68, before which a stale comment path is a re-vendor item; measured on 2026-11-30, Ka0s Bank Ledger (`BankLedger.toc:64`) and Ka0s Panel Master (`PanelMaster.toc:77`) each name the retired `modules/DebugLog.lua` and fix the comment in that re-vendor.

**The file sequence *within* a section is illustrative, not normative.** The block above is a reference
implementation. Read it as one: the two MUSTs are the **section-header order** and the single trailing
newline, and nothing else in that block is a rule.

Specifically, the within-`core/` sequence shown — `Compat → Constants → State → Util → PerfSetup →
Database → <Addon>` — is **not** an ordered MUST, and it is **not achievable** in every addon. An addon
whose `Namespace.lua` bootstraps the `NS` table that `Compat.lua` and `Constants.lua` then attach to
**cannot** put `Compat` first; the bootstrap has to load before the files that extend it. Filing that as
a MUST failure is filing the reference implementation's incidental order as a rule.

What the within-section order **MUST** satisfy is the load-order constraints the code actually has —
the bootstrap before whatever attaches to it, `core\PerfSetup.lua` before any module taking `NS.Perf`
as a load-time upvalue (performance-§1, performance-§2) — and nothing more.

- An addon whose bootstrap forces a different within-section order **MUST** state the reason in a
  **comment in the TOC itself**, immediately above the affected lines, where the next reader and the
  next auditor both already are.
- With that comment present the ordering is **compliant** and needs no deviation-register row: a
  register row records a departure from a rule, and there is no rule here to depart from.

**Every position in the listing is one of two things, and the TOC says which.** The test is
**positional**: a position is **load-bearing** when moving the line to any other place the
section-header **MUST** above still allows would change behavior. That happens in exactly two ways:

- **(a) A file-scope read the section order does not already fix.** The file reads, as it loads,
  something published by an earlier file **in the same `#` section** — a library major taken as an
  upvalue from a seam above it, a constant computed from a seam that loaded earlier, a member
  another `settings\` file published one line up — or by a file whose position relative to it the
  section order does not pin.
- **(b) An append to an ordered table.** The file appends to a table or list whose order **is** TOC
  order and that is read in that order: a row appended to a dispatch table such as
  `NS.FEATURE_EVENTS` for an event another file also handles, so the line decides **which handler
  runs first on a shared event**; a schema row appended to a runtime row list; a sink, listener or
  cleanup step added to a list that is walked in insertion order. Nothing here resolves at load,
  and the position is load-bearing all the same.

A position is **conventional** when neither holds: everything the file needs is reached through a
closure at call time, **or** its only file-scope reads are of members the mandated section order
already places above it — a `modules\` file reading `NS.Constants` (`core\`) at load, a `settings\`
file reading `NS.C` (`defaults\`) at load. Such a line is free to move within its group and only
reads oddly out of place. Its comment **MAY** note the cross-section dependency; it is not the
load-bearing kind, because no move the header **MUST** permits can break it.

The distinction is worth a rule rather than a habit because of how the load-bearing kind fails:
silently, and only in the client. A media seam that publishes `NS.MediaFont` sits above
`core\Constants.lua` because `Constants` resolves its monospace font from it **at file load**; move
the seam below and nothing errors, no test goes red, and every consumer quietly gets the client
default font instead. The comment is the only guard there is.

- A line whose position is **load-bearing MUST** carry a comment saying so, at the line, naming
  **what resolves at load** for an (a) position, or **which ordered table and what must come
  first** for a (b) position — the event and whose handler runs before it — not merely that the
  order matters. `core\PerfSetup.lua` in the block above is the form: the constraint and its
  reason on one line.
- A position that is merely **conventional SHOULD** say that too, once per group rather than per
  line, so the next author knows which lines are safe to move without re-deriving the whole
  dependency graph. A TOC that annotates only its load-bearing lines leaves every other line
  ambiguous between "free" and "not yet understood".
- Moving an annotated line **MUST** be preceded by reading its comment. This is the one rule here
  that is about the reader rather than the writer, and it is the one the annotation exists for.

**The denominator this MUST is measured against.** The MUST above binds **load-bearing positions**,
and its denominator is the set of positions that actually are load-bearing under (a) and (b) —
established by reading **every listed file**, not by counting lines in the TOC and not by reading
only the seam files. Every listed file must still be read, because a position in any group can be
either kind: a `modules\` or `settings\` file is load-bearing when it reads a **same-section**
producer at load (a `settings\` file calling into what the `settings\` line above it published), or
when its row order on a **shared event** or in another **TOC-ordered table** matters — exactly as a
seam file (`*Setup.lua`) or `core\Constants.lua` is. A file-scope dependency on `core\` alone is
**not** enough: the header order already keeps `core\` above every `modules\` and `settings\` line,
so no permitted move breaks it. A constraint need not name a single file: when a line must sit **below at least one of** several files
(any of `X`, `Y` or `Z` publishes what it reads), its comment names **what resolves** and which files
satisfy it, rather than picking one of them as if it were the only one. An 81-line
listing with two load-bearing positions has a denominator of **two**: annotate both and the file
passes the MUST outright, and the seventy-nine other lines are not seventy-nine unmet MUSTs. An
unannotated **conventional** line is never a MUST failure. At most it is the SHOULD above, which is
graded separately, once per group, and files a SHOULD row.

**This is stated because an audit got it wrong.** The 2026-09-07 collection audit read the MUST
against every line of nine TOC files — 23 to 81 lines each — and on that arithmetic concluded the
rule was unsatisfiable and had to be rewritten. Measured against its own denominator the same nine
files were **eight** unannotated load-bearing positions in three of them, at the commits that audit
read: `KickCD@2373b215a5:KickCD.toc:55` and `:73`, `PrettyChat@fb03c21f83:PrettyChat.toc:40` and `:57`,
and four in `WhatGroup@509a36d6af:WhatGroup.toc` at `:44`, `:47` and `:53-56`. No per-repo
audit filed a per-line MUST row against the remaining six. The rule did not change; the denominator
did, and a rule counted against the wrong denominator looks unworkable long before it is. Those
counts are historical: they were taken under the pre-v2.81.0 wording, which also counted a
`modules\` or `defaults\` line whose only load-time read was in `core\`. Under the positional test
above such a line is conventional, so re-counted today the figure can only fall, and the point stands.

**Worked example — both kinds, one file.** The `# Core (the LibKa0s-Env seam loads first)` block of
`AbsorbTracker.toc` carries one of each and is the
form to copy:

```
# Core (the LibKa0s-Env seam loads first)
# The LibKa0s-Env seam: this addon reads its own TOC manifest through it. Nothing here is resolved
# at load, so this position is conventional rather than load-bearing.
core\EnvSetup.lua
# Before Constants, deliberately: Constants.FONT_MONO is resolved from the NS.MediaFont seam
# this file publishes, so a Constants that loaded first would resolve it to the fallback.
core\MediaSetup.lua
core\Constants.lua
```

`core\MediaSetup.lua` satisfies the **MUST**: the comment names the symbol that resolves
(`Constants.FONT_MONO`), the seam it resolves from (`NS.MediaFont`) and what moving the line would
silently do. `core\EnvSetup.lua` satisfies the **SHOULD**: it says the position is free, and why it
is free despite being a seam. `core\Constants.lua` carries nothing and is **compliant** — its
position is already pinned by the annotated line above it, and a rule that made every line restate
its neighbor's comment would be noise the next reader learns to skip.

**Worked examples — the two kinds outside `# Core`, and a counter-example.** Both load-bearing
shapes recur in `# Modules` and `# Settings`, modeled on `DropWatcher.toc`:

```
# Settings (last -- depend on everything else being initialized)
# LOAD-BEARING: publishes Settings.SchemaLib, which settings\Schema.lua calls :New on at file scope.
settings\SchemaSetup.lua
settings\Schema.lua
```

- **(i) A same-group file-scope read — load-bearing, kind (a).** `settings\Schema.lua` calls
  `Settings.SchemaLib:New` at file scope, and `settings\SchemaSetup.lua` — the line above, in the
  same section — publishes it. The header **MUST** lets the two lines swap, and swapping them breaks
  the load, so the producer's line carries the comment naming what resolves.

```
# LOAD-BEARING: appends its GROUP_ROSTER_UPDATE row to NS.FEATURE_EVENTS after
# modules\Situations.lua's (above), so the situation handler runs first and the roster handler
# second; a module declaring the event below it hears it after the roster is fresh.
modules\Roster.lua
```

- **(ii) A shared-event row — load-bearing, kind (b).** Two modules append a row for the same event
  to a dispatch table that is walked in TOC order. Nothing resolves at load, yet moving
  `modules\Roster.lua` above `modules\Situations.lua` reverses which handler runs first, silently. The
  comment names the **event**, the **table**, and **which handler must run first**.

```
# Conventional: publishes NS.Messaging; reads NS.Constants (core\, above) at load.
modules\Messaging.lua
```

- **Counter-example — conventional.** A `modules\` file whose only file-scope read is
  `NS.Constants` is **not** load-bearing: the header order already places every `core\` line above
  every `modules\` line, so no move the **MUST** permits can break the read. Marking it
  `Conventional` and naming the cross-section read is the **MAY** above, not a mislabel.

**Grading, so two auditors reach the same row.**

- A load-bearing position with no comment, or with a comment saying only *"order matters"* without
  naming what resolves: one **MUST** row, one row per position. This includes every **(b)**
  position — a row on a shared event or in another TOC-ordered table — left unannotated or
  labeled conventional: it is a **MUST** failure even though nothing resolves at load.
- A file whose load-bearing positions are all annotated and whose conventional groups are not: one
  **SHOULD** row for the file — never one per line, and never a MUST row.
- A file whose within-section sequence is unusual but dependency-correct and annotated: **no row**,
  per the ordering rules above.
