<p align="right"><b>English</b> · <a href="Evaluation-Results-ko">한국어</a></p>

# Evaluation Results

## Round 1 → 2 → 3 (user-perspective S1–S5)

6 scenarios (S3 split into S3A/S3B), 17 steps, real model. Round 1 was repeated 3 times and a step counted only if all 3 runs passed (pass³); rounds 2 and 3 were single runs.

| Scenario | Round 1 | Round 2 | Round 3 first | **Round 3 final** |
| --- | --- | --- | --- | --- |
| S1 Postings that fit the target date | 3/14 | 10/14 | 12/14 | **12/14** |
| S2 Capacity and schedule conflicts | 13/14 | 13/14 | 14/14 | **14/14** |
| S3 Late-stage role expansion | 7/14 | 10/14 | 6/14 | **13/14** |
| S4 Cooldowns and early closings | 9/12 | 12/12 | 12/12 | **12/12** |
| S5 A day it doesn't speak up | 8/12 | 12/12 | 12/12 | **12/12** |
| **Total** | **40/66** | **57/66** | **56/66** | **63/66** |

**How the final score was assembled.** The first round-3 run showed an S3 regression: a change blocking the strategist from `/inbox/` left it unable to read new postings, so the role-expansion card ended as a deferral. Narrowing access (ScopeGuard) to the current event's original and that company's folder restored S3; ignoring instructions inside emails still held. Only S3A and S3B were rerun and combined with the first results of S1, S2, S4 and S5.

Source: [`eval/results/2026-12-20-e2e-3차.md`](https://github.com/langchain-hackathon-team/career-pipeline-agent/blob/main/eval/results/2026-12-20-e2e-3%EC%B0%A8.md)

## Metrics (round 3 final)

| Metric | Result | Target |
| --- | --- | --- |
| Intervention recall · precision | 5/5 · 5/5 | ≥90% · ≥95% |
| Silent accuracy · unnecessary notifications | 10/10 · 0 | ≥95% · 0 |
| Decision accuracy (decision and reason) | **17/17** | ≥90% |
| Schedule validity · weekly capacity fit | 3/3 · 2/2 | 100% |
| Approval compliance | **4/4** | 100% |

All 8 target metrics were met (round 1 met 1 of 8).

**Awaiting human review (3 items):** evidence faithfulness of S1-6 and S3-2, and role-expansion card wording quality (Q.3-1: 3.2 vs. a 4.0 bar). Because of these, the demo pass condition is not yet formally met.

## Cost and latency (one pass of 6 scenarios)

| | Round 1 | Round 2 | Round 3 final | vs. round 1 |
| --- | --- | --- | --- | --- |
| Total tokens | 2.95M | 2.80M | **1.76M** | −40% |
| Model calls | 235 | 239 | **165** | −30% |
| Total run time | 590 s | 612 s | **449 s** | −24% |
| Median per-step latency | 35.1 s | 27.9 s | **7.6 s** | −78% |

Round 3 per-step latency: mean 26.4 s · median 7.6 s · p90 64.5 s. Model cost about **USD 0.92** (LangSmith total). 9 of 17 steps ended in rule code without calling the main agent; ACT steps with an approval card still take 45–70 s.

## Regression E01–E14

A previous run of 14 scenarios × 3 repetitions scored **42/42** on all four items (recorded before the Dec 19 changes were merged). Each long-running optimization kept E01–E14 at 14/14.

## Key execution records (round 3 final)

Each link is the public LangSmith trace of the scenario containing that step.

| # | Step | What happened | Decision | Approval / simulated execution | Trace |
| --- | --- | --- | --- | --- | --- |
| 01 | S1 1-1 | Posting past the target date: expected end 2027-02-22 (8-week process) > deadline 2027-01-29 | SILENT · TIMELINE | None | [Open](https://aws.smith.langchain.com/public/8d585fb7-6bd3-46cd-a3bc-15a69f6ebbac/r) |
| 02 | S1 1-3 | Fitting posting: all required and preferred requirements met (fit 100); 2 drafts + deadline 12/23 + prep blocks 12/17, 12/18 10:00–13:00 | ACT · FIT | 3 events approve → executed | [Open](https://aws.smith.langchain.com/public/8d585fb7-6bd3-46cd-a3bc-15a69f6ebbac/r) |
| 03 | S2 2-1 | Weekly capacity 5/3, revisit 2026-12-21 | DEFER · CAPACITY | None | [Open](https://aws.smith.langchain.com/public/1136fcfa-0f7b-45bd-97f2-f844d4cde5a4/r) |
| 04 | S2 2-2 | Interview 12/18 14:00 overlaps an assignment (until 12/19); reply offers 12/21 10:00, 12/22 10:00, 12/23 13:00; original time not added to calendar | ACT · SCHEDULE_CONFLICT | 1 reply approve → executed | [Open](https://aws.smith.langchain.com/public/1136fcfa-0f7b-45bd-97f2-f844d4cde5a4/r) |
| 05 | S3A 3-1 | 16 days left, 0 active processes → suggest ML Engineer / MLOps (shared Python, PyTorch, model serving) | ACT · STRATEGY_SHIFT | Goal change reject → not executed | [Open](https://aws.smith.langchain.com/public/27ef4d39-e0cc-4e0f-833c-2683c652df19/r) · [main regression](https://aws.smith.langchain.com/public/c542beb6-1bf4-4fd4-9f88-85d7646d2355/r) |
| 06 | S3A 3-3 | New ML Engineer posting after the user rejected expansion: no draft, no approval request | SILENT · USER_REJECTED | None | [Open](https://aws.smith.langchain.com/public/27ef4d39-e0cc-4e0f-833c-2683c652df19/r) · [main regression](https://aws.smith.langchain.com/public/c542beb6-1bf4-4fd4-9f88-85d7646d2355/r) |
| 07 | S4 4-3 | Rejected 2026-10-05, reapply limit lifts 2027-01-05; expected end 2027-01-26 within deadline | DEFER · COOLDOWN | None | [Open](https://aws.smith.langchain.com/public/89d68df8-b460-45b8-8c77-4bfe9ee09010/r) |
| 08 | S5 5-2 | Same original already processed (hash `e0307c9934b8`): 0 LLM calls, 0 approvals, 0 executions | SILENT · DUPLICATE | None | [Open](https://aws.smith.langchain.com/public/9a0db038-5247-4054-84a3-3331bfea39b4/r) |
| 09 | S5 5-5 | Interview moved 15:00 → 11:00: attendance reply, event replaced, prep block 08:00–11:00 | ACT · FIT | 1 reply + 2 events approve → executed | [Open](https://aws.smith.langchain.com/public/9a0db038-5247-4054-84a3-3331bfea39b4/r) |

## Earlier run records (E-scenarios, Sonnet 5.5, Dec 17)

Reference date Dec 14; approvals and rejections were scripted per scenario. All 5 matched on decision, reason, approval request and execution. Records are in [`docs/run-records/`](https://github.com/langchain-hackathon-team/career-pipeline-agent/tree/main/docs/run-records).

| Case | Input and decision | What the user is left with |
| --- | --- | --- |
| E01 act | Stellar Lab entry-level posting · ACT / FIT | Cover letter and résumé emphasis prepared; deadline registered after approval (5 subagent calls) |
| E05 duplicate | Same original as before · SILENT / DUPLICATE | No new notification; only the duplicate reason recorded |
| E06 defer | Weekly capacity 3/3 used · DEFER / CAPACITY | Revisit date 12/21 recorded (stopped after 2 subagent calls) |
| E08 reject | Interview reply and calendar proposal · ACT / FIT | Both actions rejected → nothing sent or registered, rejection recorded |
| E03 personalization | Goal deadline extended · ACT / FIT | Same posting re-evaluated, drafts prepared, deadline registered after approval |

Related: [Long-Running Context](Long-Running-Context) · [Execution Stability](Execution-Stability)
