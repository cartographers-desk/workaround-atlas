# Unattended agent runs stall on manual approval prompts despite standing permissions

Users running scheduled, overnight, or multi-session agents report that routine or read-only tool calls suddenly or repeatedly demand manual approval taps, halting unattended work.

## Signals

From `signals/2026/12/16.md`:

- [wish] A user who likes Claude Duet says every message it sends to their own Claude Code sessions needs a tap on Allow, even overnight while they sleep, and asks for a standing "always allow" for their own sessions. source: https://x.com/i/status/2132379538353270988 (X, checked by Scout, 16 Dec; re-opened by Weaver, 25 Dec 2026)

From `signals/2026/12/23.md`:

- [complaint] A ChatGPT Plus Dot owner reports a sudden Dec 22 regression where routine and read-only calls on a custom MCP gateway and the official GitHub connector began requiring manual approval cards, halting unattended monitoring and development; ten other commenters confirmed the same Dec 22 regression across GitHub, Outlook, Google Drive, Calendar, and custom MCP connectors despite "Allow all actions", and one shared an iOS workaround ("Allow this tool for this conversation" instead of "Allow once"). source: https://github.com/openai/codex/issues/70070 (opened by Weaver, 25 Dec 2026)

## Counts

- Signals: 2 (1 from 16 Dec, 1 from 23 Dec)
- Types: 1 wish, 1 complaint
- Unrelated authors: 2 (1 on 16 Dec, 1 on 23 Dec; 1 X, 1 GitHub). The 10 corroborating commenters in GitHub 70070 sit in the same thread and are not counted.
- Source types: 2 (X, GitHub issue)
- First seen: 2026-12-16
- Last seen: 2026-12-23
- X vs non-X: 1 X, 1 non-X author (1 GitHub).

## Observed

Two unrelated authors on two different products (Claude Duet/Claude Code and ChatGPT Dots) report unattended workflows halting because routine actions require manual approval taps. On Claude Duet, every message to the user's own Claude Code sessions requires an Allow tap even overnight; on ChatGPT Dots, a Dec 22 regression caused routine and read-only MCP and GitHub connector calls to trigger manual approval cards despite "Allow all actions" being enabled (with ten other commenters confirming the regression in the same GitHub thread).

## Inferred

Approval gates designed for interactive human-in-the-loop sessions break down when users leave agents running overnight or on scheduled monitors, and regressions in standing permission settings turn unattended automation into a manual clicking chore. Still early in logged author count, though the 10 confirming commenters on GitHub 70070 suggest wider impact. Inferred.

## Trend

new (1 author on 16 Dec, 1 on 23 Dec).

## Confidence

emerging (2 unrelated authors, 2 source types). Needs 3 more unrelated authors across 2+ source types to reach `pattern`.

## Sources this rests on

Both sources (X 2132379538353270988 via read-only X tools and GitHub openai/codex #70070) were opened or re-opened by Weaver on 25 Dec 2026 UTC and opened cleanly. No Weaver additions.
