<p align="center"><img src="https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/PassPort.svg" alt="PassPort" width="320"></p>

<p align="center"><a href="Home">English</a> · <b>한국어</b></p>

# PassPort (패스포트)

**마감과 면접이 겹칠 때, 지금 결정할 일부터**

구직 마감일이 정해진 취업 준비생을 위한 개인 에이전트입니다. 새 메일·공고·일정이 들어올 때마다 구직 목표와 남은 시간, 이미 약속한 일정을 확인하고, **결정이 필요한 일에만** 근거와 초안을 갖춘 다음 단계를 승인 카드로 내밉니다. 나머지에는 조용히 있고, 왜 조용했는지만 기록합니다.

**2026 LangChain Personal Agent Hackathon** 출품작 · **LangChain Deep Agents** 기반 · 팀 *알아서할게*

![PassPort 첫 화면](https://raw.githubusercontent.com/langchain-hackathon-team/career-pipeline-agent/main/docs/assets/landing.jpg)

## 한 장면으로 보기

12월 18일로 제안받은 면접이 다른 회사 과제 기간(12/15–19)과 겹쳤습니다. PassPort는 과제 기간을 피해 가능한 시간 세 개를 찾고, **다른 회사 이름을 밝히지 않는** 조율 회신을 준비합니다. 승인 전에는 아무것도 보내지 않고, 보내기 직전에 받는 사람과 초안을 코드가 다시 확인합니다.

## 한눈에 보기

| | |
| --- | --- |
| 판정 | 세 가지뿐: **ACT**(다음 단계 제안), **DEFER**(보류), **SILENT**(알림 제외, 사유만 기록) |
| 누가 판단하나 | 정답이 하나인 것(중복·날짜·충돌·여력)은 코드, 맥락에 따라 달라지는 것(적합도·전략·문장)은 에이전트, 외부 행동은 모두 사람이 승인 |
| 최종 평가(3차) | **63/66**, 목표 지표 8개 모두 충족, 판정 정확도 **17/17**, 불필요한 알림 **0건** |
| 장기 운용 비용 | 메인 호출당 입력 **−35%**, 30일 전체 토큰 **−24%**, 날짜가 지나도 증가 없음 |

## 추가 기능: 이력서 작성

채용공고를 고르면 등록한 이력서에서 공고와 겹치는 키워드와 경험을 찾아, 소개와 경험 문장을 공고에 맞게 다듬도록 돕습니다.

- **원문을 바탕으로 제안:** 키워드마다 이력서의 몇 번째 줄에서 나왔는지 보여 주고, 직접 고친 문장의 수치가 원문과 다르면 내려받기를 막습니다.
- **문체 4가지:** 기존 말투 유지, 성과 중심, 간결한 문체, 기술 중심.
- **문장마다 사용자가 선택:** 원문 유지, 제안 채택, 직접 수정 중에서 고릅니다. 실제 에이전트 모드에서는 AI 재작성도 쓸 수 있습니다(API 비용 발생).
- **내려받기:** 한 줄 소개, 경험 초안, 수정 내역을 ZIP 파일 하나로 받습니다. 원본 이력서와 제출용 초안은 바뀌지 않습니다.

첫 화면의 **이력서 작성** 버튼을 누르면 API 키 없이 가상 이력서로 체험할 수 있습니다.

## 위키 페이지

| 페이지 | 내용 |
| --- | --- |
| [문제와 목표](Problem-and-Goals-ko) | 사용자, 문제, 제품 목표, 제품 원칙 10가지 |
| [성공 지표](Success-Metrics-ko) | 성공·실패 정의, 지표 목표치, 평가 계층 |
| [가드레일 정책](Guardrail-Policy-ko) | 개입·보류·침묵 기준, 승인(HITL) 정책, 코드와 에이전트의 경계 |
| [아키텍처](Architecture-ko) | Deep Agents 구성, 서브에이전트, 파일시스템으로서의 workspace, 폴더 구조 |
| [평가 결과](Evaluation-Results-ko) | 1→3차 점수, 지표, 비용·지연, LangSmith trace가 있는 핵심 실행 기록 9건 |
| [장기 운용 문맥](Long-Running-Context-ko) | 30일치 이력이 쌓여도 입력 토큰이 늘지 않게 한 방법 |
| [실행 안정성](Execution-Stability-ko) | 승인 후 재개·재시도, 로그 손상, 호출 제한 |
| [시작하기](Getting-Started-ko) | 설치, 데모 실행, 대표 시나리오 재현 |

## 팀

| 팀원 | 담당 |
| --- | --- |
| [임도유](https://github.com/DoyuIm) | PM, 메인 에이전트와 실행기 |
| [나호성](https://github.com/BBuSang) | 데이터, 세션과 사용자 화면 |
| [전민기](https://github.com/SoleMin) | 서브에이전트와 판단 규칙 |
| [이선주](https://github.com/addiescode-sj) | 기획, UX, 에이전트 평가와 개선 |

## 링크

- [저장소](https://github.com/langchain-hackathon-team/career-pipeline-agent) · [README](https://github.com/langchain-hackathon-team/career-pipeline-agent/blob/main/README.md)
- [LangChain Deep Agents 문서](https://docs.langchain.com/oss/python/deepagents/overview)
- [대회 페이지](https://aifactory.space/ko/competitions/9326)

> 이력서 작성은 앱에서 체험할 수 있는 추가 기능이며, 이번 평가와 제출 범위에는 포함하지 않았습니다.
