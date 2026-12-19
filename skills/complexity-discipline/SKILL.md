---
name: complexity-discipline
description: Compare structural alternatives when a dependency, abstraction, compatibility layer or irreversible design choice has a real tradeoff. Skip routine edits.
---

# Choosing the simplest correct design

Trace the behavior to its owner. Name the failure or requirement the extra mechanism
addresses. Compare plausible alternatives against the same constraints, including recovery,
security and the cost of changing course.

- Check existing repository, dependency and platform capabilities before adding machinery.
  Verify that their semantics fit. An existing helper can enforce the wrong ownership boundary.
- Prefer a local solution when the requirement is narrow and later change is cheap.
  Account for a known future constraint now if delay would force a data rewrite, public
  incompatibility or expensive migration. State the evidence behind that forecast.
- Keep guards at independent trust boundaries. Remove repetition inside a trusted flow only
  when the same guarantee still holds after mutation, retries or asynchronous work.

For example, a search over one account's stored records may need only the existing query
and pagination. A separate index introduces synchronization, deletion and access checks.
Measure the current query on representative data before committing to that extra lifecycle.
If it meets the requirement, document a threshold for revisiting it only when useful.

Explain the tradeoff in proportion to its consequence. Preserve required tests and safety
properties. Escalate material design changes that exceed the assigned authority.
