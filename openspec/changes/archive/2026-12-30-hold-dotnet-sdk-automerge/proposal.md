## Why

Renovate merged an update of the .NET SDK version in a repository's `global.json` (10.0.302 to 10.0.405). The machine that builds the repository locally had SDK 10.0.400, so `dotnet` and the commit hooks stopped working there until an administrator installed the new SDK. CI did not notice, because it installs whatever SDK `global.json` names.

## What Changes

- The automerge preset no longer merges updates of the SDK version in `global.json`. Renovate still opens the pull request.
- That update gets its own pull request (".NET SDK in global.json"), apart from the ".NET monorepo" group, so the other .NET packages still merge automatically.

## Impact

- `automerge.json`: one more package rule.
- Repositories with a `global.json` that names an SDK version: a person or agent merges the SDK pull request after the SDK is installed where the repository is built.
