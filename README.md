# Job Portal — Dockerized MERN Application

Professional, production-ready Docker configuration for a MERN (MongoDB, Express, React, Node) job portal. This repository includes Dockerfiles for frontend and backend, an NGINX layer to serve the production React build, a MongoDB container with a persistent volume, and a multi-container Docker Compose orchestration suitable for cloud deployment (e.g., AWS EC2).

---

## Role — DevOps Contribution

As the DevOps Engineer, I containerized the entire application and prepared it for production deployment. Key contributions:

- Production-ready Dockerfile for the React client served by NGINX
- Production-ready Dockerfile for the Node/Express backend
- Multi-container Docker Compose configuration
- MongoDB container with a persistent volume
- NGINX configuration for serving static frontend assets
- Deployment-ready setup for cloud servers (e.g., AWS EC2)

---

## What’s Included

- Dockerfile — Client: builds the React production bundle and serves it with NGINX
- Dockerfile — Server: builds a lightweight Node runtime image for the Express API
- docker-compose.yml — orchestrates frontend, backend, and MongoDB with a persistent data volume
- Example environment variable files for client and server
- Basic instructions for deploying and validating the stack

---

## Prerequisites

- Docker (Engine)
- Docker Compose v2 (docker compose command)
- Git (to clone the repository)

Verify installation:

```bash
docker --version
docker compose version
```

If Docker/Docker Compose are not installed on Ubuntu, you can install them with:

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo usermod -aG docker $USER
newgrp docker
```

---

## Quick Start — Docker (Recommended)

1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/job-portal.git
cd job-portal
```

2. Add environment variable files

Create `Server/.env` (example):

```env
# Server/.env (example - DO NOT commit secrets)
PORT=8000
MONGO_URL=mongodb://root:rootpassword@mongo:27017/jobportal?authSource=admin
JWT_SECRET=your-jwt-secret
```

Create `Client/.env` (example):

```env
# Client/.env (example - DO NOT commit secrets)
VITE_BACKEND_URL=http://YOUR_SERVER_IP:8000
```

Notes:
- Replace placeholders (YOUR_SERVER_IP, rootpassword, your-jwt-secret) with secure values.
- For production, use Docker secrets, environment injection from your cloud provider, or a secrets manager instead of committing .env files.

3. Build and start containers

```bash
docker compose build
docker compose up -d
```

This will start:
- React frontend (served via NGINX)
- Node/Express backend
- MongoDB with a named persistent volume

4. Verify containers

```bash
docker ps
docker compose logs --tail=200
```

5. Access the application

- Frontend: http://YOUR_SERVER_IP:3000
- Backend API: http://YOUR_SERVER_IP:8000

(If deploying behind a load balancer or reverse proxy, adjust ports and URLs accordingly.)

---

## MongoDB Persistence

The Compose file includes a named volume for MongoDB data so that database state persists across container restarts. Example (in docker-compose.yml):

```yaml
volumes:
  mongo-data:
```

To back up or inspect data, use docker volume commands or run a mongo client container connected to the same network.

---

## Production Recommendations

- Replace example credentials with strong secrets and do not commit .env files to source control.
- Use Docker secrets or your cloud provider’s secrets management for sensitive values.
- Configure HTTPS via an edge reverse proxy (NGINX, Traefik, or provision a load balancer with TLS).
- Limit exposed ports: only expose the ports required by external traffic (typically 80/443 for the frontend, or route API through the same proxy).
- Enable monitoring (Prometheus, Grafana) and logging aggregation.
- Configure automatic restarts and healthchecks in the Compose or orchestrate with Kubernetes for higher availability.

---

## Troubleshooting

- If a container fails to start:
  - Check logs: docker compose logs <service-name>
  - Inspect container status: docker ps -a
- If MongoDB connection fails:
  - Ensure `MONGO_URL` matches the service name used in docker-compose (commonly `mongo`)
  - Verify credentials and that MongoDB finished initialization (check mongo logs)
- If frontend cannot reach backend:
  - Confirm VITE_BACKEND_URL is correct for the runtime environment
  - From inside the client container, test curl <backend-url>

Useful commands:

```bash
# Show realtime logs
docker compose logs -f

# View a specific service logs
docker compose logs -f backend

# Stop and remove containers
docker compose down

# Remove volumes (WARNING: deletes persistent data)
docker compose down -v
```

---
