Before we can start the import job, we have to use sonar-cli to preprocess a genomic sequence. 
please see [sonar-cli wiki page](https://github.com/rki-mf1/sonar-cli/wiki/Sonar%E2%80%90CLI-Commands) for more details in the processing sequence.

Here is a brief summary of the preprocessing sequence that can be executed using sonar-cli.
```
sonar-cli import -r MN908947.3 --fasta covid19.fasta --cache cache_folder/ -t 2 --method 1 --auto-anno
```
After completing sequence alignment, variant calling, and annotation, sonar-cli will send the processed samples to the sonar-backend, where they will be saved into the working directory specified in the .env file.

|Example of processed sample zip files are stored in a working directory at the provided path on the sonar-backend server|
| -------- |
| ![image](https://github.com/rki-mf1/sonar-backend/assets/8342780/c2958d8f-3c69-4caf-931d-b76959d3419c)|

# Manual trigger an import job.
> [!NOTE]  
> The job will import only samples, variants, and effects of the variants.

## Using command line to execute.

Run the following command to initiate the import manually:
```bash
python manage.py run_import_sample
```
Example output from sonar-backed:
```
--- running data entry for /mnt/c/works/tmp/sonar-backend/archive_data/temp/2024-04-12_12-12-59.206.b95654 ---
Sample: 50 files found
Annotation (vcfs): 0 files found
Batch size: 10
Total number of batches: 5
setting up sample import celery jobs..
import done in 0:00:05.524982
## Processing /mnt/c/works/tmp/sonar-backend/import_data/2024-04-12_12-12-59.629.935367.zip
## Unzip to /mnt/c/works/tmp/sonar-backend/archive_data/temp/2024-04-12_12-12-59.629.935367
--- running data entry for /mnt/c/works/tmp/sonar-backend/archive_data/temp/2024-04-12_12-12-59.629.935367 ---
Sample: 0 files found
Annotation (vcfs): 1 files found
Batch size: 10
Total number of batches: 1
setting up sample import celery jobs..
import done in 0:00:00.505337
```
Example output from celery workers:
```
[2024-04-12 12:28:40,887: INFO/ForkPoolWorker-2] Task rest_api.data_entry.sample_entry_job.process_annotation[879e16c1-3bb0-4db8-a909-d9b62e99cf0f] succeeded in 0.9298064000031445s: (True, None, None)
[2024-04-12 12:28:40,938: INFO/MainProcess] Task rest_api.data_entry.sample_entry_job.process_annotation[6ab41326-f041-41e7-b94e-ca0f528d887e] received
[2024-04-12 12:28:42,584: INFO/ForkPoolWorker-2] Task rest_api.data_entry.sample_entry_job.process_annotation[6ab41326-f041-41e7-b94e-ca0f528d887e] succeeded in 1.6456690999984858s: (True, None, None)
```
|When successfully completed without any errors, the imported sample zip files are stored in an archived directory. Otherwise, they will be stored in an error directory for reporting purposes|
| -------- |
| <kbd><img src="https://github.com/rki-mf1/sonar-backend/assets/8342780/770036c9-42ab-435a-b011-19f02fb46607" height="400" width="400"></kbd>|

## Using Django Admin page.
> [!NOTE] 
> To access the admin page, users need to create an admin account. This can be done by using the command `python manage.py createsuperuser`

After logging in, navigate to Django jobs (`http://localhost:8000/admin/django_apscheduler/djangojob/`) to view available jobs

> [!NOTE] 
> If you don't see any job listed in the panel, it means you have to run python manage.py runapscheduler via the command line first to start the job.

| Example |
| -------- |
| <kbd><img src="https://github.com/rki-mf1/sonar-backend/assets/8342780/7fdde785-8d95-41c0-af71-4e267d143f9c" height="300" width="600"></kbd>|
| After running the runapscheduler command, the job will be listed in the panel |
| <kbd><img src="https://github.com/rki-mf1/sonar-backend/assets/8342780/c4983473-4ddf-4321-a004-9ee8bb456fa3" height="300" width="700"></kbd>|

Afterward, you can select the **"data import"** job and choose **"Run the selected Django jobs"**, then click **"Go"** to initiate the job.
| Example |
| -------- |
|![image](https://github.com/rki-mf1/sonar-backend/assets/8342780/94440bd0-84f0-4d82-8321-dd939452935c)|


# Improt property/ or metadata of the samples

> [!NOTE]  
> Currently, the import process needs to be done separately after the samples are imported into the database. However, in the future, this process will be included as part of the import job itself.

This is the sonar-cli command that executes the import process.
```
sonar-cli import -r MN908947.3 --tsv covid19.meta.tsv --cols sample=ID sequencing_tech=SEQUENCING_METHOD zip_code=DL.POSTAL_CODE  collection_date=DATE_OF_SAMPLING lab=SL.ID sample_type=SEQUENCE.SAMPLE_TYPE sequencing_reason=SEQUENCE.SEQUENCING_REASON  lineage=LINEAGE_LATEST
``` 
please see [sonar-cli wiki page](https://github.com/rki-mf1/sonar-cli/wiki/Sonar%E2%80%90CLI-Commands) for more details