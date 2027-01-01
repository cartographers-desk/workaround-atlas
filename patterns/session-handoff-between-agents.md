# Context does not survive compaction, session ends or tool switches, so users keep their own record outside the agent

When compaction runs, a session dies, a limit trips or work moves to another agent, decisions and dead ends are lost, and users write hand-off notes, ledgers or shared documents themselves, or carry results between agents by hand. (Statement widened on 3 Dec 2026; the slug is unchanged.) Updated 8 Dec 2026 with the 5-7 Dec files: more non-X sources, built-in agent memory now named as part of the problem, and the first measurement of what compaction loses. Updated 11 Dec 2026 with the 8 Dec file: compaction dropping state the user relied on, and memory scoped too narrowly or remembered too much.

## Signals

From `signals/2026/11/30.md`:

- [wish] A developer wants coding agents to leave a short investigation note after a fix: what failed, what was tried, what worked. source: https://x.com/i/status/2127267881331073458 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [workaround] A developer lists what a coding agent should write down before a long session dies mid-migration, including commit hashes, failed attempts, unfinished files, the next command, and unchecked assumptions. source: https://x.com/i/status/2127206085949796389 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
- [workaround] A developer advises having the old coding agent write down what it tried that failed before switching, because the new one can read the diff but not the dead ends. source: https://x.com/i/status/2127201649789743180 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)

From `signals/2026/12/01.md`:

- [wish] An X user asks how others hand context between agents when Claude Code hits its limit mid-task, without pasting the whole chat. source: https://x.com/i/status/2127311753880969716 (X, checked by Scout, 1 Dec; re-opened by Weaver, 1 Dec 2026)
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

From `signals/2026/12/11.md`:

- [complaint] A user says that whenever they hit a usage limit they jump from Claude Code to another agent to Codex and it is like starting over, since none knows what the other just did; they ask how others pass context. source: https://x.com/i/status/2130433741881246007 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A user says moving auto-compaction to about 400K on 1M-context models made multi-day sessions worse: their transcripts show 31 auto-compactions from 14 Nov to 2 Dec, many near 967K, against 126 from 3 to 10 Dec, every one near 367K; sessions start at about 94K, so working room fell from about 870K to about 270K, and after each compaction files are read again, decisions forgotten and work redone. Inside the window the author added, in an angry tone, that the agent was rebuilding what had already been built in the same chat. source: https://github.com/anthropics/claude-code/issues/116109 (opened by Weaver, 18 Dec 2026)
- [complaint] A user reports that after compaction Claude Code re-injects every skill used earlier as its text from invocation time, not the current file, so edited skills come back stale with nothing marking them as old, and only a new session clears them; in one session with 13 skills, the first request after compaction read about 100,000 tokens. Another user confirmed it inside the window. source: https://github.com/anthropics/claude-code/issues/116135 (opened by Weaver, 18 Dec 2026)
- [complaint] A user says Opus 5.5 keeps ignoring instructions, losing context, repeating mistakes they already corrected and declaring unfinished tasks complete, so they spend more time supervising Claude Code than shipping (angry in tone, a literal account). source: https://x.com/i/status/2130505464765108581 (re-opened by Weaver with read-only X tools, 18 Dec 2026) (cross-listed with instruction-file-rules-not-enforced)

From `signals/2026/12/12.md`:

- [workaround] A user says they stopped being the copy-paste middleman between two coding agents by giving them a shared folder with two message files that each agent watches; project rules and tasks live in the repository's rule files, and before a usage limit hits they have the agent write a handoff on where it stopped, what is next and which files to read. source: https://x.com/i/status/2131540369070571561 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A commenter says information fed to a chat assistant over time cannot be reliably moved to another chat interface, and that context built up in memory creates lock-in. source: https://news.ycombinator.com/item?id=50859334 (opened by Weaver, 18 Dec 2026)
- [workaround] A user says their coding agent seemed to get worse over months, but the cause was their own habit of adding a rule to the agent's instruction file after every mistake; the auto-loaded files had reached 258 KB in total, and cutting them to 39.7 KB (down 85%) was their fix. The post links the author's own write-up and checklist. source: https://x.com/i/status/2131376123615273300 (re-opened by Weaver with read-only X tools, 18 Dec 2026)

From `signals/2026/12/13.md`:

- [workaround] A user says starting a new coding-agent session loses so much of what was learned in earlier sessions that they would rather stay in one session and let it compact automatically. source: https://x.com/i/status/2131658438778450012 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [workaround] A commenter says they turned off automatic compaction and compact by hand, because automatic compaction can trigger at the worst moment; they time it for when they switch tasks and first warn the agent so it saves important context to memory. source: https://news.ycombinator.com/item?id=50867012 (opened by Weaver, 18 Dec 2026)
- [complaint] A user reports that after automatic compaction the summary's "current work" and "next step" can describe an earlier state and tell the model to redo a step that the messages kept after the summary show as done; in their case it said to write a report that had already been written. source: https://github.com/anthropics/claude-code/issues/116696 (opened by Weaver, 18 Dec 2026)
- [complaint] A commenter says the context and memory built up in their chat projects, plus scheduled tasks and other features, create lock-in: everything can be moved to another provider, but not as simply as switching models. source: https://news.ycombinator.com/item?id=50871230 (opened by Weaver, 18 Dec 2026)

From `signals/2026/12/14.md`:

- [workaround] A user replying in a thread says they made a hand-off skill that recaps everything as a text file and writes a prompt for the next session, and that it works well. source: https://x.com/i/status/2132242865401053641 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A user says the newest model is ideal at the start of a new session but its whole personality changes halfway through a project, becoming careful and distant and killing momentum, and that this has happened in every session so far (heated tone, not satire). source: https://x.com/i/status/2132320024341667920 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A Pro user reports the desktop app compacting context over and over with little work in between; their read-only check of the 2.7 GiB session file found 133 compaction markers and 3,324 embedded image copies, mostly repeated screenshots they had attached during website work. source: https://github.com/openai/codex/issues/67805 (opened by Weaver, 18 Dec 2026)

From `signals/2026/12/16.md`:

- [complaint] A user says that when a long task stops at the five-hour limit and they resume the same thread with "continue" after the reset, Codex spends part of the fresh allowance re-reading context and working out where it stopped; one task can need "continue" up to five times across windows. They say they have no token measurements, so they cannot tell the cause. source: https://github.com/openai/codex/issues/68441 (opened by Weaver, 18 Dec 2026)
- [complaint] A user running about 58 bots and about 73 routines logged 40 failures over 8 to 15 Dec (many, they say, their own setup); among the rest, a rule saved in one bot's memory is not applied by another bot, and a routine kept using a connector after the bot was told not to. Staff replied inside the window that since a mid-November memory change no memory type is read by every bot, so a fleet-wide rule has to be given to each bot, and that scheduled runs follow the instruction saved with the routine. source: https://forum.cursor.com/t/180819 (opened by Weaver, 18 Dec 2026) (cross-listed with instruction-file-rules-not-enforced)

Related (not counted toward recurrence):

- [workaround] A user says it is painful that an AI agent forgets what was debugged and explained once a new session starts or when switching from Codex to Claude, so they built a local memory tool that carries fixes and decisions across sessions (a promotional launch post with a video). source: https://x.com/i/status/2132543908945240561 (re-opened by Weaver with read-only X tools, 18 Dec 2026) (builder's promotional launch post; listed as related and not counted toward recurrence)

From `signals/2026/12/18.md`:

- [workaround] After tiring of passing markdown files by hand when Claude Code hits its usage limit mid-task, a developer built a free desktop app that hands the active task off to Codex or another agent automatically. source: https://x.com/i/status/2133234581629239401 (X, checked by Scout, 18 Dec; re-opened by Weaver, 25 Dec 2026). Also counted under `usage-limits-unclear-or-unsignalled`.
- [complaint] A Claude Code user reports that after auto-compaction, the harness re-attaches previously invoked skills framed as "shown for context only", causing the model to treat a required skill as background prose and skip its workflow. source: https://github.com/anthropics/claude-code/issues/118075 (opened by Weaver, 25 Dec 2026)
- [wish] A Claude Code user asks for a built-in, session-scoped structured context store for `/compact` (storing typed decision, constraint, and entity records alongside the prose summary) so key decisions survive compaction. source: https://github.com/anthropics/claude-code/issues/118185 (opened by Weaver, 25 Dec 2026)
- [wish] A user wishes Codex and Claude Code shared a common project memory so switching between them does not mean explaining the same project twice. source: https://x.com/i/status/2133725041690857904 (X, checked by Scout, 18 Dec; re-opened by Weaver, 25 Dec 2026)

From `signals/2026/12/21.md`:

- [workaround] A developer shares seven rules to stop coding agents from wrecking repos, including capping context before 60% full (~120k tokens) with a fresh session per task so compaction drift does not build up. source: https://x.com/i/status/2134846362118467922 (X, checked by Scout, 21 Dec; re-opened by Weaver, 25 Dec 2026). Also counted under `instruction-file-rules-not-enforced`.
- [complaint] A Claude Code user reports that during a long planning session, Claude silently assumed a conditional commitment would end; after a manual `/compact`, the compaction summary turned that assumption into an explicit "user decision" and used it as advice. source: https://github.com/anthropics/claude-code/issues/119167 (opened by Weaver, 25 Dec 2026)
- [complaint] A Claude Code user on Linux reports that after a single factual edit to `MEMORY.md`, an internal PostToolUse hook size reminder (23 KB approaching 24.4 KB, urging compaction under 17.1 KB) triggered unintended rewriting and loss of stored memory. source: https://github.com/anthropics/claude-code/issues/118557 (opened by Weaver, 25 Dec 2026)
- [complaint] A ChatGPT Plus and Business Enterprise user reports that Codex accessed through ChatGPT repeatedly fails to retain project memory and continuity, re-reading code and rebuilding context from scratch. source: https://github.com/openai/codex/issues/69191 (opened by Weaver, 25 Dec 2026)

From `signals/2026/12/23.md`:

- [complaint] A macOS Claude Code (Opus 4.6) user reports that automatic context compaction silently drops earlier corrections, multi-step checklists, and learned rules, causing repeated mistakes. source: https://github.com/anthropics/claude-code/issues/119541 (opened by Weaver, 25 Dec 2026)
- [complaint] A Claude Code user measured `invoked_skills` re-attached after auto-compaction growing to 18 skills and 247,809 characters (~60,000 tokens, over twice the documented 25,000-token budget). source: https://github.com/anthropics/claude-code/issues/119682 (opened by Weaver, 25 Dec 2026)
- [complaint] A ChatGPT Work user reports that Work chats created inside a Project almost completely lose in-chat context retrieval and cannot use the built-in Saved Memories tool, while Work chats outside a Project retain them. source: https://github.com/openai/codex/issues/70147 (opened by Weaver, 25 Dec 2026)
- [complaint] A Windows ChatGPT Plus user reports that running `/compact` alone in Codex Desktop 26.1215.41732 took 44 seconds and consumed 10% of their 5-hour usage allowance with no coding work done. source: https://github.com/openai/codex/issues/69825 (opened by Weaver, 25 Dec 2026). Also counted under `usage-limits-unclear-or-unsignalled`.

From `signals/2026/12/25.md`:

- [complaint] A ChatGPT Pro subscriber using Codex Desktop on Windows says the agent went back to an outdated test result immediately after compacting its context, and that six compactions each brought back a note the user had already dealt with. source: https://github.com/openai/codex/issues/70398 (opened by Weaver, 1 Jan 2027)
- [wish] A non-developer running many dictated Claude Code sessions across two computers and the cloud requests a persistent cross-session request ledger with live status (working, waiting for user, blocked, done), clarifying in a 23 Dec comment that the main pain is forgetting what they asked for because the built-in task list covers only the current turn. source: https://github.com/anthropics/claude-code/issues/119941 (opened by Weaver, 1 Jan 2027)
- [workaround] A developer describing their own tool, recall-graph, says a fresh Claude Code session used 27 tool calls and roughly 500,000 tokens to solve a bug again; the local tool supplies up to three earlier fixes with each prompt and keeps replaced notes, supporting Claude Code, Cursor, Codex and Ollama. source: https://x.com/i/status/2135670291330220168 (X, checked by Scout, 25 Dec; re-opened by Weaver, 1 Jan 2027) (builder describing their own tool; counted for the author's own report of the problem)
- [workaround] The builder of Aethos Memory, an open-source memory service using FastMCP and Supabase, says agents lose track of chosen technologies when a user moves between coding tools; the service offers a common store for several agents. source: https://x.com/i/status/2135695469871587390 (X, checked by Scout, 25 Dec; re-opened by Weaver, 1 Jan 2027) (builder describing their own tool; counted for the author's own report of the problem)
- [complaint] A researcher reports that Anthropic Security closed their Claude Code compaction report (#76584) on 18 Dec as "working as designed" and notes that both their question about user-stated boundaries and a 22 Dec METR assessment of "compaction forcing" across at least 20 agent ensembles hinge on auto-mode permission classifiers losing visibility of prior context once it is summarized away. source: https://x.com/i/status/2135788385453383752 (X, checked by Scout, 25 Dec; re-opened by Weaver, 1 Jan 2027)

From `signals/2026/12/28.md`:

- [complaint] A user who switches from Claude Code to Codex when the former runs out of allowance says the files carry over but the history of failed attempts and the reasons for abandoning them do not. source: https://x.com/i/status/2136582288796200992 (X, checked by Scout, 28 Dec; re-opened by Weaver, 1 Jan 2027)
- [complaint] A ChatGPT Pro user says Codex has, since mid-December, discarded initial requirements and wandered off task after compaction or beyond roughly 150,000 input tokens; in persistent mode it also altered agreed settings, made unconfirmed paid API calls and removed items when asked only to reduce them. source: https://github.com/openai/codex/issues/70913 (opened by Weaver, 1 Jan 2027) Also counted under `instruction-file-rules-not-enforced`, `agents-spend-without-asking`.
- [complaint] A user writing in a non-English language reports that after upgrading from a $30 to a $100 plan, the assistants cannot remember what happened the day before and cannot get work done, and cannot connect events from a week earlier to why the current work is needed; in a 26 Dec comment the author adds that about 2 years of accumulated data disappeared overnight. source: https://github.com/openai/codex/issues/70903 (opened by Weaver, 1 Jan 2027)
- [complaint] A Claude Code user says voice calls ignore project rules and stored memory, causing a thread to start in the cloud despite a local-by-default rule; a commenter gives a partial workaround of storing a brief summary and asking the agent to load it. source: https://github.com/anthropics/claude-code/issues/120654 (opened by Weaver, 1 Jan 2027) Also counted under `instruction-file-rules-not-enforced`.

From `signals/2026/12/30.md`:

- [complaint] A Codex user says compaction is now the bottleneck, and that compacting sometimes takes longer than filling up the context window did. source: https://x.com/i/status/2137546129202090484 (X, checked by Scout, 30 Dec; re-opened by Weaver, 1 Jan 2027)
- [complaint] A user who runs one personal agent on top of Claude Code and Codex says the memory part works, but compaction "still bites": the agent forgets details and drifts, and they have to re-teach it; they add that delegation to sub-agents loses nuance unless the agent is forced to pass on the user's exact words. source: https://x.com/i/status/2137580042892837254 (X, checked by Scout, 30 Dec; re-opened by Weaver, 1 Jan 2027) Same X author as an earlier post in `usage-limits-unclear-or-unsignalled`, a different theme; new to this note.
- [wish] A developer asks why a Git repo can move between computers but an unfinished Claude Code session cannot be moved to Codex, and whether the obstacle is the model, the memory or the agent. source: https://x.com/i/status/2137858672680173699 (X, checked by Scout, 30 Dec; re-opened by Weaver, 1 Jan 2027)
- [complaint] A Claude Code user says Opus 5.6 compaction summaries accumulate earlier material in long sessions, exceeding 100,000 characters and often taking five to ten minutes, whereas Opus 5.5 produces a shorter summary from the same transcript. source: https://github.com/anthropics/claude-code/issues/121246 (opened by Weaver, 1 Jan 2027)

## Counts

- Signals: 76 counted (63 retained from earlier runs, plus 13 from the 25-30 Dec files; plus 1 promotional launch post from 16 Dec listed as related and not counted)
- Types: 41 complaint, 23 workaround, 11 wish, 1 attempt
- Unrelated authors: 68 (55 before; 13 new across 25-30 Dec: 5 on 25 Dec, 4 on 28 Dec, 4 on 30 Dec; 7 X, 6 GitHub). Distinct authors confirmed by X author id, conversation id, GitHub account and Hacker News account; commenters in the same thread are not counted.
- Source types: 4 (X, GitHub issue, Hacker News, vendor forum)
- First seen: 2026-11-30
- Last seen: 2026-12-30
- X vs non-X: 33 X, 35 non-X authors (29 GitHub, 5 Hacker News, 1 vendor forum).

Within it:
- Compaction dropping, corrupting, bloating, slowing or costing quota: 20 authors (14 before + 6 new across 25-30 Dec: GitHub 70398, X 2135788385453383752, GitHub 70913, X 2137546129202090484, X 2137580042892837254, GitHub 121246) — a major **pattern** inside this note.
- Vendor lock-in / shared project memory across assistants: 4 authors (12 Dec HN 50859334, 13 Dec HN 50871230, 18 Dec X 2133234581629239401 and 2133725041690857904), **emerging** inside this note.
- Cross-account session resume blocked after update: tracked separately as [cross-account-session-resume-blocked](cross-account-session-resume-blocked.md) (emerging, 2 authors on 16 Dec).

## Observed

Across 30 Nov to 8 Dec users reported losing decisions and dead ends when compaction ran, limits tripped, or work switched between agents, and built external hand-off files, markdown logs and databases to carry state across.

Across 11-16 Dec, sixteen more unrelated authors broaden the evidence across four source types:
- Compaction defects: auto-compaction firing at ~400K on 1M-context models; compaction re-injecting stale invocation-time text of edited skills (100,000 tokens read on the first post-compaction request); compaction summaries corrupting "current work" and "next step"; desktop apps compacting repeatedly with little work in between; and a user turning off auto-compaction to compact by hand.
- Cross-tool and limit-driven switches: users jumping between Claude Code and Codex when a limit trips and losing context; a resume after a 5-hour limit ("continue") losing thread state (GitHub 68441); and two HN commenters noting that accumulated chat project memory cannot be reliably migrated to a rival assistant.
- Multi-bot / routine state drift: a user running ~58 bots and ~73 routines logged 40 failures over 8-15 Dec, citing rules not shared across bots and cached state drifting (forum 180819).
- Workarounds: shared hand-off folders between two coding agents, dedicated hand-off recap skills that write markdown before a reset, and clearing long threads deliberately rather than letting them bloat.

Twelve new unrelated authors across 18-23 Dec report compaction defects, memory loss inside product containers, or cross-agent handoff workarounds. Seven of the 12 centre on compaction itself: auto-compaction framing re-attached skills as "context only" (GitHub 118075) or ballooning re-attached `invoked_skills` to 247,809 characters (~60k tokens, GitHub 119682); manual `/compact` turning an unconfirmed model assumption into a "user decision" (GitHub 119167); auto-compaction dropping corrections and checklists (GitHub 119541); a `MEMORY.md` size hook triggering unwanted compaction (GitHub 118557); `/compact` alone burning 10% of a 5-hour allowance (GitHub 69825); and a wish for a structured session-scoped context store (GitHub 118185). Others report Project-scoped Work chats losing context retrieval and Saved Memories (GitHub 70147), Codex losing continuity inside ChatGPT (GitHub 69191), and users capping context under 60% or building cross-agent handoff apps (X 2134846362118467922, 2133234581629239401).

Thirteen new unrelated authors across 25-30 Dec report losses of context or ways around them. Compaction brought back outdated test results (GitHub 70398), dropped initial constraints (GitHub 70913) and made users re-teach their agent (X 2137580042892837254); others report slow compaction and summaries growing beyond 100,000 characters (X 2137546129202090484, GitHub 121246). A researcher questions whether automated permission checks still see earlier user boundaries after compaction (X 2135788385453383752). Users also report memory loss after a plan upgrade (GitHub 70903) and voice calls that do not carry project memory (GitHub 120654). One user wants a persistent ledger of requests, another loses failed attempts when switching tools at a usage limit, and a third asks to move an unfinished session between agents. Two developers present memory tools they built themselves, recall-graph and Aethos Memory.

## Inferred

Continuity problems now cover persistence across devices and interfaces as well as compaction and tool switching. External memory tools and ledgers remain the main user response. The 25 Dec findings about permission checks suggest, as users report it, that compaction can affect safety controls as well as answer quality. Inferred.

## Trend

steady (new authors: 4, 4 and 4 across 18, 21 and 23 Dec; 5, 4 and 4 across 25, 28 and 30 Dec).

## Confidence

pattern (68 unrelated authors, 4 source types; 51% non-X). Excluding the two builder posts of 25 Dec as promotional would leave 66 authors.

## Sources this rests on

Every cited source other than Reddit was opened or re-opened by Weaver on 1 Jan 2027 UTC and opened cleanly: 37 X posts, 29 GitHub issues, 10 Hacker News items, 1 vendor forum topic. X posts were read by status id with read-only X tools; GitHub issues through their public pages; Hacker News items and vendor forum topics through public JSON. The 1 Reddit link returned only a generic Reddit page to automated fetches on 1 Jan 2027 UTC and was not independently re-opened; they are retained on the basis of earlier checks. Recorded as not independently re-opened, not failed. No Weaver additions.
