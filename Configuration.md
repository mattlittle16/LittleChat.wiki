# Configuration

LittleChat uses ASP.NET Core's standard configuration system, which means every setting can be provided as either:

- An **environment variable** on the `chat-backend` container (recommended for production — set in `.env` or `docker-compose`)
- An entry in **`appsettings.json`** or **`appsettings.Development.json`** (useful for local overrides)

Environment variables take precedence over file-based config. For nested keys (e.g. `RateLimit:MessagesPerMinute`), use double-underscore as the separator: `RateLimit__MessagesPerMinute=120`.

---

## OIDC / Authentication

| Variable | Required | Default | Description |
|---|---|---|---|
| `OIDC_AUTHORITY` | ✅ | — | Issuer URL of your OIDC provider |
| `OIDC_CLIENT_ID` | ✅ | — | Client ID registered with your provider |
| `OIDC_CLIENT_SECRET` | ✅ | — | Client secret from your provider |
| `OIDC_SKIP_RESPONSE_VALIDATION` | | `false` | Set `true` for providers using hybrid flow (e.g. Authentik) |

### JWT claims used

| Claim | Purpose |
|---|---|
| `sub` | Unique, stable user identifier (required) |
| `preferred_username` | Display name — checked first (required if `name` absent) |
| `name` | Display name — fallback if `preferred_username` absent |
| `picture` | Seeds avatar URL on first login only |
| `groups` | Admin group membership — field name is configurable |

---

## Admin

| Variable | Required | Default | Description |
|---|---|---|---|
| `ADMIN_CLAIM_FIELD` | | `groups` | JWT claim field that contains group membership |
| `ADMIN_CLAIM_VALUES` | | `app-admin` | Comma-separated list of values that grant admin access |

Example: if your IdP puts admin group in `roles` with value `admins`:
```
ADMIN_CLAIM_FIELD=roles
ADMIN_CLAIM_VALUES=admins
```

---

## Database

| Variable | Required | Default | Description |
|---|---|---|---|
| `POSTGRES_CONNECTION_STRING` | ✅ | — | Full Npgsql connection string |

Example:
```
POSTGRES_CONNECTION_STRING=Host=chat-db;Database=littlechat;Username=postgres;Password=yourpassword
```

---

## Redis / Valkey

| Variable | Required | Default | Description |
|---|---|---|---|
| `VALKEY_CONNECTION_STRING` | ✅ | — | Connection string for Valkey/Redis (used for presence and SignalR backplane) |

Example:
```
VALKEY_CONNECTION_STRING=valkey:6379
```

---

## Application

| Variable | Required | Default | Description |
|---|---|---|---|
| `CORS_ORIGIN` | ✅ | — | Public URL of your LittleChat instance (e.g. `https://chat.example.com`) |
| `UPLOAD_PATH` | | `/uploads` | Filesystem path for uploaded files (should be a mounted volume) |
| `MESSAGE_PAGE_SIZE` | | `100` | Number of messages loaded per page when scrolling back |
| `ASPNETCORE_ENVIRONMENT` | | `Production` | Set to `Development` for verbose logging |
| `ASPNETCORE_URLS` | | `http://+:5000` | Bind address for the backend |

---

## Rate Limiting

Rate limits are configured under the `RateLimit` key. All values are **requests per minute per user**.

| Key | Default | Description |
|---|---|---|
| `RateLimit:MessagesPerMinute` | `60` | Max messages sent via SignalR or REST per user |
| `RateLimit:SearchPerMinute` | `10` | Max full-text search requests per user |
| `RateLimit:GifSearchPerMinute` | `15` | Max GIF search requests per user |
| `RateLimit:RoomsPerMinute` | `5` | Max room/DM creation requests per user |

Like all ASP.NET Core configuration, these can be set in **either** `appsettings.json` / `appsettings.Development.json` **or** as environment variables on the `chat-backend` container. Environment variables use double-underscore (`__`) as the section separator:

```bash
# appsettings.json style
"RateLimit": { "MessagesPerMinute": 120 }

# Environment variable style (e.g. in .env or docker-compose)
RateLimit__MessagesPerMinute=120
RateLimit__SearchPerMinute=20
```

Environment variables take precedence over `appsettings.json` values.

---

## Optional

| Variable | Description |
|---|---|
| `KLIPY_API_KEY` | API key for Klipy GIF integration (leave blank to disable) |

---

## GitHub Actions Variables

These are set on your **fork of the repository** under **Settings → Secrets and variables → Actions → Variables** (not Secrets, and not `.env`). They are injected at CI build time, not at runtime.

| Variable | Description |
|---|---|
| `HEADSCRIPTS` | HTML injected into `<head>` of the frontend before the Docker image is built. Use this to add analytics, monitoring, or any other head-level scripts without modifying source files. |

### Example: adding an analytics snippet

1. Go to your GitHub repo → **Settings → Secrets and variables → Actions → Variables → New repository variable**
2. Name: `HEADSCRIPTS`
3. Value (example using a self-hosted Plausible instance):
```html
<script defer data-domain="chat.yourdomain.com" src="https://stats.yourdomain.com/js/script.js"></script>
```

If `HEADSCRIPTS` is not set, the placeholder is silently removed and the app works with no analytics.

---

## Example `.env` file

```bash
# OIDC
OIDC_AUTHORITY=https://your-idp.example.com/application/o/littlechat/
OIDC_CLIENT_ID=your-client-id
OIDC_CLIENT_SECRET=your-client-secret
OIDC_SKIP_RESPONSE_VALIDATION=false

# Admin
ADMIN_CLAIM_FIELD=groups
ADMIN_CLAIM_VALUES=app-admin

# Database
POSTGRES_PASSWORD=changeme
POSTGRES_DB=littlechat
POSTGRES_CONNECTION_STRING=Host=chat-db;Database=littlechat;Username=postgres;Password=changeme

# Valkey / Redis
VALKEY_CONNECTION_STRING=valkey:6379

# App
CORS_ORIGIN=https://chat.yourdomain.com
UPLOAD_PATH=/uploads
MESSAGE_PAGE_SIZE=100

# Optional
KLIPY_API_KEY=
```
