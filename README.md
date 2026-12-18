# renovate-config

Self-hosted [Renovate](https://docs.renovatebot.com) for the repositories of
pgschk and the ElectricDynamite org, and the rules they share. This repo is
public so that repos of every account can extend its presets.

| File | What |
|---|---|
| `.github/workflows/renovate.yml` | Runs Renovate as the GitHub App, one job per account: twice daily (04:17 and 16:17 UTC), hourly on Thursday night, or by hand (Actions → renovate → Run workflow) |
| `config.js` | Global config: autodiscovers the App's repos, opens onboarding PRs, commits through the App |
| `default.json` | Shared rules: 3-day release age, PR limits, digest pinning, patch releases automerge through PRs at any time, everything else in the review window, PRs assigned to pgschk |
| `review.json` | The review window: PRs from Thursday 12:00 to Friday 07:59 Berlin time, ready on Friday morning |
| `fast.json` | For software repos: updates at any time, base image digests without release age |
| `renovate.json` | This repo's own config (keeps the Actions and the Renovate version current) |
| `.github/workflows/validate.yml` | Checks the configs with `renovate-config-validator` |

A repository uses the shared rules with:

```json
{ "extends": ["github>pgschk/renovate-config"] }
```

Patch releases merge themselves, at any time; everything else gets its PR in
the review window, ready on Friday morning. Renovate merges the PR itself
once every check on it has passed, so the repo's PR CI is the gate: a repo
without CI on pull requests merges untested.

Renovate can't tell a rule's schedule from its automerge setting, so a
repo's `renovate.json` sets both. A rule that lets more merge itself adds
`"schedule": ["at any time"]`; a rule that turns automerge off adds the
review window:

```json
{
  "matchPackageNames": ["…"],
  "automerge": false,
  "extends": ["github>pgschk/renovate-config:review"]
}
```

A software repo that should get updates, security fixes especially, without
waiting for Friday adds the `fast` preset after the shared rules:

```json
{ "extends": ["github>pgschk/renovate-config", "github>pgschk/renovate-config:fast"] }
```

It runs in the twice-daily runs.

Security updates from vulnerability alerts ignore the schedule and the
release age in every repo. They need Dependabot alerts turned on in the repo
and the App's "Dependabot alerts: read" permission.

## Setup

- GitHub App, installable on any account, installed on this repo and every
  repo Renovate should handle, in pgschk and in ElectricDynamite, with
  repository permissions:
  - Contents, Pull requests, Issues, Workflows and Commit statuses: read
    and write. Renovate sets its own statuses (e.g. `renovate/stability-days`)
    on its branches and stops a repo with a 403 without them.
  - Checks: read.
  - Dependabot alerts: read, for security updates from vulnerability alerts.

  After changing the App's permissions, accept them on its installation.
- Variable `RENOVATE_APP_CLIENT_ID`: the App's client ID.
- Secret `RENOVATE_APP_PRIVATE_KEY`: a private key of the App.
- Secret `RENOVATE_GHCR_TOKEN`: a classic personal access token with only
  `read:packages`, for the private images on ghcr.io (pgschk's, and the
  org's that pgschk can read). GitHub App tokens can't read GHCR.

Another account gets Renovate by installing the App there and adding the
account to `matrix.owner` in `renovate.yml`.

## Adding a repository

1. Install the App on it. Renovate works on every repo the App is installed
   on; in the next run, one without a `renovate.json` gets a "Configure
   Renovate" PR and nothing else until that PR is merged.
2. Review the onboarding PR: its `renovate.json` extends
   `github>pgschk/renovate-config` (there's no shorter form). Add the `fast`
   preset or the repo's own automerge rules there before merging. Closing the PR without merging leaves the repo alone.
