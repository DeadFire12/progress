# TopAgent-NightFall — NIGHTFALL Universal Project Handoff Dossier

**Document version:** 5.0 PRIVATE MASTER EDITION  
**Prepared:** 17 December 2026  
**Status:** Consolidated master handoff merging the complete V4.0 and V4.1 project dossiers, including the four-plan A/B/C/D model comparison, ratings, storage estimates, technical history, architecture, device records, implementation notes, privacy rules, and handoff instructions. This remains a continuity map, not proof that every planned feature is implemented.  
**Primary reference:** the user-maintained project-progress repository, file `plan.1.md` (repository owner/path intentionally omitted)  
**Purpose:** Give a new assistant enough retained context to understand and continue the project, while clearly stating what it cannot access or verify.

> This is the master map, not a claim that every feature is already built. Sections are labelled **Existing**, **Tested**, **Planned**, or **Needs verification**. Do not overwrite a working component merely because a proposed file or architecture appears below. First inspect the actual repository, preserve a backup, then implement one milestone at a time.


> **For any receiving chatbot:** Read this whole document before suggesting changes. It is a project handoff, not direct access to the user's laptop or phones. Device/source inspection still requires user-provided files, diagnostics, or explicitly authorized connected tools. Do not claim access you do not have.

**Private edition note:** This edition includes a limited personal working profile because the user explicitly requested a more complete private handoff. It excludes credentials, secret tokens, account identifiers, device serials/IMEIs, exact home/network identifiers, private memory dumps, and sensitive health, safety, family, or relationship history. Do not expand the profile by scraping private files or copying raw personal conversations. Uploading this Markdown file to a hosted AI service still sends its contents to that service provider; the user should review that service's privacy and retention terms first. This file is not appropriate for a public repository.


## V5 consolidation and document-control note

**What this edition combines:** the uploaded `TopAgent-NightFall_Universal_Project_Handoff_Dossier_v4_PRIVATE(2).md` and `TopAgent-NightFall_Universal_Project_Handoff_Dossier_v4.1_PRIVATE(1).md`.

**Merge result:** V4.1 already contained the full substantive V4 body, with the V4.1 header updates and the added Section 5.7 model-package plans. V5 uses that complete V4.1 body as its base, retains the original V4.0 and V4.1 change records below, and adds a consolidated version history and navigation index. The earlier V4.0 metadata/status wording is preserved in the version history. No unique V4 or V4.1 technical section was intentionally discarded.

**Source-file audit (the two uploaded inputs):**

| Source | Uploaded size | Lines | SHA-256 |
|---|---:|---:|---|
| `TopAgent-NightFall_Universal_Project_Handoff_Dossier_v4_PRIVATE(2).md` | 205,063 bytes | 2,968 | `ec68831c9799be63fe2c4a9a2838cbb26304fa2f72f46e6a34acab909a3f3c1c` |
| `TopAgent-NightFall_Universal_Project_Handoff_Dossier_v4.1_PRIVATE(1).md` | 225,945 bytes | 3,206 | `97c2905fe1d7e7bbbc22045350cd7e73ad864b175eb017186f2cd8f4570cb500` |

The source comparison found that V4.1 retained the substantive V4 body and added the model-plan comparison section, while updating document metadata and the change-record heading. The hashes above identify the exact two inputs used for this merge.

**Source priority and truth labels:**

1. The active source tree and current device diagnostics are the engineering truth for implementation status.
2. User-supplied project files and reports establish what those files actually say, but may describe historical snapshots.
3. Conversation summaries and retained notes are continuity aids, not proof that a process, server, provider, or feature is currently active.
4. Model-package plans A/B/C/D are design alternatives and estimates, not installed or end-to-end validated model stacks.
5. Where two records differ, preserve the historical statement and mark the discrepancy for verification rather than silently rewriting history.

**Completeness boundary:** V5 consolidates the two supplied master maps and the project/model-plan material represented in them. It is not a literal export of every conversation, every source archive, every local file, or every device state. The privacy exclusions in the Private edition note remain in force.

## Master table of contents

This index links to the numbered sections in the consolidated dossier. The detailed subsections remain in their original order.

- [1. Project statement](#1-project-statement)
- [2. Current project position](#2-current-project-position)
- [3. Target architecture](#3-target-architecture)
- [4. Mission Control dashboard](#4-mission-control-dashboard)
- [5. Offline model catalogue — the brains](#5-offline-model-catalogue-the-brains)
- [6. Offline runtimes and platform choices](#6-offline-runtimes-and-platform-choices)
- [7. Online API provider catalogue](#7-online-api-provider-catalogue)
- [8. Fish Audio and ElevenLabs — online text-to-speech plan](#8-fish-audio-and-elevenlabs-online-text-to-speech-plan)
- [9. Photo understanding, webcam vision, and camera support](#9-photo-understanding-webcam-vision-and-camera-support)
- [10. Files, creation, and research](#10-files-creation-and-research)
- [11. Network and server architecture](#11-network-and-server-architecture)
- [12. Cross-platform plan: Windows, Linux distributions, macOS, and Android later](#12-cross-platform-plan-windows-linux-distributions-macos-and-android-later)
- [13. Python files to create or complete](#13-python-files-to-create-or-complete)
- [14. Secrets, privacy, and reliability](#14-secrets-privacy-and-reliability)
- [15. Start, test, and stop the current Termux model servers](#15-start-test-and-stop-the-current-termux-model-servers)
- [16. Startup on the future PC/Linux/macOS application](#16-startup-on-the-future-pclinuxmacos-application)
- [17. Implementation order and milestones](#17-implementation-order-and-milestones)
- [18. Test and release checklist](#18-test-and-release-checklist)
- [19. Immediate next actions](#19-immediate-next-actions)
- [20. Source links and verification notes](#20-source-links-and-verification-notes)
- [21. Final project rule](#21-final-project-rule)
- [22. Universal handoff dossier: what another chatbot must understand](#22-universal-handoff-dossier-what-another-chatbot-must-understand)
- [23. Chronology: earliest retained project record to current checkpoint](#23-chronology-earliest-retained-project-record-to-current-checkpoint)
- [24. Hardware and device dossier](#24-hardware-and-device-dossier)
- [25. Lily's actual recorded architecture and modules](#25-lilys-actual-recorded-architecture-and-modules)
- [26. Source-of-truth files, archives, and what is missing](#26-source-of-truth-files-archives-and-what-is-missing)
- [27. Voice status: Windows Lily, Android Termux, and future TTS](#27-voice-status-windows-lily-android-termux-and-future-tts)
- [28. Cross-platform operation and device discovery](#28-cross-platform-operation-and-device-discovery)
- [29. Complete feature/file map for future implementation](#29-complete-featurefile-map-for-future-implementation)
- [30. Network topology: all supported connection cases](#30-network-topology-all-supported-connection-cases)
- [31. Server operation quick reference](#31-server-operation-quick-reference)
- [32. Preferences and collaboration protocol](#32-preferences-and-collaboration-protocol)
- [33. Project rules that must not be lost](#33-project-rules-that-must-not-be-lost)
- [34. Unknowns and open questions for future verification](#34-unknowns-and-open-questions-for-future-verification)
- [35. Universal prompt for a new chatbot](#35-universal-prompt-for-a-new-chatbot)
- [36. Final continuity statement](#36-final-continuity-statement)
- [37. Private personal working profile supplied for continuity](#37-private-personal-working-profile-supplied-for-continuity)
- [38. Project lineage: from JARVIS prototype to Lily and NIGHTFALL](#38-project-lineage-from-jarvis-prototype-to-lily-and-nightfall)
- [39. Additional device and environment notes](#39-additional-device-and-environment-notes)
- [40. Additional project rules and collaboration details](#40-additional-project-rules-and-collaboration-details)
- [41. Expanded universal handoff instructions for another AI](#41-expanded-universal-handoff-instructions-for-another-ai)
- [42. Private edition completeness statement](#42-private-edition-completeness-statement)
- [Plan A/B/C/D package comparison](#57-model-package-plans-a-b-c-and-d-comparison-and-selection-map)
  - [Executive comparison](#571-executive-comparison)
  - [Capability coverage](#572-capability-coverage-matrix)
  - [Plan A](#573-plan-a-lightweight-starter)
  - [Plan B](#574-plan-b-advanced-accuracy-quantized-workstation-tier)
  - [Plan C](#575-plan-c-flagship-bf16-tier)
  - [Plan D](#576-plan-d-compact-complete-media-tier-d3)
  - [Ratings and scoring](#577-rating-method-and-scorecard)
  - [Storage and hardware reality](#578-storage-planning-and-hardware-reality)
  - [Deployment path](#579-recommended-acquisitiondeployment-path)
  - [Model/source references](#5710-modelsource-verification-references)

---

---

## 1. Project statement

### NIGHTFALL — the ecosystem


NIGHTFALL is the larger, modular technical platform: a private, extensible environment for learning, building, researching, automating, monitoring, and running authorized technical experiments. It is designed to work across personal computers and mobile devices, with local-first operation and carefully controlled online connections.

### TopAgent-NightFall — the central coordinator

TopAgent-NightFall is the system-level coordinator for the NIGHTFALL ecosystem. It is the stable technical identity for orchestration, task routing, policy enforcement, provider/model selection, shared services, approvals, and task-state management. It is not a fifth conversational agent and should not be tied to any one agent's display name or personality.

### Lily — one configurable agent in the ecosystem

Lily is one of the four named agents and remains the established user-facing assistant identity in the existing application. Her documented assistant capabilities include conversation, explanations, local-model interaction, optional provider routing, memory/context services, voice-related integration, and access to approved tools through the shared application. These capabilities are mediated by the coordinator and shared services; they do not make Lily the name of the whole NIGHTFALL platform.

Agent display names are user-configurable. Renaming Lily to Amy, for example, must change only the display identity and associated user-editable persona settings. It must not rename NIGHTFALL, TopAgent-NightFall, internal agent IDs, services, APIs, archives, or code modules.

### Project mission

**Build a useful, private-by-default assistant that can run locally, understand text and permitted media, help create and inspect files, support programming and research, monitor the health of its own environment, and connect the user's trusted devices. It should make difficult technical tasks easier to understand and safer to perform, while remaining transparent, controllable, and portable.**

### Core principles

1. **Local-first:** local models and local tools are the default. Internet services are optional, visible, and separately controlled.
2. **One coordinator, four configurable agents:** TopAgent-NightFall routes tasks to the selected agent and the most suitable model or tool instead of expecting one tiny model to do everything.
3. **Human approval for consequential actions:** file overwrites, system changes, shell commands, network changes, camera/microphone activation, and cloud transmission require clear approval.
4. **No silent surveillance:** no hidden camera, microphone, screen capture, or background recording. Show an active indicator and provide immediate stop controls.
5. **Portable core:** business logic is shared across Windows, Linux distributions, macOS, and later Android. OS-specific behavior lives in separate adapters.
6. **Honest capability reporting:** display the selected model, runtime, online/offline state, errors, and known limitations. Never claim a task succeeded before verifying the result.
7. **Authorized technical work:** cybersecurity tools and experiments stay inside systems and labs the user owns or has explicit permission to test.
8. **Reversible changes:** back up before editing, preserve known-good models and configurations, and keep rollback paths.

---

## 2. Current project position

This section records the latest known state. A process may have stopped or a file may have moved since the last test, so use the check commands below before assuming a server is currently running.

### 2.1 Devices and development environments

| Device / environment | Known details | Project role |
|---|---|---|
| Main laptop | HP Laptop 15-bs0xx; Windows 7 Ultimate 64-bit; Intel 7th-generation mobile CPU class; Intel HD 620 and AMD Radeon R7 M340; at least 8 GB RAM | Legacy Windows compatibility target; local development and UI testing |
| Kali VM | Kali Linux in VirtualBox; last recorded VM memory allocation 3 GB and 2 virtual CPU cores | Modern Linux test environment, networking and authorized isolated labs |
| Android phone | Redmi 15 4G; Android 15; Snapdragon 685; 8 GB RAM variant; approximately 7.46 GiB usable system RAM | Current portable local-inference test device and future mobile client |
| Storage | E: is the user's preferred working drive; D: is reserved for another family member | Use E: for new Windows project work unless the user changes this |
| Python on legacy Windows | Python 3.8.10 used in existing Lily work | Preserve a Python 3.8 legacy environment where required; do not assume every current dependency supports it |


### 2.1.1 Existing folders and legacy project notes

The known working folders have appeared in more than one place. They must be inventoried before consolidation; do not assume they are identical copies of one repository.

| Known location / artifact | Recorded detail | Action |
|---|---|---|
| `Desktop\Lily` | Earlier local Lily setup using Python 3.8, a Qwen GGUF model, and a llama.cpp executable | Identify whether this is still the primary Windows branch |
| `Desktop\Lily-MARK-LIV-Local-Win7` | Legacy Windows 7-focused branch; around 16 actions/plugins were recorded | Preserve as the legacy branch until its functions are compared with the current app |
| `Lily_backup_before_wakeword.py` | Backup created before wake-word work | Preserve as a historical rollback copy; do not overwrite it |
| `E:\DEAD FIRE\Documents\Lily's Confession` | A Lily UI project; a previous run showed `NameError: panel_layout is not defined` in `lily_ui.py` around line 87 | Treat as a known historical defect to re-check against the current source, not proof it remains broken |
| `E:\DEAD FIRE\Documents\Love letter\code-to-heart` | Separate project; PowerShell previously could not find `npm` | Do not merge this side project into NIGHTFALL/Lily without a deliberate decision |
| the user-maintained project-progress repository | Public project-progress repository containing `plan.1.md` | Use as the roadmap reference; it is not necessarily the actual Python application repository |

Legacy Windows voice/UI notes:

- `pyttsx3` was used for local speech output, with a recorded rate of about 175 and volume 1.0.
- `openwakeword` 0.5.1 and a `hey_jarvis` wake-word profile were explored.
- `onnxruntime` 1.10.0 produced a Windows 7 compatibility warning in that environment.
- These notes describe historical experiments. They do not prove that always-on listening or reliable offline speech-to-text is currently working.
- A prior build environment recorded CMake 3.19.8 and GCC 16.2.0, with OpenMP-related build issues. Re-check the actual toolchain before using those versions as assumptions.

The original long-term NIGHTFALL plan also referred to a seven-phase structure, but the exact wording of its seventh phase is not present in the accessible notes. This master roadmap expands the visible work into implementation milestones; it does not invent the missing original phase description.

**Important platform split:** Windows 7 is a legacy compatibility target, not the baseline for new dependencies. Build the mainline app for current Linux, macOS, and supported modern Windows first. Keep a smaller, separately tested Windows 7 compatibility profile. Recent model runtimes and prebuilt inference binaries may rely on Windows APIs that Windows 7 does not provide. Do not promise that a current upstream `llama.cpp` binary will run on Windows 7 without testing the exact build.

### 2.2 Existing local models and recorded tests

| Model | Last-known endpoint | Recorded result | Current interpretation |
|---|---:|---|---|
| Qwen2 0.5B Q4_K_M | Phone, port `8080` | About 21 tokens/second on a short baseline; failed the tested ordered-unique coding task | Fast baseline and rollback option, but too small to trust for more demanding coding/reasoning |
| Qwen3 1.7B Q4_K_M | Phone, port `8081` | Verified file checksum was `d2387ca2dbfee2ffabce7120d3770dadca0b293052bc2f0e138fdc940d9bc7b5`; simple Python explanation worked at about 7.5 tokens/second; longer logic-puzzle response became repetitive/incomplete | Keep as an evaluation model; do not treat one simple success as proof of strong reasoning |
| Qwen2.5 Instruct GGUF, filename `qwen2.5-1.5b-instruct-q4_k_m.gguf` | Phone, port `8082` (last configured for loopback only) | Model loaded; server reported about 1.777B parameters; about 8.3–9 tokens/second in simple tests; passed one ordered-unique coding task, failed a debugging task, and gave incomplete logic-puzzle reasoning | Best currently recorded simple coding result of these three, but reliability remains limited and it needs a broader benchmark |

The Qwen2.5 filename says `1.5B`, while the GGUF metadata / server reported about `1.777B` parameters and a `1.8B` size label. Keep the actual file and metadata record together; do not rename it to imply a different architecture or parameter count.

#### Last-recorded Termux model files

- Qwen2: `~/qwen2-0_5b-instruct-q4_k_m.gguf`
- Qwen3 verified: `/storage/emulated/0/Download/Qwen3-1.7B-Q4_K_M.verified.gguf`
- Qwen2.5 Instruct: `/storage/emulated/0/Download/PC/LilyModels/qwen2.5-1.5b-instruct-q4_k_m.gguf`
- llama.cpp source/build: `~/llama.cpp`

#### Last-recorded server settings

- Qwen2 on `8080`: bound to `0.0.0.0` in the recorded command, therefore reachable from the phone's LAN if firewall/network rules permit.
- Qwen3 on `8081`: bound to `0.0.0.0` in the recorded command, therefore potentially reachable from the LAN.
- Qwen2.5 on `8082`: bound to `127.0.0.1`, therefore intended for phone-local access only.
- Phone Wi-Fi address at one recorded test: `<PHONE_LAN_IP_AT_LAST_TEST>`.
- Kali previously reached the phone's Qwen API over the same Wi-Fi network. This is a proven earlier connection, not merely a proposed design.

**Security warning:** the recorded Qwen2/Qwen3 servers did not have an application authentication layer. Do not expose ports `8080` or `8081` to an untrusted network or the public internet. The future design should bind the model server to loopback and expose only a small authenticated Lily gateway to trusted clients.

### 2.3 Provider controller status

The latest accessible project roadmap records the following state:

| Capability | Latest recorded state |
|---|---|
| Provider router | Present |
| Per-agent provider choices and fallback policies | Implemented in the backend design |
| Local provider | Implemented |
| OpenAI adapter | Implemented; live provider call not confirmed |
| Anthropic adapter | Implemented; live provider call not confirmed |
| Gemini adapter | Present but deliberately held |
| Secure credential-storage design | Present; real Windows DPAPI persistence not verified |
| Nine additional catalogue providers | Not implemented in the integration report |
| Automated tests | A report recorded 310 focused backend/integration tests passing and 25 skipped; this does not prove a real paid/cloud API request works |

**Conclusion:** the architecture exists, but the universal API controller is not yet proven production-ready. First audit the current source, make one permitted real-provider request under an eligible adult-managed account if appropriate, verify secrets and fallback, then add providers one at a time. Do not rewrite the provider router from scratch before inspecting it.

### 2.4 Offline speech recognition checkpoint

**Project status: deliberately paused.** No new microphone experiments, Whisper tuning, or replacement of the working setup should be started until the model/network/API foundations are stable and the user explicitly chooses to resume voice work.

Recorded Termux/Android findings:

- `whisper.cpp` built successfully in the Termux environment.
- A small Whisper model was verified and a real microphone recording was transcribed.
- The bundled 11-second sample took about 27 seconds in one test; peak Whisper process memory was about 746 MB.
- Real microphone accuracy was not fully measured, so the transcription result is not a validated accuracy benchmark.
- No complete, dependable always-on speech-recognition service has been finished.
- The current Termux Qwen servers provide text inference; they do not themselves mean that offline voice recognition is running.
- The legacy Windows Lily branch also explored `pyttsx3` for local speech output and `openwakeword` for a wake-word trigger. TTS output and wake-word detection are separate from speech-to-text; neither proves that a complete offline ASR pipeline is ready.

**Current statement to display in project UI:** `Offline voice recognition: PAUSED. whisper.cpp build and a basic recording test exist, but real-world accuracy, latency, and continuous operation are not validated. Existing model servers remain untouched.`

### 2.5 What is not yet confirmed

- Exact current state of every server process after the last recorded tests.
- Exact current canonical Windows source folder; several Lily folders exist from earlier work.
- Whether all existing provider adapters still match current upstream API versions.
- Whether secure credential storage works end-to-end on Windows 7, Kali/Linux, macOS, and Android.
- Whether the webcam pipeline exists in the source. It is a planned feature, not a confirmed completed one.
- Whether a full camera-capable model/runtime is installed on the laptop.
- Whether an online TTS account/API is available under the provider's current terms and the user's eligibility.
- Whether the current Windows 7 Python UI can run the exact same dependency set as the mainline Linux/macOS application.

---

## 3. Target architecture

### 3.1 One coordinator and specialist agents

```text
                 ┌───────────────────────────────┐
                 │       NIGHTFALL Mission Control│
                 │ Dashboard / approvals / logs  │
                 └───────────────┬───────────────┘
                                 │
                 ┌───────────────▼───────────────┐
                 │        TopAgent-NightFall     │
                 │ Intent • policy • task state  │
                 └───────────────┬───────────────┘
                                 │
                   ┌─────────────▼─────────────┐
                   │ Capability / Agent Router│
                   └───┬──────┬──────┬─────┬──┘
                       │      │      │     │
                ┌──────▼┐ ┌───▼──┐ ┌─▼──┐ ┌▼─────────┐
                │General│ │Coder │ │VLM │ │Voice     │
                │Agent  │ │Agent │ │Agent│ │Agent     │
                └───┬───┘ └───┬──┘ └─┬──┘ └┬─────────┘
                    │         │      │      │
              ┌─────▼─────────▼──────▼──────▼─────┐
              │       Inference / Tool Layer       │
              │ llama.cpp • ONNX • LiteRT • APIs  │
              └────────────────┬──────────────────┘
                               │
       ┌───────────────────────┼────────────────────────┐
       │                       │                        │
 ┌─────▼─────┐          ┌──────▼─────┐          ┌───────▼─────┐
 │ Local     │          │ Optional   │          │ OS / device │
 │ models    │          │ cloud APIs │          │ tools       │
 └───────────┘          └────────────┘          └─────────────┘
```

The orchestrator should not be a second large language model by default. It can start as ordinary Python logic that classifies tasks, checks policy, selects a provider, and delegates to a model. A small local model may help classify or plan later, but the control rules must remain deterministic and testable.

### 3.2 Modes

Retain the familiar user-visible modes:

- **LOCAL:** local models and local tools only. No cloud API request, no remote web lookup, and no upload of images/audio/files.
- **API:** use the explicitly selected, enabled cloud provider. Show the provider and what content will leave the device before sending private material.
- **AUTO:** choose a provider based on the task and policy. Recommended default: local-first; only use a cloud provider when it is enabled, eligible, reachable, and the task/data policy permits it. Do not silently upload camera frames, private documents, credentials, or personal conversations.

The earlier Lily design described AUTO as trying Gemini and falling back to local. Keep that old behavior only as a configurable policy after the Gemini provider and eligibility have been verified. Gemini is currently marked held in the project roadmap.

### 3.3 Agent responsibilities

| Agent | Responsibilities | Typical tools/models |
|---|---|---|
| General assistant | Conversation, explanation, planning, summarization | General instruct model |
| Coding agent | Explain, write, review, test, and debug code | Code-specialized model; local test runner with approval |
| Research agent | Search enabled sources, compare references, summarize with citations | Web/search adapter online; local document index offline |
| Vision agent | Understand user-supplied photos and explicitly selected camera frames | Vision-language model |
| Voice agent | Speech input/output routing | ASR + TTS adapters |
| File agent | Create, edit, index, and organize approved files | File workspace tools and document builders |
| System monitor | CPU/RAM/disk/process/service health | `psutil` and health checks |
| Network agent | Show connection state and help connect trusted devices | Network diagnostics; no automatic firewall changes |
| Lab assistant | Explain and run permitted exercises in isolated, authorized labs | Linux/Python tools with explicit scope and approval |

### 3.4 The four named agents — separate identity records

The current integration record confirms four stable agent identities: **Lily, Ultron, Shadow, and Jarvis**. Their display labels can be changed independently. They share the application runtime, Lily memory store (legacy service name), and local inference queue; they are not four separate model processes by default. Per-agent provider/model overrides, policies, archives, and settings are part of the reported backend design.

The available archived integration report and source notes do **not** contain the complete current system prompt/persona configuration for each of Ultron, Shadow, and Jarvis. Accordingly, the records below distinguish verified implementation facts from missing role definitions. Do not treat a suggested role or visual design as an implemented responsibility. For authoritative role prompts, inspect the current `nightfall/agents.py` and `config/agents.json` on the active project checkout.

#### 3.4.1 Lily

**Identity:** Established assistant identity; configurable display label.

**Documented function:** General user-facing assistant and conversation layer. Existing project history associates Lily with explanations, local model interaction, memory/context, provider routing, voice integration, and approved tool access.

**Shared technical behavior:** Uses the same coordinator, inference queue, memory service, task service, provider router, and application tool layer as the other agents. Her identity should remain a configurable persona rather than a hard-coded platform name.

**Implementation evidence:** Lily is present in the four-agent registry; selected-agent text and recognized voice messages are routed through the selected agent. The integration report records shared memory and inference services. The older project lineage also contains the original Lily identity/personality implementation.

**Verification still required:** Current exact system prompt, complete per-agent tool allowlist, current model/provider selection, and Windows 7 end-to-end behavior must be read from the active configuration and tested.

#### 3.4.2 Ultron

**Identity:** Stable agent ID/display identity `ultron`; display name is configurable.

**Verified technical behavior:** Ultron appears in the four-agent Mission Control registry and in the multi-agent wake-word routing vocabulary. Messages can be routed to the selected Ultron agent through the shared agent runtime. It inherits the shared memory/inference/task/provider architecture, subject to its own per-agent settings and policy.

**Visual identity evidence:** An archived avatar implementation contains a distinct mechanical/armored face design for the Ultron avatar, including metallic facial plates and red optical accents. This is evidence about the UI avatar only, not proof of Ultron's personality, ethics, task specialization, or authority.

**Role/persona status:** The complete Ultron system prompt and authoritative specialist responsibility were not present in the retrieved integration notes. Do not assume that the name means cybersecurity, offensive security, system administration, or any other particular role.

**Configuration to verify:** `config/agents.json` and `nightfall/agents.py` for stable ID, display name, enabled state, persona/system prompt, provider policy, model override, wake phrase, and permissions.

#### 3.4.3 Shadow

**Identity:** Stable agent ID/display identity `shadow`; display name is configurable.

**Verified technical behavior:** Shadow appears in the four-agent Mission Control registry and in the multi-agent wake-word routing vocabulary. Messages can be routed to the selected Shadow agent through the shared agent runtime. It inherits the shared memory/inference/task/provider architecture, subject to its own per-agent settings and policy.

**Visual identity evidence:** An archived avatar implementation contains a distinct dark, asymmetric, layered hairstyle/wolfcut design for the Shadow avatar. This describes the rendered avatar only; it does not establish a behavioral persona or a technical specialization.

**Role/persona status:** The complete Shadow system prompt and authoritative specialist responsibility were not present in the retrieved integration notes. Do not infer a stealth, privacy, monitoring, or security role from the word “Shadow”.

**Configuration to verify:** `config/agents.json` and `nightfall/agents.py` for stable ID, display name, enabled state, persona/system prompt, provider policy, model override, wake phrase, and permissions.

#### 3.4.4 Jarvis

**Identity:** Stable agent ID/display identity `jarvis`; display name is configurable. Jarvis is a current member of the four-agent system and also the name used by the earliest preserved desktop-assistant prototype.

**Verified technical behavior:** Jarvis appears in the four-agent Mission Control registry and in the multi-agent wake-word routing vocabulary. An archived agent configuration reports Jarvis as enabled and wake-enabled, with the detector/model label `hey_jarvis` and recognized phrases `hey jarvis` and `jarvis`. This is a historical configuration snapshot; confirm it on the active checkout before relying on it. Jarvis uses the same shared runtime, memory, inference queue, and provider architecture as the other agents.

**Project lineage:** The earliest preserved JARVIS prototype used a Tkinter desktop interface and a JSON memory file with remember, forget, and list-memory operations. The later Lily implementation introduced a distinct Lily identity. Jarvis's continued presence as one of the four agents therefore preserves a project lineage name, but it does not make Jarvis the project coordinator.

**Visual identity evidence:** An archived avatar implementation contains a distinct neat, swept-back side-part hairstyle and cyan/teal accents for the Jarvis avatar. This is UI styling evidence, not a full persona definition.

**Role/persona status:** The complete current Jarvis system prompt and authoritative specialist responsibility were not present in the retrieved integration notes. Do not assume Jarvis is the coordinator merely because the earliest prototype used that name.

**Configuration to verify:** `config/agents.json`, `nightfall/agents.py`, and wake-word configuration for stable ID, display name, enabled state, persona/system prompt, provider policy, model override, wake phrases, and permissions.

#### 3.4.5 Shared contract and independence rules

| Property | Required interpretation |
|---|---|
| Project identity | NIGHTFALL; never derived from an agent's display name |
| Central coordinator | TopAgent-NightFall; one system-level orchestration layer |
| Agent identities | Lily, Ultron, Shadow, Jarvis; each has a stable internal ID |
| Display names | User-editable labels; changing one must not change internal IDs or architecture |
| Persona prompts | Separate per-agent configuration, editable independently |
| Provider/model | Per-agent policy and optional model/provider override |
| Memory | Shared memory service with clear attribution and user-approved writes |
| Inference | Shared local inference queue; no assumption of four simultaneous model processes |
| Conversation history | Per-agent archives, with integrity-aware export/import |
| Permissions | Explicit per-agent tool permissions plus central coordinator policy; no agent may bypass approval gates |
| Wake routing | Agent names/phrases route to the selected agent; voice recognition remains separately configurable |

**Important documentation gap:** the present dossier now gives each agent a separate technical identity record, but it does not fabricate the missing Ultron/Shadow/Jarvis persona prompts or specialist jobs. To make those three profiles as behaviorally complete as Lily's, the active `config/agents.json` and `nightfall/agents.py` must be inspected and their exact role prompts captured. Until then, their specialist roles remain **not verified**, not blankly assumed.

---

## 4. Mission Control dashboard

The Mission Control interface is the control room. Every panel should expose status and controls, not merely decoration.

Suggested visual direction: dark charcoal/black surfaces, purple as the primary accent, and teal/cyan for status and network information. Keep contrast accessible, avoid relying on colour alone for warnings, and allow the user to change the theme. This is a design suggestion, not a hard dependency.

| Panel | What it shows | Controls |
|---|---|---|
| Overview | Current mode, active model, host device, server status, RAM/CPU, last task | Start/stop approved services; view alerts |
| Brain / Model Manager | Installed models, size, quantization, runtime, capabilities, license, memory use | Load/unload, select default, benchmark, remove only after confirmation |
| Agent Router | Which agent handles each task and which provider it uses | Per-agent provider selection, LOCAL/API/AUTO policy, fallback rules |
| Voice | Microphone state, ASR status, TTS provider, playback state | Push-to-talk, mute, stop, choose local/online TTS; voice remains paused until resumed |
| Vision / Camera | Available webcams, selected camera, frame preview, active capture indicator | Select camera, snapshot, start/stop capture, discard frame |
| Files / Workspace | Recent outputs, current workspace, backups, file conflicts | Create, preview diff, save, restore, export |
| Research | Search connectivity, source list, citations, local knowledge index | Search, cancel, save report, choose permitted sources |
| Network / Devices | LAN IP, hotspot link, USB bridge, VPN link, connected peers | Connect/disconnect, health-check, copy endpoint, show access policy |
| System Monitor | CPU, RAM, disk, model/server load, temperature when supported | Refresh, set non-invasive alerts, stop own services |
| Approvals | Pending file writes, shell commands, camera/mic access, external uploads | Approve once, deny, inspect exact action |
| Logs / Audit | Model/provider selection, action result, time, error, approval record | Filter, export, clear only under retention policy |
| Settings | Paths, language, theme, model options, privacy, backup, network | Update settings with validation and rollback |

### Required status indicators

- `LOCAL` / `API` / `AUTO` mode.
- `Offline` / `Online` / `Degraded` network state.
- Current model, runtime, provider, and model file path.
- ASR and TTS state separately. ASR being paused must not be hidden by an active TTS module.
- Camera and microphone active indicators.
- Whether any content is about to leave the device.
- Pending approvals and failed tasks.

### Mission control approval rules

Approval is required before:

1. Overwriting or deleting an existing file.
2. Running a generated script or shell command.
3. Installing software, changing system settings, firewall rules, routes, or services.
4. Activating a camera or microphone.
5. Sending local files, camera frames, recordings, or private text to an online provider.
6. Publishing or sharing a generated artifact.

A model's suggestion is not permission. The approval screen must display the exact action, target file/device, provider, and expected effect.

---

## 5. Offline model catalogue — the brains

There is no useful way to list every checkpoint ever published. This catalogue covers the major model families and practical candidates for NIGHTFALL/Lily, prioritizing small models, cross-platform runtimes, multimodal use, and what can reasonably be tested on the current hardware. Model quality changes with prompts, quantization, context size, runtime, and hardware; the rankings below are **engineering priorities**, not universal benchmark scores.

### 5.1 Existing models: keep as references

| Model | Role | Keep / change |
|---|---|---|
| Qwen2 0.5B Q4_K_M | Fastest small baseline | Keep as fallback and speed reference; do not delete |
| Qwen3 1.7B Q4_K_M | General instruct / newer reasoning experiment | Keep verified file and checksum; continue to benchmark only when useful |
| Qwen2.5 Instruct local GGUF | Current best recorded simple coding result | Keep; it is not sufficiently reliable to be the only brain |

Do not load every model simultaneously just because the phone has multiple ports. Model loading consumes RAM even when a model is idle. Prefer a model manager that loads one specialist when needed and unloads it when done. Measure memory and thermal behavior rather than infer from a single session.

### 5.2 Recommended model candidates to evaluate

| Priority | Candidate | Best role | Format/runtime notes | Fit for this project |
|---|---|---|---|---|
| 1 | **Qwen2.5-Coder-1.5B-Instruct GGUF** | Code generation and code explanation | Official GGUF repo; Q4_K_M listed at about 1.12 GB; Apache-2.0; llama.cpp route | Best next focused coding test for the existing small-model setup |
| 2 | **SmolVLM2-2.2B-Instruct GGUF** | Photo and webcam-frame understanding | Apache-2.0 GGUF; published llama.cpp usage path; confirm the exact current runtime/build before downloading | Practical first camera/vision specialist candidate |
| 3 | **LFM3-1.7B** | General text, instruction following, agent tasks | Liquid AI lists GGUF, MLX, and ONNX exports; runtime support is checkpoint-specific | Strong modern general-model candidate; test on the laptop before adopting |
| 4 | **LFM3-VL-2B** | Image/video understanding | Liquid AI model library lists GGUF/MLX/ONNX formats; check the model page's exact server support | Alternative vision brain to compare against SmolVLM2 |
| 5 | **Gemma 4 E2B Instruct** | General reasoning, coding, multimodal input | Apache-2.0; LiteRT-LM currently supports E2B/E4B; llama.cpp also documents Gemma 4 multimodal support | High-priority modern model, but requires a separate compatible runtime path and a memory test |
| 6 | **Qwen3.5-0.8B** | Tiny unified vision-language experimentation | Apache-2.0 model card; model card currently describes Transformers-format artifacts and compatible HF runtimes | Interesting small multimodal experiment; do not assume GGUF/llama.cpp support without checking |
| 7 | **Phi-4-mini-instruct ONNX** | Stronger compact general/coding tasks | MIT; optimized ONNX variants include int4 CPU/mobile and GPU builds for Windows, Linux, macOS, and mobile | Later modern-PC comparison; likely heavier than current 1–2B models |
| 8 | **SmolLM3-3B Instruct** | Multilingual general and reasoning tasks | 3B model; longer-context / reasoning-oriented; test memory before putting on the old laptop | Optional quality comparison, not first download for the 8 GB laptop |
| 9 | **LFM2.5-1.2B-Thinking / Instruct** | Small local thinking or general-agent role | Liquid AI lists GGUF/ONNX/MLX exports for the family | Worth comparing with LFM3; use the model card and prompt template that match the checkpoint |
| 10 | **LFM3-Audio-2B** | Local speech/audio tasks | Liquid AI lists a dedicated audio family and GGUF/MLX/ONNX availability; runtime support differs by checkpoint | Later audio research, not a reason to unpause ASR now |

**First download order after source/runtime audit:** Qwen2.5-Coder 1.5B GGUF; then one vision model, preferably SmolVLM2 2.2B GGUF; then compare LFM3-1.7B against existing Qwen2.5. Do not download the entire catalogue. The old laptop and the 3 GB Kali VM have limited headroom. Newer models should be tested on the host or a better-equipped machine, not assumed to fit comfortably in the VM.

### 5.3 Additional families worth knowing about

These are candidates or families to monitor, not an instruction to download each one:

- **Qwen family:** Qwen2, Qwen2.5, Qwen2.5-Coder, Qwen3, Qwen3-VL / Qwen3-ASR, Qwen3.5. Roles include chat, coding, vision, and speech recognition. Check the exact model card, template, quantization, and runtime support per checkpoint.
- **Gemma family:** Gemma 3 and Gemma 4. General instruction, coding, vision, and audio/multimodal variants depending on size. Check the model license and runtime requirement for each edition.
- **Liquid AI LFM family:** LFM2.5 and LFM3 text, vision, audio, and omni checkpoints. Useful compact candidates; Liquid's documentation explicitly warns that runtime support varies by checkpoint.
- **Hugging Face Smol family:** SmolLM3 for compact text/reasoning; SmolVLM2 for image understanding.
- **Microsoft Phi family:** Phi-4-mini and optimized ONNX packages for CPU/mobile/GPU inference.
- **Meta Llama family:** Llama 3.2 small instruct models and newer compatible variants. Check the Llama Community License; it is not the same as Apache-2.0.
- **Mistral family:** small instruct and vision/audio models; check checkpoint size and runtime support before selecting for this hardware.
- **Specialist ASR models:** Whisper; Qwen3-ASR 0.6B/1.7B; other local ASR packages supported by sherpa-onnx.
- **Specialist embeddings:** multilingual E5, BGE-small, Nomic Embed, and other small embedding models for local memory/search. Verify commercial and redistribution rights for each model.

### 5.4 Offline model types beyond chat

| Capability | Candidate technology/models | Use in Lily |
|---|---|---|
| Text generation | Qwen, Gemma, LFM, Phi, Smol, Llama, Mistral | Conversation, planning, explanations |
| Code generation | Qwen2.5-Coder; other code-tuned instruct models | Code writing and review |
| Vision-language | SmolVLM2, LFM3-VL, Gemma 4 multimodal, supported Qwen vision models | Understand user-selected photos and webcam frames |
| Speech-to-text (ASR) | whisper.cpp, Qwen3-ASR, sherpa-onnx compatible models | Turn microphone audio into text; currently paused |
| Text-to-speech (TTS) | Kokoro-82M ONNX; Piper as a legacy/maintenance-sensitive option; other sherpa-onnx supported voices | Offline spoken output |
| Embeddings | E5, BGE, Nomic and other small embedding models | Search local documents and long-term project notes |
| Reranking | Small BGE or other supported rerankers | Improve which local notes/documents are retrieved |
| OCR | Tesseract or a supported document/vision model | Read user-selected screenshots and documents |
| Image generation | Stable Diffusion 1.5 / SDXL-class pipelines and compatible local diffusion runtimes | Optional future image creation; not a priority on this laptop's current GPU/RAM |

An LLM does not automatically gain camera access or the ability to write files. The app supplies those inputs and tools through explicit adapters.

### 5.5 Offline image generation

Image generation is a separate model pipeline from chat and photo understanding. Candidate families include Stable Diffusion 1.5 for a smaller legacy workflow and SDXL-class models for heavier workflows. Newer large image models may be far beyond the practical memory and GPU headroom of the current laptop. Start with a modern desktop GPU as a later target; do not make image generation a dependency for the core Lily app.

### 5.6 Model acceptance test

Every model must pass the same small benchmark set before becoming a default:

1. Clear explanation task.
2. Code generation with tests and an exact expected output.
3. Debugging task containing a real bug and a control case.
4. Multi-step logic task with a verifiable answer.
5. JSON/structured-output task.
6. Image question for vision models.
7. For audio models, a fixed consented test recording with a known transcript.
8. Record tokens/second, prompt processing time, peak RAM, first-token delay, total time, failure mode, and whether it stopped naturally or hit the token limit.

Store benchmark prompts and results in versioned files. Never tune the test to make a preferred model look better.


### 5.7 Model package plans A, B, C, and D — comparison and selection map

This section records the four alternative model bundles discussed for NIGHTFALL/Lily. **The plans are alternatives, not cumulative downloads.** Plan A/B/C specifications are transcribed from the user's returned three-plan verdict; Plan D is the subsequent compact-media revision (D3). They are not claims that any complete bundle has been installed or validated on the user's devices.

#### 5.7.1 Executive comparison

| Plan | Position | Approx. model downloads | Key distinction | Hardware-adjusted overall score |
|---|---|---:|---|---:|
| **A — Starter** | Lightweight | **3.1 GB** | Small reasoning/coding/vision models; no image or video generation | **7.3/10** |
| **B — Advanced** | High-end quantized | **101.7 GB+** | Multiple large models, cross-checking, audio/vision, image and video generation | **5.3/10** |
| **C — Flagship** | High-precision BF16 | **223.1 GB+** | Same broad specialist architecture as B, with BF16 major models | **5.1/10** |
| **D — Compact complete-media** | Feature-dense | **≈18.1 GB** | Smaller specialist models plus image and video generation and bilingual voice | **6.1/10** |

Storage is the approximate size of selected model files in decimal GB. Plans B and C are **lower bounds** because their LTX-2 pipeline support files were not fully itemized. Plan D's figure includes Whisper Small even though an existing copy is recorded; reusing that copy reduces new downloads by approximately 0.49 GB. Runtime software, caches, temporary conversion files, generated outputs, and context/KV-cache memory are not included.

#### 5.7.2 Capability coverage matrix

| Capability | Plan A | Plan B | Plan C | Plan D |
|---|---|---|---|---|
| General assistant | Basic | Strong potential | Strongest potential | Strong potential |
| Complex reasoning | Limited | Advanced | Highest precision potential | Moderate/strong |
| Programming | Basic/moderate | Advanced | Advanced | Intermediate/advanced |
| Independent model verification | Limited | Yes | Yes | Limited/moderate |
| Photo/image understanding | Basic | Advanced | Advanced | Strong |
| Video understanding | Limited | Integrated audiovisual specialist | Integrated audiovisual specialist | Frame-based VLM workflow; VACE itself is a generation/editing model |
| Speech recognition | Existing Whisper Small | Whisper Large-v3 | Whisper Large-v3 | Whisper Small |
| General multilingual voice output | Limited | Qwen3-TTS 1.7B | Qwen3-TTS 1.7B | Qwen3-TTS 0.6B |
| Persian voice output | Tiny-Ava | Chatterbox Persian + Tiny-Ava fallback | Chatterbox Persian + Tiny-Ava fallback | Tiny-Ava + Persian G2P |
| Image generation/editing | No | FLUX.2 Klein | FLUX.2 Klein | FLUX.2 Klein quantized package |
| Video generation/editing | No | LTX-2 FP4 | LTX-2 BF16 | Wan2.1 VACE 1.3B |
| Searchable memory | E5 Small | E5 Small | E5 Small | E5 Small |

“Strong potential” describes the selected model class and bundle design. It is not a measured guarantee. Models still require runtime integration, correct projectors/encoders/VAEs, memory headroom, and acceptance testing. Cameras, microphones, web search, and file creation are application/tool integrations, not abilities that appear merely by downloading a model.

#### 5.7.3 Plan A — lightweight starter

**Approximate downloads: 3.1 GB.** Whisper Small is already owned according to the project record and is not included in the 3.1 GB new-download total.

| Model/file | Approx. size | Intended role | Repository/reference |
|---|---:|---|---|
| LFM2.5 Thinking 1.2B GGUF Q4_K_M | 731 MB | Reasoning and planning | [LiquidAI model family](https://huggingface.co/LiquidAI) |
| Qwen2.5-Coder 1.5B Instruct GGUF Q4_K_M | 986 MB | Programming and code explanations | [TensorBlock GGUF conversion](https://huggingface.co/tensorblock/Qwen2.5-Coder-1.5B-Instruct-GGUF) |
| Qwen3.5 0.8B GGUF | 564 MB | Lightweight general/vision experiment | [Community GGUF conversion](https://huggingface.co/notschmee/Qwen3.5-0.8B-GGUF) |
| Qwen3.5 vision projector | 198 MB | Image input support for the selected conversion | Match the projector to the exact model revision |
| Tiny-Ava v2 | 114 MB | Persian/English speech generation | [Tiny-Ava](https://huggingface.co/mehdi-hf/tiny-ava) |
| Multilingual E5-small | ≈490 MB | Semantic memory retrieval | [intfloat/multilingual-e5-small](https://huggingface.co/intfloat/multilingual-e5-small) |
| Whisper Small | Existing copy | Speech recognition | Reuse the verified local copy; avoid duplicate download |

**Strengths:** Smallest footprint, simplest deployment target, and best chance of making progress on the existing laptop. It gives the project a useful general/coding/vision/voice/memory baseline.

**Limitations:** No included image generator or video generator. Its smaller models offer a lower ceiling for difficult reasoning, programming, and independent verification. A separate model cannot independently check another model's answer unless a second suitable model is added and the app implements that workflow.

**Best role:** First development and integration tier for the existing HP laptop. Keep the existing Qwen2/Qwen3/Qwen2.5 phone models as separate baselines and rollback options; they are not silently replaced by Plan A.

#### 5.7.4 Plan B — advanced accuracy / quantized workstation tier

**Approximate known downloads: 101.7 GB+.** This includes selected Q4/quantized major models and media-generation checkpoints. LTX-2 supporting components are not fully itemized.

| Model/file | Approx. size | Intended role |
|---|---:|---|
| Qwen3.8-27B Q4_K_M GGUF | 19.4 GB | Main reasoning, coding, research, image/video understanding |
| Qwen3.8 vision projector Q8 | 629 MB | Image/video input support |
| Gemma 4 31B Q4_0 | 18 GB | Independent reasoning, verification, visual analysis |
| Gemma 4 31B vision projector | 810 MB | Image input support |
| Gemma 4 12B Q4_0 | 7.22 GB | Independent multimodal and audio understanding |
| Gemma 4 12B vision/audio projector | 159 MB | Multimodal input support |
| LFM3-Omni-2B Q4_K_M | 1.1 GB | Interactive image, video, and audio understanding; text/speech output |
| LFM3-Omni projector | 292 MB | Multimodal support |
| Whisper Large-v3 | ≈3.1 GB | Multilingual speech recognition |
| Qwen3-TTS 1.7B | 4.52 GB | General multilingual speech generation |
| Chatterbox Persian Expressive | 2.14 GB | Persian voice generation |
| Tiny-Ava v2 | 114 MB | Smaller Persian/English voice alternative |
| Multilingual E5-small | ≈490 MB | Semantic memory retrieval |
| FLUX.2 Klein 4B selected checkpoint | 23.7 GB | Image generation and editing |
| LTX-2 FP4 main checkpoint | 20 GB | Video and synchronized audio generation |

**Agent/model roles:** Qwen3.8-27B produces primary solutions; Gemma 4 31B provides an independent reasoning/vision pass; Gemma 4 12B provides audio-capable multimodal analysis; LFM3-Omni supplies an integrated audio/video/image interaction path. The app should route only tasks requiring those specialists and should not load every large model at once.

**Strengths:** Broad capability coverage, much stronger model capacity than A or D, independent model perspectives, and a quantized rather than BF16 main-model package.

**Limitations:** Extremely large storage and RAM/VRAM demands. LTX-2's 20 GB figure refers to the selected main checkpoint, not a fully itemized standalone pipeline. The selected model versions and licenses must be rechecked at implementation time.

**Important modality distinction:** Gemma 4 12B supports audio input; the 31B model does not. Gemma 4 31B can process video as individual frames, but this is not the same as native audio/video processing. LFM3-Omni supports audio/video/image input and speech output, but it is documented as a non-reasoning model and its speech-language list does not include Persian. Keep a separate Persian TTS path.

**Best role:** Future high-end workstation tier where multiple model perspectives and large multimodal workloads are worth the cost.

#### 5.7.5 Plan C — flagship BF16 tier

**Approximate known downloads: 223.1 GB+.** Plan C follows the same broad architecture as B but uses BF16 major models. Supporting LTX-2 pipeline components remain unitemized.

| Model/file | Approx. size | Intended role |
|---|---:|---|
| Qwen3.8-27B BF16 GGUF | 53.8 GB | Flagship reasoning, programming, research, visual analysis |
| Qwen3.8 vision projector BF16 | 931 MB | Image/video input support |
| Gemma 4 31B BF16 | 61.4 GB | High-precision independent reasoning and verification |
| Gemma 4 31B vision projector BF16 | 1.2 GB | Image input support |
| Gemma 4 12B BF16 | 23.8 GB | Higher-precision audio and visual understanding |
| Gemma 4 12B multimodal projector BF16 | 175 MB | Multimodal input support |
| LFM3-Omni-2B BF16 | 3.47 GB | High-precision interactive audio/visual service |
| LFM3-Omni projector BF16 | 950 MB | Multimodal support |
| Whisper Large-v3 | ≈3.1 GB | Speech recognition |
| Qwen3-TTS 1.7B | 4.52 GB | General multilingual speech generation |
| Chatterbox Persian Expressive | 2.14 GB | Persian speech generation |
| Tiny-Ava v2 | 114 MB | Smaller Persian/English voice alternative |
| Multilingual E5-small | ≈490 MB | Semantic memory retrieval |
| FLUX.2 Klein 4B selected checkpoint | 23.7 GB | Image generation/editing |
| LTX-2 BF16 main checkpoint | 43.3 GB | High-precision video/audio generation |

**Strengths:** Highest weight precision among these four proposed bundles, broad multimodal coverage, and the strongest theoretical capacity for independent checking.

**Limitations:** Largest storage requirement and the highest memory/hardware barrier. BF16 preserves more weight precision than 4-bit quantization, but this does not guarantee proportionally better answers. The improvement must be measured on the same acceptance tests. The 223.1 GB+ figure is not a complete installation size because the video-generation supporting files are not fully listed.

**Best role:** Flagship architecture target for a suitably provisioned workstation/server, not a purchase or download recommendation for the current laptop.

#### 5.7.6 Plan D — compact complete-media tier (D3)

**Approximate selected model package: 18.1 GB**, including Whisper Small. If the existing Whisper Small file is reused, expected new downloads are approximately 17.6 GB. This is a package estimate, not a guarantee that every pipeline dependency or cache is included.

| Model/file | Approx. size | Intended role |
|---|---:|---|
| Qwen3.5-4B Q4_K_M GGUF | 3.03 GB | Main assistant, reasoning, planning, and visual-language tasks |
| Matching Qwen3.5 vision projector Q8_0 | 367 MB | Photo/frame input support |
| Granite 4.2-3B Q4_K_M | ≈2.24 GB | Coding, structured output, and tool-workflow specialist |
| FLUX.2 Klein 4B quantized package: transformer + Qwen text encoder + VAE | ≈4.98 GB | Image generation and editing |
| Wan2.1 VACE 1.3B Q4_K_M | ≈1.47 GB | Video generation/editing transformer |
| UMT5-XXL Q4_K_M text encoder | ≈3.655 GB | Required video text encoder |
| Wan2.1 VAE | ≈254 MB | Video pipeline component |
| Qwen3-TTS 0.6B compact GGUF + audio codec | ≈1.064 GB | Multilingual speech generation for supported languages |
| Tiny-Ava v2 + Persian G2P | ≈50 MB | Persian/English speech generation |
| Whisper Small | ≈488 MB | Multilingual speech recognition; existing copy can be reused |
| Multilingual E5-small + tokenizer | ≈493 MB | Semantic memory retrieval |

**Strengths:** Best feature coverage under the stated 20 GB model-download ceiling. It includes a main multimodal assistant, a coding specialist, photo generation/editing, video generation/editing, voice recognition/generation, and semantic memory.

**Limitations:** It is not equivalent to B or C in reasoning capacity or independent verification. Wan2.1 VACE 1.3B is the 480p tier; the 14B VACE model is the documented 720p option. The selected VACE configuration does not itself provide the same synchronized audio/video generation workflow as LTX-2; add audio separately. FLUX and VACE need their full companion files and compatible inference pipelines. On the existing laptop, image/video generation should be treated as future/offloaded workloads until a real local test proves otherwise.

**Best role:** A storage-constrained, broad-feature target when keeping the selected model collection below 20 GB matters more than matching Plan B's model capacity.

#### 5.7.7 Rating method and scorecard

The overall rating below is a **hardware-adjusted engineering assessment**, not a model benchmark. It evaluates suitability for the current known environment: HP Laptop 15-bs0xx, Intel Core i5-7200U, at least 8 GB RAM, Intel HD 620, AMD R7 M340, Windows 7 legacy constraints, and Kali VM last recorded at 3 GB RAM / 2 vCPUs. Re-check live hardware before making installation decisions.

Weights:

| Category | Weight | Meaning |
|---|---:|---|
| Capability coverage | 25% | How much of the requested NIGHTFALL feature set is represented |
| Model quality/capacity | 20% | Expected capability of the selected model families and sizes |
| Current hardware fit | 25% | Practicality on the existing laptop/VM, not a hypothetical workstation |
| Storage efficiency | 15% | How much capability is provided per GB of selected downloads |
| Implementation simplicity | 15% | Runtime count, pipeline complexity, and integration burden |

Scores by category:

| Category | Plan A | Plan B | Plan C | Plan D |
|---|---:|---:|---:|---:|
| Capability coverage (25%) | 5.2 | 9.8 | 10.0 | 9.0 |
| Model quality/capacity (20%) | 5.6 | 9.2 | 9.7 | 7.6 |
| Current hardware fit (25%) | 8.5 | 0.5 | 0.1 | 2.5 |
| Storage efficiency (15%) | 10.0 | 2.5 | 1.5 | 7.5 |
| Implementation simplicity (15%) | 8.5 | 3.2 | 2.5 | 4.0 |
| **Weighted result** | **7.32 → 7.3** | **5.27 → 5.3** | **5.065 → 5.1** | **6.12 → 6.1** |

Quick bar chart (overall practical rating out of 10):

```text
Plan A  ███████▎░░  7.3/10
Plan D  ██████▏░░░  6.1/10
Plan B  █████▎░░░░  5.3/10
Plan C  █████▏░░░░  5.1/10
```

Capability ceiling on suitable future hardware (a separate subjective measure; not the hardware-adjusted overall score):

```text
Plan A  █████▌░░░░  5.5/10
Plan D  ███████▋░░  7.6/10
Plan B  █████████▏  9.2/10
Plan C  █████████▋  9.7/10
```

Interpretation:

- **Plan A ranks first for current practical deployment** because its model files and runtime complexity are comparatively small.
- **Plan D ranks second for current practical suitability** and first for broad feature coverage below 20 GB, but its creative generation pipelines are unlikely to be comfortable on the existing laptop.
- **Plan B is the preferred high-end quantized workstation candidate** if a capable machine and 160–200 GB of free storage become available.
- **Plan C has the highest theoretical model-weight precision**, but its hardware and storage requirements make it the least practical option for the current environment.

The weights intentionally favor deployability on the hardware actually recorded for this project. If the target changes to a powerful workstation, the hardware-fit scores and therefore overall ranking must be recalculated. Do not present these scores as objective model quality or as the result of a unified benchmark run.

#### 5.7.8 Storage planning and hardware reality

| Plan | Known minimum model downloads | Suggested free storage budget | Current HP fit |
|---|---:|---:|---|
| A | ≈3.1 GB | ≈10 GB | Most practical |
| B | ≈101.7 GB+ | ≈160–200 GB | Not practical |
| C | ≈223.1 GB+ | ≈350–450 GB | Not practical |
| D | ≈18.1 GB | Prefer at least ≈25 GB for models plus working/cache space | Partial only; media generation is a major constraint |

Model-file size is not RAM/VRAM demand. Context/KV cache, inference buffers, image/video latents, VAE decoding, text encoders, CPU offload, and runtime overhead all add memory pressure. Do not attempt to load all models simultaneously. The model manager should schedule one heavy specialist at a time, unload it after the task, and route to a separate trusted inference host if the local device cannot handle the workload.

LTX-2 FP4/BF16 entries are main-checkpoint sizes, not complete pipeline downloads. The LTX-2 repository separates model weights by components and uses a model-specific Community License; the inference code's Apache-2.0 license does not automatically apply to the model weights. Confirm the exact model generation and license before implementation or public distribution.

Wan2.1 VACE's published matrix lists the 1.3B version for 480p, while 720p requires VACE 14B. VACE supports prompt-conditioned generation and editing with optional source video, masks, and reference images. It is a different workflow from LTX-2's synchronized audio/video generation.

The selected Plan D FLUX.2 Klein package is a third-party quantized conversion containing a transformer, text encoder, and VAE. It is not byte-for-byte equivalent to Plan B/C's much larger selected FLUX checkpoint. Verify the conversion's source revision, quantization, checksum, usage instructions, and license chain before treating it as production-ready.

#### 5.7.9 Recommended acquisition/deployment path

1. **Build the software foundation using Plan A-sized workloads.** Keep the coordinator, four agent identities, permissions, model registry, shared memory, and tool interfaces independent of any specific checkpoint.
2. **Preserve Plan D as the under-20-GB optional media tier.** Evaluate Qwen3.5, Granite and vision first; keep FLUX and Wan disabled until the runtime and available memory are proven suitable. Do not download the full bundle merely because its estimated model total is below 20 GB.
3. **Target Plan B for a capable future workstation.** It is the more balanced high-end quantized configuration among B and C. Check whether each large model actually earns its storage and runtime cost in the benchmark suite.
4. **Keep Plan C as a high-end precision option, not the default.** Choose BF16 only where controlled tests show a meaningful benefit over the corresponding quantized model.
5. **Do not treat any plan as an approval to execute model-generated code or system actions.** Keep sandboxing, explicit user approval, file backups, camera/microphone indicators, and privacy gates in force for every plan.

#### 5.7.10 Model/source verification references

These links identify the model families and selected repositories used in this comparison. A repository existing does not prove a specific local runtime supports it; confirm the exact revision, file list, quantization, projector/encoder pairing, and checksum immediately before download.

- [Qwen3.8 official project](https://github.com/QwenLM/Qwen3.8) and [ggml-org Qwen3.8-27B GGUF files](https://huggingface.co/ggml-org/Qwen3.8-27B-GGUF)
- [Gemma 4 model documentation](https://gemma.ai/models/)
- [Liquid AI LFM3-Omni model listing](https://huggingface.co/LiquidAI/LFM3-Omni-2B-GGUF)
- [FLUX.2 Klein model family](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) and [selected quantized conversion](https://huggingface.co/manishdashsharma/flux2-klein-4b-gguf)
- [LTX-2 official inference repository and model-license notes](https://github.com/Lightricks/LTX-2)
- [Wan2.1 / VACE official implementation and resolution table](https://github.com/Wan-Video/Wan2.1)
- [Qwen3.5-4B GGUF files and matching multimodal projectors](https://huggingface.co/ggml-org/Qwen3.5-4B-GGUF)
- [Granite 4.2-3B GGUF](https://huggingface.co/ibm-granite/granite-4.2-3b-GGUF)
- [Qwen3-TTS model family](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-0.6B-Base)
- [Tiny-Ava v2](https://huggingface.co/mehdi-hf/tiny-ava)
- [Whisper.cpp model collection](https://huggingface.co/ggerganov/whisper.cpp)
- [Multilingual E5-small](https://huggingface.co/intfloat/multilingual-e5-small)

---

## 6. Offline runtimes and platform choices

### 6.1 Main runtime strategy

Use **llama.cpp as the first common local runtime for GGUF models** where the exact model architecture and modality are supported. It offers an OpenAI-compatible local server, which keeps the Python app independent of the model's internal engine. Current llama.cpp documentation also describes multimodal image, audio, and video input, but only for its supported model list and with the correct multimodal projector/model files.

Use additional runtime adapters only when a model is not supported or performs materially better elsewhere:

| Runtime | Use |
|---|---|
| llama.cpp | Primary GGUF text and supported multimodal models; local OpenAI-compatible server |
| ONNX Runtime / ONNX Runtime GenAI | Optimized ONNX models such as Phi variants and selected speech/vision models |
| LiteRT-LM | Gemma 4 E2B/E4B and supported Google AI Edge models |
| MLX | Apple Silicon-optimized model path on macOS |
| MLC-LLM | Optional Android/GPU acceleration path; verify support for the exact Adreno/GPU and model |
| Transformers | Development and model inspection; often heavier than GGUF runtimes |
| vLLM / SGLang | Future Linux GPU server deployment, not the current 8 GB laptop/3 GB VM target |

Do not make the entire project depend on one runtime. `model_manager.py` should talk to runtime adapters, and each adapter should expose a small common interface.

### 6.2 OpenAI-compatible local endpoint contract

Where possible, each local model server should expose the same interface:

- `GET /v1/models` — confirm the server and model are available.
- `POST /v1/chat/completions` — send messages and receive a completion.
- Use model aliases such as `qwen-local`, `qwen3-local`, and `qwen25-local` rather than hard-coding file paths in the UI.

For image input, use a runtime/model combination documented to support multimodal requests. A text-only endpoint will not understand an image merely because a camera is connected.

---

## 7. Online API provider catalogue

Cloud services are optional. The provider catalogue is a list of adapter targets, not a statement that every provider is available, free, suitable, or currently enabled. Product names, endpoints, model IDs, pricing, regions, age limits, and terms change; verify the provider's current official documents before enabling an adapter.

### 7.1 Direct model/API providers

| Provider | Main use | Adapter target / notes |
|---|---|---|
| OpenAI | General models, coding, vision, embeddings, speech | Existing adapter reported; live call still needs verification |
| Anthropic | General reasoning, coding, tool use | Existing adapter reported; live call still needs verification |
| Google Gemini | General, vision, long-context and multimodal | Adapter is present but held; current Gemini API terms impose an 18+ requirement and restrictions on API clients likely to be used by under-18s |
| Mistral AI | General, code, vision, OCR, embeddings, audio | Add after API version and eligibility review |
| Cohere | Enterprise text, retrieval, embeddings, reranking | Candidate adapter |
| DeepSeek | General reasoning, coding, compatible chat endpoints | Candidate adapter; verify model IDs, data handling, and terms |
| xAI | General chat, vision, embeddings, search-related endpoints | Candidate adapter |

### 7.2 Hosted inference providers

These services host models from multiple model families and can be useful when the same model is available through multiple hosts:

- Groq
- Cerebras
- Together AI
- Fireworks AI
- Nebius AI Studio
- Novita AI
- DeepInfra
- Baseten
- SambaNova
- Replicate
- Hugging Face Inference Providers / Endpoints
- NVIDIA NIM
- Cloudflare Workers AI
- Featherless AI
- CoreWeave and other enterprise inference hosts
- Moonshot AI, Reka, Tencent, Z.ai, Parasail, Prime Intellect, DigitalOcean AI, OVHcloud AI Endpoints, Scaleway, and Nscale (availability depends on region and model catalogue).

### 7.3 Aggregators and gateways

- **OpenRouter:** one API surface that routes to multiple model providers. Treat it as a gateway, not as the model itself.
- **Hugging Face Inference Providers:** unified API for supported providers/models; actual compute is served by a selected provider and billed under the applicable terms.
- **LiteLLM:** a self-hostable gateway/proxy that can standardize multiple provider APIs. It is infrastructure, not a model provider.

### 7.4 Enterprise/cloud platforms

- Amazon Bedrock
- Microsoft Azure AI Foundry
- Google Vertex AI
- NVIDIA NIM / enterprise deployment
- Cloudflare Workers AI

Use these when the deployment needs enterprise identity, billing, regional controls, logging, or a customer-managed cloud account.

### 7.5 Online speech services

**Text-to-speech (TTS) candidates:** Fish Audio, ElevenLabs, OpenAI TTS, Google Cloud Text-to-Speech, Azure Speech, Deepgram Aura, and other providers with an official API.

**Speech-to-text (ASR) candidates:** OpenAI transcription, Deepgram, AssemblyAI, Google Speech-to-Text, Azure Speech, and ElevenLabs Scribe. These are online services and do not replace the offline ASR plan.

### 7.6 Age, account, region, and billing requirements

- The project roadmap recorded that Google Gemini API, Groq, and OpenRouter have 18+ requirements; Gemini's current additional terms explicitly require 18+ and restrict API clients likely to be accessed by under-18s. Keep Gemini held for now.
- OpenAI's EU terms state that under-18 users require parent/guardian permission. API billing is separate from ChatGPT. Any API path serving minors must also meet the provider's child-safety, privacy, and applicable legal requirements.
- ElevenLabs' EEA terms, last updated 9 October 2026, state that users under 18 may not use its services. Therefore the ElevenLabs adapter should remain disabled for the user's own use while under 18. Do not use another person's credentials or change age/location details to get around terms.
- Fish Audio terms differ across products and entry points. The web terms reviewed for this dossier allow some users aged 13+ with parent/guardian permission where local law permits, while a separate app terms page states a minimum of 16 for EEA users and guardian permission for minors. The API-specific eligibility, data policy, and intended use in a public application must be reviewed separately by a parent/guardian before enabling.
- Every other provider needs its own current terms review. Do not infer eligibility from a free tier, a public model, or a working API endpoint.

**Practical approach:** finish local operation first. Keep all cloud adapters testable with mocks and disabled by default. If a cloud provider is used, an eligible adult should review the account, region, payment, terms, and data-processing settings and manage the credentials. Do not paste API keys into source code, this chat, screenshots, issue trackers, or public repositories.

### 7.7 Provider router requirements

Every provider adapter must implement the same contract:

- `validate_config()`
- `health_check()`
- `list_models()`
- `chat()`
- `stream_chat()` when supported
- `supports_vision()` / `supports_audio()` / `supports_tools()` capability metadata
- `normalize_error()`
- `estimate_usage()` and cost metadata when available
- `close()`

Provider routing must account for capability, user mode, policy, budget, rate limits, privacy classification, timeout, and fallback policy. A failed cloud request may fall back to local only when the task can be completed locally; it must not resend private content to another provider without consent.

---

## 8. Fish Audio and ElevenLabs — online text-to-speech plan

The provider the user referred to as “fish.io” appears to be **Fish Audio at `fish.audio`**.

### 8.1 Recommended TTS architecture

```text
Lily response text
      │
      ▼
TTS Manager
      │
      ├── Offline TTS adapter (Kokoro / supported local engine)
      │
      ├── Fish Audio adapter (online, only when enabled/eligible)
      │
      └── ElevenLabs adapter (disabled unless/when the account holder is eligible)
      │
      ▼
Audio output / playback queue
```

The UI should show `Offline voice`, `Fish Audio`, or `ElevenLabs` before generating speech. Do not silently send private conversations to an online voice service. Give the user a cancel/stop button and do not store generated audio unless requested.

### 8.2 Fish Audio integration plan

Official Fish Audio API documentation currently shows:

- TTS endpoint: `https://api.fish.audio/v1/tts`
- Bearer authentication using `FISH_API_KEY`
- Model selection in the `model` header (for example `s3-pro`)
- JSON request containing `text` and optional voice/model settings
- MP3 output is supported; official examples include Python SDK and REST usage

Implementation tasks:

1. Create `fish_audio_tts.py` as a provider adapter.
2. Read the API key from the OS credential store or a protected environment variable, never a hard-coded string.
3. Add a configuration entry with provider disabled by default.
4. Add request timeout, cancellation, retry policy for temporary errors, output-size limits, and clear error messages.
5. Save audio only to a Lily-owned cache/temp folder; clean temporary files according to a retention setting.
6. Add a mock test that returns a known small audio fixture without calling Fish Audio.
7. Add a live test only after an eligible adult has reviewed the terms, account, billing, data policy, and public-app use rights.
8. Require explicit permission before using or cloning a real person's voice. Never clone a voice without that speaker's consent.

### 8.3 ElevenLabs integration plan

Create a future adapter interface named `elevenlabs_tts.py`, but keep it **disabled**. The official EEA terms state that a person under 18 may not use ElevenLabs services. Do not create or use an account, borrow someone else's credentials, or route requests through another person's account to evade that rule. A parent/guardian may review whether an adult-operated integration can be used lawfully for a future project deployment; if the provider terms do not allow the intended user/client access, the feature remains unavailable.

For a future eligible integration, keep the same generic TTS interface and use the official ElevenLabs SDK/API documentation rather than embedding provider-specific code throughout Lily. The adapter will need streaming/file output support, usage tracking, voice selection, cancellation, and a clear per-request provider indicator.

### 8.4 Offline TTS option

Evaluate **Kokoro-82M ONNX** first as a local TTS candidate because an Apache-2.0 ONNX model card is available. Evaluate Piper only as a maintenance-sensitive alternative because the original `rhasspy/piper` repository is archived; check the status and license of the specific maintained fork and voice model. Model code and voice assets can have different license terms.

### 8.5 Voice pipeline, when resumed

```text
Microphone (explicit push-to-talk)
       │
       ▼
Audio capture + VAD
       │
       ▼
ASR adapter (offline Whisper / Qwen ASR / sherpa-onnx)
       │
       ▼
Lily text conversation / task router
       │
       ▼
TTS manager (offline Kokoro or permitted online provider)
       │
       ▼
Audio playback
```

Start with push-to-talk, not always-on listening. A wake word can be considered only after accuracy, privacy, power use, and a clear physical mute control have been tested. The existing ASR pause remains in effect until the user chooses to resume.

---

## 9. Photo understanding, webcam vision, and camera support

The camera feature must work with:

- Built-in laptop webcam.
- USB webcam.
- External webcam or supported capture device.
- Later: Android phone camera.

### 9.1 Camera pipeline

```text
User selects camera + presses Capture / Start
                   │
                   ▼
Camera Manager (enumerate devices, permission, resolution)
                   │
                   ▼
Frame Sampler (single snapshot first; limited rate if live mode is added)
                   │
                   ▼
Image preprocessing (resize, rotate, format, metadata policy)
                   │
                   ▼
Vision Router
        ┌──────────┴─────────────┐
        ▼                        ▼
Local VLM                 Approved online VLM
        │                        │
        └──────────┬─────────────┘
                   ▼
Lily explains what it can identify and what is uncertain
```

### 9.2 PC camera compatibility

- **Windows:** use OpenCV `VideoCapture` with a tested backend (Media Foundation or DirectShow depending on the OS/build). Enumerate available camera indexes and show the actual selected device name where possible.
- **Linux:** use V4L2 devices such as `/dev/video*`, with OpenCV or a native capture adapter. Device permissions may require membership in the `video` group.
- **macOS:** use AVFoundation through OpenCV or a native camera adapter. Handle the macOS camera permission prompt and app signing/permission metadata correctly.
- **Android later:** implement a separate Kotlin/CameraX bridge or Android-specific camera service. Do not try to make desktop OpenCV device indexes work as an Android camera abstraction.

### 9.3 Model and runtime requirement

A camera does not make a text-only LLM visual. Lily must send a supported image format to a vision-language model. For llama.cpp this may require a model/projector pair (`--mmproj`) or a supported Hugging Face model preset. The official llama.cpp multimodal documentation lists supported image/audio/video-capable checkpoints; verify the exact model listed there before building the camera pipeline around it.

### 9.4 Privacy and control rules

- Camera is off at startup.
- User explicitly chooses the camera and selects `Snapshot` or `Start live view`.
- Show a persistent visible camera-active indicator.
- Provide an always-visible Stop button.
- Do not upload images to cloud models unless the user explicitly approves the exact request.
- Do not save frames by default.
- Do not enable unattended monitoring or background webcam capture.
- For live analysis, start with a low sample rate and short session limits; do not stream full-resolution video continuously by default.

### 9.5 Vision tasks to implement

1. Explain a user-selected photo.
2. Read an explicitly selected screenshot or document image.
3. Describe an object or scene without claiming certainty beyond what the image supports.
4. Read a user-selected frame from a webcam.
5. Compare two user-selected images.
6. Optional later: short, explicit live-session summaries.

---

## 10. Files, creation, and research

### 10.1 File creation

Lily should create files in a dedicated workspace, not arbitrary system locations.

Required behavior:

- Preview the proposed file name, path, and content.
- Check whether a file already exists.
- Create a backup before replacing anything.
- Write to a temporary file first, validate it, then atomically replace the target only after approval.
- Block path traversal (`../`), drive-root writes, protected operating-system folders, and symlinks escaping the workspace.
- Never run generated Python or shell scripts automatically.
- Record file operations in the audit log.

Supported first outputs: `.txt`, `.md`, `.py`, `.json`, `.csv`, and simple documents. Add PDF/DOCX/PPTX generation as separate validated adapters with the appropriate libraries and format-specific checks.

### 10.2 Coding workflow

1. Understand the user's request and inspect the existing code.
2. Locate the exact function/class/file to change.
3. Make a backup or create a version-control branch.
4. Propose a small patch and explain what changes.
5. Apply the patch only after approval.
6. Run syntax checks and the relevant tests.
7. Show the diff and test results.
8. Do not modify tests merely to hide an actual defect.

### 10.3 Research workflow

- **Online research:** use an explicitly enabled web/search adapter, collect source URLs and dates, distinguish when an article was published from when an event happened, and cite claims in the report.
- **Offline research:** search the local project documentation, local files, saved notes, and model manuals indexed on the device. Clearly label it as local/offline knowledge; it cannot know new events without new sources.
- **Hybrid research:** retrieve web sources only when online mode is enabled, then save an approved copy or summary into the local project knowledge base.

### 10.4 Local memory / knowledge base

Build local memory deliberately:

- Store project facts, preferences that the user explicitly wants saved, and task history.
- Keep secrets out of memory and ordinary logs.
- Allow the user to inspect, edit, export, and delete project memory.
- Use SQLite as the initial durable store; add an embedding index only when search quality warrants it.
- Separate conversation history from stable project settings and long-term technical notes.

---

## 11. Network and server architecture

The phone, laptop, Kali VM, and future Mac/Linux machines should connect to one Lily gateway. The model server can stay on whichever device has the model loaded.

### 11.1 Recommended topology

```text
Phone (Termux model server) ──┐
                              │
Laptop (Lily host / UI) ───────┼── Trusted network / private mesh ── Lily Gateway
                              │
Kali VM (development client) ─┘

Future Linux PC / Mac ──────────── same gateway and API contract
```

Each inference source is registered in `model_registry.py` with host, port, model alias, runtime, capabilities, and access policy. The UI should not need to know whether the model is on the laptop, phone, or another machine.

### 11.2 Connection methods

| Method | How it works | State / recommendation |
|---|---|---|
| Same Wi-Fi router | Both devices join the same LAN; client uses the server device's LAN IP and port | Previously tested: Kali reached phone `<PHONE_LAN_IP_AT_LAST_TEST>:8080` |
| Phone hotspot | Phone hotspot creates a small LAN; laptop joins it; client connects to the phone's hotspot-side IP | Planned test; first inspect the actual gateway/IP instead of assuming it stays the same |
| Laptop hotspot | Laptop hosts the hotspot; phone joins; phone app connects to laptop's assigned hotspot IP | Planned alternative; test OS and firewall behavior |
| Ethernet cable / LAN | Both devices connect to the same router/switch, or a direct Ethernet link with compatible IP configuration | Supported network concept; direct cable needs a shared subnet and compatible adapters |
| USB tethering | Phone shares its internet connection with the laptop; this is a network-sharing feature | Separate from direct model API forwarding; IP routes vary by device/OS |
| USB cable + ADB forwarding | ADB creates a local port forward to a phone service | Preferred recorded USB method for laptop/Kali client -> phone model server |
| Remote connection | Private device network such as Tailscale or WireGuard; service still runs on the destination device | Future milestone; do not expose raw inference ports to the public internet |

### 11.3 Same-router procedure

Last recorded endpoint:

`http://<PHONE_LAN_IP_AT_LAST_TEST>:8080/v1`

Example health check from Kali or another trusted client:

```bash
curl http://<PHONE_LAN_IP_AT_LAST_TEST>:8080/v1/models
```

If the phone's address changes, inspect its current Wi-Fi IPv4 address and update the endpoint. Later, reserve a stable DHCP address in the router or use local DNS discovery. Do not assume `<PHONE_LAN_IP_AT_LAST_TEST>` will always remain the phone's IP.

### 11.4 Hotspot procedure

1. Start the intended local model server on the phone.
2. Enable the phone hotspot and connect the laptop to it.
3. Find the phone's current hotspot-side IP and the laptop's assigned IP.
4. From the laptop, request `http://PHONE_HOTSPOT_IP:PORT/v1/models`.
5. If using Kali in VirtualBox, check the VM network mode. NAT, bridged mode, and host-only mode have different visibility; do not change all adapters at once.
6. If it fails, check server bind address, phone firewall/network restrictions, laptop route, and VM adapter mode separately.

### 11.5 USB cable / ADB procedure

ADB forwarding is different from USB tethering. It creates a local TCP forward through an authorized USB debugging connection.

For a phone server listening on port `8080`, from Kali/Linux:

```bash
sudo apt install adb
adb devices
adb forward tcp:8081 tcp:8080
curl http://127.0.0.1:8081/v1/models
```

This maps the Kali/local port `8081` to the phone's port `8080`. If the phone is hosting Qwen3 on `8081`, use a different local port mapping such as `adb forward tcp:8082 tcp:8081`.

If the laptop hosts a service and the phone needs to reach it through the USB debugging connection, investigate `adb reverse` as the opposite direction. Confirm the actual port mapping before using it.

Only authorize the user's own trusted computer. Turn USB debugging off again when it is no longer needed. Do not accept unexpected ADB authorization prompts.

### 11.6 Remote access from far away

Use a private mesh VPN such as Tailscale or a properly configured WireGuard tunnel. Both devices must be enrolled and the target service must be running. A VPN provides device connectivity; it does not start the Lily server itself.

Typical Tailscale diagnostics after installation and authorized setup:

```bash
tailscale status
tailscale ip -4
```

Use the destination device's private VPN address and the Lily gateway port. Configure access rules so only trusted devices can reach the service. Tailscale can create direct peer connections or use relays depending on network conditions; expect relayed connections to be slower.

**Do not port-forward `8080`, `8081`, or a raw model API directly to the internet.** The future remote endpoint should be authenticated, rate-limited, encrypted, and restricted to known devices. A reverse proxy or Lily gateway should be the only externally reachable component.

### 11.7 Existing LilyVPN-Sovereign experiment

A separate self-hosted VPN experiment was recorded under `LilyVPN-Sovereign`, using SoftEther Client v4.44 build 9807 and a Python script named `LilyVPN_Sovereign.py`. The recorded topology used a SoftEther server listener on `0.0.0.0:443`, a local client endpoint on `127.0.0.1:443`, and a hub named `LILY`.

Treat this as a separate network project, not as the Lily application gateway. Its current running state, authentication, certificates, firewall exposure, and remote-access safety have not been re-audited here. Do not expose it publicly or rely on it for remote Lily access until those items are checked. The simpler first remote-access milestone remains a private device network such as Tailscale/WireGuard; the SoftEther project can be reviewed and integrated later if there is a clear reason.

### 11.8 Secure network design

Preferred design:

```text
Trusted client
    │ HTTPS / private VPN + authentication
    ▼
Lily Gateway (FastAPI)
    │ loopback-only connection
    ▼
Local model server (llama.cpp / ONNX / LiteRT)
```

The gateway handles authentication, authorization, request size, provider routing, logging, and rate limits. The underlying model server should listen on `127.0.0.1` where practical. For LAN use, allow only the required clients through the firewall. Use TLS where traffic crosses an untrusted network; a private VPN is a useful additional transport layer, not a replacement for application authorization.

---

## 12. Cross-platform plan: Windows, Linux distributions, macOS, and Android later

### 12.1 The portability rule

**Write the application once in Python, isolate operating-system differences behind adapters, and run the inference engine as a separate local service.**

The UI and task router should send requests to a stable Lily API. The model runtime can differ by platform without forcing a rewrite of the assistant.

### 12.2 Two Windows targets

**Mainline modern target:** current Windows versions with a supported Python runtime and current dependencies.  
**Legacy target:** Windows 7 with Python 3.8 and a pinned, tested dependency set.

Do not force all new dependencies to support Windows 7. Maintain a small `compat/win7` layer for features that still work there. New features that require modern APIs should be labelled unavailable on Win7 rather than failing mysteriously.

### 12.3 Linux distributions

Use standard Python packaging and avoid hard-coding Ubuntu-only paths. The core should work on mainstream distributions where Python, OpenCV dependencies, audio libraries, and the selected inference runtime are available. Keep distribution-specific install notes in separate scripts/documentation rather than mixing `apt`, `dnf`, and `pacman` commands into application code.

### 12.4 macOS

Support both Intel and Apple Silicon where the selected runtime/model allows it. MLX is an Apple Silicon-specific optimization, not a requirement for the core. Handle macOS camera/microphone permission prompts. For public distribution, plan for app signing, notarization, and the correct camera/microphone usage descriptions.

### 12.5 Android

Keep Termux as a development/test environment for the current llama.cpp server. A polished Android app should eventually use Android-native permissions and CameraX/AudioRecord APIs, while calling the same Lily server/gateway contract. Do not assume Termux's filesystem, camera access, or background-process behavior is identical to a normal Android application.

### 12.6 Python and dependency strategy

- Mainline: target a current Python version supported across Linux/macOS/current Windows; pin exact dependency versions for each release.
- Legacy Windows 7: preserve Python 3.8 only where existing functionality requires it; use a separate lock/requirements file and test every package on the actual Windows 7 machine.
- Avoid OS-specific hard-coded paths. Use `pathlib` and `platformdirs`.
- Avoid shelling out to OS-specific commands from core business logic. Wrap required OS features behind `platform/` adapters.
- Use `httpx` or another maintained HTTP client for provider and local-server requests.
- Use SQLite for the initial local state store.
- Use `psutil` for portable system metrics.
- Use OpenCV only behind `camera_manager.py` so another backend can replace it if needed.
- Separate the UI framework from the core. A newer Qt binding may require a newer Python/OS than Windows 7 can support; preserve a small PyQt5 legacy UI only if necessary, and keep it calling the same backend API.

### 12.7 Suggested startup commands

These commands are the **planned cross-platform launch shape** after the files in Section 14 are built. They are not proof that those new files exist today.

Linux / macOS:

```bash
cd ~/NIGHTFALL/Lily
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python run_lily.py
```

Windows modern:

```powershell
cd E:\NIGHTFALL\Lily
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python run_lily.py
```

Windows 7 legacy profile, only after a separate compatible requirements file is created and tested:

```bat
cd /d E:\NIGHTFALL\Lily
py -3.8 -m venv .venv-win7
.venv-win7\Scripts\activate.bat
py -3.8 -m pip install -r requirements-win7.txt
py -3.8 run_lily.py
```

Planned local gateway start:

```bash
python run_server.py --host 127.0.0.1 --port 8765
```

For LAN mode, use `--host 0.0.0.0` only after authentication, firewall rules, and request limits have been implemented and tested. Until then, keep it on `127.0.0.1`.

---

## 13. Python files to create or complete

This is the recommended target layout. **These are proposed filenames, not a claim that all of them already exist.** Before creating anything, inspect the current repository and reuse existing modules where they already perform the job. Avoid duplicate files with the same responsibility.

```text
NIGHTFALL/
└── Lily/
    ├── run_lily.py
    ├── run_server.py
    ├── stop_server.py
    ├── doctor.py
    ├── config.py
    ├── logging_config.py
    ├── core/
    │   ├── __init__.py
    │   ├── orchestrator.py
    │   ├── mission_control.py
    │   ├── task_manager.py
    │   ├── event_bus.py
    │   ├── state_store.py
    │   ├── permissions.py
    │   ├── approval_manager.py
    │   └── audit_logger.py
    ├── agents/
    │   ├── __init__.py
    │   ├── base_agent.py
    │   ├── general_agent.py
    │   ├── coding_agent.py
    │   ├── research_agent.py
    │   ├── vision_agent.py
    │   ├── voice_agent.py
    │   ├── file_agent.py
    │   ├── system_monitor_agent.py
    │   ├── network_agent.py
    │   └── lab_assistant_agent.py
    ├── inference/
    │   ├── __init__.py
    │   ├── model_registry.py
    │   ├── model_manager.py
    │   ├── model_profiles.py
    │   ├── inference_router.py
    │   ├── llama_cpp_client.py
    │   ├── onnx_client.py
    │   ├── litert_client.py
    │   ├── mlx_client.py
    │   └── benchmark_runner.py
    ├── providers/
    │   ├── __init__.py
    │   ├── base_provider.py
    │   ├── provider_registry.py
    │   ├── provider_router.py
    │   ├── local_provider.py
    │   ├── openai_provider.py
    │   ├── anthropic_provider.py
    │   ├── gemini_provider.py
    │   ├── mistral_provider.py
    │   ├── cohere_provider.py
    │   ├── deepseek_provider.py
    │   ├── xai_provider.py
    │   ├── groq_provider.py
    │   ├── cerebras_provider.py
    │   ├── together_provider.py
    │   ├── fireworks_provider.py
    │   ├── openrouter_provider.py
    │   ├── huggingface_provider.py
    │   ├── azure_provider.py
    │   ├── bedrock_provider.py
    │   ├── vertex_provider.py
    │   ├── cloudflare_provider.py
    │   └── secrets_manager.py
    ├── voice/
    │   ├── __init__.py
    │   ├── audio_device.py
    │   ├── asr_manager.py
    │   ├── whisper_cpp_asr.py
    │   ├── qwen_asr.py
    │   ├── sherpa_onnx_asr.py
    │   ├── tts_manager.py
    │   ├── kokoro_tts.py
    │   ├── piper_tts.py
    │   ├── fish_audio_tts.py
    │   ├── elevenlabs_tts.py
    │   └── audio_player.py
    ├── vision/
    │   ├── __init__.py
    │   ├── camera_manager.py
    │   ├── camera_backend.py
    │   ├── frame_sampler.py
    │   ├── image_preprocessor.py
    │   ├── vision_router.py
    │   └── snapshot_store.py
    ├── network/
    │   ├── __init__.py
    │   ├── server.py
    │   ├── client.py
    │   ├── connection_manager.py
    │   ├── lan_discovery.py
    │   ├── authentication.py
    │   ├── tls_config.py
    │   ├── remote_access.py
    │   └── adb_bridge.py
    ├── workspace/
    │   ├── __init__.py
    │   ├── file_manager.py
    │   ├── safe_paths.py
    │   ├── code_writer.py
    │   ├── document_builder.py
    │   ├── backup_manager.py
    │   └── file_indexer.py
    ├── tools/
    │   ├── __init__.py
    │   ├── system_info.py
    │   ├── resource_monitor.py
    │   ├── process_monitor.py
    │   ├── health_monitor.py
    │   ├── process_runner.py
    │   ├── web_search.py
    │   ├── local_search.py
    │   ├── citations.py
    │   └── notifications.py
    ├── ui/
    │   ├── __init__.py
    │   ├── mission_control_window.py
    │   ├── dashboard.py
    │   ├── model_panel.py
    │   ├── provider_panel.py
    │   ├── voice_panel.py
    │   ├── vision_panel.py
    │   ├── network_panel.py
    │   ├── workspace_panel.py
    │   ├── approvals_panel.py
    │   └── logs_panel.py
    ├── platform/
    │   ├── __init__.py
    │   ├── platform_info.py
    │   ├── paths.py
    │   ├── permissions.py
    │   ├── windows_adapter.py
    │   ├── win7_compat.py
    │   ├── linux_adapter.py
    │   ├── macos_adapter.py
    │   └── android_bridge.py
    └── tests/
        ├── test_orchestrator.py
        ├── test_permissions.py
        ├── test_provider_router.py
        ├── test_local_provider.py
        ├── test_model_manager.py
        ├── test_network_auth.py
        ├── test_file_safety.py
        ├── test_camera_permissions.py
        ├── test_voice_adapters.py
        └── test_platform_paths.py
```

### 13.1 What the key files do

| File | Purpose |
|---|---|
| `run_lily.py` | Starts the desktop UI and connects it to the core orchestrator |
| `run_server.py` | Starts the authenticated Lily gateway/API service |
| `doctor.py` | Checks Python version, dependencies, model files, ports, paths, permissions, and runtime availability without changing the system |
| `config.py` | Loads and validates non-secret app settings |
| `core/orchestrator.py` | Receives tasks, applies rules, chooses agents, tracks completion |
| `core/permissions.py` | Central capability/permission policy |
| `core/approval_manager.py` | Presents and records approval for consequential actions |
| `core/audit_logger.py` | Records who/what/when/provider/result without logging secrets or private payloads unnecessarily |
| `inference/model_registry.py` | Catalogue of local model files, aliases, sizes, capabilities, formats, and licenses |
| `inference/model_manager.py` | Loads, unloads, health-checks, and benchmarks local model servers |
| `inference/llama_cpp_client.py` | Talks to llama.cpp's OpenAI-compatible local server |
| `providers/provider_router.py` | Selects a provider based on mode, policy, capability, availability, and budget |
| `providers/secrets_manager.py` | Uses OS credential storage; never stores raw keys in code or Git |
| `voice/asr_manager.py` | Shared speech-recognition interface; remains paused until the user reopens the milestone |
| `voice/tts_manager.py` | Chooses offline or approved online TTS backend |
| `vision/camera_manager.py` | Enumerates cameras, requests permission, captures a user-approved image/frame, and stops cleanly |
| `vision/vision_router.py` | Sends supported image input to a local/approved vision model |
| `network/server.py` | FastAPI app that clients connect to; authentication belongs here |
| `network/connection_manager.py` | Tracks LAN, hotspot, ADB, and private-VPN endpoint information |
| `workspace/safe_paths.py` | Prevents writes outside the approved workspace |
| `workspace/backup_manager.py` | Creates and verifies backups before edits |
| `tools/health_monitor.py` | Checks local servers, network reachability, RAM, and application health |
| `platform/paths.py` | Resolves data/cache/config/model paths on each OS |
| `platform/win7_compat.py` | Small, isolated legacy compatibility layer; never leaks Win7-specific code into the core |

### 13.2 Non-Python files that are still required

The app cannot be maintained using `.py` files alone. Plan for:

- `pyproject.toml` — package metadata and tool configuration.
- `requirements.txt` or pinned lock files — mainline dependencies.
- `requirements-win7.txt` — separately pinned legacy dependencies.
- `.env.example` — placeholder names only; never commit real credentials.
- `config.example.toml` — safe defaults and endpoint placeholders.
- `README.md` — installation and user guide.
- `SECURITY.md` — security reporting and supported versions.
- `PRIVACY.md` — camera, microphone, cloud, and telemetry behavior.
- `LICENSE` — project license chosen by the project owner.
- `models/README.md` — model download records and license links; do not commit multi-GB weights to Git.
- `tests/fixtures/` — small, non-sensitive test audio/images and API mock responses.
- `requirements-lock-*.txt` or equivalent lock files — reproducible installs.

---

## 14. Secrets, privacy, and reliability

### 14.1 Secrets

- Use Windows Credential Manager / DPAPI where supported, Linux Secret Service/libsecret or a user-owned protected file fallback, and macOS Keychain.
- The current roadmap reports the secure-storage design but says actual Windows DPAPI persistence is not verified. Audit it before entering a real key.
- Never log full authorization headers, API keys, tokens, cookies, or private key material.
- Never commit `.env`, local credential databases, or raw user data.
- Provide a `doctor.py` warning if a secret is configured insecurely.

### 14.2 Privacy classification

Label task data before routing:

- Public: safe to send to an enabled online provider.
- Private: local by default; cloud only after explicit request/approval.
- Sensitive: do not send to cloud by default; require a clear, specific approval and a compatible privacy policy.
- Secret: credentials and authentication material; never send to a general chat model or write into logs.

Camera frames, voice recordings, personal documents, private messages, and local project source should be treated as private unless the user explicitly chooses otherwise.

### 14.3 Reliability

- Health-check before each request when a server may have stopped.
- Use explicit connection timeouts and bounded retries.
- Distinguish a timeout, authentication failure, rate limit, missing model, out-of-memory error, and model output truncation.
- Never retry a paid request indefinitely.
- Track token limits and whether a model ended with a normal stop or length limit.
- Keep a rollback model and a known-good configuration.
- Back up SQLite and settings before schema migrations.

---

## 15. Start, test, and stop the current Termux model servers

These commands reproduce the **last-recorded** configurations. They are not a guarantee that each process is currently running. Run one model at a time initially if memory is constrained.

### 15.1 Qwen2 0.5B — baseline on port 8080

```bash
termux-wake-lock
cd ~/llama.cpp
./build/bin/llama-server \
  -m ~/qwen2-0_5b-instruct-q4_k_m.gguf \
  --alias qwen-local \
  --host 0.0.0.0 \
  --port 8080 \
  -c 2048 \
  -t 4 \
  -tb 4
```

### 15.2 Qwen3 1.7B verified — port 8081

```bash
cd ~/llama.cpp
./build/bin/llama-server \
  -m "/storage/emulated/0/Download/Qwen3-1.7B-Q4_K_M.verified.gguf" \
  --alias qwen3-local \
  --host 0.0.0.0 \
  --port 8081 \
  -c 2048 \
  -t 4 \
  -tb 4 \
  --reasoning off
```

### 15.3 Qwen2.5 Instruct — local-only port 8082

```bash
cd ~/llama.cpp
./build/bin/llama-server \
  -m "/storage/emulated/0/Download/PC/LilyModels/qwen2.5-1.5b-instruct-q4_k_m.gguf" \
  --alias qwen25-local \
  --host 127.0.0.1 \
  --port 8082 \
  -c 2048 \
  -t 4 \
  -tb 4 \
  --reasoning off
```

### 15.4 Verify endpoints

Local on the phone:

```bash
curl http://127.0.0.1:8080/v1/models
curl http://127.0.0.1:8081/v1/models
curl http://127.0.0.1:8082/v1/models
```

From another trusted device, use the phone's current LAN IP and only a port that is intentionally exposed:

```bash
curl http://PHONE_IP:8080/v1/models
```

### 15.5 Check running processes and stop one safely

```bash
pgrep -af llama-server
```

Stop the intended foreground server with `Ctrl+C`. If it is running in another shell, identify the exact PID from `pgrep -af` and send an interrupt only to that PID:

```bash
kill -INT PID
```

Do not use a broad `pkill` command when multiple models are running. Release the Android wake lock after all model work has stopped:

```bash
termux-wake-unlock
```

### 15.6 Security note for the current phone setup

The recorded `0.0.0.0` commands expose those server ports on all phone interfaces. Use them only on a trusted network during testing. The production plan is to bind llama.cpp to `127.0.0.1` and put an authenticated Lily gateway in front of it. Do not forward these raw ports on the home router.

---

## 16. Startup on the future PC/Linux/macOS application

After the proposed files exist and `doctor.py` passes:

### Linux/macOS development run

```bash
cd ~/NIGHTFALL/Lily
source .venv/bin/activate
python doctor.py
python run_lily.py
```

### Start the Lily API server locally

```bash
cd ~/NIGHTFALL/Lily
source .venv/bin/activate
python run_server.py --host 127.0.0.1 --port 8765
```

### Check the gateway

The planned health endpoint is `/health`:

```bash
curl http://127.0.0.1:8765/health
```

The exact health route and response schema should be implemented and documented by `network/server.py`. Do not assume it exists until the test passes.

### Windows launch

Use the matching virtual environment activation and run `python doctor.py`, then `python run_lily.py`. On Windows 7, use only the separately tested `requirements-win7.txt` profile. Do not install modern dependencies into the known-good legacy environment without a backup.

---

## 17. Implementation order and milestones

Do not implement every file in one giant patch. Build and verify the project in this order.

### Phase 0 — Repository audit and safety baseline

**Files:** `doctor.py`, `config.py`, `logging_config.py`, existing tests and reports.  
**Work:** identify the true project root, inspect existing files, map current UI/backend entry points, locate the provider router and secret store, check Git state, and create a full backup.  
**Exit criteria:** a written inventory, no duplicate module responsibilities, verified backup, and a reproducible launch of the existing known-good setup.

### Phase 1 — Stable local inference interface

**Files:** `inference/model_registry.py`, `inference/model_manager.py`, `inference/llama_cpp_client.py`, `inference/inference_router.py`.  
**Work:** register Qwen2/Qwen3/Qwen2.5; add `/v1/models` and chat health checks; unify error and token metadata; allow safe model selection.  
**Exit criteria:** Lily can switch among the existing local endpoints without hard-coded per-screen logic; missing/stopped servers display a clear error; model files remain untouched.

### Phase 2 — Secure device connection layer

**Files:** `network/server.py`, `network/client.py`, `network/authentication.py`, `network/connection_manager.py`, `network/adb_bridge.py`.  
**Work:** local gateway first, then token authentication and LAN access; test same router; test hotspot; test ADB forwarding; only then add private remote connectivity.  
**Exit criteria:** clients can connect through each approved method; unauthorized client is rejected; model ports are not publicly exposed.

### Phase 3 — Finish API controller, not rewrite it

**Files:** existing `providers/` modules, `providers/provider_registry.py`, `providers/provider_router.py`, `providers/secrets_manager.py`.  
**Work:** compare implementation with provider contract; repair missing methods; test mock errors, timeouts, streaming, fallback, model selection, budget controls; verify secure key storage on each OS.  
**Exit criteria:** all mock tests pass; no secret leakage; one adult-approved, terms-compliant live API test succeeds if/when available; provider can be disabled without breaking local mode.

### Phase 4 — Coding and general-model evaluation

**Files:** `inference/benchmark_runner.py`, `agents/coding_agent.py`, `agents/general_agent.py`.  
**Work:** benchmark the existing models and Qwen2.5-Coder; evaluate LFM3-1.7B later; store results.  
**Exit criteria:** select defaults based on correct task results, speed, RAM, and stability, not parameter count alone.

### Phase 5 — File workspace and creation

**Files:** `workspace/safe_paths.py`, `workspace/backup_manager.py`, `workspace/file_manager.py`, `workspace/code_writer.py`, `workspace/document_builder.py`.  
**Work:** create/preview/validate/save files in an approved workspace; require approval before overwrite; make versioned backups.  
**Exit criteria:** path traversal and overwrite tests pass; generated code is never auto-executed.

### Phase 6 — Vision and webcam

**Files:** `vision/camera_manager.py`, `vision/camera_backend.py`, `vision/frame_sampler.py`, `vision/vision_router.py`, `agents/vision_agent.py`.  
**Work:** first photo upload/snapshot; then built-in webcam; then external USB camera; then Linux/macOS platform checks; Android CameraX much later.  
**Exit criteria:** user selects camera, sees preview/indicator, presses capture, gets a grounded response from a supported VLM, and can stop/discard; no hidden capture.

### Phase 7 — Voice and TTS (only when voice is reopened)

**Files:** `voice/asr_manager.py`, `voice/tts_manager.py`, `voice/kokoro_tts.py`, `voice/fish_audio_tts.py`; `voice/elevenlabs_tts.py` stays disabled until terms permit.  
**Work:** first offline TTS; then permitted Fish Audio API with mock and a consented live test; revisit ASR only after the user reopens the paused workstream.  
**Exit criteria:** visible provider, working stop control, no hidden recording, and no private text uploaded without consent.

### Phase 8 — Monitoring and research

**Files:** `tools/resource_monitor.py`, `tools/health_monitor.py`, `tools/local_search.py`, `tools/web_search.py`, `agents/research_agent.py`, `agents/system_monitor_agent.py`.  
**Work:** monitor Lily's own process/model/server health; add local docs search and optional online search with citations.  
**Exit criteria:** metrics are accurate and non-invasive; web findings contain URLs/dates; offline research is labelled as such.

### Phase 9 — Cross-platform packaging and public release

**Files:** platform adapters, launchers, docs, CI tests, `SECURITY.md`, `PRIVACY.md`.  
**Work:** package current Linux/macOS/modern Windows; separately verify legacy Windows 7; later Android app/client; add update, uninstall, logs, backups, license/attribution, and accessible onboarding.  
**Exit criteria:** clean install/uninstall tests on each supported OS; no hard-coded paths; permissions and cloud data flows are explained before users enable them.

---

## 18. Test and release checklist

### Core functionality

- [ ] App starts with local models only and no API keys.
- [ ] LOCAL mode never sends a network request beyond the local service.
- [ ] AUTO obeys per-agent policy and cloud-consent rules.
- [ ] API mode clearly displays the provider and errors.
- [ ] Provider fallback does not silently resend private content.
- [ ] Model switch preserves the original model files and configuration.
- [ ] Model benchmarks record the prompt, version, runtime, quantization, speed, RAM, and finish reason.

### Network/security

- [ ] Model service binds to loopback unless LAN mode is explicitly enabled.
- [ ] Gateway authentication is tested.
- [ ] Only trusted clients are allowed through the firewall.
- [ ] No raw model port is router-forwarded to the internet.
- [ ] Tailscale/WireGuard access rules are tested before remote use.
- [ ] ADB pairing is limited to the user's own computer and disabled afterwards.
- [ ] API keys never appear in logs, screenshots, test fixtures, or Git.

### Files and tools

- [ ] Workspace path validation blocks escaping the approved folder.
- [ ] Existing files are backed up before replacement.
- [ ] File preview and approval appear before writes.
- [ ] Generated scripts are not executed automatically.
- [ ] System-changing actions have an approval gate and audit entry.

### Camera and voice

- [ ] Camera defaults to off.
- [ ] Camera has a persistent active indicator and stop button.
- [ ] Microphone defaults to off and uses push-to-talk when voice resumes.
- [ ] User is told before a recording/photo is sent to a cloud provider.
- [ ] No recording/frame is saved by default.
- [ ] Offline ASR remains marked paused until a complete test is approved.

### Platform matrix

- [ ] Linux current Python environment.
- [ ] macOS Intel, if supported by chosen runtime.
- [ ] macOS Apple Silicon.
- [ ] Modern Windows.
- [ ] Windows 7 legacy environment with only compatible pinned packages.
- [ ] Android/Termux local server; later a native Android app.

---

## 19. Immediate next actions

The next actions are deliberately ordered to avoid breaking working parts.

1. **Inventory the source before editing.** Confirm which folder/repository is the canonical Lily app, what files already exist, and which report corresponds to the current source. Make a full backup and record Git status.
2. **Run `pgrep -af llama-server` on Termux.** Confirm which of ports `8080`, `8081`, and `8082` are currently running. Do not stop or replace a process until its model path and PID are identified.
3. **Build/verify `doctor.py`.** It should report platform, Python version, current folder, model files, ports, RAM, dependencies, and security warnings without changing anything.
4. **Audit the existing API router and credential storage.** Preserve the current implementation; document exactly what is implemented, mocked, live-tested, and not implemented.
5. **Make the authenticated Lily gateway.** Keep raw llama.cpp endpoints loopback-only behind it. Re-test the already-working same-router connection after authentication is added.
6. **Test hotspot and ADB USB connection.** Keep each test independent. Record the IP, port mapping, VirtualBox mode, and success/failure reason.
7. **Benchmark Qwen2.5-Coder 1.5B.** Use the same tests as existing Qwen models. Do not download or benchmark many models in parallel.
8. **Evaluate one vision model.** Start with SmolVLM2 2.2B GGUF or compare LFM3-VL-2B when the exact runtime is confirmed. First test still images, then the built-in webcam, then an external webcam.
9. **Keep voice paused.** Add only the future TTS adapter interface and mock tests if useful; do not restart ASR experiments without an explicit decision to resume.
10. **Package Linux/macOS mainline.** Keep Windows 7 support isolated and honest about what cannot run there.

### What not to do yet

- Do not delete the Qwen2 baseline or replace a verified model file.
- Do not run three large models at once merely to keep all endpoints alive.
- Do not expose an unauthenticated inference server to the internet.
- Do not insert real API keys until credential storage and provider eligibility have been verified.
- Do not activate webcam/microphone recording in the background.
- Do not let Lily execute generated code or alter the system without approval.
- Do not start the paused offline voice workstream until the user asks to resume it.

---

## 20. Source links and verification notes

The following official or primary documents were reviewed while preparing this roadmap. Model availability, API pricing, terms, and endpoint names can change; re-check the relevant page on the date a feature is implemented.

### Project state

- [NIGHTFALL/Lily project roadmap]([project-progress repository URL intentionally omitted])

### Model families and runtimes

- [Qwen2.5-Coder-1.5B-Instruct GGUF](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct-GGUF) — Apache-2.0; Q4_K_M file listed in the repository.
- [SmolVLM2-2.2B-Instruct GGUF](https://huggingface.co/ggml-org/SmolVLM2-2.2B-Instruct-GGUF) — Apache-2.0; llama.cpp usage instructions.
- [Gemma 4 on LiteRT-LM](https://developers.google.com/edge/litert-lm/models/gemma-4) — Apache-2.0; E2B/E4B currently supported by LiteRT-LM according to the docs.
- [Qwen3.5-0.8B model card](https://huggingface.co/Qwen/Qwen3.5-0.8B) — Apache-2.0; check supported runtime/format before use.
- [Liquid AI model library](https://docs.liquid.ai/lfm/models/complete-library) — current LFM3 text, vision, audio and omni model families; runtime support varies by checkpoint.
- [Phi-4-mini-instruct ONNX](https://huggingface.co/microsoft/Phi-4-mini-instruct-onnx) — MIT; optimized ONNX variants for CPU/GPU and multiple desktop/mobile platforms.
- [SmolLM3 model blog](https://huggingface.co/blog/smollm3)
- [llama.cpp multimodal guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md) — supported image/audio/video models and projector requirements.
- [llama.cpp build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)
- [llama.cpp Windows 7 compatibility discussion](https://github.com/ggml-org/llama.cpp/discussions/28171) — community-reported compatibility risk for recent prebuilt binaries; verify any build on the actual Windows 7 machine.

### Speech and voice

- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) — offline Whisper inference and listed platforms.
- [Kokoro-82M ONNX model card](https://huggingface.co/onnx-community/Kokoro-82M-ONNX) — Apache-2.0.
- [Original Piper repository](https://github.com/rhasspy/piper) — archived; inspect maintenance forks and individual voice licenses.
- [Fish Audio TTS API](https://fish.audio/text-to-speech-api/) — API endpoint, Bearer authentication, Python SDK examples.
- [Fish Audio Terms of Use](https://fish.audio/terms/) — parent/guardian permission requirements for under-18 users and other restrictions.
- [ElevenLabs streaming TTS documentation](https://elevenlabs.io/docs/eleven-api/guides/how-to/text-to-speech/streaming)
- [ElevenLabs EEA Terms](https://elevenlabs.io/terms-of-use-eu) — currently state that users under 18 may not use the services.

### API provider references

- [OpenAI API docs](https://developers.openai.com/api/docs)
- [OpenAI under-18 API guidance](https://developers.openai.com/api/docs/guides/safety-checks/under-18-api-guidance)
- [OpenAI EU Terms](https://openai.com/policies/eu-terms-of-use/)
- [Gemini API additional terms](https://ai.google.dev/gemini-api/terms)
- [Anthropic API docs](https://docs.anthropic.com/)
- [Mistral API docs](https://docs.mistral.ai/api/)
- [DeepSeek API docs](https://api-docs.deepseek.com/)
- [xAI API docs](https://api.x.ai/docs/)
- [Groq API docs](https://console.groq.com/docs)
- [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers/index)

### Networking and camera

- [Tailscale device connectivity](https://tailscale.com/docs/reference/device-connectivity)
- [Tailscale supported-device installation](https://tailscale.com/docs/install)
- [OpenCV video capture documentation](https://docs.opencv.org/)
- [FastAPI documentation](https://fastapi.tiangolo.com/)

---

## 21. Final project rule

NIGHTFALL should grow by verified milestones, not by accumulating features. Keep the working local models. Make the network safe. Finish the provider router. Add one model and one capability at a time. Build the camera as an explicit user-controlled input. Keep voice paused until it is time to resume. Make the main Python core portable, then validate each operating system separately.

**The goal is not the largest collection of models or the longest feature list. The goal is a system the user understands, controls, can trust, and can actually run.**

---

# 22. Universal handoff dossier: what another chatbot must understand

This section upgrades the roadmap from a feature plan into a portable project handoff. It is intended to be read by ChatGPT, Claude, Grok, Gemini, or another assistant that is given this Markdown file.

## 22.1 What this file is

This file is a consolidated context record and engineering map. It contains project goals, historical implementation notes, known hardware, model/server checkpoints, test reports, current decisions, planned architecture, and a protocol for inspecting the real source tree.

It is **not** a remote-access credential, a device backup, a complete source-code archive, or proof that a process is running today. A chatbot receiving this file can understand the recorded project context. It cannot automatically read the laptop, inspect either phone, open local drives, access cameras/microphones, read Dropbox, or recover old conversations unless the user provides those files or explicitly connects a supported tool with permission.

## 22.2 Rules for every receiving assistant

1. Read this entire file before proposing an implementation.
2. Start by stating the current known checkpoint and the unresolved facts. Do not ask the user to repeat facts already documented here.
3. Distinguish **recorded**, **tested**, **partly tested**, **planned**, **inferred**, and **unknown**. A file being listed in a report does not prove that the current copy still contains it.
4. Do not claim to have accessed the laptop or phones unless a real connected tool or user-provided diagnostic output proves that access occurred.
5. Ask for the current source archive or use an authorized connected-file tool before editing code. The progress repository is a project roadmap, not necessarily the application source repository.
6. Do not blindly rewrite Lily. Inspect the current entry point, module graph, tests, configuration, and backups first.
7. Use a separate working copy or version-control branch. Preserve the existing working project, local models, configurations, and rollback copies.
8. Before each edit, identify exact files, functions, intended behavior, compatibility impact, backup path, and test plan. Do not change unrelated files.
9. Do not change a test merely to make a failing implementation look correct. Fix the real defect and add a regression test.
10. Never claim a test, device check, model benchmark, API request, build, or installation succeeded unless it was actually performed and the result was observed.
11. Do not ask the user to paste API keys, passwords, recovery codes, tokens, private keys, or sensitive account information. Use a local secret manager and redacted diagnostics.
12. All consequential system changes, file overwrites/deletions, camera or microphone activation, network/firewall changes, publishing, and cloud uploads require explicit user approval.
13. Keep offline/local operation usable when the internet is unavailable. Cloud providers are optional and must be clearly identified before any content is sent.
14. Cybersecurity features are for owned systems and explicitly authorized isolated labs only. Never convert the project into a tool for unauthorized access, stealth, credential theft, evasion, or real-world harm.
15. Preserve the product identity **Lily**. Underlying model names such as Qwen or Gemma are implementation details, not the assistant's identity.
16. Explain technical work in direct, step-by-step language. The user is learning programming and appreciates exact commands, expected outputs, and clear recovery steps.
17. Keep a dated change log after each work session: files changed, reason, tests run, test results, platform, unresolved issues, and rollback location.
18. Do not treat this Markdown document as permission to use a webcam, microphone, personal files, accounts, or network services.

## 22.3 Project identity and why Lily was being built

The user's stated aspiration was larger than putting a chat box on a desktop. The aim was to build a personal software assistant named **Lily** with a stable identity, a recognizable interface, continuity across sessions, useful memory, local inference, optional speech, and the ability to operate through approved tools. The assistant should be useful on the Windows laptop first, then on Linux/macOS computers and later Android devices. The larger NIGHTFALL environment supplies the labs, tools, services, dashboard, and development ecosystem around Lily.

The phrase **"make Lily real and alive"** is the user's aspirational language for making the assistant tangible and present as a working piece of software: a desktop/mobile interface, consistent identity, voice output/input when enabled, persistent project memory, visible status, and dependable capabilities. It is not a technical claim that a language model becomes biologically alive, conscious, sentient, or a human being. A future assistant should respect the creative goal without claiming consciousness, private feelings, human needs, or a romantic relationship.

The practical purpose can be expressed as:

> Build Lily into a reliable, locally capable, privacy-conscious personal software assistant with an enduring name and interface, persistent user-controlled memory, speech and vision modules, a modular multi-model brain, and permission-gated access to files, applications, devices, and research tools. Make it portable enough to run across the user's computer systems and eventually mobile devices, while keeping the user in control.

The user's requested assistant behavior for the product: Lily should introduce herself as Lily, not as the underlying model; remember the configured user identity where the user has enabled memory; communicate warmly and naturally; explain uncertainty honestly; and ask before making consequential changes. The implementation must not fake a capability or claim that a failed action succeeded.

## 22.4 Project names and relationship

| Name | Meaning | Relationship |
|---|---|---|
| **NIGHTFALL** | Larger modular platform and authorized technical learning environment | Parent project / platform |
| **Lily** | Personal local-first assistant and Mission Control interface | Main user-facing assistant |
| **MARK-LIV** | Existing HUD/action/tool system whose design and code were integrated/adapted into Lily | UI/action foundation and legacy source tree |
| **LilyVPN-Sovereign** | Separate self-hosted networking/VPN experiment using SoftEther | Separate project; keep paused until Lily's core is stable |
| **Lily's Confession** | Separate Lily UI project folder with a historical `panel_layout` NameError | Related experiment, not confirmed as the canonical source tree |
| **code-to-heart / Love letter** | Separate creative coding project | Not part of NIGHTFALL's core; do not merge without a deliberate decision |

## 22.5 NIGHTFALL mission map

The retained description of NIGHTFALL is a long-term integrated technical playground. Its visible goals include:

- Linux and networking foundations.
- Python security tools and automation.
- Authorized, isolated cybersecurity practice environments.
- A dashboard/HUD for status, logs, tasks, and tool control.
- Lily as the assistant that explains findings, logs, and technical concepts.
- Approval before system-changing actions.
- Reverse-engineering learning and analysis in lawful, controlled contexts.
- A multi-device architecture connecting the computer and phones.
- A future extension beyond the six clearly retained areas. The original note mentions a seventh phase but its exact description is not preserved in the accessible record. Do not invent the original Phase 7 wording.

The project should teach and assist, not silently take over the computer. Every system-changing action needs user control and a traceable result.

---

# 23. Chronology: earliest retained project record to current checkpoint

## 23.0 15 September 2026: earliest preserved JARVIS prototype artifacts

The earliest retained source artifacts found in the user's Library were created on 15 September 2026. Two Python files, `Pasted code.py` and `Jason.chatbot.by.py`, are approximately 25 KB each and contain the same early desktop-assistant design. A same-day terminal transcript records dependency installation in a separate Windows profile/environment. These artifacts are the earliest verifiable project lineage in the available archive; they do not prove the exact date the idea was first discussed.

The prototype identified itself as **JARVIS**, not Lily, and used a Tkinter desktop interface. The source shows these early concepts:

- A hosted OpenAI client configured for a GPT-family model. This was an online/API-dependent prototype, unlike the later local-first Lily direction.
- A JSON memory file (`jarvis_memory.json`) with remember, forget, and list-memory operations.
- Local speech output through `pyttsx3`, with recorded voice rate 175 and volume 1.0.
- Microphone input through `SpeechRecognition`, using Google recognition with an English (`en-US`) locale. This recognition path was online, not offline ASR.
- Screenshot capture through `pyautogui`, followed by sending the selected screenshot to a vision-capable API for analysis.
- Initial computer tools for time lookup, opening websites, Google search, and launching an allow-listed set of Windows applications.
- A dark interface palette using navy, cyan, blue, white, gray, green, and red.
- Background threads for longer AI/voice/UI tasks.

This early version is important because it shows the original functional ambition: a desktop assistant with a voice, memory, screen understanding, and computer tools. It also exposes design risks that later versions needed to address: cloud dependence, privacy of screenshots, robust secret handling, UI-thread safety, confirmation gates, and safe memory persistence. Do not treat this old script as the current Lily source or copy its unsafe assumptions into the modern architecture.

**Environment separation warning:** the 15 September package-install transcript shows a different Windows profile and Python 3.14 installation. It must not be confused with the user's Windows 7 / Python 3.8.10 laptop environment.

## 23.0.1 25 September 2026: earliest retained local Lily code

The Library contains a file named `Lily.py` dated 25 September 2026, along with `memory_manager.py`, `personality.py`, `intent_engine.py`, and `context_engine.py`. The `Lily.py` script configured a local `llama-cli.exe` and a Qwen2 0.5B Instruct Q4_K_M GGUF. Its exact paths pointed into a `DEAD FIRE` documents/files tree on D: at that time; after the later storage change, new work belongs on E: unless the user says otherwise.

The early Lily implementation added a deterministic identity layer (`I'm Lily, your personal AI assistant`), stored the configured user name, memory confirmation, memory updates/deletion, categories, preference detection, simple conversation context, and a personality prompt. The model was treated as the language engine underneath Lily, rather than as the assistant's identity. This is the clearest recorded point where the project shifted from the early JARVIS prototype into a local Qwen-powered Lily implementation.

The first retained `memory.json` file is a private data artifact. Its contents are intentionally not copied into this project dossier. Future assistants must inspect only a user-selected, sanitized export if a specific memory feature needs testing.

The exact day the idea was first conceived is not preserved. The earliest retained project-related code artifacts in the Library are dated **15 September 2026**; the first retained file explicitly named `Lily.py` is dated **25 September 2026**. These are the earliest preserved artifacts found, not proof that the idea or work began on those exact dates.

## 23.1 13 October 2026: Lily-MARK-LIV runtime and audio debugging records

Historical Windows logs from the `Lily-MARK-LIV-Local-Win7` project show:

- A plugin/action loader test rejected an action with a broken import.
- An action that raised an exception generated a traceback; a one-second timeout test logged an action that did not finish in time.
- A confirmation request was recorded for a probe action, showing that an approval gate was part of the safety workflow.
- Manual voice-input activity was logged, but one attempt did not produce a usable command.
- Repeated Qt event errors reported `QMouseEvent` has no attribute `position`. Treat this as a historical GUI compatibility bug to inspect in the exact Qt version/source, not as proof it remains present.
- TTS requests for several assistant replies were logged as completed. This is evidence that speech output worked in that recorded run, not proof that every voice currently works on every system.

A separate microphone-device log listed multiple Realtek capture aliases. Input index 1 showed a speech-level change in one test; index 9 showed some level change but was inconclusive in another. A project memory note later recorded a successful phrase recognition on index 9. These are inconsistent sessions and reinforce the rule: enumerate devices and test the current microphone rather than permanently hard-coding an index.

## 23.2 15 October 2026: Lily-MARK-LIV archive handoff

The retained project memory identifies the archive `Lily-MARK-LIV-Local-Win7.zip` as the then-current master source archive. At that time:

- Target machine: HP Laptop 15-bs0xx, Windows 7 SP1 64-bit, Python 3.8.10, Intel Core i5-7200U.
- Lily used local `llama.cpp` inference with Qwen2 0.5B Instruct Q4_K_M GGUF.
- The GUI had been ported/adapted to PyQt5.
- Main launcher: `Lily.py`.
- Console command: `py Lily.py --console`.
- Quick self-test: `py Lily.py --selftest --quick`.
- Build integrity check: `py verify_build.py`.
- `README_MERGED.md` reported discovery of 23 deterministic Lily tools, 16 MARK-LIV actions, and one active example plugin.
- The source tree retained original material under `original_sources/`.
- The documented core modules included runtime, dispatch, identity, prompt, intent, tool intent, action hub, audio, voice manager, audio input, memory manager, and local inference engine.

A reported identity issue was that `lily_runtime.process_text('Tell me who are you')` could produce a generic AI answer instead of identifying itself as Lily. The 15 October source review found a plausible matching gap between filler phrase normalization and the `who are you` recognizer. This was a source-based diagnosis, not a confirmed fix. Regression cases were proposed for "Tell me who are you", "tell me who you are", and unrelated questions such as "tell me about the moon".

The archive handoff recorded a Dropbox shared source archive as public/view/download-enabled at the time of its 15 October check. The original link contains a share token, so it is intentionally **not embedded in this portable handoff**. If source inspection is needed, the user should reconnect the Dropbox integration or provide the current archive link through a trusted channel, then confirm that the link still points to the intended revision. A receiving assistant must inspect the archive metadata/current content rather than assume it is the newest build.

## 23.3 Around 20 October 2026: parallel model-selector and STT work

A retained planning note describes parallel work: a separate assistant was to inspect the GUI/model-manager upgrade while the existing Lily copy was debugged separately. The plan was to add a user-selectable lightweight and enhanced local brain, with Qwen2.5-1.5B-Instruct as an evaluation candidate, without replacing the working Qwen2 model.

The proposed safe test copy was `C:\Lily_STT_TEST`. The plan included a Vosk language-model download and testing a Persian `سلام` response. The user was advised to keep the live project unchanged, package source rather than huge models or virtual environments, and have a second assistant inspect before implementation.

These notes establish the project's long-standing model-selection and source-preservation principles. They do not prove that every proposed GUI selector was merged into the later project.

## 23.4 31 October 2026: NIGHTFALL backend provisional report

`BACKEND_CHANGE_REPORT.md` records work on the Nightfall backend, initially marked **provisional-0.1**. Reported implementation areas included:

- Six-language speech-to-text structure and language-aware response handling, partly unverified on hardware.
- Local GGUF model inspection/management and inference queue.
- Four agents with stable internal IDs and changeable display names.
- Multi-provider routing with per-agent provider policies, fallback order, circuit-breaker behavior, and content-free telemetry.
- Local, OpenAI, Anthropic, and Gemini provider adapters.
- Credential storage design using Windows DPAPI where available and environment variables first, plus redaction.
- TTS coordinator, wake-word dispatcher, voice modes, and offline fallback logic.
- Shared memory and per-agent JSONL archives.
- Task service with dependencies, priorities, cancellation, persistence, delegation limits, and user-only approval.
- Personality/affect model.
- Optional handoff/summarizer extension point, disabled by default.
- GUI adapter named `BackendService`.

The provisional report described provider tests as mocked/loopback only, not live provider requests. It also stated that per-agent Windows SAPI voices were partial, only `hey_jarvis` had a trained wake model, and Persian output quality remained model-dependent.

The provisional report's full test discovery was not green: it recorded 374 passed, 6 skipped, 36 failed, and 12 collection errors in one broad run, with missing modules in that upload contributing to the failures/errors. A focused backend/integration suite was reported separately. Never quote a green focused run as proof that the entire test suite is green.

## 23.5 Later recorded Contract 1.1 integration build

`BUILD_REPORT.md`, `INSTALL-WIN7.md`, and `INTEGRATION_STATUS.md` document a later isolated Contract 1.1 integration build assembled from source archives. That build report says:

- Five source archives passed ZIP CRC checks.
- The final backend archive manifest validated 208/208 entries.
- The integration began from a staged copy; original input archives and Dropbox source folder were not modified.
- GUI V2 was connected to the backend through `create_adapter()` and the `LilyGUI` adapter.
- Text messages and recognized voice transcripts were routed through the selected agent.
- The backend shared memory was connected to Lily's live memory store rather than creating a second disconnected store.
- Gemini was removed from the old API-key setup path and kept fail-closed / held.
- Models and personal credentials were excluded from the integration ZIP.
- The models folder was only a README placeholder; a Vosk model needed separate restoration.

The report recorded 89 GUI tests passing under a custom Qt simulator, and a focused backend/adapter/provider/speech/model/data/integration regression suite of 310 passed and 25 skipped. It also reported existing engine/memory tests passing and `verify_build.py` passing with a PyQt5-unavailable warning. These tests ran in Linux with Python 3.11/3.13, not on the physical Windows 7 laptop with CPython 3.8.10.

The later integration status describes four Mission Control agents by display name: **Lily, Ultron, Shadow, and Jarvis**. They share the same memory store and local inference queue; they are not four separate model processes. Gemini remains NOT ACTIVATED in that build.

Not tested in the reported build: physical Windows 7 launch, actual CPython 3.8.10 runtime, real PyQt5 widgets/event loop, real Windows DPAPI persistence, live OpenAI/Anthropic/ElevenLabs requests, real laptop Qwen inference, real SAPI playback, physical microphone/PTT/wake-word devices, and offline Vosk using a restored model.

The build report also records unresolved gaps: per-agent SAPI voice ID/rate not fully wired; microphone/wake self-test, task review, workspace listing/preview, and personality preset save methods were not implemented according to the method-status report; local Qwen and Vosk need to be configured/restored on the target machine.

## 23.6 November to December 2026: Android/Termux local brain testing

The user moved part of the local AI testing to the current Redmi 15 4G. `llama.cpp` was built in Termux and three local GGUF models were tested independently on separate ports. The exact present process state must be checked each time, since Android may stop background processes.

The Qwen3 model file initially had a checksum discrepancy against the expected file record. The user resumed a fresh download into a separate `.verified.gguf` file and later produced the intended target checksum and size. That second file was loaded successfully and gave a coherent one-sentence programming explanation. The earlier mismatch file should not be assumed to be the verified file.

A side-by-side coding benchmark showed Qwen2 0.5B was faster but failed the ordered-unique task; Qwen3 1.7B failed the same task's algorithm correctness; Qwen2.5 Instruct passed that one coding task but failed a debugging task and was incomplete on a logic puzzle. This is a tiny sample, not a model leaderboard.

The user later confirmed a Qwen2.5 model already existed on the phone. Do not ask them to download another Qwen2.5 copy before checking the known path and current file hash.

## 23.7 December 2026: current planning checkpoint

The newest plan keeps offline ASR paused, retains the three existing phone model files/ports, and prioritizes:

1. Inventory and preserve the true source tree.
2. Verify model-server status and secure the endpoints.
3. Make the common Lily API/gateway work on the same Wi-Fi, hotspot, and USB/ADB path.
4. Audit the existing multi-provider router and real credential protection.
5. Complete one permitted live provider request only after reviewing eligibility, consent, billing, and data handling.
6. Add file workspace and document creation safely.
7. Add still-photo and user-selected webcam input on the PC, then external webcams.
8. Resume offline ASR only when explicitly chosen.
9. Build online TTS adapters only where account/service terms allow it.
10. Package current Linux/macOS/modern Windows first, while keeping Windows 7 as a separate legacy profile; Android native app comes later.

---

# 24. Hardware and device dossier

The following inventory is based on user-provided details and retained project records. It is not a live hardware scan. Values marked historical may have changed.

## 24.1 Main laptop / PC

| Component | Recorded information | Confidence / action |
|---|---|---|
| Manufacturer/model | HP Laptop 15-bs0xx | User-provided; verify with fresh inventory |
| CPU | Intel Core i5-7200U was recorded in the Lily project handoff; hardware query also showed Intel Family 6, Model 142, around 2.5 GHz | Strong historical identification; verify live |
| RAM | At least 8 GB | Exact installed capacity and available RAM should be re-read |
| Integrated GPU | Intel HD Graphics 620; recorded driver `21.20.16.4565`, device ID `DEV_5916` | Historical driver snapshot |
| Discrete GPU | AMD Radeon R7 M340; recorded driver `22.19.162.4` | Historical driver snapshot |
| OS | Windows 7 Ultimate, 64-bit, Service Pack 1; `6.1 Build 7601` | Historical main host OS |
| Python | Python 3.8.10 used for legacy Lily | Verify `py -3.8 --version` |
| Virtualization | VirtualBox 6.1.26 | Verify installed version |
| Main project drive | E: volume label the configured display name; preferred location for new project work | Use E: unless user explicitly changes it |
| D: drive | Volume label set to a family-member-specific value; user later reserved it for their father | Do not put new project/VM files on D: without permission |
| Old storage snapshot | C: 100 GB with ~10.97 GB free; D: 400 GB with ~112.47 GB free; E: 458.7 GB with ~130.77 GB free; F: 8.58 GB with ~8.35 GB free (recorded 27 Oct 2026) | Stale snapshot only; never use for current capacity planning |
| Host networking | Intel Dual Band Wireless-AC 3168, historical driver `19.10.21.1`; Realtek PCIe GBE, historical driver `7.154.1014.2022` | Historical. Ethernet driver previously improved throughput |
| Graphics capability | Older integrated + mobile discrete GPUs, not a modern high-memory AI accelerator | Size models for CPU/limited GPU first; measure actual runtime |

**Important constraints:** This is an older Windows 7 machine with limited RAM/GPU memory. It is a useful legacy target and lightweight local AI host, but not a sensible assumption for large vision/image-generation models or modern GPU-only inference. Heavy models should be tested on a better-supported Linux/macOS machine or another dedicated system if later available.

## 24.2 Phone A: current primary Android device

| Component | Recorded information |
|---|---|
| Device | Xiaomi Redmi 15 4G |
| Model code | `25062RN2DA` |
| Android | Android 15, SDK 35; recorded build family `AQ3` |
| Device/product codename | `creek` / `missi` (reported through device info) |
| SoC | Qualcomm Snapdragon 685 |
| RAM | 8 GB variant; around 7.46 GiB usable in a recorded check |
| GPU | Adreno 610, based on the device family/context; verify via current device report if required |
| Local development | Termux, Python, llama.cpp build, local GGUF model storage |
| Current project role | Portable local inference host, local API endpoint, later mobile Lily client and camera/voice platform |

Known Termux environment:

- Home: `/data/data/com.termux/files/home`
- llama.cpp source/build folder: `~/llama.cpp`
- Model baseline: `~/qwen2-0_5b-instruct-q4_k_m.gguf`
- Qwen3 verified model: `/storage/emulated/0/Download/Qwen3-1.7B-Q4_K_M.verified.gguf`
- Qwen2.5 model: `/storage/emulated/0/Download/PC/LilyModels/qwen2.5-1.5b-instruct-q4_k_m.gguf`
- Python/Termux runtime is distinct from Windows Python 3.8.10.

Do not infer that phone storage files are accessible to a PC app. Android scoped storage and permissions apply. Use the user's approved file transfer, ADB, or Android app permission flow.

## 24.3 Phone B: older / historical Android device

The earlier phone recorded in network/tethering history is a **Redmi Note 9**. It appeared in the user's previous phone-to-laptop network setup and Wi-Fi/tethering context.

The accessible project record does not preserve a reliable exact model code, Android version, RAM capacity, SoC, storage size, or its present ownership/active status. Do not copy the Redmi 15's Android 15 or Snapdragon 685 specifications onto the Redmi Note 9. It should be marked as a historical/secondary phone until the user supplies a fresh model/about-device report.

Recommended inventory fields to capture if the user still uses this phone:

- Exact model code and marketing model.
- Android version, build number, security patch date.
- SoC/CPU architecture and RAM/storage capacity.
- Wi-Fi and USB tethering capability and current connection behavior.
- Whether Termux/ADB is installed and whether it is an active Lily/NIGHTFALL device.
- Whether camera/microphone permissions are available to the eventual native client.

## 24.4 Virtual machines and Linux environments

| Environment | Known status | Use |
|---|---|---|
| Kali Linux VM | Kali Linux 2026.2; kernel `6.19.14+kali-amd64`; 2 vCPUs; 3 GB RAM last allocated; internet worked | Authorized labs, Python/network development, API client, testing the phone's local API |
| Ubuntu VM | Ubuntu 24.04; previously reported working | Additional Linux compatibility target |
| Arch Linux VM | ISO `archlinux-2026.10.01-x86_64.iso` downloaded; initial boot issue linked to Windhawk; VM was planned with 3 GB RAM and one core; user later forgot the Arch username/password | Treat as incomplete/unverified until booted and account access recovered legitimately |
| VirtualBox host-only adapter | Historical host-only adapter address (exact value intentionally omitted) | Local VM/host lab network; verify current config |

The original VM plan placed VM files on D:, but after D: became reserved for a family member, new working folders should be directed to E:. Verify actual `.vbox` and `.vdi` locations before moving or deleting anything.

## 24.5 Known storage and folder conventions

- Use `E:\DEAD FIRE\...` for new user-facing Windows project work when a current path is needed.
- `E:` is the recorded preferred working drive.
- `D:` is reserved for another family member. Do not create/move/delete files there without permission.
- Historical folders such as `Desktop\Lily`, `Desktop\Lily-MARK-LIV-Local-Win7`, `C:\Lily_STT_TEST`, and paths under `E:\DEAD FIRE\Documents` may represent separate copies. Do not assume one is canonical.
- Confirm the current working branch using file timestamps, `git status`, README/version markers, and user confirmation before merging.

## 24.6 Network hardware history (do not assume live values)

- Previous home router model: D-Link DSL-2740U, firmware/interface record `ME_1.03`.
- A prior broadband provider was recorded; provider and account details are intentionally omitted.
- Previous Wi-Fi adapter: Intel Dual Band Wireless-AC 3168.
- Previous Ethernet adapter: Realtek PCIe GBE.
- There were recorded slow/unstable WAN ping results in one diagnostic session, while router-local ping was much better. Treat those results as old troubleshooting history, not a current diagnosis.
- The old phone/laptop network addresses and Wi-Fi SSID are intentionally not repeated here. Ask the user to provide current redacted diagnostics for network troubleshooting.

---

# 25. Lily's actual recorded architecture and modules

This section records real names from archived reports. The current source archive must still be inspected before editing.

## 25.1 Earlier Lily / MARK-LIV application tree

Recorded key modules included:

- `Lily.py` — main launcher.
- `lily_runtime.py` — text processing and runtime orchestration.
- `lily_dispatch.py` — request/action dispatch.
- `identity.py` — deterministic Lily identity response matching.
- `prompt_manager.py` — system prompt/context assembly.
- `intent_engine.py` — intent handling.
- `tool_intent_engine.py` — mapping requests to tool/action intents.
- `lily_action_hub.py` — action/tool coordination.
- `lily_audio.py` — audio-related features.
- `voice_manager.py` — voice output and recognition management.
- `audio_input.py` — microphone/audio capture integration.
- `memory/memory_manager.py` — memory persistence and retrieval.
- `core/local_engine.py` — local llama.cpp model interaction.
- `memory.json` — historical persistent memory file; keep private and never upload unredacted.
- `verify_build.py` — build/integrity checker.
- `selftest.py` — self-test functionality.
- `README_MERGED.md`, `BUILD_REPORT.md`, `INSTALL-WIN7.md`, `docs/WINDOWS7_TEST_PROCEDURE.md` — project documentation.
- `original_sources/` — preserved original inputs, including MARK-LIV source.
- `tests/` — unit/integration tests.

Earlier handoff records described the app as Lily version 1.1.3 in one runtime snapshot. Do not assume the current version string remains 1.1.3; inspect `lily_version.py` or the current version module.

## 25.2 MARK-LIV tool and interface integration

The archived merged README reported:

- 23 deterministic Lily tools.
- 16 MARK-LIV actions.
- One active example plugin.
- A PyQt5-based UI/HUD bridge.

The design target is not to make all actions autonomous. Plugin/action discovery should be separated from permissions and confirmations. A broken or hung plugin should produce a specific error and should not silently crash the entire assistant.

Historical source/logs recorded an action loader, safe call/timeout wrapper, rejection of a deliberately broken import, a test action exception, and a timeout path. The current code should be inspected to verify that exception isolation and timeout cleanup are real, safe, and not leaking worker threads/processes.

## 25.3 Contract 1.1 backend package

The reported backend package used a `nightfall/` Python package. The following modules were listed in the backend report:

```text
nightfall/
  __init__.py
  adapter.py
  agent_runtime.py
  agents.py
  archive.py
  errors.py
  events.py
  gguf.py
  handoff.py
  inference.py
  language.py
  models.py
  paths.py
  personality.py
  prompting.py
  redact.py
  router.py
  runtime_bridge.py
  secrets_store.py
  shared_memory.py
  speech.py
  storage.py
  tasks.py
  tts.py
  wakeword.py
  providers/
    __init__.py
    base.py
    http.py
    openai.py
    anthropic.py
    gemini.py
    local.py
```

The backend report also named:

- `tools/diagnose_unicode_prompt.py`
- `stt_languages.py`
- `lily_config.py`
- `voice_manager.py`
- `core/local_engine.py`
- `tests/fake_llama_cli.py`
- `tests/conftest.py`
- `tests/_shims/safe_json.py`
- `tests/_shims/audio_input.py`
- `tests/_gguf_builder.py`
- focused test modules `tests/test_30` through `tests/test_45`.

The build report lists configuration and memory modules restored in its staging copy. It specifically warns that personal `api_keys.json`, personal memory, and personal settings were not copied. The source archive may therefore differ from the final integrated staging tree.

## 25.4 Four agents and their shared services

The later integration status explicitly names four agents: **Lily, Ultron, Shadow, and Jarvis**.

Backend-level properties reported:

- Stable agent IDs and renameable display labels.
- Per-agent provider policy: strict, auto, or local.
- Ordered fallback policy and configurable fallback conditions.
- Circuit breaker and content-free telemetry.
- Per-agent model/provider overrides.
- Shared memory and a common local inference queue.
- Per-agent monthly JSONL conversation archives with export/import integrity hashes.
- User-approved shared-memory proposals.
- Task service with dependencies, priority, cancellation, persistence, and approval limits.

They are coordinated agents in one application, not proof of four independent local models. The exact role prompts and per-agent configuration should be read from the current `nightfall/agents.py` and `config/agents.json`; see the separate identity records in Section 3.4. Do not invent missing role prompts.

## 25.5 Backend implementation state reported

| Capability | Reported state | Needed verification |
|---|---|---|
| Agent registry | Implemented | Check current stable IDs/config |
| Provider router | Implemented with mock and loopback tests | Real provider end-to-end request still unverified |
| Local provider | Implemented | Configure exact current llama.cpp path/model and run on laptop |
| OpenAI adapter | Implemented | Live request, billing/eligibility, credential flow |
| Anthropic adapter | Implemented | Live request, billing/eligibility, credential flow |
| Gemini adapter | Present, deliberately held/disabled | Do not re-enable without provider terms/age/region review |
| Credential store | Design implemented; Windows DPAPI path reported | Real DPAPI persistence and Linux/macOS secret store unverified |
| GGUF model registry | Implemented | Test with current model files on target hardware |
| Model selection with rollback | Implemented | Verify through actual GUI/current build |
| One-at-a-time inference queue | Implemented by design | Verify cancellation, timeout, dead-process recovery |
| Shared memory | Implemented | Test multi-agent read/write against current storage |
| Conversation archives | Implemented | Validate crash recovery, backup, export/import |
| User-approved shared memory | Implemented | Verify consent UI and data deletion |
| Task service | Implemented | Task review UI has gaps; verify exact methods |
| TTS coordinator | Implemented | SAPI per-agent voice/rate is partial; live external TTS not verified |
| Wake-word dispatcher | Implemented | `hey_jarvis` trained model only in report; real device checks needed |
| Six-language STT framework | Implemented partly; hardware verification incomplete | Verify languages and model files in current source |
| GUI adapter | Implemented provisionally in report | Real PyQt GUI not verified on Win7 |
| Handoff/summarizer extension | Implemented extension point, disabled by default | External destination is not implemented |
| Stream tokens into GUI | Not implemented in report | Future feature |
| Parallel local generations | Not supported in report; one generation at a time | Preserve until architecture/resource testing supports a change |
| Automatic model/wake-word downloads | Not supported by design | Downloads require user approval and checksum verification |
| Microphone/wake self-test | Reported missing/unfinished in Contract 1.1 status | Implement only when voice is reopened |
| Task review | Reported missing/unfinished in method status | Add UI with approval history |
| Workspace listing/preview | Reported missing/unfinished in method status | Build safe file workspace |
| Personality preset save | Reported missing/unfinished in method status | Implement with user-editable settings |

## 25.6 Known historical defects and compatibility warnings

- Lily identity: generic fallback response for some identity phrasings was reported; a possible normalizer/matcher gap was identified. Re-test before patching.
- PyQt event API: `QMouseEvent.position` errors appeared in old logs. The correct method varies by Qt version; adapt with a tested compatibility helper rather than blindly replacing every call.
- Audio device indexes varied. Enumerate and store device identity/host API, not only a fixed integer index.
- `pyaudiowpatch` was available in the legacy audio stack while direct `pyaudio` import was missing in one test environment. Keep the intended device backend and optional requirements clear.
- Some historical Windows 7 builds warned about `onnxruntime` compatibility. Verify package wheels and actual OS support before installing a newer version.
- An earlier PyQt layout error in `E:\DEAD FIRE\Documents\Lily's Confession\lily_ui.py` reported `NameError: panel_layout is not defined` around line 87 on 4 December 2026. This is a separate folder/project unless proven otherwise.
- An unrelated `code-to-heart` npm project once failed because npm was not on PowerShell PATH. Do not attribute that to Lily.

---

# 26. Source-of-truth files, archives, and what is missing

## 26.1 Known project reference materials

| Artifact | What it contains | How to use it |
|---|---|---|
| `plan.1.md` in the user-maintained project-progress repository | NIGHTFALL/Lily priorities, offline model checkpoint, network/API order, voice pause | Current roadmap reference; verify latest commit before relying on it |
| `Lily-MARK-LIV-Project-Memory.md` | Historical source archive, Windows 7/Python 3.8 environment, key file index and handoff rules | Read before touching the legacy UI/code |
| `BACKEND_CHANGE_REPORT.md` | Provisional backend features, module names, test evidence, unverified Windows checks | Use for backend history and gaps |
| `BUILD_REPORT.md` | Later Contract 1.1 integration inputs, integration actions, tests, and untested items | Use as integration test record, not as Windows acceptance proof |
| `INSTALL-WIN7.md` | Installation steps for an isolated Windows 7 integration build | Follow only against the matching ZIP/build version |
| `INTEGRATION_STATUS.md` | Four agents, acceptance checklist, known gaps | Use to verify UI/backend bridge |
| `README_MERGED.md` | Reported tool/action/plugin counts and merged application overview | Inspect in source archive |
| `docs/WINDOWS7_TEST_PROCEDURE.md` | Manual Win7 testing procedure | Run on test copy, record real results |

## 26.2 Source locations recorded

- GitHub progress repository: `[project-progress repository URL intentionally omitted]`
- Project plan: `[project-progress repository URL intentionally omitted]`
- Historical Dropbox archive: link in Section 23.2. It was checked read-only on 15 October 2026, but its latest contents/permissions must be re-verified.
- `Lily-MARK-LIV-Local-Win7.zip` was recorded as the master archive on 15 October 2026.
- The actual Python application repository's current canonical URL is not recorded with certainty. The the user-maintained project-progress repository repo is not necessarily the live app source repo.

## 26.3 What another chatbot must request or inspect

When source-level changes are requested, the receiving assistant should obtain:

1. The newest source ZIP or the exact Git repository and branch.
2. `git status`, current commit, and uncommitted changes if applicable.
3. A list of project entry points and requirements files.
4. Current `Lily.py`, `lily_runtime.py`, adapter package, `nightfall/`, and tests.
5. The corresponding build/integration report and its version/commit.
6. Model file paths, names, SHA-256 checksums, and runtime version, but not the model binaries unless needed.
7. Redacted configuration examples, never actual keys or tokens.
8. Current logs around the failure, with private paths and identifiers redacted where appropriate.

Do not ask the user to upload `.venv`, `__pycache__`, model weights, crash dumps with secrets, personal memory JSON, API credentials, browser profiles, or unrelated personal documents unless a specific technical task requires a safe, limited sample.

---

# 27. Voice status: Windows Lily, Android Termux, and future TTS

Keep three separate subsystems conceptually distinct: ASR (speech-to-text), wake-word detection, and TTS (text-to-speech). A working TTS does not mean ASR is working, and a working wake-word model does not itself transcribe full commands.

## 27.1 Windows Lily voice history

Recorded components/experiments:

- `pyttsx3` and Windows SAPI for local speech output.
- `pyaudiowpatch` for Windows audio capture in the project stack.
- `SpeechRecognition` as the recognition orchestration wrapper.
- Vosk as an offline recognition backend when an unpacked model is present and configured.
- `recognize_google` as an online fallback path in the older recognition code when no offline Vosk model is configured. This is not offline recognition.
- `openwakeword==0.5.1` and `onnxruntime==1.10.0` in a historical Windows 7/Python 3.8 setup.
- The trained wake phrase model recorded was `hey_jarvis` / “Hey Jarvis”.
- Push-to-talk/manual voice modes were part of the design. Device indexes must be discovered dynamically.
- One recorded TTS configuration: `pyttsx3` rate 175, volume 1.0.

TTS logs show successful speech output in at least one recorded session. Microphone logs show inconsistent device-level results and one handoff memory mentions a successful phrase. The actual current laptop's microphone, push-to-talk hotkey, wake phrase, and Vosk model must be retested after the exact source build and optional models are restored.

The 15 October handoff mentions `tests/test_19_ptt_hold_capture.py` covering the push-to-talk capture state machine. Passing such a test does not prove that the physical microphone/hotkey works on the laptop.

## 27.2 Android Termux voice recognition checkpoint

The current phone had a `whisper.cpp` build experiment:

- Build completed in Termux.
- A small Whisper model was verified/downloaded for testing.
- A real microphone recording was transcribed once.
- A bundled 11-second sample took about 27 seconds in one benchmark.
- Peak Whisper process memory was about 746 MB in that run.
- Real microphone accuracy was not fully benchmarked.
- The work was explicitly paused to save time. The user said they did not want more time spent on offline voice at that stage.

**Current decision: keep Android offline ASR paused.** No new Whisper tuning, microphone tests, or replacement of the working setup should start until the user explicitly reopens this workstream.

## 27.3 Six-language STT backend work

A backend report says a six-language STT/understanding/response structure was implemented in `nightfall/language.py`, `nightfall/speech.py`, `stt_languages.py`, and `core/local_engine.py`. Hardware validation was partial. The exact six languages are not listed in the concise report, so inspect the current `language.py`/configuration instead of guessing.

The integration ZIP omitted the Vosk model directory and kept only a placeholder/README. The Windows install guide says to restore the unpacked Vosk model separately if offline recognition is needed. This means the code path may exist while the language models are missing.

## 27.4 Future offline ASR candidates

Evaluate one at a time only after the user resumes the voice plan:

- `whisper.cpp` for Whisper-based offline transcription.
- Vosk for lightweight models and existing legacy Windows code.
- Qwen3-ASR family if the selected runtime/model export is supported and practical.
- `sherpa-onnx` for supported ASR models and portable inference.
- Moonshine or another compact ASR family where its exact platform/runtime license and accuracy are verified.

Acceptance criteria: fixed known recordings, real microphone test with consent, transcript accuracy, latency, peak RAM, CPU use, language coverage, graceful fallback, and physical mute/stop controls.

## 27.5 Fish Audio (the service meant by “fish.io”)

The project reference is **Fish Audio**, official website `https://fish.audio/`. The proposed Lily integration should be one online TTS adapter behind a generic TTS interface. It should not be hard-coded into Lily's core.

The documented API flow in the earlier roadmap uses an HTTPS TTS endpoint, bearer authentication, a model identifier, text and optional voice/model settings, then returns audio (for example MP3). Before implementation, re-open the official API docs because request fields, model IDs, pricing and rate limits may change.

Suggested files, after auditing existing backend code:

- `nightfall/tts.py` or existing generic TTS coordinator.
- `nightfall/providers/fish_audio.py` or `voice/fish_audio_tts.py` as the Fish Audio adapter.
- `voice/tts_manager.py` as a generic TTS manager only if no equivalent already exists.
- `tests/test_fish_audio_adapter.py` for mocked HTTP success, errors, timeouts, streaming/audio bytes, cancellation, and redaction.

Implementation requirements:

1. Disabled by default; local TTS remains available.
2. Use an OS key store or protected environment variable, not a literal API key in code/config/Git.
3. Show a clear notice that text is being sent to Fish Audio before sending it.
4. Do not upload private chat history, personal documents, or identifying information as convenience context. Send only the text the user approved for synthesis.
5. Set request timeout, response-size limits, retry policy for temporary errors, cancellation, and an audio queue to prevent overlap.
6. Store generated audio only in a dedicated temporary/cache directory unless the user asks to save it.
7. Respect voice rights and consent. Do not synthesize or clone a real person's voice without permission.
8. Validate commercial/public redistribution rights and the model/voice-specific license before publishing Lily to other people.

Age/terms note as checked 17 December 2026: Fish-related terms are not completely uniform across all entry points. The Fish Audio web terms result says users must be at least 13 or old enough to form a binding contract, with parent/guardian permission for minors where local law permits. A separate Fish Audio app terms result states at least 16 for EEA users and guardian permission for users below local age of majority. API-specific terms and public-app usage need separate review with a parent/guardian. Do not infer that a general web TTS page's age clause automatically authorizes every API, mobile app, or commercial use. Sources: [Fish Audio web Terms](https://www.fish-audio.org/terms) and [Fish Audio app terms](https://fishaudio-app.vercel.app/terms-of-service).

## 27.6 ElevenLabs

ElevenLabs may be represented as a **disabled adapter placeholder only** until the user is eligible and the provider's rules permit the intended application. Its EEA terms updated 9 October 2026 state that users under 18 may not use its services. Its prohibited-use policy also states a minimum age of 18 for accounts and restricts products/services directed at under-18 users unless ElevenLabs has assessed and approved them in writing.

Therefore, do not create or use an ElevenLabs account for the user's own use while under 18; do not borrow another person's credentials; do not route traffic through another person's account to evade terms; and do not publish an under-18-directed ElevenLabs integration without explicit written provider approval and appropriate guardian/legal review. The file names `elevenlabs_tts.py` or `providers/elevenlabs.py` describe a future interface slot, not current permission to activate it.

Official references:

- [ElevenLabs EEA Terms](https://elevenlabs.io/terms-of-use-eu)
- [ElevenLabs Prohibited Use Policy](https://elevenlabs.io/use-policy)
- [ElevenLabs service-specific terms](https://elevenlabs.io/service-specific-terms)

## 27.7 Local TTS options

The existing Windows SAPI/pyttsx3 route is the legacy low-change route. For future portable offline speech, investigate Kokoro ONNX and supported `sherpa-onnx` voices. Piper is a legacy/maintenance-sensitive option; check the current fork and voice-specific license. Voice model license, code license, and generated audio rights may differ.

---

# 28. Cross-platform operation and device discovery

## 28.1 One Python core, multiple platform adapters

Keep the business logic common and move operating-system differences to adapters. The core should not assume Windows drive letters, a particular Linux package manager, a specific webcam index, or a specific audio device number.

Proposed platform responsibilities:

- `platform/platform_info.py`: OS, version, architecture, Python, runtime detection.
- `platform/paths.py`: portable application/model/cache/data paths.
- `platform/windows_adapter.py`: Win32 process, SAPI, DPAPI, Windows path/permission handling.
- `platform/win7_compat.py`: minimal compatibility for the legacy interpreter/OS only.
- `platform/linux_adapter.py`: Linux process, V4L2, PulseAudio/PipeWire, file permission behavior.
- `platform/macos_adapter.py`: AVFoundation, CoreAudio, Keychain, app permission/signing details.
- `platform/android_bridge.py`: Android-specific client bridge; native CameraX/AudioRecord should be implemented in a real Android app, not faked by desktop Python.

## 28.2 Linux distribution support

Target the common core on multiple mainstream distributions. Distribution-specific installation should be documented separately:

- Debian/Ubuntu/Kali family: apt packages and permissions.
- Fedora/RHEL family: dnf packages and SELinux-aware service setup.
- Arch family: pacman packages and device permissions.
- openSUSE or other distributions as later validation targets.

Do not bake `apt` commands into core Python. Check the host's available Python version and dependencies, camera access, audio backend, and GPU runtime individually. Kali's intended use here is development and authorized lab testing, not necessarily the best everyday desktop distribution.

## 28.3 macOS support

Support Intel macOS where the model/runtime supports it, and Apple Silicon with MLX as an optional acceleration adapter. Do not make MLX a requirement for non-Apple hardware. Camera/microphone permissions must be requested through supported platform APIs. Plan for app signing/notarization and the correct usage descriptions before distribution.

## 28.4 Windows 7 legacy support

Windows 7 remains an explicit legacy profile for the existing project. Keep its known-good PyQt5/Python 3.8 code and compatible dependencies isolated. New mainline dependencies should not be downgraded or constrained solely to preserve Windows 7 if doing so compromises current Linux/macOS support. Conversely, never claim the modern build runs on Windows 7 until it is tested there.

## 28.5 Device inventory scripts to build

The next source additions should include:

- `diagnostics/collect_device_inventory.py`: cross-platform read-only system summary using standard library and optional `psutil`.
- `diagnostics/collect_windows_inventory.py`: Windows 7 compatible read-only WMI/systeminfo wrapper. Do not depend on PowerShell cmdlets introduced after Windows 7.
- `diagnostics/collect_linux_inventory.py`: distro, kernel, CPU, RAM, disk, GPU, camera, audio, and Python inventory.
- `diagnostics/collect_macos_inventory.py`: `sw_vers`, `system_profiler`, `sysctl`, disk, camera, audio, and Python inventory.
- `diagnostics/collect_android_inventory.py`: run in Termux and print only selected safe `getprop`, architecture, memory, storage, and Termux package data.
- `diagnostics/project_snapshot.py`: safe file manifest with names, sizes, timestamps, git status, entry points, and checksums for code/config templates. Exclude secrets, memory data, model weights, browser data, and virtual environments by default.
- `diagnostics/redact_inventory.py`: remove private IPs, MAC addresses, serials, user names, tokens, API keys, and personal paths before sharing reports externally.
- `devices/device_registry.py`: user-editable registry for Laptop, Redmi 15, Redmi Note 9, Kali VM, Ubuntu VM, and any future Mac. Store aliases, role, OS, last-check time, and user-approved connection method, not passwords.

These files are proposals. Search the current repository first and reuse existing `doctor.py`, `selftest.py`, `platform/paths.py`, and `nightfall/paths.py` where possible. Do not create duplicates without a reason.

## 28.6 Safe, read-only commands for a receiving assistant to request

The commands below are user-run inventory steps. They do not grant the chatbot direct access. Redact network identifiers, serials, user paths, and hostnames before sharing results.

### Windows 7 Command Prompt

```bat
systeminfo > device_inventory_windows.txt
wmic os get Caption,Version,BuildNumber,OSArchitecture
wmic cpu get Name,NumberOfCores,NumberOfLogicalProcessors
wmic computersystem get Manufacturer,Model,TotalPhysicalMemory
wmic path win32_videocontroller get Name,DriverVersion
wmic logicaldisk get Caption,Size,FreeSpace
py -3.8 --version
```

Optional camera/audio inventory should use the existing app's enumeration tools. Do not publish `ipconfig /all` output unredacted because it may contain MAC addresses, SSIDs, private network IPs, and DNS details.

### Linux / Kali / Ubuntu / Arch

```bash
cat /etc/os-release
uname -a
lscpu
free -h
df -h
python3 --version
lspci -nn 2>/dev/null
lsusb 2>/dev/null
```

For cameras, only when needed and installed:

```bash
v4l2-ctl --list-devices
```

### macOS

```bash
sw_vers
uname -a
sysctl hw.ncpu hw.memsize
df -h
system_profiler SPHardwareDataType SPDisplaysDataType SPCameraDataType SPUSBDataType
python3 --version
```

### Android through Termux

```bash
termux-info
uname -a
getprop ro.product.model
getprop ro.product.device
getprop ro.build.version.release
getprop ro.product.cpu.abi
free -h
df -h "$HOME"
```

Do not publish the entire `getprop` output or Android bug reports; they may contain unique device identifiers and personal system information.

### Android through authorized ADB from the user's own computer

```bash
adb devices
adb shell getprop ro.product.model
adb shell getprop ro.product.device
adb shell getprop ro.build.version.release
adb shell getprop ro.product.cpu.abi
adb shell cat /proc/meminfo
adb shell df -h /data
```

Only authorize the user's own computer when Android asks for USB debugging permission. Turn USB debugging off when it is no longer needed.

## 28.7 Project snapshot rules

A project snapshot must include code structure and build metadata, not private account data. Default exclusions:

```text
.venv/
venv/
__pycache__/
*.pyc
*.gguf
*.onnx   # unless a specific small test asset is needed
*.wav
*.mp3
models/
cache/
logs/    # include only a specifically selected, redacted log excerpt
memory.json
memory/
api_keys.json
.env
.env.*
*.pem
*.key
*.p12
*.pfx
browser profiles
SSH private keys
personal photos/documents
```

For a relevant error, include a small redacted excerpt rather than an entire logs directory. Never make a general-purpose chatbot read the full home directory by default.

---

# 29. Complete feature/file map for future implementation

The earlier Section 13 already contains the proposed package tree. This addendum maps the requested capabilities to the most likely Python files. These are **target filenames only**. Some equivalents already exist under `nightfall/`, `core/`, `voice_manager.py`, or `tools/`; inspect and reuse them rather than creating duplicate implementations.

| Capability | Files to reuse or create after audit | What it should do |
|---|---|---|
| Unified application entry | `Lily.py`, `run_lily.py` | Start UI/runtime consistently; preserve old launcher as legacy entry if required |
| TopAgent-NightFall coordinator | `nightfall/agent_runtime.py`, `nightfall/runtime_bridge.py`, `core/orchestrator.py` | Accept task, resolve intent, apply policy, choose agent/provider/tool, track result |
| Mission Control | `nightfall/adapter.py`, `ui/mission_control_window.py`, `core/mission_control.py` | Display agents, model/provider status, tasks, approvals, files, camera, logs, network |
| Agent registry | `nightfall/agents.py`, `agents/agent_registry.py` | Stable IDs, display names, enabled state, agent settings |
| Model catalogue | `nightfall/models.py`, `nightfall/gguf.py`, `inference/model_registry.py` | Model metadata, path, checksum, license, runtime, capabilities |
| Model process lifecycle | `inference/model_manager.py`, `nightfall/inference.py` | Start/stop/health check, memory use, queue, cancellation and rollback |
| Local model adapter | `nightfall/providers/local.py`, `inference/llama_cpp_client.py` | Local OpenAI-compatible requests to Qwen/Gemma/LFM/etc. |
| Universal provider router | `nightfall/router.py`, `providers/provider_router.py` | Local/API/AUTO selection, policies, capability matching, fallback and health |
| Cloud provider adapters | `nightfall/providers/openai.py`, `anthropic.py`, `gemini.py`; future `mistral_provider.py`, etc. | Normalize requests/errors and support streaming/capability flags |
| Credentials | `nightfall/secrets_store.py`, `providers/secrets_manager.py` | OS keychain/DPAPI/Secret Service integration; redaction; never plaintext keys |
| Conversation and identity | `identity.py`, `prompt_manager.py`, `nightfall/prompting.py` | Stable Lily identity, user-selected profile, system prompt and context |
| Persistent memory | `memory/memory_manager.py`, `nightfall/shared_memory.py`, `nightfall/storage.py` | User-approved facts, search/edit/delete, safe persistence, export/restore |
| Agent archives | `nightfall/archive.py` | Per-agent archive, monthly JSONL, indexing, export/import, integrity validation |
| Task planning | `nightfall/tasks.py`, `core/task_manager.py` | Dependencies, priority, cancellation, user approval, task state |
| System monitoring | `tools/resource_monitor.py`, `tools/health_monitor.py`, `agents/system_monitor_agent.py` | CPU/RAM/disk/process/server health; non-invasive status checks |
| File workspace | `workspace/file_manager.py`, `workspace/safe_paths.py`, `workspace/backup_manager.py` | Safe list/read/write/preview/diff/backup/restore |
| File generation | `workspace/document_builder.py`, `workspace/code_writer.py` | Markdown/text/code first; DOCX/PDF/PPTX adapters with validation |
| Research | `agents/research_agent.py`, `tools/web_search.py`, `tools/local_search.py`, `tools/citations.py` | Web research when explicitly online, offline document search, source dates and citations |
| Vision / images | `vision/vision_router.py`, `vision/image_preprocessor.py` | Route user-selected images to a supported VLM |
| Webcam manager | `vision/camera_manager.py`, `vision/camera_backend.py`, `vision/frame_sampler.py` | Enumerate built-in/external webcams, capture only after consent, visible stop control |
| Windows webcam adapter | `platform/windows_adapter.py` / `vision/windows_camera.py` | Media Foundation/DirectShow/OpenCV path tested on supported Windows |
| Linux webcam adapter | `platform/linux_adapter.py` / `vision/linux_camera.py` | V4L2 `/dev/video*`, OpenCV/native capture |
| macOS webcam adapter | `platform/macos_adapter.py` / `vision/macos_camera.py` | AVFoundation/permissions, camera selection |
| Android camera client | `platform/android_bridge.py` or native Android `CameraX` module | Camera permission, explicit capture, send selected frame to Lily service |
| ASR | `nightfall/speech.py`, `voice/asr_manager.py`, `voice/whisper_cpp_asr.py`, `voice/qwen_asr.py`, `voice/vosk_asr.py` | Speech-to-text, offline model selection, language metadata |
| Wake word | `nightfall/wakeword.py`, `voice/wakeword_manager.py` | Optional wake detector, always-on state/physical mute; paused until user reopens |
| Local TTS | `nightfall/tts.py`, `voice/kokoro_tts.py`, `voice/pyttsx3_adapter.py` | Local speech output and queue |
| Fish Audio TTS | `voice/fish_audio_tts.py` or existing provider package | Online audio output with explicit data notice, permission and safe credentials |
| ElevenLabs TTS | `voice/elevenlabs_tts.py` or existing provider package | Disabled placeholder; terms do not permit user's current use |
| Audio playback | `voice/audio_player.py`, `voice/audio_device.py` | Device routing, stop, queue, output volume |
| Local server | `network/server.py`, `run_server.py`, `network/server_manager.py` | Authenticated local gateway, health status, lifecycle |
| Device connectivity | `network/connection_manager.py`, `devices/device_registry.py` | LAN, hotspot, USB/ADB, remote peer endpoint discovery |
| ADB bridge | `network/adb_bridge.py` | User-authorized USB port forwarding/reverse, explicit pairing check |
| Remote access | `network/remote_access.py`, `network/authentication.py`, `network/tls_config.py` | Authenticated private connection, no raw public model port |
| Approval and safety | `core/permissions.py`, `core/approval_manager.py`, `nightfall/tasks.py` | User confirmation, action scope, timeouts, audit trail |
| Diagnostics | `doctor.py`, `selftest.py`, `diagnostics/collect_device_inventory.py` | Read-only environment checks and clear PASS/WARNING/FAIL/SKIPPED |
| Audit logging | `core/audit_logger.py`, `nightfall/redact.py` | Content-minimal logs and redaction of secrets/private payloads |
| Public release | `SECURITY.md`, `PRIVACY.md`, `LICENSE`, `NOTICE`, `CHANGELOG.md` | Security boundaries, data flow, third-party notices, version history |

## 29.1 Build order for new modules

Avoid creating every proposed file at once. Recommended sequence:

1. Inventory and source-of-truth determination.
2. Test/repair existing `doctor.py`, `verify_build.py`, `selftest.py`.
3. Consolidate `platform/paths.py` and configuration without breaking Win7 legacy.
4. Verify current local provider and local model lifecycle.
5. Verify provider router/credential storage, with mock tests first.
6. Build a safe authenticated server/gateway and client registry.
7. Build file workspace, preview/diff and backups.
8. Add still-image VLM support.
9. Add built-in and USB webcam adapters with explicit activation UI.
10. Add local/online TTS options allowed by terms.
11. Resume offline ASR only when user requests it.
12. Cross-platform package/test and public release hardening.

---

# 30. Network topology: all supported connection cases

The project must distinguish **where the model runs** from **how the user reaches it**. A phone, laptop, or future dedicated PC may host one or more local model servers. Lily's client should use a device registry and common OpenAI-compatible API contract.

## 30.1 Same Wi-Fi router

- Both devices join the same trusted Wi-Fi/LAN.
- The model host must listen on a LAN-reachable interface, and the operating system/firewall must permit only the intended client.
- The client uses the host's current LAN IP/hostname, port, and `/v1` API path.
- The address may change by DHCP; use router reservation or approved local name discovery rather than hard-coding an old IP.
- Last known successful proof: Kali VM reached the phone's Qwen2 `/v1/models` endpoint over the same router. The exact IP is redacted in this public-share handoff.

## 30.2 Phone hotspot

- Turn on the hotspot on the phone intended as the network host.
- Connect the laptop to the hotspot Wi-Fi.
- Start the model server on the phone with a LAN-reachable bind address only when the network is trusted and the endpoint has authentication/firewall controls.
- Discover the current phone/hotspot-side IP and route from the laptop.
- Test `/v1/models` before attempting a chat request.
- With VirtualBox, confirm NAT/bridged/host-only routing. A Windows host connected to a phone hotspot does not guarantee a NAT guest can reach every LAN peer.

## 30.3 Laptop hotspot

- Laptop creates a Wi-Fi hotspot.
- Phone joins it.
- Phone or other client uses the laptop's hotspot-side address and gateway port.
- Windows firewall profile and adapter routes must be checked. Do not assume the hotspot address is stable.

## 30.4 Ethernet / direct cable

- Both devices can connect to the same router/switch by Ethernet, or a supported direct cable with a valid shared subnet.
- A cable alone does not automatically create IP connectivity. Both ends need compatible interfaces and routes.
- Prefer router/switch LAN if available; configure direct-link IPs only when necessary and record them in the user's local device registry.

## 30.5 USB tethering vs ADB port forwarding

These are different modes:

- **USB tethering:** shares the phone's internet connection with the laptop. It is useful for giving the PC internet access.
- **ADB port forwarding:** maps a local TCP port on the PC to a service port on the phone. It is useful for reaching a phone-hosted local model API directly through USB debugging.
- `adb forward tcp:8081 tcp:8080` was the recorded example for a laptop/Kali local port `8081` to phone port `8080`. Verify `adb devices` first and only authorize the user's own computer.
- If reverse direction is required, study `adb reverse` and test with explicit port mapping. Do not confuse it with USB tethering.

## 30.6 Remote access from outside the home network

- Prefer a private mesh network such as Tailscale or a properly configured WireGuard tunnel.
- Every device must be enrolled and approved; ACLs should restrict access to the Lily gateway.
- Remote connectivity does not start the inference server; the destination model process still needs to be running.
- Use app-level authentication as well as private networking.
- Do not router-port-forward raw llama.cpp server ports. The recorded phone server used `--host 0.0.0.0` and no API key; that is suitable only as a historical local test on a trusted network, not as a secure public service.

## 30.7 LilyVPN-Sovereign status

A separate self-hosted SoftEther experiment was recorded:

- Project folder: `LilyVPN-Sovereign`.
- Python script: `LilyVPN_Sovereign.py`.
- SoftEther client: v4.44 build 9807.
- Recorded server listener: `0.0.0.0:443`.
- Recorded local client endpoint: `127.0.0.1:443`.
- Hub label: `LILY`; a local service account was configured; its identifier is intentionally omitted.

No password, private key, or certificate is recorded in this file. The VPN experiment is separate from the Lily gateway and was intentionally deprioritized until Lily's core is stable. Its current service state, certificates, authentication, firewall, and remote exposure have not been re-audited. Do not use it as an assumed secure transport until reviewed.

---

# 31. Server operation quick reference

These are last-recorded commands for the Termux models. They do not prove that the servers are still running. Check current processes before restarting or stopping anything.

## 31.1 Inspect current Termux state

```bash
pgrep -af llama-server
ss -ltn 2>/dev/null | grep -E ':8080|:8081|:8082'
free -h
```

Check the model endpoint from Termux:

```bash
curl -s http://127.0.0.1:8080/v1/models
curl -s http://127.0.0.1:8081/v1/models
curl -s http://127.0.0.1:8082/v1/models
```

A failed response on a port does not prove a model file is broken. First check whether the server process is running, its bind address, and logs.

## 31.2 Qwen2 0.5B baseline on port 8080

The last-recorded command was:

```bash
termux-wake-lock
cd ~/llama.cpp
./build/bin/llama-server \
  -m ~/qwen2-0_5b-instruct-q4_k_m.gguf \
  --alias qwen-local \
  --host 0.0.0.0 \
  --port 8080 \
  -c 2048 \
  -t 4 \
  -tb 4
```

Recorded use: baseline and rollback model; about 21 tokens/second in one short test. Keep its model file and configuration intact.

## 31.3 Verified Qwen3 1.7B on port 8081

Model file:

`/storage/emulated/0/Download/Qwen3-1.7B-Q4_K_M.verified.gguf`

Recorded file size: `1,282,439,264` bytes. Recorded SHA-256: `d2387ca2dbfee2ffabce7120d3770dadca0b293052bc2f0e138fdc940d9bc7b5`.

Last-recorded launch command:

```bash
cd ~/llama.cpp
./build/bin/llama-server \
  -m "/storage/emulated/0/Download/Qwen3-1.7B-Q4_K_M.verified.gguf" \
  --alias qwen3-local \
  --host 0.0.0.0 \
  --port 8081 \
  -c 2048 \
  -t 4 \
  -tb 4 \
  --reasoning off
```

The SHA-256 is the user's reported result for the verified local file. Re-run `sha256sum` if file identity needs to be proven on the current device.

## 31.4 Existing Qwen2.5 Instruct on port 8082

File:

`/storage/emulated/0/Download/PC/LilyModels/qwen2.5-1.5b-instruct-q4_k_m.gguf`

The file loaded successfully in `llama-server`. Although its filename says `1.5b`, the local server reported approximately `1,777,088,000` parameters and a GGUF size label of `1.8B`. It ran at around 8.3 to 9 tokens/second in short tests.

Last-recorded launch command:

```bash
cd ~/llama.cpp
./build/bin/llama-server \
  -m "/storage/emulated/0/Download/PC/LilyModels/qwen2.5-1.5b-instruct-q4_k_m.gguf" \
  --alias qwen25-local \
  --host 127.0.0.1 \
  --port 8082 \
  -c 2048 \
  -t 4 \
  -tb 4 \
  --reasoning off
```

It was intentionally bound to loopback (`127.0.0.1`) in the last recorded run, unlike the two other model servers.

## 31.5 Test each server

```bash
curl -s http://127.0.0.1:8080/v1/models
curl -s http://127.0.0.1:8081/v1/models
curl -s http://127.0.0.1:8082/v1/models
```

The expected response is JSON containing the model alias (for example `qwen-local`, `qwen3-local`, or `qwen25-local`). For a chat test, use a small prompt and a conservative `max_tokens`; confirm `finish_reason` is not `length` before calling the response complete.

## 31.6 Stop one model safely

1. Run `pgrep -af llama-server`.
2. Identify the exact PID and command line/model path.
3. Stop only the intended PID with `kill -INT PID`.
4. Re-run `pgrep -af llama-server` and verify the other servers remain running.

Do not `killall llama-server` if the other local models must remain available.

## 31.7 Security configuration for future operation

- Prefer `--host 127.0.0.1` for phone-local testing.
- Only bind to `0.0.0.0` for an explicitly trusted LAN test with firewall/access rules.
- Never expose the raw model server port publicly.
- The future authenticated Lily gateway should accept client connections and call local model processes over loopback.
- Add a server API key or gateway authentication, request-size limits, timeouts, and rate limiting before multi-device use beyond the trusted local test.

---

# 32. Preferences and collaboration protocol

These are technical collaboration preferences relevant to the project, not private biography.

- The user is a programmer who is still learning English and prefers simple, precise, step-by-step explanations.
- Explain jargon in plain language. A short Persian explanation alongside English technical terms may help when requested.
- Give exact commands, say which terminal they belong in, and show expected output or what to paste back.
- Do not ask for details already present in this dossier unless a current-state check is genuinely required.
- The user values continuity across chat sessions and wants the next assistant to preserve project decisions rather than start from zero.
- Avoid harsh or dismissive wording. Be candid when something is unknown or when an earlier instruction was wrong.
- Before changing source, create a backup/test copy and identify an exact file/function anchor.
- Prefer a small patch to a rewrite.
- The user likes designing, programming, and building practical systems.
- Project visual palette preference recorded: purple primary, black/charcoal secondary, turquoise/teal/cyan accents.
- A display name was hard-coded in some early Lily prompts. The receiving assistant should read the current display-name setting from the local configuration, not reproduce a historical identifier from this handoff.

---

# 33. Project rules that must not be lost

1. Lily stays local-first. The local model is the offline fallback and should remain useful without cloud keys.
2. Model engines are replaceable. Do not make every feature Qwen-specific.
3. The four named agents share controlled services; they are not automatically four different model processes.
4. Gemini was deliberately held in the recorded build. Do not switch it on casually.
5. Provider mock tests are not live API tests.
6. The 310-pass focused build report is not proof of Windows 7 runtime compatibility.
7. The physical Win7 laptop has not been proven to run the later Contract 1.1 integration build.
8. Android ASR work is paused. Do not resume without an explicit request.
9. Existing Qwen2 phone server is the rollback baseline. Do not overwrite or delete it.
10. Qwen3 verified model and Qwen2.5 model are separate files. Do not merge filenames or hashes.
11. A text-only model cannot understand webcam frames without a supported vision model/runtime.
12. Built-in webcam and USB/external webcam support must be explicit, visible, and user-controlled.
13. Camera and microphone are off by default. Display an active indicator and an immediate stop control.
14. A photo or frame must not be uploaded to a cloud VLM without a clear per-request approval.
15. Fish Audio is a possible online TTS path after current service/API terms and guardian requirements are checked.
16. ElevenLabs remains disabled for this user's own use while under 18 and EEA terms prohibit under-18 service use; provider written approval would be required for any under-18-directed product exception.
17. Never include API keys, passwords, personal memory, or secrets in code, logs, Markdown handoffs, or public repositories.
18. Remote access uses a private, authenticated route. Never publish unauthenticated llama.cpp ports.
19. The mainline targets supported Linux/macOS/current Windows; Windows 7 is a separate compatibility profile.
20. The user must approve destructive or external side effects. An AI model's generated plan is not consent.
21. Do not invent original Phase 7 text; the archived project description does not include it.
22. Do not claim Lily is literally alive or conscious. The real goal is a reliable, persistent, multimodal software assistant with a distinct persona and user-controlled continuity.

---

# 34. Unknowns and open questions for future verification

A receiving assistant should maintain this list and close each item only with direct evidence:

- [ ] Exact original start date of NIGHTFALL/Lily and any earlier phases before the retained October 2026 records.
- [ ] Full original seven-phase NIGHTFALL document and the missing Phase 7 wording.
- [ ] Which current local folder/ZIP is the canonical Lily source tree.
- [ ] Whether the Dropbox archive link still points to the newest source and whether its permissions remain unchanged.
- [ ] Whether the 2026 Contract 1.1 integration ZIP is present on E: and whether it is the user's current working copy.
- [ ] Exact current Windows 7 laptop CPU/RAM/GPU/drive free space and current installed Python/pip versions.
- [ ] Exact specifications and current status of the historical Redmi Note 9.
- [ ] Current running process state for ports 8080/8081/8082.
- [ ] Whether any of the three Termux model servers have since been stopped or reconfigured.
- [ ] Current SHA-256 of all model files when needed.
- [ ] Exact version of the Termux `llama.cpp` build; recorded `1.1.1-dev` build 13292/commit `e0c489147` was from a previous test.
- [ ] Actual Windows DPAPI storage behavior and Linux/macOS keychain integration.
- [ ] One permitted live provider request, only after terms/eligibility/guardian and billing review.
- [ ] Current six STT language list and which models are actually downloaded.
- [ ] Current Vosk model availability in the live Lily installation.
- [ ] Actual Win7 SAPI, microphone, PTT, wake-word, PyQt UI and camera behavior.
- [ ] Whether the built-in laptop webcam and any USB/external camera can be enumerated on the target OS.
- [ ] Model/license rights for every model, TTS voice, image asset, and third-party dependency before public release.
- [ ] Exact mainline supported Python versions, pinned dependencies, and CI matrix.
- [ ] Current implementation status of file preview/write, document generation, research citations, monitor subscriptions, and task review UI.
- [ ] Whether LilyVPN-Sovereign is still installed or running; do not infer from the archived script/config.

---

# 35. Universal prompt for a new chatbot

Copy the prompt below when starting a new session with another assistant. Attach this entire Markdown dossier as context.

```text
You are joining an existing long-term project called NIGHTFALL / Lily.
Read the attached NIGHTFALL_Lily_Universal_Handoff_Dossier.md completely before responding.

NIGHTFALL is the larger modular, local-first technical platform. TopAgent-NightFall is its central coordinator; Lily is one of its four configurable agents and the established user-facing assistant identity. The user is building a persistent, multimodal, controllable assistant with local models, optional cloud providers, memory, agents, file tools, system monitoring, research, voice, vision, webcams, and secure networking across a Windows laptop, two Android phones, Linux VMs, and future Linux/macOS computers.

The dossier is the best consolidated record currently available, but not complete source code and not live access to the user's devices. Never claim you can inspect the laptop, either phone, files, cameras, microphones, network or accounts unless an actual connected tool or user-provided report proves it. If current hardware/source status is needed, request a redacted inventory report or inspect an authorized source archive.

Important current known environment:
- Main laptop: HP Laptop 15-bs0xx, Windows 7 Ultimate 64-bit SP1, Intel Core i5-7200U class, at least 8 GB RAM, Intel HD 620 + AMD R7 M340, Python 3.8.10 in the legacy Lily profile.
- Current phone: Redmi 15 4G, model 25062RN2DA, Android 15, Snapdragon 685, 8 GB RAM variant, Termux + llama.cpp.
- Historical/secondary phone: Redmi Note 9. Other exact specifications are unknown.
- VMs: Kali Linux 2026.2 (2 vCPU/3 GB RAM last recorded), Ubuntu 24.04, and an incomplete Arch VM.
- E: is the preferred working drive; D: is reserved for a family member.

Known Termux models/ports from the last recorded checkpoint:
- Qwen2 0.5B Q4_K_M, port 8080, fast baseline/rollback.
- Verified Qwen3 1.7B Q4_K_M, port 8081, SHA-256 d2387ca2dbfee2ffabce7120d3770dadca0b293052bc2f0e138fdc940d9bc7b5.
- Qwen2.5 Instruct GGUF, port 8082, last bound to localhost; file name says 1.5B but the server reported about 1.777B parameters.
These are historical launch settings, not proof that the servers are running now. Check processes and model paths first.

Offline speech recognition on Android/Termux is explicitly paused. whisper.cpp built and transcribed a recording, but speed/accuracy were not adequately validated. Do not restart ASR experiments unless the user asks. Windows TTS has historical pyttsx3/SAPI success logs; Vosk/offline ASR and physical mic/wake behavior need actual laptop testing.

The backend report records four agents (Lily, Ultron, Shadow, Jarvis), shared memory, task service, local GGUF model manager, TTS/wake dispatchers, and a local/API provider router. OpenAI and Anthropic adapters were recorded as implemented but not live-tested; Gemini was deliberately held. The focused integration report recorded 310 passed and 25 skipped in Linux with Python 3.11/3.13, not on Windows 7. Real Win7/Python3.8, real DPAPI, live cloud calls, real PyQt GUI, microphone and Vosk were not verified in that report.

Project direction:
1. Audit current source and source-of-truth folder/archive.
2. Preserve backups and working models.
3. Verify model manager and common local API.
4. Finish network access safely (LAN, hotspot, USB/ADB, then private remote network).
5. Audit provider router and secret store; one live cloud test only after provider terms/account/age/guardian/region/billing review.
6. Build safe file workspace and file/document creation.
7. Add VLM support for user-selected photos, then built-in and USB webcams with visible active state and stop control.
8. Keep cloud TTS opt-in. Fish Audio needs current API and age/guardian terms review; ElevenLabs EEA terms prohibit use by people under 18 and it remains disabled for this user.
9. Keep Android ASR paused until explicitly reopened.
10. Build modern Linux/macOS/current-Windows mainline, with a separate Win7/Python3.8 compatibility track; Android native client later.

The phrase “make Lily real/alive” is the user's aspiration for a tangible, persistent, voice/UI-enabled software assistant. Do not claim that Lily is literally conscious, alive, human, or has human/romantic feelings.

Working rules:
- Inspect before editing. Do not blindly rewrite.
- Use a separate test copy or branch; never overwrite the live project.
- Reuse existing modules and tests; don't invent files/functions that are not in the supplied source.
- Give exact, step-by-step commands and expected results.
- Label each statement verified, reported, inferred, planned, or unknown.
- Do not claim tests passed unless you ran them.
- Never request or expose passwords, API keys, tokens, private keys, full memory.json, browser profiles, or personal documents.
- Ask permission before file overwrites/deletions, shell execution, system/network changes, camera/microphone activation, or sending data to a cloud provider.
- Cybersecurity work stays in the user's own systems and isolated authorized labs.
- Keep Lily local-first and user-controlled.

First task: summarize the known state from the dossier, identify the single most important unresolved source-of-truth issue, and request only the minimum current evidence needed to continue. Do not start editing files until the real source tree has been inspected.
```

---

# 36. Final continuity statement

This handoff exists so a new assistant does not treat NIGHTFALL/Lily as a blank-slate project. The project has multiple months of retained prototype iterations, source archives, model tests, a legacy Windows application, an integrated multi-agent backend report, a phone-side inference environment, and deliberate safety/compatibility choices. A new assistant should carry those facts forward, verify them against the current source, and extend the system carefully.

The project should become more capable without becoming less understandable or less controllable. Lily should feel consistent because the software preserves identity, context, memory, and interaction design, not because the system pretends to be a living person. NIGHTFALL should be powerful as a learning and creation environment while remaining lawful, private by default, transparent, and approval-driven.

**One map. One maintained record. Multiple assistants may help, but the user's source tree and explicit decisions remain the authority.**

Version 4.0 establishes NIGHTFALL as the ecosystem identity and TopAgent-NightFall as coordinator, adds separate technical records for Lily, Ultron, Shadow, and Jarvis, and documents which individual persona details still require source verification.



---

# 37. Private personal working profile supplied for continuity

This section records only non-sensitive information that can improve technical collaboration and product personalization. It is included because the user explicitly requested a richer private handoff. It is not a psychological assessment, a public biography, or permission to collect additional personal data.

## 37.1 Basic interaction context

- Preferred display name in the assistant's configured profile: the configured display name.
- The user is under 18. Do not assume adult eligibility for services, contracts, payments, voice cloning, or API accounts. Exact date of birth is not included.
- The user uses both English and Persian in conversations. They are actively learning English and sometimes ask for Persian explanations alongside English examples.
- They are a programmer/technical learner and want the assistant to behave like a patient technical collaborator: simple explanations first, detailed depth when needed, precise commands, expected output, and a clear recovery route.
- The user enjoys coding, programming, designing interfaces, and building practical things. They are interested in cybersecurity learning, Linux, networking, AI, automation, and reverse engineering in authorized environments.
- The user has prepared educational material about computers, Python, AI, C/C++, HTML, CSS, and JavaScript, and has helped teach or explain computing topics to other students. This is a useful reason to keep Lily's explanations beginner-friendly and to support a future educational/explainer mode.

## 37.2 Learning and collaboration preferences

These are practical collaboration preferences, not rigid personality assumptions:

1. Explain a new technical idea in plain language before introducing specialist terms.
2. Prefer numbered steps when a task involves commands or file changes.
3. Give exact command blocks that can be copied without guessing paths or flags.
4. State where a command should run: Windows Command Prompt, PowerShell, Kali terminal, Ubuntu terminal, or Termux.
5. Show the expected output and what to do if the result differs.
6. Do not repeat questions whose answers are already recorded here. Ask only for the next missing fact that actually blocks progress.
7. Do not propose speculative code patches. Inspect the exact current source and anchor a patch to an actual function/file first.
8. Create a backup or separate test copy before modifying source, configuration, model files, or memory stores.
9. Never call a feature complete merely because a mock test passes. Distinguish unit tests, integration tests, hardware acceptance, and live service calls.
10. Be candid when a previous assistant suggestion was wrong. Explain the correction without blaming the user.
11. Use a warm, natural tone and light humor where appropriate, while keeping technical work professional and truthful.
12. Use Persian plus English explanations when requested, not by default in every response.

## 37.3 Interests and optional personalization cues

The user has explicitly described these preferences in prior conversations. They are optional context and must never override the actual technical task:

| Category | Recorded preference |
|---|---|
| Self-described MBTI | INTJ; treat as the user's own label, not a diagnosis or a reliable predictor of behavior |
| Favorite game | ULTRAKILL |
| Other favorite game series | Dead Space |
| Favorite colors | Purple first; black second; turquoise/teal/cyan third |
| Favorite food | Pizza |
| Creative/technical interests | Programming, designing, building software, AI assistants, Linux, networking, cybersecurity labs, and reverse engineering education |

Use the color preference only for optional UI themes, not as a requirement for every design. A suitable existing palette is dark charcoal/black with purple as the primary accent and restrained cyan/teal status colors. The older MARK-LIV design also used strong cyan/blue accents; preserve the current GUI's existing brand unless the user asks for a redesign.

## 37.4 User hardware and software constraints that affect assistance

- Main machine is an older HP laptop with Windows 7 SP1 and limited CPU/GPU resources. Do not recommend a 10+ GB model as though it will run comfortably on it.
- The user has Linux VMs but their last recorded Kali allocation was 3 GB RAM and 2 vCPUs. Large local models will be constrained inside that VM.
- The current Redmi 15 4G is a separate, more recent Android testing target. Do not confuse it with the older Redmi Note 9.
- The user values preserving known-good states. Keep Qwen2 and other working model files untouched when testing new models.
- The user's E: drive is the preferred location for new Windows project work. D: was reserved for a family member; do not assume it is available.

## 37.5 Product-personality specification for Lily

Lily's intended software personality is friendly, patient, helpful, curious, clear, naturally expressive, and lightly playful. The early `personality.py` source explicitly listed friendly, curious, helpful, patient, and encouraging traits, with a warm/natural tone and simple explanations.

Implementation requirements:

- The product name remains **Lily**, regardless of whether the selected model is Qwen, Gemma, LFM, Llama, or another family.
- The selected underlying model should be visible in diagnostics, not used as the user-facing identity unless the user asks about it.
- Lily should keep stable identity and user-approved memory between sessions.
- Lily must make uncertainty visible and must not invent memories, system state, completed actions, or personal experiences.
- Lily can have a recognizable visual design, speaking voice, and conversational style without claiming that it is literally alive, conscious, sentient, human, or romantically attached to the user.
- “Make Lily real/alive” is the user's expressive description of the desired product experience: a tangible, persistent, voice/UI-enabled assistant with useful memory and user-approved agency. It is not a requirement to simulate consciousness.

## 37.6 What is intentionally not included

This profile intentionally does not include exact birth date, precise location, home address, family or relationship history, sensitive wellbeing/health history, raw private chats, personal photos, or contents of `memory.json`. None of those are required to build, test, or maintain NIGHTFALL/Lily. Do not add them simply because the dossier is private.

---

# 38. Project lineage: from JARVIS prototype to Lily and NIGHTFALL

This section explains the design evolution to help a new assistant understand why the codebase has multiple names and branches.

## 38.1 Early JARVIS prototype, 15 September 2026

The first preserved desktop-assistant script was a single-file Tkinter experiment. It combined hosted AI, basic memory, voice, screenshot analysis, and a small set of approved computer tools. It proved the user was already aiming for more than a chat interface: screen awareness, spoken interaction, memory, and desktop actions were part of the earliest visible prototype.

The limitations of that design motivated later changes:

- Cloud-only model calls created a network/account dependency.
- Sending screenshots to an API created a privacy/data-transfer concern.
- Single-file architecture mixed UI, memory, voice, tool routing, and provider calls.
- Memory error handling needed stronger persistence and corruption recovery.
- Computer actions needed a more formal approval system and audit trail.
- The architecture needed a local inference route and a portable provider abstraction.

## 38.2 Early local Lily prototype, 25 September 2026

The first retained `Lily.py` script switched the core inference path to local llama.cpp and a Qwen2 0.5B Instruct GGUF. It split memory, personality, intent, and conversation context into separate Python files. It also included deterministic responses for Lily's identity and the user's configured name.

This change established two enduring design decisions:

1. Lily is the product identity; Qwen is a replaceable implementation detail.
2. Important memory and identity behavior should be controlled by deterministic application code, not left entirely to a small language model.

## 38.3 Lily-MARK-LIV consolidation, October 2026

The later application combined Lily's local conversational runtime and memory with the MARK-LIV-inspired HUD, deterministic tools, actions/plugins, audio, diagnostics, and optional wake-word path. The merged README was reported to expose 23 deterministic Lily tools, 16 MARK-LIV actions, and one active example plugin in the relevant snapshot.

The engineering focus shifted from proving a prototype to stabilizing a real application: Python 3.8, Windows 7 compatibility, test isolation, plugin failure handling, model process safety, user memory, and maintainable modules.

## 38.4 NIGHTFALL backend and multi-agent expansion, 31 October onward

The provisional NIGHTFALL backend report described a larger service layer: four agents, model registry, inference queue, provider router, secret store, shared memory, archives, tasks, TTS/wake dispatchers, personality/affect, event bus, and a GUI adapter. Later Contract 1.1 integration reports recorded stronger integration and regression test counts, while also documenting untested Windows hardware and live API behavior.

NIGHTFALL therefore became the platform around Lily: model/runtime services, device connectivity, research, authorized labs, monitoring, and user-controlled actions.

## 38.5 Android/Termux extension

The Redmi 15 4G became a separate local inference host using Termux and llama.cpp. The phone demonstrated that a model server can expose an OpenAI-compatible API for Kali on a shared Wi-Fi network. New models were tested on separate ports so the old model could remain as a fallback. This work should remain independent of the Windows 7 runtime until the common API contract is stabilized.

---

# 39. Additional device and environment notes

This section gathers details that were scattered across earlier troubleshooting conversations. Values are historical; refresh before troubleshooting.

## 39.1 Laptop networking and hardware-driver history

| Component | Historical note | Use in future troubleshooting |
|---|---|---|
| Wi-Fi | Intel Dual Band Wireless-AC 3168; driver version `19.10.21.1` after an earlier `19.10.5.3` | Confirm driver version and link state before diagnosing Wi-Fi throughput |
| Ethernet | Realtek PCIe GBE; driver `7.154.1014.2022` | A driver update was reported to improve throughput in one test; recheck current link speed before repeating changes |
| Router | D-Link DSL-2740U; firmware/interface record `ME_1.03` | Historical home-router reference only; do not assume it is still the active router |
| VirtualBox networking | A host-only network was created for VM communication | Use the current VirtualBox adapter settings, not remembered IP values |
| Tethering | Redmi Note 9 was used in older phone-to-laptop network testing; the Redmi 15 is the current Termux model host | Confirm which phone is connected before issuing ADB or tethering commands |

One historical network test had 2–13 ms router ping with occasional spikes, while external `1.1.1.1` ping was much slower and had packet loss. This is only an old diagnostic snapshot, not evidence of current network quality.

Exact SSIDs, private IP addresses, MAC addresses, ISP account details, and Windows profile paths are intentionally excluded. Ask for a freshly generated, redacted diagnostic report when those values matter.

## 39.2 Linux environments

- **Kali:** the main VM for authorized cybersecurity labs, networking exercises, and testing phone-hosted local APIs. Keep VM RAM/CPU limitations in mind.
- **Ubuntu 24.04:** a previously working VM intended as a general Linux development target.
- **Arch Linux:** downloaded ISO and incomplete VM setup; boot/account state not confirmed. Do not assume it is ready.
- **VirtualBox:** version 6.1.26 was previously recorded. Check current version before relying on VM instructions.

## 39.3 Current Android identity and Termux facts

The current phone model was identified by a user-run `phone_info.py` report as Xiaomi/Redmi model `25062RN2DA`, device codename `creek`, product `missi`, Android 15, SDK 35. This is the Redmi 15 4G and must not be called a Redmi Note 9.

The historical second phone is Redmi Note 9. The available notes do not confirm its current Android release, exact model code, RAM, or whether it is still in regular use.

---

# 40. Additional project rules and collaboration details

## 40.1 The actual source tree always outranks this proposal

The dossier lists files from several distinct snapshots and branches. A name appearing in the document does not establish that it exists in the current folder. A receiving assistant must:

1. Ask which exact folder/archive is current if there are multiple candidate copies.
2. Inspect the real tree and version marker.
3. Generate a file manifest and compare it with the archived report.
4. Identify files that are duplicates, backups, generated artifacts, or original upstream sources.
5. Preserve original sources and backups.
6. Make changes only in a staging copy or branch.
7. Report exact changed paths and commands for test/rollback.

## 40.2 How to handle the personal profile

- Use the profile only to make explanations and UI choices more usable.
- Do not use the MBTI label to predict technical ability, feelings, or decisions.
- Do not automatically place personal preferences into Lily's permanent memory. The user must choose what Lily stores.
- Do not convert a project handoff into a complete personal dossier. Keep unrelated information out.
- If an assistant platform supports a temporary project workspace, keep the document there rather than publishing it to a public repository.

## 40.3 How another chatbot can actually help inspect the devices

A chatbot that receives this Markdown needs one of these controlled routes:

- The user attaches a sanitized source ZIP or selected files.
- The user runs the read-only inventory commands in Section 28 and shares the redacted outputs.
- The user connects an approved file/device connector.
- A future Lily local companion exposes a narrow authenticated diagnostics API with explicit consent and read-only scopes.

It must not ask the user to upload the entire home folder, browser profile, private memory, personal documents, or raw device bug report. The future diagnostics service should have scoped commands such as `get_os_info`, `get_cpu_info`, `get_memory_summary`, `list_project_files`, `get_model_status`, and `get_service_health`, with each request logged and user-visible.

## 40.4 The right way to make “one map” truly useful

The Markdown should be maintained as an index, not as a replacement for live code. The eventual NIGHTFALL project should generate an automatically refreshed `PROJECT_SNAPSHOT.md` and `PROJECT_MANIFEST.json` from the real source tree. Those reports should contain:

- Git commit/branch and timestamp.
- OS, Python version, runtime versions, and non-sensitive hardware summary.
- Project directory tree with file size and modified-time metadata.
- Entry points, packages, dependencies, and test discovery summary.
- Model names, model file paths relative to the project, checksums, quantization, runtime, capabilities, and license.
- Local server names, bind scope, ports, and health status, but never access tokens.
- Provider adapter status, with credentials reported only as `configured`/`not configured`, never displayed.
- Camera/audio device names only when the user explicitly requests a scan; never record sample audio/video.
- Last test result and platform on which that result was obtained.
- Explicit unresolved items and rollback location.

The snapshot generator should exclude personal memory contents, secrets, browser profiles, personal downloads, model weights, raw screenshots, private IP/MAC addresses, serial numbers, and unrelated documents unless the user selects them explicitly.

---

# 41. Expanded universal handoff instructions for another AI

Use this as the receiving assistant's first instruction after attaching the complete dossier:

```text
You are joining the existing NIGHTFALL / Lily project. This is not a blank-slate project and you must not begin by proposing a rewrite.

Read the attached TopAgent-NightFall PRIVATE Universal Project Handoff Dossier completely. It contains the current plan, early JARVIS and Lily prototype lineage, machine/device notes, recorded project tree, backend implementation reports, model benchmarks, voice checkpoints, network layout, user-approved non-sensitive working preferences, and the known unknowns.

Treat every statement as one of: VERIFIED BY A SOURCE, USER-REPORTED, HISTORICAL, PARTLY TESTED, PLANNED, INFERRED, or UNKNOWN. The dossier is not live device access. Do not claim to have inspected a machine unless a user-provided diagnostic or authorized tool result actually proves it.

USER CONTEXT:
- The user has a preferred display name configured locally. Use the current setting only when the user asks for it; the portable handoff does not reproduce it.
- The user is under 18. Respect provider eligibility, contracts, privacy, and guardian-consent requirements. Do not propose workarounds for age or location requirements.
- The user is learning programming and English. Explain unfamiliar things simply, give exact OS-specific commands, expected output, and recovery steps. Persian explanations may be useful when requested.
- The user likes practical coding/design work, clear evidence, careful backups, and a warm but accurate collaboration style.
- Use the personal profile only where relevant. Do not infer sensitive traits or add personal details to permanent memory without explicit user direction.

PROJECT IDENTITY:
- NIGHTFALL is the larger platform and authorized technical learning environment.
- Lily is the persistent, user-facing assistant identity. Qwen/Gemma/etc. are replaceable model engines.
- MARK-LIV is the legacy HUD/action foundation.
- LilyVPN-Sovereign is a separate, paused self-hosted networking experiment.
- “Make Lily real/alive” means create a tangible, persistent, multimodal software experience with a stable identity, GUI, user-controlled memory, voice, vision and approved actions. Never claim literal consciousness or human feelings.

CURRENT HARDWARE:
- Legacy laptop: HP Laptop 15-bs0xx, Windows 7 Ultimate SP1 64-bit, Intel Core i5-7200U class, at least 8 GB RAM, Intel HD 620 plus AMD Radeon R7 M340; E: is preferred for new work, D: is reserved for a family member.
- Current phone: Redmi 15 4G, model 25062RN2DA, Android 15, Snapdragon 685, 8 GB RAM variant.
- Historical second phone: Redmi Note 9, exact current specifications unknown.
- VMs: Kali 2026.2 (last recorded 3 GB RAM/2 vCPU), Ubuntu 24.04, incomplete Arch.

MODEL HISTORY:
- Phone Termux Qwen2 0.5B Q4_K_M, last port 8080, retained as baseline/rollback.
- Phone Termux Qwen3 1.7B Q4_K_M verified checksum `d2387ca2dbfee2ffabce7120d3770dadca0b293052bc2f0e138fdc940d9bc7b5`, last port 8081.
- Phone Termux Qwen2.5 Instruct GGUF file named qwen2.5-1.5b-instruct-q4_k_m.gguf; server reported ~1.777B parameters, last port 8082 bound to localhost.
- These are historical settings. Check the actual processes, paths, and port listeners before starting/stopping anything.

VOICE:
- Android/Termux offline ASR is paused. whisper.cpp built and transcribed a recording, but performance and real microphone accuracy were not validated enough. Do not resume unless asked.
- Windows Lily has historical pyttsx3/SAPI output success logs and Vosk/Google STT paths. Real hardware behavior needs direct testing.
- Fish Audio may be evaluated only after current terms, age/guardian eligibility, data retention and cost are reviewed. ElevenLabs remains unavailable for the user's own service use while under-18 restrictions apply.

BACKEND:
- An archived Contract 1.1 report describes four agents (Lily, Ultron, Shadow, Jarvis), per-agent provider policies, local model registry, shared memory, archives, task services, TTS/wake dispatchers, and a GUI adapter.
- OpenAI and Anthropic adapters were recorded as present but live calls were not tested. Gemini was deliberately held. Do not assume real DPAPI, Windows 7, SAPI, Vosk, live APIs or physical GUI behavior was validated.
- A focused Linux backend/integration run recorded 310 passed and 25 skipped. A broader test suite had known failures/collection errors. Keep test-scope details and do not inflate the pass count.

NEXT ENGINEERING PRIORITIES:
1. Identify the true current source folder/archive and exact branch.
2. Make a read-only manifest; compare real files to these archived reports.
3. Back up the current source, models and config. Do not expose credentials or memory content.
4. Run existing checks and establish a baseline on the current target platform.
5. Stabilize the common local model API and model manager.
6. Finish LAN/hotspot/ADB networking; then add authenticated private remote access.
7. Audit the provider router and OS-specific secret storage. Perform live requests only after eligibility and billing review.
8. Build the user-controlled file workspace, document creation, research and resource monitoring.
9. Add vision for user-selected images, then explicitly activated laptop/USB webcams with clear status and stop controls.
10. Revisit voice only when the user reopens that milestone.
11. Maintain modern Linux/macOS/current-Windows support separately from the legacy Windows 7/Python 3.8 profile; Android native app comes later.

ENGINEERING RULES:
- Inspect before editing. No blind rewrites.
- Use a separate working copy or branch. Never overwrite the known-good version.
- Reuse existing files/modules; verify a file exists before inventing a replacement name.
- Use simple, exact, OS-labelled commands and explain expected output.
- Do not claim tests passed unless run on the stated platform.
- Ask before destructive changes, system/network configuration, camera/mic activation, publication, or sending data to a cloud API.
- Keep cybersecurity activity in owned systems and isolated authorized labs.
- Keep Lily offline-capable, transparent, private by default, and approval-driven.

FIRST RESPONSE REQUIRED:
Summarize the known checkpoint in a short section. Then identify the single most important unresolved item: which current source tree is authoritative. Request only the minimum redacted evidence required to determine that. Do not ask the user to repeat facts already present and do not start editing before inspecting the real source.
```

---

# 42. Private edition completeness statement

This version adds personal working preferences and early prototype lineage, but **it is not literally every detail ever discussed or every file on the user's devices**. Its coverage is limited to material retained in the available project records, the user's supplied profile, and the technical context available during preparation. Some historical conversations, image assets, source archives, local logs, memories, and device states were not available in a form that could be safely or reliably incorporated.

A true complete history requires a deliberate, user-reviewed export of the relevant chat/project records and an inventory of the current source folders. It should not be created by indiscriminately copying the user's entire devices or private memory store. The document must be updated when a new source archive, build, model, or device configuration becomes authoritative.

**A receiving assistant should treat this document as the continuity map, the live source tree as the engineering truth, and the user's explicit approval as the authority for actions.**


---

---

## Version history

### Version 4.0 — original master dossier

**Archived metadata:** 4.0 PRIVATE EDITION; prepared 17 December 2026.

**Status:** Updated private handoff establishing NIGHTFALL as the ecosystem identity and TopAgent-NightFall as its central coordinator; expands the four-agent documentation using verified source and integration records available as of 17 December 2026.

**Change record (preserved from V4.0):**

- Renamed the dossier title to **TopAgent-NightFall — NIGHTFALL Universal Project Handoff Dossier**.
- Defined **NIGHTFALL** as the ecosystem and **TopAgent-NightFall** as the central coordinator.
- Reframed Lily as one of four configurable agents rather than the project identity.
- Added separate technical profiles for Lily, Ultron, Shadow, and Jarvis.
- Documented shared runtime, memory, inference queue, per-agent settings, archives, and rename independence.
- Explicitly marked Ultron, Shadow, and Jarvis role prompts/specialist responsibilities as unverified where source evidence was unavailable; no persona details were invented.

### Version 4.1 — four-plan comparison edition

**Archived metadata:** 4.1 PRIVATE EDITION; prepared 17 December 2026.

**Status:** Updated private handoff establishing NIGHTFALL as the ecosystem identity and TopAgent-NightFall as its central coordinator; adds the four-tier A/B/C/D model-package comparison, hardware-adjusted ratings, capability matrices, storage estimates, and model-specific caveats reviewed on 17 December 2026.

**Change record (preserved from V4.1):**

- Renamed the dossier title to **TopAgent-NightFall — NIGHTFALL Universal Project Handoff Dossier**.
- Defined **NIGHTFALL** as the ecosystem and **TopAgent-NightFall** as the central coordinator.
- Reframed Lily as one of four configurable agents rather than the project identity.
- Added separate technical profiles for Lily, Ultron, Shadow, and Jarvis.
- Documented shared runtime, memory, inference queue, per-agent settings, archives, and rename independence.
- Explicitly marked Ultron, Shadow, and Jarvis role prompts/specialist responsibilities as unverified where source evidence was unavailable; no persona details were invented.

- Added Section 5.7: four alternative model package plans (A/B/C/D), package-level model lists, storage estimates, capability coverage, weighted hardware-adjusted scorecard, text bar charts, and deployment guidance.
- Distinguished current-device practicality from theoretical capability on a suitable workstation.
- Added caveats for unitemized LTX-2 pipeline files, the 480p limit of Wan2.1 VACE 1.3B, LFM3-Omni's non-reasoning role/language limitations, and the need to verify quantized conversions and companion files.
- Recorded Plan D3 as an estimated ≈18.1 GB model bundle (≈17.6 GB of new downloads if the existing Whisper Small model is reused), not a full runtime/cache installation size.

### Version 5.0 — consolidated master edition

- Combined the full substantive content of the supplied V4.0 and V4.1 dossiers into one master document.
- Preserved the entire V4.1 body, including all 42 numbered project sections and the full Section 5.7 A/B/C/D model-plan comparison.
- Preserved the original V4.0 and V4.1 change records as separate chronological entries.
- Preserved the superseded V4.0 status wording in the version history so the metadata change is not lost.
- Added a master table of contents linking to the numbered sections and all Plan A/B/C/D comparison subsections.
- Added a consolidation/provenance note explaining source priority, historical snapshots, estimated model bundles, and completeness limits.
- Kept private-edition exclusions in place. Credentials, secrets, device identifiers, exact private network identifiers, and sensitive personal or relationship history are not added.
- No claim is made that planned features, model packages, or end-to-end integrations have been installed or validated merely because they appear in this handoff.
- Future revisions should append a new change record rather than erase earlier version history.
