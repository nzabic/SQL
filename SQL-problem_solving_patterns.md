# SQL Problem-Solving Patterns

A reference guide for analytical SQL and technical interviews, using MySQL 8.0. The 60 patterns cover common interview techniques from basic aggregation to advanced event analytics.

## Aggregation and conditional logic

| Problem-solving pattern                        | Main SQL concepts                               |
|------------------------------------------------|-------------------------------------------------|
| 1\. Percentage of total                        | `SUM(SUM()) OVER()`, grouped aggregation        |
| 2\. Weighted averages                          | `SUM(value * weight) / SUM(weight)`, `NULLIF()` |
| 3\. Conditional counts and sums                | `CASE WHEN`, `COUNT()`, `SUM()`                 |
| 4\. Satisfying multiple conditions across rows | `GROUP BY`, `HAVING`, conditional aggregation   |
| 5\. Comparing against group averages           | `AVG() OVER()`, subqueries                      |
| 6\. Finding groups above a threshold           | `GROUP BY`, `HAVING`                            |
| 7\. Pivoting tables                            | Conditional aggregation, `CASE WHEN`            |
| 8\. Unpivoting tables                          | `UNION ALL`                                     |
| 9\. Multi-level aggregation                    | CTEs, nested aggregation, `WITH ROLLUP`         |
| 10\. Counting distinct combinations            | `COUNT(DISTINCT col1, col2)`, `SELECT DISTINCT` |

## Ranking and record selection

| Problem-solving pattern                       | Main SQL concepts                                       |
|-----------------------------------------------|---------------------------------------------------------|
| 11\. Top N per group                          | `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`                |
| 12\. Nth highest value                        | `DENSE_RANK()`, subqueries                              |
| 13\. Deduplication                            | `ROW_NUMBER()`, `PARTITION BY`                          |
| 14\. First and last event                     | `MIN()`, `MAX()`, `ROW_NUMBER()`                        |
| 15\. Selecting entire rows with group extrema | Ranking, aggregate-and-join                             |
| 16\. Comparing rankings across periods        | Multiple CTEs, ranking, joins                           |
| 17\. Selecting top percentage of records      | `PERCENT_RANK()`, `CUME_DIST()`, `NTILE()`              |
| 18\. Finding tied values or rankings          | `GROUP BY`, `HAVING`, `RANK()`                          |
| 19\. Selecting latest record as of a cutoff   | Inequality joins, `ROW_NUMBER()`, correlated subqueries |
| 20\. Selecting nearest matching record        | Date or numeric distance, `ROW_NUMBER()`                |

## Joins and set logic

| Problem-solving pattern                        | Main SQL concepts                                        |
|------------------------------------------------|----------------------------------------------------------|
| 21\. Finding missing records                   | `NOT EXISTS`, `LEFT JOIN` with `IS NULL`                 |
| 22\. Finding records present in both sets      | `EXISTS`, `INNER JOIN`, `INTERSECT` (8.0.31+)            |
| 23\. Finding records exclusive to either set   | Anti-joins, `UNION ALL`                                  |
| 24\. Finding all possible combinations         | `CROSS JOIN`                                             |
| 25\. Finding users who purchased every product | Relational division, `COUNT(DISTINCT ...)`, `NOT EXISTS` |
| 26\. Finding users who purchased A but not B   | Conditional aggregation, `EXISTS`, `NOT EXISTS`          |
| 27\. Finding pairs within the same group       | Self-joins, inequality on unique IDs                     |
| 28\. Avoiding row multiplication across joins  | Pre-aggregation, `EXISTS`, join cardinality              |
| 29\. Hierarchical relationships                | Recursive CTEs, self-joins                               |
| 30\. Matching records to numeric ranges        | Non-equi joins, range boundaries                         |

## Dates, time series and event sequences

| Problem-solving pattern                           | Main SQL concepts                                         |
|---------------------------------------------------|-----------------------------------------------------------|
| 31\. Cumulative totals                            | `SUM() OVER()`, `ORDER BY`, window frames                 |
| 32\. Rolling averages                             | `AVG() OVER()`, window frames                             |
| 33\. Month-over-month growth                      | `LAG()`, percentage change                                |
| 34\. Year-over-year comparisons                   | Date arithmetic, self-joins, `LAG()` on complete periods  |
| 35\. Consecutive dates and streaks                | Gaps and islands, `ROW_NUMBER()`, date arithmetic         |
| 36\. Detecting interruptions                      | `LAG()`, `DATEDIFF()`                                     |
| 37\. Sessionization                               | `LAG()`, `TIMESTAMPDIFF()`, cumulative `SUM()`            |
| 38\. Pairing consecutive events                   | `LEAD()`, `LAG()`, self-joins                             |
| 39\. Finding overlapping intervals                | Self-joins, interval boundary comparisons                 |
| 40\. Generating missing dates                     | Recursive CTEs, `DATE_ADD()`, `LEFT JOIN`                 |
| 41\. Grouping by week or month start              | `DATE_SUB()`, `WEEKDAY()`, `DATE_FORMAT()`                |
| 42\. Calculating elapsed time between event types | Conditional aggregation, event pairing, `TIMESTAMPDIFF()` |
| 43\. Merging overlapping intervals                | Running `MAX()`, gap flags, cumulative `SUM()`            |
| 44\. Finding peak concurrent activity             | Start/end event deltas, cumulative `SUM()`                |
| 45\. Calculating rolling distinct users           | Date-range joins, `COUNT(DISTINCT ...)`                   |

## Statistics and distributions

| Problem-solving pattern                            | Main SQL concepts                               |
|----------------------------------------------------|-------------------------------------------------|
| 46\. Median calculation                            | `ROW_NUMBER()`, `COUNT() OVER()`, `AVG()`       |
| 47\. Percentile calculation                        | Ranking, interpolation, `CUME_DIST()`           |
| 48\. Creating equal-width numeric buckets          | `FLOOR()`, `CASE WHEN`                          |
| 49\. Creating quantile-based groups                | `NTILE()`, ranking                              |
| 50\. Identifying statistical outliers              | `AVG()`, `STDDEV_POP()`, z-scores or IQR        |
| 51\. Calculating cumulative contribution (Pareto)  | Ordered cumulative `SUM()`, percentage of total |
| 52\. Calculating frequency distributions and modes | `GROUP BY`, `COUNT()`, ranking                  |

## Product and business analytics

| Problem-solving pattern           | Main SQL concepts                                         |
|-----------------------------------|-----------------------------------------------------------|
| 53\. Cohort retention analysis    | First event date, period offsets, distinct user counts    |
| 54\. Funnel conversion analysis   | Sequential event matching, conditional aggregation        |
| 55\. Churn and reactivation       | Period activity, anti-joins, `LAG()`                      |
| 56\. New vs returning customers   | First purchase date, conditional aggregation              |
| 57\. Market basket analysis       | Self-joins, distinct transaction counts                   |
| 58\. Customer segmentation (RFM)  | Date differences, aggregation, `NTILE()`                  |
| 59\. DAU, WAU, MAU and stickiness | Date grouping, distinct counts, ratios                    |
| 60\. A/B test metric comparison   | Grouped aggregation, conversion rates, user-level metrics |
