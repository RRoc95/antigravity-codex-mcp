# Task types and requirements briefs

Antigravity writes a **requirements-only** brief. Keep it proportional; a typo fix needs a few concrete statements, not a design document. Do not fill templates with speculative requirements, and do not prescribe the technical solution — that belongs to Codex.

| Kind | Sandbox | Antigravity includes | Codex delivers |
| --- | --- | --- | --- |
| design | workspace-write (non-editing by instruction + write-approval guard; preserves prompt cache) | User goal, scenarios, functional scope and non-goals, acceptance criteria, fixed constraints | Technical plan, rejected alternatives, criterion-by-criterion coverage and verification, risks/hidden bugs with evidence, open product questions, implementation steps |
| implementation | workspace-write | Same requirements plus the user's product decisions; reference the plan confirmed in this conversation | Implemented change and verification evidence |
| bugfix | workspace-write | Symptom, expected behavior, reproduction if known; any suspected cause labelled as a hypothesis | Root cause with evidence, fix, regression checks |
| review | read-only (forced) | Only when the user explicitly asks Codex to review: what to review and the acceptance criteria | Findings with severity, evidence and impact; what was checked and found clean |
| research | read-only (forced) | Specific questions, relevant area, required evidence | Answers with inspectable sources and remaining uncertainty |

Brief fields: `kind`, `user_request`, `goal`, `context`, `scope`, `acceptance_criteria`, `constraints`, `assumptions`. Only the original request, goal, scope and criteria are mandatory. Never ask the user to supply parameter names.

Write `scope` and `acceptance_criteria` as user-visible behavior ("重新打开应用后保持仍有效的登录状态"), not technical tasks ("在 auth.ts 中缓存 token"). Put behavior that must not change into `constraints` ("主动退出后仍需重新登录；不延长登录有效期").

For "把登录弄方便一点" with no other context, first look at the existing flow to understand current behavior. Ask one focused product question only if materially different interpretations remain. If a reversible default is reasonable, state it under `assumptions` and proceed.

Do not require Git initialization, an initial commit or a clean checkout for every task. Preserve existing changes; never stage or commit unrelated files to manufacture a baseline.

Use local model/effort defaults unless the user specifies otherwise. Discover explicit selections from `codex_models`; do not substitute a weaker model or lower effort without explanation.

Phase transitions stay in the same conversation: design → implementation uses `codex_send` `mode: "next"` with an updated `implementation`/`bugfix` brief (the bridge automatically sends only changed fields and the phase transition to preserve prompt cache) without changing `sandbox` so `thread/resume` is not triggered. Only `research`/`review` use a `read-only` sandbox and require `sandbox: "workspace-write"` if promoted to edits. Do not add a self-review turn unless the user explicitly asks for one. Change permissions only within existing user authorization, and never through a running turn's steering request.
