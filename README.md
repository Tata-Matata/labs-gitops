# Labs GitOps

This repository owns the Kubernetes resources and environment overlays for the
Labs application. Argo CD should track the `main` branch at
`k8s/overlays/staging` and `k8s/overlays/production`.

## Promotion flow

1. The `labs` application repository tests changes and publishes the three
   container images to GHCR with a `sha-<full-commit-sha>` tag.
2. After a successful `main` build, its CI opens or updates a PR here to set
   the staging overlay to those images. Merge the PR to deploy staging.
3. After testing staging, publish a GitHub release in `labs` using a tag such
   as `v1.2.3` on the corresponding application commit.
4. The release workflow verifies that the commit is on `main`, staging points
   to its image tag, and all three images exist in GHCR. It then opens a PR
   here to promote those same images to production and set
   `app.kubernetes.io/version` to the release version.
5. Merge the production PR to deploy the release.

Images are not rebuilt or retagged during release promotion. The full commit
SHA tag identifies the image used in both environments; the production version
label provides a human-readable release name.

GHCR tags are mutable references, even when named after a commit. If strict
content immutability is required, the overlays should pin image digests instead
of tags.

## Validation

The GitOps validation workflow renders the feature, staging and production
overlays and checks their workload scheduling for changes to `k8s/**`.
The application repository needs an Actions secret named `GITOPS_TOKEN` with
read/write contents and pull-request permissions for this repository, so its
workflows can open promotion PRs.

The shared resources are under [k8s/base](k8s/base), and the environment
overlays are under [k8s/overlays](k8s/overlays). Operational notes are in
[k8s/readme](k8s/readme/README.md).

## Scheduling

Each overlay requires nodes labeled `environment` with its corresponding value:
`feature`, `staging`, or `production`. Application pods, the migration Job,
and CNPG instances tolerate the matching `environment=<value>:NoSchedule`
taint. A toleration alone does not select a node; required node affinity does.
The base uses an intentionally invalid `__SET_ENVIRONMENT__` placeholder and
must not be deployed without an overlay. If no eligible node exists, pods stay
pending; existing storage placement can also constrain PostgreSQL scheduling.
