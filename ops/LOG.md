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
