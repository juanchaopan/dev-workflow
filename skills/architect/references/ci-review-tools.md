# AI review in CI

Reference list for architect step 11, used again by the scaffold step. Besides the AI checks every PR gets before it is opened (`../../implement/SKILL.md`, "Before the PR"), a project can run an AI review in CI on every PR, which comments on the PR. The team picks one reviewer, or none. The reviewer does not depend on which agent each developer uses.

Checked on 2026-11-29 against each tool's official documentation, repository or source. (U) marks what was not confirmed. Look up the tool's current setup before writing it into CI.

## The choices

| Reviewer | What runs | Code platforms | Cost and key | Project rules it reads |
|---|---|---|---|---|
| Claude, with an API key | GitHub: `anthropics/claude-code-action` running `/code-review --comment` at the architecture's level, with the Claude GitHub App installed. Other platforms: a job running `claude -p` | All five: the action on GitHub, `claude -p` elsewhere | `ANTHROPIC_API_KEY` stored as a secret; billed by use, no Claude subscription needed | `CLAUDE.md`, which loads `AGENTS.md`; the prompt tells it to read `REVIEW.md` first |
| Claude, with a subscription token | The same, authenticated with `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token` | Same as above | Draws on one person's Claude subscription, no extra charge; tied to that person, and Anthropic's docs recommend an API key for shared use | Same as above |
| Codex, with an API key | GitHub: `openai/codex-action@v1` on a Linux or macOS runner. Other platforms: a job running `codex review --base <target branch>` or `codex exec` | All five: the action on GitHub, the CLI elsewhere | An OpenAI API key stored as a secret; billed by use, no ChatGPT subscription needed | `AGENTS.md`. `codex review --base` takes no custom instructions, so it reads `REVIEW.md` only when `AGENTS.md` points to it |
| PR-Agent | Open-source reviewer run as a CI action, CLI, Docker image or webhook service | GitHub, GitLab, Bitbucket, Azure DevOps, Gitea | Free tool (MIT); your own key for any of OpenAI, Anthropic, Gemini, DeepSeek, Mistral, or others through LiteLLM; billed by use | `.pr_agent.toml`, including extra instructions. Reading `AGENTS.md` (U) |
| ai-review | Open-source CLI run in CI | GitHub, GitLab, Bitbucket Cloud and Server, Azure DevOps, Gitea | Free tool (Apache-2.0); your own key for OpenAI, Claude, Gemini, Bedrock, OpenRouter, Azure OpenAI or Ollama; billed by use | `.ai-review.yaml` with prompt files |
| Kodus | Open-source review service the team hosts itself, connected to the platform | GitHub, GitLab, Bitbucket, Azure DevOps, Forgejo | Community edition free (AGPL-3.0; the enterprise part is proprietary), up to 10 rules; your own key for Claude, GPT, Gemini or any OpenAI-compatible API; billed by use. Its hosted Teams plan is paid | Kodus rules; the file name in the repository (U) |
| None | No AI review in CI; the checks before the PR still run | Any | Nothing | — |

Antigravity has no CI reviewer: `agy -p` needs the sign-in cached by an interactive session (`../../implement/references/antigravity.md`).

## Each reviewer

### Claude

- Facts and commands: `../../implement/references/claude-code.md`, "AI review in CI".
- `--bare` is not used: the review needs `CLAUDE.md`, which loads `AGENTS.md`. On platforms other than GitHub the job posts its comments through the platform's comment API (`../../issue/references/platforms.md`).

### Codex

- Facts and commands: `../../implement/references/codex.md`, "AI review in CI".
- Do not set `OPENAI_API_KEY` or `CODEX_API_KEY` as a job-level environment variable in a workflow that runs repository code. The job posts the review through the platform's comment API.

### PR-Agent

- Repository: https://github.com/The-PR-Agent/pr-agent (it moved from `qodo-ai/pr-agent`). Documentation: https://docs.pr-agent.ai. A community project sponsored by Qodo, separate from Qodo's paid product.
- Last release v0.50.0 on 2026-11-07, with commits daily. Since v0.50.0 its code suggestions are part of `/review`, as committable suggestions.
- Point it at `REVIEW.md` and `AGENTS.md` through the extra instructions in `.pr_agent.toml`.

### ai-review

- Repository: https://github.com/Nikita-Filonov/ai-review. Maintained by one person.
- Last release v1.5.0 on 2026-11-21. Posts inline comments.
- Point it at `REVIEW.md` and `AGENTS.md` through the prompt files in `.ai-review.yaml`.

### Kodus

- Repository: https://github.com/kodustech/kodus-ai. Pricing: https://kodus.io/en/pricing.
- Last self-hosted release selfhosted-2.2.12 on 2026-11-22. It is a service, not one CI command: the team runs it on its own server, so the option names that server's monthly cost.
- Write the standards of `REVIEW.md` into its rules; the community edition takes up to 10.
