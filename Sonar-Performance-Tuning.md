# Sonar Performance Tuning

This page documents all configurable parameters that affect the performance and throughput of Sonar. Adjustments depend on your hardware, data volume, and workload.

---

## sonar-cli

Configuration is set in the `sonar-cli.config` file (or via environment variables — env vars take precedence over the config file, and CLI arguments take precedence over env vars).

| Parameter | Env Var | Default | Description |
|---|---|---|---|
| `API_URL` | `API_URL` | `http://127.0.0.1:8000/api` | URL of the sonar-backend API |
| `CHUNK_SIZE` | `CHUNK_SIZE` | `10000` | Number of sequences sent per hash-check batch over the network. Increase on fast networks with large uploads. |
| `ANNO_CHUNK_SIZE` | `ANNO_CHUNK_SIZE` | `250` | Number of samples annotated per worker batch. Directly affects memory usage — reduce if you encounter OOM errors. Each chunk also produces one ZIP file sent to the backend. |
| `PROP_CHUNK_SIZE` | `PROP_CHUNK_SIZE` | `1000` | Number of property records sent per metadata upload batch. Should match `PROPERTY_BATCH_SIZE` on the backend. |
| `PARANOID_CHUNK_SIZE` | `PARANOID_CHUNK_SIZE` | `50` | Batch size for the paranoid variant-verification step. |
| `PARANOID_N_JOBS` | `PARANOID_N_JOBS` | `8` | Number of parallel workers for the paranoid variant-verification step. |
| `CACHE_CLEAR_CHUNK_SIZE` | `CACHE_CLEAR_CHUNK_SIZE` | `250` | Number of entries cleared from the cache at once. |
| `CACHE_CLEAR_N_JOBS` | `CACHE_CLEAR_N_JOBS` | `4` | Number of parallel workers for cache clearing. |
| `FILTER_DELETE_SIZE` | `FILTER_DELETE_SIZE` | `2000` | Skip samples with deletions longer than this many base pairs during import. |
| `MATCH_CHUNK_LIMIT` | `MATCH_CHUNK_LIMIT` | `300` | Page size for paginated match queries. Reduce if match responses are too large. |
| `LOG_LEVEL` | `LOG_LEVEL` | `INFO` | Logging verbosity: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` |
| `ANNO_TOOL_PATH` | `ANNO_TOOL_PATH` | `snpEff` | Path to the SnpEff executable. |
| `ANNO_CONFIG_FILE` | `ANNO_CONFIG_FILE` | _(auto)_ | Path to `snpEff.config` if not using the default conda-installed location. |
| `KSIZE` | `KSIZE` | `11` | Sourmash k-mer size for sequence sketching. Affects deduplication sensitivity vs. speed. (Use this parameter during auto-detect segment) |
| `SCALED` | `SCALED` | `1` | Sourmash scaling factor. Higher values reduce sketch size and speed up comparison at the cost of sensitivity. (Use this parameter during auto-detect segment) |

**Parallelism:**

The `-t / --threads` argument to `sonar-cli sample import` controls the number of parallel workers for alignment, variant calling, and annotation. Set it to the number of available CPU cores:

```bash
sonar-cli sample import -r MN908947.3 --fasta input.fasta -t 8
```

**Java heap for SnpEff:**

If SnpEff runs out of memory during annotation:

```bash
export _JAVA_OPTIONS="-Xms512m -Xmx8g"
```

> **Reference:** [sonar-cli config reference](../sonar-cli.config)

---

## sonar-backend (Django / Gunicorn)

Set via environment variables in the `.env` file or Docker env files (`apps/backend/conf/docker/`).

| Parameter | Env Var | Default | Description |
|---|---|---|---|
| Gunicorn workers | `GUNI_WORKERS` | `2` | Number of Gunicorn worker processes. Recommended: `(2 × CPU cores) + 1` |
| Gunicorn threads | `GUNI_THREADS` | `2` | Threads per Gunicorn worker. Increase for I/O-bound workloads. |
| Sample batch size | `SAMPLE_BATCH_SIZE` | `10` | Number of samples processed per Celery task. Larger values improve throughput but use more memory. |
| Property batch size | `PROPERTY_BATCH_SIZE` | `10000` | Rows processed per metadata import batch. Should match CLI `PROP_CHUNK_SIZE`. |
| Cache TTL | `CACHE_OBJECT_TTL` | `3600` | Time in seconds to cache query results in Redis. Increase to reduce database load for repeated queries. |
| Keep imported files | `KEEP_IMPORTED_DATA_FILES` | `false` | If `true`, keep ZIP files in the archive directory after processing. Useful for debugging but uses disk space. |
| Log level | `LOG_LEVEL` | `DEBUG` | Backend logging verbosity. Use `INFO` or `WARNING` in production to reduce I/O overhead. |
| Profile import | `PROFILE_IMPORT` | `false` | If `true`, enables per-import profiling output. Enable temporarily to diagnose slow imports. |

**Example production `.env` configuration:**

```ini
GUNI_WORKERS=5
GUNI_THREADS=4
SAMPLE_BATCH_SIZE=10
PROPERTY_BATCH_SIZE=10000
CACHE_OBJECT_TTL=7200
LOG_LEVEL=INFO
```

---

## Celery Workers

Celery handles asynchronous import and processing tasks. Start workers with:

```bash
celery -A covsonar_backend worker --loglevel=info \
  --without-gossip --without-mingle --without-heartbeat \
  -Ofair --concurrency=4 -E
```

| Parameter | Description |
|---|---|
| `--concurrency INT` | Number of worker processes. Recommended: number of CPU cores. |
| `-Ofair` | Fair task scheduling — prevents large tasks from starving small ones. |
| `--loglevel info` | Logging verbosity (`debug`, `info`, `warning`, `error`). |

For very large imports, running multiple Celery workers across several machines is supported — all workers connect to the same Redis broker and PostgreSQL database.

> **Reference:** [Celery Workers guide](https://docs.celeryq.dev/en/stable/userguide/workers.html) · [Celery Configuration](https://docs.celeryq.dev/en/stable/userguide/configuration.html)

---

## PostgreSQL

PostgreSQL configuration is stored in `apps/backend/conf/postgresql/`. The active config file is selected by `POSTGRES_CONFIG_FILE` in the Docker env file (e.g., `common.conf` for development, `prod.conf` for production).

Key parameters in `common.conf`:

| Parameter | Value | Description |
|---|---|---|
| `max_connections` | `100` | Maximum simultaneous connections. Increase if running many Gunicorn/Celery workers. |
| `shared_buffers` | `4800MB` | PostgreSQL memory cache — set to ~25–40% of total RAM. |
| `work_mem` | `128MB` | Per-operation sort/join memory. `total_RAM × 0.25 / max_connections`. |
| `maintenance_work_mem` | `512MB` | Memory for VACUUM, CREATE INDEX. Set to ~5% of total RAM. |
| `effective_cache_size` | `8GB` | Planner's estimate of OS + PostgreSQL cache. Set to 50–70% of total RAM. |
| `effective_io_concurrency` | `200` | Prefetch concurrency for SSDs. Use `200` for SSD, `2` for HDD. |
| `random_page_cost` | `1.5` | Cost estimate for random I/O. `1.1` for fast SSD, `2.0` for HDD. |
| `wal_buffers` | `32MB` | Write-ahead log buffer. |
| `checkpoint_timeout` | `30min` | Time between checkpoints. |
| `max_wal_size` | `2GB` | Maximum WAL size before forcing a checkpoint. |
| `idle_in_transaction_session_timeout` | `30min` | Kills idle transactions. |

**Tuning recommendations by server RAM:**

| RAM | `shared_buffers` | `effective_cache_size` | `work_mem` |
|---|---|---|---|
| 8 GB | 2 GB | 4–6 GB | 64 MB |
| 16 GB | 4 GB | 8–12 GB | 128 MB |
| 32 GB | 8 GB | 16–24 GB | 256 MB |
| 64 GB | 16 GB | 32–48 GB | 512 MB |

For further PostgreSQL tuning, use [pgtune.leopard.in.ua](https://pgtune.leopard.in.ua/).

> **Reference:** [PostgreSQL Server Configuration](https://www.postgresql.org/docs/current/runtime-config.html) · [pgtune](https://pgtune.leopard.in.ua/)

---

## Nginx

Nginx configuration is in `apps/backend/conf/nginx/templates/sonar.conf.template`. Key parameters:

| Parameter | Default | Description |
|---|---|---|
| `client_max_body_size` | `10M` | Maximum upload size per request. Increase if uploading large GenBank or FASTA files directly. |
| `client_body_buffer_size` | `10M` | Buffer for request body. |
| `proxy_connect_timeout` | `600` | Seconds to wait for Django to accept a connection. |
| `proxy_send_timeout` | `600` | Seconds to wait for Django to send a response header. |
| `proxy_read_timeout` | `600` | Seconds to wait for Django to send a complete response. Increase for very large match queries. |
| `NGINX_PORT` | (from env) | Port on which Nginx listens. |

For large bulk imports via the API, increase `client_max_body_size` and proxy timeouts as needed.

> **Reference:** [Nginx Core module](https://nginx.org/en/docs/ngx_core_module.html) · [Nginx ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)

---

## Redis

Redis is used as the Celery message broker and query result cache. Key settings (set in the Docker Compose environment):

| Parameter | Env Var | Default | Description |
|---|---|---|---|
| Redis URL | `REDIS_URL` | `redis://sonar-cache:6379/` | Connection string for the Redis instance. |
| Cache TTL | `CACHE_OBJECT_TTL` | `3600` | How long (seconds) cached query results are kept. |

Redis memory should be sized to hold the query cache. For large deployments, consider setting `maxmemory` and `maxmemory-policy allkeys-lru` in the Redis configuration.

> **Reference:** [Redis Configuration](https://redis.io/docs/latest/operate/oss_and_stack/management/config/) · [Redis Memory Optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)
