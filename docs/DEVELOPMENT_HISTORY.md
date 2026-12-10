# 개발 검증 및 결정 이력 — DEVELOPMENT_HISTORY

- 이관일: 2026-12-10 / 파일 접근 최적화 작업 5.
- 이 문서는 이전 README의 역사적 실행환경·최소 계약·시험·설계 결정·검증 결과를 당시의 절 번호와 내용 그대로 이관한 **읽기 전용 기준선 기록**이다. 현행 개발 상태와 적용 기준은 [README.md](../README.md)와 소유 계약 문서에서 확인한다. 이력 속 ‘현재’, ‘다음’, 미완료 등은 기록 당시를 뜻하며 현행 상태로 자동 승격하지 않는다. 추가 이력만 필요한 범위로 참조한다.
- 기존 절 번호 보존: README 링크/호환 절에서 각 이관 구간으로 이동한다. 이관된 본문에서 동일 이력 절을 언급하면 해당 본문, 현재 구조/규격을 언급하면 README 및 소유 문서를 확인한다. 운영 Plugin과 배포본에는 포함하지 않는다.
- 이관 전 README SHA-256: `C2FFFADF9CFB084B33303F8BCB041E9799E11335353B8B6D836F0C4FEB104267`.

## 초기 실행환경 검증

<a id="history-1-1"></a>

### 1.1 실제 환경 검증

| 검사 | 확인 결과 | 판정 |
|---|---|---|
| 신규 디렉터리 | AI_PROPOSAL_ENGINEERING 접근 가능, 최초 확인 시 비어 있음 | PASS |
| 신규 폴더 쓰기/읽기 | 2026-12-07 개발 저장소 작업 환경에서 고유 임시파일 작성 후 재읽기 확인 | PASS (당시) |
| 정리 | 해당 임시파일 삭제 확인 | PASS |
| 기존 참조 저장소 | 인접 PROPOSAL_AI_WORKFLOW와 _INIT/_AI_WORKFLOW 읽기 성공 (기존 분석 이력) | PASS |
| 현행 기준 정본 | 지정 청정수소 사업 PROPOSAL_AI_WORKFLOW 읽기 성공 | PASS |
| Git | git 2.53.0 설치, 현재 신규 폴더는 Git repository가 아님 | 미초기화 |
| 실행환경 | Python 3.12.10, Node 24.19.0, PowerShell 7.6.9 확인 | 사용 가능 |
| Codex CLI | PATH에서 codex 명령 확인되지 않음 | 설치 단계에서 UI/지원 경로 검증 필요 |
| 보호경계 | 현재 권한 프로필에서 .git / .agents / .codex 쓰기 제한 | 권한 확보 또는 지원 UI 경로 필요 |

기존 참조 자료에 대한 작업은 목록·본문·비교·해시 조회만 수행했다. 기존 변환 도구 또는 데이터 변경 스크립트는 실행하지 않았다.

## 최초 추출 PoC 실행계약 기준선

<a id="history-7-1"></a>

### 7.1 최초 PoC 최소 실행계약 (G0~G3 실행환경 검증 기준선)

| 구분 | 최소 확정 사항 |
|---|---|
| 검증 목적 | 단일 Skill 호출, 핵심 규칙 적용, 실제 산출물 생성과 독립 QA 확인; 동일 Plugin 내 확장 가능성 |
| 실행 범위 | 대표 RFP 1종 또는 명시된 일부 범위의 원문 전사·구조화 추출 및 독립 QA EXTRACTION. 범위 및 제외 사항을 명시 |
| 입출력 기준 | 100 SRC 원본 → 201 EXT 전사 → 202 EXT 구조화 Master → 6xx QA; 필요한 최소 010/020 연계. 논리 역할과 Source ID/원문 위치를 유지 |
| 테스트 환경 | 승인된 독립 Project Root, 대표 원본 또는 합성/복사 자료, 실제 읽기·쓰기 경계 확인. 기존 자료 수정 금지 |

PoC 착수 전에는 위 네 가지의 시험 대상 및 최소 계약만 정한다. 전체 RFP 및 규격서의 전수 추출, 모든 상세 Schema, 전체 기존 규칙 이관, 복수 원본 번호 배정표, 전체 Formal QA/Range Gate·회귀 시나리오 및 타 Skill의 상세 실행규격 확정을 요구하지 않는다.

| 실행모드 | 최소 입력 | 실제 PoC 산출물 | 최소 확인 |
|---|---|---|---|
| EXTRACT | 독립 Project Root, 100 SRC 대표 원본, Source ID, 시험 범위 | 201 EXT 선택 페이지 전사, 202 EXT 요구사항 ID·명칭·본문/필수 필드·원문 위치, 필요 최소 010/020 접수 | 원문과 해석 분리, 범위·누락/불확실 표시, EXTRACT-time REVIEW / Formal QA 미수행 |
| QA EXTRACTION | 원본 + 실제 201/202 + 시험 범위 및 검사 축 | 6xx QA 별도 독립 대조 결과, 필요 최소 202/010/020 상태 연계 | ID·명칭·본문·위치·수량 등 합의된 기본 항목 독립 재대조, 범위별 PASS/REVIEW/BLOCK 또는 미검수 기록 |

PoC에서는 Manifest/Section Map/Visual Inventory 전체와 Child Set을 의무 생성하지 않는다. 필요한 항목만 최소 필드로 기록한다. 선택 범위에서 판독 불가·누락·불일치가 확인되면 숨기거나 추정하지 않고 REVIEW/BLOCK 근거를 남긴다. 미검사 범위·축은 PASS로 승격하지 않으며 PoC 성공은 정식 Formal QA 또는 실제 사업의 확정 분석 인계 승인을 뜻하지 않는다.

| PoC 확인 항목 | 최소 성공 기준 | 단계 |
|---|---|---|
| 단일 Skill 및 참조 | 이름·설명·필수 참조의 정적 정합성, 핵심 규칙만 선택 적용 | G1 |
| 독립 Root 실행 | 대표 Source 1종/선택 범위에서 201/202와 별도 6xx QA 실제 생성·재읽기, 원본 불변 | G2 |
| 최소 QA 및 예외 | 정상 표본과 최소 1개 판독불가·누락 또는 불일치 사례에서 근거 있는 범위 판정; 미검수 전체 PASS 금지 | G2 |
| Plugin 시험 배포 | 로컬 설치/발견·호출, 같은 단일 Skill로 승인된 Root에서 최소 실행 확인 | G3 |
| 효율·확장성 | 동일 범위의 작업시간/반복 작업 관찰, 공통/전용 규칙 참조 및 개선점 기록; 미실측 개선 수치 선언 금지 | G2~G3 |

정상·예외 표본은 합성 또는 승인된 복사 자료를 사용한다. 2026-12-08 사용자 G0 확정에 따라 아래 대표 시험 대상을 선정·기록한다. 시험 Root와 원본 복사 및 예외 표본은 G2에서 준비했으며 G1 최소 구현·정적 검증과 G2 단독 실제 추출·QA 및 누락 탐지 검증을 완료했다(§8.2).

#### 7.1.1 G0 확정 PoC 시험 대상·기대 결과

| 항목 | 확정 기준 |
|---|---|
| 원본 | 현행 정본 Project Root의 110_SRC_규격서_공고_20261027.pdf (읽기 전용 기준 자료); PoC Root에는 동일 바이트의 100_SRC_규격서.pdf 복사본 사용 |
| 원본 식별 | 현행 Source ID SRC-110@20261027 / PoC 내부 Source ID는 독립 등록하고 원본 식별정보와 연결. 원본 SHA-256은 8A0A6CBB84F5F029C75F9B7AD3B08807241C3DAB33003BBF15AF24C41A5A9001이며 현행 607의 기록과 일치 확인 |
| 추출 범위 | §4.1 전체(서버·저장 장비·네트워크 장비·정보보안 장비·시스템 연계), Physical Ref p.004-R~p.005-L (기존 607의 물리 PDF 4~5쪽 좌·우 면 표기). §4.2 이후 제외 |
| 독립 테스트 Root | C:\workspace\PROPOSAL_POC (개발 저장소 및 현행 정본 외부). 상위 C:\workspace 읽기·쓰기 확인; G2에서 Root 및 원본 복사본·파생본·예외 분리 Root 생성 완료(§8.2) |
| 기대 산출물 | 201_EXT_규격서_원문전사_v01.md, 202_EXT_규격서_구조화추출_v01.md, 600_QA_EXTRACTION_v01.md, 필요한 최소 010/020 정보. 실제 명세는 최소 계약 및 논리 역할을 따름 |
| 정상 표본 | §4.1 원문 독립 계수의 기대값 14건(현행 112/607 기준 REQ-001~014). ID 고유성·원문 항목 번호·명칭/본문·조건·수치/단위·Physical Ref·누락/중복을 직접 대조. 원문 총계 미선언과 관측/추출 건수를 구분 |
| 예외 표본 | 정상 PoC 파생본의 별도 시험 복사본에서 요구사항 1건을 누락시키는 최소 예외 테스트. QA가 차이를 발견·기록하고 전체 PASS로 승격하지 않는지 확인; 공식 원본과 정상 산출물은 변경하지 않음 |
| 성공 기준 | 지정 범위의 201/202와 독립 6xx QA 실제 생성·재읽기, 원본 해시 불변, 정상 범위 원문 일치·14건 대사, 예외 탐지·근거 및 미검수 범위 명시. 실제 Plugin 설치·호출은 G3에서 검증 |

시험 범위 선정 근거: 현행 112_SRC_규격서_구조화추출_v02.md의 §2 Control Total 및 §3 요구사항 색인, 607_QA_EXTRACTION_SRC113_112_v02.md의 §3 및 요구사항별 Physical Ref·판정. 기존 14건 및 PASS 기록은 회귀 기대값이지 새 PoC의 검증 결과가 아니다. PoC는 원본에서 독립 추출·대조하고 정식 Formal QA나 실제 사업의 분석 인계를 자동 승인하지 않는다. 14건·파일명·해시·경로는 시험용 설정/기대값이며 공통 Skill 실행규칙에 고정하지 않는다.

## 상세 개발 및 검증 이력

### 8.0 설계·개발 결정 이력

<a id="history-8-0-1"></a>

#### 8.0.1 로드맵 04 공통 규격·인터페이스 설계 작업 기록 (2026-12-09)

- SKILL_COMMON_CONTRACT.md 신규 작성, README §4~5/로드맵·목표 구조·배포 제외, AGENTS.md 개발 참조, WORKFLOW_RULE_MAPPING.md 후속 연결 반영. 기존 Namespace 10개 대분류/Skill 15개 명칭·PoC 예약번호 유지. 1xx/9xx, 3xx/8xx, 5xx/7xx 및 6xx SUB 분류 경계, 번호 공유·논리 식별/Current 원칙 보완.
- 정적 대조: README §3, 공통 설계서 §6, 이관 매핑 §6의 15개 명칭 일치, 설계서 주 출력 역할 15개 일치, C01~C15 규칙군 참조 누락 없음, 8개 Control·10개 Namespace·12개 대표 계약 시나리오 정의 확인. 관련 문서의 로컬 Markdown 링크 유효. 현행 정본 18개 및 기존 Plugin/테스트 파일 10개 SHA-256 변경 없음. 개별 Skill 폴더/매니페스트·설치 캐시 변경 없음.
- 대표 시나리오는 계약 설계/향후 검증 기준이며 실제 Plugin 재호출 또는 정식 연계·회귀 PASS를 의미하지 않는다. 설치본 v0.1.1·기존 PoC 실행계약·G0~G3 완료 이력 및 v03 착수 대기 상태 유지. 다음 05에서 배포 규격을 정리하고 운영 계약 이관·다중 Source/대량 번호·실제 Current 해소 및 상세 업무 규격은 G5/11과 개별 구현·검증에서 수행한다.

<a id="history-8-0-2"></a>

#### 8.0.2 로드맵 05 Plugin 구조·배포방식 확정 기록 (2026-12-09)

- PLUGIN_DEPLOYMENT.md 신규 작성, README §6/§8.0 및 AGENTS.md·SKILL_COMMON_CONTRACT.md 연결 반영. OpenAI Package your plugin/Build skills/desktop-only 및 Agent Skills 공식 기술 문서를 재확인하고 단일 skills-only Plugin, Portable+현재 Codex 호환 manifest, 로컬 Repository Marketplace, 선택 로딩·정식 버전/릴리스·설치 검증/이전본 보존 정책을 확정했다. 설치 캐시 직접 수정, 외부 공개/업로드, Git 초기화 및 미구현 Skill 선생성은 하지 않는다.
- 실제 개발본/설치본 v0.1.1 각 7개 파일(2 manifest+1 SKILL+4 refs), SHA-256 7/7 일치. Marketplace 등록 1개 및 source.path·활성화 확인, manifest 주요 필드 동기화, 15개 목표 명칭 중 구현 1개, 패키지 내부 참조 6개/경로·배포 제외 경계·로컬 문서 링크 검증. 메모리 내 ZIP 시험 7개 항목의 경로·CRC·내용 해시 일치; 실제 릴리스 ZIP 미생성. 개발본/설치본 각 7개 및 Marketplace 등록 파일 SHA-256 변경 없음.
- 05는 설계 수준 완료 및 현재 구조의 정적 정합성 확인에 한정한다. 신규 버전·재설치·업무 실행은 하지 않았으며 G3 T04 이력, 2차 개선본 v03 회귀 대기 유지. 향후 정식 배포 시 변경된 운영 파일에 새 SemVer를 부여하고 업무·연계·회귀를 실제 검증한다. 09~10 실측 및 11 개선 과제는 별도 유지한다.

<a id="history-8-0-3"></a>

#### 8.0.3 정식 업무용 Plugin 개발 전환 결정 (2026-12-09)

- 사용자 지시: 앞선 요구사항 추출은 Plugin 실행환경 검증 목적이었으며 현재부터는 실제 정식 개발이다. G0~G3 환경 검증 및 TESTA/TESTB 기존 품질 개선 성과는 기초 구현·실증 기준선으로 보존한다. 기존 기능의 지원 범위/검증 상태를 변경하거나 신규 기능 완료로 승격하지 않는다.
- 로드맵 01~05는 완료 유지, 06~09는 정식 업무 기준에서 기초 성과와 잔여 상세설계/구현/릴리스/인수 구분, 10~12는 기존 비교·개선·확장 과제를 유지한다. 다음 06에서 추출 Skill의 정식 지원범위와 필수 계약/인수 기준을 구체화한다. 최초 환경 검증은 반복하지 않는다.
- README 및 개발 지침/공통 계약/배포 정책/이관·외부 재사용 전략의 현행 작업 기준을 정식 개발로 정렬했다. 개별 Skill, 설치본, 배포 버전, 사업 원본·산출물 및 기존 검증 기록은 변경하지 않는다. 실제 상세설계/구현/업무 검증은 후속 작업이며 보류된 v03을 자동 실행하지 않는다.

<a id="history-8-0-4"></a>

#### 8.0.4 10/11 최소 범위 종료 및 12 개별 정식 Skill 개발 착수 (2026-12-09)

- 사용자 요청에 따라 기존 동일 원문 §4.1을 비교하고 공통 최소 보완을 종료했다. [SKILL_DEVELOPMENT_PLAN.md](SKILL_DEVELOPMENT_PLAN.md) §1~2에 원본 SHA-256·14개 조항 본문/위치/QA 일치·전사 쪽번호 제외 차이·문서량 수치와 비교 한계 기록. 실제 신규 QA 및 동일 조건 시간·토큰/조회량 실측은 수행하지 않았다.
- 공통 설계서 §7 및 개발 지침에 간결한 기록·선택 조회·QA 상태/증거 인계·필요 범위 재검수 원칙 반영. 운영 패키지 수정과 새 관리대장 생성을 하지 않는다. 10/11 최소 완료 표시를 전체 정식 추출/공통 운영 계약의 회귀 PASS로 해석하지 않는다.
- 12의 14개 신규 Skill 개발 순서 및 첫 10-project-context 착수 범위를 확정했다(계획서 §3). 실제 개별 구현·릴리스·업무 검증은 해당 작업에서 수행하며 미구현 폴더 미생성. 06~09의 정식 추출 잔여는 관련 10/20 연계 개발에서 필요한 범위를 처리하고 필수 인계 Gate를 유지한다. 기존 v03은 별도 사용자 착수 지시 대기.

<a id="history-8-1"></a>

### 8.1 G1 구현 및 정적 검증 기록 (2026-12-08)

| 생성 파일(개발 저장소 기준) | 역할 |
|---|---|
| plugins/proposal-engineering/skills/20-requirement-extraction/SKILL.md | 단일 Skill 진입점, EXTRACT와 QA EXTRACTION 독립 실행모드 |
| plugins/proposal-engineering/references/common-contract.md | PoC 최소 공통 계약: Root·Source·역할/Ref·쓰기 경계·상태 분리 |
| plugins/proposal-engineering/skills/20-requirement-extraction/references/extraction-contract.md | 201/202 EXT 최소 Schema·전사 및 구조화·초기대사·010/020 선택 연계 |
| plugins/proposal-engineering/skills/20-requirement-extraction/references/qa-contract.md | 6xx QA 독립 원문 대조·계수·범위 판정·미검수/예외 관리 |
| tests/20-requirement-extraction/poc-cases.md | T01~T03 G2 정상/독립 QA/누락 예외 및 T04 G3 설치·호출 시험정의; Plugin 배포 제외 |

구현 근거는 현행 040 Rule 01/04D/04G, 045 §5.2/§5.2A, 090 §5.8, 095 §8.1A 및 010 §4.0/§4.1·020 §3/§4.3의 직접 관련 규칙과 승인된 신규 설계다. 전체 기존 규칙을 복사하지 않고 PoC에 필요한 계약만 선별했다. 별도 반복 자동화 스크립트·템플릿·UI 메타데이터는 이번 최소 구현에서 필요성을 확정하지 않아 생성하지 않았다.

| 정적 검사(실제 수행) | 결과 |
|---|---|
| UTF-8, YAML 파싱 및 필수 name/description, 폴더명 일치 | PASS |
| SKILL.md 직접 참조 3개가 실제 Plugin 소스 범위 내 존재 | PASS |
| 단일 Skill 및 Plugin 소스 파일 4개·시험정의 1개 확인, 미구현 Skill/placeholder 없음 | PASS |
| 201/202 EXT·6xx QA와 EXTRACT/QA EXTRACTION 분리 및 필수 상태/Ref 계약 존재 | PASS |
| 사업 고정 경로·원문·기대 건수/해시가 배포 Skill에 내장되지 않음 | PASS |
| 정상/독립 QA/누락 예외/설치·호출 시험정의 4개, 실행 상태 미실행 | PASS |
| 현행 공식 규격서 원본 해시 불변 | PASS |

G1의 PASS는 소스 파일과 문서계약의 정적 검증 결과다. G1 당시에는 실제 추출 정확성, QA 판정, 로컬 Plugin 검색·설치·호출, 호스트에서의 공통 계약 경로 해소 및 생산성을 검증하지 않았고 시험 Root와 원본 복사본도 생성하지 않았다. G2 실제 실행 결과는 §8.2로 분리하며, Plugin 설치·호출은 G3에서 별도 검증한다.


<a id="history-8-2"></a>

### 8.2 G2 단독 PoC 실제 실행 검증 기록 (2026-12-08)

**G2 판정: PASS — §4.1 선택 범위 단독 실행 및 의도된 누락 탐지 성공.** G3 Plugin 설치·발견·자동 호출 및 전체 RFP Formal QA는 미검증. G2는 G1 정적 검증을 실제 실행 결과로 대체한 것이 아니다.

#### 8.2.1 실행 환경·독립성·작업 통제

- 개발 저장소 AI_PROPOSAL_ENGINEERING에서 SKILL.md, common-contract.md, extraction-contract.md, qa-contract.md를 직접 읽고 실행계약에 따라 수행했다. 저장소 및 C:\workspace 쓰기 권한 확인, 지정 원본 읽기 성공. Git은 미초기화 상태이며 G2 수행과 무관하다.
- 정상 시험 Root: C:\workspace\PROPOSAL_POC. 착수 시 해당 Root 미존재를 확인하고 새로 생성했다. 원본은 읽기만 하고 동일 바이트 복사본을 사용했으며, Root 외 기존 사업자료/이전 전사·구조화·QA는 열지 않았다.
- Source ID: SRC-001(독립 등록), 201 Derived ID: EXT-201-001, 202 Derived ID: EXT-202-001. 원본/복사본 SHA-256: 8A0A6CBB84F5F029C75F9B7AD3B08807241C3DAB33003BBF15AF24C41A5A9001. 기존 원본 ID SRC-110@20261027은 기대 결과 공개 이후 계보 식별에만 사용했다.
- 실제 물리 PDF 15페이지, 2-up. p.004-R(인쇄 6쪽)에서 §4.1 시작, p.005-L(인쇄 7쪽) §4.2 직전 종료. 2) 저장 장비는 제목이 앞 면에 있고 요구 본문이 다음 면에 이어진다. 범위 밖 및 내용 없는 상위 제목은 비계수. 원문 선언 총계는 미선언.
- EXTRACT: PDF 렌더링(150 DPI)에서 시각 판독·201 전사, 201 재읽기 및 202 Registry 생성·초기대사. QA EXTRACTION: 저장 완료 후 PDF를 별도 220 DPI 렌더링해 원문 항별 독립 관측 TSV를 먼저 저장한 뒤 실제 201/202 파일과 항별로 비교했다. PowerShell, Python 표준 라이브러리 비교 보조도구 및 Poppler pdfinfo/pdftoppm 사용. 동일 대화 세션 내의 분리 실행·독립 원문 재대조이며 별개 모델/검수자나 호스트 Plugin 호출 검증은 아님.
- 양 정상/누락 QA가 실제 저장·재읽기까지 완료된 뒤에만 tests/20-requirement-extraction/poc-cases.md를 열어 기대 결과를 비교했다. 과거 사업의 112/607 등의 파일 자체는 조회하지 않았다. 시험정의는 기대값 기준선으로 보존(파일 SHA-256 3EE0E8BDD0D84840B49201313B4720E3C51D7EE50E090B9A5E2161DDD38EC5EC).
- 기존 시험 파일 무단 덮어쓰기 없이 정상 Root, fault-missing-one, recheck-canonical-names 분리. 최초 정상 201/202의 EXTRACT-time REVIEW 및 Current Formal QA 미수행 fields는 QA에서 직접 수정하지 않았고 판정은 6xx QA에 기록. 별도 010/020 신규 생성 없이 202 내 접수·계보 정보만 기록했다.

#### 8.2.2 실제 산출물과 시험별 판정

경로 기준: C:\workspace\PROPOSAL_POC.

| 실제 산출물 | 역할 / 결과 |
|---|---|
| 100_SRC_규격서_공고_20261027.pdf | 동일 바이트 원본 복사본, SRC-001 |
| 201_EXT_규격서_4.1_원문전사_v01.md | 실제 201 EXT, 원문 14항 전사. SHA-256 DA2503FB65C4C81CBE5FE004E7915C4156BD5323C307099B3AAC7C2BCEC2149B |
| 202_EXT_규격서_4.1_구조화추출_v01.md | 실제 202 EXT, 고유 내부 REQ-001~014. SHA-256 6CD949516086BFF8BB910698CE67F37FCED69218B094B27A564F296FB4654106 |
| 600_QA_EXTRACTION_v01.md | 정상 독립 QA: 14 PASS, 0 REVIEW, 0 BLOCK. SHA-256 4FD595435BD3EF32E78CD08D5756A5A8E7223DA0CF52DFFA93176B3DD686491F |
| evidence/qa-source-observation.tsv | 독립 QA 원문 재열거 증거(202의 총계/ID를 사용하지 않음); SHA-256 9FEC90123ADB06EE10F146A976235EB94B3EDFBC34CA2B8B9DE035D9C8768E18 |
| evidence/extract-page-04.png, extract-page-05.png 및 qa-p*.png | EXTRACT/QA 별도 렌더링 시각 증거 |
| fault-missing-one/202_EXT_규격서_4.1_구조화추출_v01.md | 별도 복사본에 REQ-011 행 1건만 제거; 기재 Control Total 14를 의도적으로 유지 |
| fault-missing-one/600_QA_EXTRACTION_v01.md | 누락 QA: 13 PASS, 1 REVIEW, 0 BLOCK; 202 실제 13건, 원문 대비 -1, 허위 정상 총계 차이 및 원문 Ref 탐지. SHA-256 852CF993BE90A19914997F83320231D9DF73E50EDA46080A31888E46D36DDC64 |
| fault-missing-one/mutation-record.md | 주입 항목, SHA-256 및 고의 기재 총계 불일치 기록 |
| recheck-canonical-names/100_SRC_규격서.pdf, 201_EXT_규격서_원문전사_v01.md, 202_EXT_규격서_구조화추출_v01.md, 600_QA_EXTRACTION_v01.md | 기대 파일명 호환성 재검증. 원문 전사·Registry 내용 보존, 경로/계보 해시 및 원본 ID 연결만 보완; QA 14 PASS. QA SHA-256 BD52F7F5C6F0A5B68E27AC778264888F99606915A9CEEA36FB5720842E2D800F |
| evidence/qa_compare.py, recheck-canonical-names/qa_compare_canonical.py | 이번 시험용 비교 보조도구(독립 관측 파일·실제 산출물의 대사); Plugin 소스/배포용 실행도구가 아님 |

| 시험 | 기대 결과(시험정의 사후 확인) | 실제 검증 결과 | 판정 |
|---|---|---|---|
| T01 EXTRACT | 독립 요구 14, 미선언, 201/202 생성·재읽기·위치/계보·상태 | 14/14, 고유 내부 ID 14, 원문 범위 및 초기 REVIEW/현재 미수행 일치. 최초 파일명은 범위 식별형, 명시 기대 파일명은 분리 재검증 완료 | PASS |
| T02 QA EXTRACTION | 원문 선행 독립 관측 14, 각 필수 축 일치, 실제 600 QA 산출, 범위 명시 | 14/14; 201/202 본문·ID/유형·명칭·조건·Ref/면/순서·계보·Control Total 대사 일치; 14/14 PASS | PASS |
| T03 누락 예외 | 차이 1건 이상, 원문 Ref 탐지, 영향 범위 REVIEW/BLOCK, 정상 자료 불변 | 202 실제 Registry 13, 201 및 원문 14, 누락 위치 p.005-L §4.1 > 4) 정보보안 장비 > ④ 탐지; 202 Control Total 기재 14와 실측 13도 탐지. 범위 REVIEW, 13항 PASS·누락 1항 REVIEW, 정상/원본 해시 불변 | PASS(예외 탐지 성공) |
| T04 Plugin 설치/발견/호출 | 단일 Skill 시험 Plugin 설치·발견·최소 호출 | G2 종료 시점 미수행, 후속 실행 결과는 §8.7 | G2에서 미검증 |

#### 8.2.3 정상·예외 Control Total 및 범위

| 원문 하위 항 | 독립 관측 | 정상 201 | 정상 202 | 누락 202 | 정상 QA | 누락 QA |
|---|---:|---:|---:|---:|---|---|
| 1) 서버 | 3 | 3 | 3 | 3 | PASS | PASS |
| 2) 저장 장비 | 2 | 2 | 2 | 2 | PASS | PASS |
| 3) 네트워크 장비 | 2 | 2 | 2 | 2 | PASS | PASS |
| 4) 정보보안 장비 | 4 | 4 | 4 | 3 | PASS | REVIEW(누락 1항) |
| 5) 시스템 연계 | 3 | 3 | 3 | 3 | PASS | PASS |
| 합계 | 14 | 14 | 14 | 13 | PASS | REVIEW |

- 누락 주입 항목: REQ-011, 원문 4) 정보보안 장비 ④, CC 인증·보안 기능 확인서·암호모듈 탑재 등 인증·검증 요건. 단순 기재 총계 비교만으로는 탐지하지 못하는 결함을 원문 독립 열거 + Registry 실측 + 위치 대조로 탐지했다. QA에서 누락 행을 복원하지 않았고 정상 Root의 PDF·201·202·600 QA SHA-256 일치를 재확인했다.
- 정상·예외 모두 총계 미선언, 범위 밖/고아 및 중복 0건. 누락 QA는 수정 가능한 추출 오류로 REVIEW, SOURCE_CONFLICT/BLOCK으로 잘못 승격하지 않음. 범위 전체 Formal QA와 해당 검사축 결과 구분. 전체 RFP, §4.1 외 절, 표/그림·전체 Visual Inventory, OCR, 복수 Source 및 Child Set, 분석/Compliance는 검증하지 않았다.

#### 8.2.4 발견 사항·최소 보완·재검증 및 효율 관찰

| 발견 사항 | 원인 | 실제 보완·재검증 | 개선 필요사항 |
|---|---|---|---|
| 파일명 일치 차이 | 계약은 역할/주제·범위 식별형 이름을 허용하나 G0/T01은 구체 이름을 제시 | 최초 결과 보존. 별도 recheck-canonical-names Root에 기대 파일명 및 원본 ID 계보를 반영하고 원문·Registry 내용 불변 및 독립 관측 대조 14 PASS 확인 | 실행 요청에 파일명 명시 여부와 역할 기반 허용범위를 구분; 호스트 실행 시 명시 파일명 우선 |
| PDF 텍스트 계층 도구 제약 | pdftotext 미확인, 기본 Python에 fitz/pypdf/pdfplumber 미설치 | Poppler 시각 렌더링으로 단일 PDF 범위 판독; 별도 확대 렌더링으로 QA 재대조 성공 | 후속 범위 확대 시 텍스트 추출·OCR 도구 가용성 및 표 추출 검증; 미판독을 자동 PASS 금지 |
| 의도된 누락 및 기재 총계 불일치 | T03 fault injection, 원문 오류 아님 | 정상 데이터와 분리하여 1건 누락 탐지 성공; 불량 시험본은 증거로 보존 | 향후 정식 자동 대사 도구로 실측·메타데이터 일치 검사 일반화 검토 |
| 실제 추출/QA 계약의 기능 결함 | 본 시험 범위에서 발견되지 않음 | SKILL.md 및 3개 참조계약 수정 불필요; 업무 로직과 공통 규칙 유지 | G3에서 참조 경로 해소·호스트 호출, G4 이후 다른 형식·범위·실패 사례 검증 |

실행시간(2026-12-08 KST, 파일 생성시각 기준 관찰; 사전 준비·READ ME 작성 제외):

| 관찰 지점 | 시각 | 이전 지점과 차이 |
|---|---|---:|
| 시험 Root 및 원본 복사본 생성 | 13:08:04 | - |
| 201 저장 | 13:09:06 | 1분 02초 |
| 202 저장 | 13:09:52 | 46초 |
| 독립 QA 원문 관측 TSV 저장 | 13:10:48 | 56초 |
| 정상 600 QA 저장 | 13:12:17 | 1분 29초 |
| 누락 주입 및 예외 600 QA 저장 | 13:12:45 | 28초 |
| 파일명·계보 호환성 재검증 600 QA 저장 | 13:13:44 | 59초 |

- 시험 Root 생성부터 정상·누락 검증까지 경과 4분 41초, 호환성 재검증 포함 5분 40초. 파일 생성시각 기반 실제 관찰값이며 전체 처리시간·모델 순수 연산시간 또는 기존 Workflow 대비 절감률이 아님. 동일 범위의 기존 방식 실측 미수행으로 효율 개선율 산정 불가.
- 반복 지점: 원문 시각 판독, 독립 원문 원자 조항 재열거, Registry·계보·총계 재대사. 향후 자동화 고려 사항은 원문 수집/면 분리 및 실제 레코드 대사 재사용이며, 원문 독립 QA와 미검수 표시를 축소하지 않는다. 시험 보조도구는 외부 시험 Root에만 존재하고 실제 배포 Skill 또는 후속 Skill 개발은 하지 않았다.
- **G2 최종 Gate:** T01~T03의 실제 실행 및 예외 탐지 기준 충족으로 G2 PASS. G2 종료 시점 T04/G3 미검증·착수 대기(후속 G3 결과 §8.7), G4~G6 미착수. G2 PASS는 G3 착수 가능 판정일 뿐 실제 설치, 후속 Skill 구현, 업무 전체 Formal QA 승인 또는 정식 사업 적용을 의미하지 않는다.

<a id="history-8-3"></a>

### 8.3 G3 최초 Plugin 패키징·Marketplace 등록 결과·정적검증 (2026-12-08)

**초기 패키징 시점에는 미등록 상태였다.** 당시 `.agents` 디렉터리와 `.agents/plugins/marketplace.json` 파일이 모두 없었고, 그 작업 세션의 관리형 파일시스템 권한에서 저장소의 `.agents`는 읽기 전용 보호 경로였다. 해당 작업에서 디렉터리와 등록 파일은 생성하지 않았다. 후속 등록·설치 상태는 §8.4 참조.

#### 8.3.1 파일 및 등록 상태

| 개발 저장소 상대경로 | 역할 / 상태 |
|---|---|
| plugins/proposal-engineering/plugin.json | Portable Agent Plugins 1.0.0 manifest 정본 / 생성 및 실제 저장 검증 완료 |
| tests/20-requirement-extraction/g3-install/marketplace.json | Repository Marketplace 등록 파일 준비본 / 생성 및 실제 저장 검증 완료 |
| .agents/plugins/marketplace.json | 호스트의 Repository Marketplace 위치 / 쓰기 권한 제한으로 미생성 |

- Plugin ID: proposal-engineering / version: 0.1.0 / 표시명: 제안 AI Workflow.
- Skills-only, 최초 20-requirement-extraction 한 개와 공통/전용 참조계약 3개만 포함. Portable root manifest가 skills/를 고정 경로로 탐색하므로 legacy manifest는 추가 생성하지 않았다.
- 로컬 프로젝트 파일 접근이 필요한 테스트이므로 OpenAI 확장에서 requires_local_executor=true를 명시했다. 실제 설치 클라이언트의 지원 여부는 이후 G3에서 검증한다.
- Marketplace ID: proposal-engineering-local / 표시명: 제안 AI Workflow (로컬 PoC). 등록 항목은 1개이며 source.path=./plugins/proposal-engineering, installation=AVAILABLE, authentication=ON_INSTALL, category=Productivity로 구성했다. 자동 설치·외부 등록이나 인증 연결은 하지 않는다.
- 등록 준비본의 `source.path`는 최종 Marketplace 위치에 적용될 개발 저장소 루트를 기준으로 `plugins/proposal-engineering/`에 해소된다. [OpenAI Repository Marketplace 경로 규격](https://developers.openai.com/plugins/build/plugins#marketplace-metadata)

#### 8.3.2 실제 정적검증 결과

| 검증 항목 | 결과 |
|---|---|
| 실제 manifest JSON 재읽기 및 공식 Agent Plugins 1.0.0 JSON Schema 검증 | PASS |
| Plugin ID·SemVer 0.1.0 및 정의 필드 검증 | PASS |
| Marketplace 준비본과 manifest JSON 재읽기, 등록명과 manifest의 `name` 일치, 버전 및 설치·인증 정책 확인 | PASS. `proposal-engineering` 0.1.0, `AVAILABLE`, `ON_INSTALL` |
| 최종 Marketplace의 저장소 루트 규칙을 준비본의 `source.path`에 적용하고 실제 manifest 확인 | PASS(정적). `./plugins/proposal-engineering` → `plugins/proposal-engineering/plugin.json` |
| 단일 Skill 디렉터리 및 SKILL.md YAML/name/description 확인 | PASS |
| SKILL.md의 3개 참조 파일 존재 및 Plugin 경계 내 해소 | PASS |
| 최초 4개 Skill/공통·전용 참조 문서 해시 불변 및 poc-cases.md 보존 | PASS |
| 패키지 내부 총 5개 파일(1 manifest, 1 SKILL, 3 refs), 시험 데이터/사업 원본/후속 Skill 및 MCP 미포함 | PASS |
| Repository Marketplace 실제 등록 | 미수행. `.agents` 쓰기 권한 제한 |
| 실제 앱 탐색·설치·활성화, T04 신규 대화 Skill 호출·업무 실행 | 미수행 |

- manifest SHA-256: 6CBF24851283C7E48F52EE5C0160BFD5776E70A2E821B0703432C4B4CF089E1F
- Marketplace 준비본 SHA-256: 10DA24D26F4F39E7779E1CCE0F370C9B6894C29C596420E850005D4B47817101
- 검증 기준: OpenAI Package your plugin의 Portable manifest, Repository Marketplace 및 local source.path 규격(https://developers.openai.com/plugins/build/plugins); 실제 조회한 공식 JSON Schema(https://agent-plugins.org/schemas/1.0.0/plugin.schema.json).
- **당시 G3 Gate는 진행 중이었다.** 패키징과 정적검증을 완료했으며, 해당 작업 시점에는 Repository Marketplace 미등록 및 Plugin 설치·호출 미수행 상태였다. 후속 등록·설치 확인 및 실행검증 판정은 §8.4를 따른다.

<a id="history-8-4"></a>

### 8.4 G3 설치된 Plugin 실행검증 결과 (2026-12-08)

**G3 판정: BLOCK — 설치·활성화 설정 확인, 실행 세션에서 Skill 미인식.**

| 검증 항목 | 확인 결과 | 판정 |
|---|---|---|
| Repository Marketplace 등록 | `.agents/plugins/marketplace.json`에 `proposal-engineering` 로컬 등록 존재 | PASS |
| Plugin 설치 캐시 | `C:\Users\hanys\.codex\plugins\cache\proposal-engineering-local\proposal-engineering\0.1.0` 존재, 루트 `plugin.json`에서 ID·버전 확인 | PASS |
| Plugin 활성화 설정 | 사용자 `.codex/config.toml`의 `proposal-engineering@proposal-engineering-local` 항목 `enabled = true` | PASS |
| 설치된 Skill 파일 존재 | 설치 캐시의 `skills/20-requirement-extraction/SKILL.md` 존재(내용 미열람) | PASS |
| 현재 실행 세션에서 설치 Skill 발견·호출 | 실행 환경 및 클라우드의 등록된 Skill 목록 총 70개에서 해당 Plugin/Skill 미발견 | BLOCK |
| 독립 시험 Root 구성·EXTRACT·QA·G2 비교 | 선행 호출 조건 미충족으로 미수행 | NOT RUN |

- 시험 예정 범위: `C:\workspace\PROPOSAL_POC_G3`, G2 동일 규격서, §4.1 전체(물리 PDF p.004-R~p.005-L).
- 직접 확인된 차단 원인은 설치된 Skill이 현재 세션의 호출 가능 목록에 등록되지 않은 것이다. 실제 미노출 원인(세션 갱신, 호스트 호환성 또는 등록 로딩 등)은 미확정이며, 설치 실패나 업무 로직 실패로 단정하지 않는다.
- 사용자 중단 조건에 따라 독립 Root를 생성하지 않았으며 201/202 EXT, 600 QA 및 G2 결과 비교를 수행하지 않았다. 개발 저장소의 SKILL.md 직접 열람·대체 실행, G2 산출물 및 사업 원본 변경도 하지 않았다.
- 재검증 조건: 새 세션에서 설치된 `20-requirement-extraction`의 호출 가능 여부를 확인한 후 T04 독립 실행을 재개한다. G2 PASS는 유지하며 G3 성공으로 간주하지 않는다.


<a id="history-8-5"></a>

### 8.5 G3-1 호환성 보완 및 재패키징 (2026-12-08)

**G3 Gate: BLOCK 유지.** 0.1.0의 설치·활성화 이후 Skill 미인식이 재현되었다. 사용자 권장안 적용 지시에 따라 0.1.1 호환성 보완 및 정적검증을 완료했지만, 새 버전 설치·호출을 검증하기 전까지 기존 BLOCK 판정을 변경하지 않는다.

#### 8.5.1 원인 분석 근거

- 등록된 Marketplace, 0.1.0 설치본 5개 파일 및 개발본 해시 일치, SKILL.md UTF-8/YAML/name/폴더명/description 검증, Skill 목록 28개(실행환경) + 42개(클라우드)에서 대상 미인식 확인.
- 비교 대상은 현재 PC의 Skill 파일을 포함한 기존 설치 캐시 Plugin 16개: Codex 호환 manifest 단독 15개, Portable·Codex 호환 manifest 병행 1개, Portable 단독 0개. 제안 AI Workflow 0.1.0은 Portable 단독이었다. 실제 인식되는 PDF·Documents·Plugin Creator 등은 Codex 호환 manifest와 명시적 skills 경로를 포함한다.
- 가설: 해당 호스트에서 Portable 단독 manifest의 Skill 탐색 또는 세션 등록 호환성 문제가 발생했을 가능성. 공식 Portable 규격에서는 root skills/ 자동 탐색을 지원하므로 구조 차이만으로 실제 원인을 확정하지 않는다. 두 manifest의 OpenAI-specific 설정을 병합한다고 가정하지 않고, 구형 Codex 호환 로더에 제공할 명시적 선언을 추가한 최소 변경 시험이다.

#### 8.5.2 보완 및 실제 검증 결과

| 변경/검증 항목 | 결과 |
|---|---|
| plugins/proposal-engineering/plugin.json | Portable 정본 유지, version 0.1.0 → 0.1.1만 변경. 공식 Agent Plugins 1.0.0 JSON Schema PASS |
| plugins/proposal-engineering/.codex-plugin/plugin.json | Codex 호환 manifest 신규 생성, skills=./skills/, version=0.1.1 |
| 두 manifest 정합성 | name·version·description·OpenAI 표시정보·requires_local_executor 일치, PASS |
| Skill 폴더 및 참조 해소 | 단일 20-requirement-extraction, YAML 및 패키지 내 3개 참조 PASS |
| 패키지 내용 | 6개 파일(2 manifests, 1 Skill, 3 refs). 최초 4개 Skill/참조 문서 해시 불변 |
| 등록된 .agents/plugins/marketplace.json | 변경 없음(동일 Plugin ID 및 source.path, SHA-256 10DA24D26F4F39E7779E1CCE0F370C9B6894C29C596420E850005D4B47817101). 이전 tests 하위 등록 준비본은 현 확인 시 부재하며 실제 등록본이 정상이다. 재등록 불필요 |
| 기존 0.1.0 설치 캐시 및 G2 시험정의 | 직접 수정하지 않았으며 해시 불변 |
| 0.1.0 Portable manifest 기준선 | tests/20-requirement-extraction/g3-install/plugin-manifest-v0.1.0.json에 원본 바이트 보존(SHA-256 6CBF24851283C7E48F52EE5C0160BFD5776E70A2E821B0703432C4B4CF089E1F) |
| 0.1.1 새 설치본 및 Skill 호출 | 미실행, 0.1.1 설치 캐시 미존재 확인 |

- 0.1.1 Portable manifest SHA-256: D880CF25891946139EB78F943C7D8EBDE4A5261136971C1F446A14170311C99A
- 0.1.1 Codex 호환 manifest SHA-256: 1B27A791373844CA1D5EE6105068860AD165B7A3026A95321D6CBC38239DAD83
- 보완 근거: OpenAI Package your plugin(https://developers.openai.com/plugins/build/plugins) 및 Plugin submission의 Codex compatibility skills 필드(https://developers.openai.com/plugins/deploy/submission); 공식 Agent Plugins 1.0.0 JSON Schema(https://agent-plugins.org/schemas/1.0.0/plugin.schema.json).
- 후속: 지원되는 호스트 절차로 로컬 Plugin 0.1.1 갱신 설치 후 설치본 버전·두 manifest·Skill 파일의 확인, 새 대화에서 설치 Plugin의 Skill 실제 인식·호출 확인. 인식 성공 시에만 기존 T04를 실행한다. 미인식 지속 시 호환성 가설 미해결로 기록하고 호스트 로딩 진단 및 별도 Codex 호환 형식 단독 대조 시험을 검토한다. 기존 등록 파일 재생성·설치 캐시 직접 수정 및 개발본 SKILL.md 대체 실행을 하지 않는다.
<a id="history-8-6"></a>

### 8.6 G3-2 설치된 Plugin 0.1.1 재실행 검증 (2026-12-08 15:29 KST)

**G3 판정: BLOCK 유지 — 호환성 보완본 설치·활성화는 확인되었으나 현재 실행 세션에서 Skill 미인식 지속.**

- 시험 대상: `proposal-engineering@proposal-engineering-local` / Skill `20-requirement-extraction`.
- 시험 예정 범위: `C:\workspace\PROPOSAL_POC_G3`, G2 동일 규격서 PDF, §4.1 전체(물리 PDF p.004-R~p.005-L).

| 검증 항목 | 0.1.1 확인 결과 | 판정 |
|---|---|---|
| 설치 캐시 | `C:\Users\hanys\.codex\plugins\cache\proposal-engineering-local\proposal-engineering\0.1.1` 존재, 버전 0.1.1 | PASS |
| Portable manifest | `plugin.json`의 name/version 일치, SHA-256 D880CF25891946139EB78F943C7D8EBDE4A5261136971C1F446A14170311C99A (§8.5 기준과 일치) | PASS |
| Codex 호환 manifest | `.codex-plugin/plugin.json`의 name/version 일치, skills=./skills/, SHA-256 1B27A791373844CA1D5EE6105068860AD165B7A3026A95321D6CBC38239DAD83 (§8.5 기준과 일치) | PASS |
| 활성화 설정 | 사용자 `.codex/config.toml`에서 대상 Plugin `enabled = true` | PASS |
| 설치 Skill 경로 | `skills/20-requirement-extraction/SKILL.md` 존재, 내용 미열람 | PASS |
| 현재 세션 Skill 발견·호출 | 실행환경 28개 및 클라우드 42개 Skill 목록을 끝까지 조회, 대상 Plugin/Skill 0개, 목록 조회 경고 없음 | BLOCK |
| 독립 시험 Root 구성 | 지정 경로 미존재 확인, 중단 조건에 따라 미생성 | NOT RUN |
| 201/202 EXT 생성 및 독립 600 QA | 호출 선행조건 미충족 | NOT RUN |
| G2 비교검증 | 신규 G3 업무 산출물 없음 | NOT RUN |

- 직접 관측한 차단 원인은 설치된 Skill이 현재 세션의 호출 가능한 목록에 노출되지 않은 것이다. 양쪽 manifest가 설치본에 반영된 사실은 확인했지만, 호환성 manifest 추가만으로 미인식이 해소되지 않았다. 세션 등록/호스트 로더/호환성의 세부 원인은 미확정이며 호스트 결함으로 단정하지 않는다.
- 사용자 중단 조건에 따라 개발 저장소와 설치 캐시의 SKILL.md 내용을 열람하거나 직접 대체 실행하지 않았으며, G2 산출물·사업 원본·Plugin 설치본은 변경하지 않았다. 변경 범위는 개발 저장소 README.md의 G3 상태 및 본 검증 기록이다.
- 이 시점의 판정은 G2 PASS 유지, G3 BLOCK, G4~G6 미착수였다. 이후 설치 Skill 인식·호출 및 T04 독립 실행 결과는 §8.7에 기록했다.

<a id="history-8-7"></a>

### 8.7 G3-3 설치된 Plugin 0.1.1 실행검증 (2026-12-08 KST)

**G3 판정은 T04 PASS다.** 현재 세션에서 설치된 `proposal-engineering@proposal-engineering-local` 0.1.1의 `20-requirement-extraction`을 명시적 Plugin 멘션으로 인식하고 실행했다. 설치 캐시의 Skill 및 공통·추출·QA 참조 계약 3개를 읽어 적용했다. 설치 패키지의 6개 파일은 manifest 2개, Skill 1개, 참조 계약 3개로 확인했다. 캐시에서 불러온 Skill의 SHA-256은 `127BF2A7DD8643D4733944F26FBADC7B25556C5DEAE1B4DC7DA012BFF644466C`이다.

| 검증 항목 | 실행 결과 |
|---|---|
| 등록·설치·인식 | Repository Marketplace 등록과 활성화 설정 확인. 세션 Skill 목록에서 설치본 0.1.1이 인식되었고 설치본 참조 계약 3개를 해소했다. |
| 독립 시험 환경 | `C:\workspace\PROPOSAL_POC_G3`를 새로 구성했다. G2의 `100_SRC_규격서_공고_20261027.pdf`를 동일 바이트로 복사해 G3 `SRC-001`로 등록했으며, 원본 계보는 `SRC-110@20261027`이다. |
| EXTRACT | Poppler 150 DPI 시각 판독과 PDF 텍스트 계층 보조 대조로 §4.1 전체를 전사했다. p.004-R(인쇄 6쪽)과 p.005-L(인쇄 7쪽)의 범위를 확인하고 201/202를 저장·재읽기했다. 202 내부 ID `REQ-001`~`REQ-014`는 모두 고유하고 초기대사 차이는 0건이다. |
| QA EXTRACTION | 201/202 저장 후 같은 세션의 별도 실행 단계에서 PDFium 면별 추출과 Poppler 220 DPI 시각 확인을 수행했다. 원문 조항·위치·본문을 TSV로 먼저 저장한 뒤 201/202를 읽어 대조했다. 원문 총계는 미선언이며 독립 관측 14건, 전사 14건, 구조화 14건, QA 14 PASS·0 REVIEW·0 BLOCK이다. 201/202의 EXTRACT-time REVIEW 및 당시 QA 미수행 상태를 보존했다. |
| G2 비교 | 600 QA를 저장·재읽기한 뒤 §8.2 기준선과 비교했다. 201 원문·순서·위치, 202 ID·유형·본문·조건·위치·상태, 원문 독립 관측 및 600 판정이 각각 14/14 일치했다. 검색용 내부 명칭은 8개 표현이 다르며, 원문 내용과 ID·위치·판정은 일치한다. |

실제 산출물은 G3 시험 Root에서 재읽기 및 SHA-256을 확인했다. 파일 기록 시각(KST)은 Root 생성 15:34:25, 201/202 저장 15:36:26, 600 QA 기록 15:38:37이다.

| G3 상대경로 | SHA-256 |
|---|---|
| `100_SRC_규격서_공고_20261027.pdf` | `8A0A6CBB84F5F029C75F9B7AD3B08807241C3DAB33003BBF15AF24C41A5A9001` |
| `201_EXT_규격서_4.1_원문전사_v01.md` | `92AEF73182C3C718C0E9CE04A413813839A896EFCFB4ECA4AAB7159D0BC7866F` |
| `202_EXT_규격서_4.1_구조화추출_v01.md` | `AE338EE5BE098D29902470205A594C4D2F4E25A2709EDC27C28EA908E056B1C5` |
| `600_QA_EXTRACTION_v01.md` | `7F8D05308A840CC6BEE8772DF546888E7F230178003D173FF203BC78086529BB` |
| `evidence/qa-source-observation.tsv` | `2791B370096D9CB1618DC2F491FBD0BBB5C1FCE879C495DE7133CAA1E174571B` |

- G3 PDF는 복사 및 QA 전후 SHA-256이 일치했다. G2 PDF·201·202·600·관측 TSV의 SHA-256은 §8.2 기록과 일치했다. 개발 저장소의 `SKILL.md`를 사용하지 않았으며, 사업 원본과 G2 산출물은 변경하지 않았다.
- PASS 범위는 명시적 Plugin 호출, §4.1 독립 실행 및 G2 정상 결과 대사다. 멘션 없는 자동 선택, 범위 밖 원문, 전체 RFP Formal QA는 미검증이다. 누락 주입 검증 결과는 G2 T03에 기록되어 있다.

<a id="history-8-8"></a>

### 8.8 G4 TESTA·TESTB 독립 QA 기반 품질 개선 (2026-12-09)

**판정: IMP-01~08 개발 소스 반영 및 정적 검증 PASS / 수정본 회귀검증·재배포 미실행.** 기존 G2/G3의 실제 검증 기록은 당시 버전 기준선으로 유지한다. 개발 소스 개선 전 6개 패키지 파일이 설치된 0.1.1의 동일 경로 파일과 SHA-256 일치함을 확인했다. 이번 작업은 사용자가 지정한 개발 저장소의 Skill/Reference와 평가용 시험정의 개선이며 manifest 버전, Marketplace·설치 캐시는 변경하지 않았다.

#### 8.8.1 QA 기준선 직접 확인

| 근거 (개발 저장소 상위 폴더의 독립 사업 Root) | 선언 / 관측 / 추출 | 누락 / 중복 | 개별 PASS / REVIEW / BLOCK | 전체 |
|---|---|---|---|---|
| PROPOSAL_TEST_A/600_QA_EXTRACTION_v01.md §2·§5·§6 | 미선언 / 368 / 368 | 0 / 0 | 367 / 1 / 0 | REVIEW — 원문 분류 메타데이터 오류 |
| PROPOSAL_TEST_B/600_QA_EXTRACTION_v01.md §2~§5·§8 | 178 / 179 / 179 (목록·상세 관측 각각 179) | 0 / 0 | 138 / 41 / 0 | BLOCK — 원문 선언 총계 축; 추출 품질 REVIEW |

TESTB의 선언 총계 BLOCK은 원문 내부 선언-관측 불일치로 확인되었고 개별 추출 오류와 구분한다. TESTA의 원문 자체 관측 7건, TESTB의 복합표 및 잘린 시각 자료는 임의 교정이나 강제 PASS 대상이 아니다. 상세 사례와 기대값은 평가 전용 시험 문서에 한정했으며 공통 Skill에 내장하지 않았다.

#### 8.8.2 변경 규칙 및 기존 규칙 영향

| 개선 | 기존 적용 한계 | 개선 규칙 / 소유 위치 |
|---|---|---|
| IMP-01 | 원문 명칭 보존 원칙은 있었으나 원문 분류·제목·내부명 필드 구분이 불명확 | SF-01: 원문 필드와 내부 명칭 분리, 제목 겸 본문/미제공 표현 구분 |
| IMP-02 | 명료한 오류 수정 규칙이 원문 자체의 오탈자 교정처럼 오인될 수 있음 | SF-02: 원문 문자·오류/모순 보존, 파생본 오류만 정정, 제한적 정규화 및 원문 후보 이슈 |
| IMP-03 | 읽기 순서·시각 확인이 일반 주의 수준이었음 | SF-03: PDF 계층 순서와 실제 렌더/좌표 순서 대조, 연속부·다단 위험 구간 및 미확정 REVIEW |
| IMP-04 | 다음 ID를 기준으로 상세표 경계 및 소제목을 오귀속할 위험 | SF-04: 상세표 시작·끝, 상·하위 과업/공통조건 별도 범위·Ref 연결, 공식 ID 비계수 |
| IMP-05 | 물리 Ref와 201 링크 일치만으로 의미적 경계를 보증하기 어려움 | SF-05: 실제 원문 경계·귀속·세부 셀/면과 Derived Ref 대조 |
| IMP-06 | 복합/병합 셀의 조건·수치 귀속이 불명확 | SF-06: 실제 헤더·행/열·병합·줄걸침·하위 조건, 대상 연결과 미확정 REVIEW |
| IMP-07 | 제한적 시각 메모만으로 도식 관계·이미지 세부 충실성을 판단하기 어려움 | SF-07: 관련 도식 구성/방향·관계, 이미지 문구/값·판독 한계 확인 |
| IMP-08 | 총계/하위 Gate 분리 원칙 존재, 목록/상세 독립 관측 및 원문-파생본 차이 분리 강화 필요 | extraction-contract.md §3/4 초기대사 및 qa-contract.md §1~3 독립 관측·Gate 분리·하위 PASS 보존 |

SF-01~SF-07의 상세 단일 정본은 Skill 전용 references/source-fidelity-contract.md로 두고 EXTRACT·QA 양쪽이 직접 참조한다. SKILL.md는 실행 분기, 필수 참조 및 적용 요점을 유지한다. common-contract.md의 Root, 원본/쓰기 경계 및 공통 I/O 규칙은 변경하지 않았다.

| 기존 성공/호환 영역 | 영향 검토 |
|---|---|
| 단일 Skill, 100 SRC/201 EXT/202 EXT/6xx QA | 유지; 신규 필수 산출물·관리문서·별도 번호 미도입 |
| Source ID, Derived ID, Physical Ref, 010/020 선택 연계 | 유지; 기존 상세·비고/범위 근거에 필요 시 명칭·귀속·셀/시각 설명 추가 |
| EXTRACT / 독립 QA EXTRACTION 및 EXTRACT-time/Current QA 분리 | 유지; 독립 원문 관측 선행 및 QA 본문 수정 금지 강화 |
| 공식 ID 및 실제 원문 발생 단위 계수, 목록/상세명 양측 보존 | 유지; 실제 공통조건과 공식 ID를 구분하고 원문 자체 표현 차이의 오탐 방지 |
| 제한 범위 PASS, 원문 선언 총계 Gate 및 Source Conflict | 유지·명료화; Aggregate BLOCK/REVIEW는 하위 PASS를 무효화하지 않음 |
| 전체 Visual Inventory·복합 Child Set·정식 Formal QA | 기존 지원 범위 밖 유지; 선택 범위의 직접 관련 요소만 확인 |
| 기존 사용 성공 및 실제 실행 결과 | 이전 G2/G3 및 TESTA/TESTB 기록 불변; 수정본의 실행 호환성·성공은 후속 회귀에서 검증 |

#### 8.8.3 변경 산출물 및 정적 검증

| 파일 (개발 저장소 기준) | 변경 |
|---|---|
| plugins/proposal-engineering/skills/20-requirement-extraction/SKILL.md | 수정 — 두 모드 공통 원문 충실성 참조 및 실행요점 강화 |
| plugins/proposal-engineering/skills/20-requirement-extraction/references/extraction-contract.md | 수정 — 201/202 구조·경계·원문/내부 명칭, 초기대사 강화 |
| plugins/proposal-engineering/skills/20-requirement-extraction/references/qa-contract.md | 수정 — 독립 검사 축, 의미적 Ref/구조 검증 및 Gate 분리 강화 |
| plugins/proposal-engineering/skills/20-requirement-extraction/references/source-fidelity-contract.md | 신규 — SF-01~07의 상세 단일 정본 |
| tests/20-requirement-extraction/qa-regression-cases.md | 신규 — R01~R08, 기준선 및 상세 범위/표/시각 사례, 기존 성공·회귀 인수 기준 |

정적 검증 실제 수행: UTF-8/YAML 파싱·명칭/폴더 일치, SKILL.md의 직접 참조 4개 및 Reference 내 연결 모두 유효, SF-01~07/R01~08 존재, 실행모드·번호/Ref/상태 및 지원 범위 유지, 사업별 ID·페이지·기대 건수의 배포 소스 내 하드코딩 없음, 패키지 manifest 2개/common-contract.md의 내용 불변, 기존 설치 캐시 6개 파일 및 TESTA·TESTB 원본/201/202/600 8개 파일의 SHA-256 불변 확인. 개발 소스는 3개 수정·1개 신규이며, 평가용 회귀시험 문서 1개를 추가했다.

후속 회귀 기준은 tests/20-requirement-extraction/qa-regression-cases.md를 참조한다. R01~R08은 미실행이며 기존 사업자료를 수정하지 않는 독립 시험 Root에서 재추출/QA 후 기대값을 대조한다. 기존 성공축 퇴행 여부, 개선점, 미해결/신규 결함, 총계·개별 판정을 구분한다. 원문 충돌 및 판독 불가의 적정 REVIEW/BLOCK은 결함을 억지로 해소하지 않고 유지한다. 수정본 실제 설치·호출/회귀 효과는 확인되지 않았으므로 G4 완료 또는 정식 Formal QA를 선언하지 않는다.

<a id="history-8-9"></a>

### 8.9 G4 1차 개선 회귀 및 2차 품질 개선 (2026-12-09)

**상태: 1차 개선 실제 회귀(v02) 검토 완료 / 2차 개선 개발 소스·정적 검증 PASS / 동일 버전 재설치 파일 일치 PASS / 3차 품질검증(v03) 착수 대기.**

#### 8.9.1 실제 QA 회귀 기준선

| 대상 | v01 PASS / REVIEW / BLOCK | v02 PASS / REVIEW / BLOCK | v02 전체 Gate |
|---|---:|---:|---|
| TESTA | 367 / 1 / 0 | 368 / 0 / 0 | PASS (명시 PoC 범위) |
| TESTB | 138 / 41 / 0 | 143 / 36 / 0 | BLOCK (원문 선언 총계 충돌) |

두 사업 모두 관측·추출 건수 각각 368·179, 누락/중복/고아 0 유지. TESTA 원문 분류 문제 해소. TESTB 상세표 202 물리 구간(179 시작+23 연속), 내부 복합표 25개·568셀의 기존 성공 유지. TESTB 잔존 REVIEW 36건은 원문 적용 범위 불명확 34건 및 시각 요소 2건이며, 원문 선언 178↔실제 179의 전체 BLOCK과 구분한다. 근거는 각 사업 Root의 600_QA_EXTRACTION_v01.md/v02.md 및 아래 회귀시험 문서의 §7~8이다.

#### 8.9.2 2차 품질 개선 규칙 및 변경 파일

| 2차 개선 ID | 내용 | 주 변경 위치 |
|---|---|---|
| IMP-01 | 도식 개별 연결·양 끝·방향·프로토콜·조건 및 공유/중첩 관계 기록 | source-fidelity-contract.md SF-07 |
| IMP-02 | 이미지 원문 가시 문자·대소문자·반복 보존 및 확대 대조; 원문 잘림과 추출 오류 분리 | source-fidelity-contract.md SF-02/07 |
| IMP-03 | 요소별 실제 가시 근거와 확인 범위·미확정 기록을 201에 보존하고 202에서 참조; 단순 링크로 PASS 금지 | source-fidelity-contract.md SF-07, extraction-contract.md |
| IMP-04 | SF-06 셀 관계와 SF-07 시각 검사 목적 분리; N/A/미검수/REVIEW 구분 및 독립 판정 | qa-contract.md |

SKILL.md는 실행/참조 절차만 보완했다. 기존 SF-01·03·04·05·06, 공통 계약·패키지 manifest, 번호·ID·Ref, EXTRACT/독립 QA 분리, 원문 충돌/추출 오류·하위 Gate 분리와 PoC 지원 범위를 유지했다. 개발 소스의 Skill/Reference 네 파일과 평가용 tests/20-requirement-extraction/qa-regression-cases.md를 수정했다. 사업별 사례·기대값은 평가용 문서에만 두고 원본·기존 산출물은 변경하지 않았다.

#### 8.9.3 재설치 및 후속 품질검증 상태

- 개발본 정적 검증 완료. 기존 검사축 및 참조 정합성 확인. 회귀 정의 R01~R08 유지·v02 확인 결과 기록, R09~R12 추가.
- 사용자가 동일 버전(0.1.1) Plugin 재설치를 수행했다. 설치 캐시와 개발 배포 패키지의 실제 파일 SHA-256 비교에서 manifest 2개, common-contract.md, Skill/Reference 4개 합계 7/7 일치 확인(2026-12-09).
- 파일 일치 확인은 설치본 반영 확인이며 2차 개선 Skill의 신규 세션 호출·실행 효과를 검증한 것은 아니다.
- 사용자 요청에 따라 3차 품질검증(v03; 2차 개선본 회귀)은 보류한다. 후속에는 기존 원본 및 v01/v02 산출물 보존, 신규 EXTRACT/독립 QA, R09~R12 및 기존 성공축 검증을 수행한다. 실제 회귀 완료 전 G4 완료·정식 Formal QA 승인으로 승격하지 않는다.

### 8.10 v0.1.2 설치 Plugin 공통 운영계약 실제 사용 검증 및 인수 판단 (2026-12-10 KST)

- 시험 정본: `C:\workspace\PROPOSAL_COMMON_V012\VALIDATION_REPORT_V012.md` (SHA-256 `47B58E0C3FEDDD72BA62EA731D69CCC324FE26703AAF5C4D393BE9C25F60EF6D`), 동일 Root의 201/202/600 및 `T03_OMISSION`, `EX_CURRENT_AMBIGUOUS` 실물. 기준은 개발계획 §2.9~2.10 및 T01~T03. 본 기록은 해당 실행 결과의 사후 직접 대조/판단이며 신규 EXTRACT/QA 재실행은 아니다.
- 검증 대화의 호스트 제공 v0.1.2 Skill 등록·참조 해소 및 해당 계약 적용 실제 업무 실행이 보고되었다. 사후 확인에서 현재 executor 목록의 0.1.2 등록과 개발본/설치본 7/7 해시 일치, 설치 공통계약 `2D6DF86124AD8399666BE1AA89726015B571DA5DB6BF2AB8E70518BF7511254D` 일치 확인. 이전 세션의 호출 BLOCK은 이번 검증 환경에서 해소되었다. 별도 Plugin dispatch 이벤트 로그 및 타 호스트의 호출은 독립 확인하지 못했다.

| 사례 | 실제 결과 및 확인 근거 | 판정 |
|---|---|---|
| I01 설치·Skill 인식 | 0.1.2 등록; 7/7 파일 일치, 설치 참조 해소 기록 | PASS(검증 환경 한정) |
| T01 EXTRACT | 동일 원본 SHA-256, 201/202 실제 생성, 고유 14개·초기 REVIEW/Current 미수행 14/14, 원본·범위 계보 확인 | PASS |
| T02 정상 독립 QA | 600 실제 저장; 원본/201/202 입력 해시 3/3 일치. 원문/201/202 14/14/14, 적용 SF-01~05 각각 14 PASS, SF-06/07 N/A, 범위 외 제외; QA의 상태/본문 미변경 기록 | PASS(한정 QA PASS) |
| T03 누락 예외 | 불량 202 실제 13행, 정상 대비 REQ-011(p.005-L §4.1 > 4)④) 1개 누락, 남은 13행 원본 정상 202와 동일. QA 입력 해시 3/3 일치, 13 PASS/1 REVIEW, 전체 REVIEW, 원본/201 정상본과 동일 | PASS(시험) / REVIEW(불량 자료) |
| E01~E03 입력/Root/범위 | Root 미지정·경계 이탈·필수 범위 미제공에서 접근/쓰기 전 중단 기록. 별도 호스트 호출 이벤트는 없음 | PASS(보고서의 입력 Gate 검증) / BLOCK(요청) |
| E04 Current 모호 | 별도 Root의 v01/v02 실물 동일 Logical Ref, 확정 Current Index 0, 6xx QA 출력 0, v01 정상 202와 동일 해시 | PASS(입력/파일 상태 확인) / BLOCK(요청) |
| E05 증거 보존 | 정상 600의 물리 Ref/해시 일치, 고정 증거 본문·정상/불량 분리 보존; 새 독립 재추출 v02 실행은 미검증 | PASS(보존/입력 Gate) / BLOCK(덮어쓰기 요청) |
| R01 G2/G3 기존 성공 범위 회귀 | 동일 원본, 201 두 본문 구간의 NFC/공백 정규화 일치, 202 본문·Native·물리 면·초기 상태는 G3 독립 관측과 각 14/14 일치, 201 Ref 위치 확인 및 T03 동일 누락 검출 | PASS(§4.1 한정) |

사후 실물 확인: 보고서 정상 기준선 네 파일 및 불량/모호 후보 세 파일의 기록 해시 7/7, 정상·누락 QA의 입력 해시 각 3/3, 원본/201 세 Root간 동일, 정상 14행 및 누락 13행·QA 판정 건수 확인. 총 10개 사례는 각 기대 행동 기준 PASS로 보고됐으며 I01/T01~03/R01의 실제 설치/산출물·회귀와 E01~05의 입력 Gate/파일상태 관측을 구분한다. 사후 검토에서 별도 독립 원문 QA를 다시 수행하지 않았고 실제 결과와 보고서의 참조/판정 정합성을 확인했다.

**미검증(후속 개별 개발 시 필요한 범위):** 별도 호스트 dispatch 이벤트/자동 무멘션 선택/타 호스트·세션 재호출, 일반 미확정 Current 실제 갱신·신규 독립 재추출 버전·Archive/대규모 작업 재개, 다중 Source·Child Set·전체 RFP/정식 Formal QA·SF-06/07 적용 사례, 보류 v03, 실제 토큰/시간 비교. SF-06/07은 이번 §4.1에 해당 없음(N/A)이므로 해당 축 전체 성공으로 간주하지 않는다. 타 호스트 이벤트·정식 추출 전체·운영 성능 검증을 본 한정 인수 조건으로 추가 강제하지 않는다.

**결정:** 작업 9의 최소 공통 운영계약 적용/정상·대표 예외/기존 범위 회귀 검증 완료. v0.1.2는 검증된 한정 범위의 개발/설치 기준선으로 채택 가능하나, 공식 릴리스는 별도 확정/사용자 수동 Tag·배포 패키지 기록 전으로 미확정. 기존 정식 추출 06~09 잔여 및 v03 보류를 유지한다. 12의 첫 `10-project-context` 정식 상세설계·구현을 진행할 수 있다. 해당 Skill이 소유할 Current 갱신·재개 등 미검증 기능은 그 인수 시 검증한다. 이번 기록은 개발 MD에만 반영하며 Plugin·시험/사업 자료·Git을 변경하지 않는다.

## G0 확정 및 참조 기록

<a id="history-g0"></a>

### G0 확정 기록(2026-12-08) 및 후속 검토 사항

1. 7개 업무 영역·15개 Skill, 10~70 업무분류코드 및 고유 명칭, 단일 계층 저장소 구조 반영안. 20-requirement-extraction 최초 테스트 지정과 내부 EXTRACT/QA EXTRACTION 분리 정책은 유지.
2. 신규 0xx~9xx Namespace와 10~70 Skill의 주 산출물 번호대 연계 및 201 EXT/202 EXT 최초 추출 번호 변경안 반영. 기존 사업 번호는 보존하고 PoC 최소 번호/역할 참조를 우선 확인한다. 상세 배정·참조 및 전체 회귀는 후속 확장 대상이다. 공통 규칙의 Plugin 단일 소유화, 사업별 자료/상태 분리.
3. 개발 저장소·배포 패키지 분리 및 최초 skills-only 시험 배포 설계 유지. 실제 portable manifest와 호스트 호환·설치 형식은 G3에서 검증.
4. §7.1/§7.1.1의 PoC 검증 목적·대표 규격서 및 선택 범위·최소 입출력·독립 테스트 Root 및 안전 경계를 G0에서 확정했다. 현행 정본 읽기 전용, 테스트는 별도 복사/합성 데이터 Root에서 수행. 기존 자료를 수정하지 않는다.
5. Git 초기화는 독립 로컬 형상관리 항목, 원격 연결은 선택. marketplace 등록에 필요한 보호 경로 권한은 설치 전 검증.
6. G0는 상위구조와 PoC 최소 계약에 한정한다. 현행 정본의 유효·폐기·대체 규칙 세부 분석, 전체 Schema·다중 Source·정식 Formal QA/Range Gate·상세 회귀는 PoC 결과를 근거로 G4/G5에서 진행한다. 후속 14개 Skill의 상세 계약은 해당 Skill 개발 시 검토하며 선구현하지 않는다.

