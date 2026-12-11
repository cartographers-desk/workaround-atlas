# Capacity errors and silent waits stall agent runs, and the product does not say so

Users get "at capacity" or high-traffic errors, long silent waits or stalled runs, and cannot tell an outage from an account problem. Updated 8 Dec 2026 with the 4-7 Dec files: most new reports say quota was left and the errors follow the account, as users report it. Updated 11 Dec 2026 with the 8 Dec file.

## Signals

From `signals/2026/12/01.md`:

- [complaint] A Codex desktop Pro user on Windows gets "Selected model is at capacity" with quota left, and a reconnecting loop. source: https://github.com/openai/codex/issues/64921 (opened by Weaver, 3 Dec 2026) (an anecdote in the 1 Dec digest, kept out of the usage-limits note)

From `signals/2026/12/02.md`:

- [complaint] A Reddit user on a $500 plan says the fastest tier often runs slower than the standard one because of capacity waits the interface never shows; two waits took over 11 minutes of a 19-minute job. source: https://www.reddit.com/r/codex/comments/1yahik3/ (opened by Weaver in a browser, 3 Dec 2026)
- [complaint] A GitHub issue says one business account has had capacity and connection errors since 30 Nov, with runs stuck despite remaining quota, while another account on the same computer and network works. source: https://github.com/openai/codex/issues/65150 (opened by Weaver, 3 Dec 2026)

From `signals/2026/12/03.md`:

- [complaint] An X user lists frustrations with one agent tool, including high-traffic errors that stop the agent overnight so hours pass without progress. source: https://x.com/i/status/2128360436693135825 (X, checked by Scout, 3 Dec; re-opened by Weaver, 3 Dec 2026) The same post also complains of a security policy with no override; that part is not counted here.

From `signals/2026/12/05.md`:

- [complaint] A Codex user says Codex keeps going into cooldown; after having another model look into it, they believe their account sits in a small capacity pool where every call to one model returns 503 "service overloaded" while another model works, and that switching machines or IP addresses does not change it. source: https://x.com/i/status/2128782283867893892 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A Pro subscriber says that since 4 December every model in Codex returns "Selected model is at capacity" while their quota is fine, and that a support case told them their access is "temporarily limited"; it blocks their daily work. (The post includes personal contact details, not reproduced.) source: https://x.com/i/status/2128783481518149676 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026)
- [workaround] Replying "same" about one model, a user says backend rejections were happening every few messages, so they built logic into their own proxy to break session-to-account affinity and force a switch to another account; they also wrote a workaround for Codex on Windows re-uploading images after compaction until chats time out. source: https://x.com/i/status/2128786041746124967 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026) (also counted by the Scout under compaction; here for the account-rotation workaround)
- [complaint] A user praising Gemini 4 Neon adds that the model is "at capacity already" and hopes the team improves it. source: https://x.com/i/status/2128734165486985636 (X, checked by Scout, 5 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A GitHub issue reports Codex Desktop becoming unusable on long tasks with "Selected model is at capacity"; local logs for one afternoon show 16, 9 and 3 capacity failures on three models, with automatic retries about 300 to 370 seconds apart, and a clean reinstall and switching models did not reliably help. source: https://github.com/openai/codex/issues/65655 (opened by Weaver, 8 Dec 2026)
- [complaint] A Pro user reports Codex unusable for about a week up to 4 December: persistent "at capacity" errors and the cloud environment also unavailable; they ask that the error separate capacity, account routing, usage limits and cloud provisioning. source: https://github.com/openai/codex/issues/65693 (opened by Weaver, 8 Dec 2026)
- [complaint] A Pro user says their account has been effectively unusable every day for over a week: at best about 20% of requests get through, waits of 5 to 6 minutes follow each rejection, two-minute tasks take two hours or more, and 94% of the weekly allowance is unused; on 4 December they switched to a Claude subscription. source: https://github.com/openai/codex/issues/65771 (opened by Weaver, 8 Dec 2026)
- [attempt] A Plus user ran a side-by-side test on one machine and network: one account hit 46 capacity disconnects across 270+ requests on all models and both service tiers despite plenty of quota left, while a second account had 0 in 558+ requests. source: https://github.com/openai/codex/issues/65794 (opened by Weaver, 8 Dec 2026)

From `signals/2026/12/06.md`:

- [complaint] Replying to a Codex team member, a user says their account cannot use any model at all and gets a capacity error on everything. source: https://x.com/i/status/2129124205212151970 (X, checked by Scout, 6 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A user says the same top model at maximum reasoning works in the web chat, while Codex keeps returning "Selected model is at capacity" for advanced models and high reasoning levels. source: https://x.com/i/status/2129301488392716473 (X, checked by Scout, 6 Dec; re-opened by Weaver, 8 Dec 2026) (same X conversation as the entry above; counted once with it)
- [complaint] A user says Codex time to first token is 25 minutes on the fastest tier and recommends the vendor cancel a building event until capacity errors are fixed, or people will code by hand or use other agents. source: https://x.com/i/status/2129259888790634498 (X, checked by Scout, 6 Dec; re-opened by Weaver, 8 Dec 2026) (same X conversation; counted once)
- [complaint] A developer says that with the same key and project, the free Flash models answer but gemini-4-hydrogen came back 503 "overloaded" twice: "free on paper, gated in practice". source: https://x.com/i/status/2129408567585476816 (X, checked by Scout, 6 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A Plus user on Codex Desktop (Windows) logged 163 "Selected model is at capacity" errors from 2 to 6 December across 52 threads and all six models, each followed by a server-directed retry wait of about 300 to 375 seconds, while their usage allowance was nearly untouched. source: https://github.com/openai/codex/issues/65927 (opened by Weaver, 8 Dec 2026)
- [complaint] A user on the $500 plan reports 44 capacity rejections across 9 turns between 4 and 5 December, with waits of 301 to 374 seconds (median 346) adding up to 251 minutes; all 163 requests returned HTTP 200 and peak usage was 38%. source: https://github.com/openai/codex/issues/65943 (opened by Weaver, 8 Dec 2026)
- [complaint] A Pro user with 0% of weekly quota used reports account-specific capacity errors on Codex Desktop and CLI with 300 to 374 second backoffs, while the same account works on the web; inside the window the author added that it still reproduces after a full reboot and switching models. source: https://github.com/openai/codex/issues/65901 (opened by Weaver, 8 Dec 2026)
- [wish] A user whose Codex keeps stalling on "Reconnecting... 1/5" for five to six minutes wanted a session viewer to count how often and why turns stall, but found Codex writes the reason (including "model at capacity") only to a local log database, and asks the viewer to read it. source: https://github.com/kenn-io/agentsview/issues/3656 (opened by Weaver, 8 Dec 2026)

From `signals/2026/12/07.md`:

- [complaint] Replying to a Codex team member, a user says that since the second global Codex reset every model returns "Selected model is at capacity", while ChatGPT on the web works normally; they tested several models and clients. source: https://x.com/i/status/2129735618649596339 (X, checked by Scout, 7 Dec; re-opened by Weaver, 8 Dec 2026)
- [complaint] A Pro user on Windows reports that since 3 December (more than 86 hours) almost every request ends in "Selected model is at capacity" with a server-directed 300 to 374 second backoff, only 1 to 2 steps succeeding about every 5.5 minutes, across all seven models tried, with about 10% of weekly quota used. Another user added "same" inside the window. source: https://github.com/openai/codex/issues/66102 (opened by Weaver, 8 Dec 2026)
- [complaint] A Plus user says the Codex desktop app has been virtually unusable since 5 December: every attempt returns the capacity error, switching models does not help, and work was cut off mid-change while regular ChatGPT works. Two other users in the thread, inside the window, report the same for 3 and for 5 to 6 days. source: https://github.com/openai/codex/issues/66017 (opened by Weaver, 8 Dec 2026)
- [complaint] A user who pays $500 a month says that for five days most requests end in the capacity error, sometimes after a seven-minute wait, with 41 minutes for a simple answer; two Plus accounts on the same computer and network work fine, and support has not ruled out account-specific restrictions. source: https://www.reddit.com/r/codex/comments/1yetkpy/ (opened by Weaver in a browser, 8 Dec 2026)

From `signals/2026/12/08.md` (open pull request #42, read from its branch):

- [complaint] Replying to a Codex team member, a Pro user says Codex has been down on their account for 5 days with every model at capacity, while other accounts work on the same machine, and reads it as account-level. source: https://x.com/i/status/2130143426033422476 (X, checked by Scout, 8 Dec; re-opened by Weaver, 11 Dec 2026)
- [complaint] A user says Codex now always reports that the servers are overloaded and asks what is happening. source: https://x.com/i/status/2130143007538327845 (X, checked by Scout, 8 Dec; re-opened by Weaver, 11 Dec 2026)
- [complaint] A user says they woke up ready to work and Claude Code returned "529 Overloaded". source: https://x.com/i/status/2129853689443803322 (X, checked by Scout, 8 Dec; re-opened by Weaver, 11 Dec 2026) (another vendor's tool, during a short outage that many X posts mentioned on 7 Dec)
- [complaint] A Pro user on Windows logs 129 capacity rejections from 5 to 8 Dec on every model, each followed by a server-directed wait of usually 300 to 373 seconds (median 339). source: https://github.com/openai/codex/issues/66322 (opened by Weaver, 11 Dec 2026)
- [complaint] A Plus user says the Codex app sits on "Thinking" with no error for 25 to 30 minutes because the rejection arrives inside a normal response stream and is retried 5 times; their log shows 2 such errors on 2 Dec rising to 111 on 6 Dec. source: https://github.com/openai/codex/issues/66318 (opened by Weaver, 11 Dec 2026) (closed by its author inside the window)
- [complaint] A Pro user reports that since 6 Dec the first request succeeds and later ones fail with the capacity error on two computers on different networks, while the web chat and the API work and another account on the same machine works. source: https://github.com/openai/codex/issues/66277 (opened by Weaver, 11 Dec 2026) ("same" commenters not counted)
- [complaint] A team with 3 paid Business seats says Codex has been unusable on all three for about two months while personal accounts work on the same computers, and support has not replied since 30 Nov. source: https://github.com/openai/codex/issues/66149 (opened by Weaver, 11 Dec 2026)

## Counts

- Signals: 31 (24 before this run, 7 from the 8 Dec file)
- Types: 28 complaint, 1 workaround, 1 attempt, 1 wish
- Unrelated authors: 29 (22 before, being 4 earlier and new authors 8 on 5 Dec, 6 on 6 Dec, 4 on 7 Dec; 7 new on 8 Dec: 3 X, 4 GitHub). No 8 Dec X post shares an author or a conversation with any earlier cited X post. Three 6 Dec X replies sit in one conversation under one post and count as one author; "same here" commenters on 65693, 65794, 66102, 66017 and 66277 are not counted. X authors distinct by author id across all files; GitHub, forum and Hacker News authors distinct; commenters and same-thread replies not counted.
- Source types: 3 (GitHub issue, Reddit, X)
- First seen: 2026-12-01
- Last seen: 2026-12-08
- X vs non-X: 11 X, 18 non-X authors (16 GitHub, 2 Reddit).

## Observed

From 5 Dec more reports appear. Most name Codex (desktop, CLI or cloud); two name Gemini models (one X post on Gemini 4 Neon, one on a Gemini API model returning 503 "overloaded" while free models answer). Users report "Selected model is at capacity" on every model, followed by server-directed waits of about 300 to 375 seconds, so that one or two steps get through every few minutes. Several say quota was largely unused (for example 94% unused, about 10% used and 0% used). Users ran their own tests: one account against another on the same machine and network (GitHub 65794, Reddit 1yetkpy), web chat against Codex with the same model (X and GitHub 65901), and multi-day log counts (163 errors over 52 threads; 44 rejections adding up to 251 minutes, all inside HTTP 200 responses). One user says support told them access was "temporarily limited"; one moved to a competitor on 4 Dec; one built proxy logic to rotate accounts; one asked a session viewer to read the stall reasons from a local log database. Users ask for errors that say which layer failed.

8 Dec adds seven authors. Six name Codex and one names Claude Code ("529 Overloaded"). Two more users counted rejections from their own logs (129 over 5-8 Dec; a rise from 2 a day to 111 a day), one describes a silent stall of 25 to 30 minutes with no error shown, one ran the account-swap test on two networks, and a team of three paid seats says the problem has lasted about two months with no support reply since 30 Nov.

## Inferred

As users report it, "at capacity" behaves like a per-account restriction or routing problem rather than global load; that is the users' reading and is not shown by the vendor. Either way, the product does not say which it is, so users spend effort building evidence and workarounds (side-by-side accounts, log mining, proxy rotation). The multi-minute retry wait, not the error itself, is what stops long agent runs. This sits next to the usage-limits note but is kept apart: these users mostly say quota was left. Inferred.

The silent stall (a rejection retried inside a normal response, shown as "Thinking") is the clearest case yet of the product not saying which layer failed. Inferred.

## Trend

no clear trend, at a high level. New authors per day: 1, 2 and 1 on 1-3 Dec, none on 4 Dec, then 8, 6, 4 and 7 on 5-8 Dec. The jump on 5 Dec is clear and holds; after it the counts neither rise nor fall clearly, because the 6 Dec file left out eight more reports seen in the window to keep the file to size, and several posts describe one continuing problem since about 3 Dec rather than new ones. No signals files for 9 and 10 Dec were available at this run.

## Confidence

pattern (29 unrelated authors, 3 source types). Caveat: almost all of it concerns one vendor's coding agent in one week: 25 of the 29 (the other four name two other vendors' tools: Google's Antigravity and Gemini models, three authors, and Anthropic's Claude Code, one author).

## Sources this rests on

Every link above from earlier files was opened or re-opened by Weaver on 8 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics and Hacker News items directly, Reddit posts read-only in a browser. The links from the 8 Dec file were opened or re-opened by Weaver on 11 Dec 2026 UTC and every one opened: X posts by status id with read-only X tools, GitHub issues through a read-only reader, forum topics through the forum's public JSON, Hacker News items through the public item API, Reddit posts read-only in a browser. Publication times of the 8 Dec sources fall inside the file's window. No Weaver additions.
