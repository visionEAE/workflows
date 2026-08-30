# workflows

Reusable GitHub Actions workflows for the Student 360° repositories. Every service repo carries
only two thin callers (`ci.yml`, `deploy.yml`); the logic lives here, once.

| Workflow | What it does |
|---|---|
| `java-ci.yml` | Checks out the service **and `student360-common`** (SNAPSHOT resolved by installing it locally, exactly like `make build-common`), then `mvn verify`. |
| `java-deploy.yml` | Content-hash gated image build + **digest**-based Cloud Run rollout + readiness smoke. |
| `frontend-ci.yml` | `npm ci` → lint → type-checked build → tests. |
| `frontend-deploy.yml` | Fetches the gateway URL, folds it into the content hash, builds the nginx image with `VITE_GATEWAY_URL` baked in, rolls by digest. |

## The two ideas behind the deploy workflows

**Content hash as the build gate.** The image tag is derived from what actually goes into the
image — sources, pom/lockfile, Dockerfile, plus the exact commit of `student360-common` (or the
gateway URL, for the SPA). If that tag already exists in Artifact Registry, the build is skipped
and the existing image is re-deployed. The tag identifies *inputs*; it is never the rollout unit.

**Digest as the rollout unit.** A tag can be moved; a digest cannot. Every rollout is
`gcloud run services update --image=…@sha256:…`, so a revision always names exactly the bytes it
runs and a rollback is one command with a digest read off a previous run's summary.
`provenance: false` on the build is load-bearing: without it buildx pushes an OCI index and the
captured digest would not be the one Cloud Run records.

## Keyless

No service-account key exists anywhere. Deploy jobs trade GitHub's OIDC token for short-lived
Google credentials through Workload Identity Federation (`google-github-actions/auth@v2`). The
pool, provider and deployer account are declared in `terraform-backend`; the per-service
permissions in `terraform-core`. Everything the workflows consume is an Actions **variable**
(`GCP_PROJECT_ID`, `GCP_REGION`, `GCP_WIF_PROVIDER`, `GCP_DEPLOYER_SA`, `GCP_ARTIFACT_REPO`)
written by `terraform-backend/scripts/github-setup.sh` — none of the values is a credential.

## Caller shape

```yaml
# ci.yml
name: ci
on:
  pull_request:
  workflow_dispatch:
jobs:
  ci:
    uses: visionEAE/workflows/.github/workflows/java-ci.yml@main

# deploy.yml
name: deploy
on:
  push:
    branches: [main]
    paths-ignore: ["**.md", "docs/**", ".gitignore"]
  workflow_dispatch:
    inputs:
      reason:
        description: Reason for the manual deployment (optional)
        required: false
        default: Manual trigger from GitHub UI
concurrency:
  group: deploy-<repo>          # concurrency is not inherited — it lives in the caller
  cancel-in-progress: false     # a cancelled run can leave an image pushed with no revision rolled
permissions:
  contents: read
  id-token: write
jobs:
  ci:
    uses: visionEAE/workflows/.github/workflows/java-ci.yml@main
  deploy:
    needs: ci
    if: vars.GCP_WIF_PROVIDER != ''   # neutral no-op until the infra exists and github-setup.sh ran
    uses: visionEAE/workflows/.github/workflows/java-deploy.yml@main
    with:
      service: s360-core
```
