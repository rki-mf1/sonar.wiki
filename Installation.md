# Installation

This page covers three ways to get Sonar running:

1. [Quick Setup with Docker](#1-quick-setup-with-docker) — recommended for first-time users
2. [Backend Installation](#2-backend-installation) — for production or manual setup
3. [CLI Installation](#3-cli-installation) — sonar-cli standalone setup

---

## 1. Quick Setup with Docker

The `example-deploy/` directory provides a fully configured Docker Compose stack that starts all components (backend, frontend, database, worker) using pre-built images.

**Prerequisites:** [Docker Engine](https://docs.docker.com/engine/install/) with Docker Compose plugin.

```bash
git clone https://github.com/rki-mf1/sonar.git
cd sonar/example-deploy

# Copy and edit the example configuration files
cp backend.env.example backend.env
cp backend.secrets.env.example backend.secrets.env
cp frontend.env.example frontend.env

# Run the bootstrap script — pulls images, initialises the database, imports example data
./bootstrap.sh --tag latest
```

Once running, the following services are available:

| Service | Default URL | Configurable via |
|---|---|---|
| Frontend | http://localhost:18080 | `SONAR_PUBLIC_FRONTEND_PORT` in `.env` |
| Backend API | http://localhost:18000/api/ | `SONAR_PUBLIC_BACKEND_PORT` in `.env` |
| Django Admin | http://localhost:18000/admin/ | same as above |

> **Django Admin credentials:** set `POSTGRES_PASSWORD` and `SECRET_KEY` in `backend.secrets.env`, then create a superuser with:
> ```bash
> docker compose exec sonar-django python manage.py createsuperuser
> ```

> **Note:** The Celery Flower monitor (port 5555) is only available in the backend developer setup, not in `example-deploy`.

For detailed configuration options see the comments inside `backend.env.example` and the [[Sonar Performance Tuning]] page.

---

## 2. Backend Installation

### System requirements

- Ubuntu ≥ 22.04
- Python ≥ 3.11 (managed via Conda)
- PostgreSQL 16
- Redis ≥ 7

### 2.1 Prerequisites

Install the following services before proceeding. Refer to their official documentation for platform-specific instructions:

- **Redis ≥ 7** — [redis.io/docs/getting-started](https://redis.io/docs/getting-started/)
- **PostgreSQL 16** — [postgresql.org/download](https://www.postgresql.org/download/)

Once PostgreSQL is running, create the database:

```bash
sudo -u postgres psql
postgres=# CREATE DATABASE sonar;
postgres=# \q
```

### 2.2 Python Environment

```bash
conda create -n sonar-backend python=3.11 poetry
conda activate sonar-backend
```

### 2.3 Install sonar-backend

```bash
git clone https://github.com/rki-mf1/sonar.git
cd sonar/apps/backend
poetry install
```

### 2.4 Configure environment

Copy the template and edit the variables:

```bash
cp template.env .env
```

Key variables in `.env`:

```ini
DEBUG=TRUE
ALLOWED_HOSTS=localhost,127.0.0.1
REDIS_URL=redis://127.0.0.1:6379/
SECRET_KEY="your-secret-key-here"
DATABASE_URL=postgres://postgres:123456@localhost:5432/sonar?options=-c+search_path=public
SONAR_DATA_ENTRY_FOLDER="/mnt/import_data"
SONAR_DATA_PROCESSING_FOLDER="/mnt/processing_data"
SONAR_DATA_ARCHIVE="/mnt/archive_data"
SAMPLE_BATCH_SIZE=10
```

> **Note:** The directories `SONAR_DATA_ENTRY_FOLDER`, `SONAR_DATA_PROCESSING_FOLDER`, and `SONAR_DATA_ARCHIVE` must exist and be read/write accessible by the backend process.

### 2.5 Start sonar-backend

Run each service in a separate terminal:

**1. Apply database migrations:**
```bash
python manage.py migrate
```

**2. Start Redis:**
```bash
redis-server
```

**3. Start Celery workers:**
```bash
celery -A sonar_backend worker --loglevel=info \
  --without-gossip --without-mingle --without-heartbeat \
  -Ofair --concurrency=2 -E
```

**4. Start the job scheduler** (can be stopped after initial run):
```bash
python manage.py runapscheduler
```

**5. Start the development server:**
```bash
python manage.py runserver
```

✅ The backend is now available at `http://127.0.0.1:8000/api`.

**Optional — create a superuser:**
```bash
python manage.py createsuperuser
```
This grants access to the Django admin page at `http://127.0.0.1:8000/admin`.

### 2.6 Sublineage Search (SARS-CoV-2 only)

To enable sublineage queries, import the Pango lineage parent-child relationships:

```bash
# Download and import latest lineage file automatically
python manage.py import_lineage

# Or provide a specific file
python manage.py import_lineage --lineages lineages.csv --alias-key alias_key.json
```

### 2.7 Docker Development Setup

This is the recommended workflow for contributors. It mounts source code into the containers so code changes are picked up without rebuilding.

**Prerequisites:** Docker with rootless mode enabled, `mamba` installed.

**Start the full dev stack:**
```bash
cd sonar/
./apps/backend/scripts/linux/clean-dev-env.sh
```

This script builds images, starts all services, runs migrations, and loads test data. After it finishes, the following services are running:

| Service | Port | Description |
|---|---|---|
| Nginx (preferred entrypoint) | 8000 | Reverse proxy — use this for `/api` and `/admin` |
| Django dev server (direct) | 9080 | Django app server without proxy |
| PostgreSQL | 5432 | Database (configurable via env file) |
| Redis | 6379 | Celery broker and cache |
| Celery Flower | 5555 | Worker monitor UI — login: `admin` / see `CELERY_FLOWER_AUTH` |

**Run Django management commands:**
```bash
# Create a superuser for the admin UI
./apps/backend/scripts/linux/dev-manage.sh createsuperuser

# Apply migrations
./apps/backend/scripts/linux/dev-manage.sh migrate

# Reset the full database
./apps/backend/scripts/linux/dev-manage.sh flush

# Reset only Sonar tables
./apps/backend/scripts/linux/dev-manage.sh flush_sonarDB
```

**Full docker compose command** (used internally by the helper scripts):
```bash
docker compose -f compose.yml -f compose-dev.yml \
  --env-file conf/docker/common.env \
  --env-file conf/docker/dev.env \
  --env-file conf/docker/dev-secrets.env \
  <command>
```

> **Tip:** Persistent data (database files, imported sequences) is stored under `apps/backend/work/`. Run `clean-dev-env.sh -d` to wipe it entirely.

### 2.8 Production Docker Setup

For a production deployment from the `apps/backend/` directory (rather than `example-deploy/`):

**1. Generate a Django `SECRET_KEY`:**
```bash
python -c "import secrets; print(secrets.token_urlsafe())"
```

**2. Create your secrets file** (never commit this to git):
```bash
nano conf/docker/prod-secrets.env
# Set POSTGRES_PASSWORD, SECRET_KEY, and CELERY_FLOWER_AUTH
```

**3. Start all services (without test data):**
```bash
./scripts/linux/clean-prod-env.sh -t
```

The production compose loads `common.env`, `prod.env`, and `prod-secrets.env` in order. Site-local overrides go in `prod.conf.local` (excluded from git).

---

## 3. CLI Installation

> **Note:** sonar-cli requires a running sonar-backend instance. See [Backend Installation](#2-backend-installation) first.

### 3.1 Create Python environment

```bash
conda create -n sonar-cli python=3.11 poetry snpeff mafft bcftools
conda activate sonar-cli
```

### 3.2 Install sonar-cli

```bash
cd sonar/apps/cli
poetry install --only main
```

Verify the installation:
```bash
sonar-cli -v
```

### 3.3 Configure

```bash
cp sonar-cli.config.example sonar-cli.config
```

Edit `sonar-cli.config`:

```ini
# URL of the sonar-backend API
API_URL = "http://127.0.0.1:8000/api"

# Number of sequences sent per hash-check request
CHUNK_SIZE = 10000

# Number of samples annotated per worker batch (affects memory usage)
ANNO_CHUNK_SIZE = 250

# Logging level: DEBUG, INFO, WARNING, ERROR, CRITICAL
LOG_LEVEL = INFO

# Annotation tool path (default: uses conda-installed snpEff)
ANNO_TOOL_PATH = snpEff
# ANNO_CONFIG_FILE = /path/to/snpEff.config
```

✅ sonar-cli is now ready to use.

See [[Sonar‐CLI Commands]] for the full command reference.
