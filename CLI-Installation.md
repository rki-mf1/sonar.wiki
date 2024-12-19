> [!NOTE]
> sonar-cli requires sonar-backend to function. Please visit [sonar-backend](https://github.com/rki-mf1/sonar-backend) for download and installation

# Sonar-cli Setup

## Download sonar-cli

```sh
https://github.com/rki-mf1/sonar-cli.git
cd sonar-cli
```

## Configuration

🤓 There is an "env.template" file in the root directory. This file contains variables that must be used in the program and may differ depending on the environment. Hence, The ".env.template" file should be copied and changed to ".env", and then the variables should be edited according to your system.

Create `.env` file
```sh
cp env.template .env
```
Example .env file :
```sh
# ------- Sonar-CLI -------
# SONAR BACKEND URL
API_URL = "http://127.0.0.1:8000/api"

# Size of the samples that are sent for hash checking over a network
CHUNK_SIZE = 10000

# For the size of samples annotated per worker, please take note of the following cautions:
# 1. Adjusting this variable requires consideration of available memory in your system.
# 2. Also this ANNO_CHUNK_SIZE number will be used to zip samples&vars per one file. (e.g., 250 samples&vars/zip file)
# We are currently exploring alternative solutions.
ANNO_CHUNK_SIZE = 250

# Logging for application
# DEBUG, INFO, WARNING, ERROR, CRITICAL
LOG_LEVEL=DEBUG

# ------- For Annotation Tool -------
# By default, we do not need to change the "ANNO_TOOL_PATH" and "ANNO_CONFIG_FILE" paths because we use conda to install SnpEff.
ANNO_TOOL_PATH=snpEff

# If you want to use a different version or configuration,
# please edit "ANNO_TOOL_PATH" and "ANNO_CONFIG_FILE" by providing the full path as the example below.
# ANNO_TOOL_PATH=/mnt/c/works/release/snpEff.jar
# ANNO_CONFIG_FILE=/path/to/snpEff.config

```

## SnpEff: configuration and custom database

### New, short instructions

```
$ cd sonar/apps/cli
$ mkdir -p data/MN908947.3
$ cp test-data/MN908947.nextclade.gb data/MN908947.3/genes.gbk
# This next line shouldn't be necessary but without it, snpEff will look in the conda dir for your data
$ cp $CONDA_PREFIX/share/snpeff-5.2-1/snpEff.config .
$ snpEff build -dataDir data -genbank -v MN908947.3 -nodownload
Picked up _JAVA_OPTIONS: -Xms128m -Xmx4g
00:00:00 SnpEff version SnpEff 5.2 (build 2023-09-29 06:17), by Pablo Cingolani
00:00:00 Command: 'build'
00:00:00 Building database for 'MN908947.3'
00:00:00 Reading configuration file 'snpEff.config'. Genome: 'MN908947.3'
00:00:00 Reading config file: <redacted>/snpEff.config
00:00:00 done
00:00:00 Chromosome: 'MN908947.3'       length: 29903
00:00:00 Create exons from CDS (if needed):
............00:00:00 Exons created for 12 transcripts.
[...]
00:00:00 Comparing Proteins...
        Labels:
                '+' : OK
                '.' : Missing
                '*' : Error
        ++++++++++++00:00:00

        Protein check:  MN908947.3      OK: 12  Not found: 0    Errors: 0       Error percentage: 0.0%
00:00:00 Saving database
00:00:00 Saving sequences for small chromosmes to file '<redacted>/data/MN908947.3/sequence.bin'
00:00:00 [Optional] Reading regulation elements: GFF
WARNING_FILE_NOT_FOUND: Cannot read optional regulation file '<redacted>/data/MN908947.3/regulation.gff', nothing done.
00:00:00 [Optional] Reading regulation elements: BED
00:00:00 Cannot find optional regulation dir '<redacted>/data/MN908947.3/regulation.bed/', nothing done.
00:00:00 [Optional] Reading motifs: GFF
WARNING_FILE_NOT_FOUND: Cannot open PWMs file <redacted>/data/MN908947.3/pwms.bin. Nothing done
00:00:00 Done
00:00:00 Done.
```
Now you should be able to use snpEff within sonar-cli.

### Old instructions

> [!NOTE] 
> If a SnpEff database is not available locally, snpEff will automatically download it by default. The downloaded database will be stored within the currently activated Python environment, such as "/miniconda3/envs/sonar-cli/share/snpeff-5.2-0/data". If we prefer to keep this default behavior, you can skip this section and [proceed to the next step](#install-application)

### However, if we want to store the SnpEff database elsewhere, please follow the steps below.

1. Configure SnpEff: there is a default configuration file that comes with snpEff that we will customize. First, make a copy of that example config file in the sonar-cli directory. Make sure you are in the desired directory and the sonar-cli conda environment is active, then run:

```sh
cp $CONDA_PREFIX/share/snpeff-5.2-0/snpEff.config .
```

Open the `snpEff.config` file, which will contain various configuration options. Look for the `data.dir` parameter and specify the path where you want to store the SnpEff databases. For example, if you want to store the databases under the `/mnt/data` directory,

```sh
# snpEff.config setting, example
data.dir = /mnt/data/
```
> [!IMPORTANT]  
> You need to make sure this directory exists, as snpEff will not create it for you.

2. Then we need to obtain the database for annotation. We will use `buildDbNcbi.sh` script, which is also inside our sonar-cli conda environment. Unfortunately, the snpEff command used in the script is not correct for the version of snpEff installed via conda, so we need to fix that first:

```sh
$ cp $CONDA_PREFIX/share/snpeff-5.2-0/scripts/buildDbNcbi.sh .
$ sed -i -e 's/^java -jar snpEff.jar/snpEff/' buildDbNcbi.sh
$ tail -n 4 buildDbNcbi.sh

# Build database
snpEff build -v $ID

```

Be sure that the line says "snpEff" and not something like "java -jar snpEff.jar ...".

Now, we can actually use the script to build a database. The command fetches the required data from the NCBI and generates the necessary database files for annotation.

```sh
# command
./buildDbNcbi.sh <genome accesion number>
# example
./buildDbNcbi.sh MN908947.3
```

3. After the buildDbNcbi command is done, **Do not forget to copy folder name "genome accession number" under the "data/" folder** to the designed path according to the "data.dir" variable (in snpEff.config)

In our case, for example:
```sh
mv data/MN908947.3 /mnt/data/
```

Refer to the [SnpEff documentation](https://pcingola.github.io/SnpEff/) for more details.

4. Finally, edit the ".env" file of sonar-cli; we provide the full path of snpEff.config in the ANNO_CONFIG_FILE variable within the ".env" file.
```sh
# example
ANNO_CONFIG_FILE=/path/to/snpEff.config
```

### In Case: Create a custom annotation database.
In this example, we create a snpEFf database using MN908947 nextclade version (see `test-date/MN908947.nextclade.gb`).

1. Begin by creating a folder named MN908947.3 within the directory `/mnt/snpeff_database/`.
Ensure that you place the Genbank file within this folder and rename it to **genes.gbk**

2. Next, open the snpEff.config file and add the following line at the bottom of the file:
```
# COVID19 Severe acute respiratory syndrome coronavirus 2 isolate Wuhan-Hu-1
MN908947.3.genome : COVID19 Severe acute respiratory syndrome coronavirus 2 isolate Wuhan-Hu-1
```
Remember to adjust the path in the configuration file to point to the location where the MN908947.3 folder is:
```sh
data.dir = /mnt/snpeff_database/
```
3. After configuring the snpEff.config file, proceed to build the database using the following command:
```sh
snpEff build -c snpEff.config -genbank  -v MN908947.3
```
> [!IMPORTANT]  
> Do not forget to edit the ".env" file of sonar-cli; we provide the full path of snpEff.config in the ANNO_CONFIG_FILE variable within the ".env" file.

## Install application

Create Python environment
```sh
conda create -n sonar-cli python=3.11 poetry snpeff mafft bcftools
conda activate sonar-cli
```
Navigate to the root directory of `sonar-cli`.
```sh
cd path/to/sonar-cli
```
Install the application using Poetry.
```sh
poetry install --only main
```
Verify the installation by checking the version.
```sh
sonar-cli -v
```
✅ Now, the sonar-cli is ready. ✅