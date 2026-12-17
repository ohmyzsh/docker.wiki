This repository manages the [Oh My Zsh](https://github.com/ohmyzsh) Docker images, published to both [Docker Hub](https://hub.docker.com/u/ohmyzsh) and [GitHub Container Registry (GHCR)](https://github.com/ohmyzsh/docker/packages).

Both images support Linux on `amd64` and `arm64`.

| Image             | Description                                        | Docker Hub                                             | GHCR                                                             |
| ----------------- | -------------------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------- |
| `ohmyzsh/zsh`     | Zsh compiled from source on Debian                 | [Docker Hub](https://hub.docker.com/r/ohmyzsh/zsh)     | [GHCR](https://github.com/ohmyzsh/docker/pkgs/container/zsh)     |
| `ohmyzsh/ohmyzsh` | Oh My Zsh installed on the corresponding Zsh image | [Docker Hub](https://hub.docker.com/r/ohmyzsh/ohmyzsh) | [GHCR](https://github.com/ohmyzsh/docker/pkgs/container/ohmyzsh) |

## Structure

Each image has its own top-level directory, named after the image.

```text
.
├── .github
│   ├── scripts
│   └── workflows
├── docs
│   └── ci-workflow.md
├── ohmyzsh
│   ├── .dockerignore
│   ├── Dockerfile
│   └── README.md
├── zsh
│   ├── patches
│   ├── .dockerignore
│   ├── Dockerfile
│   └── README.md
└── docker-bake.hcl
```

Each image directory contains the following files:

- `Dockerfile` defines how the image is built.
- `.dockerignore` excludes unnecessary files from the build context.
- `README.md` contains the description published to Docker Hub.

Build targets are defined centrally in [`docker-bake.hcl`](https://github.com/ohmyzsh/docker/blob/main/docker-bake.hcl) using Docker Buildx Bake.

## Image tags

The repository currently builds 38 Zsh versions, ranging from `master` down to `4.3.10`, along with their corresponding Oh My Zsh images.

| Image             | Tag                | Description                    |
| ----------------- | ------------------ | ------------------------------ |
| `ohmyzsh/zsh`     | `latest`           | Stable Zsh release             |
| `ohmyzsh/zsh`     | `master`           | Development version            |
| `ohmyzsh/zsh`     | `5.9.2`            | Specific Zsh release           |
| `ohmyzsh/ohmyzsh` | `latest`, `master` | Oh My Zsh master on stable Zsh |
| `ohmyzsh/ohmyzsh` | `master-zsh5.9.2`  | Oh My Zsh master on Zsh 5.9.2  |
| `ohmyzsh/ohmyzsh` | `master-zshmaster` | Both development branches      |

Oh My Zsh tags follow the `<omz-version>-zsh<zsh-version>` format.

> [!IMPORTANT]
> Legacy Docker Hub tags with the Zsh version first are frozen and no longer receive updates.

## Building locally

Run the following commands from the repository root:

```sh
# Build Zsh
docker buildx bake zsh

# Build a specific Zsh version
ZSH_VERSION=5.9.2 docker buildx bake zsh

# Build Oh My Zsh
docker buildx bake ohmyzsh

# Build Oh My Zsh using the local Zsh target
ZSH_VERSION=5.9.2 \
ZSH_BASE_IMAGE=ohmyzsh/zsh:5.9.2 \
LINK_ZSH=true \
docker buildx bake ohmyzsh
```

Use `docker buildx bake --print <target>` to inspect the resolved build configuration.

## Build system

The build system consists of two GitHub Actions workflows:

- [`main.yml`](https://github.com/ohmyzsh/docker/blob/main/.github/workflows/main.yml) manages triggers, version matrices and Docker Hub README updates.
- [`build-image.yml`](https://github.com/ohmyzsh/docker/blob/main/.github/workflows/build-image.yml) builds, signs and replicates each image pair using Docker's [GitHub Builder](https://github.com/docker/github-builder).

| Event                  | Images built                                | Published |
| ---------------------- | ------------------------------------------- | --------- |
| Pull request           | `master`, `5.9.2` and `4.3.11` pairs        | No        |
| Push to `main`         | All 38 pairs                                | Yes       |
| Manual dispatch        | All pairs and historical Oh My Zsh releases | Yes       |
| `omz-release` dispatch | Released Oh My Zsh version on stable Zsh    | Yes       |

Dependabot checks for Debian base image updates weekly. Merging an update triggers a full rebuild.

> [!WARNING]
> Manual dispatch publishes production tags, even when selecting a different branch.

### Publication

For each Zsh version, the workflow follows this process:

```mermaid
flowchart TD
    A[Build and sign Zsh on GHCR] --> B[Replicate Zsh to Docker Hub]
    A --> C[Build and sign Oh My Zsh on GHCR]
    C --> D[Replicate Oh My Zsh to Docker Hub]
```

Oh My Zsh is built using the exact digest of the corresponding Zsh image. Both images include signatures, SBOMs and SLSA provenance.

The [`replicate-image.sh`](https://github.com/ohmyzsh/docker/blob/main/.github/scripts/replicate-image.sh) script copies each image to Docker Hub, preserving its digest and associated attestations across both registries.

Publication runs are queued to prevent concurrent tag updates.

### Docker Hub README updates

After successful publication, [`update-image-readme.js`](https://github.com/ohmyzsh/docker/blob/main/.github/scripts/update-image-readme.js) discovers directories containing a `Dockerfile` and publishes their corresponding `README.md` to Docker Hub.

Docker Hub replication and README updates use the `DOCKERHUB_USER` and `DOCKERHUB_TOKEN` secrets. GHCR publication uses the built-in `GITHUB_TOKEN`.

## Further documentation

See the [CI workflow guide](https://github.com/ohmyzsh/docker/blob/main/docs/ci-workflow.md) for implementation details, credential requirements, signature verification, isolated publication testing and failure recovery.