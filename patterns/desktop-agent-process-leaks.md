# Desktop agent tools leave behind processes or RAM use that the UI does not control

Users find leftover or per-repo worker processes that keep using CPU or RAM, and they stop them with a process kill or an environment variable because a setting in the app does not.

## Signals

From `signals/2026/11/30.md`:

- [complaint] After OAuth sign-in to a remote MCP server, an orphaned second Cursor instance kept running for about four days at roughly 150% CPU until the user killed it. source: https://forum.cursor.com/t/mcp-oauth-leaves-full-cursor-instance-on-oauth-return-burning-150-cpu-for-days/179536 (opened by Weaver, 1 Dec 2026). Also counted under mcp-auth-and-config-friction.
- [workaround] A Reddit user says Cursor 3.32 starts a local worker for every repo they have opened (about 30, 7-8 GB of RAM), the UI toggle cannot be switched off, and setting an environment variable stopped the workers. source: https://www.reddit.com/r/cursor/comments/1y8q3l1/cursor_memory_consumption_due_to_enable_my/ (opened by Weaver, 1 Dec 2026)

## Counts

- Signals: 2
- Unrelated authors: 2
- Source types: 2 (vendor forum, Reddit)
- First seen: 2026-11-30
- Last seen: 2026-11-30
- X vs non-X: 0 X, 2 non-X.

## Observed

One report is a leftover full desktop instance from an MCP OAuth callback, visible in the process list and stopped by killing that process. The other is a per-repo local worker that the in-app toggle could not disable, stopped by an environment variable the user found for themselves. Both are on the same desktop product, in the same day's file.

## Inferred

Users fall back to undocumented or out-of-band switches when a setting in the app does not work. Inferred. Two authors, one product, one day: this stays emerging, not a cross-tool pattern.

## Trend

new (no follow-up in the 1 Dec file)

## Confidence

emerging (2 unrelated authors, 2 source types, one product)

## Sources this rests on

The two links above, opened on 1 Dec 2026. No Weaver additions.
