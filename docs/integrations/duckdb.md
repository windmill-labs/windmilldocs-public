---
description: How do I use DuckDB with Windmill? Run analytical SQL queries on S3, Parquet, CSV and JSON data.
---

# DuckDB integration

[DuckDB](https://duckdb.org/) is an open-source, in-process SQL OLAP database management system designed for fast analytical query workloads.

Windmill supports seamless integration with DuckDB, allowing you to manipulate data from S3 (csv, parquet, json), [Azure Blob Storage](./microsoft-azure-blob.md), BigQuery, PostgreSQL, and MySQL.

DuckDB in Windmill supports automatic column detection on S3 objects. You can query S3 paths directly without wrapping them in `read_parquet()` — for example `SELECT col1, col2 FROM 's3:///file.parquet'` — and the SQL parser will infer the referenced columns. The standard `read_parquet()`, `read_csv()`, and `read_json()` table functions also support column detection when used with S3 paths.

<video
	className="border-2 rounded-lg object-cover w-full h-full dark:border-gray-800"
	autoPlay
	controls
	id="main-video"
	src="/videos/duckdb_video.mp4"
/>
<br />

![Integration between DuckDB and Windmill](../assets/integrations/duckdb.webp 'Run a DuckDB script with Windmill')

## Azure Blob Storage support

DuckDB scripts in Windmill can read from and write to [Azure Blob Storage](./microsoft-azure-blob.md). When Azure Blob is configured as a [workspace storage](../core_concepts/38_object_storage_in_windmill/index.mdx), DuckDB can use the same storage paths to query and write data in Parquet, CSV, or JSON format.

This works with the same S3-compatible path syntax, and requires an Azure Blob storage resource to be configured in the workspace.

## How DuckDB jobs run

Each DuckDB job runs in its own process under the [job isolation](../advanced/27_security_isolation/index.mdx) of its [worker](../core_concepts/9_worker_groups/index.mdx), like any other language: an engine crash fails the job, not the worker, and cancelling a job or hitting its timeout stops the query.
A script can read and write what that isolation allows and load any signed DuckDB extension, but does not inherit the worker's environment, including its `AWS_*` credentials.
Under nsjail, an extension that DuckDB autoloads without being named (such as `icu` behind `SET TimeZone`) fails with an IO error: add an `INSTALL` statement for it.
If your image does not ship the `windmill_duckdb_runner` binary next to the `windmill` binary, point the `DUCKDB_RUNNER_PATH` env variable at it.

## Memory and spill limits

A query that outgrows `DUCKDB_MEMORY_LIMIT` (by default 80% of the worker's memory) spills to disk in the job directory, and the `DUCKDB_MAX_TEMP_DIRECTORY_SIZE` env variable caps how much a job may write there, failing the query with an out of memory error naming the `max_temp_directory_size` setting.
A script can raise both settings.
Under nsjail the worker also kills a job whose files pass the cap, counting `/tmp` when the [`Nsjail /tmp backing`](../advanced/27_security_isolation/index.mdx#nsjail-tmp-size-and-file-size-limit) instance setting is set to disk; without nsjail the cap is only a default.

Both take DuckDB's units (`KiB`, `MiB`, `GiB`, `TiB`, `KB`, `MB`, `GB`, `TB`); Kubernetes' `6Gi` spelling is rejected and fails every DuckDB job on the worker. Windmill Cloud caps the spill at `6GiB` per worker. Self-hosted instances leave it unset, which keeps DuckDB's default of 90% of the free space on the worker's temp volume.

## Engine version

Windmill bundles DuckDB 2.0 LTS; `SELECT version()` in a DuckDB script shows the exact version.

On Linux x86_64 workers, DuckDB needs a CPU with AVX2 (x86-64-v3), because the official extensions every job loads are compiled for it.
On an older CPU, or a VM whose CPU type hides AVX2, DuckDB jobs fail before running with an error that names the fix.
ARM64 workers are not affected.

Windmill sets these on every connection, so scripts written for DuckDB 1.x keep returning the same results.
A script can `SET` any of them back to DuckDB 2.0's default.

| Setting | Value Windmill sets | Effect |
| --- | --- | --- |
| `lambda_syntax` | `'enable_single_arrow'` | `x -> x + 1` lambdas keep working. |
| `error_on_division_by_zero` | `false` | Integer `//` and `%` by zero return `NULL` instead of erroring. |
| `legacy_disable_null_type` | `true` | An untyped `NULL` column, such as `SELECT NULL` or a null argument, is typed `INTEGER`. |
| `regex_match_operator_semantics` | `'full'` | `~` and `!~` match the whole string, not part of it. |
| `s3_uploader_max_filesize` | `'800GB'` | A single S3 upload can reach 800GB instead of 80GB. |

[Attached](../getting_started/0_scripts_quickstart/5_sql_quickstart/index.mdx#duckdb-1) MySQL resources set `mysql_enable_remote_pushdown=false`, so text filters, `LIKE`, regex and `ORDER BY` run in DuckDB (case-sensitive) rather than under MySQL's collation, and binary-collated text comes back as text instead of `BLOB`.

## Pipelines and macro libraries

DuckDB is also the engine of Windmill [pipelines](../core_concepts/63_pipelines/index.mdx): DuckDB steps can [materialize](../core_concepts/63_pipelines/materialization.mdx) managed [DuckLake](../core_concepts/11_persistent_storage/ducklake.mdx) tables, and shared SQL logic can be published as workspace [macro libraries](../core_concepts/63_pipelines/macros.mdx) callable from any DuckDB script.

To get started, check out the [SQL Getting Started section](/docs/getting_started/scripts_quickstart/sql#duckdb-1).
