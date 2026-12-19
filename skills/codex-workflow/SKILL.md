---
name: codex-workflow
description: Resolve an ambiguous engineering decision, prepare a handoff or coordinate authorized review. Skip routine work with a clear outcome and check.
---

# Codex Workflow

If the outcome is clear, follow the project's rules and verify the change where the user
encounters it. This skill requires no plan, extra agent or separate report.

## When the approach is unclear

Identify the assumption most likely to change the decision. Test it against current evidence.
Before adding a search index, for example, try a representative query with the existing
storage, access rules and pagination. Keep the current design if it meets the need.

Ask for input when the user's preference would change scope, cost, access or an irreversible
decision. Resolve technical questions from the available sources. A proposal in a ticket
can be a hypothesis. Preserve decisions already approved.

## Handing off work

Keep the user need, expected behavior, constraints and acceptance examples in the ticket.
If the recipient can open it, the launch prompt can be short.

> Implement #42 through a tested local commit. Stop before opening a PR.

For a continuation, send just the new decision and stopping point. For a fresh session,
include any unavailable context, revision, evidence, outstanding risks and authorization.
Before live operations, confirm the deployed baseline, rollback state and active locks.

## Checking the outcome

Choose a check that would catch a plausible wrong answer. To verify version selection,
publish once, save a different draft and reopen the original. To verify isolation, try a
different account against a known existing record. For a host integration, observe the
actual invocation and result. Discovery alone establishes availability.

Reuse valid evidence. Refresh mutable facts before consequential actions and run required
project gates. A check that spends money, creates records or restarts services needs the
corresponding authority. Report what passed and what remains unverified. Stop once the
agreed outcome and required checks are covered.

## Optional tools

Persistent mode can help refine one result against a clear finish line. A durable Goal
requires explicit approval and an observable objective, boundaries and stop conditions.
Neither expands permissions.

Use [delegation and review](references/orchestration.md) for actual coordination or
[model defaults](references/models.md) when choosing a model or effort.
