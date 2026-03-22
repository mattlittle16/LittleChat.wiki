# Admin Guide

The LittleChat admin panel is available to users who belong to the configured admin group (see [Configuration](Configuration) — `ADMIN_CLAIM_FIELD` / `ADMIN_CLAIM_VALUES`).

---

## Accessing the Admin Panel

The admin panel link appears at the top of the sidebar when you're logged in as an admin. Click it to open the panel.

---

## User Management

The admin panel shows all registered users with their display name and avatar.

### Actions

- **Ban a user** — Invalidates the user's active session and blocks them from logging in for a specified duration (in hours). Their messages remain visible.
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

> All users are automatically added to all channels. There are no private channels.

---

## Notes

- Admin status is determined entirely by your OIDC provider's group claim — it cannot be granted from within LittleChat.
- If you need to give someone admin access, add them to the relevant group in your identity provider.
