# UrbanEats — Docker Multi-Container Application

CSP451 Checkpoint 8 — Docker Fundamentals and Containerisation

## Overview

UrbanEats is a food delivery platform containerised with Docker Compose.  
It runs **7 containers** on a custom bridge network (`ue-network`).

## Architecture

```
Browser → :80 → Nginx Proxy
                    ├── /     → Web App :3000
                    └── /api/ → API :4000
                                   ├── PostgreSQL :5432
                                   ├── Redis :6379
                                   └── RabbitMQ :5672 → Worker
```

## Quick Start

```bash
# 1. Clone and enter the repo
git clone <your-repo-url> && cd CSP451-CK8

# 2. Create .env from template
cp .env.example .env
# Edit .env with your passwords

# 3. Build and launch all services
docker compose up -d --build

# 4. Check status
docker compose ps

# 5. Open in browser
# Web App:       http://localhost
# RabbitMQ UI:   http://localhost:15672
```

## Services

| Service | Container | Port | Description |
|---------|-----------|------|-------------|
| proxy | ue-proxy | 80 (exposed) | Nginx reverse proxy |
| web | ue-web | 3000 (internal) | Customer web app |
| api | ue-api | 4000 (internal) | Orders REST API |
| db | ue-db | 5432 (internal) | PostgreSQL database |
| cache | ue-cache | 6379 (internal) | Redis cache |
| queue | ue-queue | 5672/15672 | RabbitMQ message queue |
| worker | ue-worker | None | Notification worker |

## Security

- All app containers run as non-root user `eatsuser`
- Secrets stored in `.env` file (excluded from Git)
- Multi-stage Docker builds reduce attack surface
- `.dockerignore` prevents secrets from leaking into images

## Useful Commands

```bash
docker compose ps                # Check container status
docker compose logs -f api       # Follow API logs
docker compose down              # Stop everything
docker compose up -d --build     # Rebuild and restart
```
