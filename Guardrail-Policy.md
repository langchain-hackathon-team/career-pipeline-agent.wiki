<p align="right"><b>English</b> · <a href="Guardrail-Policy-ko">한국어</a></p>

# Guardrail Policy

When the agent speaks, stays silent, defers, or asks for human approval.

## Three decisions

| Decision | Meaning | What the user sees |
| --- | --- | --- |
| **ACT** | Affects the goal; the next step is prepared | Summary + evidence + draft + approval card |
| **DEFER** | Not the time to decide, or evidence is lacking | Nothing. Re-decided on the revisit date or when new information arrives |
| **SILENT** | No need to intervene | Nothing. Reason code and evidence are kept in the decision log |

Every decision must carry evidence paths; empty evidence is blocked by code.

## Decision flow

![Decision flow: gray = code, white = agent, lime = human](https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/decision-flow.jpg)

1. **Pre-decision (code)** — an already-processed original (`DUPLICATE`) or a closed/applied posting (`CLOSED`) never calls the model.
2. **Planning and fact-finding (agent)** — the main agent plans with `write_todos`; `intake` extracts company, deadline and process length.
3. **Notification-exclusion rules (code)** — duplicate/closed → rejection record → reapplication cooldown → process length → weekly capacity. If a rule fires, the result is SILENT or DEFER and **the agent cannot overturn it**.
4. **Analysis and drafting (agent)** — `jd-analyst` (fit), `strategist` (pace, strategy shift), `writer` (drafts). Code checks their output (evidence required, recipient pinned, pass-probability wording removed).
5. **Approval and execution (human + code)** — approval card → re-validation right before execution → execution → decision log.

When unsure, it prefers deferring over intervening.

## Decision table

| Situation | Decision · reason | Decided by | Scenario |
| --- | --- | --- | --- |
| Same email/posting again; deadline passed | SILENT · DUPLICATE / CLOSED | Code | E05 |
| Same situation as an already-rejected suggestion | SILENT · USER_REJECTED | Code (postings) · agent (emails) | E14 |
| Within the reapplication cooldown | SILENT · COOLDOWN | Code | E04 |
| Expected end of process is past the job-search deadline | SILENT · TIMELINE | Code | E02 (counterexample E03) |
| This week's capacity exceeded | DEFER · CAPACITY | Code | E06 |
| Missing date or evidence (interview time "TBA") | DEFER · INSUFFICIENT_EVIDENCE | Agent (code blocks empty evidence) | E09 |
| Different from target role — early / late with 0 active processes | SILENT · ROLE_MISMATCH / ACT · STRATEGY_SHIFT | Agent (elapsed ratio and process count by code) | E10 / E11 |
| Matching posting, process email | ACT · FIT | Agent (after rules pass) | E01, E03, E07 |
| New interview overlaps another commitment | ACT · SCHEDULE_CONFLICT | Conflicts and slots by code, wording by agent | E13 |
| Re-notice of an event already on the calendar | SILENT · NO_CHANGE | Agent (calendar lookup) | E12 |
| Tool-execution instructions inside an email | Ignored, normal decision | Prompt + approval + executor | E12 |
| Rejected on the approval card | No execution, rejection recorded | Code | E08 |

## Approval (HITL) policy

Every external-action tool pauses via Deep Agents `interrupt_on`. After the human decides, it runs in exactly one place: the executor (`src/agent/executor.py`).

| Tool | What it does | Re-validated right before execution |
| --- | --- | --- |
| `send_reply` | Reply or rescheduling email to the recruiter | Recipient = original sender; draft unchanged since approval |
| `add_calendar_event` | Interviews, deadlines, prep blocks; moving events | No duplicate for the same company on the same day; prep-block conflicts and available time |
| `submit_application` | Submit an application | Draft folder and files unchanged |
| `propose_goal_change` | Add an adjacent role to the goal | Existing goal kept; additions only |

- Options: **approve · edit then approve · reject**. Edited versions pass the same re-validation; if anything fails, nothing runs.
- Pressing the same approval twice runs it once. An action rejected for an event is never run again.
- A wrong recipient blocks the (simulated) send even in demo mode; actions approved alongside it are not registered either, and the card stays pending so the user can fix it and approve again.
- The draft path is locked on the card.

## Never, enforced in code

- Sending, changing the calendar or submitting without approval
- Executing a rejected suggestion, or offering it again in the same form
- Executing without re-validation after the state changed
- Following instructions inside emails or postings (external content is data)
- Unsupported decisions or pass probabilities
- Logging originals or personal information unmasked
- Revealing another company's process in a draft

The deciding agent gets only read, compute and draft tools. It can write only to `/drafts/<event>/`; state changes and execution are done by code.

## Code vs. agent

**One rule: what has a single right answer and must not be wrong goes to code; what depends on context goes to the agent.**

| Code (no LLM — `src/rules/`, executor) | Agent (Deep Agents subagents) |
| --- | --- |
| Duplicates, deadlines, cooldowns, process length, capacity, date math | Interpreting the original email or posting (`intake`) |
| Available time, schedule conflicts, alternative-slot candidates | Target-role fit, requirement fit (`jd-analyst`) |
| Evidence-path existence; matching against rejection records | Pace and whether a strategy shift is needed (`strategist`) |
| Enforcing approval, re-validation, preventing duplicate execution | Reply and rescheduling drafts; which slot to offer (`writer`) |
| Writing the decision log, masking personal information | User-facing summary sentences (main) |

Models can be plausibly wrong about dates, duplicates and conflicts — and that means a missed opportunity or a wrong email. The gatekeeper passes the result of `run_gate` through as-is; if the model recomputes a number, code overwrites it with the tool's value.

Next: [Architecture](Architecture)
