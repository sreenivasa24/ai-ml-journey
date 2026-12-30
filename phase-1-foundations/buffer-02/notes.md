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

**Commit:** 