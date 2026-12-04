# Native tool spec hardening checklist

Use this when a super-interview is converging a LangChain/native structured tool spec, especially when the public result is intentionally small and details move into cache/artifacts.

## Delegated review axes before approval

Run independent reviews before asking the user to approve the spec:

1. Public contract consistency
- Tool name and operation split are unambiguous.
- Success result and error result are distinguishable.
- Public result does not leak fields that were intentionally moved to artifacts.
- Optional parameters have default behavior defined.

2. Implementation feasibility / module boundaries
- External dependency import/build boundary is concrete enough for implementation planning.
- Normalized payload schemas include field mapping from upstream source types.
- LLM response root schema is defined, not only item-level types.
- Deterministic reducers define merge, dedupe, penalty, and tie-break rules.
- Artifact JSON files have enough shape to write roundtrip tests.

3. Artifact/cache security and operations
- Opaque session/cache IDs have format, entropy, allowlist, and traversal rejection rules.
- Artifact root containment is explicit.
- Public result does not expose local filesystem paths.
- Missing, corrupt, partial, deleted, and write-failed artifacts have structured failure behavior.
- Manual cleanup policy explains how cleanup is possible without exposing paths in public API.

## Common blockers found in this session

- `search` result claimed to be ID-only but still included stats/warnings.
- `Cached...Payload` appeared in public contract without schema.
- Free-text `riskFlags` could not support deterministic reducer behavior.
- `searchSessionId` existed but lacked path traversal and root containment rules.
- `readCached...` omitted-IDs behavior was unclear.
- Item-level LLM output schema existed but root wrapper schema was implicit.
- Artifact layout existed but file JSON shapes were not specified enough for implementation planning.

## Preferred hardening defaults

- Keep compact success results truly compact; move stats/warnings to artifacts unless explicitly allowed.
- Define cached payload schema in the public contract if a read operation returns it.
- Use structured risk flags: `code`, `severity`, `summary`.
- Define reducer rules: duplicate merge, risk dedupe, penalty accumulation or max-per-severity, tie-breakers.
- Define root LLM output schema, e.g. `{ selectedListings: ChunkSelectedListing[] }`.
- Define artifact `manifest.json`, payload file shapes, and read/write error codes.
- After hardening, run a second delegated review and only then ask for approval.
