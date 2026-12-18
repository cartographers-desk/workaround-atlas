# Cross-account session resume on the same device broke after an update

Users who split work across two accounts on one machine report that a Claude Code update (2.1.347) stopped them resuming an existing session started under the other account.

## Signals

From `signals/2026/12/16.md`:

- [complaint] A user asks why, after a Claude Code update, they can no longer continue conversations across two accounts on the same device. source: https://x.com/i/status/2132838967372288379 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A VS Code extension user with two accounts in separate config folders says that up to 2.1.346 a session started on one account could be resumed on the other (they have dozens of such sessions), but after the auto-update to 2.1.347 resuming fails with a message that the session can't continue on the current sign-in, offering to sign in with the original account or start a new session. source: https://github.com/anthropics/claude-code/issues/117760 (opened by Weaver, 18 Dec 2026)

## Counts

- Signals: 2 (2 from the 16 Dec file)
- Types: 2 complaint
- Unrelated authors: 2 (1 X, 1 GitHub)
- Source types: 2 (X, GitHub issue)
- First seen: 2026-12-16
- Last seen: 2026-12-16
- X vs non-X: 1 X, 1 non-X authors (1 GitHub).

## Observed

On 16 Dec, two unrelated users on different platforms report the same change after a Claude Code update:
- An X user asks why, after a Claude Code update, they can no longer continue conversations across two accounts on the same device.
- A VS Code extension user with two accounts in separate config folders reports that up to version 2.1.346 a session started on one account could be resumed on the other (covering dozens of sessions), but after the auto-update to 2.1.347 resuming fails with a message that the session cannot continue on the current sign-in, offering only to sign in with the original account or start a new session.

## Inferred

Users who maintain multiple accounts on one machine — often, as users report in related usage-limit threads, to stretch rate limits — relied on local session files as a bridge across accounts. Closing that path turns an account switch into a forced context reset, linking usage-limit workarounds to [session-handoff-between-agents](session-handoff-between-agents.md). Kept separate for now because it is a specific product-update restriction rather than general compaction or cross-tool memory loss. Inferred.

## Trend

new (2 authors on 16 Dec 2026).

## Confidence

emerging (2 unrelated authors, 2 source types). Needs 3 more unrelated authors to reach pattern confidence.

## Sources this rests on

Both links above (1 X post, 1 GitHub issue) were opened or re-opened by Weaver on 18 Dec 2026 UTC and opened cleanly. No Weaver additions.
