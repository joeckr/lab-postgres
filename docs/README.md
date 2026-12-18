# Documentation

Detailed documentation for `lab-postgres` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Methods](deployment.md) — Kubernetes via Helm (OCI and local) and local Compose.
- [GitOps (Flux CD & External Secrets)](gitops.md) — Reconciling the OCI Helm chart with Flux CD and injecting credentials via External Secrets Operator.
- [Security & Hardened Architecture](security.md) — DHI Postgres runtime specifics (UID 70, versioned `PGDATA`, read-only rootfs) and Kubernetes PSS `restricted` compliance.
- [Testing & Validation](testing.md) — Validation workflow across local Compose, Helm linting/rendering, and live Kubernetes clusters.
