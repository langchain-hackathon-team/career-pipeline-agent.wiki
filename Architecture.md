<p align="right"><b>English</b> · <a href="Architecture-ko">한국어</a></p>

# Architecture

## Overview

```
inbox event → pre-decision (code) → gatekeeper (exclusion rules) → jd-analyst / strategist → writer (drafts)
           → external-action tools (interrupt_on approval) → executor re-validation → final Decision
```

- **Main agent** — `src/agent/build.py` (`build_agent`) assembles a Deep Agent with filesystem, subagents, skills, memory, `write_todos` planning, `interrupt_on` approvals and structured output `Decision`. Its instructions live in `workspace/AGENTS.md`, loaded as memory on every run.
- **Sessions** — `src/agent/session.py` (`start_event`, `resume_event`) handles pending approvals, resume and the decision log.
- **Executor** — `src/agent/executor.py` re-validates and runs approved actions. It is the only place external actions happen.
- **Replay** — `src/agent/replay.py` (`handle_event`, `replay_inbox`): pre-block identical originals → run the session → apply the approval decision → clean up (archive, execution record). A failed event is left as DEFER and retried the next day.
- **Rules** — `src/rules/` computes single-answer decisions without an LLM. `checks.py` (`check_duplicate`, `check_cooldown`, `check_timeline`, `check_capacity`) returns `GateResult`; `pace.py` (`compute_pace`) back-calculates the weekly pace from the goal.

## Workspace = the agent's filesystem

The Deep Agent sees `workspace/` as `/` through `FilesystemBackend(root_dir=workspace, virtual_mode=True)`.

| Path | Contents |
| --- | --- |
| `/inbox/` | Incoming emails and postings (`<id>.md`) |
| `/my/` | Goal, preferences, résumé, essays, rejection record |
| `/companies/<slug>/` | Company profile, jobs, applications |
| `/calendar/` | Weekly calendar files |
| `/drafts/<event-id>/` | **The only place the agent may write** |
| `logs/` | `decisions.jsonl`, `seen.jsonl`, `runs/<id>.md`, pending approvals |
| `outbox/` | Simulated execution (`actions.jsonl`) |

State changes (moving to company folders, `seen.jsonl`, `rejections.md`, `outbox/`) are done by replay code or approved tools only. The format spec is [`docs/workspace-spec.md`](https://github.com/langchain-hackathon-team/career-pipeline-agent/blob/main/docs/workspace-spec.md); schemas are in `src/wsformat/schema.py` (pydantic, unknown fields are errors).

## How Deep Agents features are used

| Harness feature | Usage |
| --- | --- |
| **Planning** `write_todos` | Writes "fact-finding → exclusion rules → fit and pace → drafts and suggestions → decision" before any other tool, and updates it each step |
| **Subagents** `task` | The main agent never reads the original email itself; it delegates to 5 subagents so instructions inside an email can't leak into the main decision |
| **Filesystem** | Drafts go to `/drafts/<id>/`, decisions to `logs/decisions.jsonl`, execution records to `logs/runs/<id>.md`; the next event reads them back as memory |
| **Approval** `interrupt_on` | Pauses on a card ("Add the 12/24 deadline to your calendar?"); runs after re-validation if approved, only records if rejected |
| **Structured output** | Ends with a `Decision` (decision + reason code + evidence paths) |

## Subagents — E01 walkthrough

A new entry-level backend posting, processed with a real model ([run record](https://github.com/langchain-hackathon-team/career-pipeline-agent/tree/main/docs/run-records/E01)).

| # | Subagent | Role | Result (E01) |
| --- | --- | --- | --- |
| 1 | `intake` | Extracts facts only from the original | Deadline 12/24, process ~3 weeks |
| 2 | `gatekeeper` | Runs exclusion rules via `run_gate`: duplicate, deadline, rejections, cooldown, weekly capacity | All passed, 1/3 this week |
| 3 | `jd-analyst` | Compares requirements against the résumé | Fit 91, gaps: MySQL tuning, AWS |
| 4 | `strategist` | Target role, remaining time and weekly pace; cites shared skills when proposing role expansion | Same as target role |
| 5 | `writer` | Drafts using only facts from résumé and essays | `cover.md`, `resume-focus.md` |

If the gatekeeper blocks, steps 3–5 are never called. The order is enforced in code (`PipelineGuard`). Final decision: `ACT · FIT`, with evidence `/inbox/e01.md`, `/my/goal.md`, `/my/resume.md`, `/calendar/2026-W51.md`.

![The "What the agent did" panel](https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/agent-activity.jpg)

### Read boundaries

- `PipelineGuard` — no delegation after a block; no repeating rejected suggestions.
- `ScopeGuard` — subagents read only the current event's original and that company's folder. (The strategist was first blocked from `/inbox/` entirely, which broke role-expansion evidence; narrowing it to the current event fixed S3 from 6/14 to 13/14.)
- Tool filtering — unused file tools are removed from the main agent and subagents (gatekeeper has none; writer keeps write/edit).
- Call limits — 25 model calls per event for main, 12 per delegation for subagents.

## Personalization comes from files, not prompts

| Scenario | Same posting (process ~8 weeks, expected end 2027-03-15) | Decision |
| --- | --- | --- |
| E02 | Job-search deadline 2027-02-28 | SILENT · TIMELINE |
| E03 | Deadline extended to 2027-05-31 | ACT · FIT + deadline event approval |

Changing only `my/goal.md`, `my/preferences.md` or the résumé changes the outcome without rebuilding the agent. Rejections are stored in `my/rejections.md`; code attaches only the rows related to the event to the first message.

## Code layout

```
src/
├─ common/    shared paths, frontmatter, types (imports no other src module)
├─ agent/     assembly and execution: build, session, executor, replay, prompts, tools, profile_builder
├─ rules/     deterministic decision logic (no LLM / deepagents imports); Decision, GateResult schemas
├─ ingest/    résumé extraction (pdf/docx/hwp/hwpx), PII masking, md rendering
└─ wsformat/  workspace file schemas, loaders, checks
workspace/    fictional data the agent reads and writes
data/         fictional résumé originals and answer keys
tests/        unit tests; scenarios/ E01–E14
eval/         user-perspective evaluation S1–S5
app/          Streamlit timeline and approval UI
plans/        per-task design records (options → verify → decide → result)
docs/         specs, design docs, run records
```

Dependency direction: `agent → rules · ingest · wsformat → common`. All system prompts and tool descriptions live in `src/agent/prompts.py`.

## Implementation scope

| Area | Used as-is | Built by the team |
| --- | --- | --- |
| Agent framework | Deep Agents `create_deep_agent`, filesystem backend, subagents, skills, memory, `write_todos`, `interrupt_on` | Main instructions and assembly, 5 subagents and prompts |
| Execution and memory | LangGraph checkpointer | Sessions, replay, pre-decision, decision log, execution records, checkpoint cleanup |
| Decision rules | — | Exclusion rules, pace, schedule-conflict and alternative-slot checks |
| Safeguards | `interrupt_on`, `FilesystemPermission` | PipelineGuard, ScopeGuard, output checks, executor re-validation |
| Integrations | Google Calendar API, Gmail API | Approved events only (no duplicates); labeled, masked emails only. Both off by default |
| UI | Streamlit | Timeline, approval cards, silenced list, "What the agent did" panel |
| Tracing and eval | LangSmith, Ragas | Scenario scoring, repeated-measurement metrics, S1–S5 |

Next: [Evaluation Results](Evaluation-Results)
