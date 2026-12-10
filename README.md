# m0ii0m/.github

Shared files for the repositories of [m0ii0m](https://github.com/m0ii0m).

## Default community health files

`pull_request_template.md` and `SECURITY.md` apply to every repository of this account
that does not have its own.

## Reusable workflows

| Workflow | What it does |
|---|---|
| `.github/workflows/pr-title.yml` | Fails unless the pull request title follows [Conventional Commits](https://www.conventionalcommits.org/). |
| `.github/workflows/docker-image.yml` | Builds a `linux/amd64` image. With `push: true` (main only), pushes `latest` and the full commit SHA to Docker Hub from the caller's `production` environment. |

Call them from a repository's `.github/workflows/ci.yml`, pinned by full commit SHA with the
version in a comment, so that Dependabot can propose updates:

```yaml
jobs:
  pr-title:
    if: github.event_name == 'pull_request'
    uses: m0ii0m/.github/.github/workflows/pr-title.yml@<sha> # v1.0.0
    permissions: {}

  image:
    uses: m0ii0m/.github/.github/workflows/docker-image.yml@<sha> # v1.0.0
    permissions:
      contents: read
    with:
      image: m0ii0m69/<app>
      context: .
      push: ${{ github.event_name != 'pull_request' && github.ref == 'refs/heads/main' }}
    secrets: inherit
```

`docker-image.yml` inputs: `image` (required), `context` (default `.`), `dockerfile`
(default `<context>/Dockerfile`), `build-args` (one `KEY=value` per line, never secrets),
`push` (default `false`).

## Versions

Every change to a reusable workflow ends with a `vX.Y.Z` tag: major when callers must change
their inputs, minor for a new option, patch otherwise.
