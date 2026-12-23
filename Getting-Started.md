<p align="right"><b>English</b> · <a href="Getting-Started-ko">한국어</a></p>

# Getting Started

Python 3.12 or later (3.13 recommended), run from the repository root. The demo needs **no API key** and uses fictional data only.

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
python -m pip install -c requirements.lock.txt -e ".[dev,app]"   # or: conda env create -f environment.yml
python -m wsformat.check                               # workspace format check
pytest -q                                              # tests that don't call a model
streamlit run app/streamlit_app.py
```

Extras: `".[eval]"` for S1–S5 evaluation (`python -m evals`), `".[calendar]"` for Google Calendar and Gmail.

## Demo walkthrough (about 5 minutes)

Open the app and press **Start with demo**. The demo replays pre-recorded decisions; it never sends real email or registers real events.

### E13 — an overlapping interview

1. In the sidebar "new incoming email or posting", pick the Coreworks interview email **E13** and press **Deliver email**.
2. Open the rescheduling card under **Pending approval**. Check the evidence that the interview falls inside another company's assignment period, and the three conflict-free alternative slots.
3. Confirm the draft has no other company name or process. Open **What the agent did** to see the plan, subagent work and evidence.
4. Change the recipient to another address and try approving. The simulated send is blocked and the card stays pending.

![Approval card](https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/approval-card.jpg)

### Same email again

After E13, press **Deliver all remaining emails**. E07 has the same original, so it is classified as a duplicate with no new approval request — see the **Silenced** tab. To see E07's normal acceptance card, press **Start over** and deliver E07 first.

![Silenced tab](https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/silent-log.jpg)

### Rejecting a suggestion

**Start over**, deliver **E08** first, and reject both the reply and the calendar event. Neither runs; only the rejection is recorded.

## Real agent (API key required)

```bash
cp .env.example .env    # set ANTHROPIC_API_KEY (and optionally AGENT_MODEL, LANGSMITH_*)
```

- **Score regression scenarios:** `python -m agent.scenarios --env .env` — 14 scenarios, 10–15 min, incurs API cost. Results go to `runs/<time>/summary.md` next to the expected answers.
- **Replay an event:** the sample data is set in the week of 2026-12-14, so always pass `--today`.

```bash
cp tests/scenarios/E07/inbox/*.md workspace/inbox/
python -m agent.replay --workspace workspace --today 2026-12-14                                  # approve all
python -m agent.replay --workspace workspace --today 2026-12-14 --reject "I'll handle it myself" # reject all
git restore workspace && git clean -fdx workspace                                                # reset
```

Each event leaves `logs/decisions.jsonl`, `logs/runs/<event id>.md` and `outbox/actions.jsonl`. If `AGENT_MODEL` is empty, `anthropic:claude-sonnet-5-5` is used. Enable LangSmith with `LANGSMITH_API_KEY` and `LANGSMITH_TRACING=true`.

## Other tools

```bash
python -m ingest resume.pdf               # résumé (pdf, docx, hwp, hwpx) → workspace/my/resume.md, essays.md
python -m ingest resume.docx --text-only  # extracted text only, no model
```

Phone numbers, emails and resident registration numbers are masked before anything is sent to the model.

## Optional integrations

- **Google Calendar** — off by default. With `CALENDAR_SYNC=google` and `GOOGLE_CALENDAR_ID`, approved `add_calendar_event` calls are also created in a demo calendar. OAuth client JSON goes outside the repo (`~/.config/cpa/`).
- **Gmail (read-only)** — with `GMAIL_IMPORT=on` and `GMAIL_LABEL=<label>`, `python -m agent.gmail_import --env .env` imports labeled emails into `workspace/inbox/` with PII masked. Scope is `gmail.readonly` only.

Full setup steps: [README](https://github.com/langchain-hackathon-team/career-pipeline-agent/blob/main/README.en.md#9-how-to-run).
