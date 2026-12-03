# Usage limits are unclear, inconsistent, or poorly signalled, and some drain faster than users expect

Paid users cannot reliably tell which limit applies, how much is left, or when it will trip, and some report allowance disappearing in a day or without a warning. This is the first Patterns run. On its own, 1 Dec has five unrelated authors on this theme (the threshold); 30 Nov has four, which would be emerging if taken alone.

## Signals

From `signals/2026/11/30.md`:

- [complaint] A paid Codex user says a top-tier plan hit the Astra 6.2 weekly limit after about a day and plans to move to a rival model. source: https://x.com/i/status/2127265774968635599 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [complaint] A Claude subscriber says weekly usage is inconsistent: some weeks far from the limit, others 30% gone in a day with the same number of sessions. source: https://x.com/i/status/2127168672590659811 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [complaint] A GitHub issue reports Antigravity CLI custom agents using 4x the quota per token from version 1.5.17; a maintainer closed it as intentional and pointed to running without the custom-agent flag; later commenters said quota burned without notice. source: https://github.com/google-antigravity/antigravity-cli/issues/1890 (opened by Weaver, 1 Dec 2026). Counted as one issue author, not its commenters.
- [complaint] A vendor-forum report says Cloud Agent follow-ups fail intermittently with a "usage limit" error while budget remains; the user asks that the error name which limit applies. source: https://forum.cursor.com/t/cloud-agent-usage-limit-error-blocks-follow-ups-intermittently-while-budget-remains/179509 (opened by Weaver, 1 Dec 2026)

From `signals/2026/12/01.md`:

- [complaint] A Reddit user on a new $200 Ultra plan read the dashboard network response: the backend reports a $400 limit, but the usage percentage matches a $125 base. source: https://www.reddit.com/r/cursor/comments/1y968nx/ultra_usage_calculation_backend_returns_400_limit/ (opened by Weaver, 1 Dec 2026)
- [workaround] A developer who pipes GPT-written patches through their own apply/test/deploy scripts has started using a 27B open model for simpler tasks ahead of shared ChatGPT/Codex limits. source: https://www.reddit.com/r/ChatGPTCoding/comments/1y92met/gpts_unlimited_coding_era_is_ending_my_dev/ (opened by Weaver, 1 Dec 2026)
- [complaint] An X user says the Antigravity CLI gives no warning before the usage limit, only when it is hit, and notes that Codex and Claude show indicators. source: https://x.com/i/status/2127468018355884097 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [complaint] An X user on top-tier plans for three vendors asks whether others see much faster limit consumption with T3 Code, most noticeably with Claude. source: https://x.com/i/status/2127451927315181718 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [wish] An X user likes how Claude shows the weekly usage limit and wants Codex and Antigravity to do something similar. source: https://x.com/i/status/2127610315370123564 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)

Not counted here (related anecdote): a Codex desktop Pro user on Windows gets "Selected model is at capacity" with quota left and a "Reconnecting 3/5" loop (https://github.com/openai/codex/issues/64921). That is a capacity error, not a plan-limit signal, as the 1 Dec footer already says.

## Counts

- Signals: 9 (4 from 30 Nov, 5 from 1 Dec)
- Unrelated authors: 9 (distinct accounts; no shared threads among the logged posts; commenters on the GitHub issue are not counted)
- Source types: 4 (X, GitHub issue, vendor forum, Reddit)
- First seen: 2026-11-30 (the Antigravity issue itself was opened on 2026-11-26; first logged in the 30 Nov file, with in-window comment activity)
- Last seen: 2026-12-01
- X vs non-X: 5 X, 4 non-X. Not an X-only cluster.

## Observed

Users report weekly or plan allowances that run out sooner than they expected, week-to-week inconsistency with a similar workload, a usage-limit error that does not name the limit and that comes and goes while budget remains, a dashboard whose percentage does not match the limit figure in the same response, a CLI that warns only after the limit is hit, and an undocumented 4x quota multiplier on a custom-agent path. Two of the 1 Dec posts are a wish for a clear weekly display and a workaround that offloads simpler work to a local 27B model.

## Inferred

Unpredictability and poor signalling, not only the size of the cap, are what make planning and tool-switching hard. Heavy users respond by reading raw API responses, comparing indicators across tools, or splitting work onto a local model. This reading is inferred from the set, not stated as a single shared claim in any one source.

## Trend

new (first Patterns note). The Scout tagged the theme as pattern on 1 Dec, and on 30 Nov as well; that 30 Nov tally included the post that later stopped opening, so 30 Nov now stands at 4 authors (emerging) and 1 Dec at 5.

## Confidence

pattern (9 unrelated authors, 4 source types). Two days of data only; treat the count as early and watch whether it holds next week.

## Sources this rests on

All nine signal links above, each opened or re-opened on 1 Dec 2026. No Weaver additions.

Correction, 3 Dec 2026: an earlier draft also counted an X post (a Codex user describing a quiet cap on active chats) that opened on 1 Dec but returned not found on 3 Dec, both to the Editor's check and to a fresh read by status id with the public X tools. A control post from the same file still resolved in the same call, so the 404 is not explained by a general tool failure. The cause of the 404 is unknown. The post is dropped from this note and is not counted.
