# AGENTS.md

Guidance for AI coding agents working in this repository.

## Overview

Multi-arch (linux/amd64 + linux/arm64) Docker images for Raspberry Pi and similar hosts, published to Docker Hub under `petercb/`. Each top-level directory is one independent image:

- `samba/` — Alpine-based Samba server (`smb.conf`, `samba.sh` entrypoint wrapper run under `tini`)
- `webdav/` — multi-stage build that downloads the `hacdias/webdav` release binary; the final stage is `runtime`

Each image directory contains a `Dockerfile` and a `container-structure-test.yaml`. Both are required by the build/test tooling.

## Commands

- Build and test locally for both platforms: `./local-build-test.sh [image]` (omit `image` to do all). Requires Docker with buildx/QEMU and `container-structure-test`. It sources an optional `<image>/build-env.sh` first.
- Lint (pre-commit): `pre-commit run --all-files` (hadolint, yamllint, whitespace, `circleci config validate`).
- Validate CI config: `circleci config validate .circleci/config.yml`

## Versioning and release conventions

- The version lives in a single `ARG VERSION=...` in each Dockerfile, and [Renovate](renovate.json) keeps it current (regex custom managers, one per image):
  - `samba/`: the Alpine `samba` package version including the revision, e.g. `4.22.6-r0`, looked up with the `apk` datasource against Alpine `latest-stable`. The image is `FROM alpine:3` (always the current Alpine release), so the pinned `samba=${VERSION}` must exist in that release. When Alpine cuts a new release the old pin disappears from `latest-stable` and the next Renovate PR moves it forward; a build in between fails rather than silently shipping a different Samba.
  - `webdav/`: the `hacdias/webdav` GitHub release without the leading `v`, e.g. `4.2.0`.
  - To bump manually, change only `ARG VERSION`.
- CI extracts the version with `grep -m1 '^ARG VERSION=' Dockerfile | cut -d= -f2` and uses it verbatim as the image tag (so Samba tags look like `4.22.6-r0`). Keep that line in the exact form `ARG VERSION=<value>`.
- Dockerfiles use `# hadolint ignore=` comments where lint rules are intentionally skipped; follow that pattern rather than disabling hadolint.

## CI (CircleCI)

- `.circleci/config.yml` is a dynamic-config setup workflow: `path-filtering` maps changed directories to pipeline parameters (`build-samba`, `build-webdav`) so only touched images build.
- `.circleci/continue_config.yml` has two jobs, chosen by branch filters in the workflow:
  - `build` (`main` only, machine executor): the shared `buildx` command does a multi-arch build (`linux/arm64/v8,linux/amd64`) pushing `:$VERSION-<pipeline#>`, runs container-structure-test against the pushed image, then pushes `:$VERSION` and `:latest`. Layer cache lives in a `:cache` tag.
  - `branch-build` (every other branch, e.g. Renovate PRs): nothing is pushed. A matrix runs it once per architecture (`medium` = amd64, `arm.medium` = arm64) on the Docker orb's `docker` executor with `setup_remote_docker`, so each build is native on its own remote engine. The `build-and-test` command uses the orb's `docker/build`, then runs container-structure-test against the local image.
- Adding a new image requires a path-filter mapping in `config.yml`, a parameter plus `when` blocks (in both jobs) in `continue_config.yml`, and a custom manager in `renovate.json`.
- Webdav is built with `--target runtime`.
