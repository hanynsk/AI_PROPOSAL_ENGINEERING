# 현행 공통 Workflow 규칙 재분석 및 Skill 이관 매핑

- 실시일: 2026-12-09 (KST)
- 작업: README §8.0 로드맵 02 — 기존 공통 Workflow 규칙 분석
- 기준 정본: README §2.1의 청정수소 통합모니터링 PROPOSAL_AI_WORKFLOW(읽기 전용)
- 상태: 공통 규칙 재분석·이관/통합/비이관 및 소유권 매핑 **완료(설계 수준)**. 04 공통 계약 및 05 구조·배포 설계 완료. 정식 개발 단계에서 06~09의 요구사항 추출 상세설계·구현·실제 업무 인수 및 다른 Skill의 이관·검증에 본 매핑을 사용한다. 아래 PoC 경계/차이 기록은 최초 실행환경 검증 기준선에 대한 분석이다.
- 적용 범위: 개발 저장소의 분석 기록. 실행 Plugin이나 기존 사업 정본에 새로운 규칙을 설치하지 않는다.

## 1. 분석 방법 및 범위

현행 Project Root 관리문서 8개와 _AI_WORKFLOW 공통문서 10개(총 18개)를 실제 파일 접근으로 식별하고 파일 지문·본문 목차·주요 규칙/실행절·QA 조건·Current 및 후속 이력 사례를 대조했다. 원본 총 1,658,863 bytes / 13,161 lines(사업별 데이터·과거 이력 포함). 아래 72개 규칙군은 반복된 규칙을 책임/업무 영역/검증 목적에 따라 의미 단위로 묶은 **이관 분석 분류**이며 원문 개별 문장이나 체크박스 전수 계수 또는 Rule ID를 뜻하지 않는다.

- 본문 분석은 공통 규정 및 필요한 현재 판정/충돌 사례 중심이다. 사업별 전체 과거 데이터·장비대장·변경 행·개별 작성물 전수 재검수, 현행 실행 지원 스크립트 구현 전수 감사는 본 단계 범위 밖이다.
- 판단 근거 순서: 현행 파일의 Governing Rule(040/050/090), 담당 상세 계약과 실행절(045/052/055/095), 해당 관리문서의 책임·확정 상태, 공식 Current/후속 이력 및 승인 사항. 과거 기록의 'Current' 문구만으로 현재를 결정하지 않는다.
- 신규 설계의 사용자 확정 사항(README §3~4.2, G0)은 유지한다. 원문에 없는 공통 신규 규칙을 과거 규칙으로 단정하지 않는다. 외부 재사용 후보는 EXTERNAL_SKILL_REUSE.md와 연결하되 외부 기능은 내부 규칙을 대체하지 않는다.
- 실제 적용 시 이 문서의 해당 소유자/규칙군 및 Source 절을 선택조회한다. 모든 규칙군을 매번 읽거나 동일 규칙을 여러 Skill에 복제하지 않는다.

## 2. 18개 정본 검토 범위 및 이관 책임

| 현행 파일 | 역할 | 실제 검토한 주요 범위·사례 | 이관 책임 |
|---|---|---|---|
| 000_AI_PROJECT_CONTEXT.md | 프로젝트 상태·업무 근거 | §5.2/6~7/9/11, 이후 Current 전환이력 | 10-project-context / 공통 |
| 005_AI_PROJECT_INSTRUCTION_TEMPLATE.md | 공통 지침 | §1~6, 사용방법/관리원칙 | 공통 계약 |
| 010_AI_SOURCE_INDEX.md | Source 관리 데이터+규칙 | §2~3/4.0~4.1/5~9, Current·최종제출 기록 | 10-source-management / 20-extraction |
| 020_AI_REQUIREMENT_INDEX.md | 요구/Compliance 관리 데이터+규칙 | §2~4.1/4.3~4.5/5~14, 말미 CHG-040/045 | 20-requirement-analysis / 20-extraction |
| 025_AI_DESIGN_BASELINE.md | 설계기준 데이터+규칙 | §2~3/4.1~9, Current 변경 사례 | 40-design-baseline |
| 030_AI_PROPOSAL_STRATEGY.md | 전략 데이터+규칙 | §2~6/7~15, 승격·변경·QA | 30-proposal-strategy |
| 035_AI_PROPOSAL_EXPLORATION_RULE.md | 확장탐색/상태 계약 | §1~8 | 30-proposal-strategy / research |
| 040_AI_PROPOSAL_RULE.md | Governing Rule | Rule01~07A, §3~12 | 공통 계약 및 단계별 소유자 |
| 045_AI_PROPOSAL_EXECUTION_GUIDE.md | 단계 실행·인계 | §2/5.1~5.8B/7~10 | 단계별 Skill |
| 050_AI_PAGE_SCHEMA.md | Page/Topic Schema | §2~20 (4.2 사업 예외) | 50-proposal-content |
| 052_AI_CONTENT_MODULE_CONTRACT.md | Content 상세 계약 | §2/9.0~9.4.3 | 50-proposal-content / rendering |
| 055_AI_RENDERING_PROFILE.md | 렌더링 계약 | §2~17 (3C 사업 예외) | 50-proposal-rendering / presentation |
| 060_AI_TRACEABILITY.md | Trace 데이터+규칙 | §2~10, 최근 변경 연결 사례 | 공통/60-proposal-review 및 생산 Skill |
| 070_AI_DECISION_LOG.md | Decision 데이터+규칙 | §2~4/6~10, 결정 사례 | 공통/각 결정 소유 Skill |
| 075_AI_VISUAL_BENCHMARK.md | Visual Pattern Catalog | §1~6 | 50-proposal-rendering / research |
| 080_AI_CHANGE_LOG.md | Change 데이터+규칙 | §2~11, CHG-020/166/255~272 등 사례 | 공통 / 10-feedback-management / 생산 Skill |
| 090_AI_QA_RULE.md | Governing QA | §2~9 | 공통/60-proposal-review 및 단계 QA |
| 095_AI_QA_CHECKLIST.md | 실행 QA 체크리스트 | §2, 8.1/8.1A~8.5V/8.6, CHS-400 검사 | 단계별 Skill QA / 60 종합 |

## 3. 이관 판단 요약

| 이관 분류 | 규칙군 수 | 판단 기준 |
|---|---:|---|
| 계승 | 36 | 유효한 제안 업무 원칙 또는 역할 계약을 보존 |
| 통합 | 18 | 여러 정본에 중복된 유효 규칙을 단일 정의로 통합하고 소비자 참조·검증 유지 |
| 후속검증 | 7 | 기존 유효 원칙 또는 실무 사례로 확인되었으나 PoC 밖/상세 규격·시험 미확정 |
| 설정분리 | 6 | 사업·형식·환경 의존 값은 사업 Root/profile로 분리. 일반 원칙만 계승 |
| 대체/비이관 | 5 | 신규 체계로 대체할 기존 경로·번호·중복 본문 및 낡은 Current/참조. 과거 자료와 증거 보존 |
| 합계 | 72 | 규칙군 단위, 구분은 본 분석의 관리 분류(업무 중요도·실행순서가 아님) |

**실무 원칙:** 단일 공통 계약+책임 Skill의 상세 Reference+실행 검사 조합. 같은 의미를 모든 Skill의 SKILL.md에 복사하거나 18개 구 문서를 신규 사업에 일괄 복제하지 않는다. 절차를 나눈 것은 규칙 의미를 삭제한다는 뜻이 아니다. 공통 계약은 기존 plugins/proposal-engineering/references/common-contract.md의 확장 방향이며 실제 04에서 필요한 범위부터 정의한다.

## 4. 규칙군별 이관 매핑

C는 전 업무 공통, 10~70은 업무별, P는 프로젝트/환경 분리, X는 이관 시 대체/비이관을 표시하는 분석용 ID이다. 업무 코드는 실행 순서와 무관하다. 각 행의 **주 정의 소유자 한 곳**이 규칙을 관리하고 타 소비자는 링크·필요 판정을 참조한다. 해당 업무의 실행 및 QA 소유권/인계 세부 계약은 04/개별 구현에서 구체화한다. 아래 출처 3자리 코드는 §2의 실제 파일명으로 해석한다.

| 매핑 ID | 이관 판단 | 주 정의 소유자 | 원문 근거 | 계승/이관 내용 |
|---|---|---|---|---|
| C01 | 계승 | 공통 계약 | 000 §9/11, 040 04D/§3.5, 045 §5.1, 005 §3 | 명시 Project Root·권한·대상 확인; 원본 읽기 전용, 데이터/Plugin 분리, 선택적 파일 생성; Root 밖 자동 쓰기 금지. 새 사업에 과거 상태 이식 금지 |
| C02 | 계승 | 공통 계약 | 040 04G/§3.3~3.5, 010 §2, 060 §3/7, 095 §8.1 | Logical Ref는 버전/날짜/상태/확장자 제외한 안정 역할·Topic(필요 LT/Module); Current 1개 확인. QA·회귀·증거는 당시 Physical Ref·해시. 직접 링크는 보조; 최대 버전 추정 금지 |
| C03 | 통합 | 공통 계약 | 010 §4.0/4.1, 020 §4/7, 025 §4, 030 §4, 090 §5.8, 095 §8.1A | Lifecycle·추출 당시/현재 QA·후보/확정 Issue·Compliance·설계/전략 채택·승인 분리. 서로 자동 승격하지 않음. 구체 상태값은 담당 계약 |
| C04 | 계승 | 공통 계약 | 000 §6.1, 005 §2, 040 01/04A, 010 §3, 025 §3 | Evidence Authority와 Design Precedence 분리, 양립 가능한 공식 변경/공식 요구 우선; 내부 결정이나 파생본 권위의 자동 승격 금지 |
| C05 | 통합 | 공통 계약 | 000 §7, 005 §2, 040 06/§6, 020 §6, 035 §2~3, 030 §9 | RFP명시/해석/근거확장/가정/확인필요 구분, 외부 사실은 Source 연결. 확장후보는 별도 축; 최종 표시와 내부 추적 분리. 등급 표기는 P1~P5+표준명 |
| C06 | 계승 | 공통 계약 | 040 07/07A, 070 §2/6~8, 025 §6, 030 §9 | 검토+제안은 유연하게, 실제 수정/외부 제출·주요 범위·기술·비용·책임 확정은 승인 범위. 명확한 결정 지시의 중복 확인 금지 |
| C07 | 계승 | 공통 계약 | 040 04B/04F, 045 §2, 060 §3/7, 080 §3, 095 §8.5I | Fast Review/Selective Apply/Batch Full Sync는 요청/영향 범위만. 관련 절·Current 선택조회; 중요 업무 변경만 기록; 승인/대외 전달 전 필요 동기화; 일괄 쓰기·검증·QA 산출물 자동 생성으로 확대 금지 |
| C08 | 계승 | 공통 계약 | 040 04H, 025 §4.1/9, 080 §7, 095 §8.5H-A | UPDATE/REFERENCE/REVIEW/NONE. 영향 후보는 수정 의무 아님; 8xx/9xx는 작성 당시 근거·상태 보존/역전파 금지; 사용자 별도 지정 시에만 8xx 수정. 내부 수행 제외≠공식 요구 면제 |
| C09 | 계승 | 공통 계약 | 040 04E/§3.5, 090 §5.9, 010 §7, 060 §7 | 계승 범위는 구버전/원본·QA 증거 보호 및 Current 확정 전 보존에 한정한다. 일반 작업본 Current 갱신. 중요 승인/인계 기준선·QA 고정 본문 변경, 독립 재추출/비교, 공식 원본 변경, 최종 제출본 및 사용자 명시적 버전 생성은 공통계약 §7에 따라 필요한 물리 버전/증거 보존; Archive 선택·승인. 기존 의무 이관·Archive Index/Viewer/링크 자동 동기화는 비이관(공통계약 §7, 5-1) |
| C10 | 통합 | 공통 계약 | 040 04C, 090 §3/4/5/6/7/9, 020 §10, 030 §13 | 단일 책임/Current/독립 영향/Selective Read. 30KB·500라인 WARNING, 50KB·800라인 REVIEW, 40개 요구 검토는 초기 guardrail이지 강제 분리/FAIL 아님. Master 한 진입점과 상세 Ref 유지; 수치의 적용 정책 단계04 검토 |
| C11 | 계승 | 공통 계약 | 040 §3.4/3.4.1, 060 §3, 050 §4.1/8 | 0xx 고정명/고유 활성 번호와 일반 산출물 Family·LT·Module 공유를 구분. 번호 자체가 실행 순서/권위가 아님; 변경은 기존 참조 영향과 승인 범위 |
| C12 | 통합 | 공통 계약 | 090 §8, 095 §2/8.6, 045 §8/9, 020 §13 | 검증 대상·범위·필수 의존축·증거·미검수·판정·인계 상태; 필요한 QA만 실행. 산출물 생성·정적 구조 검증≠정식/전체/승인. 단계별 판정은 소유 Skill, 종합 검토 60 |
| C13 | 통합 | 공통 계약 | 070 §3/6/7, 080 §3/7/8, 060 §3/7 | DEC=주요 선택/이유, CHG=중요 업무 변경·영향·필수 QA 근거 Ref, TRACE=실제 연결. 각 소유 행만 갱신; 단순 파일 수정/포맷/링크·미적용 검토의 Change 자동 생성 및 중복 본문/연쇄 갱신 금지 |
| C14 | 통합 | 공통 계약 | 005 §4~6, 040 07A, 045 §2 | 전문적 결과 중심 설명, 요청 없으면 내부 제작 코드/로그 비노출, 필요 근거/완성 파일 제공. 일반 응답 스타일과 정성제안 BODY 전용 개괄식 계약 구분 |
| C15 | 계승 | 공통 계약 | README §4.2, 040 04D/04G/04H, 005 §3 | 기존 프로젝트/정본 읽기 전용·기존 번호 그대로. 공통 규칙을 Plugin 단일 소유로 이전하고 사업 Root는 자체 0xx·자료·산출물 유지. 미구현 Skill/전체 관리문서 선생성 금지 |
| 10-01 | 계승 | 10-project-context | 000 §2~5/9~11, 045 §5.1, 040 04D | 사업명·발주처·범위·관계자·기간·제출·평가·미확정·용어 및 작업상태 초기화·재개. 사업 고유 값 미추정; 필요한 000/Control만 생성 |
| 10-02 | 통합 | 10-project-context | 040 04D~04G/§3.4~3.5, 000 §9, 090 §5.9 | Root/활성 파일·Current 조회, 일반 작업본 갱신, 필요한 중요 기준선 보존은 공통계약 §7에 따른다. 기존 Archive는 참조용 보존; 신규 자동 이관·Archive Index/Viewer/링크 동기화 및 Git 관리 기능을 기본 구현하지 않음 |
| 10-03 | 계승 | 10-source-management | 010 §2/2.1/3/6, 045 §5.2, 040 01 | 한 공식 물리 파일 1 Official Source ID, 개별 파일 관계·별첨, 버전·발행처·권위, 파생 ID 별도. 물리/Native 범위 분리, 독립 파생 QA 상태 연결 |
| 10-04 | 계승 | 10-source-management | 010 §4.0/4.1/7/9, 040 04E/04G | Source 버전/Current·공식 정정/Q&A·상충 원문 보존, 명시된 대체관계만 갱신; 이슈/QA의 판정 소유는 추출 Skill. 상태·참조 변경만으로 판단 재정의하지 않음 |
| 10-05 | 통합 | 10-source-management | 010 §8, 040 §6.3, 035 §5, 075 §5 | 외부 기술근거·내부 자료의 Source ID·URL/발행처·확인일·활용 주장·신뢰도 등록. 조사 수행과 채택은 30, Benchmark ID는 Source ID 아님 |
| 10-06 | 후속검증 | 10-feedback-management | 070 §2~8, 080 §2~9, 060 §3/7, 080 CHG-255~272; 591/596 | 회의·리뷰·리허설·수정지시의 의견/결정/할 일/근거·대상·영향·반영/검증 분리; 승인된 수정은 담당 Skill. 상세 feedback schema는 후속 사례 검증, 별도 중복 대장 강제하지 않음 |
| 10-07 | 통합 | 10-feedback-management | 040 04F/04H/07A, 070 §7, 080 §7, 095 §8.5I | 의견 접수와 승인/적용·검증 분리. 영향 판정과 선택 반영, 필요한 DEC/CHG/TRACE 갱신. 범위 외 변경 금지 |
| 20-01 | 계승 | 20-requirement-extraction | 040 01/§4, 045 §5.2A, 010 §2.1, 090 §5.8, 095 §8.1A | 원본→전사→구조화 Master(신규 201/202), 논리 원문 ID/Category/List·Detail 제목/본문/Physical Ref, 내부명/해석 분리. 중복 전사 비계수. SF-01~07 현행 PoC 유지 |
| 20-02 | 계승 | 20-requirement-extraction | 045 §5.2A, 010 §4.0, 090 §5.8, 095 §8.1A | EXTRACT 초기대사와 독립 QA 분리; EXTRACT-time REVIEW 고정, Current QA 미수행/최신 범위, 후보/확정 이슈 분리. 원문↔파생본 직접 대조, 원문 임의 교정 금지 |
| 20-03 | 계승 | 20-requirement-extraction | 045 §5.2A(다중 Control Total), 090 §5.8, 095 §8.1A | Declared/Observed/Extracted 및 두 차이; 계수 기준·ID/누락/중복/고아·근거. 원문 선언 미선언 별도. Aggregate BLOCK/REVIEW 하위 PASS 보존; 개별 필수축 미검수는 인계 금지 |
| 20-04 | 후속검증 | 20-requirement-extraction | 045 §5.2A, 010 §2.1, 090 §5.8, 095 §8.1A | SEC00~90 의미 분류+Native/Physical mapping; 최소 의미 구간 한 코드, 복합 절 분리, 별첨은 내부 의미로 재분류; 평가/배점/제출/서식/정정 별도 축. 현 PoC 전체 SEC/평가·제출은 미구현 |
| 20-05 | 후속검증 | 20-requirement-extraction | 045 §5.2A, 010 §2.1, 040 §4, 090 §5.8 | 복합 Child Set, ID별 Canonical Owner 하나, cross-cutting 본문 복제 금지; Standalone Source 별도 QA와 공식 Branch 연결; 복수 Source/변경/Source 번호 배정 후속 |
| 20-06 | 후속검증 | 20-requirement-extraction | 045 §5.2A Visual Inventory, 090 §5.8, 095 §8.1A | 전체 Visual Inventory의 객체/페이지 전수·계수·제외·고위험 선별 구분; 원문 이미지/표/관계 의미 충실성은 SF-06/07로 유지. 현 PoC는 관련 시각 요소만, 전체 Formal QA 승격 금지 |
| 20-07 | 계승 | 20-requirement-analysis | 020 §3/4/6/7/13, 045 §5.3, 095 §8.1A/8.6 | Formal QA의 개별 필수 Field·Axis PASS 및 Ref 확인 후 확정 분석. 미검수/REVIEW/BLOCK은 접수 행·미분석/보류; 조기 검토는 가설. 020 ID 합집합, Compliance와 추출 QA 분리 |
| 20-08 | 통합 | 20-requirement-analysis | 020 §5/6/8/9, 025 §5, 045 §5.3 | 원문 Category·Native·SEC와 Normalized Domain/Sub/Impact Domain 분리. 기본 Domain Set 유연 적용, 평가축 다대다, 근거/해석·필수/선택/질의 분리. 025는 승격만 |
| 20-09 | 계승 | 20-requirement-analysis | 020 §10.1, 045 §5.3/5.6, 040 05O, 095 §8.5N/V | Explicit Representation Obligation(제안 도식/구현 화면/공식 산출물) 별도 원자 ID·원문 위치·대상·형식·증거. Flow Candidate 유무와 무관. 후속 50/60에서 증거 확인 |
| 20-10 | 계승 | 20-requirement-analysis | 020 §10.1, 045 §5.3/5.6, 052 §9.1.8, 095 §8.5M/N | Design Question·Proposal Axis·Flow 인계: Trigger/Input, normal, decision, exception/recovery, state/completion, monitoring/control, confirmation boundary, visualization 후보. 순차 관계 없으면 Flow 강제 금지; 2xx 상세/020 Ref |
| 20-11 | 통합 | 20-requirement-analysis | 020 §10/11/12, 040 04C/H, 090 §5.2 | 원문 요구 ID·해석·영향·상세분석/Compliance 단일 Index 유지; 큰 내용은 2xx ANL 분리, 요구 변경 시 필요한 행과 하위 영향만 갱신 |
| 30-01 | 계승 | 30-proposal-research | 010 §8/9, 040 §6.3, 005 §2, 035 §6~7 | 발주기관·공식 정책/표준·제품 공식문서·논문 등 증거 우선, 확인일/출처·주장/한계·비교. 공식 요구와 외부 근거 구분; 탐색 단계 후보 가설 허용, 승격 전 검증 |
| 30-02 | 통합 | 30-proposal-research | 075 §1~5, 052 §9.2.3A, 055 §10.2, 095 §8.5K/L | 필요 시 외부 Visual Benchmark 조사 지원: 의미 설계/카탈로그 우선·Intent Match, 레이아웃 추상화만. 실제 패턴 소유/적용은 50-rendering; 검색 필요 때만 수행 |
| 30-03 | 계승 | 30-proposal-strategy | 030 §2~9, 040 02/03, 005 §2, 035 §6 | 사업목표/고객과제/평가→핵심 메시지·차별화/전략가설→근거·실행성·RFP 매핑 검증→PM 결정. 전략은 요구 목록 재배열이 아니며 상세 설계가 아님 |
| 30-04 | 통합 | 30-proposal-strategy | 035 §2~5.1/6/7, 000 §7.2, 030 §8.3, 040 03/06 | Expansion ID와 후보/채택/보류/제외; 근거 태그/채택 상태 독립, 가치·타당성·RFP 충돌·근거·결정 연결. 별도 대장 강제 금지; 운영 태그 최종 노출 제외 |
| 30-05 | 통합 | 30-proposal-strategy | 030 §4~6/10~14, 025 §3, 060 §3 | 전략 상태 CURRENT/REVIEW/HOLD/SUPERSEDED, Strategy ID·Goal/Problem/Eval/KeyMessage/근거/실행방향/가치/연결; 상세 분석 분리, 변경은 영향 범위만 |
| 40-01 | 계승 | 40-design-baseline | 025 §2~6/7~9, 040 04/04A/B, 020 §9, 070 §7 | 공식 요구 내 Current Design Baseline 우선. CONFIRMED/ASSUMED/PENDING/SUPERSEDED, Source/Decision/영향 Ref, 승인 및 검증 이후 승격. 하위 최신 자료가 기준을 자동 대체하지 않음 |
| 40-02 | 통합 | 40-design-baseline | 025 §5/8/9, 040 04H, 060 §7 | 실제 사용 Domain/Sub만 기준 뷰; Architecture 상세 복제 금지; 영향 리스트≠수정 의무, 필요한 Current만 조회 |
| 40-03 | 계승 | 40-solution-architecture | 005 §2, 025 §3~6, 030 §10, 040 04A/04I, 045 §5.4/5.6 | 목표·논리·물리/배치·연계·데이터·AI·보안·운영·거버넌스 등 기능·데이터·기술·제품 계층 구분. 기준선·설계질문에 근거한 구조/관계·대안; 실제 제품·용량·책임은 근거/결정 분리 |
| 40-04 | 계승 | 40-solution-architecture | 040 04I, 020 §10.1, 052 §9.1.5A | 장비/구성품·SW Copy 안정 식별, 원문 번호/수량·물리/논리·별칭 구분, 재발급/중복계수 금지. 독자용 역할명과 관리 ID 분리; 사업별 발급 형식은 profile |
| 40-05 | 후속검증 | 40-delivery-planning | 025 §3/4/6/9, 010 §2.1, 080 §7, 805 §1~5(업무 사례) | WBS·선후행·역할/인수·시험·산정 조건, 미산정 인력/공수/일정은 0 또는 확정으로 오인 금지. 공식 일정·제약·기준선 연결; 표준 WBS/비용/리스크 상세 계약은 후속 설계 |
| 50-01 | 계승 | 50-proposal-content | 050 §4~8/14/18, 045 §5.6A, 052 §9.0; 218 사례 | 발주 목차·평가·작성책임·REQ/Purpose/Thesis/Logical Topic/Output Mode, 사용자 확정 KEEP/SPLIT/MERGE; 물리 페이지 수와 독립. 필요한 작성계획만 별도 |
| 50-02 | 계승 | 50-proposal-content | 045 §5.6, 052 §9.4.1~9.4.2, 095 §8.5G | Pre-Deepening 질문 생성→설계 질문·기본안·구조/과정·동작·통제·예외·검증·효과·Trace 심화→Deepening Sufficiency Gate. 질문 생성≠답/승격; 미확정 외부값과 가능한 기본안 구분 |
| 50-03 | 계승 | 50-proposal-content | 052 §9.4.2A, 045 §5.7, 095 §8.5G-A | Deepening PASS 후 초안에서 Pre-Richness 확장 및 RCH01~08(구체 기능/동작/E2E/판단측정/검증증거/차별화/고객가치/증거밀도) 적용, PASS/EXPAND/REVIEW/N/A+보강/재판정·BODY/DGM 목적지. 미해결 필수 EXPAND 금지 |
| 50-04 | 계승 | 50-proposal-content | 052 §9.4.3, 050 §13/18, 045 §5.7, 095 §8.6 | Final-Ready 의미 정본은 RFP 재진술이 아닌 제안 Thesis·Principles·Structure·Mechanism·Control·Effect/Evidence. 편집자가 핵심 설계를 다시 하지 않아도 되도록. Gate 부족하면 REVIEW |
| 50-05 | 계승 | 50-proposal-content | 050 §8/9/13, 052 §9.0/9.1/9.2/9.3, 040 05/05K, 095 §8.2/8.5O | 의미 정본 MD와 BODY/DGM 계약; 필요 0..N 시각 모듈, 서로 독립/보완/강화, 1:1 복제 금지. Body WHY/HOW/CONTROL/EFFECT, DGM WHAT/WHERE/REL/FLOW; 생략 사유·핵심 Topic·근거 보존 |
| 50-06 | 통합 | 50-proposal-content | 052 §9.1.1~9.1.7, 040 05B~05E, 055 §9, 095 §8.5C/D/E/F/J | Proposal core 개괄식, 설명 Card 제목+2~4 포인트/단순 Token 한 표현, 한글 표현 기본/통용 기술용어 예외·문장형 예외 사유. Validation support/제작 메타/내부 ID와 독자 메시지 분리. Visual Block First, 표는 필요 시 |
| 50-07 | 계승 | 50-proposal-content | 045 §5.6A, 050 §4.1/8, 052 §9.0, 095 §8.5P/Q/R/S | Topic split lossless/Parent semantic+visual baseline, Family+LTnn, Shared/Owner/Bridge/Reinforcing/LT-specific, Delta DROPPED=0; Child 자체 Final-Ready·필요한 추가 심화/Family Coverage·의도적 강조 유지 |
| 50-08 | 계승 | 50-proposal-content | 045 §5.7A/5.8B, 052 §9.2.5, 040 05N/05O, 095 §8.5V | Richness 뒤 Visual Deepening: 읽는 순서·우선순위·필수 객체/관계/경계·Owner handoff·retry/rework/종료·공통 Spine/다중 DGM 접점. 시각 설계 인계 및 표현 의무 Ref. 구현 결과 Visual Gate는 별도 |
| 50-09 | 계승 | 50-proposal-rendering | 055 §3/5/6/7/9/10, 050 §6/13/15, 045 §5.8, 095 §8.5/A/B/J | 독립 BODY/DGM 렌더/QA. 의미·수치·관계 보존; A4 세로+Auto Height 기본, 명시된 분량 제한만 물리 조판. 최소 9pt, Key Message+약 2줄 Editorial Summary 기본, DOM 완전 블록/가독성·표기 lint |
| 50-10 | 계승 | 50-proposal-rendering | 052 §9.2.1~9.2.4, 055 §8/10, 045 §5.8, 095 §8.3/4/8.5J/K | Purpose/Intent→Pattern→Renderer 후보 비교 Auto/Mermaid·HTML·SVG·PPT·Chart/Hybrid Fallback; 구조 보존 우선, 파일 수/Renderer 고정 금지. 필요한 복수 DGM·통합/분리/혼합 |
| 50-11 | 통합 | 50-proposal-rendering | 075 §1~5, 052 §9.2.3A, 055 §10.2, 095 §8.5K/L | VB Pattern Catalog 재사용/Intent SAME·COMPLEMENTARY·CONFLICT. 외부 검색은 Catalog 부족/복잡도·명시 요청 시, 내용/브랜드·고유 표현 복제 금지. 패턴 ACTIVE는 실제 QA 후, 독립 질문 DGM 보존 |
| 50-12 | 계승 | 50-proposal-rendering | 055 §3A/3B/12, 052 §9.3.1/9.3.3, 045 §5.8A, 095 §8.5H/R/T | 의미/시각/렌더 구조 Baseline 구분. NONE/CONTENT PATCH/STRUCTURAL REBIND/VISUAL REDESIGN; Soft Lock, Quality>Visual Completeness>Readability>Continuity, 변경 전후 실제 비교 및 QA PASS만 기준선 갱신 |
| 50-13 | 계승 | 50-proposal-rendering | 052 §9.0, 055 §12.2, 045 §5.7, 095 §8.5U | COMPOSE는 의미 정본과 QA 완료 독립 Fragment의 논리 편집; Order/Role/Dedup/Boundary, Coverage 행 단위 BODY Section/DGM. MAIN/SUPPORT/REDUNDANT-SUPPRESSED(완전 대체 증거)/REFERENCE(타 Owner 상세)/REVIEW. 고유 의미·Bridge 보존/DROPPED=0, 새 설계/요약 금지 |
| 60-01 | 통합 | 60-proposal-review | 060 §2~8, 070 §6~8, 080 §7~9, 095 §8.1/8.5H-A/8.5I | Source→REQ→Baseline/Strategy/Expansion/ARC→Topic/BODY/DGM→DEC/CHG 양방향 최소 추적/다대다. 영향·정합성 검사 및 Batch Sync; 개별 생산 Skill의 자기 QA와 종합 Review 구분 |
| 60-02 | 계승 | 60-proposal-review | 090 §3~9, 095 §8.1/8.1A/8.2~8.5V/8.6, 045 §9 | 관련 체크리스트·필수 공통 완료조건 및 실제 증거 검토; 추출/Content/Richness/Visual/Rendering/Composition 등 각 Gate를 독립 판정. 불충분/미검수 REVIEW, QA 파일 생성만으로 PASS 아님 |
| 60-03 | 후속검증 | 60-submission-preparation | 010 §2.1/§4 최종 제출 baseline, 045 §5.2A/§8, 095 §8.6; 490/590·250 사례 | 공식 제출물/평가·서식·파일·분량·비식별화 등 Source 기준 체크, 최종 승인된 제출본 버전/증거 보존, 발표 인계. 서류별 상세 검증·접수 절차는 후속 확정, 실제 제출 별도 승인 |
| 70-01 | 계승 | 70-proposal-presentation | 050 §6.3/11.3, 055 §5.3/11/12, 045 §7 PPTIFY, 010 §4 최종 제출 baseline | 발표 목적/평가/대상에 맞춘 스토리·16:9 재구성, 단순 축소·회전 금지; 정성제안·공식 요구와 사실 일관. 제출본 불변, 작성/발표 조건 확인 |
| 70-02 | 후속검증 | 70-proposal-presentation | 045 §7.1, 010 §4, 250/591/596·080 CHG-255~272(사례) | 제출본 근거매핑→장표별 원고/시간/발화·전환→Q&A·꼬리질문·리허설 피드백→큐시트/검증. 근거/발화 분리, 미확정 조건·실제 계측 보존; 사업별 장수·20분·장당 4개는 설정 |
| P01 | 설정분리 | 10-project-context | 000 §2~10, 010/020/025/030/060/070/080의 사업 데이터/이력 | 기관·사업명·실제 요구 ID/개수·평가배점·제품·사양·책임·날짜·결정·실측·Current 상태는 프로젝트 데이터. 신규 사업 초기 상태에서 시작; 기존 이력/QA만 회귀 근거 |
| P02 | 설정분리 | 50-proposal-content | 040 §3.3 CHS-400, 050 §4.2, 095 마지막 청정수소400 검사 | 공통 400 및 218 원문목차 행키/복합 Page ID 규칙은 사업별 번호 profile. 범용 Family/LT·논리 ID 원칙은 유지하되 신규 5xx PRP에 CHS-400 강제 금지 |
| P03 | 설정분리 | 50-proposal-rendering | 055 §3C, 052 §2, 075 §3/4 | 청정수소 Golden Sample·색상·폰트·px·여백·레이아웃은 사업별 profile. 공통 디자인과 목차 자율성은 일반화, 70/30 비유를 QA 수치로 도입 금지 |
| P04 | 설정분리 | 40-solution-architecture | 040 04I, 025 §4/5.4, 020 §4.5, 212 대장 참조 | 실제 장비번호/역할/개체 ID·별칭·배치 형식/기술 채택값은 프로젝트 설정·대장. 원문과 독립 식별·추적 원칙만 계승 |
| P05 | 설정분리 | 70-proposal-presentation | 045 §7.1, 055 §11, 250/591/596 사례 | PM 단독 20분/60장, 큐시트 A4 가로 4장표, 실제 591/599 파일명·시간표·뷰어·폰트는 프로젝트 조건. 범용 생성 로직은 설정값화 검토 |
| P06 | 설정분리 | 10-project-context | 040 §3.1/3.4~3.5, 000 §9.2, 045 §7.1 | 로컬/Drive 경로, 기존 Viewer·PS/Python 경로/OS·폰트는 실행환경/프로젝트 설정. Archive Index/Viewer/연계 스크립트는 신규 기본 구성 제외; 현행 자료 자동 이동·이름 변경 금지 |
| X01 | 대체/비이관 | 공통 계약 | 040 04H/§3.2~3.5/§4, 010 §2.1/5, 045 §5.2A, README §4.2 | 기존 101/102·3xx ARC·4xx PRP·5xx PPT·7xx MGT 번호의 신규 실행 하드코딩을 새 역할 기반 Namespace로 대체. 과거 물리 Ref·번호·원본 불변; 변경 이력에만 legacy 유지 |
| X02 | 대체/비이관 | 공통 계약 | 005 §3/사용 방법, 040 §3.4, 090 §8, README §4.2 | 기존 18개 공통/관리 문서 일괄 복제와 _AI_WORKFLOW 고정 공통 경로를 신규 Plugin 규칙·선택 Control로 대체. 내용 유효 규칙은 이관; 기존 정본 파일 미변경 |
| X03 | 대체/비이관 | 50-proposal-rendering | 052 §2 L24, 040 §3.4.1 L615, 075 및 055 §9.7, 095 §8.5L | 052의 Visual Benchmark=070은 구 참조. 070 Decision Log/075 Visual Benchmark 현행 역할 우선, 새 계약은 논리 역할로 참조. 기존 원문 수정 금지 |
| X04 | 대체/비이관 | 20-requirement-analysis | 020 §4.4/4.5 및 말미 CHG-040, 010/020 metadata | 606 'Current'·211 통합조회 문구는 역사적 기록, 현재 607 및 210/211 Archive 관계를 우선 조회. 예전 상태/값은 이력·회귀용; 신규 Skill에 해당 사업 번호·판정 내장 금지 |
| X05 | 대체/비이관 | 공통 계약 | 040 §2/04C/§5, 005 §3/관리원칙, 050 §9, 090 §8 | 상위 원칙-실행절차-상세 계약-체크리스트의 중복 본문을 단일 규칙 정의+필요 참조·검사 증거로 대체. QA 독립 검사 자체는 삭제/간소화하지 않음 |

## 5. 중복 규칙 및 실제 충돌 처리

### 5.1 중복 정의 정리

| 규칙 중복 위치 | 단일 정의 권장 | 소비자/검사 유지 항목 |
|---|---|---|
| 000·005·010·020·025·040의 근거 분류/설계 우선순위 | 공통 계약이 독립 축과 권한 경계를 정의, 10-source-management가 Evidence 등록, 40-design-baseline이 Design 선택을 소유 | 20/30/40/50/60/70는 관련 승인·근거 Ref만 사용 |
| 040 04C·090·095의 Health 및 구조 분리 | 공통 계약의 책임·선택조회 기준 | 단계 QA에서 적용 이유/결과만 검사. 파일 크기만으로 문서 분할 금지 |
| 040 04F/H·045·060·070·080·095의 변경 운영 | 공통 계약에 상태 전이/쓰기/영향 경계 | 생산 Skill은 실제 DEC/CHG/Trace 갱신, 10-feedback 접수 및 60 종합 정합성 검사 |
| 010·040·045·090·095의 추출/QA | 20-extraction의 원문 충실성·EXTRACT/QA 계약 | 10-source 등록 및 20-analysis 인계; 60은 판정·증거/영향 검토. 원문 대사 재실행이 필요한 경우만 실행 |
| 040 Rule05 계열·045·050·052·055·095의 콘텐츠/렌더 | 50-content가 의미·논리 Topic·심화 계약, 50-rendering이 출력/편집/표현 기준을 정의 | 60의 종합 QA 및 독립 관련 축; 생산 Skill의 단계별 검사 유지 |
| 075·052·055·095의 Benchmark | 50-rendering에 패턴/적용 계약, 30-research에 선택적 외부 조사 | Intent Match·고유 의미 보존·출처/사용근거 검사 |

### 5.2 충돌 및 낡은 규칙의 처리 결정

| ID | 실제 관측 | 적용 결정/제약 |
|---|---|---|
| CF-01 | 040 §3.2, 045 §5.2A의 기존 101/102·3xx ARC·4xx PRP·5xx PPT·7xx MGT와 승인된 README §4.2 신규 Namespace 차이 | 신규 사업은 1xx SRC, 2xx EXT/ANL(201/202 기본), 3xx RSH/STG, 4xx ARC/MGT, 5xx PRP, 6xx QA/REV/SUB, 7xx PPT. 0xx/8xx/9xx 공통. 기존 파일과 당시 번호·Ref는 절대 재번호화하지 않음. 논리 역할로 인계 |
| CF-02 | 040 §3.4의 기존 공통 10개 위치와 신규 Plugin 분리 | 8개 Project Control 역할 중 필요한 것만 Root; 공통 규칙은 Plugin 소유. 신규 사업에서 구 공통 파일 일괄 복제 금지. 기존 정본은 읽기 전용 |
| CF-03 | 052 §2 L24에 Visual Benchmark 070, 040 §3.4.1 L615 및 실제 075/095에는 075 | 신규 계약은 Visual Benchmark 논리 역할/075로 매핑, 070은 Decision Log. 기존 정본 자체는 수정하지 않음 |
| CF-04 | 020 §4.4의 606 'Current'·§4.5의 211 조회와 020 메타/말미 CHG-040의 607/210 Current, 211 Archive | 후속 Current 매핑으로 당시 자료를 해석. 606/211은 이력 비교에 한정. 010의 공고 이전 QA 600~603와 607/608 현행 판정도 같은 경계. 값/식별자는 사업 데이터, 신규 규칙에 직접 삽입하지 않음 |
| CF-05 | 045 §5.2A·090 §5.8·095 §8.1A의 정식 추출 범위는 현재 v0.1.1 단일 PDF PoC보다 넓음 | SEC 정식 전체 매핑, 복수 Source/Child Set·전수 Visual Inventory·정식 Formal QA 등은 보완 후보(20-04~06). 이번 02에서 기능 확장 금지, v03 및 04/G5에서 필요 범위 확인 |
| CF-06 | 040 §3.3/050 §4.2/055 §3C/095 말미의 CHS-400 복합번호·골든 샘플, 045 §7.1의 해당 발표 큐시트 고정 조건 | 사업별 profile/데이터로 분리, 일반 Topic Family/LT·시각 의미·최종 근거·발화/시간 관리 원칙 계승 |
| CF-07 | 040 04F의 통상 업무 최소 검증/5줄 보고와 090·095의 Formal Gate/독립 검증 | 간단 검토·국소 수정에 최소 영향/보고 원칙 유지. 요청된 독립 QA·최종 마감 검증의 필수 범위를 생략하는 근거로 사용하지 않음. 기존 개발·검증 이력 보존 |

'대체/비이관'은 신규 실행계약으로 넣지 않는다는 뜻이며, 현행 정본의 삭제·정정·개명 또는 과거 결정 무효화가 아니다.

## 6. 신규 15개 Skill의 소유권과 관리 데이터 경계

| Skill | 대표 소유 업무/판정 | 주 산출물 역할 및 주요 접점 |
|---|---|---|
| 10-project-context | 사업 초기화·상태/경로/Current 관리 | 000, 필요한 사업별 Control, 승인된 파일 관리 |
| 10-source-management | Source 등록·권위/원본-파생/정정·Current | 010·1xx SRC, 필요 9xx REF; 20 QA 상태 Ref 수용 |
| 10-feedback-management | 피드백/결정 접수·영향/반영 추적 | 승인된 070/080/060 연결, 필요 8xx WRK; 실제 수정은 대상 Skill |
| 20-requirement-extraction | EXTRACT / 독립 QA EXTRACTION | 2xx EXT, 6xx QA, 필요한 010/020 접수; 원문 불변. 20 분석과 분리 |
| 20-requirement-analysis | 필수 QA PASS 범위 해석·설계 질문·표현 의무 | 2xx ANL 및 020 분석; 40/50으로 인계 |
| 30-proposal-research | 출처/기술·도메인 조사 및 비교 | 3xx RSH, 필요 8xx/9xx; 근거 등록은 10 |
| 30-proposal-strategy | 목표·평가·확장후보·차별화/채택 | 030·3xx STG; 025/070·40/50 연결 |
| 40-design-baseline | 승인된 현재 공통 설계조건·승격 | 025 및 결정 Ref; Architecture 상세와 구분 |
| 40-solution-architecture | 논리/물리·기능/데이터/기술 구성 및 설계 검토 | 4xx ARC; 025/20 분석/30 전략, 후속 50 |
| 40-delivery-planning | 일정/WBS·인력/공수·역할·시험/검수·리스크 | 4xx MGT, 필요 8xx WRK; 공식 범위·설계/미확정 조건 |
| 50-proposal-content | 작성계획·논리 Topic·심화·Final-Ready·BODY/DGM 의미계약 | 5xx PRP MD/편집 인계; 20/30/40 근거·50-rendering 인계 |
| 50-proposal-rendering | BODY/DGM 독립·COMPOSE·표현 QA/Regression | 5xx PRP 표현 및 편집 결과; 의미 변경은 50-content로 반환 |
| 60-proposal-review | 종합 요구/평가/근거/시각·추적/변경 영향 QA | 6xx QA/REV, 060·필요 020/080; 각 단계 판정 소유권 유지 |
| 60-submission-preparation | 제출물·형식·비식별화·최종 패키지·승인본 관리 | 6xx SUB, 최종 5xx/7xx Ref 및 Source 감사 기록; 실제 제출 별도 승인 |
| 70-proposal-presentation | 발표 스토리/장표·제출본 분석·원고·질의·리허설 | 7xx PPT, 필요 2xx ANL; 승인된 제출본/발표조건, 피드백 연결 |

소유권은 주 정의/산출 책임 기준으로 교차 번호대 사용을 금지하지 않는다. 생산 Skill은 자신의 범위에 대한 QA/상태·Trace 갱신을 할 수 있으나 다른 Skill의 확정 판정·의미 정본·승인 상태를 우회하지 않는다. 전체 Skill의 필수 순차 호출이나 일괄 파일 생성은 요구하지 않는다.

## 7. QA 계약 배분 및 필요한 인계

| 현행 QA 범위 | 주요 적용·검사 책임 |
|---|---|
| 095 §8.1, 090 Health | 각 생산 Skill의 필요한 검사 + 60 종합 검토 |
| 095 §8.1A | 20-extraction 독립 QA. 20-analysis는 필수 축 현재 PASS/Ref 확인, 60은 해당 증거/범위 검토 |
| 095 §8.2/8.2A, 8.5C~G-A, 8.5M/N/O | 20 분석 인계와 50-content 의미·심화·표현 의무·독자용 내용; 50-rendering 실제 표시 검증 |
| 095 §8.3/8.4/8.5/A/B/D~F/J/K/L | 50-rendering Pattern·Renderer·A4·가독성·HTML·표기·Benchmark 실제 검사 |
| 095 §8.5H/H-A/I | 공통 영향/선택 변경 기준, 10-feedback 및 실제 대상 Skill, 60 종합 검토 |
| 095 §8.5P/Q/R/S | 50-content Topic/Family/semantic delta와 LT Deepening; 50-rendering visual delta/실제 결과; 60 종합 |
| 095 §8.5T/U/V | 50-rendering 기준선/COMPOSE/시각 결과 검증, 50-content 명시 의무/Visual Deepening 인계; 60 종합 확인 |
| 095 §8.6 | 해당 Topic의 공통 완료 Gate; 60 최종 종합. 추출 단독 PoC에 제안 Content Gate를 억지 적용하지 않음 |

**업무 인계 기본 흐름:** Source 등록 → EXTRACT → 독립 QA → 필수 범위 PASS → Requirement Analysis. 연구/전략/설계는 필요한 선행과 승인 상태에 따라 선택·반복한다. Final-Ready 설계는 Pre-Deepening/Deepening Sufficiency → 초안/Pre-Richness/Richness → Visual Deepening → 의미 계약·Final-Ready → 독립 렌더/관련 QA → 필요 COMPOSE/Visual Gate → 제출용 종합 검토. 일부 리뷰/발표는 필요한 범위에서 독립 실행 가능. Gate 순서/증거를 유지하되 모든 업무를 한 번에 강제 호출하지 않는다.

## 8. 기존 PoC와 후속 규격 차이

| 항목 | 현재 v0.1.1 소스 확인 | 다음 단계 경계 |
|---|---|---|
| 공통 실행계약 | Project Root, Source·Ref·Scope·Write, 원본 불변, 상태 분리 최소 구현 | 04 공통 계약 상세화; 다른 Skill의 계약/권한/상태·인계 정리 |
| 추출 | 단일 PDF의 명시 범위, 201/202, SF-01~07 원문/경계/표/시각 증거 보강 | 기존 1·2차 품질 개선 유지. 3차 v03 보류; 실행 검증 전 추가 성공 선언 금지 |
| 독립 QA | Control Total, 범위별 판정, 후보/확정 구분, 해당 201/202 본문 수정 금지 | 현행 정식 범위(SEC·복수 Source/Child/전수 Visual 및 전체 Formal QA)와 차이를 20-04~06으로 관리 |
| 010/020 | 필요한 등록/접수 선택 연계 | 후속 source-management/requirement-analysis의 소유·필드 규격, 실제 연계 검증 |
| 40/50/60/70 상세 업무 | 아직 미구현 | 업무별 규칙 이관 및 단독/연계 회귀 |
| 운영 지원 도구 | 현행 9개(README §2.3) 목록 확인 | Viewer/210 sync·CHS-400 식별·큐시트 등은 해당 승인 업무에서 재사용성·경로·권한 검토. Archive Index/Archive 링크 동기화 2종은 신규 기본 재사용 제외(5-1). 전체 코드 전수 audit/실행 미수행 |

## 9. 외부 재사용 검토 연계 및 우선 보완

이 단계에서는 외부 소스의 재설치·재조회 및 코드를 도입하지 않았다. 기존 EXTERNAL_SKILL_REUSE.md의 9개 저장소·15개 매핑을 사용한다.

| 연결 영역 | 관련 후보 | 제안 방향 |
|---|---|---|
| 10-feedback | OneWave Meeting Intelligence/Meeting to Tasks | 의견/결정/행위 추출 방법 참고, 070/080/060에 맞춤 |
| 20-analysis/60-review | Microsoft HVE Requirements Author / Proposal Response | 검증 가능한 요구·주장/근거/Q&A 추적 및 미해결 상태 보강. Formal Gate/Compliance 자체 계약 우선 |
| 30-research/strategy | HVE RPI Research, Deep Research, gener8v | 조사·근거·Gap/차별화 모델 참고, 고정 수주 판단·외부 임의 승인 제외 |
| 40-design/plan | HVE ADR/Architecture/Functional Planner/Risk Register | 설계/선후행·리스크 구조 참고. 공식 요구·미확정 범위·원문 계승 우선 |
| 50/60/70 | 호스트 PDF/DOCX/PPTX/XLSX 및 kordoc 후보, 도식 도구 | 범용 기능 우선 재사용. 실제 채택에는 라이선스/보안·환경·원문 정확성·시각 의미 검증 필요 |
| 공통 개발/검증 | OpenAI/Anthropic Skill Creator, Agent Skills Evals | 표준 구조·호출·대표/예외·이전 대비 회귀 및 가능한 시간/토큰 측정. 별도 시스템 선구현 불필요 |

후속 진행(2026-12-09): 04 공통 규격 및 인터페이스 개발 설계가 [SKILL_COMMON_CONTRACT.md](SKILL_COMMON_CONTRACT.md)에 정리되었다. C01~C15의 공통 계약 및 15개 업무의 입출력·인계·쓰기 경계와 Namespace 세부 원칙을 해당 문서에서 확인한다. 이 문서의 이관 분류·원문 근거는 그대로 유지한다. 다음 05 배포 방식은 기존 단일 Plugin·분류체계 유지. G4 3차 검증은 사용자 별도 착수 지시. 10 비교검증·11 공통 구조 확정 이후 후속 Skill의 세부 절·필드·스크립트/템플릿을 선택 개발한다. G5 전체 상세 규칙 이관 완료나 후속 Skill 구현 완료를 선언하지 않는다.

## 10. 읽기 전용 근거 스냅샷 및 확인사항

분석 착수 시 18개 기준 문서의 SHA-256을 확인했다. 상대 위치: 000/010/020/025/030/060/070/080은 사업 Root; 그 외 10개는 _AI_WORKFLOW. 아래 지문은 출처 재현용이며 실제 사업 데이터의 채택을 뜻하지 않는다.

| 파일 | bytes | lines | SHA-256 |
|---|---:|---:|---|
| 000_AI_PROJECT_CONTEXT.md | 47862 | 390 | `A52BFB50B8A9B012DCCCCEF300F31D34CA6300074B123017DCAB69BB5FD09723` |
| 005_AI_PROJECT_INSTRUCTION_TEMPLATE.md | 11172 | 172 | `F97BE179D95D107E573AC3BBA5E7F9C40136769E7717887B65A42AA62ED48AC2` |
| 010_AI_SOURCE_INDEX.md | 171542 | 1138 | `AFC70CEC4C88A94C2A46725A24875EE08A3DBE951D84200254D7D5EB1CC8FF07` |
| 020_AI_REQUIREMENT_INDEX.md | 268223 | 784 | `AC6F7F7AB0F4DC4C3319740C4F33307DECA478F5BCD4501F74F00B367902628E` |
| 025_AI_DESIGN_BASELINE.md | 45329 | 342 | `3D9C2011E1D628DBF889BCC190E3ED9E24A6EEB342BAC19F55C0ABA26C05E29D` |
| 030_AI_PROPOSAL_STRATEGY.md | 15950 | 320 | `033D6DA5C7ABF58D46683F4AA74A94C7DF0A96F67F54D731DE6D390E8FED8C60` |
| 035_AI_PROPOSAL_EXPLORATION_RULE.md | 5818 | 112 | `87CA37A094F1122ADE759E166A55FDE55560843E6C679DB4549D627376B93C18` |
| 040_AI_PROPOSAL_RULE.md | 73991 | 798 | `9655FFA10CA08F4C89A6094A73CAF908CF608CB010DC9E3B5E3A5FF2B873D8CE` |
| 045_AI_PROPOSAL_EXECUTION_GUIDE.md | 77631 | 694 | `903042E5AC69F5A1C1D91BC29D5205961F6E0CDED66AED45DC39AAC23852C552` |
| 050_AI_PAGE_SCHEMA.md | 32279 | 503 | `FB901D41E5C5828D175074E35D6D076E5EC0A3090621844B5FA9625075BD90CA` |
| 052_AI_CONTENT_MODULE_CONTRACT.md | 62486 | 735 | `0ABB6E54D8BD21F93F1095B28E19150A5243342E174F8678D33FBEBDF020A678` |
| 055_AI_RENDERING_PROFILE.md | 59525 | 822 | `353CBBC1B35B4034B9BD02F6005CAACCF1EAEFB3BB100F729FB9A7280198A3F2` |
| 060_AI_TRACEABILITY.md | 193887 | 1656 | `9DDBE5804F284D4C92F7CF095E5D199EE547532DAA51C286DE42BDB98BFC12E4` |
| 070_AI_DECISION_LOG.md | 65619 | 477 | `6792BB97FA2C74EBE32BDBB28D64E0F8E6F56F80EBA6407F3BB08E84857EFBCB` |
| 075_AI_VISUAL_BENCHMARK.md | 4275 | 56 | `F239C0DFE45C25EBE0AFB8C65528BDC1563F2D34B5C9AB33C7453D4D1F4E91D6` |
| 080_AI_CHANGE_LOG.md | 427848 | 3157 | `4363869E9D0EBA609F8A25D876FC49DF30F8CA63C14564CDF54DD7662BAB7978` |
| 090_AI_QA_RULE.md | 20706 | 299 | `C338AED2D8D135B801B38D8EB793B507D2972E0C6584E1CD30CBC704F563DE93` |
| 095_AI_QA_CHECKLIST.md | 74720 | 706 | `4771071871CAEBC5058F606D0C244BAE9669D53811D14E9E71AD4B0746BE45B8` |

보호 경계: 현행 Workflow 문서/사업 원본·산출물 및 기존 Plugin/테스트의 실행 내용 변경 없음. 새 이관 문서는 개발 저장소에만 등록한다. 현재 02의 분석 산출 및 매핑은 완료되었으나 실제 이관 코드·상세 계약·전수/회귀 검증은 후속 단계에 남겨 둔다.
