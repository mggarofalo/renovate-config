## ADDED Requirements

### Requirement: The .NET SDK version in global.json is never merged automatically
The automerge preset SHALL NOT merge an update of the SDK version in a repository's `global.json`, whatever its update type. Renovate SHALL open that update as its own pull request, separate from other .NET packages, and leave it for a person to merge.

#### Scenario: SDK patch released with other .NET packages
- **WHEN** a new .NET SDK patch and new patch versions of other .NET packages are available in a repository that extends the automerge preset
- **THEN** Renovate opens one pull request for the SDK version in `global.json` and does not merge it, and merges the other packages' pull request once every check has passed
