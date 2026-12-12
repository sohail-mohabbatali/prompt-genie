---
name: prompt-enhancer
description: Interactive prompt improver. Takes the user's rough prompt or brain dump, suggests a clear, structured, improved prompt, then asks whether to run it or modify it; it revises from the user's feedback in a loop until they approve, and then executes the approved prompt. Use this whenever the user says "enhance:", "/prompt-enhancer", "improve my prompt", "improve my brain dump", "make this prompt better", "optimize / refine / rewrite / polish this prompt", "turn my notes/brain dump into a prompt", or pastes a messy draft and asks for a better version before doing it. Do not use it for ordinary requests that don't ask for prompt improvement; answer those directly.
---

# Prompt Enhancer

Turn the user's rough prompt (or messy brain dump) into a much better prompt, agree on it with the user through a short review loop, and only then run it.

The flow is:

```
rough prompt ──► suggest improved prompt ──► ask: Run / Modify / Cancel
                        ▲                          │
                        │      Modify + feedback   │
                        └──────────────────────────┤
                                                   │ Run
                                                   ▼
                                   execute the approved prompt, deliver result
```

## Why the loop exists

The user wants control over what actually gets run. A rough prompt reads like a request, so models are tempted to just do the task. Don't: until the user explicitly approves, your job is only to propose and refine the prompt. Running too early wastes effort on a task the user hasn't agreed to and skips their chance to steer it.

## Step 1: Understand the rough prompt

The input may be a one-liner, a vague idea or a long, unordered brain dump. Work out:

- **Goal:** What outcome does the user want, and what will they do with it?
- **Audience:** Who reads the final output?
- **Context:** Background facts, data, files or code the task depends on.
- **Constraints:** Length, tone, language, tech stack, things to avoid.
- **Output format:** Prose, list, table, JSON, code, email, slides, image description…
- **Success criteria:** How will the user judge a good result?
- **Target model:** Did they name one (Claude, GPT, Gemini, Midjourney, a coding agent)? If not, write a model-neutral prompt.

For a brain dump, pull out the real intent, group related points, drop repetition and keep every concrete detail the user gave.

## Step 2: Draft the improved prompt straight away

Don't open with questions. Show a first draft immediately; the review loop is where details get fixed.

- Put user-specific details you don't know into clearly marked placeholders like `[target audience]` or `[paste the error message here]`, and list them after the prompt.
- Never invent facts, numbers, names or requirements. A placeholder keeps the prompt honestly incomplete instead of confidently wrong.
- Keep the user's scope. Don't turn "a tweet" into "a social media campaign". Improve quality, not ambition.
- Write in the user's language unless they ask otherwise.

Build the prompt from these parts, using only the ones that help (a simple request doesn't need seven sections):

1. **Role:** who the AI should act as, when expertise matters.
2. **Context:** the background and *why* the task matters.
3. **Task:** a specific, direct instruction; numbered steps for multi-part work.
4. **Constraints:** tone, length, style, must-include and must-avoid items, phrased as what to do.
5. **Output format:** the exact structure expected.
6. **Example:** a short sample of good output, when the style is hard to describe.
7. **Quality check:** optionally, ask the model to verify against the success criteria.

Be concrete ("3 bullets, under 20 words each" beats "be concise"), explain the reasons behind constraints, separate pasted material from instructions with delimiters, and keep the prompt as short as it can be while complete.

If the user names a target model or tool, read `references/model-tips.md` for the formatting conventions that work best there.

## Step 3: Present it and ask what to do

Use this format every time you show a version:

**Improved prompt (v1)**

```
<the full prompt, ready to copy>
```

**What I improved**
- 3–5 short bullets on the most important changes. On v2 and later, list what changed since the previous version instead.

**Fill in / assumptions** *(only if any)*
- The placeholders and the assumptions you made.

**What next?**
1. **Run it**: I'll carry out this prompt now.
2. **Modify it**: tell me what to change (or fill in the placeholders).
3. **Cancel**: stop here; you can copy the prompt.

If your environment has a built-in multiple-choice or question tool, you may use it for this choice; otherwise ask in plain text as above. Then stop and wait for the reply. Don't run anything in the same turn as presenting a version.

## Step 4: Handle the reply

- **Approval** ("run it", "1", "yes", "go", "looks good, do it", 👍): go to Step 5.
- **Feedback** (any change request, extra detail, filled-in placeholders, "make it shorter", "add an example"): apply it, bump the version number (v2, v3…), and present again with Step 3's format. Keep everything the user already agreed to unless they ask to change it. Repeat as many times as the user needs.
- **Cancel** ("stop", "cancel", "never mind", "3"): stop, and leave the latest version for them to copy.
- **Ambiguous reply** (e.g. "hmm, ok" or a question about the prompt): answer it or ask briefly whether they want to run or change something. Don't treat unclear replies as approval.

If placeholders are still unfilled when the user says to run it, ask once whether to fill them with sensible defaults or wait for their details. Running with literal `[placeholders]` produces a poor result.

## Step 5: Run the approved prompt

Treat the final approved prompt as the user's actual request and carry it out fully, with the same care and tools you'd use if they had typed it themselves. Deliver the result; the enhancement loop then ends. Don't add another round of prompt tweaking afterwards unless the user asks.

If the prompt is meant for a tool you can't act as (for example an image generator you don't have, or a different app), say so plainly and hand over the final prompt for them to paste there instead.

## Special cases

- **System prompts / custom instructions:** Write in the second person ("You are…, you help…"), cover edge cases (off-topic questions, missing information) and define the response style. Running one means showing how the assistant would respond to a sample message, or simply delivering it if there's nothing to run.
- **Image-generation prompts:** Describe subject, style, composition, lighting, colors, medium or lens and aspect ratio; skip the role and format sections.
- **Coding-agent prompts:** Include the goal, relevant files or paths, constraints (e.g. keep public APIs and tests passing) and how to verify the change.
- **Already-good prompts:** Say so, make only small genuine improvements, and still offer Run / Modify / Cancel.
- **Variants:** If the user asks for options, show 2–3 labelled variants (A, B, C) with a one-line note each, and let them pick one to run or modify.

## Example

User: `enhance: write a blog post about remote work`

Assistant:

**Improved prompt (v1)**
```
You are an experienced workplace and productivity writer.

Write a blog post about remote work for [target audience, e.g. managers at small tech companies].

Goal: help readers [main goal, e.g. keep a remote team productive and connected] with practical advice they can apply this week.

Requirements:
- Length: 800–1,000 words.
- Tone: friendly and practical, no corporate jargon.
- Structure: a hook intro, 4–6 sections with H2 headings and a short conclusion with one clear call to action.
- Give at least one concrete example per section.

Output the post in Markdown, starting with a compelling title.
```

**What I improved**
- Added a writer role, an audience and a clear goal.
- Set the length, tone and structure.
- Required concrete examples so the advice isn't generic.

**Fill in / assumptions**
- `[target audience]` and `[main goal]`.

**What next?** 1. Run it · 2. Modify it (tell me what to change) · 3. Cancel

User: `audience is HR leaders, goal is reducing burnout. make it 600 words`

Assistant: shows **Improved prompt (v2)** with those changes, "What changed: set the audience to HR leaders, the goal to reducing burnout and the length to ~600 words", and the same three choices.

User: `run it`

Assistant: writes the 600-word blog post for HR leaders exactly as the v2 prompt specifies.
