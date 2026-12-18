# GitOps with Flux CD and External Secrets

This chart is designed to be reconciled via **Flux CD** from its published OCI artifact on GHCR, with database credentials injected by **External Secrets Operator (ESO)** so no secrets are committed to Git.

---

## 1. Syncing Credentials with External Secrets Operator (ESO)

Create an `ExternalSecret` that materializes a Kubernetes `Secret` containing `POSTGRES_PASSWORD` (the default `auth.secretKeys.passwordKey`):

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: lab-postgres-credentials
  namespace: database
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: cluster-secret-store
    kind: ClusterSecretStore
  target:
    name: lab-postgres-credentials
  data:
    - secretKey: POSTGRES_PASSWORD
      remoteRef:
        key: lab-postgres/credentials
        property: password
```

---

## 2. Reconciling the OCI Chart with Flux CD

Define an `OCIRepository` pointing to the GHCR chart and a `HelmRelease` referencing the ESO-managed secret:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: lab-postgres
  namespace: flux-system
spec:
  interval: 15m
  url: oci://ghcr.io/joeckr/charts/lab-postgres
  ref:
    semver: ">=0.1.0"
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: lab-postgres
  namespace: database
spec:
  interval: 15m
  chartRef:
    kind: OCIRepository
    name: lab-postgres
    namespace: flux-system
  values:
    image:
      tag: "17-debian13"
    auth:
      database: appdb
      username: appuser
      existingSecret: lab-postgres-credentials
    persistence:
      size: 20Gi
    networkPolicy:
      enabled: true
```
