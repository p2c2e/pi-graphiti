# Graphiti capacity assessment

Read-only assessment on 2026-11-20. No configuration changes, restarts,
backups, graph deletions, or synthetic episode writes were performed as part
of measurement. Detailed inventory and samples: /tmp/graphiti-capacity-audit-20261120.json
(temporary local artifact, not a durable backup).

## Deployment

- Active compose source: /Users/sudharsanr/workspace/graphiti_backend/docker-compose-falkordb.yml.
- Containers: graphiti-falkordb-1 and graphiti-graphiti-mcp-1.
- Persistent data: /Users/sudharsanr/falkordb-data/dump.rdb.
- Shared Colima VM: 8 CPUs, approximately 16 GiB RAM.
- Both containers have no explicit CPU or memory limit.
- Redis 8.6.3; graph module version integer 41810.
- MCP runtime: gpt-4.1-mini LLM, text-embedding-3-small embeddings,
  1536 dimensions, semaphore concurrency 10.

## Current resource headroom

Fifteen Docker samples over approximately 100 seconds, after the graph inventory:

| Service | Average CPU | Peak CPU | Ending memory |
| --- | --- | --- | --- |
| FalkorDB | 1.18% | 3.58% | 692.5 MiB |
| Graphiti MCP | 1.90% | 8.46% | 421.8 MiB |

Docker CPU percentages use 100% per core, not per whole VM. These are
observed-window peaks, not historical maxima.

- VM available memory: 12,207 MiB; swap disabled.
- Host physical RAM: 64 GiB; host swap usage zero.
- Recent CPU, memory and I/O pressure averages approximately zero.
- Container cgroup OOM and OOM-kill counters zero; restart counts zero.
- Redis used memory approximately 544 MiB; peak approximately 552 MiB
  since the latest process start. Docker usage includes additional processes
  and allocations not represented by Redis used_memory.
- No Redis evictions or rejected connections observed.
- Docker filesystem: 99 GiB total, 23 GiB available, 77% used.
- Host data filesystem: 168 GiB available, 82% used.
- FalkorDB and MCP JSON logs approximately 0.26 MiB and 14.6 MiB.

Conclusion: current resource allocation is comfortably sufficient for the
observed workload. No immediate CPU, RAM, or storage expansion is indicated.
The processes have only approximately three days of uptime, so these counters
do not establish month-long historical peaks or absence of earlier incidents.

## Dataset and storage growth

- 68 graphs: 65 memory groups, two operational graphs, one empty sentinel.
- Memory groups: 1,467 episodes, 17,080 entities, 14,522 RELATES_TO facts.
- Aggregate graph memory estimate: 228 MB, rounded at graph level; this is
  not a substitute for Redis or container resident memory.
- Largest graph: pigraphitiCanopy, approximately 34 MB.
- Current RDB: 228,770,142 bytes, approximately 218.2 MiB.
- Backup dated 2026-10-28: 175,214,277 bytes, approximately 167.1 MiB.
- Backup dated 2026-08-11: 16,910,277 bytes, approximately 16.1 MiB.
- RDB growth since October 28: approximately 30.6%, or 51.1 MiB.
  Different snapshots are coarse growth evidence, not a stable growth forecast.

Automatic RDB saves are enabled and the latest background save succeeded
(duration three seconds, copy-on-write approximately 15 MiB). AOF is disabled.
Automatic save schedule: 3600 seconds / 1 change, 300 seconds / 100 changes,
60 seconds / 10000 changes. The latest separate backup found in the configured
backup directory is 23 days old. The live RDB is persistence, not an
independent backup. Backup completeness, checksums and restoreability were not
validated by this assessment.

## Reliability findings separate from capacity

The bounded last 25,000 MCP log lines covered 2026-11-19T05:26:32Z through
2026-11-20T04:27:13Z. They contained:

- 48 failed episode-processing attempts: 46 in
  pigraphitiCanopy_proj_tenantsupport and two in pigraphitiCanopy.
- 525 log lines mentioning Query timed out. Several log entries describe the
  same failure; these are not 525 unique failed episodes.
- Two failed-processing entries reporting a RediSearch syntax error.
- No detected OOM, disk-full, or actual HTTP 429 errors in this log window.

FalkorDB configuration: TIMEOUT=1000 ms, TIMEOUT_MAX=0,
MAX_QUEUED_QUERIES=25, THREAD_COUNT=8. The one-second default query deadline
is a plausible contributor, but the effective timeout of each failing query
and its execution plan need investigation before changing configuration.
The resource evidence does not support treating these failures as RAM or CPU
exhaustion. Failed ingestion may leave memories missing or partially persisted;
no recovery or replay was attempted.

## Follow-up: full-text query fixes

The subsequent investigation reproduced both failure modes without writes:

- Stopword-only input generated an invalid empty RediSearch clause. An empty
  sentinel now avoids the database call entirely.
- Edge full-text searches rematched returned relationships by UUID through
  avoidable scans. Using returned relationships and their endpoints preserved
  filters and results while reducing historical examples from about
  1222-2523 ms to less than 0.5 ms.

All eight offline regression tests and 24 read-only cross-graph parity cases
passed. The default query timeout remains 1000 ms. The fix is in the backend
repository's `patches/v0.31.2/search_ops.py`, with generator, tests and operating notes
in `docs/README.graphiti-search-fixes.md`. Python patch changes require an
MCP restart, not a FalkorDB restart; the SwiftBar script provides `restart-mcp`.
Past failed episodes were not replayed. These checks do not establish future
LLM-driven ingestion success; monitor actual ingestion outcomes separately.

## Stack upgrade (2026-11-20)

After this capacity assessment, the backend was upgraded from Graphiti core
0.28.2 to 0.31.2 and FalkorDB 4.18.10 to 4.22.4, with exact image digests pinned.
A separate restored stack passed searches, group isolation and synthetic
ingestion before promotion. All 68 live graphs retained identical per-graph
entity, episode and fact counts across the database upgrade. Twelve Python
regression tests and one-service restart tests passed. The single-group empty
sentinel remains for backward compatibility; padded/unpadded results matched.

The verified quiesced backup is in the backend repository at
`backups/20261120T050952Z`. Provider configuration, embedding model/dimensions
and the 1000 ms timeout are unchanged. No failed episodes were replayed, and
FalkorDB 6.x was not deployed. These checks are not long-term performance
measurements; the capacity figures above remain a pre-upgrade snapshot.
Backend maintenance details are in `docs/README.stack-upgrade.md`.

## Recommended follow-up

1. Monitor actual ingestion outcomes after the fixed query paths and version
   upgrade; investigate any remaining failures before changing timeouts.
2. Establish verified, regular backups stored independently of the live data.
3. Track dataset size, container memory, disk headroom and ingestion outcomes
   over time; configure Docker log rotation as preventive maintenance.
4. Do not prune knowledge or increase machine resources solely on elapsed age.

## Repeating the assessment

Use Redis INFO memory/persistence/stats/errorstats, GRAPH.LIST, and separate
GRAPH.RO_QUERY count aggregations for Episodic, Entity and RELATES_TO.
GRAPH.MEMORY requires the USAGE subcommand on this deployed version:

```sh
docker exec graphiti-falkordb-1 redis-cli --json GRAPH.MEMORY USAGE GROUP_NAME SAMPLES 100
docker exec graphiti-falkordb-1 redis-cli --json GRAPH.CONFIG GET TIMEOUT
```

Filter Docker inspect to state, resource limits, mounts and log settings;
never print full environment values. Do not read .env files. Background
any multi-group inventory and timed resource sampling. Avoid BGSAVE or
other mutation during a read-only assessment.
