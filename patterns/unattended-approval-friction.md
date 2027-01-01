# Unattended agent runs stall on manual approval prompts despite standing permissions

Users running scheduled, overnight, or multi-session agents report that routine or read-only tool calls suddenly or repeatedly demand manual approval taps, halting unattended work.

## Signals

From `signals/2026/12/16.md`:

- [wish] A user who likes Claude Duet says every message it sends to their own Claude Code sessions needs a tap on Allow, even overnight while they sleep, and asks for a standing "always allow" for their own sessions. source: https://x.com/i/status/2132379538353270988 (X, checked by Scout, 16 Dec; re-opened by Weaver, 25 Dec 2026)

From `signals/2026/12/23.md`:

- [complaint] A ChatGPT Plus Dot owner reports a sudden Dec 22 regression where routine and read-only calls on a custom MCP gateway and the official GitHub connector began requiring manual approval cards, halting unattended monitoring and development; nine other commenters confirmed the same Dec 22 regression across GitHub, Outlook, Google Drive, Calendar, and custom MCP connectors despite "Allow all actions". source: https://github.com/openai/codex/issues/70070 (opened by Weaver, 25 Dec 2026)

From `signals/2026/12/28.md`:

- [workaround] A developer running more than 30 coding-agent sessions says overnight work stops at routine permission requests, so they built a detector that reads the terminal runtime status after an earlier network-based detector failed. source: https://x.com/i/status/2136380180671222214 (X, checked by Scout, 28 Dec; re-opened by Weaver, 1 Jan 2027) (developer describing their own detector)
- [complaint] A user says their agent can wait overnight for an answer to a single question, contrasting this with claims that agents work independently through the night. source: https://x.com/i/status/2137201842581057633 (X, checked by Scout, 28 Dec; re-opened by Weaver, 1 Jan 2027) (here the overnight wait is for an answer to a question, not necessarily a tool-approval card)
- [complaint] A Claude Code desktop Projects user says the project chat learns only that a local thread is waiting for permission, without details of the requested action, which pushes users towards approving requests they do not understand. source: https://github.com/anthropics/claude-code/issues/120712 (opened by Weaver, 1 Jan 2027) (permission prompt hides which action needs approval)

From `signals/2026/12/30.md`:

- [complaint] A Claude Projects user reports that threads keep stopping on permission prompts for actions they have already allowed, for example a Slack add-reaction tool set to allowed (29 Dec, 10:28 UTC), and approval requests for creating or editing artifacts despite project instructions not to ask. source: https://github.com/anthropics/claude-code/issues/121286 (opened by Weaver, 1 Jan 2027)

## Counts

- Signals: 6 (2 before this run, 4 from the 25-30 Dec files)
- Types: 4 complaint, 1 workaround, 1 wish
- Unrelated authors: 6 (2 before; 4 new across 25-30 Dec: 0 on 25 Dec, 3 on 28 Dec, 1 on 30 Dec; 2 X, 2 GitHub). Distinct authors confirmed by X author id, conversation id, GitHub account and Hacker News account; commenters in the same thread are not counted.
- Source types: 2 (X, GitHub issue)
- First seen: 2026-12-16
- Last seen: 2026-12-30
- X vs non-X: 3 X, 3 non-X authors (3 GitHub).

## Observed

Two unrelated authors on two different products (Claude Duet/Claude Code and ChatGPT Dots) report unattended workflows halting because routine actions require manual approval taps. On Claude Duet, every message to the user's own Claude Code sessions requires an Allow tap even overnight; on ChatGPT Dots, a Dec 22 regression caused routine and read-only MCP and GitHub connector calls to trigger manual approval cards despite "Allow all actions" being enabled (with nine other commenters confirming the regression in the same GitHub thread).

Four new unrelated authors across 28-30 Dec report agents stopping for human input. A developer running more than 30 parallel sessions built a detector for overnight lanes stalled on routine permission prompts (X 2136380180671222214). Another user says their agent sometimes waits all night for one answer (X 2137201842581057633). In Claude Projects, one user says the project chat cannot tell which action a permission prompt concerns (GitHub 120712), and another says threads still ask permission for actions already allowed (GitHub 121286). None of the new reports names a newly introduced regression on scheduled agents.

## Inferred

Unattended work needs two things that these reports say are missing: standing permissions that persist, and enough context to resolve the prompts that remain. As users report it, vague prompts encourage approving without checking. Inferred.

## Trend

no clear trend (new authors: 1 on 16 Dec, 1 on 23 Dec, 0 on 25 Dec, 3 on 28 Dec, 1 on 30 Dec).

## Confidence

pattern (6 unrelated authors, 2 source types: X, GitHub issue; 50% non-X; promoted from emerging this run). Excluding the broader overnight-question report and the report about missing prompt details would leave 4 authors (**emerging**), so the promotion is borderline. Ready for hand-off to Niches (label `pattern`), with that caveat.

## Sources this rests on

Every cited source was opened or re-opened by Weaver on 1 Jan 2027 UTC and opened cleanly: 3 X posts, 3 GitHub issues. X posts were read by status id with read-only X tools; GitHub issues through their public pages; Hacker News items and vendor forum topics through public JSON. No Weaver additions.
