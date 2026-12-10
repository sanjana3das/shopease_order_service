# ShopEase – Containerized Order Management System

A multi-container order management application built using Podman, Podman Compose, Flask, Gunicorn, Nginx, and PostgreSQL.

The project demonstrates containerization, multi-container orchestration, reverse proxying, service discovery, and REST API operations.

## Project Architecture

![ShopEase architecture](images/shopease-architecture.png)

## Technologies Used

- Linux
- Git and GitHub
- Podman
- Podman Compose
- Python 3.12
- Flask
- Gunicorn
- Nginx
- PostgreSQL 16

## Project Structure

```text
shopease_order_service/
├── app/
│   ├── Containerfile
│   ├── app.py
│   └── requirements.txt
├── db/
│   ├── Containerfile
│   ├── init.sql
│   └── default.conf.template
├── nginx/
│   ├── Containerfile
│   └── default.conf.template
├── kube/
│   └── order-pod.yaml
└── compose.yaml
```

## Application Workflow

1. **Client → Nginx:** The client sends HTTP requests to port `8080`, which maps to port `80` inside the Nginx gateway container.
2. **Nginx → Flask API:** Nginx forwards `/api/` requests to the API container using the Compose service name `api` on port `5000`.
3. **Flask API → PostgreSQL:** The API connects to the database using environment variables. It uses `DB_HOST=db` to reach the PostgreSQL service on port `5432`.
4. **PostgreSQL → Flask API:** PostgreSQL executes SQL queries and returns the requested order data.
5. **Flask API → Nginx → Client:** Flask converts the result into a JSON response. Nginx forwards the response back to the client.

**Container Communication:** All three services communicate through the Podman Compose network using service names instead of container IP addresses.

## Prerequisites

```bash
apt update
apt install -y git podman podman-compose
```

Verify installation:

```bash
git --version
podman --version
podman-compose --version
```

## Clone the Repository

```bash
git clone https://github.com/sanjana3das/shopease_order_service.git
cd shopease_order_service
```

## Build and Start the Application

```bash
podman-compose up -d --build
```

Check containers:

```bash
podman ps
```

Check images:

```bash
podman images
```

View logs:

```bash
podman-compose logs
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check API and database connectivity |
| GET | `/api/orders` | Get all orders |
| GET | `/api/orders/1` | Get a specific order |
| POST | `/api/orders` | Create a new order |
| PATCH | `/api/orders/1` | Update order status |

## Test the Application

Application URL:

```text
http://localhost:8080
```

Check database connectivity:

```bash
curl http://localhost:8080/api/health
```

Get all orders:

```bash
curl http://localhost:8080/api/orders
```

Create an order:

```bash
curl -X POST http://localhost:8080/api/orders \
-H "Content-Type: application/json" \
-d '{"customer":"Rahul","item":"Laptop","quantity":1}'
```

Update order status:

```bash
curl -X PATCH http://localhost:8080/api/orders/1 \
-H "Content-Type: application/json" \
-d '{"status":"SHIPPED"}'
```

Valid statuses: `PLACED`, `PACKED`, `SHIPPED`, `DELIVERED`.

## Container Management

Stop services:

```bash
podman-compose stop
```

Start services:

```bash
podman-compose start
```

Remove containers and network:

```bash
podman-compose down
```

Rebuild and start:

```bash
podman-compose up -d --build
```

## Troubleshooting

**1. PostgreSQL initialization file permission denied**

Fix in `db/Containerfile`:

```dockerfile
COPY --chmod=644 init.sql /docker-entrypoint-initdb.d/01-init.sql
```

**2. API container stopped**

Check and start the existing container:

```bash
podman ps -a
podman start shopease-api
```

**3. Orders table missing**

Check initialization files and database logs:

```bash
podman exec shopease-db ls -l /docker-entrypoint-initdb.d/
podman logs shopease-db
```

PostgreSQL initialization scripts run automatically only when the database data directory is first initialized and empty.

## Future Improvements

- Persistent PostgreSQL storage
- Database backup and restore automation
- Health checks and readiness handling
- Kubernetes deployment
- Monitoring and logging
- CI/CD pipeline

## Learning Outcomes

- Building custom container images using Containerfiles.
- Running non-root application containers.
- Deploying multi-container applications using Podman Compose.
- Configuring Nginx as a reverse proxy.
- Implementing service-name-based communication.
- Connecting Flask applications with PostgreSQL.
- Performing REST API operations.
