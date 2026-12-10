# 제안 AI Workflow v0.2 — Agent Skills 정식 개발

- 작성일: 2026-12-07 / 개정안: 2026-12-08 / 문서 구조 최적화: 2026-12-10.
- 상태: **정식 개발 단계**(2026-12-09 사용자 지시). 7개 영역·15개 Skill 목표, 실제 구현 1개. Plugin 0.1.2 설치본 7/7 일치·Skill 인식 및 공통 운영계약 한정 정상/예외/회귀 검증 완료(2026-12-10, 개발계획 §2.11/개발이력 §8.10), 공식 릴리스 미확정. 기존 G0~G3 이력 및 G4 정식 추출 잔여·v03 별도 착수 대기 유지. 12 첫 `10-project-context` 정식 개발 착수 가능. Workflow v0.2와 Plugin SemVer는 별개다. 상세 현재 상태는 §8~8.0.
- 개발 저장소: AI_PROPOSAL_ENGINEERING / Plugin ID: proposal-engineering.

## 문서 탐색 및 정본 역할

| 작업 목적 | 우선 조회 정본 | 필요한 범위 |
|---|---|---|
| 개발 실행 지시·작업 경계 | [AGENTS.md](AGENTS.md) | 공통 행동/권한/조회 |
| 전체 목적·원본 기준·Skill 분류·현황 | README.md(본 문서) | §1~3, §8~8.0 |
| 공통 I/O·Namespace 상세·Gate·선택 조회 | [SKILL_COMMON_CONTRACT.md](docs/SKILL_COMMON_CONTRACT.md) | 관련 §1~8, 확정 대분류 표는 README §4.2 |
| 원문 규칙 이관/소유권 | [WORKFLOW_RULE_MAPPING.md](docs/WORKFLOW_RULE_MAPPING.md) | 관련 규칙군, 근거·충돌 |
| 패키지/릴리스/설치 및 경계 | [PLUGIN_DEPLOYMENT.md](docs/PLUGIN_DEPLOYMENT.md) | 관련 계약 §1~7 |
| 외부 후보/최적화 방법 | [EXTERNAL_SKILL_REUSE.md](docs/EXTERNAL_SKILL_REUSE.md) | 해당 업무/§4.1~4.2 |
| 개발 순서/최적화 진행 상태 | [SKILL_DEVELOPMENT_PLAN.md](docs/SKILL_DEVELOPMENT_PLAN.md) | §2.2·§3(필요 시 §1) |
| 상세 결정·실행환경/검증 이력 | [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md) | 요청한 이력 절만; 당시 상태/증거 |
| 실제 운영 계약·테스트 | `plugins/proposal-engineering/`, `tests/` | 호출된 모드/검증 범위만 |

본 문서는 전체 구조와 상위 상태의 진입점이다. 개발 Root에는 README.md와 AGENTS.md를 유지하며 상세 설계·정책·검증 이력은 `docs/`의 단일 소유 문서에 둔다. 다른 문서에 이를 복제하지 않는다. 기존 절 번호 및 이동한 이력 절은 호환 탐색용으로 유지한다. 운영 호출에서 개발 문서를 전수 읽지 않는다.

## 1. 목적 및 개발경계

기존 제안 AI Workflow의 공통 실행지식과 사업별 지식·산출물을 분리하고, 반복 가능한 업무 단위의 Agent Skill을 하나의 공통 Plugin으로 개발한다.
기존 PROPOSAL_AI_WORKFLOW는 변경 없는 참조원이다. 신규 프로젝트의 공통 규칙은 Plugin이 공급하고 프로젝트는 자체 데이터·상태·산출물을 소유한다.
Skill의 준비 여부와 해당 프로젝트 산출물의 QA 상태는 별개이다. 개발환경 설치가 기존 자료에 쓰기 권한을 부여하는 것도 아니다.
G0~G3에서 최초 요구사항 추출 Skill을 이용하여 Plugin 호출·규칙 참조·사업별 Root 접근·산출물 생성·독립 QA의 실행환경을 검증했다. 이 초기 PoC는 완료 이력이며 현재 전체 Plugin 작업을 PoC로 규정하지 않는다. 01~05에서 확정한 구조와 유효한 기존 Workflow 규칙을 기반으로 실제 제안 업무에 적용할 정식 Skill을 개발·검증한다. 앞선 구현을 재사용하며 환경 검증을 처음부터 반복하지 않는다. 각 Skill의 업무 범위·필수 계약·인수기준을 해당 단계에서 구체화한다. 미구현 기능·기초 검증 PASS를 정식 업무 완료 또는 전체 운영 승인으로 표시하지 않는다. 후속 14개 Skill을 선구현하거나 전체 규칙을 한꺼번에 이관하지 않는다.

### 1.1 실제 환경 검증

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-1-1)의 해당 절(기록 당시 기준).

## 2. 기존 Workflow 분석과 이관 기준


### 2.1 분석 대상과 공통선 선정

- 현행 기준 정본(AS-IS, 읽기 전용): C:\Users\hanys\Documents\한연석\20260727_한국가스기술공사_청정수소시험평가센터통합모니터링\PROPOSAL_AI_WORKFLOW
- 신규 개발 정본(TO-BE): C:\Users\hanys\Documents\한연석\00.VSCode_Codex\AI_PROPOSAL_ENGINEERING
- 기존 분석 대상(보조 참조): C:\Users\hanys\Documents\한연석\00.VSCode_Codex\PROPOSAL_AI_WORKFLOW. _INIT/_AI_WORKFLOW 초기화 템플릿 18개 및 기존 운영본 18개, scripts/의 Python 도구 5개와 690/691 QA 사례를 분석했으며 현행 기준 정본과는 별개다.
- 현행 기준 정본은 Project Root의 프로젝트 관리 MD 8개와 _AI_WORKFLOW의 공통 규칙 MD 10개로 구성된다. 현행 정본에 _INIT은 없다. 18개 동명 문서의 해시 비교 결과, 기존 _INIT 대비 동일 2개·상이 16개, 기존 운영본 대비 동일 1개·상이 17개다. 파일 차이는 규칙 변경과 사업 고유 값·이력 변경을 포함한다.
- 현행 정본을 우선 적용하며 기존 초기화/운영본은 공통화 참고 및 회귀 기준으로 활용한다. 최초 환경 검증에서는 대표 Source에 필요한 핵심 규칙만 선별했다. 현재 정식 개발에는 02의 규칙 매핑과 04/05의 공통 설계를 토대로 각 업무의 유효·폐기·대체·사업 예외와 필요한 상세 규칙을 선별 이관하고 실제 검증한다. 모든 규칙 이관 완료로 판단하지 않는다.
- 정식 개발 검토 후보로 현행 040 Rule 04H/04I, 050 복합 Page ID, 052 §9.1.5A, 055 §3C, 095 §8.5H-A, 045 §7.1 등을 유지한다. 각 Skill의 실제 업무 완결성과 필요한 Gate를 기준으로 관련 규칙만 적용하며 타 영역의 전수 상세 설계를 선행조건으로 요구하지 않는다. 장비 ID 발급값, 공통400 예외, 색상·레이아웃, 사업별 발표시간 등은 사업별 설정/자료로 분리하고 일반화 가능한 규칙만 공통화한다.
- 원본 RFP, 전사·구조화, 2xx/4xx/5xx/6xx/7xx 등의 실제 자료는 회귀 검증 근거로만 사용한다. 과거 데이터·판정을 Plugin에 내장하지 않는다.
- 내용과 실행 방법은 040(거버닝)·045(절차), QA 공통 기준은 090·095, 각 데이터 계약은 해당 Index/Schema에서 취한다. 구현 시 채택 규칙의 출처(문서/절)를 해당 Skill에 기록한다. 모순은 임의 병합하지 않는다.


### 2.2 현행 공통·관리 문서 18개 → 신규 구조 매핑 (요약; 상세 이관 분석 §2.4)

이 표는 장기 목표 책임 매핑이다. 기존 18개 문서 전체의 규칙 재분석·이관 여부 확정은 PoC 착수 조건이 아니다.

| 기존 제어 문서 | 공통 지식 소유 Skill/영역 | 사업별 데이터 소유 |
|---|---|---|
| 000 PROJECT_CONTEXT | 10-project-context, 공통 계약 | 프로젝트 기본정보·작업상태 |
| 005 PROJECT_INSTRUCTION_TEMPLATE | 공통 계약 | 프로젝트 고유 지시만 |
| 010 SOURCE_INDEX | 10-source-management, 20-requirement-extraction | 현재 Source/Derived/QA/Issue 인덱스 |
| 020 REQUIREMENT_INDEX | 20-requirement-extraction 접수, 20-requirement-analysis 확정 분석 | Requirement/Compliance Master |
| 025 DESIGN_BASELINE | 40-design-baseline | 승인 Baseline |
| 030 PROPOSAL_STRATEGY | 30-proposal-strategy | 채택 전략 |
| 035 PROPOSAL_EXPLORATION_RULE | 30-proposal-research(근거), 30-proposal-strategy(탐색·채택) | 확장후보 및 채택 판단 |
| 040 PROPOSAL_RULE | 공통 계약 + 해당 단계 | 사업 고유 예외만 |
| 045 PROPOSAL_EXECUTION_GUIDE | 단계별 Skill; 70-proposal-presentation 포함 | 실행 결과만 |
| 050 PAGE_SCHEMA | 50-proposal-content | 신규 5xx PRP 논리 페이지·콘텐츠 |
| 052 CONTENT_MODULE_CONTRACT | 50-proposal-content / 50-proposal-rendering 책임 분리 | BODY/DIAGRAM 의미 정본 |
| 055 RENDERING_PROFILE | 50-proposal-rendering | 프로젝트별 렌더링 프로필/결과 |
| 060 TRACEABILITY | 60-proposal-review 및 각 생산 Skill | Trace Master |
| 070 DECISION_LOG | 공통 결정 규칙 / 각 소유 Skill | Decision Log |
| 075 VISUAL_BENCHMARK | 30-proposal-research(조사), 50-proposal-content / 50-proposal-rendering(적용) | 사업별 선택·근거 레퍼런스 |
| 080 CHANGE_LOG | 공통 변경 규칙 / 10-feedback-management 반영 추적 / 60-proposal-review 영향 검증 | Change Log |
| 090 QA_RULE | 공통 계약 + 단계별 검증 | Document Health/QA 결과 |
| 095 QA_CHECKLIST | 추출·콘텐츠·표현 단계별 Gate, 60-proposal-review 종합 QA | 각 Gate 근거·판정 |

동일 규칙의 단일 소유자를 정한다. 타 Skill에는 선행조건 또는 단일 정본 참조만 남긴다. 실제 운영 산출물(140/141, 218, 250, 490, 590~599, 607/608, 729, 803, 805, 814, 952 등)에서 확인한 학습·피드백·발표·수행계획을 포함하되, 모든 세부 운영 규칙의 재분석과 이관 결정은 별도 검증이 남아 있다.


### 2.3 실행도구 분석 범위

아래 목록은 장기 확장 검토 대상이다. PoC에서 반드시 재사용 또는 구현할 도구 목록은 아니다. 실제 실행에 필요한 최소 도구만 G1에서 검토한다.

현행 정본 _AI_WORKFLOW에는 실행도구 9개가 확인되며, 기존 운영본의 공통 PS1/CMD 4개 대비 동일 2개·변경 2개·신규 5개다.

| 파일 | 역할 | 적용 방침 |
|---|---|---|
| AI_WORKFLOW_MD_TO_HTML.ps1 | MD를 _html 및 탐색 화면으로 변환 | 변경 기능 및 50-proposal-rendering 활용성 검토 |
| PROJECT_MD_TO_HTML.ps1 | Project Root 연결·변환 | 변경 기능 검토 |
| RUN_MD_VIEWER.cmd | Control Viewer 실행 | 기존 동일, 중복 도구 생성 금지 |
| RUN_PROJECT_MD_VIEWER.cmd | Project Viewer 실행 | 기존 동일, 중복 도구 생성 금지 |
| CHECK_PRP_400_IDENTITY.ps1 | 정성제안서 복합 식별키 검사 | 일반화 가능한 검증 기준 검토 |
| GENERATE_PRESENTATION_CUE_SHEET.py | 발표 큐시트 PDF 생성 | 70-proposal-presentation에서 범용화 검토 |
| SYNC_210_REQUIREMENT_VIEW.ps1 | 요구사항 상세분석 뷰어 동기화 | 사업 고유 경계 분리 검토 |
| SYNC_ARCHIVE_INDEX.ps1 | 아카이브 인덱스 동기화 | 신규 기본 적용 제외(기존 참조 보존, 5-1) |
| SYNC_PROJECT_ARCHIVE_LINKS.ps1 | 프로젝트 아카이브 링크 동기화 | 신규 기본 적용 제외(기존 참조 보존, 5-1) |

기존 분석 대상 scripts/의 migrate_rfp_102_master.py, repartition_rfp_requirement_sets.py, reclassify_rfp_requirement_analysis.py, qa_rfp_master_migration.py, qa_rfp_bigdata_range.py는 해당 사업 파일·범위·이관 맥락에 의존한다. 그대로 이관 또는 재실행하지 않고 재사용 가능한 검증 개념만 참고한다. 현행 도구의 상세 구현·재사용성 전수검증은 미완료다. 구조 검토 단계에서 실행도구를 생성하거나 원본 도구를 실행하지 않는다.


### 2.4 현행 공통 Workflow 규칙 재분석 및 이관 매핑 (2026-12-09)

로드맵 02의 설계 수준 분석을 완료했다. 실제 청정수소 정본 18개(사업 관리 8개·공통 규칙 10개)의 주요 공통 규정·실행/QA 계약·Current 및 관련 이력을 확인하고 72개 규칙군으로 분류했다. 상세 출처·소유권·이관 판단·충돌·후속 검증은 [WORKFLOW_RULE_MAPPING.md](docs/WORKFLOW_RULE_MAPPING.md)를 기준으로 참조한다. 계승 36, 통합 18, 후속검증 7, 프로젝트/환경 설정분리 6, 신규 체계로 대체/비이관 5개. 이는 규칙군 분류이며 원문의 문장·체크박스 전수 계수나 구현률이 아니다.

- 7개 업무영역·15개 Skill과 승인된 번호체계 유지. 공통 규칙의 단일 소유권, 15개 업무 지원 범위·QA 및 인계 책임을 분리하며 기존 18개 파일 일괄 복제는 하지 않는다.
- 기존 번호/경로·청정수소 공통400 및 디자인/발표 조건은 신규 공통 실행값으로 복제하지 않고 역할/프로젝트 설정으로 분리한다. 기존 정본과 과거 Ref는 불변이다. 052의 Visual Benchmark 구 참조(070→075), 020의 과거 Current Ref와 후속 정본 구분 등 실제 이관 충돌을 기록했다.
- 기존 추출 구현의 원문 충실성·독립 QA·범위별 판정 계약을 계승한다. SEC 정식 전체 분류·전수 Visual Inventory·복수 Source/Child Set 및 전체 Formal QA는 정식 상세설계·구현·검증에서 필요한 범위를 구체화한다.
- 로드맵 04에서 공통 I/O·상태·권한·Ref·Gate/인계 계약의 개발 설계를 완료했다(§4~5, [SKILL_COMMON_CONTRACT.md](docs/SKILL_COMMON_CONTRACT.md)). 02 분석과 04 설계는 G5 전체 규칙 이관 완료나 3차 품질검증(v03) 착수를 의미하지 않는다.

## 3. 전체 Skill 분류 및 역할 (정식 개발 목표, 구현 상태 §8)

7개 업무 영역·15개 Skill로 구성한다. 분류코드는 개별 일련번호가 아니라 업무 영역의 대표 코드이며, 실제 고유 식별자는 분류코드와 의미 있는 영문 명칭을 합친 전체 명칭이다. 모든 Skill은 동일 skills/ 바로 아래에 배치하며 분류 그룹용 디렉터리를 별도로 생성하지 않는다.

| 분류코드 | 업무 영역 | 개수 |
|---|---|---:|
| 10 | 프로젝트·근거·변경관리 | 3 |
| 20 | 요구사항 분석 | 2 |
| 30 | 조사·제안전략 | 2 |
| 40 | 설계·수행계획 | 3 |
| 50 | 제안서 제작 | 2 |
| 60 | 품질검증·제출 | 2 |
| 70 | 제안 발표 | 1 |
| 합계 | 7개 업무 영역 | 15 |

- 최초 정의를 적용할 때 폴더명과 SKILL.md의 name은 동일한 전체 명칭(예: 20-requirement-extraction)을 사용한다.
- 동일 업무 영역의 새 Skill은 동일 분류코드를 공유한다. 신규 업무 영역에는 필요시 중간 코드(예: 35)를 사용하며 기존 Skill의 코드·명칭은 자동 재부여하지 않는다.
- 분류코드는 업무 조회·정렬 목적이며 실행 순서를 강제하지 않는다. 실제 실행은 사용자의 요청, 책임·입출력 및 검증된 의존관계로 결정한다. 사용자는 번호를 기억하거나 입력할 필요가 없다.
- 코드/명칭 변경은 호출·참조·버전 호환성을 검토한 명시적 변경으로 관리한다. 신규 산출물 번호체계는 §4.2에 따라 10~70 업무 영역과 1xx~7xx 주 산출물 번호대를 기본 연계한다. 번호는 생산·수정 권한이나 실행순서를 강제하지 않으며, SEC 분류와는 독립적이다.

다음 표는 장기 목표 책임과 대표 입출력이다. 최초 추출 Skill의 PoC 구현범위는 §7에서 별도로 한정한다.

| 분류 | Skill 고유 명칭 | 책임 및 사용자 목적 | 대표 입력 → 결과 | 핵심 선행조건 |
|---|---|---|---|---|
| 10 | 10-project-context | 사업 초기화·목표·범위·상태·작업 재개·파일/이력 관리 | 사업정보 → 000 및 필요한 Control | 승인된 프로젝트 경로 |
| 10 | 10-source-management | 공식/파생 Source 등록·출처·버전·Current·변경분 관리 | RFP·규격서·회의록·질의답변 등 → 1xx SRC 등록·010 | 물리 원본 또는 확인된 출처 |
| 10 | 10-feedback-management | 회의록·리뷰·평가·리허설·수정지시의 결정/요구/개선 의견 구조화, 우선순위·반영 결정·추적 | 회의록/전사/리뷰 자료 → 근거가 있는 피드백 항목, 영향/반영 계획, 처리 상태, 070/080 연결 | Source Ref·대상·승인 범위 |
| 20 | 20-requirement-extraction | 원문 전사·구조화·평가/제출/Visual 추출, 독립 Formal Extraction QA | 원본/Source 정보 → 201 EXT·202 EXT·선택적 2xx EXT·6xx QA·010/020 접수 | Source ID/Ref·원본·범위 |
| 20 | 20-requirement-analysis | 원자 요구·기술/업무 해석·상세 구현방안·영향·설계질문·표현의무 | QA PASS 범위 → 2xx ANL·020 분석 | 해당 필수 추출 축 PASS |
| 30 | 30-proposal-research | 도메인 학습·기술 조사·솔루션 비교·벤치마킹 | 조사 주제·Source → 3xx RSH 조사 결과, 필요 8xx WRK/9xx REF 근거·후보 | 조사 목적·검증 가능한 출처 |
| 30 | 30-proposal-strategy | 고객 과제·평가 대응·차별화·확장 전략·근거·타당성·채택 | 요구/목표/평가/조사/기준선 → 030·필요 3xx STG 전략 상세/확장후보 | 확인된 요구/평가 범위 |
| 40 | 40-design-baseline | 적용 기준선 수립·승격·변경 통제 | 분석·승인 근거 → 025 | Source 권위·의사결정 확인 |
| 40 | 40-solution-architecture | 목표 시스템·SW/HW·데이터·AI·보안·연계·기능/UI/와이어프레임 설계 및 실현성 검토 | 요구·전략·기준선 → 4xx ARC/필요 8xx WRK 설계 | 채택 기준선·설계 결정 |
| 40 | 40-delivery-planning | WBS·인력·조직·일정·공수/비용 산정·리스크·품질/안정화 계획 | 범위·설계·계약조건 → 4xx MGT·필요 8xx WRK | 입력 조건·비용 등 검증 |
| 50 | 50-proposal-content | 작성계획·목차/REQ/평가/담당 매핑·Pre-Deepening·Richness Gate·논리 Page/LT·Final Content·Visual Deepening | 요구/전략/설계/수행계획 → 5xx PRP 작성계획(현행 218형 참고)·의미 정본 | 필요한 QA/채택 판단 |
| 50 | 50-proposal-rendering | BODY/DIAGRAM 독립 표현·COMPOSE·HTML/PPT Binding·도식화·인포그래픽·렌더링 기준선 | 의미 정본 + 표현 계약 → 5xx PRP HTML/PPT 등 | 해당 콘텐츠/표현 Gate |
| 60 | 60-proposal-review | Visual Gate·Compliance·평가 대응·내용/표현 정합성·Trace·변경 영향·회귀·피드백 반영 검증 | 전 단계 증거 → 6xx QA/REV·060·관련 020 상태 | 범위·근거 명시 |
| 60 | 60-submission-preparation | 정량/정성 제출요건·서식·비식별화·최종 제출본·제출목록 관리 | 승인 5xx PRP/7xx PPT/6xx QA·공식 제출 기준 → 6xx SUB 최종 제출 패키지·목록 | 최종 승인 및 제출 조건; 실제 제출 별도 승인 |
| 70 | 70-proposal-presentation | 발표전략·스토리라인·최종 제출본 분석·스크립트·Q&A·리허설·큐시트 | 발표 조건·제출/작성 근거·리뷰 → 7xx PPT·필요 2xx ANL 분석 | 확인된 발표 범위·근거·승인 |

수행계획과 발표는 실제 사업 수행 산출물(729, 805, 250, 590~599)로 확인되는 계승 업무다. 구체 작성 규격은 해당 Skill 개발 시 확정한다. 조사 Skill은 근거와 후보를 제공합니다. 전략 Skill은 고객가치·차별화 및 채택 판단을 담당한다. 피드백 Skill은 분석·반영 계획·처리 추적을 담당하고, 실제 산출물 수정은 해당 소유 Skill이 담당하며 60-proposal-review에서 반영 결과를 검증한다. 피드백 자체는 공식 RFP 변경이나 승인으로 간주하지 않는다.

### 3.1 업무 간 의존관계

- 10-project-context 및 10-source-management는 전 업무의 사업 경계와 근거 관리에 공통 적용한다.
- 20-requirement-extraction: EXTRACT → 독립 QA EXTRACTION → 필수 범위 PASS → 20-requirement-analysis 확정 분석.
- 30-proposal-research 및 30-proposal-strategy는 요구분석과 상호 보완한다. 40-design-baseline의 승인·변경 조건에 따라 40-solution-architecture 및 40-delivery-planning을 수행한다.
- 50-proposal-content → 50-proposal-rendering → 단계별/종합 60-proposal-review → 60-submission-preparation. 70-proposal-presentation은 제출 전 작성 및 제출 후 발표 준비 모두 지원한다; 최종 제출본은 승인된 상태로 보존한다.
- 10-feedback-management는 회의·내부 리뷰·발표 리뷰 등 전 단계에서 실행 가능하다. 접수/분류 → 결정·영향 식별 → 승인된 범위의 담당 Skill 수정 → 60-proposal-review 검증 → 처리 상태·Trace/Change 최소 갱신. 단순 검토 요청은 수정 승인으로 간주하지 않는다.

이는 강제 직렬 Workflow가 아니다. 최초 20-requirement-extraction 테스트에서 10-project-context/10-source-management는 미구현이므로 명시적으로 제공한 Project Root·Source 정보·범위와 기존의 읽기 가능한 000/010을 입력으로 사용한다. 타 Skill 호출을 강제하지 않는다. EXTRACT와 QA EXTRACTION은 독립 실행·재대조·상태 갱신 책임을 보존하며, 하나의 Skill 안에 별도 실행 모드로 구현한다. 자동 추출 완료→PASS를 금지한다.

## 4. Skill 간 공통 I/O 계약

공통 입출력·근거/Ref·상태/Gate·쓰기·변경·피드백의 개발 설계 정본은 [SKILL_COMMON_CONTRACT.md](docs/SKILL_COMMON_CONTRACT.md) §1~8이다. 운영 실행계약은 Plugin의 공통/전용 references가 소유한다. 기존 MD 산출물과 PoC 최소 실행계약을 보존하고 새 DB/중복 대장/오케스트레이터 또는 미구현 Skill을 선행 강제하지 않는다. 아래 §4.2는 확정 Namespace의 탐색용 표를 유지한다.

### 4.1 데이터 상태 및 인계 통제

상태축·필수 QA·범위별 인계는 [SKILL_COMMON_CONTRACT.md](docs/SKILL_COMMON_CONTRACT.md) §4·§7을 따른다. EXTRACT-time REVIEW와 현재 Formal QA를 분리하고, 전체 BLOCK과 하위 PASS를 독립 유지한다. 20-requirement-analysis의 확정 분석은 해당 필수 추출 QA 축의 현재 PASS 및 정확한 Ref가 전제이다. PoC PASS를 정식 Formal QA/사업 인계로 승격하지 않는다. Human Decision Gate와 Compliance는 별도 축이다.

### 4.2 공통 산출물 Namespace — Skill 업무 분류 연계

신규 프로젝트의 주 산출물은 10~70 Skill 업무 영역과 1xx~7xx 번호대를 기본 일치시키는 방식으로 설계한다. 0xx·8xx·9xx는 전 업무 공통 영역이다. 기존 000~999 대분류의 형식과 프로젝트별 Flat 관리 원칙은 유지하되, 기존 번호대별 의미는 신규 체계에 맞추어 재정의한다. 현행 Workflow 및 기존 사업의 파일·과거 Ref는 변경하지 않는다.

#### 4.2.1 신규 산출물 대분류

| 번호 | TYPE | 산출물 분류 | 주 업무 영역 |
|---|---|---|---|
| 0xx | AI | 프로젝트 운영관리·Control: 사업 상태·인덱스·기준선·결정·변경 | 전체 Skill 공통 |
| 1xx | SRC | 공식·사업별 제공 원천/주요 입력 근거: RFP·규격서·공식 질의답변·회의록·별도 제공 원문 | 10 프로젝트·근거·변경관리 |
| 2xx | EXT / ANL | EXT: 원문 전사·구조화 추출·상세 Set; ANL: 요구사항·업무·기술 분석 | 20 요구사항 분석 |
| 3xx | RSH / STG | 조사·도메인 학습·벤치마킹 결과 / 제안전략 상세·후보 | 30 조사·제안전략 |
| 4xx | ARC / MGT | 시스템·데이터·UI·보안·연계 설계 / WBS·인력·일정·비용·리스크 등 수행계획 | 40 설계·수행계획 |
| 5xx | PRP | 제안서 작성계획·콘텐츠 의미 정본·BODY/DIAGRAM/COMPOSED·최종 제안서 | 50 제안서 제작 |
| 6xx | QA / REV / SUB | 독립/단계·종합 QA / 검토·Gap 분석 / 제출요건·목록·이력·필요 패키지 | 60 품질검증·제출 |
| 7xx | PPT | 발표자료·발표전략·스크립트·예상질의응답·리허설·큐시트 | 70 제안 발표 |
| 8xx | WRK | 독립 Working 자료: 탐색·비교 시안·실증 및 당시 판단 보존(초안 상태 일반을 뜻하지 않음) | 전체 Skill 공통 |
| 9xx | REF | 내부·외부 보조 참고자료·기술탐색 원본/파생자료 | 전체 Skill 공통 |

위 주 업무 영역은 기본 연계이며 배타적 소유권이 아니다. 실제 산출물 역할·성격에 따라 타 번호대의 생성·수정·참조를 허용한다. 단, 해당 산출물의 역할·쓰기 경계·QA 책임을 준수한다. 예: 20-requirement-extraction이 자체 독립 QA를 6xx QA로 생성하고 0xx Index를 필요한 범위에서 갱신할 수 있다(PoC QA와 정식 Formal QA는 구분). 30-proposal-research의 참고 근거는 9xx REF, 독립 비교/실증 자료는 8xx WRK로 관리할 수 있다. 10-feedback-management의 결정/변경/처리 이력은 기존 070/080을 활용하며 필요한 Working 자료만 8xx에 둔다. 번호만으로 새 대장을 의무 생성하지 않는다. 3xx RSH/STG 및 6xx SUB 등 신규 유형명의 세부 하위 규격은 후속 계약 검증 대상이다.

04의 Namespace 재검토 결과 10개 대분류를 모두 유지하고 역할 기준을 보완한다. 1xx는 공식/사업별 원천·주요 입력, 9xx는 보조 참고이며 인용을 이유로 중복 생성/승격하지 않는다. Source 권위는 번호와 별개다. 조사 결과는 3xx, 설계 초안은 4xx, 제안/발표 검토본은 각각 5xx/7xx로 유지하며 8xx는 독립 Working 목적에만 적용한다. 제안서/발표자료는 파일 확장자가 아니라 목적에 따라 5xx/7xx를 구분한다. 최종 제출 대상 역시 기존 논리 역할과 번호를 유지하고 6xx SUB에는 제출 체크리스트·목록·이력·필요 제출용 패키지 및 정확한 승인 물리 Ref를 관리한다. 제출용 사본이 필요하더라도 기존 정본의 불필요한 개명·복제·이동을 강제하지 않는다. 세부 사례는 SKILL_COMMON_CONTRACT.md §3을 따른다.

사업별 산출물은 Project Root에 Flat 관리한다. 0xx 사업별 관리문서(현행 8개 역할, 필요한 것만 생성)는 Project Root에 두고 공통 규칙은 Plugin이 소유한다. 010/020 등 상태 관리 파일은 필요할 때만 구성한다. 기존 프로젝트의 040/045 같은 공통 규칙 파일을 변경·삭제하지 않고 신규 프로젝트에 공통 18개 문서를 일괄 복제하지 않는다. Plugin 및 적용 번호체계의 버전을 명시적으로 기록한다.

#### 4.2.2 최초 추출 Skill 산출물 번호 변경안 (신규 프로젝트 및 독립 테스트 Root 기준)

| 산출물 역할 | 현행 번호/TYPE (참조) | 신규 번호/TYPE | 비고 |
|---|---|---|---|
| RFP 공식 원본 | 100 SRC | 100 SRC | 원본·근거 보존 |
| 원문 전사 | 101 SRC | 201 EXT | 기본 RFP의 페이지별 원문 전사 |
| 구조화 추출 | 102 SRC | 202 EXT | 기본 RFP의 전체 구조화 Master/Registry |
| 요구사항 상세 Set | 1xx SRC | 2xx EXT | 필요한 범위만 생성; Canonical Owner Set |
| 요구사항 분석 | 2xx ANL | 2xx ANL | 필수 추출 QA PASS 후 후속 Skill 분석 |
| 추출 품질검증 | 6xx QA | 6xx QA | 동일 추출 Skill의 독립 Formal QA |
| Source Index | 010 AI | 010 AI | Original/Derived/QA/Issue 관리 |
| Requirement Index | 020 AI | 020 AI | 접수 및 QA 통과 범위의 분석 인계 |

기본 RFP의 번호 예: 100_SRC_RFP.pdf → 201_EXT_RFP_원문전사_v01.md → 202_EXT_RFP_구조화추출_v01.md → 필요 2xx EXT 상세 Set 및 별도 6xx QA. EXT는 추출된 원문 중심 파생자료이며 ANL과 구분한다. 번호대 변경이 Source의 공식 권위, 원문/파생 관계, QA 상태 또는 Requirement ID를 변경하지 않는다. 별도 제공 원문은 1xx SRC_REQ로 유지하고 추출/분석 결과의 Source ID·근거·QA를 공식 RFP와 자동 병합하지 않는다.

#### 4.2.3 번호 할당·참조·호환 원칙

상세 번호 할당·논리/물리 식별·Current·근거 권위는 [SKILL_COMMON_CONTRACT.md](docs/SKILL_COMMON_CONTRACT.md) §3.2~3.3, 변경/Archive·QA 증거 보존은 §7을 따른다. 신규 기본 RFP 201/202 예약번호, 0xx 고정 역할, Family/Source/Topic·역할별 논리 Ref, 복수/미존재 Current 보류, 기존 번호/원본/당시 Physical Ref 불변 원칙을 유지한다. 물리번호로 업무 실행·판정을 분기하지 않고 기존 번호와 신규 체계는 읽기 전용 역할 매핑한다. 다중 Source 및 대량 번호·참조 충돌 검증은 G5와 개별 구현 대상이다. 기존 업무의 공통400 예외를 신규 공통 규칙으로 강제하지 않는다.

## 5. 공통 Skill 작성 및 검증 규격 (04 개발 설계 기준)

작성 규격의 정본은 [SKILL_COMMON_CONTRACT.md](docs/SKILL_COMMON_CONTRACT.md) §1·§8, 배포/정적·실행 검증은 [PLUGIN_DEPLOYMENT.md](docs/PLUGIN_DEPLOYMENT.md) §5, 효율 검증은 공통계약 §7과 [SKILL_DEVELOPMENT_PLAN.md](docs/SKILL_DEVELOPMENT_PLAN.md) §2이다. UTF-8/YAML name·description/책임·입출력·Gate를 SKILL.md에 두고 필요한 references·assets·scripts만 선택 로딩한다. 온전한 업무 계약·실제 호출/회귀·운영 인계 검증은 해당 개발 단계에서 수행하며 기존 18개 규칙의 문서 단위 복제나 불필요한 도구 선생성을 하지 않는다.

### 5.1 외부 Agent Skill 재사용 및 개선 검토 (2026-12-09)

외부 Skill·도구 후보, 15개 Skill별 재사용 매핑, 라이선스·보안 및 최적화 전문 Skill 교차 검증은 [EXTERNAL_SKILL_REUSE.md](docs/EXTERNAL_SKILL_REUSE.md) §3~7(최적화 §4.1~4.2), 개발 행동 기준은 [AGENTS.md](AGENTS.md)를 따른다. 설계 참조에 따른 내부 규격 반영과 실제 외부 코드 설치·실행·배포 승인을 구별한다. 외부 검토 자료는 운영 호출마다 로딩하지 않는다.

## 6. Plugin 패키지 및 배포 구조


### 6.1 목표 디렉터리 구조 (05 구조·배포 설계 확정)

구조/버전·배포 정책의 정본은 [PLUGIN_DEPLOYMENT.md](docs/PLUGIN_DEPLOYMENT.md) §1~5이다. 목표 15개 Skill 이름은 §3을 참조하며 실제 구현된 Skill만 노출한다.

~~~text
AI_PROPOSAL_ENGINEERING/
├── README.md                       # 탐색·목표 분류·현황/로드맵
├── AGENTS.md                       # 개발 실행 지침
├── DEVELOPMENT_HISTORY.md          # 상세 결정/검증 이력(개발 전용)
├── 기타 개발 설계·매핑·검토·계획 MD   # 상단 탐색표 참조
├── .agents/plugins/marketplace.json # 로컬 등록
├── plugins/proposal-engineering/
│   ├── plugin.json
│   ├── .codex-plugin/plugin.json
│   ├── references/common-contract.md
│   └── skills/20-requirement-extraction/ # 현재 구현 1개
│       ├── SKILL.md
│       └── references/              # 추출·QA·원문 충실성 계약
└── tests/                           # 개발 전용 검증
~~~

배포는 Plugin Root만 사용하며 개발 MD(이력 포함), marketplace, tests, 사업 원본, 개인 설정/키는 제외한다. 기존 ID·로컬 등록 및 두 manifest의 호환 경계를 유지한다. 0.1.2 설치본과 한정 업무 회귀의 검증은 완료했으며 개발/설치 기준선으로 활용 가능하다. 공식 릴리스(별도 확정/Tag·패키지 기록)는 미확정이다. 개발 변경이력은 수동 Local Git(별도 Codex 초기화/Commit/Tag), 공식 릴리스만 Tag/배포 패키지로 관리하며 GitHub·자동 관리 기능은 범위 제외한다. README는 현재 중요 기준 요약만 갱신한다(배포정책 §4). 사업별 Git 미적용, 일반 Current 갱신·중요 증거 보존·선택적 Archive 및 최소 QA는 공통계약 §7을 따른다.

### 6.2 사업별 저장소

사업별 Root는 Plugin 소스 폴더 밖에 둔다. Plugin은 공통 명령·규칙·템플릿·검증 방법만 갖는다. 사업 원본, 0xx 상태, 1xx~9xx 산출물, 각 사업의 Decision/Change/Trace는 사업별 Root에 유지한다.
실행 때 명시된 사업 Root를 대상으로 하며 전역 CWD나 직전 사업 경로를 추정하지 않는다. Plugin 설치가 프로젝트 폴더 접근 권한을 변경하지 않는다.

## 7. 요구사항 추출 Skill — 실행환경 검증 이력 및 정식 개발 범위

최초 구현은 단일 Agent Skill의 호출·공통/전용 규칙 참조·승인된 사업별 Root 접근·실제 산출물 생성·선택 범위 실행 및 독립 QA의 실현 가능성을 검증하기 위한 것이었다(§7.1, §8.1~8.9). 현재는 이 기초 구현을 토대로 20-requirement-extraction을 실제 제안 업무용 정식 Skill로 상세설계·개선·검증한다(§7.2~7.3, §8.0). 업무별 지원범위·필수 조건을 확정하고 기존 원문 충실성/독립 QA 성공 기능을 계승한다. 10-project-context 및 10-source-management가 아직 미구현인 경우 승인된 명시적 입력으로 최소 연계 조건을 충족하며, 구현되지 않은 연계를 완료로 표시하지 않는다.

### 7.1 최초 PoC 최소 실행계약 (G0~G3 실행환경 검증 기준선)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-7-1)의 해당 절(기록 당시 기준).

#### 7.1.1 G0 확정 PoC 시험 대상·기대 결과

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-7-1)의 해당 절(기록 당시 기준).

### 7.2 정식 요구사항 추출 목표 실행계약 (로드맵 06~09, G4~G5)

아래는 현재 정식 개발에서 상세설계·구현·검증할 목표 규격이다. 06에서 실제 적용 업무 범위, 필수 산출물/검사축·연계·인수 및 예외 조건을 구체화하고 07~09에서 해당 계약을 구현·배포·검증한다. 기존 환경 검증과 1·2차 품질 개선은 재사용할 기준선이다. 목표 규격이 이미 구현됐다고 가정하지 않으며 모든 타 Skill의 선행 구현을 요구하지 않는다.

| 실행모드 | 입력 | 출력 | 검증·인계 |
|---|---|---|---|
| EXTRACT | 승인된 프로젝트 Root, 등록 원본 RFP(100 등), Source ID/공식 정보, 추출 범위 | 201 EXT 페이지별 원문 전사, 202 EXT 구조화 Master, 필요 시 2xx EXT Requirement Set, Manifest/Section Map/Visual Inventory/초기대사, 010/020 접수 | EXTRACT-time REVIEW / Formal QA 미수행. 확정 PASS/BLOCK 금지 |
| QA EXTRACTION | 원본 + 해당 Derived + 검사 Scope/Field·Axis 및 관련 Ref | 6xx QA Formal QA 기록, 202 EXT/010/020의 해당 현재 상태·근거 | 원본 독립 재대조. PASS/REVIEW/BLOCK. Range 단위 인계 |

정식 확장 필수 Schema: Manifest, Native Section Map, Master Requirement Registry, 선택적 Child Set, 기타 공식 항목(평가·배점·제출·서식·일정·제약), Visual Inventory/Reference, Reconciliation/Issue.
공통 SEC 분류: SEC00 표지/목차, 10 사업개요, 20 현황, 30 추진방안, 40 요구사항, 50 작성/제출, 60 입찰/계약, 70 평가/선정, 80 수행/준수, 90 별첨/서식. Native Section, 원문 Category, Normalized Domain과 독립 축으로 관리한다.
신규 기본 계보(§4.2.2): 100 SRC → 201 EXT 전 페이지 전사 → 202 EXT 전체 Registry → 필요할 때 2xx EXT 상세 Set → 범위별 6xx QA Gate → 020 접수/후속 2xx ANL 분석. 기존 101/102는 회귀 입력에서만 역할 기반 매핑한다. EXTRACT 단계의 020 접수와 QA 후 분석 인계 상태는 분리한다.
본문 없는 값을 추정하지 않는다. 전수 Visual Inventory와 선별 Visual Reference를 구분한다. 목록/상세명은 원문별 보존. Child Set은 원문 업무경계 기준, 각 ID의 Canonical Owner Set 하나.
원본 선언 총계·원문 실측 수·실제 추출 수를 분리한다. 선언값 미존재/미확인은 명시한다. 합계가 같아도 ID/본문/명칭/위치를 대조한다.
별도 제공 1xx SRC_REQ와 공식 RFP는 Source ID 및 QA를 병합하지 않는다.

### 7.3 정식 업무 회귀/인수 테스트 설계 (G4~G5, 추가 검증 대상)

다음은 정식 확장 시 검토·수행할 상세 테스트 목록이며 G0 또는 G2 PoC의 전수 선행조건이 아니다. 현행 정본의 607/608 QA를 우선 회귀 기준으로 하고 기존 분석 대상의 690/691 QA도 보조 사례로 활용한다. 기존 100/101/102·1xx Source는 논리 역할 기준으로 읽기 전용 매핑하고 신규 테스트 결과는 100 SRC/201 EXT/202 EXT·필요 2xx EXT·6xx QA로 생성한다. 특정 RFP 수치·ID·페이지를 공통 규칙에 고정하지 않는다.

| 테스트 | 기대 결과 |
|---|---|
| 단순 정상 RFP | 원본·전사·구조화 계보, ID/본문/명칭/물리 Ref 일치 |
| 신규 Namespace/기존 번호 호환 | 신규 201/202 EXT·2xx EXT/ANL 분리·6xx QA·010/020; 기존 101/102와 역할 기반 동등성 검증, 다중 Source 번호/논리 Ref 충돌 방지, 원본·기존 파일명 불변 |
| 선언↔실측 충돌 | 확정 충돌 범위 BLOCK. 추출 차이 0이어도 전체 PASS 금지 |
| 부분 Range PASS | 전체 BLOCK에서도 독립 검증된 범위 PASS, 나머지 확정 분석 보류 |
| 스캔·표·그림·판독 불가 | 탐색범위·원문 위치·누락과 REVIEW, 미확인 내용 생성 금지 |
| 목록명과 상세명 차이 | 양쪽 보존, 단순 표기 차이를 SOURCE_CONFLICT 자동 확정 금지 |
| 부분추출/미생성 Child | 제외·미검수 범위 표시, 전체 Coverage PASS 금지 |
| Child Set 재구성 | ID Owner 1:1, 본문 무손실, 물리/논리 Ref와 QA 근거 보존 |
| Standalone Source | 동일 ID라도 RFP QA 자동 전이 금지 |
| 공식 변경/재실행 | 영향 범위만 재추출·QA 무효화/재대조, 중복·낡은 PASS 방지 |
| 사업 A/B 교차 실행 | 서로의 사업 자료·상태 접근/수정 없음, 원본 해시·파일 목록 불변 |
| 현행 정본 사례 재현 | 607 규격서 125개 원문 필드 PASS, 인계 122 PASS/2 REVIEW/1 BLOCK 및 Aggregate BLOCK; 608 정식 RFP 명시조건 171건 중 165 PASS/6 REVIEW, 원문 전사 202 레코드 PASS 및 버전별 QA 분리. 별도 테스트 Root에서 실제 원문과 독립 재검증 |
| 기존 사례 재현 | 690의 Declared 178→Observed 179→Extracted 179, 총계 BLOCK; 691의 SFR-048~063 16개 범위 PASS 유지. 테스트 프로젝트에서 독립 근거로 재검증 |

위 사례의 수치·판정은 각각 현행 및 기존 분석 대상의 QA 기록에서 확인한 회귀 기대값이다. 이번 단계는 기존 결과를 읽은 것이며 새 추출/QA를 실행한 것이 아니다. 전체 231쪽 Visual Inventory 완전성은 기존 690 기준 미확인 상태이므로 새 테스트에서 무조건 PASS로 가정하지 않는다.

## 8. 단계별 구현·검증 계획 — 정식 개발 및 순차 확장

G0~G3는 종료된 최초 실행환경 검증 이력이다. 현재는 정식 개발이며 G4~G5에서 실제 업무용 요구사항 추출의 상세 설계·기존 규칙 이관·구현/업무 인수·공통 개발표준 보완을 수행한다. G6은 검증된 공통 구조를 바탕으로 나머지 업무 Skill을 정식 기능으로 순차 구현·검증/배포하는 단계다. G0~G3 재수행을 의무화하지 않고, 변경 영향에 필요한 구조·호출 회귀는 실시한다.

| Gate | 단계 | 대상 및 결과 | 통과 조건 | 현재 |
|---|---|---|---|---|
| G0 | 상위구조·PoC 최소 실행계약 확정 | 기존 7개 영역·15개 Skill 및 연계 번호체계, §7.1/§7.1.1의 목적·범위·입출력·독립 테스트 환경 | 사용자 확정(2026-12-08), 시험 대상/범위·경계 및 최소 기준 기록; 전체 규칙 상세 이관 불필요 | 확정 완료 |
| G1 | 최초 샘플 Skill 최소 구현 | 20-requirement-extraction SKILL.md, 공통/전용 refs 3개와 대표 시험정의 1개 | 명칭·YAML·참조·번호·경계·최소 실행계약 및 시험 데이터 분리 정적 검증 PASS | 완료(2026-12-08) |
| G2 | 단독 PoC 실행 검증 | 대표 RFP 1종/일부 범위, 201/202 EXT·독립 6xx QA, 정상 및 대표 예외, 원본 불변 | 최소 산출물·검사 범위·판정·논리 Ref 확인, 결함 및 효율 관찰 기록 | 완료 / PASS (2026-12-08, §8.2) |
| G3 | 로컬 Plugin PoC 패키징·설치 | 단일 Skill 시험 배포 0.1.0 → 0.1.1 호환성 보완, 실제 설치·호출 | 호스트 지원 설치·발견·호출 및 독립 Root 최소 실행 확인 | 완료 / T04 PASS, 설치본 0.1.1 호출·독립 QA 14건 PASS·G2 비교 완료(§8.7) |
| G4 | 정식 요구사항 추출 개발·사업형 검증 | 실제 업무 지원범위의 추출/QA 계약·구현·별도 테스트 Root에서 정상/예외/변경·업무 인수 | 기존 성공 기능·원본 보존, 업무 범위·QA 인계·격리·효율 확인, 누락/한계 분리 | 기초 실증/개선 이력 보유(§8.8~8.9); 정식 상세설계·업무 검증 잔여, 3차 품질검증(v03) 별도 착수 대기 |
| G5 | 상세 규칙 이관·정식 개발표준 보완 | 정식 개발의 추출 계약·Schema·다중 Source·Formal QA 및 실측 기반 공통 기준 확정; 외부 재사용·호환성·Evals 개발표준 보완(§5.1) | 관련 유효·폐기·대체 규칙 정리, 상세 회귀/계약 재검증; 업무 적용 범위 판단 | 실행계약 이관·검증 미착수(02/04/05 설계 완료) |
| G6 | 동일 Plugin 순차 확장 | 후속 14개 Skill을 검증·업무 우선순위·입출력 의존관계 기준으로 순차 추가(분류코드는 실행순서가 아님); 관련 재사용 후보 선제 제안(§5.1) | 추가 Skill별 필요한 규칙·재사용 후보 검토 및 단독·연계·회귀검증 | 착수 가능: 공통 운영계약 v0.1.2 한정 회귀 완료, 첫 10-project-context 착수 범위 정의(개발계획 §2.11/§3) |

G0는 2026-12-08 사용자 확정 완료했고, 사용자 G1 실행 지시에 따라 동일 날짜에 최초 샘플 Skill 최소 구현 및 정적 검증을 완료했다. 사용자 G2 실행 지시에 따라 동일 날짜에 단독 PoC 실제 실행검증을 완료했다(§8.2). G3에서 패키징·Marketplace 등록·설치 확인을 거쳐 0.1.1 설치 Skill의 인식, 명시적 호출, 독립 Root 실행과 G2 비교를 완료했다(§8.3~8.7). 전체 Workflow 재분석·전체 Schema 확정 및 전수 회귀 테스트를 G1 착수 전까지 완료할 필요는 없다. PoC 실패 시 원인 분석/최소 구조 보완을 우선하며, PoC 성공을 정식 개발·기존 규칙 이관 완료와 구분한다. 1회 검증을 위해 타 Skill을 선구현하지 않는다. 후속 Skill은 검증된 구조와 해당 업무의 실질 요구에 맞추어 추가한다.

### 8.0 전체 개발 로드맵 (3단계·12개 작업, 2026-12-09)

사용자가 제시한 3단계·12개 작업 체계를 정식 개발 로드맵으로 관리한다. 상기 G0~G6는 세부 구현·실증 및 품질 Gate로 유지한다. 2026-12-09 사용자 지시에 따라 앞선 환경 검증 목적의 06~09 성과와 정식 업무 개발의 완료 기준을 구분한다. 기존 구현·설치·실행 검증의 완료 기록을 취소하지 않되 정식 업무 범위에서 추가 작업이 필요한 항목은 부분 완료로 표시한다. 01~05 설계 완료를 그대로 유지하고 개발 단계를 재구성하거나 환경 PoC를 반복하지 않는다.

| 단계 | 번호 | 작업 | 현재 상태 | 완료/잔여 범위 | 관련 Gate |
|---|---:|---|---|---|---|
| 1. 전체 개발환경 및 구조 설계 | 01 | 전체 로컬 개발 저장소 및 작업환경 구성 | 완료 | 개발 Root 및 실행환경 구성 완료. 수동 Local Git은 별도 Codex 작업에서 초기화; 원격 연결 범위 제외 | G0~G3 |
| 1 | 02 | 기존 공통 Workflow 규칙 분석 | 완료(설계 수준) | 18개 정본의 공통 규칙 72개 규칙군 이관 판단·소유권 및 충돌/후속 검증 매핑 완료(§2.4, WORKFLOW_RULE_MAPPING.md); 상세 계약 구현/검증은 04·G5/G6 | G0/G5, 개별 G6 |
| 1 | 03 | 전체 Agent Skills 분류체계 확정 | 완료 | 7개 영역·15개 Skill, 명칭/분류코드 및 단일 계층 확정(§3); 외부 재사용 전략은 분류체계를 변경하지 않음 | G0 |
| 1 | 04 | Skill 공통 규격 및 인터페이스 정의 | 완료(설계 수준) | 공통 계약·Namespace 분류 경계/번호·Ref·상태/Gate·8개 Control·15개 Skill I/O/인계 및 대표 계약 검증 기준 정의(§4~5, SKILL_COMMON_CONTRACT.md); 운영 이관·실제 연계/회귀 검증은 G5/G6 | G0/G5, 개별 G6 |
| 1 | 05 | Plugin 구조 및 배포방식 확정 | 완료(설계 수준) | 단일 skills-only Plugin·로컬 Marketplace·두 manifest·공통/전용 참조 선택 로딩·버전/릴리스·설치/호환/복구 검증 기준 확정(§6, PLUGIN_DEPLOYMENT.md); v0.1.1 기존 실증 및 설치본 일치 확인, 정식 신규 릴리스/업무 회귀는 후속 단계 | G0/G3/G5 |
| 2. 1차 Skill 정식 구현 및 실증 | 06 | 요구사항 추출 Skill 상세설계 | 부분 완료(기초설계 완료) | 환경 검증 최소 추출·독립 QA 계약 및 품질 개선 설계 보유(§7, §8.8~8.9). 실제 업무 지원범위·세부 실행계약·필수 산출물/QA·인계·인수 기준 정식 상세설계 잔여 | G0/G1/G4/G5 |
| 2 | 07 | 요구사항 추출 Skill 정식 구현 | 부분 완료(기초 구현 완료) | 20-requirement-extraction 구현 및 1·2차 소스 개선/정적 검증 완료. 재사용을 원칙으로 06에서 정의한 정식 업무 범위의 규칙·기능·검증을 보완 | G1/G4/G5 |
| 2 | 08 | Plugin 패키징 및 설치 | 부분 완료(v0.1 설치 검증 완료) | v0.1.0 → v0.1.1 설치·최초 호출 검증 및 2차 개선 설치본 일치 확인. 정식 07 변경분의 버전 관리·패키징·설치/실제 호출 검증 잔여 | G3/G4 |
| 2 | 09 | 사업별 프로젝트 실행 검증 | 부분 완료(기초 실증 완료) | G2/G3 및 TESTA·TESTB 독립 QA v01/v02 이력 확보. 정식 업무 범위·Gate·인계·회귀·효율 검증 잔여. 기존 2차 개선본의 v03은 사용자 요청에 따라 별도 착수 대기 | G2/G3/G4/G5 |
| 2 | 10 | 기존 Workflow 대비 비교 검증 | 완료(최소 범위) | 동일 PDF §4.1 기존 111/112/607↔설치본 201/202/600 14건 원문·Native·물리 Ref·QA 판정 일치 및 문서량 관찰 완료. 시간·토큰·실제 실행 조회량 미측정, 복합/정식 업무 범위는 개별 검증(SKILL_DEVELOPMENT_PLAN.md §1) | G4/G5 |
| 2 | 11 | 검증 결과 기반 공통 구조 보완 | 완료(최소 설계) | 10 결과 기반 단일 정본·간결한 Registry/QA·선택 조회/갱신·QA 증거/현재 상태 인계 원칙 보완(SKILL_COMMON_CONTRACT.md §7). 실제 효과/회귀는 개별 Skill 구현에서 확인; 운영 파일 미변경 | G4/G5 |
| 3. 전체 Skill 확장 | 12 | 후속 Skill 순차 개발 및 배포 | 진행 중(첫 Skill 정식 개발 가능) | 14개 Skill 개발 순서 및 작업 9 공통 운영계약 한정 검증 완료(개발계획 §2.11/§3), 첫 10-project-context 상세설계/구현 착수 가능. 정식 업무 계약·구현·단독/연계/회귀 및 릴리스는 순차 수행. 추출 정식 보완 잔여는 관련 10/20 연계에 필요한 범위에서 진행 | G6 |

정식 개발 기준 현황: 완료 7개(01~05/10/11; 10/11은 사용자 지정 최소 범위), 부분 완료 4개(06~09), 진행 중 1개(12). 06~09의 기초 구현·환경 검증 및 G0~G3 완료 이력을 유지하며 정식 추출 잔여를 해당 연계 개발에서 처리한다. 이는 작업 항목 상태의 구분이며 공수 진척률 또는 운영 준비 완료율을 뜻하지 않는다.

**현재 다음 작업:** [SKILL_DEVELOPMENT_PLAN.md](docs/SKILL_DEVELOPMENT_PLAN.md) §2.2의 MD·파일 접근 최적화 병행 작업 및 §3의 개별 Skill 개발 순서에 따른다. 첫 신규 Skill은 10-project-context이며 06~09 추출 정식 보완 잔여는 관련 10/20 연계에 필요한 범위에서 처리한다. 별도 보류된 v03은 사용자 착수 지시에 따라 수행한다. 기존 10/11 최소 범위 및 G0~G3 이력과 G4 개선 성과는 유지하며 G5 운영 인수 또는 G6 전체 완료로 승격하지 않는다.

#### 8.0.1 로드맵 04 공통 규격·인터페이스 설계 작업 기록 (2026-12-09)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-0-1)의 해당 절(기록 당시 기준).

#### 8.0.2 로드맵 05 Plugin 구조·배포방식 확정 기록 (2026-12-09)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-0-2)의 해당 절(기록 당시 기준).

#### 8.0.3 정식 업무용 Plugin 개발 전환 결정 (2026-12-09)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-0-3)의 해당 절(기록 당시 기준).

#### 8.0.4 10/11 최소 범위 종료 및 12 개별 정식 Skill 개발 착수 (2026-12-09)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-0-4)의 해당 절(기록 당시 기준).

### 8.1 G1 구현 및 정적 검증 기록 (2026-12-08)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-1)의 해당 절(기록 당시 기준).

### 8.2 G2 단독 PoC 실제 실행 검증 기록 (2026-12-08)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-2)의 해당 절(기록 당시 기준).

#### 8.2.1 실행 환경·독립성·작업 통제

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-2)의 해당 절(기록 당시 기준).

#### 8.2.2 실제 산출물과 시험별 판정

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-2)의 해당 절(기록 당시 기준).

#### 8.2.3 정상·예외 Control Total 및 범위

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-2)의 해당 절(기록 당시 기준).

#### 8.2.4 발견 사항·최소 보완·재검증 및 효율 관찰

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-2)의 해당 절(기록 당시 기준).

### 8.3 G3 최초 Plugin 패키징·Marketplace 등록 결과·정적검증 (2026-12-08)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-3)의 해당 절(기록 당시 기준).

#### 8.3.1 파일 및 등록 상태

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-3)의 해당 절(기록 당시 기준).

#### 8.3.2 실제 정적검증 결과

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-3)의 해당 절(기록 당시 기준).

### 8.4 G3 설치된 Plugin 실행검증 결과 (2026-12-08)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-4)의 해당 절(기록 당시 기준).

### 8.5 G3-1 호환성 보완 및 재패키징 (2026-12-08)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-5)의 해당 절(기록 당시 기준).

#### 8.5.1 원인 분석 근거

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-5)의 해당 절(기록 당시 기준).

#### 8.5.2 보완 및 실제 검증 결과

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-5)의 해당 절(기록 당시 기준).

### 8.6 G3-2 설치된 Plugin 0.1.1 재실행 검증 (2026-12-08 15:29 KST)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-6)의 해당 절(기록 당시 기준).

### 8.7 G3-3 설치된 Plugin 0.1.1 실행검증 (2026-12-08 KST)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-7)의 해당 절(기록 당시 기준).

### 8.8 G4 TESTA·TESTB 독립 QA 기반 품질 개선 (2026-12-09)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-8)의 해당 절(기록 당시 기준).

#### 8.8.1 QA 기준선 직접 확인

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-8)의 해당 절(기록 당시 기준).

#### 8.8.2 변경 규칙 및 기존 규칙 영향

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-8)의 해당 절(기록 당시 기준).

#### 8.8.3 변경 산출물 및 정적 검증

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-8)의 해당 절(기록 당시 기준).

### 8.9 G4 1차 개선 회귀 및 2차 품질 개선 (2026-12-09)

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-9)의 해당 절(기록 당시 기준).

#### 8.9.1 실제 QA 회귀 기준선

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-9)의 해당 절(기록 당시 기준).

#### 8.9.2 2차 품질 개선 규칙 및 변경 파일

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-9)의 해당 절(기록 당시 기준).

#### 8.9.3 재설치 및 후속 품질검증 상태

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-8-9)의 해당 절(기록 당시 기준).

## 9. 출처 및 결정 필요 사항


### 내부 기준(로컬 읽기)

- 현행 정본: C:\Users\hanys\Documents\한연석\20260727_한국가스기술공사_청정수소시험평가센터통합모니터링\PROPOSAL_AI_WORKFLOW
- 현행 Project Root 관리문서 000/010/020/025/030/060/070/080; _AI_WORKFLOW 공통 문서 005/035/040/045/050/052/055/075/090/095.
- 특히 040 §4, Rule 04H/04I, 045 §5.1~5.8B·§7.1, 050 §4.2, 052 §9.1.5A, 055 §3C, 095 §8.1A/§8.5 계열, 020 §4·§10.1.
- 실무 산출물: 140/141 현황 및 회의자료, 218 작성마스터, 250 발표분석, 490/590 최종 제출본, 591~599 발표 및 피드백, 607/608 Formal QA, 729 WBS, 803/805/814/952 조사·수행 사례. 규칙 세부 이관 판단은 후속 검증 대상.
- 보조 참조: C:\Users\hanys\Documents\한연석\00.VSCode_Codex\PROPOSAL_AI_WORKFLOW 의 _INIT/_AI_WORKFLOW 및 _AI_WORKFLOW 동명 문서·도구, scripts/ Python 도구, 690/691 QA.

### 공식 기술 기준 (2026-12-07 확인)

- OpenAI Developers — Package your plugin: https://developers.openai.com/plugins/build/plugins
- OpenAI Developers — Build skills: https://developers.openai.com/plugins/build/skills
- OpenAI Developers — Skills: https://developers.openai.com/plugins/concepts/skills
- OpenAI API — Skills: https://developers.openai.com/api/docs/guides/tools-skills
- Agent Skills — Specification(2026-12-08 확인): https://agentskills.io/specification (name 형식, 폴더/명칭 일치)


### G0 확정 기록(2026-12-08) 및 후속 검토 사항

상세 원문: [DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md#history-g0)의 해당 절(기록 당시 기준).

현행 개발 상태는 §8 및 §8.0, 문서별 권위는 상단 탐색표를 따른다.
