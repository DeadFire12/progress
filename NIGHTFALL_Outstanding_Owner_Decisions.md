# NIGHTFALL — Outstanding Owner Decisions

These are **unresolved**. The design does not decide them. For each, this file states the question, why it matters to the interface, what the interface does until it is decided, and what flexibility is built in.

## A. Owner decisions (from the Final Owner Decision Addendum §5)

### Q1 — The tool/action classification table
- **Question.** The exact table `{action name → tier}` that the policy function enforces; owner approval of every tier; confirmation of the registered action names against the code. Needed before `tools.dispatch` condition 4.
- **Interface until decided.** Security → Capabilities shows: "No classification table has been approved. Every desktop action is unavailable." Chat shows CHAT ONLY.
- **Flexibility.** The `ClassificationTable` is data-driven (action, tier, availability, policy allow/confirm/deny, reason) and read-only. The design does not contain or assume any rows.
- **Known fixed input (decided).** Overwriting an existing file through `write_text_file` requires explicit confirmation; creating a new file does not (O1). Unknown actions do not default to reversible.

### Q2 — Audit-log retention and rotation
- **Question.** Retention period, rotation size, and whether user-profile path segments are masked. Needed before condition 7.
- **Interface until decided.** The Audit tab shows "Retention information not reported" unless the backend supplies it. No numbers, dates or masking rules appear in any UI copy.
- **Flexibility.** Retention indicator and row inspector render backend-supplied values; paths are shown exactly as the backend returns them.

### Q3 — Can an unclassified action ever be allowed with per-use confirmation?
- **Owner clarification (given for this design).** Unclassified actions remain **unavailable and non-routable** until their classification is approved. No per-use-confirmation alternative is designed.
- **Interface.** Such actions read "Unavailable — not yet classified". They cannot be selected, run, overridden or confirmed. There is no state in the design that lets them execute.
- **Still open as a formal decision:** whether the owner will ever want the looser reading. If so, it needs a separate design change; it is not pre-built.

### Q4 — Scope of pending confirmations
- **Question.** Is a pending confirmation bound to one conversation, or one global modal rule? Needed before condition 5.
- **Interface until decided.** No scope is stated. A scope caption appears only if the backend supplies one. The same pending record is displayed in the approvals inbox and inline in chat. If the backend reports a cancellation reason, it is shown as given.
- **Flexibility.** Works for either answer without layout change.

## B. Other items needing the project owner

| # | Item | Why it matters |
|---|---|---|
| B1 | **The original GUI reference image** has not been supplied | The palette is based on written direction only and has not been compared with the reference |
| B2 | Authorization to start implementation | This design does not authorize Claude C |
| B3 | Real **Windows 7 verification** (condition 10 for `tools.dispatch`; PyQt5 baseline) | No design status claim can be treated as proven until run on the target |
| B4 | Phone endpoint protection (access key, LAN-only bind, router IP reservation) | The design shows a warning only when the backend reports "no key"; fixing it is a phone/server configuration task |

## C. Questions for Claude A / Claude C (architecture, not owner)

1. Name and shape the **structured tool-confirmation carrier** (event and/or method) and result kinds for `tools.dispatch`.
2. Can the GUI answer a tool confirmation with **buttons**, or only by typing the confirmation word? (The card supports both.)
3. How are **memory proposals** exposed through the Contract (list / approve / reject; relationship to `MemoryEntry.approved`)?
4. How are **spending approvals** surfaced through the Contract (`respond_spending_approval` was named, plumbing not)?
5. How are host **verification results** (Reachable / Inference verified / Fallback verified) recorded and queried; is a safe **fallback test** feasible?
6. What does **Interrupt** cancel once P8 is done, and how is that reported?
7. What is the **start-up default** of the microphone/wake word in the mission shell?
8. How should the mission theme coexist with `ui.C` without editing `ui.py` beyond the flag and shim?
