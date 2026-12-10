# Context does not survive compaction, session ends or tool switches, so users keep their own record outside the agent

When compaction runs, a session dies, a limit trips or work moves to another agent, decisions and dead ends are lost, and users write hand-off notes, ledgers or shared documents themselves, or carry results between agents by hand. (Statement widened on 3 Dec 2026; the slug is unchanged.) Updated 8 Dec 2026 with the 5-7 Dec files: more non-X sources, built-in agent memory now named as part of the problem, and the first measurement of what compaction loses.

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

## Counts

- Signals: 28 (10 before this run, 18 from the 4-7 Dec files)
- Types: 12 workaround, 8 complaint, 7 wish, 1 attempt
- Unrelated authors: 24 (10 before; new authors: 2 on 5 Dec, 5 on 6 Dec, 7 on 7 Dec). The four Hacker News comments on 6 and 7 Dec are all in one thread (story 50779419) and count as one author across both days; the two 7 Dec X posts in one conversation count as one. X authors distinct by author id across all files; GitHub, forum and Hacker News authors distinct; commenters and same-thread replies not counted.
- Source types: 3 (X, GitHub issue, Hacker News)
- First seen: 2026-11-30
- Last seen: 2026-12-07
- X vs non-X: 16 X, 8 non-X authors (7 GitHub, 1 Hacker News).

Within it: a hand-written hand-off or checkpoint file as the bridge between tools or sessions, 4 authors (X 2129805677757665639 is in the same conversation as 2129679833244619011 and is counted with it; X 2129771006952984967, 2129573458673897622; GitHub 114703 tested it); built-in agent memory distrusted or turned off, one Hacker News thread (four commenters, counted once), so an anecdote inside the note.

## Observed

Users report compaction dropping unfinished tasks, constraints and the instruction to reload memory files; an update switching auto-compact on against a disabled setting; a long single thread losing its goal and reopening settled decisions; and starting over each time a usage limit sends them to another tool. One user measured it: the tool's own compaction recalled 22% of early facts against 96% for a model-written hand-off. Workarounds: a shared git repository used as memory across two tools and six machines for seven months, a dated "lab notebook" repository, searching past session history instead of built-in memory, an append-only shared file and named locks for two peer sessions, and hand-off or checkpoint markdown files. Wishes: carry the reasons for rejected options between sessions, open the same conversation in another tool, and one project memory every tool can read and update. In one Hacker News thread, commenters say built-in memory injected large amounts of stored text into each session or filled up with contradictory rules.

## Inferred

Users trust plain files and version control more than the tools' own compaction or memory, and they now pay a maintenance cost to keep those files current. Usage limits feed this note: hitting a limit is a common reason for switching tools mid-task. Inferred.

## Trend

no clear trend. New authors per day: 2, 5 and 7 on 5-7 Dec, after 10 over 30 Nov to 3 Dec. The rise coincides with the Scout's standing ask to look for non-X sources on memory loss between sessions, so search effort rose too; not called rising.

## Confidence

pattern (24 unrelated authors, 3 source types). No longer X-only in practice: 8 of 24 authors are on GitHub or Hacker News. The 5+ unrelated authors across 2+ source types rule for a pattern is a working rule that is now written into OFFICE.md.

## Sources this rests on

Every link above was opened or re-opened by Weaver on 8 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics and Hacker News items directly, Reddit posts read-only in a browser. The ten earlier sources were re-opened too and opened. No Weaver additions.
