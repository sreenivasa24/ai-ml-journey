Day 1: merge inner and left on orders/customers.
Left merge: predicted 5 rows, actual 4 rows. I applied the left-join rule to the right table as well.
Rule: a left join keeps every row from the left table and adds matches from the right. Right-only keys (customer 4) are dropped.