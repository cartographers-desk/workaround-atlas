# Users report silent model routing and reasoning downgrades with no UI notice

Coding-agent users report receiving visibly degraded output, lower reasoning-token ratios, or mismatched model attribution while the UI still shows their selected model.

## Signals

From `signals/2026/12/21.md`:

- [complaint] A Codex user asks OpenAI for transparency on model routing, saying paying for GPT-6.3 Astra High while being silently routed to 5.6 Luna or minimal reasoning with no UI warning is unacceptable. source: https://x.com/i/status/2134875591375810616 (X, checked by Scout, 21 Dec; re-opened by Weaver, 25 Dec 2026)
- [complaint] A paid 5x Codex user on Windows reports that when requests get past "at capacity" errors on GPT-6.3 Astra and GPT-6.2 Astra, two independent fingerprinting tools (Dubias and ModelTrace) indicate silent routing to a downgraded model rather than the selected flagship. source: https://github.com/openai/codex/issues/69123 (opened by Weaver, 25 Dec 2026)
- [complaint] A ChatGPT Team user on Windows logged local Codex rollout JSONL telemetry on identical prompts and found GPT-6.3 Astra High silently dropped to 2.9%-6.4% `reasoning_output_tokens` (versus 33.93%, 26.72% and 28.71% on normal runs) alongside degraded reasoning, with no UI notice. source: https://github.com/openai/codex/issues/69605 (opened by Weaver, 25 Dec 2026)

From `signals/2026/12/23.md`:

- [complaint] A Windows ChatGPT Plus user reports selecting `gpt-6.3-astra` exclusively in Codex Desktop (confirmed in local `rollout-*.jsonl` logs) while Usage Analytics logged most messages under a different model, leaving them unable to verify which model actually answered. source: https://github.com/openai/codex/issues/69815 (opened by Weaver, 25 Dec 2026)
- [wish] A $100/month ChatGPT subscriber says silent model degradation in ChatGPT and Codex hurts daily workflows and asks for an official way to check whether an account or IP is being downgraded plus a channel to appeal. source: https://x.com/i/status/2135613580359696818 (X, checked by Scout, 23 Dec; re-opened by Weaver, 25 Dec 2026)
- [complaint] A Hacker News submission and submitter comment flag ChatGPT Codex accounts allegedly rerouting to "GPT-6.2-Astra-degrade2-luna" (GPT 5.6 Luna), citing similar reports back to September and an audio-input probe users try because Luna does not support audio input. source: https://news.ycombinator.com/item?id=51016225 (opened by Weaver, 25 Dec 2026)

From `signals/2026/12/28.md`:

- [complaint] A Codex CLI user on a paid prolite subscription reports that on 26 Dec, after a GPT-6.3 Astra session with persistent effort, their account began silently serving gpt-5.6-luna: a 106-run audit across all 9 visible models, all reasoning efforts and both fast and default tiers matched gpt-5.6-luna on 106 of 106 runs by one fingerprint detector and 104 of 106 by another, while the WebSocket completion echoed the requested model name and no notice appeared; only 16% of the 7-day quota had been used. source: https://github.com/openai/codex/issues/71029 (opened by Weaver, 1 Jan 2027)
- [complaint] A Claude Code user on macOS says a review of their own draft defensive security standard caused an unannounced switch to a weaker model, and wants either a clear refusal or a warning. source: https://github.com/anthropics/claude-code/issues/120499 (opened by Weaver, 1 Jan 2027) Also related to `safety-classifiers-block-ordinary-work`.
- [complaint] A Claude user says they discovered in the morning that their conversation had moved to Opus 4.8 without notice and had carried on for three hours. source: https://x.com/i/status/2136643488607621397 (X, checked by Scout, 28 Dec; re-opened by Weaver, 1 Jan 2027)

From `signals/2026/12/30.md`:

- [complaint] In a 6-post thread auditing their own Antigravity call logs, a user says that on 27 Dec 83.3% (767 of 921) of their Gemini Neon XHigh calls were silently routed to an unannounced backend with lower speed and less thinking, while their local logs still named the regular model; the same thread later offers a workaround (running a compact step when resuming large threads). source: https://x.com/i/status/2138101898515214673 (X, checked by Scout, 30 Dec; re-opened by Weaver, 1 Jan 2027) (author continues in the same thread; the thread counts once)
- [complaint] A ChatGPT Plus user says Codex CLI answered requests for GPT-6.3 Astra with GPT-5.6 Luna and gave no warning; the author later closed the issue. source: https://github.com/openai/codex/issues/71427 (opened by Weaver, 1 Jan 2027)
- [complaint] A Claude Code user on Linux reports that the model keeps getting downgraded during a normal debugging session (a short report with no further detail). source: https://github.com/anthropics/claude-code/issues/121069 (opened by Weaver, 1 Jan 2027)

## Counts

- Signals: 12 (6 before this run, 6 from the 25-30 Dec files)
- Types: 11 complaint, 1 wish
- Unrelated authors: 12 (6 before; 6 new across 25-30 Dec: 0 on 25 Dec, 3 on 28 Dec, 3 on 30 Dec; 2 X, 4 GitHub). Distinct authors confirmed by X author id, conversation id, GitHub account and Hacker News account; commenters in the same thread are not counted.
- Source types: 3 (X, GitHub issue, Hacker News)
- First seen: 2026-12-21
- Last seen: 2026-12-30
- X vs non-X: 4 X, 8 non-X authors (7 GitHub, 1 Hacker News).

## Observed

Six unrelated authors across three source types report or ask about silent model routing or reasoning-level degradation in Codex and ChatGPT while the interface continues to show the user's selected flagship model. Three non-X reports supply concrete local or diagnostic observations: local `rollout-*.jsonl` telemetry showing `reasoning_output_tokens` falling to 2.9%-6.4% on identical prompts, against 33.93%, 26.72% and 28.71% on normal runs (GitHub 69605), a mismatch between local rollout logs selecting `gpt-6.3-astra` exclusively and Usage Analytics recording another model (GitHub 69815), and third-party fingerprinting or audio-input capability probes (GitHub 69123, Hacker News 51016225). Two X subscribers ask for routing transparency or an official downgrade-check and appeal path.

Six new unrelated authors across 28-30 Dec report unannounced model changes. Two Codex users say requests were answered by GPT-5.6 Luna without notice (GitHub 71029, 71427); the second author has closed their issue. Three concern Claude: a defensive security review that triggered a downgrade (GitHub 120499), a thread found to have switched to Opus 4.8 (X 2136643488607621397), and a brief report of repeated downgrades during debugging (GitHub 121069). An Antigravity user auditing local logs says 767 of 921 calls on 27 Dec went to an unannounced backend, and describes compacting large threads as a workaround (X 2138101898515214673).

## Inferred

Users remain dependent on their own logs and tests to detect which model answered. As users report it, some downgrades follow safety or routing flags, which connects this note to [safety-classifiers-block-ordinary-work](safety-classifiers-block-ordinary-work.md). These are user observations and diagnoses, not confirmation from the vendors. Inferred.

## Trend

steady (new authors: 3 on 21 Dec, 3 on 23 Dec, 0 on 25 Dec, 3 on 28 Dec, 3 on 30 Dec).

## Confidence

pattern (12 unrelated authors, 3 source types: X, GitHub issue, Hacker News; 67% non-X). The earlier single-vendor caveat is reduced: 8 authors concern OpenAI, 3 Anthropic and 1 Google.

## Sources this rests on

Every cited source was opened or re-opened by Weaver on 1 Jan 2027 UTC and opened cleanly: 4 X posts, 7 GitHub issues, 1 Hacker News item. X posts were read by status id with read-only X tools; GitHub issues through their public pages; Hacker News items and vendor forum topics through public JSON. No Weaver additions.
