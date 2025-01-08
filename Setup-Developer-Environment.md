### **Setup Developer Environment**

This guide outlines how to set up your local development environment for Endar. Please report any issues you may experience during the setup process.

##### **Prerequisites**

- Python 3.8+
- Docker
- Docker Compose
- Git

⚠️ Notice: Endar is currently only supported on Debian and Ubuntu. Support for other operating systems may be added in future releases.

##### **Step 1: Clone the Repository**

```bash
git clone https://github.com/queball1999/endar.git
cd endar
```

##### **Step 2: Create a Virtual Environment**

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

##### **Step 3: Install Dependencies**

```bash
pip install -r requirements.txt
```

\*If you experience issues during this step, see known errors section below.

##### **Step 4: Configure Environment Variables**

Environment variables are critical for configuring the application for different environments such as development, testing, and production. Ensure you have the correct `.env` file for your use case.

**Production**

Example `.env.prod` File:

```bash
FLASK_ENV=production
DEBUG=False
SQLALCHEMY_DATABASE_URI=postgresql://db1:db1@postgres_db/db1
DEFAULT_EMAIL=admin@example.com
DEFAULT_PASSWORD=admin
SECRET_KEY=prod_secret_key
```

**Development**

Example `.env.dev` File:

```
FLASK_ENV=development
DEBUG=True
SQLALCHEMY_DATABASE_URI=postgresql://db1:db1@postgres_db/dev_db1
DEFAULT_EMAIL=admin@example.com
DEFAULT_PASSWORD=development
SECRET_KEY=dev_secret_key
```

**Testing**

Example `.env.test` File:

```bash
FLASK_ENV=testing
TESTING=True
SQLALCHEMY_DATABASE_URI=postgresql://db1:db1@postgres_db/test_db1
SECRET_KEY=test_secret_key
DEFAULT_EMAIL=admin@example.com
DEFAULT_PASSWORD=test_admin
WTF_CSRF_ENABLED=False
```
##### **Step5: Build Docker Image**

You will likely need to build the endar_server image locally as we are not ready to release image on docker hub. To do so, run the following command:

```
docker build --tag endar_server .
```

##### **Step 6: Start Docker Containers**

**Production**

Use the `docker-compose` command to spin up the production environment:

```
docker-compose --env-file .env.prod -f docker-compose.yml up -d
```

**Development**

Use the `docker-compose` command to spin up the development environment:

```
docker-compose --env-file .env.dev -f docker-compose.yml -f docker-compose.dev.yml up -d
```

**Testing**

Use the `docker-compose` command to spin up the testing environment:

```
docker-compose --env-file .env.test -f docker-compose.yml -f docker-compose.test.yml up -d
```

\*The `--build` flag ensures the Docker image is rebuilt if there are changes to the `Dockerfile`. You do not need to run `docker build` separately unless debugging or inspecting the image.

##### **Step 7: Initialize Database**

Based on your requirements, run the following command to initialize the database.

**Production**

```bash
docker-compose exec endar_server python manage.py init_db
```

**Development**

```
docker-compose -f docker-compose.yml -f docker-compose.dev.yml exec endar_server python manage.py init_db
```

**Testing**

```
docker-compose -f docker-compose.yml -f docker-compose.test.yml exec endar_server python manage.py init_db
```

##### **Step 8: Access the Web Interface**

Open a web browser and navigate to:

```bash
http://localhost:5000
```

#### **Other Helpful Docker-Compose Commands**

#### **Output Docker-Compose Config**

Use this command to view the final configuration that Docker Compose uses after merging multiple .yml files. It is particularly useful for diagnosing issues with file merges or validating the resulting configuration.

```
docker-compose -f docker-compose.yml -f docker-compose.dev.yml config
```

##### **Stop a Container**

To stop a specific container without removing it:

```
docker-compose stop
```

##### **Stop a Container and Destroy Volumes (Factory Reset)**

To stop a container and remove all associated volumes (useful for a "factory reset"), run:

```
docker-compose down -v
```

This will:

- Stop all running containers defined in your `docker-compose` file.
- Remove all volumes, resetting the application state.
- Delete networks and orphaned containers as part of the teardown.

**Use with extreme caution:** This will remove persistent data stored in volumes. This could especially cause problems with the development environment as local files are bound to the container.

#### **Known Errors**

##### **Issues installing pip requirements**

If you get an error when trying to pip install psycopg2 such as the following, pg\_config is required to build psycopg2 from source, you will need to install PostgreSQL Development Files.

The `pg_config` utility is part of the PostgreSQL development files. You need to install the appropriate package for your system:

- On **Debian/Ubuntu**: 
```bash
    sudo apt update 
    sudo apt install libpq-dev
```
- On **Red Hat/CentOS**: 
```bash
    sudo yum install postgresql-devel
```
- On **macOS** (using Homebrew): 
```bash
    brew install postgresql
```
- On **Windows**: Make sure you have PostgreSQL installed and that the `pg_config` binary is included in your system's `PATH`.

##### **Docker Container Not Starting**

If the Docker container fails to start, ensure:

- Docker is installed and running.
- There are no port conflicts (e.g., another service is using port `5000`).
- The `.env` file is configured correctly.

To inspect container logs for errors, use the following commands:

```bash
docker ps  # Get the container ID or name
docker logs endar_server  # Replace with your container name or ID
```

\*Please upload these logs alongside any reported issues.