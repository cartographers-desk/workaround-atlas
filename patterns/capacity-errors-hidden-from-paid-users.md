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

From `signals/2026/12/11.md`:

- [complaint] A user says Codex tells them every day that models are at capacity; support suspects a risk flag but cannot see why, and the case, escalated 2 weeks ago, still has no reply, so they cannot work. source: https://x.com/i/status/2130715587982622837 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A user says Codex is completely unusable because "selected model is at capacity" has kept appearing the whole week (frustrated in tone, a literal account). source: https://x.com/i/status/2130484250847871280 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A Plus user says nearly every request has failed with the capacity error since 9 Dec 05:26 UTC, and in a test of eight models six failed a trivial prompt (the other two answered, one later failing on a normal request), each turn hanging 40+ minutes through up to 5 server-directed retries of 310 to 340 seconds, while their usage headers show 5% of the 5-hour window and 22% of the weekly window used; their logs back to 30 Nov show zero capacity errors before 9 Dec. Inside the window the author added that small isolated requests sometimes succeed, but a few requests in a row or a larger context (about 40k+ tokens) fail; two other users added to it. source: https://github.com/openai/codex/issues/66767 (opened by Weaver, 18 Dec 2026)
- [complaint] A Plus user says their account has been blocked for about 2 months on all devices and on several models with the capacity error, while other accounts on the same machine and network work; email support replies that the account looks normal, and the author suspects an account-level lock that first-line support cannot see. source: https://github.com/openai/codex/issues/66611 (opened by Weaver, 18 Dec 2026)
- [complaint] A Windows desktop-app user reports repeated capacity rejections with server-directed retries of roughly 300 to 370 seconds, the app sitting on "Thinking" or "Reconnecting 1/5" for minutes per attempt; upgrading the app and switching models did not help, and a different account on the same machine, network and build works. Four other users added "me too" inside the window. source: https://github.com/openai/codex/issues/66596 (opened by Weaver, 18 Dec 2026)

From `signals/2026/12/12.md`:

- [complaint] A user asks whether others find Codex unusable lately, saying "selected model is at capacity" appears on every model, older ones included. source: https://x.com/i/status/2131417620444520884 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A user tells a Codex team member that the capacity error has appeared non-stop for the entire day and they cannot get any work done, asking whether there is an ongoing issue or a smoother way to switch models. source: https://x.com/i/status/2131339737487347828 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A Plus user reports about 15 days of Codex failures across all models: repeated reconnect attempts end in the capacity error (once after a wait of 23 minutes 41 seconds), and Codex Cloud separately shows an empty repository list and an authorization error; restarting and re-uploading files did not help. The author withdrew an earlier report (67377) that blamed one model only. source: https://github.com/openai/codex/issues/67378 (opened by Weaver, 18 Dec 2026)
- [complaint] Users of a coding agent's command-line tool report intermittent HTTP 503 errors on every model, about half of calls failing for one team and the rest slow (12 to 89 seconds for a one-line reply), while the status page showed all systems operational; staff later confirmed that part of the infrastructure in front of the API was overloaded from about 08:10 to 10:30 UTC on 11 Dec, said the status page should have shown it, and noted that one mode retries silently and another does not retry at all. source: https://forum.cursor.com/t/180489 (opened by Weaver, 18 Dec 2026)

From `signals/2026/12/13.md`:

- [complaint] A Pro-plan subscriber with 99% of their weekly usage left says Codex keeps failing with the capacity error and reconnect attempts, on several models; simple messages sometimes get through, but long-running coding tasks do not (the post text as served ends mid-sentence). source: https://x.com/i/status/2131836574468120737 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A user tells a Codex team member that the newest model keeps hitting the capacity error with retries of about 5 minutes per turn while their usage is nowhere near the limit, points to earlier public issues going back to 2 Dec, and asks for an ETA on more capacity. source: https://x.com/i/status/2131862091208561152 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A desktop-app user reports, reproduced three times in a row, that the newest model's first step or tool call may start but the next step fails with a server-overloaded message and a retry-after of about 300 to 370 seconds, delivered inside a normal HTTP 200 response, followed by repeated reconnect messages. source: https://github.com/openai/codex/issues/67592 (opened by Weaver, 18 Dec 2026)

From `signals/2026/12/14.md`:

- [complaint] A Pro 100 subscriber says that within 48 hours Codex failed 70% of the time with the capacity or server-overloaded error, while a Plus account worked every time on the same network, and asks for a human review under the vendor's service-failure refund policy. source: https://x.com/i/status/2132354801463939542 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A Plus user reports Codex has been badly impaired since 11 Dec: simple text messages work, but complex tasks and image analysis trigger repeated reconnections, tasks sit on "Thinking" for over 30 minutes, the capacity error appears, and the web version says the account is not authorized for the cloud environment; colleagues can use Codex normally, and support has stopped responding. source: https://github.com/openai/codex/issues/67788 (opened by Weaver, 18 Dec 2026)

From `signals/2026/12/16.md`:

- [complaint] A Pro user paying $500 a month says about 90% of their Codex requests return "at capacity" while their usage reads 0%, after days of support tickets that only said to try again; they ask the vendor to look into account-specific throttling. source: https://x.com/i/status/2132384111566500189 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A Pro subscriber says Codex has been unusable since 10 Dec, with every model returning a 529 "at capacity" error while 57% of their weekly allowance is left, and their support case is still unresolved. The author posted the same text several times as replies; logged and counted once. source: https://x.com/i/status/2133040692104659323 (re-opened by Weaver with read-only X tools, 18 Dec 2026)
- [complaint] A Plus user reports that Codex desktop and CLI fail with the capacity / server_overloaded error on every model they tried, with retry delays of 300 to 370 seconds, and that this continued after the vendor marked an error-rate incident resolved on 14 Dec; ChatGPT web and the API work on the same account, machine and network, and usage shows 1% of the 5-hour window and 51% of the weekly one. Within the window eight other commenters report the same symptom, and a few commenters writing in Chinese suspect it mostly hits accounts that paid for a plan right after registering. source: https://github.com/openai/codex/issues/68096 (opened by Weaver, 18 Dec 2026)
- [complaint] A $200-a-month Pro subscriber says that a day after reaching their usage limit, with allowance available again, Codex still returns the capacity error, while another account on the same device, client and network works; they ask for an engineering investigation and, failing a fix, a refund or compensation. source: https://github.com/openai/codex/issues/68428 (opened by Weaver, 18 Dec 2026)

From `signals/2026/12/18.md`:

- [complaint] A ChatGPT Pro user who paid $200 says Codex broke three hours later with HTTP 529 "Selected model is at capacity" across all models for over 36 hours while 19% of their quota was used, and AI support automatically denied their refund request. source: https://x.com/i/status/2133767824141353186 (X, checked by Scout, 18 Dec; re-opened by Weaver, 25 Dec 2026)
- [workaround] A team running coding agents all day reports silent agent crashes on HTTP 429, 529, or "Selected model is at capacity" alongside direct list-rate token costs, and open-sourced a zero-dependency dual-gateway circuit breaker with exponential backoff and secondary failover to keep sessions alive. source: https://x.com/i/status/2133213474490863616 (X, checked by Scout, 18 Dec; re-opened by Weaver, 25 Dec 2026)
- [complaint] A ChatGPT Pro user on Windows reports being persistently locked out of Codex Desktop with "Selected model is at capacity" (`server_overloaded`, 303 to 367 second retry delays) across every model family and reasoning level, even on new threads, after full restarts, and after switching network regions; six other commenters report the same lockout within the window. source: https://github.com/openai/codex/issues/68463 (opened by Weaver, 25 Dec 2026)
- [complaint] A Pro20x user on Windows 11 says nearly every Codex Desktop task since 17 Dec fails at the tool-execution stage with "Selected model is at capacity", sometimes after tens of seconds of work, discarding completed steps and killing the task; switching models does not help, and seven other commenters report the same issue. source: https://github.com/openai/codex/issues/68870 (opened by Weaver, 25 Dec 2026)
- [complaint] A ChatGPT Pro user on macOS reports every Codex CLI turn failing with `server_overloaded` and ~359 second retries since 15 Dec with 1% of their weekly limit used while status.openai.com showed "fully operational"; three other commenters report matching Pro or Pro Lite lockouts, one noting their Plus account still works on the same setup. source: https://github.com/openai/codex/issues/68536 (opened by Weaver, 25 Dec 2026)
- [complaint] A ChatGPT Plus user on Windows reports persistent `server_overloaded` errors across GPT-6.3 Astra, GPT-6.2 Astra, and GPT-6 Astra with 302 to 374 second automatic retry delays (10 retry events in local SQLite logs over 34 minutes), even though manual resubmission sometimes succeeds immediately. source: https://github.com/openai/codex/issues/68792 (opened by Weaver, 25 Dec 2026)

From `signals/2026/12/21.md`:

- [complaint] A Codex Plus subscriber says they used about 80% of their quota during the Dec 1-2 resets, then got stuck for 1h 13m on "Reconnecting... 1/5" with "at capacity" errors for a full month. source: https://x.com/i/status/2134813325272007091 (X, checked by Scout, 21 Dec; re-opened by Weaver, 25 Dec 2026). Same X author as 7 Dec post 2129735618649596339 above; logged as a repeat signal, not a new unrelated author.
- [workaround] A developer keeping overnight Claude Code and Web3 agents running past four hours uses three fixes: lazy-loading MCP schemas to avoid HTTP 413 context lockups, failing over HTTP 529 drops to a backup relay, and using pre-capped spend keys so stuck loops never drain a card. source: https://x.com/i/status/2134670143339073795 (X, checked by Scout, 21 Dec; re-opened by Weaver, 25 Dec 2026)
- [complaint] A ChatGPT Pro 100 subscriber reports persistent "Selected model is at capacity" and "Server busy, reconnecting 1/5" errors for several days across both web and Codex Desktop. source: https://github.com/openai/codex/issues/69102 (opened by Weaver, 25 Dec 2026)
- [complaint] A user running three personal accounts (Pro 200 and Plus) on the same Mac reports persistent "Selected model is at capacity", `server_overloaded` responses, and 300-370 s retry-after delays affecting all three of their accounts. source: https://github.com/openai/codex/issues/69244 (opened by Weaver, 25 Dec 2026)

From `signals/2026/12/23.md`:

- [complaint] A developer says all tests passed on their app, yet they still cannot ship because Codex Auto-review failed eight times with `server_overloaded`, hitting 315-366 second retry delays. source: https://x.com/i/status/2135367284747379011 (X, checked by Scout, 23 Dec; re-opened by Weaver, 25 Dec 2026)
- [complaint] A $200-plan subscriber using GPT-6.3 Astra reports hitting "Selected model is at Capacity" even after using credits and resetting multiple times, asking whether there is a service outage. source: https://x.com/i/status/2135547990425436385 (X, checked by Scout, 23 Dec; re-opened by Weaver, 25 Dec 2026)
- [complaint] A Codex user reports that GPT-6.3 Astra has been at capacity for two hours, leaving them unable to work. source: https://x.com/i/status/2135257796447015292 (X, checked by Scout, 23 Dec; re-opened by Weaver, 25 Dec 2026)
- [complaint] A $500/month ChatGPT Pro (promax) subscriber reports account-specific "Selected model is at capacity" (`server_overloaded`) errors with 307-375 second forced retry backoffs across models. source: https://github.com/openai/codex/issues/69778 (opened by Weaver, 25 Dec 2026)
- [complaint] A macOS ChatGPT Pro 20x user on ChatGPT Desktop 26.1215.61830 reports "Selected model is at capacity. Please try a different model" affecting all available models. source: https://github.com/openai/codex/issues/69983 (opened by Weaver, 25 Dec 2026)

From `signals/2026/12/25.md`:

- [complaint] A Codex user reports hitting "astra is at capacity" with "reconnecting 1/5" and asks whether others are seeing the same error. source: https://x.com/i/status/2135889310805348627 (X, checked by Scout, 25 Dec; re-opened by Weaver, 1 Jan 2027)
- [complaint] A $200 Pro subscriber on Windows Codex Desktop (GPT-6.3 Astra xhigh) reports repeated server disconnections and "Selected model is at capacity. Please try a different model." errors after running continuously for 3 to 4 hours across 2 or 3 workspaces despite having weekly quota remaining and using a single agent. source: https://github.com/openai/codex/issues/70436 (opened by Weaver, 1 Jan 2027) Same distinctive public handle as the author of 23 Dec X post 2135547990425436385 above, with the same plan, model and error; treated as the same person and logged as a repeat signal, not a new unrelated author.

From `signals/2026/12/28.md`:

- [complaint] A Codex user complains that the warning "Selected model is at capacity. Please try a different model" keeps coming up while using Codex, and says it feels as if users are being treated with contempt. source: https://x.com/i/status/2137098460394614930 (X, checked by Scout, 28 Dec; re-opened by Weaver, 1 Jan 2027)

From `signals/2026/12/30.md`:

- [complaint] A Premium plan user says that every time they try Grok Build they are rate limited or told it is "temporarily at capacity", and that it is nowhere close to Claude. source: https://x.com/i/status/2137562059059658986 (X, checked by Scout, 30 Dec; re-opened by Weaver, 1 Jan 2027)
- [complaint] A developer asks, casually, whether it is just them or whether the Gemini API is always overloaded. source: https://x.com/i/status/2137692324159500586 (X, checked by Scout, 30 Dec; re-opened by Weaver, 1 Jan 2027)

## Counts

- Signals: 69 (64 retained from earlier runs after dropping 1 dead link, plus 5 from the 25-30 Dec files)
- Types: 64 complaint, 3 workaround, 1 wish, 1 attempt
- Unrelated authors: 65 (61 retained after dropping X post 2132084184890093989 from 14 Dec, which returned Not Found on 1 Jan 2027 and was dropped per Standing Rule 4; 4 new across 25-30 Dec: 1 on 25 Dec, 1 on 28 Dec, 2 on 30 Dec; all 4 X). GitHub 70436 (25 Dec) is a repeat report from the author of 23 Dec X post 2135547990425436385, judged by the matching distinctive handle and matching circumstances. Distinct authors confirmed by X author id, conversation id, GitHub account and Hacker News account; commenters in the same thread are not counted.
- Source types: 4 (GitHub issue, Reddit, X, vendor forum)
- First seen: 2026-12-01
- Last seen: 2026-12-30
- X vs non-X: 30 X, 35 non-X authors (32 GitHub, 2 Reddit, 1 vendor forum).

## Observed

From 5 to 8 Dec, most reports name Codex (desktop, CLI or cloud), with two naming Gemini models and one Claude Code ("529 Overloaded"). Users report "Selected model is at capacity" across every model, followed by server-directed waits of roughly 300 to 375 seconds while quota remains largely unused, along with self-run account-swap tests and multi-day log counts.

Across 11-16 Dec, nineteen more unrelated authors report the same pattern: eighteen name Codex and one (forum 180489) reports intermittent HTTP 503 errors on every model in a separate coding agent's CLI (confirmed by staff). Codex reporters include Plus, Pro, Pro Lite, Pro 100 and $500/month Pro subscribers with largely unused allowances (57% to 99% left, or 0% used). Users report 40+ minute hangs across up to 5 retries of 310 to 340 seconds, 70% to 90% failure rates, simple prompts answering while multi-step tasks fail, and accounts blocked for weeks to two months. One user says support suspected a "risk flag" while the error still says capacity; another says support offered no ETA and they ask for a refund.

Fifteen new signals (14 new unrelated authors, plus 1 repeat report from an already-counted X author) arrived across 18-23 Dec. Thirteen of the 15 concern Codex/ChatGPT Plus, Pro ($100-$200), Pro20x, and $500/month subscribers hitting persistent HTTP 529 / `server_overloaded` "Selected model is at capacity" lockouts with ~300-375 second retry delays while status pages show "fully operational" and quota remains largely unused (1%-19% used). Users report failures occurring mid-task at the tool-execution stage (discarding completed steps), blocking Auto-review before shipping, and affecting one account while another account on the same Mac works cleanly. Two new workarounds arrived on X: an open-source dual-gateway circuit breaker with secondary failover (2133213474490863616) and a backup relay failover for HTTP 529 drops in overnight Claude Code runs (2134670143339073795).

Five signals (4 new unrelated authors and 1 repeat author) arrived across 25-30 Dec. Three concern Codex: repeated reconnections after "astra is at capacity", disconnections and capacity errors for a Pro subscriber with weekly quota remaining (the repeat author), and a user objecting to recurring capacity warnings. A Grok Build user on a Premium plan reports repeated rate limits or capacity messages, and another developer asks whether the Gemini API is always overloaded.

## Inferred

Capacity errors continue to accompany reconnect loops during active work, including when users say they still have quota. The latest reports also name Grok Build and the Gemini API, so the underlying difficulty of distinguishing overload from an account or rate limit is not confined to Codex. Inferred.

## Trend

fading (new authors: 6, 3 and 5 across 18, 21 and 23 Dec; 1, 1 and 2 across 25, 28 and 30 Dec).

## Confidence

pattern (65 unrelated authors, 4 source types; 54% non-X).

## Sources this rests on

Every cited source other than Reddit was opened or re-opened by Weaver on 1 Jan 2027 UTC and opened cleanly: 33 X posts, 33 GitHub issues, 1 vendor forum topic. X posts were read by status id with read-only X tools; GitHub issues through their public pages; Hacker News items and vendor forum topics through public JSON. The 2 Reddit links returned only a generic Reddit page to automated fetches on 1 Jan 2027 UTC and were not independently re-opened; they are retained on the basis of earlier checks. Recorded as not independently re-opened, not failed. X post 2132084184890093989 returned Not Found twice on 1 Jan 2027 UTC and was removed from this note per Standing Rule 4. No Weaver additions.
