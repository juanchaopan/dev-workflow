# Codex

What dev-workflow uses in OpenAI's Codex. `claude-code.md` and `antigravity.md` have the same sections for the other agents.

Checked on 2026-11-29 against the Codex source at tag `rust-v0.172.0` (https://github.com/openai/codex) and the Codex documentation (https://learn.chatgpt.com/docs/llms.txt; the older `developers.openai.com/codex` addresses redirect there). Items marked "unverified" were not confirmed.

## 1. Asking the user

Sources: `codex-rs/core/src/tools/handlers/request_user_input_spec.rs`, `request_user_input.rs`, `codex-rs/protocol/src/config_types.rs`, `codex-rs/tools/src/tool_config.rs`, `codex-rs/exec/src/lib.rs`

- The tool is `request_user_input`: 1 to 3 questions (one preferred), each with an `id`, a `header` of at most 12 characters, a one-sentence `question` and 2 to 3 options with a `label` and a `description`, the recommended one first with "(Recommended)". The client adds a free-form "Other" answer itself. No multi-select. The counts are guidance in the tool description; the code only requires every question to have options.
- It is available only in Plan mode. In the Default mode, where the work happens, it exists only when the user has turned on the experimental feature `default_mode_request_user_input` (stage "under development", off by default). Otherwise the question goes into the reply as numbered options (`../../issue/workflow.md`).
- Only the root thread can use it ("request_user_input can only be used by the root thread"); subagents cannot. `codex exec` rejects it.
- The user runs a command themselves by typing `!<command>` in the prompt, for example `! gh auth login` (`codex-rs/tui/src/chatwidget.rs`).
- Built-in diff: the user runs `/diff` in the TUI to view the Git working-tree diff (including untracked files); `apply_patch` edits files as structured diffs.

## 2. Subagents

Sources: https://learn.chatgpt.com/docs/agent-configuration/subagents.md, `codex-rs/core/src/tools/handlers/multi_agents_spec.rs`, `codex-rs/features/src/lib.rs`

- Codex starts subagents when "the user or applicable AGENTS.md/skill instructions explicitly ask for sub-agents, delegation, or parallel agent work" (the `spawn_agent` tool description). A skill that says "a new subagent builds each unit" is such an instruction.
- Subagents inherit the parent turn's sandbox and approval settings; a custom agent file cannot override them. Approval requests can come from inactive agent threads.
- Built-in agent types: `default`, `worker`, `explorer`. Custom agents are TOML files in `~/.codex/agents/` or `.codex/agents/`, with `name`, `description`, `developer_instructions`, and optional `model`, `model_reasoning_effort`, `model_reasoning_summary`, `model_verbosity`. Global settings under `[agents]`: `max_concurrent_threads_per_session`, `default_subagent_model`, `default_subagent_reasoning_effort`.
- Spawned agents use the current model unless a model is given. Running subagents can be steered or stopped by asking Codex; `/subagents` switches between agent threads. Resuming a finished subagent by ID: not documented.
- Worktree isolation for subagents: not documented. `/worktree` and `codex exec --worktree` apply to whole chats.

## 3. Long commands

Sources: `codex-rs/core/src/tools/handlers/shell_spec.rs`, `codex-rs/config/src/config_toml.rs`

- A command waits at most 30 seconds (`yield_time_ms`, 10 seconds by default) before control returns to the agent; the command keeps running as a background terminal session. The agent then polls it, each empty poll waiting up to 5 minutes (`background_terminal_max_timeout`, default 300000 ms, can be raised).
- Codex does not tell the agent when a background command ends. The agent waits on the one blocking command (for example `gh run watch`) with the longest poll each time.
- `/ps` shows background terminals and their recent output; `/stop` stops them all.

## 4. AI checks before the PR

Sources: https://learn.chatgpt.com/docs/code-review.md, `codex-rs/exec/src/cli.rs` (`ReviewArgs`)

| Check | How it runs in Codex |
|---|---|
| Simplification | A new subagent follows `review-simplify.md` |
| Correctness review | `git fetch origin`, then `codex review --base origin/main`: reviews the changes against the base branch and reports prioritized findings without changing the working tree. The base is `origin/main`, as everywhere else in the workflow, because a local `main` can lag behind and bring commits already merged into the review. It has no levels. `--base` cannot be combined with custom instructions, so the review reads `AGENTS.md` as Codex always does, but not `REVIEW.md` unless `AGENTS.md` points to it. Other targets: `--uncommitted`, `--commit SHA`. In the TUI the same is `/review`. `review_model` in `config.toml` sets its model |
| Security review | A new subagent follows `review-security.md`. Codex Security and `@codex security review` on GitHub are separate products |

Codex has no built-in simplification command.

## 5. AI review in CI

Sources: https://learn.chatgpt.com/docs/github-action.md, https://learn.chatgpt.com/docs/non-interactive-mode.md, https://github.com/openai/codex-action

- GitHub: `openai/codex-action@v1`. Inputs include `openai-api-key`, `prompt`, `prompt-file`, `output-file`, `codex-args`, `model`, `effort`, `sandbox`, `safety-strategy` (`drop-sudo` by default, `unprivileged-user`, `unsafe`), `allow-users`, `allow-bots`; the output is `final-message`. Run it on a Linux or macOS runner; on Windows set `safety-strategy: unsafe`. How to run `codex review` through the action rather than a prompt: unverified.
- Any CI: a job runs `codex review --base <target branch>` or `codex exec` and posts the result through the platform's comment API (`../../issue/references/platforms.md`). `codex exec` prints progress to stderr and only the final message to stdout; `--json` gives JSONL events, `--output-schema` structured output, `-o` the last message to a file. Its default sandbox is read-only.
- Authentication: an OpenAI API key, billed by use; `CODEX_API_KEY` for one `codex exec` invocation. The docs say not to set `OPENAI_API_KEY` or `CODEX_API_KEY` as a job-level environment variable in workflows that run repository code. Whether `codex review` takes `CODEX_API_KEY` the same way: unverified.

## 6. Network and permissions

Sources: `codex-rs/protocol/src/protocol.rs`, `codex-rs/config/src/types.rs` (`SandboxWorkspaceWrite`), https://learn.chatgpt.com/docs/agent-approvals-security.md, https://learn.chatgpt.com/docs/hooks.md

- Commands run in a sandbox. The `workspace-write` sandbox writes only to the workspace and has no network by default, so `git push`, the platform's command-line tool and package installs fail. dev-workflow needs the network: the user sets, in `~/.codex/config.toml`,

  ```toml
  [sandbox_workspace_write]
  network_access = true
  ```

  or approves each blocked command. When a command fails for lack of network, tell the user this.
- Hooks: `hooks.json` in `$CODEX_HOME`, `.codex/hooks.json` in a trusted project, or `[hooks]` in `config.toml`. Events: `PreToolUse`, `PermissionRequest`, `PostToolUse`, `PreCompact`, `PostCompact`, `UserPromptSubmit`, `SubagentStart`, `SubagentStop`, `Stop`, `PreModelRequest`, `PostModelRequest`, `Interrupt`, `SessionStart`, `SessionEnd`. Hooks must be reviewed in `/hooks` before they run.

## 7. Installing the plugin

Sources: `codex-rs/exec-server-protocol/src/protocol.rs` (`DISCOVERABLE_PLUGIN_MANIFEST_PATHS`), `codex-rs/core-plugins/src/marketplace.rs`, `codex-rs/cli/src/marketplace_cmd.rs`, `codex-rs/core-plugins/src/manager.rs`, https://learn.chatgpt.com/docs/plugins.md, https://learn.chatgpt.com/docs/build-skills.md

- Codex finds a plugin's manifest at `.codex-plugin/plugin.json`, `.claude-plugin/plugin.json` or `.cursor-plugin/plugin.json`, and a marketplace at `.agents/plugins/marketplace.json` or `.claude-plugin/marketplace.json` among others, so it reads dev-workflow's `.claude-plugin/` files as they are. Local plugin paths must start with `./`; `./` is the repository root.
- Install: `codex plugin marketplace add juanchaopan/dev-workflow`, then install dev-workflow from `/plugins` and start a new session. Update: `codex plugin marketplace upgrade dev-workflow`, which refreshes the installed plugins from it, then a new session.
- A plugin's skills are named `<plugin>:<skill>`. The user starts one with `$`, for example `$dev-workflow:issue`, or picks it from `/skills`. Codex also picks a skill by itself when the task matches its description.
- Standalone skills live in `.agents/skills/` (from the working directory up to the repository root) and `~/.agents/skills/`.
- Project rules: Codex reads `AGENTS.md` (and `AGENTS.override.md`) from the Codex home and from the repository root down to the working directory, up to `project_doc_max_bytes` (32 KiB by default). It does not need `CLAUDE.md`.
