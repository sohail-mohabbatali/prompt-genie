# Review checklist

Scoring anchors and failure-mode catalogs for consistent reviews.

## Scoring anchors

Score each dimension against these anchors. When a prompt falls between two, pick the lower one unless it clearly meets the higher.

| Score | Clarity | Specificity | Completeness | Structure | Output control |
|---|---|---|---|---|---|
| **0–2** | Intent is unclear or contradictory | Generic words only; no audience, scope or numbers | Key inputs or context missing; no material delimited | One run-on block, or instructions mixed with data | No format at all; output shape is a guess |
| **3–4** | Intent guessable, but key terms are vague ("good", "clean") | One or two specifics, most choices left open | Main context there; edge cases and missing-info handling absent | Some ordering, no sections; steps implied | Rough format hint ("a list"), no length or fields |
| **5–6** | Intent clear; a few vague terms remain | Audience and scope set; some decisions still left to the model | Context and constraints present; edge cases partly covered | Sections or numbered steps, minor mixing | Format and length set, but not every field or case |
| **7–8** | Clear and unambiguous to a careful reader | Nearly every decision made explicitly | Edge cases and "if missing, say so" covered | Clean sections; data delimited from instructions | Exact structure, length and fields; parseable when needed |
| **9–10** | Two different models would read it the same way | Nothing important left to guess | Handles hostile, empty and huge input; verification defined | Optimal order; nothing redundant | Fully specified; example or schema where useful |

Weights: Clarity 25%, Specificity 25%, Completeness 20%, Structure 15%, Output control 15%. Weighted total = Σ(score × weight), rounded to one decimal.

For rules files (`CLAUDE.md`, `AGENTS.md`), the Output control anchors above don't fit, because the file has no output of its own. Score that dimension on whether the file says how to verify work: 0–2 if it says nothing, 9–10 if it gives the exact commands and the result that counts. Don't lower Completeness for edge-case handling that the file's rules don't need.

## Failure modes by prompt type

### General task prompts (chat apps)
- **Weak compliance:** "a few ideas" yields two thin ideas; no minimum quality bar.
- **Ambiguity:** no length, audience or format, so every run differs.
- **Fabrication:** asks for facts, numbers, quotes or sources without saying to use only given material.
- **Scope creep:** "improve this" rewrites everything instead of the asked part.

### Prompts for coding agents (Claude Code, Codex, CLAUDE.md, AGENTS.md)
- **Guessing at code:** no instruction to read files first, so the agent invents APIs or paths.
- **Wrong place:** no files or areas named, so the change lands in the wrong module.
- **Scope creep:** no "change only what's needed" or "don't refactor unrelated code".
- **Partial work:** no acceptance criteria, so the easy half gets done.
- **Unverified done:** no test, lint or build command, so success is claimed without proof.
- **Unsafe actions:** nothing about commits, pushes, deleting files, migrations or secrets.
- **Rules files** (`CLAUDE.md` / `AGENTS.md`): stale or wrong commands, vague rules ("write clean code"), task-specific instructions that don't belong in durable rules, and length that buries the important rules.

### Prompts inside applications (system prompts, templates, API calls)
- **Prompt injection through interpolated input:** `{{user_input}}` or retrieved documents aren't delimited, so user text can override instructions.
- **Format breakage:** the app parses JSON or a fixed shape, but the prompt doesn't pin the schema, forbid extra prose, or say what to return on failure.
- **Empty or missing variables:** what happens when `{context}` is empty? The model often invents content.
- **Huge inputs:** long documents push instructions out of focus; no guidance on what to prioritize.
- **Off-topic and abuse requests:** a system prompt with no stance on out-of-scope or harmful requests.
- **Persona drift:** long conversations erode tone or rules that were stated only once.
- **Secrets in prompts:** keys, internal URLs or credentials embedded in the prompt text.

## Elite-version checklist

Before showing the elite version, confirm it has:
- A clear purpose statement ("why"), so the model makes good judgment calls.
- Explicit handling of missing, empty or unexpected input ("if X is missing, say so; don't guess").
- Untrusted material delimited with tags and a data guard line.
- An exact output format (and a schema or example if the output is parsed).
- No contradictions, and no phrases that leave decisions to the model ("as appropriate", "sensible defaults").
- No invented facts; placeholders for anything the original didn't give.

For rules files, skip the purpose statement, general edge-case handling and output format, and add input handling or a data guard only if the file's rules deal with such input. Confirm instead that the file says how to verify work and holds only what an agent can't learn from the repo (if you can't see the repo, keep the rule and list it as a possible cut). Then compare its length with the original's: it must be no longer unless a missing fact or verification step requires it, so cut until it fits, without weakening an existing rule to make room. New policy is listed as a question, not added as a rule.
