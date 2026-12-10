ShopEase – Containerized Order Management System
A multi-container order management application built with Podman, Podman Compose, Flask, Gunicorn, Nginx, and PostgreSQL.
This project demonstrates container image creation, multi-container orchestration, reverse proxying, service-name-based communication, environment-based database configuration, and REST API operations.
Project Architecture
![ShopEase architecture](images/shopease-architecture.png)
> **Configuration note:** The architecture illustration is a high-level visual. The actual Compose configuration in this repository uses `DB_HOST`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD` for the API, and `POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD` for PostgreSQL. Always treat `compose.yaml` as the source of truth.
Technologies
Linux
Git and GitHub
Podman
podman-compose
Python 3.12
Flask
Gunicorn
Nginx
PostgreSQL 16
SQL
Prerequisites
The commands below assume a Debian/Ubuntu-based Linux environment and sufficient privileges to install packages.
```bash
apt update
apt install -y git podman podman-compose
```
Verify the tools:
```bash
git --version
podman --version
podman-compose --version
```
Clone the repository
Replace the URL below with the actual GitHub repository URL:
```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd shopease_order_service
```
Inspect the files:
```bash
find . -maxdepth 3 -type f | sort
```
Build and start the application
Build the service images and start the containers in the background:
```bash
podman-compose up -d --build
```
This command uses the build contexts and image names defined in `compose.yaml`:
Database: `localhost/shopease-order-db:1.0`
API: `localhost/shopease-order-api:1.0`
Gateway: `localhost/shopease-gateway:1.0`
Check the created images:
```bash
podman images
```
Check running containers:
```bash
podman ps
```
The Compose file defines these container names:
`shopease-db`
`shopease-api`
`shopease-gateway`
If a service is not running, inspect all containers and logs:
```bash
podman ps -a
podman-compose logs
```
You can also inspect one container at a time:
```bash
podman logs shopease-db
podman logs shopease-api
podman logs shopease-gateway
```
Test the application
The gateway publishes container port `80` on host port `8080`.
Check the gateway root:
```bash
curl http://localhost:8080/
```
Expected response:
```text
ShopEase Order Service - try /api/orders
```
Check API and database connectivity:
```bash
curl http://localhost:8080/api/health
```
A healthy response should report `status` as `ok` and `database` as `connected`.
Fetch all orders:
```bash
curl http://localhost:8080/api/orders
```
Fetch one order (example ID `1`):
```bash
curl http://localhost:8080/api/orders/1
```
Create an order:
```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{"customer":"Rahul","item":"Laptop","quantity":1}'
```
Update an order status:
```bash
curl -X PATCH http://localhost:8080/api/orders/1 \
  -H "Content-Type: application/json" \
  -d '{"status":"SHIPPED"}'
```
Valid statuses are `PLACED`, `PACKED`, `SHIPPED`, and `DELIVERED`.
How the application works
A client sends an HTTP request to the gateway at `localhost:8080`.
The gateway container runs Nginx and listens on port `80`.
Requests under `/api/` are forwarded by Nginx to the API upstream.
The API container runs the Flask application using Gunicorn on port `5000`.
Flask handles the requested endpoint, such as `GET /api/orders`.
The API reads its database connection settings from environment variables and connects to PostgreSQL on port `5432`.
PostgreSQL executes the SQL query and returns the result to the API.
Flask returns JSON, and Nginx passes the response back to the client.
Important files and what they do
`compose.yaml`
This file describes the three services and how to build and run them.
`db` builds from `./db` and runs PostgreSQL.
`api` builds from `./app` and runs the Flask/Gunicorn API.
`gateway` builds from `./nginx` and runs Nginx.
`depends_on` expresses service startup ordering; it does not by itself guarantee that PostgreSQL is ready to accept connections.
The gateway maps host port `8080` to container port `80`.
The API receives these database settings:
```yaml
environment:
  DB_HOST: db
  DB_NAME: orders
  DB_USER: shopease
  DB_PASSWORD: shopease123
```
The PostgreSQL service receives:
```yaml
environment:
  POSTGRES_DB: orders
  POSTGRES_USER: shopease
  POSTGRES_PASSWORD: shopease123
```
The values must match so the API can authenticate to the database. These are demonstration credentials; use secrets or a secure environment-specific configuration for real deployments.
`app/Containerfile`
This file builds the API image.
`FROM` selects the Python 3.12 slim base image.
`WORKDIR /app` sets the working directory.
`COPY requirements.txt .` copies the dependency list.
`RUN pip install ...` installs Python dependencies.
`COPY app.py .` copies the Flask application into the image.
`USER 1001` runs the application as a non-root user.
`EXPOSE 5000` documents the API listening port.
`CMD` starts Gunicorn with two workers, bound to `0.0.0.0:5000`.
`app/app.py`
This file defines the Flask API and database operations.
Available endpoints:
Method	Endpoint	Purpose
`GET`	`/api/health`	Checks database connectivity
`GET`	`/api/orders`	Lists all orders
`GET`	`/api/orders/<order_id>`	Retrieves one order
`POST`	`/api/orders`	Creates an order
`PATCH`	`/api/orders/<order_id>`	Updates an order status
The application reads `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD` using Python's `os.getenv()`.
`nginx/default.conf.template`
This file configures Nginx as a reverse proxy.
The upstream uses `${API_HOST}:5000`. In the Compose configuration, `API_HOST` is set to `api`, which is the API service name on the Compose network.
The `/api/` location forwards API requests to that upstream:
```nginx
location /api/ {
    proxy_pass http://order_api;
}
```
Nginx also forwards the original host and client forwarding headers.
`db/Containerfile`
This file builds the PostgreSQL 16 Alpine image and copies the initialization SQL script into the official PostgreSQL initialization directory:
```dockerfile
COPY --chmod=644 init.sql /docker-entrypoint-initdb.d/01-init.sql
```
The `644` mode gives the file owner read/write permission and group/other read permission. The SQL script needs to be readable by the PostgreSQL entrypoint; it does not need to be an executable Linux program.
`db/init.sql`
This script creates the `orders` table and inserts three sample orders.
The table includes an ID, customer, item, quantity, status, and creation timestamp. The quantity must be greater than zero, and the default status is `PLACED`.
Important: The official PostgreSQL image runs scripts in `/docker-entrypoint-initdb.d/` only when it initializes an empty database data directory. Restarting a container with an already-initialized data directory does not automatically rerun the script.
Networking and ports
Communication	Host/service	Port
Client to gateway	Host to gateway container	`8080` → `80`
Gateway to API	Compose service `api`	`5000`
API to database	Compose service `db`	`5432`
Inside the Compose network, containers use service names such as `api` and `db` instead of `localhost` to reach other services.
Container management
Show running containers:
```bash
podman ps
```
Show all containers, including stopped ones:
```bash
podman ps -a
```
Follow the logs:
```bash
podman-compose logs -f
```
Stop services without removing their containers:
```bash
podman-compose stop
```
Start the stopped services:
```bash
podman-compose start
```
Stop and remove the Compose-managed containers and network:
```bash
podman-compose down
```
Rebuild images and start the services again:
```bash
podman-compose up -d --build
```
Troubleshooting notes
PostgreSQL initialization file: `Permission denied`
Cause: The initialization SQL file was not readable by the PostgreSQL entrypoint.
Fix: Set its permissions at image build time in `db/Containerfile`:
```dockerfile
COPY --chmod=644 init.sql /docker-entrypoint-initdb.d/01-init.sql
```
Rebuild the database image before recreating the database container.
API container is stopped
Check its state:
```bash
podman ps -a
```
Start an existing stopped API container:
```bash
podman start shopease-api
```
`podman start` starts an existing container; it does not build an image or create a new container.
Orders table is missing
Check whether the SQL file exists inside the database container:
```bash
podman exec shopease-db ls -l /docker-entrypoint-initdb.d/
```
Review database initialization logs:
```bash
podman logs shopease-db
```
Remember that initialization scripts are only automatically processed when the database data directory is empty. Do not delete a database volume just to rerun initialization unless its data is disposable or has been backed up.
PostgreSQL locale warning
A minimal Alpine image may show a warning that no usable system locales were found. Check the remaining logs to determine whether PostgreSQL nevertheless completed initialization and became ready. A locale warning alone does not prove that the database failed.
Implementation notes and current limitations
The current `compose.yaml` does not declare a named persistent PostgreSQL volume. Database persistence should be configured and tested before treating this as a production deployment.
`depends_on` controls startup ordering, not database readiness. A health check and readiness-aware dependency strategy would improve startup reliability.
The example database credentials are for practice only and should not be used in production.
The repository also contains `kube/order-pod.yaml` as a Kubernetes-related project artifact; Kubernetes deployment instructions should be added after that manifest is validated.
Future improvements
Add persistent database storage.
Add PostgreSQL backup and restore scripts.
Add database health checks and readiness handling.
Deploy the application on Kubernetes.
Add monitoring, logging, and CI/CD automation.
---
Learning outcome: This project provides practical experience with container image builds, non-root containers, reverse proxying, service discovery, environment-based configuration, database initialization, REST APIs, and multi-container application deployment.
