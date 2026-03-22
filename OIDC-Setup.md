# OIDC Setup

LittleChat uses OIDC for authentication. Any standards-compliant identity provider works. This page covers provider-specific configuration.

---

## How it works

LittleChat uses the **Authorization Code flow**. The backend handles all token exchange — the browser is redirected to your IdP, logs in, then redirected back. There is no username/password stored in LittleChat itself.

**Claims required from your IdP:**

| Claim | Required | Purpose |
|---|---|---|
| `sub` | ✅ | Unique user ID |
| `preferred_username` or `name` | ✅ | Display name |
| `email` | | User email |
| `picture` | | Avatar URL |
| `groups` (or custom field) | | Admin access |

---

## Authentik

> Set `OIDC_SKIP_RESPONSE_VALIDATION=true` for Authentik (it uses a hybrid flow that returns tokens in the authorization redirect, which is non-standard).

1. In Authentik, create a new **OAuth2/OpenID Provider**:
   - Name: `LittleChat`
   - Client type: `Confidential`
   - Redirect URI: `https://chat.yourdomain.com/signin-oidc`
   - Signing key: any RSA key
   - Scopes: `openid`, `profile`, `email`

2. Note the **Client ID** and **Client Secret**.

3. Create an **Application** backed by that provider.

4. Set these env vars:
   ```
   OIDC_AUTHORITY=https://authentik.yourdomain.com/application/o/<app-slug>/
   OIDC_CLIENT_ID=<client-id>
   OIDC_CLIENT_SECRET=<client-secret>
   OIDC_SKIP_RESPONSE_VALIDATION=true
   ```

5. For admin access, create a group in Authentik and add it to the property mapping so it appears in the `groups` claim:
   ```
   ADMIN_CLAIM_FIELD=groups
   ADMIN_CLAIM_VALUES=littlechat-admin
   ```

---

## Keycloak

1. In your Keycloak realm, create a new **Client**:
   - Client ID: `littlechat`
   - Client authentication: `On` (confidential)
   - Valid redirect URIs: `https://chat.yourdomain.com/signin-oidc`
   - Web origins: `https://chat.yourdomain.com`

2. Under **Credentials**, copy the client secret.

3. Set these env vars:
   ```
   OIDC_AUTHORITY=https://keycloak.yourdomain.com/realms/<your-realm>
   OIDC_CLIENT_ID=littlechat
   OIDC_CLIENT_SECRET=<client-secret>
   OIDC_SKIP_RESPONSE_VALIDATION=false
   ```

4. For admin, add a group mapper to the client so `groups` appears in the token:
   ```
   ADMIN_CLAIM_FIELD=groups
   ADMIN_CLAIM_VALUES=/littlechat-admin
   ```
   > Note: Keycloak prefixes group paths with `/`.

---

## Auth0

1. In Auth0, create a new **Regular Web Application**.

2. Under **Settings**:
   - Allowed Callback URLs: `https://chat.yourdomain.com/signin-oidc`
   - Allowed Logout URLs: `https://chat.yourdomain.com`

3. Note the **Domain**, **Client ID**, and **Client Secret**.

4. Set these env vars:
   ```
   OIDC_AUTHORITY=https://<your-tenant>.auth0.com/
   OIDC_CLIENT_ID=<client-id>
   OIDC_CLIENT_SECRET=<client-secret>
   OIDC_SKIP_RESPONSE_VALIDATION=false
   ```

5. For admin, create a Rule or Action to add a `groups` claim to the token.

---

## Authelia

1. In your Authelia config, add a new OIDC client:
   ```yaml
   identity_providers:
     oidc:
       clients:
         - id: littlechat
           secret: '<hashed-secret>'
           redirect_uris:
             - https://chat.yourdomain.com/signin-oidc
           scopes: [openid, profile, email, groups]
           grant_types: [authorization_code]
           response_types: [code]
   ```

2. Set these env vars:
   ```
   OIDC_AUTHORITY=https://auth.yourdomain.com
   OIDC_CLIENT_ID=littlechat
   OIDC_CLIENT_SECRET=<plain-secret>
   OIDC_SKIP_RESPONSE_VALIDATION=false
   ```

---

## Okta

1. In Okta, create a new **OIDC Web Application**:
   - Sign-in redirect URI: `https://chat.yourdomain.com/signin-oidc`
   - Sign-out redirect URI: `https://chat.yourdomain.com`

2. Set these env vars:
   ```
   OIDC_AUTHORITY=https://<your-okta-domain>/oauth2/default
   OIDC_CLIENT_ID=<client-id>
   OIDC_CLIENT_SECRET=<client-secret>
   OIDC_SKIP_RESPONSE_VALIDATION=false
   ```

---

## Troubleshooting

**Redirect URI mismatch** — The redirect URI registered with your IdP must exactly match `https://chat.yourdomain.com/signin-oidc` (no trailing slash).

**Missing claims** — If users can log in but have no display name, your IdP isn't returning `preferred_username` or `name`. Check your scope/claim configuration.

**Admin panel not visible** — Verify the `groups` claim is present in your JWT (use jwt.io to inspect) and that `ADMIN_CLAIM_FIELD` / `ADMIN_CLAIM_VALUES` match exactly.

**Authentik login loop** — Ensure `OIDC_SKIP_RESPONSE_VALIDATION=true` is set.
