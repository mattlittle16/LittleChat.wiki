# Development Setup

How to run LittleChat locally for development.

---

## Prerequisites

- Docker Engine 24+ and Docker Compose v2
- An OIDC provider accessible from your dev machine

---

## 1. Clone the repository

```bash
git clone git@github.com:mattlittle16/LittleChat.git
cd LittleChat
```

---

## 2. Configure environment

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

At minimum you need:

```bash
AUTHENTIK_AUTHORITY=https://your-idp.example.com/application/o/littlechat/
AUTHENTIK_CLIENT_ID=your-client-id
AUTHENTIK_CLIENT_SECRET=your-client-secret
POSTGRES_PASSWORD=dev
CORS_ORIGIN=http://localhost:3000
```

---

## 3. Start everything

```bash
docker compose up
```

This starts all services with hot reload:

- **Backend** (`localhost:5000`) — .NET with file watching via `Dockerfile.dev`
- **Frontend** (`localhost:3000`) — Vite dev server with HMR via `Dockerfile.dev`
- **PostgreSQL** (`localhost:5432`)
- **Valkey** (`localhost:6379`)

Database migrations run automatically on backend startup.

---

## Running tests

```bash
# Frontend (unit tests + lint)
cd src/frontend
npm test && npm run lint

# Backend (unit + architecture tests)
cd src/backend
dotnet test
```

The backend test suite covers unit tests for all application modules plus architecture boundary enforcement via NetArchTest. The frontend test suite covers Zustand stores, auth service, and key UI components.

### Health check endpoints

When the backend is running, you can verify all dependencies are healthy:

```bash
curl http://localhost:5000/health   # liveness — always 200 if process is up
curl http://localhost:5000/ready    # readiness — checks PostgreSQL + Valkey
```

---

## Adding a migration

When you change an EF Core entity, generate a migration with:

```bash
cd src/backend
dotnet ef migrations add <MigrationName> --project src/Modules/Messaging/Infrastructure --startup-project src/API
```

> Always use `dotnet ef` to generate migrations — never write them by hand.

---

## Project structure

```
src/
  backend/
    src/
      API/                        # Minimal API endpoints + SignalR hubs
      Modules/
        Identity/                 # OIDC claims, user sync, profiles
        Messaging/                # Rooms, messages, reactions, files (EF Core schema owner)
        Notifications/            # Mention + reaction notifications
        Admin/                    # Admin panel, ban/unban, audit log
        RealTime/                 # SignalR backplane (Valkey)
      Shared/Contracts/           # Integration events, shared interfaces
  frontend/
    src/
      components/                 # UI components
      stores/                     # Zustand state stores
      hooks/                      # React hooks
      pages/                      # Page-level components
```

---

## Key dependencies

### Backend
- ASP.NET Core 8 (Minimal API + SignalR)
- MediatR ≤ 12.5.0 (locked — do not upgrade; v13+ is a paid license)
- Entity Framework Core + Npgsql
- StackExchange.Redis (Valkey backplane)

### Frontend
- React 19, TypeScript 5.9, Vite 7
- Tailwind CSS v4 + shadcn/ui
- Zustand v5
- Tiptap v2 (rich text editor)
- @microsoft/signalr
- @dnd-kit (drag and drop)
- @testing-library/react (component tests)
