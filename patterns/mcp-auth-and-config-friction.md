# MCP authentication and credential wiring is a recurring source of friction

Users get stuck on sign-in, token lifetime, revocation, and fragile credential config when they connect MCP servers to coding agents. Updated 8 Dec 2026 with the 4 Dec file.

## Signals

From `signals/2026/11/30.md`:

- [complaint] A user calls managing MCP authentication across several agents the most annoying part of MCP. source: https://x.com/i/status/2127144176613470569 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [complaint] A Gemini CLI bug report shows that MCP server env and header expansion cuts off any value containing a dollar sign, for example a database password. source: https://github.com/google-gemini/gemini-cli/issues/30540 (opened by Weaver, 1 Dec 2026)
- [complaint] After OAuth sign-in to a remote MCP server, a leftover second Cursor instance kept running for about four days at roughly 150% CPU until the user killed it. source: https://forum.cursor.com/t/mcp-oauth-leaves-full-cursor-instance-on-oauth-return-burning-150-cpu-for-days/179536 (opened by Weaver, 1 Dec 2026). This signal is also counted under desktop-agent-process-leaks.

From `signals/2026/12/01.md`:

- [complaint] An X user says the auth timeout on a cloud vendor's MCP server is too short and they should not have to re-authenticate every day. source: https://x.com/i/status/2127568853463085289 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [workaround] An X user building an MCP server and skills says every tool wants its own auth and context, so they put a shared gateway with scoped permissions in front. source: https://x.com/i/status/2127420860206391601 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [complaint] An X user says removing an MCP server does not revoke its token, that the auth spec does not mention revocation, and that they advise assuming a disconnected server stays signed in. source: https://x.com/i/status/2127399395926659517 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [complaint] A Codex/ChatGPT desktop user on Windows reports that the option to add another OAuth connection to an installed MCP plugin disappeared after a settings change. source: https://github.com/openai/codex/issues/64913 (opened by Weaver, 1 Dec 2026)

From `signals/2026/12/03.md`:

- [wish] An X user says each coding CLI keeps its own config, MCP servers and permissions, and wants one registry to tick which agents get what. source: https://x.com/i/status/2128282259556016603 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026)
- [workaround] An X user says MCP servers defined in one tool's config file are not passed to its Gemini delegates, so their agent registered the server through another tool instead. source: https://x.com/i/status/2128347684167933984 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026)

Not counted here (anecdotes, 3 Dec): a Reddit user who built a custom MCP server on a home server to reach iCloud mail and calendar because a hosted assistant could not connect (a connector gap, not auth or config wiring; https://www.reddit.com/r/ClaudeAI/comments/1ybjmk6/), and an X test showing long MCP tool descriptions silently cut short (https://x.com/i/status/2128140894909898920).

From `signals/2026/12/04.md`:

- [complaint] A user reports that environment variables in the MCP config are left unresolved when the name ends in _TOKEN or _KEY, so the literal placeholder is sent; a staff reply confirms such names (and _SECRET) are not passed to MCP servers in the new Agents Window on macOS and Linux. source: https://forum.cursor.com/t/179948 (opened by Weaver, 8 Dec 2026) (also in editor-migration-update-breakage)

Related, not counted: on 6 Dec a Hacker News user wanted read-only email access for an assistant, but the connector asks for send permission with no way to turn write access off (https://news.ycombinator.com/item?id=50773479, opened by Weaver, 8 Dec 2026). It is about permission scope, not sign-in or config; an anecdote.

## Counts

- Signals: 10 (9 before this run, 1 from the 4-7 Dec files)
- Types: 7 complaint, 2 workaround, 1 wish
- Unrelated authors: 10 (9 before; new authors: 1 on 4 Dec). All distinct; no shared threads.
- Source types: 3 (X, GitHub issue, vendor forum)
- First seen: 2026-11-30
- Last seen: 2026-12-04
- X vs non-X: 6 X, 4 non-X authors (2 GitHub, 2 vendor forum).

## Observed

One new signal in four days: environment variables in an MCP config left unresolved when the name ends in _TOKEN or _KEY, so the literal placeholder reaches the server. No new sign-in or token-lifetime reports.

## Inferred

The friction continues at a low rate; nothing new on authentication since 3 Dec. Inferred.

## Trend

fading (1 new author on 4 Dec, none on 5-7 Dec).

## Confidence

pattern (10 unrelated authors, 3 source types). The 5+ unrelated authors across 2+ source types rule for a pattern is a working rule that is now written into OFFICE.md.

## Sources this rests on

Every link above was opened or re-opened by Weaver on 8 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics and Hacker News items directly, Reddit posts read-only in a browser. The nine earlier sources were re-opened too and opened. No Weaver additions.
