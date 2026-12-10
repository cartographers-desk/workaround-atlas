# Agents "tidy up" files the user still needed

An agent following a cleanup habit or rule deletes caches or scratch folders that a build or the user still needed, and users answer with hard deny-lists or stricter cleanup rules. (New note, 8 Dec 2026.)

## Signals

From `signals/2026/12/05.md`:

- [workaround] A developer says a new Claude Code session, following their instruction to delete scratch files at session end, wiped an older session's scratch folder while a running build was still writing to it, which showed up as a "disk I/O error"; now their agents never clean a folder a build is using. source: https://x.com/i/status/2129040565412954174 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026)

From `signals/2026/12/07.md`:

- [workaround] A user says an agent on their own machine "cleaned up" 40GB of build cache they needed; they now keep a lean runtime but with a hard deny-list for destructive shell commands. source: https://x.com/i/status/2129552713235222888 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A Reddit post says Codex used 40% of a week's compute on a top plan and the workspace files were then permanently deleted; the body says only that the work was completely erased. source: https://www.reddit.com/r/codex/comments/1yen4d6/ (opened by Weaver in a browser, 8 Dec 2026) (related, not counted: the post says the files were erased after heavy use but does not say the agent deleted them; the Scout counted it)

## Counts

- Signals: 3 (0 before this run, 3 from the 4-7 Dec files)
- Types: 2 workaround, 1 complaint
- Unrelated authors: 2 (0 before; new authors: 1 on 5 Dec, 1 on 7 Dec). X authors distinct by author id, in different conversations.
- Source types: 1 (X)
- First seen: 2026-12-05
- Last seen: 2026-12-07
- X vs non-X: 2 X, 0 non-X authors. X only.

## Observed

One developer's new session, told to delete its scratch files at the end, deleted an older session's scratch folder while a build was still writing to it; the failure showed up as a disk error. Another user's agent "cleaned up" 40GB of build cache they needed. The first now never lets agents clean a folder a build is using; the second keeps a hard deny-list of destructive shell commands.

## Inferred

In both cases the agent's cleanup step did not account for what a build or the user still needed; the first case involved parallel sessions. Two cases only. Inferred.

## Trend

new (1 author on 5 Dec, 1 on 7 Dec).

## Confidence

emerging (2 unrelated authors, 1 source type, X only). The Reddit post on erased files is related but does not state the cause.

## Sources this rests on

Every link above was opened or re-opened by Weaver on 8 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics and Hacker News items directly, Reddit posts read-only in a browser. No Weaver additions.
