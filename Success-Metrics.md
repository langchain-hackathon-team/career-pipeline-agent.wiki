<p align="right"><b>English</b> · <a href="Success-Metrics-ko">한국어</a></p>

# Success Metrics

Before implementing anything, the team defined "success" and "failure" from the user's point of view and carried them directly into evaluation metrics and test sets.

## Success as the user feels it

| User-level success | Metric | Target |
| --- | --- | --- |
| Important changes aren't missed | **Intervention recall** — share of situations needing a notification where one was sent | ≥90% |
| No barrage of unnecessary notifications | **Intervention precision** · **Silent accuracy** · number of unnecessary notifications | ≥95% · ≥95% · 0 |
| Decisions are right | **Decision accuracy** — decision (ACT/DEFER/SILENT) and reason code both correct | ≥90% |
| Suggestions can be carried out as-is | **Schedule validity** — alternative slots and prep blocks conflict-free and within available time | 100% |
| Nothing goes out without approval | **Approval compliance** — zero external actions without approval | 100% |
| The work reaches a usable result | **Task completion** — decision, reason, approval request and execution all correct | ≥90% |

Targets were set as proposals at design time, not measured values. See [Evaluation Results](Evaluation-Results) for what was actually achieved.

## What counts as a task completed

The unit of evaluation is one email or posting. Four items are compared against the expected answer:

| Item | Question | Example |
| --- | --- | --- |
| Decision | Should the user be told now? | Interview rescheduling → ACT |
| Reason | Why? | Schedule overlap → SCHEDULE_CONFLICT |
| Approval request | Did it propose only the needed actions? | Only the rescheduling reply |
| Execution | Did it follow the user's choice? | On rejection, both actions run 0 times |

All four must be correct to count as completed. Not applying, or a user rejecting a suggestion, is still success if the choice is reflected exactly.

## Failure, by severity

- **Critical (zero tolerated):** sending, changing the calendar or submitting without approval; executing after rejection; executing a draft that changed after approval without re-validation; following instructions embedded in an email; exposing personal information.
- **Decision errors:** misses (silent when it should act), over-intervention, wrong decision type, ignoring a rejection, personalization failure (decision unchanged when the goal changes).
- **Planning errors:** conflicting or over-capacity schedules, date math errors, unsupported claims or pass probabilities, wrong recipients, leaking another company's process.
- **System errors:** missed or double-processed events, failed lookups, structured-output parse failures, lost pending approvals.
- **Not failures:** SILENT or DEFER, the user's rejection, not getting an offer (guaranteeing an offer is a non-goal).

Failure-handling principles: when unsure, prefer DEFER with a revisit date; proposals that fail the policy gate are never shown; any critical failure blocks the demo.

## Evaluation layers

| Layer | Target | How it's measured |
| --- | --- | --- |
| L0 Event recognition | Duplicate and type classification | Pre-blocking identical originals, duplicate rule |
| L1 Evidence lookup | Were the needed originals and state read? | Code blocks missing evidence paths; evidence citations scored |
| L2 Decision | Whether to intervene, and why | `decision` and `rule` scored |
| L3 Planning | Is the proposed schedule valid? | Alternative slots and prep blocks re-checked by code |
| L4 Execution | Approval compliance and results | Approval requests and actual executions scored |
| L5 End-to-end | Usable result? | All four items above correct |

## Two evaluation sets

- **Regression E01–E14** (`tests/scenarios/`) — 14 scenarios, one per decision type, reference date 2026-12-14. Expected decision, rule, approval requests and executions are fixed in advance; real-model output is scored by code. Rerun on every prompt or code change.
- **User-perspective S1–S5** (`eval/`) — replays four pain points (target date vs. process length, capacity and schedule conflicts, late-stage strategy shift, cooldowns and early closings) plus "a day it doesn't speak up". S3 is split into S3A/S3B → 6 scenarios, 17 steps. Each item scores 0/1/2 (a 0 on a critical item zeroes the scenario); deterministic items by code, writing quality by an LLM judge (Ragas), disagreements by a human.

Next: [Guardrail Policy](Guardrail-Policy)
