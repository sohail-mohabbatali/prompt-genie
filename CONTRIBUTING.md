# Contributing to Prompt Enhancer

Thanks for helping improve Prompt Enhancer!

## Ways to contribute

- **Report a misbehavior:** open an issue with the prompt you used, the agent and model (e.g. Claude Code + Opus, Codex + GPT), what happened and what you expected.
- **Improve the skill:** better instructions, examples or edge-case handling in `skills/prompt-enhancer/SKILL.md`.
- **Add model tips:** new targets or updated conventions in `skills/prompt-enhancer/references/model-tips.md`.
- **Keep the chat versions in sync:** `chat-versions/` should mirror the skill's behavior.

## Guidelines

1. **Stay portable.** Keep the `SKILL.md` frontmatter to `name` and `description`, don't name agent-specific tools in the body, and don't add required scripts. The skill must work in any agent and in plain chat.
2. **Keep the loop intact.** The skill must never execute a prompt before the user explicitly approves it.
3. **Explain the why.** Prefer instructions with reasons over rigid ALL-CAPS rules.
4. **Keep it lean.** `SKILL.md` should stay well under 500 lines; move detail into `references/`.
5. **Bump versions together.** When releasing, update `version` in `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `plugin.json` and `gemini-extension.json`, and add a `CHANGELOG.md` entry.

## Testing your change

- Claude Code: `claude plugin validate .`, then install from your local checkout with `/plugin marketplace add ./` and try a few prompts.
- Gemini CLI: `gemini extensions link .` and try it.
- Codex: copy `skills/prompt-enhancer` into `~/.agents/skills/` and try it.

Useful test prompts:
- `enhance: write a blog post about remote work`
- `improve my brain dump: need an app idea, something for gyms, maybe tracking, users hate spreadsheets`
- `enhance for Midjourney: a cat astronaut`
- `make this prompt better: fix my code it doesnt work`

## Pull requests

1. Fork the repo and create a branch: `git checkout -b feat/my-change`.
2. Make your change and test it in at least one agent.
3. Update `CHANGELOG.md` under **Unreleased**.
4. Open a pull request describing what changed and why.

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
