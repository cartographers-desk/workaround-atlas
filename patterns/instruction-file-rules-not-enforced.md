# Instruction files are not trusted to bind agents, so users move rules into checks or keep the files in sync by hand

Rules in AGENTS.md, CLAUDE.md or similar files are ignored, drift between tools, or even backfire, so users compile them into hooks, lint, tests or after-the-fact checks, or link one file to another. (Statement widened on 3 Dec 2026; the slug is unchanged.) Updated 8 Dec 2026 with the 4-7 Dec files: rules also fail to carry into cloud threads and do not survive compaction. Updated 11 Dec 2026 with the 8 Dec file.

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

From `signals/2026/12/04.md`:

- [workaround] A user argues that CLAUDE.md is only a suggestion the model "half-forgets" by around turn 40, while a hook runs every time, so rules that really matter (tests pass, no secrets in the diff) belong in hooks, not a markdown file. source: https://x.com/i/status/2128522348479549597 (X, checked by Scout, 4 Dec; re-opened by Weaver, 8 Dec 2026)
- [workaround] A GitHub issue reports that cloud threads in Claude Code Projects do not inherit the user's global CLAUDE.md, skills or memory, so threads ignored directions their other chats follow; the workaround was copying a digest of the rules into the project instructions, now kept in sync by hand. source: https://github.com/anthropics/claude-code/issues/113864 (opened by Weaver, 8 Dec 2026)

From `signals/2026/12/05.md`:

- [workaround] A user says compaction is why skills stop working in long threads, because the summary keeps the task but drops the exact SKILL.md rules; they patched their own harness fork to remind the agent to re-read the skills it had used on the first turn after compaction, and found one tool compacts silently so they had to read its local session database to detect it. source: https://x.com/i/status/2128990468071465235 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026)

From `signals/2026/12/07.md`:

- [complaint] A long-time user says that after the latest update Cursor destroys good code and ignores their .md files; they say about 45% of their monthly allowance has gone on fixing its mistakes, two days into their subscription period, and have bought other subscriptions to replace it. source: https://www.reddit.com/r/cursor/comments/1yebk3a/ (opened by Weaver in a browser, 8 Dec 2026) (also in usage-limits-unclear-or-unsignalled; counted here for the ignored .md files)
- [complaint] A user re-raises a closed issue: after context compaction the model kept working from the summary instead of reloading memory files, although project instructions require that reload. source: https://github.com/anthropics/claude-code/issues/114672 (opened by Weaver, 8 Dec 2026) (also in session-handoff-between-agents)

From `signals/2026/12/08.md` (open pull request #42, read from its branch):

- [complaint] An Ultra user says Claude Code ran 6 rebuilds in 8 hours overnight, re-running full test suites, against a written rule to build once when done, and used about half their weekly limit. source: https://x.com/i/status/2129828851375087966 (X, checked by Scout, 8 Dec; re-opened by Weaver, 11 Dec 2026) (also in usage-limits-unclear-or-unsignalled)
- [workaround] A user says an orchestration skill is gone after a few compactions and a re-read reminder failed, so a local proxy re-inserts the active skill files after each compaction summary. source: https://x.com/i/status/2130077471932321908 (X, checked by Scout, 8 Dec; re-opened by Weaver, 11 Dec 2026) (same author as the 5 Dec skill-compaction post already listed here; counted once)
- [workaround] In a Hacker News thread on agent memory, a user says they turned memory off and turn the conventions they want followed into executable code the agent cannot get round. source: https://news.ycombinator.com/item?id=50803790 (opened by Weaver, 11 Dec 2026) (also in session-handoff-between-agents)

## Counts

- Signals: 15 (12 before this run, 3 from the 8 Dec file)
- Types: 10 workaround, 5 complaint
- Unrelated authors: 14 (12 before: 7 earlier, then new authors 2 on 4 Dec, 1 on 5 Dec, 2 on 7 Dec; 2 new on 8 Dec: 1 X, 1 Hacker News). X 2130077471932321908 is by the author of the 5 Dec skill-compaction post and adds no author. X authors distinct by author id across all files; GitHub, forum and Hacker News authors distinct; commenters and same-thread replies not counted. Reddit authors distinct.
- Source types: 4 (Reddit, X, GitHub issue, Hacker News)
- First seen: 2026-12-01
- Last seen: 2026-12-08
- X vs non-X: 7 X, 7 non-X authors (3 Reddit, 3 GitHub, 1 Hacker News).

## Observed

New since 3 Dec: one user calls an instruction file a suggestion the model "half-forgets" by around turn 40 and moves rules that matter into a hook; cloud threads in one tool do not inherit the user's global instruction file, skills or memory; one user patched their own harness to make the agent re-read its skill rules after compaction; another re-raised an issue in which the model, after compaction, kept working from the summary instead of reloading memory files that the project instructions require; a long-time user of another tool says that after the latest update it ignores their .md files.

8 Dec adds a written "build once" rule ignored by an unattended loop that cost about half a weekly limit, a second post by the same author on skills lost at compaction (now fixed for them by a local proxy), and a Hacker News user who replaced remembered conventions with executable checks.

## Inferred

Users treat written rules as unreliable at exactly the points where context is rebuilt (compaction, new threads, tool updates), and move enforcement into hooks or harness code. Inferred.

## Trend

steady (2, 1, 0, 2 and 2 new authors on 4-8 Dec, after 7 over 1-3 Dec).

## Confidence

pattern (14 unrelated authors, 4 source types). Without the cross-listed entries (GitHub 114672, Reddit 1yebk3a, X 2129828851375087966, Hacker News 50803790) it still holds at 10. The 5+ unrelated authors across 2+ source types rule for a pattern is a working rule that is now written into OFFICE.md.

## Sources this rests on

Every link above from earlier files was opened or re-opened by Weaver on 8 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics and Hacker News items directly, Reddit posts read-only in a browser. The seven earlier sources were re-opened too and opened. The links from the 8 Dec file were opened or re-opened by Weaver on 11 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics through the forum's public JSON, Hacker News items through the public item API, Reddit posts read-only in a browser. Publication times of the 8 Dec sources fall inside the file's window. No Weaver additions.
