# SQL joins

| Join | Returns |
|---|---|
| INNER JOIN | Only rows that match in both tables |
| LEFT JOIN | Every row from the left table, with NULLs where the right table has no match |
| RIGHT JOIN | Every row from the right table, with NULLs where the left table has no match |
| FULL OUTER JOIN | Every row from both tables |
| CROSS JOIN | Every combination of rows (no ON clause) |

Tip: to find rows in A with no match in B, use a LEFT JOIN and filter on WHERE b.id IS NULL.
