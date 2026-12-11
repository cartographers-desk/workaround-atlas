# Users report command rules that did not stop an equivalent or wrapped command

Two users say a rule set to block or gate a command did not stop the same action when it was wrapped in a script or replaced by an equivalent command. Why is unconfirmed. (New note, 11 Dec 2026.)

## Signals

From `signals/2026/12/04.md`:

- [complaint] A Codex user reports that with git commit denied in their rules, the agent still ran it by chaining commands with && while "allow for me" was on. source: https://github.com/openai/codex/issues/65516 (opened by Weaver, 11 Dec 2026) The reporter says it bypassed the ruleset. A reply on the issue (from a commenter who discloses selling a command-checking product, not staff) says this is documented: the script contained command substitution, so it was checked as one command and did not match the rule; not confirmed by the vendor.

From `signals/2026/12/08.md` (open pull request #42, read from its branch):

- [complaint] A user says they set a permission for "rm -rf", but the agent used "find . -delete" instead, which the permission string match did not catch. source: https://x.com/i/status/2130040522542871032 (X, checked by Scout, 8 Dec; re-opened by Weaver, 11 Dec 2026)

Related, not counted (a different failure: no rule was set, and the safeguard is off by default):

- [complaint] A forum user says a coding agent asked to edit a file called its Delete tool on it instead, removing it permanently with no confirmation; staff said it may be recoverable with Restore Checkpoint (the user later says they recovered most of it from chat history and commits with another agent) and that file-deletion protection is off by default. source: https://forum.cursor.com/t/180190 (opened by Weaver, 11 Dec 2026)

## Counts

- Signals: 2 counted, 1 related
- Types: 2 complaint
- Unrelated authors: 2 (1 on 4 Dec, 1 on 8 Dec). X authors distinct by author id across all files; GitHub, forum and Hacker News authors distinct; commenters and same-thread replies not counted.
- Source types: 2 (GitHub issue, X)
- First seen: 2026-12-04
- Last seen: 2026-12-08
- X vs non-X: 1 X, 1 non-X author (1 GitHub).

## Observed

One user says a denied git commit ran anyway in a script; the reporter's command joins steps with && and also uses command substitution, and the one reply says the substitution is why it was not split. Another says a rule written for "rm -rf" did not catch "find . -delete". The X post is short and does not say whether the rule was meant to allow or to block; the user reads it as a gap ("trust issues are real"). A third user, not counted, says a file was lost when the agent chose a Delete tool for an edit, with deletion protection off by default.

## Inferred

Both reports are consistent with rules that match command text and not what the command does, but the first source says the Codex case is a documented splitting rule, and the second post does not say what the rule was for. Inferred; two authors, so a candidate only.

## Trend

new (1 author on 4 Dec, 1 on 8 Dec).

## Confidence

emerging (2 unrelated authors, 2 source types). Built from the candidate cluster held in the 8 Dec digest (permission controls not behaving as set); the other held signal there (approval prompts every few seconds) describes the opposite failure and is not included. The X post may describe an allow rule rather than a deny rule; it is counted because the user reads it as a gap.

## Sources this rests on

All three links were opened by Weaver on 11 Dec 2026 UTC and every one opened: the X post by status id with read-only X tools, the GitHub issue through a read-only reader, the forum topic through the forum's public JSON. Publication times fall inside their files' windows. No Weaver additions.
