# Context does not survive compaction, session ends or tool switches, so users keep their own record outside the agent

When compaction runs, a session dies, a limit trips or work moves to another agent, decisions and dead ends are lost, and users write hand-off notes, ledgers or shared documents themselves, or carry results between agents by hand. (Statement widened on 3 Dec 2026; the slug is unchanged.) Updated 8 Dec 2026 with the 5-7 Dec files: more non-X sources, built-in agent memory now named as part of the problem, and the first measurement of what compaction loses. Updated 11 Dec 2026 with the 8 Dec file: compaction dropping state the user relied on, and memory scoped too narrowly or remembered too much.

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

From `signals/2026/12/05.md`:

- [complaint] A GitHub issue (angry tone) reports that a Claude Code update turned on auto-compact at 400k tokens by default even though the user had auto-compact disabled. source: https://github.com/anthropics/claude-code/issues/114021 (opened by Weaver, 8 Dec 2026)
- [wish] A feature request says that once a session runs on overage, Claude Code drops to the five-minute prompt cache and stops compacting idle sessions, so a long session left overnight re-sends its whole context uncached on the next turn; it asks for a choice of cache length and idle compaction on overage. source: https://github.com/anthropics/claude-code/issues/113956 (opened by Weaver, 8 Dec 2026)

From `signals/2026/12/06.md`:

- [wish] A developer wishes Claude Code and Codex remembered why a solution was rejected (why not that database, why keep that ugly function), saying half the context of a mature codebase is decisions that never reach the code. source: https://x.com/i/status/2129122248904601995 (X, checked by Scout, 6 Dec; re-opened by Weaver, 8 Dec 2026)
- [workaround] A user says their agents used to start every session as a blank slate, so for seven months they have run a shared git repository as memory for two agent tools across 6 machines: a start hook pulls, a stop hook commits, each session writes a journal entry and mistakes become lessons; they report 5,800+ commits, about 830 journal entries and 99 lessons. (First post of a promised series.) source: https://x.com/i/status/2129430380411527570 (X, checked by Scout, 6 Dec; re-opened by Weaver, 8 Dec 2026)
- [workaround] On Hacker News (thread on agent memory), a commenter says their enthusiasm for built-in agent memory lasted about a week; they now keep a dated, unstructured "lab notebook" repo the agents are told to treat as junk, one harness for all models to standardise transcripts, and a cheap classifier to search past session history when compaction made the model forget something. source: https://news.ycombinator.com/item?id=50780543 (opened by Weaver, 8 Dec 2026)
- [complaint] In the same Hacker News thread, another commenter calls Claude's built-in memory "a disaster" on large projects: it stored things it could work out on the spot and ended up injecting about 50Kb of memories into each session, so their only memory is now a rule that no memories are allowed. source: https://news.ycombinator.com/item?id=50779783 (opened by Weaver, 8 Dec 2026) (same Hacker News thread as the entry above; counted once with it)
- [complaint] A user reports that in a long work conversation the model progressively lost the established goal, completed steps and explicit constraints, reopened settled decisions and added unneeded work, so they had to keep reminding it. source: https://github.com/openai/codex/issues/65865 (opened by Weaver, 8 Dec 2026)
- [workaround] A user ran two Claude Code sessions as peers on one project for four days, sharing one GPU, coordinating through an append-only "dead drop" file and named locks, each in its own worktree; it "worked very well" and they ask for it built in. source: https://github.com/anthropics/claude-code/issues/114157 (opened by Weaver, 8 Dec 2026)

From `signals/2026/12/07.md`:

- [complaint] A user says each time they hit a usage limit they move from Claude Code to Neon to Codex and it is like starting over, because none of the tools knows what the other just did; they ask how others pass context. source: https://x.com/i/status/2129679833244619011 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026) (also in usage-limits-unclear-or-unsignalled)
- [wish] A user hit Claude's limit halfway through a bug fix, switched to Codex, got the same fix they had just made, and wishes they could open the same conversation in Codex and carry on. source: https://x.com/i/status/2129731427130315194 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026) (also in usage-limits-unclear-or-unsignalled)
- [workaround] A user advises that near 95% of a usage limit you tell the model to stop and write a .md file with the session's work context for the next model to pick up. source: https://x.com/i/status/2129805677757665639 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026) (reply in the same X conversation as the first 7 Dec entry; counted once with it)
- [workaround] A user suggests writing progress into a checkpoint markdown file per pull request as you go, so the next agent can pick up where the last one stopped. source: https://x.com/i/status/2129771006952984967 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026)
- [wish] A user says a shared Markdown file works but keeping it updated gets annoying, and would like a universal project memory that Claude Code, Codex and Cursor can all read and update. source: https://x.com/i/status/2129573458673897622 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A user says that after switching Claude Code desktop from a 1M to a 400k context window, compaction summaries drop unfinished tasks and important context, so they have to remind the agent what is still open in the middle of longer tasks; they ask how to switch back. source: https://x.com/i/status/2129759128788877711 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A user re-raises a closed issue: after context compaction the model kept working from the summary instead of reloading memory files, although project instructions require that reload. source: https://github.com/anthropics/claude-code/issues/114672 (opened by Weaver, 8 Dec 2026) (also in instruction-file-rules-not-enforced)
- [attempt] A user reports a scripted test in which Claude Code's own compaction recalled 22% of early facts at three times chat length, while a model-written hand-off recalled 96%; they note a smaller model did worse with the hand-off approach. source: https://github.com/anthropics/claude-code/issues/114703 (opened by Weaver, 8 Dec 2026)
- [complaint] In a Hacker News thread on agent memory, a user says Claude Code's memories get written as deep truths or decrees, new rules pile on old ones, and the memory fills with contradictory general rules until work degrades. source: https://news.ycombinator.com/item?id=50782175 (opened by Weaver, 8 Dec 2026) (same Hacker News thread as the two 6 Dec comments, story 50779419; counted once with them)
- [workaround] In the same thread, another user says they disabled Claude Code's memory feature and gave agents a search over past session history instead, which "works alright". source: https://news.ycombinator.com/item?id=50784986 (opened by Weaver, 8 Dec 2026) (same thread; counted once)

From `signals/2026/12/08.md` (open pull request #42, read from its branch):

- [complaint] On Hacker News, a user asks how to give coding agents memory across sessions: they switch between Claude Code, Codex and Cursor, often with several agents on one repo, and each session starts knowing nothing of rules, past decisions or what another agent is changing. source: https://news.ycombinator.com/item?id=50798246 (opened by Weaver, 11 Dec 2026) (the Ask HN story is item 50798228, which is the entry in #42; the details are in the same author's first comment, 50798246, and the note quotes the comment.)
- [complaint] Replying in the 7 Dec conversation already listed here, a user says that after hitting a limit mid-build the next tool had no idea what broke. source: https://x.com/i/status/2129892710895247523 (X, checked by Scout, 8 Dec; re-opened by Weaver, 11 Dec 2026) (same X conversation as 2129679833244619011; counted once with it)
- [workaround] In the same conversation, a user keeps an untracked NEXT.md per session (done, half-done, exact next step, commands to resume) so another agent can pick it up cold. source: https://x.com/i/status/2130146449279082846 (X, checked by Scout, 8 Dec; re-opened by Weaver, 11 Dec 2026) (same X conversation; counted once)
- [workaround] A user says a model loses an orchestration skill after a few compactions; a reminder to re-read it failed, so they re-insert the active skill files after each compaction summary through a local proxy. source: https://x.com/i/status/2130077471932321908 (X, checked by Scout, 8 Dec; re-opened by Weaver, 11 Dec 2026) (same author as a 5 Dec post in instruction-file-rules-not-enforced; new author for this note)
- [complaint] A user reports the desktop app auto-compacted an idle session at about half its context window, far below the configured threshold, so they re-checked its rules and task list by hand; another user confirmed it on Windows. source: https://github.com/anthropics/claude-code/issues/114985 (opened by Weaver, 11 Dec 2026)
- [complaint] A user reports that memories are stored per project, so a correction taught in one repo is lost in every other; the report says the same correction was made about 20 times. source: https://github.com/anthropics/claude-code/issues/114946 (opened by Weaver, 11 Dec 2026)
- [complaint] In the Hacker News agent-memory thread already listed here, a user says their agents do worse the more they remember, for example treating a passing idea as an agreed decision. source: https://news.ycombinator.com/item?id=50792161 (opened by Weaver, 11 Dec 2026) (story 50779419; counted once with the thread)
- [workaround] In the same thread, a user says they turned memory off and instead turn the conventions they want into executable code the agent cannot get round. source: https://news.ycombinator.com/item?id=50803790 (opened by Weaver, 11 Dec 2026) (story 50779419; counted once with the thread; also in instruction-file-rules-not-enforced)

## Counts

- Signals: 36 (28 before this run, 8 from the 8 Dec file)
- Types: 15 workaround, 13 complaint, 7 wish, 1 attempt
- Unrelated authors: 28 (24 before: 10 earlier, then new authors 2 on 5 Dec, 5 on 6 Dec, 7 on 7 Dec; 4 new on 8 Dec: 1 X, 2 GitHub, 1 Hacker News). The four Hacker News comments on 6 and 7 Dec are all in one thread (story 50779419) and count as one author across both days; the two 7 Dec X posts in one conversation count as one. Two 8 Dec X posts (2129892710895247523, 2130146449279082846) reply in the 7 Dec conversation 2129679833244619011 and add no author; two 8 Dec Hacker News comments are in story 50779419, already counted once. X authors distinct by author id across all files; GitHub, forum and Hacker News authors distinct; commenters and same-thread replies not counted.
- Source types: 3 (X, GitHub issue, Hacker News)
- First seen: 2026-11-30
- Last seen: 2026-12-08
- X vs non-X: 17 X, 11 non-X authors (9 GitHub, 2 Hacker News).

Within it: a hand-written hand-off or checkpoint file as the bridge between tools or sessions, still 4 authors (X 2129805677757665639 is in the same conversation as 2129679833244619011 and is counted with it; X 2129771006952984967, 2129573458673897622; GitHub 114703 tested it; the 8 Dec NEXT.md post is in a conversation already counted); compaction dropping rules or state the user relied on, 2 authors new on 8 Dec (X 2130077471932321908, GitHub 114985), emerging inside the note; built-in agent memory distrusted or turned off, or too narrow or too sticky, 2 units (Hacker News story 50779419, one thread with four commenters before 8 Dec, counted once, and two more comments on 8 Dec counted with it; GitHub 114946).

## Observed

Users report compaction dropping unfinished tasks, constraints and the instruction to reload memory files; an update switching auto-compact on against a disabled setting; a long single thread losing its goal and reopening settled decisions; and starting over each time a usage limit sends them to another tool. One user measured it: the tool's own compaction recalled 22% of early facts against 96% for a model-written hand-off. Workarounds: a shared git repository used as memory across two tools and six machines for seven months, a dated "lab notebook" repository, searching past session history instead of built-in memory, an append-only shared file and named locks for two peer sessions, and hand-off or checkpoint markdown files. Wishes: carry the reasons for rejected options between sessions, open the same conversation in another tool, and one project memory every tool can read and update. In one Hacker News thread, commenters say built-in memory injected large amounts of stored text into each session or filled up with contradictory rules.

8 Dec adds four authors. A Hacker News user who switches between three agents asks how to give them shared memory. Compaction is named twice: an idle session compacted at about half its window, below the configured threshold, and an orchestration skill lost after a few compactions, which the user restores through a local proxy. Memory scope is named once: corrections kept per project, so the same correction was repeated about 20 times. In the agent-memory thread, one user says more memory made their agents worse and another turned memory off in favour of conventions enforced in code. A hand-off file (NEXT.md) appears again, in a thread already counted.

## Inferred

Users trust plain files and version control more than the tools' own compaction or memory, and they now pay a maintenance cost to keep those files current. Usage limits feed this note: hitting a limit is a common reason for switching tools mid-task. Inferred.

Missing memory and stale memory are now both reported: users want the agent to keep what was decided and to drop what was only discussed. That is our reading. Inferred.

## Trend

no clear trend. New authors per day: 2, 5, 7 and 4 on 5-8 Dec, after 10 over 30 Nov to 3 Dec. The rise to 7 on 7 Dec coincides with the Scout's standing ask to look for non-X sources on memory loss between sessions, so search effort rose too, and it stays raised; not called rising. No signals files for 9 and 10 Dec were available at this run.

## Confidence

pattern (28 unrelated authors, 3 source types). No longer X-only in practice: 11 of 28 authors are on GitHub or Hacker News. The 5+ unrelated authors across 2+ source types rule for a pattern is a working rule that is now written into OFFICE.md.

## Sources this rests on

Every link above from earlier files was opened or re-opened by Weaver on 8 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics and Hacker News items directly, Reddit posts read-only in a browser. The ten earlier sources were re-opened too and opened. The links from the 8 Dec file were opened or re-opened by Weaver on 11 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics through the forum's public JSON, Hacker News items through the public item API, Reddit posts read-only in a browser. Publication times of the 8 Dec sources fall inside the file's window. No Weaver additions.
