# Deployment Methods

[`deploy/helm/`](../deploy/helm/) is the single source of truth for deploying `dhi.io/postgres` to Kubernetes, paired with a root [`compose.yml`](../compose.yml) for quick local verification.

---

## 1. Kubernetes via Helm (Published OCI Chart)

Once released, install directly from GHCR:

```sh
helm install postgres oci://ghcr.io/joeckr/charts/lab-postgres \
  --version 0.1.0 \
  --namespace database \
  --create-namespace \
  --set auth.existingSecret=postgres-credentials
```

### Registry Pull Secret (`dhi.io`)

If your cluster requires authentication to pull from `dhi.io`, create a `docker-registry` secret and pass it via `imagePullSecrets`:

```sh
kubectl create secret docker-registry dhi-pull-secret \
  --namespace database \
  --docker-server=dhi.io \
  --docker-username="<username>" \
  --docker-password="<token>"
```

```yaml
imagePullSecrets:
  - name: dhi-pull-secret
```

### Local Chart Install

```sh
# Lint and render templates
mise run helm-l
mise run helm-t

# Install to current kubectl context (provide an existingSecret or set secret.create=true + auth.password)
helm install lab-postgres deploy/helm/ \
  --set auth.existingSecret=postgres-credentials
```

---

## 2. Local Container (`compose.yml`)

Use [`compose.yml`](../compose.yml) to test `dhi.io/postgres` locally without a cluster:

```sh
# Start container in detached mode (defaults POSTGRES_PASSWORD to "changeme")
mise run compose

# Follow logs
mise run logs

# Stop and remove container
mise run down
```
