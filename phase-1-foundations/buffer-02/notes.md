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

**Commit:** [hash after git push]