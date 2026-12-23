<p align="right"><a href="Getting-Started">English</a> · <b>한국어</b></p>

# 시작하기

Python 3.12 이상(3.13 권장), 저장소 루트에서 실행합니다. 데모는 **API 키 없이** 가상 데이터로 실행됩니다.

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
python -m pip install -c requirements.lock.txt -e ".[dev,app]"   # 또는: conda env create -f environment.yml
python -m wsformat.check                               # workspace 형식 검사
pytest -q                                              # 모델을 부르지 않는 테스트
streamlit run app/streamlit_app.py
```

추가 설치: S1–S5 평가(`python -m evals`)는 `".[eval]"`, Google Calendar·Gmail 연동은 `".[calendar]"`.

## 데모 시연 (약 5분)

앱을 열고 **데모로 시작하기**를 누릅니다. 데모는 미리 기록한 판단을 재생하며 실제 메일을 보내거나 일정을 등록하지 않습니다.

### E13 — 면접 일정이 겹칠 때

1. 사이드바 "새로 도착할 메일·공고"에서 코어웍스 면접 메일 **E13**을 선택하고 **메일 도착**을 누릅니다.
2. **승인 대기**에서 조율 카드를 엽니다. 면접이 다른 회사 과제 기간에 걸린다는 근거와 충돌을 피한 대체 시간 세 개를 확인합니다.
3. 회신 초안에 다른 회사 이름이나 전형 내용이 없는지 봅니다. **에이전트가 한 일**을 열면 계획, 서브에이전트 작업, 참조 근거를 볼 수 있습니다.
4. 수신자를 다른 주소로 바꿔 승인을 시도합니다. 모의 발송이 차단되고 승인 카드가 남는지 확인합니다.

![승인 카드](https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/approval-card.jpg)

### 같은 메일이 다시 들어오면

E13을 처리한 뒤 **남은 메일 전부 도착**을 누릅니다. 같은 원문의 E07은 새 승인 요청 없이 중복으로 분류되며 **알림 제외 내역**에서 확인할 수 있습니다. E07의 정상 면접 수락 카드를 보려면 **처음부터**를 누르고 E07을 먼저 도착시킵니다.

![알림 제외 내역](https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/silent-log.jpg)

### 제안을 거절하면

**처음부터**로 돌린 뒤 **E08**을 먼저 도착시키고, 회신과 일정 등록을 모두 거절합니다. 두 행동 모두 실행되지 않고 거절 기록만 남습니다.

## 실제 에이전트 (API 키 필요)

```bash
cp .env.example .env    # ANTHROPIC_API_KEY 설정 (선택: AGENT_MODEL, LANGSMITH_*)
```

- **회귀 시나리오 채점:** `python -m agent.scenarios --env .env` — 14개 시나리오, 10–15분, API 비용 발생. 결과는 `runs/<시각>/summary.md`에 정답과 나란히 저장됩니다.
- **이벤트 재생:** 예시 데이터는 2026-12-14 주에 맞춰져 있으므로 항상 `--today`를 넘깁니다.

```bash
cp tests/scenarios/E07/inbox/*.md workspace/inbox/
python -m agent.replay --workspace workspace --today 2026-12-14                              # 모두 승인
python -m agent.replay --workspace workspace --today 2026-12-14 --reject "직접 처리할게요"     # 모두 거절
git restore workspace && git clean -fdx workspace                                            # 초기화
```

이벤트마다 `logs/decisions.jsonl`, `logs/runs/<이벤트 id>.md`, `outbox/actions.jsonl`이 남습니다. `AGENT_MODEL`이 비어 있으면 `anthropic:claude-sonnet-5-5`를 씁니다. LangSmith 추적은 `LANGSMITH_API_KEY`와 `LANGSMITH_TRACING=true`로 켭니다.

## 기타 도구

```bash
python -m ingest 이력서.pdf               # 이력서(pdf, docx, hwp, hwpx) → workspace/my/resume.md, essays.md
python -m ingest 이력서.docx --text-only  # 모델 없이 추출 텍스트만 확인
```

전화번호·이메일·주민등록번호는 모델에 보내기 전에 가립니다.

## 선택 연동

- **Google Calendar** — 기본은 꺼짐. `CALENDAR_SYNC=google`과 `GOOGLE_CALENDAR_ID`를 설정하면 승인된 `add_calendar_event`가 데모 캘린더에도 만들어집니다. OAuth 클라이언트 JSON은 저장소 밖(`~/.config/cpa/`)에 둡니다.
- **Gmail (읽기 전용)** — `GMAIL_IMPORT=on`, `GMAIL_LABEL=<라벨>`을 설정하고 `python -m agent.gmail_import --env .env`를 실행하면 라벨 메일을 개인정보를 가린 채 `workspace/inbox/`로 가져옵니다. 권한은 `gmail.readonly`뿐입니다.

전체 설정 절차: [README](https://github.com/langchain-hackathon-team/career-pipeline-agent/blob/main/README.md#9-실행-방법).
