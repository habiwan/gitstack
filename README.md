# CI/CD local git portable environment

Overview and operational notes for the self-hosted **authentik**, **Gitea**, **Gitea Actions Runner**, and **Leantime** stack deployed via Portainer on a Tailscale-connected host.
NOTE: This is fully operational on a Raspberry Pi 5 right now, hence the gitea choice, GitLab was giving me trouble with CPU architecture... apparently since September 17, 2026 (gitlab 19.4.11-ce.0) GitLab now publishes official linux/arm64 Docker images... 
Even with native linux/arm64 container images available, running the full Omnibus GitLab stack on ARM64 hardware—like a Raspberry Pi or an ARM single-board/homelab node—still has notable memory and I/O demands, so for me it was not worthwhile as I run lots of portainer docker stacks like this project-management stack on my pi and still got room for more!

*(Note: Full `docker-compose.yml` and `.env` definitions live alongside this file in the repository and are omitted here.)*

## 1. Stack Overview & Service Breakdown

All containers attach to an isolated bridge network (`internal_net`) for internal service-to-service DNS resolution, while specific host ports are published for Tailscale Serve / reverse proxy exposure.

### Identity & SSO Layer (`authentik`)
* **`postgresql` (`sso_postgres`):** PostgreSQL 16 database backing authentik. Includes a `pg_isready` healthcheck and persists data in `postgres_data`.
* **`redis` (`sso_redis`):** Ephemeral Redis cache and task broker for authentik sessions and background queues, monitored via `redis-cli ping`.
* **`authentik-server` (`authentik_server`):** Serves the authentik web UI, OIDC/OAuth2 endpoints, and authentication flows on host ports `9000` (HTTP) and `9444` (HTTPS mapped to container `9443`). `AUTHENTIK_TRUST_X_FORWARDED_FOR: true` ensures accurate client IP logging behind a reverse proxy or Tailscale Serve.
* **`authentik-worker` (`authentik_worker`):** Executes background tasks (outposts, emails, policy evaluation, notifications). Mounts `/var/run/docker.sock` to allow authentik to manage local Docker outpost containers if needed.

### Source Control & CI/CD Layer (`Gitea` + `act_runner`)
* **`gitea` (`gitea`):** Self-hosted Git service exposed on host port `3000` (HTTP) and `2022` (SSH mapped to container `22`).
  * **SSO-Only Enforcement:** `ENABLE_PASSWORD_SIGNIN_FORM=false`, `ENABLE_BASIC_AUTHENTICATION=false`, and `ALLOW_ONLY_EXTERNAL_REGISTRATION=true` disable local password logins and force users through authentik OIDC, automatically provisioning accounts on first login (`ENABLE_AUTO_REGISTRATION=true`).
  * **Reverse Proxy Alignment:** `ROOT_URL=https://${GITEA_DOMAIN}/`, `PROTOCOL=http`, and `TRUSTED_PROXIES=*` allow Gitea to listen over plain HTTP internally while generating `https://` links behind TLS termination.
* **`runner` (`gitea_runner`):** Rootless Docker-in-Docker (`latest-dind-rootless`) Gitea Actions runner for executing CI/CD workflows.
  * Connects internally to `http://gitea:3000` using `GITEA_RUNNER_REGISTRATION_TOKEN` and stores registration state in `runner_data`.
  * Runs with `privileged: true` and `apparmor=rootlesskit` so the nested rootless Docker daemon (`unix:///var/run/user/1000/docker.sock`) can spin up job containers using `slirp4netns` networking.
  * *Pending verification note:* Ensure `GITEA_RUNNER_REGISTRATION_TOKEN` matches a current runner registration token generated in Gitea (**Site Administration > Actions > Runners**) before relying on CI pipelines.

### Project Management Layer (`Leantime`)
* **`leantime_db` (`leantime_db`):** Dedicated MySQL 8.4 database for Leantime (`leantime_db_data`), isolated on `internal_net` without exposed host ports.
* **`leantime` (`leantime`):** Project management web application exposed on host port `8082` (mapped to container `8080`), persisting uploads in `leantime_userfiles` and `leantime_public`.

## 2. Optional Tailscale & Hairpin NAT Caveats

When hosting this stack on a Tailscale node using MagicDNS (`*.ts.net`) and Tailscale Serve / reverse proxying, keep these networking behaviors in mind:

### Hairpin / Split-DNS inside `gitea` (`extra_hosts`)
* **Why `extra_hosts: - ${GITEA_DOMAIN}:${TS_IP}` is required:** During the OIDC login flow, the `gitea` container must make a server-to-server backchannel HTTPS call to `https://${GITEA_DOMAIN}:9000/application/o/token/` to exchange the authorization code for tokens.
* Without `extra_hosts`, Docker's embedded DNS resolves the MagicDNS hostname to the host's Tailscale IP, which containers on a standard `bridge` network (`internal_net`) often cannot route back to (hairpin NAT limitation) or fail TLS SNI checks on. Mapping `${GITEA_DOMAIN}` directly to `${TS_IP}` ensures container-to-host routing succeeds over the Tailscale interface.

### TLS Termination & Port Mapping (`tailscale serve`)
* Because `authentik-server` (`9000`), `gitea` (`3000`), and `leantime` (`8082`) serve plain HTTP on their primary ports, **Tailscale Serve** (or a reverse proxy on the host) is expected to terminate HTTPS for `https://<host>.ts.net` (port `443` -> `localhost:3000`), `:9000` (`https://<host>.ts.net:9000` -> `localhost:9000`), and `:8082` (`https://<host>.ts.net:8082` -> `localhost:8082`).
* If Tailscale Serve is restarted or reset, verify that HTTPS proxying is active on all three ports (`443`, `9000`, `8082`), otherwise OIDC discovery (`https://...:9000/...`) and `ROOT_URL` redirects will fail with connection or protocol errors.

### Gitea Runner & Tailscale DNS
* Because `gitea_runner` connects to `GITEA_INSTANCE_URL=http://gitea:3000` over `internal_net`, runner registration and polling bypass Tailscale entirely.
* However, if CI jobs inside `act_runner` need to clone repositories or reach external services using `${GITEA_DOMAIN}`, the nested `slirp4netns` container network inherits DNS from the host—ensure Tailscale MagicDNS (`100.100.100.100`) is reachable or pass `extra_hosts` to job containers if a workflow fails to resolve `*.ts.net`.

### SSH Git Operations (`2022`)
* Gitea advertises SSH clone URLs on port `2022` (`GITEA__server__SSH_PORT=2022`). Tailscale Serve only proxies HTTP/HTTPS traffic, so Git SSH traffic on port `2022` travels directly over the Tailscale WireGuard interface to the host's mapped port `2022`.
