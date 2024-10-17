Here is just a note for using Celery in sonar-backend project

**Please visit [Celery](https://docs.celeryq.dev/en/stable/index.html) for more detailed installation/instructions**


# Celery CLI

```
celery -A covsonar_backend worker --loglevel DEBUG --without-gossip --without-mingle --without-heartbeat -Ofair --concurrency=2 -E --max-tasks-per-child 2 --time-limit 120
```

## Workers

`--autoscale max, min` 1

command: `celery -A covsonar_backend worker --loglevel DEBUG -Ofair  --autoscale=5,0 -E --max-tasks-per-child 2 --time-limit 180`

`--concurrency=N` means you will have exactly N worker subprocesses for your worker instance (meaning the worker instance can handle N concurrent tasks).

command: `celery -A covsonar_backend worker --loglevel DEBUG -Ofair  --concurrency=2 -E --max-tasks-per-child 2 --time-limit 180 -n Bob`
  
# Mornitoring 

We use [Flower](https://flower.readthedocs.io/en/latest/) to monitor and manage Celery clusters. It provides real-time information about the status of Celery workers and tasks.

To enable communication between workers and the monitor tool, you have to allow `heartbeat`, for example command:
```
celery -A covsonar_backend worker --loglevel INFO -Ofair --concurrency=2 -E --max-tasks-per-child 2 --time-limit 120
```
then to start flower 
```
celery -A covsonar_backend flower --port=5555
```
Access the application: http://localhost:5555/

| Example Worker list|
| -------- |
|![image](https://github.com/rki-mf1/sonar-backend/assets/8342780/e870f1a1-7477-4c3c-8af9-6354297997ba)|


| Click Worker and see more detail|
| -------- |
|![image](https://github.com/rki-mf1/sonar-backend/assets/8342780/1e05f394-7999-4f45-9e90-c997eba7b463)|


| Example Task list|
| -------- |
|![image](https://github.com/rki-mf1/sonar-backend/assets/8342780/a792ff48-57cb-4930-885b-dc0ad9cac0ab)|



