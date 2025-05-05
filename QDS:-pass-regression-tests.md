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

That's the patch imlpementing the idea, described above:
```
diff --git a/qds.c b/qds.c
index b8140a8..db7d63f 100644
--- a/qds.c
+++ b/qds.c
@@ -25,6 +25,7 @@
 
 static bool enable_qds = true;
 static double estimation_error_threshold = 2.0;
+static bool force_explain = true;
 
 static int     es_extension_id = -1;
 
@@ -777,10 +778,11 @@ qds_per_node_hook(PlanState *planstate, List *ancestors,
                                                                           plan_name, es);
 
        options = GetExplainExtensionState(es, es_extension_id);
-       if (options == NULL)
+       if (!force_explain && options == NULL)
                return;
 
-       if (options->show_extstat_candidates && probe_candidate_node(planstate))
+       if (force_explain ||
+               (options->show_extstat_candidates && probe_candidate_node(planstate)))
        {
                CandidateQualEntry         *entry;
                List                               *candidates = NIL;
@@ -947,6 +949,16 @@ void qds_init(void)
                                                        NULL,
                                                        NULL);
 
+       DefineCustomBoolVariable(MODULE_NAME".force_explain",
+                                                       NULL,
+                                                       NULL,
+                                                       &force_explain,
+                                                       true,
+                                                       PGC_USERSET,
+                                                       0,
+                                                       NULL,
+                                                       NULL,
+                                                       NULL);
        prev_create_upper_paths_hook = create_upper_paths_hook;
        create_upper_paths_hook = upper_paths_hook;

```