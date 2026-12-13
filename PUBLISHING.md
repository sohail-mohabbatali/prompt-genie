# Publishing checklist

How to release Prompt Genie and where to list it. The GitHub repository is the single source: every channel below installs from it.

## 1. Repository setup (once)

The repository must be **public**. Set its About section:
- Description: "Prompt skills for coding agents and chat. First skill: Prompt Enhancer, which turns rough prompts into great ones: review, refine, then run. For Claude Code, Codex, Gemini CLI and Cursor."
- Topics: `agent-skills`, `claude-code-plugin`, `codex-plugin`, `gemini-cli-extension`, `prompt-engineering`, `skills`.

## 2. Release a new version

1. Bump `version` in `.claude-plugin/plugin.json`, `plugin.json` and `gemini-extension.json`, and update the version badge in `README.md`. Claude Code only delivers updates to installed users when this version changes.
2. In `CHANGELOG.md`, move the **Unreleased** entries under a new `## [x.y.z] - YYYY-MM-DD` heading and update the compare links at the bottom.
3. Commit, tag and push (replace `x.y.z`):
   ```bash
   git add -A && git commit -m "chore: release vx.y.z" && git tag vx.y.z && git push origin main vx.y.z
   ```
4. Build one `.skill` bundle per skill from the tag, not your working tree, so each contains exactly what was released:
   ```bash
   mkdir -p dist && for d in skills/*/; do n=$(basename "$d"); git archive --format=zip --prefix="$n/" -o "dist/$n.skill" "vx.y.z:skills/$n"; done
   ```
5. Extract that version's notes and create the GitHub release with the notes and every `.skill` file attached:
   ```bash
   awk '/^## \[x.y.z\]/{f=1;next} /^## \[|^\[Unreleased\]:/{if(f)exit} f' CHANGELOG.md > dist/release-notes.md
   ```
   ```bash
   gh release create vx.y.z dist/*.skill dist/release-notes.md --repo sohail-mohabbatali/prompt-genie --title "vx.y.z" --notes-file dist/release-notes.md
   ```
   Or create the release on GitHub's web UI, paste the notes and attach the files.

   **Always attach at least two files.** `gemini extensions install <repo URL>` installs from the latest release. If that release has exactly one attached file, Gemini CLI tries to unpack it as the extension, fails on `.skill`, and only installs after the user agrees to a git-clone fallback. With two or more files it uses the release's source archive, which has `gemini-extension.json` at its root and installs cleanly. Gemini users get updates only when a new release is published, not from commits to `main`.

## 3. Channels

| Channel | What to do | Reach |
|---|---|---|
| **GitHub (this repo)** | Nothing extra: `.claude-plugin/marketplace.json` makes the repo installable with `/plugin install prompt-genie --marketplace sohail-mohabbatali/prompt-genie`. | Claude Code users |
| **Anthropic's Claude plugin directory** | Submit at [claude.ai/directory/manage](https://claude.ai/directory/manage) → **Submit new** → **Plugin bundle**, with source `sohail-mohabbatali/prompt-genie` and branch `main` (needs a paid Claude plan and your GitHub account connected on claude.ai). Not by pull request: the official repo doesn't monitor PRs. Automated checks and a security scan run on every version, and a person reviews the first listing. After it's listed, pushes to `main` are picked up, but only when the `version` changes. The plugin name can't change after publishing. | Largest Claude audience |
| **Gemini CLI extension gallery** | Automatic: a public repo with the `gemini-cli-extension` topic and `gemini-extension.json` at the root is indexed daily. | Gemini CLI users |
| **Codex plugins** | `.agents/plugins/marketplace.json` lets users run `codex plugin marketplace add sohail-mohabbatali/prompt-genie` and `codex plugin add prompt-genie@prompt-genie`. For the official OpenAI directory, follow OpenAI's plugin submission guide. | Codex / ChatGPT desktop users |
| **skills.sh** | Discovered through installs of `npx skills add sohail-mohabbatali/prompt-genie -g`; share that command. | Cross-agent |
| **Community lists** | Open PRs to "awesome" lists for Claude Code plugins, Agent Skills, Codex and Cursor skills. | Discovery |
| **Custom GPT / Gemini Gem** | Optional: publish a public Custom GPT or Gem using `chat-versions/prompt-enhancer/chatgpt-gemini.md`. | Non-developer users |
