## Migrations with golang-migrate

Migrations under `db/migrations` are the single source of truth for the schema and data definitions.

They are applied by the Kubernetes Job in `k8s/base/database/migration-job.yaml`.

### Package migrations in an image

CI builds `ghcr.io/tata-matata/labs-migrations` from `db/Dockerfile`.
The image uses `golang-migrate` as its base and copies `db/migrations` into
`/migrations`. The migration Job runs the `up` command against the CNPG
connection URI.

For application commits, CI publishes images with a full-SHA tag:

```
sha-<full-commit-sha>
```

For example:

```
ghcr.io/tata-matata/labs-backend:sha-b92e4e1...
ghcr.io/tata-matata/labs-frontend:sha-b92e4e1...
ghcr.io/tata-matata/labs-migrations:sha-b92e4e1...
```

Kubernetes resources are shared in `k8s/base`, with environment-specific image
tags in `k8s/overlays/staging` and `k8s/overlays/production`.

After publishing all images for a commit on `main`, the application CI opens
or updates a PR in `labs-gitops` that sets the staging overlay to that commit's
`sha-<full-commit-sha>` image tags. Merge that PR to deploy the tested images
to staging.

After staging is tested, publish a GitHub release such as `v1.2.3` on the
corresponding application commit. The release workflow verifies that the
commit is on `main`, that staging points to its image tag, and that all three
images exist in GHCR. It then opens a PR in `labs-gitops` that points the
production overlay to those same commit-specific image tags and sets
`app.kubernetes.io/version` to the release version. No image is rebuilt or
retagged. Merge the PR to deploy production.

Configure the staging Argo CD application to track `main` at
`k8s/overlays/staging`, and the production application to track `main` at
`k8s/overlays/production`. The GitOps repository's CI renders the feature,
staging and production overlays for each pull request.

We prefer this approach to storing migration files in a ConfigMap, because its size is limited and eventually, with a growing number of migration files it may not fit any more. 

Every deployment uses a commit-specific image containing the exact SQL files
validated and built by CI. The production version label records the
human-readable GitHub release. GHCR tags are mutable references; use image
digests in the overlays if registry-enforced content immutability is required.

Build the local migration image and apply the SQL with:

```
cd local-db
docker compose run --rm --build migrate
```

### IMPORTANT: we are not going to change existing applied sql files
To make changes to the database, we are going to add new migrations, not modify existing ones.
Argo CD deploys the environment-specific overlay after its image tag has been approved and merged.


## Create CNPG Cluster first time

Create the namespace and apply the CNPG Cluster rendered from the intended
overlay, for example through Argo CD. Do not apply the base Cluster directly:
its scheduling values are intentionally invalid until an overlay replaces them.

```
kubectl wait cluster/labs-postgres \
  --namespace labs \
  --for=condition=Ready \
  --timeout=300s
```

## Run migrations job

```
kubectl apply -k k8s/overlays/staging
```

Check

```
kubectl get jobs -n labs labs-db-migrate
kubectl logs -n labs job/labs-db-migrate
```

### The Job:

- Uses the generated labs-postgres-app Secret.
- Runs migrations already packaged in the `labs-migrations` image.
- Is defined as an Argo CD PostSync hook.
- Retries three times.
- Retains successful Jobs for 24 hours.
- Removes the previous hook Job before rerunning.


## Install CNPG

```
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm repo update

helm upgrade --install cnpg \
  cnpg/cloudnative-pg \
  --namespace cnpg-system \
  --create-namespace \
  --wait
```


This deploys:

- The CNPG controller
- Webhook services
- CNPG Custom Resource Definitions
- Cluster-wide RBAC resources

Verify it:

```
kubectl get pods -n cnpg-system
kubectl get crd | grep postgresql.cnpg.io
```

The CNPG pod and webhook must be running before creating a PostgreSQL cluster.

## Set up CNPG in the cluster

Create the namespace and apply the CNPG Cluster rendered from the appropriate
overlay as described above; do not apply the base Cluster directly.

#### Wait for CNPG:


```
kubectl get clusters.postgresql.cnpg.io -n labs
kubectl get pods -n labs
kubectl get pvc -n labs
kubectl get secret labs-postgres-app -n labs
kubectl get service -n labs | grep labs-postgres
```

We should see Services:

```
labs-postgres-rw
labs-postgres-r
labs-postgres-ro
```

#### Inspect the CNPG-generated credentials:

```
kubectl get secret labs-postgres-app -n labs
kubectl get secret labs-postgres-app -n labs \
  -o jsonpath='{.data.uri}' | base64 -d
echo
```


#### Delete old resources

```
kubectl delete deployment labs-postgres -n labs
kubectl delete service labs-postgres -n labs
kubectl delete pvc labs-postgres-data -n labs
kubectl delete pv labs-postgres-pv
kubectl delete configmap labs-postgres-init -n labs
kubectl delete secret labs-app-secrets -n labs
```


## Common checks

### Check the operator logs

```
kubectl logs -n cnpg-system \
  deployment/cnpg-controller-manager \
  --tail=100
```

### Cluster status

```
kubectl get cluster labs-postgres -n labs -o yaml
kubectl describe cluster labs-postgres -n labs
```

### Extract the generated backend DSN

```
kubectl get secret labs-postgres-app -n labs \
  -o jsonpath='{.data.uri}' | base64 -d
echo
```

This URI is the value that `k8s/base/backend.yaml` uses for `DB_URL`.

## CNPG upgrade and removal

```
helm upgrade cnpg cnpg/cloudnative-pg \
  --namespace cnpg-system \
  --wait
```

```
helm list -n cnpg-system
```

Removal:

```
helm uninstall cnpg --namespace cnpg-system
```

