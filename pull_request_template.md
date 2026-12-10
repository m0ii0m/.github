<!--
Title: Conventional Commits, e.g. `feat(backend): cap new saves per day`.
It becomes the squash commit on main. Breaking change: `!` before the colon, explained below.
-->

## What and why



## Checklist

- [ ] README and CLAUDE.md are up to date
- [ ] Breaking change explained above, with `!` in the title

### Deployed apps only

- [ ] Both compose files changed together
- [ ] New environment variable added to `.env.example` and to the server's `.env`
- [ ] New container registered on the server (deploy script, admin agent filter)
- [ ] Merging deploys within 5 minutes: ready for that
