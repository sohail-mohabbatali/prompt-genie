# Model-specific prompt tips

Use the section for the model or tool the user named. These are conventions that tend to help, not hard rules: a clear, specific prompt works well everywhere.

## Claude (Anthropic)
- Wrap material and sections in XML-style tags: `<context>`, `<document>`, `<instructions>`, `<example>`, `<output_format>`. Claude follows tagged structure very reliably.
- Put long documents or data *before* the instructions and the question at the end.
- Explain the purpose behind instructions; Claude generalizes well from reasons.
- To get structured output, describe the format or give an example inside `<example>` tags.

## ChatGPT / GPT models (OpenAI)
- Use Markdown headings (`# Role`, `# Task`, `# Constraints`, `# Output format`) and bullet lists.
- Separate pasted material with XML-style tags (`<log>…</log>`) or triple quotes `"""`. Avoid triple backticks as delimiters, since the whole prompt is shown in a code block.
- For JSON output, give the exact schema and say "return only valid JSON".
- For reasoning models, state the goal and the constraints clearly and skip "think step by step" instructions; they reason internally.

## Gemini (Google)
- Markdown sections or simple labelled blocks (`Context:`, `Task:`, `Format:`) work well.
- Be explicit about the length and format; give one short example when the style matters.
- For multimodal input, refer to each attached image or file explicitly ("In the first image…").

## Open-source / local models (Llama, Mistral, Qwen, etc.)
- Keep prompts shorter and more direct; put the most important instruction first and repeat it briefly at the end.
- Give an explicit example of the output format; smaller models copy examples closely.

## Coding agents (Claude Code, Codex, Cursor, Gemini CLI, Copilot)
See `coding-agents.md` for the full structure and the Claude Code and Codex specifics.

## Image models (Midjourney, DALL·E / GPT image, Stable Diffusion, Imagen, Flux)
- Lead with the subject, then style, medium, composition, lighting, color palette, mood and camera/lens details.
- Use concrete visual descriptors instead of abstract instructions.
- Midjourney: comma-separated descriptors plus parameters such as `--ar 16:9`.
- Stable Diffusion: also suggest a negative prompt (things to exclude).
- DALL·E / GPT image and Imagen: natural full sentences work best.
- **Text in the image:** if the image should show words (a logo name, a sign, a poster title), put the exact words in quotes and never exclude `text`, `letters`, `words`, `lettering` or `typography` in `--no` or a negative prompt, because that cancels the requested text. Exclude unwanted marks precisely instead, e.g. `--no watermark, signature, additional words`. If text isn't wanted at all, then `--no text` is right.
- Image models spell long text poorly. Keep requested text short, and mention that the user can add lettering afterwards in a design tool if it comes out wrong.
