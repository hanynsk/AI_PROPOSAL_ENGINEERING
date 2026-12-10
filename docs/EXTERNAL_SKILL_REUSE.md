# 외부 Agent Skill 재사용 전략 및 검토 기록

- 최초 검토: 2026-12-09 (KST)
- 등록 목적: 신규 Skill 추가 또는 기존 Skill 개선 착수 시 재사용 후보를 선제 제안하기 위한 개발 참조자산
- 적용 범위: AI_PROPOSAL_ENGINEERING 개발 저장소. [AGENTS.md](../AGENTS.md) 및 [README.md](../README.md) §5.1 참조.
- 상태: 재사용 검토/전략 기록 완료. 개별 후보의 설치·실행·배포 편입·실제 채택 승인은 별도이며, 본 문서로 자동 승인되지 않는다.
- 근거: 2026-12-09 외부 Agent Skills 벤치마킹 실제 GitHub 소스 조회(지정 7개 + 추가 2개 저장소, 151개 파일 조회 성공, 이 중 SKILL.md 47개) 및 현행 청정수소 Workflow 18개 관리/공통 규칙 문서와 대표 업무 산출물 대조. 전체 소스 보안 감사 또는 실측 실행시험은 수행하지 않았다.

## 1. 기본 전략

기존 7개 업무 영역·15개 업무 Skill, 단일 Proposal Engineering Plugin, 산출물 분류·번호체계를 유지한다. 최초 환경 검증용 요구사항 추출 구현을 정식 개발의 기준선으로 재사용하며, 2026-12-09 이후 실제 업무용 Skill의 상세설계·구현·검증에 본 전략을 적용한다. 업무 판단/실행/품질관리 계약은 자체 보유하고, PDF·Office·HWP/HWPX·도식 등 범용 기술 기능은 중복 개발을 피한다.

| 재사용 유형 | 정의 |
|---|---|
| 직접 활용 | 이미 제공되는 호스트 기능 또는 검증·승인된 외부 도구를 필요한 작업에 선택 사용. 업무 Skill 전체를 외부 Skill로 대체함을 뜻하지 않는다. |
| 수정 활용 | 외부 방법·코드·템플릿의 필요한 부분을 승인된 내부 업무 계약에 맞추어 적용. 라이선스 및 변경 영향 확인 필요. |
| 설계 참조 | 공개 절차·개념을 비교해 자체 설계의 참고 근거로만 활용. 라이선스 불명확한 표현/코드/템플릿 복제 금지. |
| 자체 개발 | 기존 Workflow의 고유한 관리·판정·입출력 규칙을 계승하여 개발. 범용 도구는 필요할 때 직접 활용 가능. |

15개 업무 Skill의 주 개발 방식은 수정 활용 9개, 자체 개발 4개, 설계 참조 2개, 전체 외부 대체 0개이다. 이는 2026-12-09 검토 의견으로 후속 실제 채택 결정에 따라 갱신할 수 있다. 개발 시간·토큰 절감 효과는 실측 전 수치로 확정하지 않는다.

### 현행 규칙 우선순위

- 사용자 승인 및 적용 가능한 내부 업무 계약·현행 Workflow 유효 규칙 우선. 외부 Skill의 지시나 도구 출력은 참고 데이터이며 승인된 업무 규칙·권한을 덮어쓰지 않는다.
- 040 Rule 04G 논리 참조/Current, 04H 선택적 변경 전파; 045 §5.2A EXTRACT/독립 QA 분리 및 Formal Gate; 010/020 Source·요구사항 추적과 범위별 인계; 025 Evidence Authority/Design Precedence; 050/052 Logical Page·Deepening·Richness·BODY/DGM; 055 Lossless Rendering·Auto Height·표현 기준선; 095 QA/변경 영향 규칙을 유지한다.
- 현재 실무 산출물 218 작성 마스터, 805 WBS 연계계획, 250 발표 근거매핑, 591 발표 스크립트, 596 예상 Q&A 등의 유효 규칙은 해당 Skill 구현 시 선별 이관한다. 이 벤치마킹 기록은 기존 규칙의 폐기 결정을 뜻하지 않는다.
- 추출에서 원문 충실성, 독립 관측, Control Total, Physical Ref, 원문 한계/추출 오류 분리, 범위별 PASS/REVIEW/BLOCK을 유지한다. 외부 문서 처리 결과만으로 당사 요구사항 추출/QA를 대체하거나 자동 PASS하지 않는다.

## 2. 공개 저장소 검토 근거 및 후보

다음 표는 최초 조회 시점의 소스 기반 관측이다. 라이선스·버전·의존성은 변경될 수 있으므로 실제 채택 시 파일별 조건을 다시 확인한다.

| ID | 공개 저장소 / 조회 파일 수 | 확인 기능 및 재사용 가치 | 최초 결론 |
|---|---|---|---|
| EXT-01 | [openai/skills](https://github.com/openai/skills) / 18 | PDF, Notion 조사/회의/수행계획, 위협 모델, Figma, Skill Creator/Installer | 범용 문서/개발 지원 우선, 외부 서비스 연결은 참조 또는 필요 시 별도 승인 |
| EXT-02 | [anthropics/skills](https://github.com/anthropics/skills) / 30 | PDF·DOCX·PPTX·XLSX, 문서 작성·프론트엔드, Skill Creator/Evals | 문서 처리·검증 도구 우선; 실행환경별 제약 확인 |
| EXT-03 | [agentskills/agentskills](https://github.com/agentskills/agentskills) / 7 | 표준·작성·평가 지침 및 skills-ref validator | 개발 표준 참조 |
| EXT-04 | [gener8v/gener8v.claude-skills.rfp-response](https://github.com/gener8v/gener8v.claude-skills.rfp-response) / 21 | 6개 Skill, Coverage Matrix, 고객 중심 표현, 제출 전 점검 | 업무 절차 설계 참조. README MIT 표기와 LICENSE 미확인 문제 해소 전 소스 복제 보류 |
| EXT-05 | [OneWave-AI/claude-skills](https://github.com/OneWave-AI/claude-skills) / 15 | RFP, Meeting to Tasks, Meeting Intelligence, Project Manager, Proposal, Compliance, Presentation/Pitch Review | 해당 업무 방법 수정 활용 검토 |
| EXT-06 | [chrisryugj/kordoc](https://github.com/chrisryugj/kordoc) / 19 | 한국 문서(HWP/HWPX/PDF/Office) 파싱·변환·생성·서식·차이·OCR·렌더, ChatGPT/Claude/Codex 구성 | 한국어 문서 처리 우선 검증 후보. 도입 미승인 |
| EXT-07 | [ratiertm/hwpx-skill](https://github.com/ratiertm/hwpx-skill) / 16 | 한글 문서·양식 자동화, 렌더·검증, 템플릿 및 Evals | 상업 라이선스·외부 통신·Hook 검토 전 도입 보류 |
| EXT-08 | [microsoft/hve-core](https://github.com/microsoft/hve-core) / 20 | Proposal Response, Requirements Author, ADR, Architecture Diagrams/Review, Functional Planner, Risk Register, RPI Research | 핵심 업무 설계 벤치마킹 추가. 파일별 라이선스 확인 |
| EXT-09 | [SkillMedev/skills](https://github.com/SkillMedev/skills) / 5 | RFP Response Writer, Deep Research, Citation Tracker, Pitch Practice Coach | 조사·평가·제안 대응·발표 방법 수정 활용 검토 |

조회 범위는 9개 저장소의 선정된 실제 151개 파일이며, EXT-04는 조회 시점 전체 21개 파일을 확인했다. 나머지는 관련 파일을 선별했다. 모든 저장소·모든 버전·모든 의존성에 대한 검증 완료를 뜻하지 않는다.

## 3. 업무 Skill별 재사용 매핑

이 표의 개발 방식은 주 업무 계약 기준이다. 후보에 연결된 범용 기능은 별도 직접 활용 검토가 가능하다.

| 업무 Skill | 주 개발 방식 | 외부 후보 | 적용 검토 사항 및 유지 경계 |
|---|---|---|---|
| 10-project-context | 자체 개발 | EXT-05 cross-conversation-project-manager | Project Root·상태 재개·변경/결정 연계. 전역 홈·대화 메모리에 자동 저장하지 않음. |
| 10-source-management | 자체 개발 | EXT-01/02 PDF, EXT-06 kordoc, EXT-09 citation-tracker | 원본 등록·Logical/Physical Ref·권위·버전·출처 관리 자체 유지; 문서 읽기 및 출처 검사 보조. |
| 10-feedback-management | 수정 활용 | EXT-05 meeting-intelligence, meeting-to-tasks | 회의 원문 근거, 결정·후속조치·담당자·기한·확신도 분류. 추정 결정을 승인으로 승격하지 않음. |
| 20-requirement-extraction | 자체 개발 | EXT-01/02 PDF, EXT-06 kordoc | 텍스트·표·OCR·페이지 시각 검증 도구만 선택. 독립 QA/Control Total 및 SF-01~07 유지, HWP는 품질 검증 후 확장 검토. |
| 20-requirement-analysis | 수정 활용 | EXT-08 requirements-author, proposal-response; EXT-04 requirements-mapper | 원자성·검증 가능성·추적성·근거/Gap·인계. 공식 ID와 QA PASS 범위 유지. |
| 30-proposal-research | 수정 활용 | EXT-09 deep-research, citation-tracker; EXT-08 rpi-research; EXT-01 notion-research-documentation | 다중 출처 비교·신뢰도·한계·조사 범위. 외부 워크스페이스 업로드/쓰기 미승인. |
| 30-proposal-strategy | 설계 참조 | EXT-04 collateral-analyzer, requirements-mapper; EXT-09 rfp-response-writer | 고객 평가 관점·차별화·근거·Gap. 임의 수주 확률 기준/고정 Go-No-Go 수치 강제하지 않음. |
| 40-design-baseline | 자체 개발 | EXT-08 adr-author | 설계 결정 이력·기존 결정 대체 추적 참고. 025 확정/채택/가설 및 설계 우선순위 자체 유지. |
| 40-solution-architecture | 수정 활용 | EXT-08 architecture-diagrams, architecture-review; EXT-01 security-threat-model, figma-use | 선언된 관계 기반 도식·대안·위협·인터페이스 검증. 산업/시스템 설계와 실제 용량·제품 결정은 승인 근거 필요. |
| 40-delivery-planning | 수정 활용 | EXT-08 functional-planner, risk-register; EXT-02 XLSX; EXT-01 notion-spec-to-implementation | WBS 분해·Risk Matrix·담당/인계·공수 검증. 미확정 일정/책임을 단정하지 않음; 외부 Task 등록은 별도 승인. |
| 50-proposal-content | 설계 참조 | EXT-04 section-drafter, empathy-reviewer; EXT-08 proposal-response; EXT-02 doc-coauthoring | 고객 중심 표현·근거 연결 및 협업. 기존 050/052 Deepening/Richness/Logical Page 개괄식·BODY/DGM 유지. |
| 50-proposal-rendering | 수정 활용 | EXT-02 DOCX/PPTX, EXT-01 Figma; EXT-08 architecture-diagrams; EXT-06 kordoc | 문서/장표/도식 생성·검사 기능 재사용. 의미 정본·Lossless·Auto Height·COMPOSE 규칙 우선. |
| 60-proposal-review | 수정 활용 | EXT-08 proposal-response quality rubric; EXT-04 compliance-validator; EXT-05 compliance-checker | 근거 일치·누락/충돌·제출조건·반복 QA. 불명확성을 가정 준수 또는 자동 PASS로 처리하지 않음. |
| 60-submission-preparation | 수정 활용 | EXT-06 kordoc; EXT-02 DOCX/PDF/XLSX; EXT-04 proposal-assembler | 서식·파일/페이지·첨부·비식별화 체크 및 작성 지원. 최종 승인/전송·실제 제출은 별도. |
| 70-proposal-presentation | 수정 활용 | EXT-02 PPTX; EXT-05 pitch-deck-reviewer, presentation-design-enhancer; EXT-09 pitch-practice-coach | 스토리·장표·리허설·Q&A 피드백. 최종 제출본 및 발화/근거/시간/발표조건 자체 관리. |

## 4. 범용 기능 직접 활용 후보 및 구현 시 판단

| 기능 | 우선 후보 | 조건 / 대체 경로 |
|---|---|---|
| PDF 원문/표·렌더 | 호스트 PDF Skill, EXT-01/02 | 텍스트/렌더/좌표 대조를 유지. Poppler·Python 설치나 OCR 모델 다운로드는 별도 평가. |
| Word·PowerPoint·Excel | 호스트 문서/프레젠테이션/스프레드시트 Skill, EXT-02 | 문서 생성·편집·미리보기·XML 및 수식 검증; Windows/폰트/LibreOffice·Node/Python 의존 확인. |
| HWP/HWPX 처리 | EXT-06 kordoc | 4.25.61 조회 기준. 고정 버전·로컬 처리·격리·오프라인 배포·입출력 정확성 검토 전에는 사용하지 않는다. 필요 시 안전한 기존 방법 유지. |
| 도식 생성 | EXT-08 architecture-diagrams, 호스트 표현 도구, 필요 시 EXT-01 Figma | 선언된 관계→Mermaid/ASCII 기능; 외부 편집/전송 없이 가능한 방법 우선. 해당 프로젝트의 의미/관계·시각 Gate 유지. |
| Skill 개발 및 검증 | EXT-01 Skill Creator, EXT-03 skills-ref, EXT-02 Skill Creator/Evals | 기존 호스트·검증 도구 우선. 새 스캐폴딩·검증 코드는 필요한 경우에만 개발. |
| 현행 내부 도구 | README §2.3의 PS1/Python 등 | 자체 기존 검증 도구가 충족하면 외부 의존 추가 불필요. |

채택 순서: 기존 호스트에서 지원하는 기능 및 기존 내부 코드 → 검증된 외부 도구 직접 활용 → 필요한 부분 수정 활용 → 자체 개발. 문서 처리도 승인된 업무 Skill의 입출력 계약 내부 단계로만 사용하며, 기존 제안 업무 Skill과 중복되는 별도 업무 Skill로 선생성하지 않는다.

### 4.1 MD·파일 접근 최적화 추가 후보 (2026-12-09)

| 후보 및 공식 출처 | 재사용 방식·적용 범위 | 기대 효과 | 결정 및 실제 도입 전 확인 |
|---|---|---|---|
| [Agent Skills 표준](https://agentskills.io/specification), [Codex AGENTS.md](https://developers.openai.com/codex/guides/agents-md) | 설계 참조; 짧은 진입점·필요할 때만 상세 참조 | 불필요한 규칙 로딩 감소 | 기존 구조에 적용. SKILL.md 500라인/약 5,000 토큰 권고, Codex 문서 자동 로딩 한도와 운영 호스트 차이 유의 |
| 로컬 PowerShell/Python (기존 호스트) | 직접 활용; 목록/목차·ID/절 탐색, 메타데이터·해시·대사 | 별도 설치 없이 반환량·반복 호출 통제 | 기본 채택. Work PowerShell 7.6.9/Python 3.12.10 실행 및 실제 절/ID 조회 확인(개발계획 §2.5); 지속 인덱스 불필요 |
| [markdown-search Skill / MCP](https://github.com/ofershap/mcp-server-markdown/tree/main/skills/markdown-search), [서버](https://github.com/ofershap/mcp-server-markdown) | 설계 참조, 직접 활용 후보; 목차·절·텍스트 탐색 | 문서 구조에 따른 정밀 조회 | 설계 참조 유지. 현 Work 미노출; Codex 로컬 STDIO 공식 지원, 실제 서버는 미설치/미실행. 도입 필요 시 버전·MIT/의존성·허용 Root·중복 제목·한국어·결과 제한 검증 및 승인 |
| [QMD Skill](https://github.com/tobi/qmd/tree/main/skills/qmd), [QMD](https://github.com/tobi/qmd) | 대규모 MD 검색 도구 후보; 로컬 BM25/벡터·재순위화·컬렉션 검색 | 명확한 ID가 없는 문서 탐색 | Node 22+ 요구; Work Node 24.19.0, QMD 미설치. 모델·초기 다운로드·영구 인덱스 격리·한국어 Recall/오탐·갱신 검증 필요. 현 시점 보류 |
| [Context Mode](https://github.com/mksglu/context-mode) | 설계 참조; 큰 도구 결과를 로컬 FTS5로 검색 및 재사용 | 대용량 결과/컨텍스트 압축 | ELv2·Hook/자동 저장·호스트 설정 변경·Gateway 분리·사업 격리 검토 필요. 외부 코드/Hook 설치 보류. 원문 대조 결과를 누락시키는 자동 압축 금지 |
| [RTK](https://github.com/rtk-ai/rtk) | CLI 출력 축소 후보; 개발 로그·반복 명령 | 로그 반환량 감소 | 원문/QA 필수 증거는 무손실 반환 필요; 필터 차이·Windows·Hook 검증 후 별도 판단. 현 시점 보류 |
| [ripgrep](https://github.com/BurntSushi/ripgrep) | 직접 활용 후보; 정확 ID·문구·행 위치 검색 | 대규모 파일 탐색 속도 개선 | 선택 활용. Work PATH 미등록이나 기존 Codex 확장 내장 rg 15.2.0 직접 실행·정확 ID/한국어 행 검색 일치 확인(개발계획 §2.5). 미가용 시 PowerShell/Python; 별도 설치/경로 고정 없음 |
| [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2), [lychee](https://github.com/lycheeverse/lychee), [Marksman](https://github.com/artempyanykh/marksman) | 보조 검증·편집 탐색 후보; 문법/링크/참조 | MD 구조 및 참조 오류 방지 | 기존 업무 ID/Ref/권위 검증을 대체하지 않음. 내부 링크 위주 오프라인 검사·자동 수정 금지·외부 URL 통신 검토. 설치 미실행 |
| [Code Review Graph](https://github.com/tirth8205/code-review-graph) | 기존 코드 도구 직접 활용(코드 변경 시); MD 그래프 전환은 별도 검토 | 코드 의존성/영향 분석 | 현재 MCP 도구 노출 확인. MD 논리 Ref·원문 범위·Current/QA 관계까지 보장하지 않으므로 MD 기본 탐색으로 강제하지 않음 |

AutoML PoC의 AGENTS.md·specs/index.md·docs-config/spec-policy.yml·scripts/check-spec.ps1(읽기 전용)에서 정본/선택 조회/Health/링크·ID 검사/증분 검증 방법을 참고했다. 초기 검토에서는 별도 MD 검색 서버/CLI를 설치·실행하지 않고 공개 설명과 Skill 소스를 비교했다. 작업 6에서 기존 호스트 도구 및 Codex 내장 rg의 직접 실행은 검증했으며 신규 외부 도구 설치는 하지 않았다. 자체 경량 조회가 충족하지 못하는 측정된 요구가 있을 때 후보의 버전·라이선스·통신·설치·영향 범위를 재검토하고 승인한다.

### 4.2 외부 최적화 전문 Skill 교차 검증 (2026-12-10, 작업 4-1)

AutoML PoC의 경험적 규칙을 그대로 표준화하지 않고, 공식 Agent Skills 가이드와 공개 GitHub Skill의 방법론을 현 개발 계약·실제 파일에 대조했다. 외부 소스는 설계 참조만 했으며 설치/실행/코드 복제/운영 편입을 하지 않았다. 조회 기준은 공개 main 브랜치와 2026-12-09~10 확인 내용이며 고정 커밋의 라이선스·의존성 검증은 실제 도입 시 실시한다.

| 근거 | 확인한 방법 | 재사용 판단 |
|---|---|---|
| [context-optimization](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/main/skills/context-optimization/SKILL.md) | 컨텍스트 구성별 최적화, 검색 범위, 전체 작업 비용 | 설계 참조: 반환량/재조회/업무 결과를 함께 비교. 고정 토큰 비율·캐시 히트율·서브에이전트 강제는 비적용 |
| [filesystem-context](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/main/skills/filesystem-context/SKILL.md) | 큰 결과의 파일 참조, 범위 조회, 계획/상태 유지 | 설계 참조: 기존 로컬 도구 및 관리 문서 활용. 별도 scratch/전역 메모리·대장 선생성 금지 |
| [context-compression](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/main/skills/context-compression/SKILL.md), [context-degradation](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/main/skills/context-degradation/SKILL.md) | 작업 재개 시 산출물·결정 추적, 반복 조회/충돌/누락 진단 | 설계 참조: 원본과 필수 QA 증거 보존, 기존 상태·Ref로 재개. 자동 요약에 기반한 원문 대체/고정 임계값 비적용 |
| [agents-md](https://github.com/mblode/agent-skills/blob/main/skills/agents-md/SKILL.md) | 상시 로딩 지침의 간결성·중복·경로·예산 점검 | 설계 참조: 현재 AGENTS.md는 유지, 변경 시 실제 경로·크기·정본/포인터 확인. 별도 Quick Checklist/Repo Evals 참조 파일은 조회 실패하여 외부 점수표 전체 실행으로 주장하지 않음 |
| [improving-skills](https://github.com/laguagu/agents-best-practices/blob/main/.agents/skills/improving-skills/SKILL.md), [anti-patterns](https://github.com/laguagu/agents-best-practices/blob/main/.agents/skills/improving-skills/anti-patterns.md) | frontmatter·호출 조건·참조·불필요한 절차의 정적 감사 | 설계 참조: 기존 검증에 통합. 별도 업무 Skill·자동 수정·전체 호스트 마이그레이션 불필요 |
| [Claude MD Improver](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-md-management/skills/claude-md-improver/SKILL.md), [공식 품질 기준](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-md-management/skills/claude-md-improver/references/quality-criteria.md) | 명확성·최신성·간결성·실행 가능성을 평가 | 보조 참조; Claude 전용 도구·설정을 가져오지 않음 |
| [Agent Skills Best Practices](https://agentskills.io/skill-creation/best-practices), [Evals](https://agentskills.io/skill-creation/evaluating-skills) | 단계적 로딩·실제 실행 기반 개선·동일 입력 기준선 비교 | 기준 참조: 개발 계약·후속 성능/품질 비교에 적용 |
| [Spec Kit](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md), [OpenSpec](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md) | 명세/이행/변경 단위 정합성 | 설계 참조만; 기존 제안 업무 계약·Gate·번호 체계를 대체하지 않음 |

**현행 적용 대조 및 판정** (독자적인 업무 적용 체크 12개; 외부 공식 점수나 실제 업무 성능이 아님.) 근거: AGENTS.md, SKILL_COMMON_CONTRACT.md §7, PLUGIN_DEPLOYMENT.md §2, SKILL_DEVELOPMENT_PLAN.md §2.1, 운영 `20-requirement-extraction/SKILL.md` 및 AutoML PoC 읽기 전용 참조.

| ID | 검토 축 | 현행 확인 및 판정 | 적용/후속 검증 |
|---|---|---|---|
| OPT-01 | 정본·권한 | 유지: 개발/운영/사업 Root 및 원본 분리 | 기존 경계 보존 |
| OPT-02 | 탐색 경로 | 유지: Index·논리 Ref·Current 우선 | 파일명 또는 최신 버전으로 추정 금지 |
| OPT-03 | 선택 로딩 | 유지: 실행모드별 전용 계약, 공통 원문 충실성 계약 | 운영 EXTRACT/QA 참조 분리 유지 |
| OPT-04 | 상시 로딩 비용 | 보완: AGENTS는 작으나 향후 15개 Skill 메타데이터와 로딩 경로 누적 관리 필요 | 공통계약 §7; 전체 로딩 대상별 크기·중복·실제 호출 검증 |
| OPT-05 | 큰 결과 처리 | 유지: 로컬 집계 및 필요한 원문/위치 반환 | 원문 손실 없는 접근 유지 |
| OPT-06 | 조회 누락/경계 | 유지: 표/목록·상위 조건·중복·원문 재확인 | 6~8에서 예외 테스트; QA 원문 생략 금지 |
| OPT-07 | 작업 재개 | 보완: 기존 관리 문서의 유효 상태 활용은 있으나 재개에 필요한 근거·결정·남은 범위 명확화 필요 | 공통계약 §7; 기존 기록에 필요한 최소 항목만 활용 |
| OPT-08 | 컨텍스트 저하 | 보완: 반복/지시 충돌/잘못된 Root 또는 버전에 대한 명시적 복구 경로 필요 | 공통계약 §7; 영향 범위 재확인, 미해결 시 인계 보류 |
| OPT-09 | MD 역할·중복 | 보완: README 118,702 bytes/840라인에 현황·설계·이력 혼재 | 작업 5에서 역할/권위/참조 분석 후 승인된 구조 최적화; 이번 분할 미수행 |
| OPT-10 | 검증·효율 | 보완: 지표는 정의되어 있으나 동일 입력·동일 호스트/모드와 전체 작업 비교·정상/예외 검증 강화 필요 | 공통계약 §7; 작업 8에서 근거 동등성·재조회·비용 검증 |
| OPT-11 | 자동 압축·전역 저장 | 비적용: 자동 필터/전역 저장·Hook은 누락·사업 혼입 위험 | 도입 필요성이 입증되어 승인될 때 별도 검증 |
| OPT-12 | 고정 임계값·강제 병렬 | 비적용: 모델·호스트·업무별 비용/품질 차이 | 외부 임계값 강제, 새 실행 단계/오케스트레이터 선행조건화 금지 |

정적 관측(2026-12-10): 개발 Root AGENTS.md 5,969 bytes/31라인(하위 AGENTS 없음); 구현된 Skill 1개, SKILL.md 6,088 bytes/40라인, 이름과 폴더명 일치·유효 형식, description 258자/528 bytes이며 1,024자 이내. 두 진입 문서의 로컬 파일 링크 AGENTS 7/7·SKILL 4/4 경로 해소. 이는 프로젝트 내부 정적 관측이며 전체 호스트 상시 로딩량/토큰·호출 실증이나 skills-ref 전체 검증이 아니다. 외부 방법론의 임계값 및 실측 절감 수치를 그대로 적용하지 않는다. 판정: 유지 5, 보완 5, 비적용 2. 4-1 설계 교차 검증 완료; 실제 운영 도구 도입 및 업무 성능·품질 인수는 후속 작업에서 별도 검증한다.

## 5. 라이선스·보안·실행환경 검토 기록

| 대상 | 최초 소스 확인 결과 | 도입 전 확인/통제 |
|---|---|---|
| EXT-01 OpenAI | 검토한 PDF/Skill Creator의 개별 Apache 2.0 라이선스. Notion은 MCP 인증·외부 쓰기, Figma는 별도 도구 의존 | 파일별 라이선스, Tool/권한·네트워크 확인. Notion 등의 외부 연계 자동 설치 금지. |
| EXT-02 Anthropic | PDF·DOCX·PPTX·XLSX·Skill Creator의 Apache 2.0 확인. doc-coauthoring의 LICENSE 파일 조회 실패. Office 보조 스크립트에 LibreOffice, Linux LD_PRELOAD 기반 코드 등 | 개별 조건·OS 확인. doc-coauthoring 복제 보류. 제3자 라이브러리/템플릿 조건 확인. |
| EXT-03 Agent Skills | 저장소 및 skills-ref Apache 2.0 | 표준 버전 및 호스트별 validator 차이 확인. |
| EXT-04 gener8v | README MIT 표기 및 LICENSE 링크가 있지만 트리에 실제 LICENSE 미확인 | 조건·저작권 고지 확인 전 복제/수정/배포 보류; 방법론 참조만. 불명확 요구의 가정 준수 규칙은 채택하지 않음. |
| EXT-05 OneWave | 저장소 MIT. 일부 작업에 Claude 도구명·전역 대화 관리/외부 작업 연계 | 원문 보존·프로젝트 격리·호스트별 실행/쓰기 권한 유지. |
| EXT-06 kordoc | MIT 및 NOTICE/제3자 라이선스. Node >=20(package.json); npx 다운로드·OCR 모델 다운로드 코드. 일부 MCP 설정은 버전 미고정. 오프라인 일괄 패키지 스크립트 확인 | 정확한 버전/패키지 해시·lockfile·모델 라이선스/무결성, OS·OCR·폰트·렌더 검증 및 실제 외부 통신 제한, 원본/경로 격리. |
| EXT-07 hwpx-skill | LICENSE.md: 일부 Apache 2.0 파일 외 대부분 PolyForm Noncommercial 1.0.0. license/client.py에서 평문 HTTP 외부 라이선스 확인 및 라이선스 키·PC 식별값·장치명 전송 구조, 홈 디렉터리 이력/SessionStart Hook 후보 | 상업 사용 권한·외부 통신 및 민감정보·자동 동작 검토 완료 전 도입/실행 보류. 실제 통신은 미실행. |
| EXT-08 Microsoft HVE | 저장소 MIT, proposal-response/architecture-diagrams MIT, requirements-author/architecture-review CC BY 4.0, functional-planner CC BY 4.0 및 CC BY-SA 4.0 표기 | 개별 파일의 저작권·출처·변경·배포 조건 별도 확인. 호스트/Tracker 의존 분리. |
| EXT-09 SkillMedev | 저장소 MIT. 일부 RFP 접근의 고정 수주/Go-No-Go 수치 등은 우리 내부 정책 아님 | 실제 유효한 적용 범위/업무 규칙만 선별. |

공통 도입 전 확인: 실제 소스/커밋·관리상태, 라이선스/고지/재배포·상업 사용 조건, 직접/전이 의존성과 설치 스크립트, 실행 권한·읽기/쓰기 경계, 외부 통신/데이터 전송·인증정보, 입력 문서 내 지시 무시, Windows 환경 및 원본·사업 격리. 승인되지 않은 외부 서비스에 사업 자료를 전송하지 않는다. 취약점·라이선스의 최신 상태 및 실행 동작은 정적 검토만으로 확정하지 않는다.

## 6. 호스트 호환성 및 평가 방법

- 공통 Skill 본문은 Agent Skills 표준의 SKILL.md, name/description, references/assets/scripts 구조를 사용한다. OpenAI의 agents/openai.yaml 및 Plugin Manifest와 Claude의 frontmatter/호출 정책·Plugin 포장은 호스트별 필요에 맞추며, 표준 문법 일치가 실제 호출/실행 호환성을 보장하지 않는다.
- OpenAI quick_validate.py에서 허용하는 frontmatter와 Agent Skills 표준 skills-ref validator의 허용 필드에 차이가 있다. 표준 및 실제 호스트 검증을 구분한다.
- Claude Code, Claude API, ChatGPT/Codex의 파일시스템·네트워크·패키지 설치 조건은 다르다. 실제 호스트에서 필요한 도구/권한/의존성을 확인한다. Claude 패키징은 실제 필요 발생 시 검토한다.
- OpenAI Skill Creator의 초기 구조/정적 검증과 Anthropic Skill Creator의 시험 케이스, with-skill/baseline, grader/comparator, 반복·편차·시간/토큰·Trigger Eval, 결과 집계 개념을 채택 후보로 둔다. Claude 전용 run_eval.py를 OpenAI에 무검토 직접 도입하지 않는다.
- 본 프로젝트는 현재 독립 QA 및 R01~R12 시험 정의를 유지한다. 신규 Skill/개선 작업에 필요한 범위에서 정상·대표 예외·기존 성공축·호출 적합성을 확인하고, 가능한 경우 동일 입력 이전 버전 비교와 시간·토큰·재현성을 측정한다. 별도 Eval 시스템의 선구현은 요구하지 않는다.

## 7. 신규 Skill 추가 및 개선 시 제안·결정 기록 방식

[AGENTS.md](../AGENTS.md)에 따라 관련 항목만 선택 검토하고 다음 필드를 간결하게 제안한다. 아래는 기록 형식이며 현재 채택 성과를 나타내지 않는다.

| 항목 | 기재 내용 |
|---|---|
| 대상 | 업무 Skill, 필요 기능, 변경 범위 |
| 후보 | EXT-ID, 실제 후보 Skill/파일/링크 및 검토 시점 |
| 재사용 유형 | 직접 활용/수정 활용/설계 참조/자체 개발, 기존 기능 대비 근거 |
| 적용 범위·기대 효과 | 재사용할 기능과 적용하지 않을 외부 규칙, 기대 효율·정합성(미실측 구분) |
| 제약 및 승인 | 라이선스, 권한, 외부 통신, 환경, 필요한 검증 및 승인 |
| 결과 | 제안/보류/채택/비적용, 채택 버전·출처·실행 및 회귀 결과, 영향 범위·잔여 문제 |

제안 시 기존 호스트/내부 기능으로 충분하면 그 사유를 남기고 중복 구현을 피한다. 중요한 외부 의존 도입은 사전 평가와 사용자 승인 후 실제 소스/버전·검증 근거를 개발 기록에 추가한다. 단순 개선은 필요한 수준의 비교만 하며, 후보가 없거나 변경 적용이 필요 없으면 간단히 비적용 근거를 기록하면 된다. 운영 실행 때 이 개발 전용 문서를 강제 로딩하지 않는다.

## 8. 출처 및 재검토 진입점

초기 검토에 사용한 주요 소스 링크(파일별 최신 상태는 실제 채택 시 재확인).

- OpenAI: [PDF SKILL](https://github.com/openai/skills/tree/main/skills/.curated/pdf), [Skill Creator와 quick_validate](https://github.com/openai/skills/tree/main/skills/.system/skill-creator), [Notion Research](https://github.com/openai/skills/tree/main/skills/.curated/notion-research-documentation), [Security Threat Model](https://github.com/openai/skills/tree/main/skills/.curated/security-threat-model).
- Anthropic: [README와 Skills](https://github.com/anthropics/skills), [PPTX](https://github.com/anthropics/skills/tree/main/skills/pptx), [DOCX](https://github.com/anthropics/skills/tree/main/skills/docx), [XLSX](https://github.com/anthropics/skills/tree/main/skills/xlsx), [PDF](https://github.com/anthropics/skills/tree/main/skills/pdf), [Skill Creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator).
- Agent Skills: [표준](https://agentskills.io/specification), [개발 Best Practices](https://agentskills.io/skill-creation/best-practices), [Evals](https://agentskills.io/skill-creation/evaluating-skills), [skills-ref validator](https://github.com/agentskills/agentskills/tree/main/skills-ref).
- gener8v: [6개 Skill 실제 소스](https://github.com/gener8v/gener8v.claude-skills.rfp-response/tree/main/rfp-toolkit), [Coverage Matrix Template](https://github.com/gener8v/gener8v.claude-skills.rfp-response/blob/main/rfp-toolkit/requirements-mapper/assets/coverage-matrix-template.md), [Compliance Validator](https://github.com/gener8v/gener8v.claude-skills.rfp-response/blob/main/rfp-toolkit/compliance-validator/SKILL.md).
- OneWave: [RFP Response](https://github.com/OneWave-AI/claude-skills/tree/main/cowork-rfp-response), [Meeting to Tasks](https://github.com/OneWave-AI/claude-skills/tree/main/meeting-to-tasks), [Pitch Deck Reviewer](https://github.com/OneWave-AI/claude-skills/tree/main/pitch-deck-reviewer).
- kordoc: [ChatGPT Skill](https://github.com/chrisryugj/kordoc/tree/main/plugins/chatgpt/kordoc/skills/kordoc), [Claude/Codex Plugin 구성](https://github.com/chrisryugj/kordoc/tree/main/plugins/kordoc), [package.json](https://github.com/chrisryugj/kordoc/blob/main/package.json), [OCR 모델](https://github.com/chrisryugj/kordoc/blob/main/src/ocr/models.ts), [오프라인 번들 스크립트](https://github.com/chrisryugj/kordoc/blob/main/scripts/pack-offline.mjs), [NOTICE](https://github.com/chrisryugj/kordoc/blob/main/NOTICE).
- hwpx-skill: [Skill](https://github.com/ratiertm/hwpx-skill/tree/main/skill), [라이선스](https://github.com/ratiertm/hwpx-skill/blob/main/LICENSE.md), [라이선스 클라이언트](https://github.com/ratiertm/hwpx-skill/blob/main/license/client.py), [업데이트 스크립트](https://github.com/ratiertm/hwpx-skill/blob/main/skill/scripts/update_skill.py).
- HVE Core: [Project Planning](https://github.com/microsoft/hve-core/tree/main/.github/skills/project-planning), [Claim and Evidence Model](https://github.com/microsoft/hve-core/blob/main/.github/skills/project-planning/proposal-response/references/claim-and-evidence-model.md), [Response Quality Rubric](https://github.com/microsoft/hve-core/blob/main/.github/skills/project-planning/proposal-response/references/response-quality-rubric.md), [Architecture Diagrams](https://github.com/microsoft/hve-core/tree/main/.github/skills/hve-core/architecture-diagrams).
- SkillMedev: [RFP Response Writer](https://github.com/SkillMedev/skills/tree/main/skills/rfp-response-writer), [Deep Research](https://github.com/SkillMedev/skills/tree/main/skills/deep-research), [Pitch Practice Coach](https://github.com/SkillMedev/skills/tree/main/skills/pitch-practice-coach).

## 9. 구축계획과 변경 이력

- 2026-12-09: 최초 벤치마킹 결과 등록. G0~G3 완료 이력과 G4 3차 품질검증(v03) 착수 대기 유지. G5에서 필요한 개발표준·외부 재사용 기준·호환성·Evals를 보완하고, G6에서 후속 각 Skill 착수 시 본 문서의 관련 후보 및 새 후보를 검토·제안한다. 새 Gate나 선행 전수 구현 요구는 추가하지 않는다.
- 현 시점 외부 후보 설치·실행·배포 편입 미승인/미실행. 기존 Skill 운영 소스/설치본 및 사업 원본/산출물 변경 없음.
