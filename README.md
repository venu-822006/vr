# VR Vegetables

> Full-stack e-commerce platform for a local vegetable-delivery business: browse produce, build a cart, check out, track orders and manage the shop from an owner dashboard.

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs)
![Express](https://img.shields.io/badge/Express-Node.js-339933?logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Upstash-DC382D?logo=redis&logoColor=white)

## Features

- Product catalogue with category tabs, image lightbox and skeleton loading
- Cart drawer, "frequently bought together" suggestions and checkout with payment options
- Order **tracking**, ratings and **reviews**
- **Owner dashboard** and login
- Language toggle, dark mode, splash screen, PWA service worker
- Android packaging through Capacitor (`npm run build:android`)
- Background jobs with **BullMQ** on Redis

## Architecture

```mermaid
flowchart LR
    C[Customer] --> FE[Next.js frontend<br/>Vercel]
    FE -->|REST| API[Express API<br/>Render]
    API --> DB[(PostgreSQL<br/>Supabase)]
    API -->|enqueue| Q[(Redis / BullMQ<br/>Upstash)]
    Q --> W[Background worker<br/>Render]
    API --> S[(Object storage<br/>MinIO locally)]
```

## Project structure

```
vr/
├── pages/                  # Next.js entry (index, _app, _document)
├── src/
│   ├── App.jsx
│   ├── components/         # ProductCard, CartDrawer, Checkout, Tracking, OwnerDashboard, ...
│   ├── data/
│   ├── styles/
│   ├── utils/
│   └── sw.js               # service worker
├── public/                 # static assets
├── backend/
│   ├── server.js           # Express API
│   ├── worker.js           # BullMQ worker
│   ├── seed_images.js
│   └── Dockerfile
├── docker-compose.yml      # local Postgres, Redis, MinIO
├── render.yaml             # Render blueprint (API + worker)
└── .env.example, backend/.env.example
```

## Local development

**Prerequisites:** Docker + Docker Compose, Node.js 20+

```bash
# 1. Environment files
cp .env.example .env
cp backend/.env.example backend/.env

# 2. Database, Redis and MinIO
docker-compose up -d db redis minio minio-init

# 3. Backend API (http://localhost:5000)
cd backend && npm install && npm run start

# 4. Frontend (new terminal, from the repo root)
npm install && npm run dev
```

Run `node worker.js` inside `backend/` to process background jobs.

## Deployment (free tier)

| Layer | Service |
|---|---|
| Frontend | Vercel |
| API + worker | Render (`render.yaml`) |
| Database | Supabase (PostgreSQL) |
| Redis / queues | Upstash |

1. Push the repo to GitHub.
2. Create a Supabase project and an Upstash Redis database; copy their connection strings.
3. On Render, create a Blueprint from `render.yaml` and provide the environment variables.
4. On Vercel, import the repo and set `API_URL` to the Render API URL.
