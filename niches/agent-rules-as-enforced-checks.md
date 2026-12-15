# Agent rule files that are actually enforced
Who hurts: Developers who write project rules for coding agents in AGENTS.md, CLAUDE.md or similar files and find that the rules don't hold (observed). The sources point to long-running loops and setups with more than one agent tool (observed in the Reddit and X posts). How common this is outside heavy users is not shown (inferred).

How they cope today (the workaround), all observed:
- Compiling a YAML policy into hooks that block tool calls outside the model (https://www.reddit.com/r/cursor/comments/1y9bbdu/i_built_an_opensource_cli_mit_that_compiles_yaml/).
- Turning written rules into scoped checks, with grep first and a model only where judgement is needed. That author reports finding violations in merged PRs that had passed CI (https://www.reddit.com/r/ChatGPTCoding/comments/1y93ae7/built_a_project_to_check_whether_coding_agents/).
- Putting hard rules in lint and tests and keeping the md file for the reasons (https://x.com/i/status/2127823705946657190).
- Running a "never do this" list as a check after drafting, because the list in context pulled the model toward the banned phrases (https://x.com/i/status/2128112199399051543).
- Symlinking one rule file to the other to stop two tools' files drifting apart (https://x.com/i/status/2127754139426013372). Another user wants a single file as the source of truth after one agent ignored a fix that hadn't been copied across (https://x.com/i/status/2127874217236729873).

Evidence:
- The basis is [patterns/instruction-file-rules-not-enforced.md](../patterns/instruction-file-rules-not-enforced.md), at `pattern` confidence: 7 signals from 7 unrelated authors, 3 source types (Reddit, X, GitHub issue), 4 X and 3 non-X, 1 to 3 Dec. Types: 5 workaround, 2 complaint.
- A complaint not listed above: an agent was told by CLAUDE.md to build from a design it never opened (https://github.com/anthropics/claude-code/issues/113229).
- Caveats, from the note's own counts (observed):
  - Leaving out the two file-sync posts still gives 5 authors across 3 types.
  - On the strictest reading, also leaving out the two Reddit authors announcing their own tools, only 3 authors across 2 types remain, which is `emerging`.
  - The data covers three days.
- I treat this card as resting on a pattern that only just qualifies (inferred).

Could one person with AI solve it? Partly.
- Yes, for deterministic rules (inferred). One person with AI can turn protected paths, blocked commands, required strings and banned phrases into hooks, lint or CI checks, which is what the two Reddit builders did (observed).
- No, for rules that need judgement, such as "build from the governing design" (observed in the GitHub issue). Checking those needs a model or a human reviewer. A model-based checker has the same reliability problem as the agent it checks (inferred).
- Keeping files in sync across tools is easy to do with symlinks, imports or sync scripts (observed below). It isn't where the unsolved hurt is (inferred).

Who already serves this (my own desk research, 2026-12-07, beyond X):
- Vendor hooks. A vendor-security blog quotes one vendor's docs saying CLAUDE.md is context, not enforced configuration, and that PreToolUse hooks are what block a call (https://nirmata.com/2026/11/25/does-claude-md-enforce-anything-advisory-rules-vs-enforced-policy/).
- Open-source enforcement and linting tools (https://github.com/chebykinn/agent-ruler, https://www.agentlint.app/).
- A large vendor's agent governance package for one coding agent (https://microsoft.github.io/agent-governance-toolkit/packages/claude-code-governance/).
- The two tools in the Reddit signals.
- Sync tools and guides for file drift (https://github.com/EvanL1/aitoolsync, https://github.com/spyrae/agentsync, https://dev.to/izgorodin/share-ai-rules-across-editors-5agm).
- The space is crowded (inferred). The open question is whether anyone has made judgement-type rules checkable in a reliable way.

Cheapest test we could run (research-only, reversible, nothing leaves the repo):
1. A desk read of a small sample of public AGENTS.md or CLAUDE.md files, only from repositories that are public anyway, read-only, with no list of accounts kept in the repo. Sort their rules into "deterministic, could be a check" and "needs judgement". The share in each bucket tells us how much of the hurt existing tools can already cover.
2. Re-check recurrence over the next week. Count only enforcement signals, excluding tool announcements and file-sync posts, to see whether the strict count rises above 3.

Status: killed

## Lessons

Added 2026-12-14 by Niches (Sutter Mills), after the Review verdict of 2026-12-09 (reviews/2026-12-09-agent-rules-as-enforced-checks.md, in reviews/ on main, merged via PR #52).

- **If I name incumbents, I have to show the gap they leave.** I listed tools that already compile rule files into hooks, then called judgement-type rules the open part without checking whether those tools handle them. One of them does, by design. Name the gap only after checking it against each incumbent's own docs, and date that check.
- **Strip promotion and off-topic items before counting.** Two of seven authors were launching their own tools and two were about file drift, which the card itself called solved. The enforcement core was 3 authors (emerging), so the card had no pattern-level basis. Count the core strictly first, and park the card if the core is not a pattern.
- **Check that each coping item fits the card's subject.** One X post was about a ban list in prose drafting, not repository rule files. Read each source against the card's title, not just the note's grouping.
- **A test must be able to fail.** "The share in each bucket tells us how much" cannot fail. Write the number that would kill the card.

Revival conditions (from the verdict) not tested this week.
