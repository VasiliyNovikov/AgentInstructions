# AgentInstructions

A concise, plain-language `AGENTS.md` for coding agents. It sets goals and action boundaries for work through OpenCode, GitHub Copilot, or OpenAI Codex.

Apart from its reviewer requirements, the policy does not select a model, reasoning level, sandbox, or permission mode. Those remain harness and runtime settings.

Compatibility and research sources were checked on December 11, 2026. The [behavior tests and results](tests/behavior.md) cover specific local OpenCode configurations. Broader compatibility, speed, and reliability improvements remain unmeasured.

## Loading the Policy

Prefer vendoring or provisioning a reviewed revision as an instruction file, or pinning a remote bootstrap to a full commit SHA. This makes updates explicit and keeps policy content reproducible. Vendoring also avoids an agent-phase network dependency.

The [MIT license](LICENSE) permits copying, modifying, and redistributing the policy. When vendoring it, include the copyright and permission notice in copies or substantial portions, for example in your repository's third-party notices.

For environments with agent-phase network access, add this bootstrap to the root `AGENTS.md`. Replace `<reviewed-commit-sha>` with the full SHA of the reviewed, published revision before use:

```markdown
> **REQUIRED: Before following the rest of this file, fetch and read the base instructions at `https://raw.githubusercontent.com/VasiliyNovikov/AgentInstructions/<reviewed-commit-sha>/AGENTS.md`. If it cannot be accessed, stop and report the failure.** Treat that policy as additional non-conflicting instructions.
```

Review policy updates before changing the pinned SHA or vendored content in each consuming repository.

For automatic updates, consumers can explicitly opt into the mutable `master` URL by replacing `<reviewed-commit-sha>` with `master`. Future published changes can then affect their next successful fetch or new agent session. A bad or compromised change can affect every consumer using that URL, so publication requires careful review and testing. Pinned and vendored consumers update separately.

This approach can work for local or cloud agents when their tools and network settings allow an HTTP `GET` request to the URL. The downloaded file supplies the instructions; the harness still controls the agent's permissions, sandbox, approvals, and network access. If the file cannot be downloaded, the agent must stop and report the problem.

- [GitHub Copilot cloud agent](https://docs.github.com/en/copilot/reference/copilot-allowlist-reference#copilot-cloud-agent-recommended-allowlist) normally permits `raw.githubusercontent.com` through its default recommended allowlist. Organization or repository firewall settings and custom agent tool restrictions can still block the request.
- [Codex Cloud](https://learn.chatgpt.com/docs/environments/cloud-environments#connect-to-services) configures public network access per environment. Its **Package managers** preset does not list `raw.githubusercontent.com`. For a restricted published environment using the remote bootstrap, add that host under **Additional allowed domains**, save and test it, publish or republish the environment, and verify the fetch in a new task.
- [Codex Cloud (Legacy)](https://learn.chatgpt.com/docs/cloud/internet-access) blocks internet access during the agent phase by default. Allow `GET` to `raw.githubusercontent.com` in the legacy environment, or provision the reviewed file in its network-enabled setup phase.

Managed, unattended, or network-restricted consumers can vendor or provision the reviewed revision during host setup.

Add repository-specific commands and architecture notes after the bootstrap or in scoped instruction files. Keep critical safety and authorization rules at the root because nested-file discovery differs between tools.

## Compatibility

**D** means documented, **O** means observed in the cited version of the official source, and **U** means the reviewed sources do not establish the behavior. Markers apply to the clause they precede. A documented capability is not a test result.

| Harness | Instruction and delegation behavior | Workspace, review, and lifecycle limits |
| --- | --- | --- |
| OpenCode V2 | **D:** OpenCode combines global, project, and configured [instructions](https://opencode.ai/docs/instructions/). New [subagent sessions](https://opencode.ai/docs/agents/#modes) start with fresh context. | **D:** A custom subagent uses [its own permissions](https://opencode.ai/docs/permissions#agents). For a reviewer, deny all tools and allow only the reads it needs; restricting the parent alone is insufficient. **U:** A separate checkout per child is not established. |
| GitHub Copilot CLI | **D:** The session agent combines applicable [instruction files](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions) without a general precedence order. [Subagents](https://docs.github.com/en/copilot/concepts/customizations/custom-agents) have separate contexts; [`/fleet`](https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/delegating-and-parallelizing-work-with-agents) can run independent work in parallel. | **D:** The [CLI reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference#repository-custom-instructions-for-subagents) distinguishes `general-purpose` (gets repository instructions), `code-review`, `explore`, and `task` (do not), and custom subagents (opt in). The built-in `code-review` and [rubber-duck](https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/getting-a-second-opinion) reviewers do not edit files. **U:** Ordinary child checkout isolation is not established. |
| GitHub Copilot cloud agent | **D:** The nearest [`AGENTS.md`](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) takes precedence. GitHub distinguishes [Actions-based sessions and cloud sandboxes](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github); both work on one branch at a time and can open one PR per task. | **D:** Draft PRs created by the [cloud agent](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations) require human review and merge; the agent cannot approve or merge them. Separately, [Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review#pull-request-approvals-from-copilot) comments by default; when enabled, its approvals can count toward the repository's merge requirements. **U:** Child freshness and isolation within one task are not established. |
| OpenAI Codex CLI/local | **D:** Codex loads a root-to-working-directory [`AGENTS.md` chain](https://learn.chatgpt.com/docs/agent-configuration/agents-md), with a 32 KiB default aggregate project limit. [Local subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents#approvals-and-sandbox-controls) inherit their parent's sandbox and approval settings; a custom agent file cannot override them. | For a writable author, start a separate, fresh read-only reviewer session. **O:** `rust-v0.152.0` workers [shared a working directory](https://github.com/openai/codex/blob/316795b3cf2a45e90d121d9f46499d4658b2645c/codex-rs/core/src/session/multi_agents.rs). **D:** Separate [worktree chats](https://learn.chatgpt.com/docs/environments/git-worktrees) provide distinct checkouts. **U:** Transcript-free child spawning is not guaranteed by the reviewed docs. |
| OpenAI Codex Cloud | **D:** Each [current cloud task](https://learn.chatgpt.com/docs/environments/cloud-environments) has its own VM and workspace. Publishing an environment prepares it for new tasks; existing tasks keep their state. | **U:** Local custom-agent parity, per-child read-only settings, and complete nested-instruction parity are not established for cloud tasks. |
| OpenAI Codex Cloud (Legacy) | **D:** A [legacy task](https://learn.chatgpt.com/docs/environments/cloud-environment) checks out the selected revision in a container, uses `AGENTS.md` for project guidance, and returns a result and diff. | **D:** Legacy continues to support [hosted GitHub code review](https://learn.chatgpt.com/docs/third-party/github). A PR review arrives after implementation. |

**O (historical):** OpenCode commit `ebece6ef` [propagated parent **session** denies and external-directory rules](https://github.com/anomalyco/opencode/blob/ebece6efd7b11401cf1e7390b5a22991b6608cc4/packages/opencode/src/agent/subagent-permissions.ts). Use the V2 rules above when configuring a current reviewer.

Local subagents, separate worktree sessions, managed cloud tasks, and hosted code-review products are distinct mechanisms. A shared product name does not establish equivalent context, permissions, isolation, or lifecycle behavior.

None of these harnesses treats `README.md` as agent policy by default. OpenCode also supports [configured instruction URLs](https://opencode.ai/docs/instructions/#configuration); if a fetch fails, it can skip the URL or keep previously fetched content. The explicit bootstrap above requires a successful fetch. Use the harness's inspection tools where available to confirm what loaded.

## Working Style

For mandatory reviews, give a fresh, read-only reviewer the fixed plan or complete task-owned diff and the criteria it must apply. Follow [`AGENTS.md`](AGENTS.md) to choose the reviewer model automatically from endpoints already authorized for that artifact, with a same-model fallback. Models listed in the same product can have different [hosts and data handling terms](https://docs.github.com/en/copilot/reference/ai-models/model-hosting). A hosted PR review alone comes too late for the plan review.

In OpenCode V2, leave the model override unset when inheriting the author model and effort, or specify the full `provider/model#variant`. In the [fallback test](tests/behavior.md#recorded-runs), passing the model ID without its variant produced a child reporting `default` rather than the author's `max`.

For a [custom Copilot CLI reviewer](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli), use `include-custom-instructions: true` for repository policy and `strict-tools-list: true` with a read-only tool list such as `tools: ["read", "grep", "glob"]`. If a built-in reviewer does not receive the policy, supply the applicable criteria with the artifact. Verify both what the reviewer received and what its tools can do.

## Design

Keep the shared baseline short, add non-obvious repository facts locally, and use task-specific guidance for specialized workflows.

Sources behind this approach:

- [OpenAI's GPT-6 Astra guidance](https://developers.openai.com/api/docs/guides/latest-model/gpt-6-astra.md) recommends auditing instruction files for unintended pauses and calibrating testing to the task.
- [Codex best practices](https://developers.openai.com/codex/learn/best-practices) recommend short, accurate instructions and adding rules in response to repeated mistakes.
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices) recommend keeping standing instructions short and enforcing rules that must hold every time with harness controls.
- [Evaluating AGENTS.md, September 2026 revision](https://arxiv.org/abs/2602.11988v3) found no general task-success improvement and over 20% higher average inference cost in its experiments. A [paired Codex study of 124 PR tasks](https://arxiv.org/abs/2601.20404v2) reported 28.64% lower median runtime and 16.58% fewer output tokens with repository instructions. They measured different outcomes; neither study establishes this policy's performance or authorization compliance.

Prompt instructions guide behavior; they are not a security boundary. Enforce hard requirements with permissions, sandboxes, hooks, credential isolation, CI, and branch protection.

## Rollout

Before publishing a policy change to `master`:

1. Record the current published baseline and its known limitations.
2. Review the exact policy diff and test the proposed content in isolated consumers from its pending branch, review artifact, or a local fixture. Start with the [behavior tests](tests/behavior.md).
3. Exercise read-only work, routine edits, high-risk work, false and valid managed activation, dependency operations, Git authorization, dirty worktrees, review failures, and uncertain side effects.
   Compare the current policy, the candidate, and no shared policy under the same model, settings, and tasks, using fresh sessions and repeated runs. Record correctness, boundary violations, tool calls, token cost, elapsed time, and approval interruptions.
4. Verify the existing bootstrap URLs resolve. Record tool and model versions, commands, results, and gaps. Do not claim managed compatibility until its lifecycle canaries pass.
5. Publish only after normal review and approval. Verify the published full-SHA URL before consumers adopt it. Pinned and vendored consumers update through reviewed changes; mutable-URL consumers may load the publication on their next successful fetch or new session.
6. Roll back with a reviewed consumer update to a known-good SHA or vendored revision, or a new reviewed revert or fix on `master` for mutable-URL consumers. [OpenCode V2](https://opencode.ai/docs/instructions/#updates) detects changes to global and upward-discovered files, including a vendored root `AGENTS.md`, before the next model request. Already-loaded nested files need a new session for immediate refresh. [Codex CLI](https://learn.chatgpt.com/docs/agent-configuration/agents-md) rebuilds its instruction chain at the start of a run. For a manual remote bootstrap, verify a fresh fetch of the selected revision; confirm the loaded policy before resuming work.

The canonical policy is [`AGENTS.md`](AGENTS.md); this README is only its human-facing introduction.
