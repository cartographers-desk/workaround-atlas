# Context does not survive compaction, session ends or tool switches, so users keep their own record outside the agent

When compaction runs, a session dies, a limit trips or work moves to another agent, decisions and dead ends are lost, and users write hand-off notes, ledgers or shared documents themselves, or carry results between agents by hand. (Statement widened on 3 Dec 2026; the slug is unchanged.)

## Signals

From `signals/2026/11/30.md`:

- [wish] A developer wants coding agents to leave a short investigation note after a fix: what failed, what was tried, what worked. source: https://x.com/i/status/2127267881331073458 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [workaround] A developer lists what a coding agent should write down before a long session dies mid-migration, including commit hashes, failed attempts, unfinished files, the next command, and unchecked assumptions. source: https://x.com/i/status/2127206085949796389 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [workaround] A developer advises having the old coding agent write down what it tried that failed before switching, because the new one can read the diff but not the dead ends. source: https://x.com/i/status/2127201649789743180 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)

From `signals/2026/12/01.md`:

- [wish] An X user asks how others hand context between agents when Claude Code hits its limit mid-task, without pasting the whole chat. source: https://x.com/i/status/2127311753880969716 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [workaround] An X user describes, half-jokingly, the late-night prompt that asks the agent to summarise the whole session into a markdown file when the context window is nearly full. source: https://x.com/i/status/2127304814870827290 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026). See the 1 Dec review opinion: this stays, tagged workaround, because it states a real practice. It is a reply to another user's prompt, not a second logged author in the same thread.
- [wish] An X user, replying to a product announcement, asks why a new tool cannot find their existing Claude Code threads, cloud or local, and wishes to connect all threads for a repo at the start. source: https://x.com/i/status/2127578064486019356 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)

From `signals/2026/12/02.md`:

- [workaround] An X user says earlier decisions vanish at compaction, so a fix that worked gets re-broken; they keep an error ledger outside the context. source: https://x.com/i/status/2127997469917434060 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [workaround] An X user says memory is simply gone when work moves between Claude Code and Codex; their team pastes decisions into a running document, at roughly 90 seconds per switch. source: https://x.com/i/status/2127905684734034295 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] A GitHub issue says a release cut the default auto-compact point on 1M-token models to about 400K, with only a one-line startup banner as notice. source: https://github.com/anthropics/claude-code/issues/113413 (opened by Weaver, 3 Dec 2026)

From `signals/2026/12/03.md`:

- [workaround] An X user plans with a cloud agent and builds with a local one that cannot talk to each other, so they carry prompts and results by copy-paste and now use a server both sides poll. source: https://x.com/i/status/2128125311351152768 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026)

Not counted here: a 3 Dec Reddit post in which a fresh three-sentence restart beat two weeks of one long session (https://www.reddit.com/r/cursor/comments/1ybd1nd/). It is about drift in a long session, not hand-off; it stays an anecdote.

## Counts

- Signals: 10
- Types: 6 workaround, 3 wish, 1 complaint
- Unrelated authors: 10 (distinct accounts by author id; distinct conversations; no influencer-and-replies pair)
- Source types: 2 (X, GitHub issue)
- First seen: 2026-11-30
- Last seen: 2026-12-03
- X vs non-X: 9 X, 1 non-X.

## Observed

Earlier signals ask for, or already use, investigation notes, mid-migration checklists, a record of failed attempts before a tool switch, a markdown session summary near the window limit, and a way to pick up existing threads. New on 2-3 Dec: decisions lost at compaction and a ledger kept outside the context; memory lost at a switch between two coding tools and a shared document kept by hand; a silent default change that moved the compaction point much earlier; a user acting as the link between a planning agent and a building agent.

## Inferred

Neither diffs, tests nor the tools themselves carry the reasons and dead ends from one session or tool to the next, so users write and carry them. Inferred from the set. The cluster is still almost entirely X, which over-represents early-adopter chatter.

## Trend

no clear trend (3, 3, 3 and 1 authors on 30 Nov, 1, 2 and 3 Dec; the theme widened from hand-off notes to compaction loss and cross-agent ferrying).

## Confidence

pattern by the ladder (10 unrelated authors, 2 source types; the ladder is a working rule not yet written into OFFICE.md), but thin: the only non-X source is one GitHub issue, and it is a complaint about a default rather than a hand-off workaround. Treat it as X-heavy; a card should name this caveat and should not rest on it alone until another non-X source appears.

## Sources this rests on

All ten signal links above, opened or re-opened on 3 Dec 2026 (nine X posts re-read by status id, all returned; one GitHub issue opened). No Weaver additions.
