# Desktop agent tools leave behind processes or RAM use that the UI does not control

Users find leftover or per-repo worker processes that keep using CPU or RAM, and they stop them with a process kill or an environment variable because a setting in the app does not.

## Signals

From `signals/2026/11/30.md`:

- [complaint] After OAuth sign-in to a remote MCP server, an orphaned second Cursor instance kept running for about four days at roughly 150% CPU until the user killed it. source: https://forum.cursor.com/t/mcp-oauth-leaves-full-cursor-instance-on-oauth-return-burning-150-cpu-for-days/179536 (opened by Weaver, 1 Dec 2026). Also counted under mcp-auth-and-config-friction.
- [workaround] A Reddit user says Cursor 3.32 starts a local worker for every repo they have opened (about 30, 7-8 GB of RAM), the UI toggle cannot be switched off, and setting an environment variable stopped the workers. source: https://www.reddit.com/r/cursor/comments/1y8q3l1/cursor_memory_consumption_due_to_enable_my/ (opened by Weaver, 1 Dec 2026)

From `signals/2026/12/03.md`:

- [complaint] A forum user says that since the 1 Dec update the app starts one agent worker for each of their 94 known workspaces at launch, filling RAM and swap within seconds, and the workers keep running after a force quit. A second user in the thread reports the same; not counted (same thread). source: https://forum.cursor.com/t/179873 (opened by Weaver, 3 Dec 2026)
- [workaround] A forum user says background workers, each starting every MCP server, stay resident for every project in the sidebar and keep the CPU at 75-80°C; staff confirmed the cause, and removing old projects from the sidebar lowered the temperature. source: https://forum.cursor.com/t/179811 (opened by Weaver, 3 Dec 2026)

Both 3 Dec signals are also listed under [editor-migration-update-breakage](editor-migration-update-breakage.md), as the OAuth item is also listed under MCP auth.

## Counts

- Signals: 4
- Types: 2 complaint, 2 workaround
- Unrelated authors: 4
- Source types: 2 (vendor forum, Reddit)
- First seen: 2026-11-30
- Last seen: 2026-12-03
- X vs non-X: 0 X, 4 non-X.

## Observed

A leftover desktop instance after an MCP OAuth callback; a per-repo worker that the in-app toggle could not switch off, stopped by an environment variable; and on 3 Dec, one worker per known workspace filling RAM at launch and surviving a force quit, and resident workers keeping a laptop hot until the user pruned the sidebar. All four are on the same desktop product.

## Inferred

The per-workspace worker design scales badly for people with many projects, and the fixes users have are manual: kill the process, set an undocumented variable, or prune projects. Inferred. One product, so this is not a cross-tool pattern.

## Trend

no clear trend (2 authors on 30 Nov, none on 1-2 Dec, 2 on 3 Dec after the update).

## Confidence

emerging (4 unrelated authors, 2 source types, one product).

## Sources this rests on

The four links above, opened on 3 Dec 2026 (the 30 Nov Reddit post read-only in a browser). No Weaver additions.
