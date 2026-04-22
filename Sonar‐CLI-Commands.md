The table below shows the commands that can be used.

| Subcommand | Purpose                                                            |
|------------|--------------------------------------------------------------------|
| [import-dataset](#importing-public-datasets) | Download and import public pathogen datasets (RKI, Pathoplexus). |
| [import](#importing-genomes) | Import genome sequences and sample information into the database.   |
| [match](#matching-genomes) | Match genome sequences and sample information within the database.  |
| [add-ref](#adding-reference) | Add reference genome sequences to the database.                     |
| [delete-ref](#delete-reference) | Delete reference genome sequences from the database.              |
| [list-ref](#listing-reference) | List available reference genome sequences in the database.          |
| [list-prop](#listing-property) | List queryable properties in the database.   |
| [add-prop](#adding-property) | Add property key for storage and querying in the database.                 |
| [delete-prop](#deleting-property) | Delete properties in the database.          |
| [delete-sample](#deleting-sample) | Delete samples and associated information from the database. |
| [tasks](#tasks) | Use this command to query job status. |

> [!TIP]
>  To list all information about builtin commands `sonar-cli -h` 
>
>  To see subcommand arguments`sonar-cli <subcommand> -h`

# Adding Reference
The `add-ref` subcommand is used to add reference genome sequences to the database. We have to provide `--gb` following the Genbank file.
```sh
sonar-cli add-ref --gb MN908947.3.gbk
```
Please see [how to download genbank file](https://ncbiinsights.ncbi.nlm.nih.gov/2017/05/08/genome-data-download-made-easy/).


# Importing Genomes and Properties

The `import` subcommand uploads genome sequences and sample information into the backend and database.

> [!IMPORTANT] 
> The import command performs sequence alignment, annotates variants, and uploads results to the backend. It does not directly import to the database; the actual import needs to be triggered from the backend side.
>
>


You need to provide the reference accession ID using `-r ref-accession-ID` and specify the path to the FASTA file using `--fasta sequence. fasta`.
Example command:
```sh
sonar-cli import -r MN908947.3 --fasta covid19.fasta 
```

> [!TIP]
> We can use either accession ID or accession name in reference selection.
>```
>sonar-cli list-ref
>╒══════╤═════════════╤═══════════════╤═════════════════════════════════════════════════╕
>│   id │ accession   │ taxon         │ organism                                        │
>╞══════╪═════════════╪═══════════════╪═════════════════════════════════════════════════╡
>│    1 │ MN908947.3  │ taxon:2697049 │ Severe acute respiratory syndrome coronavirus 2 │
>╘══════╧═════════════╧═══════════════╧═════════════════════════════════════════════════╛
>```
> Provide ID (`sonar-cli match -r 1`) or full name of accession (`sonar-cli match -r MN908947.3`)


**By default**, The tool will use MAFFT as the alignment tool.
For preferring Parasail or WFA2 as the alignment tool:
```sh
# Parasail
sonar-cli import -r MN908947.3 --fasta covid19.fasta --method parasail
# WFA2
sonar-cli import -r MN908947.3 --fasta covid19.fasta --method wfa
```
The default behaviour creates a cache folder in the `tmp` directory. If you wish to reuse or store the cache elsewhere, specify `--cache`.
```sh
sonar-cli import -r MN908947.3 --fasta covid19.fasta --method mafft --cache cache_folder -t 2
```
The advantage of having a cache folder is that it allows a process to resume from where it was stopped without processing the samples already stored in the cache. However, if you want to replace the existing samples in the cache, use the command `--no-skip`.
```sh
sonar-cli import -r MN908947.3 --fasta covid19.fasta --method 1 --cache cache_folder --no-skip -t 2
```
In the example command, you probably notice `-t 2`; this parameter tells the program to perform multiprocessing during import, which includes the alignment process, variant annotation, and sending the results to the backend. The number may vary based on the available CPU and threads in the system.

More examples;
```
--no-upload           don't upload processed sample to sonar-backend
--no-skip             use '--no-skip' to not skip samples already existing in the database (default: (skip))
--skip-nx             exclude mutations containing N or X from being imported
--debug               save additional debug files to the cache directory
--must-pass-paranoid  abort import if any sequence fails the paranoid verification test
--no-progress         suppress progress bars during import
# for example
sonar-cli import -r MN908947.3 --fasta covid19.fasta --method mafft --cache cache_folder --no-skip -t 2 --no-upload
```  

### Import from Nextclade output

If you have already run [Nextclade](https://docs.nextstrain.org/projects/nextclade/en/stable/) externally, you can provide the JSON output directly:
```sh
sonar-cli import -r MN908947.3 --nextclade-json nextclade.json --tsv meta.tsv --auto-link
```

## Property Import

Use `--tsv` (for TSV format) or `--csv` (for CSV format) along with the path to the metafile to enable property import.
```sh
sonar-cli import -r MN908947.3 --tsv covid19.meta.tsv --cols sample=ID sequencing_tech=SEQUENCING_METHOD zip_code=DL.POSTAL_CODE  collection_date=DATE_OF_SAMPLING lab=SL.ID sample_type=SEQUENCE.SAMPLE_TYPE sequencing_reason=SEQUENCE.SEQUENCING_REASON  lineage=LINEAGE_LATEST 
```
As you can see, we defined `--cols sample=ID sequencing_tech=SEQUENCING_METHOD .....` to map the property name in the database and the column name in the file, which is **"property name in database = column name in metafile"**. This tells where the data will be stored in the database under the appropriate property name.

> [!TIP]
> We can provide one or more meta files `sonar-cli import -r MN908947.3 --tsv meta.part1.tsv meta.part2.tsv ....`

> [!TIP]
> Use `--auto-link` to link the header name automatically; however, the column name must be the same as the property name in the database.
> 
> To see all available options, `sonar-cli list-prop`

> [!CAUTION]
> The `--cols sample=..` is the reserved keyword that links data between the database and the input files. 🤨: please ensure the `--cols sample=..` is correctly referenced. If you have a different column name that references ID, please change it accordingly

## Enable annotation on variants.
Use `--auto-anno` to enable variant annotation.
```
sonar-cli import -r MN908947.3 --fasta covid19.fasta --tsv covid19.meta.tsv --cache cache_folder/ -t 2 --method 3  --auto-link --auto-anno
```

## Example Output from import:
```
Current version sonar-cli:1.0.0
Alignment Tool: WFA2-lib
Import mode: skip existing samples in the database and cache directory.
Auto-link is enabled, automatically linking columns in the file to existing properties in the database.
Displaying column-to-property mappings:

VERBOSE EURO <- euro

VERBOSE sample <- ID

--------
processing covid19.180.fasta... 100% [5.38M/5.38M, 00:00<00:00, 58.3Mbytes/s]
Sequence check usage time: 0:00:01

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
---- Done: 21.Aug 2024 13:54:50 ----
```
Output explanation:
1. The tool displays column-to-property mappings between the column names in the input file and the corresponding variables in the property table within the database.
2. The Sonar CLI version used is 1.0.0, and the alignment method/tool employed is WFA2-lib.
3. The import mode is set to skip existing samples in both the database and cache directory. This means that only new samples will be processed.
4. The total number of input samples is 180; however, some of these samples already exist in the database. As a result, only 98 samples need to be processed.
5. During the "Profiling sequences" step, the sequence alignment process begins.
6. The "Paranoid Check" step verifies the correctness of the called variants.
7. In the "Annotate samples" step, the tool begins the variant annotation process.
8. The "Sending samples/annotated variant" step involves compressing and transmitting the samples and annotated files to the sonar-backend.

> [!TIP]
> To see all available options `sonar-cli import -h`

# Matching Genomes
The `match` subcommand is used to match genome sequences and sample information within the database.

List all mutations: the match command will default get all mutation profiles from the database regardless of reference.
```sh
sonar-cli match -r MN908947.3
```

Stored genomes can be queried based on their mutation profiles and sample properties.
We follow the scientific notation for mutations. In the following table **REF** stands for the reference allele, **ALT** for the variant allele, **pos** for the affected reference position **(1-based)** or **start** and **end** for the affected reference range (1-based). **PROT** stands for a symbol of the respective gene product.

| mutation type     | nucleotide level                         | amino acid level                                     |
|-------------------|------------------------------------------|------------------------------------------------------|
| SNP               | *REFposALT* (e.g. A3451T)                | *PROT*:*REFposALT* (e.g. S:N501Y)                    |
| 1bp Deletion      | *del*:*pos* (e.g. del:11288)             | *PROT*:del:*pos* (e.g. ORF1ab:del:3001)              |
| multi-bp Deletion | del:*start*-*end* (e.g. del:11288-11300) | *PROT*:del:*start*-*end* (e.g. ORF1ab:del:3001-3004) |
| Insertion         | *REFposALT* (e.g. A3451TGAT)             | *PROT*:*REFposALT* (e.g. N:A34AK)                    |

Using the `--profile` to start matching with the condition of the mutation profile, for example;


SNP mutation
```sh
sonar-cli match -r MN908947.3 --profile S:E484K
```
1bp Deletion mutation
```sh
sonar-cli match -r MN908947.3 --profile del:11288
```
multi-bp Deletion mutation
```sh
sonar-cli match -r MN908947.3 --profile del:11288-11300
```
Insertion mutation         
```sh
sonar-cli match -r MN908947.3 --profile A28880AAAC
```
To optimize the accuracy of genome matching, multiple variant queries can be combined together with **AND**/**OR** operations. It is possible to combine a nucleotide, amino acid or mixed profile together, which means that matching genomes must have all those variations in common.

Search with **AND** (following the sample **--profile** argument)
```sh
# querying genomes carrying "Erik" (S:E484K) AND "Nelly" (S:N501Y) mutation
sonar-cli match -r MN908947.3 --profile S:E484K S:N501Y 
```
Search with **OR** (separate **--profile** argument)
```sh
# querying genomes carrying "Erik" (S:E484K) OR "Nelly" (S:N501Y) mutation
sonar-cli match -r MN908947.3 --profile S:E484K --profile S:N501Y 
```

> [!IMPORTANT]
> There are additional options to adjust the matching.
> 1. NOTE 📌: Any mutation can be negated by prefixing the notation with a **rooftop character (^)**. For example, *^A1345ATGC* only matches target genomes that do not carry this insertion.
> 2. (not work yet) NOTE 📌: Deletion notations are greedy by default. For example, the notation *del:12* corresponds to any deletion that affects reference position 12. To fix a position, an **equal sign (=)** can be prepended. For instance, the notation *del:=12* matches only 1bp deletions at reference position 12. Likewise, the notation *del:1500-=1505* matches deletions that span at least reference positions 1500 to 1505 and definitely terminate at position 1505.
> 3. NOTE 📌: By default, the IUPAC characters N (nucleotide level) and X (amino acid level) are interpreted as any polymorphism at the respective reference position. To explicitly search for N or X at specific ones, they use n or x (e.g. *T306n*).
> 4. NOTE 📌: To include non-informative variant alleles (N resp. X) in the returned genome profiles, use the `--showNX` option.

Example command:
```sh
sonar-cli match -r MN908947.3 --profile S:E484K ^A3451T --profile T306n --profile del:=1500-=1505 --showNX

# Get all alternative mutations (e.g., A173289T, A173289C, A173289G etc.) of 173289 position.
sonar-cli match -r MN908947.3 --profile A173289N

# Exact match of X or N , we use small x for AA and small n for NT
# This will match A17328N
sonar-cli match -r MN908947.3 --profile A173289n
```

> [!TIP]
> 🕯️: use `sonar match -h ` to see all available arguments.

> [!TIP]
> 🕯️: use `sonar-cli list-prop` to list all properties

To query property, we use the name as the argument option, for example, if the "genome_completeness" is stored in our database.
We can retrieve the information like this;
```sh
sonar-cli match -r MN908947.3 --genome_completeness "complete"
```

Combine mutation profile with sample property.
```sh
# Samples are collected on the first of May 2022
sonar-cli match -r MN908947.3 --profile A173289T --collection_date 2022-05-01
```

Matching genomes with specific IDs:
```sh
sonar-cli match -r MN908947.3 --sample ID-001 ID-001 ID-002
```
Based on the data types of the respective properties, different operators are allowed:
| operator | description                                           |valid data types     |
|----------|-------------------------------------------------------|---------------------|
| >        | larger than (e.g. >1)                                 | integer, float, date |
| <        | larger than (e.g. <1)                                 | integer, float       |
| >=       | larger than or equal to (e.g. >=1)                    | integer, float, date |
| <=       | smaller than or equal to (e.g. <=1)                   | integer, float, date |
| !=       | different than (e.g. !=1)                              | integer, float       |
| :        | range, *from*:*to* (e.g. 2021-01-01:2021-12-31)       | integer, float, date |
| ^        | not the same as (e.g. ^B.1.1.7)                       | text                |
| %        | wildcard standing for any character(s) (e.g. %human%) | text                |


**"NOT"** operator can also be used with property to negate/exclude or filter the result.
```sh
# get sequences aligned with NC_063383.1 and was not collected on 2022-01-01.
sonar-cli match -r MN908947.3--COLLECTION_DATE ^2022-05-01
```
More example on property match
```sh
# query with integer type
# by default we use = (equal) operator
sonar-cli match -r MN908947.3 --AGE 25
# However, if we want to query with comparison operators (e.g., >, !=, <, >=, <=)
# , just add " " (double quote) around values.
sonar-cli match -r MN908947.3 --AGE ">25"
sonar-cli match -r MN908947.3 --AGE ">=25" "<=30"  # AND Combination: >=25 AND <=30
sonar-cli match -r MN908947.3 --AGE "!=60"

# Seqeunce LENGTH in range
sonar-cli match -r MN908947.3 --LENGTH  10641:10658
# 10641, 10642, 10643, .... 10658

# Date Range
# Samples were collected in 2022
sonar-cli match -r MN908947.3 --COLLECTION_DATE 2022-01-01:2022-12-31

```

query with variant effect; use `--anno-type` and/or `--anno-impact`, for example;
```
sonar-cli match -r MN908947.3 --anno-impact HIGH --anno-type stop_gained --count
sonar-cli match -r MN908947.3 --anno-impact MODERATE  --age '>50' --count
sonar-cli match -r MN908947.3 --anno-impact HIGH  --profile C24503T --count
```
please see [Variant annotation details](https://pcingola.github.io/SnpEff/snpeff/inputoutput/#eff-field-vcf-output-files) for a list of effects

> [!Important]  
> 📌: Currently, we support lineage query of SARS-CoV-2 based on Pango nomenclature (https://cov-lineages.org/resources/pangolin.html), and the corresponding sub-lineages can be included when querying specific lineages by using `--with-sublineage`.
> ```sh
> # query genomes carrying "Erik" (S:E484K) mutation and NOT classified as B.1.1.7
> sonar-cli match -r MN908947.3 --profile S:E484K --lineage ^B.1.1.7
> # query genomes carrying "Erik" (S:E484K) mutation and classified as B.1.1.7 or any sub-lineage of B.1.1.7
> sonar-cli match -r MN908947.3 --profile S:E484K --lineage B.1.1.7 --with-sublineage
> ```

Modify output format:
| option             | description                                                            |
|--------------------|------------------------------------------------------------------------|
| `--count`            | count matching genomes only                                            |
| `--format {csv,tsv,vcf}` | output format (default: `tsv`; `vcf` outputs variant call format) |
| `--out-cols COL ...` | define columns to show (works only for tsv or csv output format; space-separated) |
| `--ex-anno`          | exclude annotation columns from output |
| `-o FILE`            | write the results to the specified file instead of displaying them on the screen |
| `--sample STR ...`   | limit results to specific sample IDs |
| `--sample-file FILE` | limit results to sample IDs listed in a file (one per line) |

By default, the command returns every property to the output file if a user needs to export only some particular columns. We can use `--out-cols` to include only specific properties/columns.

For Example:
```sh
# column names space-separated
sonar-cli match -r MN908947.3 --COLLECTION_DATE 2022-06-01 -o test.tsv --out-cols NUC_PROFILE AA_PROFILE COLLECTION_DATE
```
Export to CSV/TSV file
```sh
sonar-cli match -r MN908947.3 --profile G3120A --COLLECTION_DATE 2022-05-31 --format csv -o output_result.csv
```
`--count` to count the result of reference MN908947.3
```sh
sonar-cli match -r MN908947.3 --count
```

# Deleting Reference
The `delete-ref` subcommand is used to delete reference genome from the database.
```sh
sonar-cli delete-ref -r MN908947.3
```
Example Output:
```console
WARNING When the MN908947.3 is removed, all samples with this reference will also be removed.

WARNING If you need to import data again, you might have to rebuild a new cache directory.
Do you really want to delete this reference? [YES/NO]: YES

Start to delete....the process is not reversible.
8 alignments that are linked to the reference will also be deleted.

Reference deleted.
```
**🧐Note: you can include the `--force` option with the command to skip user confirmation.**

# Listing Reference
The `list-ref` is used to list available reference genomes in the database.

```sh
sonar-cli list-ref
```
Example Output:
```console
╒══════╤═════════════╤═══════════════╤═════════════════════════════════════════════════╕
│   id │ accession   │ taxon         │ organism                                        │
╞══════╪═════════════╪═══════════════╪═════════════════════════════════════════════════╡
│    1 │ MN908947.3  │ taxon:2697049 │ Severe acute respiratory syndrome coronavirus 2 │
╘══════╧═════════════╧═══════════════╧═════════════════════════════════════════════════╛
```

# Listing Property
The `list-prop` is used to list properties associated with samples in the database.

```sh
sonar-cli list-prop
```
Example Output:
```console
╒═════════════════════╤═══════════════╤════════════════════════════════════════╕
│ name                │ query_type    │ description                            │
╞═════════════════════╪═══════════════╪════════════════════════════════════════╡
│ collection_date     │ value_date    │ Collected date of sample               │
├─────────────────────┼───────────────┼────────────────────────────────────────┤
│ length              │ value_integer │ Length of sequence                     │
├─────────────────────┼───────────────┼────────────────────────────────────────┤
│ genome_completeness │ value_varchar │ Genome completeness (partial/complete) │
╘═════════════════════╧═══════════════╧════════════════════════════════════════╛
```

# Adding Property
The `add-prop` subcommand is used to add properties to the database.

The table below lists the supported data types.
data type      | description                                  | 
---------------|----------------------------------------------|
value_integer | property stores integers                     | 
value_float   | property stores decimal numbers              |
value_varchar | property stores text                         |
value_text     | property stores text (large amounts of textual data)  |
value_date    | property stores dates in the form YYYY-MM-DD | 
value_zip            | property stores zip codes                    |

The required arguments are listed below when we use `add-prop` command
* `--name`, name of sample property
* `--descr`, description of the new property
* `--dtype`, data type of the new property (see table above)
* `--default` _(optional)_, default value for the property
* `--subject` _(optional)_, attach to `sample` (default) or `variant`

Example Commands:
```sh
sonar-cli add-prop --name test-prop --descr "hello world" --dtype value_varchar
sonar-cli add-prop --name AGE --dtype value_integer --descr "age information"
# with a default value
sonar-cli add-prop --name genome_completeness --dtype value_varchar --descr "Genome completeness" --default "unknown"
```

Example Output:
```console 
Property added successfully

# confirm by sonar-cli list-prop command 

├─────────────────────┼───────────────┼────────────────────────────────────────┤
│ sample_type         │ value_varchar │                                        │
├─────────────────────┼───────────────┼────────────────────────────────────────┤
│ test-prop           │ value_varchar │ hello world                            │
╘═════════════════════╧═══════════════╧════════════════════════════════════════╛
```
> [!TIP]
> 🕯️: `sonar add-prop -h ` to see all arguments available.

> [!WARNING]  
> 📌: Property names must start with a letter and may only contain letters, numbers and underscores.

> [!CAUTION]
> 📌: **name** is a reserved keyword that cannot be used as a property name.

# Deleting Property
The `delete-prop` subcommand is used to delete properties in the database.

```sh
sonar-cli delete-prop --name test-prop  --force
```
Example Output:
```console
Do you really want to delete this property? [YES/no]: YES
Property deleted successfully
```
**Note: you can include the `--force` option with the command to skip user confirmation.**

# Deleting Sample
The `delete-sample` is used to delete sample and associated information from the database.

User provides a sample ID using the `--sample` option or combine multiple IDs together with a file name using the `--sample-file` option (one ID per line in a file).
```sh
sonar-cli delete-sample --sample IMS-10116-CVDP-77AB96B7-B9FB-46D6-B844-F9356151F2CA --sample-file goodbye.txt
```
Example Output:
```console
Are you sure you want to perform this action? [YES/NO]: YES
1 of 1 samples found and deleted.
```
**Note: you can include the `--force` option with the command to skip user confirmation.**

# Deleting Sequence

The `delete-sequence` subcommand removes sequences and their associated variant data from the database. Unlike `delete-sample`, it removes the sequence alignment data while preserving the sample record.

User provides sequence accession(s) using `--sequence` or from a file using `--sequence-file` (one accession per line).
```sh
sonar-cli delete-sequence --sequence SEQ-001 SEQ-002
sonar-cli delete-sequence --sequence-file sequences_to_remove.txt --force
```
Example Output:
```console
Are you sure you want to perform this action? [YES/NO]: YES
2 of 2 sequences found and deleted.
```
**Note: you can include the `--force` option with the command to skip user confirmation.**

# Import Lineage

The `import-lineage` subcommand uploads lineage classification data into the database. This enables lineage-based queries (e.g. `--lineage`) in the `match` command.

```sh
# Import latest SARS-CoV-2 lineage data (downloaded automatically)
sonar-cli import-lineage -p SARS-CoV-2

# Import from a local lineage file
sonar-cli import-lineage -p SARS-CoV-2 --lineage lineages.json

# Import for RSV
sonar-cli import-lineage -p RSV
```

| Argument | Short | Description |
|---|---|---|
| `--pathogen STR` | `-p` | Pathogen to import lineage for: `SARS-CoV-2`, `Influenza`, `RSV` (default: `SARS-CoV-2`) |
| `--lineage FILE` | `-l` | Path to a local lineage file; if omitted, the latest file is downloaded automatically |
| `-o FILE` | | Write lineage output to a file instead of the database |

# Info

The `info` subcommand displays information and statistics about the connected database, such as the number of samples, sequences, references, and properties currently stored.

```sh
sonar-cli info
```

# Tasks

To check a job status.

1. After sending the sample to the backend, the tool will generate jobID, and we will use this ID to track the job 
```
Alignment Tool: WFA2-lib
Import mode: skip existing samples in the database and cache directory.
processing covid19.180.fasta... 100% [5.38M/5.38M, 00:00<00:00, 44.3Mbytes/s]
Total input samples: 180
Total samples that need to be processed: 180
Profiling sequences... 100% [180/180, 00:55<00:00,  3.22seqs/s]
Paranoid Check... 100% [180/180, 00:00<00:00, 202.87samples/s]
Total passed samples: 180
Annotate samples... 100% [9/9, 00:31<00:00,  1.92s/chunks]
Sending sample/variant... 100% [9/9, 00:01<00:00,  6.33chunks/s]
Sending annotated variant... 100% [9/9, 00:00<00:00, 23.44chunks/s]
Job ID: cli_c7c5d993-52c4-4c52-a834-b3dd0f7dd593   <---------------------------------------------- this one
```

2. List all the jobs `sonar-cli tasks --list-jobs`
```
╒══════════════════════════════════════════╤═══════════╤═════════════════════╕
│ job_name                                 │ status    │ entry_time          │
╞══════════════════════════════════════════╪═══════════╪═════════════════════╡
│ cli_d6dc3cc7-769f-44d8-a7b2-e2a229a54134 │ Queued    │ 2024-04-30 10:23:33 │
├──────────────────────────────────────────┼───────────┼─────────────────────┤
│ cli_8ac7a13d-b5d8-4c42-bd97-8b4dbf100f29 │ Queued    │ 2024-04-30 10:32:22 │
├──────────────────────────────────────────┼───────────┼─────────────────────┤
│ cli_1d8198f0-04cb-4ac7-8bbd-b65241b6ee39 │ Completed │ 2024-04-30 12:23:43 │
├──────────────────────────────────────────┼───────────┼─────────────────────┤
│ cli_4df60561-8e9c-472c-b699-f9b1d337c896 │ Failed    │ 2024-04-30 10:36:11 │
├──────────────────────────────────────────┼───────────┼─────────────────────┤
│ cli_68537804-787a-4b4a-aa86-1410fd4b9549 │ Failed    │ 2024-04-30 11:17:52 │
├──────────────────────────────────────────┼───────────┼─────────────────────┤
│ cli_11368efa-2598-4d6a-955b-37bbeefac0d8 │ Completed │ 2024-04-30 13:07:20 │
├──────────────────────────────────────────┼───────────┼─────────────────────┤
│ cli_b895008f-50fc-4341-816e-edf574e19f16 │ Failed    │ 2024-04-30 11:46:29 │
├──────────────────────────────────────────┼───────────┼─────────────────────┤
│ cli_c7c5d993-52c4-4c52-a834-b3dd0f7dd593 │ Failed    │ 2024-04-30 13:17:40 │
╘══════════════════════════════════════════╧═══════════╧═════════════════════╛
```

3. query by job ID ` sonar-cli tasks --jobid cli_11368efa-2598-4d6a-955b-37bbeefac0d8`

```
+------------------------------------+-----------------------------------+
| file_name                          | status                            |
+====================================+===================================+
| 2024-04-30_13-07-20.833.041b60.zip | 'type': 'Sample',                 |
|                                    | 'updated': '2024-04-30 13:08:09', |
|                                    | 'success': True,                  |
+------------------------------------+-----------------------------------+
| 2024-04-30_13-07-20.858.265f1a.zip | 'type': 'Sample',                 |
|                                    | 'updated': '2024-04-30 13:08:28', |
|                                    | 'success': True,                  |
+------------------------------------+-----------------------------------+
| 2024-04-30_13-07-21.306.9caed5.zip | 'type': 'Sample',                 |
|                                    | 'updated': '2024-04-30 13:09:40', |
|                                    | 'success': True,                  |
+------------------------------------+-----------------------------------+
| 2024-04-30_13-07-21.333.f4ce13.zip | 'type': 'Sample',                 |
|                                    | 'updated': '2024-04-30 13:10:02', |
|                                    | 'success': True,                  |
+------------------------------------+-----------------------------------+
| 2024-04-30_13-07-21.853.51fe46.zip | 'type': 'Annotation',             |
|                                    | 'updated': '2024-04-30 13:10:44', |
|                                    | 'success': True,                  |
+------------------------------------+-----------------------------------+
| 2024-04-30_13-07-21.864.7b3c4a.zip | 'type': 'Annotation',             |
|                                    | 'updated': '2024-04-30 13:10:46', |
|                                    | 'success': True,                  |
+------------------------------------+-----------------------------------+
| 2024-04-30_13-07-22.001.0594ff.zip | 'type': 'Annotation',             |
|                                    | 'updated': '2024-04-30 13:10:47', |
|                                    | 'success': True,                  |

```

4. To perform checking periodically, we can use `background`
` sonar-cli tasks --jobid cli_87321632-5e33-4768-83b6-42815ffc0f8a background --interval 5` 
```
Print status only every fifth time to prevent too much output
Background command entered with interval 5 seconds.
Job is queued...
Job is queued...
Job is in progress...
Job is in progress...
Job is in progress...
Job is in progress...
Job is in progress...
Status: Completed
+------------------------------------+-----------------------------------+
| file_name                          | status                            |
+====================================+===================================+
| 2024-05-21_19-37-53.809.17e19f.zip | 'type': 'Sample',                 |
|                                    | 'updated': '2024-05-21 20:31:55', |
|                                    | 'success': True,                  |
+------------------------------------+-----------------------------------+
| 2024-05-21_19-37-54.427.70a81f.zip | 'type': 'Annotation',             |
|                                    | 'updated': '2024-05-21 20:32:00', |
|                                    | 'success': True,                  |
+------------------------------------+-----------------------------------+
```

---

# Importing Public Datasets

The `import-dataset` command downloads sequences and metadata from public sources and imports them into Sonar in one step, without needing to manually download files.

**Supported sources:**

| Source | `--source` value | Available pathogens |
|---|---|---|
| Robert Koch Institute (Germany) | `rki` | `sars-cov-2` (data from [Zenodo](https://doi.org/10.5281/zenodo.19594501)) |
| Pathoplexus | `pathoplexus` | `sars-cov-2`, `rsv-a`, `rsv-b`, `mpox`, `hmpv`, `marburg`, `measles`, `ebola-zaire`, `ebola-sudan`, `west-nile` |

**Usage:**

```sh
sonar-cli import-dataset --source SOURCE --pathogen PATHOGEN -r REFERENCE [options]
```

**Arguments:**

| Flag | Short | Description |
|---|---|---|
| `--source STR` | `-s` | Data source: `rki` or `pathoplexus` (required) |
| `--pathogen STR` | `-p` | Pathogen name (required) |
| `--reference STR` | `-r` | Reference accession already in the database (required) |
| `--sample-size INT` | | Number of samples to import; omit for all |
| `--method STR` | | Alignment method: `mafft` (default), `parasail`, `wfa` |
| `--cache DIR` | | Cache directory for downloaded data |
| `--auto-link` | | Auto-link column names to database properties |
| `--auto-anno` | | Enable SnpEff variant annotation |
| `--download-only` | | Download and preprocess only, skip database import |
| `--no-progress` | | Suppress progress bars |
| `-t INT` | | Number of parallel threads |

**Examples:**

```sh
# Import all SARS-CoV-2 sequences from RKI
sonar-cli import-dataset --source rki --pathogen sars-cov-2 -r MN908947.3

# Import 1000 random SARS-CoV-2 samples with cache
sonar-cli import-dataset --source rki --pathogen sars-cov-2 -r MN908947.3 \
  --sample-size 1000 --cache ./my_cache

# Import 12 HMPV samples from Pathoplexus with annotation and 4 threads
sonar-cli import-dataset --source pathoplexus --pathogen hmpv -r NC_039199 \
  --sample-size 12 --cache ./patho_cache --auto-link --auto-anno -t 4

# Download MPOX data only (do not import into database)
sonar-cli import-dataset --source pathoplexus --pathogen mpox -r NC_063383.1 \
  --sample-size 20 --cache ./mpox_cache --download-only
```

> [!TIP]
> Use `sonar-cli import-dataset -h` to see all available arguments.

---

# Use Cases

The following examples cover common real-world workflows.

---

## Use Case 1: Full First-Time Setup Pipeline

Add a reference genome, set up required properties, then import sequences with metadata and variant annotation.

```sh
# 1. Add SARS-CoV-2 reference genome
sonar-cli add-ref --gb MN908947.3.gb

# 2. Add properties that are not in the database yet
sonar-cli add-prop --name collection_date --dtype value_date --descr "Date sample was collected"
sonar-cli add-prop --name lineage --dtype value_varchar --descr "Pango lineage"
sonar-cli add-prop --name sequencing_tech --dtype value_varchar --descr "Sequencing technology"

# 3. Import lineage data to enable lineage-based queries
sonar-cli import-lineage -p SARS-CoV-2

# 4. Import sequences and metadata with annotation enabled
sonar-cli import -r MN908947.3 \
  --fasta sequences.fasta \
  --tsv metadata.tsv \
  --auto-link \
  --auto-anno \
  --cols name=ID \
  --cache ./cache \
  -t 8
```

---

## Use Case 2: Resume an Interrupted Import

If a large import was stopped (e.g. due to network timeout), resume from the cache without reprocessing already-completed samples.

```sh
# Re-run with the same cache directory — already-processed samples are skipped automatically
sonar-cli import -r MN908947.3 \
  --fasta large_sequences.fasta \
  --tsv metadata.tsv \
  --auto-link \
  --cols name=ID \
  --cache ./cache \
  -t 8
```

To force reprocessing of all samples (overwrite existing cache and database entries):
```sh
sonar-cli import -r MN908947.3 --fasta large_sequences.fasta --cache ./cache --no-skip -t 8
```

---

## Use Case 3: Surveillance — Track a Variant of Concern

Query all samples carrying the key mutations of a specific variant, optionally restricting to a lineage and a time window.

```sh
# All samples with Omicron spike mutations S:K417N AND S:N501Y collected in 2022
sonar-cli match -r MN908947.3 \
  --profile S:K417N S:N501Y \
  --COLLECTION_DATE 2022-01-01:2022-12-31 \
  --count

# All samples classified as BA.2 or any sub-lineage, exported to TSV
sonar-cli match -r MN908947.3 \
  --lineage BA.2 \
  --with-sublineage \
  --format tsv \
  -o BA2_samples.tsv
```

---

## Use Case 4: Filter by Annotation Effect

Find samples with high-impact mutations (e.g. stop-gain or frameshift) in a specific gene.

```sh
# Count samples with any HIGH-impact mutation
sonar-cli match -r MN908947.3 --anno-impact HIGH --count

# List samples with a stop_gained mutation and export to CSV
sonar-cli match -r MN908947.3 \
  --anno-impact HIGH \
  --anno-type stop_gained \
  --format csv \
  -o stop_gained_samples.csv

# HIGH-impact mutations in samples older than 50 years
sonar-cli match -r MN908947.3 --anno-impact HIGH --AGE ">50" --count
```

---

## Use Case 5: Export a Custom Subset of Columns

Export only the columns needed for a downstream analysis tool.

```sh
sonar-cli match -r MN908947.3 \
  --COLLECTION_DATE 2022-01-01:2022-06-30 \
  --lineage BA.1 \
  --with-sublineage \
  --out-cols sample NUC_PROFILE AA_PROFILE COLLECTION_DATE lineage \
  --format tsv \
  -o omicron_BA1_H1_2022.tsv
```

---

## Use Case 6: Import Only Metadata (No Sequences)

Update or add sample metadata without re-running alignment — useful after receiving new lab data.

```sh
sonar-cli import -r MN908947.3 \
  --tsv updated_metadata.tsv \
  --cols sample=SAMPLE_ID collection_date=DATE sequencing_tech=PLATFORM \
  --no-upload
```

> [!NOTE]
> `--no-upload` prevents uploading to the backend while still processing the metadata file locally.

---

## Use Case 7: Query Samples by Multiple Property Filters

Combine property filters to narrow down a cohort.

```sh
# Samples from patients aged 18–65, collected in 2023, sequenced on Illumina
sonar-cli match -r MN908947.3 \
  --AGE ">=18" "<=65" \
  --COLLECTION_DATE 2023-01-01:2023-12-31 \
  --SEQUENCING_TECH "%Illumina%" \
  --count

# Samples of length between 29000 and 29903 bp, excluding lineage B.1.1.7
sonar-cli match -r MN908947.3 \
  --LENGTH 29000:29903 \
  --lineage ^B.1.1.7
```

---

## Use Case 8: Import Public Data and Monitor Job

Import RSV-A samples from Pathoplexus and monitor the backend processing job.

```sh
# Import 500 RSV-A samples with annotation
sonar-cli import-dataset \
  --source pathoplexus \
  --pathogen rsv-a \
  -r AF013254 \
  --sample-size 500 \
  --auto-link --auto-anno \
  --cols name=ID \
  --cache ./rsv_cache \
  -t 4
# The import command will print a Job ID at the end, e.g.:
# Job ID: cli_87321632-5e33-4768-83b6-42815ffc0f8a

# Monitor the job every 10 seconds until completion
sonar-cli tasks --jobid cli_87321632-5e33-4768-83b6-42815ffc0f8a background --interval 10
```

---

## Use Case 9: Clean Up — Delete Samples from a List

Remove a batch of samples whose IDs are stored in a file.

```sh
# goodbye.txt contains one sample ID per line
sonar-cli delete-sample --sample-file goodbye.txt --force
```

To interactively confirm before deletion:
```sh
sonar-cli delete-sample --sample-file goodbye.txt
```

---

## Use Case 10: Verify Database Contents After Import

After an import, confirm what was stored and check job statuses.

```sh
# Show database stats (sample count, references, etc.)
sonar-cli info

# List all references currently in the database
sonar-cli list-ref

# List all queryable properties
sonar-cli list-prop

# Check all recent import jobs
sonar-cli tasks --list-jobs
```
