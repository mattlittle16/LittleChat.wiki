# Admin Guide

The LittleChat admin panel is available to users who belong to the configured admin group (see [Configuration](Configuration) — `ADMIN_CLAIM_FIELD` / `ADMIN_CLAIM_VALUES`).

---

## Accessing the Admin Panel

The admin panel link appears at the top of the sidebar when you're logged in as an admin. Click it to open the panel.

---

## User Management

The admin panel shows all registered users with their display name and avatar.

### Actions

- **Ban a user** — Invalidates the user's active session and blocks them from logging in for a specified duration (in hours). Their messages remain visible. The ban takes effect immediately via a Valkey-backed blocklist checked on every request; a 30-second in-memory fallback ensures the ban holds even during brief Valkey outages.
- **Unban a user** — Lifts an active ban immediately, restoring access.

> Users are created automatically on first login via OIDC. There is no manual user creation.

---

## Audit Log

All admin actions are recorded in an audit log showing:

- Timestamp
- Admin who performed the action
- Action type
- Target user or resource

The audit log is append-only and cannot be cleared through the UI.

---

## Channels

Admins can:

- Create new channels
- Delete existing channels (and all their message history)

> New users are automatically added to the **General** channel only. All other public topics must be discovered and joined manually via the topic browser.

---

## Notes

- Admin status is determined entirely by your OIDC provider's group claim — it cannot be granted from within LittleChat.
- If you need to give someone admin access, add them to the relevant group in your identity provider.
