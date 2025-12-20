*Workflow* is an ordered sequence of tasks. The can be *scheduled* or *triggered*.

*Airflow* is a platform to create, plan and manage workflows (in Python).
Workflows in *Airflow* are called **DAG**s. Database server is also needed to manage the DAGs.

**Virtual environment**
1. Creating: `python -m venv venv`
2. Activating: `source venv/bin/activate`

### Installing Airflow
To install Airflow, use this command:
```
pip install apache-airflow graphviz # uses SQLite
pip install "apache-airflow[postgres]" graphviz # uses Postgres (more robust)
```

==Note on using Airflow with Postgres==
We have to start it through Docker composition.
```
services:
 postgres:
 image: postgresql:16
 volumes:
	 - db:/var/lib/postgresql/data
 ports:
	 - 5432:5432
 environment:
	 - POSTGRESQL_PASSWORD=secret- POSTGRESQL_DATABASE=airflow- POSTGRESQL_USERNAME=airflow
 restart: always
 healthcheck:
	 test: ["CMD", "pg_isready", "-U", "airflow"]
	 interval: 10s
	 retries: 5
	 start_period: 5s
 volumes:
 db:
```
On the control node we also need package for Python - Postgres communication:
```
pip install psycopg2-binary asyncpg
```
==.........................................................................................................................................................==


To check the version and create an *airflow directory*:
```
airflow version
```

Run Airflow:
```
airflow standalone
```

*Password* is located in the `simple_auth_manager_passwords.json.generated` file.

Airflow workflows consist of *operators*. ==Each operator should perform ONE task.===