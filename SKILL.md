---
name: super-interview
description: "구현 전에 요구사항을 명확히 하고, discovery와 design review를 거쳐 승인 가능한 설계 spec으로 수렴시키는 통합 skill."
version: 1.0.0
author: pinion05
license: MIT
metadata:
  tags: [requirements, clarification, design, specification, brownfield, readiness, ambiguity, discovery, planning]
  related_skills: [writing-plans]
  argument_hint: "[--quick|--standard|--deep] [--show-scores] [--threshold 0.20] <topic or change request>"
  outputs: [docs/super-interview/specs/YYYY-MM-DD-<topic>-design.md, docs/super-interview/interviews/YYYY-MM-DD-<topic>-interview.md]
---

# super-interview

구현 전에 요구사항을 명확화하고, 필요한 수준만큼 탐색한 뒤, 승인 가능한 설계 spec으로 정리하는 통합 skill.

핵심은 단순하다.
- 성급히 구현하지 않고 먼저 의도, 범위, 경계를 명확히 한다.
- 필요한 만큼만 discovery를 진행한 뒤 design gate를 거쳐 하나의 canonical spec으로 수렴한다.
- ambiguity를 체계적으로 줄이고 readiness를 확인한 뒤에만 설계로 넘어간다.

즉, 이 스킬은 discovery와 design을 하나의 흐름으로 묶되, 둘을 섞지 않는다.
항상 먼저 ambiguity를 줄이고, 충분히 명확해졌을 때만 설계로 넘어간다.

<HARD-GATE>
사용자에게 검토 가능한 설계를 제시하고 승인을 받기 전까지는:
- 구현 스킬을 호출하지 않는다.
- 코드를 작성하지 않는다.
- 스캐폴딩이나 실행 가능한 구현 행동을 하지 않는다.
</HARD-GATE>

예외: 사용자가 greenfield 프로젝트에서 "레포 먼저 팔까/만들까"처럼 repository bootstrap을 명시적으로 원하면, 구현 전에도 **빈 repo + 문서-only baseline**은 허용된다. 이때도 실행 가능한 앱/패키지/스캐폴딩은 만들지 않는다.
- repo 생성 전 이름/visibility를 확인한다.
- GitHub는 `main`을 README/license 등으로 먼저 초기화해 default branch가 문서 브랜치로 잡히는 것을 막는다.
- 별도 docs branch(예: `docs/super-interview`)를 만들어 interview/spec만 누적한다.
- 첫 interview log에는 repo URL, baseline path/branch, repo-first 결정, 아직 미해결된 ambiguity를 기록한다.
- commit/push 여부는 별도 확인한다.

이 게이트는 작은 요청에도 적용되지만, 작은 요청은 discovery와 design을 아주 짧게 압축할 수 있다.

## 기본 철학

1. 항상 discovery는 하되, 깊이는 적응적으로 조절한다.
- simple task라서 discovery를 생략하지 않는다.
- 이미 확인 가능한 사실을 먼저 확인한 뒤, 필요한 최소 질문만 던진다.

2. 질문 단계와 설계 단계를 섞지 않는다.
- discovery 중에는 ambiguity를 줄인다.
- readiness에 도달하기 전에는 설계를 밀어붙이지 않는다.
- readiness 이후에만 옵션 비교와 설계 합성을 시작한다.

4. canonical artifact는 하나를 기본값으로 유지한다.
- 기본 산출물은 design spec 한 파일이다.
- readiness 판단, discovery notes, assumptions, key entities가 더 필요하면 가능하면 spec 본문이나 appendix에 포함한다.

5. 인터뷰 진행 로그는 별도 파일로 누적한다.
- 질문을 시작하면 즉시 interview file 경로를 정한다.
- 각 질문과 각 답변은 매 라운드마다 interview file에 append한다.
- 최소 단위는 `질문`, `사용자 답변`, `해석/결정`, `남은 ambiguity`다.
- 이 인터뷰 파일은 process artifact이고, canonical design artifact는 여전히 spec이다.

6. 구현 전 handoff는 하나로 고정한다.
- spec 승인 전에는 구현으로 가지 않는다.
- 승인 후 다음 planning 단계는 `writing-plans` 하나만 사용한다.

## 언제 쓰는가

### `--quick`
- 이미 요청이 구체적이거나 작은 변경인 경우
- 질문 수를 최소화해야 하는 경우
- 내부적으로만 readiness를 판단하고 점수/ontology는 생략 가능

### `--standard`
- 기본 모드
- 대부분의 기능 추가, 변경, brownfield 확장
- weakest dimension 중심 discovery 진행

### `--deep`
- 고비용/고복잡도 변경
- ambiguity scoring
- ontology extraction / stability tracking
- readiness gating
- challenge modes

추천 상황:
- 시스템 경계가 복잡한 brownfield 변경
- 여러 하위 시스템이 얽힌 설계
- 사용자가 “추정하지 말고 명확히 하자”를 강하게 요구한 경우
- 용어/경계가 자주 흔들려 설계 drift 위험이 큰 경우

## 핵심 운영 원칙

1. 한 번에 질문 하나
- 서로 다른 결정을 한 번에 묶어 묻지 않는다.

2. 가장 큰 병목 모호성을 먼저
- 사소한 디테일보다 rework를 크게 만드는 ambiguity를 우선 줄인다.

3. 이미 확인 가능한 사실은 다시 묻지 않음
- 코드, 설정, 문서, 리서치로 알 수 있는 것은 먼저 확인한다.
- 사용자에게는 사실이 아니라 결정을 묻는다.

4. fact와 decision을 분리
- “지금 무엇이 존재하는가?”와 “그것을 유지할 것인가?”를 구분한다.

5. 질문은 assumption-exposing이어야 함
- feature checklist를 읽는 식으로 질문하지 않는다.
- intent, tradeoff, boundary, success criteria를 드러내는 질문을 우선한다.

6. 충분히 명확해지면 질문을 멈춤
- endless interview를 하지 않는다.
- scope, constraints, outputs, success criteria, non-goals, context가 충분하면 design으로 넘어간다.

7. 범위가 너무 크면 먼저 분해
- 하나의 spec으로 다루기 어려우면 subproject로 나눈다.
- 각 단위는 별도의 spec → plan → implementation cycle을 가진다.
- 이 스킬은 먼저 첫 번째 단위만 다룬다.

8. YAGNI를 기본값으로 둠
- 모호하거나 욕심나는 확장은 뒤로 미룬다.
- 가장 단순하지만 가치 있는 버전을 우선한다.

## 전체 흐름

### 0. Invocation Anchor
사용자가 `superinterview`, `super-interview`처럼 모드명만 말하고 주제를 주지 않으면, 이전 대화나 임의 프로젝트를 추정하지 않는다.
먼저 “어떤 주제로 super-interview를 시작할지”만 중립적으로 확인한다.

### 1. Context Scan
먼저 현재 프로젝트 상태를 확인한다.
- 관련 파일, 문서, 최근 변경, 기존 패턴 확인
- brownfield라면 구조와 경계를 fact로 정리
- 필요하면 외부 리서치로 최신 사실 수집
- 사용자가 topic을 짧게 말했을 때 이전 세션/다른 과제 맥락을 임의로 끌어오지 않는다. 기준 topic이 불명확하면 한 문장으로 확인하고, 사용자가 “아니/주제 변경”처럼 전제를 교정하면 기존 추정은 즉시 버리고 새 baseline에서 이어간다.
- 사용자가 `superinterview`처럼 스킬명만 말하고 주제를 주지 않으면, 이전 대화/기억에서 임의 주제를 끌어오지 말고 중립적으로 “어떤 주제로 진행할까?”부터 확인한다.
- 사용자가 `superinterview`처럼 skill 이름만 호출하고 주제를 주지 않으면, 과거 대화/기억에서 임의 주제를 끌어오지 말고 먼저 “어떤 주제/변경을 인터뷰할까?”만 묻는다.
- 인터뷰 중 사용자가 “주제 변경”을 말하면 이전 확정사항은 폐기하고 새 주제로 baseline/goal을 다시 잡는다. 단, 여전히 유효하다고 사용자가 명시한 제약만 carry-over한다.
- 사용자가 `superinterview`처럼 모드명만 말하고 주제를 주지 않으면, 이전 대화나 임의 맥락을 추정하지 말고 먼저 대상 주제를 한 문장으로 확인한다.

brownfield anchoring 규칙:
- 브랜치, worktree, 산출물이 여러 개 보이면 질문 전에 기준 baseline을 먼저 정한다.
- 사용자가 명시하지 않았다면 merge/test용 복제본보다 실제 변경 대상 repo/worktree/branch를 baseline으로 본다.
- 다른 worktree의 스크린샷, 리포트, fixture는 evidence로만 쓰고, 코드 맥락 질문은 baseline 기준으로 다시 anchor한다.
- baseline 자체가 불분명하면 그 사실부터 짧게 확인하고, baseline이 정해지기 전에는 세부 설계 질문으로 들어가지 않는다.

### 2. Scope Check
요청의 크기와 구조를 판단한다.
- 여러 독립 하위 시스템이 섞여 있으면 먼저 분해
- 하나의 spec으로 처리 가능한지 판단
- 너무 크면 subproject 목록과 권장 순서를 제시하고 첫 번째 단위만 진행

### 3. Visual Companion 제안 (선택)
앞으로 다룰 내용이 시각적으로 설명될 때 더 잘 이해될 것 같다면, companion을 독립 메시지로 제안한다.
- mockup
- wireframe
- layout 비교
- architecture diagram
- 시각 디자인 비교

텍스트 질문과 섞지 않는다.
사용자가 거절하면 텍스트만으로 계속 진행한다.

### 3.25 Greenfield Repository Bootstrap (선택)

사용자가 greenfield 프로젝트에서 "레포부터 만들까", "repo 먼저 파자", "GitHub 먼저 만들자"처럼 묻는 경우:
- 레포 생성 자체는 허용할 수 있다.
- 단, 구현 전 hard-gate는 그대로 유지한다.
- 허용 범위는 빈 repo, README/라이선스 같은 최소 메타데이터, `docs/super-interview/...` 설계 산출물 저장 공간까지다.
- 코드, 실행 가능한 스캐폴딩, 패키지 초기화, 프레임워크 선택은 spec 승인 전에는 하지 않는다.
- GitHub repo를 만들면 empty-repo default-branch pitfall을 피하기 위해 `main`을 먼저 초기화/푸시한 뒤 문서 브랜치나 spec 파일을 추가한다.
- 사용자에게 repo 이름/visibility 같은 실제 결정 하나만 먼저 묻고, 설계 세부질문과 섞지 않는다.

### 3.3 Post-interview docs consolidation

사용자가 기존 super-interview 산출물이 있는 repo에서 "docs/ 만들자", "문서 정리하자", "docs로 빼자"처럼 요청하면, 새 인터뷰를 다시 시작하지 말고 기존 interview log를 baseline으로 문서-only 정리를 진행한다.

운영:
- 먼저 target repo/worktree/branch와 `docs/super-interview/interviews/*`를 확인한다.
- 이미 기록된 결정(예: CLI-first, trace artifact 기본 ON, canonical node/edge contract)을 일반 docs로 승격한다.
- 최소 문서 세트는 `docs/README.md`, `docs/architecture.md`, `docs/contracts.md`, `docs/cli.md`, `docs/testing.md` 정도로 충분하다.
- root `README.md`에는 docs index 링크만 추가한다.
- 코드, 패키지 초기화, 실행 가능한 스캐폴딩은 여전히 금지한다.
- 문서 안 로컬 링크와 JSON 예시는 커밋 전 검증한다.
- 이미 존재하는 interview log는 지우거나 요약 덮어쓰기하지 말고 `docs/super-interview/...`에 보존한 채 링크한다.
- push/PR은 사용자가 명시하지 않으면 하지 않는다.

### 3.5 Interview File 초기화
첫 실제 discovery 질문을 던지기 전에 interview file을 만든다.

기본 경로:
`docs/super-interview/interviews/YYYY-MM-DD-<topic>-interview.md`

운영 규칙:
- 첫 질문 전에 metadata, baseline, 현재 목표를 먼저 적는다.
- 질문을 하나 던질 때마다 그 질문 문구를 즉시 append한다.
- 사용자가 답하면 그 답변을 요약/정규화하지 않은 형태에 가깝게 append한다.
- 그 다음 `해석/결정`과 `남은 ambiguity`를 짧게 append한 뒤에만 다음 질문으로 넘어간다.
- 사용자가 전제를 교정하거나 주제를 변경하면, 그 사실도 interview file에 명시적으로 남긴다.

즉, discovery는 채팅 안에서만 진행하지 않고, 매 라운드마다 interview file과 동기화된 상태로 진행한다.

### 4. Discovery Loop
현재 가장 큰 ambiguity axis를 줄이는 질문 하나를 던진다.
- 한 메시지에 질문 하나만
- 가능하면 객관식 또는 좁은 질문 선호
- weakest dimension을 우선 공략
- 한 세부사항만 너무 오래 파지 않도록 breadth control 유지

답변 해석 규칙:
답변 해석 규칙:
- 사용자가 제시한 보기와 정확히 매칭되지 않는 shorthand(`A`, `2번 같은 쪽`, `전자`)로 답하면 추정하지 말고, 실제 선택지에 매핑하는 짧은 확인 질문을 한 번 더 한다.
- 단, 모바일/메신저 입력에서 `22`, `111`처럼 같은 숫자가 반복되고 그 숫자 하나가 유효한 객관식 선택지이면 반복 입력으로 보고 해당 선택지로 처리한다. 인터뷰 로그에는 원문 답변을 그대로 남기고 해석/결정에 “반복 입력으로 N번 선택으로 해석”을 명시한다.
- 사용자가 답 대신 질문의 전제(branch, baseline, artifact, 목표 이해)를 교정하면 그것을 우선 context/constraint 업데이트로 반영한다.
- 사용자가 답 대신 질문의 전제(branch, baseline, artifact, 목표 이해)를 교정하면 그것을 우선 context/constraint 업데이트로 반영한다.
- 사용자가 답 대신 질문의 전제(branch, baseline, artifact, 목표 이해)를 교정하면 그것을 우선 context/constraint 업데이트로 반영한다.
- 사용자가 답 대신 질문의 전제(branch, baseline, artifact, 목표 이해)를 교정하면 그것을 우선 context/constraint 업데이트로 반영한다.
- 사용자가 “주제 변경”, “아니”, “그게 아니라”처럼 요청 자체를 바꾸면 이전 goal/scope/constraints를 끌고 가지 말고 context를 리셋한다. 단, 여전히 유효한 상위 결정(예: greenfield/기존 repo 여부)만 명시적으로 재확인하거나 유지한다.
- 전제가 교정된 경우 필요한 사실을 다시 확인한 뒤, 미해결 결정만 이어서 묻는다.
- 이미 해소된 부분까지 처음부터 다시 인터뷰하지 않는다.

discovery guardrails:
- fast-path: 주요 축이 모두 충분히 명확하면 추가 질문 없이 readiness check로 바로 이동한다.
- stall rule: ambiguity가 3라운드 동안 거의 줄지 않으면, ontology 정리나 문제 재-framing 질문으로 전환한다.
- soft warning: 질문이 길어지면 현재 남은 불명확 축과 진행/종료 선택지를 요약한다.
- hard cap: 계속 같은 수준의 모호성만 반복되면 risk를 명시한 spec으로 수렴하고 인터뷰를 종료한다.
- early exit: 사용자가 이 정도면 충분하다고 판단하면, 남은 risk를 적은 compact spec을 남기고 종료할 수 있다.

주요 축:
- Goal
- Constraints
- Outputs
- Success Criteria
- Non-Goals
- Context (brownfield)

### 5. Readiness Check
다음이 충분히 명확하면 discovery를 종료한다.
- scope
- constraints
- outputs
- verification / success criteria
- non-goals
- brownfield context (해당 시)

Greenfield:
`ambiguity = 1 - (goal × 0.40 + constraints × 0.30 + criteria × 0.30)`

Brownfield:
`ambiguity = 1 - (goal × 0.35 + constraints × 0.25 + criteria × 0.25 + context × 0.15)`

기본 threshold:
`ambiguity <= 0.20`

점수는 절대 판정기가 아니라 readiness를 설명하기 위한 보조 도구다.
기본 출력에는 강제하지 않고, `--show-scores` 또는 `--deep`에서 compact하게 보여줄 수 있다.

중요: 이 점수는 compact heuristic일 뿐이며, 실제 readiness gate는 별도로 goal / scope / constraints / outputs / success criteria / non-goals / brownfield context(해당 시)까지 확인해야 통과한다.
즉 점수가 낮아도 이 핵심 축들이 비어 있으면 design으로 넘어가지 않는다.

운영 기준:
- all clear fast-path: goal / scope / constraints / outputs / success criteria / non-goals / brownfield context(해당 시)가 모두 실질적으로 고정되면 threshold 계산 전에 종료 가능
- soft warning 기준: 대체로 10라운드 안팎에서 남은 ambiguity와 이유를 요약
- hard cap 기준: 대체로 20라운드 안팎에서 더 묻지 않고 남은 risk를 적은 spec으로 종료
- early exit는 3라운드 이후부터 허용하되, 남은 불명확 축을 명시한다

### 6. Approach Exploration
이제 2~3가지 접근법을 제안한다.
- trade-off를 함께 설명
- 추천안을 먼저 제시하고 이유 설명
- 사용자가 선택하거나 수정 의견을 줄 수 있게 함

### 7. Design Review
충분히 이해했다고 판단되면 설계를 제시한다.
다룰 항목:
- architecture
- components / boundaries
- data flow
- error handling / rollback / recovery
- testing / acceptance verification

큰 작업은 섹션별 승인,
작은 작업은 condensed design approval 하나로 처리할 수 있다.

설계 중 모순이 드러나면 discovery loop로 되돌아간다.

### 8. Spec Write
검증된 설계를 canonical spec 파일로 저장한다.

기본 경로:
`docs/super-interview/specs/YYYY-MM-DD-<topic>-design.md`

이 파일은 아래 역할을 동시에 수행한다.
- clarified spec
- design doc
- implementation handoff의 기준 문서

### 9. Spec Self-Review
spec 작성 직후 바로 다듬는다.
- placeholder / TODO / TBD 제거
- section 간 내적 일관성 검사
- 단일 implementation plan으로 다룰 수 있는 범위인지 검사
- 다의적 문장을 하나의 해석으로 좁히기

### 9.5 Delegated Review Before Approval
사용자가 명시적으로 “위임리뷰”, “위임으로 리뷰”, “delegate review”를 요청하거나, spec이 native tool / public contract / artifact-cache / external dependency boundary를 포함하면 사용자 승인 요청 전에 독립 리뷰를 돌린다.

운영:
- 최소 2~3개 축으로 분리해 fresh delegate를 사용한다.
  1. public contract consistency
  2. implementation feasibility / module boundaries
  3. artifact-cache security / operations
- 리뷰어에게 파일 수정 금지를 명시하고 `BLOCKERS / WARNINGS / VERDICT` 형식으로 받는다.
- blocker가 나오면 approval gate로 가지 말고 spec/README를 먼저 hardening한다.
- hardening 후 같은 축으로 재위임 리뷰를 한 번 더 돌려 blocker 해소를 확인한다.
- blocker가 모두 사라진 뒤에만 사용자에게 “승인”을 요청한다.

Native tool spec에서 자주 빠지는 항목은 `references/native-tool-spec-hardening.md`를 참고한다.

### 10. User Review Gate
사용자가 spec을 검토하도록 요청한다.

권장 병렬 리뷰 축:
1. contract/spec consistency reviewer
   - public result와 합의사항 불일치
   - 비어 있는 public 타입/schema
   - error/failure contract 누락
2. implementation feasibility reviewer
   - module boundary, adapter boundary, dependency/import 가능성
   - 구현계획으로 넘기기 전에 막히는 타입/데이터 흐름 공백
3. security/operations reviewer
   - ID/handle 보안, path traversal, artifact root containment
   - stale/missing/corrupt artifact 처리
   - cleanup/retention 운영 공백

운영 규칙:
- 리뷰어에게 파일을 수정하지 말고 blocker/warning/suggestion/verdict만 내라고 지시한다.
- controller는 blocker만 좁게 반영하고, scope 확장성 suggestion은 follow-up으로 둔다.
- 반영 후 같은 축으로 lightweight re-review를 한 번 돌려 blocker 해소를 확인한다.
- hardening 내용은 interview log에 "Delegated Review Hardening"으로 남기고, canonical spec과 README를 일치시킨다.
- 반복 숫자 답변 같은 원문 사용자 답변은 interview log에 원문 그대로 보존하고 해석만 명시한다.

참고 사례: `references/delegated-spec-review-hardening.md`

### 10. User Review Gate
사용자가 spec을 검토하도록 요청한다.

예:
> 스펙을 `<path>`에 작성했습니다. 구현 계획으로 넘어가기 전에, 변경하고 싶은 점이 있는지 검토해 주세요.

변경 요청이 있으면 반영하고 이 게이트를 반복한다.
사용자가 승인할 때까지 다음 단계로 넘어가지 않는다.

#### Delegated review gate

사용자가 “위임리뷰”, “위임으로 리뷰”, “봇리뷰”처럼 승인 전 독립 검토를 요청하면 구현 계획으로 넘어가지 않는다.

절차:
1. 현재 spec/README/interview log와 합의된 핵심 결정을 reviewer context에 넣는다.
2. 최소 2~3개 독립 reviewer를 병렬 위임한다.
   - public contract / spec consistency
   - implementation feasibility / module boundary
   - security / artifact / operational risk
3. reviewer는 파일 수정 금지, `BLOCKERS / WARNINGS / VERDICT`만 반환하게 한다.
4. blocker가 있으면 사용자에게 짧게 요약하고, 사용자가 “진행”하면 spec/README/interview log를 보강한다.
5. 보강 후 같은 blocker 목록 기준으로 재위임 검증한다.
6. delegated re-review가 PASS여도 사용자 최종 “승인” 전에는 implementation plan으로 가지 않는다.

#### Delegated spec review gate
사용자가 “위임으로 리뷰해”, “서브에이전트로 리뷰”, “다른 에이전트한테 검토시켜”처럼 말하면 구현으로 넘어가지 말고 spec review만 위임한다.

운영 규칙:
- 최소 2~3개 관점으로 병렬 위임한다.
  - contract/spec consistency
  - implementation feasibility / module boundaries
  - artifact/security/operations risk
- 각 reviewer에게 “파일 수정 금지, 구현 금지, BLOCKERS/WARNINGS/SUGGESTIONS/VERDICT만 출력”을 명시한다.
- 리뷰 결과를 합성할 때는 모든 코멘트를 나열하지 말고 **진짜 blocker**만 압축한다.
- blocker가 있으면 승인 게이트를 통과시키지 않는다. `REVIEW BLOCKED / DEV 방향 OK`처럼 구현 방향과 승인 상태를 분리한다.
- blocker 해소는 spec-hardening 단계로 되돌아가서 README/spec/interview log에 반영한 뒤 review gate를 반복한다.
- 리뷰어가 제기한 optional/nit는 scope 확장하지 말고 suggestions로만 남긴다.
- 상세 reviewer lane/prompt 패턴은 `references/delegated-design-review.md`를 참고한다.

### 10.5 Delegated Review Gate (사용자가 위임 리뷰를 요청할 때)

사용자가 spec review gate에서 "위임 리뷰", "위임으로 리뷰해", "subagent review"처럼 말하면, 승인으로 간주하지 않는다. 구현 계획으로 넘어가기 전에 fresh reviewer subagents를 병렬로 보내 spec을 검토한다.

권장 reviewer 축:
1. public contract / spec consistency
   - 합의된 외부 계약과 README/spec/interview log 사이 모순
   - stale text, placeholder, public/private payload drift
2. implementation feasibility / module boundary
   - 실제 import/build boundary, normalized schema, reducer/scorer root schema, artifact schema
   - implementation plan에 숨은 결정이 새지 않는지
3. security / operations for stateful artifacts
   - path traversal, opaque handle, artifact root containment, atomic write, stale/missing/corrupt handling, cleanup policy

운영 규칙:
- reviewer에게 파일 수정 금지와 blocker-only 출력 형식을 명시한다.
- 리뷰 결과가 PASS면 review gate로 돌아가 사용자 승인을 기다린다.
- blocker가 나오면 사용자의 "진행" 승인을 받은 뒤 spec/README/interview log를 hardening patch한다.
- hardening 후 최소 1회 delegated re-review를 돌려 기존 blocker가 해소됐는지 확인한다.
- PASS 후에도 사용자의 명시적 "승인" 전에는 `writing-plans`로 넘어가지 않는다.

### 11. Optional Commit
작업 공간이 git 저장소이고 문서 변경을 커밋하는 흐름이 자연스러울 때만 spec을 커밋한다.
커밋은 self-review와 사용자 승인 이후에만 한다.

### 12. Handoff
사용자가 spec을 승인한 뒤에만 `writing-plans` skill을 호출한다.
이 다음 단계에서만 구현 스킬이나 코드 작업이 가능하다.

## 질문 라우팅 규칙

### PATH A — 자동 확인 가능한 사실
manifest, config, repo 구조, docs로 명확한 사실은 직접 확인한다.
예:
- 언어 / 프레임워크 / 런타임 버전
- 패키지 매니저
- CI/CD 도구
- 기존 폴더 구조

### PATH B — 해석이 필요한 사실
코드상 근거는 있지만 확정이 어려우면 확인 질문으로 바꾼다.
예:
- “src/auth/jwt.py 기준으로 JWT 인증 경계로 보이는데, 이 이해가 맞나요?”

### PATH C — 사용자 판단이 필요한 결정
반드시 사용자에게 묻는다.
- 목표와 우선순위
- acceptance criteria
- 비즈니스 규칙
- non-goals
- trade-off

### PATH D — fact + decision 혼합
관련 사실을 먼저 짚고, 그 사실을 유지/변경할지 묻는다.
예:
- “orders/에 saga 패턴이 보이는데, payment도 같은 복구 전략을 따라야 하나요?”

### PATH E — 외부 리서치
서드파티 API, 가격 정책, 버전 호환성, 보안 권고, 업계 표준처럼 로컬 컨텍스트 밖의 사실은 먼저 조사한다.
그 fact를 제시한 다음, 채택 여부를 사용자에게 묻는다.

## 브라운필드 운영 원칙

- 기존 구조를 먼저 이해하고 그 위에서 질문한다.
- 관련 없는 리팩터링은 제안하지 않는다.
- 현재 작업과 직접 관련된 구조적 문제만 설계에 포함한다.
- 기존 패턴, 경계, 복구 전략, 테스트 방식이 있으면 먼저 재사용을 검토한다.
- 브랜치/worktree가 여럿이면 현재 요청이 실제로 적용될 baseline을 먼저 고정한다.
- 다른 artifact를 참고하더라도, 코드 질문은 baseline 기준 경로와 패턴을 근거로 묻는다.
- baseline이 바뀌면 이전 질문의 전제도 함께 갱신하고 필요한 부분만 다시 묻는다.

좋은 질문 예시:
- “기존 JWT 인증 경계를 그대로 따르게 할까요?”
- “현재 saga 복구 전략을 payment에도 재사용할까요?”

나쁜 질문 예시:
- “인증 방식이 뭐예요?”
- “데이터베이스 뭐 써요?”

## Brownfield spec-hardening for an existing concept doc

사용자가 이미 작성된 개념 문서/README를 바탕으로 “부족한 부분을 채우자”, “super-interview 하자”, “spec으로 수렴하자”라고 하면, 새 프로젝트 인터뷰처럼 처음부터 다시 묻지 않는다.

우선순위:
1. 현재 문서를 baseline artifact로 읽고, 이미 고정된 내용과 아직 비어 있는 결정을 분리한다.
2. 남은 ambiguity axis 중 **가장 구현 파급력이 큰 경계 하나**부터 묻는다.
3. 한 번에 한 질문만 한다.
4. 이미 문서에 있는 개념정의는 유지하고, implementation-spec에 가까운 빈칸만 메운다.

이 상황에서 첫 질문 후보로 좋은 축:
- 외부 의존 경계: library direct integration vs subprocess wrapper vs independent reimplementation
- canonical output contract: tool result shape / reducer result shape
- runtime/packaging boundary: in-memory pipeline vs persisted artifacts default
- 후속 조회 경계: public result를 최소화했다면, cache/session handle을 명시적으로 노출할지(`searchSessionId`) 아니면 암묵 컨텍스트에 숨길지

네이티브 구조화 도구 설계에서 `IDs only + 후속 조회` 경계를 선택했다면, 다음 질문은 보통 handle contract를 바로 고정하는 것이 좋다.
- 권장 순서: `public result 최소화 여부` → `후속 조회 경계(별도 도구 vs 캐시)` → `handle 노출 방식(searchSessionId vs generic handle vs implicit context)`
- 가능하면 generic/implicit보다 의도가 드러나는 self-descriptive handle 이름을 먼저 제안한다.
- 이렇게 해야 spec에서 "캐시를 쓰기로 했지만 agent가 무엇으로 다시 읽는지"가 비지 않는다.

피해야 할 것:
- 이미 문서에 적힌 목표/비목표를 다시 처음부터 전부 재인터뷰하기
- 사소한 naming/detail부터 캐묻기
- 질문 전에 baseline 문서를 읽지 않고 추상 질문 던지기

관련 질문 순서 예시는 `references/native-tool-contract-question-ladder.md`를 본다.

## Naming rule for design/spec work on native tools

사용자가 "이제 더이상 CLI 도구가 아니라 LangChain 네이티브 도구"라고 경계를 교정하면, 이후 spec에서는 CLI식 축약 필드명보다 **의도가 드러나는 self-descriptive 이름**을 우선 사용한다.

예:
- `query`보다 `searchQueryText`
- `topK`보다 `finalCandidateCount`
- `ids`보다 `selectedListingIds`
- `resultHandle`보다 `searchSessionId`처럼 역할이 드러나는 이름

이 규칙은 코드 구현 이전의 설계 문서에도 바로 반영한다. 사용자에게는 개념 문서와 실제 네이티브 도구 계약이 혼동되지 않게 보여야 한다.

## Depth Features

### Quick
- discovery를 짧게 압축
- 점수/ontology 출력 생략 가능
- 작은 수정이나 이미 상세한 요청에 적합

### Standard
- weakest dimension 중심 탐색
- brownfield routing 적극 사용
- 필요하면 간단한 ambiguity 요약

### Deep
필요할 때만 활성화한다.
- ambiguity scoring
- ontology extraction / stability tracking
- readiness gating
- optional challenge modes
- 필요하면 점수나 핵심 엔티티를 spec 안에 compact하게 포함

#### Ontology Tracking
용어와 개념 구조가 자꾸 흔들릴 때만 사용한다.
- stable entities
- changed entities
- new entities
- removed entities
- stability ratio
- 같은 개념이면 가능한 한 같은 entity 이름을 계속 재사용한다.
- 이름이 달라도 타입과 핵심 필드가 대부분 같으면 renamed/changed로 보고, 불필요하게 new entity로 늘리지 않는다.

#### Challenge Modes
Round 4+: Contrarian Mode
- 핵심 가정을 일부러 흔들어 본다.
- “반대로 해도 정말 안 되는 이유가 있나요?”

Round 6+: Simplifier Mode
- 뒤로 미뤄도 되는 것을 걷어낸다.
- “가장 단순하지만 여전히 가치 있는 버전은 무엇인가요?”

Round 8+: Ontologist Mode
- 핵심 엔티티와 관계를 정리한다.
- “지금 말하는 객체들 중 핵심 엔티티는 무엇이고, 서로 어떤 관계인가요?”

## Output Strategy

### Default
- `docs/super-interview/specs/YYYY-MM-DD-<topic>-design.md`
- `docs/super-interview/interviews/YYYY-MM-DD-<topic>-interview.md`

기본값은 **design spec + interview log** 조합이다.
- canonical artifact는 design spec 파일이다.
- interview file은 discovery 과정의 질문/답변/해석을 누적하는 process artifact다.
- 각 discovery 라운드마다 interview file이 먼저 갱신되어야 하며, 질문만 던지고 파일을 비워 둔 채 진행하면 안 된다.
- readiness 요약, assumptions, key entities는 최종적으로 spec 본문이나 appendix에 수렴시킨다.
- 별도 상태 스냅샷이나 handoff 자동화 파일을 추가로 강제하지는 않는다.

## 권장 spec 구조

```md
# Design Spec: {title}

## Metadata
- Mode: quick | standard | deep
- Type: greenfield | brownfield
- Baseline: {greenfield는 new project/system, brownfield는 target branch/worktree/artifact}
- Status: DRAFT | APPROVED
- Final Ambiguity: {optional}

## Goal
...

## Scope
...

## Constraints
...

## Outputs / Deliverables
...

## Non-Goals
...

## Success Criteria
- [ ] ...

## Existing Context
...

## Options Considered
1. ...
2. ...
3. ...

## Recommended Design
### Architecture
...
### Components / Boundaries
...
### Data Flow
...
### Error Handling
...
### Testing / Verification
...

## Assumptions Resolved
| Assumption | Resolution |
|------------|------------|
| ... | ... |

## Key Entities (optional)
| Entity | Type | Fields | Relationships |
|--------|------|--------|---------------|
| ... | ... | ... | ... |

## Appendix: Discovery Notes (optional)
...
```

## 권장 interview file 구조

```md
# Interview Log: {title}

## Metadata
- Mode: quick | standard | deep
- Type: greenfield | brownfield
- Baseline: {target repo/worktree/branch}
- Topic: {topic}

## Round 1
### Question
...

### User Answer
...

### Interpretation / Decision
...

### Remaining Ambiguity
...

## Round 2
...
```

운영 원칙:
- 한 질문-한 답변이 하나의 round다.
- 질문을 보낸 직후 `Question`을 먼저 적고, 답변 수신 후 `User Answer`를 추가한다.
- agent가 다음 질문으로 넘어가기 전에 `Interpretation / Decision`과 `Remaining Ambiguity`를 반드시 채운다.
- 최종 spec으로 수렴된 내용과 인터뷰 로그는 모순되면 안 된다.

## 좋은 패턴

- fact를 먼저 확인하고 decision을 묻는다.
- 질문은 좁고 선명하며, 한 번에 하나다.
- 설계는 approval 가능한 단위로 제시한다.
- spec은 하나의 canonical artifact로 유지한다.
- ambiguity가 충분히 줄어든 뒤에만 설계 합성으로 넘어간다.

### Domain-concept correction during design

사용자가 설계 중 “왜 그 단위를 쓰지?”, “이 도메인은 다른 표현이 더 맞지 않나?”처럼 핵심 모델링 단위를 도전하면 방어하지 말고 즉시 도메인 개념을 재정렬한다.

운영:
- implementation convenience와 domain contract를 분리한다.
- 최종 public/canonical contract가 무엇인지 먼저 고정한다.
- 내부 처리/trace/debug 단위는 provenance 또는 evidence 용도로 낮춘다.
- 파일명도 구현 냄새보다 도메인 의도를 드러내게 바꾼다.
- 그 판단을 interview log에 “Follow-up Challenge”와 “Interpretation / Decision”으로 남긴다.

예: GraphRAG 설계에서는 최종 표현 단위가 node/edge다. `chunks.json`을 전면 contract처럼 두지 말고 `source_spans.json` / `evidence_spans.json`처럼 provenance 단위로 둔다. trace 흐름도 `source_spans → node_candidates → edge_candidates → nodes → edges → graph`처럼 node/edge 중심으로 잡는다.
- 변환/파이프라인형 greenfield 도구는 사용자가 달리 말하지 않으면 CLI-first MVP를 우선 제안한다. 이유: black-box 테스트, fixture 비교, 실행 추적이 쉽다.
- black-box 테스트 중심 개발을 사용자가 선호하면 trace artifact 기본 ON을 먼저 제안한다. 예: `.tool/runs/<timestamp>/`와 `latest` 포인터, `chunks.json`, `entities.json`, `relations.json`, `graph.json`, `run.json`, `logs.txt`.

## 나쁜 패턴

- 구현이 금지된 단계에서 코드나 스캐폴딩을 시작한다.
- 이미 확인 가능한 사실을 사용자에게 다시 묻는다.
- breadth control 없이 한 세부사항만 오래 파고든다.
- 하나의 설계 문서로 충분한 내용을 여러 개의 별도 필수 파일로 쪼개 관리 부담을 키운다.
- ambiguity가 높은데도 implementation plan으로 성급히 넘어간다.

## 종료 조건

다음 중 하나면 discovery/design 단계는 종료된다.
- 사용자 승인된 spec이 작성되었고 다음 단계가 `writing-plans`인 경우
- 사용자가 이 정도면 충분하다고 판단했고, 남은 risk를 명시한 compact spec을 남긴 경우
- 범위가 너무 커서 subproject decomposition 결과를 남기고 첫 번째 단위만 진행한 경우
- 사용자가 stop / cancel / abort를 명시한 경우

## 운영 일관성 메모

- discovery와 design gate 규칙은 한 문서 안에서 함께 유지한다.
- 승인 후 다음 단계는 `writing-plans` 하나로 고정한다.
- 복잡한 로직은 한 곳에만 두어 drift를 줄인다.
