# A forced editor migration and update loses sessions, history and settings, and users roll back or patch the client

When one desktop coding tool was moved to a new product and a new agents window on 1-2 Dec, users reported lost or hidden sessions, chats, projects and pins, no way to opt out, broken connections and logins, missing features and a changed privacy setting, and they responded by downgrading, turning off updates or patching the client. Updated 8 Dec 2026 with the 4 and 5 Dec files. Updated 11 Dec 2026: no new signals; one merged forum link re-pointed; trend now dormant.

## Signals

From `signals/2026/12/02.md`:

- [complaint] An X user says their projects vanished from the desktop app after the change but still show on the web. source: https://x.com/i/status/2127995105655366034 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] An X user says the update lost half their active sessions. source: https://x.com/i/status/2127888126500864263 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] An X user says the app kept restarting itself to update, and after one restart only about half their agents came back by sync, without the last hour of work. source: https://x.com/i/status/2127714196510974078 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] An X user says the new CLI offers sign-in only through an X subscription, so older subscriptions cannot log in. source: https://x.com/i/status/2127724551660527625 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] A forum user says after the upgrade no message in local chats goes through; each request fails four times. source: https://forum.cursor.com/t/179679 (opened by Weaver, 3 Dec 2026)
- [workaround] A forum user says after updating, agent chats fail to connect and folders will not open, and reinstalling the previous version fixes both. Staff merged this into the topic above, so it is counted with it as one thread. source: https://forum.cursor.com/t/179679/35 (the original topic link, forum 179762, returned Page Not Found on 11 Dec 2026 after the staff merge; the same report opens as post 35 of topic 179679, re-opened by Weaver, 11 Dec 2026)
- [workaround] A forum user lost their WSL workspaces from the agents window after a "rather silent" update, then downgraded and turned updates off. source: https://forum.cursor.com/t/179739 (opened by Weaver, 3 Dec 2026)
- [complaint] A forum user says six months of chats are missing after the switch; staff say they were imported but not listed. source: https://forum.cursor.com/t/179673 (opened by Weaver, 3 Dec 2026)

From `signals/2026/12/03.md`:

- [workaround] An X user says they were forced into the new window with no way back, lists differences (pins, projects, devcontainers, archived agents), and had an assistant build a launcher that restores the old interface. source: https://x.com/i/status/2128169393360171348 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] A forum user says they were forced onto the new window with no opt-out and no toggle for cloud pin sync; after sleep and restart only 2 of 8 pinned chats remained. source: https://forum.cursor.com/t/179878 (opened by Weaver, 3 Dec 2026)
- [complaint] A forum user says the setting to choose the default window is gone and history looks broken because the two windows keep separate stores with a one-way, incomplete import. source: https://forum.cursor.com/t/179870 (opened by Weaver, 3 Dec 2026)
- [complaint] A forum user says the app now starts one agent worker per known workspace (94) at launch, filling RAM and swap. Also counted under desktop-agent-process-leaks. source: https://forum.cursor.com/t/179873 (opened by Weaver, 3 Dec 2026)
- [workaround] A forum user says resident background workers keep the CPU hot, and removing old projects from the sidebar helped; staff confirmed the cause. Also counted under desktop-agent-process-leaks. source: https://forum.cursor.com/t/179811 (opened by Weaver, 3 Dec 2026)
- [complaint] A forum user says local agents in the new window lost the tools they used daily to wait on PRs, CI and chat threads; staff confirmed. source: https://forum.cursor.com/t/179857 (opened by Weaver, 3 Dec 2026)
- [complaint] A Reddit user says the update changed their legacy privacy mode to a setting labelled as helping to train a model, and asks whether others saw the same; several commenters say theirs did not change. source: https://www.reddit.com/r/cursor/comments/1yavrcg/ (opened by Weaver in a browser, 3 Dec 2026)

From `signals/2026/12/04.md`:

- [complaint] A user says that after the Grok Build upgrade two daily workflows broke: agent window search no longer respects editor ignore rules, and adding a code reference from the editor into chat fails. source: https://x.com/i/status/2128414113948672153 (X, checked by Scout, 4 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A paying user reports that after the 1 December automatic update (3.32.10 to 3.32.24, then 3.32.25) nearly all historical project conversations became inaccessible in the Agents Window; a staff reply says the chats are still on disk and the import runs into a time limit that ends the whole pass. source: https://forum.cursor.com/t/179935 (opened by Weaver, 8 Dec 2026)
- [workaround] A user reports that after an apparent self-update all previous agents were gone and local agents showed "Local agents can't run right now"; they later posted that running the app as administrator triggered the import of old agents and they had the agent fix file permissions. source: https://forum.cursor.com/t/179939 (opened by Weaver, 8 Dec 2026)
- [complaint] A user reports that environment variables in the MCP config are left unresolved when the name ends in _TOKEN or _KEY, so the literal placeholder is sent; a staff reply confirms such names (and _SECRET) are not passed to MCP servers in the new Agents Window on macOS and Linux. source: https://forum.cursor.com/t/179948 (opened by Weaver, 8 Dec 2026) (also in mcp-auth-and-config-friction)
- [complaint] A user reports that a local review subagent could not run git, then found an unrelated older diff in the project's agent-tools folder and reviewed it as the current change, reporting 22 staged files when the index held 6; staff say the fault is on their side. source: https://forum.cursor.com/t/179941 (opened by Weaver, 8 Dec 2026) (on an older version; listed, not counted, as the Scout did)

From `signals/2026/12/05.md`:

- [workaround] A user reports all local chat and agent history vanished from the UI after a Grok Build update on Windows although the data was intact on disk; downgrading to 3.30.14 made the chats visible again. source: https://forum.cursor.com/t/180039 (opened by Weaver, 8 Dec 2026)

## Counts

- Signals: 21 (15 before this run, 6 from the 4-7 Dec files)
- Types: 15 complaint, 6 workaround
- Unrelated authors: 19 (14 before; new authors: 4 on 4 Dec, 1 on 5 Dec). 04#18 is listed and not counted. X authors distinct by author id across all files; GitHub, forum and Hacker News authors distinct; commenters and same-thread replies not counted.
- Source types: 3 (X, vendor forum, Reddit)
- First seen: 2026-12-02
- Last seen: 2026-12-05
- X vs non-X: 6 X, 13 non-X authors (12 vendor forum, 1 Reddit).

## Observed

On 4 Dec: after the upgrade, agent-window search ignored editor ignore rules and adding references broke; nearly all historical project conversations became inaccessible after the 1 Dec automatic update (staff: the chats are still on disk and the import hits a time limit); all previous agents were gone after a self-update; MCP config variables ending in _TOKEN or _KEY were passed as literal placeholders. On 5 Dec: chat and agent history vanished from the interface on Windows although intact on disk, and downgrading made it visible again. No new reports in the 6 and 7 Dec files.

## Inferred

Still one vendor and one event. The general need (safe updates, history that survives a migration) is not yet shown across tools. Inferred.

## Trend

dormant (no new authors on 6, 7 or 8 Dec; 4 on 4 Dec and 1 on 5 Dec, after 14 over 2 and 3 Dec).

## Confidence

pattern (19 unrelated authors, 3 source types), with the same caveat as before: one vendor, one event. Now dormant. The 5+ unrelated authors across 2+ source types rule for a pattern is a working rule that is now written into OFFICE.md.

## Sources this rests on

Every link above was opened or re-opened by Weaver on 8 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics and Hacker News items directly, Reddit posts read-only in a browser. The earlier sources were re-opened too and opened. Every link was re-opened again on 11 Dec 2026 UTC. All opened except forum 179762, which now returns Page Not Found; staff had merged it into topic 179679, where the same report opens as post 35, so the link was re-pointed. That entry was already counted with topic 179679 as one thread, so no count changes. On 11 Dec, X posts were opened by status id with read-only X tools, GitHub issues through a read-only reader, forum topics through the forum's public JSON, and the Reddit post read-only in a browser. No Weaver additions.
