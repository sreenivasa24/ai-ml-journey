# 02_Progress_Tracker

Updated Sun 27 Dec 2026 (end of Week 4). 
Buffer weeks: 6-8 planned. Used: 2 (Week 1 overrun; Buffer 2, 28 Dec - 3 Jan). Remaining: 4-6. 
Buffer 2 starts Mon 28 Dec 2026. Week 5 starts Mon 4 Jan 2027. Later weeks run Mon-Sun.

## Weekly tracker
| Week | Dates | Phase | Planned hrs | Actual hrs | Done | Carried over | Notes | Predictions made/missed |
|---|---|---|---|---|---|---|---|
| 1 | 26 Nov - 4 Dec 2026 | 1 Foundations | 10 | ~10 (est.) | GitHub + 2FA + SSH; profile README; ai-ml-journey repo with README; venv on Python 3.14.0 (NumPy, pandas, Matplotlib, JupyterLab); first notebook; Git branch and PR practice; Kaggle Python lessons 1-3; Karpathy "Software 2.0" and one Batch issue; 3Blue1Brown linear algebra ch. 1-3 with a NumPy notebook; Windows 10 PC check (ESU enrolled) | Kaggle Python lessons 4-7 (optional); LinkedIn update (moved to start of Phase 2) | Ran 5 days over, so 1 buffer week used. | not counted |
| 2 | 7-13 Dec 2026 | 1 Foundations | 16 | ~16 (est.) | Git cycle and environment checks daily; matrix x vector and matrix multiplication with NumPy checks and sketches; Kaggle Python lessons 1-4 with exercises; Kaggle pandas lessons 1 and 2 with exercises; Titanic CSV EDA; The Batch reading with one verified note | Kaggle pandas lesson 4 (closed in Week 3) | Finished within dates, no buffer used. | not counted |
| 3 | 14-20 Dec 2026 | 1 Foundations | 16 | ~16 (est.) | Kaggle pandas lessons 3, 4, 5 and 6 with exercises; Kaggle Python lesson 5; 2x3 matrix check (A @ v = [7 16], with v @ A and A.T @ v invalid by the inner-dimension rule); second dataset Rudolph programs (CC0, 1,000 rows) with length, dtype and bucket analysis; Wine Magazine reviews groupby on taster handles with strip check; digit test and non-digit chars per instruction; The Batch reading with one verified note; Week 3 summary cell with clean-run check | Pandas merge/join not started (moved to Week 4). Matrix composition with 3x2 and 2x2 still open (Week 4) | Finished within dates, no buffer used. Extra work: day4.ipynb (Python exercises, Day 4). Kaggle outage on Day 4 handled offline. Latest commit 0466060. | not counted |
| 4 | 21-27 Dec 2026 | 1 Foundations | 16 | 10 hours | Day 1: merge inner and left, left-join miss recorded. Day 2: taster lookup left merge, matched 94800 reconciled. Day 6: Batch note (issue 383, dated 11 Dec) and Titanic class lookup, 891 rows, 0 unmatched. Day 7: clean run, all 7 key checks match; Titanic EDA (891 x 11, index_col=0). | Missed Wed-Fri 23-25 Dec (busy schedule), moved to Buffer 2 (28 Dec - 3 Jan): 2x3/3x2 products, 2x2 composition, Kaggle Python lesson 6. Rudolph card value 138,929 still open. | Latest commit 15c3996 | not counted |

## Buffer log
| Week | Buffer used | Reason |
|---|---|---|
| 1 | 1 week | Setup took longer than planned and sessions slipped by days |
| Buffer 2 (28 Dec - 3 Jan) | 1 week | Week 4 Wed-Fri (23-25 Dec) missed, busy schedule. Carries matrix products, 2x2 composition, Kaggle lesson 6, right and outer joins |

Current phase starts (see 01_Roadmap): Phase 2 1 Feb 2027, Phase 3 26 Apr 2027, Phase 4 2 Aug 2027, Phase 5 8 Nov 2027, Phase 6 31 Jan 2028, Phase 7 24 Apr 2028.

## Buffer 2 plan (Mon 28 Dec to Sun 3 Jan 2027, Phase 1, 16 hrs)
| Day | Hrs | Task | Resource |
|---|---|---|---|
| Mon 28 | 2 | Environment check. Write the predicted shapes of A @ B and B @ A for A (2x3) and B (3x2), with unit and reason, before running anything. | Own notebook |
| Tue 29 | 2 | Sketch both products on paper. Check in NumPy. Write "My gap" for any miss. | 3Blue1Brown, Essence of Linear Algebra: Ch. 4 (composition) and Ch. 8 (non-square matrices); confirm the titles on the page |
| Wed 30 | 2 | 2x2 rotation and shear. Predict the combined matrix and its effect on the unit square. Check in NumPy. | week-02/composition-sketch.png |
| Thu 31 | 2 | Kaggle Python lesson 6, 'Strings and Dictionaries'. Lesson 7, 'Working with External Libraries', record as done, skipped or dropped. | https://www.kaggle.com/learn/python |
| Fri 1 Jan | 2 | Pandas right and outer joins on the wine lookup, with prediction. Only if the holiday leaves time; otherwise skip it (right and outer joins are also in syllabus Week 5). | pandas user guide, 'Merge, join, concatenate and compare' |
| Sat 2 | 3 | 1 hr Batch reading (one verified note, source link, issue date). 1.5 hrs: finish any carried item. 30 min: Rudolph card value 138,929 (time-boxed; if the cause isn't found, mark it parked). | The Batch (deeplearning.ai) |
| Sun 3 | 3 | 2.5 hrs: clean-run check of the notebook and close-out. 30 min portfolio task: confirm the day4.ipynb folder path, pin ai-ml-journey, add a week index to the repo README. Publish the Week 4 post if time allows. | Own notebooks |

## Latest handoff (paste into the Buffer 2 chat)
Week 4 is closed (21-27 Dec 2026, Phase 1, 10 of 16 hrs; Wed-Fri 23-25 Dec missed and moved to Buffer 2). Buffer 2 runs Mon 28 Dec to Sun 3 Jan 2027 and is not a numbered week; Week 5 starts Mon 4 Jan. Buffer used: 2, remaining 4-6. Phase 2 starts Mon 1 Feb 2027. Machine: MacBook (macOS), ~/code/ai-ml-journey, venv on Python 3.14.0 (conda deactivate, source .venv/bin/activate, which python). GitHub sreenivasa24, repo ai-ml-journey, latest commit 15c3996. Ratings: Python 3, Git 3, linear algebra 2, NumPy 3, pandas 3, AI news 3. Buffer 2 order: (1) 2x3 A and 3x2 B products with predicted shape, unit and reason written before running, sketch, NumPy check; (2) 2x2 rotation and shear composition; (3) Kaggle Python lesson 6; then pandas right and outer joins on the wine lookup. Open weak spots: matrix products and composition; right and outer joins; predictions without unit and reason (improving); plans built without checking the source list. Week 4 results to reproduce: Rudolph sum 124,434 (1,000 rows, 0 duplicates), card value 138,929 open; wine 98,758 with handle, top @vossroger 25,514, matched 94,800; Titanic 891 rows, class lookup 0 unmatched; Titanic EDA index_col=0, 891 x 11. Batch reading: issue 383 (11 Dec 2026) is done and issue 384 (dated 18 Dec 2026) is done, the next new issue is the first one dated after 18 Dec; confirm on the page before noting it. Datasets stay in data/ (git-ignored). Project-file fixes committed 3801d7a (Buffer 2 start).
