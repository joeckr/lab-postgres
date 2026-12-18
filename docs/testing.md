# Testing & Validation

---

## 1. Static Checks & Linting

Run all local checks (`helm lint`, `trivy config`, `yamllint`, `actionlint`, `zizmor`, `betterleaks`):

```sh
mise run hk
```

Or run individual chart checks:

```sh
mise run helm-l
mise run helm-t
mise run trivy-config
```

---

## 2. Local Container Validation (`compose.yml`)

```sh
# Defaults POSTGRES_PASSWORD to "changeme"
mise run compose
mise run logs

# Verify readiness
podman exec lab-postgres pg_isready -U postgres -d postgres

# Teardown
mise run down
```

---

## 3. Kubernetes Cluster Validation

Ensure your `kubectl` context targets a cluster with PSS `restricted` enforced on the target namespace, create a test secret, and install the chart:

```sh
kubectl create secret generic lab-postgres-credentials \
  --from-literal=POSTGRES_PASSWORD="changeme" # betterleaks:allow

helm install test deploy/helm/ \
  --set auth.existingSecret=lab-postgres-credentials

# Check pod status and events for PSS compliance
kubectl get pods -l app.kubernetes.io/instance=test
kubectl describe pod -l app.kubernetes.io/instance=test

# Verify readiness inside the pod
kubectl exec test-lab-postgres-0 -- pg_isready -U postgres -d postgres

# Cleanup
mise run helm-u
kubectl delete secret lab-postgres-credentials
```
