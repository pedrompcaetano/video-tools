# AGENTS.md

This repo defines a single Alpine-based Toolbox container image for video tools (`Containerfile` + `extra-packages`). There is no application code, test suite, lint, or local build config.

## Build and verify

- Build locally: `podman build -t video-tools .` (CI uses `redhat-actions/buildah-build` against `./Containerfile`).
- There is no automated test command; a successful container build is the main verification.
- CI (`ci.yml`) builds on push/PR to `main` and weekly, generates a CycloneDX SBOM, and runs a Grype scan (non-blocking).

## Key files and constraints

- `extra-packages`: one package per line, consumed as `cat /extra-packages | xargs apk add`. Keep it whitespace-separated package names only — no comments or non-package tokens that `xargs` would pass to `apk add`. Packages are installed in a single layer, and `/extra-packages` is removed afterward.
- `Containerfile`: base image is pinned by tag (`FROM alpine:3.25`) and not digest; keep the `LABEL com.github.containers.toolbox="true"` metadata and the final `RUN rm -fr /media` line, which Toolbox requires to clear `/media`.
- Image is published to `ghcr.io/<github-owner>/video-tools` on pushes to `main` (`build-and-push.yml`).
- `podman-publish.yml` also runs on every push but only builds `my-new-image` with Buildah; it does not push. Don't mistake it for the release workflow.
- Dependency updates are configured in both `renovate.json` and `.github/dependabot.yml` (Dependabot covers `github-actions` and Docker base images). Update workflows/actions and the base image via these tools rather than ad hoc.
