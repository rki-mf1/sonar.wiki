We write everything down on this page related to the development, hoping it will be helpful or provide guidance.

🎏: ⚠️It is not the final version⚠️

# Note 

## sonar-cli structure.

* `sonar.py`:  the entry point for the program (python argument parser)
* `utils.py`: sonarUtils class used to perform operations of the tool (serving as controller)
* `align.py`: related to alignment tasks (e.g., MAFFT, EMBOSS Stretcher, Parasail)
* `basic.py`:  basic utility functions or fundamental components used in the program.
* `config.py`: configuration settings and parameters for the program.
* `cache.py`: deals with caching data (e.g., generate files, import data)
* `dbm.py`: interact (database operations) with a database management system.
* `logging.py`: manages logging instance (displays the recording of events and activities within the program)
* `utils_1.py`: additional utility functions


## Cache Directory
```
anno/ -->  use to keep annotated files.
- TQwOA.ann.tsv 
- VmYw.ann.tsv
```

```
error/ --> store information related to failed samples.
- D6181.error.original_sam.fa --> original sequence file
- D6181.error.restored_sam.fa --> restored sequence file
- D6181.error.var --> called variant file
```

```
ref/ --> Keep a reference file and its source
- MN908947.3.seq
- MN908947.3.lift
- MN908947.3.lcds
- 1.tt

```

```
samples/ --> store information (in dictionary format) that will 
be used during alignment, annotation, and import processes for each sample.
- MTE4Zg.sample 
- WRkZQ.sample

data example in dictionary 
{ "name": name, "sampleid": sampleid,
"refmol": refmol,  # from molecule table, moleculd accession
"refmolid": refmolid,  # from molecule table, moleculd id
 "source_acc": source_acc, "sourceid": sourceid,
"translationid": translation_id, "algnid": algnid,
"header": header, "seqhash": seqhash,
"seq_file": seqfile,"mafft_seqfile": mafft_seqfile,
"vcffile": vcffile,
"anno_vcf_file": anno_vcf_file,
"anno_tsv_file": anno_tsv_file,
"ref_file": reffile,
"tt_file": ttfile, "algn_file": algnfile,
"var_file": varfile,
"lift_file": liftfile,
"cds_file": cdsfile, "properties": properties,
        }
```

```
seq/ --> Keep an original sequence.
- M2QyNg.seq
- ZGIzNw.seq
```

```
var/ --> Keep a variant file.
- DA2OGNh.var
- TY4Yzd.var
```

## Pytest 

```
poetry run pytest --cov -n 2 --cache-clear --dist loadgroup -rfeP -x tests/
```

# TodoList
- [ ] Support slurm cluster? 
- [ ] scaling the alignment process (e.g., Ray libs)

