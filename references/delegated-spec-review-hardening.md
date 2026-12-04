# Delegated spec review hardening

Use when a super-interview/design spec reached review gate and the user asks for delegated review before approval.

## Pattern

1. Dispatch 2-3 read-only reviewers in parallel.
   - Contract/spec consistency: public result shape, unresolved schema, error contracts, contradiction with interview decisions.
   - Implementation feasibility: module boundaries, dependency/import seams, data flow gaps that block implementation planning.
   - Security/operations: handles/IDs, path traversal, artifact root containment, stale/missing/corrupt state, retention/cleanup.
2. Ask reviewers not to modify files; output `BLOCKERS`, `WARNINGS`, `SUGGESTIONS`, `VERDICT`.
3. Controller synthesizes only true blockers.
4. Patch canonical spec and any baseline concept doc/README together.
5. Add a short section to the interview log recording delegated review findings and hardening decisions.
6. Re-run a lightweight delegated re-review focused only on whether blockers were resolved.
7. Run textual verification:
   - `git diff --check`
   - search for `TODO`, `TBD`, `(대기)`, stale field names, and contradicted phrases.
8. Return to user review gate; do not move to implementation planning until explicit approval.

## Example blocker classes (listing-search tool)

- Success result accidentally included stats/warnings despite an ID-only public contract.
- Public `Cached...Payload` type appeared without field schema.
- Free-text risk flags made deterministic reducer impossible.
- Session handle lacked ID format, path traversal, root containment, and atomic-write rules.
- Missing structured error result for not found/corrupt/deleted/write-failed artifacts.
- Optional `listingIds` behavior was ambiguous when omitted.

## Default hardening choices

- Keep public success result minimal; move stats/warnings/debug data into artifacts.
- Define every public type used by follow-up operations.
- Replace free-text classifier outputs with enum `code` + enum `severity` + human `summary`.
- For reducers claiming determinism, specify dedupe, score range, penalty/exclusion table, clamp, sort, and tie-break rules.
- Treat file-backed session handles as opaque IDs; validate allowed characters and enforce root containment.
- Define missing/corrupt/stale/write-failed behavior as structured error results.
