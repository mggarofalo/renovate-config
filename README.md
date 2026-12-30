# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for my repositories. The hosted Mend Renovate app reads them. The repository is public because Renovate cannot resolve a private preset for a public repository.

## Presets

| Preset | Extend it with | What it does |
|---|---|---|
| Base (`default.json`) | `github>mggarofalo/renovate-config` | Opens pull requests for every update. Holds a new release for 3 days; vulnerability fixes skip the wait. Pins GitHub Actions to commit SHAs. Puts all major versions in one "major updates" pull request, opened early on Monday. Merges nothing. |
| Automerge (`automerge.json`) | `github>mggarofalo/renovate-config:automerge` | Squash-merges patch, minor and digest updates once every status check has passed. Only for repositories whose CI runs the tests on each pull request. The .NET SDK version in `global.json` is the exception: it gets its own pull request and is never merged automatically, because the machine that builds the repository needs that SDK installed first. |

## Use in a repository

Add `renovate.json` at the root. With automerge:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>mggarofalo/renovate-config",
    "github>mggarofalo/renovate-config:automerge"
  ]
}
```

Leave the second line out for a repository whose CI does not run tests: it then gets pull requests and no merges.

The Renovate app must also be installed on the repository (GitHub → Settings → Applications → Renovate → Configure → Repository access).

## Turning it off

- One repository: delete its `renovate.json` or remove it from the app's repository access. To stop only the merging, drop the `:automerge` line.
- One dependency: add a `packageRules` entry with `"enabled": false` to that repository's `renovate.json`.
- Everything: uninstall the Renovate app.

## Why Renovate merges, not GitHub

The automerge preset sets `platformAutomerge` to `false`. GitHub's own auto-merge waits only for the checks a branch ruleset requires, and some repositories require none, so it could merge a pull request with failing tests. Renovate's own merge waits for every check. The cost is delay: the merge happens on a later run of the app, which on the free plan runs every 4 hours.

## Changing a preset

See AGENTS.md. Validate with:

```sh
npx --yes --package renovate -- renovate-config-validator --strict --no-global default.json automerge.json
```
