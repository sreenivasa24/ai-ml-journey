Day 1: merge inner and left on orders/customers.
Left merge: predicted 5 rows, actual 4 rows. I applied the left-join rule to the right table as well.
Rule: a left join keeps every row from the left table and adds matches from the right. Right-only keys (customer 4) are dropped.

Day 2: taster lookup left merge on wine reviews (top 10 handles by review count). Predicted 129971 rows, got 129971; the left join kept every wine row, and the top-10 lookup has unique handles, so nothing was duplicated.
Matched 94800 reviews = sum of top-10 counts. A first run gave 85268 (missing @paulgwine's 9532) due to a missing strip() parenthesis and stale state; a kernel restart and rerun fixed it. Unmatched 35171 = 31213 no handle + 3958 other handles.
Rule: the left join's row count is set by the left table. Check the matched count against the lookup's sum before trusting a merge.