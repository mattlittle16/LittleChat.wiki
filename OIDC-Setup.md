# OIDC Setup

LittleChat uses OIDC for authentication. Any standards-compliant identity provider works.

---

## How it works

LittleChat uses the **Authorization Code flow**. The backend handles all token exchange — the browser is redirected to your IdP, the user logs in, then is redirected back. No username or password is stored in LittleChat itself.

---

## What LittleChat needs from your IdP

### Required claims

| Claim | Purpose |
|---|---|
| `sub` | Unique, stable user identifier |
| `preferred_username` or `name` | Display name (checked in that order) |

### Optional claims

| Claim | Purpose |
|---|---|
| `picture` | Seeds the user's avatar on first login |
| `groups` (or configurable) | Grants admin access when the value matches `ADMIN_CLAIM_VALUES` |

> `picture` and display name are only read on the user's **first login**. After that, users manage their own display name and avatar through the profile page — changes in your IdP will not overwrite them.

---

## Required scopes

At minimum, request the `openid` and `profile` scopes. The `profile` scope is what exposes `preferred_username`, `name`, and `picture`.

If you want admin group membership in the token, your IdP must be configured to include the `groups` (or equivalent) claim. The claim field name and expected value are both configurable — see [Configuration](Configuration).

---

## Redirect URI

Register the following as an allowed redirect URI in your IdP:

```
https://chat.yourdomain.com/signin-oidc
```

---

## Provider compatibility

LittleChat works with any OIDC-compliant provider (Keycloak, Auth0, Okta, Authelia, Authentik, and others).

One exception: **Authentik** uses a hybrid flow that returns tokens in the authorization redirect, which is non-standard. Set `OIDC_SKIP_RESPONSE_VALIDATION=true` when using Authentik. For all other providers, leave it at the default `false`.

---

## Troubleshooting

**Redirect URI mismatch** — The redirect URI registered with your IdP must exactly match `https://chat.yourdomain.com/signin-oidc` (no trailing slash, correct scheme).

**No display name shown** — Your IdP isn't returning `preferred_username` or `name`. Check that the `profile` scope is granted and the claim is included in the ID token.

**Admin panel not visible** — Verify the groups claim is present in your token and that `ADMIN_CLAIM_FIELD` / `ADMIN_CLAIM_VALUES` match it exactly. See [Configuration](Configuration).

**Authentik login loop** — Set `OIDC_SKIP_RESPONSE_VALIDATION=true`.
