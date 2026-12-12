# Publishing checklist

Where and how to publish Prompt Enhancer. The GitHub repository is the single source: every channel below installs from it.

## 1. Push to GitHub (required for everything else)

This machine uses the `github-personal` SSH alias for the personal account:

```bash
git init -b main
git add .
git commit -m "feat: initial release of prompt-enhancer v1.0.0"
git remote add origin git@github-personal:sohail-mohabbatali/prompt-enhancer.git
git push -u origin main
```

Make the repository **public**, and set its About section:
- Description: "Turn rough prompts into great prompts: review, refine, then run. Agent Skill for Claude, Codex, Gemini CLI and Cursor."
- Topics: `agent-skills`, `claude-code-plugin`, `codex-plugin`, `gemini-cli-extension`, `prompt-engineering`, `skills`.

## 2. Create a release

1. Build the `.skill` bundle (a zip of the skill folder):
   ```bash
   mkdir -p dist && rm -f dist/prompt-enhancer.skill && (cd skills && zip -r ../dist/prompt-enhancer.skill prompt-enhancer -x '*.DS_Store')
   ```
2. Tag and release, attaching the bundle:
   ```bash
   git tag v1.0.0 && git push origin v1.0.0
   ```
   ```bash
   gh release create v1.0.0 dist/prompt-enhancer.skill --title "v1.0.0" --notes-file CHANGELOG.md
   ```

## 3. Channels

| Channel | What to do | Reach |
|---|---|---|
| **Claude Code marketplace (this repo)** | Nothing extra: `.claude-plugin/marketplace.json` makes the repo installable with `/plugin marketplace add sohail-mohabbatali/prompt-enhancer`. | Claude Code users |
| **Anthropic's official plugin directory** | Submit through the plugin directory submission form linked from [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official). Add a square icon first (below). | Largest Claude audience |
| **Gemini CLI extension gallery** | Automatic: a public repo with the `gemini-cli-extension` topic and `gemini-extension.json` at the root is indexed daily. | Gemini CLI users |
| **Codex plugins** | `.agents/plugins/marketplace.json` lets users run `codex plugin marketplace add sohail-mohabbatali/prompt-enhancer`. For the official OpenAI directory, follow OpenAI's plugin submission guide. | Codex / ChatGPT desktop users |
| **skills.sh** | Discovered through installs of `npx skills add sohail-mohabbatali/prompt-enhancer`; share that command. | Cross-agent |
| **Community lists** | Open PRs to "awesome" lists for Claude Code plugins, Agent Skills, Codex and Cursor skills. | Discovery |
| **Custom GPT / Gemini Gem** | Optional: publish a public Custom GPT or Gem using `chat-versions/chatgpt-gemini.md`. | Non-developer users |

## 4. Before submitting to directories

- [ ] Add a square icon (512–2048 px PNG, under 2 MB) at `.claude-plugin/icon.png`. The Claude directory may use the first icon it sees permanently, so add it before the first submission.
- [ ] `claude plugin validate .` passes.
- [ ] Install from GitHub in Claude Code, Codex and Gemini CLI and run the test prompts in `CONTRIBUTING.md`.
- [ ] Versions match in `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `plugin.json` and `gemini-extension.json`.
