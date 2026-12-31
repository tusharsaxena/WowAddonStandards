# New Addon — Playbook

**Invoked by `/dev-copilot:wow-scaffold`, the first step of `/dev-copilot:wow-new-addon`.** This is the
step-by-step spec for scaffolding a new Ka0s WoW addon that is **born compliant** with the Ka0s WoW Addon Standard. It runs **in the new addon's own
repository**.

This playbook is the entry point; the substance lives in `standards/`:

- **[`standards/STANDARDS.md`](standards/STANDARDS.md)** — the canonical rules (the `§`-sections).
- **[`standards/NEW_ADDON_CONTEXT.md`](standards/NEW_ADDON_CONTEXT.md)** — the full context pack:
  kickstart walkthrough, the modular starter tree, starter snippets (TOC, entry, `Compat`, `Locale`, `Database`,
  `Settings`, debug console, the diagnostics sections, tests, message bus, `.luacheckrc`, `.pkgmeta`),
  hard-rules cheat sheet,
  and the Definition-of-Done checklist. **It is scaffolding you read, never a file you ship** (see step 2).

## Which skill does which step

`/dev-copilot:wow-new-addon` runs these skills in order. The steps below are one process, and each belongs
to one of them:

| Skill | Steps here |
|---|---|
| `wow-scaffold` | 0 to 7, and the walk of step 9 |
| `wow-readme` | the check of step 6's README against documentation-§1, with its de-AI pass |
| `wow-automated-tests` | 8 |
| `wow-standards-audit` | the first audit, whose findings are reported and not fixed |
| `wow-scaffold`, as `roster <Name>` | 10, last, because it edits this repo and not the addon's |

Someone working by hand walks 0 to 10 in order.

## Steps

**Step 0 — before step 1, and before any other file exists: write `.gitattributes` (`line-endings`).**
The repo's **first** commit carries a root `.gitattributes` holding the **client-bound** body verbatim
from `line-endings-§5` — the `* text=auto eol=crlf` pin, both of `line-endings-§3`'s shebang
carve-outs (`*.sh text eol=lf`, `*.py text eol=lf`), and the `binary` markings. The text to copy is the context pack's `### .gitattributes` starter snippet; copy
it rather than composing one, since eight hand-written 22-to-68-line variants of this policy exist
today precisely because there was never one canonical text. The one permitted difference is a line the
vendored test kit does not hold yet (`line-endings-§5`, *When a line joins the body*). **It goes first because it is the one file
whose cost grows with everything already committed**: retrofitted later it needs
`git add --renormalize .` plus a whole-tree re-checkout, producing a diff that touches every line of
every straggler — which against a young repo is not reviewed, it is approved. Written first, it costs
one file and every commit after it is correct by construction. Do **not** stop at the `*.sh` line: a
`.gitattributes` carrying the carve-out with no pin above it is the near-miss `line-endings-§1` names
explicitly, and it is how one repo in this collection reached 111 of 185 tracked text files
disagreeing with the collection's intent while looking, in review, like it had been handled.

1. **Scaffold the skeleton.** Lay down the Ace3 stack: AceAddon registration, AceDB saved variables,
   the modular folder layout, MIT `LICENSE`, and an AceConsole slash command. The root
   `.gitattributes` from step 0 is already in place; everything laid down here inherits its endings.
   This is the skeleton the rest of the pack fills in.
2. **Read the context pack — do NOT copy it in.** Fetch `standards/NEW_ADDON_CONTEXT.md` to a
   **temp directory**, work from it for this session, and discard it. It **MUST NOT** be written
   into the addon under any name (documentation-§3, anti-pattern #49): it is scaffolding, every
   question it answers is answered the moment the addon exists, and a stored copy is loaded as
   working context — so a stale one gets *followed*, not ignored. Leave a short root `CLAUDE.md`
   **stub** carrying identity and `## Standards compliance (read first)`, and put the durable
   per-addon context where the standard requires it: `docs/ARCHITECTURE.md` (what this addon is),
   `docs/testing.md` (how to verify it), and root `DEPENDENCIES.md` (what to install to work on it —
   step 7). The root ships exactly those three docs plus `LICENSE` — `README.md`, the `CLAUDE.md`
   stub, `DEPENDENCIES.md` — and never a fourth. In particular, **never scaffold a `CHANGELOG.md`**:
   at an addon root it is forbidden, because the player-facing history is already mandated twice in
   the README's `## Version History`, and moving it to `docs/CHANGELOG.md` is the
   same second history one directory down. It is required only at a **Ka0s-owned library** root,
   which this playbook does not scaffold (documentation-§1/§3, library-stack-§7).
3. **Lay out files.** Use the single modular layout — `core/ modules/ defaults/ settings/ locales/` —
   for every addon regardless of size (a small addon just has thin folders). See *Layout* and the
   starter tree in the context pack. The folder load order is `libs/*` → `locales/*` → `core/*` →
   `defaults/*` → `modules/*` → `settings/*` (layout-§1), which is the same order the TOC's `#`
   section headers express (toc-file-§5). Inside `core/` there is **no fixed prefix**: order by what
   the files actually resolve at load — which for a new addon is decided by the setup-file list in
   step 4 — and annotate each load-bearing position at its TOC line, in every group of the listing and not
   only `# Core` (toc-file-§5). Copy the vendored `libs/` set you actually
   `LibStub()` from an existing Ka0s addon so versions stay consistent (library-stack-§3 — libraries are vendored
   and committed). Then vendor the two Ka0s-owned payloads (library-stack-§7) from the **`LibKa0s`
   repo's own ship folders** at its **newest tag**, byte-identical, rather than from a sibling addon's copy, which may
   itself have drifted (anti-pattern #45):
   - the repo's inner **`LibKa0s/` folder → `libs/LibKa0s/`**, copied **whole** — every module, not
     only the ones the first release calls — and TOC-listed as the single line
     `libs\LibKa0s\LibKa0s.xml` in the `# Libraries` block **after Ace3** (toc-file-§4/§5). Copying
     part of a multi-file major is anti-pattern #48: the dependent modules refuse to register without
     `Core.lua` and go silently **absent**, and a shell without its attach file `:New`s successfully
     and fails at **call** time, a panel build later. Then prune **`libs/LibKa0s/media/icons/`** to
     the icons the addon declares — the first of the three carve-outs from whole-folder vendoring (library-stack-§7,
     *The icon subset*): keep each declared icon, the icons the library draws on the addon's behalf
     (`close`, `copy`, `clear` for the debug console), and the attribution files of each set kept;
     keep the whole folder only for an addon that offers the player a choice among the catalog.
     Prune **`libs/LibKa0s/media/sounds/`** too, the second carve-out (library-stack-§7, *The sound
     subset*): a new addon declares no `LibKa0s sounds:` line, which means none, so the folder goes,
     unless it adopts `LibKa0s-Callout-1.0` with a bundled voice and keeps the packs it declares.
     The tag's own `tools/prune-icons.lua` does both prunes in one run. From `LibKa0s v1.138.0`
     prune the WoW Forever data files too, the third carve-out (library-stack-§7, *The Forever data
     opt-in*): a new addon declares no `LibKa0s forever:` line, which means `no`, so every file the
     tag's `LibKa0sForever.xml` lists, and that file, goes and the TOC does not list it, unless the
     addon reads `LibKa0s-ForeverDB-1.0` or `LibKa0s-Recipes-1.0`; then it declares `yes`, keeps
     them, and lists `libs\LibKa0s\LibKa0sForever.xml` on the TOC line after `LibKa0s.xml`.
   - the repo's **`testkit/` folder → `tests/_kit/`** — the shared headless harness (testing). It goes
     under `tests/`, **never** `libs/`, because it must not ship with the addon.
4. **Fill in the starters.** Work through the *Starter snippets* and *Hard rules cheat sheet* in the
   context pack: the TOC (fixed field order + `#`-section file listing, toc-file-§1/toc-file-§5), entry file, compat
   shims (only if the addon owns a deprecated or version-variant client call — compat's
   applicability condition), locale, database/migrations, schema-driven settings (architecture-§5), and the message bus
   (architecture-§4) — whose names are declared **once** as constants in `core/Bus.lua` and used at
   every `SendMessage` and `RegisterMessage` call site, because a misspelled literal is a message
   nobody receives and nothing anywhere goes red; through a constant the same typo is a nil name, so a
   subscriber raises at once, and a publisher stays silent unless the table is a strict catalog
   (`LibKa0s-Bus-1.0`'s `Catalog`, a MAY).
   `core/Constants.lua` starts from the pack's layers-table snippet: one `NS.Constants.LAYERS` table
   that every strata and level call reads, or none at all in a frameless addon (frame-layering-§5).
   Skins (skinning) are optional until the collection's skin rollout reaches the addon: it **MAY**
   adopt from its first release, with a `core/SkinSetup.lua` that calls `Skin:RegisterOwner(addonName)`
   at file load and a Skin tab before Keybindings, and is not required to. Either way, its
   Options stub answers `AppearanceTab` and `AppearanceRows`, and `SkinVerb` on `LibKa0s v1.82.0` or
   later, and an adopted addon registers the `skin` verb directly after `config` (the pack's hard
   rules 8a and 24b and its definition-of-done line). On `LibKa0s v1.85.0` or later an adopted addon
   is born under skinning-§9: it wires the kit's `test_skin_values` and `test_skin_switch` from its
   first commit, and owes no migration, having no stored profiles. On `LibKa0s v1.108.0` or later
   every texture, font and color option it ships defaults to the skin (skinning-§9, *Every option
   default follows the skin*). Its skin picker spec passes
   `spec.preview` in the mode the first of test, unlock, window and console it has, and its new
   `standards/ADDONS.md` row names that mode (skinning-§10).
   Every authored file opens with `local addonName, NS = ...` on line 1 (`local _, NS = ...` where
   the file never reads the name, architecture-§1) and, directly beneath it, a
   comment naming its own path and saying in one line what it is for (documentation-§9). Write those
   headers now: the collection's strongest repos all leave the same scaffolded files bare, because
   those arrive from a template, and a convention the scaffold does not write is one every addon
   starts out violating.
   **The shared subsystems are not written here — they are consumed.** The chat printer, the debug
   console, the options toolkit, the slash dispatcher and the performance harness are `LibKa0s`
   modules; a new addon is born with one **setup file** per module, each holding a **descriptor** and
   a **degradation stub** for when the library is absent, and nothing else. Hand-building any of them
   is anti-pattern #47. In TOC load order:
   - `core/MediaSetup.lua` — `LibKa0s-Media-1.0` (library-stack-§8): `NS.Icon(name)` /
     `NS.MediaFont(name)` over the shared catalog, and the one `Media.RegisterLSM(addonName)` call at
     file load. **First of the setup files**, because `core/Constants.lua` resolves `FONT_MONO` from
     the seam it publishes and a Constants that loaded first would take the fallback on a healthy
     install. Every call passes the addon's own **folder name** — a texture path is absolute from
     `Interface\AddOns\` and the library is vendored, so it cannot know which folder it was copied
     into, and a wrong path draws nothing and raises nothing.
   - `core/EnvSetup.lua` — `LibKa0s-Env-1.0`: TOC metadata, the addon's own version (the fallback
     stays visible at the call site, as an argument), and the player's map ID and zone. Wired by
     every addon in the collection, because every addon reads at least its own version; a six-line
     `GetAddOnMetadata` ladder in `core/Compat.lua` is the eleven-copy duplication this module ended.
   - `core/PoolSetup.lua` — `LibKa0s-Pool-1.0`: the free/active widget pool, in the array shape or
     the keyed shape — wired by any addon that re-renders rows, bars or chart elements. The two
     shapes are not interchangeable; pick one per pool. Only skip this if the addon draws nothing
     repeatedly, and remember that a hand-rolled pool whose `active` list is never drained looks
     correct and leaks frames for the whole session.
   - `core/ItemSetup.lua` — `LibKa0s-Item-1.0`: id and quality from a link, the quality label, and
     the cache-then-callback load — wired only by an addon that handles items. It holds **no policy**
     about what an uncached item means; that decision stays in the addon and gets written down.
   - `core/CoreSetup.lua` — `LibKa0s-Core-1.0`: the secret-safe stringifier and the prefixed chat
     printer (`NS.Print` / `NS.Util.print`, one function object — architecture-§2). Placed after the
     file defining `NS.PREFIX` and before everything that prints; pass the prefix as a **function**
     so a later change to it is not frozen in at load. It also publishes the `SafeRegisterEvent`
     family every event registration goes through, and its stub carries the three as one-rung
     `pcall` bodies; the host owns the rejected list (events-frames-taint-§1).
   - `core/PerfSetup.lua` — `LibKa0s-Perf-1.0` (performance): the descriptor's declared buckets with
     their `within` nesting, `<Addon>PerfDB` as `sv`, `suspend`/`resume`, gated brackets on the hot
     paths, and the reserved `perf` verb dispatched by the host. Placed before any module taking
     `local Perf = NS.Perf` as a load-time upvalue. **Pass no `decorate` hook.** From `PerfPanel.lua`
     minor 4 the library draws the step panel's close control from the addon's own name, so the panel
     matches the debug console with nothing wired; a hook whose only job is a close button is a copy
     of library behavior that can fall behind it, and the copy that shipped in this collection did
     (performance-§4, anti-pattern #65). Add one only for chrome the library does not draw — and if
     you do, build the close control through `NS.MakeCloseButton`, never with a bare two-argument
     call to any factory.
   - `core/DebugLogSetup.lua` — `LibKa0s-DebugLog-1.0` (debug-logging): the frame-name prefix, the
     title (the bare `<Name>`, standalone-windows, *Title text*), the monospace font (from `NS.MediaFont`, not a copy the addon ships), **`addonName`** so
     the console's close/copy/clear draw the shared marks, the `isEnabled`/`setEnabled` pair over the
     addon's **own** flag, and the `[Init]` session summary. Publishes the gated sink `NS.Debug`.
     `addonName` and `name` are different fields: the second seeds frame globals, and passing it for
     the first hands the library a path into nowhere. The descriptor also carries the **diagnostics
     dump** (debug-logging-§14, **MUST**): `brandName`, the full `Ka0s <Name>` brand for the report's
     markers, and `diagnostics`, a function read at run time that returns the sections written in
     **`modules/Diagnostics.lua`**, the one file of the report the addon owns. It leaves out
     `diagnosticsEnablesLogging`, so a run turns debug logging on for the session (the library does
     the enable; the addon never calls `SetEnabled` around the run). The stub's
     `RunDiagnostics` prints the library-absent line and writes nothing. Needs LibKa0s **v1.60.0**
     or later. Bind the console's gates bare beside the sink — `NS.DebugOnce`, `NS.DebugChanged`,
     `NS.DebugAtEnable` off the instance (DebugLog minor 18, LibKa0s **v1.65.0**) — so a repeating
     path logs on change, a one-time line logs once, and a state line written at `OnEnable` is held
     until logging is turned on, with no memo of the addon's own (debug-logging-§1, §8, §9); the stub
     answers all three with nothing.
   - the **slash descriptor** in `settings/Slash.lua` — `LibKa0s-Slash-1.0` (slash-commands): the
     addon keeps its ordered `NS.COMMANDS` table and its host verbs and passes them in; the library
     supplies the dispatcher, help renderer, formatters and the type-aware value parser. The stub
     carries no library string but `DISABLED_LINE_FORMAT`, pinned with `Kit.assertLibraryConstant`,
     and a composed-row verb on a library-absent load writes through `writeThrough` or prints the
     library-absent line (slash-commands-§1, options-ui-§1). The descriptor passes
     `debug = function(tag, msg) NS.Debug(tag, msg) end`, so the dispatcher's own refusals land in
     the console as `[Cmd]` lines, and no host verb logs a refusal the dispatcher already wrote
     (debug-logging-§4, *The library's own lines*; Slash minor 18). `NS.COMMANDS` carries the
     **`diagnostics`** row from day one, and the `debug` handler tests `diagnostics` **first**
     (`NS.DebugLog:DebugVerb(rest)`, then the window toggle), so `/<slash> diagnostics` and
     `/<slash> debug diagnostics` run the same report. No `diag`, `dump` or other alias
     (slash-commands-§2, debug-logging-§14).
   - `settings/OptionsSetup.lua` — `LibKa0s-Options-1.0` (options-ui): the `get`/`set`/`applyDefault`
     seams, `rowsForPage`/`allRows`, the color codecs, and eager settings-category registration with a
     lazily-built body **and a lazily-built header Defaults button** (options-ui-§1/§5). Loads before
     every `settings/<page>.lua`. The stub's composers answer `{}` (options-ui-§1). Pass `debug` onto
     the gated sink as the Slash descriptor does: the combat lock's refusals are the library's
     `[Cfg]` lines (debug-logging-§4; Options minor 27). Pass `addonName = addonName`, the file's
     first vararg and never a display label: it is the folder name the library's IdList help-mark art
     is drawn from (options-ui-§1, library-stack-§8).
   Each stub **MUST** answer every member the addon actually calls — a stub missing one is a crash
   moved to a rarer code path, not a fallback.

   **Draw every mark from the shared catalog** (library-stack-§8). The payload just vendored carries
   the icons, the monospace face and the bar textures, so a new addon starts with them and has no
   reason to ship art of its own beyond its logo: window close controls come from
   `MakeCloseButton(parent, onClick, addonName)` — **wrapped once, in `core/CoreSetup.lua`, and never
   called directly (MUST)**, because the third argument is the folder name, cannot be inferred by a
   vendored library, and omitting it draws the fallback glyph with nothing raised and no gate able to
   see it; the wrapper exists so the mistake is at least greppable (standalone-windows, anti-patterns
   #64/#65). Build **every** close control the addon has through it, including inside any decoration
   hook handed to a shared module. A title-bar control strip and any modal draw catalog
   marks, and a wide action button gains a mark **beside** its label rather than instead of it.
   **Window chrome comes from the library too** (standalone-windows, *Window chrome geometry* and
   *The footer*; preview-mode, *Where the strip sits*; v2.110.0): a window that has a footer builds
   it with `Widgets.Footer`, 24 px (`FOOTER.HEIGHT`), and the test or sim strip docks directly under
   the title bar, or on a HUD display's top edge, through `Widgets.TestStrip`'s docking. Both ship in
   `LibKa0s v1.103.0`, and a new addon vendors the library's newest tag (step 3), which is that tag
   or later, so the scaffold builds both through the library from its first commit and never
   anchors the strip or draws a footer by hand (anti-pattern #118). **Place every
   tooltip by the window, never on the cursor** (standalone-windows, *Tooltip placement*;
   launcher-§7; v2.112.0): a row's, a card's or a HUD bar's beside the whole window group, right
   when it fits and else left, top level with the element; a title bar's, tab's, filter bar's or
   footer's attached and centered above its control, below it only without room above (v2.113.0); 2 px from it.
   On `LibKa0s v1.105.0` or later place them through `LibKa0s-Tooltip-1.0` (`PlaceBeside` for a
   body element, `PlaceAttached` for a chrome one) from the first commit, and on an older tag in one
   host helper; never scaffold `ANCHOR_CURSOR` or `ANCHOR_RIGHT` on a chrome control (anti-pattern
   #119). On the same tag, build every window's title-bar marks with `W.HeaderButtons` (extras ·
   settings · close, standalone-windows, *Title-bar controls*), each control with a tooltip and the
   title-bar colors (`icon.tint` at rest, `text.link` hot, the close `close.hot`), give the main display
   a lock extra beside its settings and close and every other window a close, with no window control
   in a footer (standalone-windows, *Which marks a window owes*, v2.115.0), give every HUD drag strip its
   settings mark on `LibKa0s v1.107.0`+, a close handler optional from v2.125.0 (*The drag strip's marks*), and on
   `LibKa0s v1.123.0`+ build each HUD anchor with the place spec, one `openSettings` and an anchor-docked
   test strip (*The unlock anchor*), give every titled window the stock minimize mark with one
   `W.Fold` whose state is a profile key and whose fold never writes the size, `secure = true` where
   it hosts secure children, and never ship a setting that hides a title bar (standalone-windows,
   *The minimize mark*, v2.132.0; anti-pattern #133), and on `LibKa0s v1.134.0`+ pass that fold a
   `marker` for the test or sim mode (preview-mode, *A minimized window keeps a marker*), show and
   hide every window and HUD display through the library's fader (`W.FadeShow` / `W.FadeHide`, a
   toggle reading `W.FadeShown`, the config registered by `W.RegisterFade(addonName, ...)` in
   `OnInitialize`) and give the General page its *Window* tab of `O.FadeRows` rows,
   with `toolScale = true` on `LibKa0s v1.148.0`+ for *Tool window scale*
   (standalone-windows, *Fading in and out*; options-ui-§24; v2.133.0; anti-pattern #134), and on
   `LibKa0s v1.135.0`+ build every lockable window's grip with `Core.MakeResizable`'s `isLocked` on the
   one stored lock, re-synced by the lock's one handler (`Core.SyncResizeGrips`), so a locked window's
   grip is hidden and never inert (standalone-windows, *Locking*; v2.134.0; anti-pattern #135), title
   every window, and every library window it titles (debug console, perf panel, sim panel, copy and
   export), with the bare name from `BRAND_SHORT`, never `Ka0s <Name>` (standalone-windows, *Title
   text*; v2.135.0; anti-pattern #136), draw no line under a window's tab strip, the selected tab's
   underline being the only mark (standalone-windows; v2.143.0; anti-pattern #149), on `LibKa0s v1.138.0`+ draw every item, spell, profession or
   class icon through `lib.SetIcon` / `lib.CropIcon` (`S.IconBorder` or `S.SquareIcon{ crop = true }` for its edge, Widgets' `W.IconText` in a
   line of text) at `lib.ICON_CROP`, 0.08 a side, with any icon zoom setting defaulting to 0.08 or
   more and drawn through `lib.IconFloor`, and never a crop constant of the addon's own (skinning-§11;
   v2.137.0; anti-pattern #140), once skins are adopted draw every figure box (a KPI card, a stat box,
   a chip) as `S.Card` with no `opts.tokens`, the label first in `text.muted` and the figure under it in
   `text.highlight` (skinning-§12; v2.144.0; anti-pattern #150), cover every player-visible element and behavior knob with a skin
   token (look), a row (size, position, what shows) or a setting (thresholds, timings, filters,
   sounds, outputs), each one complete, defaulting to what the code drew, cached on any hot path and
   stored in the profile, with what stays fixed listed under `## Fixed by design` at the end of
   `docs/settings-panel.md` (options-ui-§25 to §30; v2.138.0; anti-patterns #141 to #144), name every
   tab and section for the player's task or the thing on screen and word every label and tooltip in
   options-ui-§33's glossary and options-ui-§32's order (options-ui-§31 to §34; v2.138.0; anti-patterns
   #145 to #147), make every box in a window whose text is stored a save box, `W.SaveBox`,
   and leave a settings page its plain AceGUI boxes (standalone-windows, *Typed text is saved on Enter or
   Save, and the box shows whether it is*; options-ui-§36; v2.154.0; anti-pattern #151), build every footer
   button through the library's painters so it hovers by the skin's tokens, a plain one's label
   lighting `btn.hover` and a primary one's fill turning `btnPrimary.hoverBg` (*The footer*),
   paint every list's section headers with `list.header.bg` (skinning-§4), write every multi-line report through
   `NS.DebugLog:Report` with one chat pointer (debug-logging-§15), and draw every sample character from
   `Sim.Sample()` or `Sim.SampleCrowd` under preview-mode's naming convention (v2.113.0; one source, v2.120.0),
   with no name list of its own: a new addon has nothing to adopt later. A mark
   the catalog lacks is added upstream in the `LibKa0s` repo, in the same style, by the generator that
   produced the rest — never drawn one-off here.

   **Scaffold the first settings page to the shape every Ka0s page has** (options-ui-§13/§14/§15/§16/§17/§18).
   A new addon gets this for free by starting from it; retrofitting it later is a rename pass across
   every page file, and one of the rules cannot be retrofitted at all without a migration.
   - **Every settings page renders through the tabbed renderer**, starting with `General` and
     including a page with a single section — a one-tab strip is the correct rendering of a
     one-section page. The untabbed form is for the pages the host does not render through the flow
     engine, and today that is **two**: the AceConfig-drawn Profiles sub-page, and the **landing
     page** — logo, tagline, *Slash Commands* heading, one Label per `COMMANDS` row. Do **not** put a
     tab strip on the landing page (options-ui-§13). Give **every** schema row a `group`; a row
     without one belongs to no tab.
   - **The landing body is one library call:** `buildMain = function(ctx)
     NS.Helpers.BuildLandingPage(ctx, NS.LANDING) end`, with the spec declaring the logo path, a
     `notes` function and a `rows` function over `NS.Slash:LandingRows()` (options-ui-§5). Do **not**
     write an `addLogo` or any landing body of your own, and never draw on, or reparent a frame onto,
     an AceGUI widget's `.frame` or `.content` without undoing it in that widget's `"OnRelease"`
     (options-ui-§19): AceGUI
     pools the frames, and seven addons shipped a logo that could reappear under *Slash Commands* after a
     re-render (anti-pattern #93).
   - **The General page's first tab is named exactly `Master controls`** and is built by the library's
     master-controls composer from **one** declaration — `Enable <Addon>` | `General visibility` /
     `Master scale` | `Master opacity` / `Lock frame` | `Debug console` / `Minimap button` | `Test mode` /
     `Reset position` | `Reset all settings` — including only the rows the addon has the state for.
     An addon-specific sentence goes through the composer's `notes` field, never into the row; a
     frameless addon's *Minimap button* sits beside *Debug console* (options-ui-§15).
     `Minimap button` is **unconditional** (every addon ships a launcher) and takes the **first** column
     precisely because only some addons have a `Test mode` to pair beside it; it stores at LibDBIcon's own
     `minimap.hide` and never at a second key, and its schema path reads `global.minimap.shown`, with
     `get`/`set` closures inverting onto that stored key (launcher-§3). Declare no `shown` default: have your `defaultsRoot` answer no root for that row and resolve `global.minimap.hide` against the defaults instead (architecture-§5's one exemption). `Test mode` is there in
     every addon with a positionable display: its test mode (placeholder content, on until turned off,
     ended by combat), a session-only checkbox the composer emits from `testModePath`, never a button
     (anti-pattern #80). An addon whose unlocked view already shows those placeholders omits it:
     *Lock frame* is its switch, it ships no `test` verb, and a one-shot value hold, if kept, lives at
     `/<slash> debug hold <value> [secs]` (options-ui-§15). An addon that ships an in-game
     simulator also passes the composer its launcher pair (`isSimMode` / `toggleSim`), so a
     session-only *Sim mode* checkbox sits next to *Test mode*, or next to *Lock frame* where
     unlocking is the preview. Ticking it opens the sim window as `/<slash> sim` does, unticking it
     stops a running session and hides the window, and `isSimMode()` answers true while the window
     is shown or a session is running, re-read on the window's show and hide as well as on session
     start and stop (options-ui-§15, anti-pattern #112). A frameless addon
     omits exactly the four frame-only rows and **MUST NOT** invent a movable frame to fill the tab
     out (options-ui-§15). Declare `General visibility` as the four-value dropdown from the start:
     shipping the *show only in combat* boolean instead buys a migration later for nothing.
   - **Scaffold the launcher — one object, registered twice** (launcher). Vendor LibDataBroker-1.1 and
     LibDBIcon-1.0, create **one** LDB `type = "launcher"` object named for the addon folder, give it the
     128×128 logo as its `icon`, and register that same object with LibDBIcon — through
     `LibKa0s-Launcher-1.0` (Launcher minor 4, `LibKa0s v1.58.0`), which owns its single `OnClick`:
     **left-click → settings panel** and **right-click → the options menu**, on every addon
     (launcher-§2). Write no click handler and no menu of your own; pass `openSettings`, then the
     accessor-and-toggle pair for each toggle the addon has — `isEnabled` + `setEnabled` always,
     `isLocked` + `toggleLock` if it has a lock, `isTestMode` + `toggleTestMode` if it has a test mode,
     `isWindowShown` + `toggleWindow` if it has a primary window — each toggle calling the **same
     handler** its slash verb or window toggle calls, never a copy. The library grays every entry but
     *Enabled* while the addon is disabled. Give the object a `label` of
     **`Ka0s <Name>`** — the brand name in **plain text**, never the TOC `## Title` (which may carry
     color escapes) and never the folder name, so the addon groups with its siblings in a broker
     display (launcher-§1). Hand `db.global.minimap`
     straight to `:Register` so the *Minimap button* row and the library share one `hide` boolean —
     **global**, because the button belongs to the installation and a profile switch must not move it.
     Then **veto that one row out of both resets from the start**: the button's shown/hidden state is a
     per-installation display preference like the position LibDBIcon stores beside it, so neither
     *Reset all settings* nor the page **Defaults** button may touch it (launcher-§3, anti-pattern #83).
     `skipRestoreAll` is where that goes (options-ui-§1); a global-only addon carves it out of the
     wholesale wipe instead. Give
     the broker object **no** enable setting, deliberately. Let `LibKa0s-Launcher-1.0` (Launcher
     minor 3, `LibKa0s v1.57.0`) draw the **status tooltip**, shown while disabled too: pass
     `isLocked` / `isTestMode` for the states the addon has and `version`, and keep any
     `onTooltipShow` to the addon's own lines, with no title, status line or click hint (launcher-§1,
     anti-pattern #89). Pass `debug` onto the gated sink and `debugAtEnable` onto
     `NS.DebugAtEnable` (Launcher minor 5, LibKa0s v1.65.0), so the registration's state lines land
     the first time logging is turned on (debug-logging-§4, §8). Then record the addon's menu entries in `standards/ADDONS.md`'s Launcher menu
     entries column in the same pass, and, where the addon has a primary window, the Show window key
     binding (launcher-§6): a root `Bindings.xml` `CLICK` line in the addon's own category, the button,
     `NS.BINDINGS` and the General page's Keybindings tab (options-ui-§20), from the context pack.
   - **Generate the icon before the button** (layout-§4, toc-file-§1). `media/logos/<addon>.logo.128.tga`,
     128×128, **uncompressed 32-bit**, from the 2000×2000 `.png` source:
     `Image.open(src).convert("RGBA").resize((128, 128), Image.LANCZOS).save(out, format="TGA")`. Point
     `## IconTexture` at it and give the LDB object the same path — never a Blizzard icon or a file id
     (anti-pattern #82). The landing page's logo is a **separate, larger** file in the same folder.
   - **`/<slash> enable` and `/<slash> disable` are in `COMMANDS` from day one** (slash-commands-§2), as
     aliases writing the *Enable `<Addon>`* row's stored path through the single write seam — no second
     key, no module flag, no local. **Disabled means the addon is not running** (slash-commands-§7):
     frames hidden, every event, message and bucket registration **actually unregistered** — an
     early-returning handler does not satisfy this — every timer canceled, and nothing written from a
     game event. Route it through the **same stand-down latch the perf harness suspends on**, as one of
     two named holds, never through a second teardown path. The chat command, the `COMMANDS` table, the
     dispatcher, the settings-category registration and AceDB's profile callbacks are **setup** and stay
     up in either state; **every verb keeps answering** while the addon is off — `config` and the
     bare `/<slash>` open the panel, and the schema CLI reads and repairs settings, which is exactly
     when it is most needed — while a **feature** verb SHOULD answer one tagged line naming
     `/<slash> enable` (slash-commands-§2). Vendor LibKa0s **v1.42.0** or later, whose Slash minor 14
     answers that surface and whose `LibKa0s-Lifecycle-1.0` is the latch; pass the latch's descriptor
     `debug` onto the gated sink (Lifecycle minor 3, LibKa0s v1.65.0), which logs every stand-down
     and stand-up edge with its holds, and write no edge line of your own in the callbacks
     (debug-logging-§4, §8). The launcher's left-click
     still opens the panel, and its right-click menu keeps *Enabled* live and grays the rest. Ship
     `tests/test_disabled.lua` with the addon, all ten steps of slash-commands-§7, its step 6
     asserting per event that `__fireUnconditional` returned at least 1, so a fire that reached no
     handler fails instead of passing. A greenfield addon is the one place this is cheap —
     retrofitting it is the collection's largest outstanding obligation.
   - **Font, border and bar controls come from the composers**, never typed out — one call each emits
     the canonical rows in the canonical order, and anything extra the surface needs is appended
     after the block rather than interleaved into it (options-ui-§16). A tab mixing two of them gives
     each a `subgroup` heading (options-ui-§7).
   - **Every color row ships with its class-color companion** as the next row, defaulting **off**,
     with `classColorSource` declared on the color row (the companion need not), and resolved
     through the library's one resolver —
     which keeps the swatch's alpha, falls through to the stored swatch when the class cannot be
     resolved, and reads the tracked unit's class where the surface describes a unit
     (options-ui-§17). Never `disabledIf` on a color row while its class-color companion is on (its
     alpha is still read); a row wholly unread while its feature is off may be dimmed. Write nothing
     private here: the four-copies version is what this rule was written out of.
   - **Anything a player orders is the shared drag-to-reorder list**, never arrow buttons; the handle
     and the bounded row box are the library's and the row's contents are yours, and the controller is
     canceled at the top of the render (options-ui-§18).
   - **Page-wide controls sit in the chrome block above the strip**, not under one tab, and that block
     is never boxed a second time (options-ui-§14). A plain feature page, editing no instance, has no
     band: its switch leads its first tab, `General`, unheaded (options-ui-§7, §14).

   Mirror every row into `defaults/Profile.lua` and give every new `label` **and** `desc` an `enUS`
   key as you write it — the suite checks labels, and descs are checked by nothing, which is why they
   are the ones that go missing.
5. **Write tests first.** Stand up `tests/` on the vendored `tests/_kit/` harness and drive every
   behavior **test-first** (testing). Test what is **yours** — the descriptors, the degradation stubs,
   and the addon's own logic — and do not re-test the library's internals: they are covered in the
   `LibKa0s` repo, and a second copy of those cases is the duplication this whole arrangement exists
   to remove. `lua tests/run.lua` green **and** `luacheck .` clean is the commit gate; a dual-client addon runs the suite under **both** kit profiles (`KA0S_KIT_CLIENT=retail|forever`, retail the default; clients-§6), a `Forever` addon under `KA0S_KIT_CLIENT=forever` only, and the scaffold's gate and `docs/testing.md` say so. Three suites are named by the rules that mandate them rather than by a module, and a new addon is born with all three under exactly those names: `tests/test_surface_parity.lua` (testing-§8), `tests/test_vendor_sync.lua`, which **delegates** to `tests/_kit/vendor_sync.lua` rather than reimplementing the comparison (testing-§11), and `tests/test_disabled.lua` (slash-commands-§7). The kit's `test_diagnostics_contract` suite runs the diagnostics dump's contract cases against this addon's dispatcher (debug-logging-§14), and its `test_lizard_sighted` suite pins the complexity suite's sanitizer (automated-tests-§3, kit revision 35); both are wired, and from kit revision 68 so is `test_toc_paths`, which fails on a TOC comment naming a path that does not exist (toc-file-§5). **Declare every kit suite by its directory** — `{ name = "…", dir = "tests/_kit/" }` — never by bare basename. The inventory is keyed by the **pair** — name and directory — **from LibKa0s test-kit revision 25 (LibKa0s v1.55.0)**; through revision 24 it is keyed by the bare name alone, so a bare declaration beside a local file of the same name satisfies the gate while the **local** file is what loads: the kit's suite never runs and the repo's own record says the rule is covered. Writing the directory is correct under both, which is why it is the rule rather than the revision. A repo whose vendored kit predates revision 25 owes the **re-vendor**, never a hand-written stand-in — the kit is not edited or reimplemented in a consumer (testing-§9, testing-§11).
6. **Write the README to the canonical structure.** It is a **player-facing**, plain-language document
   (no contributor material — that lives under `docs/`). Root `README.md` follows documentation-§1 (title, `# <Name> (<Clients>)` with no `Ka0s `, e.g. `# Combat Trail (Retail and Forever)` → badges in two lines, one `[wow]` badge per client and a `<br>` line after the version badge,
   with the license, standard and tests badges as links (`LICENSE`, the standards repo, `docs/automated-tests/RESULTS.md`) → description, closing on the supported-clients sentence as a paragraph of its own →
   Screenshots → Usage (`###` feature sub-sections with word budgets, prose, no tables, naming `/<slash> skin` and what it does) → How it works → FAQ →
   Troubleshooting → Reporting a bug → Issues and feature requests → Version History → optional `## Credits`, last — there is
   **no** `## Testing` section; verify-how-to lives in `docs/`, and the README keeps only the `[tests]` badge).
   `## Reporting a bug` is **MUST**, and its three bullets and closing line are documentation-§1 item 9's
   text, copied verbatim with the addon's real slash in place of `/<slash>`. It names no destination
   and carries no GitHub link. Every list in the README is a `- ` bullet list, never a numbered one:
   CurseForge's description page does not render numbered lists (documentation-§1).
   The README carries **no logo image** (the logo is the in-game landing page's, options-ui-§5;
   anti-pattern #79) and **no bundled-library inventory** — no `## Libraries` / `## Bundled libraries` /
   `## Libraries and credits` section and no library list in the intro prose; that fact lives in
   `DEPENDENCIES.md` and `docs/ARCHITECTURE.md`, and the LibKa0s provenance line lives in root
   `CLAUDE.md` (step 6a). `## Credits` carries only external credit — artwork, a sound pack,
   another author's work, never a font's license or credit — and **must** credit Game-icons (and **should** credit each MIT icon set)
   that the addon's `LibKa0s icons:` line ships (documentation-§1 item 12): the set's name, author,
   license and link, and for Game-icons <https://game-icons.net>, CC BY 3.0, the shipped marks'
   authors and a note that the marks were modified. A scaffold ships Open Iconic's `close`, `copy`
   and `clear`, so it is born with an Open Iconic credit line.
6a. **Put the LibKa0s provenance line in root `CLAUDE.md`.** `Bundles [LibKa0s](https://github.com/tusharsaxena/LibKa0s) vX.Y.Z (MIT).`
   naming the **tag** `libs/LibKa0s/` and `tests/_kit/` were vendored from, moving in the same commit as
   the bytes. `tests/_kit/vendor_sync.lua` reads it out of `CLAUDE.md` — since LibKa0s v1.8.1 / testkit
   revision 9, with **no fallback** to `README.md` — so a line in the wrong file fails the gate
   (documentation-§2 item 6, library-stack-§7, testing-§11). Directly under it goes the **icons line**
   matching step 3's prune — `LibKa0s icons: close, copy, clear, settings, ….`, or `LibKa0s icons: all (icon
   picker).` for an addon whose player chooses among the catalog — which the same gate reads
   (library-stack-§7, *The icon subset*). A **sounds line** goes directly under the icons line only
   when the addon keeps a voice pack (`LibKa0s sounds: callout/<voice>.`); with none, write none
   (library-stack-§7, *The sound subset*). A **Forever line** goes under those only when the addon
   kept the Forever data files in step 3 (`LibKa0s forever: yes.`); with none, write none, which
   means `no` (library-stack-§7, *The Forever data opt-in*).
6b. **Write the `docs/` set to documentation-§3's tier model.** The canonical trio
   (`ARCHITECTURE.md`, `testing.md`, `smoke-tests.md`) plus **all six Tier 1 docs, under exactly
   these names**: `scope.md`, `module-map.md`, `schema.md`, `settings-panel.md`, `data-flow.md`,
   `common-tasks.md`. They are unconditional — a v0.1.0 addon writes each one short rather than
   omitting it, because the tier model's whole value is that the same question has the same filename
   in every repo, and a slot left for later is a slot the next agent fills with a name of its own.
   Then evaluate each **Tier 2** trigger against the code you just wrote and either ship the doc or
   record it as a *Not applicable* row carrying the trigger. The two quirks files are triggered by the
   addon's **Clients** value, not by the code: ship the one for each client it serves
   (NEW_ADDON_CONTEXT item 20g). `docs/debug.md` is never *Not
   applicable*: the diagnostics dump is a debug surface, so its trigger has fired in every addon, and
   the page documents the report — both forms, append semantics, that a run turns debug logging on
   for the session, the section list, the caps and what the report does not read or call
   (debug-logging-§14). Finally write `ARCHITECTURE.md`'s
   `## Documentation map` listing every `docs/` page in exactly one of its four tables — Required,
   Conditional, **Verification and record** and Addon-specific, in that order — with the frozen and
   generated stores named once each as directories rather than enumerated bundle by bundle. **Which
   stores those are is `documentation-§3`'s list, read from there rather than copied** — the copy
   that briefly stood here named five of its seven on the day the list was published, which is what a
   copy of a list does.
   Give the hub its `Files over the 1500-line cap` census heading in the
   same pass, written as "Nothing is over the cap today" — an empty census is a result, and a repo with
   no heading fails `layout-§1` on the day it is born. **Verification and record** holds
   `testing.md`, `smoke-tests.md` and the record docs, which sit outside the tier model; a v0.1.0
   addon writes all six of its rows. This is the register `standards-audit` reads, and it is easiest
   to write now, while you still know why each file exists. `ARCHITECTURE.md` is a **hub**: keep it
   under ~400 lines and spill any section
   past ~60 lines into its canonical topic doc, leaving a summary and one link. Do **not** create
   `file-index.md` or `conventions.md` — both retired in v2.23.0.
7. **Write the root `DEPENDENCIES.md`.** The toolchain contract (documentation-§7): every piece of
   software needed to build, run, test or release this addon, split into **runtime (in-game)**,
   **development** and **release / assets**, with copy-pasteable WSL2 / Ubuntu install commands and a
   one-line verification command per tool. Write it from **evidence** — the TOC's dependency fields, a
   script's imports, the command the harness actually runs — never from what a new addon usually
   needs; a speculative entry costs the reader's trust in the whole list. A new addon's honest runtime
   section is normally "World of Warcraft (Retail); nothing else", because every library is vendored
   (library-stack). It answers *what to install*; `docs/testing.md` answers *how to verify* — point at
   it rather than restating it. Its runtime section carries `Large data: none` or one `Large data` row
   per large data dependency (performance-§14): a new addon that reads ForeverDB names it there with its
   size, its load moment through the library's scheduler and its combat rule.
8. **Produce the first automated-test bundle.** Run the **vendored** runner from the repo root —
   `tests/_kit/run-automated-tests.sh` — which writes a frozen
   `docs/automated-tests/<YYYYMMDD-HHMMSS>/` bundle across all four out-of-game suites (lint, tests,
   perf, complexity) and rolls the run into `docs/automated-tests/RESULTS.md`. Then write the bundle's
   `ANALYSIS.md` and the `RESULTS.md` standing sections by hand — the runner does not
   (`../AUTOMATED_TESTS.md`, Steps 2–3). It is not a release run: that one, with `--release`, is made for
   the first version by `/dev-copilot:wow-pre-release` (automated-tests-§6). Do this one now all the same:
   the record's value is the diff between runs, and this is what the first release is diffed against.
   **`docs/complexity.md` is retired** (automated-tests-§7) — do not create one; the `lizard` output,
   measured over the kit's sighted shadow, is the bundle's `complexity.txt` and the trend line is
   `RESULTS.md`. Before the run, `tests/perf.lua` carries a frame-budget scenario for each window's
   first open, a repaint, each transition and each stepped build through `tests/_kit/perf_budget.lua`
   (performance-§13; the context pack's *Frame budgets and large loads*), and the run's perf cell reads
   `pass (budgets K/M)` with no check over; an addon with no window says so in `docs/performance.md`.
   The **tag** is gated on all four suites passing plus zero functions above CCN 15 and
   `blindFiles` at 0 and a run on which `lizard` did not raise (automated-tests-§3, *The complexity
   gate is sighted*); the **commit** gate stays
   lint + the harness only (testing-§4).
   **The in-game capture store starts empty, and that is correct.** A scaffolded addon with the perf
   harness wired ships `docs/perf-analysis/README.md` — the bundle naming, the three artifacts, the
   schema summary and its pointer to the library's contract, how a capture is taken in this addon's
   own slash verb, and an empty capture index stating plainly that no capture has been taken yet
   (performance-§8, documentation-§3). It does **not** get a first bundle: nobody has played the
   addon, there is no client paste, and `../PERF_ANALYSIS.md` forbids assembling one from the offline
   scenarios or the source. The first real capture is a later, separate run of
   `/dev-copilot:wow-perf-analysis`. An addon holding the performance-§12 no-combat-path exemption ships
   **no** store at all — not an empty directory.
9. **Check the Definition of Done.** Walk the DoD checklist at the bottom of the context pack before
   the first release (`releasing`). Its perf row expects `docs/performance.md` and `docs/perf-analysis/README.md`
   with an empty, honestly-labeled capture index — not a bundle.
10. **Register in the roster.** Add the addon's row to
    [`standards/ADDONS.md`](standards/ADDONS.md) in the `WowAddonStandards` repo, with **Clients** `Retail · Forever` unless the owner decided otherwise (clients-§2). This is the one edit
    that brings the addon into the collection's scope for the next standards refresh.

## Identity (defaults every Ka0s addon uses)

- **Author:** add1kted2ka0s (Ka0s) — **License:** MIT (always) — **Substrate:** Ace3
- **Scope:** Retail and WoW Forever from one codebase — the new addon is scaffolded **dual-client by default**, row `Retail · Forever` in the roster, with one unsuffixed TOC carrying `## Interface: <retail>, <forever>` (toc-file-§3, clients). An addon the owner decides is single-client, because its core does not exist on the other client (clients-§2), is scaffolded as `Retail` or `Forever`, with one number and that value's two load-gating lines instead (`Forever`: `## Interface: 16001`, `## AllowLoadGameType: camelot`, `## ExcludeLoadGameType: standard`), and the reason written into the README and `docs/ARCHITECTURE.md` from the first commit
- **TOC `Title`:** `Ka0s <Human Name>` — **SavedVariables:** `<Addon>DB` + `<Addon>PerfDB`, and `<Addon>IndexDB` last, only with an index store (savedvariables-§4) — **Slash:** 2–3 lowercase chars
- **Folder name:** PascalCase (the TOC Title's CamelCase form, minus `Ka0s `)
- **Standard:** built to & references <https://github.com/tusharsaxena/WowAddonStandards>

## Hard rules

- **Born compliant, not retrofitted.** Build to `standards/STANDARDS.md` from the first commit; don't
  scaffold loosely and clean up later.
- **The context pack is the source of detail.** Don't restate its snippets here — read them from
  `standards/NEW_ADDON_CONTEXT.md`. When the two disagree, the standard/context-pack wins.
- **Keep it maintainable afterward** with the `dev-copilot:` skills: `wow-update` when the library, the
  standard or the game moves, `wow-health` to see what is wrong, `wow-settings` for its panel,
  `wow-pre-release` and `wow-release` to ship it, and the single-task skills they run.
