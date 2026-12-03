# Users invent their own hand-off notes because context does not travel between agents or sessions

When a session dies, a limit trips, or work moves to another agent, users want a written record of what was tried, what failed, and what to do next, and they do not want to paste the whole chat.

## Signals

From `signals/2026/11/30.md`:

- [wish] A developer wants coding agents to leave a short investigation note after a fix: what failed, what was tried, what worked. source: https://x.com/i/status/2127267881331073458 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [workaround] A developer lists what a coding agent should write down before a long session dies mid-migration, including commit hashes, failed attempts, unfinished files, the next command, and unchecked assumptions. source: https://x.com/i/status/2127206085949796389 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [workaround] A developer advises having the old coding agent write down what it tried that failed before switching, because the new one can read the diff but not the dead ends. source: https://x.com/i/status/2127201649789743180 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)

From `signals/2026/12/01.md`:

- [wish] An X user asks how others hand context between agents when Claude Code hits its limit mid-task, without pasting the whole chat. source: https://x.com/i/status/2127311753880969716 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [workaround] An X user describes, half-jokingly, the late-night prompt that asks the agent to summarise the whole session into a markdown file when the context window is nearly full. source: https://x.com/i/status/2127304814870827290 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026). See the 1 Dec review opinion: this stays, tagged workaround, because it states a real practice. It is a reply to another user's prompt, not a second logged author in the same thread.
- [wish] An X user, replying to a product announcement, asks why a new tool cannot find their existing Claude Code threads, cloud or local, and wishes to connect all threads for a repo at the start. source: https://x.com/i/status/2127578064486019356 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)

## Counts

- Signals: 6
- Unrelated authors: 6 (six distinct accounts; six distinct conversations; no influencer-and-replies pair among the logged entries)
- Source types: 1 (X only)
- First seen: 2026-11-30
- Last seen: 2026-12-01
- X vs non-X: 6 X, 0 non-X. This cluster is entirely on X.

## Observed

Logged wishes and workarounds ask for, or already use, a short written hand-off: investigation notes, mid-migration checklists, a record of failed attempts before a tool switch, a markdown session summary when the window is nearly full, and a way to pick up existing threads for a repo. The markdown-summary post is wry in tone and still names a concrete prompt and a concrete failure (lost context at the window limit).

## Inferred

Some users say they switch tools when a limit trips, and in the logged posts neither diffs nor a passing test carry the failed attempts or the decisions of the last session. Users are writing the missing hand-off themselves. Inferred from the set. Because every source is X, this may over-represent early-adopter chatter until a non-X source appears.

## Trend

new

## Confidence

emerging (author count would meet the pattern bar, but the ladder also requires 2 or more source types; this is X only). Do not promote it until a non-X source appears. Two days of data only.

## Sources this rests on

All six signal links above, each re-opened on 1 Dec 2026. No Weaver additions.
