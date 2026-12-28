<div align="center">

<img src=".claude-plugin/icon.png" alt="Prompt Genie icon" width="128" height="128">

# Prompt Genie

**A growing collection of prompt skills for coding agents and chat apps.**

[Agent Skills](https://agentskills.io) packaged as one plugin, built for development in **Claude Code** and **OpenAI Codex**. They also work in **Claude apps**, **Gemini CLI**, **Cursor** and any agent that supports skills, with drop-in versions for **ChatGPT** and **Gemini** web.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-2.2.0-green.svg)](CHANGELOG.md)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-8A2BE2.svg)](https://agentskills.io)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[Skills](#skills) • [Installation](#installation) • [Prompt Enhancer](#-prompt-enhancer) • [Prompt Reviewer](#-prompt-reviewer) • [Goal Writer](#-goal-writer) • [Project structure](#project-structure) • [Contributing](#contributing)

</div>

---

## Skills

| Skill | What it does | Invoke |
|---|---|---|
| ✨ [**Prompt Enhancer**](#-prompt-enhancer) | Turns rough prompts and brain dumps into great prompts. You review and refine them in a Run / Modify loop, and it runs the final version once you approve. | `enhance: …`, "improve my prompt", `/prompt-genie:prompt-enhancer` |
| 🔎 [**Prompt Reviewer**](#-prompt-reviewer) | Audits a prompt like a senior prompt engineer: a brutal critique, a weighted 0–10 score, prioritized issues, failure modes, an improved and an elite version. It never runs the prompt. | "review my prompt", "audit this prompt", `/prompt-genie:prompt-reviewer` |
| 🎯 [**Goal Writer**](#-goal-writer) | Turns rough notes into one ready-to-paste `/goal` command for Claude Code or Codex, with a checkable finish line, visible proof, guardrails and a stop limit. It never starts the goal. | `goal: …`, "make this a goal", `/prompt-genie:goal-writer` |

**Which one?** Use Prompt Enhancer when you want a better prompt *and* the result. Use Prompt Reviewer when you want to know what's wrong with a prompt, for example a system prompt in your app or your `CLAUDE.md`, before it ships. Use Goal Writer when the job takes many turns and you want the agent to keep going until it's provably done.

More skills are on the way. Install the plugin once and new skills arrive with each update.

## Installation

Install the plugin once to get every skill in it.

> [!TIP]
> **Install it globally (user-level).** Prompt skills are useful everywhere, not just in one repo. A global install makes them available in every project and every new session, with nothing to set up per repo. The commands below install globally unless noted. Use a project-level install only if you want to share the skills with a team through the repo.

### Claude Code (recommended)

Inside Claude Code 2.1.275 or later, install straight from this GitHub repo:

```
/plugin install prompt-genie --marketplace sohail-mohabbatali/prompt-genie
```

On older versions, add the repo first, then install:

```
/plugin marketplace add sohail-mohabbatali/prompt-genie
/plugin install prompt-genie@prompt-genie
```

Or from your terminal:

```bash
claude plugin marketplace add sohail-mohabbatali/prompt-genie
```

```bash
claude plugin install prompt-genie@prompt-genie --scope user
```

`user` is the default scope and makes the plugin available in every project. (`project` and `local` limit it to one repo.)

> [!NOTE]
> Claude Code and Codex install plugins from GitHub through a small `marketplace.json` index in the repo. That's why the commands mention a "marketplace": it is just this repository, named `prompt-genie`, not a separate store.

### OpenAI Codex

```bash
codex plugin marketplace add sohail-mohabbatali/prompt-genie
```

```bash
codex plugin add prompt-genie@prompt-genie
```

You can also install it from the Plugins directory in the Codex / ChatGPT desktop app after adding the repo.

> [!NOTE]
> **Codex CLI 0.176 or later** shows the model only each skill's name and location by default, not its description, so phrases like `enhance:`, `goal:` or "review my prompt" may not load the skill. The reliable way is to type `$` or run `/skills` and pick it. To make the phrases load skills more reliably, set `omit_skill_descriptions = false` under `[features]` in `~/.codex/config.toml` and restart Codex ([Codex docs](https://learn.chatgpt.com/docs/build-skills)).

Skills-only alternative (no plugin):

```bash
tmp=$(mktemp -d) && git clone --depth 1 https://github.com/sohail-mohabbatali/prompt-genie.git "$tmp" && mkdir -p ~/.agents/skills && cp -R "$tmp"/skills/* ~/.agents/skills/ && rm -rf "$tmp"
```

### Gemini CLI

```bash
gemini extensions install https://github.com/sohail-mohabbatali/prompt-genie
```

### Claude apps (claude.ai / desktop Chat)

Each skill is attached to the [latest release](https://github.com/sohail-mohabbatali/prompt-genie/releases/latest) as a `.skill` file: `prompt-enhancer.skill`, `prompt-reviewer.skill` and `goal-writer.skill`. Upload the ones you want. Download it and upload it in **Settings → Capabilities → Skills** (requires a plan or org that allows custom skills, with code execution turned on).

### Cursor

Copy the folders inside `skills/` into `~/.cursor/skills/` so they work in all projects (recommended), or into a project's `.cursor/skills/` folder for that project only. Cursor's skills docs (now published as Grok Build docs) say it also loads skills from `.agents/skills/`, `~/.agents/skills/` and `~/.claude/skills/`, so a [manual](#manual-install) Codex or Claude Code install is picked up too. A Claude Code *plugin* install is not, because plugins live elsewhere.

### Any agent (skills CLI)

The [`skills` CLI](https://github.com/vercel-labs/skills) installs into most agents that support Agent Skills:

```bash
npx skills add sohail-mohabbatali/prompt-genie -g
```

`-g` installs globally. Without it, the skills CLI installs into the current project only.

### Manual install

Copy the folders inside `skills/` into your agent's user-level skills directory (so they work in every project) and restart the agent:

| Agent | User-level skills directory |
|---|---|
| Claude Code | `~/.claude/skills/` |
| OpenAI Codex | `~/.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` |
| Cursor | `~/.cursor/skills/` (or `.cursor/skills/` per project) |

Skill locations can change between versions. If a skill doesn't show up, check your tool's skills documentation.

### ChatGPT, Gemini web, Copilot, Perplexity and other chat apps

These apps can't load skills, so each skill has paste-in versions in [`chat-versions/`](chat-versions/): see [Prompt Enhancer's](#chat-apps-and-agentsmd), [Prompt Reviewer's](#prompt-reviewer-in-chat-apps) and [Goal Writer's](#goal-writer-in-chat-apps).

### Updating

- **Claude Code:** marketplaces added from GitHub don't auto-update by default. From your terminal run `claude plugin marketplace update prompt-genie`, then `claude plugin update prompt-genie@prompt-genie` (or turn on auto-update for it in `/plugin`).
- **Codex:** `codex plugin marketplace upgrade prompt-genie`, then `codex plugin add prompt-genie@prompt-genie` to install the new version.
- **Gemini CLI:** `gemini extensions update prompt-genie`.
- **Manual / skills CLI installs:** copy the folders again, or run `npx skills update`.

### Upgrading from the old `prompt-enhancer` plugin (v1.x)

Version 2.0.0 renamed the plugin from `prompt-enhancer` to `prompt-genie`. Existing installs don't switch over automatically, so remove the old one and install the new one as shown above:

```bash
claude plugin uninstall prompt-enhancer@prompt-enhancer-marketplace && claude plugin marketplace remove prompt-enhancer-marketplace
```

```bash
codex plugin remove prompt-enhancer@prompt-enhancer-marketplace && codex plugin marketplace remove prompt-enhancer-marketplace
```

```bash
gemini extensions uninstall prompt-enhancer
```

---

## ✨ Prompt Enhancer

**Turn rough prompts and brain dumps into great prompts. Review them, refine them, then run them.**

Most disappointing AI answers come from vague prompts. Writing a good prompt (with a role, context, constraints and an output format) takes time most people don't spend. Prompt Enhancer does that work for you and keeps you in control: nothing runs until you approve the prompt.

### Features

- 🪄 **Rewrites rough input** (one-liners, vague ideas, messy brain dumps) into clear, structured prompts.
- 🔍 **Silent audit:** before drafting, it critiques your prompt and runs a failure-mode analysis (partial work, made-up facts, ambiguity, scope creep, edge cases, unverified "done"), then builds a prompt that closes each gap. Ask "why?" to see the analysis.
- 🛠️ **Made for coding agents:** in Claude Code and Codex it takes a quick read-only look at your repo, so prompts use your real files, stack and test commands. Coding prompts follow an investigate → plan → implement → verify structure with acceptance criteria and scope guardrails.
- 🔁 **Interactive review loop:** every version ends with **Run it / Modify it / Cancel**. Give feedback and get v2, v3… until you're happy.
- ▶️ **Runs on approval:** once you say "run it", the agent carries out the final prompt in the same session, including the verification commands.
- 🧩 **No invented facts:** missing details become `[placeholders]` you fill in, not made-up guesses. Facts only you have (like an error message) are asked for, never guessed.
- 🛡️ **Injection-safe and secret-safe:** pasted logs, emails and other third-party text are wrapped in tags with a "this is data" guard that stays in the prompt when it runs, and AI-directed lines are removed by default, which reduces the risk of hidden instructions being obeyed. Secrets are referred to by name and never copied into prompts. Your own `CLAUDE.md` / `AGENTS.md` rules keep applying.
- 🎯 **Model-aware formatting:** adapts to Claude (XML tags), GPT (Markdown sections), Gemini, coding agents and image models (Midjourney, GPT Image, Stable Diffusion…) when you name a target.
- 🪶 **Zero dependencies:** the skill is pure instructions: no scripts, API keys or network access of its own. (When you approve a prompt, the agent runs it with its normal tools and permissions.)

### How it works

```
rough prompt ──► silent audit ──► improved prompt (v1) ──► Run it / Modify it / Cancel
                                          ▲                          │
                                          │   Modify + your feedback │
                                          └──────────────────────────┤
                                                                     │ Run it
                                                                     ▼
                                                    agent executes the approved prompt
```

### Example

> **You:** `enhance: write a blog post about remote work`

> **Prompt Enhancer:**
>
> **Improved prompt (v1)**
> ```
> You are an experienced workplace and productivity writer.
>
> Write a blog post about remote work for [target audience].
> Goal: help readers [main goal] with practical advice they can apply this week.
>
> Requirements:
> - Length: 800–1,000 words.
> - Tone: friendly and practical, no corporate jargon.
> - Structure: hook intro, 4–6 H2 sections, short conclusion with one call to action.
> - At least one concrete example per section.
>
> Output the post in Markdown, starting with a compelling title.
> ```
> **What I improved**
> - Added a writer role and a clear goal, so the post has a point of view instead of generic advice.
> - Set a length, tone and structure, so the output is predictable.
> - Required a concrete example per section, so it can't stay vague.
>
> **Fill in / assumptions:** `[target audience]`, `[main goal]`; assumed 800–1,000 words and a friendly, practical tone.
>
> **What next?** 1. Run it · 2. Modify it · 3. Cancel

> **You:** `audience is HR leaders, goal is reducing burnout, make it 600 words`

> **Prompt Enhancer:** shows **Improved prompt (v2)** with those changes and asks again.

> **You:** `run it`

> **Prompt Enhancer:** writes the 600-word post exactly as v2 specifies.

### Usage

The skill activates only when you ask for prompt improvement; all other messages are answered normally.

| You type | What happens |
|---|---|
| `enhance: <rough prompt>` | Suggests an improved prompt and asks Run / Modify / Cancel |
| `improve my prompt: <prompt>` | Same |
| `improve my brain dump: <messy notes>` | Extracts your intent and builds a structured prompt |
| `enhance: fix the login bug where users get logged out randomly` | In Claude Code / Codex: checks your repo read-only, then drafts a prompt with real files, root-cause steps, a regression test and verify commands |
| `enhance for Claude: <prompt>` / `…for Midjourney: …` | Formats the prompt for that model |
| `why?` / `show the analysis` (during the loop) | Shows the hidden audit: weaknesses, scores and failure modes |
| `enhance: <prompt>, give me 3 options` | Shows variants A/B/C to choose from |
| `/prompt-genie:prompt-enhancer <prompt>` | Invokes it explicitly in Claude Code (plugin install). Plugin skills are always shown as `plugin:skill`. |
| `/prompt-enhancer <prompt>` | Invokes it explicitly in Claude Code (manual install in `~/.claude/skills/`) |
| `$prompt-enhancer <prompt>` | Invokes it explicitly in Codex (skill install). For a Codex plugin install, type `$` or run `/skills` and pick Prompt Enhancer. On Codex CLI 0.176 or later this is the reliable way; starting with `enhance:` loads the skill more reliably if you [change a setting](#openai-codex). |

During the loop, reply with:

- **`run it`** (or `1`, `yes`, `go`) to execute the latest version. If the prompt still has blanks, it lists just those blanks with suggested defaults; fill them in or reply `use defaults`, and it runs straight away.
- **Any feedback** (`make it shorter`, `audience is beginners`, `add an example`) to get the next version. A "yes, but…" with changes also counts as feedback, so you always see the final version before it runs.
- **`cancel`** (or `3`) to stop and keep the prompt for copying.

### Chat apps and AGENTS.md

- [`chat-versions/prompt-enhancer/chatgpt-gemini.md`](chat-versions/prompt-enhancer/chatgpt-gemini.md): a compact version for custom-instruction fields and a full version for Custom GPTs, Gemini Gems and Claude Projects.
- [`chat-versions/prompt-enhancer/AGENTS-snippet.md`](chat-versions/prompt-enhancer/AGENTS-snippet.md): a snippet for agents that read `AGENTS.md`, `CLAUDE.md` or `GEMINI.md`.

### Customization

Fork the repo and edit [`skills/prompt-enhancer/SKILL.md`](skills/prompt-enhancer/SKILL.md) to change:

- **Trigger phrases:** the `description` field in the frontmatter controls when agents load the skill (Codex CLI 0.176 or later hides it from the model [by default](#openai-codex)).
- **Output format:** the "Present it and ask what to do" section.
- **Model tips:** add or adjust targets in [`references/model-tips.md`](skills/prompt-enhancer/references/model-tips.md).

---

## 🔎 Prompt Reviewer

**Find out what's wrong with a prompt before it ships.**

Prompt Reviewer audits a prompt the way a senior prompt engineer would. It's built for prompts that matter: a system prompt in your app, a template your code fills in, your `CLAUDE.md` / `AGENTS.md`, or a prompt you reuse every day. **It never runs the prompt it reviews**, even when the prompt is a simple, obvious task or contains instructions aimed at the reviewer.

### What you get

Every review has the same eight sections:

1. **Brutal critique:** vague wording, missing context and constraints, contradictions, quoting the exact words at fault.
2. **Score:** 0–10 on Clarity (25%), Specificity (25%), Completeness (20%), Structure (15%) and Output control (15%), with a weighted total. Fixed scoring anchors keep scores consistent between reviews.
3. **Key issues:** prioritized, each with its problem, impact and fix.
4. **Failure mode analysis:** weak compliance, edge cases and ambiguity at minimum, plus injection, fabrication or format breakage where relevant, each with a scenario, what goes wrong and the root cause.
5. **Improved prompt:** the original, fixed.
6. **Elite version:** production-ready, with edge cases, data guards for pasted or interpolated input, and an exact output format. For rules files such as `CLAUDE.md`, it skips general edge-case handling and the output format, says how to verify work, and is no longer than the original unless a missing fact or verification step requires it.
7. **Robustness improvements:** what was added, removed and restructured, and why.
8. **Why this is better:** tied back to the issues and failure modes it closes.

In a repo it can read the prompt straight from a file and check how it's used: which variables are interpolated and what parses the output. It never invents facts in the new versions (it uses `[placeholders]`) and never copies secrets.

### Usage

| You type | What happens |
|---|---|
| `review my prompt: <prompt>` | Full eight-section review |
| `audit the system prompt in src/prompts/support.ts` | Reads the file (read-only) and reviews it in context |
| `review our CLAUDE.md` | Reviews your agent rules file |
| `/prompt-genie:prompt-reviewer <prompt>` | Invokes it explicitly in Claude Code (plugin install) |
| `$prompt-reviewer <prompt>` | Invokes it explicitly in Codex (skill install), or pick it from `$` / `/skills` |

After a review, say `enhance:` with the version you like to refine and run it with Prompt Enhancer, or ask it to apply a version to the file. It shows a diff and waits for your yes before writing.

### Prompt Reviewer in chat apps

[`chat-versions/prompt-reviewer/chatgpt-gemini.md`](chat-versions/prompt-reviewer/chatgpt-gemini.md) turns a Custom GPT, Gemini Gem or Claude Project into a dedicated prompt reviewer.

---

## 🎯 Goal Writer

**Turn rough notes into a `/goal` your agent can actually finish.**

`/goal` in Claude Code and Codex keeps the agent working, turn after turn, until a finish line is reached. A vague goal stops too early or never ends. In Claude Code, the model that decides whether it's met sees only the conversation, so proof that nobody printed doesn't count. Goal Writer writes goals with that in mind.

### What it does

- **Checks the fit:** if the job is too small, too open-ended or really a scheduled task, it says so and suggests something better.
- **Looks before asking:** a quick read-only look at your repo finds the real test and build commands.
- **Asks only when it matters:** at most three questions, once, each with a suggested answer. Often none.
- **Writes one command** with an end state, proof shown in the conversation, guardrails against faked success, a scope and a stop limit.
- **Leaves starting it to you:** you paste the command when you're ready.

### Example

> **You, in Claude Code:** `goal: get rid of moment.js, use date-fns, we use it all over the place`

> **Goal Writer:**
>
> **Goal (v1)**
> ```text
> /goal No file in src/ imports moment, moment is not listed in package.json, and date-fns replaces it with identical date output. Prove it at the end by showing in the conversation: searches for moment imports in src/ and for moment in package.json, both with zero matches, and the final summary lines of npm test, npm run typecheck and npm run build, all passing. Before replacing a format, parse or timezone call that no test covers, add a test that records its current output, and show that test passing before and after the change. Do not skip, delete or loosen existing tests, change displayed date formats, add dependencies other than date-fns, commit or push. While working, run only the affected tests; run the full suite once at the end. Or stop after 25 turns, or sooner if blocked, and report which files are done, which remain and why.
> ```
> **Finishes when:** moment is gone, and tests, typecheck and build all pass with their output shown.
>
> **Assumptions:** dates must look exactly the same to users; adds a test before changing any date call that no test covers; a limit of 25 turns; no commits, pushes or new dependencies.

### Usage

| You type | What happens |
|---|---|
| `goal: <rough notes>` | Writes a `/goal`, asking first only if the finish line, scope or a key fact is unclear |
| `turn this brain dump into a goal: <notes>` | Same |
| `fix this goal, it never ended: /goal …` | Names the cause and rewrites it |
| `/prompt-genie:goal-writer <notes>` | Invokes it explicitly in Claude Code (plugin install) |
| `$goal-writer <notes>` | Invokes it explicitly in Codex (skill install), or pick it from `$` / `/skills` |

Goals need Claude Code 2.1.139 or later (2.1.352 or later is best, because earlier versions could overrun or stop short of a turn limit) or Codex 0.128.0 or later.

In the Codex CLI, run `/goal` on its own first, and choose a model if it asks; if you close that picker, no goal is set and the text only runs as an ordinary prompt. If Persistent mode turns on (0.178 or later), send the text after `/goal` as a message, because the full line would be sent as an ordinary prompt. If it isn't available, paste the full line. In the ChatGPT desktop app or the Codex IDE extension, paste the full line.

### Goal Writer in chat apps

[`chat-versions/goal-writer/chatgpt-gemini.md`](chat-versions/goal-writer/chatgpt-gemini.md) lets a Custom GPT, Gemini Gem or Claude Project write goals that you paste into your coding agent.

---

## Project structure

```
prompt-genie/
├── skills/                          # One folder per skill
│   ├── prompt-enhancer/
│   │   ├── SKILL.md                 # Workflow, loop and output format
│   │   └── references/
│   │       ├── coding-agents.md     # Coding-task structure, failure modes, Claude Code / Codex tips
│   │       └── model-tips.md        # Per-model formatting tips, loaded on demand
│   ├── prompt-reviewer/
│   │   ├── SKILL.md                 # The eight-section review and its rules
│   │   └── references/
│   │       └── review-checklist.md  # Scoring anchors and failure modes by prompt type
│   └── goal-writer/
│       ├── SKILL.md                 # Fit check, questions, goal structure and output format
│       └── references/
│           └── goal-mechanics.md    # How Claude Code and Codex judge goals, finish lines by task type
├── chat-versions/                   # Paste-in versions, one folder per skill
│   ├── prompt-enhancer/
│   │   ├── chatgpt-gemini.md        # For chat apps
│   │   └── AGENTS-snippet.md        # For AGENTS.md / CLAUDE.md / GEMINI.md
│   ├── prompt-reviewer/
│   │   └── chatgpt-gemini.md        # For a dedicated Custom GPT, Gem or Claude Project
│   └── goal-writer/
│       └── chatgpt-gemini.md        # For a dedicated Custom GPT, Gem or Claude Project
├── .claude-plugin/
│   ├── plugin.json                  # Claude Code plugin manifest
│   └── marketplace.json             # Makes this repo installable in Claude Code
├── .agents/plugins/marketplace.json # Makes this repo installable in Codex
├── plugin.json                      # Portable Agent Plugins / Codex manifest
├── gemini-extension.json            # Gemini CLI extension manifest
├── CHANGELOG.md
├── CONTRIBUTING.md
├── PUBLISHING.md                    # Release and listing checklist
└── LICENSE
```

Every folder in `skills/` is picked up automatically by Claude Code, Codex and Gemini CLI. Keep each skill's frontmatter to `name` and `description` only, so it stays portable across agents.

## Contributing

Contributions are welcome: new skill ideas, model tips, better examples, translations or bug reports where a skill misbehaves. See [CONTRIBUTING.md](CONTRIBUTING.md), which also explains how to add a new skill.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE) © Sohail Mohabbat Ali

## Author

**Sohail Mohabbat Ali** · GitHub [@sohail-mohabbatali](https://github.com/sohail-mohabbatali)

If this saves you time, consider giving the repo a ⭐.
