# Window function calls
A window function, also known as an analytic function, computes values over a group of rows and returns a single result for each row. This is different from an aggregate function, which returns a single result for a group of rows.

A window function includes an OVER clause, which defines a window of rows around the row being evaluated. For each row, the window function result is computed using the selected window of rows as input, possibly doing aggregation.

With window functions you can compute moving averages, rank items, calculate cumulative sums, and perform other analyses.

## Syntax of the OVER Clause
```
window_function_name ( [ argument_list ] ) OVER ( [ PARTITION BY partition_expression [, ...] ] [ ORDER BY order_expression [ { ASC | DESC } ] [, ...] ] [ { ROWS | RANGE } frame_clause ] )
```
### Types of Frame Clauses:
* `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`: Includes all rows from the start of the partition up to the current row. Common for cumulative sums.
* `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`: Includes the current row and the two preceding rows. Common for rolling averages.
* `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING`: Includes the current row, one preceding row, and one following row.
* `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`: Includes all rows in the partition (default if ORDER BY is present but no frame is specified for certain functions).