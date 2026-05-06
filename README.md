# PocketBase Helm Deployment

This project packages a PocketBase Docker image and a minimal Helm chart for running multiple isolated PocketBase instances on Kubernetes.

The intended model is:

```text
one PocketBase instance = one Helm release = one pod = one PVC = one ingress host
```

This keeps each instance easy to add, remove, inspect, back up, and restore.

## Build The Image

Build and publish the Docker image from this repository:

```bash
docker build -t your-registry.example.com/pocketbase:0.37.5 .
docker push your-registry.example.com/pocketbase:0.37.5
```

For a multi-architecture image:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t your-registry.example.com/pocketbase:0.37.5 \
  --push .
```

Update `instances/example.yaml` with your image repository.

## GHCR Publishing

This repository includes GitHub Actions workflows for publishing both artifacts to GitHub Container Registry:

- Docker image: `ghcr.io/<owner>/<repo>:<tag>`
- Helm chart: `oci://ghcr.io/<owner>/pocketbase-instance:<tag>`

The workflows use the built-in `GITHUB_TOKEN`, so no extra GitHub Actions secret is required for publishing from this repository. Make sure GitHub Actions has package write permission:

```text
GitHub repository -> Settings -> Actions -> General -> Workflow permissions -> Read and write permissions
```

The image workflow publishes multi-architecture images for `linux/amd64` and `linux/arm64`.

### Workflow Tags

The workflows use the same tag style as the reference PocketBase repository:

```text
main branch      -> 0.0.0-main
staging branch   -> 0.0.0-staging
develop branch   -> 0.0.0-develop
git tag v1.2.3   -> 1.2.3
pull request     -> builds only, no publish
```

### Local GHCR Environment Variables

Use these variables when building, pushing, or installing manually from your machine:

```bash
export GHCR_OWNER="<github-owner-or-org>"
export GHCR_REPO="<github-repo-name>"
export GHCR_IMAGE="ghcr.io/${GHCR_OWNER}/${GHCR_REPO}"
export GHCR_CHART="oci://ghcr.io/${GHCR_OWNER}/pocketbase-instance"
export VERSION="0.0.0-main"
export GITHUB_TOKEN="<github-token-with-packages-access>"
```

For local publishing, `GITHUB_TOKEN` must have package permissions:

```text
read:packages
write:packages
```

For private packages, the token used by Kubernetes image pulls needs `read:packages`.

### Local Docker Publish

```bash
echo "${GITHUB_TOKEN}" | docker login ghcr.io -u "${GHCR_OWNER}" --password-stdin

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t "${GHCR_IMAGE}:${VERSION}" \
  --push .
```

### Local Helm Chart Publish

```bash
echo "${GITHUB_TOKEN}" | helm registry login ghcr.io -u "${GHCR_OWNER}" --password-stdin

helm lint .
helm package . --version "${VERSION}" --app-version "${VERSION}"
helm push "pocketbase-instance-${VERSION}.tgz" "oci://ghcr.io/${GHCR_OWNER}"
```

Install a published chart:

```bash
helm install pb-client-a "${GHCR_CHART}" \
  --version "${VERSION}" \
  -f instances/client-a.yaml
```

## GitHub Actions K8s Deploy

The deploy workflow is [.github/workflows/deploy-k8s.yaml](.github/workflows/deploy-k8s.yaml). It installs the Helm chart from GHCR and points it at the Docker image from GHCR.

Use GitHub Environments to keep each target private:

```text
GitHub repository -> Settings -> Environments -> production
```

The workflow is manual by design. Run it from:

```text
GitHub repository -> Actions -> Deploy PocketBase instance -> Run workflow
```

### Deploy Environment Variables

Set these as GitHub Environment variables, not repository-wide values, so each target stays scoped to its own environment:

```text
RELEASE_NAME=pb-client-a
K8S_NAMESPACE=pocketbase
CHART_VERSION=0.0.0-main
IMAGE_TAG=0.0.0-main
INGRESS_CLASS=traefik
STORAGE_SIZE=1Gi
STORAGE_CLASS=
HELM_TIMEOUT=5m
```

Optional overrides:

```text
IMAGE_REPOSITORY=ghcr.io/<owner>/<repo>
CHART_REF=oci://ghcr.io/<owner>/pocketbase-instance
```

If omitted, the workflow defaults to:

```text
IMAGE_REPOSITORY=ghcr.io/<current-owner>/<current-repo>
CHART_REF=oci://ghcr.io/<current-owner>/pocketbase-instance
```

### Deploy Secrets

Set these as GitHub Environment secrets:

```text
PB_HOST=client-a.example.com
KUBECONFIG_B64=<base64 encoded kubeconfig>
GHCR_READ_TOKEN=<optional token for private image pulls>
GHCR_USERNAME=<optional username for GHCR_READ_TOKEN>
```

`PB_HOST`, and `KUBECONFIG_B64` are required. Create `KUBECONFIG_B64` locally with:

```bash
base64 -i /path/to/kubeconfig | pbcopy
```

`GHCR_READ_TOKEN` is only needed when the Kubernetes cluster must pull a private GHCR image. It needs:

```text
read:packages
```

The workflow uses the built-in `GITHUB_TOKEN` to pull the Helm chart from this repository's GHCR package.

### Privacy Controls

The deploy workflow avoids leaking target details by:

- reading hostnames, namespace, release name, kubeconfig, and registry tokens from GitHub Environment variables/secrets
- masking those values before deployment commands run
- writing kubeconfig and Helm values only to `$RUNNER_TEMP`
- deleting temporary files at the end of the job
- not printing rendered Helm values or Kubernetes manifests
- using `helm upgrade --install --atomic` so failed deploys roll back

Do not put real hostnames, kubeconfig contents, or registry tokens in `instances/*.yaml`.

## Instance Environment Variables

These are not loaded automatically by Helm. They are a practical checklist for each PocketBase instance values file.

```bash
export PB_RELEASE_NAME="pb-client-a"
export PB_NAMESPACE="default"
export PB_HOST="client-a.example.com"
export PB_IMAGE_REPOSITORY="ghcr.io/<owner>/<repo>"
export PB_IMAGE_TAG="0.0.0-main"
export PB_INGRESS_CLASS="nginx"
export PB_STORAGE_CLASS=""
export PB_STORAGE_SIZE="1Gi"
```

Map them into `instances/client-a.yaml` like this:

```yaml
image:
  repository: ghcr.io/<owner>/<repo>
  tag: "0.0.0-main"

ingress:
  enabled: true
  className: traefik
  hosts:
    - host: client-a.example.com
      paths:
        - path: /
          pathType: Prefix

persistence:
  size: 1Gi
  storageClass: ""
```

Install with:

```bash
helm install "${PB_RELEASE_NAME}" . \
  --namespace "${PB_NAMESPACE}" \
  --create-namespace \
  -f instances/client-a.yaml
```

If the GHCR Docker image is private, create an image pull secret:

```bash
kubectl create secret docker-registry ghcr-pull \
  --namespace "${PB_NAMESPACE}" \
  --docker-server=ghcr.io \
  --docker-username="${GHCR_OWNER}" \
  --docker-password="${GITHUB_TOKEN}"
```

Then add this to the instance values file:

```yaml
imagePullSecrets:
  - name: ghcr-pull
```

## Install One Instance

Create a values file per instance:

```bash
cp instances/example.yaml instances/client-a.yaml
```

Edit the host and storage settings, then install:

```bash
helm install pb-client-a . -f instances/client-a.yaml
```

Install another independent instance with another release name and values file:

```bash
helm install pb-client-b . -f instances/client-b.yaml
```

## Remove One Instance

```bash
helm uninstall pb-client-a
```

By default, the chart annotates the generated PVC with `helm.sh/resource-policy: keep`, so uninstalling a release does not delete the PocketBase data volume. Delete the PVC manually only when you intentionally want to remove the data.

## Upgrade One Instance

```bash
helm upgrade pb-client-a . -f instances/client-a.yaml
```

## Validate The Chart

```bash
helm lint .
helm template pb-example . -f instances/example.yaml
```

## Notes

- Keep `replicaCount: 1`. PocketBase uses SQLite and one active process should own one `pb_data` directory.
- Prefer a subdomain per instance, such as `client-a.example.com`, rather than path routing.
- The data directory is mounted at `/pb/pb_data`, matching the Docker image layout.
