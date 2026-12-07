<div align="center">

# Huge — AI 1차 채용면접 자동화 플랫폼

**채용공고 등록부터 AI 음성 면접, 자동 평가, 결과 리포트까지 한 번에**

2026.10.27 – 2026.11.27 · 5인 팀 프로젝트 (Team AIIT) · 메가스터디 AI 캠퍼스 최종 프로젝트

[📁 팀 원본 저장소](https://github.com/Jiwoong-im98/Final_project_team) · [🌐 포트폴리오](https://jiwoong-im98.github.io/)

</div>

> 이 저장소는 팀 프로젝트의 **핵심 내용만 골라 정리한 요약본**입니다.
> 전체 소스코드(`huge/`)와 작업 이력은 [팀 원본 저장소](https://github.com/Jiwoong-im98/Final_project_team)에 있습니다.

---

## 1. 프로젝트 소개

기업의 **1차 채용면접을 자동화**하는 플랫폼입니다. **실제 기업이 채용에 사용하는 것을 기준으로** 처음부터 설계했습니다.

- **기업(관리자)**: 채용공고를 AI로 작성하고, 지원자의 면접 답변·점수·리포트를 확인하고, 지원자를 비교해 다음 전형 대상자를 정합니다.
- **지원자**: 공고에 지원하고 이력서를 올린 뒤, AI 면접관과 음성으로 면접을 보고 결과를 받습니다.
- **로컬 AI 모델만 사용**: 지원자 개인정보가 외부 API로 나가지 않도록 LLM·STT·TTS·OCR을 모두 자체 서버(Docker)에서 실행합니다.

## 2. 서비스 흐름

```mermaid
flowchart TB
    A[채용공고 등록<br/>AI 초안 작성] --> B[지원 · 동의]
    B --> C[이력서 PDF<br/>AI 항목 정리 · OCR]
    C --> D[질문 10개 구성<br/>RAG]
    D --> E[환경 점검<br/>카메라 · 마이크]
    E --> F[AI 음성 면접<br/>TTS 질문 → 음성 답변 → STT]
    F --> G{꼬리질문<br/>필요?}
    G -- 예 --> F
    G -- 아니오 --> H[코딩테스트<br/>선택]
    H --> I[자동 채점<br/>루브릭 · 근거 확인]
    I --> J[결과 공개<br/>리포트 · 알림]
```

## 3. 주요 기능

| 구분 | 기능 |
|---|---|
| 채용공고 | AI 공고 초안 생성, 평가 기준(루브릭) 설정, 게시·마감 |
| 지원 · 이력서 | 개인정보 동의, 이력서 PDF 분석 → AI 항목 정리, 필요 시 OCR |
| 질문 구성 | 공고·이력서·회사 정보로 지원자별 질문 10개를 RAG로 생성, 실패 시 예비 질문으로 대체 |
| AI 면접 | TTS로 질문을 읽어 주고, WebSocket으로 음성을 받아 STT 자막 표시, LLM이 꼬리질문 판단 |
| 코딩테스트 | 격리된 실행 환경에서 코드 실행, 테스트케이스 기반 채점 |
| 평가 · 판정 | 문항별 AI 점수 + 근거 문장 확인, 총점과 합격 여부 계산, 결과 이유 작성 |
| 관리자 | 지원자 목록·상세(답변 원문·음성·녹화), 지원자 비교, 대시보드, 예비 질문 관리 |
| 예외 처리 | 화면 이탈 경고, 장애 시 중단·이어가기, 동시 면접 상한 |
| 보안 | 민감 정보 AES-256-GCM 암호화 저장, 보관 기간 지난 데이터 자동 삭제 |

## 4. 시스템 구성

```mermaid
flowchart TB
    U[브라우저] --> FE[frontend<br/>Next.js · TypeScript]
    FE --> API[api<br/>FastAPI · WebSocket<br/>LangGraph 면접 진행]
    API --> W[worker<br/>Celery · 채점 · 알림]
    subgraph Infra[저장소]
        PG[(PostgreSQL<br/>pgvector)]
        RD[(Redis)]
        OBJ[(RustFS<br/>파일 저장소)]
    end
    subgraph AI[AI 서버 · 로컬 실행]
        RT[llm-rt<br/>llama.cpp · Qwen3-4B · GPU]
        EV[llm-eval<br/>llama.cpp · Qwen3-8B · CPU]
        STT[stt<br/>faster-whisper]
        TTS[tts<br/>Supertonic]
        EMB[embed<br/>BGE-M3]
        OCR[ocr<br/>PaddleOCR]
    end
    API --> Infra
    W --> Infra
    API --> RT & STT & TTS & EMB
    W --> EV & EMB & OCR
```

모든 서비스는 **Docker Compose** 세 묶음(infra · ai · app)으로 나눠 실행합니다. GPU 6GB 환경에 맞춰 면접 중 실시간 응답은 4B 모델(GPU)이, 채점 이유 작성은 8B 모델(CPU)이 맡습니다.

## 5. 기술 스택

| 분야 | 기술 |
|---|---|
| Backend | Python, FastAPI, WebSocket, SQLAlchemy, Celery |
| Frontend | Next.js, React, TypeScript |
| Database | PostgreSQL (pgvector), Redis, RustFS |
| AI | llama.cpp · Qwen3 (4B / 8B), LangGraph, LangChain, faster-whisper, Supertonic TTS, BGE-M3, PaddleOCR, PyMuPDF |
| Infra · Test | Docker Compose, pytest, Playwright (E2E) |
| 협업 | Git/GitHub, Notion |

## 6. 화면

| 채용공고 | AI 음성 면접 |
|---|---|
| ![채용공고](screenshots/01_채용공고.jpg) | ![AI 음성 면접](screenshots/04_AI_음성면접.jpg) |
| **이력서 확인** | **환경 점검** |
| ![이력서 확인](screenshots/02_이력서_확인.jpg) | ![환경 점검](screenshots/03_환경_점검.jpg) |
| **코딩테스트** | **관리자 · AI 공고 생성** |
| ![코딩테스트](screenshots/05_코딩테스트.jpg) | ![AI 공고 생성](screenshots/06_관리자_AI공고생성.jpg) |
| **관리자 · 지원자 상세** | **관리자 · 예비 질문** |
| ![지원자 상세](screenshots/07_관리자_지원자상세.jpg) | ![예비 질문](screenshots/08_관리자_예비질문.jpg) |

> 화면의 공고·지원자 정보는 모두 테스트용 데이터입니다.

## 7. 내가 맡은 일 — 임지웅 (팀장)

**프로젝트 관리**
- 팀장으로서 **WBS**를 작성하고 5주 동안 진행 상황을 점검했습니다.
- **파일 관리 대장**으로 설계 문서의 버전과 위치를 관리했습니다.
- 발표에서 서비스 흐름 소개(도입)와 핵심 기술·마무리를 맡았습니다.

**기획 · 설계 문서**
- **기능정의서**를 작성했습니다.
- **테스트 계획서**를 작성했습니다.
- **PRD** 부담당으로 요구사항을 검토했습니다.
- 기획 초기에는 시장조사와 와이어프레임 작업에 참여했습니다.

**개인 구현**
- 공통 설계 문서를 바탕으로 개인 구현본을 만들어 시연했습니다.
- 맡은 기능: 프롬프트 설계, STT 연동, LLM 면접 흐름, 결과 피드백

### 문제 해결 — 질문 생성 품질

- **문제**: 로컬 LLM(Qwen3 4B)이 만든 면접 질문에 일본어·한자가 섞였고, 질문 수준도 실제 면접에 쓰기 어려웠습니다.
- **처음 시도**: 프롬프트에 규칙을 덧붙였습니다. 규칙이 늘수록 하드코딩에 가까워질 뿐, 질문의 질은 그대로였습니다.
- **원인**: 질문은행에서 유사도로 질문을 가져오지 않고, 하드코딩된 프롬프트로 비슷한 질문을 끌어오는 구조였습니다.
- **해결**: 그 단계를 걷어내고, 기존 질문 예시·이력서·공고를 함께 넣는 **RAG**로 질문을 생성하는 비중을 높였습니다. 그 결과 실제 면접에 쓸 수 있는 질문을 얻었습니다.
- **배운 점**: 증상을 하나씩 막기보다, 문제가 생기는 구조를 먼저 들여다봐야 한다는 것을 배웠습니다.

## 8. 팀 구성과 역할

다섯 명 모두 **기획 → 설계 → 구현 → 테스트 → 발표**까지 프로젝트의 모든 과정을 함께 했습니다.
공통 설계 문서는 다 같이 쓰고 서로 검토했으며, 구현도 각자 진행했습니다.
그 위에서 각자 **더 큰 비중을 맡은 역할**은 아래와 같습니다.

| 이름 | 비중을 더 둔 역할 |
|---|---|
| **지웅 (팀장)** | 일정·문서 관리(WBS, 파일 관리 대장), 기능정의서, 테스트 계획서 |
| 진희 | 최종 프로그램 구현, 화면정의서, 기술 아키텍처, 테이블 정의서, 회의록 |
| 성준 | TRD, ERD, AI 아키텍처, 테스트 케이스 |
| 혜현 | 서비스 플로우차트, 시나리오 기획서, API 명세서, 관리자 매뉴얼 |
| 소현 | PRD, 사용자 매뉴얼 |

최종 시연 프로그램은 각자 만든 구현본을 비교한 뒤 진희 님 구현본으로 정하고, 팀이 함께 보완했습니다.

## 9. 문서

| 분류 | 문서 |
|---|---|
| 기획 | [PRD](docs/01_planning/PRD_v2.1.md) · [기능정의서](docs/01_planning/기능정의서_v0.7.xlsx) · [화면정의서](docs/01_planning/화면정의서_v1.1.md) · [서비스 플로우차트](docs/01_planning/서비스_플로우차트_v12.md) |
| 설계 | [기술 아키텍처](docs/02_design/기술_아키텍처_v1.5.md) · [AI 아키텍처](docs/02_design/AI_아키텍처_v1.9.md) · [API 명세서](docs/02_design/API_명세서_v1.6.md) |
| 관리 · 검증 | [WBS](docs/03_management/WBS_업무관리.xlsx) · [테스트 케이스](docs/03_management/테스트케이스_v0.7.xlsx) |

문서는 팀 공통 기준본을 최종 구현에 맞춰 고친 개정본입니다.
