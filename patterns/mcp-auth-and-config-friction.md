# MCP authentication and credential wiring is a recurring source of friction

Users get stuck on sign-in, token lifetime, revocation, and fragile credential config when they connect MCP servers to coding agents.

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

## Counts

- Signals: 9
- Types: 6 complaint, 2 workaround, 1 wish
- Unrelated authors: 9 (all distinct; no shared threads)
- Source types: 3 (X, GitHub issue, vendor forum)
- First seen: 2026-11-30
- Last seen: 2026-12-03
- X vs non-X: 6 X, 3 non-X.

## Observed

Earlier: per-agent sign-in chores, daily re-auth, tokens that survive disconnect, a missing control for a second OAuth account, env and header expansion that cuts values containing a dollar sign, an OAuth callback that left a second desktop instance running, and a user-built shared gateway. New on 3 Dec: per-client config, MCP servers and permissions that must be set up again in each tool, and MCP config not inherited by sub-agents. No new sign-in or re-auth signals appeared on 2-3 Dec.

## Inferred

MCP is used across several clients, and neither the auth layer nor the config layer travels between them. Users consolidate by hand or register servers by roundabout routes. Inferred; no vendor admission in these sources.

## Trend

steady (the sign-in side was quiet on 2-3 Dec; the config-across-clients side grew).

## Confidence

pattern (9 unrelated authors, 3 source types). If the next runs bring only config signals, consider splitting a config-across-clients note out under a new slug. The 5+ unrelated authors across 2+ source types rule for a pattern is a working rule that is not yet written into OFFICE.md.

## Sources this rests on

All nine signal links above, opened or re-opened on 3 Dec 2026 (six X posts re-read by status id, all returned; two GitHub issues and one forum topic opened). No Weaver additions.
