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
