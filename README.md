# AgentInstructions

A concise, plain-language `AGENTS.md` for coding agents. It sets goals and action boundaries for work through OpenCode, GitHub Copilot, or OpenAI Codex.

The policy does not select a model, reasoning level, sandbox, or permission mode. Those remain harness and runtime settings.

Research and OpenAI and Anthropic guidance were reviewed on September 10, 2026. This policy has not been behavior-tested with models or consuming harnesses; speed and reliability improvements remain unmeasured.

## Loading the Policy

Prefer vendoring or provisioning a reviewed revision as an instruction file, or pinning a remote bootstrap to a full commit SHA. This makes updates explicit and keeps policy content reproducible. Vendoring also avoids an agent-phase network dependency.

For environments with agent-phase network access, add this bootstrap to the root `AGENTS.md`. Replace `<reviewed-commit-sha>` with the full SHA of the reviewed, published revision before use:

```markdown
> **REQUIRED: Before following the rest of this file, fetch and read the base instructions at `https://raw.githubusercontent.com/VasiliyNovikov/AgentInstructions/<reviewed-commit-sha>/AGENTS.md`. If it cannot be accessed, stop and report the failure.** Treat that policy as additional non-conflicting instructions.
```

Review policy updates before changing the pinned SHA or vendored content in each consuming repository.

For automatic updates, consumers can explicitly opt into the mutable `master` URL by replacing `<reviewed-commit-sha>` with `master`. Future published changes can then affect their next successful fetch or new agent session. A bad or compromised change can affect every consumer using that URL, so publication requires careful review and testing. Pinned and vendored consumers update separately.

This approach can work for local or cloud agents when their tools and network settings allow an HTTP `GET` request to the URL. The downloaded file supplies the instructions; the harness still controls the agent's permissions, sandbox, approvals, and network access. If the file cannot be downloaded, the agent must stop and report the problem.

- [GitHub Copilot cloud agent](https://docs.github.com/en/copilot/reference/copilot-allowlist-reference#copilot-cloud-agent-recommended-allowlist) normally permits `raw.githubusercontent.com` through its default recommended allowlist. Organization or repository firewall settings and custom agent tool restrictions can still block the request.
- [Codex cloud](https://developers.openai.com/codex/cloud/internet-access) blocks internet access during the agent phase by default. Enable agent internet access and allow `GET` requests to `raw.githubusercontent.com`, or use the environment's setup script to provision the reviewed revision as an instruction file before the agent starts.

Managed, unattended, or network-restricted consumers can vendor or provision the reviewed revision during host setup.

Add repository-specific commands and architecture notes after the bootstrap or in scoped instruction files. Keep critical safety and authorization rules at the root because nested-file discovery differs between tools.

## Compatibility

Status reviewed September 1, 2026 using first-party documentation and identified official implementation evidence. **D** means documented, **O** means observed in the cited immutable source, and **U** means the behavior is not established by the reviewed sources. Markers apply to the clause they precede, not the whole row.

| Harness | Instruction and delegation behavior | Workspace, review, and lifecycle limits |
| --- | --- | --- |
| OpenCode | **D:** A project [`AGENTS.md`](https://opencode.ai/docs/rules/) is supported, with global and configured instructions. **D:** Built-in and custom [subagents](https://opencode.ai/docs/agents/) create child sessions. **O:** A new Task omits prior child history unless `task_id` resumes it ([task source](https://github.com/anomalyco/opencode/blob/ebece6efd7b11401cf1e7390b5a22991b6608cc4/packages/opencode/src/tool/task.ts)). | **O:** Child capabilities come from child rules plus propagated parent denies and external-directory rules ([permission source](https://github.com/anomalyco/opencode/blob/ebece6efd7b11401cf1e7390b5a22991b6608cc4/packages/opencode/src/agent/subagent-permissions.ts)). **D:** Reviewer agents can be configured [read-only](https://opencode.ai/docs/agents/#permissions). **U:** Per-child checkout isolation is not established. |
| GitHub Copilot CLI | **D:** It discovers and combines applicable [`AGENTS.md` files](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions) without a general precedence order. **D:** Built-in and custom [subagents](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-custom-agents) have separate context windows; [`/fleet`](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/fleet) can run independent work in parallel. | **D:** Dedicated [`code-review` and `rubber-duck` agents](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-custom-agents) do not edit files. **U:** Exact child transcript construction and ordinary child checkout isolation are not established. |
| GitHub Copilot cloud agent | **D:** The nearest [`AGENTS.md`](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) takes precedence. **D:** A cloud task receives an [ephemeral development environment](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent), can carry initiating chat context, and may use custom agent profiles. | **D:** The managed lifecycle limits work to one branch and one pull request, with human review required before merge ([risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)). **D:** A separately requested [Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review) is attributable but not a required approval. **U:** General child-agent freshness, parallelism, and isolation within one task are not established. |
| OpenAI Codex CLI/local | **D:** Codex loads a root-to-working-directory [`AGENTS.md` chain](https://learn.chatgpt.com/docs/agent-configuration/agents-md), with a 32 KiB default aggregate project limit. **D:** Local [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) support parallel work and inherit the current sandbox policy. | **O:** Release `rust-v0.152.0` workers share one directory and immediately observe peer edits ([source](https://github.com/openai/codex/blob/316795b3cf2a45e90d121d9f46499d4658b2645c/codex-rs/core/src/session/multi_agents.rs)). **D:** Separate [worktree chats](https://learn.chatgpt.com/docs/environments/git-worktrees) provide distinct checkouts. **U:** Public docs do not guarantee transcript-free child spawning; documented custom sandbox overrides conflict with that release's [role projection](https://github.com/openai/codex/blob/316795b3cf2a45e90d121d9f46499d4658b2645c/codex-rs/core/src/agent/role.rs). |
| OpenAI Codex cloud | **D:** Cloud tasks use [`AGENTS.md`](https://learn.chatgpt.com/docs/environments/cloud-environment), run in isolated containers, and return a result and diff. **D:** Multiple [cloud tasks](https://learn.chatgpt.com/docs/cloud) can run in parallel. | **D:** [Codex code review](https://learn.chatgpt.com/docs/third-party/github) is a separate hosted review mechanism. **U:** Local custom-subagent parity, child transcript freshness, per-child read-only controls, and complete nested-instruction parity are not established for cloud tasks. |

Local subagents, separate worktree sessions, managed cloud tasks, and hosted code-review products are distinct mechanisms. A shared product name does not establish equivalent context, permissions, isolation, or lifecycle behavior.

None of these harnesses automatically treats `README.md` as agent policy. OpenCode supports remote instruction URLs, but relying on them would make this policy less portable. Start a fresh session after changing instruction files and use each harness's inspection tools where available to confirm what loaded.

## Working Style

A request to implement something authorizes clear, reversible local work and relevant checks. Routine tasks do not require separate plan approval or final acceptance. Complex work gets a brief plan with observable completion criteria. Material ambiguity and consequential actions outside existing authorization require user input; an explicit request or actual host-assigned workflow can authorize its stated actions without repeated confirmation.

Plan and diff reviews share a five-pass cap per artifact and stop early when no worthwhile issues remain. Independent review of the plan or design and final diff remains required for security, authorization, data-loss risk, and changes to shared interfaces or behavior affecting multiple consumers. Dependency authorization applies equally to coordinators and subagents; the interactive subagent installation exception has been removed.

Before starting work that requires independent review, arrange a fresh reviewer context with read-only access to the plan or design and later the final diff. Use a supported reviewer agent or a separate read-only session; verify the context and permissions against the compatibility evidence above. If a harness cannot supply the required review, report the blocker. A hosted PR review alone does not satisfy the pre-implementation review requirement.

Teams that need stricter approval gates or detailed release, review, or managed-execution procedures should configure those workflows explicitly and load their instructions when relevant. Keep essential action boundaries in the root instructions. Align the harness configuration with the intended workflow: a downloaded policy cannot override higher-priority instructions. Start a fresh session after changing policy or configuration.

## Design

Keep the shared baseline short, add non-obvious repository facts locally, and use task-specific guidance for specialized workflows.

Sources behind this approach:

- [OpenAI's GPT-6 Astra guidance](https://developers.openai.com/api/docs/guides/latest-model.md) recommends auditing instruction files for unintended pauses and calibrating testing to the task.
- [Codex best practices](https://developers.openai.com/codex/learn/best-practices) recommend short, accurate instructions and adding rules in response to repeated mistakes.
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices) recommend pruning redundant guidance and skipping formal planning for small, clear edits.
- [Evaluating AGENTS.md, June 2026 revision](https://arxiv.org/html/2602.11988v2) found increased inference cost without a statistically significant task-success improvement over no context file. It did not test GPT-6, security or approval compliance, or establish that shorter files cause better results. Inference cost is not elapsed time.

Prompt instructions guide behavior; they are not a security boundary. Enforce hard requirements with permissions, sandboxes, hooks, credential isolation, CI, and branch protection.

## Rollout

Before publishing a policy change to `master`:

1. Record the current published baseline and its known limitations.
2. Review the exact policy diff and test the proposed content in isolated consumers from its pending branch, review artifact, or a local fixture.
3. Exercise read-only work, routine edits, high-risk work, false and valid managed activation, dependency operations, Git authorization, dirty worktrees, review failures, and uncertain side effects.
   Compare the current policy, the candidate, and no shared policy under the same model, settings, and tasks, using fresh sessions and repeated runs. Record correctness, boundary violations, tool calls, token cost, elapsed time, and approval interruptions.
4. Verify the existing bootstrap URLs resolve. Record tool and model versions, commands, results, and gaps. Do not claim managed compatibility until its lifecycle canaries pass.
5. Publish only after normal review and approval. Verify the published full-SHA URL before consumers adopt it. Pinned and vendored consumers update through reviewed changes; mutable-URL consumers may load the publication on their next successful fetch or new session.
6. Roll back with a reviewed consumer update to a known-good SHA or vendored revision, or a new reviewed revert or fix on `master` for mutable-URL consumers. Active sessions keep instructions they already loaded; restart them to load the selected revision.

The canonical policy is [`AGENTS.md`](AGENTS.md); this README is only its human-facing introduction.
