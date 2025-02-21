We use different test data:

**Testing the cli working with the backend**
We use following data to generate a sql dump (apps/backend/conf/initdb-test/dump-sonar-12-test-db.sql), that is loaded into the test docker container database
- sample set: test-data/sars-cov-2/SARS-COV-2_12.tsv.xz 
- meta-data set: test-data/sars-cov-2/SARS-COV-2_12.tsv.xz
- lineage set: test-data/sars-cov-2/lineages_test.tsv

To regenerate this sql dump go to test-data/scripts and execute `./generate_test_sql_dump.sh`

**Big and Small Test Data Sets (json fixtures) for initializing the backend container with data using the clean-dev scripts**
The json fixtures for initialization of the database are located here: backend/rest_api/fixtures/test_data_10.json or backend/rest_api/fixtures/test_data_1000.json. 
Data used for generating the jsons:
- sample set: test-data/sars-cov-2/SARS-COV-2_10.fasta.xz OR test-data/sars-cov-2/SARS-COV-2_1000.fasta.xz 
- meta-data set: test-data/sars-cov-2/SARS-COV-2_10.tsv.xz OR test-data/sars-cov-2/SARS-COV-2_1000.tsv.xz 
- lineage set: test-data/sars-cov-2/lineages_test.tsv

To regenerate a small test set go to test-data/scripts and execute `./generate_fixture_data.sh 10`
For the large test set: `./generate_fixture_data.sh 1000`