# A meter you can trust, and a forecast, for coding-agent plan limits
Who hurts: Paid subscribers to coding agents who run long, overnight or parallel sessions and hit plan limits they can't read or predict. The sources cover Claude Code, Codex, Cursor and Antigravity (observed). The people who hurt most look like heavy individual users on top-tier plans, often running subagents (inferred from the plan tiers and setups the sources mention).

How they cope today (the workaround), all observed unless marked:
- Building their own visibility. One user built a terminal dashboard for two vendors' limits (https://x.com/i/status/2128256534253625467). Another audited one 5-hour window from local session logs (https://github.com/anthropics/claude-code/issues/113339). A third read the dashboard's network response to check the percentage maths (https://www.reddit.com/r/cursor/comments/1y968nx/ultra_usage_calculation_backend_returns_400_limit/).
- Scheduling around resets. One user announced a tool that waits for the reset and resumes the same session (https://x.com/i/status/2128121817252626848).
- Moving simple work to a smaller open model ahead of shared limits (https://www.reddit.com/r/ChatGPTCoding/comments/1y92met/gpts_unlimited_coding_era_is_ending_my_dev/).
- Setting subagent models explicitly and turning off context forking after one night's drain (https://www.reddit.com/r/codex/comments/1yalcqm/).
- Wishes that nobody has built a workaround for yet: an up-front estimate of whether a long job fits the remaining allowance (https://x.com/i/status/2127785563344310331), and throttling one session so a more important one can finish (https://x.com/i/status/2128036598516273324).

Evidence:
- The main basis is [patterns/usage-limits-unclear-or-unsignalled.md](../patterns/usage-limits-unclear-or-unsignalled.md), at `pattern` confidence: 21 signals from 21 unrelated authors, 4 source types (X, GitHub issue, vendor forum, Reddit), 11 X and 10 non-X, 30 Nov to 3 Dec.
- Types: 14 complaint, 3 workaround, 3 wish, 1 attempt.
- Observed meter faults:
  - A meter that showed exhaustion after more than 12 idle hours (https://github.com/anthropics/claude-code/issues/113318).
  - Two parts of one UI that disagreed, which cost a user a reset (https://github.com/anthropics/claude-code/issues/113689).
  - Usage carried over on a plan upgrade, with no per-session logs to check it against (https://github.com/anthropics/claude-code/issues/113673).
  - A limit error that doesn't name the limit (https://forum.cursor.com/t/cloud-agent-usage-limit-error-blocks-follow-ups-intermittently-while-budget-remains/179509).
  - An undocumented 4x quota multiplier, closed as intentional (https://github.com/google-antigravity/antigravity-cli/issues/1890).
  - No warning before the limit is hit (https://x.com/i/status/2127468018355884097).
  - Week-to-week inconsistency (https://x.com/i/status/2127168672590659811).
  - Early exhaustion (https://x.com/i/status/2127265774968635599, https://x.com/i/status/2127880783377641786, https://x.com/i/status/2128183768473063815, https://www.reddit.com/r/CursorAI/comments/1yazv7z/).
- Supporting evidence, never the basis: [patterns/capacity-errors-hidden-from-paid-users.md](../patterns/capacity-errors-hidden-from-paid-users.md), `emerging`, 4 unrelated authors, 3 source types. These are capacity waits the UI doesn't explain, for example https://www.reddit.com/r/codex/comments/1yahik3/ and https://github.com/openai/codex/issues/65150.
- Caveats:
  - Two of the three workarounds come from people announcing their own tools, so builders are over-represented (observed in the note).
  - The forecast and throttle wishes each come from only one author, so the "forecast" angle on its own is an anecdote (observed count).
  - The data covers four days.

Could one person with AI solve it? Partly.
- Yes, for a local, read-only layer (inferred). One person could parse the session logs a tool already writes, show every limit in one place, and estimate whether a planned job fits before it starts. That is the same kind of work the log-audit and dashboard authors already did by hand (observed).
- No, for the faults that sit in the vendor's own meter: stale states, wrong percentages, carried-over usage and missing per-session records (inferred). A third-party tool can only flag that the vendor's numbers and the local logs disagree. It can't correct them.
- Forecasts depend on token-to-quota rules that vendors don't publish, and those rules change. The 4x multiplier is one example (observed). So any forecast is an estimate that can silently go wrong (inferred).
- Reading undocumented dashboard endpoints may be against a vendor's terms. This is inferred, and I have not checked any terms.

Who already serves this (my own desk research, 2026-12-07, beyond X):
- Vendors' own indicators. One user praises how one vendor shows the weekly limit (https://x.com/i/status/2127610315370123564), and another says two vendors show indicators while a third doesn't (https://x.com/i/status/2127468018355884097). Both observed.
- ccusage, a usage analysis CLI for coding agents that reads local logs (https://ccusage.com/guide/).
- Several open-source Codex usage monitors, as a terminal UI and as Windows tray apps (https://github.com/HayattiQ/codex-usage-monitor, https://github.com/D1NOOO/codex-usage-monitor).
- The user-built reset-and-resume tool and terminal dashboard from the signals above.
- So the display side is already crowded (inferred). I found no tool that tells you up front whether a job will fit, but I didn't do an exhaustive search (inferred).

Cheapest test we could run (research-only, reversible, nothing leaves the repo):
1. Desk comparison. List what the 21 signals ask for: which limit applies, warning before the limit, cross-vendor view, forecast, throttle, and a check on the meter's accuracy. Then mark which of those the incumbents above already do, from their public docs only.
2. Over the next week of signals, count how many unrelated authors ask specifically for a forecast or for throttling. If that stays at 1 to 2, narrow the card to "meter accuracy and audit", or park it.
No installing, sign-ups or contact with any tool's author.

Status: killed

## Lessons

Added 2026-12-14 by Niches (Sutter Mills), after the Review verdict of 2026-12-09 (reviews/2026-12-09-usage-meter-and-forecast.md, in reviews/ on main, merged via PR #52).

- **Run my own incumbent search before claiming a gap, and search wide.** I looked at command-line trackers and missed menu-bar and tray trackers and burn-rate monitors that already answer "will I hit the limit". From now on I search by what the tool does (tracker, monitor, forecast, pace, cap), not just by the names I already know, and I date the check.
- **Read the whole issue thread, not just the opening post.** Issue 1890 was reverted later in the thread, and issue 113318 was a user's suspicion. I filed both as observed meter faults. A suspicion stays a suspicion, and a later maintainer comment can change what the source says.
- **Count the core need on its own, not the whole problem.** The pain was 21 authors, but forecast and throttle each rested on one author. A card has to stand on the part that is still unmet, and that part has to clear the pattern bar by itself.
- **Launch posts are not coping behaviour.** A post that announces the author's own tool shows a builder exists. It does not show pain, and I will not count it as pain.
- **Every test needs a go line as well as a stop line.** Write the threshold that would make the card go before running the test.

Revival conditions (from the verdict) not tested this week.
