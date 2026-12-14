# Curvine Helm Charts
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FCurvineIO%2Fcurvine-helm.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2FCurvineIO%2Fcurvine-helm?ref=badge_shield)


Source repository for the Curvine Helm charts.

## Published Helm Repository

Public index:

```bash
helm repo add curvineio https://curvineio.github.io/curvine-doc/helm-charts
helm repo update
```

Published charts:

| Source Directory | Published Chart Name | Purpose |
| --- | --- | --- |
| `curvine-runtime/` | `curvine` | Curvine runtime cluster |
| `curvine-csi/` | `curvine-csi` | Curvine CSI driver |

## Quick Start

Install a minimal runtime cluster:

```bash
helm upgrade --install curvine curvineio/curvine \
  -n curvine \
  --create-namespace
```

Install the CSI driver:

```bash
helm upgrade --install curvine-csi curvineio/curvine-csi \
  -n curvine-system \
  --create-namespace
```

Install the CSI chart only after the Curvine runtime cluster is reachable and you are ready to create a `StorageClass`.

Before you install the runtime chart, make sure one of these is true:

- Your cluster has a default `StorageClass`
- You pass explicit `storageClass` values
- You use a `hostPath`-based example on bare metal

## Documentation

- Runtime chart: [curvine-runtime/README.md](./curvine-runtime/README.md)
- CSI chart: [curvine-csi/README.md](./curvine-csi/README.md)
- Release workflow: [.github/workflows/README.md](./.github/workflows/README.md)

## Repository Layout

```text
curvine-helm/
├── .github/workflows/        # Chart packaging and release workflow
├── curvine-runtime/          # Source for the published `curvine` chart
├── curvine-csi/              # Source for the published `curvine-csi` chart
└── README.md                 # Repository entrypoint
```

## Release Architecture

- This repository stores chart source code only.
- Chart packages are published to GitHub Releases.
- The public Helm index is served from `curvine-doc`.
- End users should install from `https://curvineio.github.io/curvine-doc/helm-charts`.

## Versioning Model

Curvine uses separate repositories for application code, container images, and Helm charts. The
version fields below keep those artifacts aligned without requiring manual image tag edits on
every release.

### Version Fields

| Field | Versioned Release Example | Main Branch Dev Example | Where It Lives | Meaning |
| --- | --- | --- | --- | --- |
| Curvine git tag | `v0.3.0` | — | `CurvineIO/curvine` | Application release tag |
| Container image tag | `v0.3.0` | `latest` | `ghcr.io/curvineio/curvine`, `ghcr.io/curvineio/curvine-csi` | Image pulled by workloads |
| Helm git tag | `v0.3.0` | — | `CurvineIO/curvine-helm` | Chart release tag in this repository |
| `Chart.version` | `0.3.0` | `0.0.0-dev` | `Chart.yaml` | Helm chart package version |
| `Chart.appVersion` | `0.3.0` | `latest` | `Chart.yaml` | Application version deployed by the chart |
| `values.image.tag` | `""` | `""` | `values.yaml` | Optional image tag override |

`Chart.version` identifies the chart package. `Chart.appVersion` identifies the application
binaries/images the chart deploys. They match on versioned releases, but diverge on `main`
branch test packages.

### How They Relate

Versioned release:

```mermaid
flowchart LR
  A["curvine tag<br/>v0.3.0"] --> B["container image<br/>v0.3.0"]
  C["curvine-helm tag<br/>v0.3.0"] --> D["Chart.version<br/>0.3.0"]
  C --> E["Chart.appVersion<br/>0.3.0"]
  E --> F["default image tag<br/>v0.3.0"]
  B -. same version .- F
```

`main` branch test package:

```mermaid
flowchart LR
  M["push to main"] --> CV["Chart.version<br/>0.0.0-dev"]
  M --> AV["Chart.appVersion<br/>latest"]
  AV --> IT["default image tag<br/>latest"]
  IMG["container image<br/>latest"] -. rolling image .- IT
```

Rules:

1. **Curvine release drives images.** Pushing `v0.3.0` in `CurvineIO/curvine` builds and publishes
   `ghcr.io/curvineio/curvine:v0.3.0` and `ghcr.io/curvineio/curvine-csi:v0.3.0`.
2. **Helm release follows automatically.** After Curvine images are published, `CurvineIO/curvine`
   dispatches a `curvine-release` event to this repository. The `on-curvine-release` workflow
   creates the matching `v*` git tag on `main`, which triggers chart packaging.
3. **Helm release drives chart metadata.** The release workflow packages charts with
   `version: 0.3.0` and `appVersion: "0.3.0"` from the git tag.
4. **Image tag defaults from `appVersion`.** `values.yaml` leaves `image.tag` empty. Templates
   resolve it to `latest` when `Chart.AppVersion` is `latest`, otherwise `v{Chart.AppVersion}`
   (for example `0.3.0` becomes `v0.3.0`).
5. **`Chart.version` and `Chart.appVersion` usually match** for versioned releases. For `main`
   branch test packages, `Chart.version` is fixed at `0.0.0-dev` while `appVersion` is `latest`.
6. **Override when needed.** Use `--set image.tag=...` for custom images, hotfixes, or pinned builds.

### Release Mapping

| Trigger in `curvine-helm` | `Chart.version` | `Chart.appVersion` | Default `image.tag` |
| --- | --- | --- | --- |
| Push `v0.3.0` tag | `0.3.0` | `0.3.0` | `v0.3.0` |
| Push to `main` | `0.0.0-dev` | `latest` | `latest` |

`main` branch test packages use rolling `latest` images from the registry. The chart package
version is fixed at `0.0.0-dev` so it does not collide with versioned releases.

### Example: Versioned Release

```bash
# 1. Curvine publishes application binaries and images
#    CurvineIO/curvine tag: v0.3.0
#    images: ghcr.io/curvineio/curvine:v0.3.0
#            ghcr.io/curvineio/curvine-csi:v0.3.0

# 2. Curvine dispatches a helm release for the same tag
#    curvine-helm receives repository_dispatch event: curvine-release
#    on-curvine-release workflow creates tag v0.3.0 on main
#    release workflow packages charts:
#    chart package version: 0.3.0
#    chart appVersion: 0.3.0
#    rendered image: ghcr.io/curvineio/curvine:v0.3.0

# 3. Install from the public Helm repository
helm repo add curvineio https://curvineio.github.io/curvine-doc/helm-charts
helm repo update
helm upgrade --install curvine curvineio/curvine --version 0.3.0 -n curvine --create-namespace
```

### Example: Main Branch Dev Release

```bash
# 1. Merge chart changes to main
#    GitHub Actions packages charts into the `latest` test release:
#    chart package version: 0.0.0-dev
#    chart appVersion: latest
#    rendered image: ghcr.io/curvineio/curvine:latest

# 2. Install the rolling test package from GitHub Releases
wget https://github.com/CurvineIO/curvine-helm/releases/download/latest/curvine-0.0.0-dev.tgz
helm upgrade --install curvine ./curvine-0.0.0-dev.tgz -n curvine --create-namespace
```

Use this flow for chart development and integration testing only. For production, install a
versioned chart that matches a Curvine release tag.

### Example: Override Image Tag

```bash
helm upgrade --install curvine curvineio/curvine \
  --set image.tag=v0.3.0-rc.1 \
  -n curvine --create-namespace
```

For workflow details and the release checklist, see
[.github/workflows/README.md](./.github/workflows/README.md).

## Local Development

Lint and package from source directories:

```bash
helm lint ./curvine-runtime
helm lint ./curvine-csi

mkdir -p dist
helm package ./curvine-runtime --destination dist
helm package ./curvine-csi --destination dist
```

Install locally from source:

```bash
helm upgrade --install curvine ./curvine-runtime -n curvine --create-namespace
helm upgrade --install curvine-csi ./curvine-csi -n curvine-system --create-namespace
```

## Links

- Curvine project: https://github.com/CurvineIO/curvine
- Helm documentation: https://helm.sh/docs/


## License
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FCurvineIO%2Fcurvine-helm.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2FCurvineIO%2Fcurvine-helm?ref=badge_large)