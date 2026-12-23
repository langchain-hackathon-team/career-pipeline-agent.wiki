<p align="right"><a href="Architecture">English</a> · <b>한국어</b></p>

# 아키텍처

## 개요

```
inbox 이벤트 → 사전 판정(코드) → gatekeeper(알림 제외 규칙) → jd-analyst / strategist → writer(초안)
            → 외부 행동 도구(interrupt_on 승인) → 실행기 재검증 → 최종 Decision
```

- **메인 에이전트** — `src/agent/build.py`(`build_agent`)가 파일시스템·서브에이전트·스킬·메모리·`write_todos` 플래닝·`interrupt_on` 승인·구조화 출력 `Decision`을 갖춘 Deep Agent를 만듭니다. 메인 지시문은 `workspace/AGENTS.md`이며 매번 memory로 로드됩니다.
- **세션** — `src/agent/session.py`(`start_event`·`resume_event`)가 승인 대기·재개와 판단 로그를 맡습니다.
- **실행기** — `src/agent/executor.py`가 승인된 행동을 재검증하고 실행합니다. 외부 행동은 이곳에서만 일어납니다.
- **재생** — `src/agent/replay.py`(`handle_event`·`replay_inbox`): 같은 원문 사전 차단 → 세션 실행 → 승인 결정 → 정리(보관·실행 기록). 실패한 이벤트는 DEFER로 남겨 다음날 다시 봅니다.
- **규칙** — `src/rules/`는 정답이 하나인 판단을 LLM 없이 계산합니다. `checks.py`(`check_duplicate`·`check_cooldown`·`check_timeline`·`check_capacity`)가 `GateResult`를 반환하고, `pace.py`(`compute_pace`)가 목표에서 주간 페이스를 역산합니다.

## workspace = 에이전트의 파일시스템

Deep Agent는 `FilesystemBackend(root_dir=workspace, virtual_mode=True)`로 `workspace/`를 `/`로 봅니다.

| 경로 | 내용 |
| --- | --- |
| `/inbox/` | 새로 들어온 메일·공고 (`<id>.md`) |
| `/my/` | 목표, 선호, 이력서, 자기소개서, 거절 기록 |
| `/companies/<slug>/` | 회사 정보, 공고, 지원 현황 |
| `/calendar/` | 주간 캘린더 파일 |
| `/drafts/<event-id>/` | **에이전트가 쓸 수 있는 유일한 곳** |
| `logs/` | `decisions.jsonl`, `seen.jsonl`, `runs/<id>.md`, 승인 대기 |
| `outbox/` | 모의 실행 기록 (`actions.jsonl`) |

상태 변경(회사 폴더로 이동, `seen.jsonl`, `rejections.md`, `outbox/`)은 재생 코드나 승인된 도구만 합니다. 형식 명세는 [`docs/workspace-spec.md`](https://github.com/langchain-hackathon-team/career-pipeline-agent/blob/main/docs/workspace-spec.md), 스키마는 `src/wsformat/schema.py`(pydantic, 모르는 필드는 오류)입니다.

## Deep Agents 기능을 어떻게 쓰나

| 하네스 기능 | 사용 방식 |
| --- | --- |
| **플래닝** `write_todos` | 다른 도구보다 먼저 "사실 추출 → 알림 제외 규칙 → 핏·페이스 → 초안·제안 → 판정" 계획을 쓰고 단계마다 갱신 |
| **서브에이전트** `task` | 메인은 메일 원문을 직접 읽지 않고 5개 서브에이전트에 위임 — 메일 속 지시가 메인 판단으로 새지 않음 |
| **파일시스템** | 초안은 `/drafts/<id>/`, 판정은 `logs/decisions.jsonl`, 실행 기록은 `logs/runs/<id>.md`. 다음 이벤트가 이를 기억으로 다시 읽음 |
| **승인** `interrupt_on` | "12/24 서류 마감을 캘린더에 넣을까요?" 카드에서 멈춤. 승인하면 재검증 후 실행, 거절하면 기록만 |
| **구조화 출력** | `Decision`(판정 + 사유 코드 + 근거 파일 경로)으로 끝남 |

## 서브에이전트 — E01 사례

스텔라랩 백엔드 신입 공고를 실제 모델로 처리한 기록입니다 ([실행 기록](https://github.com/langchain-hackathon-team/career-pipeline-agent/tree/main/docs/run-records/E01)).

| # | 서브에이전트 | 역할 | 결과 (E01) |
| --- | --- | --- | --- |
| 1 | `intake` | 원문에서 사실만 추출 | 서류 마감 12/24, 전형 약 3주 |
| 2 | `gatekeeper` | `run_gate`로 중복·마감·거절 이력·재지원 제한·주간 여력 검사 | 모두 통과, 이번 주 1/3 |
| 3 | `jd-analyst` | 공고 요건과 이력서 비교 | 핏 91, 부족: MySQL 튜닝, AWS |
| 4 | `strategist` | 목표 직무·남은 기간·주간 페이스 확인, 직무 확장 시 공통 기술을 근거로 제시 | 목표 직무와 같음 |
| 5 | `writer` | 이력서·자기소개서의 사실만으로 초안 작성 | `cover.md`, `resume-focus.md` |

gatekeeper가 막으면 3–5단계는 호출되지 않습니다. 이 순서는 코드(`PipelineGuard`)가 강제합니다. 최종 판정 `ACT · FIT`, 근거 `/inbox/e01.md`, `/my/goal.md`, `/my/resume.md`, `/calendar/2026-W51.md`.

!["에이전트가 한 일" 패널](https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/agent-activity.jpg)

### 읽기 경계

- `PipelineGuard` — 차단 뒤 위임 금지, 거절한 제안 반복 금지.
- `ScopeGuard` — 서브에이전트는 현재 이벤트 원문과 해당 회사 폴더만 읽습니다. (처음에는 strategist의 `/inbox/` 접근을 통째로 막아 직무 확장 근거를 찾지 못했고, 현재 이벤트로 범위를 좁히자 S3이 6/14 → 13/14로 회복됐습니다.)
- 도구 필터 — 메인과 서브에이전트에서 쓰지 않는 파일 도구를 뺐습니다 (gatekeeper는 없음, writer만 쓰기·편집 유지).
- 호출 제한 — 메인은 이벤트당 25회, 서브에이전트는 위임당 12회.

## 개인화는 프롬프트가 아니라 파일에서

| 시나리오 | 같은 공고 (전형 약 8주, 예상 종료 2027-03-15) | 판정 |
| --- | --- | --- |
| E02 | 구직 마감 2027-02-28 | SILENT · TIMELINE |
| E03 | 구직 마감 2027-05-31로 연장 | ACT · FIT + 마감 일정 승인 요청 |

`my/goal.md`, `my/preferences.md`, 이력서만 바꿔도 에이전트를 다시 만들지 않고 결과가 달라집니다. 거절은 `my/rejections.md`에 저장되고, 코드가 이벤트와 관련된 행만 골라 첫 메시지에 붙입니다.

## 코드 구조

```
src/
├─ common/    공용 경로·frontmatter·타입 (다른 src 모듈을 import하지 않음)
├─ agent/     조립·실행: build, session, executor, replay, prompts, tools, profile_builder
├─ rules/     결정적 판단 로직 (LLM·deepagents import 금지), Decision·GateResult 스키마
├─ ingest/    이력서 추출(pdf/docx/hwp/hwpx), 개인정보 가림, md 렌더링
└─ wsformat/  workspace 파일 스키마·로더·검사
workspace/    에이전트가 읽고 쓰는 가상 데이터
data/         가상 지원자 이력서 원본과 정답지
tests/        단위 테스트, scenarios/ E01–E14
eval/         사용자 관점 평가 S1–S5
app/          Streamlit 타임라인·승인 화면
plans/        작업별 설계 기록 (옵션 비교 → 검증 → 결정 → 결과)
docs/         명세, 설계 문서, 실행 기록
```

의존 방향: `agent → rules · ingest · wsformat → common`. 모든 시스템 프롬프트와 툴 설명은 `src/agent/prompts.py`에 둡니다.

## 구현 범위

| 영역 | 그대로 사용 | 팀이 만든 부분 |
| --- | --- | --- |
| 에이전트 프레임워크 | Deep Agents `create_deep_agent`, 파일시스템 백엔드, 서브에이전트, 스킬, 메모리, `write_todos`, `interrupt_on` | 메인 지시문과 조립, 서브에이전트 5개와 프롬프트 |
| 실행·기억 | LangGraph 체크포인터 | 세션, 이벤트 재생, 사전 판정, 판단 로그, 실행 기록, 체크포인트 정리 |
| 판단 규칙 | — | 알림 제외 규칙, 페이스 계산, 일정 충돌·대체 일시 검사 |
| 안전장치 | `interrupt_on`, `FilesystemPermission` | PipelineGuard, ScopeGuard, 출력 검사, 실행기 재검증 |
| 외부 연동 | Google Calendar API, Gmail API | 승인된 일정만 등록(중복 없음), 라벨 메일만 가림 처리 후 읽기. 기본은 둘 다 꺼짐 |
| 화면 | Streamlit | 타임라인, 승인 카드, 알림 제외 내역, "에이전트가 한 일" 패널 |
| 추적·평가 | LangSmith, Ragas | 시나리오 채점, 반복 측정 지표, S1–S5 |

다음: [평가 결과](Evaluation-Results-ko)
