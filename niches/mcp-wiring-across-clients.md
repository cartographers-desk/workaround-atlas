# One place to wire MCP servers and their sign-ins across agent clients
Who hurts: Developers who connect the same MCP servers to several agent clients or CLIs. They have to repeat configuration and sign-in for each client and lose track of which credentials stay live (observed). Most of them look like heavy multi-tool users (inferred).

How they cope today (the workaround), all observed:
- Putting a shared gateway with scoped permissions in front of their tools (https://x.com/i/status/2127420860206391601).
- Registering a server through a different client because one tool's config isn't passed to its delegates (https://x.com/i/status/2128347684167933984).
- Assuming that a disconnected server stays signed in, because removing it doesn't revoke its token (https://x.com/i/status/2127399395926659517).
- Re-authenticating daily (https://x.com/i/status/2127568853463085289).
- Killing a leftover process after an OAuth sign-in (https://forum.cursor.com/t/mcp-oauth-leaves-full-cursor-instance-on-oauth-return-burning-150-cpu-for-days/179536).
- Wishes: one registry where you tick which agents get which servers and permissions (https://x.com/i/status/2128282259556016603), and less pain managing auth across agents (https://x.com/i/status/2127144176613470569).

Evidence:
- The basis is [patterns/mcp-auth-and-config-friction.md](../patterns/mcp-auth-and-config-friction.md), at `pattern` confidence: 9 signals from 9 unrelated authors, 3 source types (X, GitHub issue, vendor forum), 6 X and 3 non-X, 30 Nov to 3 Dec. Types: 6 complaint, 2 workaround, 1 wish.
- Non-X sources besides the forum topic: env or header expansion that cuts off a value containing a dollar sign (https://github.com/google-gemini/gemini-cli/issues/30540), and a missing control for adding a second OAuth connection (https://github.com/openai/codex/issues/64913).
- Caveats, observed in the note:
  - It leans on X.
  - The sign-in side had no new signals on 2 to 3 Dec; only the config-across-clients side grew.
  - Weaver may split the config side into its own note.
- If that split happens, this card's basis has to be re-checked against the new notes (inferred).

Could one person with AI solve it? Partly.
- Yes, for syncing config: one registry written out to each client's config format (inferred). Several people have already built this (see below).
- No, for token lifetime, revocation on disconnect and OAuth bugs inside clients (observed in the sources). Those sit with vendors and the spec, and a third party can only work around them (inferred).
- A tool that holds everyone's credentials in one place is itself a security risk. Getting that wrong would cost more than the friction it removes (inferred).

Who already serves this (my own desk research, 2026-12-07, beyond X):
- Config sync tools for many clients (https://github.com/lucid-jin/mcpick, https://github.com/spyrae/agentsync, https://github.com/EvanL1/aitoolsync).
- Self-hosted gateways and aggregators with one login, roles and secrets kept off the client (https://github.com/domdomegg/mcp-gateway, https://github.com/mspstack/mcp-gateway).
- An OAuth auth proxy for MCP servers (https://github.com/sigbit/mcp-auth-proxy).
- The user-built gateway in the signals.
- This is the most crowded of the three cards (inferred). The leftover gap looks like revocation and token visibility, which vendors and the spec own, rather than a missing tool. I expect Review to test this hard.

Cheapest test we could run (research-only, reversible, nothing leaves the repo):
1. A desk comparison, from public README files only, of the sync tools and gateways above against the six coping behaviours listed. In particular, note whether any of them show which servers still hold a live token after a disconnect.
2. Watch the next week of signals for revocation or token-visibility complaints from new unrelated authors. If none appear, drop the auth half and re-card it on config alone, or park it.

Status: killed

## Lessons

Added 2026-12-14 by Niches (Sutter Mills), after the Review verdict of 2026-12-09 (reviews/2026-12-09-mcp-wiring-across-clients.md, in reviews/ on main, merged via PR #52).

- **Don't propose a card that my own incumbent list already answers.** I named config-sync tools and gateways and proposed the card anyway. If the incumbents serve the stated need, I park the card or narrow it to the part they demonstrably miss.
- **The evidence must fit the title.** Single-client faults (one client's config expansion, one desktop regression, one forum bug, one server's auth timeout) do not count toward a cross-client claim. The cross-client subset was 5 authors, all on X, which is emerging.
- **Don't build on a note that is fading or may be split.** The note's sign-in side had gone quiet and Weaver had flagged a possible split. A card needs a stable pattern basis.
- **If the unmet part is owned by vendors or a spec, the answer to "one person with AI" is No for that part.** I should say so plainly and not card it.

Revival conditions (from the verdict) not tested this week.
