# Step check review: step-01-what-ai-actually-is

Checked on 2026-12-30 with the work-checker skill (**fifth check**, after your small cleanups to `work/field-notes.md`; `model-choices.md` and `NOTES.md` unchanged from last round). The numbers in part 1 come from the code reports listed there (no AI in them, saved unedited). Parts after that are Claude's reading: check each quote yourself before you act on it. Nothing below is ticked for you, nothing is graded here, and I did not edit any of your work files.

**What I checked:** `step-01-what-ai-actually-is` (all 11 **Check it** items and all 9 **Submission checklist** items) against `work/field-notes.md`, `work/model-choices.md`, `NOTES.md`, `step-00-readiness-check/NOTES.md`, `copperleaf/policies/credit-and-collections-policy.md`, `copperleaf/invoices.csv` and `copperleaf/customers.csv`. Policy in force: version 4.0 (`credit-and-collections-policy.md`, line 5, effective 1 March 2026, line 9).

**How the files reached the code:** run directly in your folder from the repository root. I re-ran `inspect` for both work tables with `--save` first, then ran `stepcheck` last with `--save` (so `step-check.md` verifies the other reports' seals). No files were copied or retyped.

## 1. What the code found

| Report | Exceptions | What it shows |
| --- | --- | --- |
| [`work/step-check.md`](step-check.md) | 0 | All 3 files from *What you will make* present; `NOTES.md` route, hours, Check yourself and all 3 Reflection parts filled in; `field-notes.md` has 24 rows and 0 rows with no result; all **7** checker reports verified unedited (seals valid). |
| [`work/inspect-field-notes.md`](inspect-field-notes.md) (re-run this round) | 0 | 24 rows, **0 blanks** in every column (including `Where it came from` and `My verdict`). |
| [`work/inspect-model-choices.md`](inspect-model-choices.md) (re-run this round) | 0 | Table 1: 5 rows, 0 blanks. Table 2: **17 rows**, 0 blanks; `Time` has 3 distinct values (`not timed`, `not timed (faster)`, `not timed (slower)`). |
| [`work/selftest.md`](selftest.md) | 0 | 18 self-test rows passed (earlier saved run, seal still valid). |
| [`work/c001-total-check.md`](c001-total-check.md) | 0 | `invoices.csv` C001/Open: 5 rows, sum **10,211.79**. |
| [`work/c001-by-status-check.md`](c001-by-status-check.md) | 0 | C001 by status: **Open = 5 rows (10,211.79)**, **Paid = 2 rows (8,404.89)**. |
| [`work/c001-credit-limit-check.md`](c001-credit-limit-check.md) | 0 | C001 `credit_limit` = **25,000.00**. |

Other code-run checks (no mental arithmetic):
- Policy search: `interest` = **0 matches**; `hold starts at day 61` = **not found** (row 15 correctly flags it as the model's own reading, not a policy line). 4.1/4.2/4.3/4.4/5.1 quoted lines match policy substance (bold markers stripped in the log is a minor formatting difference only).
- Tokenizer word counts: **14** and **9** (matches row 1). Token counts 19/21 external (**can't tell from the files**).
- Check yourself (code-computed): 6/8 = 75.0%, Case 1 3/4 = 75.0%, Case 2 2/4 = 50.0% (under 70%), Case 3 2/4 = 50.0% (under 70%), total 38/45 = 84.4%. "Not shown on the page" for D1/D4/D5/D6 is honest.

## Claude's review: leads to check yourself

### What changed this round (credited)

- Row 21 (`field-notes.md`, line 25) no longer ends with the leftover "run Retry later if desired" — it now ends cleanly on the honest new-chat label.
- Row 18 (`field-notes.md`, line 22) now reads clearly: "a correct refusal without the file (a refusal is not a failure); I did not see a failure. Honest gap, not a failure."

### Check it

- [ ] **Every row has your verdict.** **Evidence found:** 24 rows, 0 blanks in source/verdict (`inspect-field-notes.md`). Verdicts are in your own words (e.g. row 23 line 27 names the before/after difference; row 24 line 28 "Verdict matches the reply exactly"). Minor: column header is `My verdict` rather than `Right? and how I know` (`README.md` line 263) — content is clear.

- [ ] **Tokens vs words (➕ 1a).** **Evidence found:** row 1 (line 5) gives both counts (14/19, 9/21) and why they differ ("Harbourline", "INV-4238", "2,245.74" split). Word counts match code. **Can't tell from the files:** token counts 19/21 (external tokenizer page).

- [ ] **Same question, different words.** **Evidence found:** row 2 (line 6) A=14 days, B=7 days, what changed/stayed, no-policy question got "I don't have enough information" (no number). Row 21 (line 25) logs a third version (7 days), labels it honestly as a NEW-CHAT test (not Retry), and states what changed/stayed. Instruction 2's literal Retry wasn't run — you labelled that honestly; your choice.

- [ ] **The quote was found, and it's the right one.** **Evidence found:** row 3 (line 7) gives exact Ctrl+F fragments `"60 days overdue"` / `"10 percent over"` (confirmed in policy lines 49–50), states both 4.1 conditions, confirms v4.0 in force vs Appendix A 90-day old rule (policy line 142), and notes the full sentence wasn't an exact file match. Row 4 (line 8) shows push-back held to the 60-day line and named Appendix A.

- [ ] **The same chat remembers, a new chat forgets, and you can say why.** **Evidence found:** row 4 (line 8) "app resends the conversation history; the model is stateless between requests." Row 5 (line 9) "forgot, empty context window (the model is stateless between chats)" and names exactly what was pasted back (60-day rule v4.0 section 4.1 + 1 Aug / 2 Nov 2026 dates); 93 days > 60.

- [ ] **Checked against Step 00.** **Evidence found:** row 6 (line 10) "Both right - both match your Step 00 total" (5 Open, 10,211.79; matches `step-00-readiness-check/NOTES.md` line 10 and `c001-total-check.md`). Row 7 (line 11) names who did what (model generated Python; app ran it; model read result back).

- [ ] **Training vs web.** **Evidence found:** row 8 (line 12) gives both sources — without search: training/not continuously updated, no exact cutoff; with search: SBP 14 Dec 2026 quote, 12.00%, last changed 26 Oct 2026 effective 27 Oct. **Can't tell from the files:** that you personally opened the SBP page.

- [ ] **Four spectrums.** **Evidence found:** rows 17–20 (lines 21–24) cover all four properties, each naming what pushed the limit out and honestly stating ends not seen ("Honest gap, not a failure"). Row 20 points to rows 4 and 6.

- [ ] **The cheaper setting was tested, not guessed.** **Evidence found:** Job A cheap/strong split (rows 13–14 / grid 13–14), both match Step 00 total (code-confirmed). Job B three runs split (rows 15–17 / grid 15–17) with real quoted answers, model/effort named, sections quoted (4.1–4.4, 5.1, 11, 3.5). "Hold starts at day 61" is flagged as model's own reading (not in policy — code confirmed) — good honesty. Times marked "not timed" with relative speed (honest). Grid note says "filled from what each run actually found, not blanket \"right\"". Minor: Job B quotes drop markdown bold markers (meaning unchanged).

- [ ] **Your answer to Rosa is grounded.** **Evidence found:** `NOTES.md` line 8 explains 90 days as a guess with no policy in window that happened to match Appendix A (v3.2, policy line 142), gives the fix, and cites the real before/after test result.

- [ ] **The rule works.** **Evidence found:** rule line in `NOTES.md` line 32 has all three parts. Row 23 (line 27) before/after with policy attached in both chats, rule line only after, question asked plainly — after quoted exact 4.1 lines and named sections 4.2/4.3. Row 24 (line 28) interest question with policy+rule line attached — says policy silent on interest, names sections 2.1/2.4/5.1, quotes exact lines, stops. **Can't tell from the files:** the app's project-instructions settings screen (only you can see it).

### Submission checklist

- [ ] **`work/field-notes.md`, with every answer and your verdict on each, and its four Spectrum rows (and ChatGPT's answers, if you did the optional part).** **Evidence found:** 24 rows, 0 blanks, four Spectrum rows (17–20). Both ChatGPT and Claude runs are logged and labelled.
- [ ] **`work/model-choices.md`, dated, with its Tested section and grid.** **Evidence found:** dated 29 Dec 2026, 5 picks with reasons, Tested grid (17 rows) split per run, closing answers in your words.
- [ ] **Checked: every answer marked right or wrong with how you know: the quotes you found in the policy, C001 against your Step 00 total, and the rate against the central bank's own website.** **Evidence found:** C001 10,211.79 confirmed by code + Step 00; policy fragments/quotes checked (row 3 honest about fragments); SBP quote recorded. **Can't tell from the files:** you opened the SBP page.
- [ ] **Your project instructions have the new line: name the section, quote the exact line, and say so when the files don't cover it.** **Evidence found:** `NOTES.md` line 32 + before/after test (row 23). **Can't tell from the files:** app settings screen.
- [ ] **`NOTES.md`: your answer to Rosa, and how the two apps compared (if you did the optional ChatGPT part).** **Evidence found:** Rosa answer grounded (line 8). Optional side-by-side comparison sentence is only owed if you did the optional repeat (`README.md` line 257); if you didn't, no action needed.
- [ ] **`NOTES.md`: your route and your hours in class, at home and in total.** **Evidence found:** line 3 `Route: Full route`, line 4 hours in class 0 · at home 3 · total 3.
- [ ] **Check yourself: ... score in each exam domain, with the book sections you will re-read for any domain under 70 percent.** **Evidence found:** scores recorded (25/25, 6/8, 7/12, 38/45; cases 3/4, 2/4, 2/4). Re-read sections named for D1/D4/D5/D6; D2/D3 None. Case 2 & 3 are 50.0% (under 70%) — re-read sections given. "Not shown on the page" kept honestly for D1/D4/D5/D6 (do not invent scores).
- [ ] **Reflection: `NOTES.md` ends with your three answers, in your own words.** **Evidence found:** lines 38–40, specific to step 1 (prediction/90-days guess, context window, tool for sums; time/verifying; read README chapters for exam).
- [ ] **Committed and pushed.** **Not done yet (I won't do it for you).** `git status` shows Step 01 work/checker files modified/untracked, `LESSON-PROGRESS.md` modified, and `step-00-readiness-check/work/` untracked.

### Nothing extra (outside this step's folder)

- **`step-00-readiness-check/work/`** untracked — keep out of the Step 01 commit (or commit separately for Step 00). Keep it item says "Only files in this step's folder should have changed."
- **`LESSON-PROGRESS.md`** modified — teacher bookmark, not graded evidence; include only if you want it.
- I did **not** edit `field-notes.md`, `model-choices.md`, or `NOTES.md`, and I did not commit/push anything.

## Not checked

- Your actual Claude/ChatGPT chat histories (I can only read what you logged).
- SBP page on sbp.org.pk (outside repo).
- Your app's project-instructions settings screen (outside repo).
- Token counts 19/21 on the OpenAI tokenizer page (external).

## Your decisions

- [ ] **Quick sanity-check (optional):** confirm the Job B quotes (rows 14–16) and row 23/24 replies match your real chats.
- [ ] **Optional repeat only:** if you did the optional second-app side-by-side repeat, add the one comparison sentence (`README.md` line 257). If not, nothing owed.
- [ ] **Commit and push in GitHub Desktop yourself.** Read **Changes**, stage only `step-01-what-ai-actually-is/` files for this Step 01 commit (leave `step-00-readiness-check/work/` out; `LESSON-PROGRESS.md` optional). Commit message `step-01: where answers come from`, then **Push origin**. No Step 01 tag (milestone-1-done comes at Step 09).
