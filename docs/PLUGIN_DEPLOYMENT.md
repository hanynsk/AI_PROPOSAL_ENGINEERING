# Proposal Engineering Plugin 구조 및 배포방식 — 개발 설계 기준

- 작성일: 2026-12-09 / 개발 로드맵 05
- 적용 대상: 단일 `proposal-engineering` Plugin, 7개 업무 영역·15개 Skill 목표 구조. 실제 구현된 Skill만 패키징한다.
- 기준: [README.md](../README.md) §3~6, [DEVELOPMENT_HISTORY.md](DEVELOPMENT_HISTORY.md) §8.3~8.9, [SKILL_COMMON_CONTRACT.md](SKILL_COMMON_CONTRACT.md), [EXTERNAL_SKILL_REUSE.md](EXTERNAL_SKILL_REUSE.md), 현행 개발본·등록·설치본 및 §7 공식 기준.
- 정식 개발 단계의 개발 전용 문서이며 배포에 포함하지 않는다. 구조·배포 정책의 확정과 실제 정식 신규 버전 배포/업무 검증 완료를 구분한다. 기존 v0.1.1은 실행환경 검증을 위해 구현한 기준선이며 G0~G3 검증 이력, v03 착수 대기 상태는 유지한다. 신규 정식 기능은 승인된 상세설계·실제 검증 및 릴리스 정책에 따라 확장한다.

## 1. 구조 및 배포 단위

| 구성 | 채택 기준 | 경계 |
|---|---|---|
| 개발 저장소 | AI_PROPOSAL_ENGINEERING 전체 | README/AGENTS/공통 설계·이관/외부 검토 문서, marketplace, tests는 개발 전용 |
| 배포 단위 | `plugins/proposal-engineering/` 하나 | 동일 Plugin ID 유지; 업무별 별도 Plugin 생성 금지 |
| Portable manifest | `plugins/proposal-engineering/plugin.json` | 안정 ID·SemVer·설명, Agent Plugins schema, `extensions.com.openai`에 호스트 표시/로컬 실행 정보 |
| Codex 호환 manifest | `.codex-plugin/plugin.json`(Plugin Root 기준) | 기존 호환본 유지, `skills: ./skills/` 명시, name/version/description/표시·로컬 실행 정책 동기화; 두 manifest 병합·보편 호환을 가정하지 않음 |
| 공통 운영 규칙 | Plugin Root `references/common-contract.md` | 실제 공통 실행계약 단일 소유. 필요 시 역할별 상세 참조로 분리하되 동일 규칙 복제 금지. 현 v0.1.1은 PoC 최소 계약 |
| 업무 Skill | `skills/<업무코드-영문명>/SKILL.md` | 15개 고유 명칭·단일 계층; 구현/검증된 기능만 노출, 미구현 폴더·등록 선생성 금지 |
| 지원 자료 | 해당 Skill `references/`, `assets/`, `scripts/`, 선택적 `agents/openai.yaml` | 실제 사용하는 규칙/템플릿/도구만 포함. 공통 자원은 실익과 호스트 참조 해소 검증이 있을 때만 공유 |
| 사업별 Root | Plugin 외부 별도 사업 폴더 | 원본·0xx~9xx 산출물·사업 상태·프로젝트별 조건. 패키지/설치 캐시에 저장하거나 사업별 파일을 번들링하지 않음 |

현 구조는 skills-only로 유지한다. 별도 MCP·hooks·앱·DB·서비스·외부 동기화를 도입할 근거가 확인되지 않았다. 향후 필요한 기능이 입증되면 권한·보안·라이선스·호스트 제약을 검토하고 별도 승인 후 추가한다. 현재 설치 환경에서 동작하는 국소 업무 계약을 유지하고, 모든 15개 Skill을 한 번에 구축하거나 배포하지 않는다.

## 2. 공통 규칙 배치 및 선택 로딩

| 조회/실행 단계 | 읽는 내용 | 제외/주의사항 |
|---|---|---|
| Skill 탐색 | 호스트가 제공하는 name/description 등 메타데이터 | 분류번호는 탐색/정렬용; 전체 SKILL.md 전수 로딩 불필요 |
| 업무 선택 | 해당 SKILL.md 및 해당 실행에 필요한 공통 실행계약 | 04 설계서·기존 Workflow 전체·벤치마킹 문서는 운영 입력이 아님 |
| 실행 | 해당 모드의 전용 Reference/Template/Script 및 실제 업무 입력/근거 | 모든 전용 문서·타 Skill·사업 산출물 일괄 조회 금지; 필수 원문 대조 및 검증 근거는 생략하지 않음 |
| 인계/변경 | 관련 논리 Ref/Current·상태/권한과 필요한 현행 산출물/QA 증거 | 개발 문서의 일괄 재열람, 중복 대장·무관 산출물 갱신 금지 |

05는 공통/전용 규칙 위치와 로딩의 구조적 원칙을 확정한다. 현재 추출 Skill은 기존 참조 경로와 SF-01~SF-07 독립 QA 계약을 그대로 유지한다. 09~10에서 실제 읽기량·반복·파일 수/용량·토큰·시간·품질을 비교하고 11에서 필요한 공통 구조·효율화 규칙을 조정/재검증한다(README §8.0). 큰 파일을 강제로 분할하거나 새 로더/오케스트레이터를 선개발하지 않는다.

상대경로는 참조하는 문서 기준으로 해소하고 최종 Plugin Root 안의 실물만 참조한다. `../../references/common-contract.md`처럼 Skill 밖의 Plugin 공통 자원을 참조하는 현재 구조는 설치된 OpenAI 로컬 Plugin에서 G3 실행 이력이 있다. 이를 단독 Skill ZIP·Claude 등 다른 패키징/호스트에서 자동 지원한다고 간주하지 않는다. 다른 호스트로 이식해야 할 때 같은 정본을 기반으로 필요한 참조 구성/도구 어댑터를 검증하고, 승인된 배포 산출물에만 반영한다.

## 3. 배포 방식 결정

| 방식 | 현재 정책 | 실행 조건 |
|---|---|---|
| 로컬 Repository Marketplace | **기본 채택** | `.agents/plugins/marketplace.json`의 로컬 등록으로 개발/개인 사용; 현재 실제 설치·인식 이력 |
| 로컬 배포 패키지 | **공식 릴리스용**; 이전 검증본 복구 필요 시에 한해 별도 보존 | Plugin Root만 패키징, 바이너리 동일성/목록/참조/권한 확인. 작업별 별도 스냅샷·Archive 생성 금지; ZIP 자체가 자동 설치를 보장하지 않음 |
| Local Git 형상관리 | **수동 채택·초기화 별도** | 사용자가 별도 Codex 작업에서 관리; 일반 개발 파일 고정, 완료 단위 수동 Commit, 공식 릴리스 수동 Tag. 원격/GitHub 연결·자동 커밋/관리 Skill은 범위 제외 |
| Workspace/팀 배포 | **미착수·조건부** | 사용 대상·관리자 권한/배포 방식·보안 정책이 확인되고 사용자 승인 시 진행 |
| 공개 Plugin Directory | **범위 제외** | 공개용 권리/개인정보/보안 검사·리뷰/업로드·게시 별도 승인; 로컬 개발본을 공개하지 않음 |
| Claude 및 다른 호스트 | **이식 후보·미검증** | Agent Skills 공통 형식 우선, 호스트별 패키지/도구/로컬 권한·동작 검증; 별도 승인 없이는 어댑터/등록 생성 금지 |

### 3.1 현 로컬 Marketplace 및 설치

- Marketplace ID `proposal-engineering-local`, Plugin ID `proposal-engineering`, 등록 식별 `proposal-engineering@proposal-engineering-local`. 등록 파일 `.agents/plugins/marketplace.json`의 `source.path=./plugins/proposal-engineering`은 저장소 Root 기준이며 `.agents/plugins/` 기준이 아니다.
- 현재 등록은 `AVAILABLE`/`ON_INSTALL`/`Productivity`이고 외부 인증 서비스 연결을 추가하지 않았다. 두 manifest의 `requires_local_executor=true`는 로컬 실행 요구를 표시하는 메타데이터일 뿐 사업별 파일 접근 권한을 부여하지 않는다. 승인된 로컬 Root 및 실제 호스트 권한을 확인한다.
- 기본 배포는 동일 등록 경로의 개발본 준비 → 호스트 공식 갱신/설치 → 필요한 앱 재실행·새 대화 → 설치본 ID/버전·파일·Skill 인식 확인 → 승인된 독립 Root 대표 실행의 흐름이다. 캐시 직접 편집, 보호된 `.agents`/사용자 설정의 무단 수정 또는 새 마켓 생성 금지. 타 사업 Root에서 노출과 접근 권한을 별도로 확인한다.
- 개발본 파일 수정만으로 설치본에 반영되었다고 판단하지 않는다. 공식 문서상 앱 재시작을 통한 로컬 갱신 경로가 있지만 호스트별 실제 반영 여부를 해시/버전으로 검증한다. 반영이 되지 않을 경우 지원되는 삭제/재설치 절차 후 앱을 재시작하고 새 대화에서 확인한다. 제거/재설치가 사업 원본에 영향을 주지 않게 분리한다.
- 0.1.0/0.1.1 초기 세션 미인식과 후속 T04 PASS를 구분한다. 호환 manifest 추가가 단독 원인이었다고 확정하지 않는다. 파일·설치·활성화·호출·업무 결과는 별 단계로 확인한다. 미인식 시 개발본 SKILL.md를 직접 대신 실행하여 설치 Plugin 성공으로 보고하지 않는다.

## 4. 버전 및 릴리스 관리

- 개발 저장소의 파일 변경이력 정본은 사용자 수동 Local Git(초기화/Commit/Tag는 별도 Codex 작업)이다. 일반 파일은 고정명·동일 작업본을 갱신하고 개발 완료 단위로 수동 Commit한다. AI는 기존 작업에서 확인한 변경 파일·핵심 정책/기능/입출력/QA 기준 변경을 완료 보고에 표시하는 것으로 충분하며 Commit 대상 별도 탐색·판정/자동 실행을 요구하지 않는다. README는 현재 중요 기준을 갱신하고 상세 결정·검증·릴리스 증거만 DEVELOPMENT_HISTORY.md 또는 이미 존재하는 관련 기록에 남긴다. Git 이력을 MD에 중복 누적하거나 별도 Change Log·물리 버전/Archive·Git Skill/프로그램을 생성하지 않는다. 사업 Root는 공통계약 §7을 따른다.
- 일반 개발 작업의 변경이력 및 무결성 관리는 Local Git을 기준으로 한다. 문서 이동·링크/서식 수정·일반 Skill 개선의 완료 조건으로 SHA-256 반복 계산, 보호 파일 전수 해시 검사 또는 별도 해시 대장 갱신을 강제하지 않는다. 중요 구조 변경·무결성 의심·공식 릴리스/설치본 동일성 검증 등 실제 증거가 필요한 경우에만 대상 범위를 한정하여 확인하며, 신뢰할 수 있는 기존 해시를 재사용하고 불필요한 중복 기록을 하지 않는다. 사업 공식 원본·독립 QA·승인/제출 증거의 검증은 공통계약 §7 및 담당 Skill 계약을 그대로 적용한다.
- Plugin 전체 버전은 두 manifest에서 동일 SemVer로 관리한다. Workflow 설계 버전(v0.2), 각 사업 Namespace/계약 적용 프로필, 산출물 vNN은 Plugin 버전과 독립적이다. 별도 모든 Skill의 버전파일이나 새 형상관리 서비스는 강제하지 않는다.
- 현행 기준 v0.1.1은 변경하지 않는다. 지금까지 G4에서 사용자 승인 아래 동일 버전으로 품질 개선본을 재설치·해시 확인한 것은 PoC 예외 이력이다. 이후 정식 릴리스/배포는 변경된 운영 파일에 새 버전을 부여하고, 이미 릴리스된 동일 버전의 내용은 덮어쓰지 않는다. 개발 중 동일 작업본을 수정하는 것과 릴리스를 구분한다.
- 내부 버전 정책: 호환되는 오류/규칙 수정은 patch, 호환되는 업무 Skill/기능 추가는 minor를 기본으로 한다. 비호환 변경은 영향·이관 및 회귀 검토를 별도 수행하며 0.x 개발 구간은 minor 이상으로 표시하고 정식 1.x 이후 major를 사용한다. 버전 번호만으로 운영 준비 완료·QA PASS를 선언하지 않는다. 정식 1.0 선정/릴리스는 실제 적용 범위·검증 완료 후 결정한다.
- 공통 운영계약 변경은 이를 참조하는 실제 구현 Skill의 영향 검토 및 필요한 회귀 대상이다. 미구현 14개 전수 구현/검증은 선행조건이 아니다. 명칭/ID/번호/profile 변경을 자동 이관/재번호화하지 않는다.
- 공식 릴리스는 실제 검증된 Commit의 사용자 수동 Tag 및 배포 패키지로 식별·보존한다. 릴리스 시 기존 DEVELOPMENT_HISTORY.md 또는 배포 제외 관련 기록에 버전·중요 기능/계약 변경·호스트/환경·패키지 파일 목록 및 필요한 SHA-256·검증 결과/미검증 범위·설치 확인·이전 기준선/복구 경로만 남긴다. 작업별 물리 스냅샷/중복 Git 이력은 만들지 않는다. Git 초기화 전 기존 검증본과 증거를 보존하며 실제 이전 검증본이 없으면 복구를 보장하지 않는다. 복구는 확보된 버전과 지원 설치 절차를 사용하고 사업 파일/이력의 임의 롤백은 하지 않는다.

## 5. 배포 절차 및 검증 기준

아래는 09~12 및 개별 Skill 개발/배포 시 적용할 최소 절차다. 현재 05는 구조·정책 설계와 실제 파일의 정적 대조만 수행하며 신규 릴리스/설치를 하지 않는다.

| 순서 | 작업 | 검증 기준 |
|---|---|---|
| 1 | 변경 범위·영향 결정 | 사용자 승인 범위, 대상 Skill·공통 계약, 지원 기능/제외 명확; 외부 재사용·권한 검토 |
| 2 | 개발·검증 | SKILL/YAML·문서 경계·참조 정합, 정상/대표 예외·기존 기능 및 변경 영향 회귀. 기존 시험 Root/원본 보호 |
| 3 | 릴리스 준비 | 두 manifest 정합·새 버전 필요성, 실물 Skill 목록/선택 자료, 패키지 경계·비밀/사업자료/불필요 파일 제외, 해시 및 기록, 이전 버전 보존 |
| 4 | 로컬 등록·갱신 설치 | 실제 Marketplace source.path/ID와 지원 설치 절차, 설치본 목록/해시/버전·활성화 확인; 설치만으로 호출 성공 아님 |
| 5 | 설치 Plugin 호출 | 앱/세션에서 실제 대상 인식·명시 호출 및 참조 해소, 승인된 독립 Root에서 정상·필요 대표 예외 및 업무 결과 확인 |
| 6 | 사용/확대 결정 | 업무·인계·회귀 판정과 제한을 기록; 미검증 범위는 보류. 이전 성공 기능 오류 시 영향 격리/검증본 복구 고려 |

정적 검증 항목: UTF-8·JSON 및 해당 schema, SKILL.md YAML name/description·폴더명 일치 및 중복 없음, 상대경로/참조 파일의 실재·Plugin Root 경계, 두 manifest와 Marketplace 이름/정책·버전의 일치(등록에는 버전 필드 강제하지 않음), 실행 의존성·호스트 권한·사업 원본/테스트/개발 문서·비밀·미구현 Skill 제외. 지원 경로 전체를 실제로 확인하며 새 외부 도구를 자동 설치하지 않는다.

ZIP을 구성할 필요가 있는 경우 정확히 하나의 Plugin Root를 담고 `.codex-plugin/plugin.json` 등의 숨김 경로도 누락하지 않는다. 경로는 상대 위치·슬래시(`/`) 사용, 상위 이동(`..`)·절대경로·링크를 통한 경계 이탈을 허용하지 않는다. 개발 Root 전체(README/AGENTS, `docs/`의 개발 전용 설계·정책·검증 이력, `.agents`, `.git`, tests), 사업 데이터, 인증정보, 캐시·임시 파일은 제외한다. 실제 공식 포털 제출은 ZIP 유효성 외 추가 리뷰/제출 제약이 적용되며 이번 범위가 아니다.

검증은 기존 테스트 자료를 활용하고 09~10의 실제 실행·효율 측정과 11의 공통 구조 개선을 대체하지 않는다. 이미 검증한 단계를 같은 버전/범위에서 무의미하게 반복하지 않되 변경된 기능/설치본의 실제 검증은 필요 범위에서 실시한다.

## 6. 현행 기준선 확인 (2026-12-09)

| 항목 | 실제 확인 상태 |
|---|---|
| 개발본 / 설치본 | v0.1.1, 각 7개 파일, SHA-256 7/7 일치(총 46,803 bytes) |
| 구성 | manifest 2개, 구현 Skill 1개, 공통/전용 참조 4개 |
| 로컬 Marketplace | 실제 `.agents/plugins/marketplace.json` 1개 등록, `./plugins/proposal-engineering` 실제 경로, 활성화 설정 true |
| 정적 대조 | 두 manifest JSON 파싱 및 주요 필드 일치, 등록 경로/정책, 15개 목표 명칭 중 실제 1개, 패키지 내부 Markdown 상대 참조 6개 경계 내 해소, 개발 문서 로컬 링크 오류 0건 |
| ZIP 경계 검증 | 메모리 내 단일 Root ZIP 시험: 7개 파일(숨김 호환 manifest 포함), CRC·내용 해시·경로·제외 규칙 검증 통과. 실제 배포 ZIP 저장/릴리스/업로드는 미수행 |
| 과거 설치 실행 | G3 T04 PASS(DEVELOPMENT_HISTORY.md §8.7), G4 동일 버전 재설치 후 파일 일치(§8.9). 2차 개선본 실제 v03 회귀는 착수 대기 |
| Git | 개발 Root에 `.git` 없음; 초기화/원격 연결 미수행 |
| 추가 배포 | 없음. 신규 ZIP 릴리스·설치·캐시 수정·외부 전송/공개 없음 |

기존 패키지 구조/로컬 등록에 부합하는 공식 자료를 확인했다. 이번에 개발본·설치본 각 7개와 Marketplace 등록의 변경 전후 SHA-256 불변을 확인했다. G3 실제 설치·호출 성공 및 기존 공식 JSON Schema 검증은 과거 기록에 근거하며, 이번 파일 일치와 정적 검증만으로 현 세션의 업무 실행 또는 타 호스트 호환성 성공을 추가 선언하지 않는다.

외부 재사용: EXTERNAL_SKILL_REUSE.md EXT-01/02/03의 Skill Creator·Evals·skills-ref 및 호스트 Plugin Creator는 구조/등록/검증 절차의 설계 참조로 유지한다. 기존 수동 구성/로컬 등록과 호스트 기능이 이미 목적을 충족하므로 별도 빌드 도구·외부 검증 코드·MCP 도입은 보류한다. 실제 필요 시 버전·라이선스·의존성·권한/통신 및 회귀 검증 후 선택한다.

## 7. 공식 기술 기준 (2026-12-09 확인)

- [OpenAI — Package your plugin](https://developers.openai.com/plugins/build/plugins): Portable root manifest, Codex compatibility fallback, Plugin 내부 상대경로, repository/personal marketplace·재시작·프로젝트 설정, workspace/remote 배포. 공식 문서는 Portable OpenAI 확장이 있는 경우 별도 호환 manifest의 병합을 보장하지 않으므로 현재 검증된 병행 구성은 유지하되 단독 원인/보편 호환을 단정하지 않는다.
- [OpenAI — Build skills](https://developers.openai.com/plugins/build/skills), [Skills](https://developers.openai.com/plugins/concepts/skills): Skill 목적별 구성 및 메타데이터 탐색, 상세 참조·스크립트의 필요 시 로딩, MCP 없는 Skill 지원 및 호출/출력 검증.
- [Agent Skills — Specification](https://agentskills.io/specification): SKILL.md frontmatter name/description, 선택적 참조/도구 형식. 호스트별 공통 참조 경로와 독립 배포 지원 여부는 실제 검증 필요.
- [OpenAI — Submit desktop-only plugins](https://developers.openai.com/plugins/deploy/desktop-only): `requires_local_executor`의 두 manifest별 위치 및 데스크톱 실행 범위. [Upload and submit](https://developers.openai.com/plugins/deploy/submission), [Submission errors](https://developers.openai.com/plugins/deploy/submission-errors): 별도 포털 제출·ZIP/버전/검사 정책. 공개/Workspace 배포는 이번 과업 외.

다음: [SKILL_DEVELOPMENT_PLAN.md](SKILL_DEVELOPMENT_PLAN.md)에 따라 10/11 최소 비교·설계 보완 후 12 개별 Skill의 실제 업무 개발/배포에 본 정책을 적용한다. 기존 추출 06~09 정식 잔여는 관련 10/20 연계에 필요한 범위에서, 운영 공통 계약 이관·효율/업무 검증은 개별 개발 시 진행한다. 기존 개선본 v03은 사용자 별도 착수 지시. 05 완료는 개발 설계 및 현재 패키지 정합성 확인에 한정한다.
