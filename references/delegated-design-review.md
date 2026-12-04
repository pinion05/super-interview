# Delegated design/spec review pattern

Use when the user asks to review a spec through delegation before approving implementation.

## Reviewer lanes

Run 2-3 reviewers in parallel, each with a narrow lens:

1. Contract/spec consistency
   - public result vs agreed decisions
   - undefined types
   - unresolved placeholders
   - contradictions between README, spec, interview log

2. Implementation feasibility / module boundaries
   - import/adapter boundaries
   - normalized domain types
   - artifact schema/versioning
   - failure paths that block an implementation plan

3. Security/operations for cache/artifact designs
   - opaque ID format and path traversal prevention
   - artifact root/permissions/atomic writes
   - stale/missing/corrupt artifact behavior
   - cleanup and disk growth risk

## Prompt skeleton

```text
Respond in Korean, concise.
Repo: <path>, branch <branch>.
Files to inspect: <files>.
Context: This is a design/spec review before implementation. User prefers strict scope, no code changes, no implementation.
Key agreed decisions: <bullets>.
Check for <lane-specific risks>.
Do NOT modify files.
Output: BLOCKERS, WARNINGS, SUGGESTIONS, VERDICT.
```

## Synthesis rules

- Do not paste every reviewer note.
- Deduplicate and surface true blockers first.
- Separate implementation direction from approval state:
  - `REVIEW BLOCKED / DEV 방향 OK`
  - `APPROVED FOR PLANNING`
- If blockers exist, update the spec before calling `writing-plans`.
- Treat optional refactors as suggestions, not scope expansion.
