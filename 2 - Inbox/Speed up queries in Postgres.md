---
noteID: bc0b19a8-1421-4aa3-bfde-b9fe21a374c5
---
#postgres #index 
[[Postgres improvement]]
[[Inverted index in postgres]]

# References
- https://medium.com/@anupvrj261/how-to-make-postgresql-super-fast-4195e62f2473


1. Indexing
2. Composite Indexing
3. Partial indexing
4. Covering indexing
		For skipping fetching from database (directly fetching data from )
		INCLUDE
5. Query Optimizations
	1. Subqueries
	2. Joins
6. Specialized index for frequent queries
	1. Composite indexing
	2. Partial index
	3. Covering index
7. Database Config
```sql
-- Check current settings
SHOW work_mem;
SHOW random_page_cost;
SHOW effective_cache_size;
SHOW max_parallel_workers_per_gather;


-- Set work_mem for this session
SET work_mem = '256MB';
-- Use parallel query if beneficial
SET max_parallel_workers_per_gather = 4;



```
8. Monitor and Test
```sql
SELECT 
	 schemaname,
	 relname AS table_name,
	 indexrelname AS index_name,
	 idx_scan AS index_scans,
	 idx_tup_read AS tuples_read,
	 idx_tup_fetch AS tuples_fetched
FROM pg_stat_all_indexes
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY idx_scan DESC;
```
9. Partitioning
10. Denormalization
11. Caching for frequent data
```sql

```
12. Elasticsearch