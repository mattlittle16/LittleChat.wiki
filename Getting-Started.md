# Getting Started

LittleChat is distributed as Docker images on Docker Hub. You can have it running in a few minutes with Docker Compose.

---

## Prerequisites

- Docker Engine 24+ and Docker Compose v2
- An OIDC-compatible identity provider (see [OIDC Setup](OIDC-Setup))
- A domain name with HTTPS (required by most OIDC providers for redirect URIs)

---

## 1. Create the Compose file

Create a directory for LittleChat and save the following as `docker-compose.yml`:

```yaml
# LittleChat — self-hosted deployment
# Fill in your values, then: docker compose up -d

services:
  chat-backend:
    image: mituw16/littlechat:backend-latest
    expose:
      - "5000"
    volumes:
      - uploads:/uploads
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ASPNETCORE_URLS=http://+:5000
      # OIDC — any compliant IdP works (Keycloak, Auth0, Okta, Authelia, Authentik…)
      - OIDC_AUTHORITY=https://your-idp.example.com/application/o/littlechat/
      - OIDC_CLIENT_ID=your-client-id
      - OIDC_CLIENT_SECRET=your-client-secret
      # Set to true only if your IdP uses hybrid flow (Authentik users: set true)
      - OIDC_SKIP_RESPONSE_VALIDATION=false
      - POSTGRES_CONNECTION_STRING=Host=chat-db;Database=littlechat;Username=postgres;Password=changeme
      - VALKEY_CONNECTION_STRING=valkey:6379
      - UPLOAD_PATH=/uploads
      - CORS_ORIGIN=https://chat.yourdomain.com
      - MESSAGE_PAGE_SIZE=100
      # Admin group config — match your IdP's group claim
      - ADMIN_CLAIM_FIELD=groups
      - ADMIN_CLAIM_VALUES=app-admin
    depends_on:
      chat-db:
        condition: service_healthy
      valkey:
        condition: service_started
    restart: unless-stopped
    networks:
      - internal

  chat-frontend:
    image: mituw16/littlechat:frontend-latest
    expose:
      - "80"
    restart: unless-stopped
    networks:
      - internal

  chat-db:
    image: postgres:16-alpine
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=changeme
      - POSTGRES_DB=littlechat
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d littlechat"]
      interval: 5s
      timeout: 5s
      retries: 10
    restart: unless-stopped
    networks:
      - internal

  valkey:
    image: valkey/valkey:latest
    restart: unless-stopped
    networks:
      - internal

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      # Download nginx.conf from the LittleChat repo: docker/nginx/nginx.conf
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - chat-backend
      - chat-frontend
    restart: unless-stopped
    networks:
      - internal

volumes:
  postgres-data:
  uploads:

networks:
  internal:
    driver: bridge
```

---

## 2. Configure your environment

Edit the `docker-compose.yml` environment values:

| Variable | What to set |
|---|---|
| `OIDC_AUTHORITY` | Your IdP's issuer URL |
| `OIDC_CLIENT_ID` | Client ID from your IdP |
| `OIDC_CLIENT_SECRET` | Client secret from your IdP |
| `CORS_ORIGIN` | Public URL of your LittleChat instance |
| `POSTGRES_PASSWORD` | Change from the default |

See [Configuration](Configuration) for the full variable reference.

> **Note:** If you're running behind a separate reverse proxy (Traefik, Caddy, etc.) that handles TLS, point it at port 80 of the nginx container.

---

## 3. Start LittleChat

```bash
docker compose up -d
```

The database schema is applied automatically on first start. Open your browser at `http://localhost` (or your configured domain) — you'll be redirected to your OIDC provider to log in.

---

## Updating

```bash
docker compose pull
docker compose up -d
```

LittleChat applies any new database migrations automatically on startup.

---

## Image tags

Both images live in the same Docker Hub repo (`mituw16/littlechat`) and are distinguished by tag prefix:

| Tag | Description |
|---|---|
| `backend-latest` | Most recent stable backend build from `master` |
| `frontend-latest` | Most recent stable frontend build from `master` |
| `backend-<git-sha>` | Pin backend to a specific commit |
| `frontend-<git-sha>` | Pin frontend to a specific commit |
