# Approach

**postgresql.conf:**
```
shared_preload_libraries = 'pg_index_stats'
pg_index_stats.qds = true
pg_index_stats.estimation_error_threshold = 0.0
pg_index_stats.columns_limit = 0
```

and after:

`make installlcheck` - that means it will try to gather all compatible clauses in hash table (hooks are working) and clean it up at the end of top-level execution. It also shouldn't interfere with basic extstat creation on indexes. Here we don't expect any broken tests.
For more profound coverage we may add an `qds_force_explain` GUC to allow the extension print recommendations in absence of any explicit command. It will definitely break regression tests, though.