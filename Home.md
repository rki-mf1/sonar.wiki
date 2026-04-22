# Sonar — Genomic Sequence Storage and Query System

## What Is Sonar?

**Sonar** is an open-source system for high-throughput, multi-pathogen genomic surveillance. It processes large collections of consensus sequences into analysis-ready mutation and annotation profiles and provides a unified framework for storing, querying, and visualising genomic data at scale.

## What Problem Does Sonar Solve?

Pandemics and emerging infectious diseases — SARS-CoV-2, Mpox, Ebola, H5N1, and others — generate an unprecedented volume and diversity of pathogen genomic data. Genomic surveillance is now a core public health function, yet most existing tools fall short in at least one of these ways:

- **Pathogen-specific**: Tools designed for SARS-CoV-2 or influenza cannot be readily extended to new or emerging pathogens.
- **Hard to deploy**: Systems that rely on complex cloud or Kubernetes infrastructure are inaccessible to institutions with limited resources.
- **No integrated storage**: Variant calling results are often not stored in an integrated system, making it difficult to link sequences to metadata and reuse results later.
- **Rigid metadata schemas**: Pre-defined fields require schema changes to accommodate new metadata, creating a maintenance burden in multi-pathogen contexts.

Sonar addresses these gaps with a **pathogen-agnostic design**: users supply any GenBank-formatted reference genome and define their own metadata fields without additional software development. Example datasets from public repositories such as [Pathoplexus](https://pathoplexus.org) and [RKI via Zenodo](https://doi.org/10.5281/zenodo.19594501) are used for demonstration and testing.

## Architecture

Sonar is composed of three main components:

| Component | Description |
|---|---|
| **sonar-backend** | Django/REST API server backed by PostgreSQL. Stores sequences, mutations, and metadata. Manages import jobs via Celery workers. |
| **sonar-frontend** | Vue.js web interface for browsing, querying, and visualising results. |
| **sonar-cli** | Command-line tool for preprocessing sequences (alignment, variant calling, annotation) and communicating with the backend. |

```
sonar-cli  ──(HTTP)──►  sonar-backend  ◄──(HTTP)──  sonar-frontend
                              │
                         PostgreSQL
                         Redis (Celery queue)
```

## Quick Start

The fastest way to get a running instance is via Docker Compose using the pre-built images in [`example-deploy/`](https://github.com/rki-mf1/sonar/tree/main/example-deploy), see also `example-deploy/README.md`:

```bash
git clone https://github.com/rki-mf1/sonar.git
cd sonar/example-deploy
cp backend.env.example backend.env
cp backend.secrets.env.example backend.secrets.env
cp frontend.env.example frontend.env
./bootstrap.sh --tag latest
```

See the [[Installation]] page for full setup instructions including manual installation.

## Documentation

| Page | Description |
|---|---|
| [[Installation]] | Quick Docker setup, backend, and CLI installation |
| [[Adding a Reference Sequence]] | Import GenBank reference genomes (single- and multi-segment) |
| [[Import Samples]] | End-to-end workflow for importing genomic sequences and metadata |
| [[Frontend]] | User guide for the web interface |
| [[Sonar‐CLI Commands]] | Complete reference for all `sonar-cli` subcommands |
| [[API Reference]] | REST API endpoint reference for developers integrating with the backend |
| [[Sonar Performance Tuning]] | Tuning PostgreSQL, Celery, Gunicorn, Nginx, and CLI parameters |
| [[Developer Guide Note]] | Setting up a development environment including pre-commit hooks |
| [[Regenerate test data for new database schema]] | How to generate and use test datasets |
| [[Alignment methods]] | Overview of supported alignment tools (MAFFT, Parasail, WFA2) |

## Repository

- Source code: https://github.com/rki-mf1/sonar
- Issue tracker: https://github.com/rki-mf1/sonar/issues
