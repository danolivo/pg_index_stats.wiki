# Approach

**postgresql.conf:**
```
shared_preload_libraries = 'pg_index_stats'
pg_index_stats.qds = true
pg_index_stats.estimation_error_threshold = 0.0
```

and after:

`make installlcheck` - that means it will try to gather all compatible clauses in hash table (hooks are working) and clean it up at the end of top-level execotion.