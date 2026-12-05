# Instruction files are not trusted to bind agents, so users move rules into checks or keep the files in sync by hand

Rules in AGENTS.md, CLAUDE.md or similar files are ignored, drift between tools, or even backfire, so users compile them into hooks, lint, tests or after-the-fact checks, or link one file to another. (Statement widened on 3 Dec 2026; the slug is unchanged.)

## Signals

From `signals/2026/12/01.md`:

- [workaround] A Reddit user running Claude Code and Cursor in long loops says rules in CLAUDE.md or .cursorrules are probabilistic, so they built a free tool that compiles policies into hooks enforced outside the model. source: https://www.reddit.com/r/cursor/comments/1y9bbdu/i_built_an_opensource_cli_mit_that_compiles_yaml/ (opened by Weaver, 1 Dec 2026)
- [workaround] A Reddit user tired of adding instructions after each repeated mistake built an open-source project, still in development, that turns rules in AGENTS.md or CLAUDE.md into executable checks. source: https://www.reddit.com/r/ChatGPTCoding/comments/1y93ae7/built_a_project_to_check_whether_coding_agents/ (opened by Weaver, 1 Dec 2026)

Related, not counted here: a 30 Nov X workaround that puts a short "always query" rule at the top of AGENTS.md to steer tool choice (https://x.com/i/status/2127273646872031416). That is prompt steering, not an external enforcement layer, so it stays an anecdote rather than being folded in to inflate this note.

From `signals/2026/12/02.md`:

- [workaround] An X user keeps the same rules in CLAUDE.md and AGENTS.md for two tools and uses a symlink to stop them drifting. source: https://x.com/i/status/2127754139426013372 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] An X user fixed a rule in one tool and saw another agent ignore it because the file had not been copied; they want one agents.md as the source of truth. source: https://x.com/i/status/2127874217236729873 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [workaround] An X user puts hard rules in lint and tests and keeps agents.md for the reasons, because a failing check is harder for an agent to ignore. source: https://x.com/i/status/2127823705946657190 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] A GitHub issue says an agent told by CLAUDE.md to build from the design did not open the linked design and proposed a fix that contradicted it. source: https://github.com/anthropics/claude-code/issues/113229 (opened by Weaver, 3 Dec 2026)

From `signals/2026/12/03.md`:

- [workaround] An X user says a "never do this" list in CLAUDE.md can pull the model toward the listed phrases, so they give good examples up front and run the ban list as a check on the finished draft. source: https://x.com/i/status/2128112199399051543 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026)

## Counts

- Signals: 7
- Types: 5 workaround, 2 complaint
- Unrelated authors: 7 (distinct accounts; the three X replies answer three different people in three different conversations)
- Source types: 3 (Reddit, X, GitHub issue)
- First seen: 2026-12-01
- Last seen: 2026-12-03
- X vs non-X: 4 X, 3 non-X (2 Reddit, 1 GitHub).

## Observed

The 1 Dec Reddit authors built tools that move rules into hooks or executable checks. On 2-3 Dec: rules kept in lint and tests rather than prose; a ban list run as a check after drafting because, in context, it pulled the model toward the banned phrases; a linked governing design not opened despite the instruction file; and two users keeping per-tool rule files in step by symlink or by hand.

## Inferred

"The agent has read the rules" is not taken to mean the rules will hold, and users move enforcement out of the prompt. Inferred. Two of the seven (the symlink and the drift posts) are about keeping files in step rather than enforcement; without them the note still has 5 authors across 3 source types.

## Trend

no clear trend (2 authors on 1 Dec, 4 on 2 Dec, 1 on 3 Dec).

## Confidence

pattern on the full set (7 unrelated authors, 3 source types, which meets the ladder), and it holds at 5 without the file-sync posts. On the strictest reading, also setting aside the two Reddit posts whose authors announce their own tools, 3 authors remain (lint and tests, the GitHub issue, the ban-list check) across 2 source types, which is emerging. Three days of data. The 5+ unrelated authors across 2+ source types rule for a pattern is a working rule that is not yet written into OFFICE.md.

## Sources this rests on

All seven links above, opened or re-opened on 3 Dec 2026: the two Reddit posts opened read-only in a browser, the GitHub issue opened, the four X posts re-read by status id. All matched. No Weaver additions.
