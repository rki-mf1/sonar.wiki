# By API client *([Insomnia](https://insomnia.rest/download))

Once you download and install the Insomnia API, we provide the JSON for import to the Insomnia program.
The JSON file is located under `sonar-backend/resource/` directory. In this example we use `Insomnia_2024-04-12.json` to import to the Insomnia.
| Example: once the JSON file is imported, it will look like the below|
|------------------------|
|<kbd><img src="https://github.com/rki-mf1/sonar-backend/assets/8342780/046620d1-0931-4010-9f6c-cec2613b60e9" height="300" width="600"></kbd>|
|Click the project and then look for [gbk_import] name on the left panel, and select it. In the center panel, select the multipart tab you will find the button to browse the reference GenBank file. (highlight with yellow)|
|<kbd><img src="https://github.com/rki-mf1/sonar-backend/assets/8342780/9c5fc4af-b37a-43ea-8043-fb65fd63a3e1" height="300" width="600"></kbd>|
| Browse a GenBank file and click the "Send" button.|
|<kbd><img src="https://github.com/rki-mf1/sonar-backend/assets/8342780/c4376c1e-389d-4d00-a885-6add3a63cca9" height="" width=""></kbd>|

# By sonar-cli
The add-ref subcommand is used to add reference genome sequences to the database. We have to provide --gb following the Genbank file.
```
sonar-cli add-ref --gb MN908947.3.gbk
```

Please visit [sonar-cli](https://github.com/rki-mf1/sonar-cli/wiki) for download and installation

# Reference Sequences

This is a collection of reference sequences that we use for testing our program, and it may require slight modifications or notes to make the sonar backend and its sonar ecosystem work.

## SARS‑CoV‑2
this step is very important, since [issues/2](https://github.com/rki-mf1/sonar-cli/issues/2), before starting the import process
the workaround on that is we have to delete the ID 1 in the gene_segment table.

To do this, login to the PostgreSQL database, and then execute the following PostgreSQL commands
```
# select database, this can be different from our example
\c covsonar
```
next, execute
```
DELETE FROM public.gene_segment WHERE id=1;
```
After this, everything works 

> [!NOTE]  
> We are working to resolve this issue, apologize and thank you for your understanding