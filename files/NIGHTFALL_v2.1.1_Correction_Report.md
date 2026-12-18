# NIGHTFALL — v2.1 Correction Report

**Author:** Claude B-2 · **Date:** 18 December 2026
**Corrects:** `NIGHTFALL_UI_UX_Design_Specification.md` v2.0 and `nightfall_mockup_v2.html`
**Produces:** `NIGHTFALL_UI_UX_Design_Specification_v2.1.md`, `nightfall_mockup_v2.1.html`, `NIGHTFALL_Architecture_to_UI_Crossreference_v2.1.md`, and this report.

This is a correction pass, not a redesign. Four things were wrong or unproven in v2.0. Each is corrected below, with the evidence that decided it. Every other v2.0 decision is untouched.

---

## 1. Result at a glance

| # | Area | What v2.0 implied | What v2.1 does | Evidence |
|---|---|---|---|---|
| 1 | Microphone | The pill could read *Off / Armed / LIVE*; LIVE was "click to stop"; start-up "must be off". | Pill reads **"Mic: not reported"**. LIVE appears only if a backend signal for capture exists; **none does**. No stop is promised. Disarm controls and the mic test are drawn **disabled** with a reason. | §3 |
| 2 | Inference hosts | *Test reachability*, *Test inference* and *Test fallback* were live buttons. | The first two are **disabled** with a reason; *Test fallback* is **not drawn**. The four verification states are unchanged and every step reads *Not tested*. | §4 |
| 3 | Spending approvals | Lane had Approve / Deny buttons. | Lane is **NOT CONNECTED**. **Both** Approve and Deny are disabled. No direct legacy call. | §5 |
| 4 | Tool confirmations | Card had "answer controls"; built by restyling `ConfirmBanner`. | **No answer buttons** are drawn or implied. 60 s expiry and the strict rules are preserved as written rules. `ConfirmBanner` is not the basis. | §6 |

---

## 2. Method and limits

- **Read in full:** the four Claude A documents; Claude B's five v2 deliverables; all 14 source files in the handoff. Source was **read, not run**. Nothing was tested on Windows 7, a phone, DPAPI or a microphone.
- **Not supplied, so unverified:** `ui.py` (where the `JarvisUI` callbacks and the `ConfirmBanner` live), `memory/config_manager.py` (where the saved wake and push-to-talk defaults live), `core/hotkey.py`, `providers/*`. Where a conclusion depends on them it is marked.
- **Inputs:** I used the copies inside the zip. I did not fetch the GitHub links, so I have not checked whether the repository differs from the zip.
- **Source files were not modified.** A recursive diff of the extracted `03_Source_References` against a fresh extraction of the zip is clean.
- **Verification of my own output:** the mockup was rendered in headless Chromium at 1366 px. No script errors. Control states were asserted by script: the only enabled Approve / Deny pair is the task lane; both host test buttons, both spending buttons, both disarm buttons and the mic test are disabled.
- A callback that exists in source is **not** evidence that it works on the target. This report never treats it as such.

---

## 3. Correction 1 — Microphone

**Instruction:** verify the capture and stop callbacks; promise no stop without evidence; LIVE must be real backend state.

### 3.1 What the source shows

| # | Finding | Source |
|---|---|---|
| a | The Contract has **no start or stop method**. `test_microphone` is declared but returns not-implemented; `test_wake` likewise. | `agent_contract.py:1294`; `gui_compat/adapter.py:66-67`; `gui_compat/m_speech.py:124, 331` |
| b | The wake loop lives in the Lily voice runtime, outside the Contract. The backend says it "cannot confirm it is listening, so the state is never 'armed'". | `m_speech.py:280`; `adapter.py:58` |
| c | `set_wake_config(enabled)` patches the agent's **stored** setting (`svc.set_agent_wake`). It does not call `LocalAudioBridge.configure_wake`. So the v2.0 line "toggle … states the microphone will listen" was not supported. | `m_speech.py:312-328` |
| d | **`LISTENING` is not proof of capture.** The classic code sets that label unconditionally at start-up, after disabling the wake word, and on several idle paths. In the supplied adapter files I found **no producer** of `AgentState.LISTENING`, and `wake_state` is never `armed`. | `lily_gui.py:81`; `lily_audio.py:321, 403, 497, 523`; `agent_contract.py:48-58, 359` |
| e | Classic stop paths exist: `configure_wake(False)` stops the wake capture thread (event set, join ≤ 1.5 s) and saves the flag; `configure_ptt(False)` and hotkey release set the push-to-talk stop event. | `lily_audio.py:212, 262, 387-403, 573-578` |
| f | A one-shot listen started by manual wake or a wake word (`listen_once` with no `stop_event`) has **no external stop**. It is bounded by the recogniser at 10 s + 10 s; push-to-talk is bounded at 15 s. | `lily_audio.py:291`; `voice_manager.py:654-655, 749` |
| g | The classic Interrupt stops the AI engine, an API request and speech. It does **not** stop capture. | `lily_gui.py:416-420` |
| h | Saved wake and PTT flags are **restored at start-up**, and `start_if_configured()` runs on a background thread. So the microphone is not guaranteed off at start. The stored default is in `config_manager.py`, which I could not read. | `lily_audio.py:182-183, 366`; `lily_gui.py:350-351` |
| i | The stop callbacks are classic `JarvisUI` attributes. That the mission shell reaches them through `LegacyShim` is **architecture intent** (Architecture §4.4), not code I could read. | `lily_gui.py:47, 53, 54`; Architecture Report l. 219 |

### 3.2 What changed

- Pill: *Off / Armed / LIVE* → **"Mic: not reported"** (dashed). If any agent has the wake setting on, the same pill gets a warning ring: "Mic: not reported · wake setting on".
- **LIVE** keeps its appearance but is bound to a backend capture signal that does not exist. It is never derived from the GUI, a button, `LISTENING`, `wake_state`, `WakeConfig.enabled`, the toggle or a test. In this build it never appears. The mockup shows it only as a greyed, labelled **specimen**, with no pulse and no stop button.
- Click-to-stop on the pill is removed. The pill opens Voice and Vision.
- "Arm wake word…" (a primary button) is removed. Nothing is offered that starts capture, because no Contract method does.
- *Wake word* toggle is kept (`set_wake_config` exists) but relabelled **"Wake word (stored setting)"**, with copy that says it does not by itself start or stop capture.
- *Disarm wake word*, *Disarm push-to-talk* and *Test microphone* are drawn **disabled**, with a visible reason (no verified mission-shell path; result not observable; nothing tested on target hardware; or not implemented).
- "Must be off at start-up" is removed; it contradicts finding (h).
- Interrupt tooltip adds: "Does not stop microphone capture."

### 3.3 Remains unimplemented
Any start or stop of capture from the mission shell; any capture-state signal; the LIVE indicator; the mic test; the wake test.

### 3.4 Needs a decision
Claude A/C: a capture-active signal, a stop path reachable from the shell with an observable result, and the `LegacyShim` carriage and tests (spec 12.1 C, E). Owner: the start-up default for the microphone, if they want one beyond "show what is reported". Enabling any disarm control is **not** authorised here.

---

## 4. Correction 2 — Inference-host tests

**Instruction:** disable *Test Reachability* and *Test Inference* until their proposed Contract methods exist; preserve the four verification states.

### 4.1 Evidence
`list_devices`, `get_device_status`, `test_device` and `set_device_endpoint` are **proposals** in Architecture Report §4.3 (l. 210). None is a method in `agent_contract.py`, and `devices.list` is not in `FEATURES` (`agent_contract.py:186`). `capabilities()` only reports keys that are in `FEATURES` (`adapter.py:77-78`), so the key is absent, not "unavailable".

### 4.2 What changed
- *Test reachability* and *Test inference*: **disabled**, dashed, with the visible reason "The Contract has no `test_device` method yet. Nothing is tested from this screen."
- *Test fallback*: **not drawn**. v2.0's own Change Report (§4) already deferred it, but the spec table still listed it as a button. v2.1 makes the spec agree with the report.
- *Endpoint editor* (`set_device_endpoint`): drawn disabled for the same reason. This is a consequence of the same defect, so I included it. Flagged here because it was not named in your list.
- With no probe, **no step can read passed**: every step reads *Not tested*, *Configured* reads *Not reported*, there are no timestamps or tokens/s, and the overall label is *Unverified*.
- v2.0 listed "partial through local provider status" as a source for *Reachable*. A provider status is not a `/v1/models` probe, so v2.1 no longer treats it as evidence for that step unless the backend says it is one.

### 4.3 The four states are preserved
The ladder is unchanged: **Configured → Reachable → Inference verified → Fallback verified**, with an overall label that starts at **Unverified**. Owner Addendum D2 lists the states as *Reachable / Inference verified / Fallback verified / Unverified*; v2.0 shows the same words, with *Configured* as step 0 and *Unverified* as the overall label. I kept that arrangement and did not alter it.

### 4.4 Remains unimplemented
Host records, all probes, any result record, the fallback test, the endpoint editor. "Phone first, laptop on failure" is still unconfirmed in code (Owner Addendum, concern C).

### 4.5 Needs a decision
Claude A/C: names and shapes for the host methods and result records, and whether a safe fallback test is feasible (spec 12.1 D). Phone endpoint protection stays an owner/phone task (Outstanding Decisions B4).

---

## 5. Correction 3 — Spending approvals

**Instruction:** Approve and Deny both unavailable until spending approval is exposed through the mission-shell Contract; no direct legacy calls.

### 5.1 Evidence
- The Contract has no spending method. In the classic shell the answer is `backend.svc.decide_spending_approval(approval_id, approved, authority=svc._spending_authority)`: a direct service call with a private token (`lily_gui.py:173-226`). The request arrives on a chat-bus event (`spending.approval_requested`), not a Contract event (`agent_contract.py:1019` schema list has none).
- `respond_spending_approval` and `decide_spending_approval` are Claude A's proposals (Architecture C2/C3, l. 196-197), not Contract methods.
- `SpendingGate` is fail-closed: 120 s default, and an unanswered request ends as `expired` (`spending.py:12, 121-150`).

### 5.2 What changed
- Lane header: **SPENDING APPROVAL — NOT CONNECTED**.
- **Approve and Deny both disabled**, with the reason "Contract 1.1 has no `respond_spending_approval` method." v2.0 had Deny enabled and Approve disabled, which was inconsistent. Neither can work.
- No countdown or card data (nothing can be read). Documented rules shown as text: one approval = one request, 120 s, fails closed.
- Tag moved from **[C~]** to **[P]** everywhere (bell, Overview, Security, register).
- The spec now states the interface must not call `svc`, hold `_spending_authority`, or reach the legacy overlay.

### 5.3 Remains unimplemented
Any way to see or answer a spending request from the mission shell.

### 5.4 Needs a decision
Claude A/C: how the request reaches the shell and how it is answered through the Contract. Open question (spec 12.1 B): **what the user sees in the mission shell while an external request is outstanding.** The gate blocks it and lets it expire, but I could not verify whether the classic overlay still appears under `LegacyShim`. The owner may want to decide whether API/AUTO should be usable in the mission shell before the lane exists.

---

## 6. Correction 4 — Tool confirmations

**Instruction:** do not imply confirmation buttons work until the carrier and answer mechanism are specified and implemented; preserve the 60 s expiry and strict rules.

### 6.1 Evidence
- `SafetyGate.request()` returns a **string**. There is no event, method or structured result. The only answer path is `handle_reply(text, origin)` with typed or spoken words (`safety.py:174-224`).
- Typed commands never reach the gate in the connected path: `LilyGUI.submit` hands text to `send_user_message` and returns (`lily_gui.py:422-428`). So no tool confirmation can appear in the mission shell today.
- `tools.dispatch` is not in `FEATURES`.
- **The only "buttons" in the code belong to a different mechanism.** `core/confirm.py` has its own pending slot, `TIMEOUT_SECONDS = 90.0`, CONFIRM/CANCEL via `resolve(accepted)`, no origin rules, bound to the classic HUD by `bind(show, hide)` (`confirm.py:46, 68, 115`). The Legacy Pipeline Audit (F7) already records this second system. v2.0 said to "restyle `ConfirmBanner`". That would have put a 90 s confirmation outside the gate and contradicted the 60 s rule.

### 6.2 What changed
- Tool lane (inbox, chat, bell): **NOT CONNECTED**, no cards, **no answer controls**.
- The inline card and inbox card exist only as a **specification specimen** (question, risk text, expiry, how to answer, optional scope), all from the backend, with "Answer controls: not specified. None drawn."
- Component inventory: the tool variant is no longer based on `ConfirmBanner`.
- Countdown comes from the expiry the backend supplies. The GUI starts no timer from a constant. "60 s" is documented as the default.
- Spec §5.3.2 records the preserved rules:

| Rule | Source |
|---|---|
| 60 s default expiry (`confirm_ttl_seconds`), single use, one pending action | `safety.py:172, 174-190` |
| Strict local words (`yes`, `y`, `yes please`, `confirm`, `confirmed`, `i confirm`, `yes confirm`, `yes i confirm`, `yes do it`) | `safety.py:154` |
| By voice, only the "confirm" family | `safety.py:155, 222-224` |
| Remote origin refused unless `allow_remote_confirmation` | `safety.py:218` |
| A late answer gets "That confirmation expired, so I did nothing." | `safety.py:204-209` |
| An unrelated message cancels the pending action today (Audit F6); scope is **Q4, still open** | `safety.py:197, 216` |

The GUI never keeps its own copy of the word lists; it shows the backend's instruction text.

### 6.3 Remains unimplemented
The carrier, the answer mechanism, `route_input`, `tools.dispatch` (its ten conditions are untouched), and every confirmation card. `tools.dispatch` is **not enabled** by anything in v2.1.

### 6.4 Needs a decision
Claude A/C: the carrier and whether answering is by typing only or also by buttons (spec 12.1 A). If buttons are chosen, they must pass through the same gate, with the same origin rules, single use and 60 s expiry. Owner: approval of any button design. Q4 is not decided here.

---

## 7. Beyond the four: findings, and what I did with them

| Finding | Action |
|---|---|
| **Absent keys.** v2.0 says `tools.dispatch` "reports unavailable". It is absent from the Contract, so `capabilities()` never mentions it. | Added a rule (spec 0.5): an absent key is treated as not implemented. Fixed the two rows that said "reports unavailable". Cross-reference notes the other absent keys (`audit.*`, `devices.list`, `network.status`, `models.hub`, `vision.analyze`, `media.*`). |
| **Control-enablement rule.** The same defect appeared in four places. | Added spec 0.5: a control is enabled only if its Contract method exists, its key is available, and no direct legacy call is involved. Otherwise it is drawn disabled with a visible reason. |
| **Interrupt.** Classic callback through `LegacyShim`, same status as the disarm callbacks. | **Left as in v2.0** (not in your four). Tooltip adds the mic limit. Flagged for Claude A/C (12.1 E). |
| **Audio-device overlay**, push-to-talk surfacing, `set_stt_backend` [C~] | Unchanged. Same class of question; not touched. |
| **Quick message** and other chat sends | Unchanged. `send_user_message` exists. |

The 0.5 rule governs controls introduced or corrected from v2.1 on. The remaining v2.0 controls above are left for a later audit; v2.1 does not change them.

---

## 8. Constraints check

| Constraint | Status |
|---|---|
| Preserve correct v2 design decisions | Done. Palette, nine screens, state matrix, agents, Brain, memory flow, deny-first defaults, CHAT ONLY, three lanes, classification and audit panels are unchanged. |
| Do not modify project source code | Done. Diff clean. |
| Do not implement backend features | Done. Design documents only. |
| Do not resolve Q1–Q4 | Done. Q1–Q4 text in spec §12 is unchanged. Q3's owner clarification and Q4's "no scope assumed" still hold. |
| Do not invent Contract methods, events or capabilities | Done. Only Claude A's names are cited, each marked as proposed and "not in Contract 1.1". Needs with no name (capture signal, confirmation carrier) are listed as needs, unnamed. |
| Do not enable `tools.dispatch` | Done. |
| Do not authorise Claude C | Done. Spec §0.1 and §12.1 repeat that authorisation is the owner's. |
| Preserve the classic UI and backend | Done. Nothing here touches either. |
| Claude A's final decisions take precedence | Done. Nothing in v2.1 contradicts the Final Owner Decision Addendum. |

---

## 9. Final statement

**Corrected**
1. The microphone pill reports only what the backend reports ("not reported"); LIVE cannot appear without a real signal; no stop is promised; no start-up default is promised.
2. *Test reachability* and *Test inference* are disabled with a reason; *Test fallback* is not drawn; the four verification states are intact and nothing reads verified.
3. Spending approvals are NOT CONNECTED; Approve and Deny are both disabled; no direct service call.
4. Tool confirmations show no answer buttons and imply none; the 60 s expiry and strict rules are preserved; the 90 s `ConfirmBanner` is not the basis.
5. Supporting fixes: absent feature keys are treated as not available, and the three affected spec tables and the cross-reference agree.

**Still unimplemented**
Capture signal and stop path; host records, probes and fallback test; spending-approval exposure through the Contract; the confirmation carrier and answer mechanism; `route_input` and `tools.dispatch`; audit log; memory proposals. Nothing was run on Windows 7 or on the phone.

**Still needs approval or a decision**
- **Owner:** Q1–Q4 (untouched); authorisation to start implementation; Windows 7 verification; any microphone start-up policy; approval of any confirmation-button design; whether API/AUTO should be usable in the mission shell before the spending lane exists; the missing original GUI reference image.
- **Claude A / Claude C:** the items in spec §12.1 (A to E).

---

## 10. v2.1.1 narrow clarification pass

This patch clarifies four documentation/mockup points without changing source code, architecture, owner decisions, or implementation authority.

| # | Clarification | Result |
|---|---|---|
| 1 | Contract declaration versus implementation for microphone and wake tests | Added **[C/N]**: `test_microphone` and `test_wake` are declared Contract methods, but their current implementations return `NOT_IMPLEMENTED`. They remain disabled. **[N]** is reserved for functionality with no Contract method/capability implemented. |
| 2 | Microphone warning-ring visual state | Added a clearly labelled specimen, `Mic: not reported · wake setting on`. It describes the stored wake setting only and is not evidence of capture, LIVE, or armed state. |
| 3 | Approval and memory-clear prototype controls | Task Approve/Deny buttons are visibly marked demo-only and disabled. The memory-clear dialog identifies itself as a visual prototype and its destructive control remains disabled. No mockup control is represented as a live backend action. |
| 4 | SafetyGate versus Mission Shell routing | Clarified that `SafetyGate.handle_reply(text, origin)` can accept strict typed/spoken words when called, but the Mission Shell composer currently routes text to `send_user_message` and is not connected to the gate. No confirmation can currently appear or be answered in the Mission Shell. |

### Scope and verification

- No project source files were changed.
- Q1–Q4 remain open and unchanged.
- No Claude C implementation authorization is granted or implied.
- The mockup remains a visual prototype; disabled/demo controls do not execute backend actions.
- This is a documentation and HTML mockup correction only. It does not validate Windows 7, Redmi phone, audio hardware, host inference, fallback, or runtime integration.