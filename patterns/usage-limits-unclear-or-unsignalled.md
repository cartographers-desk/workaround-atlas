# Usage limits are unclear, inconsistent, or poorly signalled, and some drain faster than users expect

Paid users cannot reliably tell which limit applies, how much is left, or when it will trip, and some report allowance disappearing in a day or without a warning. Updated 3 Dec 2026 with the 2 and 3 Dec files. Per day: 4 unrelated authors on 30 Nov, 5 on 1 Dec, 5 on 2 Dec, 7 on 3 Dec.

## Signals

From `signals/2026/11/30.md`:

- [complaint] A paid Codex user says a top-tier plan hit the Astra 6.2 weekly limit after about a day and plans to move to a rival model. source: https://x.com/i/status/2127265774968635599 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [complaint] A Claude subscriber says weekly usage is inconsistent: some weeks far from the limit, others 30% gone in a day with the same number of sessions. source: https://x.com/i/status/2127168672590659811 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [complaint] A GitHub issue reports Antigravity CLI custom agents using 4x the quota per token from version 1.5.17; a maintainer closed it as intentional and pointed to running without the custom-agent flag; later commenters said quota burned without notice. source: https://github.com/google-antigravity/antigravity-cli/issues/1890 (opened by Weaver, 1 Dec 2026). Counted as one issue author, not its commenters.
  - Follow-up, added 7 Dec 2026: at 2026-11-30T06:00:32Z, after the 30 Nov collection window closed, the same maintainer commented that the change had been reverted and that users need not update; the issue stays closed as completed. source: https://github.com/google-antigravity/antigravity-cli/issues/1890#issuecomment-7270213103 (opened by Weaver, 2026-12-07T10:12:28Z). Not a new signal; counts unchanged.
- [complaint] A vendor-forum report says Cloud Agent follow-ups fail intermittently with a "usage limit" error while budget remains; the user asks that the error name which limit applies. source: https://forum.cursor.com/t/cloud-agent-usage-limit-error-blocks-follow-ups-intermittently-while-budget-remains/179509 (opened by Weaver, 1 Dec 2026)

From `signals/2026/12/01.md`:

- [complaint] A Reddit user on a new $200 Ultra plan read the dashboard network response: the backend reports a $400 limit, but the usage percentage matches a $125 base. source: https://www.reddit.com/r/cursor/comments/1y968nx/ultra_usage_calculation_backend_returns_400_limit/ (opened by Weaver, 1 Dec 2026)
- [workaround] A developer who pipes GPT-written patches through their own apply/test/deploy scripts has started using a 27B open model for simpler tasks ahead of shared ChatGPT/Codex limits. source: https://www.reddit.com/r/ChatGPTCoding/comments/1y92met/gpts_unlimited_coding_era_is_ending_my_dev/ (opened by Weaver, 1 Dec 2026)
- [complaint] An X user says the Antigravity CLI gives no warning before the usage limit, only when it is hit, and notes that Codex and Claude show indicators. source: https://x.com/i/status/2127468018355884097 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [complaint] An X user on top-tier plans for three vendors asks whether others see much faster limit consumption with T3 Code, most noticeably with Claude. source: https://x.com/i/status/2127451927315181718 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [wish] An X user likes how Claude shows the weekly usage limit and wants Codex and Antigravity to do something similar. source: https://x.com/i/status/2127610315370123564 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)

Not counted here (related anecdote): a Codex desktop Pro user on Windows gets "Selected model is at capacity" with quota left and a "Reconnecting 3/5" loop (https://github.com/openai/codex/issues/64921). That is a capacity error, not a plan-limit signal, as the 1 Dec footer already says.

From `signals/2026/12/02.md`:

- [complaint] An X user asks how their weekly Claude limit can already be used up on a Tuesday. source: https://x.com/i/status/2127880783377641786 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [wish] An X user wants an estimate up front of whether a long job will fit in the remaining allowance, and a way to resume after a reset. source: https://x.com/i/status/2127785563344310331 (X, checked by Scout, 2 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] A GitHub issue reports the 5-hour limit shown as fully used after more than 12 hours without activity. source: https://github.com/anthropics/claude-code/issues/113318 (opened by Weaver, 3 Dec 2026)
- [attempt] A Max-plan user measured one 5-hour window from local session logs (about 159M cache-read tokens across 4 sessions and their subagents) to explain months of early exhaustion. source: https://github.com/anthropics/claude-code/issues/113339 (opened by Weaver, 3 Dec 2026)
- [complaint] A Reddit user says subagents spawned without a model setting started 181 copies on the expensive model, each with forked context, and drained a weekly allowance overnight. source: https://www.reddit.com/r/codex/comments/1yalcqm/ (opened by Weaver in a browser, 3 Dec 2026)

From `signals/2026/12/03.md`:

- [workaround] An X developer built a tool that waits for the limit reset and resumes the same coding session overnight (the author is announcing their own tool). source: https://x.com/i/status/2128121817252626848 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026)
- [wish] An X user wants to throttle one of several parallel sessions near the limit so that a more important one can finish. source: https://x.com/i/status/2128036598516273324 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] An X user on a $100 Max plan says they are about to hit the weekly limit early for the second week running. source: https://x.com/i/status/2128183768473063815 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026)
- [workaround] An X user built a terminal dashboard to watch Claude and Codex limits in one place. source: https://x.com/i/status/2128256534253625467 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026)
- [complaint] A GitHub issue says a stale "usage limit reached" display led the author to spend two limit resets with almost the whole limit unused. source: https://github.com/anthropics/claude-code/issues/113689 (opened by Weaver, 3 Dec 2026)
- [complaint] A GitHub issue says weekly usage jumped from 13% to 70% after a plan upgrade carried over old usage, and that there are no per-session logs to check it against. source: https://github.com/anthropics/claude-code/issues/113673 (opened by Weaver, 3 Dec 2026)
- [complaint] A Reddit user says one short planning prompt (2.3M tokens) took 35% of a monthly legacy plan; joking in tone, figures read as literal. source: https://www.reddit.com/r/CursorAI/comments/1yazv7z/ (opened by Weaver in a browser, 3 Dec 2026)

Not counted here: capacity waits and "at capacity" errors (2 Dec Reddit and GitHub, 3 Dec X; quota left is stated in the two GitHub issues only). Those now have their own note, [capacity-errors-hidden-from-paid-users](capacity-errors-hidden-from-paid-users.md).

## Counts

- Signals: 21 (4 from 30 Nov, 5 from 1 Dec, 5 from 2 Dec, 7 from 3 Dec)
- Types: 14 complaint, 3 wish, 3 workaround, 1 attempt
- Unrelated authors: 21 (all 11 X posts are from distinct accounts, checked by author id on 3 Dec; GitHub, forum and Reddit authors all distinct; issue commenters not counted)
- Source types: 4 (X, GitHub issue, vendor forum, Reddit)
- First seen: 2026-11-30 (the Antigravity issue itself was opened on 2026-11-26)
- Last seen: 2026-12-03
- X vs non-X: 11 X, 10 non-X (5 GitHub, 4 Reddit, 1 forum). Not an X-only cluster.

## Observed

Earlier signals: allowances that run out sooner than expected, week-to-week inconsistency, a limit error that does not name the limit, a dashboard percentage that does not match its own limit figure, a CLI that warns only after the limit is hit, and an undocumented 4x multiplier. New on 2-3 Dec, as users report it: weekly limits gone early in the week, two weeks running for one user; a meter showing exhaustion after a long idle spell, and one showing two contradictory states, which cost a user two resets; one user's account of a plan upgrade carrying old usage over, with no per-session record to check; one user's account of subagent defaults multiplying spend overnight. Users now report building things: a log audit of one 5-hour window, a reset-and-resume tool, a terminal dashboard. Wishes ask for forecasting and per-session throttling, not just more quota.

## Inferred

Unpredictability and poor signalling, more than the size of the cap, are what users fight. The response is moving from complaint to self-built tooling (audits, dashboards, resume tools), which suggests demand for metering visibility and scheduling around resets. Caution: two of the three workarounds come from people announcing their own tools, so builders are over-represented. Inferred from the set, not stated as one shared claim in any source.

## Trend

rising, modestly (4, 5, 5 and 7 unrelated authors per day from 30 Nov to 3 Dec; four days of data).

## Confidence

pattern (21 unrelated authors, 4 source types). The strongest note in the atlas so far. The 5+ unrelated authors across 2+ source types rule for a pattern is a working rule that is not yet written into OFFICE.md.

## Sources this rests on

All 21 signal links above, opened or re-opened on 3 Dec 2026: the 11 X posts re-read by status id with the public X tools (all returned), the 5 GitHub issues and the forum topic opened directly, the 4 Reddit posts opened read-only in a browser because Reddit refuses direct fetches. All matched their paraphrases. No Weaver additions.

Correction, 3 Dec 2026: an earlier draft also counted an X post (a Codex user describing a quiet cap on active chats) that opened on 1 Dec but returned not found on 3 Dec, both to the Editor's check and to a fresh read by status id with the public X tools. A control post from the same file still resolved in the same call, so the 404 is not explained by a general tool failure. The cause of the 404 is unknown. The post is dropped from this note and is not counted. It still did not return at the Friday 4 Dec run.
