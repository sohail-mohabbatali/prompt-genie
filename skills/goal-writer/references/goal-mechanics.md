# How goals are judged, and finish lines that work

Read this before writing a goal.

## Contents
1. Claude Code and Codex compared
2. What this means for the wording
3. Finish lines by type of work
4. Choosing a stop limit
5. Weak goals and their fixes
6. Fixing a goal that misbehaved

Product details were checked on 2026-12-22 against the [Claude Code goal docs](https://code.claude.com/docs/en/goal), the [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) and OpenAI's [Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex.md). Codex's goal commands, length limit, Persistent mode and "Replace goal?" prompt were checked on 2026-12-23 against OpenAI's [developer commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli) and [long-running work](https://learn.chatgpt.com/docs/long-running-work) pages, the [Codex CLI 0.178.0 release notes](https://github.com/openai/codex/releases/tag/rust-v0.178.0), the [pull request behind them](https://github.com/openai/codex/pull/67314) and the [Codex source](https://github.com/openai/codex/blob/main/codex-rs/tui/src/app/thread_goal_actions.rs). The CLI section of the long-running work page still describes only Goal mode; the release notes are newer. These details change often. If the user's version behaves differently, trust what they see.

---

## 1. Claude Code and Codex compared

The Codex column describes Goal mode. Where Persistent mode is available, starting and stopping differ: see "More on Codex" below.

| | Claude Code | Codex |
|---|---|---|
| Who decides it's met | A separate small model, after each turn | Codex itself, in the same thread |
| What the judge can use | Only the goal text and the conversation. It can't open files or run commands | Files, tests, logs and command output |
| Set | `/goal <condition>`, which starts work at once | `/goal <objective>` when Persistent mode isn't available; `/goal edit` revises it |
| Status / clear | `/goal` / `/goal clear` | `/goal` / `/goal clear` |
| Pause and resume | No pause command; an active goal returns when the session is resumed | `/goal pause`, `/goal resume` |
| Length limit | 4,000 characters; 8,000 from version 2.1.354 | 4,000 characters; put longer details in a file and point the goal at it |
| Stop limit | Written in the goal, e.g. "or stop after 20 turns" | A budget can end it; also write a time limit or a clear stop condition in the goal |
| Needs | 2.1.139 or later, a trusted workspace, hooks not disabled | 0.128.0 or later; if `/goal` is missing, `codex features enable goals` |

More on Claude Code:
- One goal per session; a new one replaces the old one.
- A goal doesn't change permissions. For unattended work, start it in auto mode, or it will wait at the first permission prompt.
- The judge can also end a goal as impossible.
- Before 2.1.352, a goal could run past its turn limit or stop short of it. If the user relies on the limit, suggest updating.
- It can run non-interactively: `claude -p "/goal …" --permission-mode auto`. Mind the shell quoting: backticks and `$` inside double quotes are interpreted by the shell.

More on Codex:
- **Persistent mode:** on models that support it, `/goal` turns it on in the ChatGPT desktop app and in Codex CLI 0.178 or later, and there is usually no separate goal to manage. Codex can continue within one turn, so a turn limit may not apply. Always give a goal for Codex a time limit or a clear stop condition as well.
- **Starting in the desktop app or IDE extension:** type `/goal` followed by the text, with or without Persistent mode.
- **Starting in the CLI:** run `/goal` on its own first, and choose a model if it asks. The picker opens when the current model lacks Persistent mode but another one has it; if the user closes it, no goal is set and `/goal <text>` only runs as an ordinary prompt. If Persistent mode turns on, send the goal text as a message, without `/goal`; `/goal <text>` on one line is sent as an ordinary prompt there. If Persistent mode isn't available, paste `/goal <text>` on one line. Starting this way covers both cases, so the user doesn't have to know which one they have.
- **Replacing a goal:** when Persistent mode isn't available and another goal is unfinished, the Codex terminal asks "Replace goal?" before the new one takes its place.

## 2. What this means for the wording

Write for the stricter judge, the one that sees only the conversation. The same finish line then works in both agents; a goal for Codex also needs the extra limit in section 4.

- **Ask for output, not claims.** "Show the final summary line of `npm test`" can be judged. "Make sure tests pass" invites "all tests pass" with nothing behind it.
- **Ask for the proof at the end, after the last edit.** An earlier passing run may be stale.
- **Keep the finish line in the goal text.** "Meet the criteria in SPEC.md" can't be judged by a model that can't open SPEC.md. Either list the criteria in the goal, or require the agent to show each one with its evidence.
- **Keep success and stopping apart.** Put the limit last, as "or stop after N turns" (for Codex, "or stop after N turns or H hours"), with a report of what remains. Stopping at the limit is not success, and the report should say so.
- **Make a blocked state visible:** what was tried, the evidence, and what is needed to continue.

## 3. Finish lines by type of work

| Work | Finish line | Proof to show | Shortcut to rule out |
|---|---|---|---|
| Bug fix | The reported case behaves correctly | A new test failing before the fix and passing after, then the suite summary | Catching and hiding the error |
| Feature | Named behaviors work, including named edge cases | One test per behavior, then the suite summary | Stubs, happy path only |
| Migration | Zero uses of the old thing | A search with zero matches, then build and tests | Aliases or wrappers that keep the old thing |
| Refactor | A structural target is met (size, no cycles, one module per concern) | The measurement, then existing tests passing unchanged | Changing tests to fit |
| Flaky tests | N passing runs in a row | A pass/fail line per run | Retries, longer timeouts, skips |
| Performance | A metric reaches a number in a named benchmark | Baseline and final numbers from the same command, then tests | Editing the benchmark, dropping work |
| Coverage | A named scope reaches a percentage | The coverage line for that scope | Tests without assertions, new exclusions |
| Backlog | Every item in a fixed list is handled | A table with one row and one result per item | Marking items done without evidence |
| Docs | Named topics exist and match the code | Docs build output, plus each command run and its result | Commands that were never run |
| Research or analysis | Named questions answered in a named file | Each question with its answer and source | Unsourced claims |
| Design or writing | Every yes/no criterion passes a fresh review | The reviewer's verdict per criterion, two rounds at most | Self-approval |

For performance work with no target, make "measure a baseline first" part of the goal and express the target relative to it. For a backlog, fix the list at the start, so new items don't keep the goal open forever.

## 4. Choosing a stop limit

These are starting points, not product limits. List the one you chose as an assumption.

| Size | Turns |
|---|---|
| A contained fix or a few files | 10 |
| A feature, or a migration in one area | 20–25 |
| A large migration or a long backlog | 40, or split it into goals with a review between them |

If the user cares about time, add a time limit as well. For Codex, always add a time limit ("or 3 hours of work") or a clear stop condition ("or once the same check has failed three times"), because a turn limit may not apply in Persistent mode (section 1). If they want to spend little, lower the limit and narrow the scope instead of loosening the proof.

## 5. Weak goals and their fixes

| Weak | What happens | Better |
|---|---|---|
| Improve test coverage | No number, so it stops anywhere | Line coverage of `src/billing` is at least 85%, shown by the coverage summary |
| All tests pass (they already do) | Met at once, with no work done | The new export endpoint returns CSV for the three named cases, each with a passing test |
| Refactor the auth code until it's clean | "Clean" is a matter of taste | No file in `src/auth` is over 300 lines, and its existing tests pass unmodified |
| Work on the migration for a while | Describes activity, so nothing can be met | Zero imports of the old client in `src/`, shown by a search |
| Deploy it and make sure users are happy | Depends on people | The release build passes and the changelog entry is written; stop before deploying |

## 6. Fixing a goal that misbehaved

- **Never ends:** the proof isn't shown in the conversation, the check can't pass for another reason (an unrelated failing test), or there is no limit.
- **Ends too early:** it was already true, the agent claimed success without output, or the wording allows a shortcut.
- **Drifts:** scope isn't stated, or steps are listed without an end state.
- **Stalls:** it's waiting for a permission, for a person, or on a background process that never exits.
