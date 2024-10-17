# Overview

Importing sequences into sonar is one of it's most fundamental features. Because we are often working with very large sets of sequences, with frequent updates that are delivered as large data sets which include both the old and new sequences, we have to be careful to make the import process as efficient in terms of CPU, memory, and disk space, and also allow us to take advantage of parallel processing.

## Goals

- avoid keeping the full set of sequences that will be imported in memory
- avoid writing to disk as much as possible
- enable processing to be done in parallel both within a single large server, or across multiple servers in a cluster
- skip expensive alignment and post processing for sequences that are already in the database

## High level import process of covsonar 1 and 2

- Read in the sequence(s)
  - Normalize the characters (uppercase, U -> T, remove deletions [.-], check for non-UIPAC characters)
  - Ensure the sequence is not already in the database (sample name and sequence are already there)
  - If it is, put the sample into the database, and link to the existing sequence
  - If seqhash is not in the database, write out a fasta file + create a sample file
- Create the cache
  - Write all sample files, sequences that need their profiles to ge generated to disk, reference fasta+gff, etc
- Calculate DNA mutation profile (in parallel w/ mpire)
  - Align to the reference
  - Use alignment to calculate DNA mutations
  - Use DNA mutation set to calculate AA profile using “lift over” (+gff?)
  - Write the above to disk, in the cache (to a “variant file”)
- Do the import into the database
  - Write all seqhashes and link to the samples
  - Write all mutations to the database
  - Write all metadata to the database
- Paranoid tests
  - Inserts the mutations from the database into the reference sequence, and compares the result with the seqhash → Ok? Then import was successful

A simple import process steps:
```mermaid
flowchart TD;
    A1["Load Sequence *.fasta"]-->B;
    A2["Load Properties/Meta information *.tsv/.csv"]-->B[" Read in the sequence(s) -> normalize NT characters and check exisiting of seqeunce and sample
    Preprocess on metadata file -> check and map header (between column in a file and property table)
    Create cache dir. -> generate reference.lcds/.lift/.seq (.pickle type) -> write seq./sample under cache dir.
"];
    B-->C["Perform alignment (e.g., Parasail)"]
    C-->D["Extract variants and then write them to .var file"]
    D-->E[("Import variants to database")]
    E-->F["Start paranoid test"]
    F-->G[("Import properties to database")]
```

## Proposed import process

### High level import process

1. User runs the import command via the command line (e.g. `sonar-cli import --fasta input.fasta`)
1. Fetch from the database:
   - the reference genome sequence (fasta)
   - the reference genome annotation (gff)
   - the currently selected mapping method and settings for that mapper
1. Iterate over the input fasta file one sequence at a time:
   - preprocess the sequence (uppercase, U -> T, remove gaps [.-])
   - calculate seqhash
   - check if seqhash exists in database OR is identical to a previously processed sequence in file we are importing -> Yes? Skip alignment subprocess
   - enqueue for alignment subprocess, which can happen in parallel
1. Run "Alignment subprocess" in n parallel jobs, distributed across several servers and using many cores
1. When all subprocesses are complete, in one transaction move all data in the temporary table(s) into the real tables. If a seqhash was in the database or already processed, but the sample name is NOT in the database, then add an entry for the sample and link it to the existing seqhash. Optionally: insert all metadata in the same transaction.
1. Return SUCCESS

### Alignment subprocess:

input:
- the reference genome sequence (fasta)
- the reference genome annotation (gff)
- the currently selected mapping method and settings for that mapper
- connection information for a temporary database to store results

output:
- return code (SUCCESS or FAILURE), and if SUCCESS add to the **temporary database**:
  - DNA profile
  - AA profile
  - SNPeff results

1. if needed by aligner: write reference and query fasta to temporary directory on disk
1. do alignment
1. clean up temp dir: delete fasta files and any output from the alignment process
1. if aligner doesn't return a cigar string, convert alignment to a cigar string
1. use cigar string to calculate DNA profile
1. do paranoid test using DNA profile -> if fail, abort and return FAILURE
1. use DNA profile and annotation to calculate AA profile
1. use DNA profile, convert to VCF and run SNPeff
1. in one transaction: insert DNA profile, AA profile and SNPeff results into the temporary database, return SUCCESS



# Sonar Cli Tool

## Import process overview from sonar-cli tool

```mermaid
sequenceDiagram
    participant Sonar-Cli
    participant Cache-Dir
    participant Backend

    note over Sonar-Cli: command "sonar-cli import -r MN908947.3 --fasta covid19.fasta --tsv covid.tsv"
    Sonar-Cli->>Sonar-Cli: Argument parser check 
    Sonar-Cli->>+Backend: Get reference genome
    Backend-->>-Sonar-Cli: Distinct accessions
    Sonar-Cli->>Sonar-Cli: Reference check
    note right of Sonar-Cli: Cache Setup
        Sonar-Cli->>+Cache-Dir: Initialize cache
        Sonar-Cli->>Backend: Get Molecule/replicon  data (exp. MN908947.3)
        Backend-->>Sonar-Cli:  Molecule/replicon data that belongs to the reference.
        Sonar-Cli->>Cache-Dir: Create cache object (e.g., create cache directory, reference data)
        Cache-Dir->>-Sonar-Cli: Return cache object
    
    note right of Sonar-Cli: Import Fasta

        loop Process fasta entry

            Sonar-Cli->>Sonar-Cli: Create seqhash and related data.

            Sonar-Cli->>Backend: get sample by "sample name"
            Backend-->>Sonar-Cli: Return sample id, seqhash
            note left of Cache-Dir: Can we reuse refmol?
            Sonar-Cli->>Backend: get source by replicon_id
            Backend-->>Sonar-Cli: Return replicaon data
            Sonar-Cli->>Backend: get alignment by seqhash and replicon_id
            Backend-->>Sonar-Cli: Return aligment id
            Sonar-Cli->>Cache-Dir: Create sample files
        
        end

        loop Multiprocessing
            Sonar-Cli->>Sonar-Cli: Aligment
            Sonar-Cli->>Sonar-Cli: Variant calling
            Sonar-Cli->>Cache-Dir: Write Var.files
            Sonar-Cli->>Sonar-Cli: Paranoid Test
        end

        Cache-Dir-->> Sonar-Cli: Return passed samples
        
        loop Multiprocessing
            Sonar-Cli->>Sonar-Cli: Variant Annotation
            Sonar-Cli->>Cache-Dir: Write Anno.files
        end
        Cache-Dir-->>Sonar-Cli: Return
    
        Sonar-Cli->>Sonar-Cli: Compress sample, var and tsv/csv file

        Sonar-Cli->>Backend: Send zip file
        Backend->>Backend: open zip file and write files to disk
        Backend-->>Sonar-Cli: Respond "OK"

    note right of Sonar-Cli: Import Property

        Sonar-Cli->>Backend: Send mapping dict. and  tsv/csv file
        Backend->>Backend:  write file to disk
        Backend-->>Sonar-Cli: Respond "OK"

```

## Notes/Questions/Thoughts
1. What about API security?
2. MPIRE is incompatible with SLURM clusters; consider using other parallel computing tools.
3. Currently, we use the scheduler to import FASTA files.
4. Regarding Property import, we also want to switch to using the scheduler for importing.

## Problems
1. Github issue: [#2](https://github.com/rki-mf1/sonar-cli/issues/2)
2. 

## ToDoList

1. Testing (currently, we only test on a local machine).
2. Clean up the code.
3.

