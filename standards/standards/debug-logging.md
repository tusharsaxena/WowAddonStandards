> Part of the **[Ka0s WoW Addon Standard](../STANDARDS.md)** — the split standard. Cross-references use the `filename-§N` form (see the index's section map).

## Debug / logging — on-screen debug console

Every addon **MUST** ship a debug seam, and debug output **MUST** route to a **dedicated on-screen debug console** — **not** the default chat frame. A chat frame is shared with every other addon, scrolls away under combat spam, and cannot be copied clean; a bug report that arrives as *"it did something weird"* is the cost of not having a console.

The console itself is **not addon code**. It is a **Ka0s-owned shared library**, `LibKa0s-DebugLog-1.0`, that every addon in the collection vendors and instantiates. Seven hand-written consoles is what this section used to describe, and seven copies of a window, two formatters, a ring buffer and a scroll sync drifted in seven directions — the color codes agreed, the scrollbar behavior did not. What each addon still owns is the part only it can know: where its debug flag lives, what its session summary says, and which of its flows are worth tracing.

**Adoption strength.** **MUST** for the **wiring** — vendor the lib, create one instance at load from a descriptor, stash it on the namespace, bind the gated sink, degrade to a stub, and hand that sink to every other `LibKa0s` descriptor that takes one (§4, *The library's own lines*). **SHOULD** only for **which functional flows** §8 traces — which flows matter is genuinely addon-specific, and coverage there is judged by *could I reconstruct what happened*. The rest of the content contract is **MUST**: §8's **Diagnosis** checklist, for each item the addon has; §9 in full, its one summary line per pass and its **Quiet steady state (MUST NOT)** alike; and §10's one settings line at the single write seam. MUST on the wiring is what makes *"turn on `/<slash> debug on`, reproduce it, run `/<slash> diagnostics`, hit Copy, paste it to me"* true of **any** Ka0s addon, in the same format, with the same line numbers on the same scrollbar. The diagnostics step is **MUST** in full, wiring and content contract alike (§14): the report is what makes the pasted trace readable without a round of follow-up questions.

### 1. The console library

- **MUST** vendor **`LibKa0s-DebugLog-1.0`** (the `DebugLog` module of `LibKa0s`) under `libs/LibKa0s/`, listed directly in the TOC's `# Libraries` section after Ace3 (toc-file-§4, library-stack-§7). Vendor the **whole `LibKa0s/` folder** and its `LibKa0s.xml`, never a hand-picked subset of files — `DebugLog.lua` requires `LibKa0s-Core-1.0` and will not register without it (anti-patterns #48).
- **MUST NOT** hand-roll a console — a window, a buffer, formatters, a scroll sync, a copy box — when the module provides one. That is forking the collection's toolkit (anti-patterns #47), and the fork is silent: both copies work, and only the eighth addon's log reads differently from the other seven.
- **MUST** create **one instance per addon at load**, from a descriptor, and stash it on the namespace — resolved **silently**, then guarded: `local lib = LibStub and LibStub("LibKa0s-DebugLog-1.0", true)`, and `NS.DebugLog = lib:New(descriptor)` only `if lib`. The silent flag suppresses LibStub's raise but returns `nil`, so chaining `:New` straight off it errors on exactly the path §7 exists to make survivable. In its own core file (`core/DebugLogSetup.lua`), positioned in the TOC **after** the constants file that carries the mono font path, the state file that carries the flag, and the core printer, and **before** every module that calls the sink.
- **MUST** bind the gated sink **bare** off the instance — `NS.Debug = NS.DebugLog.Debug` — so call sites stay `NS.Debug(tag, fmt, ...)` (§4). It is a plain function, not a method, precisely so it can be published under the addon's own name without a wrapper.
- **MUST NOT** hold a lib-level console. One instance per host: a shared singleton would give two addons one window, one buffer, and — worse — one `UISpecialFrames` registration, so ESC would close the wrong addon's log.
- **MUST** degrade rather than error when the lib is absent. `DebugLog.lua` returns **before** `LibStub:NewLibrary` when `LibKa0s-Core-1.0` is missing or older than its floor, so the major is simply **never registered** and the `LibStub(..., true)` lookup answers `nil` — absent, not half-wired. The setup file then falls back to a stub (§7).
- The descriptor's five **required** fields are `name` (seeds the frame globals and the `UISpecialFrames` entries), `title`, `font` (§2), and `isEnabled` / `setEnabled` (§5). The useful optional ones are `fontSize` (default `10`), `print`, `safeToString`, `initSummary`, `onVisibilityChanged`, `slash` (composes the console checkbox's tooltip), `L` (locale override), `skin`, and, from DebugLog minor 18 (`LibKa0s v1.65.0`), `onClear` (§6, §9).
- **MUST** pass `print` and `safeToString` as **thin call-time forwarders** — `function(line) NS.Print(line) end`, not `NS.Print` — when the host's printer is established after this file loads. Capturing the reference freezes it to whatever happened to exist at load; an addon that reclaims its printer from AceConsole's embed later would then acknowledge through the wrong function forever (anti-patterns #36).

**What the library guarantees** (so the standard describes the behavior, not the build): a `BackdropTemplate` window named `<name>DebugWindow`, **700 × 344 by default**, resizable from a bottom-right grip down to a minimum that keeps the title bar's controls clear, the size kept on the window **for the session only** (never saved; a `/reload` restores the default), on **`DIALOG`** strata and, from `LibKa0s v1.77.0`, **toplevel**, so it sits above the addon's main window and comes forward on a click, and on show it re-raises any shown StaticPopup so a confirmation is never buried (frame-layering-§1, tier T6; frame-layering-§4), draggable, clamped to screen, registered in `UISpecialFrames`, skinned from `LibKa0s-Core-1.0`'s shared `SKIN` — the flat 1px black edge with its gray inner highlight, the gold title and the gray divider specified normatively in standalone-windows, "The Ka0s window edge" — with **Core's** close glyph — which the addon **MUST NOT** replace with its main window's, even where the two differ by design (standalone-windows); a `ScrollingMessageFrame` capped at `lib.MAX_BUFFER` (**3000**) lines — raised from 500 to 1500 because the perf capture workflow pastes out of this buffer, and a long run's `perf dump` overflowed the old cap and lost its head with nothing saying so; then from 1500 to 3000 at DebugLog minor 14 (`LibKa0s v1.60.0`), so that the diagnostics report (§14) and the trace reproduced above it fit in one Copy. The figure is measured, not chosen: opening Copy on 5000 lines of width 120 took 378 ms against a 250 ms limit and felt sluggish by hand, while 3000 took 246 ms, so 3000 is the ceiling that passes. The compaction slack, `lib.BUFFER_SLACK`, scales with it to **128** — with the always-shown scrollbar and line counter of §11; the two formatters of §3; the Clear/Copy pair of §6; the title-bar state toggle and single `SetEnabled` seam of §5; the **Diagnostics** link in the title bar (orange until `LibKa0s v1.105.0`; from it, resting in `icon.tint` with the marks and orange, `text.link`, under the pointer, standalone-windows' *Title-bar controls*), a small gap after the Debug On/Off label, plain text rather than a button, which runs the diagnostics report exactly as `/<slash> diagnostics` does (§14; DebugLog minor 16, `LibKa0s v1.64.0`, drawn only when `DebugLogDiagnostics.lua` is loaded, and counted in the window's minimum width); and `ConsoleCheckbox()`, a plain `{ label, tooltip, get, set }` table a settings page renders itself (options-ui). None of that is an addon's code to write, and an audit **MUST NOT** ask for it in the addon's own source. An addon whose own surface sits at `DIALOG` or above says in its layers table's comment that the surface can cover the console (frame-layering-§5).

**The library's windows resize, for the session (from `LibKa0s v1.64.0`).** The same guarantee covers the console's copy window (§6) and every copy window `LibKa0s-Widgets-1.0` draws (the shared copy window a host opens for an export): each resizes on **both axes** from its bottom-right grip, opens at the size its descriptor gives, and keeps its own size for the session. The perf step panel resizes on **width only** (performance-§4). One helper draws the grip for all three, so the grip, the minimum and the session-only rule cannot drift between them, and a vendor older than the helper keeps today's fixed windows.

- An addon **MUST NOT** save the size of any of these windows — not in SavedVariables, not through the client's layout cache, not by reapplying a size of its own on show. The size is the **library's session state**, held on a frame that is built once and kept, so it survives a hide and a show and is gone at `/reload`. It is **not** named non-setting state the addon owns (architecture-§5): that class covers geometry of the addon's **own** frames, and a library window's size is neither the addon's to persist nor a row's to address.

**The console's change gates and at-enable queue (from `LibKa0s v1.65.0`).** DebugLog minor 18 adds a secondary file, `DebugLogGates.lua`, and four plain functions on the instance, bound bare like `Debug` (`NS.DebugOnce = NS.DebugLog.DebugOnce`); the three that write are gated and formatted exactly as it is, the string built only when logging is on:

- **`DebugOnce(key, tag, fmt, ...)`** writes the line the first time per `key` per arming and answers `true`; every later call with that key writes nothing and answers `false`.
- **`DebugChanged(key, tag, fmt, ...)`** writes the line when it (tag and formatted text) differs from the last one written for `key`; an identical line is held back. Going back to an earlier value is a change.
- **`DebugForget(key)`** re-arms one key in both gates.
- **`DebugAtEnable(tag, fmt, ...)`** is for a **state** line written while logging may be off: with logging on it writes at once; with logging off it builds the line now and holds it, and the next `SetEnabled(true)` writes every held line after its bracket and the `[Init]` summary (§5). It is one-shot, an identical held line is held once, and it is bounded at `lib.AT_ENABLE_MAX` (**32**): later lines are dropped and counted in one `[Debug] at-enable queue full` line. Events do not go through it — an event written later lands out of time.

Nothing is remembered while logging is off. `Clear()` and turning logging on **re-arm** both gates, and each gate is bounded at `lib.GATE_MAX_KEYS` (**256**) keys, past which it is wiped (the cost is a repeated line, never growth for a session). A copy missing `DebugLogGates.lua` builds a console with none of the four, which is one more reason the whole folder is vendored (§1). §8 and §9 say when a host reaches for them.

### 2. Monospace font (from the shared media library)

The **font path is the host's to hand over**, because only the host knows which addon folder the library was vendored into; the library takes the path and uses it for the log, the line counter, and the copy box.

**The face itself is no longer the addon's to ship.** JetBrains Mono moved into the vendored payload at `libs/LibKa0s/media/fonts/` in **LibKa0s v1.9.0** (library-stack-§8), so an addon resolves it through `NS.MediaFont("JetBrains Mono")` — or `Media.Font(addonName, …)` directly — and **MUST NOT** carry a second copy under its own `media/fonts/` (layout-§3, anti-patterns #63). Registration moved with it: `Media.RegisterLSM(addonName)` puts the face into LibSharedMedia under one key for the whole collection, which is what stops two addons registering the same name against two different paths. The rules below are otherwise unchanged, and an addon that has not yet re-vendored still satisfies them the old way.

- The console log **MUST** render in a **monospace** font so timestamps and tags line up. The **Ka0s reference font is JetBrains Mono (Regular, OFL)**, shipped in the library payload as `libs/LibKa0s/media/fonts/JetBrainsMono-Regular.ttf` with its `OFL.txt` beside it, rather than depending on a user-installed font. Expose the resolved path as a constant (e.g. `NS.Constants.FONT_MONO`) and let `Media.RegisterLSM` do the LibSharedMedia registration. **The fallback MUST be a real client font** (e.g. `Fonts\ARIALN.TTF` or `STANDARD_TEXT_FONT`), never `nil` and never a path into a payload that may be absent: `SetFont` accepts a path to a file that is not there, fails to load it, and the text simply does not draw.
- **MUST** hand that path to the library as the descriptor's `font`. **10pt is the reference size** and is the library's default; pass `fontSize` only to deviate. The addon **MUST NOT** call `SetFont` on the console's own regions — one font decision, applied by the library to both the log and the copy box, is what keeps the copied view matching the console.
- **Sanctioned styling exception (not a deviation).** This vendored monospace font is the addon's **one deliberate departure from Blizzard-default fonts**, and it is **expected** — a standards audit **MUST NOT** flag the shipped debug console font (nor the addon logo, options-ui-§5 / layout-§3) as non-Blizzard "shipped art." The exception is bounded: a fixed-width font is a hard readability requirement for the aligned `<HH:MM:SS> | [tag] …` columns and Blizzard ships **no** monospace font object, whereas every *other* text surface (options panel, in-window widgets) **MUST** still use stock Blizzard font objects (options-ui font summary) in an addon that has not adopted skins, and the skin's faces through the facade in one that has (skinning), and the console frame is skinned from stock Blizzard textures, or from the owner's skin once adopted (standalone-windows, skinning-§7). The monospace face is never outlined by the skin's *Font outline* (skinning-§3). The font is **developer-facing**; the addon **MAY** pin it by name without offering an in-addon font picker (the LibSharedMedia registration exists to expose it to other addons, not to require configurability).

  **The icon set is the first place to look before either.** Since LibKa0s v1.9.0 the payload also ships an icon catalog (library-stack-§8), so a mark that used to need a font glyph or a Blizzard atlas — a sort arrow, a copy, a bin, a gear — has a shipped white TGA drawn to be legible at header sizes. Prefer it. The two allowances below remain for what the catalog does not carry and for marks that must sit **inline with text**.

  **Second sanctioned use — a glyph the default font does not have.** The vendored monospace font **MAY** also be used for an **individual glyph** that WoW's default font lacks and would render as a **box** — e.g. the ▲/▼ (`U+25B2`/`U+25BC`) direction markers in a data table's cell. This is bounded to **glyphs**, never body text: the surrounding label keeps its stock Blizzard font object, and only the glyph's own `FontString` is switched. Prefer this to a texture when the mark must sit **inline with text** — a glyph sits on the label's own baseline (so it is vertically centered by construction) and takes the label's color from the same `SetTextColor` call, whereas Blizzard's arrow textures carry uneven padding (`Arrow-Up-Up`'s art sits low in its canvas, `Arrow-Down-Up`'s high) and visibly misalign against the row. Use a **texture** where the mark is not inline with text, and check the vendored font actually carries the codepoint before relying on it. This is also localization-§7's sanctioned home for a character the skins' display faces cannot draw. An audit **MUST NOT** flag a glyph-scoped use of the vendored font.

### 3. Line format — timestamped, tagged, colored

Every line the library renders follows `<HH:MM:SS> | [<Tag>] <content>`. The format is the **library's**, and that is the point: a log pasted from any Ka0s addon parses the same way by eye.

- The **tag** is the addon's to choose — a single short word, rendered **verbatim** (no padding, no truncation), naming what the line is about: `Loot`, `Cast`, `Attr`, `Open`, `Mail`, … The set is **open**; modules add tags as needed. `Debug` and `Init` are the library's own (§5).
- In the console, the **timestamp is muted steel-blue (`6f8faf`)** and the **`[tag]` is muted tan/gold (`c9a66b`)**; the `|` separator and the content stay the frame's **default color (white)**. (`||` renders one literal pipe inside a color-coded string.) These are the Ka0s Default skin's values. In an addon that has adopted skins the console takes the three from its owner's skin (skinning-§7), and under every skin the timestamp, the tag and the content stay three distinct colors.
- The plain-text **Copy buffer mirrors the same line with no color codes**, so copied logs paste clean.
- The library keeps the two views honest with **two pure formatters** — `lib.FormatPlain(ts, tag, msg)` and `lib.FormatColored(ts, tag, msg)`, frame-free and unit-tested in the library's own suite — so the colored string cannot drift from the plain one. They are exposed on the instance for tests that need them.
- The addon **MUST NOT** redefine, wrap, or hand-copy those formatters, and **MUST NOT** reproduce their color codes in a fallback stub (§7). Copying the exact strings whose seven-way drift this extraction exists to end is the one duplicate testing-§8 most specifically forbids.

### 4. The sink

```lua
NS.Debug("Loot", "%s x%d", name, qty)     -- NS.Debug = NS.DebugLog.Debug, bound at setup (§1)
```

- **MUST** call the library's gated sink at every trace site. It is a **plain, dot-callable function** and it is **zero-allocation when off**: the gate is the first thing it does, before any `string.format`, concat, or table build. This is the same gating discipline the performance bracket follows (performance-§2).
- The **tag is the first argument** so every call site self-documents its category.
- **MUST NOT** build the message before the call. `NS.Debug("Loot", "%s x%d", name, qty)` defers the formatting behind the gate; `NS.Debug("Loot", ("%s x%d"):format(name, qty))` pays for it on every pass forever, gate or no gate.
- Every logged value is **secret-safe** (events-frames-taint-§8): the library routes each vararg through the descriptor's `safeToString` — `LibKa0s-Core-1.0`'s `SafeToString` by default, which probes `table.concat` rather than `..`, because a `..` probe wrongly passes secrets through. This is why the sink is the library's and not a local `string.format` at the call site: an unguarded combat-protected absorb/health total raises the instant it is logged, and a sink on a repeating ticker then freezes the feature until `/reload`.
- The instance also exposes an **ungated raw append**, `NS.DebugLog:Add(tag, msg)`. It exists for the lines that **must** land regardless of the flag (§5's disable bracket) and for an explicit user-initiated diagnostic run (§12, §14). Ordinary tracing **MUST NOT** use it — an ungated trace on a hot path is a cost paid forever.
- **MUST** ship the diagnostics dump (§14). **MAY** support further structured dump verbs (`/<slash> debug <topic>`) for large addons; `diagnostics` is the one topic that is reserved and mandatory.

**The library's own lines go through the host's sink (MUST, from `LibKa0s v1.65.0`).** Several `LibKa0s` modules decide things a support read of the log needs — a verb refused, a write refused under the combat lock, a stand-down edge — and only the module knows it decided them. Each takes the host's gated sink the same way, as the descriptor field **`debug(tag, message)`**, and writes its own line through it; a descriptor without `debug` keeps that module silent, as before v1.65.0. Nothing printed to chat moves either way.

| Module (from) | Tag | What it writes |
|---|---|---|
| `LibKa0s-Slash-1.0` (Slash minor 18) | `Cmd` | one line per refusal the dispatcher decides, after its chat line: `refused <verb>[ <arg>]: <guard>` — the disabled gate, an unknown verb, `get` / `set` / `reset` usage and not-found, a parse or write refusal, a reset with no default, and the `profile` verb's unavailable, already-current, in-combat and unknown-profile refusals |
| `LibKa0s-Options-1.0` (Options minor 27) | `Cfg` | one line per act the combat lock refuses, `<what> refused (in combat)` — a write, a page's Defaults, *Reset all settings*, a toggle, a tab, the nav rail, a banner control, an id list change, a page shown under the lock — once per text per combat; and `register parked (in combat)` with its `register flushed (combat ended)` |
| `LibKa0s-Launcher-1.0` (Launcher minor 5) | `Launcher` | its events on `debug` (shown, hidden, a menu refusal, a raising accessor); its four **state** lines — a broker library absent, no minimap table, `registered` — on the separate field **`debugAtEnable(tag, message)`**, so they land when logging is next turned on (§1) |
| `LibKa0s-Lifecycle-1.0` (Lifecycle minor 3) | `Lifecycle` | one line per edge, before the host's callback runs: `stood down: added <key> (holds: <set>)`, `stood up: released <key> (holds: none)`; a call that fires no edge writes nothing |

- The host **MUST** pass `debug` to **every** `LibKa0s` descriptor that takes it — today Slash, Options, Launcher and Lifecycle (the Perf harness's ungated `log` is §12's, not this field) — each the gated sink itself or a thin call-time forwarder onto it, `debug = function(tag, msg) NS.Debug(tag, msg) end` — never the ungated `Add` and never the chat printer — and **SHOULD** pass the Launcher's `debugAtEnable` onto the console's queue, `function(tag, msg) NS.DebugLog.DebugAtEnable(tag, "%s", msg) end`. The message arrives formatted, so the forwarder adds no format arguments to it. Without the field the library's line is not written, and a support read misses exactly the refusals and edges §8 asks for.
- The host **MUST NOT** write a duplicate of a line the library writes. A host's own stand-down / stand-up line in its Lifecycle callbacks, a Slash refusal the host logs itself or recognizes by matching the chat line, a host `[Cfg]` line for a write the combat lock refused: each is one event logged twice, and the second copy is the host's to delete. A host line that adds what the library's cannot know — which of the addon's own modules stood down, how many rebuilds a flush replayed — is not a duplicate.
- **On a vendor older than `LibKa0s v1.65.0`** the fields do not exist, a passed `debug` is read by nothing, and the host's own line is the only line there is: keeping it is correct until the re-vendor, and the re-vendor is the item, not a finding under this bullet.

### 5. Enabled-state — the addon's flag, the library's seam

**The flag stays the addon's.** `isEnabled` and `setEnabled` are descriptor callbacks over the host's own `NS.State.debug`; the library never stores a copy, because a second copy is a second truth, and the flag is read by the addon's own show-decision ladder and settings panel as well as by the console.

- **MUST** be **session-only**: default **off**, held in `NS.State.debug` (**never** in SavedVariables), and **reset to off on every `/reload` and fresh login**. *(A persisted debug flag too easily gets left on; persisting it is the documented deviation, not the default.)*
- Logging and the window are **independent** — capture runs even when the console is closed, so a bug can be reproduced first and the log opened after.
- Slash (slash-commands): `/<slash> debug` **toggles the window only** (`NS.DebugLog:Toggle()`, state untouched); `/<slash> debug on` and `/<slash> debug off` route to `NS.DebugLog:SetEnabled(true|false)`; `/<slash> debug diagnostics` runs the diagnostics dump (`NS.DebugLog:RunDiagnostics()`, §14), and the handler tests that word **first**, before `on` / `off` and before the toggle or usage fallback. The verb dispatches through the addon's own ordered `NS.COMMANDS` table like every other verb (slash-commands-§3); the library registers **no** slash command of its own.
- **MUST** route **every** state change through that one `SetEnabled` seam — the slash verb, the title-bar toggle, the diagnostics run's enable (§14), and anything else — so no two paths can diverge. The seam's single write path is: write the host's flag → refresh the header label → print the chat ack → append the console bracket line → on enable, append the `[Init]` summary.
- The **chat ack** is color-coded by the library — **`ON` green (`40ff40`)**, **`OFF` red (`ff4040`)** — e.g. `[XY] debug logging |cff40ff40ON|r`. The addon supplies the `NS.PREFIX`-tagged printer via the descriptor's `print` (slash-commands-§4, events-frames-taint-§8); the coloring of the state word is not the addon's to restyle. The colors mirror the title-bar toggle so the flag reads identically in chat and on the console header.
- A **console line** lands at **both** transitions — `[Debug] logging enabled` / `[Debug] logging disabled`. The disable line is written through the raw append (§4), **not** the gated sink, because the flag has already flipped off by then and the sink would swallow it.
- On **enable**, the library additionally emits the host's one-line **`[Init]` session summary**, immediately after the bracket, tagged `[Init]` and passed through `safeToString`. The addon supplies it as the descriptor's `initSummary` callback — addon **name + version**, **schema/DB version**, **active profile**, e.g. `[Init] KickCD v1.2.0, schema v1, profile 'Default'`. **Only the host can know what it says; only the library knows when it lands.** It rides enable rather than login because the flag is session-only and off at login, so a load-time summary would always be gated off and never render. This satisfies §8's lifecycle boot-summary requirement and makes a pasted log self-identifying without asking the reporter.
- The title bar carries a **state toggle** on the left — **`Debug: ON`** in green, **`Debug: OFF`** in red — clicking it goes through the same `SetEnabled` seam. It is the library's widget; the addon does not draw it.
- The library's `ConsoleCheckbox()` spec toggles the console's **visibility only**, never the flag. A user who closes the console does not expect capture to stop. Pass `onVisibilityChanged` if an open options panel needs to re-read that checkbox when the window is closed by ESC or the slash verb.

### 6. Copy / Clear

The Clear and Copy controls are the library's; this is the behavior they guarantee and why it is shaped this way.

- **Clear** wipes both the visible log and the Copy buffer, and resets the line counter (§11). From DebugLog minor 18 (`LibKa0s v1.65.0`) it also re-arms the change gates (§1) and then calls the descriptor's `onClear()` under `pcall`, for a host that keeps a gate of its own (§9); the at-enable queue is left alone.
- **Copy** opens a read-through multiline `EditBox` pre-filled with the plain buffer and auto-highlighted for `Ctrl+C`, in the same monospace font. **From DebugLog minor 23 (`LibKa0s v1.105.0`) the buffer is plain for every line**, not only the diagnostics report's: `Add` keeps the colored line for the view and stores it in `buffer` with its color, texture, atlas and hyperlink escapes stripped (`||` kept, `|n` a space), so a report line drawn with a colored `[owned]` or `<-- pick` pastes out of Copy as words, not `|cff…|r` escapes. A host test that pins a color reads it through the view, never through `buffer`. This is the library's guarantee and an addon writes nothing for it. WoW exposes **no clipboard API** — the user's `Ctrl+C` inside an `EditBox` is the only copy path, so a button alone cannot write the OS clipboard. *(The color-vs-clean-copy split is deliberate: the `ScrollingMessageFrame` gives the colored live view, the `EditBox` gives code-free copies — one widget cannot do both, since selecting color-coded text copies its `|c…|r` escapes.)*

### 7. Fallback — the stub when the library is absent

A missing vendored library **MUST NOT** error at load, and **MUST NOT** silently break the addon's own function.

- **MUST** fall back, in `core/DebugLogSetup.lua`, to a stub carrying **every member the addon actually calls** — the bare `Debug` sink, `Add`, `SetEnabled`, `IsEnabled`, `Show`/`Hide`/`Toggle`/`IsShown`, `Clear`, `ConsoleCheckbox`, `RunDiagnostics` (which answers with the library-absent line, §14), the raw `buffer`, from `LibKa0s v1.65.0` the gates and queue the addon calls — `DebugOnce`, `DebugChanged`, `DebugForget`, `DebugAtEnable`, each answering `false` or nothing (a stub under the kit's `assertSurfaceParity` gains all four or names them in its `ignore` list, because the by-name form reads the live instance), from `LibKa0s v1.105.0` `Report` (the report streamed to chat, no pointer) and `Serialize` (§15), which a by-name parity stub gains at the re-vendor whether or not the addon has adopted the seam — and whatever else the slash layer, the settings page and any shared module reach for. A stub that omits a member is not a fallback — it is a crash moved to a rarer code path.
- The stub **MUST** still flip the flag and still print the ack. `NS.State.debug` is the addon's, not the library's, and a user who types `/<slash> debug on` must not be told nothing happened. What is lost is the **window**, and the stub **SHOULD** say so once, honestly, through the addon's printer — once, not per call.
- The stub **MUST NOT** re-implement the formatters or the line format (§3).
- **Utility addons with no on-screen window MAY** fall back to `NS.PREFIX`-tagged chat output instead of a console; any addon that *has* a main window (standalone-windows) **MUST** use the console.
- The degraded path **MUST** be verified by **actually loading the addon with the lib missing**, not by hand-stubbing the member under test (testing-§8).

Note: user-facing chat messages (help index, command acks, errors) still go to chat through the shared `NS.Print` printer with `NS.PREFIX` (slash-commands-§4; the same single-seam, secret-safe rules apply — events-frames-taint-§8) — that ordinary chat seam is separate from the debug console.

### 8. Coverage — trace the main functional flows (MUST)

Sections 1–7 govern the console's **wiring**; this section governs its **content**, and content is the part no library can supply. Debug **MUST**
trace the addon's **main functional flows**, so a log read back after a repro tells the story of
what the addon did — not just that it loaded. At minimum:

- **Lifecycle** — the one-line **`[Init]` session summary** (addon + version, schema/DB version,
  active profile, and any record/row count), supplied as the descriptor's `initSummary` and emitted
  by the library **on enable** rather than at load, because the flag is off at login (§5); schema
  **migration** (only when one actually runs); and retention/**prune**.
- **The core capture / compute flow** — the addon's reason for existing (e.g. an item recorded,
  a cast resolved, a bar shown), including the **not-recorded / no-op decisions** that explain a
  *missing* entry (why a loot line was skipped, why a value was ignored). A log that shows only
  successes can't explain the bug the user is reporting.
- **All data mutations** — user-initiated purge/delete and any bulk rewrite of stored data. For
  architecture-§5's named non-setting state §10 decides: a purge, *forget* or delete of learned or
  recorded data is traced here, and a reset of geometry or of a remembered view is a **MAY**.
- **View open / recompute** — the main window opening, tab switches, and each table/analytics
  **recompute**, as a single summary line (see §9).
- **Every settings change** — see §10.

**Diagnosis** — what a support read of the log needs, beyond the flows above. The flows say what
the addon *did*; a bug report is usually about why it did something else, and that answer lives in
the state around the flow. Where the addon has them, the log **MUST** also carry:

- **State edges** the addon reacts to — combat in and out, the addon-restriction / secret-value
  state (`ADDON_RESTRICTION_STATE_CHANGED`), a loading screen or a zone or instance change, a group
  roster change, a spec change, and the addon's own enable and stand-down transitions. **One line
  per edge**, naming the state the addon took from it (`[Combat] entered: repaint held`,
  `[State] restriction on: secret reads parked`). An edge the addon does not react to needs no
  line. The stand-down and stand-up edges of `LibKa0s-Lifecycle-1.0`'s latch are the library's
  line (§4, *The library's own lines*); the host names only what it took from the edge that the
  library's line does not.
- **Deferred work** — when work is **held**, and why (combat, a secret value, a lockdown, a
  dependency not loaded yet), and when it is **flushed**, and how much (`flushed 3 held rebuilds`).
  A held-then-never-flushed state **MUST** be visible in the log: a hold line with no flush line
  after it is the evidence. A settings registration the combat lock parks, and its flush, are the
  options library's lines (§4).
- **Refusals and no-ops, with the reason** — a command refused, a write rejected, an event ignored
  because a guard said no. The line **names the guard** (`[Cmd] reset refused: in combat`): the
  report is "nothing happened", and the guard is the answer. A refusal a `LibKa0s` module decides
  — the slash dispatcher's, the combat lock's — is the library's line, written through the sink the
  host passes (§4); the host writes the refusals its own code decides.
- **Dependencies** — an optional library or companion addon found or missing, logged **once, at
  enable**, not on every call that consults it. The flag is off at login (§5), so a line written
  through the gated sink at `OnEnable` never lands: such a state line **SHOULD** go through the
  console's at-enable queue, `DebugAtEnable` (§1), which holds it until logging is turned on, as the
  Launcher's state lines do through `debugAtEnable` (§4).
- **Errors caught** by a `pcall` the addon owns — the site and the message, **once per distinct
  error**, so an error a repeating path swallows on every pass is one line, not a wall of them.

The checklist adds lines; it does not change their shape. Each is still **one gated line per
event**, tagged (§3), with its string-building behind the gate (§4).

Each flow event is **one gated line**, tagged (§3). Coverage is judged by *"could I reconstruct
what happened from the log?"*, not by line count — which §9 then bounds from the other side.

**Not traced on purpose (v2.151.0).** Which functional flows are worth a line is the addon's own call
(*Adoption strength*, above). A flow the owner rules out **MUST** be listed in `docs/debug.md` under
`## Not traced on purpose`, with the reason and the date of the ruling; a flow listed there is not a
finding. The list covers flows only: it excuses no item of the diagnosis checklist the addon has, and no
other rule of this section. `/dev-copilot:wow-debug-coverage` checks an addon against §4, §8 to §10 and
§14, in a dated `docs/debug-coverage/<date>/` bundle, and each release reads it (releasing-§2.B18, W7).

### 9. Coalescing — one summary line per pass, never per item (MUST NOT)

A debug sink on a **repeating path** (a bag scan, a loot window's slots, a table re-render on every
filter keystroke, a per-frame tick) **MUST NOT** emit one line per item/slot/frame. It **MUST**
collapse to **one summary line per pass**, carrying the counts and the scanned/affected detail in
that single line — e.g. `Scanned 42 items, 3 new` with the id lists appended, or
`rendered 84/1423 rows (group=zone, sort=date desc, filters=2)`. The per-item trace is spam: it
buries the signal, and on a hot path it is a measurable cost **even gated**. The buffer is capped at
3000 lines (§1), so per-item spam does not merely bury the signal — it **evicts** it.

The string-building for the summary **MUST** stay behind the debug gate (the zero-alloc rule, §4):
build the id lists / counts / `table.concat` only when debug is on, never before the gate.
*(Reference pattern in the collection: an auto-discovery pass that fired one "no category match"
line per bag item on every bag update was collapsed to a single tagged summary line per pass —
the scanned + newly-discovered id lists in one line — with the per-item zero-match trace dropped
and all list-building moved behind the gate.)*

**Quiet steady state (MUST NOT).** One line per pass is still a line too many when the pass
changed nothing. A repeating path — a timer, an `OnUpdate`, a ticker, an event that fires many
times a second in combat — **MUST NOT** log when nothing it reports has changed. It logs **on
change of its own summary**: build the summary behind the gate, compare it with the last one
logged, and write it only when the two differ. A path that also needs to show it is alive **MAY**
instead log at most **once per stated interval, with a count** (`render: 214 passes in 30 s, no
change`). Change-gating is the default: a change-gated line carries every real change and nothing
else, while a throttle can drop the one change that mattered inside its window.

- The console's repeat folding (`(xN)`) **does not satisfy this.** It shortens runs of identical
  lines; it does not stop them. A folded pair every few seconds for a whole dungeon is still a
  steady stream, and it still **evicts** the lines that matter from the 3000-line buffer (§1)
  before the reporter reaches Copy (anti-patterns #91).
- A per-pass line **whose content changes on each pass** — a real recompute, with new counts — is
  not steady state, and stays compliant under the rule above.
- The comparison is part of the summary's cost, so it sits **behind the gate** too: with logging
  off, the path neither builds nor compares anything (§4).
- **Use the console's gates (SHOULD, from `LibKa0s v1.65.0`).** A *log on change* line
  **SHOULD** be `DebugChanged(key, tag, fmt, ...)` and a *log once* line `DebugOnce(key, tag, fmt,
  ...)` (§1), not a hand-rolled memo: both keep the comparison behind the gate, and `Clear()` and
  turning logging on re-arm them, so the first pass after a Clear writes its line where a host memo
  would stay silent over an empty console. A host that keeps a gate of its own **SHOULD** re-arm it
  from the DebugLog descriptor's `onClear` (§6).

### 10. Settings changes — log once, at the single write seam (MUST)

Every settings mutation **MUST** be logged **once**, at the schema's single write seam
(schema-as-single-source, architecture; the `Set` path), as `[Set] <path> = <value>`. Downstream
reactors — modules handling the settings-changed message — **MUST NOT** re-echo the same change: a
second `[Cfg] …` line restating a value the `[Set]` line already showed is redundant spam. A
reactor logs **only** a *material effect* the reader cannot infer from the `[Set]` line (e.g.
"capture disabled", "test data swapped in"), never a restatement of the new value.

**A runtime-completing stub is outside this section** (options-ui-§1). On a load missing
`LibKa0s-Schema-1.0`, a host's library-absent stub of that shape is the single write seam, and it
logs no `[Set]` line, per row or bulk, and keeps neither the bulk bracket's tally nor the
profile-reset count. A degraded build that writes none of this section's lines through such a stub
is not a finding under this section. The writes, their validation and each row's `onChange` still
complete, and a host whose degraded seam is its own keeps logging as this section writes it.

**A batch through the helper logs per row, unless the act is a bulk copy or reset.** When one act
writes many rows through the helper, the act decides the shape of the log, never the row count:

- **A bulk copy or reset is one `[Set]` line.** An act whose purpose is to rewrite a set of rows
  wholesale — copying one member's or one unit's settings onto another, resetting a page or a
  section to its defaults — **MUST** be logged as **one** debug-logging-§8 flow line, and that line
  **MUST** be a `[Set]` line of the shape `[Set] <act> <scope>: N rows`, such as
  `[Set] copy target→focus: 110 rows` or `[Set] reset Appearance page: 59 rows`. The act **MUST
  NOT** emit a per-row `[Set]` line for any row it writes. **N is the number of rows the act
  actually wrote**, not the number in its scope: a row already at its default, or a session-only
  row the act skips, is not counted. Only the log collapses: validation and each row's `onChange`
  still run per row, and one change notification for the whole batch is fine.
- **Every other batch logs per row.** A batched write that is not a bulk copy or reset logs one
  `[Set] <path> = <value>` per row it writes, even when the batch sends a single change
  notification: a header click that writes the sort column, mode and direction is three `[Set]`
  lines.

*Bulk* is the purpose of the act, not its size: a reset of a two-row section is one line, and a
three-row sort change is three. Where this section's once-per-write line and debug-logging-§8/§9's
one-line bulk rewrite would both apply, this is the rule that decides.

**A profile-wide reset, copy or switch is not a batch through the helper.** When AceDB replaces the
whole profile — `db:ResetProfile()`, a profile copy, a profile switch — that is wholesale
replacement (options-ui-§12, architecture-§5), not a write through the helper, and the per-row
`onChange` clause above does not apply to it. It is logged **once**, by the addon's profile-event
handler, in words chosen by the event: `[Set] reset profile 'Default' to defaults (N rows)`,
`[Set] copied profile 'A' → 'B'`, `switched to profile 'X'`. No bulk bracket adds a second line.
The reset and copy lines carry the `[Set]` tag; a switch rewrites no rows and keeps whatever tag the
addon's profile tracing already uses. The row count is included where it is cheap to know and
**MAY** be omitted otherwise.

**Named non-setting state** (architecture-§5) — geometry only a drag or a resize determines, a
remembered view, learned or recorded data, a vendored library's own writes — is written outside the
`Set` seam and is **not** a setting for this rule: it **SHOULD NOT** be logged per change (a
per-drag position write, or one line per id a scan learns, is noise). A purge, *forget* or delete of
learned or recorded data is a data mutation debug-logging-§8 already traces; a reset of geometry or
of a view **MAY** be traced once and is not required to be. A structural registry's membership
change (architecture-§5) is not a schema-row write either and produces no `[Set]` line; a create or
delete is a functional flow, traced once by the registry writer under debug-logging-§8.

### 11. Scrollbar + line counter — a guarantee, and a hazard for anyone extending it

The log surface carries a **visible scrollbar** and a **line counter**, so the developer can read scroll position and buffer fill at a glance rather than guessing from a wheel-only wall of text. Both are the library's; the addon writes neither, and an audit **MUST NOT** ask for them in the addon's source. What follows is the behavior the library guarantees and the retail hazard that shaped it — still true of anyone extending the library, and the reason the rule is written down rather than left in the code.

- **Scrollbar.** A `ScrollingMessageFrame` has **no native scrollbar** — it is wheel-only — so the console adds a **thin vertical `Slider`** on the log's right edge, synced **both ways** to the log's scroll offset: dragging the thumb scrolls the log, and the mouse wheel moves the thumb. As with the options-panel body (options-ui-§10), the bar is **always shown** and goes **inert** (mouse disabled) when the whole log fits, so the right-edge gutter stays a constant width. The `OnValueChanged` → `SetScrollOffset` path is guarded against re-entrancy with a `_syncing` flag so the two-way sync cannot loop.

- **Scroll API — MUST use the Lua mixin methods.** On current retail the log is the **Lua `ScrollingMessageFrameMixin`**: drive it with **`GetMaxScrollRange()`**, **`GetScrollOffset()`**, **`SetScrollOffset(offset)`** — where **offset `0` = bottom (newest)** and **offset `== maxRange` = top (oldest)** (`ScrollUp` *increases* the offset). The old C getters **`GetNumLinesDisplayed()` / `GetCurrentScroll()` are `nil`** on this mixin and raise *"attempt to call a nil value"* — **MUST NOT** call them (anti-patterns #41). The vertical slider (value `0` = thumb top = oldest) maps as `sliderValue = maxRange − offset` and, on drag, `offset = maxRange − sliderValue`. **Guard method presence** before every call *and* type-check the returns, so a headless test mock — whose stub frame answers with itself — stays a clean no-op rather than a crash.

- **Line counter.** The console's **footer** (standalone-windows, *The footer*: `LibKa0s-Widgets-1.0`'s `Footer`, 24 px, its hairline to the window's edge, from DebugLogWindow minor 5, `LibKa0s v1.105.0`) carries the count as its right text, **`N / MAX lines`**, where `MAX` is `lib.MAX_BUFFER` (3000, §1) and `N` is the current buffered line count; its left text is empty. The counter keeps the **same monospace face** as the log (§2), because the footer has no skin owner to give it a body face, and is drawn in the footer's `text.muted`. It updates on **every append** and resets to `0 / MAX` on Clear (§6). The 700 × 344 default (§1) and the four-line minimum height stay. Before v1.105.0 this was a hand-drawn 16 px status line, a 1px divider plus the right-aligned label, which v2.110.0's footer rule made the library's to move (LibKa0s#90); a console on an older tag is not graded for it, since the console is the library's window, not the addon's.

- **Build order (robustness).** The **initial** scrollbar/counter sync runs at the **end** of the window-build function — after the header, the header refresh, and the `UISpecialFrames` registration — so a frame-API surprise inside the sync can never abort the rest of the console's setup. (A mid-build error otherwise leaves the header label blank and ESC-to-close unregistered, because the build returns early.)

### 12. The console as a host surface for shared windows (MUST)

The performance harness ships its own guided step panel (performance-§4), and that panel is the **library's** frame styled by the **addon**. The same relationship applies to any Ka0s-owned shared module that draws a window.

- The shared module **MUST NOT** assume the console exists. It draws a plain frame when the host supplies no decoration.
- The addon **MUST** decorate the shared window through the **same shared factory** the console uses — `LibKa0s-Core-1.0`'s `MakeCloseButton` and `ApplySkin` — rather than an inline lookalike. Reach `ApplySkin` through Core itself (`LibStub("LibKa0s-Core-1.0", true)`); only `MakeCloseButton` is re-exported on the console instance, and assuming the pair travel together fails at call time inside a decoration hook. Two near-copies of a close button is how a collection ends up with two subtly different close buttons; one factory is why it cannot.
- **The decoration hook builds its close control through the addon's own wrapper (MUST)** — the one-line `MakeCloseButton` passthrough of standalone-windows, which supplies `addonName` — and **MUST NOT** call any factory with two arguments, the console instance's re-export (`NS.DebugLog.MakeCloseButton`) included. That re-export is the same three-argument function; reaching it through the console does not supply the name. This is the measured failure: a perf panel calling `NS.DebugLog.MakeCloseButton(frame, api.Hide)` drew a multiplication sign for as long as it shipped, two inches from a console drawing the collection's mark, with lint clean and every suite green (anti-patterns #65). Prefer the wrapper (`NS.MakeCloseButton`) over the re-export in a hook for exactly this reason — it is the spelling that cannot drop the argument.
- **A hook that exists only to draw a close button SHOULD be deleted.** From `PerfPanel.lua` minor 4 the library's own no-`decorate` path builds the control with the host's name and gets the identical button, so such a hook is a second copy of the library's behavior that can fall behind it — as this one did. Keep `decorate` for chrome the library does not draw.
- The addon **MUST** route the shared module's log output through the **console sink** (§4) and its chat output through the shared printer (events-frames-taint-§8), so a capture's lifecycle lines land in the same timeline as `[Combat]` entered/left. Reconstructing which window a measurement happened in, from memory, afterwards, is guesswork.
- Output from an explicit user-initiated diagnostic run **MUST NOT** depend on the debug flag (§5) — route it through the ungated raw append (§4), so it lands in full whatever the flag reads. The flag exists to keep the addon free when idle; a capture is an explicit action, and a run whose console stays empty because logging happened to be off reads as a broken feature. The run itself **MAY** turn logging on, through the one seam and never off; the diagnostics report does so by default (§14), so the player's next reproduction is traced too.
- Revealing the console is the **host's** call, not the shared module's: the addon supplies a "show my log window" hook the module calls at the few moments that warrant it (a run starting, a report or dump being asked for). A shared module that opens a window on every line it writes will pop a console over the game mid-combat.

### 13. The console draws the collection's marks (MUST)

The console is the surface a user compares across addons most directly — five of them look identical
by design — so it is the surface where a lone addon still drawing words is most visible.

- A host **MUST** pass **`addonName`** (its own folder name, from its first vararg) in the descriptor.
  Given it, the library draws **close, copy and clear** from the shared icon catalog on **both** its
  windows, and from `LibKa0s v1.105.0` a **settings** mark beside the close, in the order
  standalone-windows' *Title-bar controls* fixes (copy · clear · settings · close), which opens the
  addon's settings through the launcher's registered opener, so the addon declares `settings` on its
  `LibKa0s icons:` line; omitted, it draws a multiplication sign and two words, which is also what a host without
  `LibKa0s-Media-1.0` and an install missing the art get. One branch, three cases.
- **MUST NOT** pass the descriptor's `name` field for it. That field seeds the frame globals and only
  *happens* to equal the folder name in most hosts; they are different questions, and a host where
  they diverge hands the library a path into nowhere, which draws nothing and raises nothing.
- **Every title-bar control carries a tooltip, from `LibKa0s v1.105.0`** (owner ruling of smoke round 1,
  2026-11-16, v2.113.0): Copy ("Copy the log"), Clear ("Clear the log"), settings ("Open settings"), the
  Debug toggle ("Turn debug logging on or off"), the Diagnostics link ("Write a diagnostics report to
  this console") and the close ("Close"). The words are the library's `COPY_TIP`, `CLEAR_TIP`,
  `SETTINGS_TIP`, `TOGGLE_TIP` and `DIAGNOSTICS_TIP`, read through `D:Text` on each hover, so the
  descriptor's `L` translates them; the close's is `LibKa0s-Tooltip-1.0`'s `CloseTip`. Each opens
  attached and centered **above** its control (standalone-windows, *Tooltip placement*). The console
  carried no tooltips before, as a recorded exception, because one that shipped for a single release
  was anchored under its control and covered the first line of the log; above the control it covers
  none, so the exception is withdrawn. They are the library's, and an addon **MUST NOT** add, replace or
  re-place one.
- **Colors** follow standalone-windows' *Title-bar controls*: the marks, the close and the Diagnostics
  link rest in `icon.tint` and light `text.link` under the pointer (the close `close.hot`); the Debug
  ON/OFF label keeps its state colors, `sem.on` / `sem.off`.
- Requires **DebugLog minor 10** (LibKa0s v1.10.1). Minor 9 accepted `addonName` but its own close
  forwarder dropped the third argument on the way to `Core.MakeCloseButton`, so the console came out
  with two icons and a multiplication sign — see anti-patterns #64 for the class.

### 14. The diagnostics dump (MUST)

A trace says what the addon did. It rarely says what the addon was working with: which build, which
profile, which settings differ from their defaults, whether the addon was stood down, whether the
player was in combat. Those are the first questions a maintainer asks after reading a pasted log,
and a player answering them from memory, a turn at a time, is how a bug report stalls. The
diagnostics dump answers them in the same window as the trace, so one Copy carries both.

Before this section the collection had three such reports under three spellings (`diagnostics`,
`debug diag`, `debug dump`) and most addons had none. This section makes the report a **MUST** for
**every** Ka0s addon, small ones included, and fixes one spelling.

**Requires `LibKa0s v1.60.0`**: `LibKa0s-DebugLog-1.0` minor 14 with its secondary file
`DebugLogDiagnostics.lua`, and `LibKa0s-Slash-1.0` minor 16. Until an addon has vendored that tag,
its adoption is blocked rather than overdue.

**The two forms, and no third.**

- **MUST** run the report from **exactly two forms**: `/<slash> diagnostics`, a row of the addon's
  `NS.COMMANDS` (slash-commands-§3), and `/<slash> debug diagnostics`, a word of the `debug` verb
  (§5). The addon's long slash alias (for example `/auramaster` beside `/am`) reaches both, as it
  reaches every verb.
- The `debug` handler **MUST** test `diagnostics` **first**, before `on` / `off` and before its
  window toggle or usage fallback. Matching is case-insensitive.
- **MUST NOT** run the report from any other verb or word: no `diag`, `dump`, `dx` or any other
  alias, whether as a `COMMANDS` row, a `debug` word, or an `aliases` entry in the Slash descriptor.
  A retired name (`diag`, `dump`) becomes an **ordinary unknown word**, handled however that addon
  already handles unknown `debug` words (toggle, or usage), with no hint line and no special case.
  A word the dispatcher still recognizes is one edit away from being an alias again.
- Separate topic dumps (`/<slash> debug events`, `/<slash> debug scan` and the like) stay **MAY**
  (§4). They are other topics, not other names for this report, and their content **MAY** be folded
  into the report as sections.

**What the report may touch.**

- **MUST** work while the addon is **disabled or stood down** (slash-commands-§7). `diagnostics` is a
  reserved verb on the live list (slash-commands-§2), so the top-level form answers while disabled
  as well as the `debug` form. The report **reads state only**, its one write being the debug flag
  the run turns on (below): it **MUST NOT** take or release a Lifecycle hold, register an event,
  arm a timer, or stand anything up. While stood down it still runs **every** section; a section
  whose runtime state has been released prints that it is stood down rather than printing empty
  data, and stored configuration prints as normal.
- **MUST** write through the **ungated** sink, `NS.DebugLog:RunDiagnostics()`, which appends through
  the library's raw `Add` path (§4), so the report lands in full whatever the flag reads. This is
  §12's rule for an explicit user-initiated run, applied to the report.
- **Running the report turns debug logging on for the session** (from `LibKa0s v1.64.0`). When the
  flag is off, the run calls the flag's one seam, `SetEnabled(true)` (§5), **before** it writes, so
  the `[Debug] logging enabled` bracket line and the `[Init]` summary land above the report's begin
  marker and the chat ack prints as for `/<slash> debug on`. Both forms and the console's
  **Diagnostics** link (§1) are the same run. The run **never** turns logging off: with the flag
  already on it writes no second enable line, and nothing after the report turns the flag back off.
  The flag stays session-only (§5), so a `/reload` turns it off again. The reason is the bug report's
  own order: a player who ran the report without turning debug on first needs the next reproduction
  traced, and asking them to type a second command is the round trip the report exists to save.
  A vendor older than `LibKa0s v1.64.0` runs the report with the flag left as it was; that is a
  re-vendor item, not a finding against the addon.
- A host **MAY** opt out by passing `diagnosticsEnablesLogging = false` in the DebugLog descriptor;
  the report then lands with logging off and leaves the flag off. Any other value, the field absent
  included, keeps the default. An addon that opts out says so in `docs/debug.md` (below). The
  enable is the **library's**: a host **MUST NOT** call `SetEnabled` around `RunDiagnostics` itself,
  in either form's handler, since a second copy of the rule is one that can drift from the opt-out.
- The report's **sections** read state only, and that includes the flag: a section **MUST NOT**
  call `SetEnabled`, write `NS.State.debug`, or otherwise touch the flag. Only the run changes it,
  and only as above. The identity header's debug-flag field therefore reads the flag as the report
  writes, which is **on** by default.
- **MUST** append and **MUST NOT** clear. Nothing reachable from the report calls `Clear()` (§6).
  The trace the player has just reproduced stays above the report, which is the point of running it
  second.
- **MUST** be **secret-value safe** (events-frames-taint-§8). Every value is stringified through
  `SafeToString` before any format sees it; formats are `%s`-only over pre-stringified arguments;
  every number is tested readable before any arithmetic or comparison; no API known to raise on a
  secret is called while values are secret; and every section runs under its own `pcall`, so a raise
  costs exactly one line, `section <name> failed: <err>`, and the rest of the report still lands.
- The report is read-only and calls no protected API, so it is **safe in combat**. A section that
  cannot read its data in combat says so (`unreadable in combat`) instead of guessing.

**What the report writes.**

- **Markers.** The first line is `[Diag] ==== <BrandName> diagnostics begin ====`. The last line is
  `[Diag] ==== <BrandName> diagnostics end: N line(s) ====`, where `N` counts every report line,
  both markers included. `<BrandName>` is the addon's full brand (`Ka0s Aura Master`, not `AM`), so
  a paste holding reports from several addons can be split, and the end marker proves which report
  finished.
- **Content, in this order:**
  1. the begin marker;
  2. the **identity header**: brand and version; schema version, stored and code; the active profile
     (or `account-wide` for an addon with global settings only); the client build from
     `GetBuildInfo()` (version, build, interface); the locale; the **running** LibKa0s minors, read
     from `LibKa0s-Core-1.0`'s `MODULES` table and labeled *running*, because under LibStub the
     running copy may come from another addon's vendor (the library has no runtime release string,
     so none is printed); and the state flags — stored-enabled, stood-down, Lifecycle holds, the
     debug flag, test mode where the addon has one, `InCombatLockdown()` and
     `UnitAffectingCombat("player")`;
  3. **settings that differ from their defaults**, each as `path = value (default)`, walked over the
     addon's schema, plus the rows the addon names as always printed;
  4. **domain state**: the addon's own sections, which only it can write;
  5. rejected events and any error record the addon keeps;
  6. the `truncated` line, when a cap bit;
  7. the end marker.
- **Nothing is redacted.** Players send the report to the maintainer privately, so it prints whatever
  a maintainer needs to reproduce the bug.
- **Plain text.** Color, texture, atlas and hyperlink escapes are stripped, so the Copy text is clean
  (§6). A value whose escapes **are** the evidence, such as a chat format string, is written with
  every `|` doubled to `||`, which pastes back into `/<slash> set` unchanged.
- **English body.** Report lines are English diagnostic text and do not go through `NS.L`, like trace
  lines (§3). The one chat line below is localized.
- **Reveal, then one chat line.** If the console is hidden, the report shows it. It then prints
  **one** localized, tagged chat line through the addon's printer, giving the line count and naming
  **Copy**. A run that turned logging on has printed the enable's own ack before it (§5); that is
  the seam's line, not a second report line. The README's bug-reporting steps (documentation-§1)
  still tell a player how to open the console, for the player who closed it afterwards.
- **Capped below the buffer.** The report's total stays at or under `lib.DIAG_MAX_LINES`, which the
  library owns and clamps to `lib.MAX_BUFFER - 100`, so the report never evicts itself. Unbounded
  lists carry a per-list cap (40 ids by default; a host **MAY** set its own per list). A capped
  report still ends with the end marker, preceded by
  `truncated: N line(s) omitted, per-list caps hit=yes|no`. The report is guaranteed whole in the
  console; the trace ahead of it is best effort.

**Built on the library.**

- **MUST** build the report on `LibKa0s-DebugLog-1.0`'s helper: the host supplies the descriptor's
  `brandName` and a `diagnostics` function returning its sections, and writes **sections only**. It
  **MUST NOT** hand-roll the line buffer, the per-section `pcall`, the markers, the cap or the `Add`
  loop (anti-patterns #47 and #90). Those are the parts a copy per addon would drift in, and the parts the
  library tests once.
- The library writes around the host's sections: the markers, the library half of the identity
  header (build, locale, debug flag, combat state, running minors, and the host's `initSummary`),
  each section under its own `pcall`, the cap and the `truncated` line. The host's own identity
  section adds schema, profile, Lifecycle holds, stored-enabled, stood-down and test mode.
- `NS.DebugLog:DebugVerb(rest)` routes `diagnostics`, `on` and `off` and returns `false` for any
  other word, so a host keeps its own fallback and topic words. A host **MAY** use it; the standard
  requires the behavior, not the call.
- **Library absent.** The stub's `RunDiagnostics` (§7) prints the collection's library-absent line,
  `L["%s is unavailable: the LibKa0s library did not load."]` with `%s = "/<slash> diagnostics"`,
  writes nothing and returns `0`. A report of hundreds of lines printed to chat instead would be
  worse than none.

**Tested.**

- Every addon's suite **MUST** assert: both markers present; console lines that existed before the
  run survive it (append); with the debug flag off the lines land and the run turns the flag on
  (with the descriptor's `diagnosticsEnablesLogging = false`, the lines land and the flag stays off;
  with the flag already on, no second `[Debug] logging enabled` line is written); the
  report runs while disabled through **both** forms; a raising section costs exactly one line; an
  over-cap report ends with the `truncated` line and then the end marker; a secret mock does not
  raise; and `debug diag` (with the addon's own retired names) does not run the report.
- These contract cases come from the test kit's shared `test_diagnostics_contract.lua`, run against
  the addon's own dispatcher; the addon's suite adds its domain cases. The append, ungated and
  while-disabled steps carry testing-§12 falsification comments, because each is a property a
  careless fake would satisfy by accident.

**Documented.**

- The addon's `docs/debug.md` (documentation-§3) **MUST** document the report: both forms, append
  semantics, that a run turns debug logging on for the session (or that the addon opts out), the
  section list, the caps, and what the report deliberately does not read or call (secret values,
  protected APIs). Each addon's sections differ, and a maintainer reading a pasted report needs that
  page to read it.

### 15. Reports go to the console, with one chat pointer (MUST, v2.113.0, owner ruling of 2026-11-08)

A **report** is any multi-line read-out the player asks for, to inspect or to share: every `dump`
target, every `… list` the addon's own verbs print (other than the reserved `/<slash> list`), the
diagnostics report (§14), perf reports (performance) and anything of the same shape. A report is
tens of lines asked for by name, which is what a chat frame is worst at and the console is for: it
scrolls away under other chat, and a chat line cannot be copied clean. The owner ruled on
2026-11-08 (LibKa0s#79), as written:

> - **Chat**, through the addon's tagged printer: acknowledgments and short answers (one or two lines), refusals and errors (combat, unknown verb, usage, disabled, library missing), the help index, and the reserved `/<slash> list` verb. The owner chose to keep `list` in chat.
> - **Debug console**: every report, meaning any multi-line read-out: every `dump` target, `priority … list`, `aio … list` and similar lists, diagnostics, and perf reports.
> - A report is written **whether or not trace logging is on**. It is not a trace.
> - The console **opens if it is hidden**.
> - Chat gets **exactly one** pointer line naming the report and its line count, for example `dump bags: 23 lines written to the debug console. Use Copy to share it.` This matches the diagnostics report's line.
> - Usage and refusal lines inside a report verb stay in chat and write no report.
> - Without the library, the stub falls back to printing the report in chat, with no pointer.

**The seam is the library's.** From DebugLog minor 23 (`LibKa0s v1.105.0`) the instance carries
**`D:Report(tag, title, fn) -> n`** and **`D:Serialize(value, opts) -> lines`**
(`docs/api/DebugLog/` in the library repo, at that key):

- `fn(out)` writes the body, and the body is collected first, so a refusal that writes nothing
  writes no report and prints nothing; the refusal's own chat line is the verb's, before it.
- The report lands under `tag`, after a `/<slash> <title>` header, through the ungated `Add` (§4):
  it never reads or changes the logging flag (§5). It is capped like the diagnostics report, with a
  truncated line.
- The console is shown if it is hidden, and exactly **one** localized pointer line is printed through
  the descriptor's `print`: `<title>: N lines written to the debug console. Use Copy to share it.`,
  `N` counting the header.
- A body that raises keeps what it collected, gains one `<title> failed: <err>` line, and still
  points.
- `Serialize` renders a value as report lines (sorted keys, indented tables, secret-safe values,
  capped depth, lines and cycles) and writes nothing; its lines go through `Report`'s body.

An addon that has adopted it:

- **MUST** write every report through `D:Report`, and **MUST NOT** print a report to chat, line by
  line or as a table dump. **MUST NOT** call `DevTools_Dump` or any other helper that prints a table
  to the chat frame; `D:Serialize` is the serializer.
- **MUST** keep in chat what the ruling keeps there: acknowledgments and one- or two-line answers,
  refusals, usage and errors (a usage or refusal line inside a report verb included, which writes
  no report), the help index (slash-commands-§4) and the reserved `/<slash> list` (slash-commands-§5).
- **MUST** give its library-absent stub (§7) a `Report` that streams the report to chat with **no**
  pointer, and a `Serialize`. This is the opposite of §14's library-absent rule, on purpose: the
  diagnostics report is hundreds of lines nobody asked to read in chat, while a report is a read-out
  the player asked for by name, and losing it is worse than reading it in chat.
- The diagnostics report keeps §14's own helper and its own pointer line; it is a report under this
  section's definition and already routes as the ruling says.
- The client probe, `/<slash> probe` (slash-commands-§2, v2.127.0), is a report under this section's
  definition: its read-out goes to the console through `D:Report`, with the one pointer line, and
  what it records across a session goes under `db.global.probe`, never in a SavedVariables global of
  its own.

**Tested.** The addon's suite **MUST** carry, per report verb or once against the shared shape: the
report lands with the logging flag off and leaves it off, the console is revealed, exactly one chat
line is printed, a refusal writes nothing to the console, and the stub streams the report to chat.
The ungated and single-pointer cases carry testing-§12 falsification comments.

**Documented.** `docs/debug.md` (documentation-§3) lists the addon's report verbs and says that they
write to the console with one chat pointer.

**When it binds.** Like every v2.113.0 rule, this binds an addon **when it adopts the feature**
(library-stack-§7, *What a re-vendor owes and what adoption owes*): its report verbs move onto
`D:Report` in one change, tracked by LibKa0s#79. A re-vendor to `LibKa0s v1.105.0` alone owes the
stub's two members and nothing under this section, and an addon whose reports still print to chat
before its adoption is not graded for it. A new addon scaffolded on a tag that ships the seam
builds its reports on it from the first commit.
