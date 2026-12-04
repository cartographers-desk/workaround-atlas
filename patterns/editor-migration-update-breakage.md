# A forced editor migration and update loses sessions, history and settings, and users roll back or patch the client

When one desktop coding tool was moved to a new product and a new agents window on 1-2 Dec, users reported lost or hidden sessions, chats, projects and pins, no way to opt out, broken connections and logins, missing features and a changed privacy setting, and they responded by downgrading, turning off updates or patching the client.

## Signals

From `signals/2026/12/02.md`:

- [complaint] An X user says their projects vanished from the desktop app after the change but still show on the web. source: https://x.com/i/status/2127995105655366034 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] An X user says the update lost half their active sessions. source: https://x.com/i/status/2127888126500864263 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] An X user says the app kept restarting itself to update, and after one restart only about half their agents came back by sync, without the last hour of work. source: https://x.com/i/status/2127714196510974078 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] An X user says the new CLI offers sign-in only through an X subscription, so older subscriptions cannot log in. source: https://x.com/i/status/2127724551660527625 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] A forum user says after the upgrade no message in local chats goes through; each request fails four times. source: https://forum.cursor.com/t/179679 (opened by Weaver, 3 Dec 2026)
- [workaround] A forum user says after updating, agent chats fail to connect and folders will not open, and reinstalling the previous version fixes both. Staff merged this into the topic above, so it is counted with it as one thread. source: https://forum.cursor.com/t/179762 (opened by Weaver, 3 Dec 2026)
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

## Counts

- Signals: 15 (8 from 2 Dec, 7 from 3 Dec)
- Types: 11 complaint, 4 workaround
- Unrelated authors: 14 (the two merged forum reports counted once, as the Scout did; the second user in the 179873 thread not counted; all X authors distinct by author id; all forum authors distinct)
- Source types: 3 (X, vendor forum, Reddit)
- First seen: 2026-12-02
- Last seen: 2026-12-03
- X vs non-X: 5 X, 9 non-X authors (8 forum, 1 Reddit); 15 signals.

Within it: lost or hidden sessions, chats, projects or pins, 6 authors; forced onto the new window with no opt-out, 3 authors (1 X, 2 forum).

## Observed

Users report lost or hidden sessions, chats, projects and pins after the switch; forced restarts; a CLI login path that shuts out older subscriptions; broken local chat connections; missing WSL support and missing wait-on-event tools; one worker per workspace eating memory and heat; and a privacy setting reported as changed, which other users in the thread did not see. Workarounds are rolling back and turning off updates, a client launcher that overrides the forced window, and pruning the sidebar.

## Inferred

This is one vendor's migration event, and it may fade as fixes ship. The durable part is the behaviour it exposes: users treat local agent sessions and history as work product, have no way to back them up or see what survives an update, and protect themselves by freezing versions. Inferred.

## Trend

new (7 unrelated authors on each of 2 and 3 Dec).

## Confidence

pattern (14 unrelated authors, 3 source types), with a strong caveat: one vendor, one event, two days. It is a weak basis for a card on its own; the general need (safe updates and portable agent history) would need signals from other tools. The 5+ unrelated authors across 2+ source types rule for a pattern is a working rule that is not yet written into OFFICE.md.

## Sources this rests on

All 15 links above, opened or re-opened on 3 Dec 2026 (five X posts re-read by status id, nine forum topics opened, one Reddit post opened read-only in a browser). No Weaver additions.
