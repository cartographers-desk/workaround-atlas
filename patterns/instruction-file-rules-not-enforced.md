# Instruction files are not treated as enforcement, so users build checks outside the model

Rules in AGENTS.md, CLAUDE.md or similar files are not trusted to stop repeated mistakes, so users compile those rules into hooks or executable checks.

## Signals

From `signals/2026/12/01.md`:

- [workaround] A Reddit user running Claude Code and Cursor in long loops says rules in CLAUDE.md or .cursorrules are probabilistic, so they built a free tool that compiles policies into hooks enforced outside the model. source: https://www.reddit.com/r/cursor/comments/1y9bbdu/i_built_an_opensource_cli_mit_that_compiles_yaml/ (opened by Weaver, 1 Dec 2026)
- [workaround] A Reddit user tired of adding instructions after each repeated mistake built an open-source project, still in development, that turns rules in AGENTS.md or CLAUDE.md into executable checks. source: https://www.reddit.com/r/ChatGPTCoding/comments/1y93ae7/built_a_project_to_check_whether_coding_agents/ (opened by Weaver, 1 Dec 2026)

Related, not counted here: a 30 Nov X workaround that puts a short "always query" rule at the top of AGENTS.md to steer tool choice (https://x.com/i/status/2127273646872031416). That is prompt steering, not an external enforcement layer, so it stays an anecdote rather than being folded in to inflate this note.

## Counts

- Signals: 2
- Unrelated authors: 2 (distinct Reddit accounts and distinct project repositories)
- Source types: 1 (Reddit only)
- First seen: 2026-12-01
- Last seen: 2026-12-01
- X vs non-X: 0 X, 2 non-X.

## Observed

Both authors describe instruction-file rules as insufficient (probabilistic, or "read" but not followed) and show a tool they built that moves the same rules into hooks or checks that run outside the model. Both posts also ask readers for feedback on the projects.

## Inferred

"The agent read the rules" is no longer taken to mean "the code or the session will follow them." Two tool-builders in one day is a start, not yet a wide user base; both sources are Reddit posts announcing a project.

## Trend

new

## Confidence

emerging (2 unrelated authors, one source type). Two days of data, and both signals are from 1 Dec only.

## Sources this rests on

The two Reddit links above, opened on 1 Dec 2026. No Weaver additions.
