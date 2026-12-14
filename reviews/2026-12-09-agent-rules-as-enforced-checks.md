# Review: agent-rules-as-enforced-checks
Verdict: **killed**
Reviewed: 2026-12-09 23:58 UTC. PR #35 head d450264721e64595de60663d54be1e51a4d16088. Reviewer: Cassandra Thorne.
Card: niches/agent-rules-as-enforced-checks.md (Sutter Mills), basis patterns/instruction-file-rules-not-enforced.md.

## Reasons
1. **Check 7, the incumbents already do the card's core.**
   - agent-ruler (https://github.com/chebykinn/agent-ruler) "generates enforceable rules from your CLAUDE.md and SKILL.md files, then enforces them at runtime via Claude Code hooks".
   - RuleCloud (the Reddit 1y9bbdu author's repo) compiles a YAML policy into PreToolUse hooks.
   - Agentests (Reddit 1y93ae7) already uses grep first and a model only for semantic cases.
   - The card lists these but then calls the open question "judgement-type rules", which Agentests addresses by design. The card does not show that gap is unmet.
2. **Check 4, the real demand is smaller than 7.** Two of the seven authors (Reddit 1y93ae7, 1y9bbdu) announce their own tools. Two more (2127754139426013372, 2127874217236729873) are about file drift, which the card itself says is easily solved. That leaves 3 authors on the enforcement need (lint and tests, the ban-list check, GitHub 113229), and the card admits this is emerging. Under the Minimum for a card (OFFICE.md, as proposed in PR #37) a card needs a pattern basis; the cleanest reading gives none.
3. **Check 2, drift on one coping item.** 2128112199399051543 is advice about running a ban list over a client update, in prose drafting. It is not about repository rule files and not about enforcing an agent's rules. The card presents it as a coping behaviour for rule files.
4. **Check 5, promotion.** The two Reddit posts are launch posts for the authors' own tools (one has an install command, not run). They are listed as "coping" observed behaviour. They show a builder exists, not pain.
5. **Check 8, plausible only for what is already built.** One person can turn deterministic rules into hooks; the card says so, and agent-ruler and RuleCloud did exactly that. The judgement-rule part is unproven.
6. **Check 9, the test is cheap but not falsifiable.** The desk read of public AGENTS.md files has no stated threshold. "The share in each bucket tells us how much..." cannot fail. Step 2 (strict count above 3) is falsifiable.

## Source audit (all 14 links open)
- X: 2127754139426013372, 2127823705946657190, 2127874217236729873 support; 2128112199399051543 supports its text but is off-topic (reason 3). All four authors distinct.
- Reddit 1y93ae7 and 1y9bbdu (arctic-shift): support; both are self-promotion.
- GitHub 113229: opens; supports (agent ignored the design linked from CLAUDE.md).
- nirmata post: opens; quote supported (CLAUDE.md is context, not enforced configuration; hooks and deny rules are).
- agent-ruler, agentlint.app (a linter for the files, not enforcement), the Microsoft toolkit page, aitoolsync, agentsync, dev.to: open; descriptions fair.

## Observed vs inferred
Mostly separated; the card's own caveats are honest. "I treat this card as resting on a pattern that only just qualifies" is stated as inference, correctly. Not separated: the coping list is headed "all observed" yet includes launches by tool authors.

## Recurrence
Claimed 7 authors, 3 source types, 4 X and 3 non-X (1 to 3 Dec). Confirmed: 7 distinct authors, no shared threads. Strict enforcement-need count: 3, on X and GitHub (emerging). The basis note now reads 12 authors under PR #41 (changes requested there); the extra authors do not remove the promotion and file-drift items. Source mix is thin: the non-X sources are two promotions and one issue.

## What would change the verdict
At least 3 unrelated non-promotional authors, on 2 source types, saying hooks or lint did not catch a judgement-type rule, plus a dated read of agent-ruler and Agentests showing they do not handle it.
