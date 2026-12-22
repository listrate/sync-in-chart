# Sync-in Helm Chart

A Helm chart for [Sync-in](https://sync-in.com) — an open-source collaborative platform — with optional **OnlyOffice DocumentServer** and **Draw.io** for in-browser editing.

```sh
helm install sync-in oci://ghcr.io/listrate/charts/sync-in \
  --set mariadb.rootPassword=MyDbPass \
  --set auth.encryptionKey=MyEncKey \
  --set auth.token.access.secret=MyAccessSecret \
  --set auth.token.refresh.secret=MyRefreshSecret
```

## Secret management

The chart provides three ways to manage secrets, with clear separation of concerns:

### 1. Inline values (simplest)

Put secrets directly in `--set` flags or a values file. The chart renders `environment.yaml` with all values.

```sh
helm install sync-in ./sync-in \
  --set mariadb.rootPassword=MyDbPass \
  --set auth.encryptionKey=MyEncKey \
  --set auth.token.access.secret=MyAccessSecret \
  --set auth.token.refresh.secret=MyRefreshSecret
```

### 2. Field-level secrets (keep values out of Git)

Pre-create a Kubernetes Secret with individual keys, then reference it via `existingSecret` + `*SecretKey` fields. The chart **still renders `environment.yaml`** — only the referenced sensitive values come from your Secret.

```sh
kubectl create secret generic sync-in-auth \
  --from-literal=encryptionKey=MyEncKey \
  --from-literal=accessSecret=MyAccessSecret \
  --from-literal=refreshSecret=MyRefreshSecret

helm install sync-in ./sync-in \
  --set mariadb.rootPassword=MyDbPass \
  --set auth.existingSecret=sync-in-auth \
  --set auth.encryptionKeySecretKey=encryptionKey \
  --set auth.token.access.secretSecretKey=accessSecret \
  --set auth.token.refresh.secretSecretKey=refreshSecret
```

The same pattern works for OnlyOffice:

```sh
kubectl create secret generic sync-in-oo \
  --from-literal=jwtSecret=MyOOSecret

helm install sync-in ./sync-in \
  --set onlyoffice.enabled=true \
  --set onlyoffice.existingSecret=sync-in-oo \
  --set onlyoffice.jwtSecretKey=jwtSecret
```

> **Important**: `helm template` won't resolve `lookup` values (no API server). Use `helm install/upgrade` directly when using `existingSecret`.

### 3. Full-file override (self-managed config)

Set `syncin.existingEnvSecret` to the name of a Secret containing key `environment.yaml`. The chart **skips all `environment.yaml` generation** and mounts your file directly. Use this for LDAP, advanced OIDC, or fully self-managed config.

```sh
kubectl create secret generic sync-in-full-env \
  --from-file=environment.yaml=./my-environment.yaml

helm install sync-in ./sync-in \
  --set mariadb.rootPassword=MyDbPass \
  --set syncin.existingEnvSecret=sync-in-full-env
```

### Which approach should I use?

| Use case | Approach |
|---|---|
| Quick dev/test | Inline values (#1) |
| Production, keep secrets out of Git | Field-level secrets (#2) |
| LDAP or custom config not covered by chart values | Full-file override (#3) |

## Common deployments

### Built-in MariaDB (default)

```sh
helm install sync-in ./sync-in \
  --set mariadb.rootPassword=MyDbPass \
  --set auth.encryptionKey=MyEncKey \
  --set auth.token.access.secret=MyAccessSecret \
  --set auth.token.refresh.secret=MyRefreshSecret
```

### External database

```sh
helm install sync-in ./sync-in \
  --set mariadb.enabled=false \
  --set externalDatabase.host=my-mysql.svc.local \
  --set externalDatabase.user=syncin \
  --set externalDatabase.password=MyDbPass \
  --set auth.encryptionKey=MyEncKey \
  --set auth.token.access.secret=MyAccessSecret \
  --set auth.token.refresh.secret=MyRefreshSecret
```

### With OnlyOffice + HTTPRoute

```sh
helm install sync-in ./sync-in \
  --set mariadb.rootPassword=MyDbPass \
  --set auth.encryptionKey=MyEncKey \
  --set auth.token.access.secret=MyAccessSecret \
  --set auth.token.refresh.secret=MyRefreshSecret \
  --set onlyoffice.enabled=true \
  --set onlyoffice.jwtSecret=MyOOSecret \
  --set route.enabled=true \
  --set route.hostnames[0]=drive.example.com
```

### OIDC authentication

```sh
helm install sync-in ./sync-in \
  --set mariadb.rootPassword=MyDbPass \
  --set auth.encryptionKey=MyEncKey \
  --set auth.token.access.secret=MyAccessSecret \
  --set auth.token.refresh.secret=MyRefreshSecret \
  --set auth.provider=oidc \
  --set auth.oidc.issuerUrl=https://auth.example.com/realms/main \
  --set auth.oidc.clientId=sync-in \
  --set auth.oidc.clientSecret=MyClientSecret \
  --set auth.oidc.redirectUri=https://drive.example.com/api/auth/oidc/callback \
  --set 'auth.oidc.options.autoCreatePermissions={personal_space,spaces_access}' \
  --set auth.oidc.options.adminRoleOrGroup=admins \
  --set auth.oidc.options.enablePasswordAuth=true
```

> `redirectUri` **must** end with `/api/auth/oidc/callback`.

### With Draw.io

```sh
helm install sync-in ./sync-in \
  --set mariadb.rootPassword=MyDbPass \
  --set auth.encryptionKey=MyEncKey \
  --set auth.token.access.secret=MyAccessSecret \
  --set auth.token.refresh.secret=MyRefreshSecret \
  --set drawio.enabled=true \
  --set route.enabled=true \
  --set route.hostnames[0]=drive.example.com
```

Sync-in builds the Draw.io URL from `syncin.publicUrl` (or `route.hostnames[0]`
when the route is enabled), so set one of them when enabling Draw.io. To use an
external Draw.io server instead of the bundled Deployment, set
`syncin.existingEnvSecret` with
`applications.files.editors.drawio.externalServer` in your own `environment.yaml`.

## Configuration

### Server

| Parameter | Default | Description |
|---|---|---|
| `syncin.image.tag` | `2.7.1` | Sync-in server image tag |
| `syncin.replicas` | `1` | Number of replicas |
| `syncin.publicUrl` | `""` | Canonical public URL; derived from `route.hostnames[0]` when empty |
| `syncin.readinessProbe.enabled` | `true` | Probe `/healthz/ready` |
| `syncin.livenessProbe.enabled` | `true` | Probe `/healthz/live` |

### Required auth values

| Parameter | Description |
|---|---|
| `auth.encryptionKey` | Server encryption key |
| `auth.token.access.secret` | Access token secret |
| `auth.token.refresh.secret` | Refresh token secret |

When using `auth.existingSecret`, set the corresponding `*SecretKey` fields instead and omit the inline values.

### OnlyOffice

| Parameter | Default | Description |
|---|---|---|
| `onlyoffice.enabled` | `false` | Enable OnlyOffice DocumentServer |
| `onlyoffice.image.tag` | `9.3.1.2` | Pinned to match upstream (9.4.0.1 can break Firefox) |
| `onlyoffice.jwtSecret` | `""` | JWT secret (must match between sync-in and onlyoffice) |
| `onlyoffice.existingSecret` | `""` | Existing Secret name for JWT secret |
| `onlyoffice.jwtSecretKey` | `""` | Key in `onlyoffice.existingSecret` |

### Draw.io

| Parameter | Default | Description |
|---|---|---|
| `drawio.enabled` | `false` | Deploy the bundled Draw.io server |
| `drawio.image.tag` | `32.8.8` | Draw.io image tag |
| `drawio.resources` | `{}` | Resource requests/limits |

### HTTPRoute (Gateway API)

| Parameter | Default | Description |
|---|---|---|
| `route.enabled` | `false` | Create an HTTPRoute |
| `route.hostnames` | `[]` | Hostnames for the route |
| `route.parentRefs[0].name` | `envoy-external` | Gateway name |

### MariaDB

| Parameter | Default | Description |
|---|---|---|
| `mariadb.enabled` | `true` | Deploy built-in MariaDB (mariadb:11) |
| `mariadb.database` | `sync_in` | Database name |
| `mariadb.rootPassword` | `""` | Root password (required) |
| `mariadb.resources` | `{}` | Resource requests/limits |
| `mariadb.persistence.enabled` | `true` | Persist MariaDB data |
| `mariadb.persistence.size` | `10Gi` | PVC size |
| `mariadb.persistence.storageClass` | `""` | Storage class |

### External database

| Parameter | Default | Description |
|---|---|---|
| `externalDatabase.host` | `""` | External MySQL host |
| `externalDatabase.port` | `3306` | External MySQL port |
| `externalDatabase.user` | `root` | Database user |
| `externalDatabase.password` | `""` | Database password |
| `externalDatabase.database` | `sync_in` | Database name |
| `externalDatabase.url` | `""` | Full connection URL (overrides host/user/password) |

### Persistence

| Parameter | Default | Description |
|---|---|---|
| `persistence.data.enabled` | `true` | Persist sync-in app data |
| `persistence.data.size` | `10Gi` | PVC size |
| `persistence.data.storageClass` | `""` | Storage class |

## Architecture

```
HTTPRoute → nginx:alpine (reverse proxy)
  ├── /            → sync-in:8080
  ├── /onlyoffice/ → onlyoffice:80    (gated by onlyoffice.enabled)
  └── /drawio/     → drawio:8080      (gated by drawio.enabled)
                            │
                    ┌───────┴───────┐
                    │  sync-in:8080 │
                    └───────┬───────┘
                            │
                mariadb:11  (single Deployment)
```

- **Database**: `mariadb:11` single-instance Deployment (matches official docker-compose)
- **External access**: Gateway API HTTPRoute (not Ingress)
- **OnlyOffice**: Disabled by default, uses `onlyoffice/documentserver:9.3.1.2`
- **Draw.io**: Disabled by default, uses `jgraph/drawio:32.8.8`
- **Probes**: MariaDB waits for InnoDB; sync-in probes `/healthz/ready` and `/healthz/live`

## Changelog

### 6.0.0

- **Breaking (image)**: Sync-in 2.7.0 → 2.7.1 (`appVersion: 2.7.1`). Adds Photopea image editing (disabled by default and not exposed by the chart), office editor themes, window manager improvements, and a security fix [GHSA-6vr9-373m-gqc8](https://github.com/Sync-in/server/security/advisories/GHSA-6vr9-373m-gqc8) for office-editor token validation. No values change is required.
- **Draw.io**: bundled image 32.4.1 → 32.8.8, the last Tomcat-based image, with security fixes GHSA-4q7r-4c32-hxqp and GHSA-fjgc-8xgj-rvh4 plus CORS/link fixes. Draw.io remains disabled by default. The 33.x workerd rewrite is deliberately not included.
- **Chart**: major bump from 5.0.0 follows the chart's server-image change policy.

### 5.0.0

- **Breaking (image)**: Sync-in 2.6.0 → 2.7.0 (`appVersion: 2.7.0`). Includes the resumable chunked-upload API, "Keep both" conflict handling, folder sizes in sync workflows, and security fixes [GHSA-8rmv-4f4p-v9jg](https://github.com/Sync-in/server/security/advisories/GHSA-8rmv-4f4p-v9jg) (high: link permissions added to an existing share were not intersected with the caller's own permissions) and GHSA-wfx5-p4q9-x8pj (overwrite permission enforcement).
- **No values change required**: `applications.files.maxUploadSize` is deprecated upstream in favour of `applications.files.transfers.{maxUploadSize,maxChunkSize}`; the old key and the old `SYNCIN_APPLICATIONS_FILES_MAXUPLOADSIZE` env var still work. The chart never set either, so nothing to migrate.
- **Database**: schema migration `0008` is applied automatically on startup (and is now idempotent).
- **Maintenance**: fixed the Renovate `allowedVersions` range for OnlyOffice, which was invalid under `versioning=docker` and had silently stopped Renovate from raising any PRs since 2026-10-17.

### 4.0.0

- **Breaking (feature)**: Sync-in 2.5.0 → 2.6.0 (`appVersion: 2.6.0`). New `syncin.publicUrl` value, rendered as `server.publicUrl`; derived from `route.hostnames[0]` when unset.
- **New**: optional bundled Draw.io (`drawio.enabled`) — Deployment, Service, `/drawio/` nginx location and `applications.files.editors.drawio`.
- **OnlyOffice**: pin `9.3.1.2` to match upstream (9.4.0.1 can fail in Firefox when Analytics.js is blocked).
- **nginx**: forward `$http_host` (Host / X-Forwarded-Host) instead of `$host`, matching upstream; preserves non-standard ports.
- **Probes**: MariaDB readiness via `healthcheck.sh --connect --innodb_initialized`; sync-in readiness/liveness via `/healthz/ready` and `/healthz/live`.
- **Fix**: `requireVerifiedEmail` is now part of the `environment.yaml` checksum (it was missing from the checksum helper, so changing it did not restart the pod).
- **Refactor**: the env Secret and nginx ConfigMaps are rendered from a single helper each, removing drift between the template and its checksum source.

### 1.2.0

- **Breaking**: Replace `bitnami/mariadb-galera` subchart with inline `mariadb:11` Deployment matching the official docker-compose setup.
  - `mariadb-galera.*` values removed. Use `mariadb.rootPassword` instead of `mariadb-galera.rootUser.password`.
  - Single-instance MariaDB (no Galera cluster). Matches docker-compose behavior.
  - MariaDB data stored at `/var/lib/mysql` (same as docker-compose).

### 1.1.2

- Add `checksum/*` annotations to deployment pod templates so pods restart when secrets/configmaps change:
  - `deployment-syncin.yaml`: checksum over `secret-env.yaml` (environment config)
  - `deployment-nginx.yaml`: checksum over both nginx ConfigMaps
  - `deployment-onlyoffice.yaml`: checksum over `secret-onlyoffice.yaml`
- Enable MySQL event scheduler at MariaDB startup (`event_scheduler=ON`) to prevent sync-in cache module from failing `SET GLOBAL event_scheduler = ON` on startup
