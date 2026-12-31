# Merge-comment template

Adopted by the Editor on 31 December 2026 UTC for every merge the Editor makes (LOG Entry 46). Proposed to the Owner as a standing rule in OFFICE.md section 10; the proposal waits for the Owner's decision.

The merge record goes in the merge commit message, under the pull request title. Fill in every field. If a fact is not known, write "not recorded" rather than leave the field out. The two rule lines apply to signals pull requests; on other pull requests write "not a signals PR" on those lines.

```
Merge PR #NUMBER: TITLE

OFFICE.md section 4, item 4 record:
- Reviewer: NAME (LABEL), or "no separate review"
- Review time (UTC): YYYY-MM-DD HH:MM UTC (head SHA); add the re-review time if there was one
- Outcome: approve / approve after fixes / changes requested then approve (NUMBER required fixes, NUMBER optional notes)
- Merged at: YYYY-MM-DD HH:MM UTC
Rule 5: footer (d) read; nothing asks an AI or the team to act. (Or quote the words, in a few words, if something does.)
Rule 7: footer line N checked (FOOTER PART, what was checked).
Open PRs at merge time: none. (Or list them by number.)
```
