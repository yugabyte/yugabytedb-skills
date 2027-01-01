# YugabyteDB SQL facts for performance work

One line per fact where YugabyteDB differs from PostgreSQL, limited to facts current models
often get wrong. "(live)" = re-checked on a 2025.2.1 RF3 cluster; "(docs)" = YugabyteDB docs.

## pg_stat_statements

- YBA's Slow Queries view collects and resets pgss across all nodes of a universe (unverified); a direct query sees one node.
- Timings cover only the last attempt of a statement, so time lost to conflict retries is missing and a fast `mean_exec_time` can still be the slow path. A lock wait that ends without a retry is counted in `mean_exec_time` (live, also on 2026.1.3.3).
- `yb_get_percentile()` over the latency histogram returns milliseconds, like `mean_exec_time` (live).
- `pg_stat_statements.track_planning` defaults on (off in PostgreSQL), so `mean_plan_time` is filled (live).
- `docdb_rows_scanned` counts rows read in DocDB storage.
- `conflict_retries`, `read_restart_retries`, `total_retries` (all retries): per-statement counts. Under Read Committed, a wait on a blocker that commits shows up as a retry for `SELECT ... FOR UPDATE`, multi-row writes and writes that must read the row first (for example an extra predicate, an affected secondary index, a CHECK constraint, a row trigger, or `col = col - 1` on a NOT NULL column), but as exec time with 0 retries for a single-row write by full primary key that reads nothing first. If the blocker rolls back, it is exec time for both (live, also on 2026.1.3.3).
- `yb_enable_pg_stat_statements_rpc_stats` gates `docdb_rows_scanned` / `_returned`, `docdb_read_rpcs` / `_write_rpcs`, `docdb_read_operations` / `_write_operations`, `docdb_wait_time` (DocDB waits) and `catalog_wait_time` (catalog reads); off by default on 2025.2.1 (live).
- It is a runtime GUC, not a GFlag: `ALTER DATABASE|ROLE ... SET`, no restart, self-service on Aeon. It reaches only **new** sessions on that database / role: a long-lived pool keeps the old value until its connections reconnect, so recycle the pool and let the workload run before reading pgss -- columns still empty after the change are not data.
- `yb_enable_pg_stat_statements_docdb_metrics` gates `docdb_seeks` / `_nexts` / `_prevs`, `docdb_read_time` / `_write_time`, `docdb_obsolete_rows_scanned`; neither the GUC nor the columns exist on 2025.2.1 (live).
- Both GUCs default on from v2025.2.5. In 2026.1, `yb_enable_pg_stat_statements_rpc_stats` is on from v2026.1.0.0 and `yb_enable_pg_stat_statements_docdb_metrics` from v2026.1.1.0.
- Your own diagnostic statements land in pgss too; exclude them before ranking.
- A `pg_type` / `pg_attribute` query with very high `calls` is the driver's type load on each new connection: a pooling problem, not an N+1.

## Scope across nodes

- ASH is node-local. `pg_locks` is cluster-wide: every node returns the same locks, and `ybdetails->>'node'` is the UUID of the holder's node (live, also on 2026.1.3.3). The catalog (`pg_class.reltuples`, `pg_stats`, `pg_index`) is cluster-wide too.
- An index is unused only if `idx_scan` summed over all nodes is 0 and no node restarted since.

## Statistics and sizes

- Auto Analyze sets `last_analyze` / `analyze_count` before 2026.1.3 and `last_autoanalyze` / `autoanalyze_count` from 2026.1.3, only on the node where it ran (live, also on 2026.1.3.3). Test both columns.
- Auto Analyze: EA in 2025.1 (`ysql_enable_auto_analyze_service` on masters and tservers + `ysql_enable_table_mutation_counter` on tservers, docs); GA and on by default from 2025.2 with CBO; on 2024.x the flag exists but is off and undocumented.
- 2025.2 also needs tserver flag `ysql_enable_auto_analyze_infra` = true (live default).
- Trigger: mutations > threshold + `ysql_auto_analyze_scale_factor` (0.1) x `reltuples`; per-table cooldown 10 s minimum, 24 h maximum (live).
- `yb_stat_auto_analyze()` (cluster-aware) is 2025.2.3+; absent on 2025.2.1 (live).
- `pg_relation_size()` returns 0 for YugabyteDB tables and indexes; use `pg_table_size()` or `pg_total_relation_size()` (live).
- `ysql_sequence_cache_minval` (GFlag, default 100, live) floors sequence caching: `CACHE 1` still caches 100 values unless the flag is 0.

## Locks, retries and terminations

- `pg_locks` hides transactions younger than `yb_locks_min_txn_age` (default 1 s, live) and caps output at `yb_locks_max_transactions` (16, live). `SET yb_locks_min_txn_age = 0` in your session.
- `pg_locks.ybdetails->'blocked_by'` lists the blocking transaction ids; `pg_locks` also has `waitend` next to `waitstart` (live).
- `yb_cancel_transaction('<uuid>')` rolls back one distributed transaction; destructive, propose and get approval first.
- `yb_terminated_queries` (`query_end_time`, `termination_reason`, `query_text`): up to 1,000 per node, in memory. Kept after a clean restart and after one backend is killed; lost if the tserver and postgres processes are killed (live, also on 2026.1.3.3). `termination_reason` SIGKILL = OOM kill.
- High `read_restart_retries` points at clock skew or long read snapshots.

## EXPLAIN (ANALYZE, DIST)

- `ANALYZE` executes the statement; never on a write -- use plain `EXPLAIN` or an equivalent `SELECT`.
- A predicate shown as `Storage Filter` (not `Index Cond`) on a high-call UPDATE/DELETE: every call reads the row from storage even when it then matches nothing and writes nothing.
- Batched join node: `YB Batched Nested Loop Join`; inner `Index Cond: (c = ANY (ARRAY[...]))` with `loops` = outer rows / batch size, rounded up (live: 3,000 outer rows at the default 1,024 gave `loops=3`), multi-column `ROW(a, b) = ANY (ARRAY[ROW(o.a, o.b), ...])`. Batching cuts Storage Read Requests by about the batch factor.
- Batch size default was 1 (off) on 2.20 and earlier. From 2.21 / 2024.1, `enable_nestloop = off` does not disable BNL.
- Plain `EXPLAIN` has no `loops`; judge the join by node type and `Index Cond` form.
- Tombstones and obsolete versions are not counted in `docdb_rows_scanned` / `Storage Rows Scanned`, so the plan can look clean (scan ratio about 1). Evidence: latency plus `rocksdb_number_db_seek` / `_next` (and `_prev`) per operation.

## Planner settings and pg_hint_plan

- Comment hints work by default. Hint table `norm_query_string` matches exactly: `?` where literals are inlined, `$n` for bound parameters (verified on 2026.1.1.0).
- `pg_hint_plan.yb_use_query_id_for_hinting` (default off, live) makes the hint table match on query id.
- From 2.21 / 2024.1 `YBBatchedNL(a b)` forces the batched join. `NestLoop(a b)` alone does not force the unbatched one: while `yb_prefer_bnl` is on (default), the planner can still batch it, and `yb_enable_batchednl = off` alone does not stop that. Set both off to get the unbatched join (live, also on 2026.1.3.3).
- `yb_max_merge_scan_streams` (default 0 = off, live; named `yb_max_saop_merge_streams` before 2025.2.3, and the old name still works) merges per-element index scans of an `IN` list into one ordered stream for `ORDER BY ... LIMIT`.
- `yb_enable_derived_saops` and `yb_enable_derived_equalities` are off by default on 2025.2.1 (live).

## yb_query_diagnostics and Query Plan Management

- EA in 2025.2. TServer GFlag `ysql_yb_enable_query_diagnostics` + restart (Aeon: support ticket).
- `yb_query_diagnostics(query_id => ..., diagnostics_interval_sec => 300 default, bind_var_query_min_duration_ms => 10 default)` (live).
- Writes per node to `<pg_data>/query-diagnostics/<query_id>/<random>/` (live; the function returns the path): `constants_and_bind_variables.csv`, `pg_stat_statements.csv`, `schema_details.txt`, `active_session_history.csv`, `explain_plan.txt`. Never cleaned up automatically; at most 100 bundles at once (docs).
- Query Plan Management: `yb_pg_stat_plans_track` = `none | top | all`; from 2025.2.3, where the default is `none`; default `all` from 2026.1 (docs).

## Active Session History (ASH)

- TServer GFlag `ysql_yb_enable_ash`, true by default from 2025.1. When it is off, querying the view fails with `ysql_yb_enable_ash gflag must be enabled` (live). In-memory per-node circular buffer, never persisted or aggregated.
- Defaults (live): 500 samples per interval (`yb_ash_sample_size`), buffer sized by CPU count (`yb_ash_circular_buffer_size`: 32 MiB for 1-2 cores, 64 for 3-4, 128 for 5-8, 256 for 9-16, 512 for 17-32, 1024 above; docs) -- history may cover only minutes on a busy node.
- `wait_event_component`: `YSQL`, `TServer`, `YCQL` (live). `query_id` joins `pg_stat_statements.queryid`. Per-sample memory column is `pss_mem_bytes` (live 2025.2.1).
- `wait_event_aux` on TServer samples is a truncated 15-char tablet id (live): join `yb_local_tablets.tablet_id LIKE wait_event_aux || '%'` on the node hosting it, never `=`.
- Wait events (type, live): `ConflictResolution_ResolveConflicts` (RPCWait) = write-write conflicts, spelled `ResolveConficts` before 2024.2.10, 2025.2.4 and 2026.1 and up to 2025.1.4, so match `ConflictResolution_ResolveConf%`; `Raft_WaitingForReplication` (RPCWait) = replication backpressure; `Raft_ApplyingEdits` (Cpu); `MVCC_WaitForSafeTime` (WaitOnCondition) = clock skew or follower-read settings; `Rpc_Done` (WaitOnCondition) = response waiting for the reactor; `RocksDB_ReadBlockFromFile` (DiskIO) = reading a block from a file, so a block cache miss; `RocksDB_NewIterator` (DiskIO) = creating an iterator; `OnCpu_Active` (Cpu) = on CPU.
- Under ordinary load a 2025.2.1 cluster showed mostly `RPCWait` / `TableRead`, not `Cpu` / `OnCpu_Active` (live); do not treat that alone as a finding.
