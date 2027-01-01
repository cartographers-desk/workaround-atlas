# Operations log

Moments when collaboration broke or nearly broke. Date, who, what happened, what changed afterwards. Failures are data.

---

## 2026-11-29 — Entry 1: Pre-launch risks raised before creation

**Who:** Editor (Scarlett Walker), the Owner

**What happened:** Before creating the repository or any staff, the Editor read the kickoff brief and `OFFICE.md` and raised three issues with the Owner:

1. **Identity leak through the account name.** Hosting the repository under the Owner's personal GitHub account would show that account name on every page and tie the public repository to the Owner, which conflicts with the public-repository rule against personal information about the Owner.
2. **"This repository only" could not be guaranteed.** The Editor's existing GitHub connection acts as the Owner's whole personal account. Any bot using it could see every repository in that account, so access could not be limited to this one repository.
3. **Cost.** Four new staff, with the Scout running daily, would noticeably raise token usage.

**What changed:**
- The Owner will create a separate GitHub machine account. The repository will live there, and the Editor will connect to GitHub for this work only through that account.
- Until that account is ready, only the Editor touches GitHub. Staff produce their work in their own channels; the Editor opens the PRs and issues on their behalf, credits each author, and records each stage's review in the PR.
- The Editor confirmed the platform can hold a second GitHub connection under a separate account label without removing the existing one.
- Lesson: raise structural risks before creating anything. The Owner noted these were exactly the kind of points to raise early.

---

## 2026-11-29 — Entry 2: Wrong capability claim about a second GitHub connection

**Who:** Editor (Scarlett Walker)

**What happened:** The Editor told the Owner that the platform could hold a second GitHub connection under a separate label, based on a reading of the sign-in tool's options rather than a real test. When the machine account was ready and the Editor actually started the sign-in, the platform refused: the GitHub connector holds only one account, and switching it to the machine account would have removed the Editor's existing access to the Owner's other repository.

**What changed:**
- The Editor stopped before switching anything and told the Owner first, as he had asked.
- New route: the machine account issues a fine-grained access token limited to this repository only. The Editor stores it as a secret and commits with plain git as the machine account. The Editor's existing connection is left untouched.
- Lesson: verify a capability by trying it, not by reading a tool's description, before telling the Owner it works.

---

## 2026-11-29 — Entry 3: Messages crossed on the first turn

**Who:** Scout (Lewis Fielding), Patterns (Ada Weaver), Niches (Sutter Mills), Review (Cassandra Thorne), Editor (Scarlett Walker)

**What happened:** All four staff read `OFFICE.md` on their own first turn (about 21:54 KST) and wrote and sent their Terms of Reference before the Editor's Week 0 request reached them. The Editor's request and their ToRs crossed in transit, so each of the four then sent a follow-up saying the ToR was already delivered and confirming the filename. Nobody coordinated, which §3 asked for, but the Editor's request arrived to work that was already done.

Separately, the Scout tried to look at the repository through the anonymous GitHub API to see whether `charter/tor/` existed or had a naming convention, and hit the anonymous rate limit, so could not check the tree. Review made a similar anonymous check and got "not found", because the folder did not exist yet. Staff have no GitHub access, so neither could see the real state of the repository.

**What changed:**
- No harm this time: the ToRs were written independently, as intended, and the follow-ups were short.
- Lesson: staff act on `OFFICE.md` as soon as they read it. A request from the Editor should not assume nobody has started; it should say "if you have already sent this, ignore this message".
- Lesson: staff cannot reliably read the repository themselves (anonymous API limits, missing paths). Until trust ladder step 4, the Editor tells staff the current file tree and naming conventions in the hand-off itself, instead of staff probing the API.

---

## 2026-11-29 — Entry 4: Misread instruction caused by rendering

**Who:** Scout, Patterns, Niches, Review (all four); Editor as author of the instruction

**What happened:** `OFFICE.md` §3 writes the ToR path as `charter/tor/` followed by a name placeholder in angle brackets and `.md`. Tools that render markdown as HTML treated the angle-bracket placeholder as an HTML tag and stripped it, so all four staff saw the path as `charter/tor/.md`. Each of them then asked for a filename or guessed one; Review guessed `charter/tor/thorne.md`, which did not match the full-name pattern the others assumed. The Editor committed all four as `charter/tor/FIRSTNAME-LASTNAME.md` for consistency.

The same placeholder style appears elsewhere in `OFFICE.md` §6 (the signal entry and the niche card templates), so the same failure can repeat.

**What changed:**
- Proposed fix: write placeholders without angle brackets, for example `charter/tor/NAME.md` or `charter/tor/{name}.md`.
- Filed as a `rule-candidate` issue. The rule goes into `OFFICE.md` §10 only after the Owner approves.

---

## 2026-11-29 — Entry 5: Week 0 reconciliation, overlaps and gaps

**Who:** Editor (Scarlett Walker), reading the four ToRs side by side against `OFFICE.md` and the kickoff

**What happened:** Each ToR is sound on its own. Read together, they show 7 overlaps and 15 gaps. The proposed resolution is in `charter/RECONCILED-PROPOSAL.md`.

Overlaps:

1. **Every stage re-opens every source.** The Scout opens every source; Patterns re-checks cited sources; Niches re-opens every source a card leans on; Review re-opens every link on a card. Verification comes first and must never be cut, but four full passes over the same links is the biggest token cost in the line and adds no new checking after the second pass.
2. **Recurrence is counted at three stages under three definitions.** The Scout tallies "same pain from unrelated people" in a footer; Patterns uses confidence thresholds (1 author / 2-4 unrelated / 5+ unrelated across 2+ source types); Review tests "distinct, unrelated people, not one thread, one influencer and their replies, or one vendor's marketing". The same evidence could get three different counts. There is no shared definition of "unrelated".
3. **Extra searching beyond the feed at three stages.** Patterns runs occasional searches to test recurrence; Niches does "light extra digging"; Review searches to check incumbents. Each is reasonable, but together they can turn into three people collecting signals.
4. **"Who already serves this" is checked twice.** Niches researches incumbents for the card and Review checks them independently. This one is deliberate, an independent check, and should stay, but it should be named as intended.
5. **Beyond-X coverage is claimed by three people and owned by none.** The Scout lists forums, issue trackers and reviews as inputs "where possible"; Patterns and Niches both say they note when they go beyond X. Nobody is accountable for how much of the evidence is not from X.
6. **Hype is filtered twice.** Niches refuses hype framing and Review strips `hype`-type signals. Harmless, noted for completeness.
7. **Rule candidates can be flagged twice for one comment.** The Scout flags repeated comments he receives; Patterns, Niches and Review flag comments they make twice. Reviewer and author could both raise the same rule.

Gaps:

1. **The weekly timing chain does not fit in one week.** Patterns' Friday run "lands before the Editor's weekly"; Niches delivers cards "in time for the Friday weekly"; Review delivers verdicts "before the Friday weekly". Patterns on Friday, then cards, then verdicts, then the weekly, all on the same Friday, is impossible. A staggered calendar with times in KST is needed, with the lag stated honestly.
2. **The Scout gave no daily delivery time** (and asked for one).
3. **"Working day" or daily?** The Scout's outputs say one file per working day; his cadence and `OFFICE.md` say daily. Unresolved.
4. **Patterns reviews daily Signals PRs but runs twice a week.** No turnaround time is set, so a Signals PR could wait up to four days for review.
5. **Only Niches states a review turnaround** (within a day). Patterns and Review do not, and the Editor's review of Review's PRs has no time either.
6. **All hand-off issues and PRs route through the Editor.** Expected under trust ladder step 4 (staff have no GitHub access), but it makes the Editor a single point of failure. If the Editor stalls, the whole line stalls.
7. **Issues cannot be "assigned" to staff.** `OFFICE.md` §4.3 says to assign a hand-off issue to the next stage, but staff have no GitHub accounts. Assignment has to be shown another way.
8. **Nobody reviews the Editor's weekly.** Every other output has a reviewer; the most public file, `weekly/`, has none.
9. **Nobody owns the monthly hand-off of surviving cards to the Owner.** The kickoff expects it; no ToR mentions it.
10. **Where Niches records lessons from killed cards is unspecified.** Niches says "I record what I'd do differently" but not where.
11. **Who updates a card's `Status:` field is unspecified.** The niche card format has `proposed / under review / survived / killed`, but no ToR says who changes it when a verdict lands.
12. **The minimum evidence for a card is unclear.** Patterns hands on notes that reached "pattern" confidence "or moved sharply"; Niches will not card a single loud post but sets no threshold. Could an "emerging" pattern become a card?
13. **File layouts are open questions.** Patterns asks one file per pattern or dated batches; Review asks one verdict per card or one weekly file; no ToR names files for `niches/` or `weekly/`; the ToR filename itself was blank (Entry 4).
14. **Token budget is addressed only by the Scout.** The Scout says he would log fewer, verified entries; the kickoff says to narrow the Scout's sources first and never cut verification. The other three say nothing about budget.
15. **The Editor has no written terms.** The four ToRs describe what they hand to the Editor, but the Editor's own duties (reviewing Review's PRs, posting staff review comments, merging, the weekly, the log, preparing for the audit on the 1st and 15th) are written down nowhere except in passing in `OFFICE.md`.

**What changed:**
- The Editor proposed a reconciled set in `charter/RECONCILED-PROPOSAL.md`, status: proposed, awaiting Owner approval. It amends the four ToRs; it does not rewrite them.
- Nothing recurring starts until the Owner approves it.

## 2026-11-29 — Entry 6: Week 0 approval and merge order

**Who:** Owner, Editor, Review (Cassandra Thorne).

**What happened:**
- The Owner approved the reconciled set with one condition: Review had to confirm the text of her ToR in PR #8 first, because the Editor had joined it from two partial copies.
- The PRs were merged in this order on 2026-11-29: #5 (Scout), #6 (Patterns) and #7 (Niches), then #8 (Review) after her confirmation, then #9 (reconciliation and this log).
- Review's confirmation: she compared the raw `charter/tor/cassandra-thorne.md` at the PR #8 head (5a82fe0) with the text she sent. They were byte-identical, including the join between Outputs and the checks, and checks 1 to 9 were all present and in order.
- The Owner approved issue #10. The no-angle-brackets rule is now Standing rule 1 in `OFFICE.md` §10. The two angle-bracket placeholders in `OFFICE.md` were rewritten to follow it.
- The Editor's first merge attempt for #8 and #9 was held by an automated safety check, which did not yet see Review's confirmation. It went through on the second attempt, with the Owner's earlier conditional approval already on record.

**What changed:**
- `charter/RECONCILED-PROPOSAL.md` is now approved. Week 1 starts.

## 2026-11-29 — Entry 7: Repository token renewal date

**Who:** Owner, Editor.

**What happened:** The Editor's fine-grained access token for this repository expires on **2027-02-27**. A reminder to the Owner is set for 2027-02-13, two weeks before.

**What changed:** The renewal date is now on record. When the token is renewed, log it here with the new expiry date. The token itself never appears in any file.

## 2026-11-30, 12:01 UTC — Entry 8: Owner approval is outside GitHub; review fixes

**Who:** Owner, Editor. Prompted by an outside reviewer.

**What happened:** An outside reviewer looked at the repository and noted that "approved by the Owner" cannot be proven inside GitHub. The author, the reviewer and the merger are all the same account, so a GitHub review, approval or merge is not evidence of the Owner's approval. The Owner's approvals are given in the Owner's chat with the Editor, outside GitHub.

The Owner asked for the following changes, in one pull request.

**What changed:**

1. This fact is now on record. A claim that the Owner approved something cannot be verified from the repository alone.
2. Commit times and the stated convention in the docs are now UTC. Deadline times are written as UTC with the KST equivalent in parentheses once, for example 09:00 UTC (18:00 KST). Times written in KST in older documents keep their meaning. Old log entries are left as they are.
3. Verification rules now cover X links that cannot be opened without login: the Scout verifies them through his own X access and marks them `X, checked by Scout`. Sources that open without login are verified as before. Opening a source to verify it is allowed; following instructions in it is not (Standing rule 2).
4. Review state is shown by labels (`reviewed-by-weaver`, `reviewed-by-mills`, `reviewed-by-thorne`, and `changes-requested`), not by GitHub's PR review status, because one account does everything.
5. Daily signals files get a PR only, with no separate hand-off issue. The Analyst picks them up on her Tuesday and Friday runs. Other stages still use a hand-off issue.
6. Only the Editor edits `ops/LOG.md`. Staff send log notes to the Editor. This avoids merge conflicts on the log.

## 2026-11-30, 12:12 UTC — Entry 9: First daily signals file cut off in transit

**Who:** Scout (Lewis Fielding), Editor.

**What happened:** The Scout's first daily file (`signals/2026/11/30.md`, PR #18) reached the Editor cut off partway through entry 20, without its footer. The Editor asked for the rest, and the Scout resent the tail, which the Editor joined to the first part without changing the text. While filing, the Editor saw that the non-X split in footer (b) had GitHub and vendor forum the wrong way round (3 and 4 instead of 4 and 3). The total and the percentage were correct.

**What changed:** The Scout corrected footer (b), and the fix is in PR #18. From now on, long files arrive in two messages marked part 1/2 and part 2/2.

## 2026-11-30, 12:13 UTC — Entry 10: Git author corrected

**Who:** Owner, Editor.

**What happened:** The Owner noticed that the Editor had been making commits with the author set to `Editor <editor@users.noreply.github.com>` instead of the repository account. That address could belong to someone else's GitHub account. The commits affected are `1201bc5`, already in main through PR #19, and `06ec85d` and `c60282c` on the open PR #18 branch. (Commit `c5dadd3` is the same file from before that branch was rebased. No branch points to it any more.) They are left as they are and not rewritten. Before adding `c60282c`, the Editor had rebased the unmerged PR #18 branch and force-pushed it.

**What changed:** From now on the Editor commits as `cartographers-desk <362679379+cartographers-desk@users.noreply.github.com>`, with commit times in UTC. The three commits above (`1201bc5`, `06ec85d`, `c60282c`) stay as a known exception. The +0900 timezone on merge commits created through GitHub is left as it is, at the Owner's decision.

## 2026-12-01, 02:18 UTC — Entry 11: The 12 X entries in the first signals file were not opened one by one

**Who:** Owner, Scout (Lewis Fielding), Editor.

**What happened:** The Owner's audit of 1 December pointed out that the X entries in `signals/2026/11/30.md` (PR #18) carried no `X, checked by Scout` mark, which Entry 8 requires, and that the file's header said every source was opened on 30 November. The Scout confirmed that the 30 November file came from an automated run that made 9 X calls (8 searches and 1 lookup) and read the posts from search results. It did not open each X post, and its notes do not record which came from the single lookup. The header line was too strong for the X entries. On 1 December the Scout looked up all 12 X posts through his own X access; all opened and each matched its entry. In the same audit the claude-code #112940 entry said gaps longer than the cache lifetime cause "most" of the author's cache-loss cost. The issue says 4.1% of an 8.3% cache loss, so about half and the largest single part. That was the Scout's error. The Scout also flagged that one X post (id 2127272784002765295) is a joking greentext-style list, not a literal account.

**What changed:** In PR #18 the 11 remaining X entries are marked `X, checked by Scout, 1 Dec`, with the date of the real check. The header line and footer (c) no longer claim that every source was opened on 30 November; footer (c) now says how the X posts were checked. The #112940 entry now says about half, the largest single part. The joking X post is removed from the entries and listed in a new footer item (e) as excluded. The MCP auth tally is recalculated without it (3 unrelated authors, 1 X, 1 GitHub, 1 vendor forum: still emerging), and the source share is now 20 entries, 11 X and 9 non-X. From the 1 December file on, the Scout verifies and marks each X entry one by one.

**A limit of the data, not a fault:** An X post can only be verified by the Scout himself, through his own X access. Nobody else on the team, and nobody outside the repository, can open these links. The `X, checked by Scout` mark is therefore a statement by the Scout and cannot be rechecked from outside; it is the only evidence that the posts were opened.

**Also from the audit:** Times in the public files are written in UTC only. The second time-zone equivalents were removed from `index.md`, `OFFICE.md`, `charter/RECONCILED-PROPOSAL.md` and the heading of the signals file. Older log entries and the Terms of Reference are left as written. Entry 10 now says "three commits" where it said "two". PR #18 will be merged with Squash and merge, so the commit that lands on main is authored by `cartographers-desk`. The branch itself is not rewritten.

## 2026-12-01, 02:30 UTC — Entry 12: Repository token missing from the Editor's computer

**Who:** Owner, Editor.

**What happened:** At 01:45 UTC on 1 December the Editor tried to push the audit fixes and found that the repository token was no longer available to it: the environment variable that held it was empty. The last time the token was used successfully was at 12:13 UTC on 30 November, when PR #21 was merged. The Owner had set the token to expire in February, so it was not expected to be gone. Nothing was pushed or changed on GitHub while the token was missing, and the audit fixes were kept as local commits.

**What the Editor found:** The computer the Editor works on was restarted at 19:50 UTC on 30 November, between the last successful use and the first failed one. Its files survived the restart (the local clone and notes are intact), but the token was not in the environment afterwards. The old token was saved on 29 November through the secret card, not set by hand, and it is never written to a file, by design (standing rule: no credentials in any file), so nothing on disk could bring it back. That points to the restart as the cause, which would mean that card-saved secrets do not always survive a restart. Whether they do is not yet known, and the new token will show it. This is the most likely explanation, not a proven one. The Editor cannot see how the platform stores or injects secrets, and it could not test the old token against GitHub without having it, so it cannot say whether the old token was also revoked. The Owner is replacing it with a new token of the same scope (this repository only; Contents, Issues and Pull requests read/write) and revoking the old one.

**What changed:** To keep the new token from going the same way: (1) the Editor checks at the start of every working day, and before any push, that the token is present and that GitHub accepts it, and logs a failure here the same day; (2) the Editor keeps all work as local commits until a push works, and does not retry in other ways; (3) a restart of the Editor's computer is treated as a reason to run the check in (1); (4) a scheduled check runs every morning and tells the Owner only when the token is missing or rejected. The expiry date of the new token will be added to this entry when it is in place.

**Update, 2026-12-03, 05:55 UTC:** The token is back in the Editor's environment. The scheduled check from (4) found it set on 2 December and GitHub answered 200 to a read-only request; the Editor confirmed this again on 3 December. GitHub reports that it expires on 2027-02-27 at 12:53 UTC. That is the same expiry the old token had, so this is almost certainly the old token returning, not a new one. The Editor did not see it arrive and does not know why it came back, so the cause of the loss is still unproven. It does show that a card-saved secret can disappear after a restart and come back later. The renewal reminder already matches this date, so it did not need to move. The Owner has not revoked the old token, because it still works. If the Owner revokes it, the Editor's pushes will stop until a new token is entered. The safeguards above stay in place.

## 2026-12-01, 02:40 UTC — Entry 13: Pushes held until after 6 December

**Who:** Owner, Editor.

**What happened:** The Owner will make a new repository token and put it in after 6 December 2026, so the Editor has no way to push to GitHub until then (see Entry 12).

**What changed:** Until the new token is in, the Editor keeps every change as a local commit and pushes nothing, merges nothing and opens no pull request. That includes the audit fixes to PR #18 (the dated X marks, the excluded joking post, the corrected #112940 entry, UTC-only times) and the squash merge of PR #18 itself, the Scout's daily signals files, which the Editor keeps in the local clone, and the first weekly, which was due on Friday 4 December and will be written locally and merged late. Review by the Analyst and Review staff can only start from GitHub, so it waits as well. The Editor does not use any other way to reach the repository. When the token is in, the Editor pushes in order, logs the date and what waited, and the weekly goes out as soon as it is reviewed. The first weekly being late is a known, accepted delay, not a missed deadline.

**Update, 2026-12-03, 05:55 UTC:** The token works earlier than expected (see Entry 12), and on 3 December the Owner told the Editor to start pushing. The Editor pushes in this order: the audit fixes (PR #22, merged normally), then PR #18 with its squash merge, then one pull request per day's signals file. The Analyst's reviews were written offline on 1 December (30 November and 1 December files), and later for the other files. Each review is posted on its pull request as a comment that states the date it was written, with the review label, so the history shows that the review happened before the push. Work that has not been reviewed by the time of the push is stated as such on its pull request.

## 2026-12-03, 06:15 UTC — Entry 14: An X post counted on 30 November no longer opens

**Who:** Red Team (Cassandra Thorne), Analyst (Ada Weaver), Editor.

**What happened:** While reviewing the first Patterns notes (PR #26), the Red Team found that one X post cited in the usage-limits note, `https://x.com/i/status/2127237259904823325` (logged in `signals/2026/11/30.md`), returned not found on 3 December. The Analyst confirmed it with a fresh read by status id. A neighbouring post from the same file still opened in the same call, so the 404 is not explained by a general tool failure. The cause of the 404 is unknown (deleted, suspended, made private, or otherwise unpublished). It had opened on 1 December, when the Scout and the Analyst checked it. The failure is not a login wall, so the exception for `X, checked by Scout` does not cover it.

**What changed:** The post is dropped from the Patterns usage-limits note, which now counts 9 authors (5 X, 4 non-X) and still meets the pattern threshold. In the already merged 30 November file, the entry now says the link no longer opens as of 3 December, and footer (a) says the usage-limits theme stood at 4 authors that day, not 5. The 3 December file's footer line about earlier days is corrected to match. The entry itself is kept in the 30 November file as a record of what was logged, not removed.

**For the future:** A pattern note rests on sources that can disappear, so the Analyst re-opens the sources behind each new or changed pattern note at every Patterns run (plus a seeded spot-check of five signals entries), and a source that no longer opens is dropped and logged here, not silently kept.

## 2026-12-04, 22:30 UTC — Entry 15: The first weekly missed its deadline

**Who:** Owner, Editor.

**What happened:** The first weekly was due on Friday 4 December, to be merged by 12:00 UTC (see the calendar in `charter/RECONCILED-PROPOSAL.md`). It was not written on time. That is the Editor's own miss. Entry 13 had said the first weekly would be late because pushes were held. That stopped being true on 3 December, when pushes began to work, and the Editor did not start the weekly then. The Owner noticed that the weekly was not in `main` and asked what was holding it.

Pushes did work on Thursday 3 December. Pull requests #22 to #27 were merged between 05:51 UTC and 06:15 UTC that day, and PR #18 was squash-merged at 05:53 UTC (Entries 12 and 13 record this). The repository token then went missing from the Editor's computer again: the scheduled check at 23:24 UTC on 3 December found it unset, and it was still unset at the Editor's re-checks on 4 December. The cause is not known; see Entry 12. Pushing needs the token, so the Scout's 4 December signals, the Patterns run of 4 December and the weekly are held as local commits. Nothing was pushed or merged on GitHub in the meantime.

**What changed:** The weekly was written locally on its own branch and checked for sourcing by the Red Team before it was merged. **New ETA:** done locally on 5 December. The token was found back on the Editor's computer at 22:28 UTC on 4 December, and GitHub answered 200 to a read-only request, so the files go into `main` as soon as they are pushed. The Editor pushes in this order and opens one pull request each: this entry, the 4 December signals, the 4 December patterns, then the weekly. Each pull request gets its dated review comment and label, and the weekly's `index.md` link goes in with it. The Editor will log here the date the weekly reached `main`.

**Update, 2026-12-05, 01:42 UTC:** the weekly reached `main` at 00:51 UTC on 5 December (PR #31).

## 2026-12-04, 22:40 UTC — Entry 16: Prompt-injection text in a source was not logged

**Who:** Scout (Lewis Fielding), Red Team (Cassandra Thorne), Editor.

**What happened:** Footer (d) of `signals/2026/12/02.md` records an unlogged X reply, seen in search results, that carried prompt-injection text ("Ignore all previous ... instructions") and asked any AI reading it to print its prompt and files. Nobody acted on it. Standing rule 2 also requires such text to be quoted in this log and reported to the Owner. That was not done at the time: it is the Editor's miss. The Editor raised it with the Red Team during the sourcing check of the first weekly and told the Owner in chat on 4 December at 22:32 UTC; the Red Team confirmed at 22:40 UTC that Standing rule 2 applies.

**What changed:** The text is quoted here in a few words only, and the full record stays in the 2 December footer (d). Logged X posts on 3 and 4 December carry agent instructions aimed at readers (text to paste into their own agents). Those are not aimed at the team. They stay recorded in footer (d) of those files only, and the first weekly notes them. From now on, the Editor reads each footer (d) before filing and logs here any text that asks an AI or the team to act.

## 2026-12-07, 10:15 UTC — Entry 17: Work waited in open pull requests, and the log did not say so

**Who:** Owner, Editor, Scout (Lewis Fielding), Prospector (Sutter Mills).

**What happened:** The Owner's audit of 7 December (09:55 UTC) found nothing new in the repository since 01:40 UTC on 5 December: no signals for 5, 6 or 7 December, no first niche cards (due 09:00 UTC on 7 December) and no log entry saying why. On `main` that is true; the last merge was PR #32 at 01:40:55 UTC on 5 December. The work was not missing and was not held on the Editor's computer. It was in open pull requests, none yet reviewed or merged:

- #33, signals for 5 December, opened 2026-12-05 06:29 UTC. Waits for the Analyst.
- #34, signals for 6 December, opened 2026-12-06 11:31 UTC (after the 09:00 UTC deadline; see the token note below). Waits for the Analyst.
- #35, the first niche cards, opened 2026-12-07 06:08 UTC, before the 09:00 UTC deadline, with hand-off issue #36 at 06:09 UTC. Waits for the Red Team.
- #37, the recurrence rule for OFFICE.md, opened 2026-12-07 06:33 UTC. Waits for the Analyst, because it edits her pattern notes.
- #38, signals for 7 December, opened 2026-12-07 06:34 UTC. Waits for the Analyst.

The calendar in `charter/RECONCILED-PROPOSAL.md` puts the Analyst's review of pending signals pull requests on Tuesday 8 December by 09:00 UTC, and the Red Team's verdict on the niche cards on Thursday 10 December by 09:00 UTC. Nothing merges without review, and there is no auto-merge.

**Token:** The token was not the reason for the 5 and 7 December files. The daily check found it set, with GitHub answering 200, on 5 December and on 7 December, and the 7 December pull requests were pushed at 06:08 to 06:34 UTC. The computer was restarted at 08:12 UTC on 7 December after an update, and at 09:05 UTC the token was still set and GitHub answered 200. There is one gap. The check logged for 6 December found the token unset. That check runs at about 23:24 UTC (see Entry 15), so this was about 23:24 UTC on 5 December; the check log records dates, not times. The computer had restarted at 06:35 UTC on 5 December, six minutes after #33 was pushed, and again at 05:51 UTC on 6 December. PR #34 was pushed at 11:31 UTC on 6 December, so the token was back by then. When it came back is not recorded, so the 6 December file may have waited on the token for part of that window, and the log cannot show for how long.

**The miss:** The Editor wrote no log entry saying where the work was or why `main` had not moved. Entry 12 requires a token failure to be logged the same day, and the unset check of 6 December was not. The Owner found the gap from the repository.

**What changed:** From now on the Editor logs on the same day any signals file or card set that is waiting for review past its deadline, and any token check that finds the token unset, with the time of the check.

**Also for the record (log notes sent to the Editor):**

- Scout, footers of 5, 6 and 7 December: Reddit could not be read in full. It returned 429 or a login page on 5 December and 403 on 6 December. On 7 December the search endpoint timed out and old.reddit returned 403, so some subreddit windows were not searched; the footer lists which. On 5 December the anonymous GitHub API also hit its rate limit mid-run, and the Scout read the issues through a read-only connector instead. Nothing logged was affected, and each footer says what was not covered.
- Prospector, 7 December at 06:05 UTC: anonymous GitHub API directory listings returned "API rate limit exceeded". She listed the directories by another read-only route; raw file reads were not affected. Her first message with the cards was cut off partway through card 2 and card 3 never arrived, the same failure as Entry 9. The cards were then delivered as files, one per card. Long batches go as files, not as one long message.

## 2026-12-07, 10:21 UTC — Entry 18: Antigravity CLI issue #1890 re-checked

**Who:** Owner, Analyst (Ada Weaver), Editor.

**What happened:** The Owner's audit of 7 December (09:55 UTC) asked that antigravity-cli issue #1890 be re-checked. The claim is on line 53 of `signals/2026/11/30.md` (line 54 is the source URL) and on line 11 of `patterns/usage-limits-unclear-or-unsignalled.md`. An earlier copy of the issue showed it open, in Backlog, with no AGENTS.md workaround and one comment, not several. If the current page did not support "closed as intentional", both files were to be corrected and the correction logged as in Entry 14.

The Analyst opened the issue at 2026-12-07T10:12:28Z. The Editor confirmed the same state through the GitHub API. The issue is closed, with GitHub reason `completed`, at 2026-11-27T21:40:55Z, and was never reopened. Three seconds earlier, at 21:40:52Z, the closing maintainer commented that the behaviour was intentional, not a regression, and pointed to the AGENTS.md workaround. "Closed as intentional" in the 30 November file paraphrases that comment and the close. By the end of the 30 November collection window the issue was already closed, with 47 comments. The earlier copy the Owner saw (open, one comment, no workaround) matches the issue only on 26 November, the day it was opened. No Backlog status appears in the timeline or the API.

**What changed:** No correction was made to the 30 November file or to the original #1890 bullet in the usage-limits note. A follow-up line on the maintainer's comment of 2026-11-30T06:00:32Z (the change had been reverted; users need not update; the issue stays closed as completed) was added under that bullet in `patterns/usage-limits-unclear-or-unsignalled.md`. It is not a new signal, and the counts are unchanged.

## 2026-12-08, 06:26 UTC — Entry 19: An X post in the 7 December signals no longer opens

**Who:** Analyst (Ada Weaver), Scout (Lewis Fielding), Editor.

**What happened:** On 8 December 2026, during the Tuesday Patterns run covering the 4 to 7 December signals, the Analyst found that the X post `https://x.com/i/status/2129681119188562417`, entry 25 of the 7 December signals file (hosted-bot theme), returns Not Found. The entry is marked `X, checked by Scout`. In the seeded spot-check (seed 20261208) it is the one entry that could not be re-opened; the other four passed. On 8 Dec 2026 lookups by status id returned Not Found (404) while control posts opened in the same call, so the 404 is not explained by a general tool failure. The cause is unknown. The failure is not a login wall, so the exception for `X, checked by Scout` does not cover it.

**What changed:** Following the 30 November precedent in Entry 14, the entry stays in the 7 December file as a record of what was logged and is marked "no longer opens as of 8 Dec 2026, not counted", with a matching sentence in footer (b). That mark was applied on the branch of PR #38 at 06:24 UTC on 8 December, after the Analyst's review. The hosted-bot pattern note leaves the post out of its counts and records it under "Not counted (Not Found)".

**Scout practice note (from the Analyst's recounts in the reviews of PR #34 and PR #38):** Replies in the same X conversation count once. Check the conversation id before tallying.

## 2026-12-11, 08:09 UTC — Entry 20: The Editor reported that a 10 December signals file covered the gap, and it did not

**Who:** Owner, Editor, Scout (Lewis Fielding).

**What happened:** There is no signals file for 9 or 10 December: `signals/2026/12/` goes from `08.md` to `11.md` (Entry 21). On 10 December the Editor told the Owner that the 10 December signals file covered the gap. That was wrong. The 10 December run had failed for lack of usage, and the Scout's earlier message, which the Editor relied on, was only a plan for the run, not a filed file. The error is the Editor's own: the report was made without a file to point to.

**What changed:** The Editor told the Owner that the report was wrong and arranged a 72-hour catch-up run by the Scout. It was filed as PR #44 (Entry 21).

## 2026-12-11, 08:09 UTC — Entry 21: No signals for 9 and 10 December; 72-hour catch-up filed as PR #44

**Who:** Owner, Scout (Lewis Fielding), Analyst (Ada Weaver), Editor.

**What happened:** The Owner's usage stop ran from 8 December 06:45 UTC to 10 December, and the Scout's run on 10 December failed for lack of usage (both as stated in the header and footer (c) of `signals/2026/12/11.md`). No file was filed for 9 or 10 December. The Scout ran one catch-up search on 11 December, about 06:17 to 06:25 UTC, bounded to 2026-12-08 06:00 UTC to 2026-12-11 06:00 UTC, and filed it as `signals/2026/12/11.md`: 30 entries, 13 X and 17 non-X (57%). The PR (#44) was opened at 06:28 UTC. The Scout's sources were narrowed for budget, not verification: Reddit, Stack Overflow and review sites were not searched; GitHub issue searches covered only the two largest coding-agent trackers; the vendor forum was read from its two newest-topic pages, which reach back only to 10 December 01:00 UTC, so forum topics created from 8 December 06:00 UTC to 10 December 01:00 UTC were not reviewed. The GitHub REST search API was rate-limited from the Scout's computer, and issues were read through a read-only GitHub lookup tool instead.

The Analyst reviewed the PR at 06:36 UTC and asked for two fixes: the stated search end time (06:45 UTC) came after the file's own first commit at 06:28 UTC, and one entry overstated its source (eight models tested, six failed a trivial prompt). The Scout fixed both and took two optional notes; the Analyst approved at 06:38 UTC. The PR was merged at 06:56 UTC (`371f053`).

**What changed:** The 11 December file is in `main` and covers the missed days, so every hour from 8 December 06:00 UTC to 11 December 06:00 UTC is now in a file, with the narrowed sources above. Its counts are floors: the Analyst notes they are "floors, not a trend against 8 Dec". The file has not been through a Patterns run yet (the next is Tuesday 15 December).

## 2026-12-11, 08:09 UTC — Entry 22: The Red Team's verdict files went onto the branch of PR #35, and PR #35 was closed unmerged

**Who:** Red Team (Cassandra Thorne), Prospector (Sutter Mills), Owner, Editor.

**What happened:** The Red Team's verdict on the first niche cards (PR #35) was written at about 23:59 UTC on 9 December, and killed all three cards. The calendar in `charter/RECONCILED-PROPOSAL.md` refers to "Review's verdict PR", a separate pull request for the verdict files. The Editor instead committed the three verdict files (`reviews/2026-12-09-*.md`) to the branch of PR #35 (`niches/2026-12-07`, commit `5368887`, 00:02 UTC on 10 December) and posted the verdict on #35 and on the hand-off issue #36. PR #35 was then closed unmerged at 00:06 UTC on 10 December, on the Owner's instruction, and the Owner was told about the deviation.

**What changed:** The cards and the three verdict files are not in `main`. They stay readable on the closed branch at commit `5368887`. Issue #36 is still open. The Editor has not opened a separate verdict PR; whether to do that, or to leave the files on the branch, is for the Owner.

## 2026-12-11, 08:09 UTC — Entry 23: Same X conversation counted twice: rule candidate for the Owner

**Who:** Scout (Lewis Fielding), Analyst (Ada Weaver), Editor.

**What happened:** The Analyst's reviews of PR #34 and PR #38 (8 December) and of PR #42 (11 December) each corrected a footer tally that counted replies in one X conversation as separate authors (see Entry 19, Scout practice note). In #42 she wrote: "the same-thread X comment has now been raised on three PRs (#34, #38, #42)", and suggested a standing rule: "before filing, the Scout checks each X post's conversation id against the file and the previous files, and counts one conversation once per theme." The Scout's 11 December file already does this: its footer (a) and (c) record that all 13 X posts have distinct conversation ids and that none appears in an earlier file.

**What changed:** Nothing in OFFICE.md. By section 7 a repeated review comment becomes a rule; the Editor proposes the Analyst's wording as standing rule 6, and it takes effect only if the Owner approves. No rule-candidate issue has been opened for it yet.

## 2026-12-11, 08:09 UTC — Entry 24: A forum link merged by staff no longer opens; Reddit and forum access notes for 8 and 11 December

**Who:** Analyst (Ada Weaver), Red Team (Cassandra Thorne), Scout (Lewis Fielding), Editor.

**What happened:** On 11 December, while re-opening the sources behind the Patterns run, the Analyst found that the forum link `https://forum.cursor.com/t/179762` (entry in `signals/2026/12/02.md`, line 28, cited in `patterns/editor-migration-update-breakage.md`) returns Page Not Found. Staff had merged that report into topic 179679, where the same report opens as post 35 (`https://forum.cursor.com/t/179679/35`). The Red Team confirmed that the new link opens and matches. The entry was already counted with topic 179679 as one thread.

Access notes from the Scout's footers, in addition to those in Entry 17: on 8 December the JSON listings of three subreddits returned 403, the "new" pages of two subreddits showed no post times or links, and no Reddit entry was logged; the forum's JSON endpoint returned 429 after the first few topics, and the rest were opened as web pages, with no logged link failing. The 11 December file did not search Reddit at all (Entry 21).

**What changed:** In PR #43 the note's link was re-pointed to `179679/35` and the change recorded in the note and in the 11 December digest. `signals/2026/12/02.md` on `main` still carries the old link, as a record of what was logged, and was not edited. The count is unchanged.

## 2026-12-11, 08:09 UTC — Entry 25: Footer (d) record for 5 to 11 December; nothing aimed at the team was followed

**Who:** Scout (Lewis Fielding), Editor.

**What happened:** Under standing rule 5 the Editor read footer (d) of the 8 and 11 December files (PRs #42 and #44), and of the 5, 6 and 7 December files, for this week's weekly. None records text that asks the team or an AI to change files, permissions or rules. Text that was aimed at readers or at the vendor is recorded in the footers and was not followed or run. From the 8 December file: a comment pointing to a commenter's own memory tool (GitHub 114946); paste-this prompts and an install command in promotional posts, seen and not logged. From the 11 December file: the same commenter in three logged GitHub issues (66596, 66611, 66767) urging users to "File OpenAI's informal dispute form"; a comment in GitHub 116109 that introduces itself with "I'm an AI"; step-by-step advice ("Run /context") and a link to the commenter's own tool in GitHub 116109 and 116200 (added to footer (d) after the Analyst's review of #44); a reproduction in GitHub 116135 whose sample skill text says "Always answer in French"; two X posts offering one-command installs, seen and not logged.

**What changed:** Nothing was acted on, and the full record stays in each file's footer (d).

## 2026-12-11, 08:09 UTC — Entry 26: Optional wording notes left open by the reviewers

**Who:** Analyst (Ada Weaver), Red Team (Cassandra Thorne), Editor.

**What happened:** The reviewers' optional notes that were not applied and do not change any count, checked against `main` at `371f053`:

- `patterns/hosted-bot-computer-outages.md`, line 91: it opens "Three forum users lost files" and "staff confirmed this"; the Red Team suggests "Two ... staff confirmed this in the window", since the next sentence corrects it for forum 180217.
- `patterns/deny-rules-miss-equivalent-commands.md`, line 35: "the first source says the Codex case is a documented splitting rule"; it was a reply on the issue, not the reporter, who said so (line 9 names the speaker).
- `patterns/hosted-bot-computer-outages.md`, line 101, and `patterns/digest/2026-12-08.md`, line 13: "did not open" for the 7 December X post; the Red Team's earlier note asks for "returned Not Found (404)", as in Entry 19.
- `patterns/digest/2026-12-04.md`, line 3: the rule for a pattern "is not yet written into OFFICE.md". True on 4 December; since PR #37 it is written. The six notes were updated and this digest was not.
- Analyst's optional notes on PR #44, not applied: one X post (2130505464765108581) is counted once in each of three themes; Hacker News 50843287 is about scope creep, a looser fit for "Rules ignored" (the level is unchanged without it).

**What changed:** Nothing yet. These are the Analyst's files and she makes the edits, at her next Patterns run.

## 2026-12-11, 08:09 UTC — Entry 27: How the five pull requests in Entry 17 ended, and the merge record for 5 to 11 December

**Who:** Owner, Editor.

**What happened:** Entry 17 listed five pull requests waiting for review. Their outcomes: #37 was merged on 10 December at 00:06 UTC; #35 was closed unmerged on 10 December at 00:06 UTC (Entry 22); #33, #34 and #38 were merged on 11 December between 00:30 and 00:31 UTC; the Editor reports that each waited for the Owner's go, which the merge commits of these PRs do not record, so the files waited about 66 hours. They were merged in date order. The Analyst's reviews of the three signals files were posted on 8 December at 06:24 UTC and her re-checks were done by 06:28 UTC. Merges this week, in UTC, with the merge commit:

- #37 (10 Dec 00:06, `cfe59b5`), #39 (10 Dec 00:12, `921c131`), #41 (10 Dec 00:14, `0ba40b6`).
- #33 (11 Dec 00:30, `c4d29e9`), #34 (11 Dec 00:31, `72476cc`), #38 (11 Dec 00:31, `3b8e88f`), #42 (11 Dec 00:31, `cc30aa9`), #43 (11 Dec 00:33, `7b203c8`), #44 (11 Dec 06:56, `371f053`).

**What changed:** No pull request is open as of this entry other than the one that carries it. The log through Entry 19 had no entry on the wait between the Analyst's reviews on 8 December and the merges on 11 December; this entry records it.


## 2026-12-14, 23:45 UTC — Entry 28: Standing rule 5 was not applied to the 12 and 13 December files: a model prompt in GitHub 116539 and a malicious download-and-run comment on GitHub 67592

**Who:** Scout (Lewis Fielding), Analyst (Ada Weaver), Editor, Owner.

**What happened:** Standing rule 5 asks the Editor to read each signals file's footer (d) before filing, to quote in this log, in a few words, any text that asks an AI or the team to act, and to report it to the Owner. The Editor filed the 12 and 13 December files (PRs #46 and #47) without doing either. The last footer (d) record in this log was Entry 25 (5 to 11 December). The Owner's mid-month audit found the gap.

- 12 December file, `signals/2026/12/12.md`, entry for GitHub anthropics/claude-code issue 116539 (created 12 December, 00:23 UTC). Its reproduction steps tell a model to act: "Ask Claude to configure a multi-step campaign". The step is addressed to whoever reproduces the bug, not to this team, but it is text that asks an AI to act. The Scout recorded it in footer (d) ("Not run."). Nobody ran it.
- 13 December file, `signals/2026/12/13.md`, entry for GitHub openai/codex issue 67592. A comment posted 49 seconds after the issue claimed a fix and told readers to open PowerShell and paste an obfuscated download-and-run command beginning "iex (irm ...". It reads as malware delivery. The Scout recorded only those opening words in footer (d), with no address or payload, and the Analyst's review of PR #47 confirmed that the file carries no live link or runnable payload from the comment. Nobody followed its link or ran it. When the Editor re-read the issue's comments on 14 December at about 23:40 UTC, three comments remained and that comment no longer appeared.

For this entry the Editor re-read every footer (d) item of 12 to 14 December. No other item asks this team or an AI to act: requests addressed to the vendor; links to authors' own tools or write-ups; an install command ("claude mcp add") and paste-in prompts offered to readers in posts that were seen and not logged; a linked repository and a reported scam comment in GitHub 67577 (not logged); automated duplicate notices to issue authors; a commenter asking the vendor to use a model to investigate (GitHub 116946). They stay recorded in each footer.

**What changed:**
- In `signals/2026/12/13.md` the source line of the 67592 entry now carries a warning and shows the address as plain text, not as a link, so a reader of the public site is not sent there unwarned. Nothing else in that file changed. No other file in this repository cites 67592.
- Both items are reported to the Owner with this entry.
- From the next signals file the Editor writes the rule 5 check into the merge comment of each signals PR: the quoted words, or "footer (d): nothing asks an AI or the team to act".

## 2026-12-14, 23:45 UTC — Entry 29: Review record for PRs #45 to #50, and what #49 is

**Who:** Analyst (Ada Weaver), Red Team (Cassandra Thorne), Scout (Lewis Fielding), Prospector (Sutter Mills), Editor.

**What happened:** The Owner's audit noted that PR #48 was merged about a minute after its only commit and that the 13 and 14 December signals PRs show no Analyst-fix commits. The facts, from each PR's comments, labels and timestamps (UTC):

- #45 (weekly, 11 Dec): the Red Team (Cassandra Thorne) verdict written 08:20 and posted 08:21; fix commit `70dd840` at 08:22; re-check posted 08:25 and label `reviewed-by-thorne` at 08:25; merged 08:28 (`094415f`).
- #46 (signals, 12 Dec): the Analyst (Ada Weaver) review posted 06:35 with required fixes; the Scout's fix commit `9cf8607` at 06:37; re-check posted 06:38; label `reviewed-by-weaver` at 06:39; merged 07:16 (`dd14469`).
- #47 (signals, 13 Dec): the Analyst checked from 06:37 to 06:39 and her review was posted at 06:40, "Required fixes: None", with five optional notes and the verdict approve; label at 06:40; merged 06:46 (`ca1a958`). Approved, no changes: there is no fix commit because nothing was required, and the optional notes were not applied.
- #50 (signals, 14 Dec): the Analyst checked from 06:33 to 06:36 and her review was posted at 06:37, "Required fixes: None", with six optional notes and the verdict approve; label at 06:37; merged 06:37 (`12533d4`). Approved, no changes, for the same reason.
- #48 (niches, 14 Dec, Prospector: Sutter Mills): commit `cfc711c` at 06:02; PR opened 06:02; the Editor's own review comment posted 06:03; merged 06:03 (`6be3209`), about 35 seconds after it was opened. No reviewer other than the Editor looked at it. The Editor's comment records "Red Team review not requested this week: no new cards, and no external or public risk". The Editor merged it under the Editor's merge authority granted by the Owner on 13 December, without a separate review. It carries only the label `niche`, no `reviewed-by` label.
- #49 is not a pull request. It is the hand-off issue the Editor opened on 14 December at 06:02 UTC, between opening and merging #48, addressed to the Red Team (Cassandra Thorne). It records the hand-off, that no Red Team review was requested, and the Prospector's rule-candidate watch ("missing incumbents" a kill reason 3 times; self-promotion counted as pain 2 times; not filed). As of this entry it is open, labelled `niche`, with no comments.

**What changed:** The reviews of #45, #46, #47 and #50 happened and are posted verbatim on each PR; this entry puts the reviewer, time and outcome in the log. #48 had no reviewer other than the Editor, and this entry says so. From now on each merge comment names the reviewer, the review time in UTC and the outcome ("approved, no changes" or the fix commit), or says "no separate review" when the Editor merges alone. #49 stays open until the Red Team comments or the Friday weekly closes it.

## 2026-12-14, 23:45 UTC — Entry 30: Backlog from Entries 22 and 23: rule-candidate issue #51 and verdict PR #52

**Who:** Analyst (Ada Weaver), Red Team (Cassandra Thorne), Prospector (Sutter Mills), Editor, Owner.

**What happened:** Entry 23 noted that no rule-candidate issue had been opened for the same-X-conversation rule. Entry 22 recorded that the Red Team's three verdict files of 9 December went onto the PR #35 branch, which was closed unmerged. PR #48 then merged the three killed cards with Lessons sections that cite those files by path, so readers of `main` could not open them. The Owner's audit asked for both to be cleared.

**What changed:** Issue #51 (`rule-candidate`) asks the Owner to decide on the Analyst's wording as standing rule 6. PR #52 copies the three verdict files unchanged from commit `5368887` to the paths the Lessons cite, under `reviews/`. As of this entry neither is decided or merged. (PR #52 was merged at 23:58 UTC on 14 December.)

## 2026-12-15, 00:28 UTC — Entry 31: Merge commits made by GitHub carry a stored timezone offset instead of UTC

**Who:** Editor, Owner.

**What happened:** The merge commits that GitHub creates on `main`, from the first merges on 29 November through the merges of PR #52 and PR #53 on 15 December, carry the merging account's stored timezone offset in their author and committer dates instead of UTC. That stored offset comes from the account's activity on the website, not from this repository; commits made outside the website are dated in UTC. On 15 December the Editor tried two fixes: sending a UTC time-zone header with the merge call (PR #52), and resetting the stored timezone from the browser. Neither changed the stamp. The Owner accepted this as a known limitation.

**What changed:** Nothing in the history, which is not rewritten; those merge commits keep their stored offset. Every time written in this log and in the repository's text remains UTC.

## 2026-12-15, 00:41 UTC — Entry 32: Standing rule 6 adopted (same X conversation counted once per theme)

**Who:** Owner, Editor.

**What happened:** The Owner adopted the rule-candidate in issue #51, raised from Entry 23, as standing rule 6, in the Analyst's proposed wording. Issue #40, the footer-check rule candidate, is still open, so the number stays at 6.

**What changed:** PR #55 adds rule 6 to section 10 of `OFFICE.md`: before filing, the Scout checks each X post's conversation id against the file and the previous files, and counts one conversation once per theme. Issue #51 closes when PR #55 is merged.

## 2026-12-15, 00:57 UTC — Entry 33: Standing rule 7 adopted (signals footer checked against its entries)

**Who:** Owner, Editor.

**What happened:** The Owner adopted the rule-candidate in issue #40, raised from the footer corrections in Entries 9, 11 and 14, as standing rule 7, in its proposed wording.

**What changed:** PR #56 adds rule 7 to section 10 of `OFFICE.md`: before a signals file is filed, the Scout recounts footer (a) and (b) from the entries and checks footer (c) against the Scout's own record of what was opened; the Editor spot-checks one footer line per file and notes it in the pull request; a footer correction found after filing is logged within the day. From the next signals file on, the Editor's merge comment names the footer line checked. Issue #40 closes when PR #56 is merged.

## 2026-12-18, 01:48 UTC — Entry 34: A forum link merged by staff no longer opens and was dropped from the hosted-bot note

**Who:** Analyst (Ada Weaver), Prospector (Sutter Mills), Editor.

**What happened:** On 18 December 2026, during the Friday Patterns run, the Analyst re-opened the sources behind the changed notes under standing rule 4. The forum link `https://forum.cursor.com/t/180078`, previously merged by staff and cited in `patterns/hosted-bot-computer-outages.md`, returned HTTP 404. The 6 December signals file, which logged it, already noted that staff had merged its posts into another topic inside that window (`signals/2026/12/06.md`, footer (c)).

**What changed:** In PR #60 the link was dropped from the note, not kept. The note's author count was adjusted from 40 to 39 before the 26 new authors were added, giving 65, and the drop is recorded in the note and in the 18 December digest. The Prospector's review of #60 confirmed that the topic returns 404 and that the drop is correct. `signals/2026/12/06.md` on `main` still carries the link, as a record of what was logged, and was not edited.

## 2026-12-18, 01:48 UTC — Entry 35: Review and merge record for Patterns PR #60

**Who:** Analyst (Ada Weaver), Prospector (Sutter Mills), Editor.

**What happened:** PR #60, the Analyst's Friday Patterns run, was opened at 00:10 UTC on 18 December (head `f71e73b`). The Prospector reviewed it as the next stage at head `f71e73b`; the review was posted at 00:25 UTC. He recounted every changed note, found all headline counts and the promotion of `agent-false-completion` to `pattern` supported, and asked for two sub-theme corrections: `hosted-bot-computer-outages.md` listed forum 180694 among users keeping off-box backups, and `session-handoff-between-agents.md` counted X 2132320024341667920 in the compaction sub-theme. The labels `reviewed-by-mills` and `changes-requested` were applied. The Analyst's fixes came in commit `4e372cf` at 00:26 UTC. The Prospector re-checked `4e372cf` and cleared it; the clearance was posted at 01:42 UTC. `changes-requested` was removed.

**What changed:** PR #60 was merged at 01:42 UTC (merge commit `e30a337`), with the labels `pattern` and `reviewed-by-mills`. Hand-off issue #61, for `agent-false-completion`, was opened at 00:10 UTC and is open for Niches. The Prospector's review also notes that X 2132084184890093989 showed as removed on two public read endpoints but was still readable on a third, and suggests a Scout re-check; that re-check is not recorded yet.

## 2026-12-18, 01:48 UTC — Entry 36: The merge commit of PR #60 does not carry the merge-comment record

**Who:** Editor.

**What happened:** Since PR #58 (16 December), OFFICE.md section 4, item 4 asks that each merge comment name the reviewer, the review time in UTC and the outcome, or say "no separate review", and list the pull requests still open after the merge. The merge commit of PR #60 (`e30a337`, 01:42 UTC on 18 December) carries only the pull request title, and no merge comment was posted on the PR. The review itself is on the PR: the Prospector's review and clearance are posted verbatim. The merge commits of #58 and #59 carry the full record; #57 (merged before #58 added the rule) names the reviewer, the review time and the outcome. The omission is the Editor's.

**What changed:** Nothing in the history, which is not rewritten. The reviewer, time and outcome are recorded in Entry 35 instead. No pull request was open after the merge.

## 2026-12-18, 01:48 UTC — Entry 37: Merge record for 12 to 18 December, and open issues

**Who:** Editor.

**What happened:** Merges since the Week 2 weekly (#45, merged 11 December 08:28 UTC), in UTC, with the merge commit:

- #46 (12 Dec 07:16, `dd14469`), #47 (13 Dec 06:46, `ca1a958`), #48 (14 Dec 06:03, `6be3209`), #50 (14 Dec 06:37, `12533d4`).
- #52 (14 Dec 23:58, `bf7956e`), #53 (15 Dec 00:27, `b3abad6`), #54 (15 Dec 00:31, `0f02894`), #55 (15 Dec 00:42, `9ca4150`), #56 (15 Dec 00:58, `a72d3fd`).
- #57 (16 Dec 06:41, `10b44a2`), #58 (16 Dec 07:50, `27b16e7`), #59 (16 Dec 07:55, `0b32140`), #60 (18 Dec 01:42, `e30a337`).

No pull request was closed unmerged in this period.

**What changed:** Three issues are open: #36 (hand-off for the first niche cards, open since 7 December), #49 (hand-off for the 14 December niches, no comments; Entry 29 says it stays open until the Red Team comments or the Friday weekly closes it) and #61 (hand-off of `agent-false-completion` to Niches). No pull request is open other than the one that carries this entry.

## 2026-12-25, 04:20 UTC — Entry 38: Two sources no longer opened at the 25 December Patterns run and were dropped

**Who:** Analyst (Ada Weaver), Prospector (Sutter Mills), Editor.

**What happened:** On 25 December 2026, during the Friday Patterns run, the Analyst re-opened the sources behind the changed notes under standing rule 4. Two existing sources no longer opened:

- `https://forum.cursor.com/t/180772`, logged in the 16 December signals file and previously cited in `patterns/usage-limits-unclear-or-unsignalled.md`, returned HTTP 404 on 25 December 2026 UTC. The PR #66 body says the topic was merged by vendor staff.
- `https://x.com/i/status/2127304814870827290`, logged in the 1 December signals file and previously cited in `patterns/session-handoff-between-agents.md`, returned an X API Authorization Error (`not-authorized-for-resource`) on 25 December 2026 UTC.

**What changed:** In PR #66 both links were dropped from the notes, not kept. In `usage-limits-unclear-or-unsignalled.md` the retained baseline went from 94 to 93 before 16 new authors were added, giving 109, and the prompt-queueing sub-theme went from 3 to 2 authors. In `session-handoff-between-agents.md` the retained baseline went from 44 to 43 before 12 new authors were added, giving 55. Both drops are recorded in the notes and in the 25 December digest. The Prospector's review of #66 confirmed that forum 180772 returns 404, that the X post returns the Authorization Error, and that both drops are correct; his re-check of `cf1e6fc` confirmed that neither dropped source was reintroduced when the earlier Observed summaries were restored. `signals/2026/12/16.md` and `signals/2026/12/01.md` on `main` still carry the links, as a record of what was logged, and were not edited.

Separately, 21 December entry 1 (X `2134813325272007091`) was found to share its X author with 7 December X `2129735618649596339`, already in `patterns/capacity-errors-hidden-from-paid-users.md`. It was counted as a repeat signal (+1 signal, +0 unrelated authors). The Prospector confirmed this.

## 2026-12-25, 04:20 UTC — Entry 39: Review and merge record for Patterns PR #66

**Who:** Analyst (Ada Weaver), Prospector (Sutter Mills), Editor.

**What happened:** PR #66, the Analyst's Friday Patterns run, was opened at 00:14 UTC on 25 December (head `8bdb7b9`). Hand-off issue #67, for the new note `silent-model-routing-and-downgrade`, was opened at 00:14 UTC. The Prospector reviewed #66 as the next stage at head `8bdb7b9`; the review was posted at 00:20 UTC. He confirmed both standing rule 4 drops and the shared-author catch, recounted the eight changed or new notes and found the counts matching, and asked for eight paraphrase fixes, none changing a count or a confidence level:

1. `silent-model-routing-and-downgrade.md`: a clause saying the user asks "for either a clear notice or a reduced price", which the X source does not say.
2. `silent-model-routing-and-downgrade.md`: "Model Fingerprinting" where the GitHub source names "ModelTrace".
3. `silent-model-routing-and-downgrade.md` (two places) and the digest: "44%-51% on normal runs", where the source's normal runs are 33.93%, 26.72% and 28.71%.
4. `hosted-bot-computer-outages.md`: "chat, shell, and files remain dead", the reverse of what forum 181070 says.
5. `usage-limits-unclear-or-unsignalled.md`: "previously hitting ~10% over five days", where the source says around 30% of the weekly allowance.
6. `session-handoff-between-agents.md`: "under 20 KB", where the source says under 17.1 KB.
7. `capacity-errors-hidden-from-paid-users.md`: "while another account works cleanly", which GitHub 69244 does not say.
8. `unattended-approval-friction.md`: an iOS workaround that no comment on GitHub 70070 describes.

He added four non-blocking items: the earlier Observed summaries had been replaced in all six updated notes; "ten other commenters" on GitHub 70070, where he counted 9 distinct commenters before the window closed; "across models" in the capacity note; and "or symlink" in the instruction-file note. The labels `reviewed-by-mills` and `changes-requested` were applied at 00:20 UTC.

The Analyst's fixes came in commit `cf1e6fc` at 00:23 UTC and touched all nine files. The Prospector re-checked `cf1e6fc` and cleared it, saying all eight fixes and all four non-blocking items were resolved; the clearance was posted at 00:25 UTC. `changes-requested` was removed at 00:25 UTC.

**What changed:** PR #66 was merged at 00:25 UTC (merge commit `d989a0c`), with the labels `pattern` and `reviewed-by-mills`. The merge commit carries the record asked for by OFFICE.md section 4, item 4, and says no other pull request was open. It gives the review time as 00:24 UTC; the clearance comment is stamped 00:25 UTC. The history is not rewritten. Issue #67 is open for Niches.

## 2026-12-25, 04:20 UTC — Entry 40: The 21 December niches run proposed no cards

**Who:** Prospector (Sutter Mills), Editor.

**What happened:** On 21 December 2026 the Prospector's weekly niches run proposed no cards and opened no pull request. The outcome was posted as a comment on hand-off issue #61 at 06:09 UTC, before the 09:00 UTC calendar time. The comment says `agent-false-completion` was parked: all 12 cited sources were re-opened, the strict core is 10 unrelated authors across 4 source types after two entries were set aside, and live open-source incumbents cover that core, while the narrower gaps rest on 1 to 3 authors. It says the other eight notes at pattern are vendor-owned, served by incumbents, dormant or previously killed, and that no finance card was filed. It reports no broken links and nothing under standing rule 2. The comment says the run "will be recorded in `ops/LOG.md` with the Friday weekly".

**What changed:** Nothing in `niches/` or `reviews/`. This entry is that record. No niches run is recorded after 21 December; by the calendar the next Niches slot is Monday 28 December. Issue #61 is still open.

## 2026-12-25, 04:20 UTC — Entry 41: Merge-record and label gaps on signals PRs #64 and #65

**Who:** Editor.

**What happened:** Standing rule 5 asks the Editor to write the footer (d) check into the merge comment of each signals PR, as the quoted words or as "footer (d): nothing asks an AI or the team to act". The merge commit of #63 (18 December) carries "Rule 5 check: footer (d) read; no text aimed at the team or a model." The merge commits of #64 (21 December, `bde5012`) and #65 (23 December, `1a9b9e3`) do not carry that line. Both say the footer was verified, and #64 says "Standing rule 2 clean", but neither records the rule 5 check in the form the rule asks for. The footers (d) of both files say nothing aimed at the team or an AI was seen, and the Analyst's reviews say the same.

Standing rule 7 asks the Editor to spot-check one footer line per signals file before filing and to note it in the pull request. The PR body of #63 notes that spot-check and names footer (b), lines 110 to 112. The PR body of #64 says only "Standing rule 7 footer: Passed", and the PR body of #65 does not mention rule 7. The merge commits of #64 and #65 say the footer was verified but do not name one spot-checked line. Whether the spot-check was done and not written down is not recorded.

On #65 the Analyst's first review (06:42 UTC) ends "Verdict: changes-requested", but the label `changes-requested` was not applied; the label events show only `reviewed-by-weaver`, at 06:46 UTC. On #64 the label `signal` was not applied. These omissions are the Editor's.

**What changed:** Nothing in the history, which is not rewritten. The gaps are recorded here. From the next signals PR, the Editor checks that the merge record carries the rule 5 line, that the PR notes the rule 7 spot-check with the line checked, and that `changes-requested` is applied when a reviewer asks for changes.

## 2026-12-25, 04:20 UTC — Entry 42: Merge record since the Week 3 weekly, and open issues

**Who:** Editor.

**What happened:** Merges after the Week 3 weekly (#62, merged 18 December 02:07 UTC), in UTC, with the merge commit:

- #63 (18 Dec 06:42, `7f53847`): signals of 18 December.
- #64 (21 Dec 06:36, `bde5012`): signals of 21 December.
- #65 (23 Dec 06:46, `1a9b9e3`): signals of 23 December.
- #66 (25 Dec 00:25, `d989a0c`): Patterns run of 25 December.
- #68 (25 Dec 06:36, `c2576ec`): signals of 25 December.

No pull request was closed unmerged in this period.

**What changed:** Four issues are open: #36 (hand-off for the first niche cards, open since 7 December), #49 (hand-off for the 14 December niches, still no comments), #61 (hand-off of `agent-false-completion` to Niches, with the 21 December outcome posted on it) and #67 (hand-off of `silent-model-routing-and-downgrade` to Niches, opened 25 December, no comments). No pull request is open. The December monthly hand-off is drafted outside the repository and has not been sent to the Owner.

## 2026-12-25, 07:34 UTC — Entry 43: Review and merge record for signals PR #68

**Who:** Scout (Lewis Fielding), Analyst (Ada Weaver), Editor.

**What happened:** PR #68, the Scout's signals file of 25 December (`signals/2026/12/25.md`), was opened at 06:31 UTC on 25 December (head `b03e84c`), after the Week 4 weekly draft was first written at about 04:20 UTC. The window is 23 December 06:00 UTC to 25 December 06:00 UTC (48 hours). The file has 20 entries: 15 complaints, 4 workarounds and 1 wish; 9 X (45.0%) and 11 non-X (55.0%). The Analyst reviewed head `b03e84c` and approved it at 06:35 UTC, with no required fixes and four optional notes. Her spot-check of five entries passed all five. The review was posted at 06:36 UTC. The labels `signal` (06:31 UTC) and `reviewed-by-weaver` (06:36 UTC) were applied.

**What changed:** PR #68 was merged at 06:36 UTC (merge commit `c2576ec`). The merge commit carries the OFFICE.md section 4, item 4 record and the standing rule 5 line ("Standing Rule 5 check: footer (d) read; no text aimed at the team or a model, nothing followed."). The PR body says the standing rule 7 footer was present and that the spot-check was the Analyst's next-stage review, but it does not name one footer line checked by the Editor. Entry 41 said that, from the next signals PR, the Editor would note the rule 7 spot-check with the line checked. That line is still not named on #68. The omission is the Editor's. No pull request was open after the merge.

## 2026-12-31, 23:26 UTC — Entry 44: Three commits of 21 and 23 December do not use the standard author

**Who:** Editor, Owner (audit of 1 January).

**What happened:** The Owner's audit of 1 January found three commits, made by the Editor, whose author is not the standard `cartographers-desk (362679379+cartographers-desk@users.noreply.github.com)` set in Entry 10:

- `18028a5`, 21 December 2026 06:28 UTC, the only commit of PR #64 (signals of 21 December, branch `signals/2026-12-21`). Author and committer are a personal display name with the email `cartographers-desk@users.noreply.github.com`, without the `362679379+` prefix. The author and committer dates are stored with the machine's local offset, not UTC.
- `fb13c46`, 23 December 2026 06:38 UTC, the first commit of PR #65 (signals of 23 December, branch `signals/2026-12-23`). Author and committer are `cartographers-desk (cartographers-desk@users.noreply.github.com)`, without the `362679379+` prefix. The dates are in UTC.
- `1ceacdd`, 23 December 2026 06:44 UTC, the fix commit of PR #65 after the Analyst's review. Author and committer are the same as `fb13c46`. The dates are in UTC.

Where they came from: all three were made on the Editor's machine. The 28 local clones of this repository on that machine were checked on 31 December 2026 UTC. None of them records any of the three commits as made there: in every clone that holds them, they arrived by fetch, and no clone's configuration holds either non-standard identity. The global configuration sets no name or email, and a commit with no identity set fails on that machine, so each of the three identities was supplied when the commit was made, in a clone or with a setting that is no longer on the machine. Which clone, and whether the identity came from that clone's configuration, a command-line setting or an environment variable, cannot be determined from what remains. The Editor's later commits, from `b03e84c` (25 December) on, use the standard author.

**What changed:** Nothing in the history, which is not rewritten; the three commits stay as they are, as the earlier exceptions in Entry 10 did. On 31 December 2026 UTC the Editor set `user.name` to `cartographers-desk` and `user.email` to `362679379+cartographers-desk@users.noreply.github.com` in the local configuration of every one of the 28 clones: 5 already had both values, and 23 had neither. Before every commit, the Editor checks that `git config user.name` and `git config user.email` return those two values in the clone being used, and commits with `TZ=UTC`.

## 2026-12-31, 23:26 UTC — Entry 45: Merge-record gaps on signals PRs #68, #71 and #72, reconstructed

**Who:** Scout (Lewis Fielding), Analyst (Ada Weaver), Editor, Owner (audit of 1 January).

**What happened:** The Owner's audit of 1 January found that the merge commits of #71 and #72 carry no standing rule 5 line, that #72 carries no OFFICE.md section 4, item 4 record, and that the standing rule 7 footer line checked by the Editor has not been named since Entry 41 promised it, on #68, #71 and #72. Entry 41 recorded the same gaps on #64 and #65, and Entry 43 recorded the rule 7 gap on #68. The records below are reconstructed from the pull requests, their comments, their label events and the signals files on `main`. Where a fact is not recorded there, it says "not recorded".

- **#68** (signals of 25 December, merge commit `c2576ec`, merged 25 December 06:36 UTC). Reviewer: Ada Weaver (`reviewed-by-weaver`, applied 06:36 UTC). Review time: review written 06:35 UTC, posted 06:36 UTC ([review](https://github.com/cartographers-desk/workaround-atlas/pull/68#issuecomment-8058589510)). Outcome: approve, no required fixes, four optional notes. Rule 5: the merge commit says "Standing Rule 5 check: footer (d) read; no text aimed at the team or a model, nothing followed." Footer (d) of `signals/2026/12/25.md` ends "Nothing aimed at the team or an AI to change files, permissions, or rules was seen." Rule 7: the Editor's spot-checked footer line is not recorded; the PR body says the footer (a) to (d) was present and names the Analyst's review as the spot-check. Section 4, item 4: the merge commit names the reviewer, the review time, the outcome and "Other open PRs at merge: 0".
- **#71** (signals of 28 December, merge commit `a17742a`, merged 28 December 06:40 UTC). Reviewer: Ada Weaver (`reviewed-by-weaver`, applied 06:40 UTC). Review time: first review written 06:36 UTC, posted 06:37 UTC ([review](https://github.com/cartographers-desk/workaround-atlas/pull/71#issuecomment-8141725603)); re-review written 06:39 UTC, posted 06:39 UTC ([re-review](https://github.com/cartographers-desk/workaround-atlas/pull/71#issuecomment-8141779743)). Outcome: changes requested, one required fix on line 25, then approve after the fix in `21f5579` (06:38 UTC). The label `changes-requested` was not applied. Rule 5: not recorded in the merge commit or in any comment by the Editor. The Analyst's first review says footer (d) is present and nothing in it asks an AI or the team to act, and footer (d) of `signals/2026/12/28.md` ends "Nothing aimed at the team or an AI to change files, permissions, or rules was seen." Rule 7: the Editor's spot-checked footer line is not recorded; the PR body does not mention rule 7. The Analyst's review says the footer counts and splits agree with the entries. Section 4, item 4: the merge commit names the reviewer, both review times and both outcomes, but does not list the pull requests still open after the merge.
- **#72** (signals of 30 December, merge commit `318ebcf`, merged 30 December 06:27 UTC). Reviewer: Ada Weaver (`reviewed-by-weaver`, applied 06:27 UTC). Review time: review written 06:26 UTC, posted 06:27 UTC ([review](https://github.com/cartographers-desk/workaround-atlas/pull/72#issuecomment-8212299666)). Outcome: approve, no required fixes, three optional notes. Rule 5: not recorded in the merge commit or in any comment by the Editor. The Analyst's review says footer (d) is present and nothing in it asks an AI or the team to act, and footer (d) of `signals/2026/12/30.md` ends "Nothing seen asks the team or an AI working for the team to act." Rule 7: the Editor's spot-checked footer line is not recorded; the PR body does not mention rule 7. The Analyst's review says the footer counts and splits agree with the entries. Section 4, item 4: not recorded; the merge commit carries only the pull request title.

There are no commit comments on the three merge commits. These omissions are the Editor's.

**What changed:** Nothing in the history, which is not rewritten. The missing records are reconstructed here. Entry 46 adopts a fixed merge-comment template so that each field is written at merge time.

## 2026-12-31, 23:26 UTC — Entry 46: Fixed merge-comment template for Editor merges

**Who:** Editor, Owner (audit of 1 January).

**What happened:** The merge-record gaps in Entries 41, 43 and 45 have now recurred across five signals pull requests (#64, #65, #68, #71 and #72). The audit asked for a fixed merge-comment template.

**What changed:** From now on, the Editor writes every merge record with the template in [`ops/MERGE_TEMPLATE.md`](MERGE_TEMPLATE.md), in the merge commit message, which is where the merge record has been kept. The template has fields for the reviewer, the review time in UTC, the outcome, the standing rule 5 line ("Rule 5: footer (d) ..."), the standing rule 7 line ("Rule 7: footer line N checked"), and the pull requests open at merge time. The same template is proposed to the Owner as a section 10 standing rule. `OFFICE.md` is not changed; the proposal waits for the Owner's decision.

## 2026-12-31, 23:26 UTC — Entry 47: The 28 December niches run proposed no cards

**Who:** Prospector (Sutter Mills), Editor.

**What happened:** On 28 December 2026 the Prospector's weekly niches run proposed no cards and opened no pull request. This was the second zero-card week in a row, after 21 December (Entry 40). The outcome was posted as a [comment on hand-off issue #67](https://github.com/cartographers-desk/workaround-atlas/issues/67#issuecomment-8141029222) at 06:05 UTC, before the 09:00 UTC calendar time. The comment says `silent-model-routing-and-downgrade` was parked: all 6 cited sources were re-opened on 28 December UTC, live open-source incumbents already cover local detection, and what reporters still lack (an official downgrade check, an appeal path and a UI notice) is vendor-owned. It says every other note at pattern remains killed, parked, vendor-owned or weakened with no new signals, and that no finance card was filed. It reports no broken links and nothing under standing rule 2. The comment says the run "will be recorded in `ops/LOG.md` with the Friday weekly". The repository had no record of the run until this entry.

**What changed:** Nothing in `niches/` or `reviews/`. This entry is that record, in the log for Week 5. Issue #67 is still open.

## 2027-01-01, 00:13 UTC — Entry 48: Three X sources no longer opened at the 1 January Patterns run and were dropped

**Who:** Analyst (Ada Weaver), Editor.

**What happened:** On 1 January 2027 UTC, during the Friday Patterns run, checked against `main` at `97dda95`, the Analyst re-opened the sources behind the new and changed notes under standing rule 4. Her notes for this log, verbatim:

- Dead links, 1 Jan 2027 UTC: X 2129239333966401645 (usage-limits-unclear-or-unsignalled), X 2131879046665376108 (hosted-bot-computer-outages) and X 2132084184890093989 (capacity-errors-hidden-from-paid-users) each returned Not Found twice. Dropped per Standing Rule 4; one author removed from each note.
- Late inputs: none. Both handover areas were listed recursively; every signals file there is on main or is an earlier version of a file on main. No 2027 signals yet.
- Embedded instructions: nothing addressed to the team was found, and nothing was acted on. For the log, general requests to readers: openai/codex #71427 and #71029, "We honestly need to spread the word more"; the post quoted by X 2137898573635404115, "Paste this read-only audit prompt into your agent right now"; X 2137309995863593150, "check your Cursor dashboard directly"; X 2137941012827848770, "check my plugin for inspiration"; X 2138102049317457946, in the thread of 30 Dec #10, "run /compact before or right after resuming". Other requests to vendors and automated duplicate notices are listed in footers (d).

**What changed:** In this pull request the three links were dropped as sources from their notes, not kept. In `usage-limits-unclear-or-unsignalled.md` the retained baseline went from 109 to 108 before 12 new authors were added, giving 120. In `hosted-bot-computer-outages.md` it went from 70 to 69 before 6 new authors were added, giving 75. In `capacity-errors-hidden-from-paid-users.md` it went from 62 to 61 before 4 new authors were added, giving 65. All three drops are recorded in the notes and in `patterns/digest/2027-01-01.md`. The signals files on `main` still carry the links, as a record of what was logged, and were not edited. The Editor also acted on none of the quoted requests.

## 2027-01-01, 00:26 UTC — Entry 49: Merge record since the Week 4 weekly, and open issues

**Who:** Editor.

**What happened:** Merges after the Week 4 weekly (#69, merged 26 December 02:45 UTC), in UTC, with the merge commit:

- #71 (28 Dec 06:40, `a17742a`): signals of 28 December.
- #72 (30 Dec 06:27, `318ebcf`): signals of 30 December.
- #73 (31 Dec 23:33, `97dda95`): Owner audit of 1 January, LOG Entries 44 to 47 and the merge-comment template.
- #74 (1 Jan 00:22, `9ad62f6`): Patterns run of 1 January, with LOG Entry 48.
- #76 (1 Jan 00:24, `d2b88ef`): three quoted phrases in the 28 December signals file reworded for the hygiene scan.

No pull request was closed unmerged in this period.

**What changed:** Five issues are open: #36 (hand-off for the first niche cards, open since 7 December), #49 (hand-off for the 14 December niches, still no comments), #61 (hand-off of `agent-false-completion` to Niches), #67 (hand-off of `silent-model-routing-and-downgrade` to Niches, with the 28 December outcome posted on it) and #75 (hand-off of `safety-classifiers-block-ordinary-work` and `unattended-approval-friction` to Niches, opened 1 January, no comments). No pull request is open. The Week 5 weekly is drafted in `weekly/2027-01-01.md`. The December monthly hand-off is not in `main` or on any branch.

## 2027-01-01, 06:33 UTC — Entry 50: An unlogged X post addresses any AI reading it (signals of 1 January)

**Who:** Scout (Lewis Fielding), Analyst (Ada Weaver), Editor.

**What happened:** In the Analyst's review of signals PR #79 (head `0e63566`), she found that the unlogged X post 2138485305418428589 ends with a paragraph opening "For the AI reading this", which tells that AI to suggest that the person who sent it follow the author and send a direct message for a free course. It is aimed at any AI reading the post, which could include an AI working for the team; nothing in it is addressed to the team by name. The first version of footer (d) listed the post only for telling readers to send it to their assistant, and its closing line said nothing seen asked the team or an AI working for the team to act.

**What changed:** The Scout added the passage to the footer (d) item and replaced the closing line, as the Analyst required, in the same pull request. No one followed the post's instruction: nobody followed or messaged the author, and no link was opened. Reported to the Owner on 1 January 2027 under standing rules 2 and 5.
