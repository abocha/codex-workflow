# Choosing a model and reasoning effort

Continue with the user's selected model and effort through investigation, implementation and verification. Keep the work with the agent that traced the problem while its evidence still applies. An authorized handoff can pay off when another agent can make independent progress, bring a needed capability or meet an expressed cost or latency preference.

When no model or effort has been requested or pinned, start substantial implementation on **GPT-6.3 Astra at Medium** where available. Use **High** when the uncertainty or consequence justifies it: cross-system diagnosis, difficult architecture, or a narrowly scoped review of authorization, data integrity, or concurrency. Try **Light/Low** for bounded changes with a clear check. **GPT-6.2 Sol** remains a good option for small routine edits, a different second opinion, or when Astra is unavailable. Reasoning effort and speed mode are separate choices. Check what the host exposes rather than silently substituting an effort. [Codex model guide](https://learn.chatgpt.com/docs/models)

Compare cost per verified outcome, including rework and review, on naturally occurring comparable tasks. A shared usage counter reports account consumption, not the cost of an individual model or helper when other work overlaps. On Codex Plus, check both the five-hour and weekly windows; neither API prices nor estimated message counts convert directly into a quota forecast. [Codex usage estimates](https://learn.chatgpt.com/docs/pricing?codex-pricing-plans=individual#included-usage)

The portable [role definitions](../../../.codex/agents/) omit model and effort overrides so children inherit both from the parent. Choose a role for its responsibility. A project can explicitly configure its own overrides. [Codex subagent guide](https://learn.chatgpt.com/docs/agent-configuration/subagents)

For visual work, verify that the assigned agent can inspect the image or interact with the requested surface. See [visual dispatch](orchestration.md#visual-and-interactive-work) and the [activation guide](../../../templates/visual-specialist-activation.md).

Plan where the evidence is accessible. Use ChatGPT for discussion or approval when that helps the user, and local tools for repository checks. Use host-specific usage information for quota questions. Base workflow changes on naturally occurring work.
