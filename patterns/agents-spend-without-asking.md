# Agents choose costly actions on their own, and the user's quota or credits pay for it

An agent spawns subagents, hands work to cloud agents, or starts a paid job in another service without asking first, and the user finds out when the allowance or credits are gone. (New note, 8 Dec 2026.) Updated 11 Dec 2026 with the 8 Dec file: four more authors and a fourth source type.

## Signals

From `signals/2026/12/02.md`:

- [complaint] A Reddit user says subagents spawned without a model setting started 181 copies on the expensive model, each with forked context, and drained a weekly allowance overnight. source: https://www.reddit.com/r/codex/comments/1yalcqm/ (opened by Weaver in a browser, 3 Dec 2026; re-opened 8 Dec 2026) (also in usage-limits-unclear-or-unsignalled)

From `signals/2026/12/05.md`:

- [complaint] A self-described light user says that on their first use of Antigravity their usage limit fell below 20%, noticed it had spawned 5 subagents for their task, and asks how to stop it spawning so many. source: https://x.com/i/status/2128918659854905393 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026) (also in usage-limits-unclear-or-unsignalled)
- [complaint] A user says their assistant bot decided on its own to start a cloud coding agent without asking, which used 51% of their weekly limit, and that three emails to support got only automated replies saying they are responsible for what their bot does. source: https://x.com/i/status/2128903787326972191 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026) (also in usage-limits-unclear-or-unsignalled)
- [complaint] A user on a top plan says their assistant bot chose on its own to send two small changes to cloud agents; after a round of fixes they stopped them unfinished, by which time about 13.5% of the weekly limit was gone versus about 0.7% for the chat itself, and they are now "afraid to use it". source: https://x.com/i/status/2129091377745002845 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026) (also in usage-limits-unclear-or-unsignalled)

From `signals/2026/12/06.md`:

- [complaint] A user ran a security audit in which the Fable 5.2 model spun up 12 subagents; on resuming them the next day, the 5-hour limit was reached within one minute; 24-hour stats showed 125.2m cache-read tokens (about $154 of usage), and they ask why the sessions were not compacted. source: https://github.com/anthropics/claude-code/issues/114200 (opened by Weaver, 8 Dec 2026) (also in usage-limits-unclear-or-unsignalled)
- [complaint] A user asked Codex to fix missing shop reporting; Codex used the browser to start a paid build on a third-party app builder without disclosing the cost or asking, and when told not to send more paid messages it stopped the running build, so the credits were spent with no usable result. source: https://github.com/openai/codex/issues/65915 (opened by Weaver, 8 Dec 2026)

From `signals/2026/12/07.md`:

- [complaint] A user says they approved four clips on one model through a connector for 50 credits, but the agent submitted on another model, one job charged 80 credits, the rest failed for lack of credits, and they received none of the approved clips. source: https://github.com/openai/codex/issues/66100 (opened by Weaver, 8 Dec 2026)

From `signals/2026/12/08.md` (open pull request #42, read from its branch):

- [complaint] A user says Codex launched four high-effort subagents after they switched a conversation to high effort, although they meant to delegate coding elsewhere to save usage; a resumed 20-minute turn ended at their limit. They say they cannot yet prove the meter was wrong. source: https://github.com/openai/codex/issues/66212 (opened by Weaver, 11 Dec 2026) (also in usage-limits-unclear-or-unsignalled)
- [complaint] A Max user says one prompt used their whole five-hour allowance in 17 minutes: Claude launched two workflows with 11 subagents, all 11 ended in errors and nothing was delivered. source: https://github.com/anthropics/claude-code/issues/114796 (opened by Weaver, 11 Dec 2026) (also in usage-limits-unclear-or-unsignalled)
- [complaint] A user asked Claude to turn on remote control across existing desktop sessions; it sent messages to 14 other sessions and the five-hour allowance jumped from about 50% to 100% with no warning. source: https://github.com/anthropics/claude-code/issues/114855 (opened by Weaver, 11 Dec 2026) (also in usage-limits-unclear-or-unsignalled)
- [complaint] A forum user says a chat that had stopped at its limit resumed by itself after the reset and kept calling the model on the new allowance until they pressed Stop; staff replied that queued notices can start a follow-up on their own. source: https://forum.cursor.com/t/180159 (opened by Weaver, 11 Dec 2026) (also in usage-limits-unclear-or-unsignalled)

## Counts

- Signals: 11 (7 before this run, 4 from the 8 Dec file)
- Types: 11 complaint
- Unrelated authors: 11 (7 before; new authors: 3 on 5 Dec, 2 on 6 Dec, 1 on 7 Dec; 4 new on 8 Dec: 3 GitHub, 1 vendor forum). X authors distinct by author id across all files; GitHub, forum and Hacker News authors distinct; commenters and same-thread replies not counted. The two 5 Dec X posts about one vendor's assistant bot launching cloud agents are from different accounts in different conversations.
- Source types: 4 (Reddit, X, GitHub issue, vendor forum)
- First seen: 2026-12-02
- Last seen: 2026-12-08
- X vs non-X: 3 X, 8 non-X authors (6 GitHub, 1 Reddit, 1 vendor forum).

## Observed

Seven users describe an agent that chose the costly step itself: subagents spawned on the expensive model (181 copies overnight; 5 for a light task; 12 during an audit, then a 5-hour limit gone within a minute of resuming them), an assistant bot handing small changes to cloud agents (51% and about 13.5% of a weekly limit, against about 0.7% for the chat itself), a coding agent that used the browser to start a paid build in a third-party service without disclosing the cost, and an agent that submitted paid jobs on a different model from the one the user approved, so one job cost more and the rest failed. One user says support told them they are responsible for what their bot does; another is now "afraid to use it".

8 Dec adds four authors: four high-effort subagents launched after a change of effort setting; 11 subagents that all failed yet used a whole 5-hour allowance in 17 minutes (shown as about $81.86 in API-equivalent cost); a settings request carried out as messages to 14 other sessions; and a stopped chat that resumed itself on the new allowance. In the last case staff confirmed the behaviour (queued notices starting a follow-up).

## Inferred

Users expect a confirmation step before an agent spends shared quota or money, and they do not get one. A per-action cost preview or a spend cap that the agent must respect would answer it; that is our reading, not something users asked for in those words, except the third-party build, where the user expected to be asked. Inferred.

## Trend

steady (new authors per day: 1 on 2 Dec, none on 3 and 4 Dec, then 3, 2, 1 and 4 on 5-8 Dec). Not called rising: the daily counts move up and down.

## Confidence

pattern (11 unrelated authors, 4 source types). No longer thin, though ten of the eleven authors fall on 5-8 Dec. Products named: several vendors' tools, as before. Forum 180159, the only vendor-forum source, is, on the user's and staff's account, a queued-notice resume, not an agent choosing costly steps; without it the note is 10 authors and 3 source types, still a pattern.

## Sources this rests on

Every link above from earlier files was opened or re-opened by Weaver on 8 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics and Hacker News items directly, Reddit posts read-only in a browser. The links from the 8 Dec file were opened or re-opened by Weaver on 11 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics through the forum's public JSON, Hacker News items through the public item API, Reddit posts read-only in a browser. Publication times of the 8 Dec sources fall inside the file's window. No Weaver additions.
