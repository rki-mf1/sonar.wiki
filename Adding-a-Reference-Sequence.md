# Adding a Reference Sequence

Before importing any genomic samples, at least one reference genome must be registered in the database. This page explains how to add reference sequences using sonar-cli or via the REST API.

---

## Using sonar-cli (recommended)

The `reference add` command uploads a GenBank file to the backend and registers all replicons (segments) defined within it.

```bash
sonar-cli reference add --genbank MN908947.3.gbk
```

You can download GenBank files directly from NCBI:
- [How to download GenBank files from NCBI](https://ncbiinsights.ncbi.nlm.nih.gov/2017/05/08/genome-data-download-easy/)

After adding a reference, verify it was registered:

```bash
sonar-cli reference list
```

Example output:
```
╒══════╤═════════════╤═══════════════╤═════════════════════════════════════════════════╕
│   id │ accession   │ taxon         │ organism                                        │
╞══════╪═════════════╪═══════════════╪═════════════════════════════════════════════════╡
│    1 │ MN908947.3  │ taxon:2697049 │ Severe acute respiratory syndrome coronavirus 2 │
╘══════╧═════════════╧═══════════════╧═════════════════════════════════════════════════╛
```

---

## Single-segment vs Multi-segment references

**Single-segment genomes** (e.g., SARS-CoV-2, MPOX) use a standard GenBank file with one `LOCUS` entry:

```bash
sonar-cli reference add --genbank MN908947.3.gbk      # SARS-CoV-2
sonar-cli reference add --genbank NC_063383.1.gbk     # MPOX clade IIb
```

**Multi-segment genomes** (e.g., Influenza) are distributed across multiple GenBank files — one per segment. Provide all segment files in a single command:

```bash
# Influenza A H7N9 (8 segments)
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

The backend groups all provided replicons under a single reference entry.

---

## Removing a reference

```bash
sonar-cli reference delete -r MN908947.3
```

> **Warning:** Deleting a reference also removes all samples and alignments associated with it. Use `--force` to skip the confirmation prompt.

---

## Reference Sequences Used for Testing

The following GenBank files are included in the repository under `test-data/`:

| Pathogen | Accession | File |
|---|---|---|
| SARS-CoV-2 | MN908947.3 | `test-data/sars-cov-2/MN908947.3.ncbi.gb` |
| MPOX clade I | DQ011155 | `test-data/mpox/clade_I-DQ011155.gb` |
| MPOX clade IIb | NC_063383.1 | `test-data/mpox/clade-IIb-NC_063383.1.gb` |
| Ebola | NC_002549.1 | `test-data/ebola/NC_002549.1.gb` |
| HIV | NC_001802.1 | `test-data/HIV/NC_001802.1.gb` |
| RSV | AF013254 | `test-data/RSV/AF013254.gb` |
| Human Metapneumovirus | NC_039199 | `test-data/human-metapneumovirus/NC_039199.gb` |
| Influenza A | (multiple) | `test-data/influenza/influenza-A/` |
| Zika | NC_035889 | `test-data/zika/NC_035889.gb` |
| Yellow fever | AY640589.1 | `test-data/yellow-fever-virus/AY640589.1.gb` |
| Dengue | (multiple) | `test-data/dengue/` |
| Streptococcus pyogenes | GCA_900475035.1 | `test-data/streptococcus pyogenes/GCA_900475035.1.gb` |

---

## Via REST API

You can also upload a reference GenBank file directly to the backend:

```
POST /api/file_uploads/import_upload/
Content-Type: multipart/form-data

file: <path/to/reference.gbk>
```

See [[API Reference]] for authentication details and full endpoint documentation.