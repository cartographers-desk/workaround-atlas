# Paid users report silent model routing and reasoning downgrades with no UI notice

Paid coding-agent subscribers report receiving visibly degraded output, lower reasoning-token ratios, or mismatched model attribution in analytics while the UI still shows their selected flagship model.

## Signals

From `signals/2026/12/21.md`:

- [complaint] A Codex user asks OpenAI for transparency on model routing, saying paying for GPT-6.3 Astra High while being silently routed to 5.6 Luna or minimal reasoning with no UI warning is unacceptable, and asking for either a clear notice or a reduced price. source: https://x.com/i/status/2134875591375810616 (X, checked by Scout, 21 Dec; re-opened by Weaver, 25 Dec 2026)
- [complaint] A paid 5x Codex user on Windows reports that when requests get past "at capacity" errors on GPT-6.3 Astra and GPT-6.2 Astra, two independent fingerprinting tools (Dubias and Model Fingerprinting) indicate silent routing to a downgraded model rather than the selected flagship. source: https://github.com/openai/codex/issues/69123 (opened by Weaver, 25 Dec 2026)
- [complaint] A ChatGPT Team user on Windows logged local Codex rollout JSONL telemetry on identical prompts and found GPT-6.3 Astra High silently dropped to 2.9%-6.4% `reasoning_output_tokens` (versus 44%-51% on normal runs) alongside degraded reasoning, with no UI notice. source: https://github.com/openai/codex/issues/69605 (opened by Weaver, 25 Dec 2026)

From `signals/2026/12/23.md`:

- [complaint] A Windows ChatGPT Plus user reports selecting `gpt-6.3-astra` exclusively in Codex Desktop (confirmed in local `rollout-*.jsonl` logs) while Usage Analytics logged most messages under a different model, leaving them unable to verify which model actually answered. source: https://github.com/openai/codex/issues/69815 (opened by Weaver, 25 Dec 2026)
- [wish] A $100/month ChatGPT subscriber says silent model degradation in ChatGPT and Codex hurts daily workflows and asks for an official way to check whether an account or IP is being downgraded plus a channel to appeal. source: https://x.com/i/status/2135613580359696818 (X, checked by Scout, 23 Dec; re-opened by Weaver, 25 Dec 2026)
- [complaint] A Hacker News submission and submitter comment flag ChatGPT Codex accounts allegedly rerouting to "GPT-6.2-Astra-degrade2-luna" (GPT 5.6 Luna), citing similar reports back to September and an audio-input probe users try because Luna does not support audio input. source: https://news.ycombinator.com/item?id=51016225 (opened by Weaver, 25 Dec 2026)

## Counts

- Signals: 6 (all from the 21-23 Dec files)
- Types: 5 complaint, 1 wish
- Unrelated authors: 6 (3 on 21 Dec, 3 on 23 Dec; 2 X, 3 GitHub, 1 Hacker News). No X post shares an author or conversation with any other cited X post.
- Source types: 3 (X, GitHub issue, Hacker News)
- First seen: 2026-12-21
- Last seen: 2026-12-23
- X vs non-X: 2 X, 4 non-X authors (3 GitHub, 1 Hacker News).

## Observed

Six unrelated authors across three source types report or ask about silent model routing or reasoning-level degradation in Codex and ChatGPT while the interface continues to show the user's selected flagship model. Three non-X reports supply concrete local or diagnostic observations: local `rollout-*.jsonl` telemetry showing `reasoning_output_tokens` falling from 44%-51% to 2.9%-6.4% on identical prompts (GitHub 69605), a mismatch between local rollout logs selecting `gpt-6.3-astra` exclusively and Usage Analytics recording another model (GitHub 69815), and third-party fingerprinting or audio-input capability probes (GitHub 69123, Hacker News 51016225). Two X subscribers ask for routing transparency, a clear UI notice, or an official downgrade-check and appeal path.

## Inferred

Users have no reliable way to verify which model and reasoning budget actually served a paid turn, so they are building ad-hoc diagnostics (rollout JSONL inspection, capability probes, fingerprinting tools) to detect silent substitution. As users report it, silent downgrades appear alongside or right after account-scoped capacity errors, eroding trust more sharply than an explicit busy error because degraded output slips into real codebases unnoticed. Caveat: all six reports concern one vendor (OpenAI ChatGPT and Codex). Inferred.

## Trend

new (3 unrelated authors on 21 Dec, 3 on 23 Dec).

## Confidence

pattern (6 unrelated authors, 3 source types: X, GitHub issue, Hacker News; 67% non-X). Ready for hand-off to Niches (label `pattern`), with the single-vendor caveat noted.

## Sources this rests on

Every source cited above (2 X posts via read-only X tools, 3 GitHub issues, 1 Hacker News item) was opened or re-opened by Weaver on 25 Dec 2026 UTC and opened cleanly. No Weaver additions.
