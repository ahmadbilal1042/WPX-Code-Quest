# 🎮 CodeQuest — Interactive Game-Based Programming Learning Platform

> A distributed, secure, real-time, sandboxed programming game engine platform.

---

## Architecture Overview

```
Users (Browser)
    ↓
CDN + WAF (Cloudflare)
    ↓
API Gateway (NGINX / Kong)
    ↓
┌──────────────────────────────────────────────┐
│              Kubernetes Cluster               │
│                                              │
│  ┌─────────────┐   ┌─────────────────────┐  │
│  │  Next.js    │   │   Express API        │  │
│  │  Frontend   │   │   (Auth, Progress,   │  │
│  │  :3000      │   │    Chapters, Admin)  │  │
│  └─────────────┘   │   :3001             │  │
│                    └─────────────────────┘  │
│  ┌─────────────┐   ┌─────────────────────┐  │
│  │  Realtime   │   │  Code Execution      │  │
│  │  WebSocket  │   │  Dispatcher          │  │
│  │  :3002      │   │  :3003              │  │
│  └─────────────┘   └─────────────────────┘  │
└──────────────────────────────────────────────┘
    ↓               ↓              ↓
PostgreSQL        Redis        Docker Workers
(persistent)    (cache/lb)    (sandboxed exec)
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite + TypeScript |
| Styling | Tailwind CSS |
| State | Zustand |
| Code Editor | Monaco Editor |
| Backend API | Node.js + Express |
| Auth | JWT + bcryptjs |
| Database | PostgreSQL |
| Cache / Realtime | Redis |
| WebSockets | ws + Redis Pub/Sub |
| Code Execution | Docker sandboxed containers |
| Containerization | Docker + Docker Compose |
| Orchestration | Kubernetes (production) |
| Payments | Stripe |
| Analytics | Event pipeline → Kafka → Warehouse |

---

## Quick Start (Development)

### Prerequisites
- Node.js 18+
- Docker + Docker Compose
- PostgreSQL 15+

### 1. Clone & Install

```bash
# Backend
cd backend
cp .env.example .env     # fill in your values
npm install
npm run db:migrate
npm run db:seed

# Frontend
cd ../frontend
cp .env.example .env
npm install
```

### 2. Start with Docker Compose (recommended)

```bash
docker-compose up -d
```

This starts:
- PostgreSQL on :5432
- Redis on :6379
- API on :3001
- Realtime WS on :3002
- Frontend on :3000

### 3. Start manually

```bash
# Terminal 1 — Backend API
cd backend && npm run dev

# Terminal 2 — Realtime Service
cd realtime && npm run dev

# Terminal 3 — Frontend
cd frontend && npm run dev
```

---

## Project Structure

```
codequest/
├── backend/                    # Express REST API
│   ├── src/
│   │   ├── config/             # DB, Redis, env config
│   │   ├── controllers/        # Route handlers
│   │   ├── middleware/         # Auth, validation, errors
│   │   ├── models/             # DB query models
│   │   ├── routes/             # Express routers
│   │   ├── services/           # Business logic
│   │   └── utils/              # Helpers
│   └── package.json
│
├── realtime/                   # WebSocket service
│   └── src/
│       ├── rooms/              # Room management
│       └── handlers/           # WS event handlers
│
├── execution/                  # Code execution dispatcher
│   └── src/
│       ├── dispatcher.js       # Queue management
│       ├── sandbox.js          # Docker isolation
│       └── languages/          # Language configs
│
├── frontend/                   # React SPA
│   └── src/
│       ├── api/                # Axios API clients
│       ├── components/         # Reusable UI
│       ├── pages/              # Route pages
│       ├── store/              # Zustand stores
│       └── hooks/              # Custom hooks
│
├── k8s/                        # Kubernetes manifests
├── nginx/                      # API Gateway config
└── docker-compose.yml
```

---

## API Reference

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register new user |
| POST | /api/auth/login | Login, returns JWT |
| POST | /api/auth/refresh | Refresh access token |
| GET | /api/auth/me | Get current user |

### Chapters
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/chapters | List published chapters |
| GET | /api/chapters/:id | Get chapter + questions |
| GET | /api/chapters/:id/progress | User progress for chapter |

### Progress
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/progress/submit | Submit answer |
| GET | /api/progress/summary | User XP + stats |
| GET | /api/progress/streak | Current streak |

### Leaderboard
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/leaderboard | Global top 100 |
| GET | /api/leaderboard/me | My rank |
| GET | /api/leaderboard/weekly | Weekly board |

### Code Execution
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/execute | Submit code for execution |
| GET | /api/execute/:jobId | Poll execution result |

### Admin
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/admin/chapters | Create chapter |
| PUT | /api/admin/chapters/:id | Update chapter |
| DELETE | /api/admin/chapters/:id | Delete chapter |
| POST | /api/admin/chapters/:id/publish | Publish chapter |
| GET | /api/admin/analytics | Platform analytics |

---

## Scaling Roadmap

### Phase 1 — MVP (Now)
- [x] Auth + JWT
- [x] Chapters + Questions (CRUD)
- [x] XP + Progress tracking
- [x] Leaderboard (Redis sorted sets)
- [x] Docker Compose deployment
- [ ] Stripe subscription integration

### Phase 2 — Growth
- [ ] Code execution sandboxing (Firecracker)
- [ ] WebSocket multiplayer rooms
- [ ] Kafka analytics pipeline
- [ ] Kubernetes deployment

### Phase 3 — Scale
- [ ] Multi-region
- [ ] AI Code Tutor (LLM)
- [ ] Real-time tournaments
- [ ] Adaptive learning engine

---

## Security Model

- JWT short-lived access tokens (15min) + refresh tokens (7d)
- bcryptjs password hashing (12 rounds)
- Helmet.js security headers
- Rate limiting per IP + per user
- CORS restricted to frontend origin
- Input validation on all endpoints
- Server-authoritative game logic (never trust client score)
- Code execution: Docker isolation, CPU/memory limits, no network, 5s timeout

---

## Environment Variables

See `backend/.env.example` and `frontend/.env.example` for all required variables.
