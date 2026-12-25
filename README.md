# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for the anlindstrom organisation's repositories. Renovate's onboarding
picks up `default.json` here by itself (`local>anlindstrom/renovate-config`), so a repository's own
`renovate.json` is one line:

```json
{ "extends": ["local>anlindstrom/renovate-config"] }
```

What it does: checks weekly (Monday, Stockholm time), waits 14 days after a release, groups minor and patch
updates into one PR per repository, opens majors one by one, and never automerges. A minor or patch
version of the `node` image comes after 3 days, on any day, where the Dockerfile names a full version
(`node:24.24.0-alpine`; a tag such as `node:24-alpine` gets no such PR).

Security fixes come at once, for direct dependencies from npm, Go and the other registries that
[osv.dev](https://osv.dev) knows: Renovate asks it by itself. GitHub Actions and indirect dependencies are covered
only where the repository has GitHub's Dependabot alerts on (Settings, Advanced Security). Swift packages are not
covered either way: Renovate reads no alerts for them, so their fixes wait like any other update.

The Renovate GitHub app must have access to this repository, or the preset cannot be read.

This repository is a copy of a preset kept elsewhere. Change both together.
