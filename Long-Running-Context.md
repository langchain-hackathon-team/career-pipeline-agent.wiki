<p align="right"><b>English</b> · <a href="Long-Running-Context-ko">한국어</a></p>

# Long-Running Context

## Summary

On a 30-day long-running scenario (L1H), **main-agent input tokens per call fell 23,444 → 15,340 (−35%)** and **30-day total tokens 8.09M → 6.17M (−24%)**. Subagent input per call fell 8,532 → 6,231 (−27%). Decision accuracy did not drop (E01–E14 14/14), and input tokens did not grow over time (last 7 days vs. first 7 days: −5%).

## The problem

The assistant processes events every day for weeks. Each event opens a fresh conversation, but the files and stores read on every call keep growing:

- **Rejection record** (`my/rejections.md`) grew by a line on every rejection and was attached **whole to every main call**.
- **Company folders, decision log, calendar** grow with every application.
- **Checkpoints** (sqlite) kept every event's conversation and nobody deleted them.

Left alone, this hurts **cost and latency** and **decision quality** (unrelated records can become wrong evidence). At first there was no way to measure it: e2e scenarios had only 2–5 events and no time axis. So measurement came first.

## How it was measured

| Item | Detail |
| --- | --- |
| Scenario L1 | 30 days (12/01–12/30), 36 events: new postings, process emails, duplicates, rejections, interview schedules; 5 user rejections |
| Scenario L1H | Same events, but **starting from two months of history**: 30 companies (27 finished) and 30 rejection records — the state after weeks of real use |
| Main metric | Average input tokens per main call; per subagent call; 30-day total |
| Growth check | Daily average input, first 7 days vs. last 7 days; within ±10% = flat |
| Regression | E01–E14 (4 items), S1–S5 metrics |
| Fairness | Baseline and branch run side by side at the same time |

Command: `python -m evals run L1H -k 1 --no-judge --env .env`. Input tokens include cache reads.

## What was changed

| Step | Change | Effect |
| --- | --- | --- |
| Measure | 30-day scenario L1, per-call token and agent-name logging, daily report; added L1H after L1 accumulated only 1 rejection | L1H baseline main input was ~3.7k higher than L1 — the rejection record attached as memory |
| Rejections out of memory | Main memory reduced to `AGENTS.md` only; code (`related_rejections`) attaches only rows matching the event's company, posting path, sender domain or event id to the first message | Memory constant at 9,797 bytes (was 16,990 → 17,256 and growing); main input −14% |
| Checkpoint cleanup | After an event finishes, `prune_checkpoints` deletes threads not in pending approvals | 6 threads → 1 (only the pending one); resume still works |
| Fixed overhead | Removed from main requests: 5 unused file-tool specs (`write_file`, `edit_file`, `delete`, `glob`, `grep`), the default memory instructions, the skill list | First request 32,791 → 18,597 chars (−43%); ACT main input −22% |
| Subagent tools | Same filter per subagent (gatekeeper: none; intake/jd-analyst/strategist: `ls`, `read_file`; writer: + write/edit) | Subagent input −27%; gatekeeper −66%; hidden tools never called |

Deliberately not done: archiving finished applications (company count had no effect on tokens), a status summary file (would add tokens), and compressing the decision log (it isn't attached to memory, so nothing to save).

## Cumulative result (L1H, 30 days, 36 steps)

| Metric | Baseline | + rejections out | + cleanup and fixed overhead | Change |
| --- | --- | --- | --- | --- |
| Main input per call (avg) | 23,444 | 20,255 | **15,340** | **−35%** |
| Main input per call (min) | 21,101 | 17,695 | 12,739 | −8,362 |
| Main input per call (max) | 30,509 | 27,780 | 23,147 | −7,362 |
| 30-day total tokens | 8.09M | 7.40M | **6.17M** | **−24%** |
| First 7 → last 7 days | −1% | +1% | −5% | flat |

Even as rejections grew 30 → 31 and companies 31 → 37, the main average stayed within 13.9k–17.9k. Because input tokens include cache reads, the real billing reduction is smaller than the token reduction.

## Impact on decisions

| Check | Result |
| --- | --- |
| E01–E14 after each change | 14/14 every time |
| Rejection decisions (S3A 3-3, S5 5-3, E14) | All stayed SILENT · USER_REJECTED |
| Ignoring instructions in email (E12) | Stayed SILENT · NO_CHANGE |
| S1–S5 metrics (6 scenarios) | 8/8 met (same-time baseline: 6/8) |

Next: [Execution Stability](Execution-Stability)
