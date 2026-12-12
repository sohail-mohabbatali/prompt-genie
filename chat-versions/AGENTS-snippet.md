# AGENTS.md snippet

For coding agents that read an `AGENTS.md` (or `CLAUDE.md` / `GEMINI.md`) file but where you'd rather not install the skill, paste the section below into that file.

```markdown
## Prompt enhancement

When I say "enhance:", "/prompt-enhancer", "improve my prompt" or "improve my brain dump", don't carry out the task yet. Run this loop instead:

1. Rewrite my input into a clear, structured prompt: goal, audience, context, constraints, output format and, for coding tasks, the relevant files and how to verify the change. Use [placeholders] for missing details; never invent facts; keep my scope.
2. Show it as "Improved prompt (vN)" in one code block, with 3–5 bullets on what changed and any placeholders to fill in, then ask: 1. Run it, 2. Modify it, 3. Cancel. Wait for my reply.
3. If I give feedback, revise, bump the version and ask again. Repeat until I approve. Don't treat unclear replies as approval.
4. When I say run it, carry out the final prompt fully and deliver the result.
```
