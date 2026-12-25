<p align="center"><img src="https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/PassPort.svg" alt="PassPort" width="320"></p>

<p align="center"><b>English</b> · <a href="Home-ko">한국어</a></p>

# PassPort

**When deadlines and interviews collide, it starts with what you need to decide now.**

PassPort is a personal agent for job seekers working against a fixed job-search deadline. It checks every new email, job posting and schedule change against your goal, your remaining time and the commitments you already made, and **only when a decision is needed** brings you the next step as an approval card, with evidence and a draft. Everything else it handles quietly, recording only why it stayed silent.

Entry for the **2026 LangChain Personal Agent Hackathon** · Built on **LangChain Deep Agents** · Team *알아서할게*

![PassPort landing screen](https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/landing.jpg)

## In one scenario

An interview proposed for Dec 18 overlaps another company's take-home assignment (Dec 15–19). PassPort finds three alternative slots that avoid the assignment, and prepares a rescheduling reply that **never names the other company**. Nothing is sent until you approve, and code re-checks the recipient and draft right before sending.

## At a glance

| | |
| --- | --- |
| Decisions | Only three: **ACT** (suggest a next step), **DEFER** (hold), **SILENT** (no notification, reason logged) |
| Who decides what | Code decides what has one right answer (duplicates, dates, conflicts, capacity). The agent decides what depends on context (fit, strategy, wording). The human approves every external action |
| Final evaluation (round 3) | **63/66**, all 8 target metrics met, decision accuracy **17/17**, unnecessary notifications **0** |
| Long-running cost | Main-agent input per call **−35%**, 30-day total tokens **−24%**, no growth over time |

## Extra feature: résumé writing

Pick a job posting, and PassPort finds the keywords and experience in your résumé that match it, then helps you tailor the introduction and experience lines.

- **Suggestions come from your résumé:** each keyword shows the résumé line it came from, and the download is blocked if the numbers in a line you edited differ from the original.
- **Four styles:** keep the original tone, results-focused, concise, or tech-focused.
- **You choose line by line:** keep the original, accept the suggestion, or edit it yourself. Real agent mode also offers an AI rewrite (API costs apply).
- **Download:** a one-line introduction, an experience draft and a change report in one ZIP file. Your original résumé and submission drafts stay unchanged.

Click **이력서 작성** (Write résumé) on the landing screen to try it with a fictional résumé, no API key needed.

## Wiki pages

| Page | What's inside |
| --- | --- |
| [Problem and Goals](Problem-and-Goals) | Who the user is, the problem, product goals, the 10 product principles |
| [Success Metrics](Success-Metrics) | How success and failure are defined, metric targets, evaluation layers |
| [Guardrail Policy](Guardrail-Policy) | When to act, defer or stay silent; approval (HITL) policy; code vs. agent boundary |
| [Architecture](Architecture) | Deep Agents setup, subagents, workspace-as-filesystem, folder layout |
| [Evaluation Results](Evaluation-Results) | Rounds 1→3, metrics, cost and latency, 9 key execution records with LangSmith traces |
| [Long-Running Context](Long-Running-Context) | Keeping input tokens flat over 30 days of accumulated history |
| [Execution Stability](Execution-Stability) | Resume, retry, corrupted logs and call limits after approval |
| [Getting Started](Getting-Started) | Install, run the demo, reproduce the key scenarios |

## Team

| Member | Role |
| --- | --- |
| [Doyu Lim](https://github.com/DoyuIm) | PM · main agent and executor |
| [Hoseong Na](https://github.com/BBuSang) | Data · sessions and UI |
| [Mingi Jeon](https://github.com/SoleMin) | Subagents and decision rules |
| [Sunjoo Lee](https://github.com/addiescode-sj) | Product planning · UX · agent evaluation and improvement |

## Links

- [Repository](https://github.com/langchain-hackathon-team/career-pipeline-agent) · [README](https://github.com/langchain-hackathon-team/career-pipeline-agent/blob/main/README.en.md)
- [LangChain Deep Agents docs](https://docs.langchain.com/oss/python/deepagents/overview)
- [Competition page](https://aifactory.space/ko/competitions/9326)

> Résumé writing is an extra feature you can try in the app. It is out of scope for this submission and its evaluation.
