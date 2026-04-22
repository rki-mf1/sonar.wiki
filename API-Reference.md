# API Reference

The Sonar REST API is provided by the backend at `http://<host>/api/`. All endpoints follow REST conventions.


<!-- ## Authentication 

<!-- TODO: verify — confirm current authentication method (token, session, or none) 

The API currently uses session-based authentication. You can obtain a session token by logging in via the Django admin interface, or by POSTing credentials to the standard Django REST Framework auth endpoint.

For programmatic access, include the session cookie or use the token authentication header:
```
Authorization: Token <your-token>
```
 -->

## Base URL

All paths below are relative to the base URL:
```
http://<host>/api/
```

---

## Resources

### References

Manage reference genomes in the database.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/references/` | List all reference genomes |
| `GET` | `/api/references/get_all_references/` | Get all references (flat list) |
| `GET` | `/api/references/distinct_accessions/` | List distinct reference accession IDs |
| `POST` | `/api/file_uploads/import_upload/` | Upload a GenBank file to register a new reference |
| `DELETE` | `/api/references/delete_reference/` | Delete a reference and all associated data |
| `GET` | `/api/references/get_reference_file/` | Download the reference sequence file |

### Replicons

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/replicons/` | List all replicons (genome segments) |
| `GET` | `/api/replicons/distinct_accessions/` | List distinct replicon accession IDs |

### Genes

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/genes/` | List all genes |
| `GET` | `/api/genes/distinct_gene_symbols/` | List distinct gene symbols for a reference |
| `GET` | `/api/genes/get_gene_data/` | Get gene annotation data |

### Samples

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/samples/` | List samples (paginated) |
| `GET` | `/api/sample_genomes/genomes/` | Query samples with mutation profile filtering |
| `GET` | `/api/sample_genomes/match/` | Match samples by mutation profile and properties |
| `GET` | `/api/sample_genomes/get_sequence_data/` | Get sequence data for a sample |
| `POST` | `/api/sample_genomes/get_bulk_sequence_data/` | Get sequence data for multiple samples |
| `POST` | `/api/sample_genomes/delete_sample_data/` | Delete one or more samples |
| `POST` | `/api/sample_genomes/delete_sequence_data/` | Delete sequence (alignment) data |

### Properties

Sample metadata properties (custom fields).

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/properties/` | List all properties |
| `GET` | `/api/properties/get_all_properties/` | Get all properties with types |
| `GET` | `/api/properties/distinct_properties/` | Get distinct values for a property |
| `GET` | `/api/properties/distinct_property_names/` | List all property names |
| `POST` | `/api/properties/add_property/` | Add a new sample property |
| `POST` | `/api/properties/delete_property/` | Delete a property |

### Alignments

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/alignments/` | List alignments |
| `GET` | `/api/alignments/get_alignment_data/{seqhash}/{replicon_id}/` | Get alignment data by sequence hash and replicon |

### Lineages

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/lineages/` | List lineages |
| `GET` | `/api/lineages/distinct_lineages/` | List distinct lineage names |
| `GET` | `/api/lineages/full_lineages/` | Get full lineage hierarchy |
| `GET` | `/api/lineages/get_sublineages/` | Get sub-lineages for a given lineage |
| `PUT` | `/api/lineages/update_lineages/` | Update/refresh lineage data |

### Import Jobs

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/tasks/generate_job_id/` | Generate a new import job ID |
| `GET` | `/api/tasks/get_all_jobs/` | List all import job statuses |
| `GET` | `/api/tasks/get_files_by_job_id/` | Get file-level status for a specific job |
| `POST` | `/api/file_uploads/import_upload/` | Upload a processed ZIP file from sonar-cli |
| `POST` | `/api/file_uploads/start_file_import/` | Trigger the backend import job |

### Statistics and Plots

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/statistics/statistics/` | Get database statistics |
| `GET` | `/api/statistics/filtered_statistics/` | Get statistics filtered by reference/properties |
| `GET` | `/api/plots/plot_samples_per_week/` | Samples per calendar week |
| `GET` | `/api/plots/plot_grouped_lineages_per_week/` | Lineage distribution over time |
| `GET` | `/api/plots/plot_metadata_coverage/` | Metadata completeness plot |
| `GET` | `/api/plots/plot_custom/` | Custom property distribution plot |
| `GET` | `/api/plots/plot_custom_xy/` | Custom XY scatter plot |

### Database Info

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/database/` | Get database schema version and general info |

---

## Common Query Parameters

Many list endpoints support filtering and pagination:

| Parameter | Description |
|---|---|
| `reference` | Filter by reference accession ID or name |
| `page` | Page number for paginated results |
| `page_size` | Number of items per page |
| `ordering` | Sort results by field name |

---

## Import Workflow

The typical API flow when importing via the CLI is:

1. `GET /api/references/get_all_references/` — check which references exist
2. `GET /api/sample_genomes/get_sequence_data/` — check if sample already exists (by sample name)
3. `GET /api/alignments/get_alignment_data/{seqhash}/{replicon_id}/` — check alignment existence
4. `GET /api/properties/get_all_properties/` — retrieve property definitions
5. `GET /api/tasks/generate_job_id/` — obtain a job ID for the import
6. `POST /api/file_uploads/import_upload/` — upload compressed sample + variant + annotation ZIP
7. `POST /api/file_uploads/start_file_import/` — trigger backend processing
8. `GET /api/tasks/get_files_by_job_id/` — poll for job completion

For property-only imports, step 6 uploads a compressed TSV/CSV and mapping dict.

---

## Interactive API Explorer

When running in development mode (`DEBUG=TRUE`), the Django REST Framework browsable API is available at:

```
http://localhost:8000/api/
```

This provides an interactive HTML interface for exploring and testing all endpoints.

The Django admin interface is available at:
```
http://localhost:8000/admin/
```
