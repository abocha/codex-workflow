---
name: codex-workflow-setup
description: Integrate or reconcile Codex Workflow with a project only when explicitly requested. Preserve local decisions and permissions.
---

# Project setup

Inspect the active checkout, including uncommitted instructions, local skills and registered
roles. Find who owns contracts, tests, releases and permissions. Check relevant commands
against current scripts or CI. If the project is inaccessible, offer a proposal and state
what needs local verification.

## Change only what is missing

- Keep working instructions intact. Use the [fragment](../../templates/AGENTS-workflow.md)
  only for gaps. A project that already covers these decisions may need no edits.
- Keep mandatory policy usable without the plugin. Refer to shared skills by name. Add a
  [project map](../../templates/PROJECT.md) only for non-obvious local facts and routes.
  Avoid copying the skill catalog, model defaults or shared procedures into every project.
- For older copies, preserve unique local constraints, verify the replacement is available
  and repair active references before retiring authorized duplicates. Preserve historical evidence.
- Compare [role definitions](../../.codex/agents/) with the host's registered roles. Preserve
  deliberate overrides. Stage only requested roles and follow the [visual activation guide](../../templates/visual-specialist-activation.md)
  for visual work. A file on disk cannot prove a running session discovered the role.

Setup covers project instructions. Changes to personal settings, application behavior,
dependencies, CI policy, releases or external services need their own authorization.

## Check the result

Trace an ordinary task and a consequential one. Can the first reach code and a focused test
directly? Does the second still reach its required safeguards? Check links and relevant project
validation. A second setup pass should preserve adaptations and add no duplicate sections.
Report remaining host or policy gaps and distinguish local edits from plugin updates.
