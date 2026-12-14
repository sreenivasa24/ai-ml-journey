**day 1**
groupby in pandas splits the DataFrame into internal groups based on your categories. You only get a Series (or a DataFrame) after you select a column and apply an aggregation function (max, min, mean, count, etc.).

1 df.groupby('col') returns a grouped object, not a table. Nothing shows until you pick an aggregation, for example,
review.groupby('country').country.count()

2 df.groupby('col')['other'].mean() pulls out one column per group.

3 sort_values on a grouped result sorts, and ascending=False, generates a series or dataframe in descending order

if aggregated result is a series then, sort_values() 'by' is not reqd
if aggregated result is a dataframe then, sort_values() 'by' is reqd