## Stack
- React (frontend)
- Node.js + Express (backend)
- nginx (reverse proxy + static file server)
- Docker + Docker Compose

## How to run
docker compose up -d --build

## What`s implemented
- Multi-stage build for frontend (React -> static files via nginx)
- nginx as reverse proxy for API and static file server for frontend
- Service isolation via Docker networks
- Static files sharing between containers via named volume
