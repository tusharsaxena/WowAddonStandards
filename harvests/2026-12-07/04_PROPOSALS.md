# Harvest 2026-12-07 — 04 Proposals

Fourteen proposals cleared the three filters (`02_FINDINGS.md`); each was re-checked by grep against the
**v2.126.0** text before it was written here, and nothing v2.126.0 already settled is proposed (D-01, D-02, D-09's
count failure, D-14, the TradeCraft roster row, and the *Further `LibKa0s` modules* / *ForeverDB beyond…*
open-evolutions updates are all settled-by-date). Each proposal names its target (verified paths under
`standards/standards/`), the change (draft text where it is a rule), the evidence count with named repos, the
filter outcome, the bump class and the rollout debt. Three are **ambiguous signals** with both readings and no
pick: **P-05**, **P-06 (b)**, **P-14**. Four ask the owner to **choose among options**: **P-03** (the combat clause),
**P-07**, **P-08**, **P-11**. "Minor" means an addon compliant today can become non-compliant, and the fix is stated;
"patch" means nobody's compliance moves. Three open WowAddonStandards issues are incorporated at the owner's request
(#30 → P-12 a, #11 → P-03, #10 → P-06 a); this run commented on and closed none.

**Release shape if everything is accepted:** one **minor** release (P-03, P-06 a, P-09 b, P-10, P-11 a are minor), the
patch items riding with it. Summary at the end.

---

## P-01 — client-quirks: seven Retail entries, two deepenings, two open probes

**Target.** `standards/standards/client-quirks.md` §2 (*Secret values*), §3 (*Events*), §4 (*Combat and secure
frames*), §5 (*Item, tooltip, enum and realm data*), §6 (*Open probes*). Ripple into forever-quirks-§3 (two
*Retail entry:* pointers, see P-02).

**Change.** Entries in client-quirks-§1's shape (behavior, *Measured*, *Cost*, *Client*, *Do*, *Source*); full drafts
in `03_EVIDENCE.md`, Part A §2, quoted there as A wrote them. Every *Source* line ends "(harvest 2026-12-07)".

| Item | Where | Entry (headline; the full draft is in Part A) | Evidence |
|---|---|---|---|
| Q-R1 | §2, after secret geometry | **While auras are secret, the aura readers raise rather than answer.** `ShouldAurasBeSecret()` is true in every combat context, open world included; `GetAuraDataByIndex`, `GetUnitAuras`, `GetAuraSlots` raise "Auras cannot be accessed when secret while tainted by '<addon>'"; `UNIT_AURA`'s `addedAuras` is secret. *Measured:* 12.1.0 (120100), 2026-09-18, 7,500 calls. *Do:* ask before reading, `pcall` the read and treat failure as "secret now", keep the last plain result, catch up after combat | 2: AM `docs/midnight-quirks.md:276-285` (deepest, measured), OR `modules/States.lua:14`; + QC (source), CM |
| Q-R2 | §2 | **The `C_StringUtil` formatter instances refuse a secret; `AbbreviateNumbers` takes it.** `:FormatNumber` is `AllowedWhenUntainted` and raises; `AbbreviateNumbers` is `AllowedWhenTainted`, takes a `CreateAbbreviateConfig`. *Measured:* owner's in-combat screenshot, 2026-11-13 (12.1.5). *Do:* instance for plain values, `AbbreviateNumbers` for secret; never divide or round a meter value in Lua; an engine binding (`SetApplicationCount`) calls the formatter untainted and is not this case | 2: MM `modules/Format.lua:455-462` (deepest), CT `docs/midnight-quirks.md:253-256` |
| Q-R3 | §5, after the template-less `FontString` entry | **An addon-supplied font file loads lazily, and text drawn before it loads stays blank** (measures 0/nil; a shown frame loads it; `PLAYER_ENTERING_WORLD` fires under the loading screen, `LOADING_SCREEN_DISABLED` at its end). *Measured:* cold-cache A/B, 2026-09-27 (12.1). *Do:* prime every addon font on a shown off-screen frame before drawing, prime again after `LOADING_SCREEN_DISABLED`, read a 0/nil width as "not yet" | 3: AM `docs/midnight-quirks.md:587-639` (deepest), RM `modules/Style.lua:104-105`, DW `modules/CompactGroup.lua:515-516` |
| Q-R4 | §4 + a §6 bullet | **An addon's write to Blizzard's secure surface during boot can taint the game menu's buttons** (`StaticPopupDialogs` at file load, `SecureActionButtonTemplate` or `UISpecialFrames` at login → Logout raises `ADDON_ACTION_FORBIDDEN … 'callback()'`; registering a settings category at login does not). *Measured:* not stamped; reproduced and fixed in two repos. *Do:* create popups, secure buttons and `UISpecialFrames` entries on first use; build a settings canvas body on the frame after its `OnShow`. **§6 bullet:** *The game menu's taint path* — two repos describe callbacks captured once at boot; LH reads Blizzard's source as rebuilding them on every show; a probe that touches the surface after the menu has been shown once settles it | 2: WG `docs/midnight-quirks.md:394-403` (deepest), LKST `settings/Schema.lua:526-532`; contra LH `docs/farm.md:178` |
| Q-R6 | §2, appended to "A secret boolean cannot be tested at all" + a §6 bullet | "A **non-boolean** secret (a string, a number, a table) may be compared with `nil` (`v == nil`, `v ~= nil`): nil-ness is never secret, and five repos build iteration and stale checks on it." **§6 bullet:** *A truth test on a non-boolean secret* — MM records `value or 0` raising on a secret number; PFE and KC branch `if name then` on a possibly secret cast name in shipped combat paths; probe `if s then`, `not s`, `s or 0` in combat on a secret string and a secret number; until then compare with `nil` | 5: MM `docs/ARCHITECTURE.md:250-253` (deepest), CT `core/Secrets.lua:12-13`, OR `core/Secrets.lua:12`, PFE `docs/midnight-quirks.md:270-271`, KC `:349` |
| Q-R7 | §3, `ADDON_RESTRICTION_STATE_CHANGED` entry | Append: "— yet auras, meter values and GUIDs stayed readable out of combat inside the dungeon and between packs of a key; secrecy followed the Combat type (AuraMaster, MultiMeters)." | 2: AM `:285-289` (measured 12.1.0), MM `:324-326` |
| Q-R8 | §3, `client-quirks.md:143` | "`GUILDBANKFRAME_OPENED` registers and never fires" → "`GUILDBANKFRAME_OPENED` and `GUILDBANKFRAME_CLOSED` register and never fire" | 1: BL `docs/midnight-quirks.md:256-257`, the entry's own Source |
| Q-R5 *(weak, optional)* | §4 | **Range checks are refused or secret in combat** (`CheckInteractDistance`, `C_Item.IsItemInRange` blocked on an unattackable unit; `UnitInRange`, `CheckInteractDistance` can answer secret). *Measured:* **not measured** — Blizzard's generated docs, 12.1.5 (build 70783). Accept as a weak entry or hold for a measurement | 3: RM `:258-265`, DW `:279`, PFE `:329` |

Also, as a **lead** only, add to the existing §6 restriction-payload bullet: AM records the payload both ways
(`midnight-quirks.md:286` boolean; `docs/debug.md:290` an `Enum.AddOnRestrictionState` 0/1/2) — Q-C1.

**Filter outcome.** Q-R1, Q-R2, Q-R4 behavior, Q-R6 `== nil`, Q-R7: two-repo bar met. Q-R3: met this pass (one repo on
2026-11-06). Q-R8: deepening of an entry from its own Source repo. Q-R5: meets the count, fails *Measured*. Date filter:
neither catalog changed since v2.117.0, so none settled. Dedup: none in open-evolutions.

**Bump.** **Patch.** client-quirks-§1 calls the catalog "reference data about the game client … not a rule"; no addon's
compliance moves. (Q-R1 and Q-R4 would become **minor** only if lifted into a MUST in events-frames-taint; not proposed.)

**Rollout debt.** Every Retail-carrying addon re-vendors the block (`/dev-copilot:wow-revendor-standards`), 18:
AT, AM, BL, CT, CM, DW, KC, LKST, LH, MM, OR, PM, PFE, PGFE, PC, QC, RM, WG. At the same pass the own-section
restatements of the new entries become D2 prune items (DW `:261` secret geometry is one already).

---

## P-02 — forever-quirks: five entries, a new subsection, the §5 list §1 requires, and the stale name

**Target.** `standards/standards/forever-quirks.md` §2 (table), §3, §4, a **new §5 "Classes, specs and spell ranks"**
with today's §5 (*Open probes and one-repo findings*) becoming **§6**; §1's two "§5" mentions (`:35`, `:41`);
client-quirks-§6's first bullet ("its §5").

**Change.**
- **Q-F1 (§3, new entry; §5 bullet shrinks).** **In combat the damage meter is secret and the casts are not.** *Client:*
  Forever (1.60.1, build 70888). *Measured:* `/ct probe`, four solo fights, 2026-11-11: `totalAmount` secret at combat
  +5 s, plain at combat end +2 s; every `UNIT_SPELLCAST_*` (player and pet) carried a plain spell ID and castGUID; every
  meter spell row's `creatureName` secret. *Retail entry:* client-quirks-§2. The open-probe bullet becomes "Whether a
  pet's GUID is secret in combat on Forever is not measured." (CT `docs/forever-quirks.md:247-271`.)
- **Q-F2 (§3, the `GetBuffDataByIndex` entry).** Replace "(the combat edge is assumed; …)" (`:114`, and the matching
  `:104` sentence where it applies) with CT's measurement: build 71139, 2026-11-26, `GetAuraDataByIndex` raised at every
  index in combat and read plain out of combat; every in-combat `UNIT_AURA` carried the full-update shape. Its
  *Retail entry:* pointer moves from "client-quirks-§2, the secret-value family" to **P-01's Q-R1 entry**.
- **Q-F3 (§3, new entry; §2 row splits).** **A frame anchored to `GameTooltip` can answer a secret width** (build 70888,
  2026-11-12; `GetWidth()` secret after `SetWidth(200)`; arithmetic raised on every hover). *Retail entry:*
  client-quirks-§2, secret geometry. In §2's table the "secret cannot be a table key; … secret geometry" row splits:
  geometry **measured** (§3, 70888), the rest stays *assumed*. (CL `docs/forever-quirks.md:380-384`.)
- **Q-F4 (§3, new entry — only if P-01's Q-R2 is accepted).** The formatter instances raise here too; `AbbreviateNumbers`,
  `FloorToNearestString`, `RoundToNearestString`, `TruncateWhenZero` answer a secret string (build 70888). If Q-R2 is
  declined, Q-F4 is a one-repo bullet in the open-probes list instead. (CT `:287-300`.)
- **New §5, Q-F5 and Q-F6.** **A class has one class-wide spec, and its talent trees are trait groups**
  (`GetSpecializationInfo` → pseudo spec 1485 "Hunter", no icon; `GetNumTalentTabs`/`GetTalentTabInfo` absent; trees are
  `C_Traits` groups; DB2 `ChrSpecialization` one row per class, 1482-1491, 1493 pets; *Do:* key class data by class,
  read trees through trait groups behind feature detection). Two repos: CT `:215-226` (probe, build 70862, deepest), KC
  `:209` (DB2). **Every spell rank is its own spell ID** (Kick 1766-1769; superseded-rank behavior *not measured*; *Do:*
  one row per ability, resolve live to the highest known rank on `SPELLS_CHANGED` / `LEARNED_SPELL_IN_SKILL_LINE`). Two
  repos: KC `:212` (deepest), RM `:215-221`. Full drafts: `03_EVIDENCE.md` Part A, Q-F5 and Q-F6.
- **Q-F7 (§4).** One sentence: a surname cannot hold a hyphen on Forever (the owner, 2026-11-24), which is why a realm
  cut on `-` finds nothing there (LH `:216`).
- **Q-F8 (open-probes list).** "nil out of combat" → "nil in and out of combat (70888)" (CT `:268-269`).
- **The one-repo list §1 requires.** Add each of these to the open-probes list's *One repo, awaiting a second* bullets,
  with build and Source: CL `ToggleCharacter("PaperDollFrame")` taint (70888), CL `SkillFrame` vs `SkillsFrame`; CT
  `curve:Evaluate(secret)` raises (70888), CT `string.format("%d", secret)` secret string (70888; a lead only for
  client-quirks-§6's Retail probe), CT pet folded into the owner's meter source, CT EnemyDamageTaken keyed by
  `sourceCreatureID`; OR ammo slot is a reference; RM nameplate WORLD strata level 100, RM talented `maxRange`, RM 0-0
  melee always in range (the last two moved out of RM's `midnight-quirks.md`); KC class ids skip 6 and 10, KC
  `notInterruptible` nilable (both source); DW `lootListKey`; LH + BL bank-as-bags / keyring / late bank (**one**
  witness: shared port research and rulings, probes unanswered); `TooltipDataProcessor` on Forever (LH, TC, IS,
  unmeasured); which talent event fires (DW vs RM, unmeasured). Eighteen bullets.
- **The stale name.** The six *Source* / attribution uses of "SkillMaster" (`:17`, `:106`, `:116`, `:169`, `:172`,
  `:175`) become **CharacterLedger** (renamed Ka0s Character Ledger in v2.122.2, `b83f039`). The two that quote the
  client's own error text (`:100` "the error as SkillMaster's …", `:111` "tainted by 'SkillMaster'") stay verbatim,
  each with "(recorded before the rename)": rewriting quoted evidence is exactly CL's SM-13 defect (B-06).

**Ripple for engine behaviors both catalogs hold.** Q-R1 ↔ Q-F2 (the aura entry's *Retail entry:*), Q-R2 ↔ Q-F4, Q-F3 ↔
client-quirks-§2 secret geometry, Q-F1 ↔ client-quirks-§2's secret-value family: each Forever entry names its Retail
entry by subsection number and never restates it (forever-quirks-§1); if P-01 lands without P-02 or vice versa, the
pointers are the only text that must still agree.

**Filter outcome.** Q-F1, Q-F3, Q-F4: forever-quirks-§1's one-repo engine bar. Q-F5, Q-F6: new-to-Forever, two repos.
Q-F2, Q-F7, Q-F8, the list and the name: patches. Not settled (catalog unchanged since v2.117.0); no open-evolutions entry.

**Bump.** **Patch** (reference data, as P-01). The §5 → §6 renumber touches two sentences in §1 and one in
client-quirks-§6; no `forever-quirks-§5` citation exists in any live doc of this repo or any addon (grep, 2026-12-07).

**Rollout debt.** The 18 Forever-carrying addons re-vendor: AT, AM, BL, CL, CT, CM, DW, IS, KC, LKST, LH, OR, PM, PFE, PC,
QC, RM, TC. RM moves its two misfiled Forever findings into `docs/forever-quirks.md`.

---

## P-03 — events-frames-taint: a rule for chat an addon sends as the player (closes WowAddonStandards#11 if accepted)

**Target.** `standards/standards/events-frames-taint.md`, a **new §11**, *Chat an addon sends as the player* — appended
rather than inserted after §5, because inserting would renumber §6–§10 and events-frames-taint-§8 alone is cited 15 times
in this repo's live docs and widely in addons. `open-evolutions.md:364` retired; the #49 chat-sender line
(`open-evolutions.md:15`) decided.

**Evidence.** Four senders on two mechanisms: DW (`core/Compat.lua:118`, `modules/Asks.lua`; register row "(no rule
yet)", `docs/ARCHITECTURE.md:578`), MM (`core/Compat.lua:912-915`; `modules/Export.lua:29,710`), CT
(`core/Compat.lua:715-718`; `modules/Share.lua:208-212`), QC (secure macro, `modules/SendEngine.lua:14-16`).
WowAddonStandards#11 (`state:triaged`, `severity:low`, <https://github.com/tusharsaxena/WowAddonStandards/issues/11>)
carries a draft written from DW and MM. Both re-check triggers fired: the entry's "a third addon sends chat" and #49's
"a third addon sends chat through the API with the same resolution" (CT).

**Reconciling #11's draft with the evidence.** #11's seven clauses survive intact (they are the first seven below). The
evidence adds three things #11 does not have: (1) a **second mechanism** — QC's secure macro, which the player's click
runs, so the hardware-event and player-act clauses are met by construction; (2) the **simulator** beside test mode
(preview-mode's no-send contract covers both); (3) **combat** — CT and MM refuse in combat, DW gates on
`InChatMessagingLockdown` only (`core/Compat.lua:231-234`, `modules/Restrictions.lua:82`), QC sends in combat by design.
Note MM's stated reason is the **payload** (its CSV cells would be secret strings, `Export.lua:29-35`), not the send API.

**Draft rule** (events-frames-taint-§11):

> An addon that puts text in a chat channel as the player:
> - **MUST** send through one Compat seam that resolves `C_ChatInfo.SendChatMessage`, else the deprecated global
>   (compat), and **MUST** call it inside `pcall`, so a refusal is a reported failure and never a Lua error.
> - **MUST** send only on a player's act — a click, a key, or a timer draining what one queued — never unprompted.
> - **MUST NOT** send SAY, YELL or CHANNEL from a timer: since 8.2.5 they need a hardware event (SAY and YELL are exempt
>   inside instances; CHANNEL never is). WHISPER, PARTY, RAID and INSTANCE_CHAT may drain from a timer.
> - **MUST** keep each message within 255 bytes and refuse, not truncate, a longer one.
> - **MUST** respect the chat lockdown (`C_ChatInfo.InChatMessagingLockdown()`, a secret answer read as locked) and the
>   restriction state: queue and say so, or refuse and say so; never drop silently.
> - **SHOULD** pace multi-line sends (about one line a second, ChatThrottleLib's budget as the reference), print one
>   confirmation line per send, and guard against repeating one message to one recipient.
> - **MUST** print instead of sending under test mode and the simulator (preview-mode).
> - A **secure-macro sender** (`type=macro`, `macrotext` on a `SecureActionButtonTemplate` the player clicks) meets the
>   seam, player-act and hardware-event clauses by construction and says so in a comment; the length, lockdown and
>   test-mode clauses still bind it.
> - **[combat clause — the owner's choice, below]**
>
> *Why.* Four addons send today, each under rules it wrote for itself, and they already disagree on combat. A line sent
> wrongly is player-visible, names the player, and can be dropped by the server without an error — the failure the
> hardware-event rule describes.

**The combat clause — choose one.**
- **(a) MUST refuse in combat, out loud** (CT, MM practice). A secure-macro sender is exempt (its click is the player's
  own act in combat). Debt: DW checks whether any send path runs in combat; QC is exempt by mechanism.
- **(b) No combat clause** (#11 as drafted, DW practice): the lockdown clause covers what the client refuses, and
  events-frames-taint-§8 already forbids handing a secret anywhere it can raise. Debt: none.
- **(c) MUST refuse while the payload derives from a combat-protected value** (MM's stated reason): "a message built from a
  value §8 names, or from any value `issecretvalue` can answer true for, is not sent while the value can be secret". Debt:
  CT checks its share text's sources; MM complies.

**The #49 chat-sender line — choose one.** (i) Promote a `ChatSender` resolver to `LibKa0s-Compat-1.0` (three
same-resolution copies: DW, MM, CT) — a library change first. (ii) Keep the rejection: its premise ("the fallback rung is
unreachable on every admitted client") still holds, so the seam stays one host line; record CT as the third copy and the
trigger as re-armed on "the send API moves again".

**Filter outcome.** Live: 4 repos; both open-evolutions triggers fired (the entry is retired by the rule, not voted on).
Date: no rule exists at v2.126.0 (grep `SendChatMessage` in `standards/standards/` finds only client-quirks).

**Bump.** **Minor.** An addon that sends chat can become non-compliant. Fixes: route through the seam with `pcall`;
refuse >255 bytes; queue or refuse under lockdown with a printed reason; print under test mode / the simulator; plus the
chosen combat clause. A conformance line in testing's shape (#11's *Tests*): a raising sender leaves the addon running
and the send marked failed; a SAY send from a timer is refused; a 256-byte message is refused; a send under lockdown is
queued or refused with a printed reason.

**Rollout debt.** DW (its "(no rule yet)" row retires or becomes a named deviation), MM, CT, QC: each checked against the
clauses. **Closes WowAddonStandards#11 if accepted** (and retires `open-evolutions.md:364`).

---

## P-04 — performance-§12: "nothing measurable *in combat*", and an out-of-combat capture window (library-first)

**Target.** `standards/standards/performance.md` §12, the `docs/performance.md` bullet (`:376-379`);
`open-evolutions.md`, a new entry.

**Change.**
1. §12's page bullet: "the answer is *"nothing measurable, and here is why we know"*" → "the answer is *"nothing measurable
   **in combat**, and here is why we know"*; the page **MUST** also name any bursty out-of-combat work the sweep found and
   how it was last measured (a `GetAddOnCPUUsage` delta, a review's timing), or say there is none."
2. New open-evolutions entry, *An out-of-combat capture window (recorded, library-first, LibKa0s#5)*: `LibKa0s-Perf-1.0`
   arms only on combat; BankLedger's and LootHistory's real costs are out of combat. When Perf ships a window bounded by
   something else (a bank session, an explicit stop), §12's criterion (b) no longer holds for such addons and each
   exemption gets a re-check.

**Evidence.** BankLedger#9 (wnd, low; "Revisit only if the library grows a non-combat window mode"), `BankLedger/docs/
performance.md:7` (already narrowed to "while you are fighting"), LibKa0s#5 (tri, low; names BL and LH). 2 repos + library.

**Filter outcome.** Live; no open-evolutions match ("out of combat" / "out-of-combat" absent); v2.126.0 did not touch §12.

**Bump.** **Patch.** An existing page saying "nothing measurable" stays acceptable until its next re-check; the new
"name the out-of-combat work" sentence is satisfied by "there is none". (If the owner wants the sentence as an
immediate MUST, it is minor; the fix is one line on the page.)

**Rollout debt.** None required. The §12-exempt pages (BL, LH, PC, WG) pick up the wording at their next edit.

---

## P-05 — localization-§1 vs events-frames-taint-§8: AMBIGUOUS (both readings, no pick)

**Target.** `standards/standards/events-frames-taint.md` §8 (*Outside the trigger set*, `:196-204`) and/or
`standards/standards/localization.md` §1 (`:35`).

**The contradiction (verified at v2.126.0).** localization-§1: route the whole sentence "with a format placeholder"
rather than concatenating fragments. events-frames-taint-§8: outside the trigger set, pre-formatting before the shared
printer is a SHOULD NOT — "Prefer `print("count", n)` over `print(("count %d"):format(n))`". The printer joins and
stringifies its arguments; it does not format. So a translatable chat line must be `NS.Print(L["…%s…"]:format(x))`,
which is the pre-formatting §8 discourages. Neither section names the other.

**Counts.** Pre-formatted `NS.Print` sites in 19 of 21 addons (AT 5, AM 2, BL 3, CT 18, DW 38, IS 8, LKST 10, LH 16, MM 7,
OR 10, PM 3, PFE 5, PGFE 11, PC 18, QC 16, RM 4, CL 11, WG 10, TC 20; CM and KC have no `NS.Print`). AT's §8 finding has
recurred at four audit dates (AT-35 → AT-68 → AT-78 ×2) and no register row can keep up, because every new chat line is
born outside it. 2026-09-22 C7-F08 settled §8's *scale*, not this.

- **Reading A — the SHOULD is wrong for a localized line (patch).** Add to §8's *Outside the trigger set* paragraph: "A
  localized line is the exception to *prefer `print("count", n)`*: `NS.Print(L["…%s…"]:format(x))` with every argument
  addon-owned is the form localization-§1 asks for, and is compliant; inside the trigger set the argument still goes
  through the stringifier first." Nobody's compliance moves; AT's recurring row closes.
- **Reading B — the seam is incomplete (minor, library-first).** `LibKa0s-Core-1.0`'s printer factory gains a format form
  (`NS.Printf(fmt, ...)`, or `NS.Print(fmt, ...)` when `fmt` holds `%`) that secret-stringifies each vararg **then**
  formats, so translation and the guard live in one seam. §8 then reads "format inside the seam, never at the call site",
  and localization-§1's placeholder sentence points at it. Minor once the library ships: the 19 addons migrate call sites
  as a SHOULD (adoption), so no addon becomes non-compliant on the day.

**Rollout debt.** A: none. B: a LibKa0s Core minor; then the sites above as adoption debt.

---

## P-06 — slash-commands-§7: callback registries; the timer MUST many addons fail; SkinSetup extraction

**Target.** `standards/standards/slash-commands.md` §7 (*What MUST stand down*, the `hooksecurefunc` exception, the timer
sentence, conformance step 1); the index blurb (it enumerates "every event, message and bucket registration").

### (a) Callback registries and the one-shot survivor class — minor (closes WowAddonStandards#10 if accepted)

**Evidence.** 4 repos + #10: PFE-12 (Medium, `EventRegistry:RegisterCallback("EditMode.Exit", …)` never undone; fixed
`PartyFrameEnhanced/modules/Providers.lua:381,383`); PGFE C-37 / WowAddonStandards#10 (`state:untriaged`,
`severity:low`, <https://github.com/tusharsaxena/WowAddonStandards/issues/10>; `EllesmereUI.RegisterSkin(..., onFacade)`,
`PremadeGroupsFilterExtension/modules/EUISkin.lua:382-395`, no unregister, body gated on the latch); IS review
(`docs/reviews/2026-11-28/01_FINDINGS.md:143`, `TooltipDataProcessor.AddTooltipPostCall` argued as "the sanctioned
one-way-hook case" — the generalization §7 forbids); TC-16 / TC-16a (Medium, `docs/audits/2026-12-07/02_DEVIATIONS.md:27,39`,
LootHistory and Syndicator registries never unregistered; the conformance suite cannot see them). `slash-commands.md`
has no `RegisterCallback` / `EventRegistry` (grep, v2.126.0).

**Draft.**
> - **Every callback registration on a registry that offers an unregister** — `EventRegistry:RegisterCallback`, a
>   `CallbackRegistryMixin`, another addon's API or `CallbackHandler` registry, `LibSharedMedia`'s `RegisterCallback` —
>   **MUST** be unregistered on stand-down and re-registered on stand-up, exactly like an event.
> - The sanctioned exception widens from `hooksecurefunc` to **a registration the API gives no way to undo**
>   (`hooksecurefunc`, `TooltipDataProcessor.AddTooltipPostCall`, a third-party one-shot such as
>   `EllesmereUI.RegisterSkin`). Its body **MUST** gate on the latch and write, print and show nothing while stood down,
>   and stand-up **MUST** apply what it skipped (#10's wording). The MUST NOT against generalizing the carve-out to
>   anything with a real unregister stays.
> - Conformance step 1's `R_on` includes every callback registration the addon made; a stood-down fire of a one-shot
>   writes no SavedVariables, prints nothing and shows nothing (#10's *Tests*). The kit's mock records
>   `RegisterCallback` / `UnregisterCallback` first (library-first; until then the step is hand-written).

*Why.* Two Medium defects came from the list's silence, and two repos argued their way into a survivor class the text
forbids generalizing, because none existed for the honest case.

**Bump.** **Minor.** Fix: unregister/re-register each undoable callback; gate the body of each one-shot. **Debt:** TC
(TC-16, open). PGFE and IS already gate their one-shots and become compliant by the widened exception; PFE is compliant.

### (b) The timer MUST and the skin-notice retry — AMBIGUOUS (both readings, no pick)

**Evidence.** §7's "Every timer, ticker and `OnUpdate` is canceled … not left armed to wake up and find a flag". The skin
notice's combat retry is `C_Timer.After(NOTICE_RETRY, …)` (no handle, cannot be canceled) inside
`NS.MaybeShowSkinNotice`; its stood-down branch still calls `O.SkinNotice(nil, noticeStore, true)`, which can write
`db.global.skinNotice` (`AbsorbTracker/core/SkinSetup.lua:361-369`). **14 addons carry it today** (grep 2026-12-07): AT
`:369`, AM `:475`, BL `:585`, CT `:562`, CM `:644`, KC `:521`, LH `:573`, MM `:680`, PM `:440`, PFE `:406`, PGFE `:384`, PC
`:405`, QC `:602`, WG `:402`. Found and fixed independently three times (OR-03 → AceTimer; RM-04; DW F-001); OR keeps
`C_Timer.After` only as a no-AceTimer fallback (`OutfitterReborn/core/SkinSetup.lua:412-415`). The library's own contract
says "No timer: a stand-down must leave nothing armed" (`LibKa0s/LibKa0s/OptionsSkinPicker.lua:1329`).

- **Reading A — the collection is non-compliant; the rule is right (patch, no rule change).** Add after the timer sentence:
  "`C_Timer.After` returns no handle, so a callback that can fire after a stand-down **MUST NOT** be armed through it; arm
  it on AceTimer, which `CancelAllTimers` takes, or wait for a tracked combat-end edge." *Debt:* 14 addons, each a few
  lines (OR's AceTimer shape or DW's `NS.SkinPickerCombatEnd` edge) plus a `test_disabled` case that drives
  `MaybeShowSkinNotice` in combat and stands the addon down.
- **Reading B — the rule is over-absolute (patch, loosening).** Grant a one-shot timer the same escape as
  `hooksecurefunc`: a one-shot whose body re-checks the latch first and does nothing — no write, print or show — while
  stood down is compliant. *Note:* this does **not** clear the 14 as written, because their stood-down branch writes
  SavedVariables (step 6's "zero SavedVariables writes"); each still owes a body fix, though a smaller one.

### (c) SkinSetup extraction — vote

`core/SkinSetup.lua` is in 21 of 21 addons (13,735 lines; `NS.ApplySkinIgnore` identical in 15, `NS.ApplySkinChoice` in
14), and B-01 is a defect that spread through that copy unaudited. Record on *A per-addon adoption command* (and the
Skin-host-factory line of *Further `LibKa0s` modules*) as a vote **with a stated cost**: `O.SkinNotice` already answers
`combat` and promises "No timer", so the library can own the combat-end retry on its own tracked edge and the host glue
stops carrying one. Patch (ledger only).

---

## P-07 — a same-day re-run: AUDIT.md vs audit-review-history (pick a rule and a suffix)

**Target.** `AUDIT.md:37`; `standards/standards/audit-review-history.md` (unnumbered; its opening paragraph, `:5`).

**The contradiction.** `AUDIT.md:37`: "if a folder for today already exists, either append to that run or start
tomorrow's". audit-review-history: "a re-run is a **new** folder — **never** edit a prior run". Appending is an edit of a
frozen bundle. Practice took neither branch: `ItemSearch/docs/audits/2026-11-28-2/`, `ItemSearch/docs/reviews/2026-11-28-2/`,
`DropWatcher/docs/reviews/2026-11-28-2/`, `TradeCraft/docs/audits/2026-12-04-v0.2.0/`,
`TradeCraft/docs/reviews/2026-12-04-v0.2.0/` — two spellings across 3 repos, 5 bundles. The re-vendor store already
names its own suffix (`<date>-v<tag>`).

**Options.**
1. **`<YYYY-MM-DD>-2/` (then `-3`, …) only.** `AUDIT.md:37` becomes "write the new run to `<YYYY-MM-DD>-2/` (then `-3`, …);
   never write into a prior run"; audit-review-history says the same for both stores. TC's `-v0.2.0` folders stay as
   frozen history.
2. **`-N` or `-<label>`** (a lowercase label such as a release tag), ordered by `ls` after the bare date; the newest-bundle
   reader takes the last in `ls -v` order.
3. **Bare date only; a second run that day waits for tomorrow.** Matches the frozen rule most strictly, against current
   practice.

Whichever is picked, "append" leaves `AUDIT.md`. The `dev-copilot` plugin's review and audit skills follow the playbook.

**Filter.** Live (3 repos; standard-internal contradiction). **Bump.** **Patch** (no addon fails; existing folders are
frozen and stay). **Debt.** None.

---

## P-08 — documentation-§3 `docs/superpowers/`: a SHOULD with no terminal state (options)

**Target.** `standards/standards/documentation.md` §3, *The shape of `docs/superpowers/`* (`:409-418`).

**Evidence.** A plan/spec pair written **after** v2.102.0 with mismatched topics (CL `plans/2026-11-10-skill-master-v1.md`
vs spec topic `skill-master`; RM `plans/2026-11-18-rangemaster-v0.1.0.md` vs `specs/2026-11-18-rangemaster-design.md`) can
never be fixed: "Files already in the store are history and are **not** renamed." CL SM-08 recurred at 11-10 and 11-28; one
audit offered the forbidden rename (`CharacterLedger/docs/audits/2026-11-10/04_TECHNICAL_DESIGN.md:65`), RM's closed it
"as noted". 2 repos.

**Options.**
1. **Report once.** "A pair that breaks the shape is reported **once**, by the first audit after it is written, as a SHOULD
   the next pair fixes; from then it is history like any older file, and an audit does not file it again." `AUDIT.md`'s
   documentation check reads only store files newer than the previous audit's date.
2. **Allow the rename for files written after v2.102.0.** "not renamed" narrows to files that predate the rule (v2.102.0);
   a later file that breaks the shape **MAY** be renamed with `git mv` once. Fixes the finding, at the cost of breaking
   any cross-repo link to the old name.
3. **Leave as is.** SM-08-style findings recur.

**Bump.** **Patch** (each option loosens or clarifies). **Debt.** Option 2: CL and RM may rename (optional).

---

## P-09 — packaging: the v2.124.0 carve-out matches its reason; developer docs are never shipped

**Target.** `standards/standards/packaging.md` (unnumbered): the template, the strong-form bullet with the v2.124.0
carve-out (`:45`); `AUDIT.md`'s package-ignore check (`:243-296`); `NEW_ADDON_CONTEXT.md`'s `.pkgmeta` template
(`:1430-1452`); the index blurb.

### (a) The carve-out scoped to its own reason — patch (loosening)

**Evidence.** 3 of the 6 post-11-06 audits: DRW-17 "NOT IGNORED — .claude" (an empty, git-ignored `.claude/`), OR-08
"FALSE CLAIM — .claude ignored, no such directory" (the 11-04 fix outliving the directory), TC-22 (a `.superpowers/` whose
`*` file is one level down). v2.124.0's reason — "never tracked, so … no checkout the packager builds from contains it" —
covers all three; its scope (an own `.gitignore` reading `*`) covers none.

**Draft.** Replace the carve-out's scope sentence: "**A root dot-directory git does not track owes no line.** One that no
`git ls-files` entry lives under and that a `.gitignore` excludes — its own, a nested one, or the repo's — is not *present
in the repo* in this bullet's sense: no checkout the packager builds from contains it. It **MAY** carry an ignore line and
**NEED NOT**, and a line for one absent from disk is not a false claim. A tracked dot-directory is still bound." `AUDIT.md`'s
check tests `git ls-files` / `git check-ignore`, not `[ -d … ]`, for these entries.

### (b) `CLAUDE.md` and `DEPENDENCIES.md` in the template — minor

**Evidence.** 18 addons ignore both (e.g. `AbsorbTracker/.pkgmeta:23-28` "CLAUDE.md and DEPENDENCIES.md are developer
documentation; README.md and LICENSE stay"); the template names neither, and the strong form binds only dot-entries, so
the 3 addons scaffolded from the template (IS, CL, TC; `grep -c` 0) ship an agent brief and a toolchain contract to players.
documentation-§1/§2/§7 fix the root at exactly three docs plus `LICENSE` (`README.md`, `CLAUDE.md`, `DEPENDENCIES.md`), so
the packager's view of the root is fully known.

**Draft.** Two unconditional template lines, `- CLAUDE.md` (contributor brief) and `- DEPENDENCIES.md` (contributor
toolchain), and a bullet: "**MUST** ignore every root doc that is not for players — `CLAUDE.md` and `DEPENDENCIES.md`;
`README.md` and `LICENSE` ship." `AUDIT.md` gains `grep -qE '^\s*- (CLAUDE|DEPENDENCIES)\.md' .pkgmeta || echo "NOT IGNORED
— CLAUDE.md / DEPENDENCIES.md"`.

**Bump.** (a) patch; (b) **minor** — an addon shipping either doc becomes non-compliant; the fix is two `.pkgmeta` lines.
**Debt.** (a) none (DW, OR, TC's findings close). (b) IS, CL, TC.

---

## P-10 — lint: the template carries the blanket `ignore` the rule forbids

**Target.** `standards/standards/lint.md` (unnumbered): the template (`:12-15`) and the *MUST NOT … blanket `ignore`*
bullet; `NEW_ADDON_CONTEXT.md:1409`.

**Evidence.** No top-level `ignore` in 18 addons (AT, AM, BL, CT, CM, DW, KC, LKST, LH, MM, OR, PM, PFE, PGFE, PC, QC, RM, WG),
12 of which gate that with a private `tests/test_lintconfig.lua` (12 distinct, 3,399 lines; e.g.
`AbsorbTracker/tests/test_lintconfig.lua:120`); a top-level `ignore = { "212/self", "212/event" }` in the 3 scaffolded from
the template (`ItemSearch/.luacheckrc:7`, `CharacterLedger/.luacheckrc:7`, `TradeCraft/.luacheckrc:7`). **Stated cost:**
`AbsorbTracker/tests/test_lintconfig.lua:13-22` — removing four lines reported 32 findings, 19 of them not conventions.

**Draft.** Delete the template's top-level `ignore` block; put in its place a comment and an example
`files["core/<Addon>.lua"] = { ignore = { "212/self" } }` stanza. Sharpen the bullet: "A top-level `ignore` is a blanket
whatever codes it names, because it reaches every file; a receiver a calling convention forces goes in a per-file stanza."
Mirror in `NEW_ADDON_CONTEXT.md`. The kit gate (a `test_lintconfig` suite with the four checks the 12 copies share) goes on
*Kit gates* (P-13) until it ships.

**Bump.** **Minor.** IS, CL, TC become non-compliant; the fix is moving `212/self` / `212/event` into per-file stanzas or
fixing the code. **Debt.** IS, CL, TC.

---

## P-11 — the `probe` verb and the Forever probe sheet (options)

### (a) Reserve `probe` — minor; choose the placement

**Target.** `standards/standards/slash-commands.md` §2 (*Reserved sub-verbs*, `:40`); debug-logging-§15 (where the report
goes); the index blurb (reserved verb list).

**Evidence.** 8 addons ship an in-game client probe: top-level `probe` in 5 (CL `settings/Slash.lua:56`, CT `:79`, TC `:64`,
CM `:318`, QC `:75`), `debug probe` in 3 (BL `settings/Schema.lua:1074`, KC `core/KickCD.lua:503-504`, LH
`settings/Schema.lua:1427`); outputs differ (debug console, owner JSON, `db.global.probe`, CM's own
`ConsumableMasterProbeDB`). Neither section mentions a probe.

**Draft.** Add `probe` to the reserved sub-verbs: "the in-game check of what this client offers the addon; read-only; its
report goes to the debug console (debug-logging-§15); a probe that records across a session stores under `db.global.probe`,
never in a SavedVariable of its own." **Choose:** (1) **top-level `probe`** (5 of 8; `debug probe` allowed as an alias) —
debt BL, KC, LH add the top-level verb; or (2) **`debug probe`** (keeps the reserved list unchanged; a sub-verb of a reserved
verb) — debt CL, CT, TC, CM, QC move it. Either way CM's `ConsumableMasterProbeDB` needs a move or a register row.

**Bump.** **Minor** (a probe under the other placement, or in its own SavedVariable, becomes non-compliant).

### (b) `docs/forever-probes.md` — codify or fold

**Target.** `standards/standards/documentation.md` §3 (Tier 2 list); forever-quirks-§1's template line
(`forever-quirks.md:59`, "its probe tables"); `CLAUDE.md`'s Tier 2 member list (if codified).

**Evidence.** 4 addons keep `docs/forever-probes.md` in one shape — owner-run, a `Result:` line with date and client build,
"an agent never fills a result" (BL `:7-8`, DW `:6-8`, KC `:9-10`, LH `:9-10`); CL follows the template instead.

- **Codify (patch).** documentation-§3 Tier 2 gains `docs/forever-probes.md`, triggered while a Forever port carries an
  unanswered probe: one entry per probe (the verb, what to read, the code's safe default, a `Result:` line only the owner
  fills, with date and build). forever-quirks-§1's template points there instead of "its probe tables". No addon fails;
  every other addon records it *Not applicable* in its documentation map at its next sync.
- **Fold (minor).** Amend nothing; BL, DW, KC, LH move their sheets into `## <Addon>-specific quirks`.

---

## P-12 — library-stack and neighbors describe what LibKa0s ships (patch bundle; closes WowAddonStandards#30 if (a) is accepted)

Each item re-verified live at v2.126.0; v2.126.0 already did the recount, Recipes and ForeverDB_Full.

- **(a) `PageBanner` acts (D-03 = WowAddonStandards#30, `severity:medium`, untriaged,
  <https://github.com/tusharsaxena/WowAddonStandards/issues/30>).** options-ui-§14 (`options-ui.md:387`): replace the
  *Acts beside the picker on one row* bullet with "`O.PageBanner{ acts = {…} }` draws the picker and up to four acts on the
  band's one row, in equal cells (`MAX_BANNER_ACTS`, OptionsTabs minor 18, `LibKa0s v1.124.0`; `acts` from minor 13,
  `LibKa0s v1.84.0`). A fifth is not drawn and the host is told. A page with more acts takes the `General` escape above."
  Close *A `PageBanner` that takes several acts* (`open-evolutions.md:251-256`) as **Shipped** (two consumers: KC
  `settings/Panel_Render.lua:146`, LH `settings/PanelToasts.lua:226`; its trigger "a second addon's band" fired). A
  `PageHeader` band stays compliant. #30's secondary ask (record v2.125.0's uncut recount in a version) is
  **settled-by-date** by v2.126.0's entry.
- **(b) Compat minor 6 (D-05).** library-stack-§7, the Compat row (`library-stack.md:94`): append "and, from `LibKa0s
  v1.110.0` (Compat minor 6, LibKa0s#101), the per-client container groups and bank readers `ContainerGroups`,
  `CONTAINER_PATTERNS_BY_CLIENT`, `CanViewCharacterBank`, `NumPurchasedBankTabs`, `BankerKind` and
  `UnreadyBankContainers`". Three consumers: BL `core/Compat.lua:129`, LH `core/CompatClient.lua:233`, OR
  `core/Compat.lua:855`. *Why:* a fourth bank reader that cannot find these writes a fifth bag-ID ladder.
- **(c) When a moved-out host original becomes anti-pattern #47 (D-08; optional).** library-stack-§7, *What a re-vendor
  owes and what adoption owes*: "A shape **moved into** the library from a host is owed at **adoption** by its source
  addon, which tracks it as an issue the release names; until then the source's copy is not #47, and it is frozen at the
  library's move rather than regenerated beside the library's (two generated tables at two builds drift by
  construction)." Recipes is already explicit (`library-stack.md:99`, "required of none"); this states the default that
  `:125` (re-vendor binds, for v1.75.0's three) and `:135-143` (adoption binds) imply in opposite directions. Evidence:
  IS `core/RecipeReagentsForever.lua` (build 70938) vs `LibKa0s/LibKa0s/RecipesForever.lua` (71139); IS#8.
- **(d) Anti-pattern #48's stale count, and a check that reads every restatement (D-09 / E10-06).**
  `anti-patterns.md:54`: "Nineteen of LibKa0s's twenty majors — every one except `Core` itself —" → "Twenty-seven of
  LibKa0s's thirty majors — every one except `Core`, `Tooltip` and `TooltipBlock` (library-stack-§7, *Inter-module
  dependencies*) —". `scripts/check-standard.sh`'s `libka0s-counts` widens from its three files to every spelled-out
  "*N* (LibStub )majors" and "*N* of the *M* majors" phrase under `standards/` (excluding `CHANGELOG.md` and the
  `STANDARDS.md` changelog entry), each required to equal the manifest or the stated Core-floor figure; `DEPENDENCIES.md`
  lists the widened check and its injected-defect test (rerun in a throwaway clone, as CLAUDE.md requires). *Why:* v2.126.0
  fixed every restatement by hand and #48 still slipped, which is exactly the class the gate exists for.
- **(e) frame-layering-§6's Feed row (D-06).** `frame-layering.md:119`: "`HIGH` (`lib.STRATA`)" → "`HIGH` (`lib.STRATA`) by
  default; a feed's descriptor `d.strata` overrides it (Feed minor 5, `LibKa0s v1.126.0`)". One consumer (LH, with a
  recorded deviation); folded here because it describes shipped behavior.
- **(f) testing-§15, kit 71's `afterSuite` (D-07).** Name `Kit.run{ afterSuite = fn }` (kit revision 71, `LibKa0s
  v1.128.0`): run after each suite and before the leak gate measures it, the place a suite releases what it built. One
  consumer (LH `tests/run.lua`); folded here as a description of a kit surface (testing-§11 already names kit surfaces).

**Bump.** **Patch** — every item describes shipped behavior or fixes a stale number; nothing compliant stops being so.
**Rollout debt.** None in addons.

---

## P-13 — open-evolutions: votes, new library-first entries, and stale entries brought current

**Target.** `standards/standards/open-evolutions.md` only (patch). Each line names its finding.

**Votes on existing entries (new counts).**
- *Further `LibKa0s` modules* (`:13`, the *Votes* sub-list `:36-43`): keyed combat-end queue **5** (CL new; E2-01);
  `PlainString`/`PlainNumber` **10 repos, 34 definitions**, with the semantic split (`IsSealed` in CT/OR, boolean in CL)
  recorded — now the strongest single-member candidate (E2-03); coalesced refresh ≥6 (E2-02); Name-Realm narrowed to a
  Compat `RecordKey(name, realm)` in the normalized-hyphen shape, Compat minor 4 having absorbed the AceDB shape (E2-09);
  class color by `classFile` 7 (E2-10); testkit — chat capture **absorbed** (kit rev 22; 6 hand captures left as adoption
  debt), `mock_menu.lua` **12** addons plus LibKa0s's own `tests/mock_menu.lua`, whose "one module reads it" premise is
  false collection-wide; deep-equal 5, deep-copy 6, `__deepcopy` still private (E2-05); **GCD-suppression alpha curve**,
  CM + KC line-for-line, bar 1 cleared, ConsumableMaster#26 (medium) declined only for branch scope (C-04, new candidate).
- *A per-addon adoption command* (`:44`): SkinSetup **21 files / 13,735 lines**, with B-01's stated cost (P-06 c).
- *Whether an adopted major needs a full library-absent stub* (`:213`): `SplitPath` **23 definitions in 21 repos** despite
  `Schema.SplitPath`; `HostSchemaStub` 162 identical lines ×3 newest (IS, CL, TC), absent from the context pack (E2-08).
- *Whether an unlock anchor has to be the library's handle* (`:111`): record that `DropRecord` (`WidgetsDragPlace.lua:175`,
  v1.123.0) settles the field name `relPoint`; `relativePoint` (AM, KC, MM, PFE) is now the minority of 16 (E2-04).
- The #49 tooltip-line-reader rejection (`:16`): 5 readers (CL new), semantics still disagree — the rejection holds (E2-11).
- *A shared DB2 reader for seed validation* (`:367`): 13 repos, 18,759 lines of `tools/seeds/` each with its own
  `fetch_table`; dev-copilot#1 still open (E2-13).
- *What performance-§12's re-check trigger should do with a window-bounded ticker* (`:63`): add PanelMaster#31 (a ratified
  performance-§1 row for a player-bounded 10 Hz ticker) as the second instance after WG (C-03).
- *A moved `LibKa0s` tag* (`:365`): re-cut tags re-copied in 19 repos since 2026-11-06 (v1.95.0, v1.105.0, v1.109.0,
  v1.113.0); record that from v1.124.0 the library cuts a patch tag instead (D-11).
- *A pre-clear hook on `RenderTabbedSchema`'s tab switch* (`:363`): still absent at v1.128.0; no new evidence (C-05).

**Stale entries brought current.**
- *Kit gates the audits keep asking for* (`:366`): "Four checks …" → record that toc-file-§5's **path** gate shipped
  (`test_toc_paths.lua`, kit revision 68, wired in 21/21; the annotation half is still read-only); the Slash-stub help row
  has no live instance (DW, PGFE clean); `media/logos/` and "re-vendor implies bundle" are still absent — and key the
  bundle gate on the commit touching `libs/LibKa0s/`, not its subject (CM `20f4c60`, D-15). **Add** as candidates: a
  `test_lintconfig` suite (E10-01, P-10); `test_sample_names` (E10-02, 15 private copies, anti-pattern #128); a mechanical
  `test_doc_shape` (E10-03, 13 private copies); the glyph guard as a suite (E10-05; CT, IS, LKST never call it); the kit
  defaulting `MockClient` to `forever` from a Forever-only TOC (E1-07, IS/CL/TC `tests/client_pin.lua`); a quirks-block
  integrity case, with `/dev-copilot:wow-revendor-standards` writing the body hash into the `BEGIN VENDORED` marker (B-06:
  CL SM-13 falsified quoted evidence, RM-01 dropped the block, no suite noticed); a `Kit.assertStandDown(opts)` helper for
  conformance steps 1–6 (B-08, 5 repos, folds 2026-11-06 F4-05); and the B-09 re-vendor-bundle votes (DW, IS).
- *Further `LibKa0s` modules* / *ForeverDB beyond…*: **settled-by-date (v2.126.0)** — Recipes is listed shipped and Full is
  read; nothing to do.

**New entries (recorded, library-first).**
- *Resize coalescing in `Core.MakeResizable`* (D-04): an additive `layout` field coalesced to one call per rendered frame
  while the grip is held, beside a `redraw` run once on release; CT `modules/Sizing.lua:88` and CL `modules/Chrome.lua:769`
  wrote the same ~60 lines for standalone-windows' *Resizing* MUST; re-check when the field ships, then *Resizing*'s "one
  shared helper per addon" becomes "the library's coalesced arms". A LibKa0s issue is to be filed (none matches).
- *A retired-face map in `LibKa0s-Media-1.0`* (E1-05): 9 byte-identical `NS.RetireFonts` (AT, BL, DW, LH, PM, PFE, PGFE, QC,
  WG) against library-stack-§8's "a saved choice naming a face that did leave needs no migration" (`library-stack.md:574`),
  which is true only of a face retired with no successor. When Media publishes the map and `RetireFaces(t)`, §8's sentence
  becomes "a face retired **to a successor** is migrated through the library's map in the host's migration runner; one
  retired with no successor needs no migration" (minor then; the 9 replace the local function).
- *A first-run preset picker* (E1-06): AM `settings/PresetPicker.lua`, RM `settings/Presets.lua`, LH
  `settings/ToastPresetPicker.lua` (+ `modules/FarmOffer.lua`), 1,882 lines, copied with attribution; re-check at a fourth
  addon or when Options/Widgets offers a picker shell.
- *A library-absent load builder in the kit* (E2-12 / E10-04): `Loader.degraded(opts)` returning `ns, printed, mocks` with
  `libs/LibKa0s` left out, for testing-§8's MUST; 10 distinct `tests/degraded_env.lua` (AT, AM, BL, IS, LH, PM, PFE, RM, CL,
  TC), stated cost `LootHistory/tests/degraded_env.lua:8-10`; when it ships testing-§8 names it.
- *A test-disabled helper* — carried inside *Kit gates* above (B-08), not a separate entry.

**Filter outcome.** Votes are dedups by definition; new entries each carry ≥2 repos or a stated cost. **Bump.** **Patch.**
**Debt.** None.

---

## P-14 — QUESTION: rules no audit has ever cited (category-7 retirement)

**Target.** The seven rules below, in their section files; `AUDIT.md`'s grading guidance if the answer is "reference".

**Evidence.** No citation in any of the 97 audit and 86 review bundles, and each is satisfied by something the library or
the kit carries: line-endings-§4 (binary types marked `binary`: the canonical body `test_eol` checks); launcher-§4 (the icon
is the addon's logo: the Launcher major); savedvariables-§5 (`== nil`, not `or`, since v2.20.0); testing-§15 (bounded runs:
the kit runner); frame-layering-§2 (edit-mode chrome); debug-logging-§13 (the console draws the collection's marks:
library-drawn); options-ui-§23 (one media picker: library-drawn). Tentative for anything older than ~2026-08, because the
July audits cite the retired global numbering. The optional or reference sections (`architecture-§6/§7`,
`library-stack-§2`, `options-ui-§4`, `savedvariables-§3`, `frame-layering-§6`) are uncited by nature; the newest
(`clients-§1/§5/§7/§8`, `client-quirks-§2–§6`, `forever-quirks-§2–§5`, `skinning-§2/§4/§5/§8`, `debug-logging-§15`) are too
young to judge.

- **Reading A — keep them as MUSTs.** A rule nobody breaks costs nothing and protects the day someone hand-rolls the
  surface; the citation count measures the library's success, not the rule's value.
- **Reading B — restate each as "carried by `LibKa0s` / the kit" (reference text).** An audit stops grading what only the
  library or kit can break; the anti-pattern that names the hand-rolled shape (e.g. #47) still catches a fork. `AUDIT.md`
  gains one sentence: a rule marked *carried by the library* is checked by the vendor-sync gate, not graded.

No pick. **Bump.** A: none. B: **patch** (no addon's compliance moves; the protection moves to #47 and testing-§11).

---

## Summary

| # | Proposal | Bump | Evidence | Closes |
|---|---|---|---|---|
| P-01 | client-quirks: Q-R1, Q-R2, Q-R3, Q-R4 (+§6 mechanism probe), Q-R6 (+§6 truthiness probe), Q-R7, Q-R8; Q-R5 optional/weak | patch | 2–5 repos per entry (AM, OR, MM, CT, RM, DW, WG, LKST, PFE, KC, BL) | — |
| P-02 | forever-quirks: Q-F1–Q-F8 (Q-F4 conditional on Q-R2), new §5, 18-bullet one-repo list, SkillMaster → CharacterLedger | patch | CT, CL, KC, RM, LH (+ 9 repos in the list) | forever-quirks-§5 combat probe (3 of 4 items) |
| P-03 | events-frames-taint-§11 chat sent as the player; combat clause a/b/c; #49 promote/keep | **minor** | 4 (DW, MM, CT, QC) + #11 | WowAddonStandards#11; `open-evolutions.md:364` |
| P-04 | performance-§12 "in combat" + out-of-combat window entry | patch | 2 + LibKa0s#5 (BL, LH) | — |
| P-05 | localization-§1 vs events-frames-taint-§8 — **ambiguous** | A patch / B minor (library-first) | 19 addons | AT's recurring §8 row |
| P-06 | (a) callback registries + one-shot survivors; (b) timer MUST — **ambiguous**; (c) SkinSetup vote | (a) **minor**; (b) patch either reading; (c) patch | (a) 4 + #10; (b) 14 carry, 3 found; (c) 21 | WowAddonStandards#10 (a) |
| P-07 | same-day re-run rule + suffix (options 1/2/3) | patch | 3 repos, 5 bundles | — |
| P-08 | superpowers terminal state (options 1/2/3) | patch | 2 (CL, RM) | — |
| P-09 | (a) carve-out by its reason; (b) CLAUDE.md / DEPENDENCIES.md in template | (a) patch; (b) **minor** | (a) 3 (DW, OR, TC); (b) 18 vs 3 | — |
| P-10 | lint template's top-level ignore | **minor** | 18 vs 3, stated cost | — |
| P-11 | (a) reserve `probe` (top-level or `debug probe`); (b) forever-probes codify/fold | (a) **minor**; (b) patch / minor | (a) 8; (b) 4 | — |
| P-12 | PageBanner acts; Compat minor 6; #47 timing (optional); #48 count + wider check; Feed strata; `afterSuite` | patch | 2 / 3 / 1 + library / tooling / 1 / 1 | WowAddonStandards#30; the PageBanner open evolution |
| P-13 | open-evolutions votes, new entries, *Kit gates* current | patch | per line | — |
| P-14 | retire never-cited library-carried MUSTs? — **question** | none / patch | 7 rules, 0 citations in 183 bundles | — |
