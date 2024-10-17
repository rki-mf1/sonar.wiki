# Setup in development/test mode

The setting and installation steps can vary depending on the user; this was just an example guideline.

The current version has been tested on the following system configurations:
* Ubuntu ^22.04
* Python ^3.11
* Django ^4.2.7
* PostgreSQL ^16
* Celery ^5.3.6

## Prerequisites

[Install Redis on Linux](https://redis.io/docs/install/install-redis/install-redis-on-linux/)
```bash
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
sudo apt-get update
sudo apt-get install redis-stack-server
```
Install PostgreSQL 16 using the following example command on Ubuntu/Debian systems: 
> [!TIP]
> Looking for a docker version to set up PostgreSQL?
> ```
> docker run  --name docker-postgres  -p 127.0.0.1:5432:5432 --env=POSTGRES_PASSWORD=123456 --env=POSTGRES_DB=covsonar --env=POSTGRES_USER=postgres --volume=/tmp/sonar/data-postgres:/var/lib/postgresql/data -d postgres:16.2
> ```
>; otherwise, continue the below steps.

```bash
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/postgresql.gpg
sudo apt update
sudo apt install postgresql-16 postgresql-contrib-16
```
Start the PostgreSQL service:
```bash
sudo service postgresql start
```
Check the version and ensure it's Postgresql 16
```bash
psql --version
#psql (PostgreSQL) 16.2 (Ubuntu 16.2-1.pgdg22.04+1)
```
Set up a username and password for PostgreSQL. 
1. Login and connect as the default user (postgres):
```bash  
sudo -u postgres psql 
```
2. Change the password:
```bash
postgres=# ALTER USER postgres PASSWORD '123456';
```
3. Create a new (clean & empty) PostgreSQL database (e.g., covsonar) 
```bash
postgres=# CREATE DATABASE covsonar;
```
Install the required dependencies: Python and Poetry.
```bash
#  Create a new Python environment with Conda:
conda create -n sonar-backend python=3.11 poetry
conda activate sonar-backend
```

## Install sonar-backend

1. Clone the Project:
```bash
git clone https://github.com/rki-mf1/sonar-backend.git
cd sonar-backend
```
2. Install Dependencies with Poetry:
```bash
poetry install
```

## Start sonar-backend
> [!NOTE]  
> In this setup, multiple terminal tabs are needed; each service (e.g., Redis, Djagon, Celery) runs on a different terminal window.

1. There is a "template.env" file in the root directory. This file contains variables that must be used in the program and may differ depending on the environment. Hence, The "template.env" file should be copied and changed to ".env", and then the variables should be edited according to your system.
```bash
cp template.env .env
```
Example inside of .env file
```bash
DEBUG=TRUE
ALLOWED_HOSTS=localhost,127.0.0.1,my-site.com,*
REDIS_URL=redis://127.0.0.1:6379/
SECRET_KEY="django-insecure-ixxtp)b-0*btccc*^(4$@lt2g*@rg6xxtea!x@vc0un)$xzren"
DATABASE_URL=postgres://postgres:123456@localhost:5432/covsonar?options=-c+search_path=public
SONAR_DATA_ENTRY_FOLDER="/mnt/import_data"
SONAR_DATA_PROCESSING_FOLDER="/mnt/processing_data"
SONAR_DATA_ARCHIVE="/mnt/archive_data"
SAMPLE_BATCH_SIZE=10
```
2. Start database migration (create the tables in the PostgreSQL)
 ```bash
python manage.py migrate
```
3. Start Redis server
```bash
redis-server
```
Example output:
```
4469:M 11 Apr 2024 22:03:03.516 * Increased maximum number of open files to 10032 (it was originally set to 1024).
4469:M 11 Apr 2024 22:03:03.516 * monotonic clock: POSIX clock_gettime
                _._
           _.-``__ ''-._
      _.-``    `.  `_.  ''-._           Redis 7.2.4 (00000000/0) 64 bit
  .-`` .-```.  ```\/    _.,_ ''-._
 (    '      ,       .-`  | `,    )     Running in standalone mode
 |`-._`-...-` __...-.``-._|'` _.-'|     Port: 6379
 |    `-._   `._    /     _.-'    |     PID: 4469
  `-._    `-._  `-./  _.-'    _.-'
 |`-._`-._    `-.__.-'    _.-'_.-'|
 |    `-._`-._        _.-'_.-'    |           https://redis.io
  `-._    `-._`-.__.-'_.-'    _.-'
 |`-._`-._    `-.__.-'    _.-'_.-'|
 |    `-._`-._        _.-'_.-'    |
  `-._    `-._`-.__.-'_.-'    _.-'
      `-._    `-.__.-'    _.-'
          `-._        _.-'
              `-.__.-'

4469:M 11 Apr 2024 22:03:03.517 * Server initialized
4469:M 11 Apr 2024 22:03:03.518 * Ready to accept connections TCP
```
4. Start [Celery](https://docs.celeryq.dev/en/v5.3.6/getting-started/introduction.html)
> [!NOTE]  
> If you do not specify in the .env file, the import_data folder will be created at the root level of the sonar backend by default.

> [!IMPORTANT]  
> 1. You have to provide the path to `covsonar_backend` folder (the easiest way is to run the command at the top level of `sonar-backend` directory.
> 2. You need to be in sonar-backend environment `conda activate sonar-backend`

Run the following command to start workers:
```bash
celery -A covsonar_backend worker --loglevel=info --without-gossip --without-mingle --without-heartbeat -Ofair --concurrency=2 -E
```
Example output
```
 -------------- celery@LAPTOP-QV8O47S8 v5.3.6 (emerald-rush)
--- ***** -----
-- ******* ---- Linux-5.15.146.1-microsoft-standard-WSL2-x86_64-with-glibc2.35 2024-04-11 20:51:38
- *** --- * ---
- ** ---------- [config]
- ** ---------- .> app:         covsonar_backend:0x7f0b6ea8f910
- ** ---------- .> transport:   redis://127.0.0.1:6379/0
- ** ---------- .> results:     redis://127.0.0.1:6379/0
- *** --- * --- .> concurrency: 2 (prefork)
-- ******* ---- .> task events: ON
--- ***** -----
 -------------- [queues]
                .> celery           exchange=celery(direct) key=celery
celery@LAPTOP-QV8O47S8 ready.
```
For more detailed information about Celery, please visit the official Celery website at https://docs.celeryproject.org/en/latest/.

> [!WARNING]  
> You might encounter the error message `PermissionError: [Errno 13] Permission denied:`. Please ensure that the working directory set in the `.env` file `(SONAR_DATA_ENTRY_FOLDER, SONAR_DATA_ARCHIVE, SONAR_DATA_PROCESSING_FOLDER)` has read and write permissions granted.

5. Start sonar-backend 
Begin with database migration (create the tables in the database)
```bash
python manage.py migrate
```
Example output:
```
  Applying rest_api.0048_lineage_lineagealias_delete_lineages_and_more... OK
  Applying rest_api.0049_alter_mutation_alt... OK
  Applying rest_api.0050_alter_sample_sequence... OK
  Applying rest_api.0051_importlog_delete_entereddata_alter_sample_sequence_and_more... OK
  Applying rest_api.0052_alter_mutation2annotation_alignment_and_more... OK
  Applying sessions.0001_initial... OK
```
Start the app scheduler, which then enables import jobs. It can be cancelled after running (Ctrl + C).
```bash
python manage.py runapscheduler
```
Start the server
```bash
python manage.py runserver
```
Example output
```
Django version 4.2.10, using settings 'covsonar_backend.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```
> [!TIP]  
> - `python manage.py createsuperuser` creates a user with full access to all db operations and to the admin page (http://127.0.0.1:8000/admin)

✅ Now, the sonar-backend is ready to accept connection from the frontend or sonar-cli tool. ✅

### Sublineage Search (optional, SARS-CoV-2 specific)

To enable a sublineage search for SARS-CoV-2, you must first import the Parent-Child relationship. Use the following command to download the latest version of lineages from [cov-lineages/pango-designation](https://github.com/cov-lineages/pango-designation/) and  import it into the database automatically:

```bash
python manage.py import_lineage
```

If you have a specific file from Pangoline that you manually downloaded, you can specify it using the following command:

```bash
python manage.py import_lineage --lineages test-data/lineages_2024_01_15.csv --alias-key test-data/alias_key_2024_01_15.json
```


--------------------------

# Setup with Docker

## Deploy sonar-backend for production
Deploy sonar-backend with Docker in Linux environment (⚠️Caution: not a final version)

Prerequisite is you have to [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

These commands and Docker files are tested on Docker version 25.0.2.

1. Build the sonar-backend image
```bash
docker build -t backend_dev:local -f Dockerfile .
```
2. Start Docker compose
```bash
docker compose -f "docker-compose-dev.yml" up  --build 
```
OR use -d to detach the command. For example:
```bash
docker compose -f "docker-compose-dev.yml" up --build -d
```
3. List the containers
```bash
docker ps
```
you should see something like:
```bash
CONTAINER ID   IMAGE                         COMMAND                  CREATED          STATUS          PORTS                            NAMES
efae00c34d0b   sonar-backend-backend-nginx   "/docker-entrypoint.…"   11 minutes ago   Up 11 minutes   80/tcp, 0.0.0.0:8000->8000/tcp   sonar-backend-backend-nginx-1     
d721ec159ec8   backend_dev:local             "python manage.py ru…"   11 minutes ago   Up 11 minutes   0.0.0.0:59571->9080/tcp          dev-covsonar-django
fbc301efe63d   postgres:alpine               "docker-entrypoint.s…"   11 minutes ago   Up 11 minutes   0.0.0.0:59574->5432/tcp          dev-covsonar-db
8b125b974c65   redis:7                       "docker-entrypoint.s…"   11 minutes ago   Up 11 minutes   127.0.0.1:6379->6379/tcp         dev-covsonar-cache
```
4. Start Database
```bash
docker compose -f docker-compose-dev.yml exec  dev-django python manage.py migrate
```

## Deploy sonar-backend with pre-built database for quickstart (used in GH action) (Linux environment)

```bash
docker compose -f "docker-compose.test-gh.yml" up  --build
```
Once the containers are up and running, you can access 
- sonar-cli reach the backend via http://127.0.0.1:8000/api
- http://127.0.0.1:8000/admin through a web browser (username:"note" password:"123456")
- http://localhost:5555 for monitoring workers (username:"note" password:"123456")

