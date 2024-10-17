# API Basic Note
Thought?
* Common Request/Response Headers
* URL structure `https://api.xxxx.com/sonar/v1/table_name/function_name/`?
* Method `GET POST`
* Authentication `access_token`?

# API-Import process.
⚠️ The API design is based on the current code and old database schema.

## 1. **Get all reference accessions**
Retrieve all reference accessions from the database to check for their existence before performing alignment. 

[GET] Request URL example: `https://xxx/sonar/v1/reference/get_all/`

API JSON Response:
```json
{
    "status": "success",
    "message": "Data retrieved successfully",
    "data": {
        "references": ["MN908947.3", "NC_063383.1"],
    }
}
```

## 2. **Check sample data**
Send seqhash of the sample to be used for checking to exist in the database. 

[GET] Request URL example: `https://xxx/sonar/v1/sample/check_sample/{seqhash}`

API JSON Response:
```json
{
  "status":"success",
  "message":"Data retrieved successfully",
  "data":{
    "sample":{
        "id":31,
        "seqhash":"b92b28039df96a543e7b"
      }
  }
}
```

## 2.1 **Get sample data by name**
Get a sample to be used for checking existing in the database by name.

[GET] Request URL example: `https://xxx/sonar/v1/sample/get_data/{sample_name}` --> `sample_name="IMS-B44F7207A61D"` ?

API JSON Response:
```json
{
  "status":"success",
  "message":"Data retrieved successfully",
  "data":{
    "sample":
      {
        "id":31,
        "seqhash":"b92b28039df96a543e7b"
      }
  }
}
```

## 3. **Get Source data by reference accession**

[GET] Request URL example: `https://xxx/sonar/v1/element/get_element_data/{reference_accesion}/{type}`

API JSON Response:
```json
{
  "status":"success",
  "message":"Data retrieved successfully",
  "data":{
    "id":1,
    "molecule_id":1,
    "type":"source",
    "accession":"MN908947.3",
    "symbol":"MN908947.3",
    "description":"",
    "start":0,
    "end":29903,
    "strand":0,
    "sequence":"ATTAAAGGTTT....ATCTCT",
    "standard":1,
    "parent_id":0
  }
}
```
## 4. **Get alignment ID**

Example query: `SELECT id FROM alignment WHERE element_id =? AND seqhash =?;`

[GET] Request URL example: `https://xxx/sonar/v1/alignment/get_id/{seqhash}/{element_id}`?

API JSON Response:
```json
{
  "status":"success",
  "message":"Data retrieved successfully",
  "data":{
    "id":35
   }
}
```
Note/Thought: Making requests for a single ID at a time vs. Sending an array of IDs and returning all (a batch request)

## 5. **Get properties**:
Get all properties registered in the database.

[GET] Request URL example: `https://xxx/sonar/v1/property/get_all_properties/`

API JSON Response:
```json
{
  "status":"success",
  "message":"Data retrieved successfully",
  "data":{
    "property":[
      "DATE_OF_SAMPLING",
      "SEQUENCING_METHOD",
      "LINEAGE_LATEST"
    ]
  }
}
```

## 6. **Import variants**
⚠️ Note: right now, we have the version to import the variant (directly import from the `import_data` folder to the backend)
, so we might not need this API to send data.

Example var file.

```
C	9533	9534	T	MN908947.3	C9534T	nt
GAGAACGCA	28361	28370	 	MN908947.3	del:28362-28370	nt
G	29756	29757	N	MN908947.3	G29757N	nt
S	134	135	R	QHD43415.1	S135R	cds
R	559	560	H	QHD43415.1	R560H	cds
T	841	842	I	QHD43415.1	T842I	cds
F	3676	3677	 	QHD43415.1	del:3677	cds
```

[POST] Request URL example: `https:`
```json
{
  "data":{
    "algnid":35,
    "var":[
      {
        "original_sequence":"C",
        "start_position":9533,
        "end_position":9534,
        "mutated_sequence":"T",
        "reference":"MN908947.3",
        "mutation_name":"C9534T",
        "type":"nt"
      },
      {
        "original_sequence":"GAGAACGCA",
        "start_position":28361,
        "end_position":28370,
        "mutation_description":"del:28362-28370",
        "reference":"MN908947.3",
        "mutation_name":"del:28362-28370",
        "type":"nt"
      },
      {
        "original_sequence":"F",
        "start_position":3676,
        "end_position":3677,
        "mutation_description":"del:3677",
        "reference":"QHD43415.1",
        "mutation_name":"del:3677",
        "type":"cds"
      }
    ]
  }
}
```

API JSON Response:
```json
{
  "status":"success",
  "message":"Insert successfully"
}
```

## 7. **Import properties**

⚠️ Note: right now, we have the version to import the variant (directly import from the `import_data` folder to the backend)
, so we might not need this API to send data.

API JSON Response:
```json
{
  "status": "success",
  "message": "Insert successfully"
}
```

## 8.  **Import sample**: 
Insert sample to a database.

[POST] Request URL example: `https://xxx/v1/sample/insert_sample/`
```json
{
  "data":{
    "sample_name":"IMS-B44F7207A61D",
    "seqhash":"1a1f34ef4318911c2f98a7a1d6b7e9217c4ae1d1"
}
```

API JSON Response:
```json
{
  "status": "success",
  "message": "Insert successfully"
  "data":{
    "id":35 --> inserted ID
   }
}
```
## 9. **Import alignment**:
Insert alignment to a database.

[POST] Request URL example: `https:`
```json
{
  "data":{
    "sourceid":"",
    "seqhash":""
   }
}
```

API JSON Response:
```json
{
  "status": "success",
  "message": "Insert successfully"
  "data":{
    "id":35 --> inserted ID
   }
}
```

## 10. **Import SEQ hash**:
Inserts a hash of sequence into the database

[POST] Request URL example: `https://xxx/v1/sequence/insert_hash`
```json
{
  "data":{
    "seqhash": "1a1f34ef4318911c2f98a7a1d6b7e9217c4ae1d1"
}
```

API JSON Response:
```json
{
  "status": "success",
  "message": "Insert successfully"
}
```

## 11. **Get Molecule ID**

[GET] Request URL example: `https://xxx/sonar/v1/molecule/get_molecule_ID/{reference_accession}`

API JSON Response:
```json
{
  "status":"success",
  "message":"Data retrieved successfully",
  "data":{
    "reference_accession": "NC_063383.1",
    "id": 1
   }
}
```

# API-Import-Annotation process.
(Match command required)

## 1. Get all variants by `Sample ID` AND `Ref. Accession`.

[GET] Request URL example: `https://xxx/v1/variants/{ref_accession}/{sample_id}`

API JSON Response:
```json
{
  "status": "success",
  "data": {
    }
}
```

## 2. Get `get_element_ids` by reference_accession

[GET] Request URL example: `https://xxx/v1/elements/{ref_accession}/{type}` -> `https://xxx/v1/elements/MN908947.3/source` 

API JSON Response:
```json
{
  "status": "success",
  "data": {
    }
}
```

## 3. **Import annotated variants** 

⚠️ Note: right now, we have the version to import the variant (directly import from the `import_data` folder to the backend)
, so we might not need this API to send data.

Example `ann.tsv` file.

```
CHROM	POS	REF	ANN[*].ALLELE	ANN[*].EFFECT	ANN[*].IMPACT
MN908947.3	44	C	T	upstream_gene_variant	MODIFIER
MN908947.3	44	C	T	intergenic_region	MODIFIER
MN908947.3	241	C	T	upstream_gene_variant	MODIFIER
MN908947.3	241	C	T	intergenic_region	MODIFIER
MN908947.3	670	T	G	missense_variant	MODERATE
MN908947.3	1931	C	A	missense_variant	MODERATE
MN908947.3	2790	C	T	missense_variant	MODERATE
MN908947.3	2954	T	C	synonymous_variant	LOW
MN908947.3	3037	C	T	synonymous_variant	LOW
```

[POST] Request URL example: `https:`
```json
{
  "data":{
    "sample_name":"",
    "algnid":"",
    "sampleid":"",
    "var":[
      {
        "CHROM":"MN908947.3",
        "POS":44,
        "REF":"C",
        "ALT":"T",
        "EFFECT":"upstream_gene_variant",
        "IMPACT":"MODIFIER"
      },
      {
        "CHROM":"MN908947.3",
        "POS":44,
        "REF":"C",
        "ALT":"T",
        "EFFECT":"intergenic_region",
        "IMPACT":"MODIFIER"
      },
      {
        "CHROM":"MN908947.3",
        "POS":3037,
        "REF":"C",
        "ALT":"T",
        "EFFECT":"synonymous_variant",
        "IMPACT":"LOW"
      }
    ]
  }
}
```

API JSON Response:
```json
{
  "status": "success",
  "message": "Insert successfully"
}
```