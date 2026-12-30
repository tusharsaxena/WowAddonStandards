# New Ka0s Addon — Context Pack (v2.154.0, 2026-12-31)


> ## ⚠ CRITICAL — FETCH THIS, NEVER STORE IT
>
> This pack is **scaffolding**. It is fetched at runtime, used for the session that scaffolds an
> addon, and **discarded**. It **MUST NOT** be copied into an addon repo — not as
> `docs/agent-context.md`, not under any other name (documentation-§3, anti-pattern #49).
>
> ```sh
> curl -fsSL https://raw.githubusercontent.com/tusharsaxena/WowAddonStandards/master/standards/NEW_ADDON_CONTEXT.md \
>   -o "$TMPDIR/NEW_ADDON_CONTEXT.md"      # a temp dir. NEVER the addon's docs/.
> ```
>
> Everything below is a **starter**: a kickstart walkthrough, a starter tree, starter snippets and a
> "definition of done for v0.1.0". Every question it answers is answered the moment the addon
> exists. Stored in the repo it becomes a brief that describes the addon on the day it was born,
> forever — and because it is loaded as **working context**, a stale copy does not go quiet, it
> gets followed. A pack still showing how to hand-write a debug console, a slash dispatcher or a
> test harness will get one hand-written, in an addon that replaced all three with `LibKa0s`
> (anti-pattern #47). Nothing goes red: no test covers a doc, and lint does not read prose.
>
> The durable per-addon context has its own required homes — the root `CLAUDE.md` stub (identity,
> standards compliance), `docs/ARCHITECTURE.md` (what this addon *is*) and `docs/testing.md` (how
> to verify it). Put lasting facts there. Never here.

**Work from this file in a temp directory for the scaffolding session, then discard it — it MUST NOT be written into the addon under any name (documentation-§3, anti-pattern #49).** Leave a short `CLAUDE.md` stub at the addon root, and put the durable per-addon context in `docs/ARCHITECTURE.md` and `docs/testing.md` (documentation). Self-contained — no external lookups required for an LLM or new contributor to scaffold a fully standards-compliant addon.

Authoritative reference: `WowAddonStandards/standards/STANDARDS.md`. This document is its operational distillation. Every Ka0s addon is built to the standard and references it: <https://github.com/tusharsaxena/WowAddonStandards>.

**Scope:** Retail and WoW Forever from one codebase (clients). A new addon is born dual-client: roster row `Retail · Forever`, one unsuffixed TOC with `## Interface: <retail>, <forever>`, detection only through `LibKa0s-Compat-1.0`, per-client features declared and gated at registration, per-client seed lists, and the suite green under both kit profiles (`KA0S_KIT_CLIENT`). Single-client (`Retail` or `Forever`) is the owner's decision, taken only when the addon's core does not exist on the other client, and the README and `docs/ARCHITECTURE.md` record the reason (clients-§2, clients-§7, clients-§9).

---

## Kickstart walkthrough

The ordered process for starting a new Ka0s addon that is **born compliant** with the current
standard. Steps run in the **new addon's repo** unless marked *[standards repo]*.

1. **Scaffold.** Run the `dev-copilot:wow-new-addon` skill, whose first step, `wow-scaffold`, does this (Ace3 stack, AceDB saved variables, modular
   folder layout, MIT license, AceConsole slash command). This lays down the skeleton the rest of this
   pack fills in.
2. **Work from this pack — never write it in.** Read it from your temp copy and build from it; it
   **MUST NOT** be written into the addon under any name (documentation-§3, anti-pattern #49). Leave
   a short root `CLAUDE.md` stub — the repo's only agent brief — and put the durable per-addon
   context in `docs/ARCHITECTURE.md` and `docs/testing.md` (documentation).
3. **Lay out files.** Use the modular `core/ defaults/ settings/ locales/ modules/` layout — see
   *Layout* below (it is the only layout; a small addon just has thin folders). Copy the vendored
   `libs/` set you actually `LibStub()` from an existing Ka0s addon so versions stay consistent, then
   vendor the **two Ka0s-owned payloads** from the `LibKa0s` repo's own folders — **byte-identical**,
   never from a sibling addon's possibly-stale copy (library-stack-§7, anti-pattern #45):
   - the repo's inner **`LibKa0s/` folder → `libs/LibKa0s/`**, copied **whole**, every module, even
     the ones the first release does not wire — and TOC-listed as the single line
     `libs\LibKa0s\LibKa0s.xml` in the `# Libraries` block **after Ace3**. Copying part of a
     multi-file major is anti-pattern #48. Then prune `libs/LibKa0s/media/icons/` to the icons the
     addon declares in root `CLAUDE.md` — the first carve-out, art not code (library-stack-§7, *The icon
     subset*, anti-pattern #95), and prune `libs/LibKa0s/media/sounds/` to its `LibKa0s sounds:`
     line, the second carve-out, which with no line means none (library-stack-§7, *The sound
     subset*). From `LibKa0s v1.138.0` prune the WoW Forever data files too, the third carve-out
     and the first of code: every file the tag's `LibKa0sForever.xml` lists, and that file, goes
     unless the addon declares `LibKa0s forever: yes.` because it reads ForeverDB or Recipes, in
     which case they stay and the TOC lists `libs\LibKa0s\LibKa0sForever.xml` on the line after
     `LibKa0s.xml` (library-stack-§7, *The Forever data opt-in*). The icon declaration covers the icons the library draws on the addon's
     behalf, a set closed at `close`, `copy`, `clear` and `info`, as well as every name the addon
     passes `NS.Icon` or a library widget itself.
   - the repo's root-level **`testkit/` folder → `tests/_kit/`** — a *sibling* of the ship folder, not
     inside it, so there is no `LibKa0s/testkit/` to copy from. It goes under `tests/`, **never**
     `libs/`, because it must not ship to the player (testing-§1).
4. **Fill in the starters.** Work through the *Starter snippets* (TOC, entry, `Compat` only if compat's
   applicability condition fires, `Locale`,
   `Database`, `Schema`, the six setup files, tests, message bus, `.luacheckrc`, `.pkgmeta`,
   `DEPENDENCIES.md`) and the
   *Hard rules cheat sheet* below. **The shared subsystems are consumed, not written**: the chat
   printer, the debug console, the slash dispatcher, the options toolkit and the performance harness
   are `LibKa0s` modules, and the addon is born with one **setup file** per module — a **descriptor**
   and a **degradation stub**, nothing else. Hand-building any of them is anti-pattern #47. When
   stuck, reproduce the described patterns in *Patterns to reproduce*.
5. **Write tests first.** Stand up `tests/` on the vendored `tests/_kit/` harness (testing) and drive
   each behavior test-first. Test what is **yours** — the descriptors, the degradation stubs, the
   addon's own logic — and do not re-test a library's internals; those cases live in the `LibKa0s`
   repo, and a second copy of them is exactly the duplication this arrangement exists to remove
   (testing-§8).
6. **Check Definition of Done.** Walk the checklist at the bottom before the first release (`releasing`).
7. **Register in the roster.** *[standards repo]* Add the addon's row to
   `WowAddonStandards/standards/ADDONS.md`. This puts it in scope for the next standards refresh — it
   is the only edit needed to bring a new addon into the collection.

Then keep it compliant over time with the `dev-copilot:` skills listed at the end of this file
(`wow-update`, `wow-health`, `wow-pre-release`, `wow-release`, …) and re-audit it as part of the collection.

---

## Identity

- **Author:** add1kted2ka0s (Ka0s)
- **License:** MIT (always; no exceptions)
- **Substrate:** Ace3
- **Scope:** Retail and WoW Forever (clients) — dual-client by default, with `## Interface: <retail>, <forever>` in the one TOC; single-client (`Retail` or `Forever`) only by the owner's decision
- **TOC `Title` prefix:** `Ka0s <Human Name>`
- **SavedVariables:** `<Addon>DB`
- **Slash:** 2-3 lowercase chars
- **Folder name:** PascalCase = TOC Title's CamelCase form (minus `Ka0s `)
- **Standard:** built to & references <https://github.com/tusharsaxena/WowAddonStandards>

## Layout

Every Ka0s addon uses one **modular** layout — `core/ defaults/ settings/ locales/ modules/` — no matter how small (layout). There is no flat variant: a three-file utility and a multi-feature suite share the same skeleton, so every repo reads identically and each file has one obvious home. A small addon simply has thin folders (a single `modules/` file, a one-row `settings/Schema.lua`), not a different structure.

---

## Starter tree

```
<Addon>/
  <Addon>.toc            -- one Interface line (latest Retail, plus Forever's number when dual-client; Forever's alone when Forever-only)
  Bindings.xml           -- key bindings: owed by every addon with a Show window entry (launcher-§6), else ONLY
                         -- if the addon ships bindings; exactly this name, at the root, never in the TOC; no Lua
                         -- beyond what the client requires, labels set from a module (layout-§1)
  core/                  -- dependency-correct order, NOT a fixed prefix (layout-§1); the
                         -- LOAD-BEARING positions are marked, and the TOC repeats the marks
    Namespace.lua        -- NS.PREFIX, the mandatory cyan chat tag (slash-commands-§4)
                            LOAD-BEARING: publishes the NS table every file below attaches to
    Compat.lua           -- deprecated-API shims; conventional (reached at call time); only when the addon owns one (compat)
    Compat<Topic>.lua    -- optional, one topic each, only once Compat.lua would pass 1000 lines; right after Compat.lua (compat)
    MediaSetup.lua       -- NS.Icon / NS.MediaFont from LibKa0s-Media-1.0 + the one RegisterLSM call
                            LOAD-BEARING: Constants resolves FONT_MONO from it at file load
    Constants.lua        -- incl. NS.Constants.LAYERS, the one strata and level table (frame-layering-§5)
    State.lua            -- session-only state incl. NS.State.debug (never in SV)
    EnvSetup.lua         -- NS.Env from LibKa0s-Env-1.0: TOC metadata, own version, map ID / zone
    CoreSetup.lua        -- NS.Print from LibKa0s-Core-1.0:New{prefix=...} (slash-commands-§4)
                            LOAD-BEARING: after the file defining NS.PREFIX, before anything printing
    PoolSetup.lua        -- NS.Pool from LibKa0s-Pool-1.0; only if the addon re-renders rows/bars
    ItemSetup.lua        -- NS.Item from LibKa0s-Item-1.0; only if the addon handles items
    PerfSetup.lua        -- NS.Perf = LibStub("LibKa0s-Perf-1.0"):New(descriptor) (performance-§1)
                            LOAD-BEARING: before any module taking NS.Perf as a load-time upvalue
    DebugLogSetup.lua    -- NS.DebugLog = LibKa0s-DebugLog-1.0:New(descriptor); publishes NS.Debug
    <Addon>.lua          -- AceAddon registration; promotes NS to AceAddon
    Database.lua         -- AceDB + migration
  defaults/
    Profile.lua
    Global.lua           -- only if needed
  locales/
    enUS.lua             -- canonical
    enUS_<Topic>.lua     -- optional split, once enUS.lua would pass 1000 lines (localization-§6)
    PostLoad.lua         -- derived-key aliases
  settings/
    Schema.lua
    Slash.lua            -- NS.COMMANDS + the LibKa0s-Slash-1.0 descriptor (slash-commands-§3)
    OptionsSetup.lua     -- NS.Helpers = LibKa0s-Options-1.0:New(descriptor) (options-ui-§1)
    <Page>.lua           -- one per settings page; registers its rows and its builder
  modules/
    <Feature>.lua
    Diagnostics.lua      -- the sections of `/<slash> diagnostics`; the library writes the rest (debug-logging-§14)
  media/                 -- typed subfolders (logos/, screenshots/, ...)
    fonts/               -- the shipped monospace TTF + its OFL.txt (debug-logging-§2)
  libs/                  -- vendored, committed
    LibKa0s/             -- the WHOLE ship folder, byte-identical to its repo, save media/icons/ and media/sounds/: the declared subsets (library-stack-§7)
  tests/
    _kit/                -- vendored from the LibKa0s repo's testkit/; never edited (testing-§1)
    run.lua              -- this addon's load list, lifecycle kick and suite list
    wow_mock.lua         -- thin extender over _kit/mock_base.lua
    test_*.lua           -- one suite per module
    test_surface_parity.lua  -- the stub-surface parity case, under exactly this name (testing-§8)
    test_vendor_sync.lua     -- delegates to tests/_kit/vendor_sync.lua; never reimplements it (testing-§11)
    test_disabled.lua        -- the disabled-state teardown (slash-commands-§7)
    perf.lua             -- offline scenario runner; OUTSIDE the green gate (performance-§9)
  tools/                 -- ONLY if the addon authors a generator: the PROGRAM lives here,
                         -- dev-only, .pkgmeta-ignored, never loaded and never in the TOC;
                         -- not a source folder, and its output stays where its reader
                         -- needs it (layout-§1)
  docs/                  -- ARCHITECTURE.md, testing.md, smoke-tests.md, planning; NO agent-context.md (documentation-§3); no TODO.md once released (documentation-§4)
    performance.md       -- required: the addon's perf page (performance)
    perf-analysis/       -- required: the standing IN-GAME capture store (performance-§8)
      README.md          --   the store doc + the capture index; the one file rewritten
      <run>/             --   one frozen bundle per capture: report.md, dump.json, ANALYSIS.md
    automated-tests/     -- required: the consolidated test record (automated-tests)
      README.md          --   what it is and how to run it
      RESULTS.md         --   GENERATED trend line, overwritten in place; every row names the
                         --   commit it measured and whether that tree was clean (automated-tests-§4)
      <run>/             --   one frozen bundle per run (automated-tests-§1)
    audits/<YYYY-MM-DD>/ -- retained audit-run history (audit-review-history)
    reviews/<YYYY-MM-DD>/-- retained code-review history (audit-review-history)
    revendor/<YYYY-MM-DD>-v<tag>/
                         -- retained re-vendor history, the folder naming the LibKa0s tag;
                            01_DELTA.md and 05_SUMMARY.md always, the rest as there is
                            something to write (audit-review-history)
  README.md (root, full)  CLAUDE.md (root, stub)  DEPENDENCIES.md (root)  LICENSE (root)
  .luacheckrc  .pkgmeta  .gitattributes   -- written FIRST, before anything above it (line-endings)
```

---

## Starter snippets

### TOC

Fixed field order (toc-file-§1), then a blank line, then the file listing in commented sections (toc-file-§5):

```
## Interface: <latest Retail>, <Forever>
## Title: Ka0s <Name>
## Notes: <one-line description>
## Author: add1kted2ka0s
## Version: 0.1.0
## IconTexture: Interface\AddOns\<Folder>\media\logos\<addon>.logo.128.tga
## SavedVariables: <Addon>DB, <Addon>PerfDB
## OptionalDeps: Ace3, LibStub, CallbackHandler-1.0, LibSharedMedia-3.0
## DefaultState: enabled
## Category-enUS: <Combat|Group|Auction|Chat|UI|Misc>
## X-License: MIT
## X-Standard: https://github.com/tusharsaxena/WowAddonStandards
# X-Curse-Project-ID: not published on CurseForge yet   -- a NEW addon has no CurseForge project yet:
#                                                        -- comment the field out here, and NEVER put a
#                                                        -- placeholder id in it; the real id goes in
#                                                        -- when the owner creates the project (toc-file-§1)
## X-Wago-ID: <id>

# Libraries (must load first) — vendored in libs/, .xml where the lib ships one, else .lua
libs\LibStub\LibStub.lua
libs\CallbackHandler-1.0\CallbackHandler-1.0.xml
libs\AceAddon-3.0\AceAddon-3.0.xml
# ...(one line per lib you LibStub)
libs\LibKa0s\LibKa0s.xml                 -- ONE line; the .xml is itself the file list

# Locales
locales\enUS.lua
#   locales\enUS_<Topic>.lua             -- only if enUS.lua was split, past 1000 lines (localization-§6); directly after it,
#                                        -- LOAD-BEARING: fills NS.L, which enUS.lua creates

# Core — dependency-correct order (layout-§1). Every LOAD-BEARING position says what resolves at
#        load; the unmarked lines are conventional and free to move (toc-file-§5).
core\Namespace.lua                       -- LOAD-BEARING: publishes NS and NS.PREFIX
core\Compat.lua                          -- conventional; omit if the addon owns no deprecated or version-variant call (compat)
#   core\Compat<Topic>.lua               -- only if the family split (compat); each one directly after Compat.lua, contiguous
core\MediaSetup.lua                      -- LOAD-BEARING: publishes the seam Constants reads FONT_MONO from
core\Constants.lua                       -- incl. FONT_MONO, resolved from NS.MediaFont at file load
core\State.lua                           -- NS.State.debug; conventional
core\EnvSetup.lua                        -- conventional
core\CoreSetup.lua                       -- LOAD-BEARING: after NS.PREFIX, before anything that prints
core\PoolSetup.lua                       -- conventional; omit if nothing re-renders
core\ItemSetup.lua                       -- conventional; omit if the addon handles no items
core\PerfSetup.lua                       -- LOAD-BEARING: before anything taking NS.Perf as an upvalue
core\DebugLogSetup.lua                   -- LOAD-BEARING: after Constants/State/CoreSetup, before any NS.Debug call
core\<Addon>.lua
core\Database.lua

# Defaults
defaults\Profile.lua

# Modules
modules\<Feature>.lua
modules\Diagnostics.lua                  -- conventional: the descriptor reads its sections at RUN time

# Settings (last — depend on everything else being initialized)
settings\Schema.lua
settings\Slash.lua
settings\OptionsSetup.lua                -- before every settings\<Page>.lua
settings\<Page>.lua
```

The marks are not confined to `# Core`. A position is load-bearing when a move the section headers
still allow would change behavior, so a `modules\` or `settings\` file carries a `LOAD-BEARING`
comment too when it reads a **same-section** producer at file scope (naming what resolves), or when
it appends a row whose order matters to a **TOC-ordered table** — a handler on an event another
module also handles, a schema row, a walked sink list — naming the table and what must come first.
A file whose only load-time reads are of `core\` or `defaults\` members is conventional: the header
order already fixes that. Where any of several files satisfies a constraint, the comment names what
resolves and which files satisfy it (toc-file-§5).

`libs\LibKa0s\LibKa0s.xml` is a **single** entry — naming the module files individually is the same
partial-vendoring mistake spelled differently, and it drifts the moment the library gains a file
(library-stack-§7). The library block never carries an addon-authored `embeds.xml` (anti-pattern #38).
An addon that declares `LibKa0s forever: yes.` (from `LibKa0s v1.138.0`) adds one more entry,
`libs\LibKa0s\LibKa0sForever.xml`, on the line directly after it; no other addon lists it
(library-stack-§7, *The Forever data opt-in*).

The `## Interface:` is **one line in one unsuffixed TOC** (toc-file-§3): a dual-client addon carries two numbers, `<latest Retail>, <Forever>` (today `120105, 16001`), and no load-gating line; a Retail-only addon, one number plus `## AllowLoadGameType: standard` and `## ExcludeLoadGameType: camelot`; a Forever-only addon, `## Interface: 16001` plus `## AllowLoadGameType: camelot` and `## ExcludeLoadGameType: standard`. Bump the Retail number each patch with `dev-copilot:wow-bump-interface`, and keep the README `[wow]` badge in lockstep. Field order and section comments are fixed (toc-file-§1, toc-file-§5).

### `<Addon>.lua` (entry)

```lua
local addonName, NS = ...
-- core/<Addon>.lua — AceAddon registration; the one place NS is promoted to an addon object.
local AceAddon = LibStub("AceAddon-3.0")
local addon = AceAddon:NewAddon(NS, addonName, "AceEvent-3.0", "AceTimer-3.0", "AceConsole-3.0")
NS.addon = addon

function addon:OnInitialize()
  NS:InitDB()            -- Database.lua
  NS:RunMigrations()     -- Database.lua; before anything reads NS.db.profile (savedvariables-§1)
  NS.CreateOptionsPanel() -- EAGER settings-category registration (options-ui-§1) — always visible in
                          -- the options list. Published by settings/OptionsSetup.lua; the page
                          -- BODIES stay lazy (first OnShow), only the category is eager.
                          -- Called in combat, the library parks it and replays it once at
                          -- PLAYER_REGEN_ENABLED (options-ui-§5); add no park of your own here.
end

function addon:OnEnable()
  -- Subscribe through Core's pcalled helper, never a bare RegisterEvent (events-frames-taint-§1):
  -- a name this build lacks lands in NS.rejectedEvents and every other event still binds.
  -- NS.SafeRegisterEvent(self, "PLAYER_ENTERING_WORLD", "OnEnter", NS.rejectedEvents)
end
```

### `Compat.lua`

Ship this file only if the addon makes a deprecated or version-variant client call outside `LibKa0s`'s majors, including a `LibKa0s-Compat-1.0` member it consumes (compat's applicability condition). An addon with none omits it, drops its TOC line, and records `compat-layer` as *Not applicable* in the Documentation map, citing the condition. A new addon starts with this one file. Only when it would pass 1000 lines does a topic move to a `core/Compat<Topic>.lua` that publishes into the same `NS.Compat` table, loads directly after this file and is named by path in its header (compat, *The compat family*).

```lua
local addonName, NS = ...
-- core/Compat.lua — root of the compat family, which is the sole home of every deprecated or cross-patch
-- API call (compat). Family: core/Compat.lua (this file only; list any core/Compat<Topic>.lua here).
NS.Compat = NS.Compat or {}
local Compat = NS.Compat
-- Shims Retail patch differences and the Retail/Forever split; the client questions (IsForever, IsRetail, ClientKey, ForClient) are LibKa0s-Compat-1.0's, reached as NS.Compat.X (clients-§3).
local CompatLib = LibStub and LibStub("LibKa0s-Compat-1.0", true)

-- Illustrative (compat): a member LibKa0s-Compat-1.0 carries is routed through it. Contract:
--   name, iconID, castTime, minRange, maxRange, spellID   -- or a single nil
-- Library absent: the major's documented absent answer (its API document, "Degradation").
Compat.GetSpellInfo = CompatLib and CompatLib.GetSpellInfo or function() return nil end
Compat.GetSpecialization = CompatLib and CompatLib.GetSpecialization or function() return nil end

-- A shim no major carries is written here, by hand.
```

Adopting `LibKa0s-Compat-1.0` (from `LibKa0s v1.55.0`) is optional, from v2.64.0 until a later version of the standard makes it a requirement (library-stack-§7). A reader's library-absent stub answers the absent value, as above, with no line. If you wire a guard member (`IsSecret`, `CanAccess`, `IsSafeKey`), its library-absent stub is the one-rung body the Compat API document's *Degradation* section gives, commented as a deliberate duplication — not the hand-rolling anti-pattern #47 (options-ui-§1).

### `Locale.lua`

```lua
local addonName, NS = ...
-- core/Locale.lua — NS.L and its metatable fallback; the key IS the English source string.
NS.L = setmetatable({}, { __index = function(_, k) return k end })
-- For non-enUS locales, gate at top of file:
-- if GetLocale() ~= "deDE" then return end
-- local L = NS.L
-- L["Scale"] = "Skalierung"
-- Input side (localization-§4): match game data on stable IDs/tokens — spellID, itemID,
-- classFile ("PRIEST"), instanceID, Enum.* — NEVER on a localized name string.
```

### `Database.lua`

```lua
local addonName, NS = ...
-- core/Database.lua — AceDB setup, the defaults tree and the schemaVersion migration runner.

NS.defaults = {
  profile = { -- defaults referenced by Schema rows
    -- NOTE: the debug flag is NOT here. It is session-only (NS.State.debug,
    -- default off, reset every /reload) and never persisted to SV (debug-logging-§5).
  },
  -- 0, never the current version: AceDB strips a value equal to its default at
  -- logout and backfills it onto legacy accounts (savedvariables-§1).
  global = { schemaVersion = 0 },
}

NS.SCHEMA_VERSION = 1   -- the runner's target: the highest step's `to`

-- Each step is idempotent against a fresh default profile. A profile-scoped
-- step sets `perProfile = true` and runs for every stored profile.
local STEPS = {
  { to = 1, run = function() end },   -- 0 -> 1: pre-versioning, a no-op
}

function NS:InitDB()
  NS.db = LibStub("AceDB-3.0"):New(addonName .. "DB", NS.defaults, true)
end

function NS:RunMigrations()
  local g, sv = NS.db.global, _G[addonName .. "DB"]
  for _, step in ipairs(STEPS) do
    if g.schemaVersion < step.to then
      if step.perProfile then
        for _, profile in pairs(sv.profiles or {}) do step.run(sv, profile) end
      else
        step.run(sv)
      end
      g.schemaVersion = step.to   -- the runner owns the stamp; reached only if the step returned
    end
  end
end
```

### `core/CoreSetup.lua` — the chat printer (`LibKa0s-Core-1.0`)

The secret-safe stringifier and the `NS.PREFIX`-tagged printer are the library's; what is the addon's
is the tag and the fallback. Sits after the file that defines `NS.PREFIX` and before everything that
prints (`core/PerfSetup.lua` first).

```lua
local addonName, NS = ...
-- core/CoreSetup.lua — NS.Print from LibKa0s-Core-1.0; every tagged chat line leaves through here.
NS.Util = NS.Util or {}
-- The HOST owns the rejected-event list: the library keeps no state and prints nothing, so the
-- addon surfaces this list in its [Init] summary or a debug verb (events-frames-taint-§1).
NS.rejectedEvents = NS.rejectedEvents or {}

local lib = LibStub and LibStub("LibKa0s-Core-1.0", true)
if not lib then
  -- Degrade, never error. Four settings files do `local print = NS.Print` at load, so a nil printer
  -- takes the whole settings UI with it and a no-op one makes /<slash> answer nothing. Keep short
  -- pre-library fallbacks, and say "not installed" ONCE — on the first line printed, not on every one.
  --
  -- The chrome degrades to NOTHING rather than to a hand-copied backdrop: Core.SKIN's values ARE the
  -- contract (standalone-windows), and a host copy of them is the copy that goes stale one hex digit
  -- at a time. SKIN is an empty TABLE rather than nil so a window may index it without a guard at
  -- every field, and MakeCloseButton answers nil — exactly what Core's own does where CreateFrame is
  -- unavailable, so the caller's existing nil check is the only one it needs. The degraded branch
  -- owes the caller the SAME NAMES the live seam publishes — the three chrome names and the three
  -- registration helpers — or a module that reads them loads against nil.
  NS.SKIN            = {}
  NS.ApplySkin       = function() end
  NS.MakeCloseButton = function() return nil end

  -- The SafeRegister* family as ONE-RUNG bodies (events-frames-taint-§1): a plain pcall with no
  -- C_EventUtils front gate, the failed name appended to `rejected` once. Dropping them would leave
  -- a degraded load with bare registrations, the silence the rule exists to prevent.
  local function reject(rejected, event)
    if not rejected then return end
    for i = 1, #rejected do if rejected[i] == event then return end end
    rejected[#rejected + 1] = event
  end
  NS.SafeRegisterEvent = function(target, event, handler, rejected)
    local ok = pcall(target.RegisterEvent, target, event, handler)
    if not ok then reject(rejected, event) end
    return ok
  end
  NS.SafeRegisterUnitEvent = function(frame, event, rejected, unit1, unit2)
    local ok = pcall(frame.RegisterUnitEvent, frame, event, unit1, unit2)
    if not ok then reject(rejected, event) end
    return ok
  end
  NS.SafeRegisterEvents = function(target, events, handler, rejected)
    local n = 0
    for _, event in ipairs(events) do
      if NS.SafeRegisterEvent(target, event, handler, rejected) then n = n + 1 end
    end
    return n
  end
  return
end

NS.IsConcatSafe, NS.SafeToString = lib.IsConcatSafe, lib.SafeToString

-- Every event registration in the addon goes through these (LibKa0s v1.56.0, events-frames-taint-§1).
-- They front-gate with C_EventUtils.IsEventValid when it exists and pcall otherwise, on an
-- AceEvent-embedded object and a plain frame alike.
NS.SafeRegisterEvent     = lib.SafeRegisterEvent
NS.SafeRegisterUnitEvent = lib.SafeRegisterUnitEvent
NS.SafeRegisterEvents    = lib.SafeRegisterEvents

-- The shared window edge, published flat so a module reaches it by name rather than through a
-- private lookalike. A re-skin then lands on the main window, the debug console and the perf panel
-- at once (standalone-windows).
NS.SKIN      = lib.SKIN
NS.ApplySkin = lib.ApplySkin

-- WRAPPED, TO SAY WHO IS ASKING -- and this wrapper is a MUST, not a convenience
-- (standalone-windows). Core draws the catalog's `close` mark only when it is told which addon
-- FOLDER to build a texture path from, and it cannot work that out: the library is vendored, so a
-- copy cannot know which folder it was copied into. `addonName` is that answer and this file has it
-- as its first vararg.
--
-- EVERY close control in the addon is built through here -- a modal, an export panel, a decoration
-- hook handed to a shared module -- because a direct two-argument call to the factory silently gets
-- the multiplication-sign fallback: no path is built, so nothing draws, nothing raises, lint stays
-- clean and the suite stays green. It has shipped twice in this collection (anti-patterns #64, #65).
-- One wrapper does not make the mistake impossible; it makes it greppable, which is all an
-- out-of-game toolchain can offer:
--
--   grep -rn 'MakeCloseButton(' --include='*.lua' | grep -v '/libs/'
--
-- must return this definition and calls to NS.MakeCloseButton, and nothing else.
NS.MakeCloseButton = function(parent, onClick)
  return lib.MakeCloseButton(parent, onClick, addonName)
end

-- The prefix goes in as a FUNCTION, not as the value of NS.PREFIX: the printer is built once at
-- load, and the function form keeps a later change to the constant from being frozen out.
local printer = lib:New({ prefix = function() return NS.PREFIX end })

-- NS.Print and NS.Util.print MUST be the SAME function object. AceAddon:NewAddon(NS, …,
-- "AceConsole-3.0") stamps AceConsole's :Print over NS.Print; core/<Addon>.lua reclaims it by
-- repointing NS.Print at NS.Util.print, which only restores what the settings files captured
-- because it is the identical object (architecture-§2, anti-pattern #36).
NS.Print = printer.Print
NS.Util.print = NS.Print
```

### `settings/Schema.lua`

One row per setting — the single source that drives panel widgets, the slash CLI and defaults reset.
The write seam is the addon's, and both the panel and the CLI go through it.

```lua
local addonName, NS = ...
-- settings/Schema.lua — the schema rows and the one write seam every path is written through.

NS.Schema = {
  { path = "display.scale", default = 1.0, type = "number", min = 0.5, max = 2.0,
    page = "general", label = "Scale", widget = "Slider",
    onChange = function(v) NS:OnScaleChanged(v) end },
}

-- The single write seam. `/<slash> set`, the panel checkbox and a reset all land here.
function NS.SetByPath(path, value)
  local row = NS.FindSchemaRow(path)
  if not row then return false, "unknown path: " .. path end
  -- write → row.onChange → NS.Debug("Set", "%s = %s", path, value) → panel refresh
end
```

An addon that adopts `LibKa0s-Schema-1.0` for this seam declares `writeThrough` in its descriptor,
the paths of the composed Master-controls rows its host verbs write (`writeThrough = { "enabled",
"locked" }`, from Schema minor 2, LibKa0s v1.56.0), and hands the **same list** to its
runtime-completing stub. On a load where the composers are hollow, a write to a listed path with no
row is stored as given, so `/<slash> enable` still lands (options-ui-§1, route (a)). The list is
path strings and nothing else: no row, label, widget, default or `validate` written by hand
(anti-pattern #73), and the value's default still comes from the AceDB defaults table.

### `settings/Slash.lua` — `NS.COMMANDS` + the dispatcher descriptor (`LibKa0s-Slash-1.0`)

The dispatcher, the help renderer, the row and key/value formatters, the list builder and the
type-aware value parser are the library's. What stays here is the **ordered verb table** and the host
verbs that reach into this addon's own state. Entries are **positional triples** `{name, desc, fn}` —
a table of named fields is silently invisible to the library and every verb becomes unknown.

```lua
local addonName, NS = ...
-- settings/Slash.lua — the ordered NS.COMMANDS table and the LibKa0s-Slash-1.0 descriptor.
NS.Slash = NS.Slash or {}
local Sl, print = NS.Slash, NS.Print

local SlashLib = LibStub and LibStub("LibKa0s-Slash-1.0", true)
local cli      -- built at the bottom, once NS.COMMANDS exists; handlers reach it at CALL time
local runPerf  -- and the host verbs, forward-declared for the same reason

NS.COMMANDS = {
  {"help",     "List available commands",                    function()     cli:PrintHelp() end},
  {"config",   "Open the settings panel",                    function()     NS.OpenOptionsPanel() end},
  {"enable",   "Enable the addon",                           function()     NS.SetByPath("enabled", true)  end},
  {"disable",  "Disable the addon",                          function()     NS.SetByPath("enabled", false) end},
  {"list",     "List every setting and its current value",   function()     cli:CliList() end},
  {"get",      "Print a setting's current value",            function(rest) cli:CliGet(rest) end},
  {"set",      "Set a setting",                              function(rest) cli:CliSet(rest) end},
  {"reset",    "Reset one setting to its default",           function(rest) cli:CliReset(rest) end},
  {"resetall", "Reset every setting to defaults",            function()     cli:CliResetAll() end},
  {"debug",    "Toggle the debug console — `on`/`off` enable/disable logging",
    function(rest)
      -- DebugVerb tests `diagnostics` FIRST, then `on` / `off`, and answers false for any other
      -- word (debug-logging-§5, §14). Bare `debug` and an unknown word toggle the WINDOW, the flag
      -- untouched. A retired `diag` or `dump` is one of those unknown words, with no hint.
      if not NS.DebugLog:DebugVerb(rest) then NS.DebugLog:Toggle() end
    end},
  {"diagnostics", "Write the diagnostics report to the debug console",
                                                             function()     NS.DebugLog:RunDiagnostics() end},
  {"perf",     "Measure performance — try `/<slash> perf` for the workflow",
                                                             function(rest) runPerf(rest) end},
  {"version",  "Print the addon version",                    function()     cli:CliVersion() end},
}

if not SlashLib then
  -- Degrade, never error: `/<slash>` is registered unconditionally, so something must answer it.
  -- Carry every member the addon calls (OnSlash, PrintHelp, LandingRows, SetRowAnnotator, each Cli*).
  -- The host verbs never went to the library, so they keep working; what is lost is the schema CLI,
  -- and each of those verbs NAMES the missing library instead of going quiet. Copy NOTHING of the
  -- library's rendering into the stub — no FormatRow, no parser, no `key = value` shape; a help row
  -- prints `cmd  desc` plainly. Minimal OnSlash dispatch (split the message, look the verb up in
  -- NS.COMMANDS, call its handler) is the host's own routing and is sanctioned (slash-commands-§1).
  --
  -- The ONE library string the stub MAY carry verbatim is DISABLED_LINE_FORMAT, so a disabled
  -- addon's refusal reads the same either way. Pin it against the live major with
  -- Kit.assertLibraryConstant (test-kit revision 26), so a one-byte drift turns the suite red.
  --
  -- A host verb that writes a COMPOSED row (enable/disable, lock, a test-mode switch) takes one of
  -- options-ui-§1's two routes on this load: write through the schema seam's `writeThrough` list
  -- (the SHOULD for enable/disable), or refuse with the library-absent line and write nothing:
  --   print(NS.L["%s is unavailable: the LibKa0s library did not load."]:format("/<slash> enable"))
  -- Either way it never raises and never acknowledges a write that did not land.
end

cli = SlashLib:New({
  slash        = "/<slash>",
  slashAliases = { "/<addonname>" },
  commands     = NS.COMMANDS,                                  -- passed IN, never owned by the lib
  aliases      = { options = "config" },                       -- legacy spelling → real verb
  print        = function(line) print(line) end,               -- the HOST's tagged printer
  version      = function() return NS.Compat.GetAddOnMetadata(NS.name, "Version") or NS.version end,
  get          = function(path) return NS.GetSetting(path) end,
  set          = function(path, v) NS.SetByPath(path, v) end,  -- the single write seam
  findRow      = function(path) return NS.FindSchemaRow(path) end,
  applyDefault = function(row) NS.ApplyDefault(row) end,
  allRows      = function() return NS.Schema end,              -- in the order `list` should print
  groupKey     = function(row) return row.page end,            -- the heading a row lists under
  -- The dispatcher's own refusals (disabled gate, unknown verb, usage, not-found, parse, write, the
  -- profile verb's) land in the console as one `Cmd` line each (Slash minor 18, LibKa0s v1.65.0).
  -- Pass the gated sink and log none of them yourself (debug-logging-§4, The library's own lines).
  debug        = function(tag, msg) NS.Debug(tag, msg) end,
})

function Sl:LandingRows() return cli:LandingRows() end          -- same rows, unindented, for the panel

function Sl:Register()
  NS.addon:RegisterChatCommand("<slash>", function(msg) cli:OnSlash(msg) end)
  NS.addon:RegisterChatCommand("<addonname>", function(msg) cli:OnSlash(msg) end)
end
```

`NS.COMMANDS` is passed **in** rather than owned by the library because the options landing page
renders the same table (options-ui-§5); a library that owned it would force the options library to
consume this one, and two libraries reaching for each other is a real dependency cycle. `perf` is a
**reserved verb** and **MUST** be registered here by the addon, never by the harness that implements
it (performance-§4). `diagnostics` is reserved too and is registered in **every** addon, with no
alias of any kind — no `diag` row, no `debug diag` word, no `aliases` entry (slash-commands-§2,
debug-logging-§14). It is on the library's live list, so it answers while the addon is disabled.
`skin` is reserved as well: an addon that adopts skins adds
`{"skin", L["Choose a skin: open the skin picker"], function() NS.RunSkinVerb() end}` directly
after `config`, its act the library's `O.SkinVerb(spec)` (slash-commands-§2, skinning-§3). It is a
feature verb, so the dispatcher refuses it while the addon is disabled; in combat the library prints
its gray refusal on every call. `probe` is reserved too (v2.127.0): an addon that ships an in-game
client probe registers it as a **top-level** `NS.COMMANDS` row (`debug probe` may stay as an alias),
writes its read-out through `D:Report` and keeps anything it records under `db.global.probe`
(slash-commands-§2, debug-logging-§15).

**Chat tag & CLI output (slash-commands-§4–§5).** The **tag is the host's** — a library shared by every addon has nothing to derive it from. `NS.PREFIX` is the mandatory **cyan** bracketed tag — `|cff00ffff[XY]|r` (initials `XY`; the cyan `00ffff` is required, not just an example) — exposed once and handed to the descriptor's `print`. The **output shape is the library's**, and the addon gets it by wiring the descriptor correctly rather than by formatting anything: `list` prints `Available settings`, then `  [page]` group headers, then `    path = value` rows; `get`/`set`/`reset` print the single-line `path = value`, echoing the *stored* value after a write so clamping is visible. The color scheme is fixed — header green (`33ff99`), group headers azure (`3399ff`), keys/paths gold (`ffff00`), values white (`ffffff`), ` = ` uncolored, **no trailing colon** on any line — and values are type-aware and unit-annotated (`<n> px`, `1.00x`, `true`/`false`, `{r, g, b, a}`). Do **not** re-spell any of it at a call site. Where a rendered value needs a caveat only the addon knows (a setting currently mirrored, overridden or inert), supply a **row annotator** rather than reformatting the line.

### `settings/OptionsSetup.lua` — the settings panel (`LibKa0s-Options-1.0`)

The canvas shell, the schema-row → AceGUI widget makers, the two-column flow engine, the header and
the always-shown scrollbar patch are the library's across **ten** files (`Options.lua`,
`OptionsRegistry.lua`, `OptionsWidgets.lua`, `OptionsIds.lua`, `OptionsIdList.lua`, `OptionsTabs.lua`,
`OptionsCombat.lua`, `OptionsCompose.lua`, `OptionsScroll.lua`, `OptionsNav.lua`). The descriptor is entirely *where a value lives*, never
*how a panel looks*. Loads after `settings/Slash.lua` and **before** every `settings/<Page>.lua`.

```lua
local addonName, NS = ...
-- settings/OptionsSetup.lua — the panel descriptor; NS.Helpers IS the library instance.
local print = NS.Print

-- Named ONCE and enforced twice — by the library through skipRestoreAll, and by the stub's own
-- reset loop. Two literal copies of the rule is one added page away from a reset that eats profiles.
--
-- It vetoes the Profiles page AND every profile-backed row (options-ui-§12). The global reset IS a
-- profile reset, so writing each row's default first would announce CONFIG_CHANGED once per row for
-- values about to be discarded whole. What the walk keeps is what a profile reset cannot reach: the
-- sessionOnly rows, whose storage is their own set().
local function vetoedFromResetAll(row)
  if row.page == "profiles" then return true end
  return not row.sessionOnly
end

local lib = LibStub and LibStub("LibKa0s-Options-1.0", true)

local descriptor = {
  parentTitle   = "Ka0s <Name>",
  mainPanelName = "<Addon>MainPanel",          -- the one field the library validates (it raises)
  -- The FOLDER name, this file's first vararg (library-stack-§8, options-ui-§1) — never a display label,
  -- a frame-name prefix or an ## Title. The route to the library's IdList help-mark art; checked
  -- against the loaded-addon list, so a wrong name costs the art and one Cfg line, never an error.
  addonName     = addonName,

  get          = function(path) return NS.GetSetting(path) end,
  set          = function(path, value) NS.SetByPath(path, value) end,   -- single write seam
  applyDefault = function(row) NS.ApplyDefault(row) end,
  allRows      = function() return NS.Schema end,
  rowsForPage  = function(pageKey, filter) return NS.SchemaForPage(pageKey, filter) end,

  skipRestoreAll  = vetoedFromResetAll,
  -- THE GLOBAL RESET IS A PROFILE RESET (options-ui-§12). One call: AceDB empties the ACTIVE
  -- profile, the defaults merge back, and OnProfileReset reaches the host's profile-changed
  -- handler — migrations, the re-seed, and the addon's own PROFILE_CHANGED message, off which every
  -- window and every open panel rebuilds. Positions live in the profile, so they come back with it;
  -- there is no ResetPositions hook here and there must not be one.
  afterRestoreAll = function()
    local db = NS.db
    if db and db.ResetProfile then db:ResetProfile() end
  end,

  colorDecode = function(c) c = type(c) == "table" and c or {}
                            return c.r or 1, c.g or 1, c.b or 1, c.a or 1 end,
  colorEncode = function(r, g, b, a) return { r = r, g = g, b = b, a = a or 1 } end,

  -- The landing body is the LIBRARY's (options-ui-§5): never an addLogo or a host body of its own,
  -- which leaks its logo into AceGUI's frame pool (options-ui-§19, anti-pattern #93). NS.LANDING is
  -- the spec, declared in the first settings/<Page>.lua (below) and read at render time.
  buildMain     = function(ctx) NS.Helpers.BuildLandingPage(ctx, NS.LANDING) end,
  getLSM        = function() return NS.GetLSM() end,
  scheduleTimer = function(fn, delay) return NS.addon:ScheduleTimer(fn, delay) end,
  validate      = function() NS.ValidateSchema() end,
  onAceGUI      = function(AceGUI) NS.AceGUI = AceGUI end,
  print         = function(line) print(line) end,
  -- The combat lock's refusals and the parked registration's flush are the library's `Cfg` lines
  -- (Options minor 27, LibKa0s v1.65.0); the message arrives formatted (debug-logging-§4).
  debug         = function(tag, msg) NS.Debug(tag, msg) end,
}

if not lib then
  -- ONE OF THE NAMED SHAPES options-ui-§1 sets beside the member-answering stub: the
  -- LOAD-COMPLETING one. Page files call Helpers.LSMValues INSIDE schema-row literals, at
  -- FILE LOAD — with it nil the page file raises,
  -- its RegisterSchemaRows never runs, and a third of the schema silently vanishes along with
  -- list/get/set/reset and the profile defaults. So this stub is LOAD-COMPLETING: publish every
  -- member a page file touches at load (measure that set by deleting one and re-running the
  -- library-absent load, not by reading), keep the global reset real because the user whose panel
  -- will not open is the one who needs it, and make everything else a no-op or one honest line.
  -- Copy NO widget maker, no flow engine, no header, no LAYOUT constant into it.
  --
  -- The composer members (MasterControls and the font, border, bar and color-pair composers) exist
  -- and answer {}: HOLLOW, never a host copy of a composed block (anti-pattern #73). The host verbs
  -- that write those rows take the two routes the Slash stub names (options-ui-§1).
  return
end

-- NS.Helpers IS the instance, decorated in place — never a fresh table copying members across. A
-- host page helper added later can then call the library's own members, and a suite that swaps one
-- out to spy on it is swapping the one the library's callers actually see.
NS.Helpers = lib:New(descriptor)

-- Publish the three entry points the rest of the addon calls. Without these the pack's own
-- OnInitialize and page files reference nothing, and the addon errors at load.
NS.RegisterOptionsPage = NS.Helpers.RegisterOptionsPage
NS.CreateOptionsPanel  = NS.Helpers.CreateOptionsPanel
NS.OpenOptionsPanel    = NS.Helpers.OpenOptionsPanel   -- the `config` verb calls this
```

A page registers itself through the library's registry at file load and builds lazily:

```lua
NS.RegisterOptionsPage("general", "General", function(ctx)
  local rendered = false
  ctx.panel:SetScript("OnShow", function()
    NS.Helpers.EnsureDefaultsButton(ctx.panel)   -- EVERY OnShow; builds once (options-ui-§5)
    if rendered then return end                  -- body: first OnShow only
    rendered = true
    NS.Helpers.RenderSchema(ctx, "general")
  end)
  return ctx.subcategory
end)
```

The landing page's spec sits beside it. The descriptor's `buildMain` hands it to the library's
`BuildLandingPage`, which draws the logo, the tagline and the command list pool-safely; the host
draws none of them (options-ui-§5, options-ui-§19):

```lua
NS.LANDING = {
  logo     = ("Interface\\AddOns\\%s\\media\\logos\\%s.logo.tga"):format(addonName, addonName:lower()),
  -- no logoSize: the library's default, LAYOUT.LANDING_LOGO (300), is the mandated size
  notes    = function() return NS.Compat.GetAddOnMetadata(addonName, "Notes") or "" end,
  sections = { {
    heading = NS.L["Slash Commands"],
    rows    = function() return NS.Slash:LandingRows() end,   -- from NS.COMMANDS (slash-commands-§4)
  } },
}
```

The **category** registers eagerly at load (always visible in the options list) and the **body** and
the header **Defaults button** both build in the first `OnShow` — the same lazy shape for two
different reasons: AceGUI lays out against a container width that is zero at registration, and a
widget created before a UI skin installs its `RegisterAsWidget` hook keeps Blizzard's stock red art
for the session (options-ui-§5, anti-pattern #42). Panel-open **refuses** under combat lockdown with
a gray notice — the gate is inside the open function, so a second un-gated open path is forbidden.
A page shown in combat by Blizzard's own sidebar is **locked** by the library (cover over the whole
page, tab strip included, every write refused until `PLAYER_REGEN_ENABLED`); the host adds no page-level
lock of its own (a setter that rebuilds frames still gates itself) and never closes the settings window in combat (options-ui-§2, anti-pattern #88).

### `Bindings.xml` and the Show window button (launcher-§6)

Only for an addon whose launcher has a **Show window** entry (a primary window, or lacking one a
primary display its `toggle` verb shows and hides). It ships one key binding on the **same handler**
the `toggle` verb and the descriptor's `toggleWindow` call, so the menu entry, the verb and the key
are three surfaces onto one handler. The file sits at the root beside the TOC, is never a TOC line,
carries no Lua and **no `default` attribute** (the player picks the key in Options → Keybindings →
`Ka0s <Name>`, or in the addon's General → Keybindings tab):

```xml
<Bindings>
    <!-- Show window (launcher-§6): clicks the plain <Folder>Toggle<Window> button, created and labeled in
         modules/<Window>.lua, whose click runs the window's one toggle handler. -->
    <!-- Every line carries this category; no header (launcher-§6). -->
    <Binding name="CLICK <Folder>Toggle<Window>:LeftButton" category="BINDING_HEADER_<FOLDERUPPER>"/>
</Bindings>
```

The button lives in the module that owns the toggle, created at load: plain, named, hidden, not
secure, registered for the down edge only so one press toggles once. The handler refuses through the
addon's **one** hold-aware refusal helper (slash-commands-§7, *Which refusal, by hold*), so a press
while stood down toggles nothing, writes nothing and answers exactly as `/<slash> toggle` does:

```lua
--- The one refusal helper: the line a stood-down feature prints, or nil while standing up. The
--- `disabled` hold answers the dispatcher's refusal line; the `perf` hold alone answers the capture
--- line, never the disabled one (slash-commands-§7).
function NS.StoodDownRefusal()
    if not (NS.Lifecycle and NS.Lifecycle:IsDown()) then return nil end
    if NS.Lifecycle:IsHeld("disabled") then return NS.SlashCommands:DisabledLine() end
    return NS.L["Not available during a performance capture."]
end

--- `/<slash> toggle`, the launcher's Show window entry (toggleWindow) and the key binding.
function W.Toggle()
    local refusal = NS.StoodDownRefusal()
    if refusal then return NS.Print(refusal) end
    -- ... show or hide the window ...
end

-- The Show window key binding (launcher-§6). The name is permanent: the client stores the player's
-- key against it, so a rename silently unbinds every player's key.
W.TOGGLE_BUTTON = "<Folder>Toggle<Window>"
do
    local button = CreateFrame("Button", W.TOGGLE_BUTTON, UIParent)   -- plain, not a secure template
    button:RegisterForClicks("AnyDown")                               -- one press, one toggle
    button:SetScript("OnClick", function() W.Toggle() end)            -- the handler itself, never a copy
    button:Hide()
    BINDING_HEADER_<FOLDERUPPER> = NS.BRAND -- the brand constant (launcher-§1), and the section title in Options → Keybindings
    -- The label's global name holds a space and a colon, so no identifier can spell it: rawset.
    rawset(_G, ("BINDING_NAME_CLICK %s:LeftButton"):format(W.TOGGLE_BUTTON), NS.L["Toggle <window>"])
    NS.BINDINGS = { { command = ("CLICK %s:LeftButton"):format(W.TOGGLE_BUTTON), tooltip = NS.L["Shows or hides the <window>."] } } -- in Bindings.xml order; the Keybindings tab and the suite read it (launcher-§6, options-ui-§20)
end
```

Declare `BINDING_HEADER_<FOLDERUPPER>` in `.luacheckrc`'s `globals`. Where the handler leaves the
refusal to the dispatcher's gate instead, the button's `OnClick` asks `NS.StoodDownRefusal()` first,
so the press and the verb cannot answer differently. `tests/test_disabled.lua` step 8 invokes the
button's `OnClick` while disabled and under the `perf` hold alone (slash-commands-§7), and the
binding test calls `Kit.assertBindingsXml` (launcher-§6). The README's `## Usage` names the binding and
both places to set it: Options → Keybindings → `Ka0s <Name>`, and General → Keybindings in the
addon's settings. `docs/settings-panel.md`'s launcher row lists it beside the *Show window* entry.

### `core/Constants.lua` — the layers table (frame-layering-§5)

An addon that draws frames of its own declares every strata and every frame level it uses **once**,
here, so a call site never carries a strata string or a bare level number. Start from this table and
the header comment above it, then fill the comment in with this addon's stack:

```lua
-- The layers table (frame-layering-§5). The one strata and level table: every SetFrameStrata and
-- SetFrameLevel in this addon reads it, and docs/ARCHITECTURE.md points here rather than copying it.
-- This addon's stack, bottom to top (frame-layering-§1 tiers):
--   T1 HUD    <display root>  MEDIUM, set on the root; the element ladder below is relative to it
--   T2 chrome <handle, outline, marker>  the display's strata, at the top of its band (HANDLE)
--   ...       <each further tier this addon draws, with its frame>
-- Library- and Blizzard-owned tiers this addon relies on (frame-layering-§6): debug console DIALOG,
-- toplevel; copy window FULLSCREEN; menus FULLSCREEN_DIALOG; the window grip at +10.
NS.Constants.LAYERS = {
    STRATA = { HUD = "MEDIUM" },
    LEVEL  = { FILL = 1, BORDER = 2, EFFECT = 3, OVERLAY = 4, HANDLE = 50 },
}
```

Every level is set as `base:GetFrameLevel() + LAYERS.LEVEL.<NAME>`, never as an absolute number
and never against a sibling (frame-layering-§3); add a key for each further tier or band the addon
uses, under the §1 key names. **A frameless addon** (its only surfaces are the Settings canvas,
library windows and Blizzard or Ace3 popups) deletes the table and pins *no strata calls* with a
static test: no `SetFrameStrata`, `SetFrameLevel`, `SetToplevel` or `Raise` in its own code.

### `core/MediaSetup.lua` — the shared art and type (`LibKa0s-Media-1.0`)

The icon catalog, the monospace face and the bar textures ship **inside the vendored payload** at
`libs/LibKa0s/media/`, so the addon already carries them (library-stack-§8) — the icons as the subset
its root `CLAUDE.md` declares, so `NS.Icon` is only ever passed a declared name (library-stack-§7,
*The icon subset*). This file is the seam
that reaches them, and it is three lines of real work:

```lua
local addonName, NS = ...
-- core/MediaSetup.lua — NS.Icon / NS.MediaFont from LibKa0s-Media-1.0 and the one RegisterLSM call.

local Media = LibStub and LibStub("LibKa0s-Media-1.0", true)

--- The texture path for one shipped icon, or nil. NIL IS A REAL ANSWER -- the library may be
--- absent, or the name may not be one it ships -- and both mean the same thing to a caller: draw
--- something else. Far better than the alternative, which is a plausible path to a texture that
--- does not load, draws nothing and raises nothing.
function NS.Icon(name)
    if not Media then return nil end
    return Media.Icon(addonName, name)
end

--- The path of one shipped face, or nil when the library is absent.
function NS.MediaFont(name)
    if not Media then return nil end
    return Media.Font(addonName, name)
end

-- At FILE LOAD, not PLAYER_LOGIN: LibSharedMedia is vendored under libs/ and has already run, and
-- a shipped default naming a face LSM has not heard of yet resolves to nothing.
if Media then Media.RegisterLSM(addonName) end
```

**Why every call passes `addonName`.** A texture path is absolute from `Interface\AddOns\` and the
library is vendored — there is no one path to it, and a copy cannot know which folder it was copied
into. This file has the folder name as its first vararg and nothing else does. Pass **that**, never a
value that merely happens to equal it.

**Why it loads before `core/Constants.lua`.** `Constants.FONT_MONO` is resolved from `NS.MediaFont`,
and a Constants that loaded first would resolve it to the fallback on a perfectly healthy install.
Make that fallback a **real client font** (`_G.STANDARD_TEXT_FONT`), never `nil` and never a path
into a payload that may be absent — `SetFont` takes a bad path, fails to load it, and the text simply
does not draw.

Then draw with `NS.Icon("settings")` wherever the addon builds a control, keeping whatever fallback
ladder it already has for art that fails to load. A mark the catalog lacks is added **upstream**
(library-stack-§8), never drawn into this addon.

### `core/DebugLogSetup.lua` — the debug console (`LibKa0s-DebugLog-1.0`)

The console window, the copy window, both formatters, the 3000-line buffer, the scrollbar, the line
counter, the session-only resize grip, the title bar's **Diagnostics** link and the enable seam are the library's — **none of it is the addon's code to write, and an
audit MUST NOT ask for it in the addon's source**. This file supplies the frame-name prefix, the
title, the monospace font path, **the addon folder name** (`addonName`, which is what makes the
console's own close, copy and clear draw the shared marks — and is a different field from `name`,
which seeds the frame globals), where the flag lives, and what the `[Init]` line says. Sits after
`core/Constants.lua` (the font path), `core/State.lua` (the flag) and `core/CoreSetup.lua` (the
printer), and before everything that calls the sink.

```lua
local addonName, NS = ...
-- core/DebugLogSetup.lua — NS.DebugLog from a descriptor; publishes the bare NS.Debug seam.

local lib = LibStub and LibStub("LibKa0s-DebugLog-1.0", true)

if not lib then
  -- Degrade, never error. The stub carries EVERY member the addon calls — the bare Debug sink, Add,
  -- SetEnabled, IsEnabled, Show/Hide/Toggle/IsShown, Clear, ConsoleCheckbox, the raw buffer,
  -- DebugVerb, RunDiagnostics and the gates the addon calls (DebugOnce, DebugChanged, DebugForget,
  -- DebugAtEnable, each answering false; from LibKa0s v1.65.0) — and SetEnabled still flips NS.State.debug and still prints the
  -- ack, because the flag is OURS and a user who types `/<slash> debug on` must not be told nothing
  -- happened. What is lost is the window, said once, honestly. Reproduce NO formatter and NO color
  -- code here. RunDiagnostics prints the library-absent line, writes nothing and returns 0
  -- (debug-logging-§14); hundreds of report lines in chat would be worse than none:
  --   RunDiagnostics = function()
  --     NS.Print(NS.L["%s is unavailable: the LibKa0s library did not load."]:format("/<slash> diagnostics"))
  --     return 0
  --   end
  NS.Debug = function() end
  NS.DebugOnce, NS.DebugChanged, NS.DebugAtEnable = NS.Debug, NS.Debug, NS.Debug
  return
end

NS.DebugLog = lib:New({
  name  = addonName,                    -- seeds the frame globals and the UISpecialFrames entries
  title = NS.Constants.BRAND_SHORT,     -- "<Name>", the bare name, no brand (standalone-windows, *Title text*; 24i)
  font  = NS.Constants.FONT_MONO,       -- 10pt is the library's default; pass fontSize to deviate
  slash = "/<slash>",                   -- composes the console checkbox's tooltip

  -- The flag stays the ADDON's. The library never stores a copy: a second copy is a second truth,
  -- and the show-decision ladder and the settings panel read this one too.
  isEnabled  = function() return NS.State and NS.State.debug or false end,
  setEnabled = function(on) if NS.State then NS.State.debug = on end end,

  -- Thin CALL-TIME forwarders, never captured references: NS.Print is reclaimed from AceConsole's
  -- embed in a file that loads later, and a captured one would freeze to whatever existed at load.
  print        = function(line) NS.Print(line) end,
  safeToString = function(v) return NS.SafeToString(v) end,

  -- Only the host can know what the summary says; only the library knows when it lands (on enable,
  -- because the session-only flag is off at login and a load-time summary would never render).
  initSummary = function()
    return ("%s v%s, schema v%s, profile '%s'"):format(NS.name, NS.version,
      NS.db.global.schemaVersion, NS.db:GetCurrentProfile())
  end,

  -- So a console opened by `/<slash> debug` moves the checkbox on an already-open options panel.
  onVisibilityChanged = function() if NS.Helpers then NS.Helpers.RefreshAllPanels() end end,

  -- The diagnostics dump (debug-logging-§14). The FULL brand goes in both markers, so a paste
  -- holding several addons' reports can be split. `diagnostics` is read at RUN time, because
  -- modules/Diagnostics.lua loads after this file. A run turns debug logging on for the session
  -- first when it is off; `diagnosticsEnablesLogging = false` here is the only opt-out, and an
  -- addon that takes it says so in docs/debug.md. Never call SetEnabled around the run yourself.
  brandName   = "Ka0s <Name>",
  diagnostics = function() return NS.Diagnostics and NS.Diagnostics.Sections() or {} end,

  -- Only for a "log once" / "log on change" memo the addon keeps of its own; the console's gates
  -- below are re-armed by Clear() already (debug-logging-§6, §9). Most addons pass nothing here.
  -- onClear = function() wipe(myOwnMemo) end,
})

-- The gated sink, published bare under the addon's own name. It is a plain function, not a method,
-- precisely so call sites stay `NS.Debug("Loot", "%s x%d", name, qty)`.
NS.Debug = NS.DebugLog.Debug

-- The console's change gates and at-enable queue (DebugLog minor 18, LibKa0s v1.65.0), bound bare
-- the same way. A repeating path logs through DebugChanged, a one-time line through DebugOnce; both
-- are re-armed by Clear() and by turning logging on. A STATE line written at OnEnable (an optional
-- library found or missing) goes through DebugAtEnable, which holds it until logging is turned on,
-- because the session-only flag is off at login and NS.Debug would drop it (debug-logging-§8, §9).
NS.DebugOnce     = NS.DebugLog.DebugOnce       -- NS.DebugOnce("deps", "Init", "LibSharedMedia %s", s)
NS.DebugChanged  = NS.DebugLog.DebugChanged    -- NS.DebugChanged("render", "Draw", "%d bars", n)
NS.DebugAtEnable = NS.DebugLog.DebugAtEnable   -- NS.DebugAtEnable("Init", "LibDBIcon %s", s)
```

**What the addon still has to get right.** Wiring is only half of it; these are contracts the
descriptor expresses rather than code to write.

- **Ship the monospace font.** `media/fonts/` + its `OFL.txt`, LSM-registered at load, its path
  exposed as `NS.Constants.FONT_MONO` and handed over as `font`. It is a **sanctioned** styling
  exception (debug-logging-§2) — an audit must not flag it — and the addon **MUST NOT** call
  `SetFont` on the console's own regions.
- **The enabled flag is session-only and window-independent** (debug-logging-§5): `NS.State.debug`,
  default off, **never in SV**, reset every `/reload`. Capture runs with the console closed, so a bug
  can be reproduced first and the log opened after. `/<slash> debug` toggles the **window** only;
  `on`/`off` route through the single `SetEnabled` seam, which is also what the title-bar
  `Debug: ON`/`Debug: OFF` toggle uses — one seam, so no two paths can diverge.
- **Call the sink correctly** (debug-logging-§4). Tag first, format deferred:
  `NS.Debug("Loot", "%s x%d", name, qty)` — **never** `NS.Debug("Loot", ("%s x%d"):format(...))`,
  which pays for the formatting on every pass forever, gate or no gate. Use the ungated
  `NS.DebugLog:Add(tag, msg)` only for lines that must land regardless of the flag.
- **Hand the sink to the library, and do not repeat its lines** (debug-logging-§4, *The library's
  own lines*, from `LibKa0s v1.65.0`). The Slash, Options, Launcher and Lifecycle descriptors each
  take `debug = function(tag, msg) NS.Debug(tag, msg) end`, and the Launcher's also takes
  `debugAtEnable = function(tag, msg) NS.DebugAtEnable(tag, "%s", msg) end`. The library then logs
  the dispatcher's refusals (`[Cmd]`), the combat lock's refusals and the parked registration's
  flush (`[Cfg]`), the launcher's registration state (`[Launcher]`) and every stand-down / stand-up
  edge (`[Lifecycle]`). The addon writes **none** of those lines itself: no edge line in its
  `standDown` / `standUp` callbacks, no refusal line in a verb the dispatcher refuses, no match on
  a chat line to find one.
- **Cover the diagnosis, not only the flows** (debug-logging-§8). Where the addon has them, one
  gated line per **state edge** it reacts to (combat, `ADDON_RESTRICTION_STATE_CHANGED`, loading
  screens and zone changes, roster and spec changes, its own enable and stand-down), naming the
  state it took; **deferred work** held (and why) and flushed (and how much); every **refusal or
  no-op** naming its guard; optional **dependencies** found or missing, once at enable, through
  `NS.DebugAtEnable` so the line lands when logging is turned on; and each distinct **error** a
  `pcall` it owns caught, once (`NS.DebugOnce` keyed by the error). What the library logs through
  the sink above is already covered.
- **Coalesce.** One summary line per pass, never one per item/slot/frame, with the string-building
  itself behind the gate (debug-logging-§9). The buffer is 3000 lines, so per-item spam *evicts* the
  signal rather than merely burying it.
- **Keep the steady state quiet** (debug-logging-§9). A timer, `OnUpdate`, ticker or high-frequency
  event logs **only when its summary changed** — `NS.DebugChanged(key, tag, fmt, ...)`, which
  compares behind the gate and is re-armed by a Clear, rather than a memo of your own — or at most
  once per stated interval with a count. The console's `(xN)` folding is not a substitute
  (anti-pattern #91).
- **Never save the console's size.** The console, its copy windows and the perf panel resize for
  the session only; the size is the library's, and the addon persists none of it (debug-logging-§1).
- **Log settings changes once**, at the single write seam, as `[Set] <path> = <value>`; a downstream
  reactor logs only a material effect the `[Set]` line cannot imply (debug-logging-§10). A batch
  through the seam logs one `[Set]` line per row, even under one change notification, unless the
  act is a **bulk copy or reset** (a copy-from, a page or section back to defaults). That act is
  one `[Set] <act> <scope>: N rows` line, N counting only the rows it actually wrote
  (`[Set] copy target→focus: 110 rows`), with the per-row lines suppressed while validation and
  `onChange` still run per row. The purpose of the act decides, not its row count. A profile-wide
  reset, copy or switch is AceDB's wholesale replacement, not a batch: the profile-event handler
  logs it once (`[Set] reset profile 'Default' to defaults (N rows)`); no bulk line repeats it.
  A structural registry's create/delete is not a `[Set]` line; the registry writer traces it once
  as a functional flow (debug-logging-§8). Neither is a drag's position write or an id a scan
  learns: named non-setting state is not logged per change (debug-logging-§10).
- **Secret-safe by construction** (events-frames-taint-§8). In combat, retail returns absorb/health/
  threat totals as opaque *secret* values that survive `tostring()` **and `..`** but raise in
  `table.concat`/`string.format`; on a repeating ticker one unguarded secret freezes the feature
  until `/reload`. The library routes every vararg through `safeToString`, whose detector probes
  `table.concat` — **do not** write a `..`-based probe, which passes secrets straight through
  (anti-pattern #35). For *display*, hand the raw secret to `AbbreviateNumbers()` or a widget setter
  — never `tonumber()` or `<`.
- **A no-window utility addon MAY** fall back to `NS.PREFIX`-tagged chat; any addon that has a main
  window **MUST** use the console.
- **Ship the diagnostics dump from v0.1.0** (debug-logging-§14, **MUST**, small addons included). Two
  forms and no third: the `diagnostics` row and `debug diagnostics`, both reaching
  `NS.DebugLog:RunDiagnostics()`, which the console's **Diagnostics** link also runs. It runs while
  the addon is disabled, writes through the ungated append, turns debug logging on for the session
  first when it is off (never off; opt out only with `diagnosticsEnablesLogging = false` in the
  descriptor, stated in `docs/debug.md`), appends and never clears, and stays under the library's cap.
  All of that is the library's. The addon writes its **sections** in `modules/Diagnostics.lua`
  (below) and documents them in `docs/debug.md`. Needs `LibKa0s v1.60.0` or later.

### `modules/Diagnostics.lua` — the report's sections (debug-logging-§14)

The library writes everything around the sections: both markers, its half of the identity header
(client build, locale, debug flag, both combat reads, the running LibKa0s minors, the `[Init]`
summary), a `pcall` per section so a raise costs one line, the cap and the `truncated` line. The
addon writes **sections only**. A hand-rolled line buffer, `pcall` wrapper, marker or `Add` loop is
anti-pattern #90. The `out` members are documented in the library's `DebugLog` API document.

```lua
local addonName, NS = ...
-- modules/Diagnostics.lua — the addon's sections of `/<slash> diagnostics` (debug-logging-§14).
NS.Diagnostics = NS.Diagnostics or {}

-- Read state, never act: no hold, no event, no timer, no stand-up, and safe in combat. `out:add`
-- runs every argument through safeToString and formats %s-only, so pass RAW values, never a string
-- you built with `..` or string.format, and never a %d.
function NS.Diagnostics.Sections()
  local LC = NS.Lifecycle                     -- the addon's one stand-down latch (slash-commands-§7)
  return {
    {"identity", function(out)                -- the host half: what only this addon knows
      out:add("Diag", "schema stored=%s code=%s", NS.db.global.schemaVersion, NS.SCHEMA_VERSION)
      out:add("Diag", "profile=%s", NS.db:GetCurrentProfile())
      out:add("Diag", "enabled=%s stoodDown=%s", NS.GetSetting("enabled"), LC and LC:IsDown())
      out:joined("Diag", "holds", LC and LC:Holds() or {})
    end},
    {"settings", function(out)                -- `path = value (default)` for each row that differs
      out:nonDefaults(NS.Schema, NS.GetSetting, function(row) return row.default end, nil,
        { always = { "enabled" } })
    end},
    {"state", function(out)                   -- DOMAIN state: what the addon is working with
      if LC and LC:IsDown() then out:add("Diag", "stood down: runtime state released") return end
      -- one line per fact a maintainer would otherwise ask for; an unbounded list takes the
      -- per-list cap: out:list("Diag", "tracked", ids)
    end},
    {"rejected", function(out)                -- the events SafeRegisterEvent refused
      out:list("Diag", "rejected events", NS.rejectedEvents or {})
    end},
  }
end
```

Stored configuration prints the same whether the addon is enabled or stood down. A value whose
escapes are the evidence (a chat format string) goes through `out:escape`, which doubles `|`.

### Performance harness (performance)

> **Scaffold with the wiring.** performance-§12's no-combat-path exemption is claimed from a **committed sweep** of the addon's real event handlers, and a new addon has neither the sweep nor any idea what it will grow into — so a v0.1.0 is born **wired**, and the exemption is a later, recorded decision (a register row in `docs/ARCHITECTURE.md`), never a scaffolding shortcut.

Measurement is a **vendored Ka0s-owned library**, not per-addon code — do not hand-roll a probe. Vendor `libs/LibKa0s/` (byte-identical to its source repo, library-stack-§7), list it in the TOC after Ace3, and build **one instance at load** in `core/PerfSetup.lua`:

```lua
local lib = LibStub and LibStub("LibKa0s-Perf-1.0", true)
if not lib then
    -- Degrade, never error: a missing diagnostics harness must not break the addon. Carry every
    -- member the addon actually calls — the gate, the sink, and whatever the slash layer touches.
    NS.Perf = { on = false, suspended = false, Note = function() end,
                OnCommand = function() return { "perf harness unavailable — LibKa0s is missing" } end }
    return
end

NS.Perf = lib:New({
    name    = addonName,
    version = NS.version,
    sv      = addonName .. "PerfDB",              -- declared in the TOC (toc-file-§2)
    slash   = "/<slash>",
    buckets = {                                    -- declared, in report order; nesting declared
        { key = "<event>" },
        { key = "<pass>" },
        { key = "<perItem>", within = "<pass>" },
    },
    suspend = function() --[[ unregister events and undoable callbacks, cancel queued work
                              (cancelable timers only, never C_Timer.After); visibility refuses at
                              the source, never by hiding frames (performance-§6) ]] end,
    resume  = function() --[[ re-register from CURRENT state, republish ]] end,
    log     = function(line) NS.DebugLog:Add("Perf", line) end,
    print   = function(line) NS.Print(line) end,
    showLog = function() NS.DebugLog:Show() end,   -- host decides when the console appears
    decorate = function(frame, api) --[[ console's own close-button factory (debug-logging-§12) ]] end,
})
```

Then bracket the hot paths — **this exact shape**, one upvalue read + one field read + one boolean test when capture is off (performance-§2):

```lua
local Perf = NS.Perf                              -- load-time upvalue, never an NS lookup
local t0 = Perf.on and debugprofilestop()
-- ... work ...
if t0 then Perf.Note("<pass>", debugprofilestop() - t0) end
```

Wire `perf` into `NS.COMMANDS` (the lib returns lines; the addon prints them) and check `Perf.suspended` as step 0 of the show-decision ladder. `<Addon>PerfDB` goes in the TOC and in `.luacheckrc`'s `globals`; `debugprofilestop` goes in `read_globals`.

### Frame budgets and large loads (performance-§13, performance-§14)

Born within budget: a window's first open ≤ 50 ms, a transition (tab, side tab, sub-view, fold,
filter or sort repaint, history step) ≤ 16 ms, any later frame ≤ 16 ms, one step of stepped work
≤ 5 ms. The figures are the library's (`FRAME_BUDGETS`, `PB.BUDGETS`); never copy them into
`core/Constants.lua`. A build that cannot fit runs through `LibKa0s-Stepper-1.0`, canceled from the
stand-down, and the view shows `W.LoadingState` until it lands. Each window's open and transitions
are bracketed by the debug console's open timer, and the diagnostics sections list
`{ "timing", NS.DebugLog.TimingSection }`. The same budgets hold for the addon's settings pages (a
page's first draw, a tab or section switch, a picker's open), its report verbs, and test and sim mode
starts, which are transitions. Nothing the player did not ask for runs in the frame of
`PLAYER_LOGIN`, `PLAYER_ENTERING_WORLD` or `PLAYER_REGEN_ENABLED`. It queues on
`Stepper.WhenIdle(key, fn)` instead, 5 s after world entry, out of combat. A login timer that walks
SavedVariables (a prune, a backfill) goes the same way, so it never runs in combat. Reach for the
library's pieces before writing one:
- `W.VirtualList` for a long list;
- `O.RenderTabbedSchema`'s `opts.keep` for heavy settings tabs;
- `W.SearchBox`'s default debounce;
- the Options descriptor's `fontPreload = "idle"` and `skinPickerWarm = "idle"`;
- the DebugLog descriptor's `stepReports = true` with `D:CancelReport()` in the stand-down.

```lua
local t = NS.DebugLog:OpenTimer("main.open", "open")      -- "transition" for a tab switch
buildRows(); t:Mark("rows")
paintVisible(); t:Done()                                   -- one [TIMING] line while debug is on
```

`tests/perf.lua` carries one budget scenario per window's first open, repaint and transition, and
one per stepped build, through the kit's helpers. The headless mocks understate client cost, so every
check holds a deterministic count beyond bytes, such as widgets, frames, rows bound or API calls, and
the ms is only factor-scaled. Ceilings are the measured figures plus about 2%, with the figures and
date in a comment:

```lua
local PB = dofile("tests/_kit/perf_budget.lua")
local calls = PB.countCalls(mocks)
local B = PB.new{ counters = { api = calls.count } }
B:open("main.open", function() NS.Main:Toggle() end,
  { iters = 5, setup = function() NS.Main:Reset() end, ceilings = { bytes = 48000, api = 40 } })
B:transition("main.tab", function() NS.Main:SelectTab("history") end, { ceilings = { bytes = 9000, api = 6 },
  counters = { rows = function() return NS.Main:RowsBuilt() end }, exact = { rows = 0 } })
B:finish()                                                 -- exits 1 on any breach
```

A Forever feature that reads ForeverDB states its load wish once, at `OnEnable`, and never loads in a
hover's, key's or tooltip's frame:

```lua
local F = LibStub("LibKa0s-ForeverDB-1.0", true)
if F and F.ScheduleLoad then
  F.ScheduleLoad{ host = NS.BRAND, moment = "idle" }       -- "idle" (default) | "use" | "never"
end
-- in a tooltip hook, when F.IsLoaded() is false:
F.RequestLoad{ host = NS.BRAND, onDone = function(ok) if ok then NS.Tip:Repaint() end end }
```

### Tests (`tests/`, testing)

Headless plain-Lua-5.1 harness. The registry, the assertions, the source loader and the base WoW-API
mock are a **shared kit** vendored from the `LibKa0s` repo's root-level `testkit/` folder into
`tests/_kit/` — never hand-rolled (anti-pattern #47), never placed under `libs/` (it must not ship),
and never **edited** in a consumer: a kit problem is a fix upstream plus a re-vendor. Run
`lua tests/run.lua` from the repo root.

```
tests/
  _kit/              -- vendored whole from LibKa0s testkit/, never edited (the folder, not a file list)
  run.lua            -- this addon's load list, lifecycle kick and suite list — and nothing else
  wow_mock.lua       -- a THIN extender over _kit/mock_base.lua, not a replacement
  test_<module>.lua  -- one suite per module
  perf.lua           -- offline scenario runner, outside the gate (performance-§9)
```

`tests/run.lua`:

```lua
local Kit    = dofile("tests/_kit/framework.lua")
local Loader = dofile("tests/_kit/loader.lua")
local mocks  = dofile("tests/wow_mock.lua")()
local NS = {}
Loader.addonName = "<Addon>"

-- The vendored library's files, in the order LibKa0s.xml uses them. The TOC pulls them in through
-- that one .xml, which tocFiles cannot see, so they are spelled out here — ALL of them, in that
-- order, and read out of LibKa0s.xml rather than remembered. Omit one and its module refuses to
-- register, the host takes its degradation stub, and the suite happily measures the stub: green,
-- and testing nothing (testing-§9).
--
-- A module's FLOOR DEPENDENCIES are part of "all of them", and this is the half that gets dropped:
-- a module whose floor is unmet resolves it, `return`s BEFORE `LibStub:NewLibrary`, and is simply
-- ABSENT — no error, no warning, nothing to see. DebugLog.lua floors on Widgets (Widgets.lua,
-- WidgetsReorder.lua, WidgetsDragHandle.lua, WidgetsLineChart.lua and WidgetsAutocomplete.lua),
-- Perf.lua floors on Lifecycle.lua, and OptionsWidgets.lua and OptionsTabs.lua both floor on
-- Pool.lua. Load a major without its floor and the suite tests a stub it cannot tell from the real
-- thing. Whole-folder vendoring is mandatory for the same reason, so
-- the whole folder is what this list names.
local LIB_FILES = {
  "libs/LibKa0s/Core.lua", "libs/LibKa0s/Env.lua", "libs/LibKa0s/Compat.lua",
  "libs/LibKa0s/Lifecycle.lua", "libs/LibKa0s/Bus.lua", "libs/LibKa0s/Schema.lua",
  "libs/LibKa0s/Pool.lua", "libs/LibKa0s/Item.lua",
  "libs/LibKa0s/ForeverDB.lua",                                            -- from v1.114.0
  "libs/LibKa0s/Feed.lua", "libs/LibKa0s/FeedModel.lua",                  -- from v1.121.0
  "libs/LibKa0s/FeedRow.lua", "libs/LibKa0s/FeedRowFit.lua",             -- the second from v1.124.0
  "libs/LibKa0s/FeedInput.lua", "libs/LibKa0s/FeedPreview.lua",          -- the second from v1.124.0
  "libs/LibKa0s/Media.lua",
  "libs/LibKa0s/Widgets.lua", "libs/LibKa0s/WidgetsReorder.lua",          -- the second from v1.66.0
  "libs/LibKa0s/WidgetsDragHandle.lua",
  "libs/LibKa0s/WidgetsLineChart.lua",                                     -- from v1.69.0
  "libs/LibKa0s/WidgetsAutocomplete.lua",                                  -- from v1.70.0
  "libs/LibKa0s/DebugLog.lua", "libs/LibKa0s/DebugLogDiagnostics.lua",   -- the second from v1.60.0
  "libs/LibKa0s/DebugLogGates.lua",                                        -- from v1.65.0
  "libs/LibKa0s/Slash.lua", "libs/LibKa0s/SlashParse.lua",              -- the second from v1.66.0
  "libs/LibKa0s/Launcher.lua",
  "libs/LibKa0s/Options.lua", "libs/LibKa0s/OptionsRegistry.lua",          -- the second from v1.62.0
  "libs/LibKa0s/OptionsWidgets.lua",
  "libs/LibKa0s/OptionsIds.lua", "libs/LibKa0s/OptionsIdList.lua",         -- from v1.62.0
  "libs/LibKa0s/OptionsTabs.lua", "libs/LibKa0s/OptionsCombat.lua",        -- the second from v1.62.0
  "libs/LibKa0s/OptionsCompose.lua", "libs/LibKa0s/OptionsScroll.lua",
  "libs/LibKa0s/OptionsNav.lua",   -- from v1.61.0
  "libs/LibKa0s/Perf.lua", "libs/LibKa0s/PerfSampler.lua",               -- the second from v1.66.0
  "libs/LibKa0s/PerfCommands.lua",                                         -- from v1.66.0
  "libs/LibKa0s/PerfPanel.lua",
}
-- The addon's own files come from the TOC rather than a copy of it, so this runner cannot drift
-- from what the client loads.
local ADDON_FILES = Loader.tocFiles("<Addon>.toc")

Loader.loadAll(LIB_FILES, NS, mocks)
Loader.loadAll(ADDON_FILES, NS, mocks)

NS:InitDB()             -- mirror the in-game lifecycle …
NS.CreateOptionsPanel() -- … so the schema → widget layer is exercised as the client exercises it

_G.<ADDON>_TEST = Kit.expose{ NS = NS, mocks = mocks, loadedAddonFiles = ADDON_FILES }
-- A suite named in suites but missing from disk RAISES (testing-§9); declare one still being
-- written as { name = ..., pending = "why" }.
Kit.run{ dir = "tests/", suites = { "test_loadorder", "test_schema", "test_database", ... } }
```

Suite shape — unchanged by the move to the shared kit, which is what made adoption one commit:

```lua
local T = _G.<ADDON>_TEST   -- Kit.expose merges in test + fail/assertEqual/assertTrue/assertFalse/
local NS = T.NS             -- assertNil/assertNear/assertError alongside your own keys
local test, assertEqual = T.test, T.assertEqual
test("Schema: every path resolves against defaults", function()
  assertEqual(NS.ValidateSchema(), 0)   -- 0 unresolved paths
end)
```

**What to test, now that most of the machinery is a library.** The library's internals are covered in
the `LibKa0s` repo and a second copy of those cases is the duplication this arrangement exists to
remove (testing-§8). What stays here is an **integration** suite over the wiring the addon owns: that
each descriptor is well-formed, that every declared perf bucket is reached by a real bracket, that
suspend genuinely makes *this* addon inert, and that the **degraded path** works — verified by
actually loading the addon with the library **absent** (feed the loader a deliberately partial file
list), never by hand-stubbing the member under test. And a test that cannot fail is worse than no
test: prove any negative assertion by mutating the implementation and watching it go red
(testing-§12).

The diagnostics dump's contract cases are not written here either: the kit's shared
`test_diagnostics_contract.lua` runs them against **this** addon's dispatcher — both forms, while
disabled, append, the run turning logging on (and the opt-out and already-on cases), the markers, `debug diag` not running the report — declared by
its directory like every kit suite, `{ name = "test_diagnostics_contract", dir = "tests/_kit/" }`
(debug-logging-§14). The addon's own suite adds its domain sections. The same goes for the kit's
gate over the complexity suite's sanitizer, `{ name = "test_lizard_sighted", dir = "tests/_kit/" }`
(automated-tests-§3, from kit revision 35): it needs no facts about this addon, and the inventory
check fails the run until it is declared. From kit revision 68 (LibKa0s v1.123.0) the same holds for
the TOC-comment path gate, `{ name = "test_toc_paths", dir = "tests/_kit/" }` (toc-file-§5), which
fails on a TOC comment naming a path that does not exist. From kit revision 78 (LibKa0s v1.137.0) the
ForeverDB load gate joins them, `{ name = "test_foreverdb_loads", dir = "tests/_kit/" }`
(performance-§14): it fails on any `LoadAddOn` of a ForeverDB part in the addon's own code.

Local toolchain (the full list, with `lizard` and its `pipx` workaround, is the root
`DEPENDENCIES.md` — see its starter snippet below):

```sh
sudo apt-get update && sudo apt-get install -y lua5.1 luarocks
sudo luarocks install luacheck
```

### Message bus

```lua
-- core/Bus.lua — every message name declared ONCE, and typed as a literal nowhere else.
-- A misspelled literal is not an error anywhere: a publisher that types one sends a message
-- nobody receives, a subscriber that types one never fires, and nothing goes red. Through a
-- constant the same typo is a nil name at the call site: a subscriber raises at once, a
-- publisher's SendMessage stays silent unless the table is strict (LibKa0s-Bus-1.0's Catalog,
-- a MAY: NS.MSG = Bus and Bus.Catalog(addonName, MSG) or MSG). <Event> is PascalCase; the key's
-- SCREAMING_SNAKE is the constant's casing, not the wire name's (architecture-§4, naming-cheatsheet).
NS.MSG = {
  -- Sender: modules/Roster.lua. Payload: the roster table.
  ROSTER_CHANGED = "Ka0s_<Addon>_RosterChanged",
}

-- Producer (pick exactly one; send on any embed — SendMessage fans out to all receivers)
NS.addon:SendMessage(NS.MSG.ROSTER_CHANGED, roster)

-- Consumer — MUST register on its OWN AceEvent target, never the shared bus-as-self:
-- CallbackHandler keys callbacks by (message, target), so two receivers sharing one object
-- clobber each other (last registrant wins, silently). See architecture-§4.
NS.<Module>.__ev = NS.NewBusTarget()   -- AceEvent:Embed({}); or an AceAddon module `self`
NS.<Module>.__ev:RegisterMessage(NS.MSG.ROSTER_CHANGED, function(_, roster) ... end)
```

### `.gitattributes`

**Write this file FIRST — before the TOC, before any Lua, before the first commit** (`line-endings`).
This is the canonical **client-bound** body from `line-endings-§5`, verbatim. Copy it; do not compose
your own. Eight repos in this collection hand-wrote this same policy into files of 22 to 68 lines,
which is why the body is now fixed rather than described. A **non-client** repo — one that ships
nothing into the WoW client — swaps the first pin line to `* text=auto eol=lf` and adjusts the two
sentences that name the direction; nothing else changes. A new addon is always the client-bound one.

Written first, it costs one file. Retrofitted later it costs `git add --renormalize .` plus a
whole-tree re-checkout, and that diff touches every line of every straggler — the kind of diff that
gets approved rather than reviewed. Do **not** ship a `.gitattributes` holding only the `*.sh` line:
the carve-out without the pin above it is explicitly **not** compliance (`line-endings-§1`).

One line waits for the kit: leave `*.webp binary` out while the vendored `tests/_kit/test_eol.lua` does
not hold it (every kit through `LibKa0s v1.143.0`), because the gate compares line by line
(`line-endings-§5`, *When a line joins the body*).

```gitattributes
# =============================================================================
# Ka0s WoW Addon Standard — line-ending policy (line-endings-§2)
#
# Every repo in the Ka0s collection carries an explicit .gitattributes. There
# are exactly two variants of this file and they differ in one decision only:
# the pin below. Everything after it is byte-identical across the collection,
# so diffing a client-bound repo against a non-client one shows one decision,
# not two documents.
#
# Having no .gitattributes — or one that lists only exceptions to a rule that
# was never stated — is itself the defect. It leaves what lands on disk at the
# mercy of each contributor's `core.autocrlf` / `core.eol`.
# =============================================================================

# THIS REPO IS CLIENT-BOUND. It ships Lua into the WoW client, either directly
# as an addon or vendored into an addon's libs/ folder. The client expects
# CRLF in addon source, so the working tree is pinned CRLF on every platform.
#
# `text=auto` lets git classify text vs binary by content at add time. Text is
# always stored LF in the repository, so diffs and blame stay clean; `eol=crlf`
# pins what lands on disk at checkout and converts back on add. Because
# .gitattributes overrides per-user config, a Linux contributor on
# `core.autocrlf=input` and a Windows contributor on `true` end up with
# identical bytes, and LF stragglers written by tools that bypass git's filters
# (sed, WSL editors, generators) are corrected the moment they are staged.
* text=auto eol=crlf

# A file with a shebang is LF, ALWAYS — even in a CRLF-pinned repo, where
# everything else is CRLF. `#!/usr/bin/env bash` followed by CRLF makes the
# kernel look for an interpreter literally named "bash\r", and every `case`/`in`
# line becomes a syntax error; `#!/usr/bin/env python3` fails identically, and
# the error names "python3\r". The files this protects are the vendored
# tests/_kit/run-automated-tests.sh (automated-tests-§2) and any generator
# under tools/ (layout-§1). Without these carve-outs each is broken on every
# checkout rather than in one contributor's working tree.
*.sh text eol=lf
*.py text eol=lf

# Binaries — never line-end converted, never diffed as text. `text=auto` would
# usually detect these, but detection is content-based and a truncated or
# odd-header asset can fool it; marking them is cheap and removes the class of
# bug entirely. The list is the union of every binary type present anywhere in
# the collection plus the WoW media types an addon may add at any time.
#
# Images and textures
*.png binary
*.jpg binary
*.jpeg binary
*.gif binary
*.webp binary
*.bmp binary
*.ico binary
*.tga binary
*.blp binary
# Fonts
*.ttf binary
*.otf binary
# Audio
*.mp3 binary
*.ogg binary
*.wav binary
# Archives and opaque data (model weights, tool payloads)
*.zip binary
*.tar binary
*.gz binary
*.7z binary
*.pdf binary
*.bin binary
*.param binary

# Renormalizing after this file is added or changed. The attributes only take
# effect for content as it passes through git, so an existing checkout must be
# rewritten once, in this order:
#
#   git add .gitattributes
#   git add --renormalize .
#   git status                 # review, then commit
#
# `--renormalize` rewrites the INDEX; it does not rewrite files already on
# disk. To fix a straggler in the WORKING TREE, delete it and check it out
# again (`rm <path> && git checkout -- <path>`), then count the bytes:
#   tr -dc '\r' < <path> | wc -c     # must equal…
#   tr -dc '\n' < <path> | wc -c     # …this, in a CRLF repo.
# Not `file <path>`: it reports nothing about line terminators for JSON or
# for any binary, so it passes files it never examined (line-endings-§7).
```

Then add `- .gitattributes` to `.pkgmeta`'s `ignore:` block below — it is dev-only, exactly as
`.gitignore` and `.luacheckrc` are, and exactly as `.claude/` and `.superpowers/` are **in a repo that
has them** (`packaging`).

### `.luacheckrc`

```lua
std = "lua51"
max_line_length = false
codes = true
exclude_files = { "libs/", "docs/audits/", "docs/reviews/", "docs/revendor/", "_dev/", "tests/_kit/" }
-- No top-level `ignore`: it reaches every file, so it is a blanket whatever codes it names (lint).
read_globals = {
  "_G", "LibStub", "CreateFrame", "GetTime", "UnitName", "UnitGUID",
  "GetSpellInfo", "C_Spell", "C_SpecializationInfo", "GetSpecialization",
  "InCombatLockdown", "PlaySound", "GetLocale", "C_Timer", "hooksecurefunc",
  "Settings", "CreateColor", "debugprofilestop",   -- the perf bracket's clock (performance-§2)
}
globals = {
  "<Addon>DB",      -- the SavedVariables write target
  "<Addon>PerfDB",  -- the diagnostics capture ring (performance-§5)
}
-- The test tree is linted; only `tests/_kit/` is out of scope, being a byte copy of a kit that is
-- linted in its own repo. The harness global is declared here rather than in `read_globals` above,
-- so the addon's own source cannot reach for it (lint).
files["tests/"] = {
  globals = { "<ADDON>_TEST" },
}
-- A receiver a calling convention forces goes in a per-file stanza naming the file, e.g.:
-- files["core/<Addon>.lua"] = { ignore = { "212/self" } }   -- AceAddon callbacks take self unused
```

### `.pkgmeta`

```yaml
package-as: <Addon>

# Libraries are vendored in libs/ and committed to git — NOT fetched as externals.

ignore:
  - .luacheckrc
  - .pkgmeta         # dev-only: this file configures the packager; it is not part of the package
  - .gitignore
  - .gitattributes   # dev-only: the repo's line-ending policy (line-endings)
  - CLAUDE.md        # contributor brief (documentation-§2): developer documentation, not for players
  - DEPENDENCIES.md  # contributor toolchain (documentation-§7); README.md and LICENSE ship
  # - .claude        # ONLY in a repo that HAS a .claude/ — dev-only agent tooling, never loaded by
  #                    the client. An untracked, git-ignored one owes no line (packaging).
  # - .superpowers   # ONLY in a repo that HAS a .superpowers/ — same tooling, same condition.
  - docs        # holds docs/audits/, docs/reviews/ and docs/revendor/ too — all dev-only
  - tests
  # - tools          # ONLY in a repo that HAS a tools/ (layout-§1). Left out until the folder
  #                    exists: a list padded with absent entries goes stale the other way.
  - media/logos/*.png   # the editable logo source (layout-§4): committed, never loadable, never shipped
  - media/logos/*.jpg   # a .jpg render of the logo, for the project page; same reason
  # - media/screenshots  # ONLY in a repo that HAS a media/screenshots/ (packaging): project-page
  #                      art the client cannot load. Copied in with the first screenshot.
  - _dev
  - "*.bak"
```

**The list above is a template, and an entry binds only when the entry exists.** The rule is that
**every** root dotfile and dot-directory in the repo is either on this list or justified in a comment
beside it (`packaging`) — `.git` excepted, since the packager never sees it. Agent tooling is named in
the template because leaving it to judgment failed: five addons in the collection were packaging a
multi-file `.superpowers/` directory into the AddOn players install. But a line for a directory the
repo does not have asserts something false, and the next reader cannot tell a forward declaration from
a mistake — so `.claude`, `.superpowers` and `tools` are written commented out and uncommented on the
day the folder appears. A root dot-directory git does not track (no `git ls-files` entry under it,
excluded by a `.gitignore`) owes no line, and a line for one absent from disk is not a false claim
(`packaging`). When a new tool writes a new dot-directory, it goes on this list in the same
change. **`CLAUDE.md` and `DEPENDENCIES.md` are on the list unconditionally** (`packaging`, v2.127.0):
of the root's three docs plus `LICENSE`, only `README.md` and `LICENSE` are for players.

Libraries are **vendored under `libs/` and committed** (`STANDARDS.md library-stack-§3`). Copy the folder-per-lib set you actually `LibStub()` from an existing Ka0s addon's `libs/` so versions stay consistent across the suite, and list them **first** in the TOC (`.xml` where the lib ships one, `.lua` otherwise). **LibDataBroker-1.1 and LibDBIcon-1.0 are not optional** — every addon ships a launcher (launcher-§1) — so vendor both from the start. Pull libs the suite doesn't yet vendor from a current retail install or the upstream release.

`libs/LibKa0s/` is the exception to "vendor only what you use": its **ship payload is the whole folder, always**, save the icon art under `media/icons/` and the sound art under `media/sounds/` — which follow "vendor only what you use" after all, as the icons declared on root `CLAUDE.md`'s `LibKa0s icons:` line and the voice packs on its `LibKa0s sounds:` line, none when there is no such line (library-stack-§7, *The icon subset*, *The sound subset*), and, from `LibKa0s v1.138.0`, the WoW Forever data files `LibKa0sForever.xml` lists, kept only under a `LibKa0s forever: yes.` line (library-stack-§7, *The Forever data opt-in*) — even the modules this release does not wire, because twenty-eight of the thirty-two majors refuse to register without `Core.lua` and a shell without its attach file `:New`s successfully and then fails a panel build later (anti-pattern #48). It is also the one library that needs an ongoing **sync** rather than a one-time copy — `diff -r <LibKa0s>/LibKa0s libs/LibKa0s` must be empty, and every library change needs a **re-vendor commit** here, in its own commit, because both repos stay green while the copies diverge (anti-pattern #45). That commit owes a frozen `docs/revendor/<YYYY-MM-DD>-v<tag>/` bundle naming the tag it vendored, or a `## Documented deviations` row saying why — the convention was consensual and lapsed in every repo that held it, because nothing checked it (audit-review-history). The `tests/_kit/` copy of `testkit/` is under the same discipline. Nothing under `libs/` is ever edited locally, not even a one-line fix that is plainly correct: the next re-vendor reverts it silently, with no cause anywhere in this repo's history.

### Docs — the root three + the `docs/` trio

Root ships exactly three docs plus `LICENSE`, and never a fourth: a **full** `README.md`, a **stub** `CLAUDE.md`, and `DEPENDENCIES.md` (documentation, documentation-§7). Everything else lives under `docs/`. The stub is short and **MUST** carry a `## Standards compliance (read first)` section (documentation-§6). **This pack is NOT copied into the addon** — see the banner at the top of this file. The `docs/` trio is `ARCHITECTURE.md`, `testing.md`, `smoke-tests.md`; five topic-detail docs are required alongside it — `test-cases.md`, `performance.md`, `perf-analysis/README.md`, `automated-tests/README.md` and `automated-tests/RESULTS.md` (documentation-§3).

```markdown
<!-- root CLAUDE.md (STUB — never the full brief) -->
# CLAUDE.md — Ka0s <Name>

**Ka0s WoW addon.** Adheres to the **Ka0s WoW Addon Standard** —
https://github.com/tusharsaxena/WowAddonStandards

## Standards compliance (read first)

This repo is built to the **Ka0s WoW Addon Standard** (URL above). All development here — features,
refactors, doc changes — MUST conform to it. The standard is the source of truth for layout, TOC
shape, the Ace substrate, schema-driven settings, slash/prefix conventions, locales, Compat,
tests/lint, and doc structure.

**If a change would deviate from the standard, STOP and flag the deviation explicitly.** Do not
silently deviate and do not silently "fix" to match. Surface it and let the user decide which of
two things it is:

1. **An accepted deviation** — this addon intentionally differs; record it as a row in
   `docs/ARCHITECTURE.md` -> `## Documented deviations`, shaped
   `| Rule | What differs | Why | Decided | Re-check trigger |`. That register is the single home:
   a deviation not in it is not ratified.
2. **A change to the standard itself** — the standard's definition should evolve; the update
   belongs upstream in the WowAddonStandards repo, after which this addon conforms to the new rule.

When in doubt, treat standard conformance as a hard requirement and ask.

Start here, then read the docs:

- **`docs/ARCHITECTURE.md`** — module map, settings schema, message bus, slash surface, event
  wiring, taint notes, known limitations, documented deviations. What this addon actually is.
- **`docs/testing.md`** — how to verify: the headless harness, lint, and the green commit gate.
- Topic detail in `docs/` as needed (`schema.md`, `settings-panel.md`, `smoke-tests.md`, …).

Green gate before every commit: `lua tests/run.lua` and `~/.claude/dev-copilot/bin/ka0s-bounded luacheck .`
(0/0). The kit bounds the suite on load; `luacheck` loads no kit, so it runs through the bounded runner
(testing-§15). Never auto-stage/commit/push and never bump the version without an explicit instruction.

Bundles [LibKa0s](https://github.com/tusharsaxena/LibKa0s) vX.Y.Z (MIT).
LibKa0s icons: close, copy, clear, settings.
```

The `Bundles` line is **required** in any addon that vendors `libs/LibKa0s/` and belongs in **this** file,
not the README (documentation-§1 keeps the player-facing page free of a vendored-library inventory).
`vX.Y.Z` is the **tag** both vendored payloads — `libs/LibKa0s/` and `tests/_kit/` — were copied from,
and it moves in the **same commit** as the bytes. `tests/_kit/vendor_sync.lua` greps it with
`[Bb]undles %[LibKa0s%]%b() (v[%d%.]+)`, so it may stand alone as above or sit inside a sentence; since
**LibKa0s v1.8.1 / testkit revision 9** the gate reads `CLAUDE.md` and there is **no fallback** to
`README.md`, so a line left there fails the case naming `CLAUDE.md` (documentation-§2, testing-§11).

The **icons line** under it declares which of the library's icons this addon vendors, and the same
gate reads it (library-stack-§7, *The icon subset*). Three forms: a comma-separated list of `ICONS`
catalog names ending in a period (Open Iconic unprefixed, `ph:` Phosphor, `gi:` Game-icons),
`none.`, or `all (<chooser>).` — the last **only** for an addon whose UI lets the player choose among
the catalog, the parenthesis naming that chooser (`all (icon picker).`). The list includes what the
library draws on the addon's behalf, a set closed at four names (library-stack-§7, *The
library-drawn set is closed*): `close`, `copy` and `clear`, which the debug console every addon
wires draws from the addon's folder, are the floor the template above shows, and `info` joins them
only where the addon wires an `Options` id list without a `helpIcon`. Art the addon passes to a
library widget (a `TestStrip` mark, the simulator panel's step marks) is its own use and is listed
like any `NS.Icon` name. Add a name the moment
the addon draws a new icon, and re-vendor the file in the same commit; an undeclared name draws
nothing and raises nothing (anti-pattern #95).

The template carries **no sounds line**, and a new addon needs none: no line means `none`, so
`libs/LibKa0s/media/sounds/` is pruned away (library-stack-§7, *The sound subset*). An addon that
adopts `LibKa0s-Callout-1.0` with a bundled voice adds **one** `LibKa0s sounds:` line directly under
the icons line, naming its packs as folders under `media/sounds/` (`LibKa0s sounds: callout/<voice>.`)
or `all.`, and keeps exactly those packs, each with its license and credits files.

The template carries **no Forever line** either: no line means `no`, so from `LibKa0s v1.138.0` the
WoW Forever data files `LibKa0sForever.xml` lists are pruned and the TOC does not list it
(library-stack-§7, *The Forever data opt-in*). An addon that reads `LibKa0s-ForeverDB-1.0` or
`LibKa0s-Recipes-1.0` adds **one** `LibKa0s forever: yes.` line under the sounds line, or under the
icons line where there is no sounds line, keeps the files and lists
`libs\LibKa0s\LibKa0sForever.xml` in its TOC directly after `libs\LibKa0s\LibKa0s.xml`.

### Root `DEPENDENCIES.md` — the toolchain contract

The one doc a **new machine** needs first, which is exactly when the reader cannot yet run the addon
to find out what is missing. It sits at root, next to `README.md`, and answers *what to install*;
`docs/testing.md` answers *how to verify* — neither repeats the other (documentation-§7).

Fill in the blanks below, and **delete nothing but the placeholders**. Three rules do the work: every
entry names the **evidence** for itself (a file:line, a script's import, a documented command — a
speculative entry is worse than an omission), the three groups stay **separate** because most readers
need only one of them, and every install line is one that **actually works on WSL2 / Ubuntu** with a
one-line verification beside it. A `pip install lizard` on Ubuntu 24.04 fails on PEP 668's
`EXTERNALLY-MANAGED` marker — the reader concludes the tool is unavailable rather than that the doc
is stale, which is anti-pattern #50.

The baseline for a new Ka0s addon is: **lua5.1 + luac, luacheck (via luarocks), lizard (via pipx),
git, a POSIX shell** — and, for most addons, **no release or asset tooling at all**. Say so plainly
rather than deleting the heading: "none" is a result.

````markdown
# Dependencies — Ka0s <Name>

What you need installed to build, run, test or release this addon. Commands are for
**WSL2 / Ubuntu** (the collection's development environment). How to *verify* the addon once
you are set up is `docs/testing.md`; this file only covers *what to install*.

Every entry says what needs it and how that is known. Anything only plausibly required is
marked as such rather than listed as a requirement.

## Runtime (in-game) — what a player needs

- **World of Warcraft (Retail, and WoW Forever for a dual-client addon; WoW Forever alone for a `Forever` one).** One `## Interface:` line in `<Addon>.toc`, with the Forever number beside the Retail one when the addon supports both, and alone when it is Forever-only (toc-file-§3).
- **Nothing else.** Every library is vendored under `libs/` and committed (library-stack), so the
  player installs no separate library addon. `## OptionalDeps:` names the vendored libs for load
  ordering, not as things to download.
- *(If the addon has a real optional integration, name it here with its `IsAddOnLoaded` guard's
  file:line, and say what degrades without it.)*
- **Large data: none.** *(Or one row per large data dependency, performance-§14: name, size on
  disk, the memory it adds once loaded or "unmeasured", its load moment and the setting that picks
  it, what loads it — `LibKa0s-ForeverDB-1.0`'s scheduler for ForeverDB — and its combat rule.)*

## Development — the contributor toolchain

| Tool | Version | Needed for | Evidence |
|---|---|---|---|
| `lua5.1` (+ `luac`) | **5.1 exactly** | the headless suite, `lua tests/run.lua` | `tests/_kit/loader.lua` uses `setfenv` |
| `luacheck` | any recent | `luacheck .`, the other half of the green gate | `.luacheckrc` at the repo root |
| `lizard` | any recent | the `complexity` suite of `tests/_kit/run-automated-tests.sh`, which runs it over a sanitized shadow and checks function-count parity, because `lizard` alone is blind in Lua (automated-tests-§3) | `lizard --version` |
| `git` | any recent | vendoring, `diff -r` against the LibKa0s repo | library-stack-§7 |
| POSIX shell | any | the commands in this file and in `docs/testing.md` | — |

**Lua 5.1 is a requirement, not a preference.** The harness sandboxes each source file with
`setfenv`, which was removed in 5.2 — "5.2 will probably work" is false and costs an hour to
disprove.

```sh
# Lua 5.1 and luacheck
sudo apt-get update
sudo apt-get install -y lua5.1 luarocks
sudo luarocks install luacheck

# lizard — via pipx, NOT pip. Ubuntu 24.04 marks its Python EXTERNALLY-MANAGED (PEP 668),
# so `pip install lizard` fails; pipx installs it into its own venv and puts it on PATH.
sudo apt-get install -y pipx
pipx ensurepath          # then open a new shell, or: source ~/.bashrc
pipx install lizard

# verify — each of these must print a version
lua5.1 -v                # Lua 5.1.5 …   (if `lua` is not 5.1, use lua5.1 explicitly)
luacheck --version
lizard --version
git --version
```

Versions are pinned only where a version matters: `lua5.1` is hard, `luacheck` and `lizard` are
"any recent" and pinning them would be false precision.

## Release / assets

**One entry: Pillow**, and only for **regenerating** the launcher logo —
`media/logos/<addon>.logo.128.tga` is committed, so nothing is generated at package time and the
recipe in layout-§4 is run by hand when the source art changes. Everything else ships from the
committed tree, and no other image or font tooling is needed. **None of this group is required to
build, run or test the addon.**

*(If that ever stops being true — a Python script that regenerates an atlas, a vendored binary and
the system library it links against — list it here with the script's import as evidence, and keep
the "not needed to build, run or test" sentence.)*

## Am I set up correctly?

```sh
lua tests/run.lua                                     # the suite — must be green
lua tests/run.lua -j auto                             # same, fanned across CPUs (testing-§14)
# every run above is bounded by the vendored kit on load (testing-§15); KA0S_KIT_GUARD=off only under a debugger
~/.claude/dev-copilot/bin/ka0s-bounded luacheck .     # must be 0 warnings / 0 errors
                                                      # luacheck loads no kit, so it runs through the bounded runner (testing-§15)
~/.claude/dev-copilot/bin/ka0s-bounded bash tests/_kit/run-automated-tests.sh --suite complexity --no-bundle
                                                      # the sighted complexity report (release-time); never raw
                                                      # `lizard`, which is blind in Lua (automated-tests-§3)
```

See `docs/testing.md` for what those commands mean and when each is run.
````

Keep it current **in the change that adds the import**, not at the next audit: a dependency list that
is wrong is the specific failure that makes a new contributor's first hour their last. It is checked
at release with the rest of the doc set (documentation-§5). And listing a library here never licenses
fetching it at build time — libraries are vendored and committed (documentation-§7).

---

## Hard rules cheat sheet (memorize)

1. Every file starts with `local addonName, NS = ...`, or `local _, NS = ...` where the file never reads the name (architecture-§1). No `_G[addonName] = {}`. Directly **beneath** that bootstrap, an authored `.lua` under `core/`, `modules/`, `settings/`, `defaults/` or `locales/` **SHOULD** carry a comment naming its own path and saying in one line what it is for (documentation-§9) — the bootstrap stays line 1, where every reader and every tool looks for it. Nothing else in the standard answers *what is this file for* at the point where the reader has the file open, and the path is what survives the file being pasted into a review bundle, an issue or an agent transcript.
2. SavedVariables: `<Addon>DB` with `schemaVersion = 0` in defaults and the runner's target in `NS.SCHEMA_VERSION` (savedvariables-§1), plus **`<Addon>PerfDB`** — the diagnostics capture ring, deliberately outside the profile tree (savedvariables-§4, performance-§5). One more, `<Addon>IndexDB`, only in an addon that hands the library a saved index table; any other is non-compliant. An addon that deletes recorded history by age keeps it **90 days** by default (savedvariables-§6).
3. License: MIT.
4. Folder casing: `<Addon>/` PascalCase, all subfolders lowercase (`libs/` not `Libs/`).
5. TOC: one `## Interface:` line — `<retail>, <forever>` for a dual-client addon, one number plus that client's two load-gating lines for a Retail-only or a Forever-only one (toc-file-§3) — plus `X-Standard`, and `X-Curse-Project-ID` (mandatory once published on CurseForge; **before that, omitted with a one-line comment in its position — never a placeholder id, which would publish this addon into somebody else's project**). `X-Wago-ID` / `X-WoWI-ID` are optional — include each only if the addon is actually listed on that platform.
6. Slash: AceConsole `:RegisterChatCommand`. Never raw `SLASH_*`.
7. Locale: metatable fallback `__index = function(_,k) return k end`. Never AceLocale strict.
7a. **US English everywhere** (localization-§5): every English word you author — locale keys and their `enUS` values, chat/console output, options labels and tooltips, slash help, README and `docs/` prose, code comments, and identifiers — uses **US** spelling. `color` not `colour`, `gray` not `grey`, `behavior` not `behaviour`, `center`/`centered` not `centre`/`centred`, `canceled` not `cancelled`, `-ize`/`-ization` not `-ise`/`-isation`, `catalog`/`dialog`/`defense`/`license`/`analyze`. WoW's own API is US-spelled (`SetTextColor`, `GRAY_FONT_COLOR`), so a British-spelled identifier sits one letter from the Blizzard symbol beside it and greps miss. Locale **keys are the English string**, so fixing a spelling **changes the key** — update it in every `locales/*.lua` and at every call site in the same change, or the metatable silently renders the raw key on that client. Reproduce verbatim (never "correct"): Blizzard/library symbols, quoted external text, published proper nouns, and a deliberate `locales/enGB.lua` translation.
7b. **Display characters every shipped face draws** (localization-§7): a string painted in a skinned face uses printable ASCII plus the set every shipped display face draws (`— – … • · × › § ° ± ‘ ’ “ ”`, `£ ¥`, the no-break space and the common accented Latin letters); write `~` for `≈`, `->` or "to" for `→`, a catalog mark for an icon, or a glyph in its own mono-face `FontString`. Game data, chat and test data are exempt. Call the test kit's glyph guard (from `LibKa0s v1.82.0`) on the strings the footer, panel and tooltip tests build.
8. Options UI: **consume `LibKa0s-Options-1.0`** — one instance from a descriptor in `settings/OptionsSetup.lua`, and `NS.Helpers` **is** that instance, decorated in place, never a copy-across (options-ui-§1). Never hand-roll the shell, the widget makers, the flow engine, the header or the scrollbar patch (anti-pattern #47), and never copy a `LAYOUT` constant into the addon. Behind it: Blizzard `Settings.RegisterCanvasLayoutCategory` + raw AceGUI body, **category registered eagerly at load** (always visible), **body built lazily** on first `OnShow`, and the header's **Defaults button built lazily too**, in that same first `OnShow`, never at registration time (options-ui-§5) — AceGUI is shared and UI skins hook `RegisterAsWidget`, so a widget created during load keeps Blizzard's stock red `UI-Panel-Button-Up` art forever while later-created ones come out skinned, making the look a race against addon load order. Never AceConfigDialog for content; never defer registration to first `/config`. Called under `InCombatLockdown()`, `CreateOptionsPanel` may be parked by the library and replayed exactly once at `PLAYER_REGEN_ENABLED` (Options minor 24); the host calls it once at login and adds no park of its own (options-ui-§5). This one setup file's fallback is **load-completing, not member-answering** — the load-completing exception options-ui-§1 names, because page files call into it inside schema-row literals at file load. Its composer members answer `{}` (hollow, never a host copy: anti-pattern #73), and a row handed to a composer's `extra` slot is absent with it, never re-registered by hand; and a host verb that writes a composed row on that load either writes through the Schema seam's declared `writeThrough` list or refuses with the library-absent line, never raising and never acknowledging a write that did not land; `enable`/`disable` **SHOULD** write through (options-ui-§1).
8b. Options UI — the panel's **content**, which is the half a player compares between two addons, and all of it MUST (options-ui-§13/§14/§15/§16/§17/§18/§20):
    - **Every settings page draws a tab strip**, one tab per `group`, **including a page with exactly one section** — the one tab that cannot be clicked is that page's section label. A strip the library draws (`O.TabStrip`, `O.RenderTabbedSchema`) has its wrap invariance pinned by the library's suite, and the addon **MUST NOT** duplicate that case (options-ui-§13, testing-§8). The untabbed heading form is for a page the host does not render through the flow engine, which today means **two** pages and both of them — the AceConfig-drawn **Profiles** sub-page and the **landing page**, whose `buildMain` body (logo, tagline, *Slash Commands* heading, one Label per `COMMANDS` row) declares no `group` and is mandated in exactly that shape by options-ui-§5; a renderer that falls back to it below some tab count is itself the defect, because it makes a page's chrome a function of how many sections it happens to hold. **Every row carries a `group`** — a row without one belongs to no tab and is an authoring defect the library reports. A wrapped strip's **geometry must not change with the selection**: the row pitch and the reserved band are one measurement taken from a state no click can change, never read off whichever tab was drawn first, because a selected tab's art is a **different atlas** from an unselected tab's. One secondary strip **MAY** divide a single primary tab's content, drawn inside the scroll rather than as a second pinned band; never a third level. A page that edits one instance out of many **MAY** instead fold its sub-pages under a pinned **nav rail** (`O.NavRail`), the first level, with the primary strip beside it the second: rail plus strip is two levels, so such a page draws no secondary strip, and the rail's selection and each entry's tab are session state (options-ui-§13).
    - **Above the strip — and the rail, where there is one — sits at most ONE chrome block** (options-ui-§14): the page's picker for the instance it edits, plus every control that applies to all of its tabs — create, enable, unlock, copy, reset, delete — on a page that edits one instance of many; a plain feature page has no band, and its switch leads its first tab, `General`, unheaded (options-ui-§7, §14). A page-wide control drawn under one tab reads as belonging to that tab and vanishes when the player clicks another. The band is already delimited by its divider and the content panel's top edge, so the block is **never boxed a second time**. The rail is not a picker.
    - **The General page's first tab is named exactly `Master controls`**, with the canonical rows in canonical order: `Enable <Addon>` | `General visibility` / `Master scale` | `Master opacity` / `Lock frame` | `Debug console` / `Minimap button` | `Test mode` / `Reset position` | `Reset all settings`. `Minimap button` is **unconditional** — every addon ships a launcher — and takes the **first** column of its line precisely because only some addons have a `Test mode` to pair beside it (the one exception is options-ui-§15's frameless packing: where `Lock frame` is omitted, frameless addons included, it sits beside `Debug console` and a `Test mode` opens its own line); it stores at LibDBIcon's own `minimap.hide`, never at a second key, and its get/set invert because the label says *shown* while the boolean says *hidden*; its schema path, which is its CLI name, says *shown* too: `global.minimap.shown` (launcher-§3). Include only the rows the addon has the state for: `Test mode` — a session-only checkbox the composer emits from `testModePath` — in every addon with a positionable display, switching its test mode (placeholder content, on until turned off, ended by combat), never as a button — omitted when unlocking already shows the placeholders (or the player's own content with its edit chrome, preview-mode, v2.129.0), where Lock frame is the switch and the addon ships no `test` verb (a one-shot value hold, if kept, lives at `/<slash> debug hold <value> [secs]`, options-ui-§15, preview-mode); `Sim mode` — a session-only checkbox the composer emits from the launcher's own `isSimMode` / `toggleSim` pair — in every addon with an in-game simulator, next to `Test mode` (next to `Lock frame` where unlocking is the preview), ticking it doing what `/<slash> sim` does (opening the sim window) and unticking it stopping a running session and hiding the window, and ticked while the sim window is shown or a session is running, unticked when neither, re-read on the window's show and hide as well as on session start and stop (anti-pattern #112); a **frameless** addon omits exactly the four frame-only rows and **never invents a movable frame** to fill the tab out, and an addon whose frames are per-instance keeps the per-instance scale/opacity/lock on the instance's own page. `General visibility` is a four-value dropdown (`always` / `inCombat` / `outOfCombat` / `never`), never a *show only in combat* boolean — and replacing such a boolean is a **stored-value type change**, so it carries a migration step and a raised `NS.SCHEMA_VERSION` (never a bumped default) (`true` → `inCombat`, `false` → `always`) in the same change, never a bare type swap. `Reset all settings` is options-ui-§12's global reset, not a second one; a frameless addon draws it alone. A control of the addon's own that governs the whole addon **may** follow the set, through `MasterControls{ extra = { ... } }` only: after the last canonical row, before the reset pair, opening its own line, never interleaved and never standing in for an omitted row (options-ui-§15). Never rewrite a composed row's words: an addon-specific sentence goes through `MasterControls{ notes = { <leaf> = "..." } }`, the Reset position wording through `resetPositionTooltip`, and an addon whose unlocked view is its test mode passes `lockIsPreview = true` (options-ui-§15, anti-pattern #106).
    - **Font, border and bar groups have fixed membership and a fixed row order**, contiguous, with extras appended **after** the block rather than between its rows: font face | size / color | use class color / flags | shadow; (show border) / style | thickness px / color | use class color; texture | opacity / color | use class color. They are **composed from one declaration**, not typed out. **Every font setting is the whole font block** (from `LibKa0s v1.82.0`), never a lone face row, and its flags row defaults to *From skin* (options-ui-§16); in an adopted addon a `<key>FromSkin` companion defaults `true` from `LibKa0s v1.85.0`, and the AceDB defaults agree. Every font, bar, border, background and sound picker previews each entry through the library's `Ka0sMedia_*` types, the only media picker, never a plain dropdown over media keys, and an addon does not vendor AceGUI-3.0-SharedMediaWidgets (options-ui-§23, anti-pattern #109). Where a dropdown picks styles or modes that each own a group of rows, the unpicked groups are hidden through `shownWhen` (options-ui-§22); where the selector is on another tab or page, a note in the hidden group's place names the selector's location. A group over a **background** is not a bar group and gets no texture picker. A tab mixing two of them gives each a **subsection heading** (`subgroup`), drawn with the same `Heading` widget everything else uses — never a hand-rolled colored `Label`.
    - **The words follow options-ui-§21**: sentence case, "and" not "&", "(px)" and "(seconds)", "opacity" not "alpha", "X offset", "Maximum ...", " > " in location strings, "…" on a button that confirms (except *Reset all settings* and the header Defaults, options-ui-§21), *Test <thing>* for a one-shot test; one tab per styled surface (options-ui-§16); and the General Defaults tooltip from `O.ResetAllTooltip(...)` (options-ui-§12).
    - **Every color control carries a class-color companion** in the two-column position immediately to its right — a `Use class color` checkbox, or a color-mode dropdown whose values include `class`, which is the richer form and is never downgraded to a checkbox. Default **off**. One resolver for all of them: the stored swatch's **alpha survives** the mode, the order is **class, then the skin's color, then the swatch**, so an **unresolvable class falls through to the skin's color while its companion is on, else the stored swatch** (never gray, never white), and a preview of an absent unit resolves its stand-in's class (`Core.FollowColor` and `standIn`, v2.119.0), and the swatch is read under both modes so it is **never disabled** for its class-color companion — `disabledIf` on a color row is forbidden while a companion is on whose swatch is still read, and allowed only where a condition leaves the whole swatch unread, such as its feature's own switch off (v2.122.0). The class is **the tracked unit's** where the surface describes a unit and **the player's** everywhere else; the stored path does not decide this, so declare it on the row (`classColorSource = "player" | "unit"`). Palette-definition swatches — one color per statistic, per rarity, per category — are the only exemption.
    - **Anything a player orders is the shared drag-to-reorder list**, never up/down arrows or a position field. The library owns the hamburger handle in its gutter at the far left, the bounded row box, the ghost, the insertion line, the index arithmetic and the boundary clamp; the row's **contents** are yours and are meant to differ. Rows in one list are a uniform height, a drag never crosses a fixed section boundary, and the controller is **canceled at the top of a render**, before the first widget is created.
    - **Every General page carries a `Window` tab** (options-ui-§24, from `LibKa0s v1.134.0`): the rows `O.FadeRows{ base = "general", toolScale = true }` composes, *Fade windows and displays*, *Fade-in duration (s)* and *Fade-out duration (s)* (on, 0.2 s, 0.2 s; sliders 0 to 1 in 0.05 steps) and, from `LibKa0s v1.148.0`, *Tool window scale* (1; 0.5 to 2 in 0.05 steps; the library's own tool windows, never scaled by the host), stored per profile at additive paths, worded by the library (its '(s)' is the one exception to options-ui-§21's units), registered with `W.RegisterFade(addonName, ...)` so the fade sliders gray while the fade is off; it follows *Master controls* and the addon's own schema-drawn tabs and precedes *Skin* and *Keybindings*.
    - **An addon with key bindings ends its General page with the `Keybindings` host tab**, drawn by `O.KeybindingsTab({ bindings = NS.BINDINGS })` (from `LibKa0s v1.77.0`), never by a hand-built editor or AceGUI's `Keybinding` widget. Keys stay the client's, saved with `SaveBindings(GetCurrentBindingSet())` to the set in force and never in SavedVariables or a profile; the intro sentence is the library's; Defaults, *Reset all settings* and the CLI never reach a key; and the General page's Defaults tooltip ends with `O.KEYBINDS_UNCHANGED` (options-ui-§20, anti-pattern #98).
8a. Slash: **consume `LibKa0s-Slash-1.0`** — the dispatcher, help renderer, formatters, list builder and type-aware parser (slash-commands-§1). The addon keeps its ordered `NS.COMMANDS` table of **positional triples** `{name, desc, fn}` and passes it in; the library never owns it and never registers a chat command. Reserved verbs — `help get set list reset resetall config version debug perf diagnostics skin` — mean the same thing in every Ka0s addon, `skin` registered only once the addon adopts skins (24b), and `diagnostics` is registered in every addon with no alias (debug-logging-§14); `reset` takes a **path**, not a page. `enable`/`disable` are reserved at the **top level**; a feature noun's sub-tree (`/<slash> <noun> enable <id>`) **MAY** reuse them for that noun's items (slash-commands-§2). The library-absent Slash stub carries no library string but `DISABLED_LINE_FORMAT`, pinned with `Kit.assertLibraryConstant`, never copies `FormatRow`, and a verb it refuses prints the one library-absent line `%s is unavailable: the LibKa0s library did not load.` through the locale (slash-commands-§1).
9. Schema-as-single-source: one table drives panel widgets + slash + defaults reset. One write seam for every schema-row path, whole-section and instance-relative writes included — the descriptors' `set`/`applyDefault` route through it, so a CLI change takes exactly the path a checkbox change takes. **If the player creates and deletes things** (windows, containers, panels, tracked lists), that collection is a **structural registry** no row can address, unless it is a flat set the seam writes whole at one normalized path, which makes it a value: its membership, order, id counter and keys go through **one registry writer** module that both the panel and the slash verbs call, and `docs/ARCHITECTURE.md` → Settings Schema names the writer and the load pass (the migration runner / profile-prepare step) that seeds and repairs it. Rows inside a member still go through the seam, and a preference the player sets on a member (a color, a size, a toggle) is a row, not the writer's to keep (architecture-§5). State **no control sets and no row addresses** — geometry only a drag or a resize determines, a remembered view, a cache or log the addon learns or records, and a vendored library's own writes into a table you hand it (LibDBIcon's `minimapPos`) — **MAY** be written outside the seam by writers `docs/ARCHITECTURE.md` lists under **one named owner module**: Settings Schema names its storage key, that owner and every function that writes it, wherever each lives; that sentence is the compliance and no register row is needed. A value any control also sets is a preference and gets a row, your own write into the library's table is yours rather than the library's, and a *forget*, *purge* or per-entry delete of learned data is the owner's operation and belongs in its naming, like any other writer (architecture-§5).
10. Closed message bus: modules talk via `Ka0s_<Addon>_<Event>` messages, one sender each. No cross-module table reach. **Every message name is declared once as a constant** — `NS.MSG.<SCREAMING_SNAKE>` in `core/Bus.lua`, or in `core/Constants.lua` where there is no bus file, or a module-scoped exported constant for a message one module owns — and every `SendMessage` and `RegisterMessage` call site uses that constant, never the literal (architecture-§4). `<Event>` is **PascalCase** and SHOULD name what happened, preferably as a past participle; the constant's SCREAMING_SNAKE key is the key's casing and never leaks into the wire string (naming-cheatsheet).
11. All deprecated-API calls live in the compat family — `core/Compat.lua`, which exists only when the addon has one (compat's applicability condition), plus a `core/Compat<Topic>.lua` per topic once the root would pass 1000 lines. Every family file publishes into the one `NS.Compat` table; modules call `NS.Compat.X` and never know which file holds it. No `WOW_PROJECT_ID` flavor branching (Retail only).
11a. Events (events-frames-taint-§1): AceEvent-3.0, and every registration goes through `LibKa0s-Core-1.0`'s `SafeRegisterEvent` / `SafeRegisterUnitEvent` / `SafeRegisterEvents`, published from `core/CoreSetup.lua`, never a bare `RegisterEvent` and never a private copy of the loop. The **host** owns the rejected list (`NS.rejectedEvents`) and surfaces it in the `[Init]` summary or a debug verb. The library-absent Core stub carries the three as one-rung `pcall` bodies. The only private frames are the unit-filter frame and, for an addon that embeds **no** AceEvent-3.0, one lazily created boundary watcher for `PLAYER_REGEN_DISABLED`/`_ENABLED`.
11b. Blizzard symbols (events-frames-taint-§9): every Blizzard function the addon hooks (`hooksecurefunc`, `HookScript`), every Blizzard frame or field it anchors to or reads, and every Blizzard table it reads is looked up in <https://github.com/Gethe/wow-ui-source> (`live` branch) or a `/console exportInterfaceFiles code` export before it is written, never from memory, and a doc that relies on one cites it `wow-ui-source@<sha>:path:line`. No hook body, handler or timer calls a Blizzard function that writes Blizzard state (events-frames-taint-§10, anti-pattern #131).
11c. Clients (clients): the roster row is `Retail · Forever` for a new addon; ask the client only through `NS.Compat.IsForever()` / `IsRetail()` / `ClientKey()`; declare a one-client feature with `clients = { "retail" }` (or `Compat.ForClient`) so it is absent, never hidden, on the other; keep two seed lists, picked once, and derive or re-validate each against its own client's DB2 (wago.tools, `wow` or `wowf`, one pinned build per run, a dated bundle under `docs/`, rulings as data; clients-§10), with ForeverDB as a secondary source for the Forever list's server-side facts only (NPCs, spawns, trainers, vendors, quest givers, objects), pinned by tag, never overriding DB2 and never copied into the repo; a Forever feature that reads ForeverDB at runtime does it only through `LibKa0s-ForeverDB-1.0`, lists it in `## OptionalDeps` (never `## Dependencies` or `required-dependencies`), loads it on first use, declares `clients = { "forever" }` (a Forever-only addon's TOC gate already is that gate, and it owes no Retail-profile case) and works unchanged without it (clients-§11); run the suite under `KA0S_KIT_CLIENT=retail` and `=forever`.
12. Combat lockdown: gate `InCombatLockdown()` (secure writes — settings setters, secure-frame attributes) and defer those with `PLAYER_REGEN_ENABLED`. **Exception — options-panel open (options-ui-§2): refuse under lockdown, do not defer.** Outside combat the open is the library's: `Settings.OpenToCategory` takes the numeric category ID captured with `:GetID()` at registration — never the category object, never the frame, and never a string written over `category.ID`, which fails silently — and the `pcall`'d `SettingsPanel:GetCategoryList():GetCategoryEntry(category):SetExpanded(true)` walk that opens a parent's collapsed tree runs **after** it. Do not hand-roll either; `LibKa0s-Options-1.0` does both once for every addon. Print a gray `NS.PREFIX` notice ("cannot open settings during combat — Blizzard's category-switch is protected") and return; **never** `Settings.OpenToCategory` under lockdown, and **never** auto-open on `PLAYER_REGEN_ENABLED`. **Never** close, hide or commit Blizzard's settings window from addon code in combat (`SettingsPanel:Close`, `HideUIPanel(SettingsPanel)`, `ToggleGameMenu`) — a page shown in combat is locked by the options library, tab strip included, and the host adds no page-level lock of its own — no cover, tab guard, render refusal or close — while a setter that creates, destroys or rebuilds frames still gates itself on `InCombatLockdown()` (options-ui-§2/§13, anti-pattern #88). For combat-reactive *display/logic* use `UnitAffectingCombat(unit)` — **not** `InCombatLockdown()` (which is player-only and can raise *action blocked* if it gates a secure call at the combat boundary).
13. Per-frame loops: cache db values into module locals, refresh via `M:RefreshUpvalues()` on settings change.
14. ≥10 dynamic frames: use object pool (Acquire/Release/HideAll).
15. File LOC cap: ~1500, over **every authored `.lua` the repo tracks** — `tests/` included; `libs/`, `tests/_kit/` and generated non-shipping data are the only carve-outs (layout-§1). `docs/ARCHITECTURE.md` carries a **`Files over the 1500-line cap`** heading, one row per over-cap file naming its terminal state (an open issue naming the seam, a ratified deviation row, or a scheduled peel); a v0.1.0 addon writes the heading with "Nothing is over the cap today", because an empty census is a result and an absent one is indistinguishable from a census nobody wrote. **From LibKa0s test-kit revision 25 (LibKa0s v1.55.0)** the kit ships `tests/_kit/test_layout_cap.lua`, declared by its directory — `{ name = "test_layout_cap", dir = "tests/_kit/" }` — and asserting the census against the tree in both directions, so an over-cap file missing from the census and a census row naming a file that is no longer over the cap both go red. A repo whose vendored kit predates that revision owes the **re-vendor**, not a hand-written suite: the kit is not edited or reimplemented in a consumer (testing-§11). A **generator the repo authors** and commits — the program, not its output — lives under `tools/`, is `.pkgmeta`-ignored, is never loaded or listed in the TOC, and is capped like any other authored file; `tools/` is **not** a source folder. A non-Lua generator is outside the green gate — the linter and the harness read neither Python nor shell — so it **SHOULD** fail loudly and non-zero, write beside a source file rather than over it, and have its interpreter named in `DEPENDENCIES.md` (layout-§1). Peel when exceeded, or carry the file as a tracked issue or a ratified register row: those are the three terminal states, and doing none of them is the deviation.
16. Vendor everything: commit all libs in `libs/`, loaded first in the TOC. Never use `.pkgmeta` `externals:` for libraries. **`libs/LibKa0s/` is copied WHOLE, every time** — every module, even unwired ones; a partial copy costs the addon majors it was not even touching (anti-pattern #48) — save `media/icons/`, pruned to the icons root `CLAUDE.md`'s `LibKa0s icons:` line declares, the library-drawn `close, copy, clear, settings` included (plus `info` with an id list that has no `helpIcon`; the library-drawn set is closed at those five, `settings` from `LibKa0s v1.105.0`), and `all (<chooser>)` only for an addon that lets the player pick among the catalog (library-stack-§7, anti-pattern #95) — TOC-listed as the single line `libs\LibKa0s\LibKa0s.xml`, and kept **byte-identical** to its source repo (`diff -r` empty), with a re-vendor commit here after every library change, because both repos stay green while the copies silently diverge (library-stack-§7, anti-pattern #45). Nothing under `libs/` is ever edited locally.
16b. **Consume, never fork** (anti-pattern #47): the chat printer, the debug console, the slash dispatcher, the options toolkit, the performance harness and the test harness are `LibKa0s`. Adopting one is a **descriptor plus a degradation stub** in the addon's own setup file. Anything genuinely missing goes back into the library as an **additive** descriptor field so every consumer gets it — never a local patch, and never a private lookalike.
16a. **Performance harness** (performance): vendor `LibKa0s-Perf-1.0`, build `NS.Perf` from a descriptor in `core/PerfSetup.lua` (degrading to a working stub if the lib is absent), bracket hot paths with the gated `local t0 = Perf.on and debugprofilestop()` form — **zero work when off**, evidenced by the offline zero-overhead scenario, never by a comment — declare buckets with their `within` nesting, expose the reserved **`perf`** verb through `NS.COMMANDS` (the lib returns lines; never let it register a slash), declare `<Addon>PerfDB`, and implement `suspend`/`resume` so the addon goes inert **without a `/reload`** with visibility refused at the **source** of the show decision. Never hand-roll a probe, and never let a shared harness own a frame on your behalf (anti-patterns #43/#44). The **static** half of the same question — where the addon is getting hard to change — is the `lizard` run recorded in every automated-test bundle (rule 20e, automated-tests).
17. Debug: **consume `LibKa0s-DebugLog-1.0`** — one instance from a descriptor in `core/DebugLogSetup.lua`, with `NS.Debug` bound **bare** off it (debug-logging-§1). The window, both formatters, the 3000-line buffer, the scrollbar, the counter and the enable seam are the library's; the addon owns the shipped monospace font (10pt), the flag, the `[Init]` summary and which flows are worth tracing. Enabled-state is **session-only** (`NS.State.debug`, default off, reset every `/reload`; never in SV, never copied into the library), decoupled from window visibility. Call the sink tag-first with the format deferred, cover the diagnosis checklist (state edges, holds and flushes, refusals naming the guard, dependencies, caught errors: debug-logging-§8), coalesce to one line per pass and stay silent when a repeating pass changed nothing (debug-logging-§9) — through the console's `DebugChanged` / `DebugOnce` gates and, for a state line written at enable, its `DebugAtEnable` queue, never a hand-rolled memo — pass the gated sink as `debug` to every `LibKa0s` descriptor that takes it (Slash, Options, Launcher, Lifecycle) and never repeat a line the library writes through it (debug-logging-§4), and log a settings change once, at the write seam — one line per row in a batch, one line for a bulk copy or reset (debug-logging-§10). **Ship the diagnostics dump** (debug-logging-§14): `/<slash> diagnostics` and `/<slash> debug diagnostics`, `diagnostics` tested first, no alias, built on the library's `RunDiagnostics` with the addon writing only its sections in `modules/Diagnostics.lua`; the run turns logging on for the session, and the addon never calls `SetEnabled` around it.
18. Preview/test mode (preview-mode): addons with a positionable display MUST ship a test mode (placeholder data, on until turned off, session-only, ended by combat), switched by the Master controls `Test mode` checkbox (options-ui-§15); an addon whose unlocked view already shows the placeholders (or, for a display made entirely of player-authored content, the player's own content with its edit chrome, whose preview says so in one line when there is nothing to draw; v2.129.0) lets Lock frame be the switch and omits the row and the `test` verb; such an addon MAY vary placeholder states per instance or by the settings section in view, and takes no `unlock <state>` (v2.129.0, anti-pattern #80). The show decision applies test mode, or the unlocked view that is the test mode, before the visibility rule out of combat, so a stored `Never` or `Only in combat` never hides the display while the player places it (preview-mode, *Placement outranks a visibility rule out of combat*, v2.129.0; ConsumableMaster's `ResolveVisibility` truth table is the model). While the explicit test mode is on, every display drawing placeholder data carries a visible, localized **text** marker, readable without hovering and visible in every layout in which the sample data shows, a hidden header and a compact layout included (a display minimized with its header hidden shows no sample data and owes none); the launcher tooltip and the Master-controls checkbox are not markers. A test-mode flavor (*Preview as*, an editor's live preview on the display) or a one-shot preview verb owes the same marker: on a window or a HUD display, the amber `TestStrip` with text naming the flavor, or a drag-handle label ending in the flavor's tag; and a window or panel the test mode alone puts on screen owes it even when it draws live data (preview-mode, v2.129.0). A toast or a transient call-out carries no strip: it shows the mode's localized tag (`TEST`, `SIM`) in its own text, through the toast's `build` and Callout's `tag` (Callout minor 8, `LibKa0s v1.130.0`; preview-mode, *Where the strip sits*, v2.129.0). Placeholder data names game content by real client ids or none, and an invented id never reaches a tooltip, info read or client UI (a sample row answers from its own values; preview-mode, v2.129.0). **Every window and every HUD display** (bars, icons, grids and HUD text with no window chrome) drawing test or simulated data carries `LibKa0s-Widgets-1.0`'s `TestStrip`, amber for test and cyan for a simulation (`kind = "sim"`), placed by the strip's docking: in a window **directly under the title bar**, full width, above tabs, a filter bar and the body, which move down by `TEST_STRIP.HEIGHT`; on a HUD display on its top edge, outside it, flipping under its bottom edge when the top would leave the screen (preview-mode, *Where the strip sits*, v2.110.0; anti-patterns #97 and #118). While a HUD display shows its drag handle with the mode's localized marker word (`TEST`, `TEST MODE`, `SIM` or `PREVIEW`) ending its label, the handle is its marker and the strip MAY be hidden until the handle hides (v2.114.0); a locked display MAY keep its handle shown for that alone while its drag stays refused (v2.129.0). A window draws no header word for a mode while that mode's strip shows, the word or a badge returning only where the strip is hidden, a minimized window (one marker per mode on screen, preview-mode). The docking ships in `LibKa0s v1.103.0`, and a new addon vendors the library's newest tag, that one or later, so the scaffold places every strip through the docking from its first commit and never anchors one by hand (a host-placed strip is only the transitional state of an addon vendored before that tag, which #118 does not grade until its re-vendor; preview-mode, *Where the strip sits*). There is no scaffold for an in-game simulator; if the addon ever ships one, its step panel is the session's marker, shown on every start of a session (a bare `/<slash> sim`, `sim start <scenario>`, the panel's Start, the launcher entry, the checkbox; v2.120.0, anti-pattern #126) and kept on screen, every window and HUD display drawing simulated data shows the sim strip as well, it is built on `LibKa0s-Sim-1.0`, it refuses to start while the explicit test mode is on but not while an unlock-is-preview display is unlocked, where the session's data replaces the placeholder until stop (preview-mode, v2.129.0), and it has three surfaces onto one handler: the `/<slash> sim` verb, the launcher's *Sim mode* entry and a session-only *Sim mode* checkbox in Master controls next to *Test mode*, which opens the sim window as the bare verb does, stops a running session and hides the window when unticked, and reads ticked while the window is shown or a session is running (preview-mode, *The in-game simulator*; options-ui-§15; anti-pattern #112). Before every release the placeholder data and simulator scenarios are re-looked at and the answer recorded in the release run's `ANALYSIS.md` under `## Preview and simulation data` (preview-mode, *Kept current at every release*).
18a. **Launcher** (launcher): every addon ships a minimap button **and** a broker plugin, and they are **one** LibDataBroker-1.1 object registered twice — LibDBIcon-1.0 draws the button from it, a broker display draws its row from the same object, one `OnClick` serves both, and it is `LibKa0s-Launcher-1.0`'s (Launcher minor 4, `LibKa0s v1.58.0`), never yours. Name it for the addon folder. **Left-click always opens the settings panel; right-click always opens the options menu** (launcher-§2) — the client's context menu, titled with the label, listing only the toggles the addon has, in this order: **Enabled** (always; `isEnabled` + `setEnabled`), **Locked** (if it has a lock; `isLocked` + `toggleLock`), **Test mode** (if it has one; `isTestMode` + `toggleTestMode`), **Show window** (if it has a primary window, or lacking one a primary display it shows and hides with a `toggle` verb; `isWindowShown` + `toggleWindow`). Each toggle calls the **same handler** the matching slash verb or window toggle calls, so refusals, combat rules and messages stay the addon's; while disabled the library keeps *Enabled* live and grays the rest with *enable the addon first*. Write no `OnClick`, no menu and no `leftClickLabel` of your own (anti-pattern #81), and list the entries in `standards/ADDONS.md`'s Launcher menu entries column. Visibility is the Master-controls `Minimap button` row stored at LibDBIcon's own `minimap.hide`, with that same `minimap` table handed to `:Register`. The row's schema path, its CLI name, reads `global.minimap.shown`, and its `get`/`set` closures invert onto the stored key, which never gains a `shown` twin, stored or defaulted (launcher-§3). The boot defaults check skips that row and resolves `global.minimap.hide` instead, architecture-§5's one closure-backed exemption. That row is **vetoed out of both resets from the start** (`skipRestoreAll`, options-ui-§1; a global-only addon carves it out of the wholesale wipe instead), because whether the button is shown is a **per-installation display preference** like the position LibDBIcon stores beside it, and neither *Reset all settings* nor the page **Defaults** button may touch it (launcher-§3, anti-pattern #83). Storing the table globally is not the protection. The object's **`label` is the brand name in plain text, `Ka0s <Name>`** — never the TOC `## Title`, which may carry color escapes and would splatter the addon's row across a broker display, and never the folder name, which is the registration **name** LibDBIcon keys the saved position by (anti-pattern #84). The **broker object gets no enable setting at all**, deliberately. Its icon is the addon's own logo (18b). **Hovering it always shows the status tooltip, disabled or not, and `LibKa0s-Launcher-1.0` draws it** (Launcher minor 3, `LibKa0s v1.57.0`; launcher-§1): pass `isLocked` if the addon has a lock, `isTestMode` if it has a test mode, and `version`, and the library draws `<label>  v<version>`, `Enabled: Yes|No`, the states you passed, your own `onTooltipShow` lines, then the fixed click hints `Left-click: Open settings` and `Right-click: Options menu`. Your `onTooltipShow` adds only lines that are the addon's own: never a title, version, status line or click hint, and never an assignment to the object's `OnTooltipShow` (anti-pattern #89). **The Show window key binding** (launcher-§6): an addon with a *Show window* entry ships one `CLICK <Folder>Toggle<Window>:LeftButton` line in a root `Bindings.xml` (`category="BINDING_HEADER_<FOLDERUPPER>"` on every `<Binding>`, no `header`, **no `default`**; labels `Toggle <window>` with no brand, listed in `NS.BINDINGS`), naming a plain, hidden, named, non-secure button created at load in the module that owns the toggle, registered `AnyDown`, whose `OnClick` calls the `toggleWindow` handler itself; the button name is permanent, `BINDING_HEADER_<FOLDERUPPER>` is `Ka0s <Name>` and the `BINDING_NAME_` label comes through `L` by `rawset`; the README's `## Usage` names both places a key is set (Options → Keybindings → `Ka0s <Name>`, and General → Keybindings in the addon's settings), and the binding test calls `Kit.assertBindingsXml` (from `LibKa0s v1.77.0`); a press while stood down refuses exactly as the `toggle` verb does, through the one refusal helper (slash-commands-§7, anti-pattern #96). See the `Bindings.xml` snippet under Starter snippets.
18b. **The logo files** (layout-§4, toc-file-§1): `media/logos/<addon>.logo.128.tga`, **128×128, uncompressed 32-bit** (TGA type 2, 32 bpp, ~64 KB), generated from the 2000×2000 `.png` source with `Image.open(src).convert("RGBA").resize((128, 128), Image.LANCZOS).save(out, format="TGA")`. That one file is `## IconTexture`, the minimap button's icon and the broker object's icon — never a Blizzard icon path or a numeric file id (anti-pattern #82). The settings landing page's logo is a **separate, larger** file in the same folder (options-ui-§5).
19. Tests: **vendor the shared kit** — the LibKa0s repo's root-level `testkit/` → `tests/_kit/`, never `libs/`, never edited locally (testing-§1). `tests/run.lua` keeps only the load list, the lifecycle kick and the suite list; `tests/wow_mock.lua` is a **thin extender** over `_kit/mock_base.lua`. Derive the addon's file list from the **TOC** and spell out the vendored library files explicitly, in XML order (testing-§9). TDD. `lua tests/run.lua` green **and** `luacheck .` clean **before every commit**. Keep the gate fast (testing-§14): the vendored kit caches compiled chunks for you, so a new addon starts fast; if the serial run ever passes ~10s, verify `lua tests/run.lua -j auto` agrees with the serial run and then set `Kit.run{ ..., jobs = "auto" }`. Keep it bounded (testing-§15): take the kit's memory, time, depth, heap, CPU and leak bounds as vendored and raise no budget without a deviation row; suites register cases and do nothing at load, name no host path, and let every `T.load()` instance go when the case ends; scratch probes never go in `tests/`.
19a. Test-case inventory & badge (testing-§5): ship a **generated** `docs/test-cases.md` (full per-suite case enumeration + totals, produced by a `--list` mode of the runner — `lua tests/run.lua --list > docs/test-cases.md`, never hand-authored; it is the authoritative pass count) and a **static** X/Y `[tests]` README badge. Regenerate the doc and update the badge **in the same change** whenever the suite changes (a case added/removed/renamed or the count moved). No CI.
20. Docs: root ships **exactly three** docs plus `LICENSE`, and never a fourth — full `README.md`, **stub** `CLAUDE.md`, `DEPENDENCIES.md` (documentation-§7); everything else under `docs/`. Canonical `docs/` **trio** (all addons): `ARCHITECTURE.md`, `testing.md` (verify-how-to), `smoke-tests.md`. `ARCHITECTURE.md` carries **ten** mandated sections, named rather than counted: Overview, Module Map, Settings Schema, Message Bus, Slash Commands, Event Subscriptions, Taint Notes, Known Limitations, **`## Documentation map`** — the per-addon doc register, every `.md` under `docs/` in exactly one of its four tables and frozen stores named once each as directories (documentation-§3, spelled out in the definition of done below) — and **`## Documented deviations`** — the single home for a ratified deviation, rows shaped `| Rule | What differs | Why | Decided | Re-check trigger |` with Rule a `filename-§N` reference and Re-check trigger the condition that ends it. Present even when empty ("None."); a deviation not in the register is **not** ratified, and an audit reads it first rather than re-filing what it records (documentation-§3, audit-review-history). **Five** topic-detail docs are required, not optional: generated `test-cases.md` (testing-§5), `performance.md`, `perf-analysis/README.md` (performance-§8, the in-game capture store and its index), `automated-tests/README.md` and generated `automated-tests/RESULTS.md` (automated-tests); further topic-detail docs as needed. **MUST NOT** ship `docs/agent-context.md` — this pack is fetched at runtime, never stored (documentation-§3, anti-pattern #49). The **stub `CLAUDE.md`** carries, in order: the H1, the adherence line, `## Standards compliance (read first)`, the "read the docs" pointer list, the green-gate line, and — in any addon that vendors `libs/LibKa0s/` — the **LibKa0s provenance line**, exactly `Bundles [LibKa0s](https://github.com/tusharsaxena/LibKa0s) vX.Y.Z (MIT).` naming the **tag** the payload was copied from and moving in the **same commit** as the bytes. `tests/_kit/vendor_sync.lua` greps that line out of `CLAUDE.md` with `[Bb]undles %[LibKa0s%]%b() (v[%d%.]+)` — a standalone sentence and a mid-sentence phrasing both satisfy it — and since **LibKa0s v1.8.1 / testkit revision 9** there is **no fallback to `README.md`**: a line left in the README reads as no line at all and the gate fails, naming `CLAUDE.md` (documentation-§2 item 6, testing-§11). Directly under it sits the **icons line**, `LibKa0s icons: <names>.` / `none.` / `all (<chooser>).`, declaring the icons vendored under `libs/LibKa0s/media/icons/` (library-stack-§7, *The icon subset*). Beside the mandated sections the hub also carries the `Files over the 1500-line cap` census (layout-§1), written as "Nothing is over the cap today" at v0.1.0 — its heading level follows its host's nesting and its name does not vary. Media in typed `media/` subfolders. No drift; sync before every release. (documentation-§3) A citation of another repo's code — a LibKa0s member, a sibling addon's precedent — names `Repo path` plus a symbol or heading, never a bare line number, and a historical one pins the commit, `Repo@<sha>:path:line` (documentation-§6).
20d. **`DEPENDENCIES.md` at root** (documentation-§7): every piece of software needed to build, run, test or release the addon, each with the **evidence** for it (file:line, a script's import, a documented command — never a speculative entry), split **runtime / development / release-and-assets** because most readers need one group only, with copy-pasteable **WSL2 / Ubuntu** install commands that actually work and a one-line **verification** per tool. `lua5.1` is a hard version requirement (the harness uses `setfenv`); `luacheck`/`lizard` are "any recent". `pip install lizard` **fails** on Ubuntu 24.04 (PEP 668 `EXTERNALLY-MANAGED`) — use `pipx install lizard`. Refresh it in the change that adds the dependency, not at the next audit; an undocumented or drifted toolchain is anti-pattern #50.
20e. **Automated test record** (automated-tests): run the **vendored** `tests/_kit/run-automated-tests.sh` — never an addon-side copy — and commit the frozen bundle it writes to `docs/automated-tests/<YYYYMMDD-HHMMSS>/` (one file per suite plus `manifest.json`), plus the commit-pinned row it prepends to `docs/automated-tests/RESULTS.md`. **`lint` and `tests` gate; `perf` and `complexity` are recorded and never fail a run** — a threshold that fails a run teaches the collection to reach for `--no-verify`, after which the gate protects nothing and the habit remains. A missing tool is a **skip recorded with its reason**, never a pass: a green run that silently measured nothing is worse than a red one, because it is believed. `RESULTS.md` is **one** file overwritten in place — never dated, never a directory — so its git history is the trend line, and it carries the current complexity watch list with a one-line disposition for everything the tool warned on and every file in the 1000–1500 LOC band ("None." when empty). The checkpoint is **release, not commit**: a full bundle with an `ANALYSIS.md`, run for the version about to be released and committed **before** the bump (automated-tests-§6). Never gate commits on the full bundle (the green gate is `--suite lint --suite tests --no-bundle`, which writes nothing), never hand-write a number into a bundle, and never edit a bundle once written. `.gitattributes` **MUST** exist at the root and carry the **whole** policy rather than the exception alone: the pin its repo kind requires (`* text=auto eol=crlf` for an addon), both of `line-endings-§3`'s shebang carve-outs, `*.sh text eol=lf` and `*.py text eol=lf` — without which the vendored runner arrives CRLF and the kernel looks for an interpreter named `bash\r` — and the `binary` markings, all verbatim from `line-endings-§5`. A file carrying only the `*.sh` line satisfies nothing (`line-endings-§1/§2/§3/§4`, automated-tests-§2, anti-pattern #57).
20a. `README.md` is a **player-facing** document that renders on **CurseForge as well as GitHub** — so it **MUST NOT** use `<…>` angle-bracket placeholders anywhere (CurseForge strips them as HTML even inside backticks; write the argument bare, keep `[…]` for optional ones) nor percent-escapes for spaces in badge URLs, and it **MUST NOT** use numbered lists: CurseForge's description page does not render them, so every list is a `- ` bullet list, with the words carrying the order where it matters. Deliberate HTML like `<br>` is fine. It is a document — written for the person who installed the addon (what it does, how to use it, how to fix common problems), in plain language, free of internal jargon and machine-generated tells; contributor material (test harness, lint, build, internals) stays out of it, under `docs/`. It follows the **canonical section order** (documentation-§1): title (`# <Name> (<Clients>)`, no `Ka0s `: `# Combat Trail (Retail and Forever)`, `# TradeCraft (Forever)`) → badges in two lines (`[wow]`, one badge per client, Retail first → version (added with the TOC's `X-Curse-Project-ID` once the CurseForge project exists) → a `<br>` line → license → standard → `[tests]`, that exact order and these exact templates: `![Interface](https://img.shields.io/badge/<Expansion>-<X.Y.Z>-purple)` (Retail) and `![Interface](https://img.shields.io/badge/Forever-<F.G.H>-brown)` (Forever), `![CurseForge Version](https://img.shields.io/curseforge/v/<projectId>)`, `[![License](https://img.shields.io/badge/License-MIT-orange)](LICENSE)`, `[![Standard](https://img.shields.io/badge/Ka0s-WoW_Addon_Standard-yellow)](https://github.com/tusharsaxena/WowAddonStandards)`, `[![Tests](https://img.shields.io/badge/Tests-<X>%2F<Y>_passing-green)](docs/automated-tests/RESULTS.md)`; the `[wow]` and `[tests]` badges MUST be updated in lockstep with the TOC `## Interface:` and the test inventory respectively; **the license, standard and tests badges are links** (v2.151.0), written exactly as in the templates with the relative paths, and the `[wow]` and version badges are not) → description (closing on the supported-clients sentence as a paragraph of its own; no logo image, anti-pattern #79) → Screenshots → Usage (**`###` feature sub-sections, prose with short lists only for parallel items, no tables** — typically three to seven, chosen per addon and named for features in its own terms, the first-run path first and no catch-all heading; about 1250 words in all, never over 1500, and about 250 per sub-section, never over 300 (v2.141.0), and a scaffold's Usage under about 300 words may stay one block; how the display is shown, hidden, moved and locked, what test/preview mode is for, what the chrome's controls do, and the addon's core interactions; naming `/<slash> skin` in a sentence or two (it opens the skin picker, the addon shows in its preview mode while the picker is up, and *Apply* saves the choice; v2.100.0); closing on ONE line pointing at Settings → AddOns and the slash verb that prints the command list. The `Command | What it does` and `Tab \| Covers` tables were mandated here until v2.41.0 and are gone: the command list is generated from `NS.COMMANDS` for `/<slash> help`, and the settings table lives in `docs/settings-panel.md`) → How it works → FAQ → Troubleshooting → **Reporting a bug** (**MUST**; the three bullets and closing line of documentation-§1 item 9, verbatim apart from the addon's real slash, naming no destination and carrying no link) → **Issues and feature requests** (→ GitHub issues) → Version History → **optional `## Credits`, last** (there is **no** `## Testing` section — verify-how-to lives in `docs/`; the README keeps only the `[tests]` badge). **Every edit to `README.md` MUST go through a de-AI writing pass** (`/humanize` or an equivalent AI-writing audit) before it is committed — the README alone, because it is the only player-facing document in the repo; `docs/`, `CLAUDE.md`, `DEPENDENCIES.md`, commit messages and code comments are contributor surfaces and are deliberately exempt (documentation-§1, anti-pattern #77). **The README MUST NOT carry a bundled-library inventory** — no `## Libraries`, `## Bundled libraries`, `## Libraries and credits`, `## Credits and libraries` or `## Credits and bundled libraries` section, and no library list in the intro prose. Which libraries the build vendors is a contributor fact and lives in `DEPENDENCIES.md` and `docs/ARCHITECTURE.md`; the LibKa0s provenance line lives in root `CLAUDE.md` (rule 20, documentation-§2). A `## Credits` section carries **only external** credit — third-party artwork, another author's work, a font or a sound pack — never a vendored-library list. It is **MAY**, except for the LibKa0s icon sets the `LibKa0s icons:` line ships (documentation-§1 item 12): it **MUST** credit Game-icons wherever a `gi:` icon ships (the set's name, CC BY 3.0, a link to https://game-icons.net, the shipped marks' authors, and a statement that the marks were modified — rasterized, background removed, recolored) and **SHOULD** credit each MIT set that ships (Open Iconic, by Waybury; Phosphor, by Phosphor Icons), each with author, license and link. Credit names the set, never `LibKa0s`. A scaffold ships Open Iconic's `close`, `copy` and `clear`, so its README is born with `## Credits`, last, holding the line `- Icons from [Open Iconic](https://github.com/iconic/open-iconic) by Waybury, MIT license.`; with nothing external to credit and no icon set shipped, ship no such section. TOC follows the fixed field order + `#`-section file listing (toc-file-§1/toc-file-§5).
20b. **No `TODO.md`** in a released addon — backlog lives in **GitHub issues** (documentation-§4). Only an unreleased, in-development addon may keep a `docs/TODO.md`, deleted before first release.
20c. **Standards reference in project memory & context** (documentation-§6): the reference to the standard MUST appear in **three** places — TOC `X-Standard`, README standard badge, and the root `CLAUDE.md` `## Standards compliance (read first)` section. There is no fourth place; the old one was a file the standard now forbids. STOP and flag any change that would deviate; the user classifies it as an accepted deviation (recorded here) or a change to the standard itself (made upstream, then adopted).
20f. **Citations and counts that do not drift** (documentation-§5/§6): a doc citing the addon's own code names `path` plus a symbol or heading, never a bare line number, and a count of the addon's own tree is a rule, a date or a named list. The frozen stores and `docs/superpowers/` are exempt.
20g. **The quirks file for each client the addon ships on, from day one** (client-quirks-§1, forever-quirks-§1, documentation-§3), chosen by its roster **Clients** value: `Retail · Forever` is born with both files, `Retail` or `Retail (port pending)` with `docs/midnight-quirks.md` alone (and a *Not applicable* map row for `docs/forever-quirks.md`), `Forever` with `docs/forever-quirks.md` alone. `docs/midnight-quirks.md` carries the Retail catalog, client-quirks, as a vendored block between `<!-- BEGIN VENDORED: quirks catalog v<X.Y.Z> (source: WowAddonStandards) -->` and `<!-- END VENDORED -->`; `docs/forever-quirks.md` carries the Forever catalog, forever-quirks, between `<!-- BEGIN VENDORED: forever quirks catalog v<X.Y.Z> (source: WowAddonStandards) -->` and `<!-- END VENDORED -->`. Each block is copied whole and never edited, then an empty `## <Addon>-specific quirks` section. Read the block before writing any client workaround; the own section never restates it, and a finding goes in the file of the client it was measured on.
21. Audits, reviews & re-vendors: archive every audit under `docs/audits/<YYYY-MM-DD>/`, every code review under `docs/reviews/<YYYY-MM-DD>/` and every LibKa0s re-vendor under `docs/revendor/<YYYY-MM-DD>-v<tag>/`, each a numbered-prefix bundle — five artifacts for the first two, `01_DELTA.md` and `05_SUMMARY.md` always for the third with the middle three written when there is something to write (audit-review-history). A re-vendor commit owes a bundle naming its tag, or a `## Documented deviations` row saying why; a lapsed span is recorded by one consolidated span bundle, `docs/revendor/<YYYY-MM-DD>-v<A>-v<B>/`, whose `01_DELTA.md` line 1 names every tag it covers. A same-day re-run of an audit or a review writes `<YYYY-MM-DD>-2/` (then `-3/`), never into the earlier folder. Kept, not deleted; none of the three carries a `README.md`.
22. Versioning: semver. Bump TOC, code constants, README. `dev-copilot:bump-version` automates this. Bump `## Interface:` + the README Retail `[wow]` badge each patch.
23. Git: commit to the default branch on a **green** unit of work. An owner-directed or multi-repo changeset goes on `feat/<YYYY-MM-DD>-<topic>`, the same name in every repo it touches, merged `--no-ff` on the owner's go-ahead and then deleted; no other feature branches. Never push unless asked (a feature branch pushed at an owner-authorized checkpoint is the sanctioned case).
24. Standalone main window (data browser/log/tracker): non-secure `CreateFrame` (no combat gate), `UISpecialFrames` (ESC), persist pos/size in SV, scale setting, lazy tabs, no line under the tab strip (the selected tab's own underline is the only mark; MUST, v2.143.0, anti-pattern #149; the settings panel's hairlines are the library's and stay), pooled rows — and take the look from **`LibKa0s-Core-1.0`'s shared `SKIN` + `ApplySkin`** (and `MakeCloseButton`) rather than a private lookalike, so a re-skin has one touch point across the collection. Reach `ApplySkin` through Core itself; only `MakeCloseButton` is re-exported on the console instance. **Every close control the addon builds — on any window, and inside any decoration hook it hands a shared module — goes through the single `NS.MakeCloseButton` wrapper defined in `core/CoreSetup.lua`, which supplies the folder name (MUST).** A bare two-argument call to the factory silently draws the fallback glyph instead of the shared mark: no path is built, so nothing draws and nothing raises, and no gate can see it (anti-patterns #64, #65). The look it draws is normative and is **two lines, not one** — a flat 1px black outer edge with a 1px gray highlight just inside it, plus a gold title and a gray divider; assign `frame.title` / `frame.divider` and let `ApplySkin` tint them, and **never** hardcode the values. See standalone-windows, "The Ka0s window edge". **Chrome heights and the footer (MUST, v2.110.0):** the title bar is 30 px (the skin's `title.height`), the test strip `TEST_STRIP.HEIGHT` directly under it while it shows, and a footer, where the window has one, 24 px (`FOOTER.HEIGHT`), built with `LibKa0s-Widgets-1.0`'s `Footer` from `LibKa0s v1.103.0`: no fill band, a hairline `divider` along its top, left and optional right text in `text.muted`, an optional right-hand slot of catalog marks and the resize grip in its bottom-right corner. Read each height from where the library publishes it, never as a number in your constants file (standalone-windows, "Window chrome geometry" and "The footer"; anti-pattern #118). **A resizable window resizes smoothly (MUST):** while it is being sized it does cheap layout only — re-anchoring, column widths, the visible row count, scroll ranges, wrapping widths from config — coalesced to one pass per rendered frame, and never rebinds, re-sorts, redraws from data, re-reads the store or builds rows past the visible count; the full redraw and the saved-size write run once, on the grip's `OnMouseUp` after `StopMovingOrSizing()`. Build it once, as one helper every resizable window hands its layout and redraw callbacks (SHOULD), and pin it with a simulated-drag spy test plus a smoke entry (standalone-windows, "Resizing").
24a. **Frame layering** (frame-layering): strata separates roles and level orders within a role; HUD roots `MEDIUM`, set on the root; windows toplevel at `MEDIUM`/`HIGH`; modals `DIALOG`; popups `FULLSCREEN_DIALOG`, clamped, closed with their opener, no catcher; the element ladder fill < border < effect < overlay frame; every level relative; one `NS.Constants.LAYERS` table; a strata row's tooltip is `O.StrataTooltip`.
24b. **Skins** (skinning): optional for a new addon until the collection's skin rollout reaches it (open-evolutions); it **MAY** adopt from its first release. Adopting means `core/SkinSetup.lua` calls `Skin:RegisterOwner(addonName)` at file load with `get`/`set` over two per-profile values (source and skin, both `ka0s`) written through the write seam; from then on every visual element paints through `Skin:For(addonName)`, every library factory is given the owner, the General page carries `O.AppearanceTab` (the **Skin** tab, its Scope's *Ignore settings panel* defaulting to on, pinned by a suite case, skinning-§3; a host MAY append its own non-skin lines under the library's rows by wrapping the entry's `render`, never above them and never a skin control, skinning-§3, v2.129.0) immediately before Keybindings, the TOC lists `EllesmereUI` in `## OptionalDeps:`, and no color or font is typed at a call site (anti-pattern #107): a color of the addon's own with no library token is an owner token in `RegisterOwner`'s `tokens` (a namespaced name, the Ka0s Default value, a `follow` role token, optional per-skin values), and a box or button that needs other tokens names them in the primitive's `opts.tokens` (both from `LibKa0s v1.80.0`); no window keeps the client's stock art under Ka0s Default (the stock look is the WoW Default skin, and `opts.stockDefault` is retired in `LibKa0s v1.81.0`), and a library widget placed on a settings page takes its `panel` flag. From `LibKa0s v1.82.0`: the Skin tab carries the *Font outline* (`skin.outline`, *HUD text only* by default from `v1.83.0`) and *Reset font* / *Reset texture*, a skin change resets the overrides through the library's chooser, HUD text drawing the skin's face is sized through `S.HudFontSize`, every font setting is the whole composed font block with its flags defaulting to *From skin* (options-ui-§16), the `skin` verb is registered (8a), and no fixed width truncates a string that fits under Ka0s Default (skinning-§4). From `LibKa0s v1.85.0` every surface follows the skin (skinning-§9): a surface a skin can reach reads a token, a typed value carries a named cause, HUD colors and shadow sit on `<key>FromSkin` companions defaulting `true` with class and meaning colors ahead of them (skinning-§6), the panel keeps *Ignore settings panel* on by default while every element supports skins with the Scope cleared, and the kit's `test_skin_values` and `test_skin_switch` are declared by the pair and wired through `Kit.skinValues` and `Kit.skinSwitch`. An addon born on that tag has no stored profiles to migrate and owes no `Skin.FollowOnce` step. From `LibKa0s v1.108.0` (skinning-§9, *Every option default follows the skin*, owner ruling R-2) every texture, font or color option it ships defaults to the skin: the composers emit each companion unasked, its AceDB defaults set each to `true`, an opt-out is taken only on a ruling the code cites, and its `Kit.skinSwitch` surfaces declare `expect = "texture"` on every data fill or skin-art Texture. Its skin picker spec passes `preview = { mode, enter, exit, isActive, isShown }`, never a one-shot `onPreview` (skinning-§10): the mode is the first of test, unlock, window and console the addon has, enter and exit are its own write-seam handlers (the ones its `test` or `unlock` verb and launcher entry call), and the new row in `ADDONS.md` names the mode. Every dropdown or menu draws its selected entry in Ka0s Default's gold in every skin (the skin's `menu.textSel` only where the gold sits under 20 CIEDE2000 off its `menu.text`), apart from every other entry, a preset row such as `Character: Current` included and a class or quality color on the selected row replaced, never a highlight bar alone; `W.Dropdown` does it, and a menu of the addon's own reads `W.SelectedColor(owner)`, never the raw token (skinning-§4, *A selected entry reads apart*, v2.120.0, anti-pattern #127). Adopted or not, the Options stub answers `AppearanceTab` and `AppearanceRows` once the addon vendors `LibKa0s v1.78.0` or later, and `SkinVerb` from `v1.82.0`.
24c. **Tooltip placement** (standalone-windows, *Tooltip placement*; launcher-§7; v2.112.0): never on the cursor and never at a corner offset. A body element's tooltip (a row, a card, a control inside one, a HUD bar or icon) opens beside the whole window group, a docked companion panel included and a HUD's whole display, right when it fits and else left, its top level with the element, clamped on screen, falling back above the element when neither side fits, with comparison tooltips extending outward (`SetAnchorType` for the side chosen). A chrome element's (title bar, strip, tab, filter bar or toolbar and its controls, footer line or mark, resize grip, a modal's controls; every other element is body) is attached and centered **above** it (`BOTTOM` on its `TOP`, offset `0, TIP_GAP`), flipping below only when the screen has no room above, so it never opens under the pointer (v2.113.0). An entry of a menu the addon or `LibKa0s-Widgets-1.0` draws follows the body rule against the menu frame. The minimap button's opens toward the screen's center, which the launcher does from `LibKa0s v1.105.0` with the 2 px gap (LibDBIcon-1.0's own 0 px placement below that tag). The gap is 2 px (`TIP_GAP`). From `LibKa0s v1.105.0` the placers are `LibKa0s-Tooltip-1.0`'s: `Own(tip, el)`, fill, `Show()`, then `PlaceBeside(tip, el, group)` for a body element (register a window and its docked panels with `SetGroup`) or `PlaceAttached(tip, el)` for a chrome element (no side argument: it is always above). A new addon vendors the newest tag; on that tag or later it places every tooltip through them from its first commit, and on an older one a single host helper places them until the addon adopts the surface (owed at adoption, v2.113.0). Settings-canvas pages and any tooltip whose placement the client's own code decides are not reached, and the addon does not re-place them: an entry of a menu the client's menu system draws (`MenuUtil.SetTooltip`; the launcher's options menu among them) and lines added to a tooltip the client anchors (owner ruling of 2026-11-15, v2.112.1). On `LibKa0s v1.123.0`+ (v2.125.0) build a plain line tooltip with Tooltip minor 2's `ShowLines`, an attach-with-fallback with `PlaceOr`, late growth with `FollowGrowth` and an owner-only hide with `HideFor`, never a host wrapper; and write lines into a client-anchored tooltip through `LibKa0s-TooltipBlock-1.0` (`HookType`, `NewBlock`, `:AppendRows`, `:Separator`, `:LineFont`), never a hand-rolled post-call hook (library-stack-§7). On `LibKa0s v1.138.0`+ (v2.137.0, SHOULD) style those lines through TooltipBlock's line roles (`heading`, `group`, `row`, `subrow`, `rate`, `note`, `hint-key`, `hint-action`) and draw dividers with its rules, several per tooltip, never a tone and size table of the addon's own (library-stack-§7, *TooltipBlock's line roles and rules*). A settings row that lets the player pick an icon is `O.IconChooser` over `IB.Lease` (library-stack-§7, the `Options` and `IconBrowser` rows).
24d. **Title-bar controls** (standalone-windows, *Title-bar controls*; v2.113.0, `LibKa0s v1.105.0`): build every window's marks with `W.HeaderButtons(bar, { owner = addonName, extras = {...} })`, right-aligned, left to right **extras · settings · close**, one 18 px size and one 6 px pitch, the close through `MakeCloseButton` with three arguments. The settings mark opens the addon's settings through the opener the launcher registered for its folder, so each window's `owner` equals the launcher descriptor's `name`; a **companion window** (a popup, dialog, confirm or docked panel owned by one other frame, bound to its content and not a display) passes `companion = true` and carries the close alone (v2.119.0, `LibKa0s v1.112.0`), and any other window drops the gear only with `settings = false` and a `settingsOptOut` reason. Every control carries a tooltip (a mark's `tip`, the close's "Close" from `CloseTip`, a hand-placed control through `LibKa0s-Tooltip-1.0`'s `AttachTitleTip`), and every one rests in `icon.tint` and lights `text.link` under the pointer, the close `close.hot`; a state toggle keeps its state colors. An owner token over either color holds the hover at least 20 ΔE00 off the rest under every skin. Build a window's footer buttons through the library's painters (`S.Button`, an AceGUI `Button`), so each keeps its glow and hovers by the skin's tokens: a plain button's label lights `btn.hover`, and a primary button keeps its label while its fill turns `btnPrimary.hoverBg` (standalone-windows, *The footer*). Declare `settings` on the `LibKa0s icons:` line (the library's own windows draw it too). A list's section headers paint `list.header.bg` and `list.header.text` (skinning-§4), never a row or stripe wash. **Which marks** (standalone-windows, *Which marks a window owes*, v2.115.0): the addon's main display carries close, settings and a lock in its header, the lock an `extras` entry drawing `lock` / `unlock` (declare both) and calling the same seam as `/<slash> lock` and the launcher's *Locked*; every other window carries close; window controls go in the header only and a footer holds actions only; a waiver is a row in `docs/ARCHITECTURE.md` → `## Documented deviations`. On `LibKa0s v1.107.0`+ every HUD drag strip draws the settings mark (an unlock strip the addon draws itself owes it too, or a waiver row, from v2.128.0), its marks reading `?` · settings · close, the close optional from v2.125.0 (where passed, it hides or disables that display and keeps its settings), and passes no `tooltipPlace` for the strip's own tooltip, and no `onRightClick`: from `LibKa0s v1.111.0` a right-click on the strip runs the settings mark's own action, and an addon-drawn unlock strip wires its right-click to the same function (*The drag strip's marks*, v2.118.0). On `LibKa0s v1.123.0`+ a new addon builds each HUD display's anchor with `spec.place = { extent, grow, onDrop }`, so it is as wide as the display, on the side the display grows away from, and saves a drop where it was released (no snapping unless it opts in to `snap`); passes one `spec.openSettings(button)` that opens the display's page with its instance selected, for the gear and every right-click; and docks its test strip with `dock = "anchor"`, beyond the anchor (standalone-windows, *The unlock anchor*, v2.125.0). **The minimize mark** (standalone-windows, *The minimize mark*, v2.132.0; `LibKa0s v1.132.0`, the debug console's from `LibKa0s v1.133.0`): every window with a title bar, a HUD display with a permanent title band included, passes `minimize = { fold = fold }` to `W.HeaderButtons`, with one `fold = W.Fold(frame, { header, body, grip, get, set, secure })` per window whose `get` / `set` read and write a profile key, as the lock does; the size write skips while folded, so the saved size and position never change; a window with secure children passes `secure = true`; a docked window passes `minimize.shown` so the mark shows only while it floats. Companions, popups, dialogs, confirms, copy and export boxes, one-row control windows, inline attachments and title-less HUD displays carry none. Never ship a setting that hides a title bar (anti-pattern #133).
24e. **Reports go to the console** (debug-logging-§15, slash-commands-§4; v2.113.0, `LibKa0s v1.105.0`): every multi-line read-out a verb prints (a `dump`, a verb's own `… list`, diagnostics, perf) goes through `NS.DebugLog:Report(tag, title, function(out) ... end)`, which writes it ungated, reveals the console and prints one chat pointer; tables are rendered with `NS.DebugLog:Serialize(value)`, never `DevTools_Dump`. Acknowledgments, refusals, usage, help and the reserved `list` stay in chat. The DebugLog stub gains `Report` (streaming to chat, no pointer) and `Serialize`.
24f. **Sample characters** (preview-mode, *Sample characters*; v2.113.0): test-mode, sim and showcase people are `Sample…`/`Mock…` names on `Samplerealm` / `Mockrealm`, in the client's identity shape, never localized and never a real realm; every named sample person comes from `LibKa0s-Sim-1.0`, the protagonists from `Sim.Sample()` and everyone else from `Sim.SampleCrowd` (v2.120.0), and the addon keeps no name list of its own, not even as a library-absent fallback (anti-pattern #128). Invented creatures, NPCs, objects and quests are the addon's own data: plainly invented, a `Sample ` lead word being the plain mark, and they may be localized. A format preview's bare placeholder word names nobody and is not a sample person (v2.129.0). A launcher row of the addon's own, where it needs one, is an `extraEntries` row (at most two, launcher-§2), never a menu of its own.
24g. **Fading in and out** (standalone-windows, *Fading in and out*; options-ui-§24; v2.133.0, `LibKa0s v1.134.0`): register the config once in `OnInitialize`, `W.RegisterFade(addonName, function() return self.db.profile.general end)`, with `general = { fade = true, fadeIn = 0.2, fadeOut = 0.2, toolScale = 1 }` in `defaults/` (or `lib.FadeDefaults({ toolScale = true })`; `toolScale` from `LibKa0s v1.148.0`); give the General page a tab named exactly *Window* whose rows are `O.FadeRows{ base = "general", toolScale = true }`, after *Master controls* and the addon's own schema-drawn tabs and before *Skin* and *Keybindings*; show and hide every window and HUD display through `W.FadeShow(frame, addonName)` / `W.FadeHide(frame, addonName)` (or `W.FadeToggle`, `W.FadeSetShown`, `W.Fader` with `alpha` for a display with an opacity setting), never a bare `Show` on a routed frame and never a hand-rolled fade; read every toggle's open state through `W.FadeShown(frame)`; never route rows, icons or bars inside a display. A secure frame fades in only. Suites run fades instantly from kit revision 76. Where a titled window folds through `W.Fold` and the addon has a test or sim mode, pass `marker = { mode = function(host) ... end, strips = { strip } }` so the folded title bar carries the mode word, and call `fold:RefreshMarker()` when the mode changes (preview-mode, *A minimized window keeps a marker*); never a hand-built folded word.
24h. **Locking hides the grip** (standalone-windows, *Locking*; frame-layering-§2; v2.134.0, `LibKa0s v1.135.0`): build every resizable window's grip with `Core.MakeResizable(frame, { owner = addonName, isLocked = function() return self.db.profile.locked end, ... })` where the window can be locked, `isLocked` reading the one stored lock the *Lock frame* row writes; have that lock's one `onChange` handler, which the lock mark, `/<slash> lock` / `unlock` and the launcher's *Locked* entry all reach, call `Core.SyncResizeGrips(addonName)` (or `grip:Sync()` per grip); never refuse a press through `canResize` alone while the grip stays visible, and never let an expand show the grip of a locked window. A window with no lock passes no `isLocked` and keeps its grip. Carry the headless case (lock: grip hidden and a press refused; unlock: grip shown; fold and expand while locked: still hidden) and one `docs/smoke-tests.md` row per lockable resizable window.
24i. **Title bars read the bare name** (standalone-windows, *Title text*; v2.135.0, any tag): keep `BRAND = "Ka0s <Name>"` and `BRAND_SHORT = "<Name>"` side by side in `core/Constants.lua`; every window title bar the addon draws, and every `title` it hands the debug console, the perf panel, the sim panel and a copy or export window, reads `BRAND_SHORT` (a view may follow as `<Name> · <View>`, an existing sim or test word stays), while `BRAND` feeds the places the brand stays (the TOC `## Title` carries it too), the settings category and page headers, `BINDING_HEADER_<FOLDERUPPER>`, the launcher `label` and the console's `brandName`; a headless case per titled window asserts the bare name and a smoke row reads each title bar.
24j. **Frame budgets** (performance-§13; v2.136.0, `LibKa0s v1.137.0`): first open ≤ 50 ms, transition and any later frame ≤ 16 ms, a step ≤ 5 ms; step what does not fit through `LibKa0s-Stepper-1.0` behind `W.LoadingState`; a `tests/perf.lua` budget scenario per window, repaint, transition and stepped build through `tests/_kit/perf_budget.lua`, whose breach blocks the tag.
24k. **Large data loads** (performance-§14; v2.136.0, `LibKa0s v1.137.0`): ForeverDB through `ScheduleLoad` (idle after login by default, once a session, shared) and `RequestLoad` from a hover, key or tooltip; never in combat, never in the frame of a hover, key or tooltip, never by the addon's own `LoadAddOn`; builds over the data stepped; time and memory in diagnostics; a `Large data` row in `DEPENDENCIES.md`; the kit's `test_foreverdb_loads` declared in `tests/run.lua`.
24l. **Search boxes clear with the library's mark** (standalone-windows; v2.136.0, `LibKa0s v1.137.0`): every window search box is `lib.SearchBox` with its "x" mark and no clear control of the addon's own; a settings page's box passes `panel = true`.
24m. **Game icon art is cropped 0.08 through the library** (skinning-§11; v2.137.0, `LibKa0s v1.138.0`; adopted or not): an item, spell, profession or class icon, by file id or `Interface\Icons\` path, is drawn with `lib.SetIcon(tex, icon)` or `lib.CropIcon(tex)` (a class-atlas sub-rect through `coords`), edged with `S.IconBorder` (or an `S.SquareIcon` button with `crop = true`), and put in a line of text with `LibKa0s-Widgets-1.0`'s `W.IconText(icon, size)`, all at `lib.ICON_CROP` (0.08); never a `SetTexCoord` constant or `|T…:64:64:5:59…` markup of the addon's own. A larger `z` is allowed; a player's icon zoom setting defaults to at least 0.08 and draws through `lib.IconFloor(z)`. Glyphs, atlases, framed UI art (ready check, markers, coins), sprite pieces, swatches, player artwork and the addon's logo stay whole; an `S.IconBorder` edge around one passes `zoom = false`.
24n. **Settings coverage** (options-ui-§25 to §30; v2.138.0, any tag): every player-visible element and every behavior knob is covered or registered: look (color, font face, flags, shadow, texture, border, background) through a skin token or an owner token, never a per-addon row that duplicates a token's job; size, offset, anchor, scale, opacity and what each display, tooltip block, chat line or toast shows as rows; every threshold, duration, interval, count limit, trigger, filter, sound and output target a player could reasonably want different as a setting. What stays fixed (a complex window's internal geometry, a client limit, a value with no player meaning) is one row in `## Fixed by design` at the end of `docs/settings-panel.md` (Element, Where, Fixed value, Why, Re-open when, Ruled). A new addon follows §26 and §28 to §30 for every setting it adds from its first commit; #141 binds it, like any addon, from its first `docs/settings/<YYYY-MM-DD>/` bundle that covered `coverage` (§25, *Commencement*), which its first `/dev-copilot:wow-settings` run writes. Each setting is complete when it lands (label, tooltip, schema path and default in the defaults and on the row, recorded in `docs/schema.md`, `min`/`max`/`step` and the unit in the label, a harness test, a smoke row with a blank Result, live apply through the write seam or the 'Applies after a /reload.' tail, its line in the settings tree), cached on any hot path, stored in the profile unless it is genuinely per character ('Per character: each character keeps its own.') or account-wide ('Account-wide: shared by every profile.'), and placed in an *Advanced* tab or section, last among the page's own tabs, when most players never touch it (on the General page: *Master controls*, the other tabs, *Advanced*, then *Window*, *Skin* and *Keybindings*).
24o. **The panel reads as a player wants it** (options-ui-§31 to §34; v2.138.0, any tag): tabs and sections named for the player's task or the thing on screen, never a module, a file, a stored path or a catch-all (*Misc*, *Other*, *More*, *Settings*, *Options*), every row in the section its name describes, most-used first; every row's label in options-ui-§33's glossary words and its tooltip in options-ui-§32's order: the scope opening, what it changes, any side effect, 'Default: <value>.', then the 'Needs ...', Multiplied and 'Applies after a /reload.' tails; at most 12 rows a section and 6 sections a tab (soft). The review is read from the code, never from screenshots, and recorded by `/dev-copilot:wow-settings` as a dated `docs/settings/<YYYY-MM-DD>/` bundle when it is run, together with the coverage and layout parts, open until its `04_PLAN.md` reads `Status: closed` and frozen from then; the visual layout is left to in-game use and smoke rows (options-ui-§35, v2.151.0); until then the review is not yet done, which is not a deviation.
24p. **Releasing** (releasing; v2.138.0): the addon releases on its own, with its own version, tagged `<X.Y.Z>-release`; `/dev-copilot:wow-pre-release` updates, audits, repairs and tests the addon, puts what the owner must decide in one list, and runs `/dev-copilot:wow-release-checklist`, which reads releasing-§2's blockers and warnings at runtime, proposes the version (releasing-§3; the first one is the owner's to name and MAY be the collection's current number, releasing-§1, v2.148.0) and writes its record to `docs/pre-release-checklist/<YYYY-MM-DD>/`, what is still owed included, never a GitHub issue (v2.140.0); the battery's bundle, the record and the bump are three commits in that order (releasing-§4, v2.151.0); then `/dev-copilot:wow-release` asks once and, on that yes, bumps, merges and pushes, syncs the CurseForge page from the merged release README (B14 is evaluated after the bump, v2.142.0), re-runs the checklist, tags and pushes the tag; nothing is pushed or tagged that no yes named; a broken release gets a patch release, never a re-tag (releasing-§6).
24q. **Figure boxes have one look** (skinning-§12; v2.144.0; once skins are adopted): a small box showing one figure and its label (a KPI card, a stat box, a HUD figure box) is `S.Card(box)` with no `opts.tokens`, everything centered: the label first, small, in `text.muted`; the figure under it, larger, in `text.highlight`; an optional last line small, in `text.muted`, or `sem.gold` when it is money per time. A one-line chip has the muted label, then the value in `text.body`. A figure keeps a color of its own only where the color means something (gain or loss, a state). Sizes are the addon's own; a player's own color setting for a box wins, with this look as its default. List panels, whole panes, callouts, badges, buttons, item cards and text cards are not figure boxes. Reference: Loot History's `modules/FarmHud.lua` (`box()`, `chip()`, `HUD:PaintNumbers`).
24r. **Typed text is saved on Enter or Save** (standalone-windows; options-ui-§36; v2.154.0, `LibKa0s v1.151.0`): every one-line box whose text is stored is `W.SaveBox` in a window or HUD display, bound on every paint with `W.SaveBoxBind(box, key, stored)`; a settings row with `dialogControl = "EditBox"` gets it from the library, and an AceGUI EditBox made by hand calls `O.SaveBox(widget, opts)` with an `onSave`, again on each refresh. Call `O.DropSaveDrafts()` when the profile is changed, copied or reset, and set `draftKey` on a text row whose path does not name what it edits. Leaving, closing or refreshing never stores and never wipes. An add box is `add = true` with no Add button beside it. Search, filter, copy and export boxes, a dialog, form or draft editor with its own save button, and a slider's number box are exempt.

## Forbidden patterns

- `_G[addonName] = {}` (use private NS).
- AceLocale strict mode.
- **Hand-rolling anything a `LibKa0s` module already provides** (anti-pattern #47) — a private debug console (window, buffer, formatters, scroll sync, copy box), a private options toolkit (shell, widget makers, flow engine, header, scrollbar patch), a private slash dispatcher/help renderer/value parser, a private chat printer or secret-safe stringifier, or a hand-written `tests/` framework. Each of these *was* per-addon code here, which is how the collection learned the rule: one formatter existed seven times over, subtly differently, and a fix landed in one of them with nothing going red to say so. Consuming is a descriptor plus a degradation stub.
- **A steady-state repeating path that logs every pass** (anti-pattern #91) — a ticker, `OnUpdate` or combat-rate event writing the same summary each pass and leaning on the console's `(xN)` folding; log on change of the summary, or once per stated interval with a count.
- **A diagnostics dump under any other name, or built by hand** (anti-pattern #90) — a `diag`, `dump` or `dx` verb, word or alias that runs the report, a report written through the gated sink, a `Clear()` before it, a report refused while disabled, a host `SetEnabled` wrapped around the run, or a host-written line buffer, `pcall` wrapper and marker set in place of `RunDiagnostics`.
- **Forking the vendored copy** — editing anything under `libs/LibKa0s/` or `tests/_kit/`, even a plainly correct one-liner. Fix it upstream and re-vendor; the next re-vendor reverts a local patch silently, leaving a regression with no cause in this repo's history.
- **Partial or per-module re-vendoring** of `LibKa0s` (anti-pattern #48) — copying `Perf.lua` without `Core.lua`, or a shell file without its attach file — or naming the module files individually in the TOC instead of the single `libs\LibKa0s\LibKa0s.xml`. Copy the ship folder whole.
- Copying a library `LAYOUT` constant, formatter, color code or parser into the addon (including into a degradation stub) — a host copy is the copy that goes stale.
- AceConfigDialog for non-Profiles content.
- Raw `SLASH_*` registration.
- `if cmd == "x" then elseif ...` slash dispatchers.
- Named-field entries in `NS.COMMANDS` — the library reads positional triples, so named fields make every verb unknown and the help block empty.
- Letting a library register a slash command, or own `NS.COMMANDS`.
- Vendoring the test kit to `libs/` (it must not ship) or editing it in place.
- `.pkgmeta` `externals:` for libraries (Ka0s vendors and commits all libs).
- Forking Ace libs.
- Classic support, per-flavor TOC files, `_Classic` / `_Forever` data-file suffix splits, `enable-toc-creation` fan-out (one unsuffixed TOC, Retail and Forever only; #15).
- `if WOW_PROJECT_ID ==` game-flavor branching in feature code, and any `WOW_PROJECT_*` read outside `LibKa0s-Compat-1.0` and the compat-family file carrying its library-absent stub (clients-§3; ask `NS.Compat.IsForever()` / `IsRetail()` / `ClientKey()`; #9, #117). Client detection by interface number (#113), `== WOW_PROJECT_MAINLINE` as "modern" (#114), a per-client feature registered and then hidden (#115), a seed list filtered rather than split per client (#116).
- Direct calls to deprecated APIs (route through Compat).
- `:Hide()` on Blizzard frames you replace (reparent to hidden parent).
- Replacing `_G.AddMessage`.
- Hard `## Dependencies:` (use OptionalDeps + soft fallback).
- Hard-depending on an addon suite or standalone addon (ElvUI/EllesmereUI/DBM/WeakAuras/…), or reading its media/API/frames/SavedVariables — the addon is fully self-contained and works identically standalone; suite integration is optional, presence-guarded (`C_AddOns.IsAddOnLoaded`), `OptionalDeps`-listed, and degrades gracefully (library-stack-§6). Vendored **libraries** are unaffected — a library is not a suite.
- `X-License: All Rights Reserved`.
- Files >1500 LOC — authored `.lua` anywhere in the repo, test files included.
- Multiple senders per bus message.
- Debug output to the chat frame when the addon has a main window (use the on-screen console).
- Deferring settings-**category** registration until first `/config`/panel-open (register eagerly at load), or wrapping the `CreateOptionsPanel` call in a host-side combat park (the library parks and replays it once, options-ui-§5).
- Cross-module direct table access.
- User-supplied Lua execution.
- Committing with red `lua tests/run.lua` or non-clean `luacheck .`; a logic change with no covering test.
- Loose files directly in `media/` (use typed subfolders).
- Full agent brief in the root `CLAUDE.md` (root is a stub; there is no in-repo brief — `docs/ARCHITECTURE.md` and `docs/testing.md` carry the durable context).
- A fourth doc at root, or a missing one: root is `README.md` + `CLAUDE.md` + `DEPENDENCIES.md` + `LICENSE` (documentation-§7).
- `pip install <tool>` as an install instruction (fails on Ubuntu 24.04's PEP 668 marker — use `pipx`), or any dependency listed without the evidence for it (anti-pattern #50).
- A dated `docs/complexity/<date>.md` pile, a locally tuned `lizard` invocation, a hand-edited complexity report, or a regenerated one with no watch-list disposition for what newly crossed a threshold (anti-pattern #51).
- Raw `lizard -l lua ...` quoted as a gate or believed as a measurement, a local hazard scanner in place of the kit's `test_lizard_sighted`, or a run with `blindFiles` above 0, or a crashed run, read as a pass (anti-pattern #92, automated-tests-§3).
- Gating **commits** on the complexity report — that checkpoint is lint + the harness only (performance-§10, testing-§4). The **release** is a different gate: all four suites plus zero functions above CCN 15, evaluated by the release command (for an addon, the pre-release run) from the run's manifest before the version is edited, with a `skip` counting as NOT EVALUATED rather than a pass (automated-tests-§3).
- Implementing the release gate by editing the vendored runner's exit code — the same script is the commit gate, so the threshold would fire on every commit (automated-tests-§3).
- Bumping a version or cutting a tag on a run where a gate failed or a suite went unmeasured.
- A complexity watch list where every entry reads **"accepted"** — a disposition has a shelf life; carried across three consecutive release runs it is fixed or converted to a tracked deviation with an ID (anti-pattern #53).
- Refactoring to move a CCN number rather than to make the code readable — a body dumped into a `part2`/`doTheRest` helper so the wrapper scores well, or a dispatch table built **inside** the function it serves, which trades branches for a per-call allocation (anti-pattern #52, performance-§11).
- `t.k = stored.k or D.k` over a settings table — `or` cannot tell *unset* from *stored `false`*, `""` or an empty set, so the user's "off" comes back on. Test with `== nil` (savedvariables-§5, anti-pattern #54).
- Refactoring an untested function without first pinning its behavior in a characterization test **run against the unrefactored code** (testing-§13).
- Promoting a shape into `LibKa0s` because it is repeated rather than shared — one needing a behavior flag per consumer, or promoted on raw frequency where the shape carries almost no meaning (anti-pattern #55, library-stack-§7).
- `TODO.md` in a **released** addon (track the backlog in GitHub issues; allowed only in an unreleased, in-development addon, deleted before first release).
- Non-canonical `README.md` section order, or a TOC departing from the required field order / file-listing structure (documentation-§1, toc-file-§1/toc-file-§5).
- A numbered list in `README.md` — CurseForge's description page does not render one; use `- ` bullets and let the words carry the order (documentation-§1).
- Missing the standards reference in project memory & context: no `## Standards compliance (read first)` section in `CLAUDE.md` (documentation-§6).
- Shipping this pack in the repo as `docs/agent-context.md` or under any other name (documentation-§3, anti-pattern #49).
- A locale topic file that creates its own `NS.L`, a key defined in two files of one locale, or a locale gate that reads `enUS.lua` alone once the locale is split (localization-§6, anti-pattern #94).
- British spelling in authored English text — `colour`/`grey`/`behaviour`/`centre`/`cancelled`/`-ise`/`-isation` in a locale key or value, a player-visible string, a comment, an identifier, or docs (localization-§5, anti-pattern #46).
- Creating a feature/topic branch the owner did not direct, or one not shared by name across the repos of a multi-repo changeset (versioning-git, anti-pattern #21).
- **Layering by accident** (anti-patterns #99-#105) — a strata string or a bare level number at a call site, or no layers table (#99); text or a mark drawn as a region under its own frame's cooldown or border child (#100); edit chrome under the content it edits, or faded but still clickable (#101); a HUD at `DIALOG` or above, or a new player strata choice above `HIGH` (#102); a movable window that is not toplevel (#103); a popup behind a full-screen click catcher, unclamped, or outliving its opener (#104); an alpha-0 frame still taking the mouse, or a StaticPopup left re-strata'd (#105) (frame-layering).
- **Hard-coded chrome in an adopted addon** (anti-pattern #107) — once the addon calls `Skin:RegisterOwner`, a color, font or texture typed at a call site instead of a facade primitive or token read; an own color with no library token typed or snapped to the nearest token instead of declared as an owner token, or a color value in a primitive's `opts.tokens`; `opts.stockDefault` passed (retired in `LibKa0s v1.81.0`); a settings-page widget without its `panel` flag, or a HUD face resolved around `S.Resolve`; a skin-face HUD size bypassing `S.HudFontSize`, or a *From skin* flag resolved around the library (from `LibKa0s v1.82.0`); a library factory called without the owner; a hand-built skin picker or an addon-registered skin; an `EllesmereUIDB` read in the addon; a Blizzard shared frame restyled (skinning).
- **A surface that does not follow the skin** (anti-pattern #110) — from `LibKa0s v1.85.0`, a typed color or texture with no kit category and no allow row; a HUD color, shadow or gloss with no companion or with one defaulting off; from `LibKa0s v1.108.0`, any texture, font or color option defaulting to the addon's own value, or a composer opt-out with no ruling cited; a panel element that stays stock with the Scope cleared; `test_skin_values` or `test_skin_switch` undeclared or left as a skip, or a painted surface missing from `Kit.skinSwitch.surfaces` (skinning-§9).
- **An enter-only eye** (anti-pattern #111) — from `LibKa0s v1.85.0`, a skin picker eye that only enters the preview mode (a one-shot `onPreview`), a mode left on after the picker closes by any route, no auto-enter over a hidden main surface, a mode later in skinning-§10's order than one the addon has, or an enter or exit that goes around the write seam.
- **A sim mode with no settings checkbox** (anti-pattern #112) — an addon with a simulator whose Master controls draw no *Sim mode* checkbox next to *Test mode*, or one hand-written, drawn as a button, driven by a copy of the state rather than the `/<slash> sim` handler, stale after a session started or ended elsewhere, reading the session alone so it shows unticked while the sim window is open, or persisted (options-ui-§15).
- **A full redraw on every size change** (anti-pattern #108) — a resizable window whose `OnSizeChanged` or size tick rebinds or re-sorts its list, redraws content from data, re-reads the data store or builds rows past the visible count; a layout pass per size call rather than one per frame; the saved size written per tick (standalone-windows, "Resizing").
- **Window chrome placed or built by hand** (anti-pattern #118) — from `LibKa0s v1.103.0`, a test or sim strip anywhere but directly under the title bar (or at a HUD display's top edge), or anchored by the host; a footer not built with `Widgets.Footer`: a dark filled band, host-drawn texture and font strings, a height other than `FOOTER.HEIGHT` (24 px), text off the muted token, or a resize grip outside its corner (preview-mode, standalone-windows).
- **A tooltip on the cursor, at a corner, or over its own window** (anti-pattern #119) — a tooltip in a window, HUD display, open menu the addon or the library draws, or minimap button anchored to the cursor, a chrome control's at a corner offset (`ANCHOR_RIGHT` on a tab or a footer line), a body tooltip over the window group or beside a single HUD bar rather than the whole display, or a gap other than 2 px (standalone-windows, *Tooltip placement*).
- **A main display without close, settings and lock, or a window without close** (anti-pattern #120) — a primary window's or HUD display's header missing one of the three, a secondary window's missing the close, or a lock that drives a state of its own or does not refresh its art and tooltip with the lock; a HUD drag strip is #122, not this; a waived mark needs its Documented deviations row (standalone-windows, *Which marks a window owes*).
- **A window control in a footer** (anti-pattern #121) — a close, settings, lock, minimize or collapse control in a footer or a bottom button row; a footer holds actions on the window's content only (standalone-windows, *Which marks a window owes*).
- **A drag strip that is not help · settings · close** (anti-pattern #122) — from `LibKa0s v1.107.0`, a strip with its marks in another order or no settings mark (the close is optional from v2.125.0), a close that resets the display, marks tinted off the header's colors, or a host `tooltipPlace` moving its tooltip off its place above the strip (standalone-windows, *The drag strip's marks*).
- **An unlock strip whose right-click does not open what its gear opens** (anti-pattern #123) — from `LibKa0s v1.111.0` (and on any tag for a strip the addon draws), a strip with a settings mark that ignores a right-click, an `onRightClick` that opens another page than the gear (the addon's root while the gear opens the display's own), or a tooltip naming another right-click target (standalone-windows, *The drag strip's marks*).
- **A window title bar without its settings gear, or a companion window with one** (anti-pattern #124) — from `LibKa0s v1.112.0`, a non-companion window with no gear and no waiver row, or a companion (an export modal, a compare or timeline of the owner's selection, a docked side panel, a dialog) that builds the gear (standalone-windows, *Title-bar controls*).
- **A class-color companion that skips the skin, outranks a resolved class with it, or shows no class in a preview** (anti-pattern #125) — the order is class, then the skin's color, then the swatch, and a preview of an absent unit resolves its stand-in's class (options-ui-§17).
- **A sim start that leaves the step panel hidden** (anti-pattern #126) — from `LibKa0s v1.113.0` on the Sim major (and on any tag for a simulator the addon runs itself), a `/<slash> sim start <scenario>`, a panel Start, a launcher or checkbox start or a host's own start call that plays with the panel hidden, or a host that hides it after the start (preview-mode, *The in-game simulator*).
- **A selected dropdown entry that reads like the rest** (anti-pattern #127) — a menu whose current entry, a preset row included, draws its neighbors' text color, keeps a class or quality color in place of the selected color, paints the skin's accent rather than Ka0s Default's gold (the selected color in every skin), reads the raw `menu.textSel` token where `W.SelectedColor(owner)` answers the selected color, or is marked by a highlight bar alone (skinning-§4, *A selected entry reads apart*).
- **An addon's own sample-name list** (anti-pattern #128) — from `LibKa0s v1.113.0`, a named sample person the addon types itself, a crowd pool or a copy of the library's five included, instead of `Sim.Sample` and `Sim.SampleCrowd` (preview-mode, *Sample characters*, rule 6).
- **A GPL data addon's rows in an MIT repo** (anti-pattern #129) — ForeverDB's data vendored, pasted into a seed list, copied into a fixture or kept as raw rows in a seed bundle; fixtures invent values in its shape (ids 900000 and up), and bundles keep the tag, the sha256s and per-id verdicts (clients-§10, clients-§11).
- **A frame over its budget, or a window with no budget scenario** (anti-pattern #137) — from `LibKa0s v1.137.0`, a first open over 50 ms, a transition or later frame over 16 ms, a step over 5 ms, a build that does not fit run in one frame, a waiting view drawn empty or with its own "Loading..." note, budgets restated as constants, a window or transition with no `perf_budget.lua` scenario, or a wider budget with no register row (performance-§13).
- **A large load on a player's frame, in combat, or outside the shared scheduler** (anti-pattern #138) — from `LibKa0s v1.137.0`, ForeverDB loaded in a hover's, key's, tooltip's or window open's frame (a lookup included), in combat, by the addon's own `LoadAddOn`, or with no `ScheduleLoad` wish; a build over it in the load's frame; no diagnostics line, no `Large data` row, or no `test_foreverdb_loads` suite (performance-§14).
- **A window search box with no clear mark, or an addon's own clear control** (anti-pattern #139) — from `LibKa0s v1.137.0`, a window search box without `lib.SearchBox`'s mark, a separate control that only empties it, or a mark on a settings page's box (standalone-windows, *Search boxes clear with the library's mark*).
- **A stored text box that saves on its own, or does not show whether it is saved** (anti-pattern #151) — from `LibKa0s v1.151.0`, a one-line box that stores on leaving, closing, refreshing or each key, loses unsaved text or shows it on another subject, signals its state by color alone or not at all, or sits beside a separate Add button (standalone-windows, *Typed text is saved on Enter or Save, and the box shows whether it is*; options-ui-§36).
- **Game icon art drawn uncropped, or cropped by a hand-written constant** (anti-pattern #140) — from `LibKa0s v1.138.0`, an item, spell, profession or class icon drawn at `0, 1, 0, 1`, a crop the addon writes itself (a `SetTexCoord` constant, a private `ICON_ZOOM`, `5:59` markup), a crop below 0.08 or a zoom setting that draws below `lib.IconFloor`, or the crop put on a glyph, atlas, marker, sprite piece, swatch, player artwork or the logo (skinning-§11).
- **An element or knob neither covered nor registered** (anti-pattern #141) — from the addon's first coverage bundle, a `docs/settings/<YYYY-MM-DD>/` one that covered `coverage` or an older `docs/settings-coverage/<YYYY-MM-DD>/` one, with the owner's rulings applied (a new addon included: before that bundle an uncovered element is a coverage item): a color, font, texture, border or background drawn from a literal no skin token reaches and no `Kit.skinValues` row allows; a size, offset, scale, opacity or a choice of what shows typed in draw code with no row; a threshold, duration, interval, count limit, trigger, filter, sound or output target typed in code with no setting; each with no `## Fixed by design` row; or a per-addon row duplicating a skin token's job (options-ui-§25, options-ui-§27).
- **A new setting whose default changes today's game** (anti-pattern #142) — a default that draws or acts differently from the code it replaced, an "improved" default included, a skin-following look given a typed default in place of its `<key>FromSkin` companion, or a replaced stored key with no migration step (options-ui-§26).
- **A setting read uncached on a hot path** (anti-pattern #143) — read from `self.db.profile` or through the skin facade on every `OnUpdate`, combat event, tooltip fill, unit or aura event or per-row paint; a cache one write route leaves stale; a perf ceiling widened for a setting with no deviation row (options-ui-§29).
- **An incomplete setting** (anti-pattern #144) — a setting shipped without its label and tooltip, schema path and matching default recorded in `docs/schema.md`, range and units, harness test, blank-Result smoke row, live apply (or the reload tail) and its place in the settings tree; or stored per character or account-wide with no reason and no scope opening (options-ui-§28, options-ui-§30).
- **A settings tab or section named for the code, or by a catch-all** (anti-pattern #145) — a tab or subsection named after a module, file, table key or stored path, or *Misc*, *Other*, *Miscellaneous*, *Extra*, *More*, *Settings*, *Options*; a row in a section whose name does not describe it (options-ui-§31).
- **A drawn settings row with an incomplete definition** (anti-pattern #146) — no tooltip, a tooltip that does not say what the row changes or leaves out its 'Default: <value>.', parts out of options-ui-§32's order or text after the last tail, a number with no unit or an unusable range, a dependent row live while its parent is off (options-ui-§32).
- **Glossary drift** (anti-pattern #147) — a label or tooltip in a form options-ui-§33's *Not* column lists (*Alpha*, *Transparency*, *Max ...*, *Frequency*, *Toggle ...*, *Enabled*, *Border size*, *Gap*), a synonym for a concept the glossary names, or a glossary row kept in the addon's own docs (options-ui-§33).
- **A figure box with a look of its own** (anti-pattern #150) — from v2.144.0, in an addon that has adopted skins, a KPI card, stat box or chip whose `S.Card` call passes `opts.tokens`, whose figure is gold or in an accent for looks or stands over its label, or whose label is not `text.muted`; a meaning color, a player's own color and the box's size are not this (skinning-§12).
- **A line under a window's tab strip** (anti-pattern #149) — from v2.143.0, a divider, 1 px texture or frame, or border along the bottom edge of a tab strip in a window the addon draws, a strip inside a tab's body included; the settings panel's hairlines are not this (standalone-windows).
- **A window title bar that carries the brand word** (anti-pattern #136) — from v2.135.0, a title bar the addon draws, or a `title` it hands a library window (debug console, perf panel, sim panel, copy or export), reading `Ka0s <Name>` or wired to `BRAND` rather than `BRAND_SHORT`; and the reverse, the brand dropped from the TOC `## Title`, the settings headers, the key-binding header, the launcher `label` or `brandName` (standalone-windows, *Title text*).
- **A resize grip shown, or live, on a locked window** (anti-pattern #135) — from `LibKa0s v1.135.0`, a lockable window whose grip is drawn while locked, drawn but inert through `canResize` alone, still resizes while locked, or comes back on an expand while locked; a grip built without `Core.MakeResizable`'s `isLocked` on the one stored lock; a lock route that skips `grip:Sync()` / `Core.SyncResizeGrips` (standalone-windows, *Locking*).
- **A window or display that does not fade through the library, or fade settings that are not the Window tab's** (anti-pattern #134) — from `LibKa0s v1.134.0`, a window or HUD display shown or hidden other than through `W.FadeShow` / `W.FadeHide` / `W.FadeSetShown` / `W.FadeToggle` / `W.Fader`, a hand-rolled fade, a routed frame shown with a bare `Show`, a toggle reading `frame:IsShown()` on a routed frame, a display's opacity hidden from the fader, a secure frame faded out, a per-tick frame routed, or a General page with no *Window* tab of `O.FadeRows` rows registered through `W.RegisterFade` (standalone-windows, *Fading in and out*; options-ui-§24). From `LibKa0s v1.148.0`, a host that scales the library's tool windows itself instead of carrying the *Tool window scale* row deviates from the same section.
- **A titled window that does not fold through the stock mark, or a title bar the player can hide** (anti-pattern #133) — at adoption on `LibKa0s v1.133.0`, a titled window outside the carve-outs with no `spec.minimize` mark, a hand-drawn minimize or a second fold path, a folded state outside the profile, a fold that writes the folded height or moves the window, a secure window folding in combat, a docked window showing the mark; on any tag, a setting that hides a window's title bar (standalone-windows, *The minimize mark*).
- **A host-confirmed settings act that does not refuse in combat through the library** (anti-pattern #132) — from `LibKa0s v1.130.0`, a settings-page `StaticPopup` whose press or `OnAccept` does not refuse in combat, or refuses in its own words through `InCombatLockdown()`, instead of `O.RefuseInCombat` (options-ui-§2).
- **Calling a Blizzard handler that writes Blizzard state from addon code** (anti-pattern #131) — a hook body, handler or timer calling a Blizzard function such as `EquipmentFlyout_Hide` that writes Blizzard's own fields under the addon's taint, deferred or not; leave Blizzard's control to the player's click (events-frames-taint-§10).
- **A data addon loaded at login, or required** (anti-pattern #130) — ForeverDB in `## Dependencies` or `.pkgmeta`'s `required-dependencies`, loaded at file load, `OnInitialize`, `OnEnable` or login, read through its global instead of `LibKa0s-ForeverDB-1.0`, or read on Retail; or `ForeverDB_Full` loaded other than through `LoadFull()` on a view's open, out of combat, such as from a tooltip hover or any other event; the one exception is a single `PLAYER_REGEN_ENABLED` retry of a request that a view's open made in combat (clients-§11).
- **A media picker with no preview** (anti-pattern #109) — a font, bar, border, background or sound choice drawn as a plain dropdown over `LSM:List` or `LSM:HashTable` keys, directly or through `O.LSMValues`, on a settings page or in a window, instead of the library's `Ka0sMedia_*` types, or a second picker beside them: an `LSM30_*` row or a vendored SharedMediaWidgets (options-ui-§23).

---

## Definition of done (new addon ready for v0.1.0 release)

- [ ] TOC has all required fields incl. the `## Interface:` line (`<retail>, <forever>`; or one number plus that client's two load-gating lines for a Retail-only or a Forever-only addon), `X-Standard`, and `X-Curse-Project-ID` (once published on CurseForge; until then a commented placeholder-free line saying so).
- [ ] Every **load-bearing** TOC position carries a comment naming what resolves at load; conventional positions are marked too (toc-file-§5). `X-Wago-ID` / `X-WoWI-ID` are optional — only if listed on that platform.
- [ ] `.pkgmeta` present with **no** `externals:` block; all libs vendored and committed under `libs/`; the `ignore:` list names `CLAUDE.md` and `DEPENDENCIES.md`, and every root dot-entry the repo **actually has** and no entry it does not — `.claude/`, `.superpowers/` and `tools/` only once the folder exists, and an untracked, git-ignored dot-directory owes no line (packaging).
- [ ] `.luacheckrc` present; `luacheck .` reports **0 errors** **with `tests/` in scope** — only `tests/_kit/` is excluded, the harness global is declared in the `files["tests/"]` stanza rather than in top-level `read_globals`, and there is **no top-level `ignore`**: a forced receiver (`212/self`) goes in a per-file stanza (lint).
- [ ] **`libs/LibKa0s/` vendored WHOLE** from the library repo's ship folder — every module, byte-identical (`diff -r` empty outside `media/icons/`, `media/sounds/` and, from `LibKa0s v1.138.0`, the Forever data files of a `no` addon, library-stack-§7) — with `media/icons/` holding exactly the icons root `CLAUDE.md`'s `LibKa0s icons:` line declares plus their sets' attribution files (library-stack-§7, *The icon subset*), and `media/sounds/` empty or absent unless a `LibKa0s sounds:` line declares a voice pack (library-stack-§7, *The sound subset*), and TOC-listed as the single line `libs\LibKa0s\LibKa0s.xml` in the `# Libraries` block after Ace3.
- [ ] **The six setup files present**, each a descriptor plus a degradation stub and nothing more: `core/MediaSetup.lua`, `core/CoreSetup.lua`, `core/PerfSetup.lua`, `core/DebugLogSetup.lua`, `settings/Slash.lua`, `settings/OptionsSetup.lua`. No hand-rolled console, options toolkit, dispatcher, printer or harness anywhere in the addon's own source (anti-pattern #47). Each stub answers **every** member the addon actually calls. The Core stub carries `SafeRegisterEvent`, `SafeRegisterUnitEvent` and `SafeRegisterEvents` as one-rung `pcall` bodies; the Slash stub carries no library string but `DISABLED_LINE_FORMAT`, pinned with `Kit.assertLibraryConstant`; the Options stub's composers answer `{}`. The Options descriptor carries `addonName = addonName`, the folder name, so IdList help marks draw the library's art (options-ui-§1).
- [ ] `tests/_kit/` vendored from the LibKa0s repo's root-level `testkit/` (**not** under `libs/`, not edited); `tests/wow_mock.lua` is a thin extender over `mock_base.lua`; `tests/run.lua` derives the addon's file list from the TOC and lists the vendored library files explicitly in XML order (testing-§1, testing-§9).
- [ ] `tests/` harness present; `lua tests/run.lua` is **green**; behavior is covered test-first (testing). The rule-subject conformance suites are under exactly their mandated names — `tests/test_surface_parity.lua` (testing-§8), `tests/test_vendor_sync.lua` delegating to `tests/_kit/vendor_sync.lua` rather than reimplementing it (testing-§11), `tests/test_disabled.lua` (slash-commands-§7) — and **every kit suite is declared by its directory**, `{ name = "…", dir = "tests/_kit/" }`, never by bare basename beside a local file of the same name (testing-§9).
- [ ] Generated `docs/test-cases.md` inventory present and in sync (`lua tests/run.lua --list`); README carries a static X/Y `[tests]` badge (testing-§5).
- [ ] `Compat.lua` exists **if and only if** the addon makes a deprecated or version-variant client call outside `LibKa0s`'s majors (compat's applicability condition); with none, no file and a `compat-layer` *Not applicable* row citing the condition. No such call outside the compat family; any `core/Compat<Topic>.lua` names one topic, publishes into `NS.Compat`, loads directly after `Compat.lua` and is named by path in `Compat.lua`'s header, which need not list the individual `NS.Compat` members (compat). No dead fallback rung to a global no client the `## Interface` line admits provides, in a library-absent stub or in a family file's own ladder (compat). No `WOW_PROJECT_ID` flavor branching.
- [ ] `Locale.lua` exists with metatable fallback.
- [ ] **US English spelling** throughout (localization-§5) — locale keys/`enUS` values, all player-visible strings, comments, identifiers, README and `docs/`; no `colour`/`grey`/`behaviour`/`centre`/`cancelled`/`-ise` in authored text (Blizzard/library symbols, quoted external text, and any `enGB.lua` translation excepted). **A mechanical prose gate copies `localization-§5`'s published `BRITISH` and `ALLOWED` lists whole** — every entry, no additions — and a spelling the lists miss is amended upstream in the standard before it is added locally. A private subset is a coverage claim nobody outside this repo can check, and the first one written stayed green for months while `CANCELLED` shipped in chat text a player reads.
- [ ] `Database.lua` exists with `RunMigrations()` (even if no migrations yet).
- [ ] Schema has at least one row and one write seam; the slash and options descriptors both route `set`/`applyDefault` through it, so the CLI and the panel cannot drift onto different code paths.
- [ ] Any structural registry (a collection the player adds to and removes from) has **one** registry writer that the panel and the slash verbs both call, and `docs/ARCHITECTURE.md` → Settings Schema names its storage keys, that writer and the load pass; no panel or slash file appends to or removes from the stored collection itself, and a kept current-member pointer (the selected member) is written only by that writer and read as none when its member is absent (architecture-§5, anti-pattern #78).
- [ ] Any state written outside the write seam that no control sets and no row addresses — geometry only a drag or a resize determines, on the addon's own frames (never a `LibKa0s` debug or perf window's size), a remembered view, learned or recorded data, a vendored library's own writes — is named in `docs/ARCHITECTURE.md` → Settings Schema with its storage key, its one owner module and every function that writes it (a listed writer outside the owner module is compliant), and carries no register row; anything else outside the seam has a row or a register row (architecture-§5).
- [ ] Slash dispatcher built from `LibKa0s-Slash-1.0` with the addon's own ordered `NS.COMMANDS` (positional triples) passed **in**; the reserved verbs answer identically, `reset` takes a **path**, and `perf` is registered by the addon, not the library.
- [ ] AceConsole `:RegisterChatCommand` registered (primary 2–3 char verb + full-name alias); no `SLASH_*`.
- [ ] Options panel built from `LibKa0s-Options-1.0` — `NS.Helpers` **is** the instance — using `Settings.RegisterCanvasLayoutCategory`, **category registered eagerly at load** (entry always visible), **body built lazily** on first `OnShow`, and a landing page rendered by the library's `BuildLandingPage` (no host `addLogo`, no `logoSize` other than 300) whose command list is generated from `NS.COMMANDS` (options-ui-§5).
- [ ] **Nothing is drawn on, reparented onto, or scripted onto an AceGUI widget's `.frame` / `.content`** unless that widget's single `"OnRelease"` undoes it (a reparented frame is re-homed to an addon-owned park frame there, not only by the page renderer); a widget's own API (`Label:SetImage`, `Icon`, `InteractiveLabel` callbacks) is preferred (options-ui-§19, anti-pattern #93).
- [ ] **Every settings page draws a tab strip** — one tab per `group`, including a one-section page; the untabbed form is for a page the host does not render through the flow engine, which today means **both** the AceConfig-drawn **Profiles** sub-page and the **landing page** (the library's `BuildLandingPage`, handed in as `buildMain`, options-ui-§5), and no renderer falls back to it on a tab count (options-ui-§13). **Every row carries a `group`.** A wrapped strip's row pitch and reserved band come from **one** measurement taken from a state no click can change, so the strip's height and the content panel do not move when the selection does. **Which suite pins that depends on who draws the strip:** a strip the library draws (`O.TabStrip`, `O.RenderTabbedSchema`) — which is every strip a new addon renders — is pinned by the library's suite, and this addon's suite **MUST NOT** duplicate the case (options-ui-§13, testing-§8); only a strip the host draws itself owes its own case asserting identical geometry for every selectable tab, against a harness that answers a **different** height for the selected-state art. A page folding one instance's sub-pages under a **nav rail** keeps the strip beside it and draws no secondary strip; the rail's selection and each entry's tab are never persisted (options-ui-§13).
- [ ] **At most one chrome block sits above the strip** (and above the nav rail, on a page that has one), carrying the page's instance picker and every control that applies to all of its tabs, and it is **not** wrapped in a second bounded box (options-ui-§14); a plain feature page, editing no instance, has no band, and its switch leads its first tab, `General`, unheaded (options-ui-§7, §14). The rail is not a picker.
- [ ] **The General page's first tab is exactly `Master controls`**, holding the canonical rows in canonical order and only the ones this addon has the state for; no movable frame was invented to fill the tab, per-instance scale/opacity/lock stayed on the instance's own page, every addon with a positionable display ships a test mode, switched by the session-only `Test mode` checkbox below *Lock frame* / *Debug console* rather than a button or a chat-only verb, and ended by combat — or its unlocked view already shows the placeholders and Lock frame is the switch, with no row and no `test` verb (anti-pattern #80), an addon with a simulator draws the session-only `Sim mode` checkbox next to *Test mode* (next to *Lock frame* where unlocking is the preview) on the launcher's own `isSimMode` / `toggleSim` pair (anti-pattern #112), `General visibility` is the four-value dropdown, any row of the addon's own on the tab is addon-wide and came through the composer's `extra` slot after the set, and adopting the name moved a `group`, never a stored path (options-ui-§15). **Where a *show only in combat* boolean was replaced by that dropdown, the stored value changed type**, so the same change added the runner step and raised `NS.SCHEMA_VERSION` (the defaults value stays `0`), with the step `true` → `inCombat`, `false` → `always` (savedvariables) — a new addon that declares the dropdown from the start owes nothing here, and that is the reason to declare it from the start.
- [ ] **One launcher object, registered twice** — a single LibDataBroker-1.1 `launcher` object named for the addon folder, registered with LibDBIcon-1.0, with **one** library-owned `OnClick`: left-click opens the settings panel and right-click opens the options menu, whose entries (Enabled, then Locked / Test mode / Show window where the addon has them) each call the addon's own handler and are recorded in `standards/ADDONS.md` (launcher-§2). No host click handler, no host menu, no broker enable setting, and no `minimap.show` or `minimap.shown` key beside LibDBIcon's `hide` (anti-pattern #81); the visibility row is declared at `global.minimap.shown`, its closures inverting onto `minimap.hide` (launcher-§3). Its `label` is **`Ka0s <Name>`** in plain text — not the TOC `## Title`, not the folder name (anti-pattern #84) — and **neither *Reset all settings* nor the page Defaults button reaches `minimap.hide`**, which is vetoed out of both (anti-pattern #83). Hovering it shows the library-drawn status tooltip, disabled or not, with the states the addon has passed in the descriptor and no title, status line or click hint drawn by the host (launcher-§1, anti-pattern #89).
- [ ] Show window key binding (launcher-§6) if the addon has a primary window — a root `Bindings.xml` `CLICK` line with no `default`, with `category="BINDING_HEADER_<FOLDERUPPER>"` and no `header`, the labels in `NS.BINDINGS`, and `Kit.assertBindingsXml` in the suite, on a plain hidden named button whose `OnClick` calls the `toggleWindow` handler and refuses as the `toggle` verb does while stood down (anti-pattern #96).
- [ ] **The General page's last tab is `Keybindings`** if the addon ships launcher-§6 bindings, drawn by `O.KeybindingsTab({ bindings = NS.BINDINGS })`: one key button and Clear per action, a second key shown as *+1*, labeled by `GetBindingName`, keys saved to the set in force and never in a profile, refused in combat, untouched by Defaults and *Reset all settings*, and the Defaults tooltip ending with `O.KEYBINDS_UNCHANGED`; the suite pins the strip's last tab, the rows against `NS.BINDINGS`, the labels and one key bound through `Kit.keybindThroughTab` (options-ui-§20, anti-pattern #98).
- [ ] **The General page has a `Window` tab** of the `O.FadeRows{ base = ..., toolScale = true }` rows (*Fade windows and displays*, *Fade-in duration (s)*, *Fade-out duration (s)*, *Tool window scale*; on, 0.2, 0.2, 1; the last from `LibKa0s v1.148.0`), stored per profile and registered with `W.RegisterFade(addonName, ...)`; every window and HUD display shows and hides through the library's fader, and every toggle reads `W.FadeShown` (options-ui-§24; standalone-windows, *Fading in and out*).
- [ ] **The settings words follow options-ui-§21**, no composed Master controls row is rewritten (options-ui-§15), and the General Defaults tooltip is `O.ResetAllTooltip(...)` (options-ui-§12).
- [ ] **Frame layering (frame-layering)** — `NS.Constants.LAYERS` present and read by every strata/level call (or none, frameless, pinned by a static test); windows toplevel; no strata literal at a call site.
- [ ] **Window chrome from the library (standalone-windows, "Window chrome geometry" and "The footer"; preview-mode, "Where the strip sits")** — every window drawing test or simulated data shows `TestStrip` directly under its title bar (a HUD display at its top edge, outside it), placed by the strip's docking, with no header mode word while it shows; every window footer is `Widgets.Footer`, 24 px; neither is hand-built once the addon vendors `LibKa0s v1.103.0` (anti-pattern #118).
- [ ] **Tooltip placement (standalone-windows, "Tooltip placement"; launcher-§7)** — no `ANCHOR_CURSOR`, `ANCHOR_CURSOR_RIGHT` or cursor-following tooltip anywhere in the addon's windows, HUD or menus; every body tooltip beside the whole window group, top level with its element; every chrome tooltip attached and centered above its control, below only without room above; 2 px gaps; the library's `LibKa0s-Tooltip-1.0` placers on `LibKa0s v1.105.0`+ (one host helper on an older tag); a `docs/smoke-tests.md` line hovering a row, a tab, a filter-bar control and a footer line near each screen edge.
- [ ] **Smooth resizing (standalone-windows, "Resizing")** — every resizable window goes through one shared resize helper: cheap layout only while sizing, coalesced to one pass per frame, the full redraw and the size write once at the end; a headless simulated-drag case asserts by spy that the redraw ran once, and `docs/smoke-tests.md` carries the grip drag.
- [ ] **Locking hides the grip (standalone-windows, "Locking")** — every lockable resizable window passes `isLocked` (the one stored lock) to `Core.MakeResizable`; its grip is hidden while locked or folded and never shown inert; every lock route (lock mark, *Lock frame*, `lock` / `unlock`, launcher *Locked*) re-syncs it through one handler; a headless case pins lock, unlock and fold-while-locked, and `docs/smoke-tests.md` carries one row per such window (anti-pattern #135).
- [ ] **Title bars read the bare name (standalone-windows, "Title text")** — every window title bar, and every `title` handed to the debug console, perf panel, sim panel and copy or export windows, reads `<Name>` (or `<Name> · <View>`, or the name with its existing sim or test word) from `BRAND_SHORT`, never `Ka0s <Name>`; `BRAND` stays in the TOC `## Title`, settings headers, key-binding header, launcher `label` and `brandName`; a headless case per titled window and a smoke row.
- [ ] **Skins (skinning)** — not required before the collection's skin rollout reaches the addon. The Options stub answers `AppearanceTab` and `AppearanceRows` (on `LibKa0s v1.78.0` or later). If the addon adopts: `core/SkinSetup.lua` registers the folder name at file load, the Skin tab sits immediately before Keybindings with its Scope's *Ignore settings panel* on by default and a suite case asserting that default (skinning-§3), the choice is two per-profile values written through the write seam, `EllesmereUI` is in `## OptionalDeps:`, and no color or font is typed at a call site; on `LibKa0s v1.82.0` or later the Options stub answers `SkinVerb`, the `skin` verb is registered after `config`, and the profile defaults `skin.outline` to `hud` (`all` before `LibKa0s v1.83.0`); on `LibKa0s v1.85.0` or later every surface follows the skin, HUD colors included, `test_skin_values` and `test_skin_switch` are wired with no typed value left uncaused, and the painted surfaces are declared in `Kit.skinSwitch.surfaces` (skinning-§9); and the skin picker spec passes `spec.preview` in the mode `ADDONS.md` records, its enter and exit the addon's own write-seam handlers, so the picker enters the mode over a hidden main surface, the eye toggles it and every close puts it back (skinning-§10); and every dropdown or menu draws its selected entry in `menu.textSel`, apart from the rest in every skin, a preset row included, replacing a class or quality color on that row (skinning-§4, *A selected entry reads apart*).
- [ ] **`media/logos/<addon>.logo.128.tga` exists, is 128×128 and is uncompressed 32-bit**, `## IconTexture` points at it and the LDB object carries the same path — not a Blizzard icon, not a file id, not an RLE TGA (layout-§4, toc-file-§1, anti-pattern #82).
- [ ] **`/<slash> enable` and `/<slash> disable` exist** as aliases writing the *Enable* row's stored path through the single write seam, holding no state of their own (slash-commands-§2).
- [ ] **Disabled means the addon is not running** (slash-commands-§7) — frames hidden, every event, message and bucket registration, and every callback registration on a registry that offers an unregister (`EventRegistry:RegisterCallback`, a `CallbackHandler` registry), **actually unregistered** (an early-returning handler does **not** satisfy this: the addon stopped reacting, not watching, and still pays the dispatch), a registration the API cannot undo (`hooksecurefunc`, `TooltipDataProcessor.AddTooltipPostCall`) gating its body on the latch and doing nothing while stood down, every timer, ticker and `OnUpdate` canceled — so a feature-path retry that can fire after a stand-down is a cancelable `C_Timer.NewTimer` or AceTimer handle, never `C_Timer.After` (a settings-surface timer that only completes the player's own drag or layout pass is panel body) — no SavedVariables write from any game event, and all of it through the **same latch the perf harness's suspend takes a hold on** — never a second teardown path. The chat command, `NS.COMMANDS`, the dispatcher, the settings-category registration, AceDB's profile callbacks and a latch's own re-evaluation callbacks are **setup** and stay up in either state. **Every verb keeps answering while disabled** (slash-commands-§2): every reserved verb on the live list — `help`, `config`, `version`, `enable`, `disable`, `debug`, `diagnostics`, `perf` — the bare `/<slash>`, which opens the panel, and the whole schema CLI (`get`, `set`, `list`, `reset`, `resetall`). Only a **feature** verb SHOULD refuse, printing **one** tagged line — `<tag> <Ka0s Name> is disabled — enable it with |cFFFFFF00/<slash> enable|r` — and doing nothing else. Under the `perf` hold alone the line is `<tag> Not available during a performance capture.` instead, chosen by one helper that reads `IsHeld("disabled")` first (slash-commands-§7, *Which refusal, by hold*). The launcher's left-click still opens the panel; its right-click menu keeps *Enabled* live and grays every other entry, and **MUST NOT** write except through *Enabled*. Vendor LibKa0s **v1.42.0** or later — `LibKa0s-Lifecycle-1.0` ships from v1.40.0, and v1.42.0's Slash minor 14 is the first dispatcher that answers the restored surface exactly. Ship `tests/test_disabled.lua` (slash-commands-§7, *The conformance test every addon ships*), all ten steps, with step 6 asserting `__fireUnconditional`'s returned count is at least 1 for every event it fires, so a fire that reached no handler fails rather than passes.
- [ ] **Only if the addon sends chat as the player (events-frames-taint-§11)** — one Compat seam resolving `C_ChatInfo.SendChatMessage` and called inside `pcall`; sends only on a player's act (an opt-in automatic send is not one: it waits for a click); no `SAY`, `YELL` or `CHANNEL` from a timer; a message over 255 bytes refused, never truncated; the chat lockdown and restriction state answered out loud; no message built from a value that can be secret while it can be; printed instead of sent under test mode and the simulator; the conformance cases in the headless suite. A secure-macro sender says so in a comment.
- [ ] **Font, border and bar groups are composed, contiguous and in canonical order**, with a border thickness slider and a bar opacity slider present rather than left as literals in the render path, extras appended after the block, and a `subgroup` heading per group on any tab that mixes them (options-ui-§16, options-ui-§7); every font setting is the whole block with its flags defaulting to *From skin*, and groups a selector does not pick are hidden through `shownWhen` (options-ui-§22, with a note naming the selector's location when it is on another tab or page); every media picker previews its entries (options-ui-§23).
- [ ] **Every color row has its class-color companion** beside it (default off), with `classColorSource` declared on the color row (the companion need not), resolved through **one** helper that keeps the swatch's alpha, puts a resolved class ahead of the skin's color and an unresolvable class through to the skin's color, else the stored swatch, shows the stand-in's class in a preview, and leaves the swatch enabled under both modes — no `disabledIf` on a color row that holds while it is still read, a row wholly unread while its feature is off being the only dimmed color row (options-ui-§17).
- [ ] **Anything a player orders is the shared drag-to-reorder list** — no up/down arrows, no position field; the handle and the row box come from the library and the row's contents from the addon, rows are a uniform height, no drag crosses a fixed section boundary, and the controller is canceled at the top of the render (options-ui-§18).
- [ ] The header **Defaults button** is created in the first `OnShow` (not at registration), via the library's `EnsureDefaultsButton` called at the **top of every `OnShow`**, with its callback parked on the panel (`panel.defaultsOnClick`) — options-ui-§5, anti-pattern #42. A page whose Defaults reaches a player-curated list parks a confirmed `StaticPopup` as `defaultsOnClick` instead of resetting on the click (options-ui-§13), and every settings-page confirmation refuses in combat on its press and at the top of its `OnAccept`: `if O.RefuseInCombat("<kind>", "<subject>") then return end` (options-ui-§2, anti-pattern #132).
- [ ] The options setup file's fallback is **load-completing** (the load-completing exception, options-ui-§1) and its member set was determined by **measurement** — deleting one and re-running the library-absent load — with both the member set and the resulting schema row count pinned by cases.
- [ ] Combat-lockdown: secure writes defer on `PLAYER_REGEN_ENABLED`; options-panel open **refuses** under lockdown (gray notice, no defer — options-ui-§2); no addon code closes or hides `SettingsPanel` in combat, and no host-side page-level lock (cover, tab guard, render refusal, close) sits beside the library's; a frame-rebuilding setter still gates itself (options-ui-§2/§13, anti-pattern #88).
- [ ] **Shared media wired (library-stack-§8)** — `core/MediaSetup.lua` publishes `NS.Icon` / `NS.MediaFont` from `LibKa0s-Media-1.0`, passing the addon's own **folder name**, and makes the one `Media.RegisterLSM(addonName)` call at file load. It loads **before** `core/Constants.lua`, whose `FONT_MONO` reads the seam and falls back to a **real client font** rather than `nil` or a dead path. The addon's own `media/` holds only what no other addon could use — the logo, the screenshots — and **no copy of any icon, face or bar texture the payload already ships** (layout-§3, anti-pattern #63). Every mark the addon draws comes from the catalog: window close controls through the **one** `NS.MakeCloseButton` wrapper in `core/CoreSetup.lua` (never a bare two-argument call anywhere, decoration hooks included — `grep -rn 'MakeCloseButton(' --include='*.lua' | grep -v '/libs/'` returns the wrapper and its callers and nothing else), title-bar strips, modals and their copy windows, and action buttons where the mark sits **beside** the label. A mark the catalog lacks is added **upstream**, never locally.
- [ ] **Debug console wired (debug-logging)** — `core/DebugLogSetup.lua` builds `NS.DebugLog` from a descriptor (`name`, `title`, `font`, `isEnabled`/`setEnabled` over the addon's **own** flag, `initSummary`, call-time `print`/`safeToString` forwarders) and publishes `NS.Debug` bare; the monospace face comes from `libs/LibKa0s/media/fonts/` through `NS.MediaFont` and is LSM-registered by `Media.RegisterLSM` (**never** a second copy under the addon's own `media/fonts/`, anti-pattern #63); the descriptor passes **`addonName`**, so the console's close, copy and clear draw the shared marks; enabled-state is **session-only** and never in SV, decoupled from window visibility; `/<slash> debug` toggles the window and `on|off` route through the single `SetEnabled` seam; the Slash, Options, Launcher and Lifecycle descriptors each pass `debug` onto the gated sink (and the Launcher's `debugAtEnable` onto `NS.DebugAtEnable`), and no host line repeats a refusal or edge the library writes (debug-logging-§4). **The window, the formatters, the buffer, the scrollbar and the counter are NOT in the addon's source** — an audit must not ask for them. (No-window addons MAY use chat.)
- [ ] **Diagnostics dump shipped (debug-logging-§14)** — the `diagnostics` row in `NS.COMMANDS` and `debug diagnostics` tested **first** in the `debug` handler, both reaching `NS.DebugLog:RunDiagnostics()`; no `diag`, `dump` or other alias anywhere; the descriptor passes `brandName` and a call-time `diagnostics` returning the sections from `modules/Diagnostics.lua`; no host `SetEnabled` around the run, which turns logging on for the session itself (the descriptor sets `diagnosticsEnablesLogging = false` only as a stated opt-out); the stub's `RunDiagnostics` prints the library-absent line and writes nothing; the kit's `test_diagnostics_contract` suite declared by its directory and green; `docs/debug.md` documents both forms, append semantics, that the run turns logging on, the section list, the caps and what the report does not read or call; LibKa0s **v1.60.0** or later vendored.
- [ ] Debug **coverage** (debug-logging-§8–§10): the main functional flows traced as one gated line each including the not-recorded decisions, plus the diagnosis checklist the addon has (state edges, deferred work and its flush, refusals naming the guard, dependencies once at enable, caught errors once each), repeating paths coalesced to one summary line per pass with the string-building behind the gate and silent in a steady state (the console's `DebugChanged` / `DebugOnce`, not a hand-rolled memo; a state line at enable through `DebugAtEnable`), and every settings change logged once at the write seam, per row in a batch and as one line carrying the row count for a bulk copy or reset.
- [ ] **Performance harness wired (performance)** — `core/PerfSetup.lua` builds `NS.Perf` from a descriptor and degrades to a working stub when the lib is absent; TOC lists `PerfSetup.lua` before its consumers; hot paths use the gated bracket idiom (performance-§2); declared buckets with `within` nesting (performance-§3); `perf` verb in `NS.COMMANDS` (performance-§4); `<Addon>PerfDB` declared in the TOC and `.luacheckrc`; `suspend`/`resume` make the addon inert without a reload, with visibility refused **at the source** (performance-§6).
- [ ] Integration suite covers the addon-side wiring of **every** adopted module — descriptors well-formed, **every declared perf bucket actually reached** by a real bracket, suspend genuinely inert, and each lib-absent path exercised by loading the addon **without** the lib rather than by hand-stubbing (testing-§8). No duplicate of the library's own cases (they live in the `LibKa0s` repo), and every negative assertion proven falsifiable by mutation (testing-§12).
- [ ] `tests/perf.lua` offline runner present, **outside** the green gate, asserting only deterministic quantities and shipping a zero-overhead scenario as evidence that instrumentation is free when capture is off (performance-§9). Its scenarios are **not** counted in `docs/test-cases.md` or the `[tests]` badge.
- [ ] **Frame budgets measured (performance-§13)** — `tests/perf.lua` loads `tests/_kit/perf_budget.lua` and carries a budget scenario for each window's first open, a repaint, each transition and each stepped build, with deterministic ceilings and `B:finish()`; it exits 0. Each window's open and transitions are bracketed with `D:OpenTimer`, the diagnostics list `{ "timing", D.TimingSection }`, and `docs/smoke-tests.md` has a row per window reading its `[TIMING]` line, Result blank. An addon with no window says so in `docs/performance.md`.
- [ ] **Large loads at a safe moment (performance-§14)** — `DEPENDENCIES.md` carries `Large data: none` or a row per large dependency; a ForeverDB reader calls `ScheduleLoad` at `OnEnable`, asks `RequestLoad` from hovers, keys and tooltips, and builds over the data in steps; `{ name = "test_foreverdb_loads", dir = "tests/_kit/" }` is in `tests/run.lua`.
- [ ] **No line under a window's tabs (standalone-windows)** — nothing drawn along the bottom edge of any tab strip in the addon's own windows; the selected tab's underline is the only mark; a headless case fails while a divider hangs from the strip, and `docs/smoke-tests.md` carries a row (anti-pattern #149).
- [ ] **Search boxes (standalone-windows)** — every window search box is `lib.SearchBox` with its clear mark and no clear control of the addon's own; settings-page boxes pass `panel = true`.
- [ ] **Save boxes (standalone-windows, options-ui-§36, anti-pattern #151)** — every box whose text is stored is `W.SaveBox`, a library `EditBox` row or an `O.SaveBox`; headless cases prove that leaving, hiding and repainting neither store nor wipe, that Enter and the button store, that Escape reverts, that a draft stays with its subject and that a profile change, copy and reset drop it; a smoke row with a blank Result.
- [ ] **Game icon art cropped through the library (skinning-§11, anti-pattern #140)** — every item, spell, profession or class icon drawn through `lib.SetIcon`, `lib.CropIcon`, `S.IconBorder`, `S.SquareIcon{ crop = true }` or Widgets' `W.IconText` at `lib.ICON_CROP` (0.08) or a larger `z`; no `SetTexCoord` constant or `|T` crop of the addon's own on icon art; any icon zoom setting defaulting to 0.08 or more and drawn through `lib.IconFloor`; glyphs, atlases and the logo whole.
- [ ] **Figure boxes have one look (skinning-§12, anti-pattern #150)** — once skins are adopted, every figure box is `S.Card` with no `opts.tokens`, the label first in `text.muted`, the figure under it in `text.highlight` or a named meaning color; a headless case pins it, and `docs/smoke-tests.md` carries a row.
- [ ] **TooltipBlock tooltips use its line roles and rules (library-stack-§7, SHOULD)** — where the addon writes lines into a client-anchored tooltip, they take the block's roles and its rules, not a tone and size table of the addon's own, and the block opens with the shared header, `block:Header` (`LibKa0s v1.146.0`), and closes with its key hint, if it has one, through `block:Hint`, the small gap under the one and over the other (`LibKa0s v1.147.0`).
- [ ] **Settings coverage (options-ui-§25 to §30, anti-patterns #141 to #144)** — every player-visible element and behavior knob is a skin token, a row or a setting, or a row in `## Fixed by design` at the end of `docs/settings-panel.md` with its why and re-open trigger; every setting complete (label, tooltip, schema path and default recorded in `docs/schema.md`, range and units, a harness test, a blank-Result smoke row, live apply or the reload tail, its line in the settings tree), cached on hot paths, in the profile unless its tooltip opens 'Per character: ...' or 'Account-wide: ...', rarely used knobs under *Advanced*.
- [ ] **The panel review (options-ui-§31 to §35, anti-patterns #145 to #147)** — tabs and sections named for the player's task or the thing on screen, no catch-all; every row's label in the glossary's words and its tooltip in options-ui-§32's order with its 'Default: <value>.'; no section over 12 rows and no tab over 6 sections (options-ui-§34, soft).
- [ ] `docs/performance.md` and `docs/perf-analysis/README.md` present (documentation-§3); `perf-analysis/` scoped to **in-game** captures (automated-tests-§7), one frozen `<YYYYMMDD-HHMMSS>/` bundle per capture carrying `report.md`, `dump.json` and `ANALYSIS.md` (performance-§8). A newly scaffolded addon's store is **empty** and its `README.md` says so — nobody has played it yet, and a fabricated first capture is worse than an absent one.
- [ ] **`.gitattributes` present at the repo root and byte-identical to the client-bound canonical body** (`line-endings-§5`) — `* text=auto eol=crlf`, both of `line-endings-§3`'s shebang carve-outs (`*.sh text eol=lf`, `*.py text eol=lf`), binaries marked `binary` — **and the working tree agrees with it**, proven by `git add --renormalize .` staging nothing and emitting no `LF will be replaced by CRLF` warning. It is the repo's **first** file (step 0), and it appears in `.pkgmeta`'s `ignore:` block (`line-endings-§1/§2/§3/§4/§6`, `packaging`).
- [ ] `tests/_kit/run-automated-tests.sh` vendored and executable, and `docs/automated-tests/{README.md,RESULTS.md}` exist (automated-tests-§2/§4). The runner's `*.sh` carve-out is covered by the line-endings checkbox above; this one covers the runner.
- [ ] **A full automated-test bundle produced by the vendored runner** — `tests/_kit/run-automated-tests.sh`, never an addon-side copy — committed under `docs/automated-tests/<YYYYMMDD-HHMMSS>/` with one file per suite plus `manifest.json`, and its row prepended to `docs/automated-tests/RESULTS.md`. `RESULTS.md` carries the current watch list with a disposition for everything `lizard` warned on and every file in the 1000–1500 LOC band ("None." if empty). The complexity suite is **sighted**: `suites.complexity.blindFiles` is 0 (automated-tests-§3). Produced at every **release**, before the tag; commits are **not** gated on it, and `perf`/`complexity` never fail a run (automated-tests-§3/§4/§6, anti-pattern #51).
- [ ] Preview/test mode (preview-mode) if the addon has a positionable display, with a visible, localized test marker in every layout where the sample data shows, every named sample person read from `Sim.Sample` or `Sim.SampleCrowd` with no name list of the addon's own (v2.120.0), a simulator, where one ships, showing its step panel on every start (v2.120.0), and the first release run's `ANALYSIS.md`, which `/dev-copilot:wow-pre-release` makes, carries `## Preview and simulation data`.
- [ ] Media in typed `media/` subfolders (`logos/`, `screenshots/`, …).
- [ ] Root = the three docs plus `LICENSE`, and nothing else: full `README.md` (with one `[wow]` badge per client, the `<br>` line, and the license, standard and tests badges as **links**), **stub** `CLAUDE.md`, `DEPENDENCIES.md`. Canonical `docs/` **trio** present (`ARCHITECTURE.md` — all **ten** mandated sections including `## Documentation map` and `## Documented deviations`, the latter written as "None." at v0.1.0 rather than omitted, plus the `Files over the 1500-line cap` census written as "Nothing is over the cap today" (layout-§1); `testing.md`; `smoke-tests.md`) plus the five verification-and-record docs (`test-cases.md`, `performance.md`, `perf-analysis/README.md`, `automated-tests/README.md`, `automated-tests/RESULTS.md`) plus **all six Tier 1 topic-detail docs** under exactly those names (`scope.md`, `module-map.md`, `schema.md`, `settings-panel.md`, `data-flow.md`, `common-tasks.md` — documentation-§3), with every **Tier 2** trigger evaluated and each doc either shipped or carrying a *Not applicable* row in `## Documentation map`, and every `.md` under `docs/` appearing in that map exactly once, across its **four tables** — Required, Conditional, **Verification and record** (`testing.md`, `smoke-tests.md`, `test-cases.md`, `performance.md`, `automated-tests/README.md`, `automated-tests/RESULTS.md` — six rows, always) and Addon-specific, in that order, with `perf-analysis/README.md` registered in Conditional against its trigger and the hub's own row optional; **no `docs/agent-context.md`**, **no `docs/complexity.md`** (retired v2.19.0), **no `docs/file-index.md`** and **no `docs/conventions.md`** (retired v2.23.0); passes the drift check.
- [ ] **Root `DEPENDENCIES.md` present and evidence-based** (documentation-§7) — runtime / development / release-and-assets kept separate, every entry naming what needs it and how that is known, WSL2/Ubuntu install commands that actually run (`pipx install lizard`, **never** `pip install lizard` — PEP 668) with a one-line verification per tool, `lua5.1` stated as a hard requirement with its reason (`setfenv`), and the release/assets group saying "none" plainly when the addon has no such tooling.
- [ ] **Standards reference in memory & context (documentation-§6)** — all three present: TOC `X-Standard`, README standard badge (a **link** to the standards repo), and the root `CLAUDE.md` `## Standards compliance (read first)` section.
- [ ] `README.md` is player-facing and plain-language (no contributor material, no `## Testing` section) and follows the canonical section order (documentation-§1) with **no logo image** (anti-pattern #79), including **Usage** (`###` feature sub-sections, first-run path first, prose with short lists only for parallel items, about 1250 words in all and never over 1500, about 250 per sub-section and never over 300, no tables, naming `/<slash> skin` and what it does, closing on one line pointing at Settings → AddOns and the slash command list), **Reporting a bug** (documentation-§1 item 9, verbatim apart from the real slash), **Issues and feature requests** (→ GitHub issues), and **Version History**, with every list a bullet list and no numbered list anywhere in it (CurseForge does not render them). Every edit to it has been through a de-AI writing pass (`/humanize` or equivalent) — the README only; `docs/` and `CLAUDE.md` are contributor surfaces and exempt.
- [ ] **No bundled-library inventory in `README.md`** (documentation-§1, anti-pattern #58) — no `## Libraries` / `## Bundled libraries` / `## Libraries and credits` / `## Credits and libraries` / `## Credits and bundled libraries` section and no library list in the intro prose. An optional `## Credits` section, last, carries **only external** credit (artwork, fonts, sound packs, another author's work) and never a library list.
- [ ] `## Credits` names each LibKa0s icon set shipped, and the README carries no font license or font credit text (documentation-§1 item 12)
- [ ] **LibKa0s provenance line in root `CLAUDE.md`** (documentation-§2 item 6, anti-pattern #59) — `Bundles [LibKa0s](https://github.com/tusharsaxena/LibKa0s) vX.Y.Z (MIT).` naming the tag `libs/LibKa0s/` and `tests/_kit/` were vendored from, landing in the same commit as the bytes. **Not** in `README.md`: the gate reads `CLAUDE.md` with no fallback and fails the case if the line is not there.
- [ ] **The `LibKa0s icons:` line directly under it** (documentation-§2 item 6, library-stack-§7, anti-pattern #95) — every icon the addon passes `NS.Icon` or a library widget plus the library-drawn `close, copy, clear, settings` (and `info` with an id list that has no `helpIcon`), matching `libs/LibKa0s/media/icons/` file for file; `all (<chooser>).` only when the addon's UI lets the player choose among the catalog.
- [ ] **No `LibKa0s sounds:` line**, unless the addon adopts `LibKa0s-Callout-1.0` with a bundled voice; then **one**, directly under the icons line, naming its packs (`callout/<voice>`) and matching `libs/LibKa0s/media/sounds/` file for file (library-stack-§7, *The sound subset*, anti-pattern #95).
- [ ] **No `LibKa0s forever:` line** (from `LibKa0s v1.138.0`), unless the addon reads `LibKa0s-ForeverDB-1.0` or `LibKa0s-Recipes-1.0`; then **one** `LibKa0s forever: yes.` under the sounds line (or the icons line), the files `LibKa0sForever.xml` lists kept byte-identical and `libs\LibKa0s\LibKa0sForever.xml` listed in the TOC directly after `LibKa0s.xml`; with no line, those files and the TOC line are absent (library-stack-§7, *The Forever data opt-in*).
- [ ] TOC follows the fixed field order and `#`-section file-listing structure (toc-file-§1/toc-file-§5).
- [ ] **No `TODO.md`** at release (backlog is in GitHub issues); any pre-release `docs/TODO.md` has been removed (documentation-§4).
- [ ] LICENSE = MIT full text.
- [ ] First entry in `docs/audits/<YYYY-MM-DD>/` (even if just a "Hello world" smoke test).

---

## Patterns to reproduce (described, not named)

When stuck, reproduce these patterns — each already exists somewhere in the collection in the cited
dimension. (Per the standard's reading-guide convention, they are described by their role, not by addon name; the
named evidence is in `INDUSTRY_RESEARCH.md`.)

**Read this table as *wiring* patterns, not build instructions.** The console, the options toolkit,
the dispatcher and the test framework are `LibKa0s` modules — what an addon reproduces is the shape
of its **setup file**, never the machinery inside.

| Need | Reproduce this pattern |
|---|---|
| Adopting a shared module | One setup file per module holding exactly two things: a **descriptor** naming where the host's values live, and a **degradation stub** carrying every member the addon calls, resolved as `LibStub(major, true)` and guarded before `:New`. Nothing of the library's own rendering is copied into the stub. |
| Schema structure | A single `Schema` table whose rows (`path/default/type/label/widget/validate/onChange`) drive AceDB defaults, AceGUI widgets, slash dispatch, and reset — with a boot-time validator that warns on any `path` not resolving against defaults. |
| Macro/protected-API firewall | A single `MacroManager`-style module that is the **only** caller of `CreateMacro`/`EditMacro`; no other file touches protected macro APIs. |
| Modular layout | `core/` + `modules/` + `defaults/` + `settings/` + `locales/` with strict TOC load order and idempotent `NS.<Module> = NS.<Module> or {}` publication. |
| Closed message bus | A handful of `Ka0s_<Addon>_*` messages, one sender each, documented in `docs/ARCHITECTURE.md`; consumers register by name, no cross-module table reach. |
| Compat module | One `NS.Compat` seam that owns every deprecated/cross-patch API call and exposes shimmed wrappers (`Compat.GetSpellInfo`, `Compat.GetSpecialization`), published by `Compat.lua` and, once that would pass 1000 lines, by per-topic `Compat<Topic>.lua` files (compat). |
| Taint-free chat formatting | Override `_G[GLOBALSTRING]` values rather than hooking chat events or replacing `AddMessage`; order filter registration deterministically. |
| Combat-lockdown cascade | A layered `InCombatLockdown()` guard on secure writes (settings-setter → secure-frame-show), each deferring on `PLAYER_REGEN_ENABLED`. **Config-open is the exception: it refuses with a gray notice, never defers**, and a page shown in combat is locked by the library, never closed (options-ui-§2). |
| Eager settings registration + lazy body | Register the Blizzard **category** at load (bootstrap on `ADDON_LOADED(Blizzard_Settings)`/`PLAYER_LOGIN`, or in `OnInitialize`); build the panel body only in the first `OnShow`. A call made in combat is parked by the library and replayed once at `PLAYER_REGEN_ENABLED`, never by the host. |
| On-screen debug console | A descriptor handing `LibKa0s-DebugLog-1.0` the four things only the host knows — the frame-name prefix and title, the path of the monospace font the addon ships, an `isEnabled`/`setEnabled` pair over the addon's **own** session-only flag, and an `initSummary` callback the library emits on enable — plus `NS.Debug` bound bare off the instance. The window, the two formatters, the buffer, the scrollbar, the counter, Clear/Copy, the title-bar toggle and its Diagnostics link come with it; none of them appear in the addon's source. |
| Diagnostics dump | Two forms and no third — a `diagnostics` verb and a `debug diagnostics` word, the word tested first — both reaching the console library's one report runner, which turns debug logging on for the session when it is off, writes through the ungated append, never clears, runs while the addon is disabled and stays under a cap below the buffer; the console's Diagnostics link runs the same report. The addon hands it a brand for the markers and a run-time function returning named sections, and writes those sections and nothing else. |
| Debug coverage that reads back | Gated one-line traces at the main functional flows *including the not-recorded decisions*, the state edges, holds and flushes, refusals and caught errors a support read needs, a repeating pass collapsed to a single summary line carrying its counts and id lists (with the list-building itself behind the gate) and silent when nothing changed, and settings changes logged once at the write seam rather than re-echoed by every reactor, with a bulk copy or reset through the seam collapsed to one line carrying its row count. |
| Preview/test mode | Placeholder data fed through the real render path while the display is unlocked and/or via `/<slash> preview`. |
| Headless test harness | A vendored `tests/_kit/` (registry, assertions, sandboxed loader, base mock) consumed by a `tests/run.lua` that carries only the load list, the lifecycle kick and the suite list — the addon's own files derived from the **TOC**, the vendored library's files spelled out in XML order — plus a `wow_mock.lua` that extends the base mock per key rather than replacing it, and per-module `test_*.lua` suites. |
| Degraded-path proof | A second, deliberately partial file list that loads the addon **without** a library, so the host's own setup file takes its real fallback and the suite asserts on that — never a stub the test wrote for itself. |
| Lazy first-OnShow panel build | Latch (`rendered` flag) so the AceGUI body builds once, on first `OnShow`, when the panel width is non-zero. |
| Lazy header Defaults button | The library's `EnsureDefaultsButton(panel)` at the top of every `OnShow` (outside the `rendered` guard) builds the AceGUI `Button` once, after every addon has loaded — so a UI skin's `RegisterAsWidget` hook is already in place and the button isn't left on stock red art (options-ui-§5). |
| Soft-fallback discipline | Load-safe shims for missing optional libs (AceDB-missing flat table, LSM-missing Blizzard constants) so the addon runs with `OptionalDeps` absent. |
| Performance capture | One descriptor in `core/PerfSetup.lua` building a per-addon instance of the vendored harness; gated brackets at the real entry points (event handler, coalesced pass, per-item work) with declared nesting; a `perf` verb whose bare form opens a step panel that offers only the next legal step; `suspend`/`resume` making the addon inert without a reload, with the suspended check as step 0 of the show-decision ladder so nothing can re-show a frame behind suspend's back. |

---

## Skills you should use while building

(All under the `dev-copilot:` prefix in your local Claude Code plugin.)

One command per common job; each runs the single-task skills below it in order:

- `dev-copilot:wow-new-addon` — create a new addon: scaffold, README check, first test record, first audit, roster row.
- `dev-copilot:wow-update` — bring the addon up to the newest LibKa0s, standard and Interface numbers.
- `dev-copilot:wow-pre-release` — fix, test and check the addon until it is ready to release, asking at most once (releasing).
- `dev-copilot:wow-release` — on one yes, bump, merge and push, sync CurseForge, re-check and tag (releasing-§4).
- `dev-copilot:wow-health` — code review plus standards audit, with the findings filed as issues.
- `dev-copilot:wow-curseforge-journal` — record releases, downloads and comments.

The single-task skills:

- `dev-copilot:wow-scaffold` — create the addon's files (Ace3 stack, AceDB, modular folder layout, MIT license, slash command).
- `dev-copilot:wow-settings` — find what a player cannot change yet, arrange the settings and word them (options-ui-§35).
- `dev-copilot:wow-debug-coverage` — check that the debug trace and the diagnostics report can explain a bug, trim the noise, and count both (debug-logging-§8, releasing-§2.B18).
- `dev-copilot:wow-release-checklist` — evaluate releasing-§2 and record the answer.
- `dev-copilot:wow-apply-fixes` — make the code changes the owner ruled in from an audit, a review or a pre-release.
- `dev-copilot:wow-standards-audit` — audit the current addon against the standard. Produces the `docs/audits/<DATE>/` deviation + remediation bundle (audit-review-history).
- `dev-copilot:review` — principal-engineer code review of the current addon. Produces a `docs/reviews/<DATE>/` findings bundle (audit-review-history).
- `dev-copilot:wow-automated-tests` — run the four out-of-game suites through the vendored runner and record them as a frozen `docs/automated-tests/<run>/` bundle, rolling the row into `RESULTS.md` (automated-tests).
- `dev-copilot:run-tests` — run the test battery (luacheck, the headless harness, any `make test`) and report a combined pass/fail. No record is kept; that is `automated-tests`.
- `dev-copilot:wow-perf-analysis` — record and interpret an in-game perf run into a frozen `docs/perf-analysis/<run>/` bundle (performance-§8).
- `dev-copilot:sync-docs` — eliminate doc drift across README, CLAUDE.md, ARCHITECTURE.md.
- `dev-copilot:wow-bump-interface` — bump the Retail number of the TOC Interface line to the latest Retail patch (a dual-client addon's Forever slot moves only when the Forever client does; a Forever-only addon has no Retail number to bump).
- `dev-copilot:bump-version` — bump the version everywhere it is named (TOC, code constants, README Version History, living docs), and refuse unless the addon is ready (releasing-§4).
- `dev-copilot:diff` — summarize uncommitted changes with risk assessment.
- `dev-copilot:commit` — generated-message commit.
