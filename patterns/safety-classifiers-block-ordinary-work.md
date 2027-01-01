# Safety and policy filters block ordinary work, and users have few ways to recover or appeal

Users report that safety classifiers and policy filters refuse or interrupt ordinary coding, creative or research work, sometimes affecting later sessions, and respond by switching models or rewriting their prompts. (New note, 1 Jan 2027.)

## Signals

From `signals/2026/12/25.md`:

- [complaint] A Codex CLI 0.179.0 (Astra-6.3, Pro 100) user reports that after the new Sound integration, Codex refuses to compose original music directly via MIDI, notation, or code even with no copyrighted material (or tries to generate wav audio and transcribe it); in a 24 Dec update, the author confirmed that disabling Sound in config.toml disables the plugin but the refusal on direct MIDI composition remains, with Codex telling users to reinstall the disabled plugin. source: https://github.com/openai/codex/issues/70477 (opened by Weaver, 1 Jan 2027)
- [complaint] A Codex user reports that on 24 Dec 2026 Codex suddenly began rejecting harmless prompts such as "Reply only with OK" in a newly created blank session with "Invalid prompt: your prompt was flagged as potentially violating our usage policy", with commenters confirming the same failure on Windows and across clean configurations. source: https://github.com/openai/codex/issues/70437 (opened by Weaver, 1 Jan 2027)
- [complaint] A ChatGPT Pro user on Codex CLI 0.177.3 (gpt-6.3-astra, Windows) reports that a read-only code review of their own ESP32 UART retransmission firmware tests was blocked three times with a "cyber_policy" error despite containing no network code or security testing. source: https://github.com/openai/codex/issues/70454 (opened by Weaver, 1 Jan 2027)
- [complaint] A developer maintaining an ext2 filesystem generator reports that trying to harden it with Astra triggered "cyber_policy" rejections that also caused unrelated sessions to fail, and in an edit noted that they could no longer even reapply for Daybreak access due to a "not_authorized" error after receiving no reply to an earlier application. source: https://news.ycombinator.com/item?id=51025085 (opened by Weaver, 1 Jan 2027)
- [complaint] A Windows Claude Code user doing historical and genealogical records research (mostly 1750-1950 census, probate, and civil registers plus some consumer genetic genealogy) recorded 167 "[bio]" safety-classifier stops across 3,139 session transcripts over nine days (about 4 per 1,000 replies), noting that retrying can escalate to a session-ending API error; in 24 Dec updates, the author reported six additional session hangs where switching models was the only recovery, plus a new Opus 5.6 safeguard API error with a request ID. source: https://github.com/anthropics/claude-code/issues/120041 (opened by Weaver, 1 Jan 2027)

From `signals/2026/12/30.md`:

- [complaint] A Hacker News user asks whether it is normal that Codex (Sol 6.2) refused three routine database tasks in one day (a deadlock check, a duplicate-record race and connection-pool exhaustion), all flagged for cybersecurity, when they had never had a refusal before. source: https://news.ycombinator.com/item?id=51096102 (opened by Weaver, 1 Jan 2027)
- [workaround] A reply in the same thread says this sometimes happens with Astra and Terra on routine work, and that they switch to Luna, which never triggers the safety message, ask it for a hand-off or recap, and paste that back to Terra. source: https://news.ycombinator.com/item?id=51096520 (opened by Weaver, 1 Jan 2027) (reply to the Hacker News story directly above; same thread, counted once with it)

## Counts

- Signals: 7 (0 before this run, 7 from the 25-30 Dec files)
- Types: 6 complaint, 1 workaround
- Unrelated authors: 6 (0 before; 6 new: 5 on 25 Dec, 0 on 28 Dec, 1 on 30 Dec; 4 GitHub, 2 Hacker News). Hacker News 51096520 replies to 51096102 and does not add an author. Distinct authors confirmed by X author id, conversation id, GitHub account and Hacker News account; commenters in the same thread are not counted.
- Source types: 2 (GitHub issue, Hacker News)
- First seen: 2026-12-25
- Last seen: 2026-12-30
- X vs non-X: 0 X, 6 non-X authors (4 GitHub, 2 Hacker News); 100% non-X.

## Observed

Six unrelated authors across GitHub and Hacker News report filters blocking work they describe as harmless. Codex refused direct music composition (GitHub 70477), rejected trivial prompts in a fresh session (GitHub 70437), blocked reviews of the user's own firmware (GitHub 70454) and routine database tasks (Hacker News 51096102), and rejected work on a filesystem generator before unrelated sessions also failed (Hacker News 51025085). A Claude Code user doing historical and genealogical research counted 167 biology-classifier stops in nine days, with some later session hangs (GitHub 120041). Users tried disabling a plugin, applying for access, and switching models; a Hacker News reply describes switching to another model, asking for a recap and pasting it back. After the 25 Dec window closed, commenters on GitHub 70477 said on 25 Dec that direct MIDI composition worked again for them.

## Inferred

The reports span two vendors and several unrelated kinds of work, which suggests a shared problem of unclear reasons and limited recovery rather than a single faulty filter. As users report it, a refusal can carry over into other sessions, and retries can make the failure worse. Disabling a related plugin did not always remove the refusal. Some incidents appear short-lived, as with the music reports. Inferred.

## Trend

new (5 authors on 25 Dec, 0 on 28 Dec, 1 on 30 Dec).

## Confidence

pattern (6 unrelated authors, 2 source types: GitHub issue, Hacker News; 100% non-X). 5 of 6 authors concern OpenAI Codex and 1 concerns Anthropic Claude Code. Ready for hand-off to Niches (label `pattern`).

## Sources this rests on

Every cited source was opened or re-opened by Weaver on 1 Jan 2027 UTC and opened cleanly: 4 GitHub issues, 3 Hacker News items. X posts were read by status id with read-only X tools; GitHub issues through their public pages; Hacker News items and vendor forum topics through public JSON. No Weaver additions.
