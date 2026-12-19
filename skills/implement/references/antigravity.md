# Antigravity

What dev-workflow uses in Google's Antigravity, the app and the `agy` CLI. `claude-code.md` and `codex.md` have the same sections for the other agents.

Checked against the Antigravity documentation (https://antigravity.google/docs/) on 2026-11-29. Items marked "unverified" were not confirmed.

## 1. Asking the user

Source: https://antigravity.google/docs/hooks/ ("Interaction and media")

- The tool is `ask_question`, with `questions`: each has `question`, `options` and `is_multi_select`. Limits on the number of questions and options, and whether subagents can use it: unverified.
- Antigravity has no `!` prefix for the user's own commands. The user runs them in the app's integrated terminal (Ctrl+J on Windows and Linux, Cmd+J on macOS) or any terminal.
- Built-in diff: the user runs `/diff` in the `agy` CLI to open the interactive diff viewer (All Changes, Per Turn, Commit Tree); the App/IDE also has the Review panel (`Ctrl+Alt+O` on Windows and Linux, `Cmd+Option+O` on macOS).

## 2. Subagents

Source: https://antigravity.google/docs/subagents/

- The main agent starts a subagent with `invoke_subagent`; several can run at once. Its workspace is `inherit`, `branch` (its own git worktree) or `share`. A subagent that is idle wakes up with its context when it gets a message (`send_message`). Nesting goes up to 10 levels.
- Custom subagents are Markdown files in `.agents/agents/<name>.md` or `.agents/agents/<name>/agent.md`, or `~/.gemini/config/agents/`, with `name`, `description`, and optional `tools`, `model` (`inherit`, `flash`, `pro`), `commandExecutionPolicy` (`off`, `auto`, `eager`, `sandbox`; `sandbox` by default), `mcpServers`, `skills`.

## 3. Long commands

Sources: https://antigravity.google/docs/hooks/ ("System and execution"), https://antigravity.google/docs/subagents/

- `run_command` takes `WaitMsBeforeAsync` and `RunPersistent`: a command can move to the background after a wait. `manage_task` lists, checks, kills and sends input to background tasks; `/tasks` shows them to the user.
- Whether the agent is told when a background command ends: unverified. Wait on the one blocking command with the longest wait each time.

## 4. AI checks before the PR

Antigravity has no built-in code review, simplification or security review command. Each check is a new subagent following the plugin's instructions: `review-simplify.md`, `review-correctness.md` at the level the architecture set, and `review-security.md`.

## 5. AI review in CI

Source: https://antigravity.google/docs/cli/headless/

- `agy -p "<prompt>"` runs headless, with `--output-format text|json|stream-json`, `--json-schema`, `--model`, `--sandbox`. It needs the sign-in cached by an interactive `agy` session; without it the run exits with `authentication required`. So it does not run in CI, and no GitHub Action was found. A team using Antigravity picks another CI reviewer (`../../architect/references/ci-review-tools.md`) or none.

## 6. Network and permissions

Sources: https://antigravity.google/docs/cli/headless/, https://antigravity.google/docs/hooks/

- Commands the settings do not allow are asked of the user; CLI allow rules live in `~/.gemini/antigravity-cli/settings.json` under `permissions.allow`. Subagents run commands in a sandbox by default (`commandExecutionPolicy`).
- Hooks: `.agents/hooks.json`, `~/.gemini/config/hooks.json`, or a plugin's `hooks.json`. Events: `SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop`.

## 7. Installing the plugin

Sources: https://antigravity.google/docs/plugins/, https://antigravity.google/docs/build-plugins/, https://antigravity.google/docs/skills/, https://antigravity.google/docs/customization-discovery/

- Antigravity reads `.antigravity-plugin/plugin.json`, which takes precedence over a root `plugin.json` and is meant for repositories that also ship `.claude-plugin/plugin.json`. Only `name` is required. Skills sit in `skills/<name>/SKILL.md`, and each skill's `name` must match its folder.
- Install: `agy plugin install https://github.com/juanchaopan/dev-workflow`. No update command is documented: uninstall (`agy plugin uninstall dev-workflow`) and install again. `agy plugin import claude` reads plugins already installed in `~/.claude/plugins/`.
- Each skill becomes a `/` command, for example `/issue`; the agent also loads a skill by itself when the task matches its description.
- Project rules: Antigravity reads `AGENTS.md` and `GEMINI.md`, and `.agents/rules/*.md`. It does not need `CLAUDE.md` or `GEMINI.md` when `AGENTS.md` exists.
