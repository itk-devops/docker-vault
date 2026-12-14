# Hashicorp vault docker

This repository contains a simple hashicorp vault docker compose setup that is proxied through nginx and behind trafik.

## Requirements

ITK Development docker setup: https://github.com/itk-dev/devops_itkdev-docker

On a server, Traefik and the external Docker network `frontend` must exist.
The `devops_server_setup` repository installs both.

## Services

| Service    | Image                            | Purpose                                                  |
|------------|----------------------------------|----------------------------------------------------------|
| `vault`    | `hashicorp/vault:${VAULT_VERSION}` | Vault server with Raft storage. It listens on port 8200. |
| `nginx`    | `nginx/nginx-unprivileged:alpine` | Reverse proxy to `vault:8200`. It listens on port 8080.  |
| `promtail` | `grafana/promtail`               | Sends the Vault logs to Loki. Server file only.          |

Traffic goes from Traefik to nginx and then to Vault.
Vault does not use TLS. Traefik ends TLS.

The diagram shows the path of a request and the path of the logs on a server.

```mermaid
flowchart LR
    client([Client]) -->|HTTP, entrypoint web| traefik[Traefik]
    traefik -.->|redirect-to-https| client
    client -->|HTTPS, entrypoint websecure| traefik
    traefik -->|network frontend| nginx["nginx :8080"]
    nginx -->|"proxy_pass http://vault:8200"| vault["vault :8200"]
    vault -->|"vault.log, audit.log"| logs[(".docker/data/logs")]
    logs --> promtail[promtail]
    promtail -->|PROMTAIL_CLIENT_URL| loki[Loki]
```

## Compose files

- `docker-compose.yml` is for local development.
  The default for `VAULT_VERSION` is set in the file.
- `docker-compose.server.yml` is for servers.
  It adds `promtail` and the `restart: unless-stopped` policy.
  It sets the Traefik routers for HTTP (redirect to HTTPS) and HTTPS.
  `VAULT_VERSION` is required.

## Configuration

Set these variables in `.env` (shared defaults) or in `.env.local` (git ignores this file):

| Variable                | Used in                     | Purpose                                      |
|-------------------------|-----------------------------|----------------------------------------------|
| `COMPOSE_PROJECT_NAME`  | both files                  | Name of the Traefik routers.                 |
| `COMPOSE_DOMAIN`        | `docker-compose.yml`        | Host name for the local Traefik router.      |
| `COMPOSE_SERVER_DOMAIN` | `docker-compose.server.yml` | Host name for the server Traefik routers.    |
| `VAULT_VERSION`         | both files                  | Tag of the `hashicorp/vault` image.          |
| `PROMTAIL_CLIENT_URL`   | `docker-compose.server.yml` | Loki push URL for `promtail`.                |

Do not put secrets in `.env`. The repository tracks this file.

The Vault configuration is in `.docker/data/config/config.hcl`:

- The UI is on.
- Storage is Raft in `/vault/data`.
- The TCP listener is on `[::]:8200` with TLS off.
- Telemetry for Prometheus is on.
- Logs go to `/vault/logs/vault.log`.

## Data

Vault data stays in `.docker/data/` on the host:

- `data/` holds the Raft storage.
- `logs/` holds `vault.log` and `audit.log`.
- `config/` holds `config.hcl`.
- `file/` is for the file backend. Vault does not use it now.
- `promtail/` holds the `promtail` position file.

A `pre_start` step runs `chown` on these folders to UID 100 and GID 1000.
Back up `.docker/data/data/`. Without it, you lose all secrets.

## Run on a server

Use `idc` or Docker Compose with the server file:

```shell
docker compose -f docker-compose.server.yml up -d
```

To update, change `VAULT_VERSION`, then run `docker compose -f docker-compose.server.yml pull`
and `docker compose -f docker-compose.server.yml up -d`.

The diagram shows the update steps.

```mermaid
flowchart LR
    A[Change VAULT_VERSION] --> B[docker compose pull]
    B --> C[docker compose up -d]
    C --> D[Vault starts sealed]
    D --> E[Unseal Vault]
```

## Initialize and unseal

Vault starts sealed.
After the first start, run `vault operator init` in the `vault` container.
Store the unseal keys and the root token in the password manager.
Do not store them in this repository.

After each reboot of the server, unseal Vault again with the unseal keys.

The diagram shows when you initialize and unseal Vault.

```mermaid
flowchart TD
    start[Vault container starts] --> sealed[Vault is sealed]
    sealed --> init{First start?}
    init -->|Yes| op["vault operator init"]
    op --> store[Store keys and root token in the password manager]
    store --> unseal[Unseal with the unseal keys]
    init -->|No| unseal
    unseal --> ready[Vault is ready]
    ready -->|Server reboots| start
```

## Audit log

`promtail` reads `/app/logs/audit.log` and `/app/logs/vault.log`.
Enable a file audit device with the path `/vault/logs/audit.log`
to fill the audit log:

```shell
vault audit enable file file_path=/vault/logs/audit.log
```

## Links

 * https://developer.hashicorp.com/vault/tutorials/getting-started/getting-started-intro
 * https://developer.hashicorp.com/vault/docs/concepts/tokens
