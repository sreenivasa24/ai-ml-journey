Day 1: merge inner and left on orders/customers.
Left merge: predicted 5 rows, actual 4 rows. I applied the left-join rule to the right table as well.
Rule: a left join keeps every row from the left table and adds matches from the right. Right-only keys (customer 4) are dropped.

Day 2: taster lookup left merge on wine reviews (top 10 handles by review count). Predicted 129971 rows, got 129971; the left join kept every wine row, and the top-10 lookup has unique handles, so nothing was duplicated.
Matched 94800 reviews = sum of top-10 counts. A first run gave 85268 (missing @paulgwine's 9532) due to a missing strip() parenthesis and stale state; a kernel restart and rerun fixed it. Unmatched 35171 = 31213 no handle + 3958 other handles.
Rule: the left join's row count is set by the left table. Check the matched count against the lookup's sum before trusting a merge.

Day 3-5 missed

Day 6: Batch reading
## Batch note: AI helping find weaknesses in cryptography
Source: The Batch, issue 383 (dated 11 Dec 2026), https://www.deeplearning.ai/the-batch/issue-383
Batch issue: 11 Dec 2026

- OpenAI and Anthropic joint statement (5 Dec 2026): while testing unreleased models, their researchers found weaknesses in some cryptography that protects the internet. The weaknesses are in the underlying mathematics and have existed all along. They do not affect NIST's post-quantum standards and are not an immediate threat. Access to the findings is restricted.
- NSA advisory (2 Dec 2026), as reported by The Batch: calls for faster migration to post-quantum cryptography.
- My view (not from the sources): AI is starting to contribute to uncovering weaknesses in mathematics that secures digital systems.


Rudolph n_instructions: sum 124434 reproduced (1000 rows, 0 duplicates, mean 124.434).
Card value 138929 not reproduced. Cause not found. Source of card figure to check in Week 5.

day 7: Clean run (27 Dec): all 7 key checks match: Rudolph sum 124434 (1000 rows), wine with handle 98758, top @vossroger 25514, matched 94800, Titanic 891 rows and 0 unmatched. Rudolph card value 138929 still open.