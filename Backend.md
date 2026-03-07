diff --git a//home/Karthikeyan/Code/handwritten-ocr-pipeline/backend/BACKEND_WIKI.md b//home/Karthikeyan/Code/handwritten-ocr-pipeline/backend/BACKEND_WIKI.md
--- a//home/Karthikeyan/Code/handwritten-ocr-pipeline/backend/BACKEND_WIKI.md
+++ b//home/Karthikeyan/Code/handwritten-ocr-pipeline/backend/BACKEND_WIKI.md
@@ -2,15 +2,38 @@
 
-This page documents how to run the backend for this project with:
-- Django + Uvicorn (ASGI)
-- PostgreSQL in Docker
-- Redis in Docker
-- HTTP auth and WebSocket auth
+This runbook documents backend setup and runtime for:
+- Django ASGI app (Uvicorn + Channels)
+- Celery worker
+- PostgreSQL + Redis via Docker Compose
+- JWT auth for HTTP and WebSockets
 
-## 1. Project Scope
+## Table of Contents
+- [1. Architecture](#1-architecture)
+- [2. Prerequisites](#2-prerequisites)
+- [3. Install Dependencies](#3-install-dependencies)
+- [4. Start Infrastructure (Docker)](#4-start-infrastructure-docker)
+- [5. Apply Migrations](#5-apply-migrations)
+- [6. Run Services (3 Terminals)](#6-run-services-3-terminals)
+- [7. Auth Quick Start (JWT)](#7-auth-quick-start-jwt)
+- [8. WebSocket Endpoints](#8-websocket-endpoints)
+- [9. End-to-End Engine Flow](#9-end-to-end-engine-flow)
+- [10. Troubleshooting](#10-troubleshooting)
+- [11. Useful Commands](#11-useful-commands)
 
-This is backend-only setup for:
-- Django project: `backend/`
-- HTTP server: Uvicorn (`backend.asgi:application`)
-- Database: Postgres from `docker-compose.yml`
-- Channel layer: Redis from `docker-compose.yml`
+## 1. Architecture
+
+Backend runtime parts:
+- **ASGI server**: `uvicorn backend.asgi:application`
+- **HTTP + WebSocket app**: Django + Channels
+- **Celery worker**: consumes long-running engine tasks
+- **PostgreSQL**: primary DB (`db` service)
+- **Redis**: broker/result backend + channel layer (`redis` service)
+
+Relevant files:
+- `backend/settings.py`
+- `backend/asgi.py`
+- `backend/celery.py`
+- `backend/routing.py`
+- `auth2/ws_middleware.py`
+- `core/tasks.py`
+- `docker-compose.yml`
 
@@ -20,5 +43,5 @@
 - Docker + Docker Compose plugin (`docker compose`)
-- A virtual environment
+- Virtual environment tooling
 
-## 3. Install Backend Dependencies
+## 3. Install Dependencies
 
@@ -33,9 +56,13 @@
 Notes:
-- `requirements_backend.txt` includes `channels`, `channels_redis`, `uvicorn`, `websockets`, `wsproto`.
-- If you install only `requirements.txt`, WebSocket support is incomplete.
+- Use `requirements_backend.txt` for Channels/Celery/WebSocket runtime.
+- Installing only `requirements.txt` may miss runtime dependencies.
 
-## 4. Start Infra (Postgres + Redis)
+## 4. Start Infrastructure (Docker)
 
-From backend root:
+The current `docker-compose.yml` defines:
+- `db` (Postgres)
+- `redis` (Redis)
 
+Start:
+
 ```bash
@@ -48,2 +75,3 @@
 docker compose ps
+docker compose logs -f db
 docker compose logs -f redis
@@ -52,21 +80,6 @@
 
-Expected for ping: `PONG`
+Expected ping response: `PONG`
 
-## 5. Backend Runtime Configuration
-
-Current project configuration (already present):
-- DB host: `127.0.0.1:5432`
-- Redis URL default: `redis://127.0.0.1:6379/0`
-- ASGI app: `backend.asgi.application`
-- WebSocket route: `/ws/notifications/`
-
-Relevant files:
-- `backend/settings.py`
-- `backend/asgi.py`
-- `backend/routing.py`
-- `notification/websocket/routing.py`
-- `auth2/ws_middleware.py`
+## 5. Apply Migrations
 
-## 6. Run Migrations
-
 ```bash
@@ -76,7 +89,10 @@
 
-## 7. Run Backend (ASGI)
+## 6. Run Services (3 Terminals)
 
-Use Uvicorn, not `runserver`, for WebSocket verification:
+Run each part separately so logs are easy to debug.
 
+### Terminal A: ASGI server (HTTP + WS)
+
 ```bash
+source venv/bin/activate
 uvicorn backend.asgi:application --host 127.0.0.1 --port 8000 --reload
@@ -84,18 +100,19 @@
 
-## 8. HTTP Authentication (Get JWT)
+### Terminal B: Celery worker
+
+```bash
+source venv/bin/activate
+celery -A backend worker -l info --pool=solo
+```
 
-Endpoint:
-- `POST http://127.0.0.1:8000/auth/login`
+### Terminal C: Optional infra logs
 
-Headers:
-- `Content-Type: application/json`
+```bash
+docker compose logs -f db redis
+```
 
-Body:
+## 7. Auth Quick Start (JWT)
 
-```json
-{
-  "username": "your_username",
-  "password": "your_password"
-}
-```
+Login endpoint:
+- `POST http://127.0.0.1:8000/auth/login`
 
@@ -109,59 +126,62 @@
 
-## 9. WebSocket Authentication and Connect
+Use the returned token for HTTP (`Authorization: Bearer <JWT>`) and WS (`?token=<JWT>`).
 
-WebSocket endpoint:
-- `ws://127.0.0.1:8000/ws/notifications/`
+## 8. WebSocket Endpoints
 
-Auth is enforced in `notification/websocket/consumer.py` via `scope["user"]`.
+### Notifications
+- `ws://127.0.0.1:8000/ws/notifications/?token=<JWT>`
 
-Supported auth methods in `auth2/ws_middleware.py`:
-- Header: `Authorization: Bearer <JWT>`
-- Query param: `?token=<JWT>`
-- Query param: `?access_token=<JWT>`
+### Engine task realtime status
+- `ws://127.0.0.1:8000/ws/engine/status/<task_id>/?token=<JWT>`
 
-Most reliable for Postman:
+WS auth is handled in `auth2/ws_middleware.py`.
 
-```text
-ws://127.0.0.1:8000/ws/notifications/?token=<JWT>
-```
+Supported auth input:
+- `Authorization: Bearer <JWT>` header
+- `?token=<JWT>` query param
 
-Message payload must be valid JSON, for example:
+## 9. End-to-End Engine Flow
 
-```json
-{"message":"hello"}
-```
+1. Call `POST /core/engine/trigger`.
+2. Receive `task_id` and `ws_path`.
+3. Subscribe to `/ws/engine/status/<task_id>/`.
+4. Celery processes task and emits progress/success/failure events.
+5. Frontend may fallback to `GET /core/engine/status/<task_id>`.
 
-## 10. Postman Quick Flow
+## 10. Troubleshooting
 
-1. Create HTTP request to `/auth/login` and copy token.
-2. Create WebSocket request to `/ws/notifications/?token=<JWT>`.
-3. Connect.
-4. Send JSON payload.
+### WS connects but no progress events
 
-## 11. Troubleshooting
+Checks:
+- Celery worker is running in a separate terminal.
+- Worker uses same `.env` / Redis settings as ASGI.
+- Triggered task appears in worker logs (`received`, `started`, `succeeded/failed`).
 
-### 404 on `/ws/notifications/`
+### `PENDING` forever on engine status
 
 Cause:
-- Request is treated as normal HTTP (WS handshake not active) or wrong server.
+- Worker not consuming tasks or wrong broker URL.
 
 Fix:
-- Start backend with Uvicorn ASGI command.
-- Ensure URL is `ws://...`, not `http://...`.
+- Restart worker.
+- Verify Redis is up and reachable.
 
-### 403 on WebSocket handshake
+### 404 on WS routes
 
 Cause:
-- User is anonymous (missing/invalid token).
+- Wrong protocol or wrong server mode.
 
 Fix:
-- Pass JWT in query param or `Authorization` header.
-- Verify token from `/auth/login` is fresh.
+- Use `ws://`, not `http://`.
+- Use Uvicorn ASGI command (not `runserver` for WS verification).
 
-### `No supported WebSocket library detected`
+### 403 on WS handshake
 
 Cause:
-- Uvicorn missing ws extras.
+- Missing/invalid JWT.
 
 Fix:
+- Pass fresh token via `?token=<JWT>`.
+
+### Missing WebSocket runtime libs
 
@@ -171,23 +191,17 @@
 
-### `JSONDecodeError` when sending WS message
+## 11. Useful Commands
 
-Cause:
-- Sent plain text instead of JSON.
+```bash
+# Django checks
+python manage.py check
 
-Fix:
-- Send valid JSON only.
+# Migrations status
+python manage.py showmigrations
 
-### 400 from `/auth/login`
+# Inspect celery worker
+celery -A backend inspect ping
+celery -A backend inspect active
+celery -A backend inspect reserved
 
-Common causes:
-- Not using POST
-- Invalid JSON body
-
-## 12. Useful Commands
-
-```bash
-# backend checks
-python manage.py check
-
-# view docker logs
+# Infra logs
 docker compose logs -f db
@@ -195,3 +209,3 @@
 
-# stop infra
+# Stop infra
 docker compose down
