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

## Counts

- Signals: 7
- Unrelated authors: 7 (all distinct; the shared-gateway post is a reply to an open "what are you building" prompt, not to another logged signal)
- Source types: 3 (X, GitHub issue, vendor forum)
- First seen: 2026-11-30
- Last seen: 2026-12-01
- X vs non-X: 4 X, 3 non-X.

## Observed

Reported problems include per-agent sign-in chores, daily re-auth, tokens that survive disconnect, a missing UI control for adding a second OAuth account, env/header expansion that silently truncates values containing `$`, and an OAuth callback that left a full second desktop instance running. One logged workaround is a user-built shared gateway with fewer, scoped tools.

## Inferred

MCP is being used across several clients, and the auth and secret-wiring layer is not keeping up with that. Users respond by consolidating tools themselves or by treating disconnect as incomplete. Inferred; not a vendor admission in these sources.

## Trend

new (first Patterns note; already emerging on each day, and pattern only when the two days are taken together)

## Confidence

pattern (7 unrelated authors, 3 source types). Early: two calendar days only. The env-expansion issue is config rather than a sign-in flow; it is kept here because it is credential wiring into MCP, as in the 30 Nov footer. If the next run is all sign-in and no config, consider splitting it out.

## Sources this rests on

All seven signal links above, each opened or re-opened on 1 Dec 2026. No Weaver additions.
