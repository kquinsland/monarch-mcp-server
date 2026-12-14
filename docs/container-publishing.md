# Container publishing

The publishing workflow builds the root Dockerfile.
See the [deployment README](../README.md#containerized-deployment) for image
configuration and authentication.

## Publish a release

Before enabling [Release Please](https://github.com/googleapis/release-please-action),
add an Actions secret named `RELEASE_PLEASE_TOKEN`. Use a fine-grained personal
access token limited to this repository with read and write access to Contents,
Issues and Pull requests. The separate token lets GitHub run CI on release PRs
and start container publishing when Release Please publishes a release.

On pushes to `main`, Release Please uses Conventional Commits to open or update
a release PR. Use `fix:` for patches and `feat:` for features in the commits
that land on `main`. Before 1.0, breaking changes such as `feat!:` bump the minor
version. The first release starts from the manifest's `0.1.0` and considers
commits after the container publishing workflow landed (the bootstrap SHA).

Review the changelog, version in `pyproject.toml`, package `__version__`,
manifest and `uv.lock` before merging. The lockfile selector uses `name.value`
because the pinned TOML updater wraps each string with its source location.
Check that only the local package version changes in the lockfile.

Merge the release PR when ready to publish. Release Please creates a
`vX.Y.Z` tag and a GitHub release. This does not publish to PyPI.
You can also publish a GitHub release manually.

## Container images

`.github/workflows/ci_build-push-container.yaml` builds a multi-platform image
for Linux AMD64 and ARM64 and pushes it to `ghcr.io/<owner>/<repository>` for
the repository running the workflow.
It uses the built-in `GITHUB_TOKEN` with `packages: write`; no separate registry
secret is required.

Images receive the release tag (for example, `v1.2.3`) and `sha-<short-commit>`.
Stable releases also update `latest`; prereleases do not. Draft releases do not
trigger a build until published.

For both releases and manual builds, the selected commit must be in the default
branch's history. A branch or tag pointing to an unmerged commit fails the
publishing check.

## Update build inputs

Keep the uv base image tag aligned with CI and update its multi-platform
index digest together with the tag. Check that the index includes both
Linux AMD64 and ARM64. Use the index digest for binfmt and BuildKit as well.
For Buildx, update the version and SHA-256 of the Linux AMD64 release binary
together. The plugin runs on the runner even when building the ARM64 image.

The builder installs the tools in `[build-system].requires` from a separate
hash-checked lockfile before building the project wheel offline. To refresh
these tools, check the package names against `pyproject.toml` and run

```bash
printf 'setuptools\nwheel\n' | uv pip compile - --python-version 3.12 \
  --generate-hashes --only-binary :all: --no-header -o requirements-build.txt --upgrade
```

Review the changed versions and hashes, then rebuild the image. Runtime
dependencies must have wheels for both target platforms.

## Build manually

Open **Actions → Build and Push Container → Run workflow** and select a branch.
To build a tag with the GitHub CLI:

```bash
gh workflow run ci_build-push-container.yaml --ref v1.2.3
```

The workflow must exist on the default branch for manual dispatch. The selected
ref must contain the Dockerfile and workflow. Manual runs publish the selected
branch/tag and commit tags without updating `latest`.

## Verify and pull a release

Use Docker with Buildx and an authenticated GitHub CLI. For a package that
requires authentication, sign in to GHCR with `docker login ghcr.io` first.
Replace the example release tag with the version you want. When using a fork's
image, set `repo` to the repository that published it.

```bash
repo=robcerda/monarch-mcp-server
image="ghcr.io/$repo"
tag=v1.2.3

digest=$(docker buildx imagetools inspect "$image:$tag" --format '{{.Manifest.Digest}}') &&
  gh attestation verify "oci://$image@$digest" \
    --repo "$repo" \
    --signer-workflow "$repo/.github/workflows/ci_build-push-container.yaml" &&
  docker pull "$image@$digest"
```

The workflow attests the image index digest. Docker uses that same index to
select the image for your platform.
