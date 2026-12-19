# Handing off work

Keep durable requirements with the ticket or approved plan. A launch prompt can be one sentence
when the recipient can open it.

> Implement #42 through a tested local commit. Stop before opening a PR.

If the recipient lacks access, include the missing context directly. Preserve the user's language
for decisions where a paraphrase could change meaning.

## What belongs in the ticket

Explain who needs what, the constraints that matter, and how someone can tell it works.
Include an observed failure, source or reproduction when it saves rediscovery. Label hypotheses.
Only prescribe implementation details that are required or already decided.

> Teachers need to reopen the assignment that was sent. Editing a draft must leave the original
> link and content intact. Verify with two versions and an unrelated account. No access changes.

This leaves storage and API design open while ruling out a plausible wrong answer.

## When more planning helps

Before committing to an expensive approach, check the premise against current primary evidence.
What missing fact would change the design? Which observation could disprove it? Resolve that gap
first. Keep material architecture, migration, security and product decisions with their authorized
owner. A proposed solution in a ticket may still be a hypothesis.

For dependent changes, capture shared contracts, ordering, ownership and the check that joins
the parts. Preserve decisions already made and any rollback boundary. Let the executor adapt
the route to current code. Reopen the plan if drift changes the agreed outcome or its safety.

For a continuation, send only the new decision, changed scope or evidence and next stopping point.
Approval to prepare, publish, merge and deploy can differ. Say which step is authorized.
