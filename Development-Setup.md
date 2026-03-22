# Development Setup

How to run LittleChat locally for development.

---

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Node.js 20+](https://nodejs.org/) and npm
- [Docker](https://www.docker.com/) (for Postgres and Valkey)
- An OIDC provider accessible from your dev machine (Authentik, Keycloak, etc.)

---

## 1. Clone the repository

```bash
git clone git@github.com:mattlittle16/LittleChat.git
cd LittleChat
```

---

## 2. Start infrastructure

Start Postgres and Valkey with Docker:

```bash
docker compose -f docker-compose.dev.yml up -d
```

---

## 3. Configure the backend

Create `src/backend/appsettings.Development.json` (this file is gitignored):

```json
{
  "Oidc": {
    "Authority": "https://your-idp.example.com/application/o/littlechat/",
    "ClientId": "your-client-id",
    "ClientSecret": "your-client-secret",
    "SkipResponseValidation": false
  },
  "ConnectionStrings": {
    "Postgres": "Host=localhost;Database=littlechat;Username=postgres;Password=dev",
    "Valkey": "localhost:6379"
  },
  "App": {
    "CorsOrigin": "http://localhost:3000",
    "UploadPath": "/tmp/littlechat-uploads",
    "MessagePageSize": 100
  },
  "Admin": {
    "ClaimField": "groups",
    "ClaimValues": "app-admin"
  }
}
```

---

## 4. Run the backend

```bash
cd src/backend
dotnet run
```

The API starts on `http://localhost:5000`.

### Apply migrations

Migrations run automatically on startup. To add a new migration:

```bash
cd src/backend
dotnet ef migrations add <MigrationName> --project LittleChat.Messaging --startup-project LittleChat.Api
```

> Always use `dotnet ef` to generate migrations — never write them manually.

---

## 5. Run the frontend

```bash
cd src/frontend
npm install
npm run dev
```

The frontend starts on `http://localhost:3000` and proxies API calls to `localhost:5000`.

---

## 6. Running tests

```bash
# Frontend tests + lint
cd src/frontend
npm test && npm run lint

# Backend tests
cd src/backend
dotnet test
```

---

## Project structure

```
src/
  backend/          # .NET 8 backend
    LittleChat.Api/             # Minimal API + SignalR hubs
    LittleChat.Messaging/       # Messaging module (EF Core)
    LittleChat.Identity/        # Identity / OIDC
    LittleChat.Notifications/   # Notifications module
    LittleChat.Admin/           # Admin panel
    LittleChat.SharedKernel/    # Shared types, interfaces
  frontend/         # React + TypeScript + Vite
    src/
      components/   # UI components
      stores/       # Zustand state stores
      hooks/        # React hooks
      pages/        # Page-level components
tests/              # Test projects
specs/              # Feature specifications
```

---

## Key dependencies

### Backend
- ASP.NET Core 8 (Minimal API + SignalR)
- MediatR ≤ 12.5.0 (locked — do not upgrade to v13+, it is commercial)
- Entity Framework Core + Npgsql
- StackExchange.Redis

### Frontend
- React 19 + TypeScript 5.9
- Vite 7
- Tailwind CSS v4 + shadcn/ui
- Zustand v5
- Tiptap v2 (rich text editor)
- @microsoft/signalr
- @dnd-kit (drag and drop)
