# Import Samples

This page describes the end-to-end workflow for importing genomic sequences and associated metadata into Sonar.

---

## Overview

The import process consists of two stages:

1. **sonar-cli preprocessing** — alignment, variant calling, variant annotation, and upload to the backend
2. **Backend processing** — the backend receives the uploaded data and stores it in the database via Celery workers

```
FASTA + TSV/CSV
      │
      ▼
 sonar-cli sample import
  ├── Hash check (skip existing)
  ├── Alignment (MAFFT / Parasail / WFA2)
  ├── Variant calling → .var file
  ├── Paranoid test
  ├── Annotation (SnpEff) → .ann.tsv
  └── Upload ZIP to backend
             │
             ▼
       sonar-backend
   (Celery workers process queue)
             │
             ▼
        PostgreSQL
```

---

## Step 1: Preprocess and Upload with sonar-cli

### Basic import (fasta and metadata must be provided together)

```bash
sonar-cli sample import -r MN908947.3 --fasta covid19.fasta  --tsv covid19.meta.tsv --cols name=ID
```

**name** is the column in the TSV file that contains the sample name (must be unique). The sample name is used to check if the sample already exists in the database and can be used for auto-linking properties.

### Import with metadata (TSV or CSV)

Map the metadata column names to database property names using `--cols`:

```bash
sonar-cli sample import -r MN908947.3 \
  --fasta covid19.fasta \
  --tsv covid19.meta.tsv \
  --cols name=ID sequencing_tech=SEQUENCING_METHOD \
         collection_date=DATE_OF_SAMPLING lineage=LINEAGE_LATEST
```

Use `--auto-link` to link columns automatically when column names match property names exactly:

```bash
sonar-cli sample import -r MN908947.3 --fasta covid19.fasta --tsv covid19.meta.tsv --auto-link
```

### Alignment methods

Sonar supports three alignment tools. Select with `--method`:
| Method | Flag | Notes |
|---|---|---|
| [MAFFT](https://mafft.cbrc.jp/alignment/software/) | `--method mafft` (default) | Accurate, widely used |
| [Parasail](https://github.com/jeffdaily/parasail) | `--method parasail` | Faster for large datasets |
| [WFA2-lib](https://github.com/smarco/WFA2-lib) | `--method wfa` | Very fast, memory efficient |

```bash
# Use WFA2 with 4 threads and a persistent cache directory
sonar-cli sample import -r MN908947.3 --fasta covid19.fasta --method wfa -t 4 --cache ./my_cache
```

### Caching

A cache directory stores intermediate results so interrupted imports can resume:

```bash
sonar-cli sample import -r MN908947.3 --fasta covid19.fasta --cache ./my_cache -t 4
```

By default, samples already in the database or cache are skipped. Use `--no-skip` to reprocess them:

```bash
sonar-cli sample import -r MN908947.3 --fasta covid19.fasta --cache ./my_cache --no-skip
```

### Enable variant annotation

Use `--auto-anno` to run SnpEff annotation automatically during import:

```bash
sonar-cli sample import -r MN908947.3 \
  --fasta covid19.fasta \
  --tsv covid19.meta.tsv \
  --cache cache_folder/ \
  -t 4 --method wfa \
  --auto-link --auto-anno
```

### Inspect variant files (debug mode)

To inspect the intermediate `.var` files generated during import, add `--debug`. The `.var` files are kept in `<cache>/var/` and contain tab-separated variant calls:

```
C	9533	9534	T	MN908947.3	C9534T	nt
GAGAACGCA	28361	28370	 	MN908947.3	del:28362-28370	nt
S	134	135	R	QHD43415.1	S135R	cds
```

### Example output

```
Current version sonar-cli:1.0.0
Alignment Tool: WFA2-lib
Import mode: skip existing samples in the database and cache directory.
Auto-link is enabled, automatically linking columns to existing properties.

processing covid19.180.fasta... 100% [5.38M/5.38M, 00:00<00:00, 58.3Mbytes/s]
Total input samples: 180
Total samples that need to be processed: 98
Profiling sequences... 100% [98/98, 00:01<00:00, 94.47seqs/s]
Paranoid Check... 100% [98/98, 00:00<00:00, 243.34samples/s]
Total passed samples: 98
Annotate samples... 100% [1/1, 00:11<00:00,  9.97chunks/s]
Sending sample/variant... 100% [1/1, 00:01<00:00,  1.91s/chunks]
Sending annotated variant... 100% [1/1, 00:00<00:00,  9.99chunks/s]
Job ID: cli_ebea849a-15c6-4686-8431-244f1cfa5a77

Import Runtime: 0:00:21
```

### Other useful flags

| Flag | Description |
|---|---|
| `--no-upload` | Process locally, do not send to backend |
| `--no-skip` | Reprocess samples already in database |
| `-t INT` | Number of parallel threads |
| `--debug` | Keep intermediate files for inspection |

---

## Step 2: Tracking import jobs

After uploading, the backend processes data asynchronously. Track the job status:

```bash
# List all jobs
sonar-cli task list

# Check a specific job
sonar-cli task show --jobid cli_ebea849a-15c6-4686-8431-244f1cfa5a77

# Poll periodically in the background
sonar-cli task watch --jobid cli_ebea849a-15c6-4686-8431-244f1cfa5a77 --interval 5
```

---

## Import metadata only (after sequences are already imported)

Metadata/properties can be imported without FASTA files:

```bash
sonar-cli sample import -r MN908947.3 \
  --tsv covid19.meta.tsv \
  --cols name=ID sequencing_tech=SEQUENCING_METHOD \
         zip_code=DL.POSTAL_CODE collection_date=DATE_OF_SAMPLING \
         lab=SL.ID sample_type=SEQUENCE.SAMPLE_TYPE \
         sequencing_reason=SEQUENCE.SEQUENCING_REASON \
         lineage=LINEAGE_LATEST
```

---

## Import public datasets (`dataset import`)

The `dataset import` command downloads sequences and metadata directly from public data sources and imports them into Sonar in one step. The command can be used together with `sample import` arguments for more control over the import process (e.g. alignment method, caching, annotation).

**Supported sources:**

| Source | `--source` | Pathogens |
|---|---|---|
| RKI (Germany) | `rki` | `sars-cov-2` — data from [Zenodo](https://doi.org/10.5281/zenodo.19594501) |
| Pathoplexus | `pathoplexus` | `sars-cov-2`, `rsv-a`, `rsv-b`, `mpox`, `hmpv`, `marburg`, `measles`, `ebola-zaire`, `ebola-sudan`, `west-nile` |

**Example commands:**

```bash
# Import all SARS-CoV-2 sequences from RKI
sonar-cli dataset import \
  --source rki \
  --pathogen sars-cov-2 \
  -r MN908947.3

# Import 1000 random samples from RKI with a cache directory
sonar-cli dataset import \
  --source rki \
  --pathogen sars-cov-2 \
  -r MN908947.3 \
  --sample-size 1000 \
  --cache ./my_cache

# Import 12 HMPV samples from Pathoplexus with auto-annotation, 4 threads
sonar-cli dataset import \
  --source pathoplexus \
  --pathogen hmpv \
  -r NC_039199 \
  --sample-size 12 \
  --cache ./patho_cache \
  --auto-link \
  --auto-anno \
  -t 4

# Download only (do not import into database)
sonar-cli dataset import \
  --source pathoplexus \
  --pathogen mpox \
  -r NC_063383.1 \
  --sample-size 20 \
  --cache ./mpox_cache \
  --download-only
```

**Key flags:**

| Flag | Description |
|---|---|
| `--source STR` | Data source: `rki` or `pathoplexus` |
| `--pathogen STR` | Pathogen name (see table above) |
| `-r / --reference STR` | Reference accession ID (must already be in the database) |
| `--sample-size INT` | Number of samples to fetch (omit for all) |
| `--cache DIR` | Directory to store downloaded files |
| `--auto-link` | Auto-link column names to database properties |
| `--auto-anno` | Enable SnpEff variant annotation |
| `--download-only` | Download and preprocess only, skip database import |
| `--method STR` | Alignment method: `mafft` (default), `parasail`, `wfa` |
| `-t INT` | Number of parallel threads |

---

## Manual backend import trigger

Normally the backend scheduler handles import jobs automatically. For manual triggering:

**Via command line (inside the backend container or environment):**

```bash
python manage.py run_import_sample
```

**Via Django Admin:**

1. Go to `http://localhost:8000/admin/django_apscheduler/djangojob/`
2. Run `python manage.py runapscheduler` if no jobs are listed
3. Select the **"data import"** job → choose **"Run the selected Django jobs"** → click **Go**

---

## Annotation tools

Sonar uses [SnpEff](https://pcingola.github.io/SnpEff/) for functional variant annotation. The snpEff will be automatically installed along with sonar-cli installation. The annotation database is built on-the-fly during the first annotation run and cached for future runs.

**Java memory issues during annotation:**

If you encounter `java.lang.OutOfMemoryError`, increase the heap:

```bash
export _JAVA_OPTIONS="-Xms128m -Xmx4g"
```

Or edit `miniconda3/envs/sonar-cli/bin/snpEff` and increase `default_jvm_mem_opts`.

## Manual backend import trigger

Normally the backend scheduler handles import jobs automatically. For manual triggering:

**Via command line (inside the backend container or environment):**

```bash
python manage.py run_import_sample
```

**Via Django Admin:**

1. Go to `http://localhost:8000/admin/django_apscheduler/djangojob/`
2. Run `python manage.py runapscheduler` if no jobs are listed
3. Select the **"data import"** job → choose **"Run the selected Django jobs"** → click **Go**

| Example |
| -------- |
| <kbd><img src="https://github.com/rki-mf1/sonar-backend/assets/8342780/7fdde785-8d95-41c0-af71-4e267d143f9c" height="300" width="600"></kbd>|
| After running the runapscheduler command, the job will be listed in the panel |
| <kbd><img src="https://github.com/rki-mf1/sonar-backend/assets/8342780/c4983473-4ddf-4321-a004-9ee8bb456fa3" height="300" width="700"></kbd>|

Afterward, you can select the **"data import"** job and choose **"Run the selected Django jobs"**, then click **"Go"** to initiate the job.
| Example |
| -------- |
|![image](https://github.com/rki-mf1/sonar-backend/assets/8342780/94440bd0-84f0-4d82-8321-dd939452935c)|
