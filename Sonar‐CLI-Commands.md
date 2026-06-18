# Sonar CLI Commands

`sonar-cli` uses a subject-first command structure:

```sh
sonar-cli <subject> <verb> [options]
```

Top-level subjects are `reference`, `property`, `sample`, `sequence`, `dataset`, `lineage`, `task`, and `info`.

Use either root command to print the installed CLI version:

```sh
sonar-cli -v
sonar-cli --version
```

Most subcommands accept `--db URL` and `--verbose`. The exception is `lineage import`, which accepts `--verbose` but does not accept `--db`.

To inspect help:

```sh
sonar-cli -h
sonar-cli <subject> <verb> -h
```

| Command | Purpose |
|---|---|
| [`reference add`](#reference) | Add GenBank reference sequences. |
| [`reference list`](#reference) | List registered references. |
| [`reference delete`](#reference) | Delete a reference and associated data. |
| [`property add`](#property) | Add a queryable sample or variant property. |
| [`property list`](#property) | List queryable properties. |
| [`property delete`](#property) | Delete a property. |
| [`sample import`](#sample-import) | Import samples, metadata, and variant annotations. |
| [`sample match`](#sample-match) | Query samples by mutations, properties, lineage, or annotation. |
| [`sample delete`](#deleting-samples-and-sequences) | Delete samples. |
| [`sequence delete`](#deleting-samples-and-sequences) | Delete sequences while preserving sample records. |
| [`dataset import`](#dataset-import) | Download and import public pathogen datasets. |
| [`lineage list`](#lineage-import) | Please provide a list of the lineages that we currently support. |
| [`lineage import`](#lineage-import) | Import lineage classification data. |
| [`task list`](#tasks) | List backend jobs. |
| [`task show`](#tasks) | Show one backend job. |
| [`task watch`](#tasks) | Poll one backend job until completion. |
| [`info show`](#info) | Show database information and statistics. |

# Reference

Reference genomes must be registered before importing samples.

```sh
sonar-cli reference add --genbank test-data/sars-cov-2/MN908947.nextclade.gb
sonar-cli reference list
sonar-cli reference delete -r MN908947.3 --force
```

Commands:

| Command | Options |
|---|---|
| `sonar-cli reference list` | `[--db URL] [--verbose]` |
| `sonar-cli reference add --genbank FILE [FILE ...]` | `[--db URL] [--verbose]` |
| `sonar-cli reference delete -r ACCESSION` | `[--force] [--db URL] [--verbose]` |

For multi-segment references, such as influenza, pass all GenBank files after one `--genbank` option:

```sh
sonar-cli reference add --genbank \
  CY115152.1.gbk \
  CY115153.1.gbk \
  CY115154.1.gbk \
  CY115155.1.gbk \
  CY115156.1.gbk \
  CY115157.1.gbk \
  CY115158.1.gbk \
  CY115159.1.gbk
```

Deleting a reference also removes samples and alignments associated with that reference. Add `--force` to skip the confirmation prompt.

# Property

Properties define metadata fields that can be stored and queried.

```sh
sonar-cli property list
sonar-cli property add --name test-prop --descr "hello world" --dtype value_varchar
sonar-cli property delete --name test-prop --force
```

Commands:

| Command | Options |
|---|---|
| `sonar-cli property list` | `[--db URL] [--verbose]` |
| `sonar-cli property add --name STR --descr STR --dtype TYPE` | `[--default VAR] [--subject sample|variant] [--db URL] [--verbose]` |
| `sonar-cli property delete --name STR` | `[--force] [--db URL] [--verbose]` |

Supported `--dtype` choices:

| Type | Description |
|---|---|
| `value_integer` | Integer values. |
| `value_float` | Decimal values. |
| `value_text` | Long text values. |
| `value_date` | Dates in `YYYY-MM-DD` format. |
| `value_zip` | ZIP or postal code values. |
| `value_varchar` | Short text values. |

Use `--subject sample` for sample metadata and `--subject variant` for variant metadata. If omitted, the default subject is `sample`.

Property names must start with a letter and may only contain letters, numbers, and underscores. `name` is reserved and cannot be used as a property name.

# Sample Import

`sample import` preprocesses sequences, calls variants, optionally imports metadata and annotation, and uploads processed ZIP files to the backend.

```sh
sonar-cli sample import \
  -r MN908947.3 \
  --fasta test-data/sars-cov-2/SARS-CoV-2_1000.fasta.xz \
  --tsv test-data/sars-cov-2/SARS-CoV-2_1000.tsv.xz \
  --cache cache_folder/ \
  -t 2 \
  --method mafft \
  --cols name=ID lineage=LINEAGE_LATEST
```

Usage:

```sh
sonar-cli sample import -r ACCESSION [options]
```

Options:

| Option | Description |
|---|---|
| `-r, --reference STR` | Reference accession. |
| `--method mafft|parasail|wfa` | Alignment method. |
| `--nextclade-json FILE [FILE ...]` | Import precomputed Nextclade JSON output. |
| `--fasta FILE [FILE ...]` | FASTA input file or files. |
| `--tsv TSV_FILE [TSV_FILE ...]` | TSV metadata file or files. |
| `--csv CSV_FILE [CSV_FILE ...]` | CSV metadata file or files. |
| `--cols PROP=COL [PROP=COL ...]` | Map database properties to metadata columns. |
| `--auto-link` | Link metadata columns automatically when names match properties. |
| `--auto-anno` | Run SnpEff annotation during import. |
| `--no-skip` | Reprocess samples that already exist in the database or cache. |
| `--cache DIR` | Cache directory for intermediate files. |
| `--no-progress` | Suppress progress bars. |
| `--no-upload` | Process locally without uploading to the backend. |
| `--skip-nx` | Exclude mutations containing `N` or `X`. |
| `--debug` | Keep additional debug files in the cache directory. |
| `--must-pass-paranoid` | Abort import if any sequence fails paranoid verification. |
| `-t, --threads INT` | Number of worker threads. |
| `--db URL` | Backend API URL. |
| `--verbose` | Print verbose output. |

Metadata mapping uses `property=column`. For example, `--cols name=ID lineage=LINEAGE_LATEST` stores the value from the `ID` column as the sample name and the value from `LINEAGE_LATEST` in the `lineage` property.

Import from Nextclade output:

```sh
sonar-cli sample import \
  -r MN908947.3 \
  --nextclade-json nextclade.json \
  --tsv meta.tsv \
  --auto-link
```

Import metadata without uploading processed sequence data:

```sh
sonar-cli sample import \
  -r MN908947.3 \
  --tsv updated_metadata.tsv \
  --cols name=SAMPLE_ID collection_date=DATE sequencing_tech=PLATFORM \
  --no-upload
```

# Sample Match

`sample match` queries stored samples by mutation profile, sample ID, dynamic property filters, lineage, annotation, and output options.

```sh
sonar-cli sample match -r MN908947.3 --profile C26270T S:G339D --count

sonar-cli sample match \
  -r MN908947.3 \
  --profile C26270T S:G339D \
  --sequencing_tech ILLUMINA \
  --format csv
```

Usage:

```sh
sonar-cli sample match -r ACCESSION [options]
```

Options:

| Option | Description |
|---|---|
| `-r, --reference STR` | Reference accession. |
| `-p, --profile STR [STR ...]` | Mutation profile filter. Repeat `--profile` for OR groups. |
| `--sample STR [STR ...]` | Restrict to sample IDs. |
| `--sample-file FILE [FILE ...]` | Restrict to sample IDs listed in files. |
| `--showNX` | Include non-informative `N` or `X` alleles in returned profiles. |
| `--ex-anno` | Exclude annotation columns from output. |
| `--with-sublineage` | Include sublineages when filtering by lineage. |
| `--anno-impact STR [STR ...]` | Filter by annotation impact. |
| `--anno-type STR [STR ...]` | Filter by annotation type. |
| `--out-cols STR [STR ...]` | Select output columns. |
| `--count` | Return only the matching sample count. |
| `--format csv|tsv|vcf` | Output format. |
| `-o, --out FILE` | Write output to a file. |
| `--db URL` | Backend API URL. |
| `--verbose` | Print verbose output. |

`sample match` also accepts dynamic property filters as `--<property-name> VALUE [VALUE ...]`, based on properties in the database:

```sh
sonar-cli sample match -r MN908947.3 --sequencing_tech ILLUMINA
sonar-cli sample match -r MN908947.3 --lineage BA.2 --with-sublineage
sonar-cli sample match -r MN908947.3 --collection_date 2022-01-01:2022-12-31
```

Use `property list` to inspect available property names:

```sh
sonar-cli property list
```

Mutation profile examples:

```sh
# SNP or amino acid substitution
sonar-cli sample match -r MN908947.3 --profile C26270T
sonar-cli sample match -r MN908947.3 --profile S:G339D

# AND: all mutations in the same --profile group must match
sonar-cli sample match -r MN908947.3 --profile S:E484K S:N501Y

# OR: repeat --profile for alternative groups
sonar-cli sample match -r MN908947.3 --profile S:E484K --profile S:N501Y

# Negate a mutation with ^
sonar-cli sample match -r MN908947.3 --profile S:E484K ^A3451T

# Include non-informative alleles in the returned profiles
sonar-cli sample match -r MN908947.3 --profile T306n --showNX
```

Output examples:

```sh
sonar-cli sample match \
  -r MN908947.3 \
  --profile G3120A \
  --collection_date 2022-05-31 \
  --format csv \
  -o output_result.csv

sonar-cli sample match \
  -r MN908947.3 \
  --lineage BA.1 \
  --with-sublineage \
  --out-cols name NUC_PROFILE AA_PROFILE collection_date lineage \
  --format tsv \
  -o omicron_BA1_samples.tsv
```

# Deleting Samples and Sequences

Delete samples by ID or by file:

```sh
sonar-cli sample delete \
  --sample IMS-10116-CVDP-77AB96B7-B9FB-46D6-B844-F9356151F2CA \
  --sample-file goodbye.txt
```

Usage:

```sh
sonar-cli sample delete [--sample ID ...] [--sample-file FILE ...] [--force] [--db URL] [--verbose]
```

Delete sequence alignment data while preserving sample records:

```sh
sonar-cli sequence delete --sequence SEQ-001 SEQ-002
sonar-cli sequence delete --sequence-file sequences_to_remove.txt --force
```

Usage:

```sh
sonar-cli sequence delete [--sequence ID ...] [--sequence-file FILE ...] [--force] [--db URL] [--verbose]
```

# Dataset Import

`dataset import` downloads sequences and metadata from public sources and imports them into Sonar in one step.

```sh
sonar-cli dataset import -s rki -p sars-cov-2 -r MN908947.3
```

Usage:

```sh
sonar-cli dataset import -s SOURCE -p PATHOGEN -r ACCESSION [options]
```

Options:

| Option | Description |
|---|---|
| `-s, --source rki|pathoplexus` | Public data source. |
| `-p, --pathogen STR` | Pathogen name. |
| `-r, --reference STR` | Reference accession. |
| `--sample-size INT` | Number of samples to import. |
| `--method mafft|parasail|wfa` | Alignment method. |
| `--cache DIR` | Cache directory. |
| `--no-progress` | Suppress progress bars. |
| `--download-only` | Download and preprocess only. |
| `--auto-link` | Link metadata columns automatically. |
| `--skip-nx` | Exclude mutations containing `N` or `X`. |
| `--cols PROP=COL [PROP=COL ...]` | Map database properties to metadata columns. |
| `--auto-anno` | Run SnpEff annotation during import. |
| `--debug` | Keep additional debug files. |
| `--must-pass-paranoid` | Abort import if any sequence fails paranoid verification. |
| `--no-skip` | Reprocess samples that already exist in the database or cache. |
| `-t, --threads INT` | Number of worker threads. |
| `--db URL` | Backend API URL. |
| `--verbose` | Print verbose output. |

Pathogen guidance:

| Source | Pathogens |
|---|---|
| `rki` | `sars-cov-2` |
| `pathoplexus` | `sars-cov-2`, `rsv-a`, `rsv-b`, `mpox`, `hmpv`, `marburg`, `measles`, `ebola-zaire`, `ebola-sudan`, `west-nile` |

Examples:

```sh
# Import 1000 random SARS-CoV-2 samples from RKI with a cache directory
sonar-cli dataset import \
  --source rki \
  --pathogen sars-cov-2 \
  -r MN908947.3 \
  --sample-size 1000 \
  --cache ./my_cache

# Import 12 HMPV samples from Pathoplexus with annotation and 4 threads
sonar-cli dataset import \
  --source pathoplexus \
  --pathogen hmpv \
  -r NC_039199 \
  --sample-size 12 \
  --cache ./patho_cache \
  --auto-link \
  --auto-anno \
  -t 4

# Download MPOX data only
sonar-cli dataset import \
  --source pathoplexus \
  --pathogen mpox \
  -r NC_063383.1 \
  --sample-size 20 \
  --cache ./mpox_cache \
  --download-only
```

# Lineage Import

To check the current lineage we support, you can use the command `sonar-cli lineage list`

```
╒═════════════╤═════════════════════════════════════════════════╕
│ Pathogen    │ Full Name                                       │
╞═════════════╪═════════════════════════════════════════════════╡
│ SARS-CoV-2  │ Severe Acute Respiratory Syndrome Coronavirus 2 │
├─────────────┼─────────────────────────────────────────────────┤
│ RSV-A       │ Respiratory Syncytial Virus A                   │
├─────────────┼─────────────────────────────────────────────────┤
│ RSV-B       │ Respiratory Syncytial Virus B                   │
├─────────────┼─────────────────────────────────────────────────┤
│ flu-H3N2    │ Influenza A H3N2                                │
├─────────────┼─────────────────────────────────────────────────┤
│ flu-H1N1pdm │ Influenza A H1N1                                │
├─────────────┼─────────────────────────────────────────────────┤
│ flu-Bvic    │ Influenza B Victoria                            │
├─────────────┼─────────────────────────────────────────────────┤
│ flu-Byam    │ Influenza B Yamagata                            │
├─────────────┼─────────────────────────────────────────────────┤
│ mpox        │ Mpox (Monkeypox)                                │
╘═════════════╧═════════════════════════════════════════════════╛
```

`lineage import` imports lineage classification data. It does not accept `--db`.

```sh
sonar-cli lineage import -l test-data/sars-cov-2/lineages_test.tsv
```

Usage:

```sh
sonar-cli lineage import [-p SARS-CoV-2|Influenza|RSV] [-l FILE] [-o FILE] [--verbose]
```

Options:

| Option | Description |
|---|---|
| `-p SARS-CoV-2|Influenza|RSV` | Pathogen lineage source. |
| `-l FILE` | Local lineage file. |
| `-o FILE` | Write lineage output to a file. |
| `--verbose` | Print verbose output. |

# Tasks

Backend imports run asynchronously. Use `task` commands to inspect jobs.

```sh
sonar-cli task list
sonar-cli task show --jobid cli_ebea849a-15c6-4686-8431-244f1cfa5a77
sonar-cli task watch --jobid cli_ebea849a-15c6-4686-8431-244f1cfa5a77 --interval 5
```

Commands:

| Command | Options |
|---|---|
| `sonar-cli task list` | `[--db URL] [--verbose]` |
| `sonar-cli task show --jobid ID` | `[--db URL] [--verbose]` |
| `sonar-cli task watch --jobid ID` | `[--interval SECONDS] [--db URL] [--verbose]` |

# Info

`info show` displays information and statistics for the connected database.

```sh
sonar-cli info show
```

Usage:

```sh
sonar-cli info show [--db URL] [--verbose]
```

# Example Workflows

Full first-time setup:

```sh
sonar-cli reference add --genbank MN908947.3.gb

sonar-cli property add --name collection_date --dtype value_date --descr "Date sample was collected"
sonar-cli property add --name lineage --dtype value_varchar --descr "Pango lineage"
sonar-cli property add --name sequencing_tech --dtype value_varchar --descr "Sequencing technology"

sonar-cli lineage import -p SARS-CoV-2

sonar-cli sample import \
  -r MN908947.3 \
  --fasta sequences.fasta \
  --tsv metadata.tsv \
  --auto-link \
  --auto-anno \
  --cols name=ID \
  --cache ./cache \
  -t 8
```

Track a variant of concern:

```sh
sonar-cli sample match \
  -r MN908947.3 \
  --profile S:K417N S:N501Y \
  --lineage BA.2 \
  --with-sublineage \
  --collection_date 2022-01-01:2022-12-31 \
  --count
```

Import public data and monitor the backend job:

```sh
sonar-cli dataset import \
  --source pathoplexus \
  --pathogen rsv-a \
  -r AF013254 \
  --sample-size 500 \
  --auto-link \
  --auto-anno \
  --cols name=ID \
  --cache ./rsv_cache \
  -t 4

sonar-cli task watch --jobid cli_87321632-5e33-4768-83b6-42815ffc0f8a --interval 10
```

Clean up samples from a file:

```sh
sonar-cli sample delete --sample-file goodbye.txt --force
```

Verify database contents:

```sh
sonar-cli info show
sonar-cli reference list
sonar-cli property list
sonar-cli task list
```
