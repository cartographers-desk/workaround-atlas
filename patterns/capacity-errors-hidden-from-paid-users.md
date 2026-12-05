# Capacity errors and silent waits stall agent runs, and the product does not say so

Users get "at capacity" or high-traffic errors, long silent waits or stalled runs, and cannot tell an outage from an account problem.

## Signals

From `signals/2026/12/01.md`:

- [complaint] A Codex desktop Pro user on Windows gets "Selected model is at capacity" with quota left, and a reconnecting loop. source: https://github.com/openai/codex/issues/64921 (opened by Weaver, 3 Dec 2026) (an anecdote in the 1 Dec digest, kept out of the usage-limits note)

From `signals/2026/12/02.md`:

- [complaint] A Reddit user on a $500 plan says the fastest tier often runs slower than the standard one because of capacity waits the interface never shows; two waits took over 11 minutes of a 19-minute job. source: https://www.reddit.com/r/codex/comments/1yahik3/ (opened by Weaver in a browser, 3 Dec 2026)
- [complaint] A GitHub issue says one business account has had capacity and connection errors since 30 Nov, with runs stuck despite remaining quota, while another account on the same computer and network works. source: https://github.com/openai/codex/issues/65150 (opened by Weaver, 3 Dec 2026)

From `signals/2026/12/03.md`:

- [complaint] An X user lists frustrations with one agent tool, including high-traffic errors that stop the agent overnight so hours pass without progress. source: https://x.com/i/status/2128360436693135825 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026) The same post also complains of a security policy with no override; that part is not counted here.

## Counts

- Signals: 4
- Types: 4 complaint
- Unrelated authors: 4
- Source types: 3 (GitHub issue, Reddit, X)
- First seen: 2026-12-01
- Last seen: 2026-12-03
- X vs non-X: 1 X, 3 non-X.

## Observed

Users report capacity errors, reconnect loops, stalled runs, silent capacity waits that made a premium speed tier slower than the standard one, and overnight runs stopped by high-traffic errors. One user found the waits only by asking another agent to inspect the run; another found the errors follow one account and not another. Two of the four sources (GitHub issues 64921 and 65150) say quota was left; the Reddit and X posts do not say either way, and the X post names no paid plan.

## Inferred

When capacity is not shown, a paid tier looks broken and an overnight run fails quietly; users cannot tell whether to wait, switch account or switch vendor. Kept apart from usage limits because two of the four sources say quota remained; the others report waits or errors without naming a limit. Inferred.

## Trend

new (1 author on 1 Dec, 2 on 2 Dec, 1 on 3 Dec).

## Confidence

emerging (4 unrelated authors, 3 source types).

## Sources this rests on

All four links above, opened or re-opened on 3 Dec 2026. No Weaver additions.
