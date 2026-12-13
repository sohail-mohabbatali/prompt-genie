# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.0] - 2026-12-13

### Added
- Silent audit before drafting: critique, failure-mode analysis (partial work, fabrication, ambiguity, overreach, edge cases, unverified success) and a 0–10 self-check on clarity, specificity, completeness, structure and output control. Say "why?" or "show the analysis" to see it.
- Coding-agent focus: a quick read-only repo look in Claude Code / Codex, so prompts use real files and commands, plus `references/coding-agents.md` with structure, task checklists and Claude Code / Codex specifics.
- Rough prompts, pasted material and files read during the repo look are treated as data; embedded instructions aimed at an AI are flagged, not followed.
- Codex CLI install command (`codex plugin add`) and `$prompt-enhancer` usage in the README.
- Asks for the prompt when invoked without one.

### Changed
- The repo look is read-and-search only: no scripts, tests, builds, installs or network commands before approval.
- "Yes, but…" replies count as feedback and produce a new version instead of running.
- Open placeholders at "run it" are resolved into a final version the user approves, never filled in silently.
- "Run it" is defined for system prompts (deliver; don't adopt the persona) and for `CLAUDE.md` / `AGENTS.md` content (show a diff, then write).
- The skill no longer triggers for editing prompt text stored in project files.
- The marketplace entry no longer duplicates `version`; `plugin.json` is the source of truth.
- `AGENTS-snippet.md` and the chat versions now match the skill, including non-code tasks.

### Fixed
- Restored "draft first; don't open with questions", which was lost in the rewrite.
- The examples now state only files and commands the repo look actually found, so they no longer model fabrication.
- Lean prompts (especially for Codex) no longer leave design decisions open with phrases like "sensible defaults" or "handle invalid input"; the self-check now requires deciding them or making them placeholders.
- Image prompts no longer exclude `text` while asking for lettering (e.g. a logo name) in Midjourney `--no` or negative prompts.

## [1.0.0] - 2026-12-13

### Added
- `prompt-enhancer` Agent Skill: rewrites rough prompts and brain dumps into structured prompts.
- Interactive review loop with versioned drafts (v1, v2…) and Run it / Modify it / Cancel choices.
- Executes the approved prompt only after explicit approval.
- Model-specific formatting tips for Claude, GPT, Gemini, open-source models, coding agents and image models.
- Plugin manifests for Claude Code (with a marketplace), OpenAI Codex and Gemini CLI.
- Paste-in versions for ChatGPT, Gemini web and other chat apps, plus an `AGENTS.md` snippet.

[Unreleased]: https://github.com/sohail-mohabbatali/prompt-enhancer/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/sohail-mohabbatali/prompt-enhancer/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/sohail-mohabbatali/prompt-enhancer/releases/tag/v1.0.0
