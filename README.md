# Kirubanandhan V — Python Backend Developer Portfolio

Job-ready portfolio built with **React**, **Tailwind CSS**, **Vite**, and **Lucide Icons**, highlighting real Python/FastAPI backend projects, PostgreSQL architecture, automated Pytest suites, and Render deployments.

- **Author:** Kirubanandhan V
- **Role:** Entry-Level Python Backend Developer
- **Location:** Tamil Nadu, India
- **Email:** kirubanandhan016@gmail.com
- **GitHub:** https://github.com/kirubanandhan016
- **LinkedIn:** https://linkedin.com/in/kirubanandhan-v-98bb83443

## Featured Projects (Verified Against GitHub Repositories)

1. **Enterprise Employee Management System (EEMS)**
   - Repository: https://github.com/kirubanandhan016/Enterprise-Employee-Management-System
   - Stack: Python 3.12, FastAPI, SQLAlchemy 2.0 (Async), PostgreSQL 16, Alembic, Redis, Celery, PyJWT, bcrypt, Pytest
   - Status: Render Blueprint (`render.yaml`) & Docker `$PORT` config prepared locally in `../render-ready-backends/Enterprise-Employee-Management-System/`

2. **InventoryX – Inventory & Order Management API**
   - Repository: https://github.com/kirubanandhan016/inventory-management-api
   - Live API: https://inventoryx-api-zzck.onrender.com
   - Swagger UI: https://inventoryx-api-zzck.onrender.com/docs
   - Health Check: https://inventoryx-api-zzck.onrender.com/health (`HTTP 200 {"status":"ok"}`)

3. **Job Portal Backend**
   - Repository: https://github.com/kirubanandhan016/job-portal-backend
   - Stack: Python, FastAPI, PostgreSQL, SQLAlchemy 2.0, Alembic, Argon2, JWT, Pytest
   - Status: Render Blueprint (`render.yaml`) & Docker `$PORT` config prepared locally in `../render-ready-backends/job-portal-backend/`

4. **TaskFlow API** *(Supporting Live Project)*
   - Repository: https://github.com/kirubanandhan016/taskflow-api
   - Live API: https://taskflow-api-e179.onrender.com
   - Swagger UI: https://taskflow-api-e179.onrender.com/docs
   - Health Check: https://taskflow-api-e179.onrender.com/health (`HTTP 200 {"status":"ok"}`)

## Architecture

```text
User ─▶ React + Tailwind Frontend (Vercel / Render Static Site / GitHub Pages)
             │
             ▼ HTTPS / REST + CORS
     FastAPI Backend (Render Web Service + Docker + $PORT)
             │
             ▼ SQLAlchemy 2.0 + Alembic Migrations
     Render PostgreSQL Database
```

## Local Development

```bash
npm install
npm run dev
```

## Production Build (Static Site)

```bash
npm run build
```

Output is generated in `dist/` and can be deployed directly to **Vercel**, **Render Static Sites**, or **GitHub Pages**.

## Deploy Frontend to Vercel

1. Push `portfolio-react/` to a GitHub repository (or set Root Directory to `portfolio-react`).
2. Import the repository in [Vercel](https://vercel.com/).
3. Framework Preset: **Vite** | Build Command: `npm run build` | Output Directory: `dist`.
4. Deploy — no backend or environment variables required.

## Deploy Frontend to Render Static Site

1. Push `portfolio-react/` to GitHub.
2. In Render Dashboard, select **New → Static Site** and connect the repository.
3. Build Command: `npm install && npm run build` | Publish Directory: `dist`.
4. Deploy.
