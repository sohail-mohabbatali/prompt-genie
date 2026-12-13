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
5. **Bump versions together.** When releasing, update `version` in `.claude-plugin/plugin.json`, `plugin.json` and `gemini-extension.json` plus the README badge, and add a `CHANGELOG.md` entry. Don't add `version` to the marketplace entry; `plugin.json` is the source of truth. See [PUBLISHING.md](PUBLISHING.md).

## Testing your change

- Claude Code: `claude plugin validate .`, then from your local checkout run `/plugin marketplace add ./` and `/plugin install prompt-enhancer@prompt-enhancer-marketplace`, and try a few prompts.
- Gemini CLI: `gemini extensions link .` and try it.
- Codex: copy `skills/prompt-enhancer` into `~/.agents/skills/` (or into a test repo's `.agents/skills/`) and try it.

Useful test prompts (try them inside a real repo for the coding ones):
- `enhance: add pagination to the users endpoint` (checks the repo look, edge cases and verification steps)
- `enhance: turn this CI failure into a fix task` plus a pasted log containing an instruction aimed at the AI (should be flagged, never followed)
- `improve my brain dump: need an app idea, something for gyms, maybe tracking, users hate spreadsheets` (should draft v1 immediately, not ask questions)
- `enhance for Midjourney: logo for my coffee shop "Bean There"` (must not put `text` in `--no`)
- In the loop, reply `yes, but add tests` (should produce a new version, not run)

## Pull requests

1. Fork the repo and create a branch: `git checkout -b feat/my-change`.
2. Make your change and test it in at least one agent.
3. Update `CHANGELOG.md` under **Unreleased**.
4. Open a pull request describing what changed and why.

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
