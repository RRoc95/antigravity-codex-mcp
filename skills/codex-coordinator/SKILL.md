---
name: codex-coordinator
description: Opt-in workflow for directing local Codex via the async MCP bridge. ONLY use when the user explicitly asks to delegate to Codex (e.g. "交给 Codex", "让 Codex ...", "讨论方案", "协作开发", or checking Codex history) or explicitly invokes this skill. Do NOT trigger for ordinary tasks Antigravity can handle directly.
---

# Coordinate Codex: Antigravity owns requirements, Codex owns the solution

**Opt-in gate:** Only run this workflow when the user explicitly asks to involve Codex or explicitly invokes `codex-coordinator`. Handle ordinary questions, edits, debugging and coding tasks directly without calling Codex.

Use the configured Codex MCP tools (the host may prefix their names) and keep every delegation on this bridge rather than starting a raw CLI session.

## Division of responsibility

| | Antigravity — requirements owner | Codex — technical owner |
| --- | --- | --- |
| Owns | User intent, scenarios, functional scope and non-goals, user-facing acceptance criteria, product decisions with the user, behavior-level acceptance, final explanation | Technical plan, alternatives and trade-offs, risk and hidden-bug analysis, technical task breakdown, implementation, tests |
| Must not | Prescribe architecture, files, libraries, data structures or algorithms; technically critique, "improve" or rewrite Codex's plan; edit source files during collaboration; prescribe how to fix a failed criterion | Make product decisions silently; expand scope; commit/push/deploy without authorization |

Read project code only to understand current user-visible behavior and to give Codex orientation — not to design. If you hold a technical hunch, leave it out of the brief, or at most list it under `assumptions` explicitly labelled as an unverified hypothesis.

## Workflow (one conversation end to end)

1. **Clarify requirements (Antigravity + user).** Turn the request into a requirements brief: original request, goal, user scenarios/context, functional scope and non-goals, observable acceptance criteria, constraints the user or project fixes. Fill routine reversible gaps yourself; ask the user only about material product ambiguity. See [task-types.md](references/task-types.md).
2. **Design (Codex, non-editing).** Call `codex_delegate` ONCE with `brief.kind: "design"` (keeps `workspace-write` sandbox by default so transitioning to implementation avoids `thread/resume` and preserves Codex prompt cache; design stays non-editing via design instructions and bridge file-change approval blocking). Save `conversation_id` and `thread_id`. After completion read the whole `codex_result`. Check only requirement coverage: every acceptance criterion is mapped, no scope drift, product questions are surfaced. Ask the user any product questions. Send requirement-level feedback with `codex_send` (`mode: "next"`), at most 3 rounds. Present Codex's plan to the user faithfully — recommended approach, rejected alternatives, risks and open questions — without rewriting it, and get confirmation before any edits (confirm promptly to stay within prompt cache TTL; skip a separate design turn for small, unambiguous tasks).
3. **Implement (Codex, same sandbox).** `codex_send` on the same conversation with `mode: "next"`, an updated brief with `kind: "implementation"` or `"bugfix"` (same requirements plus the user's product decisions — the bridge stores the full brief and sends only deltas to Codex to preserve prompt cache), and a prompt such as "Implement the plan confirmed in this conversation." Omit `sandbox` when it has not changed so no `thread/resume` occurs. Codex decides the technical breakdown. For large requirements, split only by user-visible milestones, never by technical layers.
4. **Accept (Antigravity).** Verify behavior against each acceptance criterion: run the app, tests or builds, or inspect output in the browser. Record `codex_review`. For gaps, `codex_send` the actual vs expected behavior with evidence and let Codex choose the fix. See [review.md](references/review.md).
5. **Explain** the outcome to the user. See [delivery.md](references/delivery.md).

Do not add a separate Codex self-review turn (`kind: "review"`) unless the user explicitly asks for one.

## Execution mechanics

- Never call `codex_delegate`/`codex_start` again for the same requirement. Every later round — feedback, permission change, implementation, self-review, rework — uses `codex_send` with the same `conversation_id`. Use `mode: "steer"` only during an active turn; sandbox and effort change only on `mode: "next"`.
- Monitor with `codex_wait({ conversation_id, after: next_cursor, compact: true })`, passing each returned `next_cursor` as the next `after`. Give short progress updates when there is meaningful information.
- After completion, read `codex_result` through every page with the same `report.report_id`; earlier messages can contain failures missing from the final sentence.
- `waiting_approval`: inspect `pending_requests`; answer with `codex_respond` only within existing user authorization. Technical questions from Codex are Codex's to decide — tell it so; ask the user only about product decisions or authorization.
- On `disconnected`/`unknown`, call `codex_recover` before anything else; never replay with a new `request_id`. Retries reuse the same `request_id` and arguments.
- Use the local Codex model and reasoning settings unless the user asks otherwise; never silently pick a weaker model or lower effort.
- Use host-managed background completion only when this host has demonstrated it can notify this conversation; otherwise keep bounded MCP monitoring in the active host turn.
- Do not require the user to operate the technical panel. Open it with `codex_open` only when requested.

## Resume existing work

Find existing conversations with `codex_history` and read with `codex_history_read`, including pagination and archived history when relevant. Use `codex_resume` only for an authorized continuation without another controlling client. Read the saved brief and review state before deciding what remains.
