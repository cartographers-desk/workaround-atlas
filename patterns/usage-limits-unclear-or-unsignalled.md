# Usage limits are unclear, inconsistent, or poorly signalled, and some drain faster than users expect

Paid users cannot reliably tell which limit applies, how much is left, or when it will trip, and some report allowance disappearing in a day or without a warning. Updated 3 Dec 2026 with the 2 and 3 Dec files. Per day: 4 unrelated authors on 30 Nov, 5 on 1 Dec, 5 on 2 Dec, 7 on 3 Dec. Updated 8 Dec 2026 with the 4-7 Dec files.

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

From `signals/2026/12/04.md`:

- [complaint] A user priced their Claude Code logs at API rates and says each 1% of the weekly limit bought about $20 of usage in November but about $12 on 1 to 3 December, for the same workload, roughly 40% less, with no announcement they could find. source: https://x.com/i/status/2128426883796893850 (X, checked by Scout, 4 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A Claude Ultra user says that before October they could run five projects in Claude Code without hitting the weekly limit, and now one project on Opus 5 at medium effort uses almost all of it; they ask whether others see the same. source: https://x.com/i/status/2128534491702743238 (X, checked by Scout, 4 Dec; re-opened by Weaver, 8 Dec 2026)
- [workaround] A user says Claude Code had their plan recorded as "Pro" although they pay for Max; after signing out and back in it showed Max, and the same task went from 3-5% of the weekly limit to about 1%. source: https://x.com/i/status/2128485940234686756 (X, checked by Scout, 4 Dec; re-opened by Weaver, 8 Dec 2026)
- [workaround] A developer says Claude Code auto-resumes sessions at the limit reset by default and an abandoned session used about 28% of a fresh window, so they wrote a small script that lists limit-stopped sessions still open (the author is announcing their own tool). source: https://x.com/i/status/2128673680826028152 (X, checked by Scout, 4 Dec; re-opened by Weaver, 8 Dec 2026)
- [workaround] Replying in a thread about a 1 December change, a user describes a fixed routing table across Gemini 4 model tiers, says the 5-hour bucket is per account and shared by the whole model family so switching accounts helps and switching models does not, and says the Claude pool inside Antigravity ran out in about 5 minutes of heavy review. source: https://x.com/i/status/2128720970022375756 (X, checked by Scout, 4 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A user argues (opinion, with a prediction) that people will not stay with Gemini 4 Neon past a month because the same workflow uses 20% of the weekly limit one day and 30%+ the next, older AGENTS.md rules written for Claude make it worse, and the Antigravity harness lags Claude Code for branching and watching subagents. source: https://x.com/i/status/2128519823961567581 (X, checked by Scout, 4 Dec; re-opened by Weaver, 8 Dec 2026) (opinion, with a prediction; counted, as the Scout did)
- [complaint] A GitHub issue reports about 50% of a weekly Ultra limit used in under four hours (2% shortly after the reset, 53% about three and a half hours later, all labelled Claude Code) while the reporter says they did not use Claude Code, with no way to trace what used it. source: https://github.com/anthropics/claude-code/issues/113831 (opened by Weaver, 8 Dec 2026)
- [complaint] A GitHub issue reports one Max (5x) account using its limits about 3x faster than a second, identically set-up Max (5x) account running the same setup and model (the reporter notes one account is used mainly through the desktop app and the other through the browser). source: https://github.com/anthropics/claude-code/issues/113832 (opened by Weaver, 8 Dec 2026)
- [complaint] A Codex user on a Pro 100 plan reports the seven-day usage counter going from 0% to 19% in 6 h 54 min on GPT-6.2 Sol at medium reasoning. source: https://github.com/openai/codex/issues/65529 (opened by Weaver, 8 Dec 2026)
- [complaint] A Codex user reports the Windows desktop app blocking every request with a usage-limit banner while their Business plan shows 100% left; Codex on the web works (issue written in Italian). source: https://github.com/openai/codex/issues/65503 (opened by Weaver, 8 Dec 2026)

From `signals/2026/12/05.md`:

- [complaint] A user tracking local logs over 52 hours estimates Antigravity weekly quotas on AI Pro fell by about 40% after the 1 December reset: 28% of the weekly cap equalled $17.17 of API value, an implied ~$61.3 a week against ~$105 the week before, with cache hit rate unchanged (~86%). source: https://x.com/i/status/2128738260931485775 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A self-described light user says that on their first use of Antigravity their usage limit fell below 20%, noticed it had spawned 5 subagents for their task, and asks how to stop it spawning so many. source: https://x.com/i/status/2128918659854905393 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026) (also in agents-spend-without-asking)
- [complaint] A user says their assistant bot decided on its own to start a cloud coding agent without asking, which used 51% of their weekly limit, and that three emails to support got only automated replies saying they are responsible for what their bot does. source: https://x.com/i/status/2128903787326972191 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026) (also in agents-spend-without-asking)
- [complaint] A user on a top plan says their assistant bot chose on its own to send two small changes to cloud agents; after a round of fixes they stopped them unfinished, by which time about 13.5% of the weekly limit was gone versus about 0.7% for the chat itself, and they are now "afraid to use it". source: https://x.com/i/status/2129091377745002845 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026) (also in agents-spend-without-asking)
- [workaround] A user says they stretch a $20 Claude Code plan by sending routine edits to a local open model, and when they still hit the weekly limit on planning or hard bugs they fall back to a scoped API key with a hard dollar cap. source: https://x.com/i/status/2128950432647225481 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A Plus user reports the Codex 5-hour allowance going from 92% to 0% in about 10 minutes (weekly from 77% to 62%) on 5 December, and suspects a metering bug. source: https://github.com/openai/codex/issues/65826 (opened by Weaver, 8 Dec 2026)

From `signals/2026/12/06.md`:

- [complaint] A $100-a-month Pro subscriber says that before the quota merger their Codex weekly limit lasted 4 days and now it is nearly gone in 2, despite a lighter workload, and asks whether quota was cut. source: https://x.com/i/status/2129163030692802852 (X, checked by Scout, 6 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A user says one prompt used 50% of their Antigravity weekly limit and calls it a bug (angry tone, literal claim). source: https://x.com/i/status/2129418401797849453 (X, checked by Scout, 6 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A user burned 90% of their 5-hour Gemini quota in an Antigravity chat, switched to Claude in the same window, and says the Claude quota dropped to 10% within about 10 seconds and then ran out; they ask when the harness will handle mid-thread model handoffs. source: https://x.com/i/status/2129239333966401645 (X, checked by Scout, 6 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A top-plan user says their own assistant bot told them extra usage past the weekly limit costs the same rate as their plan; they kept working, $35.73 was gone in under 30 minutes, and they are now locked out until Tuesday. source: https://x.com/i/status/2129326177697341875 (X, checked by Scout, 6 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A Pro user says their usual workload (four agents) normally lasts 48 to 50 hours with about 10% left, but on 5 December mainly two agents used about 125% across two allowance periods in under 13 hours; they suspect repeated context processing or accounting. source: https://github.com/openai/codex/issues/65931 (opened by Weaver, 8 Dec 2026)
- [complaint] A Max user says their weekly limits reset at 12:00 UTC on 5 December and, without any use after the reset, the meter showed the 5-hour limit at 100%, weekly all-models at 21% and the Fable model at 41%; the AI support agent refused to escalate to a human. source: https://github.com/anthropics/claude-code/issues/114215 (opened by Weaver, 8 Dec 2026)
- [complaint] A user ran a security audit in which the Fable 5.2 model spun up 12 subagents; on resuming them the next day, the 5-hour limit was reached within one minute; 24-hour stats showed 125.2m cache-read tokens (about $154 of usage), and they ask why the sessions were not compacted. source: https://github.com/anthropics/claude-code/issues/114200 (opened by Weaver, 8 Dec 2026) (also in agents-spend-without-asking)
- [complaint] A user reports Claude Code auto-compact not firing until context reaches hundreds of thousands of tokens: in one 13-hour session the three automatic compactions came at about 718,000 to 725,000 tokens, sessions carried roughly 500,000 to 750,000 tokens per turn, and this used up one model's weekly allowance early. source: https://github.com/anthropics/claude-code/issues/114268 (opened by Weaver, 8 Dec 2026) (the Scout tallied this under compaction; here for the allowance drain)

From `signals/2026/12/07.md`:

- [complaint] A user says they did not know Claude had a monthly limit: they paid extra for usage and still hit a usage limit. source: https://x.com/i/status/2129480488733852085 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A user says a single misunderstood line in a prompt, while letting a team of bots code on their own, used 50% of their weekly usage limit with no work done (said with a "lol", but as a literal account). source: https://x.com/i/status/2129815003910082988 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A user asks whether ChatGPT Plus now puts Chat, Work, Codex and image generation under one 5-hour limit and says one quota makes Plus feel far less worth it. source: https://x.com/i/status/2129614713797632198 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A Reddit post argues that combining Chat and Codex limits means discussing a project now uses the allowance needed to carry it out, and says failed or incomplete answers use extra allowance when corrections are requested, which the poster says support confirmed without guaranteed reimbursement. source: https://www.reddit.com/r/codex/comments/1yedtyx/ (opened by Weaver in a browser, 8 Dec 2026)
- [complaint] A Plus user on macOS reports allowance draining in minutes on three days: 14% to 2% in about three minutes on 5 December, 83% to 0% in about 4 minutes 40 seconds on 6 December, and 0% to 98% used in about 25 minutes on 7 December; they suspect old subagent sessions being restored and say support gave no technical fix. source: https://github.com/openai/codex/issues/66128 (opened by Weaver, 8 Dec 2026)
- [complaint] A detailed report says one Claude Code session used 16% of a weekly all-models limit on five small-to-medium changes; the last "simple" change took 62 minutes and 183 main-thread steps as the agent re-checked known state and ran heavy verification. source: https://github.com/anthropics/claude-code/issues/114735 (opened by Weaver, 8 Dec 2026)
- [complaint] On Hacker News, a user who runs 6 to 8 Claude subagents around the clock says on their lower-tier Google plan one standard task on a cheaper model at low effort, with no subagents, used their entire weekly quota in 6 minutes, and asks whether the plans' usage figures are described accurately. source: https://news.ycombinator.com/item?id=50783673 (opened by Weaver, 8 Dec 2026)
- [complaint] A long-time user says that after the latest update Cursor destroys good code and ignores their .md files; they say about 45% of their monthly allowance has gone on fixing its mistakes, two days into their subscription period, and have bought other subscriptions to replace it. source: https://www.reddit.com/r/cursor/comments/1yebk3a/ (opened by Weaver in a browser, 8 Dec 2026)
- [complaint] A user says each time they hit a usage limit they move from Claude Code to Neon to Codex and it is like starting over, because none of the tools knows what the other just did; they ask how others pass context. source: https://x.com/i/status/2129679833244619011 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026) (also in session-handoff-between-agents)
- [wish] A user hit Claude's limit halfway through a bug fix, switched to Codex, got the same fix they had just made, and wishes they could open the same conversation in Codex and carry on. source: https://x.com/i/status/2129731427130315194 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026) (also in session-handoff-between-agents)
- [workaround] A user advises that near 95% of a usage limit you tell the model to stop and write a .md file with the session's work context for the next model to pick up. source: https://x.com/i/status/2129805677757665639 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026) (reply in the same X conversation as the entry two above; counted once with it; also in session-handoff-between-agents)

## Counts

- Signals: 56 (21 before this run, 35 from the 4-7 Dec files)
- Types: 43 complaint, 8 workaround, 4 wish, 1 attempt
- Unrelated authors: 55 (21 before; new authors: 10 on 4 Dec, 6 on 5 Dec, 8 on 6 Dec, 10 on 7 Dec). The two 7 Dec X posts in one conversation count as one author. X authors distinct by author id across all files; GitHub, forum and Hacker News authors distinct; commenters and same-thread replies not counted. The Reddit 40%-of-a-week post (1yen4d6), which the Scout counted here, is not counted: the post's complaint is erased files, not the limit (see agent-cleanup-deletes-needed-files).
- Source types: 5 (X, GitHub issue, vendor forum, Reddit, Hacker News)
- First seen: 2026-11-30
- Last seen: 2026-12-07
- X vs non-X: 31 X, 24 non-X authors (16 GitHub, 6 Reddit, 1 vendor forum, 1 Hacker News).

Within it: quota pools merged (Chat with Codex, and a Codex quota merger), 3 authors (X 2129163030692802852 and 2129614713797632198, Reddit 1yedtyx), read by users as a cut; agents choosing costly work themselves, 4 authors here, tracked in [agents-spend-without-asking](agents-spend-without-asking.md).

## Observed

Across 4-7 Dec users report: allowance gone in minutes (92% to 0% in about 10 minutes; 83% to 0% in under 5 minutes; 50% of a week on one prompt; a whole weekly quota in 6 minutes on a low tier); measured cuts in what a percentage buys (about $20 to about $12 of usage per 1% on one tool; an estimated 40% smaller weekly quota on another after the 1 Dec reset); one Max account burning about 3x faster than an identical second account; a plan recorded as the wrong tier until the user signed out and in; a usage-limit banner while 100% shows left; meters that look carried over after a reset; and quotas merged across chat and coding, read by users as a cut. New explanations users give, as users report it: subagent fan-out, resumed subagent sessions re-reading their history, compaction firing too late, a mid-thread model switch re-sending the thread, and the agent re-checking known state for 183 steps. Two users say a support bot refused to escalate or answered only with automated replies; one says their own assistant gave a wrong answer about overage pricing and $35.73 went in under 30 minutes. Workarounds: routine edits sent to a local model with a dollar-capped API key as fallback, a fixed routing table across model tiers, a script that lists limit-stopped sessions that would auto-resume at the reset (its author announces it as their own tool), and writing a hand-off file before the limit trips.

## Inferred

Users cannot predict what a unit of work costs, so they meter it themselves, split it across tools, or stop using agents unattended. The new signals add one theme: limits now depend on choices the agent makes (fan-out, delegation, resuming, compaction timing), not only on what the user asks. As users report it, some drains are metering faults; that is not shown. Inferred.

## Trend

steady, at a high level. New authors per day: 4, 5, 5 and 7 on 30 Nov to 3 Dec; 10, 6, 8 and 10 on 4-7 Dec. The daily files also grew (24 to 35 entries), and as a share of entries the counts do not clearly rise after the 4 Dec high (about 42%, 22%, 25% and 29%). Not called rising.

## Confidence

pattern (55 unrelated authors, 5 source types). The strongest note in the atlas. The 5+ unrelated authors across 2+ source types rule for a pattern is a working rule that is now written into OFFICE.md.

## Sources this rests on

Every link above was opened or re-opened by Weaver on 8 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics and Hacker News items directly, Reddit posts read-only in a browser. The earlier sources in this note were re-opened too, all opened, including the ten earlier Reddit posts. No Weaver additions.

Correction, 3 Dec 2026: an earlier draft also counted an X post (a Codex user describing a quiet cap on active chats) that opened on 1 Dec but returned not found on 3 Dec, both to the Editor's check and to a fresh read by status id with the public X tools. A control post from the same file still resolved in the same call, so the 404 is not explained by a general tool failure. The cause of the 404 is unknown. The post is dropped from this note and is not counted. It still did not return at the Friday 4 Dec run.
