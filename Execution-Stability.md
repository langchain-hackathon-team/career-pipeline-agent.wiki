<p align="right"><b>English</b> · <a href="Execution-Stability-ko">한국어</a></p>

# Execution Stability

The interrupt point, the pending-approval list and the decision log are stored separately, so an error during resume could leave them out of step. These conditions were reproduced and checked.

| Condition | Observed behavior |
| --- | --- |
| **State recovery** — resume fails after approval | An item that used to vanish from both the pending and deferred lists is reviewed again on the next replay. Items already executed are not repeated; they are handed to the user to confirm |
| **Log protection** — one corrupted log line | The corrupted line is skipped and the rest of the records are read; processing continues |
| **Idempotency** — the same decision entered again | Re-pressing approve or reject leaves the same record only once |
| **Call limits** — repeated model calls | Main capped at 25 calls per event, subagents at 12 per delegation. At the cap only that item is deferred and processing moves on |
| **Data access** — read scope | Files each role may read are restricted in code. The strategist reads only the current posting and that company's data. Ignoring instructions embedded in emails was re-verified |

After adjusting posting access for role expansion, S3 went from 6/14 to 13/14 (see [Evaluation Results](Evaluation-Results)).

## Known limits in real use

- Replies and application submissions are **simulated**. Google Calendar registration can be turned on, but conflict checks only look at events in the workspace.
- Gmail import reads a designated label only. There is no real-time watcher or automatic revisit scheduler; deferred items are re-decided on the next event replay.
- Single user. Real-model decisions can vary between runs, so the user should review evidence and drafts before approving.

Next: [Getting Started](Getting-Started)
