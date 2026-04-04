# LittleChat

LittleChat is a self-hosted, real-time group chat application built for trusted private groups. It's Slack-inspired and lightweight — channels, direct messages, reactions, file sharing, and rich text, all running on infrastructure you control. Authentication is handled entirely by your own OIDC identity provider; no accounts or passwords are managed by LittleChat itself.

**Docker Hub:** [mituw16/littlechat](https://hub.docker.com/r/mituw16/littlechat) · **Source:** [mattlittle16/LittleChat](https://github.com/mattlittle16/LittleChat)

---

## Features

- **Channels & Direct Messages** — Organised topic channels plus one-on-one DMs
- **Real-time messaging** — Instant delivery via SignalR WebSockets
- **Rich text editor** — Inline markdown authoring with live preview (Tiptap)
- **File & media attachments** — Images, videos, and files up to 200 MB per message
- **Emoji reactions** — React to any message with any emoji
- **@Mentions** — Notify specific users inline; unread badge on the bell icon
- **Notifications** — In-app alerts for mentions and emoji reactions
- **Highlights** — Star important messages; browse them per topic or DM
- **Bookmarks** — Personally bookmark messages for quick reference
- **Daily Digest** — Per-room summary of highlights, polls, and recent activity
- **Polls** — Single or multi-choice polls embedded directly in messages
- **Link previews** — URLs automatically unfurl with title and description
- **User profiles** — Avatar upload (with circular crop), display name
- **Onboarding wizard** — First-run setup guides new users
- **Drag-and-drop sidebar** — Reorder channels and topic groups
- **Global search** — Full-text search across all public channels
- **Dark / light theme** — Persisted per browser
- **URL-based navigation** — The browser URL reflects your current room or panel; reload lands you in the same place
- **Admin panel** — User management and audit log
- **Auto-update detection** — Banner prompts reload when a new version is deployed
- **OIDC authentication** — Any standards-compliant identity provider (Keycloak, Auth0, Okta, Authelia, Authentik, …)

---

## Screenshots

| | |
|---|---|
| ![Login](https://raw.githubusercontent.com/mattlittle16/LittleChat/master/docs/Login.png) | ![In-app light mode](https://raw.githubusercontent.com/mattlittle16/LittleChat/master/docs/InAppLight.png) |
| ![In-app dark mode](https://raw.githubusercontent.com/mattlittle16/LittleChat/master/docs/InAppDark.png) | ![Highlights](https://raw.githubusercontent.com/mattlittle16/LittleChat/master/docs/Highlights.png) |
| ![Bookmarks](https://raw.githubusercontent.com/mattlittle16/LittleChat/master/docs/Bookmarks.png) | ![Notifications](https://raw.githubusercontent.com/mattlittle16/LittleChat/master/docs/Notifications.png) |

---

## Quick Start

The fastest way to get LittleChat running is with Docker Compose. See **[Getting Started](Getting-Started)**.

---

## Wiki Pages

| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Deploy with Docker Compose in minutes |
| [Configuration](Configuration) | Full environment variable reference |
| [OIDC Setup](OIDC-Setup) | Provider-specific identity provider guides |
| [User Guide](User-Guide) | How to use LittleChat day-to-day |
| [Admin Guide](Admin-Guide) | Admin panel and user management |
| [Development Setup](Development-Setup) | Running LittleChat locally for development |
| [Architecture](Architecture) | Technical overview of the stack |

---

## Requirements

- Docker & Docker Compose
- An OIDC-compatible identity provider
- PostgreSQL 16+ (included in the example compose file)
- Valkey or Redis (included in the example compose file)
