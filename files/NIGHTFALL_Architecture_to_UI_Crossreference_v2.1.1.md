# NIGHTFALL — Architecture-to-UI Cross-reference (v2.1.1)

**v2.1.1 note.** This is a narrow clarification patch over B-2's v2.1 cross-reference. The four original v2.1 corrections remain unchanged: microphone, inference-host tests, spending approvals, tool confirmations. All other rows are as in v2.0. Feature keys `tools.dispatch`, `audit.*`, `devices.list`, `network.status`, `models.hub`, `vision.analyze` and `media.*` are **absent from `agent_contract.FEATURES`** in Contract 1.1, so a UI built on `capabilities()` treats them as not available. A control is enabled only if its Contract method exists, its key is `available`, and no direct legacy-service call is involved (Spec 0.5).

Maps each important interface component to its backend dependency. Tags: **[C]** existing Contract method/event · **[C~]** existing but incomplete/unverified · **[C/N]** Contract method declared but implementation returns `NOT_IMPLEMENTED` · **[P]** proposed addition (name from Claude A, or *(unnamed)*) · **[N]** no Contract method/capability implemented. "Spec" = section of `NIGHTFALL_UI_UX_Design_Specification.md`. Runtime availability always comes from `capabilities()`.

## 1. Shell and global

| UI component | Spec | Contract / source | Key | Tag | Behaviour when not available |
|---|---|---|---|---|---|
| Agent selector | 4.2 | `list_agents`, `get_agent_statuses`; `agent_status_changed`, `agent_identity_changed` | `agents.identity`, `agents.status` | [C] | "Agents unavailable: {reason}" |
| Mode switch | 4.2 | `get_agent_ai_config`, `set_agent_ai_config`; `agent_config_changed` | `ai.config` | [C] | options disabled per `supported_modes` |
| Model chip / fallback note | 4.2 | `get_agent_ai_config`, `get_provider_status` | `ai.config`, `providers.status` | [C] | "No model reported" |
| Mic pill | 4.2, 5.4 | `get_wake_config` (stored wake setting only). `AgentState.LISTENING` is **not** evidence of capture (idle label in classic code; no producer found in the adapter). | `wake.config` | [C] setting · capture state **[N]** (no backend signal) | "Mic: not reported"; LIVE never shown in this build |
| Camera pill | 5.4 | — | `vision.*` | [N] | "Camera: not implemented" |
| Approvals bell | 5.3 | `approval_requested`, `list_tasks` (task lane); tool lane *(unnamed, not in Contract 1.1)*; spending lane `respond_spending_approval` *(named by Claude A, not in Contract 1.1)* | `tasks.approval`; `tools.dispatch` (absent from Contract 1.1) | [C] task · [P] tool · [P] spending | per-lane "not connected"; spending Approve/Deny disabled |
| Connection ring / banners | 4.2 | `adapter_info`, `capabilities`; `backend_state`, `capabilities_changed` | — | [C] | Disconnected / Mismatch / DEMO |
| CHAT ONLY chip + banner | 6.2 | `capabilities` entry | `tools.dispatch` | [P] | (is the unavailable state) |
| Interrupt | 5.6 | classic callback via `LegacyShim`; scope report *(unnamed)*. Does not stop microphone capture. | — | [C~] | tooltip states limits, including "does not stop microphone capture" |
| Status bar CPU/RAM | 4.6, 6.1 | local metrics (not Contract); `get_resource_snapshot` | — | [C~] / [P] | GPU "not measurable" |

## 2. Overview

| UI component | Contract / source | Key | Tag |
|---|---|---|---|
| Active agent card | `get_agent_statuses`, `get_agent_ai_config` | `agents.status`, `ai.config` | [C] |
| Health: local engine | `get_local_brain_settings.runtime_found` | `local.registry` | [C] |
| Health: inference host label | `list_devices`, `test_device` *(results unnamed; none of these is in Contract 1.1)* | `devices.list` (absent from `FEATURES`) | [P] — no test started from Overview |
| Health: vault | `get_credential_vault_status` | `credentials.vault` | [C] |
| Health: providers | `list_providers`, `get_provider_status` | `providers.list`, `providers.status` | [C] |
| Health: capabilities count | `capabilities` | — | [C] |
| Four agent cards | `get_agent_statuses` | `agents.status` | [C] |
| Running tasks | `list_tasks`; `task_changed` | `tasks.create` | [C] |
| Approvals summary | see bell | `tasks.approval`, `tools.dispatch` | [C] task · [P] tool · [P] spending (classic-only today) |
| Recent activity | `get_activity_log`; `log_entry` | `logs.read` | [C] |
| Quick message | `send_user_message` | `agents.messaging` | [C] (chat only) |

## 3. Agent Center

| UI component | Contract / source | Key | Tag |
|---|---|---|---|
| Roster, identity, description | `list_agents` (`AgentIdentity`) | `agents.identity` | [C] |
| Shared-queue note | `get_local_brain_settings.concurrency_note` | `local.registry` | [C] |
| Message list | `get_conversation`, `list_conversations`; `conversation_changed` | `history.browse` | [C] |
| Streaming reply | `chat_reply` | — | [P] (not promised) |
| Composer | `send_user_message` | `agents.messaging` | [C] |
| Tool summary row / audit link | archive summary + `get_audit_log` | `tools.dispatch`, `audit.read` | [P] |
| Pending tool confirmation card | structured `confirmation_requested` *(carrier unnamed; cannot appear today — typed commands never reach the gate)*. Specimen only; **no answer buttons**. Not based on `ConfirmBanner` (`core/confirm.py`, 90 s). | `tools.dispatch` (absent from Contract 1.1) | [P] |
| Confirmation answer buttons | **Not drawn.** Answer method *(unnamed, undecided)*; the gate method `SafetyGate.handle_reply(text, origin)` accepts typed/spoken words when called, but the Mission Shell composer is not connected to it; its text currently goes to `send_user_message` | `tools.dispatch` | [P] — pending Claude A/C decision; 60 s expiry and strict rules preserved as rules (Spec 5.3.2) |
| Search, retrieval strip | `search_conversations`, `get_last_retrieval`; `retrieval_performed` | `history.search`, `history.retrieval` | [C] |
| Export | `export_conversations` | `history.export` | [C] |
| Delete (single / whole archive) | `delete_conversations(ids, confirmed)`, `delete_all_conversations(agent_id, confirmed, expected_count)` | `history.delete` | [C] |
| Tasks tab | `list_tasks`, `get_task`, `create_task`, `cancel_task`, `request_task_review`, `respond_task_approval` | `tasks.*` | [C] |
| Identity editor | `validate_agent_name`, `set_agent_identity`, `reset_agent_identity` | `agents.rename` | [C] |
| AI routing | `get_agent_ai_config`, `set_agent_ai_config`, account pool methods | `ai.config`, `credentials.profiles` | [C] |
| Personality | `get_personality`, `set_personality`, presets | `personality.*` | [C] |

## 4. Brain Manager

| UI component | Contract / source | Key | Tag |
|---|---|---|---|
| Local model registry | `get_local_brain_settings`, `register_local_model`, `unregister_local_model`, `set_default_local_model` | `local.registry` | [C] |
| Validation / deep validation | `validate_local_model` | `local.validate` | [C] |
| Per-agent local model | `set_agent_local_model` | `local.agent_override` | [C] (if supported) |
| Runtime options | `set_local_runtime_options` | `local.runtime_options` | [C] |
| Config-mismatch warning | `effective_model_path`, `effective_differs_reason`, `env_overrides` | `local.registry` | [C] |
| Engine-mode row | `concurrency_note` (+ documented per-request engine) | `local.registry` | [C] |
| Resource estimate | memory check in `ModelValidation`; `get_resource_snapshot` | `local.validate`, `models.hub` | [C~]/[P] |
| Package manifest | `list_model_packages`, `get_model_status` | `models.hub` | [P] |
| Load / Unload | `load_model`, `unload_model` | `models.hub` | [P]/[N] — not rendered |
| Host cards: Configured | host record *(unnamed)*; `list_devices`, `set_device_endpoint` (named by Claude A; not in Contract 1.1). Endpoint editor drawn disabled. | `devices.list` | [P]; today `config/api_keys.json` [C~]; step reads "Not reported" |
| Host: Reachable | `test_device`. **Test reachability drawn disabled** ("The Contract has no `test_device` method yet"). | `devices.list` | [P] — step reads "Not tested" |
| Host: Inference verified | `test_device` (completion test) *(result record unnamed)*. **Test inference drawn disabled.** | `devices.list` | [P] — step reads "Not tested" |
| Host: Fallback verified | fallback test *(unnamed)*. **Test fallback not drawn.** | `devices.list` | [P] — never shown without a recorded test; reads "Not tested" |
| Fallback-active badge | `AIConfig` / status `fallback_active` | `ai.config` | [C] |
| Provider cards (four facts) | `list_providers`, `get_provider_details`, `get_provider_status` | `providers.*` | [C] |
| Gemini hold | `activation_hold` | `providers.status` | [C] |
| Provider / profile test | `test_provider_profile`, `test_provider_connection` | `providers.test` | [C] |
| Model id check | `validate_model_id`, `list_models` | `providers.model_check` | [C] |
| Credential editor | `list/save/remove_credential_profile`; `credentials_changed` | `credentials.profiles` | [C] |
| Usage | existing `UsagePage` | — | [C~] |

## 5. Creative Studio, Voice and Vision

| UI component | Contract / source | Key | Tag |
|---|---|---|---|
| Creative status panel | `capabilities` | `media.image`, `media.video` | [N] |
| Recognition language | `get_speech_settings`, `set_stt_language` | `stt.language` | [C] |
| STT backend | `set_stt_backend` | `stt.backend` | [C~] |
| Offline model | `set_offline_model_path`, `validate_offline_model` | `stt.offline_models` | [C] |
| Microphone test | `test_microphone` is declared in Contract 1.1 but returns `NOT_IMPLEMENTED` ("no microphone capture service"). Control drawn disabled. | `stt.mic_test` | [C/N] |
| Pipeline status | `get_speech_pipeline_status`; `pipeline_stage_updated` | `stt.pipeline` | [C] |
| Voice config / options | `get_voice_options`, `get_voice_config`, `set_voice_config`, `check_voice_language_support` | `tts.voices` | [C]/[C~] |
| Test voice | `test_voice` | `tts.test` | [C] |
| Wake config / phrase / test / arbitration | `get/set_wake_config` (stored setting; backend never reports `armed`), `validate_wake_phrase`, `test_wake` (declared Contract method; returns `NOT_IMPLEMENTED`, **[C/N]**), `get/set_wake_arbitration`; `wake_detected` | `wake.*` | [C] config · [N] `test_wake` |
| Push-to-talk | classic callback via `LegacyShim` (architecture intent, not code). Disarm control drawn disabled: no verified mission-shell path, no observable result. | — | [C~] |
| Image analysis | `analyze_image` | `vision.analyze` | [N] |
| Camera | none | `vision.*` | [N] |

## 6. Workspace

| UI component | Contract / source | Key | Tag |
|---|---|---|---|
| File list | `list_workspace_files` | `tasks.workspace` | [C] |
| Preview | `read_workspace_file_preview` | `tasks.workspace` | [C] |
| Memory list / add / edit / delete | `list_shared_memory`, `save_shared_memory`, `delete_shared_memory`; `memory_changed` | `memory.shared` | [C] |
| Memory clear all | `clear_shared_memory(confirmed, expected_count)`; GUI `confirm_action(typed_phrase)` (GUI-side) | `memory.shared` | [C] |
| Memory proposals | list / approve / reject *(unnamed)* | `memory.shared` or new | [P] |
| Task outputs | `list_tasks`, `get_task` | `tasks.create` | [C] |
| File write ops, projects, backups, exports | — | — | [N] (not shown) |

## 7. Network and Devices (release 1: local only)

| UI component | Contract / source | Key | Tag |
|---|---|---|---|
| Inference host list | `list_devices`, `get_device_status`, `test_device` (none in Contract 1.1); test controls disabled | `devices.list` | [P] |
| Provider reachability | `get_provider_status` | `providers.status` | [C] |
| Audio devices | classic `AudioDeviceOverlay` | — | [C~] |
| Dashboard status line | `get_network_status` | `network.status` | [P] — read-only; no switch |
| Remote access | — | — | out of scope; static statement only |

## 8. Security Center

| UI component | Contract / source | Key | Tag |
|---|---|---|---|
| Task approvals | `respond_task_approval`; `approval_requested`; `list_tasks` | `tasks.approval` | [C] |
| Spending approvals | `respond_spending_approval(approval_id, approved)` / `decide_spending_approval` (named by Claude A; **neither in Contract 1.1**). Lane NOT CONNECTED; Approve **and** Deny disabled; no direct `svc.*` call. | — | [P]; classic-only today (`backend.svc.decide_spending_approval`) |
| Tool approvals | structured tool-confirmation results *(carrier unnamed)*. Lane NOT CONNECTED; no answer buttons. | `tools.dispatch` (absent from Contract 1.1) | [P] |
| Vault status | `get_credential_vault_status`, `list_credential_profiles` | `credentials.vault` | [C] |
| `tools.dispatch` status row | `capabilities` | `tools.dispatch` | [P] |
| Capability table | `capabilities` | — | [C] |
| Classification table | policy table *(read method unnamed)* | `tools.dispatch` | [P] — contents not designed (Q1) |
| Unclassified actions | same | same | [P] — "Unavailable — not yet classified" (Q3) |
| Audit viewer | `get_audit_log(filter)` | `audit.read` | [P] |
| Retention indicator | backend-supplied *(unnamed)* | `audit.read` | [P] (Q2) |
| Provider holds | `get_provider_status` (`activation_hold`) | `providers.status` | [C] |
| Endpoint protection line | host record `auth` | `devices.list` | [P] |
| Privacy: archive deletion | `delete_all_conversations` | `history.delete` | [C] |
| Privacy: wake arming | `set_wake_config` | `wake.config` | [C] |

## 9. Settings and Mission Logs

| UI component | Contract / source | Key | Tag |
|---|---|---|---|
| Diagnostics (adapter, capabilities) | `adapter_info`, `capabilities` | — | [C] |
| Mission Logs table | `get_activity_log`; `log_entry` | `logs.read` | [C] |
| GUI error reporting | `log_gui_event` | `logs.write` | [C] |
| Log export | file dialog | — | [C~] |
| Appearance / layout / notifications | local GUI settings | — | local |

## 10. Events used

Existing: `agent_status_changed`, `agent_identity_changed`, `agent_config_changed`, `provider_status_changed`, `model_switched`, `speech_settings_changed`, `pipeline_stage_updated`, `wake_detected`, `task_changed`, `approval_requested` (task lane), `conversation_changed`, `memory_changed`, `retrieval_performed`, `log_entry`, `credentials_changed`, `capabilities_changed`, `backend_state`.
Proposed: `chat_reply` (Claude A); tool-confirmation carrier (unnamed); host-test results (unnamed); memory-proposal changes (unnamed).
