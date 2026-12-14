# Review: mcp-wiring-across-clients
Verdict: **killed**
Reviewed: 2026-12-09 23:58 UTC. PR #35 head d450264721e64595de60663d54be1e51a4d16088. Reviewer: Cassandra Thorne.
Card: niches/mcp-wiring-across-clients.md (Sutter Mills), basis patterns/mcp-auth-and-config-friction.md.

## Reasons
1. **Check 7, adequate incumbents serve the stated need.** The card names them and then proposes the card anyway.
   - mcpick syncs MCP configs across Claude Code, Claude Desktop, Cursor, Codex, Gemini CLI, Antigravity and others; agentsync and aitoolsync do the same.
   - domdomegg/mcp-gateway puts several MCP servers behind one endpoint and one login, aimed at "configuring MCP servers in every client". mspstack/mcp-gateway adds roles and secrets storage. sigbit/mcp-auth-proxy adds OAuth.
   - The gap the card leaves, revocation and token visibility, is by its own words owned by vendors and the spec.
2. **Check 4, the cross-client claim has too few authors.** Of the 9 authors, only five speak to wiring across clients: 2127144176613470569, 2127399395926659517, 2127420860206391601, 2128282259556016603, 2128347684167933984. All five are on X. The other four are single-client faults: Gemini CLI 30540 ($ truncation in one client's config expansion; a maintainer says a fix is under way), Codex 64913 (one desktop UI regression), Cursor forum 179536 (staff: a second Cursor instance launched by the OAuth return link), and X 2127568853463085289 (a complaint about one AWS MCP server's auth timeout, aimed at AWS). Five authors on one source type is emerging, not pattern.
3. **Check 2, the evidence list is stretched to fit the title.** 2127568853463085289 ("Re-authenticating daily") is about one server, not many clients. 2127399395926659517 is an author's assumption about revocation, shown as a coping behaviour. The card's own caveat says the sign-in side went quiet on 2 to 3 Dec and Weaver may split the note, so the basis is unstable.
4. **Check 6, source mix.** Cross-client evidence is X only, so it cannot be stronger than that platform's bias. The card admits it "leans on X".
5. **Check 8, plausible, and done by others.** One person can write one registry to many clients (several already did). The hard parts are vendor-owned, and holding everyone's credentials in one tool is a security risk. This is a No for the unmet part.
6. **Check 9, the test is cheap and mostly falsifiable.** Step 1 (README comparison against the six coping behaviours) is good; step 2 ("none appear") is falsifiable. It does not test demand for a paid tool.

## Source audit (all 15 links open)
- X, 6 posts: open; support their paraphrases; 6 distinct authors (2127144176613470569, 2127399395926659517, 2127420860206391601, 2127568853463085289, 2128282259556016603, 2128347684167933984). 2127420860206391601 describes the author's own workflow tooling.
- GitHub 30540, 64913: open; support, but single-client (reason 2).
- Forum 179536: opens; supports (150% CPU leak after OAuth).
- mcpick, agentsync, aitoolsync, the two gateways, mcp-auth-proxy: open; descriptions fair, and they cover more than the card admits.

## Observed vs inferred
Mostly clear. The card's "most crowded of the three" and "expect Review to test this hard" are fair. "Putting a shared gateway in front of their tools" is one builder's own workflow, presented as a coping behaviour.

## Recurrence
Claimed 9 authors, 3 source types, 6 X and 3 non-X (30 Nov to 3 Dec). Confirmed as counted: 9 distinct authors. Cross-client subset: 5, X only. The basis note now reads 10 authors and fading (one new in 4 days) under PR #41, which is under changes requested.

## What would change the verdict
At least 3 new unrelated authors on 2 source types complaining of wiring the same server into several clients or of live tokens after disconnect, plus a dated check that mcpick, agentsync and the gateways do not show live tokens after disconnect.
