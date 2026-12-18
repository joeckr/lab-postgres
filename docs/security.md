# Security & Hardened Architecture

This repository targets **Docker Hardened Images (DHI) PostgreSQL** (`dhi.io/postgres`) under the Kubernetes **Pod Security Standards (PSS) `restricted`** profile.

---

## DHI PostgreSQL Specifics

1. **Non-Root UID/GID `70`**: `dhi.io/postgres` runs as the unprivileged `postgres` user (`70:70`). The chart sets `runAsNonRoot: true`, `runAsUser: 70`, `runAsGroup: 70`, and `fsGroup: 70`.
2. **Versioned `PGDATA` Path**: DHI Postgres stores data under `/var/lib/postgresql/<MAJOR_VERSION>/data` rather than `/var/lib/postgresql/data`. The chart mounts the persistent volume at the parent `/var/lib/postgresql` directory so versioned subdirectories persist cleanly.
3. **Read-Only Root Filesystem**: Because `readOnlyRootFilesystem: true` is enforced by default, the chart mounts writable `emptyDir` volumes at `/var/run/postgresql` (Unix domain sockets and lock files) and `/tmp`.
4. **Minimal/Distroless Probes**: Liveness and readiness probes invoke `pg_isready` directly via `exec` without relying on `/bin/sh`.

---

## Kubernetes PSS `restricted` Compliance Matrix

| Security Dimension | Restricted Standard Requirement | Implementation in `deploy/helm/` |
|---|---|---|
| **Workload Execution** | Non-root UID (`runAsNonRoot: true`) | `runAsNonRoot: true`, `runAsUser: 70`, `runAsGroup: 70`, `fsGroup: 70` |
| **Root Filesystem** | Read-only root filesystem | `readOnlyRootFilesystem: true` with `emptyDir` at `/var/run/postgresql` and `/tmp` |
| **Capabilities** | Drop `ALL` capabilities | `capabilities.drop: ["ALL"]` |
| **Privilege Escalation** | Prohibited | `allowPrivilegeEscalation: false` |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Service Account Token** | Disabled unless required | `automountServiceAccountToken: false` |
| **Port Binding** | Unprivileged (> 1024) | Listens on TCP port `5432` |
| **Network Isolation** | Restrict ingress to DB port | Optional `NetworkPolicy` restricting TCP `5432` |
