# NIGHTFALL — Design Change Report (v1 → v2)

Companion to `NIGHTFALL_UI_UX_Design_Specification.md` v2.0. This report states what was **retained, changed, removed and deferred** from the original design after Claude A's four architecture documents were applied. Evidence base: Architecture Report, Owner Decision Addendum, Legacy Pipeline Audit, Final Owner Decision Addendum, and a re-check of the Contract (`clear_shared_memory`, memory methods, event schemas, feature keys).

## 1. Retained (unchanged or only restyled)

| Area | Retained |
|---|---|
| Visual system | Dark purple/black palette, cyan/turquoise accents, token set, typography (Segoe UI/Consolas), spacing, radius, glass without blur, focus ring, motion rules, icon rules |
| Structure | Nine-screen navigation, rail + top bar + docks + status bar shell, responsive classes (compact/standard/wide) and 1366×768 baseline |
| State model | Loading / empty / error / unavailable / offline / demo / disabled / stale matrix, now extended with NOT IMPLEMENTED vs NOT CONNECTED |
| Agents | Four-agent roster, per-agent colours, header strip, identity propagation list, personality and routing configuration, task history |
| Brain | Model registry table, validation checks, provider four-fact status, credential editor, routing tab, usage tab |
| Voice | Language, STT backend, offline model, microphone test, pipeline status, voice/test voice, wake configuration |
| Security UX | Deny-first default, redaction rules, write-only key fields, vault-unavailable behaviour |
| Interaction | Command palette, shortcuts, back/forward history, drawer inspectors, accessibility rules |
| Components | Most of the component inventory (restyled existing widgets reused) |

## 2. Changed

| # | v1 | v2 | Reason |
|---|---|---|---|
| 1 | Theme written as a replacement of `ui.C` | Theme tokens in a **new module**; classic `ui.C` untouched | Do not edit `ui.py` beyond flag and shim (Owner Addendum rule 4) |
| 2 | Shell described generically | `ui_shell` flag, `LegacyShim`, `ModulePage` (`required_features`, `on_hide` stops timers), `register_page` | Architecture §4.4, §5.1 |
| 3 | Contract keys I proposed (`creative.*`, `network.devices`, `security.*`, `workspace.*`, `local.lifecycle`) | Claude A's names (`tools.dispatch`, `models.hub`, `media.*`, `vision.analyze`, `devices.list`, `network.status`, `audit.read/write`, `workflow.builder`); anything unnamed is marked *(unnamed)* | Do not invent method names |
| 4 | One approval modal with "Allow once / Always allow" | **Three lanes** (tool / spending / task), different badges, timers (60 s / 120 s / per task), **no Always allow**, Deny default, backend-supplied risk text | Final Addendum O1; Architecture R14; Q3 |
| 5 | Chat composer; streaming implied | Chat view reloads on `conversation_changed`; **no streaming promised**; visible **CHAT ONLY** chip/banner while `tools.dispatch` unavailable; tool-result summary row (short, from backend); pending confirmation card | Audit, Final Addendum §4, O3 |
| 6 | Memory tab in Agent Center with typed "clear all" described as designed | Memory moved to **Workspace**; approved list `[C]`, proposals inbox `[P]` (NOT CONNECTED until exposed); clear flow documented from the **actual** Contract (`confirmed` + `expected_count`) and the existing GUI typed `DELETE ALL` dialog | Final Addendum O2; verified in `history_ui.py` |
| 7 | Brain: single "local runtime" notion, Load/Unload disabled | **Hosts tab** with a four-step ladder per host (Configured, Reachable, Inference verified, Fallback verified); engine-mode row; no Load/Unload rendered | Owner Addendum D2; per-request engine |
| 8 | Plan D list shown as static "planned package" | Manifest only from `models.hub`/`list_model_packages` `[P]`; no hard-coded model list | Architecture §7 |
| 9 | Security: permission matrix, generic audit with "action/target" | Inbox, Status, Capabilities (capability table + classification table), Audit (backend fields only), Privacy | Final Addendum O1, O3; Q1–Q3 |
| 10 | Network: remote-access switch, USB/hotspot/remote cards, pairing | Local-only: inference hosts, provider reachability, audio devices, read-only dashboard line, "Remote access: not available in this release" | D3 |
| 11 | Voice: Start listening button, Transcription tab, camera preview | No Contract method starts the mic: wake-arming toggle and classic push-to-talk only; **no transcript tab**; camera "not implemented" | Contract has no start/stop mic or transcript stream |
| 12 | Creative Studio: full disabled forms | Single NOT IMPLEMENTED panel | "Do not present future media as local capability" |
| 13 | Workspace: files, projects, backups, exports, automations | Files (read-only), Memory, Task outputs | Contract has only list/preview |
| 14 | Emergency stop (mic, camera, tasks) | **Interrupt** with scope shown exactly as the backend reports (current interrupt does not cancel Nightfall request/pending gate/tool) | Audit §2 Q4, P8 |
| 15 | Mic/camera pills | Camera pill says "not implemented", not "Off"; persistent LIVE indicator kept | No camera feature exists |
| 16 | Overview "Devices" panel, "Providers 1/12 ready" examples | "Inference hosts" with ladder label; counts only from Contract; unconnected lanes read "not connected", never 0 | Honest status |
| 17 | Mission Logs with audit-like columns | Mission Logs: short, non-sensitive entries + fixed scope notice; full tool records only in Security → Audit | O3 |
| 18 | "If audit write fails the action does not proceed" | Removed from the GUI spec (backend behaviour, not designed by the UI) | Not stated in architecture |

## 3. Removed

Per-agent permission matrix (out of scope for release 1) · "Always allow" and "Remember this decision" · remote-access switch, USB/hotspot/remote cards, device pairing/discovery/forget/block, `set_exposure` · Load/Unload buttons (until `models.hub`) · Transcription tab · camera preview, image analysis forms · Creative Studio forms and previews · workspace write-operation controls, projects, backups, exports · Emergency stop · legacy Gemini `SetupOverlay`, static HUD tiles, HUD remote button (not carried into the mission shell).

## 4. Deferred (designed intent kept in v1, not shown in release 1)

Automation/workflow builder (Design 5) until `workflow.builder` exists · image/video workflows until a backend and job contract exist · camera and image analysis · workspace write operations and backups · floating panels (phase 2) · per-agent tool permissions · remote/private-network features (reserved for a later phase) · host fallback *test* control until a safe backend test exists (design flags this as an open question).

## 5. New in v2

CHAT ONLY chip/banner · tool-result summary row · pending-tool-confirmation card with expiry and backend-supplied instructions · three-lane approval inbox · classification-table panel (empty state "awaiting owner approval") · audit viewer · security status rows with sources · four-step host verification ladder · endpoint-protection warning (only when reported) · memory proposals inbox (NOT CONNECTED) · memory clear flow tied to the real Contract · engine-mode row · "not measurable" GPU · capability tags [C] [C~] [P] [N] across the spec · contract dependency register.

## 6. Items I could not resolve

Q1–Q4 (owner), the carrier for tool confirmations, whether GUI buttons may answer confirmations, memory proposal representation, spending-approval plumbing, the missing GUI reference image. See `NIGHTFALL_Outstanding_Owner_Decisions.md`.
