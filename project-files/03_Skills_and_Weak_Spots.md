# 03_Skills_and_Weak_Spots

Updated Sun 27 Dec 2026 (end of Week 4).

## Ratings (1-5)
1 = heard of it, 2 = can follow a tutorial, 3 = can do small tasks alone, 4 = can build and explain it, 5 = can teach it and debug others' work.

| Skill | Self-rating | Agreed rating | Evidence and notes |
|---|---|---|---|
| Python | 3 | 3 | Kaggle lessons 1 to 5 with exercises; list comprehensions, loops and ast.literal_eval used in analysis; day4.ipynb exercises. Lesson 6 still open (buffer week) |
| Git/GitHub | 2 | 3 | Full add, commit, push cycle daily; commit subjects correct; stray Week 3 notebook diff restored with git checkout before committing |
| Linear algebra | 3 | 2 | 2x3 A @ v = [7 16] correct by hand; dimension rule applied to v @ A and A.T @ v. 3x2 and 2x2 composition not practised yet (missed Days 3-4, moved to buffer week) |
| NumPy | 3 | 3 | Predictions checked in notebooks; clean run reproduced all Week 3 and Week 4 key numbers (Rudolph sum 124,434, wine matched 94,800, Titanic 891 rows) |
| pandas | 2 | 3 | Lessons 3 to 6 done. Inner and left merges predicted and checked on a toy example; left-join miss recorded. Taster lookup and Titanic class lookup merges reconciled. Right and outer joins not yet practised |
| Reading AI news | 3 | 3 | Batch notes verified against source. Issue 383 checked on the page and dated 11 Dec 2026 (not 18 Dec as first written); claims narrowed to match the sources |

## Weak spots
| # | Weak spot | Fix | Status |
|---|---|---|---|
| 1 | Matrix times vector and composition: row versus column use | Sketch where basis vectors land, then check in NumPy. Buffer 2: 2x3 and 3x2 products first, then 2x2 rotation and shear | Partly closed. 2x3 check passed; products and composition open |
| 2 | Git: add vs commit vs push | Run the full cycle on every task; read git status before and after | Closed for daily use |
| 3 | Environments: conda (base) vs project .venv | conda deactivate, source .venv/bin/activate, which python | Closed |
| 4 | pandas: merge and join not practised | Inner and left done (Day 1 and Day 2). Next: right and outer joins on the wine lookup, with prediction | Partly closed. Right and outer open |
| 5 | News notes: unverified details written down | Check the issue date and every claim against the source before noting it | Closed for Batch notes. Date check added after issue 383 was misdated |
| 6 | Predictions without a unit or a reason | Before each prediction, write the unit and a one-line reason. Days 2 and 6 had both; Day 1 needed a fix | Improving. Keep checking each new prediction cell |
| 7 | Plans built without checking the source list (lesson 3 and 4 names mixed up in Day 2) | Read the course page or source list before writing a plan | Open. Mitigated since 27 Dec by the 'check each resource page title' instruction. Close after 2 weeks of verified plans. |
| 8 | Predicting from the wrong table: left join kept the right table's unmatched key (customer 4) | Ask: "Does this key come from the left table? For a left join, that's all that matters." | Closed for left join (Day 1). Confirm with right and outer joins |
| 9 | Stale kernel state: a cell that was not rerun gave a wrong count (85,268 vs 94,800) | Restart the kernel and run from the top before trusting any count. Reconcile matched counts with the sum of the lookup counts | Closed. Caught on Day 2 |
| 10 | Dataset column that is not in the CSV (n_instructions was created in a Week 3 cell, so the Day 6 check failed) | Record which cell creates each derived column. Run from the top after a restart | Closed for Rudolph (column created in a Week 3 cell). |
| 11 | Missed three days in a row (23-25 Dec) | Never-miss-twice rule: after a missed day, a 30-minute minimum next day | New. Check on Fri 1 Jan.

Open item: Rudolph card value 138,929, cause not found. 30 min time-box on Sat 2 Jan; if unresolved, mark parked.

## Strengths so far
- Reads documentation and takes handwritten notes
- Predicts results before running code, and checks the prediction against the output
- Finishes exercises, not only tutorials
- Reproduces results from a clean kernel restart and checks key numbers
- Keeps notebook outputs as evidence of the work
- Writes a source and licence for every dataset
- Reconciles counts against a known total (matched = sum of lookup counts; unmatched = no-handle + other handles)
- Corrects a note when a source disagrees, and records the correction

## Working habits
- Handwritten notes, plus a typed 3-line summary in notes.md
- Predict first, then run; write the unit and reason with each prediction
- Every task ends with add (by name), commit, push. Check git status and git diff --stat first; commit only the files for that day's week
- Run which python before setup
- Keep notebook outputs; they are the evidence of the work
- One Batch issue per week, one verified note, source linked. Confirm the issue date on the page
- Datasets stay in data/ (git-ignored); only notebooks and notes go to Git
- Restart the kernel and run from the top before recording any count
- Count predictions made and missed each week and log them in 02.

## Carry into Buffer 2 (28 Dec - 3 Jan)
2x3 A and 3x2 B products with predicted shapes, unit and reason; 2x2 rotation and shear composition checked in NumPy; Kaggle Python lesson 6; right and outer joins on the wine lookup with a prediction; the Batch reading with one verified note and issue date; Rudolph card value 138,929 (open, source to check when convenient). Kaggle Python lesson 7: record as done, skipped or dropped.