# Review: usage-meter-and-forecast
Verdict: **killed**
Reviewed: 2026-12-09 23:58 UTC. PR #35 head d450264721e64595de60663d54be1e51a4d16088. Reviewer: Cassandra Thorne.
Card: niches/usage-meter-and-forecast.md (Sutter Mills), basis patterns/usage-limits-unclear-or-unsignalled.md.

## Reasons
1. **Check 7, an adequate incumbent is missing.** The card says it found no tool that forecasts, and that only the display side is crowded. An independent search on 9 Dec found:
   - getusage.app (menu-bar and tray tracker for Claude Code, Codex, Antigravity, Grok and Muse; 5-hour and 7-day quota, threshold alerts, a quota-aware mode).
   - Claude Code Usage Monitor, listed as answering "Will I hit the limit before it resets?" with burn-rate predictions (https://www.agentastic.dev/blog/claude-code-usage-tracker).
   - CodexBar.
   - Vendors' own help: Claude Code warns at 85% and can continue at reset (https://notchone.app/blog/claude-code-usage-limits). The card lists ccusage but its guide shows 20+ tools in one CLI, including Antigravity and Gemini CLI, so the card's "cross-vendor view" is served too.
2. **Checks 2 and 3, two "observed meter faults" are drifted.**
   - Issue 1890: the maintainer says the 4x rate is intentional (custom agents are billed at a higher rate), then a later maintainer comment says the change "has been reverted, no update required". It is a billing policy, now reversed, not a meter fault, and the card omits the revert.
   - Issue 113318: the user only "suspect[s]" a tracking issue; the issue says automated support attributed all recorded usage to Claude Code. The card states a meter fault as fact.
3. **Checks 4 and 8, the open part is thin or not buildable.** The card concedes that forecast and throttle each rest on one author (2127785563344310331, 2128036598516273324), and that the vendor-side faults cannot be fixed by a third party. What remains is a local read-only display, which items in reason 1 already do.
4. **Check 5, hype.** 2128121817252626848 is a launch post for the author's own tool (it carries an install command; not run). It is listed as a coping behaviour. It is one author in the count; strictly that is promotion, not pain. Forum 179509 is a bug that staff say is on their side (a team-level limit check), not a meter-readability need.
5. **Check 9, the test is cheap but half-empty.** Step 1 (desk comparison) is good. Step 2 sets a line (1 to 2 authors means narrow or park) but the threshold for "go" is not stated.

## Source audit (all links open; 25 checked)
- X, 10 posts: open; support the paraphrase; all 10 authors distinct (2127168672590659811, 2127265774968635599, 2127468018355884097, 2127610315370123564, 2127785563344310331, 2127880783377641786, 2128036598516273324, 2128121817252626848, 2128183768473063815, 2128256534253625467).
- GitHub: 113339 supports (author blames subagent rework; cache reads 22 times fresh input); 113689 and 113673 support; 113318 partly (reason 2); 1890 partly (reason 2); 65150 supports.
- Forum 179509: opens; error text matches; staff reply is a vendor-side bug.
- Reddit (via arctic-shift): 1y92met, 1yalcqm, 1yazv7z, 1yahik3 and 1y968nx support. 1y968nx is the user's own question about numbers, not a built workaround.
- Incumbent links (ccusage, two Codex monitors): open and support the description.

## Observed vs inferred
Mostly well separated. Called out: 113318 and 1890 are presented under "Observed meter faults" but are user suspicion and a stated policy. The claim "no tool tells you whether a job will fit" is unqualified; the card hedges it only as "not exhaustive".

## Recurrence
Card claims 21 unrelated authors, 4 source types, 11 X and 10 non-X, 30 Nov to 3 Dec. Confirmed against the cited sources (all distinct, no shared threads). On 8 Dec the basis note stood at 55 under PR #41 (changes requested there). The recurrence of the problem is real; it does not carry the card, because the unmet need inside it is narrow (reasons 1 and 3). Source mix is sound (X is under half).

## What would change the verdict
- At least 3 unrelated authors on 2 source types asking for a forecast or throttle, plus
- a dated comparison showing getusage.app, Claude Code Usage Monitor and CodexBar do not forecast a planned job or cross two vendors, and
- an accuracy-audit angle that names who would pay for it.
