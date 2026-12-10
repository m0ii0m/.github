# CLAUDE.md

Shared GitHub files for the m0ii0m account: default community health files
(`pull_request_template.md`, `SECURITY.md`) and two reusable workflows called by the
other repositories (`pr-title.yml`, `docker-image.yml`). `ci.yml` is this repository's own CI.

- Reusable workflows run on `workflow_call` only. Callers pin them by full SHA with a
  `# vX.Y.Z` comment, so any change here reaches them only through Dependabot pull requests.
- Changing an input name or meaning of `docker-image.yml` is a breaking change: new major tag.
- `docker-image.yml` must never push from a ref other than `refs/heads/main`, and must never
  read secrets in the `build` job, which runs on pull requests, Dependabot's included.
- Every `uses:` is pinned by full SHA followed by `# vX.Y.Z` (checked by CI).
  Allowed actions: `actions/*` and `docker/*`.
- Untrusted values (pull request title, branch names) go through `env:`, never `${{ }}`
  inside a `run:` script.
- Never commit, push, tag or open a pull request without the owner's explicit approval
  for that action: prepare the change and give him the message.
