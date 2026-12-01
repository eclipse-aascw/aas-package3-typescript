# Releasing

Releases are published to npm by the publish workflow when a GitHub release is published.

1. Make sure CI passes on `main`.
2. In [CHANGELOG.md](../../CHANGELOG.md), rename the `Unreleased` section to the new version and the release date, and merge that change into `main`.
3. Create a GitHub release targeting `main` with a v-prefixed semantic version tag, for example `v1.2.3` or `v1.2.3-rc.1`. Pushing a tag alone does not publish.
4. The workflow derives the package version from the tag, publishes to npm through trusted publishing with provenance, using the `latest` dist-tag for releases and the pre-release identifier (for example `rc`) for pre-releases.
5. Afterwards, the workflow commits the updated `package.json` and `package-lock.json` back to `main`.
