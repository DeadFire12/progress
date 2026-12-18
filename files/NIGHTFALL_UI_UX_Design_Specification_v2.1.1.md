# NIGHTFALL Mission Control — UI/UX Design Specification

**Version 2.1.1** — a narrow documentation/mockup clarification pass over v2.1. The four original B-2 corrections and all architecture decisions remain unchanged; this patch clarifies Contract declarations versus implemented capability and marks prototype-only controls.
**Author role:** Lead UI/UX Designer (Claude B); v2.1 corrections: Claude B-2
**Audience:** Claude C (implementer), project owner, Claude A (architect)
**Companion files:** `nightfall_mockup_v2.1.1.html`, `NIGHTFALL_v2.1.1_Correction_Report.md`, `NIGHTFALL_Architecture_to_UI_Crossreference_v2.1.1.md`, `NIGHTFALL_Design_Change_Report.md` (v1→v2, unchanged), `NIGHTFALL_Outstanding_Owner_Decisions.md` (unchanged)

---

## 0. Document control

### 0.1 Status and authority

- This is a **design** document. It does not modify source code, does not implement widgets, does not change the backend and **does not authorize Claude C to begin implementation**. Implementation start is a separate decision by the project owner.
- It supersedes v2.0, the v1 specification and both earlier mockups. v1 layouts, components, tokens and interaction designs are kept wherever they remain compatible; `NIGHTFALL_Design_Change_Report.md` lists what was kept, changed, removed and deferred.
- Authority order when documents disagree: (1) Final Owner Decision Addendum, (2) Owner Decision Addendum, (3) Legacy Pipeline Audit, (4) Architecture Report, (5) this specification. Where this specification restates an architectural fact, the architecture document wins.

### 0.2 What this design is based on

Read in full: `Shared.md` (project brief), `Claude_B.md` (first assignment), `NIGHTFALL_Architecture_Report.md`, `NIGHTFALL_Owner_Decision_Addendum.md`, `NIGHTFALL_Legacy_Pipeline_Audit.md`, `NIGHTFALL_Final_Owner_Decision_Addendum.md`. From the first-pass `project_reference` snapshot I re-checked `agent_contract.py` (Contract 1.1, feature-key map, event schemas), `agent_gui_core.py` (`confirm_action`), `history_ui.py` (memory panel) and `gui_demo_backend.py`.

v2.1 additionally read the 14 source-reference files in the B-2 handoff (`agent_contract.py`, `lily_gui.py`, `lily_audio.py`, `voice_manager.py`, `audio_input.py`, `voice_assistant.py`, `safety.py`, `core/confirm.py`, `nightfall/spending.py`, `nightfall/speech.py`, `nightfall/wakeword.py`, `nightfall/gui_compat/{adapter,core,m_speech}.py`). Source was **read, not run**. `ui.py`, `memory/config_manager.py`, `providers/*` and `core/hotkey.py` were **not** supplied, so anything that depends on them is marked unverified.

### 0.3 Limitations of this design (read before relying on it)

1. **The original GUI reference image was never supplied to me.** The palette follows the written direction only (dark purple and black, cyan and turquoise highlights). It has not been compared with the reference image.
2. **Nothing was run.** No PyQt5, Windows 7, phone, DPAPI or provider test was performed. Every availability statement below is "what the architecture documents and Contract say", and each must still be confirmed by a live `capabilities()` call at runtime.
3. Feature-key strings and method names marked **[C]** were read from `agent_contract.py`. Names marked **[P]** come from Claude A's proposals or are explicitly unnamed. **I have not invented method names and labelled them as existing.** Where no name exists I write *(unnamed)* and Claude A must name it.
4. The exact action names registered in the legacy tool layer, the exact tool classification table and the final confirmation semantics are not known to me and are not designed here (Q1–Q4, Section 12).

### 0.4 Availability tags (used in every table)

| Tag | Meaning | Interface behaviour |
|---|---|---|
| **[C]** | **Existing Contract method or event** in Contract 1.1 (`agent_contract.py`), with a feature key. Availability at runtime still comes from `capabilities()`. | Enabled only when the key reports `available`. |
| **[C~]** | **Existing but incomplete or unverified.** Backend code exists, but the Contract surface is partial, or it lives in the legacy/classic shell, or it has never run on the target hardware. | Shown with a *Limited* or *Unverified* label. The limit is stated in the panel. |
| **[P]** | **Proposed Contract addition.** Does not exist today. Names taken from Claude A's Architecture Report §4.2/4.3 are written as given; anything else is *(unnamed)*. | Panel renders **NOT CONNECTED**. No control implies it works. |
| **[C/N]** | Contract method is declared, but its current implementation returns `NOT_IMPLEMENTED`; the interface contract exists while the capability does not. | Show the method as declared but unavailable; disable its control and state that implementation is absent. |
| **[N]** | **Not implemented.** No Contract method/capability is implemented for this function. | Panel renders **NOT IMPLEMENTED**. |

**Important distinction:** a method can be declared in the Contract and still return `NOT_IMPLEMENTED`. Such a method is not a working capability and does not enable its control. Use **[C/N]** for this declared-but-stubbed state; reserve **[N]** for functionality with no Contract method and no implementation.

A control is enabled only when **every** Contract dependency it lists is `available` at runtime. A feature key reporting `not_implemented` is always shown as NOT CONNECTED or NOT IMPLEMENTED, never as an empty list or a zero.

### 0.5 Control-enablement rule (new in v2.1)

A control that makes something happen (button, toggle, menu item, shortcut) is **enabled only when all three hold**:

1. **The Contract method it calls exists** in Contract 1.1 (`agent_contract.py`). A method that is only *proposed* **[P]**, or that exists only in the classic shell **[C~]**, does not count.
2. **Its feature key is reported `available`** by `capabilities()`. A key that does not appear in the report is treated as `not_implemented`. (Evidence: `capabilities()` in `gui_compat/adapter.py` starts from the keys in `agent_contract.FEATURES`; `tools.dispatch`, `audit.read`, `audit.write`, `devices.list`, `network.status`, `models.hub`, `vision.analyze` and `media.*` are not in `FEATURES` in the supplied Contract.)
3. **No part of the answer path is a direct call** to a legacy service (`svc.*`), a module global, or a classic-only widget.

A control that fails any test may still be **drawn**, so the designed layout stays visible for Claude C and the owner. It is then **disabled, has no handler, takes no default focus, never uses primary styling, and shows a visible reason line** (not only a tooltip). The reason names the missing piece in plain words, for example: "The Contract has no `test_device` method yet." Disabled in this sense is not *Loading* and not *Unavailable*: it is the design saying the backend has not provided what the control needs. This rule governs every control introduced or corrected from v2.1 on. Remaining v2.0 controls are listed in the Correction Report (§7) for a later audit; v2.1 does not change them.

### 0.6 What v2.1 corrects (summary)

| # | Area | v2.0 said | v2.1 says | Where |
|---|---|---|---|---|
| 1 | Microphone | Pill had *Off / Armed / LIVE*; LIVE was "click to stop"; wake toggle "states the microphone will listen"; start-up "must be off". | Capture state is **not reported** by the backend, so the pill reads *Mic: not reported* and LIVE appears only if a backend signal for it ever exists (none does). No stop is promised. Start-up default is not promised. | 4.2, 5.4, 6.5, 6.8, 9, 10, 11.2, 11.3, 13.2, 13.5 |
| 2 | Inference hosts | *Test reachability / Test inference / Test fallback* were three live buttons. | Test reachability and Test inference are drawn **disabled** with a reason; Test fallback is **not drawn**. The four verification states are unchanged; every step reads *Not tested* until a recorded result exists. | 5.7, 6.3, 6.7 |
| 3 | Spending approvals | Lane had Approve / Deny buttons, tagged [C~]. | Lane is **NOT CONNECTED**. Approve **and** Deny are drawn disabled. No direct `svc.*` call. | 5.3, 6.1, 6.8, 11.2 |
| 4 | Tool confirmations | Card had "answer controls"; component was "restyle `ConfirmBanner`". | No answer buttons are drawn or implied. 60 s expiry and the strict rules are preserved as rules. `ConfirmBanner` (90 s, separate mechanism) is **not** the basis. | 5.3, 5.3.2, 6.2, 6.8, 8, 9 |

Evidence for each row is in `NIGHTFALL_v2.1.1_Correction_Report.md`.

---

## 1. Architecture constraints that shape the design

| # | Constraint (source) | Design consequence |
|---|---|---|
| 1 | GUI is **PyQt5**, Python 3.8, Windows 7. Not PyQt6, no QtWebEngine, no charts library (Architecture §8). | Qt-native widgets and `QPainter` only. Sparklines are painted. Fonts: Segoe UI, Consolas (Tahoma fallback for Persian). Icons: bundled SVG through `QtSvg`. |
| 2 | One seam: the **Agent Contract** and `NightfallAgentBackend` adapter. Presentation never imports `nightfall` or the runtime (Architecture §3, §6). | Every status in this document names its Contract call. A status with no call is not displayed. |
| 3 | Existing pages and widgets must be reused (Architecture §2.3, §5). `MissionControlOverlay.register_page`, `BasePanel`, `BackendBridge`, `run_async`, `confirm_action`, the `*_ui.py` pages stay. | Each screen is an arrangement of existing panels plus a few new views. New work is called out as *new*. |
| 4 | Do not edit `ui.py` beyond the shell flag and the legacy shim (Owner Addendum §4 rule 4; Architecture R10). New shell is built **beside** `MainWindow` behind `ui_shell = "classic" \| "mission"`. `JarvisUI` public surface frozen; callbacks adapted by one `LegacyShim`. | Theme tokens live in a **new** module. The classic shell and its `ui.C` palette are untouched. |
| 5 | Pages follow `ModulePage` (`page_id`, `title`, `required_features`, `on_show`, `on_hide`, `reload`). **A hidden page owns no running timer and no repaint loop** (Architecture §5.1, R5). | Every screen declares its `required_features`. Animation pauses on hide and while a local generation is running. |
| 6 | **`tools.dispatch` is unavailable** until ten conditions pass, including real Windows 7 verification (Final Addendum §4). | Typed commands show **CHAT ONLY**. No copy anywhere implies "open notepad" works. |
| 7 | Tool routing is **tool-only, deterministic, default-deny**. Unknown actions are `UNCLASSIFIED`, not routable (Final Addendum O1, §3; owner clarification for Q3). | Security shows unclassified actions as **Unavailable — not yet classified**. No confirm-to-run path exists for them in this design. |
| 8 | **Propose-and-approve** is the authoritative memory path. Legacy memory intents are chat-only. Memory clearing is only the confirmed `clear_shared_memory` (Final Addendum O2). | Memory tab has an approved list plus a proposals inbox; no chat command is presented as saving memory. |
| 9 | **Three approval mechanisms** exist (tool gate, spending gate, task approvals) and must be shown separately, though in one inbox (Architecture R14; Final Addendum). | Section 5.3. |
| 10 | Audit log is **backend-owned, append-only, redacted**. The conversation archive holds only short summaries (Final Addendum O3). | Audit viewer is read-only. Mission Logs and chat never show tool arguments or file contents. |
| 11 | **Release 1 is local-only.** No remote access, no remote-control button, dashboard disabled by default (Owner Addendum D3). | Network page has no remote controls. One static line says remote access is not available in this release. |
| 12 | **Phone is the preferred local inference host; laptop `llama-cli` the fallback.** Fallback behaviour is **unverified** (Owner Addendum D2, concern C). | Four separate verification states, never one "Connected" light (Section 5.7). |
| 13 | Cloud providers optional; vault-only credentials; Gemini held; no key input for Gemini; no pricing unless `pricing_verified` (D4). | Local-only is a first-class state with no setup nag. |
| 14 | No Plan D media, vision or semantic-memory code exists (Architecture §1, §2.6). | Creative Studio and Vision are single NOT IMPLEMENTED panels. |
| 15 | The local engine starts a **process per request**; one local generation at a time (Architecture §2.4, §9). | No Load/Unload controls in release 1. A one-line engine-mode row says so. Four agents are never shown as concurrent. |

---

## 2. Design principles

1. **Status from probes only.** Every status word comes from a Contract result or event. "Connected", "Verified", "Ready" and "Secure" are never decorative.
2. **Unknown is a status.** Unprobed items read *Unknown* or *Unverified*, never green and never "0".
3. **Capabilities decide the screen.** A destination whose features are `not_implemented` still opens, in its designed NOT CONNECTED / NOT IMPLEMENTED state, so the user can see what exists and what does not.
4. **Say what is chat.** While `tools.dispatch` is off, the product says commands are chat only.
5. **Four facts, never one chip** for inference hosts and providers (Section 5.7, 6.3).
6. **Backend enforces, GUI displays.** The GUI never decides whether an action is allowed. It shows the backend's decision and its reason.
7. **Default to the safe answer.** Deny/Cancel has default focus. There is no "Always allow" anywhere in release 1.
8. **No secrets, no sensitive arguments** in any UI string, log row, toast or export.
9. **Limited hardware.** No blur, no continuous animation except the LIVE indicator (which exists only when a backend signal evidences capture; none does today, so nothing animates), no polling (events only), animation paused while a local generation runs.
10. **Reuse before reinvent.** Prefer restyling an existing panel to creating a widget.
11. **Local-first.** Every screen is fully usable with no cloud provider configured.
12. **Do not decide for the owner.** Where the owner has not decided (Q1–Q4), the interface renders whatever the backend supplies and makes no claim of its own.

---

## 3. Design tokens

Implement as one **new** module (e.g. `theme.py`) exposing constants and a stylesheet builder. No colour literals outside it. It does not modify `ui.C`. How the mission theme interacts with `ui.C` / `apply_ui_accent()` / `retheme_all_widgets()` is an implementation decision for Claude C; the design requires only that (a) the default mission palette is the one below, (b) the classic shell is unchanged, (c) an optional accent shift affects `primary*` tokens only. Widgets use stylesheets, not `QPalette` (Architecture §2.1).

### 3.1 Colour

| Token | Value | Use |
|---|---|---|
| `bg0` | `#07050D` | window background |
| `bg1` | `#0D0919` | content area |
| `surface1` | `#141024` | panels, cards |
| `surface2` | `#1B1530` | inputs, table headers, hover |
| `surface3` | `#251D40` | selected row, pressed, menus |
| `border` | `#2E2552` | default 1 px border |
| `borderStrong` | `#43377A` | focused panel, emphasised dividers |
| `primary` | `#8B5CF6` | fills, large accents only (4.4:1 on `surface1`, not for small text) |
| `primaryFill` | `#6D3FE0` | primary button fill, white text 6.1:1 |
| `primaryText` | `#A78BFA` | active labels, links (6.8:1) |
| `cyan` | `#22D3EE` | focus ring, live data, selection accent |
| `turquoise` | `#2DD4BF` | local-mode accent |
| `electric` | `#60A5FA` | API-mode, informational |
| `text1` / `text2` / `text3` | `#EDE9FE` / `#B9B0DC` / `#9A90C4` | primary / secondary (9.1:1) / captions (6.3:1) |
| `disabled` | `#6B6392` | disabled text only, always with a reason line |
| `ok` / `warn` / `error` | `#34D399` / `#FBBF24` / `#F87171` | status, always with icon **and** word |
| `scrim` | `#07050D` at 72% | modal backdrop |

Contrast ratios were computed against the surface tokens. Mode colours: LOCAL turquoise, API electric blue, AUTO purple text with cyan dot — always with the word.

Agent identity colours come from the existing `AgentEmblem.PALETTES` and are used only for the emblem, a 2 px header strip and the selected-card border: Lily `#B58AF5`/`#FF8BCB`, Ultron `#AAB5C2`/`#FF3948`, Shadow `#D6DCE5`/`#F4F6FA`, Jarvis `#42DDF7`/`#A6F5FF`. Ultron's red accent is never used for state text. Agent names are always read from `list_agents` (`display_name`); none is hard-coded.

### 3.2 Typography

| Token | Font | Size/weight | Use |
|---|---|---|---|
| `display` | Segoe UI Semibold | 24 px | page title |
| `h1` / `h2` | Segoe UI Semibold | 18 / 15 px | panel title / section |
| `body` / `small` | Segoe UI | 13 / 12 px | default / table cells |
| `caption` | Segoe UI Semibold | 11 px, uppercase, +4% tracking | field labels, chips |
| `mono` | Consolas | 12 px | paths, IDs, audit rows |

Persian/RTL text uses Segoe UI with Tahoma fallback and a per-block `Qt.RightToLeft` direction; never truncated mid-word.

### 3.3 Spacing, shape, motion

Spacing (4 px base): 4, 8, 12, 16, 24, 32. Radius 6 / 10 / 14. Control height 32 (28 compact). **Glass** is a 1 px border, `surface1` at 92%, and a 1 px 4% top highlight; no blur and no shadow. Focus ring: 2 px `cyan`, 2 px offset, everywhere. Motion: 120 ms / 180 ms ease-out; page cross-fade, panel collapse, chip colour change, progress fill, toast slide, skeleton pulse, LIVE pulse (1.2 s), reactor rotation — all paused when hidden and while a local generation runs, all replaced by instant changes under *Reduce motion* (default on if Windows animations are off). Reactor/avatar repaint capped at 20–30 fps (Architecture §9); typewriter log effect optional and off in Performance mode.

### 3.4 Icons

Bundled SVG, 1.5 px stroke, 16/20/24 px, recoloured by token. Icons never carry meaning alone.

---

## 4. Application shell

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR 48  ◉ NIGHTFALL [Agent ▾] [LOCAL|API|AUTO] [Model chip] ⌕ 🎤 📷 🔔 ◔ │
├────────┬─────────────────────────────────────────────────────────┬───────────┤
│ RAIL   │ BANNERS (demo / mismatch / offline / CHAT ONLY if needed)│ INSPECTOR │
│ 64/200 ├─────────────────────────────────────────────────────────┤ DOCK 320  │
│ 9 items│ PAGE HEADER + PAGE CONTENT (scrolls inside panels)       │ optional  │
│        ├─────────────────────────────────────────────────────────┴───────────┤
│        │ ACTIVITY DOCK 0/160 (collapsed by default)                           │
├────────┴──────────────────────────────────────────────────────────────────────┤
│ STATUS BAR 28: backend · tasks · CPU · RAM · pending approvals                │
└───────────────────────────────────────────────────────────────────────────────┘
```

### 4.1 Shell integration (from the architecture)

| Item | Design |
|---|---|
| Selection of shell | `ui_shell = "classic" \| "mission"`; classic stays default until a parity checklist passes; classic kept for at least one release (Architecture §4.4, §12 step 8). |
| `JarvisUI` | Public properties and signals frozen. `LegacyShim` adapts `on_text_command`, `on_interrupt`, wake and push-to-talk callbacks and `get_plugins`. |
| Pages | Each screen is a `ModulePage`, registered through `register_page(key, title, factory, feature_key)`; overflow pages appear under a tenth **More** item. Hidden pages stop timers (`on_hide`). |
| Threading | Contract calls run on worker threads through `run_async`; events arrive through `BackendBridge` on the GUI thread; the GUI never polls. |
| Fallback | If the adapter fails to connect, `LilyGUI` already falls back to the legacy mode with `NOT CONNECTED`; the mission shell shows the disconnected state and never invents data. |
| Retired in the mission shell | the legacy Gemini `SetupOverlay` (writes plaintext keys), the static HUD tiles ("AI CORE ACTIVE", "SEC CLEARED"), and the HUD's remote-control button. |

### 4.2 Top bar (always visible, never wraps)

| Element | Contract dependency | Key | Today | Interaction | Loading / Error / Unavailable |
|---|---|---|---|---|---|
| Agent selector (emblem, name, state dot) | `list_agents`, `get_agent_statuses`; events `agent_status_changed`, `agent_identity_changed` | `agents.identity`, `agents.status` **[C]** | Available per backend | Changing agent updates header, reactor, chat target and roster together. Names come from the backend. | skeleton dot / "Agents unavailable" with Retry / disabled with reason |
| Mode switch LOCAL / API / AUTO (selected agent) | `get_agent_ai_config`, `set_agent_ai_config`; event `agent_config_changed` | `ai.config` **[C]** | Available; `supported_modes` gates options | Applies, then shows the **effective** value returned. API/AUTO with no READY provider opens the provider chooser and leaves the mode unchanged. | "Applying…" / restore previous + error / option disabled with reason |
| Model chip | `get_agent_ai_config`, `get_agent_statuses`, `get_provider_status` | `ai.config`, `providers.status` **[C]** | Available | Click → Brain Manager. "Fallback active" shown only while `fallback_active` is true. | skeleton / "Unknown" / "No model reported" |
| Search / command palette (Ctrl+K) | `search_conversations` | `history.search` **[C]** | Available | Go to screen, switch agent, search chats. | disabled search with reason |
| **Mic pill** | `get_wake_config`; event `agent_status_changed`. `AgentState.LISTENING` is **not** used as evidence of capture (see 5.4). | `wake.config` **[C]** | Reports the **stored wake setting** only. **Capture state is not reported by the backend.** | Section 5.4. Click opens Voice and Vision. It never starts or stops anything. | "Not reported" (default) / "Unavailable: reason" |
| **Camera pill** | none | `vision.*` **[N]** | **No camera feature exists** | Shows **Camera: not implemented**, never "Off" | static |
| Approvals bell | `approval_requested` event **[C]** (task lane); tool and spending lanes **[P]**, not connected (Section 5.3) | `tasks.approval` **[C]**; `tools.dispatch` **[P]** | Task lane only, until others exist | Opens the approval inbox (Security) | "0" only if lanes are connected; otherwise "Task approvals only" tooltip |
| Connection ring | `adapter_info`, `capabilities`; event `backend_state`, `capabilities_changed` | — **[C]** | Available | Click → connection popover (adapter name/version, contract version, demo flag). | — / Disconnected / Contract mismatch |

**Banners** (under the top bar): `DEMO DATA` for `AdapterInfo.is_demo`; contract mismatch (all features disabled); backend disconnected (last data dimmed with timestamp); and the persistent **CHAT ONLY** notice described in 6.2 while `tools.dispatch` is not `available`.

### 4.3 Navigation rail

Nine fixed destinations, Ctrl+1…9, icon + label (200 px) or icon only (64 px, tooltip, accessible name). Collapses automatically below 1100 px; Ctrl+B toggles.

| # | Key | Label | `required_features` (all needed for full UI) | Today |
|---|---|---|---|---|
| 1 | `overview` | Overview | `agents.status` | **[C]** |
| 2 | `agents` | Agent Center | `agents.messaging`, `agents.status`, `history.browse` | **[C]** (chat view new; tools **[P]**) |
| 3 | `brain` | Brain Manager | `local.registry`, `providers.list` | **[C]**; hosts and package manifest **[P]** |
| 4 | `creative` | Creative Studio | `media.image`, `media.video` | **[N]** |
| 5 | `voice` | Voice and Vision | `stt.*`, `tts.*`, `wake.*`; `vision.analyze` | speech **[C]/[C~]**; vision **[N]** |
| 6 | `workspace` | Workspace | `tasks.workspace`, `memory.shared` | **[C]** |
| 7 | `network` | Network and Devices | `devices.list`, `network.status` | **[P]** (some probes **[C~]**) |
| 8 | `security` | Security Center | `credentials.vault`, `logs.read`; `audit.read`, `tools.dispatch` | partly **[C]**, audit **[P]** |
| 9 | `settings` | Settings and Mission Logs | `logs.read` | **[C]** |

A rail item shows a `warn` dot only for a real attention condition reported by the backend (pending approval, failed provider). A destination whose gating features are all unavailable shows a dash icon, and still opens.

### 4.4 Docking (Design 2, scoped for Qt 5 / Windows 7)

Inspector dock (right, 320 px, collapsible Ctrl+I, resizable 280–480) and Activity dock (bottom, 160 px, collapsed by default, filtered live `log_entry` stream). Panels on Overview and Brain Manager can be hidden/reordered from *Customize layout*; layout persists to the UI settings file. Floating panels are phase 2 and not required.

### 4.5 Responsive rules

Baseline 1366×768, verified at 1920×1080; minimum 1024×640.

| Class | Width | Rail | Inspector | Grid | Control height |
|---|---|---|---|---|---|
| Compact | < 1100 | icons | drawer overlay | 4 col, stacked | 28 |
| Standard | 1100–1599 | labels | docked, collapsible | 8 col | 32 |
| Wide | ≥ 1600 | labels | docked, open | 12 col | 32 |

Top bar never wraps; mic pill and agent selector never collapse. Tables keep a pinned first column and scroll horizontally. Hit targets ≥ 32 px at 100–150% DPI.

### 4.6 Performance rules (design requirements)

Idle CPU target < 3% with no model running (Architecture §9). Performance mode: static avatar, no typewriter, 5 s metric refresh. CPU/RAM bars come from the existing local metrics. **GPU is shown as "not measurable"** on this hardware (the existing probe is NVIDIA-only), never 0%. Log and history views are paged. Pages are created lazily and keep no timers while hidden.

---

## 5. Global patterns

### 5.1 State matrix (every data panel)

One `StatePanel` base; exactly one state at a time, in this priority.

| State | Trigger | Appearance | Controls | Copy |
|---|---|---|---|---|
| **Loading** | call in flight | static skeleton bars (slow pulse unless Reduce motion); spinner only if > 400 ms | disabled; Cancel only where a call is cancellable | "Loading…" |
| **NOT IMPLEMENTED** | key `not_implemented` and tagged **[N]** | dimmed, dashed border, one sentence | none | "NOT IMPLEMENTED — this build has no {feature}." |
| **NOT CONNECTED** | key `not_implemented` and tagged **[P]**/**[C~]** | dimmed, dashed border | none | "NOT CONNECTED — the backend does not provide {feature} yet." |
| **Unavailable** | key `unavailable` | `warn` icon, backend `reason` verbatim | disabled; Retry if retryable | "{reason}" |
| **Demo** | `is_demo` | normal + `DEMO` corner tag | normal | — |
| **Empty** | call ok, zero items | icon + one line + one action | normal | "No tasks yet." |
| **Error** | `Result.ok = false` | `error` left border, user-safe message verbatim, code as caption | Retry if `retryable`; Copy details | contract wording |
| **Offline** | `backend_state` lost | global strip; panels dim to 70% with "last known {time}" | read-only; **approvals cannot be answered** | "Backend disconnected." |
| **Disabled (policy)** | busy, hold, missing precondition | control disabled with a visible reason line | disabled | "Disabled: {reason}" |
| **Stale** | long operation | "updated {n} min ago" + refresh | normal | — |

Rules: exceptions are never displayed — an adapter exception shows only "The backend failed unexpectedly ({ExceptionType})". Provider wording follows the Contract exactly (*QUOTA REACHED*, *PROVIDER UNREACHABLE*, *KEY REJECTED*, *NOT CONFIGURED*, *NOT SAVED – secure credential storage is unavailable*, *NOT ACTIVATED* for Gemini on hold). A provider is "implemented, not live-tested" until one real request has succeeded.

### 5.2 Notifications

Toast (bottom right, 4 s, max 3, errors needing action persist). Banner (persistent conditions). Inline (validation, e.g. `validate_agent_name`). Modal (approvals and destructive confirmations only).

### 5.3 Approvals: three lanes, one inbox

The inbox lists three kinds of request, **visually and verbally distinct**, because they are enforced by different mechanisms and answered differently. The GUI displays and relays; **the backend enforces** each one.

| Lane | What the user is deciding | Enforced by | Time limit (from architecture) | Contract today | Answer path | Availability |
|---|---|---|---|---|---|---|
| **Tool approval** (desktop action) | Whether one specific desktop action may run now | `safety.SafetyGate`, via `route_input` once built | 60 s default (`confirm_ttl_seconds`), single use | **None.** No method, no event, no feature key. In the code the question is a plain string returned by `SafetyGate.request()`; the only answer path is `SafetyGate.handle_reply(text, origin)` with typed or spoken words. A structured carrier (kind `confirmation_requested`, Final Addendum §3) and an answer mechanism are **not specified** (11.3). | Typed or spoken strict words only (5.3.2). **No answer buttons are designed or drawn** until a carrier and an answer method are both specified and implemented. | **[P]** with `tools.dispatch`; the key is absent from the Contract |
| **Spending approval** (external request) | Whether one request may be sent to an external provider | `SpendingGate`, one approval per external request, fail-closed | 120 s (`SpendingGate` default) | **Not in the Contract.** The classic shell calls `backend.svc.decide_spending_approval(approval_id, approved, authority=svc._spending_authority)` directly (`lily_gui.py`). Claude A proposes `respond_spending_approval(approval_id, approved)` and `decide_spending_approval` (Architecture C2/C3); neither exists in Contract 1.1. | **None in the mission shell.** Approve and Deny are both drawn **disabled**, with a reason. No direct service call is permitted. | **[P]**; works only in the classic shell today |
| **Task approval** | Whether a sensitive task may proceed | `TaskService`, user-only approval | per task | Event `approval_requested` **[C]**; `respond_task_approval(task_id, approved, note)` **[C]**; tasks with `state="waiting"` and a `waiting_on` entry of kind `user_approval` | Buttons Approve / Deny + optional note | **[C]** (`tasks.approval`) |

**Card anatomy (all lanes).** Lane badge (TOOL / SPENDING / TASK, with different icon and outline), agent emblem, one-line plain-language summary, details (collapsed), **risk wording supplied by the backend**, requested-at time, **countdown to expiry** where a limit exists, and the answer controls **only for a lane whose answer path exists** (today: the task lane). The spending lane draws Approve and Deny **disabled**; the tool lane draws **no answer controls**. Where answer controls are enabled, default focus is **Deny / Cancel**. There is **no "Always allow", no "Remember this decision"** and no standing grant in release 1.

**Outcomes.** A decided or expired item moves to *Recently decided* with its outcome word from the backend (*Approved, Denied, Expired, Cancelled*) and, when `audit.read` is available, a link to the audit record. An item that disappears for a reason the backend reports (expired, cancelled, superseded) shows that reason; the GUI never invents one.

**Overwrite of an existing file.** The owner decided that overwriting an existing file via the text-file tool requires explicit confirmation (Final Addendum O1). It appears as a **tool approval** card. The risk text ("a file already exists at this path; a timestamped backup is written first") is displayed **only if the backend supplies it**; the GUI has no copy of its own claiming what will be backed up.

**Spending lane while not connected (v2.1).** The lane header reads **SPENDING APPROVAL — NOT CONNECTED**. Both buttons are disabled and a reason line says: "Spending approvals cannot be answered from this shell. The Contract has no spending-approval method yet." No countdown is shown, because no pending record can be read. The interface must not call `svc`, hold the `_spending_authority` token, or reach the legacy overlay. `SpendingGate` is fail-closed (a request that nobody answers ends as `expired` after its timeout, `nightfall/spending.py`), so an unanswerable request is blocked, not allowed. What the user sees in the mission shell while such a request is outstanding is an open question for Claude A/C (12.1, item B).

**Offline.** If the backend is disconnected, pending items stay visible, dimmed, and cannot be answered.

**Unresolved (do not decide in the UI).** Q3 (unclassified actions) and Q4 (scope of a pending confirmation) — see 5.3.1 and Section 12.

#### 5.3.1 Flexibility hooks for Q3 and Q4

- **Q3 — unclassified actions.** Per the owner's clarification, an unclassified action stays **unavailable and non-routable** until its classification is approved. There is no confirm-to-run state, no override, no "run anyway". The classification table renders such actions as *Unavailable — not yet classified*. (Section 6.8.)
- **Q4 — pending-confirmation scope.** The design does not assume per-conversation or global. A tool-approval card is a record with an optional backend-supplied scope. The same card is rendered (a) in the inbox/bell and (b) inline where the request originated. A scope caption ("applies to: …") is shown **only if the backend supplies one**; otherwise nothing is claimed. If the backend reports that a pending request was cancelled because of other activity, that reason is displayed as given.

#### 5.3.2 Tool confirmations: what is preserved, what is not specified (v2.1)

**What exists in the code (read, not run).** `SafetyGate` holds at most one pending action. `request()` returns a string that ends "Type "yes" (or say "confirm") within N seconds … or "no" to cancel." `handle_reply(text, origin)` is the only answer path. Nothing in the Contract carries the question to the GUI and nothing lets the GUI answer it. `SafetyGate.handle_reply(text, origin)` can process strict typed or spoken confirmation words when called by a connected caller, but **the Mission Shell currently has no connected route from its composer to that method**. In the connected path today, `LilyGUI.submit` hands composer text to `send_user_message`; therefore typed confirmation words entered in the Mission Shell remain chat messages and **no tool confirmation can appear or be answered there at present**.

**Rules preserved exactly (from `safety.py`; the GUI shows the backend's instruction text and never keeps its own copy of these lists):**

| Rule | Source behaviour |
|---|---|
| **Expiry** | 60 s by default (`confirm_ttl_seconds`, default 60). After expiry the pending action is dropped; a late "yes"/"no" is answered with "That confirmation expired, so I did nothing." |
| **Single use, one pending** | One pending action at a time; consumed when answered. |
| **Strict words** | Local accepted words: `yes`, `y`, `yes please`, `confirm`, `confirmed`, `i confirm`, `yes confirm`, `yes i confirm`, `yes do it`. Cancel words include `no`, `cancel`, `stop`, `never mind`. Anything else is not a confirmation. |
| **Voice** | Only the "confirm" family (`confirm`, `confirmed`, `i confirm`, `yes confirm`, `yes i confirm`) confirms by voice; "yes" alone does not. |
| **Remote** | A remote origin cannot confirm unless `allow_remote_confirmation` is enabled. |
| **Unrelated message** | An unrelated message cancels the pending action today (Audit F6). Whether that stays, or is scoped per conversation, is **Q4 (owner, open)**; v2.1 does not decide it. |
| **Origin allowlist** | Hardening of origin validation is a backend condition (Final Addendum §4, item 3), not a UI feature. |
| **Confirmation word** | Not archived as a chat turn. |

**Not specified (so nothing in the interface may imply it works):**

1. The **structured carrier** (event and/or method) for `confirmation_requested`, `confirmation_result`, `tool_result`, `no_match`, `denied`, `error` (11.3, item 1).
2. The **answer mechanism**, and whether it is typed words only or also GUI buttons (13.3). This is a Claude A/C architecture decision. It is **not** answered here.
3. The scope of a pending confirmation (**Q4**, owner).

**Interface behaviour until they are specified:**

- The tool lane in the inbox reads **NOT CONNECTED** and contains no cards and no controls.
- The inline chat card and the inbox card exist only as a **specification specimen** (Correction Report §4, mockup "Specimen"): backend question, backend risk text, expiry, backend "how to answer" text, optional scope. It has **no Confirm, Cancel, Approve or Deny button**. Answer controls are added to the card only after an answer method is specified, and then only if it passes through the same gate with the same origin rules, single use and 60 s expiry.
- **The classic `ConfirmBanner` is not the basis for this card.** `core/confirm.py` is a separate mechanism: its own pending slot, `TIMEOUT_SECONDS = 90`, CONFIRM/CANCEL buttons that call `resolve(accepted)`, no origin rules, bound to the classic HUD with `bind(show, hide)`. Reusing it would show a 90 s confirmation outside the gate and contradict the 60 s rule.
- The countdown, when it exists, is computed from the **expiry the backend supplies**. The GUI does not start its own 60 s timer from a constant. "60 s" in this document is the documented default.
- The composer placeholder never suggests a confirmation word. Instruction text comes from the backend only.

### 5.4 Microphone and camera (rewritten in v2.1)

**What the source shows (read, not run; Windows 7 hardware not tested):**

| # | Fact | Source |
|---|---|---|
| 1 | The Contract has **no method that starts or stops capture**. `test_microphone` and `test_wake` are declared Contract methods, but their current implementations return `NOT_IMPLEMENTED` ("the backend has no microphone capture service"). | `agent_contract.py`; `gui_compat/m_speech.py` (`test_microphone`, `test_wake`); `adapter.py` (`stt.mic_test`, `wake.test` = not implemented) |
| 2 | The wake loop and all capture threads live in the Lily voice runtime (`lily_audio.LocalAudioBridge`), outside the Contract. The backend states that it "cannot confirm it is listening, so the state is never 'armed'". | `m_speech.py` `_wake_config`; `adapter.py` (`wake.config` reason) |
| 3 | `set_wake_config(enabled)` patches the agent's **stored** wake setting in the Nightfall service. It does not call `LocalAudioBridge.configure_wake`. | `m_speech.py` `set_wake_config` |
| 4 | `AgentState.LISTENING` and `wake_state` = `armed`/`awake` are declared in the Contract, but **no producer was found** in the supplied adapter files, and `wake_state` is never `armed`. In the classic code the display label `"LISTENING"` is also the **idle** state: it is set unconditionally at start-up and again after the wake word is disabled. It is not evidence of capture. | `agent_contract.py`; `lily_gui.py` (`__init__`); `lily_audio.py` (`configure_wake(False)`) |
| 5 | Stop paths that exist in the classic runtime: `configure_wake(False)` (sets the wake stop event, waits up to 1.5 s, saves the flag); `configure_ptt(False)` and hotkey release (set the active push-to-talk stop event). A one-shot listen started by manual wake or by a wake word has **no external stop handle**; it is bounded by the recogniser (`timeout=10`, `phrase_time_limit=10`). Push-to-talk is bounded at 15 s. | `lily_audio.py`; `voice_manager.py` |
| 6 | The classic Interrupt (`LilyGUI.interrupt`) stops the AI engine, an API request and speech. It does **not** stop capture. | `lily_gui.py` |
| 7 | Saved wake and push-to-talk flags are **restored at start-up** (`LocalAudioBridge.__init__`, then `start_if_configured()` on a background thread). The default value lives in `memory/config_manager.py`, which was not supplied. | `lily_audio.py`; `lily_gui.py` |
| 8 | The stop callbacks are classic `JarvisUI` attributes (`on_wake_toggle`, `on_push_to_talk`, `on_wake_manual`, `wake_get_state`) wired in `lily_gui.py`. `ui.py` was not supplied. That `LegacyShim` will carry them is **architecture intent** (Architecture §4.4), not existing code. | `lily_gui.py`; Architecture Report |

"A stop function exists in the source" is therefore **not** evidence that a stop control can be operated from the mission shell, or that its result can be observed.

**Design rules**

1. **LIVE means a backend-reported capture signal, and nothing else.** No such signal exists in Contract 1.1, so **this build never shows LIVE**. LIVE is never derived from: a GUI request, a button press, `AgentState.LISTENING`, `wake_state`, `WakeConfig.enabled`, `wake_get_state().enabled/ready`, the wake toggle, or a test. If a signal is later specified, LIVE keeps its v2.0 appearance (filled `error` dot, text "LIVE — listening", a static text twin, no animation under Reduce motion, persistent in top bar and status bar) and is driven only by that signal.
2. **No stop is promised.** There is no click-to-stop on the pill and no "Stop microphone" control. The two classic stop paths appear on Voice and Vision as **disabled** controls with a reason (rule 5).
3. **Start-up default is not promised.** v2.0 required "off by default". The source shows saved flags are restored, so the pill says *Mic: not reported* until a source reports. Whether the mission shell should force-disarm at start-up is open (12.1, item C).
4. **Pill states**

| State | When | Pill |
|---|---|---|
| **Not reported** (default) | No backend capture signal exists | dashed grey, "Mic: not reported". Tooltip: "The backend does not report whether the microphone is capturing." |
| **Not reported + wake setting on** | `WakeConfig.enabled` is true for any agent | same pill with a `warn` ring: "Mic: not reported · wake setting on". Tooltip: "A wake setting is saved. The backend cannot confirm the microphone is listening." |
| **Unavailable / Blocked** | A Contract call returns `unavailable` with a reason | lock icon / dashed; reason in the tooltip |
| **LIVE** (reserved) | Only if a future backend capture signal reports active | as rule 1. **Cannot occur in this build.** |

5. **Controls on Voice and Vision**

| Control | Source | State in the mission shell |
|---|---|---|
| Wake word for this agent (stored setting) | `set_wake_config` **[C]** | **Enabled.** Label: "Wake word (stored setting)". Helper text: "Saves this agent's wake setting. The backend cannot confirm the microphone is listening; this switch does not by itself start or stop capture." |
| Disarm wake word | classic `on_wake_toggle(False)` **[C~]** | **Disabled.** Reason: "Not connected. This control exists only in the classic shell. The mission shell has no verified path to it, the backend cannot report the result, and no stop has been tested on the target hardware." |
| Disarm push-to-talk | classic `on_push_to_talk(False)` **[C~]** | **Disabled**, same reason. |
| Microphone test | `test_microphone` **[C/N]** | **Disabled.** Reason: "The backend has no microphone capture service." |
| Arm wake word / start listening | none | **Not drawn.** There is no Contract method that starts capture. |

A disarm control may be proposed for enabling only when **all** hold: (a) Claude A/C specify the `LegacyShim` path and its tests; (b) a backend signal exists so the pill can show the real result; (c) it has been verified on the target hardware. v2.1 does not authorise enabling it.

6. **Interrupt** keeps its v2.0 behaviour and tooltip (5.6). Its tooltip adds: "Does not stop microphone capture."

**Camera.** Unchanged from v2.0: the pill reads **"Camera: not implemented"** (dashed, never "Off"); no camera feature exists.

---

### 5.5 Secrets

Write-only key fields (password echo), cleared after save; `masked` last four characters afterwards; redaction of key-shaped text in every UI string; no "show key"; vault failure → *NOT SAVED – secure credential storage is unavailable* with the credential controls disabled; no plaintext fallback exists. No key input is offered for Gemini (held). The legacy `SetupOverlay` is not carried into the mission shell.

### 5.6 Interrupt

One **Interrupt** control (chat area and Overview). Today the classic interrupt stops the legacy engine, the Gemini request and speech, and **does not** cancel the Nightfall request, a pending tool confirmation or a running tool (Audit §2 Q4, P8). Until the backend reports that one interrupt cancels all of those (Final Addendum condition 8), the control's tooltip says exactly what it does and does not stop. It never claims more than the backend's result states.

### 5.7 Inference host verification ladder (phone-first, laptop fallback)

Approved architecture: phone preferred, laptop `llama-cli` fallback, configurable. **Actual fallback behaviour is unverified**, and the per-request "phone first, laptop on failure" chain for the local provider was not confirmed in the code (Owner Addendum concern C). The UI therefore shows **four separate, independently evidenced steps** for each host, never one light:

| Step | Name | Earned only when | Display | Contract today |
|---|---|---|---|---|
| 0 | **Configured** | a host record exists (endpoint, priority, enabled, key reference or none) | "Configured" / "Not configured" — configuration only, says nothing about reachability | **[P]** host record; today the phone is set by editing `config/api_keys.json` (no GUI) |
| 1 | **Reachable** | a real request to `/v1/models` succeeded | "Reachable — checked {time}" | **[P]** probe (`test_device`, named by Claude A, **not in Contract 1.1**). Local provider status is not shown as evidence for this step unless the backend identifies it as a `/v1/models` result. |
| 2 | **Inference verified** | a short real completion returned text | "Inference verified — {time}", with measured tokens/s **only if measured** | **[P]** |
| 3 | **Fallback verified** | with the phone deliberately unreachable, a request was answered by the laptop engine | "Fallback verified — {time}" | **[P]** |

**Controls (v2.1).** The ladder is a display model. The buttons that would earn steps 1 and 2 are drawn **disabled** until their methods exist: *Test reachability* and *Test inference* (both would call `test_device`; the result record is unnamed). `list_devices`, `get_device_status`, `test_device` and `set_device_endpoint` are proposals by Claude A (Architecture §4.3); none is in Contract 1.1, and `devices.list` is not in `FEATURES`. The reason line reads: "Disabled: the Contract has no `test_device` method yet. Nothing is tested from this screen." *Test fallback* is **not drawn** at all: the v1→v2 Change Report (§4) already deferred it until a safe backend test exists, and it needs both a method and a safe-test design (13.3). While the controls are disabled, **no step can read Passed**: every step reads *Not tested* (Configured reads *Not reported*), there are no timestamps and no tokens/s, and the overall label reads *Unverified*. The four verification states themselves are unchanged and remain the only way a host can ever read verified.

Overall label: **Unverified** until step 1 has passed; thereafter the label is the highest step with a recorded passing result. Rules:

- A step shows *Not tested* (neutral) until it has a recorded result with time and method. *Failed* is shown in `error` with the backend's message.
- **Fallback verified is never displayed from configuration or inference alone.** A configured laptop engine is shown as "Configured — fallback not verified".
- If configuration changes after a result, the result is shown as *older than the last change* **when the backend reports it**; otherwise only the timestamp is shown.
- `fallback_active` (a real fallback happening now, from `AIConfig`/status) is shown separately and only while true; it is not evidence of "Fallback verified".
- The activity log records which host answered; the chat reply footer shows the host/provider/model reported by the backend.
- If the endpoint has no access key (`auth: none`) the host card shows a `warn` line "No access key — anyone on this network may reach this service", **only when the backend reports `auth: none`**. The GUI never offers a "make public" action and does not accept non-private addresses.
- The laptop host may use a **different, smaller model** than the phone (Owner Addendum D2); the host record shows its own model.

### 5.8 Memory interactions

Facts verified in the Contract and existing GUI:

| Fact | Evidence |
|---|---|
| `list_shared_memory(query, category, offset, limit)` returns `Page[MemoryEntry]` with `total`; `MemoryEntry` has `entry_id, category, key, value, importance, created_at, updated_at, source_agent_id, approved`. Key `memory.shared`. | `agent_contract.py` |
| User-authored create/update: `save_shared_memory(category, key, value, entry_id=None)`; delete: `delete_shared_memory(entry_id)`. | Contract; existing panel in `history_ui.py` |
| **Clear all:** `clear_shared_memory(confirmed: bool, expected_count: int)`. The backend must fail with `CONFIRMATION_REQUIRED` unless `confirmed` is true, and with `CONFLICT` if the real count differs from `expected_count`. Returns the number deleted. | Contract docstring; demo backend |
| The **typed phrase** is a **GUI-side** convention, not part of the Contract. The existing memory panel calls `core.confirm_action(..., typed_phrase="DELETE ALL")` (helper in `agent_gui_core.py`), then `clear_shared_memory(True, total)`. | `history_ui.py` `_clear`; `agent_gui_core.py` |
| Event `memory_changed` triggers a reload. | Contract events |
| **There is no Contract method to list, approve or reject agent memory proposals.** `MemoryEntry.approved` exists but I could not confirm how a pending proposal is represented through the Contract. Architecture says agents only call `SharedMemory.propose` and the user approves in the GUI (backend module `nightfall/shared_memory.py`). | Architecture §2.4; Final Addendum O2 |

**Clear-all flow (existing mechanism, restyled).** (1) The panel holds `total` from the last `list_shared_memory`. If `total` is 0: "Shared memory is already empty." (2) *Clear all memory…* opens the existing `confirm_action` dialog: danger styling, message "This permanently deletes all {total} shared memory entries for every agent.", the user must type the phrase `DELETE ALL`, default focus Cancel. (3) On confirm, call `clear_shared_memory(True, total)` on a worker thread; button shows *Clearing…*. (4) Success → toast "{n} entries deleted", reload on `memory_changed`. (5) `CONFLICT` → "The memory changed (now {n} entries). Review and try again." and reload, nothing deleted. (6) `CONFIRMATION_REQUIRED` cannot occur from this flow; if it does, show the error verbatim. (7) Backend disconnected → button disabled with reason. The typed phrase is described in the interface as a safety step in this application, not as a backend feature. Legacy chat commands ("clear all memories") are not part of the connected path and are never presented.

**Proposals (propose-and-approve).** The Workspace → Memory tab has two sections: *Approved memory* **[C]** and *Proposals awaiting your approval* **[P] (unnamed)**. Until the backend exposes proposals through the Contract, the proposals section shows **NOT CONNECTED — memory proposals are not exposed to the interface yet** and nothing else. When available, each proposal shows the proposing agent, category, key, value, and *Approve* / *Reject*; approving is the only way an agent-originated fact becomes approved memory; there is no auto-approval and no "approve all". Chat never says a memory was saved; it can only show the agent's proposal.

Legacy memory-writing intents ("remember that…", "my name is…", `learn that`, goal and preference capture, y/n flows) are **not exposed as connected tools** and nothing in the interface suggests them. A message such as "remember that I like tea" is ordinary chat.

---

## 6. Screen specifications

**How to read the component tables.** Each major component lists: its **Contract dependency** (method/event), its **capability key**, its **availability today** (tag from 0.4), the **user interaction**, and its **Loading / Error / Unavailable** behaviour. "std" means the standard behaviour in 5.1 (skeleton while loading; user-safe message verbatim + Retry on error; reason shown verbatim when unavailable). Wireframes are 1366×768 Standard. All data shown is real backend data; values in wireframes are layout placeholders.

### 6.1 Overview (`overview`)

**Purpose.** At-a-glance health and attention list. A summary with links; nothing is configured in place except sending a message and answering an approval. `required_features`: `agents.status`.

```
┌ Mission Control · {backend state}                         [Customize layout] ┐
│ ┌ ACTIVE AGENT ┐ ┌ SYSTEM HEALTH ─────────────────────────────────────────┐ │
│ │ emblem name  │ │ Backend · Local engine · Inference host · Vault ·       │ │
│ │ state·mode   │ │ Providers · Capabilities · CPU/RAM (this PC) · GPU n/m  │ │
│ └──────────────┘ └─────────────────────────────────────────────────────────┘ │
│ ┌ FOUR AGENTS (4 cards) ────────────────────────────────────────────────────┐ │
│ ┌ RUNNING TASKS ┐ ┌ APPROVALS ┐ ┌ INFERENCE HOSTS ┐ ┌ RECENT ACTIVITY ┐    │
│ ┌ QUICK MESSAGE (chat only while tools.dispatch unavailable) ───────────────┐ │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Component | Contract dependency | Key | Today | Interaction | Loading / Error / Unavailable |
|---|---|---|---|---|---|
| Active agent card (reactor/emblem, name, state, mode chip, model chip, queue note) | `get_agent_statuses`, `get_agent_ai_config`; `agent_status_changed` | `agents.status`, `ai.config` | **[C]** | Click → Agent Center. Queue note only when `waiting_on` kind is `local_model`. | std / std / "Agents unavailable: {reason}" |
| Health: Backend | `adapter_info`, `capabilities`; `backend_state` | — | **[C]** | Click → connection popover | — / "Disconnected" / "Contract mismatch" |
| Health: Local engine | `get_local_brain_settings` (`runtime_found`, `effective_differs_reason`) | `local.registry` | **[C]** | Click → Brain Manager. Shows *Runtime found / not found*; a `warn` line if the effective model differs from the configured one. Never says "Ready". | std / std / NOT CONNECTED |
| Health: Inference host (overall label from the ladder, 5.7) | host records and probes *(unnamed)*; `test_device` named by Claude A | `devices.list` | **[P]** | Click → Brain Manager → Hosts. | — / — / NOT CONNECTED — host verification is not provided yet |
| Health: Credential vault | `get_credential_vault_status` | `credentials.vault` | **[C]** (real DPAPI untested) | Click → Security | std / std / "Secure storage unavailable — keys cannot be saved" |
| Health: Providers | `list_providers`, `get_provider_status` | `providers.list`, `providers.status` | **[C]** | Shows counts by contract status; "none configured" is a normal local-only state (no nag). | std / std / NOT CONNECTED |
| Health: Capabilities | `capabilities` | — | **[C]** | Shows "{a} available · {u} unavailable · {n} not connected". Click → Settings → Diagnostics. | — / — / — |
| Health: CPU / RAM of this PC | existing local metrics (`_SysMetrics`/psutil, 2 s) — not a Contract call; `get_resource_snapshot` is proposed | — | **[C~]** (measured locally) | Two bars. Paused while hidden. **GPU: "not measurable"** (existing probe is NVIDIA-only). | — / "Unavailable" / — |
| Four agents (cards) | `get_agent_statuses`, `list_agents` | `agents.status`, `agents.identity` | **[C]** | Select = set active agent. Each card: emblem, display name, state word, current task, provider/model chip. No role text unless `AgentIdentity.description` is supplied. | std / std / std |
| Running tasks (≤ 6 active) | `list_tasks`; `task_changed` | `tasks.create` | **[C]** | Open; Cancel if `cancellable` (`cancel_task`, `tasks.cancel`). | std / std / NOT CONNECTED |
| Approvals summary | task lane: `list_tasks` + `approval_requested`; tool and spending lanes see 5.3 | `tasks.approval` | task lane **[C]**; tool lane **[P]**; spending lane **[P]** (classic-only today) | Counts per lane, with the lane name. A lane that is not connected is listed as "not connected", never "0". Click → Security → Approvals. | std / std / per-lane |
| Inference hosts summary | as host overall label | `devices.list` | **[P]** | Lists phone / laptop with their ladder label | — / — / NOT CONNECTED |
| Recent activity (last 8) | `get_activity_log`; `log_entry` | `logs.read` | **[C]** | Click row → Mission Logs. Messages are short, non-sensitive, as supplied. | std / std / NOT CONNECTED |
| Quick message | `send_user_message` | `agents.messaging` | **[C]** (chat) | Sends to the active agent as chat. A permanent **CHAT ONLY** chip is shown while `tools.dispatch` is not `available`. | — / error verbatim / disabled with reason |

States: panels load independently. A disconnected backend shows the offline strip and dims all panels. **Compact:** single column — Active agent → Health → Agents (2×2) → Tasks → Approvals → Hosts → Recent; quick message pinned at bottom.

### 6.2 Agent Center (`agents`)

**Purpose.** Select an agent, converse, see its tasks, configure it. The screen shows the **shared local queue** honestly: four agents, one local generation at a time. `required_features`: `agents.messaging`, `agents.status`, `history.browse`. Tabs: **Conversation · Tasks · Configuration**. (Memory moved to Workspace; a link remains here.)

```
┌ ROSTER 220 ┐ ┌ [Agent header: emblem · name · state · mode · model] ───────────┐
│ ▣ Lily   ● │ │ [Conversation] [Tasks] [Configuration]            [Interrupt]  │
│ ▣ Ultron ● │ ├────────────────────────────────────────────────────────────────┤
│ ▣ Shadow ● │ │ message list (chat · tool-summary rows · pending cards)         │
│ ▣ Jarvis ● │ │ ┌ CHAT ONLY — desktop actions unavailable ┐                     │
│ queue note │ │ [ composer ........................... ] [Send]                │
└────────────┘ └────────────────────────────────────────────────────────────────┘
```

**Identity rule.** Names, order, emblems, portraits, `description` and state come from the backend (`list_agents`, `get_agent_statuses`). No role or responsibility is displayed unless the backend supplies it. Tooltips and empty states never describe what an agent "is for".

| Component | Contract dependency | Key | Today | Interaction | Loading / Error / Unavailable |
|---|---|---|---|---|---|
| Roster cards | `list_agents`, `get_agent_statuses`; `agent_identity_changed`, `agent_status_changed` | `agents.identity`, `agents.status` | **[C]** | Arrow keys / click select; same selection as top bar and Overview. State word per `AgentState` (online, idle, listening, speaking, working, waiting, failed, offline). Queue badge from `waiting_on` kind `local_model`. | std / std / std |
| Shared local queue note | `get_local_brain_settings.concurrency_note` | `local.registry` | **[C]** | Backend text shown verbatim | — / — / hidden |
| Message list | `get_conversation`, `list_conversations`; event `conversation_changed` (appended / created / deleted / cleared) | `history.browse` | **[C]** | Reloads on event. **No streaming is promised**: the Contract has no streaming event. A `chat_reply` event is proposed (Architecture C5). Each agent message footer shows provider · model as reported, and "via fallback" only if reported. | skeleton rows / error row + Retry / "History unavailable: {reason}" |
| Composer | `send_user_message` | `agents.messaging` | **[C]** (chat only) | Enter or Send; Shift+Enter newline; disabled with a reason when the agent is `offline`/`failed`. Placeholder text is neutral ("Message {name}…") and **never suggests a command**. | busy / error verbatim / disabled with reason |
| **CHAT ONLY chip** (beside composer) and banner line | `capabilities` entry for `tools.dispatch` | `tools.dispatch` | **[P]** key; absent from Contract 1.1, so treated as not available (0.5) | Shown whenever the key is not `available` (including when it is absent): "CHAT ONLY — desktop actions are unavailable". Tooltip = the capability's `reason`. If `available` later, the chip becomes "Desktop actions: available — sensitive actions ask first" (text from the capability, not hard-coded). | — / — / this *is* the unavailable state |
| Tool result summary row | short action summary written into the conversation archive by the backend; audit record id | `tools.dispatch`, `audit.read` | **[P]** | Muted row "Tool · {short summary}" with an *audit #id* link if `audit.read` is available. The GUI **never** composes the summary from arguments; it shows the backend's line only. Never displays arguments, file contents or message bodies. | — / — / not shown |
| Pending tool confirmation card (inline) | structured result kind `confirmation_requested` *(carrying event/method unnamed, not in Contract 1.1)* | `tools.dispatch` (key absent from Contract 1.1) | **[P]** | Section 5.3.2. Cannot appear today. When it can: backend's question, backend risk text, countdown from the backend's expiry, backend "how to answer" text, optional scope (Q4). **No answer buttons** until an answer method is specified. The typed confirmation word is **not** displayed as a normal chat turn. | — / expired / not shown |
| Interrupt | classic callback via `LegacyShim` (`on_interrupt`); full scope needs P8 | — | **[C~]** | 5.6. Tooltip states exactly what it stops, per backend, and that it does **not** stop microphone capture. | — / error / disabled while idle |
| Conversations list + search | `list_conversations`, `search_conversations`; `get_last_retrieval` | `history.browse`, `history.search`, `history.retrieval` | **[C]** | Newest first, paged; search; "used {n} archive items" strip from the last retrieval, with the note that the archive is separate from the model's prompt context. | std / std / per-key NOT CONNECTED |
| Export conversations | `export_conversations(ids, destination_path, fmt)` | `history.export` | **[C]** | File dialog; backend writes md/txt/json. | busy / error / disabled with reason |
| Delete / delete all | `delete_conversations(ids, confirmed)`, `delete_all_conversations(agent_id, confirmed, expected_count)` | `history.delete` | **[C]** | Existing `confirm_action`: single delete confirm; whole-archive delete requires the typed phrase `DELETE` (GUI-side step) and passes `expected_count`. `CONFLICT` → reload with message. | busy / error / disabled |

**Tab: Tasks.** Table (title, state chip, progress, created, updated, reviewer). Data: `list_tasks`, `get_task`, `create_task`; event `task_changed`; **[C]**, keys `tasks.create`. Row → inspector with `TaskInfo` (log, outputs, hand-offs, children, `waiting_on`). *Cancel* (`cancel_task`, `tasks.cancel`), *Request review* (`request_task_review`, `tasks.review`), *Approve / Deny* when waiting on `user_approval` (`respond_task_approval`, `tasks.approval`) — these use the task-lane approval card. *New task* dialog: title, description, agent, "requires approval". std states.

**Tab: Configuration** (each section saves independently and shows the **effective** value returned):

| Section | Contract | Key | Today | Notes |
|---|---|---|---|---|
| Identity | `validate_agent_name`, `set_agent_identity`, `reset_agent_identity`; `agent_identity_changed` | `agents.rename` | **[C]** | Debounced inline validation. After save, the **propagation list** (`IdentityUpdateResult`) shows one row per target with outcome (applied / pending_restart / skipped / unsupported / failed); an unreported target reads **UNKNOWN**. The wake word is never claimed to change. |
| AI routing | `get_agent_ai_config`, `set_agent_ai_config`; `get_agent_account_pool`, `set_agent_account_pool` | `ai.config`, `credentials.profiles` | **[C]** | Mode, provider, model (manual ids labelled *NOT VERIFIED*), credential profile, fallback policy; only `supported_modes` / `supported_fallback_policies` are enabled. Local model source (`set_agent_local_model`, `local.agent_override`) only if `per_agent_override_supported`. |
| Personality | `get_personality`, `set_personality`, `reset_personality`, presets | `personality.config`, `personality.presets` | **[C]** | Effective-prompt preview. Moods are configured, simulated styles. |
| Voice and wake (summary) | `get_voice_config`, `get_wake_config` | `tts.voices`, `wake.config` | **[C]/[C~]** | Links to Voice and Vision. Per-agent voice is stored but **not applied** by the current backend (Architecture §2.6): shown as *Limited*. |

**Compact.** Roster becomes a horizontal chip row; inspector becomes a drawer; conversations list becomes a popover.

### 6.3 Brain Manager (`brain`)

**Purpose.** Know which models and hosts exist, which are verified, what each agent will use, and what that means for this hardware. `required_features`: `local.registry`, `providers.list`. Tabs: **Models · Hosts · Providers · Routing · Usage**. Local-only is a normal state; no provider is promoted.

#### Tab: Models

| Component | Contract dependency | Key | Today | Interaction | L / E / U |
|---|---|---|---|---|---|
| Local model registry table (name, status chip, size, default star, used-by) | `get_local_brain_settings` (`models`, `default_model_id`) | `local.registry` | **[C]** | Sort/filter. Status chips from validation: *Validated, Warnings, Failed, Not validated, Missing file*. Never "Ready" without validation. | std / std / NOT CONNECTED |
| Model detail + validation checks | `validate_local_model`; `ModelValidation.checks` | `local.validate` | **[C]** | Checks list with ok/warn/fail/skipped icon and text (exists, GGUF header, size, runtime found, memory estimate as reported). *Validate*, *Deep validate* (≤ 60 s, states whether the engine was started). | busy / std / disabled with reason |
| Register / default / remove | `register_local_model`, `set_default_local_model`, `unregister_local_model` | `local.registry` | **[C]** | File dialog `.gguf`; "Remove from registry — the file is not deleted". Toast shows real `applies` (next request / immediately / after restart). | busy / std / std |
| Per-agent model | `set_agent_local_model` | `local.agent_override` | **[C]** (only if `per_agent_override_supported`) | combo per agent | — / std / hidden when unsupported |
| Runtime options (threads, context) | `set_local_runtime_options` | `local.runtime_options` | **[C]** | Only options in `editable_runtime_options` are enabled. | — / std / disabled |
| Config-mismatch warning | `effective_model_path` vs `configured_model_path`, `env_overrides`, `effective_differs_reason` | `local.registry` | **[C]** | `warn` banner with the backend's reason. | — / — / hidden |
| **Engine mode row** | `get_local_brain_settings.concurrency_note` | `local.registry` | **[C]** | "Engine mode: per request — no model is kept loaded. One local generation at a time." (concurrency note verbatim; the "per request" wording is the architecture's documented behaviour, shown beside the backend note.) **No Load/Unload buttons in release 1.** | — / — / — |
| Package manifest (planned model package) | `list_model_packages`, `get_model_status` (names from Claude A) | `models.hub` | **[P]** | Table: id, role, path, size, sha256, runtime, host, status — **status only from a verified probe** (file exists, hash matches, a runtime accepts it). Entries absent from the registry read *Not installed*. | — / — / NOT CONNECTED — the model package manifest is not provided yet (no model list is hard-coded in the interface) |
| Load / Unload | `load_model`, `unload_model` (names from Claude A) | `models.hub` | **[P]/[N]** | Not rendered in release 1. If the key later reports `available`, controls appear with real states Loading / Loaded / Unloading / Failed. | — |
| Resource estimate for a model | memory-estimate check in `ModelValidation`; `get_resource_snapshot` **[P]** | `local.validate` / `models.hub` | **[C~]** | Shown only if the backend supplies it, labelled **Estimate** (basis stated) or **Measured** (date). Compared to free RAM of this PC; zones "fits / tight / may not fit" are warnings, not blocks. No supplied value → "No estimate — run validation". | — / — / — |

#### Tab: Hosts (phone preferred, laptop fallback)

Shows a host record per inference host: `{id, kind phone|laptop, endpoint, auth, priority, enabled}` — a **proposed** record (Owner Addendum D2, Architecture §4.3 `devices.list`). Default priority phone first, laptop second. The verification ladder from 5.7 is the heart of each card.

| Component | Contract dependency | Key | Today | Interaction | L / E / U |
|---|---|---|---|---|---|
| Host card: Configured / Reachable / Inference verified / Fallback verified (four independent rows with time and method) | `list_devices`, `get_device_status`, `test_device` (names from Claude A; **none is in Contract 1.1**); results as structured records *(unnamed)* | `devices.list` (absent from `FEATURES`) | **[P]**; the phone endpoint exists today only as a `config/api_keys.json` setting (**[C~]**, no GUI) | The four rows are display-only. *Test reachability* and *Test inference* are drawn **disabled** with the visible reason "The Contract has no `test_device` method yet. Nothing is tested from this screen." *Test fallback* is **not drawn**. Every step reads *Not tested* (Configured: *Not reported*) and the overall label reads *Unverified* until the backend returns a recorded result. | step shows *Failed* + message once results exist / NOT CONNECTED |
| Endpoint editor (address, key reference, priority, enabled) | `set_device_endpoint` (name from Claude A; **not in Contract 1.1**) | `devices.list` | **[P]** | Drawn **disabled** with the reason "The Contract has no `set_device_endpoint` method yet." When enabled in future: address must be a private LAN address; a non-private address is refused by the backend and the field shows its message. Access key chosen from the vault by reference; no key is typed here. No "make public" option exists. | busy / error verbatim / disabled |
| Endpoint-protection line | host record `auth` | `devices.list` | **[P]** | `warn` text only when the backend reports no key | — |
| Fallback model | host record model | `devices.list` | **[P]** | Laptop host may name a smaller model than the phone | — |
| Fallback-active badge | `AIConfig`/status `fallback_active` | `ai.config` | **[C]** | Shown only while a real fallback is occurring; independent of ladder step 3 | — |

Until the backend provides hosts the tab shows **NOT CONNECTED — inference host records and verification are not provided yet**, and the Models tab remains fully usable. If the tab is drawn with example cards for layout (as in the mockup), the cards are marked as layout only, their test controls are disabled, and their steps read *Not tested*. The interface never shows a phone as the active brain without a backend-reported host.

#### Tab: Providers

| Component | Contract dependency | Key | Today | Interaction | L / E / U |
|---|---|---|---|---|---|
| Provider list (twelve catalogue entries in contract order) | `list_providers`, `get_provider_details` | `providers.list`, `providers.details` | **[C]** | Four separate facts per provider: *Implemented*, *Credential*, *Connection test*, *Model verified*, plus last-checked time. A provider not returned = *NOT YET INTEGRATED*. Only OpenAI and Anthropic have built-in adapters (Architecture §2.4); status reads "implemented, not live-tested" until one real request has succeeded. No provider is described as free; pricing shown only when `pricing_verified`. | std / std / NOT CONNECTED |
| Gemini | `activation_hold` | `providers.status` | **[C]** | *NOT ACTIVATED*; **no key input, no save, no test, no selection**; hold reason verbatim | — |
| Test | `test_provider_profile`, `test_provider_connection` | `providers.test` | **[C]** | "Test without saving" uses the candidate secret once; result shows the contract's wording (e.g. QUOTA REACHED ≠ UNREACHABLE) | busy / std / disabled |
| Model id check | `validate_model_id`; `list_models` | `providers.model_check` | **[C]** | Manual ids are labelled *NOT VERIFIED* | std |
| Credential editor | `list_credential_profiles`, `save_credential_profile`, `remove_credential_profile`; event `credentials_changed` | `credentials.profiles`, `credentials.vault` | **[C]** (real DPAPI untested) | Write-only key field; `masked` last four; removal shows `used_by` conflicts with explicit *force*. Vault unavailable → NOT SAVED + disabled. | busy / std / disabled |
| Quota | `QuotaInfo` in provider status | `providers.status` | **[C]** | Text and reset time as supplied | — |

#### Tab: Routing

Per-agent row: mode segmented LOCAL/API/AUTO, provider, model, credential profile, fallback policy. Data/keys as the Agent Center AI routing section (**[C]**, `ai.config`). Fixed explanatory strip: LOCAL = local model only, no key; API = chosen provider only, failures shown; AUTO = chosen provider while available, then local, with a *Fallback active* badge only while true. *Apply* per row shows the effective result. Existing mechanism: AUTO falls back from a cloud provider to local; this is **not** the phone→laptop chain (Section 5.7).

#### Tab: Usage

Existing `UsagePage`; **[C~]**; shows only fields the backend returns, no cost totals unless supplied and verified. std states.

**Compact.** Tables become card lists; detail becomes the inspector drawer.

### 6.4 Creative Studio (`creative`)

**Purpose.** Reserved destination for image and video work. **Nothing is implemented**: no image or video generation, editing or output management exists (Architecture §1, §2.6; owner: unsupported media functions must show NOT CONNECTED or NOT IMPLEMENTED).

| Component | Contract dependency | Key | Today | Interaction | States |
|---|---|---|---|---|---|
| Status panel (the whole screen) | `capabilities` | `media.image`, `media.video` | **[N]** | A single panel: "NOT IMPLEMENTED — this build has no image or video generation." One line: "This section will stay empty until a backend provides it." No form fields, preview canvas, settings, sample images, models or time estimates are drawn. | Not-implemented only |

If a future backend declares `media.*` as `available`, the screen must be re-designed against the actual job contract (`list_media_jobs`, `create_media_job`, `cancel_media_job` are Claude A's names) — this version **does not** pre-design controls that could imply local generation. Future media generation is not presented as an available local capability. (The v1 image/video workflow layouts are retained only in the change report as archived design intent.)

### 6.5 Voice and Vision (`voice`)

**Purpose.** Speech input and output configuration and tests, with microphone state impossible to miss; vision shown honestly as absent. `required_features`: `stt.*`, `tts.*`, `wake.*`. Tabs: **Speech input · Speech output · Wake word · Vision**.

**Permissions strip (above the tabs).** Two tiles mirroring the top-bar pills (5.4): **Microphone** — "Not reported" with the stored wake setting shown beside it, and the controls from 5.4 rule 5 (the two disarm controls drawn **disabled**; nothing is offered that starts capture); **Camera** — "Not implemented — this build has no camera access." The strip is outside the tabs.

| Component | Contract dependency | Key | Today | Interaction | L / E / U |
|---|---|---|---|---|---|
| Recognition language | `get_speech_settings`, `set_stt_language`; registry from `stt_languages` | `stt.language` | **[C]** | Six languages with native labels, RTL honoured. Recognition, response and voice languages stay separate. | std |
| STT backend | `set_stt_backend` | `stt.backend` | **[C~]** (setter not available in current backend per architecture notes) | Read-only with the backend's reason when unavailable | std / std / disabled with reason |
| Offline model | `set_offline_model_path`, `validate_offline_model` | `stt.offline_models` | **[C]** | Status found / missing / invalid / error + `problem` text | std |
| Microphone test | `test_microphone` | `stt.mic_test` | **[C/N]** — Contract method is declared, but returns `NOT_IMPLEMENTED` ("the backend has no microphone capture service") | Button drawn **disabled** with the backend's reason. No level meter, no LIVE state. | — / — / NOT CONNECTED |
| Pipeline status (recognition → understanding → synthesis) | `get_speech_pipeline_status`; event `pipeline_stage_updated` | `stt.pipeline` | **[C]** | Three stages each ok / failed / unknown with message | std |
| Voice (per agent), rate, volume, options | `get_voice_options`, `get_voice_config`, `set_voice_config`, `check_voice_language_support` | `tts.voices` | **[C]/[C~]** | Generic option controls from `ProviderOption`; per-agent voice is stored but not applied (*Limited* label). Language support shows supported / unsupported / unknown. | std |
| Test voice | `test_voice` | `tts.test` | **[C]** | Speaks the fixed phrase with saved settings | busy / std / disabled |
| Wake word | `get_wake_config`, `set_wake_config`, `validate_wake_phrase`, `test_wake`, `get_wake_arbitration`, `set_wake_arbitration`; event `wake_detected` | `wake.config`, `wake.custom_phrase`, `wake.test`, `wake.arbitration` | **[C]/[C~]** | Per-agent enable, labelled **"Wake word (stored setting)"**, with the helper text from 5.4 (the backend cannot confirm the microphone is listening; the switch does not by itself start or stop capture), phrase if `phrase_editable`, collisions, arbitration. The wake word is a fixed single model today; renaming an agent never changes it (shown as a note). `test_wake` is a declared Contract method but currently returns `NOT_IMPLEMENTED`; show it as declared-but-stubbed (**[C/N]**) and keep its control disabled. | std / std / per-key |
| Vision: image analysis and camera | — | `vision.analyze` (name from Claude A), `vision.*` | **[N]** | Single panel: "NOT IMPLEMENTED — this build has no image analysis or camera access." No drop zone, no preview, no camera list. | not-implemented |

No live transcript view is drawn: the Contract exposes no transcript stream. (v1's Transcription tab is removed.)

**Compact.** Tabs become a combo; the permissions strip stays and becomes one line.

### 6.6 Workspace (`workspace`)

**Purpose.** Browse the shared project workspace, review task outputs, and manage approved shared memory. Read-only for files. `required_features`: `tasks.workspace`, `memory.shared`. Tabs: **Files · Memory · Task outputs**.

```
┌ [Files] [Memory] [Task outputs] ─────────────────────────────────────────┐
│ FILE LIST (flex): name · type · size · modified · produced by             │ PREVIEW 320 │
│ breadcrumb shows workspace root; text preview read-only                   │             │
└──────────────────────────────────────────────────────────────────────────┴─────────────┘
```

| Component | Contract dependency | Key | Today | Interaction | L / E / U |
|---|---|---|---|---|---|
| File list | `list_workspace_files(offset, limit)` → `Page[WorkspaceFile]` | `tasks.workspace` | **[C]** (backend implemented; the old method-status document is stale) | Sort/filter/search by name; paged (200). Read-only: no create, rename, move or delete controls exist. | skeleton / error + Retry / NOT CONNECTED |
| Preview | `read_workspace_file_preview(path, max_bytes)` | `tasks.workspace` | **[C]** | Text preview, truncated with "Preview truncated"; the backend refuses paths outside the workspace and the message is shown. Other types show metadata only. Files are never executed or opened externally from here. | busy / backend message / "No preview for this file type" |
| Memory — approved list | `list_shared_memory`, `save_shared_memory`, `delete_shared_memory`; event `memory_changed` | `memory.shared` | **[C]** | Table: category, key, value, importance, source agent, updated. *Add* and *Edit* are **user-authored** saves; *Delete* uses a confirm dialog ("All agents will forget it."). Banner: "Shared memory is visible to all four agents. This is not the conversation history." | std |
| Memory — proposals inbox | proposal list / approve / reject *(unnamed)* | `memory.shared` or new key *(unnamed)* | **[P]** | Section 5.8. NOT CONNECTED until exposed. Never "approve all". | NOT CONNECTED |
| Memory — clear all | `clear_shared_memory(confirmed, expected_count)` | `memory.shared` | **[C]** | Exact flow in 5.8 (existing GUI `confirm_action` with typed `DELETE ALL`). | busy / `CONFLICT` message / disabled when empty |
| Task outputs | `list_tasks`, `get_task` (`TaskOutput`) | `tasks.create` | **[C]** | Outputs grouped by task with producing agent; opening one with a workspace path jumps to Files. | std |

**Deferred (not shown in release 1):** file create/rename/move/delete, projects, backups, exports of the workspace, and the automation builder (Section 7). The conversation export lives in Agent Center. Nothing in this screen hints at these being available.

**Compact.** Tree collapses to breadcrumb; preview becomes the inspector drawer.

### 6.7 Network and Devices (`network`)

**Purpose.** **Release 1 is local-only.** Show the local inference hosts, provider reachability and audio devices — nothing remote. `required_features`: `devices.list`, `network.status`.

```
┌ LOCAL INFERENCE HOSTS ─ phone · laptop (ladder per host, see 6.3 Hosts) ──────┐
┌ PROVIDER REACHABILITY ──────────────────┐ ┌ AUDIO DEVICES ───────────────────┐
┌ DASHBOARD ─ status line only ────────────────────────────────────────────────┐
┌ "Remote access: not available in this release." ─────────────────────────────┐
```

| Component | Contract dependency | Key | Today | Interaction | L / E / U |
|---|---|---|---|---|---|
| Inference host list (read-only summary + link to Brain Manager → Hosts) | `list_devices`, `get_device_status`, `test_device` | `devices.list` | **[P]** | Same four-step ladder (5.7); the test controls are the same **disabled** controls. A device is never shown as connected without a probe result. | per-test / backend message / NOT CONNECTED |
| Provider reachability | `get_provider_status` per provider | `providers.status` | **[C]** | Real status words; includes *KEY REJECTED* / *QUOTA REACHED* distinctly | std |
| Audio devices (microphone / speaker) | audio device list exists in the classic `AudioDeviceOverlay` (**[C~]**, classic only); Contract has none | — | **[C~]** | Re-hosted `AudioDeviceOverlay` behaviour if Claude C keeps it; otherwise absent | — / — / NOT CONNECTED |
| Dashboard status | `get_network_status` (name from Claude A) | `network.status` | **[P]** (partial) | **Read-only status line.** Shows "Dashboard: disabled" only if the backend reports it. **There is no switch, no link and no remote-control button.** The backend default is disabled. | — / — / "Status not reported" |
| Release statement | static design statement (owner decision D3) | — | design | One line: "Remote access: not available in this release." It is a release scope statement, not a status. | — |

Removed from v1: remote-access switch and risk copy, same-network/hotspot/USB/remote path cards, device pairing, discovery, "forget/block" device actions, remote-command sending. `set_exposure` (named by Claude A) is **not** designed in release 1.

### 6.8 Security Center (`security`)

**Purpose.** One place for the approval inbox, security status, capability availability, audit viewer and privacy/credential controls. The GUI displays; the backend enforces. `required_features`: `credentials.vault`, `logs.read`; `audit.read`, `tools.dispatch`. Tabs: **Approvals · Status · Capabilities · Audit · Privacy**.

#### Tab: Approvals — the inbox

Three lanes with distinct styling (5.3). Pending first, oldest first; below, *Recently decided* (last 50). Lane filter chips: All · Tool · Spending · Task. Bell count syncs with this list.

| Component | Contract dependency | Key | Today | Interaction | L / E / U |
|---|---|---|---|---|---|
| Task approvals | `list_tasks` (state `waiting`, `waiting_on` kind `user_approval`), `respond_task_approval`; `approval_requested`, `task_changed` | `tasks.approval` | **[C]** | Approve / Deny + optional note; default focus Deny | std |
| Spending approvals | wrappers `respond_spending_approval` / `decide_spending_approval` (named by Claude A; **neither is in Contract 1.1**) | — | **[P]**; works only in the classic shell, via direct service calls | Lane header **SPENDING APPROVAL — NOT CONNECTED**. **Approve and Deny are both drawn disabled** with the reason in 5.3. No countdown, no card data, no direct `svc.*` call. When connected in future, the card states **provider, model, requesting agent and "this request leaves your computer"**; one approval = one request; 120 s countdown; Deny default. | — / — / NOT CONNECTED |
| Tool approvals | structured `confirmation_requested` / `confirmation_result` / `denied` results *(carrier unnamed, not in Contract 1.1)* | `tools.dispatch` (key absent) | **[P]**; capability not available | Lane reads **NOT CONNECTED** and holds no cards or controls today. Future card per 5.3.2: backend question and risk text, countdown from the backend's expiry (60 s default), backend instruction text; **no answer buttons** until an answer method is specified. | — / "Expired" / NOT CONNECTED — tool approvals appear here when desktop actions become available |
| Recently decided | same sources + `get_audit_log` link | `audit.read` | **[P]** link; list **[C]/[P]** | Outcome words from the backend | std |

#### Tab: Status

Read-only rows, each with a **Source** caption and a *checked at* time; none is derived by the GUI.

| Row | Contract dependency | Key | Today |
|---|---|---|---|
| Credential vault (available, backend, scope, masked profile count) | `get_credential_vault_status`, `list_credential_profiles` | `credentials.vault` | **[C]** |
| Desktop actions (`tools.dispatch`) — state + backend reason | `capabilities` | `tools.dispatch` | **[P]** key; absent from Contract 1.1, so shown as "Not available" with the reason "Not reported by the backend" |
| Audit logging — state | `capabilities` | `audit.write`, `audit.read` | **[P]** |
| Provider holds (e.g. Gemini *NOT ACTIVATED*) | `get_provider_status` (`activation_hold`) | `providers.status` | **[C]** |
| Inference-host endpoint protection (key / none) | host record `auth` | `devices.list` | **[P]** |
| Dashboard | `get_network_status` | `network.status` | **[P]** — "disabled" only if reported |
| Microphone / camera | `get_wake_config` (stored wake setting); camera n/a | `wake.config` | Mic capture: **"Not reported"** (the backend has no capture signal); wake setting shown as a setting; camera **[N]** |

No composite "Security: OK" indicator exists; each row stands alone. Rows unreported read "Not reported".

#### Tab: Capabilities (availability and classification)

| Component | Contract dependency | Key | Today | Interaction | L / E / U |
|---|---|---|---|---|---|
| Capability table | `capabilities` | — | **[C]** | key, label, state (`available / unavailable / not_implemented`), reason; search; used by Settings → Diagnostics too | std |
| **Tool/action classification table** | table supplied by the backend's policy function *(unnamed)* | `tools.dispatch` | **[P]** | Columns: action name (as registered), tier, availability, policy (allow / confirm / deny), reason. **The table's contents are not designed here (Q1).** When no approved table exists the panel says: "No classification table has been approved. Every desktop action is unavailable." Rows are read-only: the interface has no way to change a tier. | — / error / NOT CONNECTED |
| Unclassified actions | same | same | **[P]** | Shown as **"Unavailable — not yet classified"**; not routable, not selectable, no confirm-to-run path, no override (Q3 as clarified by the owner). | — |

#### Tab: Audit

| Component | Contract dependency | Key | Today | Interaction | L / E / U |
|---|---|---|---|---|---|
| Audit viewer | `get_audit_log(filter)` (name from Claude A) | `audit.read` | **[P]** | Read-only, append-only view; newest first, paged. Columns (Final Addendum O3): time, origin, caller, tool/action, tier, policy decision, confirmation asked/answer, outcome (success / refused / failed / expired / cancelled), duration, error kind; redacted arguments in the row inspector **exactly as the backend supplies them**. No edit, delete or "clear" control exists. Filters: time, outcome, tool, agent. | skeleton / error + Retry / NOT CONNECTED — audit records are written by the backend; no log is available yet |
| Retention and rotation indicator | backend-supplied | `audit.read` | **[P]** | Shows whatever retention/rotation information the backend supplies. **No retention period, size limit or path-masking rule is stated by the interface (Q2).** If not supplied: "Retention information not reported." | — |
| Record link from chat | audit id in the summary row | `audit.read` | **[P]** | Opens the record in this tab | — |

The GUI never writes audit records; `log_audit` (Claude A's name) is a backend concern. Audit rows are not copied into the conversation archive, Mission Logs or toasts.

#### Tab: Privacy

| Component | Contract dependency | Key | Today | Interaction |
|---|---|---|---|---|
| Credential profiles (last four only), remove | `list_credential_profiles`, `remove_credential_profile` | `credentials.profiles` | **[C]** | as 5.5 |
| Wake word per agent (stored setting) | `get_wake_config`, `set_wake_config` | `wake.config` | **[C]** | Toggle labelled "Wake word (stored setting)" with the 5.4 helper text. It saves a setting; it does not claim to arm or disarm the microphone. |
| Conversation archive: delete for an agent | `delete_all_conversations` | `history.delete` | **[C]** | typed-phrase confirm (GUI-side), `expected_count` |
| Shared memory | link to Workspace → Memory | `memory.shared` | **[C]** | — |
| External requests | policy text: each external request needs one approval (spending lane) | — | policy | Static explanatory text, not a toggle; no "stop asking" option in release 1 |

**Compact.** Tabs → combo; classification and audit tables scroll horizontally with a pinned first column; approval cards open in the drawer.

### 6.9 Settings and Mission Logs (`settings`)

**Purpose.** Application preferences, diagnostics, and the readable activity log. `required_features`: `logs.read`. Sections: **Appearance · Layout · Notifications · Diagnostics · Mission Logs · About**.

| Component | Contract dependency | Key | Today | Interaction | L / E / U |
|---|---|---|---|---|---|
| Appearance (accent, UI scale 100/125/150, density, Reduce motion, High contrast, Performance mode) | none (local GUI settings) | — | local | Live apply with a 10 s *Revert*. Performance mode = static avatar, no typewriter, 5 s metrics. | — |
| Layout (per-page dock state, panel visibility, Reset) | none | — | local | — | — |
| Notifications | none | — | local | Approvals always notify and cannot be disabled | — |
| Diagnostics | `adapter_info`, `capabilities` | — | **[C]** | Adapter name/version, contract version, demo flag; searchable capability table (key, state, reason); runtime paths; *Copy diagnostics* (secret-free). This is where "NOT CONNECTED / NOT IMPLEMENTED and why" is listed in full. | std |
| **Mission Logs** (activity log) | `get_activity_log`; `log_entry`; GUI errors reported with `log_gui_event` | `logs.read`, `logs.write` | **[C]** | Table with level (icon + word), time, agent, category, short message; filters (agent, level, category, text, time); pause live updates; jump to latest; export via file dialog **[C~]**. Max 5,000 rows in memory; paged. Row inspector shows the entry's non-sensitive `data` fields. | std / std / NOT CONNECTED |
| Log scope notice (fixed text) | — | — | design | "Mission Logs hold short, non-sensitive summaries. Full tool records are in the Security audit log." | — |
| About | none | — | local | Version, contract version, licences | — |

Mission Logs **never** display tool arguments, file contents, message bodies or confirmation phrases, and never duplicate audit records (Final Addendum O3). The Dashboard has no settings here in release 1 (it stays disabled by default).

**Compact.** Section list becomes a combo; log table gets a card view.

---

## 7. Deferred features (not part of release 1; not shown as available)

| Feature | Why deferred | Where it was | Status |
|---|---|---|---|
| Automation / workflow builder (Design 5 node canvas) | `workflow.builder` is `not_implemented` (phase 4); tasks and approvals must be proven first; parallel branches conflict with the single local-model queue | v1 §7 | **[N]**. v1 node design archived in the change report. Not shown as a tab. |
| Creative Studio workflows | no backend code | v1 §6.4 | **[N]** |
| Camera, image analysis | no code | v1 §6.5 | **[N]** |
| Workspace write operations, projects, backups, exports | no Contract methods | v1 §6.6 | **[N]** (not shown) |
| Remote access, device pairing, exposure control, USB/hotspot paths | out of scope for release 1 (D3) | v1 §6.7 | not designed |
| Per-agent tool permission matrix | out of scope for release 1 (Legacy Audit, conflicts list) | v1 §6.8 | removed |
| Load / Unload models | engine is per request | v1 §6.3 | hidden until `models.hub` is available |
| Floating (tear-off) panels | phase 2 | v1 §4.3 | deferred |

---

## 8. Component inventory

Each component is implemented once and reused; "Existing" means restyle, not rewrite. Every component accepts an accessible name, supports keyboard focus, and exposes its state as text for tests.

| Component | Variants / states | Used on | Basis |
|---|---|---|---|
| `AppShell` (top bar, rail, page host, docks, status bar) | compact / standard / wide; `ui_shell` flag | all | new, beside `MainWindow`; hosts `MissionControlOverlay` pattern |
| `LegacyShim` | adapts `JarvisUI` callbacks | shell | new (Architecture §4.4) |
| `NavRail` / `NavItem` | expanded, icon-only, active, attention dot, not-connected dash | shell | new |
| Top-bar parts: `AgentSelector`, `ModeSwitch`, `ModelChip`, `MicPill`, `CameraPill`, `ApprovalBell`, `ConnectionRing` | all states in 4.2, 5.4 | shell | `_AgentTargetCombo` existing for the selector |
| `Banner` | demo, offline, mismatch, CHAT ONLY | shell | new |
| `ModulePage` base | `required_features`, `on_show`, `on_hide`, `reload` | all pages | Architecture §5.1 |
| `Panel` (glass) | default, selected, dimmed, dashed | all | `BasePanel` existing |
| `StatePanel` | loading, NOT IMPLEMENTED, NOT CONNECTED, unavailable, demo, empty, error, offline, stale | all | new over `BasePanel` |
| `CapabilityBadge` / `CapabilityGate` | tag colours for [C] [C~] [P] [N] (diagnostics only), available/unavailable/not-implemented | all | `BackendBridge` capability gating existing |
| `Button` | primary, secondary, danger, ghost, icon, busy, disabled+reason | all | `make_button` existing |
| `Segmented` | LOCAL/API/AUTO | top bar, routing | new |
| `Tabs` | default, overflow-to-combo | most | `QTabWidget` restyled |
| `Chip` / `StatusChip` | ok, warn, error, info, neutral, unknown | all | new |
| `VerificationLadder` | four steps × (Not tested, Passed + time, Failed + message) | Brain Hosts, Network, Overview | new (5.7) |
| `Meter` / `MetricBar` | normal, tight, critical, unknown, **not measurable** | Overview, Brain | `MetricBar` existing |
| `AgentCard` / `AgentEmblem` / `ReactorView` | per agent, selected, working, waiting, failed, offline | Overview, Agents | `AgentEmblem`, `HudCanvas` (FPS-capped) |
| `ChatView` | message, tool-summary row, pending card, error row | Agents | new (today chat is a text log) |
| `Composer` + `ChatOnlyChip` | idle, busy, disabled+reason | Agents, Overview | new |
| `TaskRow` / `TaskDetail` | per `TaskState` | Overview, Agents, Workspace | `mission_tasks_ui` existing |
| `ModelRow` / `ModelDetail` / `ValidationList` | per validation outcome | Brain | `model_settings_ui` existing |
| `ProviderCard` / `FourFactStatus` / `CredentialEditor` / `VaultBadge` | held, not integrated, ready, quota, rejected | Brain, Security | `provider_selector_ui`, `provider_settings_ui` existing |
| `HostCard` | configured / reachable / inference / fallback steps | Brain, Network | new |
| `ApprovalCard` (TOOL / SPENDING / TASK variants), `ApprovalInbox` | pending, countdown, decided, expired, cancelled, offline-dimmed; **not-connected** (spending, tool) | Security, shell, chat | task variant: new, uses `respond_task_approval`. Spending variant: new, **disabled Approve/Deny** until a Contract method exists. Tool variant: new, **no answer buttons**; **not** based on `ConfirmBanner` (`core/confirm.py`: 90 s, separate pending slot, no origin rules). New inbox. |
| `ConfirmDialog` | simple, typed-phrase | destructive actions | `confirm_action` existing |
| `FormField` | text, password (write-only), number, path, combo, switch, validated | all | new |
| `DataTable` | sortable, filterable, paged, pinned first column | many | new over `QTableView` |
| `ClassificationTable` | empty (awaiting approval), populated, unclassified rows | Security | new (contents not designed) |
| `AuditTable` / `LogTable` | per outcome/level, paused, filtered | Security, Settings | `ActivityLogView` existing for logs |
| `FileList` / `Preview` | loading, empty, truncated | Workspace | `WorkspaceView` existing |
| `MemoryTable` / `ProposalList` | approved / awaiting | Workspace | `history_ui` memory panel existing; proposals new |
| `Toast` / `ToastHost`, `Dock`, `Tooltip`, `Icon` | — | all | new / styled |

Removed from v1: `PermissionMatrix`, `NodeCanvas` family, `PreviewCanvas` (media), `LevelMeter` beyond the mic test, `TranscriptView`, `DeviceRow`/`ServiceRow` (remote devices).

---

## 9. Interaction and navigation map

```mermaid
flowchart LR
  OV[Overview] --> AG[Agent Center]
  OV --> BR[Brain Manager]
  OV --> SE[Security Center]
  OV --> ST[Settings and Mission Logs]
  AG -- model chip --> BR
  AG -- voice and wake --> VV[Voice and Vision]
  AG -- task output --> WS[Workspace]
  AG -- pending tool or task card --> SE
  BR -- credential profile --> SE
  BR -- hosts --> NT[Network and Devices]
  NT -- hosts --> BR
  VV -- privacy --> SE
  WS -- memory --> AG
  SE -- audit link from chat --> AG
  ST -- capability not connected --> OV
```

| Trigger | Result |
|---|---|
| Select agent anywhere | Top bar, reactor, header, chat target and roster update together. |
| Mode change | `set_agent_ai_config`; chip shows *Applying…* then the **effective** value; failure restores the previous value. |
| API/AUTO with no READY provider | Provider chooser opens; mode unchanged until a provider is saved and tested. |
| Mic pill click | Opens Voice and Vision. Never starts or stops capture. (LIVE cannot occur in this build, 5.4.) |
| `approval_requested` event | Bell +1; task card appears in the inbox; modal only if the user is not typing, otherwise a toast with *Review*. |
| Tool confirmation requested *(when `tools.dispatch` exists and a carrier is specified)* | Inline card in chat and inbox card; countdown from the backend's expiry; **no answer buttons** until an answer method is specified; Deny/Cancel default focus applies only to controls that exist. |
| `capabilities_changed` | Every page re-evaluates gating without losing selection. |
| Backend disconnect | Offline strip; reads allowed; writes and **all approvals disabled**. |
| `memory_changed` | Memory tab reloads. |
| Esc | closes modal/drawer/popover; otherwise clears search; never cancels a task or an approval. |
| Shortcuts | Ctrl+K palette; Ctrl+1…9 screens; Ctrl+B rail; Ctrl+I inspector; Ctrl+L focus composer. |

Back/forward (Alt+Left/Right) keeps the last 20 screen+selection states. Unsaved forms prompt before navigation.

---

## 10. Accessibility and usability

- **Contrast:** body text ≥ 4.5:1 (tokens are ≥ 6:1); large text and icons ≥ 3:1; 2 px cyan focus ring on everything focusable; status never by colour alone.
- **Keyboard:** complete operation, logical tab order (rail → top bar → page → dock); tables with arrows, Home/End, Enter, Space; modals trap and restore focus; no traps.
- **Screen readers (`QAccessible`):** names and roles on all custom-painted widgets (`ReactorView`, `VerificationLadder`, `MetricBar`); live regions announce state changes, approvals, mic state changes **as reported** (including LIVE if a backend signal ever exists), and progress in 25% steps.
- **Motion:** nothing flashes > 3 times per second; Reduce motion supported; a LIVE indicator, if it ever exists, has a static text twin and does not pulse under Reduce motion.
- **Targets and scaling:** ≥ 32 px targets (28 compact with 4 px spacing), DPI 100–150%, text-size setting, no truncated numbers or errors.
- **Language:** RTL and mixed text in chat and logs; strings externalised; Persian and English render in one list.
- **Errors:** say what happened, what is unaffected and what to do; contract wording verbatim; code as a small caption.
- **Safe use:** Deny/Cancel default focus; typed phrase only for irreversible bulk deletes; nothing starts the mic implicitly; unavailable controls always carry a visible reason; a disabled control never takes default focus.
- **Performance:** lazy pages; virtualised tables; no polling; thumbnails downscaled; animation paused when hidden or while generating; first paint under 200 ms with skeletons if data is slower.
- **Testing hooks:** each component exposes `objectName` and state text so the project's headless Qt stub and static checks can assert states.

---

## 11. Contract dependency register

### 11.1 Existing Contract methods **[C]** (Contract 1.1, by feature key)

| Feature key | Methods |
|---|---|
| `agents.identity` | `list_agents` |
| `agents.status` | `get_agent_statuses` |
| `agents.messaging` | `send_user_message` |
| `agents.rename` | `validate_agent_name`, `set_agent_identity`, `reset_agent_identity` |
| `ai.config` | `get_agent_ai_config`, `set_agent_ai_config` |
| `credentials.profiles` | `get_agent_account_pool`, `set_agent_account_pool`, `list_credential_profiles`, `save_credential_profile`, `remove_credential_profile` |
| `credentials.vault` | `get_credential_vault_status` |
| `history.browse` / `.search` / `.retrieval` / `.export` / `.delete` | `list_conversations`, `get_conversation` / `search_conversations` / `get_last_retrieval` / `export_conversations` / `delete_conversations`, `delete_all_conversations` |
| `local.registry` | `get_local_brain_settings`, `register_local_model`, `unregister_local_model`, `set_default_local_model` |
| `local.validate`, `local.agent_override`, `local.runtime_options` | `validate_local_model`, `set_agent_local_model`, `set_local_runtime_options` |
| `logs.read` / `logs.write` | `get_activity_log` / `log_gui_event` |
| `memory.shared` | `list_shared_memory`, `save_shared_memory`, `delete_shared_memory`, `clear_shared_memory` |
| `personality.config`, `personality.presets` | `get_personality`, `set_personality`, `reset_personality`; `list_personality_presets`, `apply_personality_preset`, `save_personality_preset` |
| `providers.list` / `.details` / `.status` / `.test` / `.model_check` / `.credentials` | `list_providers`, `list_models` / `get_provider_details` / `get_provider_status` / `test_provider_connection`, `test_provider_profile` / `validate_model_id` / `get_credential_status`, `set_credential`, `remove_credential` |
| `stt.*` | `get_speech_settings`, `set_stt_language`, `set_stt_backend`, `test_microphone`, `set_offline_model_path`, `validate_offline_model`, `get_speech_pipeline_status`, `set_response_language_policy` |
| `tts.*` | `test_voice`, `check_voice_language_support`, `get_voice_options`, `get_voice_config`, `set_voice_config` |
| `wake.*` | `get_wake_config`, `set_wake_config`, `validate_wake_phrase`, `test_wake`, `get_wake_arbitration`, `set_wake_arbitration` |
| `tasks.create` / `.cancel` / `.approval` / `.review` / `.workspace` | `create_task`, `list_tasks`, `get_task` / `cancel_task` / `respond_task_approval` / `request_task_review` / `list_workspace_files`, `read_workspace_file_preview` |
| (always) | `adapter_info`, `capabilities`, `subscribe`, `emit` |

**Existing events:** `agent_status_changed`, `agent_identity_changed`, `agent_config_changed`, `provider_status_changed`, `model_switched`, `speech_settings_changed`, `pipeline_stage_updated`, `wake_detected`, `task_changed`, `approval_requested` (task lane only), `conversation_changed`, `memory_changed`, `retrieval_performed`, `log_entry`, `credentials_changed`, `capabilities_changed`, `backend_state`.

Notes: some of these keys may report `unavailable` or `not_implemented` at runtime (e.g. `wake.test`, `stt.mic_test`); the interface follows the runtime report. The method-status document in the project is stale for workspace and review methods; use `capabilities()`.

### 11.2 Existing but incomplete **[C~]**

| Capability | Why incomplete | Used by |
|---|---|---|
| Spending approval | works in the classic shell via direct service calls (`backend.svc.decide_spending_approval`); **not in the Contract and not available to the mission shell** | Security → Approvals (spending lane: NOT CONNECTED, buttons disabled) |
| Push-to-talk / interrupt / wake callbacks | exist as classic `JarvisUI` callbacks wired in `lily_gui.py`; `LegacyShim` carriage is architecture intent, not code; none verified on the target. Interrupt does not cancel the Nightfall request, a pending gate action, a running tool **or microphone capture**. The disarm callbacks are drawn disabled (5.4). | Interrupt; Voice and Vision (disabled disarm controls) |
| CPU/RAM metrics | measured locally by the existing GUI; `get_resource_snapshot` is only proposed; GPU not measurable | Overview |
| Phone host configuration | set by editing `config/api_keys.json`; no GUI; probe partial | Brain Hosts, Network |
| Per-agent voice | stored, not applied | Voice |
| Audio device overlay | classic shell only | Network |
| Real DPAPI, live provider calls, Windows 7 PyQt5 | never run | Vault, Providers, whole GUI |
| Usage page | shows only what the backend returns | Brain → Usage |

### 11.3 Proposed Contract additions **[P]**

**Named by Claude A** (Architecture Report §4.2–4.3 / Final Addendum): `route_input(text, origin)` (capability `tools.dispatch`); `get_selected_agent`, `submit_voice`, `decide_spending_approval`; `respond_spending_approval(approval_id, approved)`; `log_audit`, `get_audit_log(filter)` (keys `audit.write`, `audit.read`); event `chat_reply`; `list_model_packages`, `get_model_status`, `load_model`, `unload_model`, `get_resource_snapshot` (`models.hub`); `list_devices`, `get_device_status`, `test_device`, `set_device_endpoint` (`devices.list`); `get_network_status`, `set_exposure` (`network.status`; `set_exposure` is not used in release 1); `list_media_jobs`, `create_media_job`, `cancel_media_job` (`media.image`, `media.video`); `analyze_image` (`vision.analyze`); `list_workflows`, `save_workflow`, `run_workflow` (`workflow.builder`).

**Not named by anyone — Claude A must name (this design needs them):**

1. A **structured tool-confirmation carrier** (event and/or method) for result kinds `confirmation_requested`, `confirmation_result`, `tool_result`, `no_match`, `denied`, `error` (Final Addendum §3), including a backend-supplied question, risk text, expiry, how-to-answer text and an optional scope.
2. If buttons are wanted: a **confirmation-answer** method. (Not decided — 13.3.)
3. **Memory proposals:** list, approve, reject.
4. **Host verification records:** results for Reachable, Inference verified, Fallback verified, each with time and method, and a way to start each test, including the fallback test.
5. A way to **read the classification table** and per-action availability/reason.
6. **Audit record by id**, and retention/rotation information.
7. An **interrupt result** that states what was cancelled.
8. The **microphone/wake default** at start-up (v2.0 asked for "off"; the source restores saved flags).
9. A backend-reported **capture-active signal**, and a **stop path** reachable from the mission shell with an observable result. Neither exists. Both are needed before LIVE can ever be shown or a disarm control enabled. *(Unnamed; listed as a need, not a proposed name.)*
10. A mission-shell **spending-approval** path through the Contract (`respond_spending_approval` is named by Claude A; its plumbing and its pending-record read are not specified).

### 11.4 Not implemented **[N]**

Image and video generation/editing (`media.*`), image analysis and camera (`vision.*`), semantic memory, Plan D model code (Qwen3.5 4B, Granite, FLUX.2, Wan2.1, Qwen3-TTS, Tiny-Ava, E5), workspace write operations/projects/backups, workflow builder, network/device manager beyond a single phone endpoint, persistent audit store.

---

## 12. Unresolved owner decisions (not decided by this design)

Full detail in `NIGHTFALL_Outstanding_Owner_Decisions.md`. Summary:

| ID | Question | Interface behaviour meanwhile | Flexibility built in |
|---|---|---|---|
| **Q1** | The exact tool/action classification table (and confirmation of registered action names) | Classification table panel shows "No classification table has been approved. Every desktop action is unavailable." | `ClassificationTable` renders whatever rows, tiers, policies and reasons the backend supplies; read-only |
| **Q2** | Audit-log retention, rotation size, and whether user-profile path segments are masked | Audit viewer shows only what the backend supplies; says "Retention information not reported" otherwise | Retention indicator and row inspector are data-driven; no figure is hard-coded |
| **Q3** | Whether unclassified actions may ever become available | **Per the owner's clarification: unclassified actions remain unavailable and non-routable until classification is approved.** Shown as "Unavailable — not yet classified". No per-use-confirmation path is designed. | None for execution; only the label wording is data-driven |
| **Q4** | Whether a pending confirmation is per-conversation or global | No scope is assumed or stated | Card has an optional backend-supplied scope; same record renders in inbox and inline; cancellation reasons shown as given |

Implementation of `tools.dispatch` stays blocked on its ten conditions (Final Addendum §4); this document neither shortens nor interprets them.

### 12.1 Items raised or sharpened by v2.1 (not Q1–Q4; not decided here)

| ID | Item | For | Interface meanwhile |
|---|---|---|---|
| A | Tool-confirmation **carrier** and **answer mechanism** (typed words only, or also buttons). | Claude A / Claude C; owner approval of any button design | No buttons, no implication. Tool lane NOT CONNECTED. |
| B | How a spending approval reaches the mission shell through the Contract, and what the user sees meanwhile when an external request is outstanding (the gate fails closed on expiry). | Claude A / Claude C | Lane NOT CONNECTED; Approve and Deny disabled. |
| C | A capture-active signal, a stop path usable from the shell, and the microphone start-up default. | Claude A / Claude C; start-up default also an owner preference | Pill reads "Mic: not reported"; no LIVE; disarm controls disabled. |
| D | Host probe and fallback-test methods (`test_device` etc.), and whether a safe fallback test is feasible at all. | Claude A / Claude C | Test controls disabled; Test fallback not drawn; every step "Not tested". |
| E | Whether classic callbacks (Interrupt, push-to-talk, wake) reach the mission shell through `LegacyShim`, and how each is tested. | Claude A / Claude C | Interrupt as v2.0 with honest tooltip; disarm controls disabled. |

Authorisation to start implementation remains with the owner and is not given by this document.

---

## 13. Dependencies and handoff for Claude C

This section lists dependencies. **It is not authorization to start implementation.**

### 13.1 Backend/architecture dependencies the design relies on

Everything tagged **[P]** in 11.3. Screens that depend on them ship as NOT CONNECTED shells until the keys report `available`: Brain → Hosts and package manifest; Network; Security → Audit, tool lane, classification, spending lane in the Contract; Workspace → Proposals; chat tool rows and pending cards.

### 13.2 Things to verify against the real code before building

1. Every feature-key string and method name in Section 11 against `capabilities()` output and the current `agent_contract.py` (the project's method-status document is stale).
2. The microphone / wake-word **default at start-up** in the mission shell. The source restores saved flags (`LocalAudioBridge.__init__`, `start_if_configured`), and the stored default lives in `memory/config_manager.py`, which was not supplied. Do not promise "off"; show what is reported. Also confirm how push-to-talk is surfaced and whether any capture signal can be produced.
3. What the existing interrupt actually cancels (Audit P8) so the tooltip is accurate.
4. Whether the local provider already implements "phone first, laptop on failure" (Owner Addendum concern C). The ladder is designed so it works whether or not it does.
5. Exact registered action names (needed for Q1, not for this design).
6. How an agent-originated memory proposal is represented behind `list_shared_memory` (`MemoryEntry.approved`) and which route the proposals take to the GUI.
7. How spending requests reach the shell without direct service calls (Architecture C2/C3). Until this exists the spending lane stays NOT CONNECTED with both buttons disabled.
8. How the mission theme coexists with `ui.C` / `apply_ui_accent()` without editing `ui.py` beyond the flag and shim.

### 13.3 Decisions needed from Claude A / Claude C (not owner decisions)

- Whether a confirmation can be answered by **GUI buttons** or only by typing the confirmation word. **v2.1 draws no answer buttons and implies none.** The choice is open; any button design must pass through the same gate (origin rules, single use, 60 s expiry) and needs the carrier in 11.3 first.
- Names and shapes for the unnamed items in 11.3.
- Whether the interface should expose a **Test fallback** action at all before the backend can perform a safe, controlled fallback test. **v2.1 does not draw it.**

### 13.4 Suggested build order (design view, after the owner authorizes implementation)

1. Theme module, `StatePanel`, shell, `LegacyShim`, `ModulePage`; confirm every existing page still loads inside the new shell.
2. Overview, Agent Center (chat view with CHAT ONLY), Settings and Mission Logs.
3. Brain Manager (Models, Providers, Routing, Usage), Workspace (Files, Memory incl. clear flow).
4. Voice and Vision (speech only), Security (inbox task lane, status, capabilities, privacy).
5. Network, Brain → Hosts, Audit, tool/spending lanes, proposals inbox — as their contracts arrive.
6. Creative Studio, vision, workflow builder — only when a backend exists.

### 13.5 Acceptance checklist (design-level)

- [ ] No status appears that no Contract call produced; unreported items read "Not reported" / "Unknown".
- [ ] Every control states its capability key; disabled controls carry a visible reason.
- [ ] CHAT ONLY chip and banner appear whenever `tools.dispatch` is not `available`, and no copy suggests a desktop command.
- [ ] Three approval lanes are visually distinct; no "Always allow"; Deny/Cancel default focus on controls that exist; countdowns only from backend-supplied expiry.
- [ ] Spending lane reads NOT CONNECTED with Approve **and** Deny disabled and a reason; no code path calls `svc.*`.
- [ ] Tool lane shows no answer buttons anywhere (inbox, chat, bell); the card is a specimen only; the 60 s expiry and the strict rules in 5.3.2 are stated; `ConfirmBanner` is not reused.
- [ ] Every disabled control has a visible reason line and takes no default focus (0.5).
- [ ] Unclassified actions appear only as "Unavailable — not yet classified".
- [ ] Memory clear uses `clear_shared_memory(True, total)` with the GUI typed phrase and handles `CONFLICT`.
- [ ] Hosts show four independent verification states; "Fallback verified" appears only from a recorded test; *Test reachability* and *Test inference* are disabled with a reason; *Test fallback* is not drawn; no step reads Passed without a backend result.
- [ ] Network has no remote controls; dashboard line is read-only; "Remote access: not available in this release" is present.
- [ ] Creative Studio, camera and image analysis show NOT IMPLEMENTED; no forms, previews or samples.
- [ ] Mic pill reads "Mic: not reported" because no backend capture signal exists; LIVE never appears without such a signal; no control claims to stop capture; the two disarm controls and the microphone test are disabled with reasons; camera pill reads "not implemented".
- [ ] Mission Logs and chat show no tool arguments, file contents or confirmation phrases.
- [ ] 1024×640, 1366×768, 1920×1080 at 100/125/150% DPI render without clipping; hidden pages run no timers; GPU reads "not measurable".
- [ ] Existing tests pass; `ui.py` changed only for the flag and shim; Python 3.8 check clean.

---

## 14. Document limitations (recap)

The original GUI reference image was never supplied and has not been compared. No part of this design was run on Windows 7 or on the phone. v2.1 evidence comes from reading 14 source files; nothing was executed, `ui.py` was not available, and a callback existing in source is not evidence that it works on the target hardware. Tool classification, audit retention, unclassified-action policy and pending-confirmation scope remain owner decisions. Proposed Contract items are proposals until Claude A names and specifies them.

*End of specification v2.1.*
