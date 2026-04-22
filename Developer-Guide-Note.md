# Developer Guide

This page covers everything needed to set up a development environment for Sonar and contribute to the codebase.

---

## Setting up Pre-commit Hooks

Sonar uses [pre-commit](https://pre-commit.com/) to enforce code quality automatically before each commit. The configuration is in `.pre-commit-config.yaml` at the repository root.

**Install pre-commit:**

```bash
pip install pre-commit
# or via conda:
conda install -c conda-forge pre-commit
```

**Install the hooks into the local git repository:**

```bash
cd sonar/
pre-commit install
```

**Run all hooks manually against all files (useful for initial setup):**

```bash
pre-commit run --all-files
```

**Configured hooks:**

| Hook | Source | Purpose |
|---|---|---|
| `check-added-large-files` | pre-commit-hooks | Blocks files > 5 MB from being committed |
| `check-yaml` | pre-commit-hooks | Validates YAML syntax |
| `end-of-file-fixer` | pre-commit-hooks | Ensures files end with a newline |
| `trailing-whitespace` | pre-commit-hooks | Removes trailing whitespace |
| `zimports` | sqlalchemyorg/zimports | Sorts and organises Python imports (backend only) |
| `black` | psf/black | Opinionated Python code formatter (backend only) |
| `yamlfmt` | google/yamlfmt | Formats YAML files |
| `flake8` | pycqa/flake8 | Lints Python code (CLI only, using `apps/cli/.flake8`) |

**Skip a hook for a single commit (use sparingly):**

```bash
SKIP=black git commit -m "your message"
```

---

## sonar-cli Structure

| File | Purpose |
|---|---|
| `sonar.py` | Entry point and argument parser |
| `utils.py` | `sonarUtils` controller class — main business logic |
| `align.py` | Alignment tasks (MAFFT, Parasail, WFA2) |
| `basic.py` | Basic utility and helper functions |
| `config.py` | Configuration settings and environment variable loading |
| `cache.py` | Cache management (generate files, import data) |
| `logging.py` | Logging configuration |
| `dataset_import/` | Modules for downloading from RKI and Pathoplexus |

---

## Cache Directory Structure

The import cache directory (`--cache`) stores intermediate files:

```
cache/
├── anno/          # Annotated variant files from SnpEff
│   ├── TQwOA.ann.tsv
│   └── VmYw.ann.tsv
├── error/         # Failed sample files for debugging
│   ├── D6181.error.original_sam.fa  # Original sequence
│   ├── D6181.error.restored_sam.fa  # Restored sequence
│   └── D6181.error.var              # Called variants
├── ref/           # Reference genome data
│   ├── MN908947.3.seq
│   ├── MN908947.3.lift
│   ├── MN908947.3.lcds
│   └── 1.tt
├── samples/       # Per-sample metadata dictionaries
│   ├── MTE4Zg.sample
│   └── WRkZQ.sample
├── seq/           # Original sequences
│   ├── M2QyNg.seq
│   └── ZGIzNw.seq
└── var/           # Variant files
    ├── DA2OGNh.var
    └── TY4Yzd.var
```

Each `.sample` file is a serialised dictionary containing paths to all associated files and metadata for that sample.

---

## Running Tests

**sonar-cli tests:**

```bash
cd apps/cli
poetry run pytest --cov -n 2 --cache-clear --dist loadgroup -rfeP -x tests/
```

**sonar-backend tests:**

```bash
cd apps/backend
# Start the test Docker environment first
docker compose -f compose.yml up --build -d
poetry run pytest --cov -x tests/
```

The backend integration tests use a pre-built PostgreSQL dump from `apps/backend/conf/initdb-test/`.


