## Buffer 2, Mon 28 Dec 2026 (Phase 1, buffer week, not numbered)

**Hours:** 2 of 2 planned

**Done**
- Environment check: conda deactivate, source .venv/bin/activate, which python
- Created A (2x3) and B (3x2) in `matrix-products.ipynb`
- Predicted shapes and values of A @ B and B @ A before running, with unit and reason
- Ran both products and compared with predictions in NumPy: both matched

**Predictions**
- Made: 4 (shapes and values for A @ B and B @ A)
- Missed: 0
- Units: shapes as (rows, columns); values as plain numbers

**Reasons used**
- Inner dimensions must match; outer dimensions give the result shape
- A @ B is (2, 2), B @ A is (3, 3)

**Gap to watch**
- Reasons were correct, but I gave the shape rule, not the row-by-column arithmetic. Next time, write one entry's calculation (e.g. row 1 · column 1 = 1·1 + 2·0 + 3·2 = 7) before running.

**Next (Tue 29 Dec)**
- Sketch both products on paper: where the basis vectors land
- Watch 3Blue1Brown Essence of Linear Algebra Ch. 4 and Ch. 8
- Write "My gap" for anything I can't explain yet

**Commit:** [hash after git push] : da51874

## Buffer 2, Tue 29 Dec 2026 (Phase 1, buffer week, not numbered)

## Buffer 2, Tue 29 Dec 2026 (Phase 1, buffer week, not numbered)

**Hours:** 2 of 2 planned

**Done**
- Sketched B's columns on the unit square: Be1 = (1, 0, 2), Be2 = (0, 1, 1) (3D output, labeled)
- Watched 3Blue1Brown Ch. 4 (matrix multiplication as composition): A @ B means apply B first, then A. Prediction confirmed.
- Watched Ch. 8 (nonsquare matrices): an m x n matrix takes n-dimensional input and gives m-dimensional output
- Wrote the key takeaways from Ch. 4: rightmost matrix acts first; M·N ≠ N·M; matrix multiplication is associative
- Worked out R and S composition: applying R then S = S @ R; applying S then R = R @ S
- Predicted and checked R @ S and S @ R in NumPy (predictions written before running). Both matched.
- Predicted M @ e1 and M @ e2 for M = [[1, 2], [3, 4]]: (1, 3) and (2, 4)

**Predictions**
- Made: 3 (include: R @ S and S @ R pair, M @ e1 and M @ e2 pair, B's column results)
- Missed: 0
- Units: shapes as (rows, columns); values as plain numbers

**Reasons used**
- e1 picks out column 1, e2 picks out column 2, so M @ e1 = column 1 and M @ e2 = column 2
- For R and S, different inputs land in different places, so the two composed matrices differ

**Carried over**
- none

**Next (Wed 30 Dec)**
- 2x2 rotation and shear composition: predict, then check in NumPy
- Ch. 4 composition on the R and S example (if not clear)

**Commit:** 6600f6b

## Buffer 2, Wed 30 Dec 2026 (Phase 1, buffer week, not numbered)

**Hours:** 2 of 2 planned

**Done**
- Predicted the 180° rotation composition R' @ S' and S' @ R' before running; NumPy showed both equal [[-1, 0], [-1, -1]]
- Predicted R @ S (90° rotation, then shear) and S @ R with the wrong rotation matrix first, then corrected; checked in NumPy
- Sketched the unit square under C = R @ S: Cî = (-1, -1), Cĵ = (0, -1)
- Drew the combined grid and marked the corners in standard coordinates: (0,0), (-1,-1), (-1,-2), (0,-1)
- Ch. 4 review: matches my sketch
- Checked C = -S' with NumPy: [Equal: True]

**Results**
- det C = (-1)(-1) - 0·(-1) = 1: area preserved, orientation preserved
- Not a rotation (columns (-1,-1) and (0,-1) are not perpendicular), not a reflection (det > 0), not a pure shear (no line of fixed points)
- C = -S', so it is a vertical shear followed by a 180° rotation. -I commutes with every matrix, so order does not change the result

**Predictions**
- Made: 2
- Missed: 2
- Missed item: first R @ S prediction used the wrong rotation matrix (reflection [[-1, 0], [0, 1]] instead of the 90° R or 180° R'). Reason: did not check the matrix against the label before multiplying.
- Units: shapes as (rows, columns); values as plain numbers

**Reasons used**
- Columns of a matrix are the images of the basis vectors
- Order matters in general (M·N ≠ N·M), but -I commutes with every matrix, so the 180° pair is an exception

**Carried over**
- None

**Next (Thu 31 Dec, Day 4)**
- Kaggle Python lesson 6, "Strings and Dictionaries"
- Record lesson 7, "Working with External Libraries", as done, skipped or dropped

**Commit:** fc6dabd

## Buffer 2, Thu 31 Dec 2026 (Phase 1, buffer week, not numbered, Day 4)

**Hours:** 2 of 2 planned

**Done**
- Kaggle Python lesson 6, "Strings and Dictionaries": completed and understood
- Lesson 6 exercise worked in own notebook, not the Kaggle editor [confirm: done or partly done]
- Lesson 7, "Working with External Libraries": read; exercises deferred. Exercise that stopped me: [exercise number and reason, e.g. "exercise 2, finding the right function in module docs"]. Revisit in a later buffer week or at Phase 2 start.

**Batch**
- Issue 384 (dated 18 Dec 2026) was read and noted on Sat 19 Dec 2026, before Buffer 2. Not repeated today.
- Note: this read date is in Week 3's window, and the tracker's Batch line currently shows 383 as the last issue. Record 384 with its read date, and keep the order in the tracker's Batch log accurate.

**Predictions**
- Made: 5
- Missed: 0
- Units: type : int

**Reasons used**
- len function of string

**Gaps**
- Lesson 7 exercises not done (deferred, see above)

**Carried over**
- Lesson 7 exercises (deferred to a later buffer week or Phase 2 start)

**Next (Fri 1 Jan, Day 5)**
- Pandas right and outer joins on the wine lookup, with predictions first (pandas user guide, "Merge, join, concatenate and compare")
- Check that Day 4's commit is pushed before starting

**Commit:** 8baa659

**Batch**
- Week 2: issue 383 (11 Dec 2026), one topic, sources noted
- Week 3: issue 384 (18 Dec 2026), full issue noted; read 19 Dec
- Week 4: second topic from issue 383, since the 25 Dec issue was not released in Week 4
- Buffer 2: no new issue read yet. Check The Batch for any issue dated after 18 Dec. If one is published, read it, confirm its date on the page, and write one verified note. If none is out, carry the Batch item to Week 5.

## Buffer 2, Fri 1 Jan 2027 (Phase 1, buffer week, not numbered, Day 5)

**Hours:** 2 of 2 planned

**Done**
- Step 1: right and outer joins on a toy example (left and right tables with keys K0 to K4)
- Step 2: rebuilt the taster lookup from the wine data, using the 15 most active handles (`value_counts().head(15)`). This is a new lookup, not the Week 4 one.
- Step 3: right join and outer join on the wine data
- Step 4: restarted kernel, ran from the top, reconciled counts

**Right and outer join rules (corrected today)**
- Right join keeps every key from the right table. Unmatched right keys get NaN in the left columns.
- Outer join keeps the union of keys from both tables. Each matching pair gives one row; unmatched keys from either side get NaN in the other side's columns.
- A key that is repeated in both tables gives one row per matching pair. Duplicates appear only when keys repeat.

**Results**
- Toy right join: 3 rows (K1, K2, K4); K4 has A = NaN
- Toy outer join: 5 rows (K0, K1, K2, K3, K4); K0 and K3 have C = NaN, K4 has A = NaN
- Wine data: 129,971 reviews, 98,758 with a handle, 31,213 without
- Rebuilt lookup: 15 handles, covering all handles in the data
- Right join on wine data: 98,758 rows (matches the handled reviews, no NaN handles)
- Outer join on wine data: 129,971 rows, equal to the full dataset, no duplicates or drops (`len(wine_outer) == len(wines)` printed True)

**Predictions**
- Step 1: made 2, missed 2. Misses: right-join row count and contents (predicted 4, real 3, and I had treated it as an inner join); outer-join row count and contents (predicted 7, real 5, with rows not merged on key).
- Step 2: made 1, missed 0
- Step 3: made 1, missed 0
- Step 4: made 3, missed 0
- Friday total: made 7, missed 2
- Units: rows for counts; NaN for missing values

**Reasons used**
- A right join keeps every key from the right table; a left join keeps every key from the left
- An outer join keeps the union of keys
- Reviews with no handle (31,213) stay in the outer join with NaN lookup columns, because they have nothing to match

**Gaps**
- Week 4 lookup gave 94,800 matched reviews; the rebuilt lookup gives 98,758. Difference: 3,958 reviews. Cause not yet found. Open item, carried to Sunday's reconciliation.
- Check against the Week 4 lookup: list its handles and compare with the 15 handles in the data. A missing handle would account for the difference.

**Carried over**
- Discrepancy cause (3,958 reviews), to Sunday's reconciliation or Saturday
- Lesson 7 exercises (deferred, from Thursday)
- Buffer 2 Batch reading: only if a new issue dated after 18 Dec is published; otherwise carry to Week 5

**Next (Sat 2 Jan, Day 6)**
- 1 hr: Batch, new issue only if available
- 1.5 hr: finish carried items (discrepancy, lesson 7 if time)
- 30 min: Rudolph card value 138,929, time-boxed; if cause not found, mark parked

**Commit:** 