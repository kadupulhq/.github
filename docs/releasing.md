# Releasing

A release in this organisation is a semantic-version tag. Pushing the tag runs
the shared workflow in
[`.github/workflows/release.yml`](../.github/workflows/release.yml), which
creates the GitHub release and, where a repository asks for them, an offline
tarball and a container image. Nothing tags or publishes on its own: a
maintainer decides when a release happens.

This page covers what every repository shares. A repository with more to say
keeps its own rules next to its code. Kadupul's are in
[VERSIONING.md](https://github.com/kadupulhq/kadupul/blob/main/VERSIONING.md)
and its [release guide](https://github.com/kadupulhq/kadupul/blob/main/.github/RELEASING.md).

## Opting in

A repository calls the shared workflow from its own `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    tags: ['v*']

permissions:
  contents: read

jobs:
  release:
    uses: kadupulhq/.github/.github/workflows/release.yml@<commit>
    permissions:
      contents: write
```

Pin the workflow to a full commit, not a branch. A called workflow can only
narrow the caller's token, so the caller grants every scope the jobs it turns on
need:

| Input | Default | Effect | Extra permissions |
|---|---|---|---|
| `changelog` | `CHANGELOG.md` | File the release notes are read from. | |
| `generate-notes` | `false` | Use GitHub's generated notes instead of the changelog. They follow the repository's own `.github/release.yml`. | |
| `draft` | `false` | Create the release as a draft for a maintainer to publish. | |
| `tarball` | `false` | Build a reproducible archive with runtime dependencies vendored in, attest it and attach it with its SHA-256. | `id-token: write`, `attestations: write` |
| `image` | `false` | Build `linux/amd64` and `linux/arm64` images, push them to `ghcr.io/<owner>/<repository>`, attest and sign them. Needs a `Dockerfile`. | `packages: write`, `id-token: write`, `attestations: write` |
| `php-version` | `8.3` | PHP the tarball's dependencies are installed with. | |
| `hosted-runners-only` | `false` | Keep every release job on GitHub-hosted runners. | |
| `buildkit-image`, `sbom-generator` | upstream images | Builder and SBOM generator images, for a repository that mirrors them. | |

## Cutting a release

1. Choose the version under [Semantic Versioning 2.0.0](https://semver.org/).
   A suffix such as `-alpha.1` or `-rc.1` makes it a pre-release.
2. Unless the repository uses generated notes, add a `## [<version>]` section to
   its changelog and merge it. The heading carries the version without the `v`.
3. Check that the default branch is green at the commit you intend to release.
4. Tag that commit and push the tag:

   ```sh
   git switch main && git pull --ff-only
   git tag -s v<version> -m "v<version>"
   git push origin v<version>
   ```

5. Watch the `Release` workflow. If the repository releases as a draft, read the
   draft, then publish it.

The workflow stops before publishing when the tag is not a semantic version,
when the changelog file is missing, or when it has no section for the version.
Fix the cause and push a new tag. Do not move a tag that has been pushed: the
attestations and image digests of a release refer to the tagged commit.

## What a release contains

- A GitHub release named after the tag, marked as a pre-release when the
  version has a suffix.
- With `tarball`: `<repository>-<version>.tar.gz`, its `.sha256`, and a build
  provenance attestation filed against the repository.
- With `image`: tags `<version>`, `<major>.<minor>` and `<major>` on
  `ghcr.io/<owner>/<repository>`. Only a final release moves `latest`. The image
  index carries SLSA provenance and an SPDX SBOM, and the image is attested and
  signed with cosign using the workflow's OIDC identity, so there is no signing
  key to store or rotate.

## Verifying a release

The checksum file only shows that a download is intact. The attestation shows
that the artefact was built by the release workflow from the tagged commit:

```sh
gh attestation verify <repository>-<version>.tar.gz --repo kadupulhq/<repository>
gh attestation verify oci://ghcr.io/kadupulhq/<repository>:<version> --repo kadupulhq/<repository>
```

Add `--signer-workflow kadupulhq/.github/.github/workflows/release.yml` to
require that the shared workflow produced it.

## Changing the shared workflow

A change here reaches a repository only when that repository moves its pin.
Dependabot proposes the move. Review it as a change to the release process, and
for a repository that verifies the signer's commit, such as Kadupul, update that
digest in the same pull request.
