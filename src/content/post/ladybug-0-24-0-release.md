---
title: "LadybugDB v0.24.0 Release"
description: "LadybugDB v0.24.0 moves UNIQUE constraints to ART indexes, adds a vectorized in-memory primary-key hash index, hardens MVCC indexing, supports writable storage extensions and local INSTALL FROM paths, and ships major optimizer and performance improvements."
pubDate: "Dec 19 2026"
categories: ["release"]
heroImage: "/img/default.png"
authors: ["team"]
tags: ["release", "unique constraints", "art", "mvcc", "indexing", "query optimizer", "extensions", "performance", "storage"]
---

[LadybugDB v0.24.0](https://github.com/LadybugDB/ladybug/releases/tag/v0.24.0) is out, with 113 merged pull requests since v0.23.1. @zahariash (59 PRs) and @adsharma (42 PRs) led the release, with contributions from @kory-io and @555aaditya. We also welcomed four first-time contributors: @GraDKh, @suini6, @leninworld, and @idanasis. Thank you all for helping move LadybugDB forward.

## ART-Backed `UNIQUE` Constraints

In [v0.23.1](/post/ladybug-0-23-1-release/), we introduced single- and multi-property `UNIQUE` constraints on node and relationship tables. In v0.24.0, enforcement moves onto dedicated ART indexes across writes, `COPY`, DDL, and WAL replay ([#1721](https://github.com/LadybugDB/ladybug/pull/1721), [#1722](https://github.com/LadybugDB/ladybug/pull/1722), [#1723](https://github.com/LadybugDB/ladybug/pull/1723)):

- Added a `UNIQUE` constraint kind, composite key encoding, and direct key operations to ART.
- Constraint ART indexes are now managed directly in `StorageManager` and `LocalStorage` (storage format v54), with owned `PageRanges` persisted on `IndexHolder` for reclamation ([#1812](https://github.com/LadybugDB/ladybug/pull/1812)).
- `FLOAT` and `DOUBLE` ordering now treats `NaN` as equal to itself and greater than `inf`, so every `NaN` maps to a single `UNIQUE` key ([#1652](https://github.com/LadybugDB/ladybug/pull/1652)).

## MVCC and Indexing Hardening

Building on concurrent writes being enabled by default in v0.23, this release significantly tightens how indexes and local write buffers interact under MVCC:

- **Append-only MVCC ART indexes and unified GC**: Refactored ART indexes to be append-only under MVCC with 3-tier cache hygiene ([#1891](https://github.com/LadybugDB/ladybug/pull/1891)), hardened `LocalNodeTable` and `LocalRelTable` for concurrent writes and schema changes ([#1892](https://github.com/LadybugDB/ladybug/pull/1892)), and unified index and constraint MVCC under `IndexRegistry` with horizon garbage collection ([#1893](https://github.com/LadybugDB/ladybug/pull/1893)).
- **Intra-query read-your-writes**: Added storage-backed read-your-writes (RYW) for `SET`, `MERGE`, and `PATH` operations ([#1889](https://github.com/LadybugDB/ladybug/pull/1889)).
- **Consistent uncommitted lookups**: ART lookups now stay in step with uncommitted rows and `ROLLBACK` ([#1726](https://github.com/LadybugDB/ladybug/pull/1726)), new transaction rows are indexed by local column ([#1771](https://github.com/LadybugDB/ladybug/pull/1771)), and index replay handles entries whose extension is not currently loaded ([#1854](https://github.com/LadybugDB/ladybug/pull/1854)).

## Vectorized In-Memory Primary-Key Hash Index

v0.24.0 introduces a vectorized, multi-core in-memory primary-key hash index ([#1846](https://github.com/LadybugDB/ladybug/pull/1846)), alongside several lookup-path optimizations:

- **Batched PK and `NodeGroup` lookups**: Primary-key lookups are now batched and resolve the PK index once per chunk, fixing a visibility race with `CHECKPOINT` ([#1764](https://github.com/LadybugDB/ladybug/pull/1764)). `NodeGroup` lookups are batched with `shared_mutex`, and filtered lookup-join outers are discounted during planning ([#1813](https://github.com/LadybugDB/ladybug/pull/1813)).
- **Narrower key lookups**: Smaller integer keys are now looked up directly in their index ([#1829](https://github.com/LadybugDB/ladybug/pull/1829)).

## Query Optimizer and Execution Improvements

A major wave of optimizer refactors and execution speedups landed in v0.24.0:

- **Unified pushdown frameworks**: Replaced ad-hoc rules with exhaustive algebraic operator properties and generalized `LIMIT`/`ORDER BY` pushdown ([#1710](https://github.com/LadybugDB/ladybug/pull/1710)), and unified `FilterPushDownOptimizer` on `FilterPushDownAction` ([#1711](https://github.com/LadybugDB/ladybug/pull/1711)).
- **Cost-based index selection**: The optimizer now chooses index lookups for primary-key `IN`, secondary `=`, and primary-key range predicates only when cheaper than a scan ([#1729](https://github.com/LadybugDB/ladybug/pull/1729), [#1730](https://github.com/LadybugDB/ladybug/pull/1730)), using HLL distinct-value shares for range boundaries ([#1886](https://github.com/LadybugDB/ladybug/pull/1886)).
- **Better join and projection plans**: Cross-side equality predicates are promoted into `INNER` hash join keys ([#1814](https://github.com/LadybugDB/ladybug/pull/1814)), and projection-only properties are late-materialized past `ORDER BY ... LIMIT` with multi-label ID lookups ([#1815](https://github.com/LadybugDB/ladybug/pull/1815)).
- **Faster execution primitives**: Semi masks now use a bitmap filled and probed in bulk ([#1896](https://github.com/LadybugDB/ladybug/pull/1896)), Top-K drops rows before the first reduce using a sort-key heap ([#1899](https://github.com/LadybugDB/ladybug/pull/1899)) while reusing selection vectors ([#1810](https://github.com/LadybugDB/ladybug/pull/1810)), and functional-chain walks with few sources use the general search ([#1860](https://github.com/LadybugDB/ladybug/pull/1860)).
- **Removing quadratic overhead**: Eliminated quadratic CSR index sorting on relationship append ([#1758](https://github.com/LadybugDB/ladybug/pull/1758)), repeated rel row-list shifts and rescans on uncommitted deletes/updates and evictions ([#1779](https://github.com/LadybugDB/ladybug/pull/1779), [#1780](https://github.com/LadybugDB/ladybug/pull/1780), [#1796](https://github.com/LadybugDB/ladybug/pull/1796)), no-op node property updates during checkpoints ([#1759](https://github.com/LadybugDB/ladybug/pull/1759)), and quadratic transaction registry cleanup ([#1757](https://github.com/LadybugDB/ladybug/pull/1757)).

## Writable Storage Extensions and Offline `INSTALL FROM`

Extensions got two notable quality-of-life and architecture upgrades:

- **Writable storage extensions**: Building on the external columnar hooks from v0.23, LadybugDB now supports DuckDB-style writable storage extensions ([#1897](https://github.com/LadybugDB/ladybug/pull/1897)).
- **Local paths in `INSTALL ... FROM`**: For air-gapped environments, container builds, and local testing, `INSTALL` now accepts local files, directories, and `file://` URIs, copying them into the managed extension directory so `LOAD` and `UNINSTALL` work identically to online installs ([#1788](https://github.com/LadybugDB/ladybug/pull/1788)). Failed `LOAD` errors also print the exact expected path, extension ABI version, and platform.

```cypher
-- Install from a single local extension file
INSTALL fts FROM '/path/to/libfts.lbug_extension';

-- Install from a local repository or packaged tree (also supports file:// URIs)
INSTALL duckdb FROM '/opt/ladybug/extension-repo';

-- Overwrite an already-installed copy
FORCE INSTALL fts FROM '/path/to/libfts.lbug_extension';
```

## Correctness, Temporal Types, and Durability

Across the rest of the engine, v0.24.0 closes out a long list of subtle bugs:

- **WAL and storage safety**: Refused to drop intact commits after a damaged WAL record while distinguishing read/allocation failures from corruption ([#1719](https://github.com/LadybugDB/ladybug/pull/1719), [#1790](https://github.com/LadybugDB/ladybug/pull/1790)), zeroed `InMemFileWriter` pages before writing ([#1744](https://github.com/LadybugDB/ladybug/pull/1744)), rejected oversized serialized lengths ([#1743](https://github.com/LadybugDB/ladybug/pull/1743)), and stopped rel `SET` checkpoints from moving other relationships' CSR lists ([#1786](https://github.com/LadybugDB/ladybug/pull/1786)).
- **Temporal precision and overflow checks**: `DATE`, `TIMESTAMP`, and `INTERVAL` arithmetic now raises overflow errors instead of wrapping ([#1916](https://github.com/LadybugDB/ladybug/pull/1916)). `TIMESTAMP_NS` preserves all nine fractional digits in strings and parse hints and compares to the nanosecond against `TIMESTAMP` ([#1980](https://github.com/LadybugDB/ladybug/pull/1980), [#1982](https://github.com/LadybugDB/ladybug/pull/1982), [#1983](https://github.com/LadybugDB/ladybug/pull/1983)), UTC offsets are applied before range checks ([#1934](https://github.com/LadybugDB/ladybug/pull/1934)), `date_part` floors decades for negative years ([#1921](https://github.com/LadybugDB/ladybug/pull/1921)), `time_bucket` buckets `DATE` values in days and skips out-of-range probes ([#1979](https://github.com/LadybugDB/ladybug/pull/1979)), and the C API converts `tm` to epoch seconds without libc `timegm` ([#1977](https://github.com/LadybugDB/ladybug/pull/1977)).
- **openCypher semantics**: Made scalar `IN` and list predicates (`ANY`/`NONE`/`ALL`/`SINGLE`) NULL-aware per three-valued logic ([#1781](https://github.com/LadybugDB/ladybug/pull/1781), [#1821](https://github.com/LadybugDB/ladybug/pull/1821), [#1828](https://github.com/LadybugDB/ladybug/pull/1828)), added correlated outer variable support in nested list lambdas ([#1827](https://github.com/LadybugDB/ladybug/pull/1827)), short-circuited `AND`/`OR` evaluation while deferring folded runtime errors ([#1820](https://github.com/LadybugDB/ladybug/pull/1820)), and ordered non-throwing filters before fallible ones ([#1876](https://github.com/LadybugDB/ladybug/pull/1876)).
- **Planner, Top-K, and GDS fixes**: Fixed `OPTIONAL MATCH` with nullable correlated predicates and subquery decorrelation ([#1763](https://github.com/LadybugDB/ladybug/pull/1763), [#1939](https://github.com/LadybugDB/ladybug/pull/1939), [#1952](https://github.com/LadybugDB/ladybug/pull/1952)), fixed Top-K `SKIP`/row-counting over unflat groups and NULL boundary handling ([#1826](https://github.com/LadybugDB/ladybug/pull/1826), [#1902](https://github.com/LadybugDB/ladybug/pull/1902), [#1906](https://github.com/LadybugDB/ladybug/pull/1906)), fixed `INTERSECT` with parallel edges and `STRUCT` rel properties ([#1808](https://github.com/LadybugDB/ladybug/pull/1808), [#1842](https://github.com/LadybugDB/ladybug/pull/1842)), accounted for graph size before densifying GDS recursive frontiers and included zero-length walks in dense path output ([#1878](https://github.com/LadybugDB/ladybug/pull/1878), [#1880](https://github.com/LadybugDB/ladybug/pull/1880)), and fixed `regexp_extract` returning empty string on non-match ([#1908](https://github.com/LadybugDB/ladybug/pull/1908)).
- **Platform and tooling**: Multiple Windows, WASM, and Intel macOS build fixes, plus cross-OS fetching in `download-liblbug.sh` ([#1922](https://github.com/LadybugDB/ladybug/pull/1922)).

Check out the [v0.24.0 release notes](https://github.com/LadybugDB/ladybug/releases/tag/v0.24.0) for the complete list of changes. Thank you for being part of the LadybugDB community!
