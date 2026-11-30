# Gitea & authentik OIDC SSO Runbook

Complete working configuration for OpenID Connect (OIDC) login and seamless post-logout redirection between **authentik** and **Gitea**.

---

## Architecture & Endpoints

* **Gitea Base URL:** `https://<yourhost>.<your-tailscale-MagicDNS>.ts.net/`
* **authentik Base URL:** `https://<yourhost>.<your-tailscale-MagicDNS>.ts.net:9000`
* **OIDC Auto Discovery URL:** `https://<yourhost>.<your-tailscale-MagicDNS>.ts.net:9000/application/o/gitea/.well-known/openid-configuration`
* **OAuth2 Callback URL:** `https://<yourhost>.<your-tailscale-MagicDNS>.ts.net/user/oauth2/authentik/callback`

---

## Prerequisites:

* **tailscale** running on the host with the following serve rules:
```bash
tailscale funnel --bg --https=443 3000
tailscale serve --bg --https=9000 9000
tailscale serve --bg --https=8082 8082
```
* The funnel is only optional if external access to gitea is desired, otherwise they can all be tailscale serve rules
* **NOTE:** Ensure these are NOT running before the stack starts. As seen in my `toolstack` repo, create systemd services that check so these get properly started and stopped after starting and stopping the stack... (or do it manually, if you do not, the stack will fail to start)

## 1. Login Configuration (OIDC Authorization)

### authentik: OAuth2/OpenID Connect Provider (`gitea`)
Navigate to **Applications > Providers > Gitea**:

* **Name:** `Gitea`
* **Client type:** `Confidential`
* **Redirect URIs/Origins:**
  * **Matching Mode:** `Strict`
  * **Type:** `Authorization`
  * **URI:** `https://<yourhost>.<your-tailscale-MagicDNS>.ts.net/user/oauth2/authentik/callback`
* **Signing Key:** `authentik Self-signed Certificate`
* **Advanced flow settings:**
  * **Authentication Flow:** `default-authentication-flow`

### Gitea: Authentication Source
Navigate to **Site Administration > Authentication Sources**:

* **Authentication Type:** `OAuth2`
* **Authentication Name:** `authentik` *(must match the `<name>` segment in `/user/oauth2/<name>/callback`)*
* **OAuth2 Provider:** `OpenID Connect`
* **Client ID (Key):** `<Client ID from authentik provider>`
* **Client Secret:** `<Client Secret from authentik provider>`
* **OpenID Connect Auto Discovery URL:** `https://<yourhost>.<your-tailscale-MagicDNS>.ts.net:9000/application/o/gitea/.well-known/openid-configuration`

---

## 2. Logout Configuration (Auto-Redirect to Gitea)

### Step A: Create the Redirect Stage
Navigate to **Flows and Stages > Stages > Create > Redirect Stage**:

* **Name:** `gitea-post-logout-redirect`
* **Mode:** `Static`
* **Target URL:** `https://<yourhost>.<your-tailscale-MagicDNS>.ts.net/`

### Step B: Create the Invalidation Flow
Navigate to **Flows and Stages > Flows > Create**:

* **Name:** `gitea-invalidation-flow`
* **Title:** `gitea-invalidation-flow`
* **Slug:** `gitea-invalidation-flow`
* **Designation:** `Invalidation`

Open **gitea-invalidation-flow > Stage Bindings > Bind existing stage**:

* **Stage:** `gitea-post-logout-redirect`
* **Order:** `10`

### Step C: Update the authentik Provider
Navigate to **Applications > Providers > Gitea**:

* **Redirect URIs/Origins:** Keep **only** the `Strict | Authorization` callback entry. Do **not** add a `Post Logout` entry.
* **Logout URI:** *(Leave completely blank)*
* **Advanced flow settings:**
  * **Invalidation Flow:** `gitea-invalidation-flow`

---

## Troubleshooting Notes

* **Why `Logout URI` must be blank:** Gitea does not expose an OIDC front-channel or back-channel logout notification endpoint. Pointing `Logout URI` to the OAuth callback URL causes authentik to load `/user/oauth2/authentik/callback` without `code`/`state` parameters, triggering `400 Bad Request`.
* **Why `Strict Post Logout` URI is omitted:** Gitea's RP-initiated logout request sends `client_id` and `post_logout_redirect_uri` without `id_token_hint`. Having a `Post Logout` redirect entry triggers `end-session` parameter validation failures (`400 Bad Request`), whereas omitting it allows `gitea-invalidation-flow` and its `Static` Redirect Stage to bounce the user directly back to Gitea.
* **Application-only vs. Global SSO logout:** Because `gitea-invalidation-flow` does not bind a `User Logout` stage, signing out of Gitea ends the Gitea session and redirects back to Gitea while keeping the main authentik session active.
