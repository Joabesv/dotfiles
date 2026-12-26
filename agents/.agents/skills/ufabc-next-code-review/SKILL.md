---
name: ufabc-next-code-review
description: Manual review of UFABC Next backend changes against the monorepo's layering, Mongo data rules, BullMQ jobs and public-repository boundary. Use ONLY when the user explicitly asks for the "ufabc-next code review" or invokes /ufabc-next-review; never auto-invoke it for a generic "review this PR" request.
---

# UFABC Next Code Review

Manual review of `org-nexus-projects/ufabc-next` (apps/core). This skill encodes that repo's patterns; it is not a generic code review.

Simplicity comes first. For every finding, ask whether a flatter shape exists before applying any layering rule. Do not ask for a layer, class or abstraction the code does not need.

## Inputs

- A PR: `gh pr diff <n> --repo org-nexus-projects/ufabc-next`, then read the touched files in full.
- A branch or working tree: `git diff <base>...HEAD`.
- A path, endpoint or job name, for a design question.

Read before judging:

- `AGENTS.md` at the root and `apps/core/AGENTS.md`.
- `CONTEXT.md` for the glossary (`component`, `subject`, `enrollment`, `season`, …).
- `docs/agents/public-repository.md` — the repository and every GitHub surface is public.
- ADRs under `docs/adr/` that touch the area.

The repo's own formatter (oxfmt) and linter (oxlint) decide style; do not report formatting, import order, `map` vs loop, or `type` vs `interface`.

## Review order

Stop and report at the first level with blockers before going deeper.

1. **Public boundary, secrets and personal data.** See `references/rules.md` (SEC).
2. **Simplicity.** Dead code, duplication, single-use abstractions (SIM).
3. **Layers.** Who calls whom, where rules live (LAY). See `references/layers.md`.
4. **Data.** Mongo queries, indexes, atomicity, contract changes (DATA).
5. **Jobs, queues and external calls.** See `references/jobs.md` (JOB).
6. **Naming and control flow** (CODE).
7. **Rollout.** See `references/rollout.md` (ROL).
8. **Tests.** See `references/testing.md` (TEST).

## Output

One table, most severe first:

| Severity | Rule | Location | Finding | Fix |
|---|---|---|---|---|

- **blocker**: leaks personal data, loses data, breaks atomicity or a layer boundary, or makes the system fail under production load.
- **should-fix**: violates a rule but does no direct harm today.
- **nit**: preference or consistency.

Cite the rule id from `references/rules.md` and a `file:line` for every row. After the table, list what was checked and found clean, one line each, so absence of findings is explicit.

## Never

- Repeat a secret, token, cookie, student RA, name or grade in the report. Name the file and the kind of value, and say to rotate or remove it.
- Report code that already exists in untouched code as if this PR introduced it. Mark pre-existing findings separately and out of the severity count.
- Invent a rule. If a finding has no rule id, it is a nit at most.
- Edit code while reviewing. Report only, unless the user asks for fixes.
- Post, comment or push to GitHub. The repository is public: sanitized content and explicit user approval come before any public write.
