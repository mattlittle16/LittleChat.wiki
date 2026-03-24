# Architecture

A high-level overview of how LittleChat is structured.

---

## Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript 5.9, Vite 7, Tailwind CSS v4, shadcn/ui |
| Real-time | ASP.NET Core SignalR (WebSockets) |
| Backend | ASP.NET Core 8 Minimal API, MediatR, EF Core |
| Database | PostgreSQL 16 (EF Core + raw Npgsql) |
| Cache / Presence | Valkey (Redis-compatible) |
| Auth | OIDC via ASP.NET Core OpenIdConnect middleware |
| File storage | Local filesystem (mounted volume) |
| Reverse proxy | nginx |

---

## Service topology

```
Browser
  │
  ▼
nginx  ─────────────────────────────────────────────┐
  │  /api/*  →  chat-backend:5000                   │
  │  /hubs/* →  chat-backend:5000 (WebSocket)       │
  │  /*      →  chat-frontend:80                    │
  └────────────────────────────────────────────────►│
                                                    │
  chat-backend ──► PostgreSQL (data)                │
               ──► Valkey     (presence / backplane)│
                                                    │
  chat-frontend (static assets, nginx-served)       │
```

---

## Backend modules

The backend is structured as isolated vertical-slice modules with compile-time boundaries enforced by NetArchTest:

| Module | Responsibility |
|---|---|
| `LittleChat.Api` | Minimal API endpoints, SignalR hubs, DI wiring |
| `LittleChat.Messaging` | Rooms, messages, reactions, attachments (EF Core schema owner) |
| `LittleChat.Identity` | OIDC claims, user profile, presence |
| `LittleChat.Notifications` | Mention and reaction notifications |
| `LittleChat.Admin` | Admin panel, audit log |
| `LittleChat.SharedKernel` | Shared interfaces, integration events |

Modules communicate via **integration events** through an in-process event bus (no external message broker needed).

---

## Frontend state

Global state is managed with **Zustand** stores. Key stores:

| Store | Manages |
|---|---|
| `useAuthStore` | Current user, token |
| `useChatStore` | Rooms, messages, active channel |
| `useNotificationStore` | Unread counts, notification list |
| `usePresenceStore` | Online/offline status of users |

---

## Real-time events

SignalR is used for all real-time delivery. Key hub events:

| Event (server → client) | Trigger |
|---|---|
| `MessageReceived` | New message in any joined room |
| `MessageEdited` | Message edited |
| `MessageDeleted` | Message deleted |
| `ReactionUpdated` | Emoji reaction added/removed |
| `UserPresenceChanged` | User comes online or goes offline |
| `NotificationReceived` | Mention or reaction notification |
| `DmCreated` | New DM conversation started |

---

## Data persistence principles

- **Persist-before-broadcast** — messages are written to PostgreSQL before being broadcast to clients. No phantom messages.
- **Hard deletes** — no soft deletes anywhere in the system.
- **Frontend outbox** — the frontend queues messages in IndexedDB during connectivity gaps and replays them on reconnect.
- **30-day message TTL** — messages older than 30 days are eligible for cleanup.

---

## Security

- **Magic byte validation** — all uploaded files are validated against their declared extension using header signatures. Prevents MIME-type spoofing regardless of client-supplied metadata.
- **Rate limiting** — sliding-window limits (configurable via `appsettings.json`) apply per-user to message sending, search, GIF search, and room creation. SignalR hub methods have an additional in-process rate limiter.
- **Token blocklist** — banned users are blocked via a Valkey-backed blocklist checked on every authenticated request. A 30-second in-memory fallback cache keeps recently-banned users blocked during Valkey outages.
- **File path traversal protection** — `LocalFileStorageService` and file-serving endpoints both validate that resolved paths remain inside the upload directory before reading or deleting.
- **Content-type sanitisation** — file-serving responses strip unsafe content-type headers, falling back to `application/octet-stream`.
- **Docker image pinning** — base images in both Dockerfiles are pinned to SHA256 digests to prevent supply-chain drift.

---

## Observability

- **`/health`** — liveness endpoint; returns 200 if the process is running.
- **`/ready`** — readiness endpoint; checks PostgreSQL and Valkey connectivity before returning 200. Used by Docker health checks and load balancers.
- **Error boundaries** — the React frontend wraps major UI regions (Sidebar, MessageList, Notifications, Admin tabs) in error boundaries so a component crash degrades gracefully instead of blanking the page.

---

## Authentication flow

```
1. User visits LittleChat
2. ASP.NET Core OIDC middleware redirects to IdP
3. User authenticates at IdP
4. IdP redirects back with authorisation code
5. Backend exchanges code for tokens at IdP token endpoint
6. JWT issued to browser (stored in localStorage)
7. All API calls and SignalR connections authenticated with JWT
```

---

## File uploads

Files are uploaded via `POST /api/uploads`. The backend stores them on the local filesystem at `UPLOAD_PATH`. The frontend fetches files via authenticated URLs. There is no CDN or object storage — uploads live on the same host as the backend container.

For production, mount `UPLOAD_PATH` as a named Docker volume to ensure files survive container restarts.
