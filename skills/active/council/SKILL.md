---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before auditing, address outstanding PR comments, fix known issues, and run
relevant checks. Skip fixes to code the user wants to replace.

Run the following read-only delegates in parallel unless the user specifies
different members or effort settings.

- Anthropic Claude Opus 5.5 (`claude-opus-5-5`), effort `high`.
- OpenAI GPT-6.3 Astra (`gpt-6.3-astra`), reasoning effort `high`.
- Include Gemini 4 Neon (`gemini-4-neon`) automatically whenever Antigravity
  can run it as a delegate. Check local `orchestrator_capabilities` first and
  use the current machine's resolved Antigravity provider instance. If local
  Antigravity cannot run it, use `t3_environment_links` to find reachable
  linked environments and check their provider catalogs. Pass the chosen
  remote `environmentId` and Antigravity provider instance to `delegate_task`.
  Start at most one Neon delegate. If no eligible environment can run Neon,
  run the other members and report why Neon could not run. Independently verify
  Neon's findings before acting on them.

In T3 Code, use `orchestrator_capabilities` to resolve each model to an enabled
provider instance that can run child tasks. Do not hardcode account-specific
provider instance IDs. Pass each member's specified effort through
`target.options`, using the option advertised by that provider, such as
`effort` or `reasoningEffort`.
Then use `delegate_task` to start one delegate per model in parallel.
Elsewhere, use the harness's subagent tools. Report any unavailable member or
required effort. Use the requested model IDs without substitutions.

Give each delegate the request and relevant context. For code reviews or
`council N`, ask each delegate for a score out of 10. Ask them to flag
low-value or redundant tests. When proof is provided for a narrow fix or UI
polish, they should not deduct points for missing permanent tests.

## Running rounds

- Verify findings against the code as they arrive. Wait until the round
  finishes before editing files. If the user marks a delegate as non-blocking,
  treat late results as feedback and omit the late score.
- Fix confirmed issues, rerun relevant checks, and request a fresh round.
  For `council N`, continue until each participating reviewer scores at least
  `N/10`. Otherwise continue until the reviewers are satisfied.
- Avoid adding tests or helpers solely to chase higher scores. If review
  changes start to increase the PR size substantially, stop and check with
  the user.

## Reporting

Report results in the thread, including useful findings, disagreements and
next steps. Count each full review pass as a round. If a PR is open, edit its
description to place the table before the final attribution line. Do not post
a separate comment. Adapt the example to the actual participants and rounds.

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus 5.5 | 7/10 | 9/10 |
| GPT-6.3 Astra | 7/10 | 9/10 |
| Gemini 4 Neon | 7/10 | 9/10 |
```

Write `no score` if a delegate omits one. Never invent a score.
