# Check of step-00-readiness-check (finished-step check)

Checked on 2026-12-29 with the work-checker skill, at the learner's request, before the learner makes any changes. The numbers come from the code reports listed below (no AI in them, saved unedited). The leads in part 2 are Claude's reading: check each quote yourself before you act on it. Nothing in `NOTES.md` or the README was edited.

**What I checked:** `step-00-readiness-check/NOTES.md` and the Step 00 evidence against `step-00-readiness-check/README.md` (Part A, Part B checks 1–3, Part C and `## Submission checklist`), `docs/notes-template.md`, `copperleaf/invoices.csv` and `copperleaf/` policy and email files.
**Filters and date:** for check 1, `copperleaf/invoices.csv` filtered to `customer_id=C001` and `status=Open`, summing `amount` (the filter in README lines 199–201). No "as of" date applies to Step 00.
**How the files reached the code:** run in your folder (Python, from the repo root, using `.claude/skills/work-checker/scripts/check.py`). Check the *Files read* sizes and line counts in each report if you want to confirm they match yours.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/step-check.md`](step-check.md) | 3 |
| [`work/c001-open-total.md`](c001-open-total.md) | 0 |
| [`work/selftest.md`](selftest.md) | 0 |

Other code facts from read-only commands (git and the practice-questions script):
- Work-checker `selftest`: every row in `work/selftest.md` is `passed` and its *Exceptions to look into* section says `None found`.
- Practice-questions `selftest` (`python .claude/skills/practice-questions/scripts/practice.py selftest`): printed `29 of 29 tests passed.` Its `reach` command printed `The book is reachable at https://agentfactory.panaversity.org/ (HTTP 200).` (Note: README line 155 mentions 21 tests, written for an older version of that skill; the installed script reports 29 of 29.)
- Git on your fork (`origin` = `https://github.com/sheikhmohammad07/learn-ai-at-work`):
  - Commit `077a95e032f8e9f7393fa78852e84719f2715663` (`step-00: readiness check`) includes `step-00-readiness-check/NOTES.md` (`git show 077a95e --stat`).
  - `git ls-remote origin` shows remote `refs/heads/main` and remote tag `refs/tags/step-00-done` (dereferenced `^{}`) both at `077a95e032f8e9f7393fa78852e84719f2715663`.
  - `git status --short` shows no uncommitted change to `step-00-readiness-check/NOTES.md` right now: the file on disk is identical to the one already committed, tagged and pushed.

For each `stepcheck` exception, in the code's own words, then the likely cause:

- [ ] **"`NOTES.md`: Route line isn't filled in (layout in docs/notes-template.md)"**. Likely because your line is bold Markdown (`**Route:** Free`, `step-00-readiness-check/NOTES.md`, line 3) while the checker looks for a line starting with plain `Route:` as in ``Route: Semester edition / Core path / Full route / Fast track   (keep one)`` (`docs/notes-template.md`, line 8). Also, Step 00's own prompt asks for a different meaning of "route" than the template: `1. A line for the route I chose (free or professional).` (`step-00-readiness-check/README.md`, line 316), and your answer `Free` does answer that prompt. Check: `step-00-readiness-check/NOTES.md` line 3 and README line 316, then decide whether to leave it or add a plain `Route: Free` line.
- [ ] **"`NOTES.md`: Hours line with numbers isn't filled in (layout in docs/notes-template.md)"**. Likely because Step 00's Part C prompt (`step-00-readiness-check/README.md`, lines 315–321, items 1–6) never asks for hours, and `docs/notes-template.md` line 3 says its layout is for `Every step from 1 to 27` — while `stepcheck` applies the template's `Hours:` check (`Hours: in class ___ · at home ___ · total ___`, `docs/notes-template.md`, line 9) to every step folder. `NOTES.md` currently has no `Hours` line. Check: `step-00-readiness-check/NOTES.md` and README lines 315–321, then decide whether to record your Step 00 hours or leave it as Step 00 wrote it.
- [ ] **"`NOTES.md`: Reflection: What was hard, and how I got past it isn't filled in (layout in docs/notes-template.md)"**. Likely because your answer is there, but the label has no comma after `hard` and uses bold markers: `"**What was hard and how I got past it:** Reading all the files, comparing, matching and verifying felt like it took a lot of time, ..."` (`step-00-readiness-check/NOTES.md`, line 22). The template label the checker searches for is `"- What was hard, and how I got past it:"` (`docs/notes-template.md`, line 29, with a comma after `hard`), whereas Step 00's own question list also has no comma: `"what I learned, what was hard and how I got past it, and what I will learn next on my own"` (`step-00-readiness-check/README.md`, line 321). Check: line 22 of `NOTES.md` with Ctrl+F for `What was hard`; the content itself is present and specific.

## 2. Claude's review: leads to check yourself

One box per item in Step 00's **Submission checklist** (`step-00-readiness-check/README.md`, lines 452–457). I have not ticked any box; you decide.

- [ ] **1. "Your fork exists and is cloned to your computer with GitHub Desktop"** (`README.md`, line 452)
  - **Evidence found:** `origin` is your own fork, not Panaversity's (`https://github.com/sheikhmohammad07/learn-ai-at-work`); local branch is `main` tracking `origin/main`; commit `077a95e` exists locally and on `origin`.
  - **Can't tell from the files:** whether you cloned and worked through GitHub Desktop itself (A2, A4). That is for you to confirm.

- [ ] **2. "Your Claude project has your folder linked and its instructions saved, or you are on the free route and know how you will work (A9)"** (`README.md`, line 453)
  - **Evidence found:** `step-00-readiness-check/NOTES.md` line 3 says `"**Route:** Free"`, and check 2 row line 8 says `"2. Working with your project's coordinator (free route, no project)"`. Free-route working is described in A9 (`step-00-readiness-check/README.md`, lines 172–179: `1. Start a new chat and paste the A7 project instructions as your first message, starting from *Never commit or push*.`). `LESSON-PROGRESS.md` line 4 also notes `"Route: free (ChatGPT free + free Claude; project created with the instruction line so all chats know it; ordinary chats; work saved into step-01/work/)"`.
  - **Can't tell from the files:** whether you know how you will work on the free route day to day (which chats get the A7 instructions, and saving Claude's output into `work/` yourself). Only you can confirm that.

- [ ] **3. "Both skills are installed, and their self-tests passed (A7a)"** (`README.md`, line 454)
  - **Evidence found (today's run):** work-checker self-test passed all its rows (`work/selftest.md`), and practice-questions `selftest` printed `29 of 29 tests passed.` with `The book is reachable at https://agentfactory.panaversity.org/ (HTTP 200).` Both skill folders exist in `.claude/skills/` (and zips in `skills/`).
  - **Evidence missing (from the time you did Step 00):** nothing in `step-00-readiness-check/` records your original A7a self-test results. A7a asked: `"Use the work-checker skill to run its self-test, and tell me how many tests passed. Then use the practice-questions skill to run its self-test and check it can reach the book."` (`step-00-readiness-check/README.md`, line 152). That is fine for a practice step — today's run shows both work now — but if you want the record complete, you can note today's result in your own words.
  - **Question to check:** on the Free plan, A7a also matters in the Claude chat tab (uploading the zips under **Plugins → Add → Upload plugin**, `README.md` line 146), which is separate from this repo's `.claude/skills/` folder. Can you confirm you can use the skills where you do your step work?

- [ ] **4. "You passed all three checks, on the first or a later try"** (`README.md`, line 455)

  **Check 1 — Ask Claude, then check its answer:**
  - **Evidence found:** `NOTES.md` line 10 `"**My checked total of C001's Open invoices:** 10,211.79"` matches the code's independent sum in `work/c001-open-total.md`: `Rows that pass the filters | 5`, `Sum of amount | 10,211.79`, `Distinct invoice_no values | 5` on `copperleaf/invoices.csv`. Line 7 marks it `"Yes"`.
  - **Lead (how you checked and what Claude got):** README line 204 says `"You pass if you can say whether Claude was right, and show it."` and line 187 says `"use a spreadsheet to show whether Claude's answer is right"`. `NOTES.md` line 7 reads `"| 1. Ask Claude, then check its answer | Yes | `invoices.csv` |"`: it names `` `invoices.csv` `` without the `copperleaf/` folder and doesn't say whether Claude's first answer was right or wrong, or that you filtered in a spreadsheet. Also `stepcheck` treated the `Passed?` column as the log's result column (2 rows, 0 blank); a bare `Yes` doesn't say what you found. Check: can you say whether Claude's original total matched, and open `copperleaf/invoices.csv` in a spreadsheet filtered to `C001` and `Open` to show `10,211.79`?

  **Check 2 — Working with your project's coordinator (free route version):**
  - **Evidence found:** `NOTES.md` line 8 names the policy `copperleaf/policies/credit-and-collections-policy.md` and all four email files (`01-harbourline-payment-delay.md`, `02-brickyard-dispute.md`, `03-station-square-refund-request.md`, `04-westgate-remittance.md`), which are the exact four files in `copperleaf/emails/`. It also includes `"free route, no project"`, which README line 283 asks for (`"Write **free route, no project** beside this check in your results."`) — here it sits inside the `Check` cell rather than beside it.
  - **Can't tell from the files:** README line 283's pass test — `"You pass if you checked the list yourself, and can say which chat holds which job."` The policy has numbered headings `## 1. Purpose and scope` (line 15) through `## 11. Who may approve what` (line 120), plus `## Appendix A. Superseded rules (do not apply)` (line 137) and `## Appendix B. Words used in this policy` (line 146).
  - **Question to check:** free-route step 3 (`README.md`, line 280) asks `"Which section says whether a tool may send a reminder?"` For your own re-check, see section 5 (`## 5. Reminder schedule`, line 58), rule 5.3 (`copperleaf/policies/credit-and-collections-policy.md`, line 72): `"5.3 No reminder may be sent by any tool automatically. A person reads and sends every customer message."` Can you explain in your own words which chat held the policy job and which held the emails job?

  **Check 3 — Keeping your work with GitHub Desktop:**
  - **Evidence found:** `git ls-remote origin` shows `refs/heads/main` and tag `step-00-done` on GitHub both pointing to commit `077a95e` (`step-00: readiness check`), and that commit contains `step-00-readiness-check/NOTES.md`. That meets README line 300: `"You pass if your fork's page on GitHub shows your commit in its history and `step-00-done` under **Tags**."`
  - **Can't tell from the files:** whether you personally did C2's step 5 (`README.md`, line 333: `"Choose **Repository → View on GitHub**, and find your commit and your tag."`) and read the diff in **Changes** before committing (C2 step 1, line 329). Open `https://github.com/sheikhmohammad07/learn-ai-at-work` in your browser to see the commit and the `step-00-done` tag yourself.

- [ ] **5. "[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect): `NOTES.md` ends with three lines in your own words, recorded by Claude as you answered its questions: what you learned, what was hard and how I got past it, and what I will learn next on my own"** (`README.md`, line 456)
  - **Evidence found:** `## Reflection` (`NOTES.md`, line 18) ends the file and has all three answers with specific detail about Step 00:
    - Line 20: `"I learned that I always have to check what AI did. Before this bootcamp I just delegated the work to AI and mostly didn't check it."`
    - Line 22: `"The hard part was the habit, and I got past it by telling myself that I have to read, I have to complete this bootcamp, and I have to start verifying and make this a habit."`
    - Line 24: `"I'm thinking of preparing for the exam by reading the chapters listed in Step 00, such as the Markdown chapter. I also want to improve my English."`
  - **Evidence missing:** none for content. The only issue is the label punctuation flagged by code exception 3 above (comma after `hard`).

- [ ] **6. "`step-00-readiness-check/NOTES.md` is committed, tagged `step-00-done` and pushed to your fork"** (`README.md`, line 457)
  - **Evidence found:** true for the current file on disk — committed in `077a95e`, tagged `step-00-done`, and pushed (`origin/main` and `origin` tag `step-00-done` both point to `077a95e`).
  - **Lead (what changes once you edit `NOTES.md`):** as soon as you change `NOTES.md`, the pushed copy on GitHub is the older version until you commit and push again. Also, tag `step-00-done` already exists on GitHub pointing to `077a95e`. Pushing a new commit to `main` updates your branch; it does **not** move an existing tag. Step 00 calls this tag practice (`README.md`, line 331: `"This is practice: later you tag only the end of each milestone."`), so moving the tag is optional — decide whether you want `step-00-done` to stay where it is or point at your new commit.

- [ ] **Extra lead — other uncommitted changes in GitHub Desktop's Changes right now (outside Step 00).** `review-guide.md` asks to name changes outside the step's folder. `git status --short` currently shows:
  - `D .commandcode/taste/taste.md` (deleted from the working tree; this file was committed in `077a95e`)
  - `M .gitignore` (adds `"# Agents"`, `".kilo"` and `".commandcode"` at the end — did you make this edit, and do you want it in a Step 00 commit?)
  - `M LESSON-PROGRESS.md` (teacher bookmark, already updated to Step 01: `"Step: 01 — What AI Actually Is (work written; work-checker run done, fixes to decide)"`)
  - Untracked Step 01 files: `step-01-what-ai-actually-is/NOTES.md` and `step-01-what-ai-actually-is/work/` (your Step 01 work in progress — `LESSON-PROGRESS.md` line 8 says Step 01 still has fixes to decide before its own commit)
  - New untracked Step 00 check files from this run: `step-00-readiness-check/work/step-check.md`, `step-00-readiness-check/work/c001-open-total.md`, `step-00-readiness-check/work/selftest.md`, and this review `step-00-readiness-check/work/step-check-review.md`.
  - Check: README C2 step 1 (`line 329`) says `"Make sure it says what you told Claude, and nothing you didn't. No other file should be listed."` In GitHub Desktop's **Changes** tab, tick only the Step 00 files you want in this commit (and leave Step 01's files, `.gitignore` and `.commandcode` unticked unless you deliberately want to commit them separately).

## 3. Not checked

- What Claude originally answered in your Step 00 chats (checks 1 and 2, A7 capabilities answer — item 4 of C1 is professional-route only and was skipped per README line 325), because those chat transcripts are not in the repo.
- Whether you personally filtered `copperleaf/invoices.csv` in Excel/Google Sheets/Numbers or viewed the commit and tag on GitHub's web page.
- Whether A7's project instructions are currently saved in a Claude project (you are on the free route, where A7a/A9 apply instead).

## 4. Your decisions

Decide each one yourself, and make any `NOTES.md` edits in your own words (you can type them yourself, or tell me your exact words to write into the file — I won't write your answers for you):

- [ ] **Route line:** leave `"**Route:** Free"` as Step 00's C1 asked, or change/add plain `Route: Free` so `stepcheck` finds it? (`step-00-readiness-check/NOTES.md`, line 3)
- [ ] **Hours line:** leave it out (Step 00's C1 never asked for it), or add an `Hours:` line with the numbers you actually spent? (`step-00-readiness-check/NOTES.md`)
- [ ] **Reflection label:** leave your comma-less label, or change `**What was hard and how I got past it:**` to match the template's `- What was hard, and how I got past it:` (keeping your own answer text)? (`step-00-readiness-check/NOTES.md`, line 22)
- [ ] **Check 1 detail (optional):** add in your own words whether Claude's first answer was right or wrong, and write `copperleaf/invoices.csv` in full? (`step-00-readiness-check/NOTES.md`, line 7)
- [ ] **Step 00 review log:** decide whether to note that you read `work/step-check.md` and this review and what you chose (for example in `NOTES.md`), since `stepcheck` asks that each of its 3 exceptions be looked into and logged.
- [ ] **Commit selection in GitHub Desktop:** which of the currently changed/untracked files belong in this commit (only Step 00 files?), and whether to leave tag `step-00-done` as it is or re-point it after pushing. Do the commit and **Push origin** yourself in GitHub Desktop.
