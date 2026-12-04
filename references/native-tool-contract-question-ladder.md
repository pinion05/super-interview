# Native tool contract question ladder for concept-doc hardening

Use this when a brownfield super-interview is refining an existing concept doc for a LangChain/native tool contract and the biggest remaining ambiguity is the output/follow-up boundary.

## Why this ladder helps
It reduces rework by freezing the external contract before discussing lower-level implementation details.

## Recommended question order
1. **Primary public result minimization**
   - Ask whether the tool should return IDs only, IDs + light summary, or near-full payload.
   - Goal: freeze how small the public result should be.

2. **Follow-up retrieval boundary**
   - If the user chooses a minimal public result, ask where detailed payloads come from next.
   - Good options:
     - separate native detail tool
     - internal cache + session/run key
     - revert to richer primary result

3. **Explicit handle naming**
   - If cache-backed follow-up retrieval is chosen, ask what explicit public handle should be returned.
   - Prefer a self-descriptive name tied to the user's mental model, e.g. `searchSessionId`, over generic names like `resultHandle`.
   - Avoid hidden/implicit context when the contract would become opaque.

4. **Read-boundary choice**
   - After the handle is fixed, ask whether cached payload reads happen through:
     - a dedicated follow-up native tool,
     - an operation mode on the same tool,
     - or a non-tool runtime helper.

## Heuristic
When the user already prefers self-descriptive native-tool naming, bias the options and recommendation toward explicit names (`searchSessionId`) instead of generic wrappers (`resultHandle`).

## What not to do
- Do not jump straight into chunk scorer/reducer internals before the public contract and follow-up boundary are fixed.
- Do not ask multiple boundary decisions in one message.
- Do not hide a cache dependency behind implicit agent runtime state unless the user explicitly prefers that trade-off.

## Naming rule for design/spec work on native tools

사용자가 "이제 더이상 CLI 도구가 아니라 LangChain 네이티브 도구"라고 경계를 교정하면, 이후 spec에서는 CLI식 축약 필드명보다 **의도가 드러나는 self-descriptive 이름**을 우선 사용한다.

예:
- `query`보다 `searchQueryText`
- `topK`보다 `finalCandidateCount`
- `ids`보다 `selectedListingIds`
- `resultHandle`보다 `searchSessionId`처럼 역할이 드러나는 이름

이 규칙은 코드 구현 이전의 설계 문서에도 바로 반영한다. 사용자에게는 개념 문서와 실제 네이티브 도구 계약이 혼동되지 않게 보여야 한다.
