# update-policy Specification

## Purpose

Covers what the shared Renovate presets make Renovate do in a repository that extends them: which updates get pull requests, how long a new release waits, how GitHub Actions are pinned, how major versions arrive, and which updates merge without a person.

## Requirements

### Requirement: Base preset opens pull requests and merges nothing
A repository that extends only `github>mggarofalo/renovate-config` SHALL get pull requests for dependency updates and SHALL NOT have any of them merged by Renovate.

#### Scenario: Repository without tests in CI
- **WHEN** a repository extends only the base preset and a patch update is available
- **THEN** Renovate opens a pull request and leaves it for a person to merge

### Requirement: New releases wait three days
The base preset SHALL hold an update until its release is at least 3 days old. Updates that fix a known vulnerability SHALL NOT wait. Docker images whose registry reports no release date SHALL NOT wait.

#### Scenario: Fresh release
- **WHEN** a package published a new minor version yesterday
- **THEN** Renovate does not open a pull request for it until the version is 3 days old

#### Scenario: Vulnerability fix
- **WHEN** GitHub reports a vulnerability alert whose fix was released today
- **THEN** Renovate opens the pull request without waiting

### Requirement: GitHub Actions are pinned to commit SHAs
The base preset SHALL pin every GitHub Action a workflow uses to a full commit SHA and keep the version in a trailing comment.

#### Scenario: Action referenced by tag
- **WHEN** a workflow uses `actions/checkout@v6`
- **THEN** Renovate proposes replacing the tag with the commit SHA of that release, followed by the version as a comment

### Requirement: Major versions arrive together, weekly, for a person
The base preset SHALL put all major-version updates of a repository in one pull request named "major updates", open or update it only between midnight and 6:00 on Monday (America/New_York), and never merge it.

#### Scenario: Two majors in one week
- **WHEN** two dependencies release major versions on Wednesday
- **THEN** one pull request carrying both appears the following Monday, and Renovate does not merge it

### Requirement: Automerge preset merges small updates after every check passes
A repository that also extends `github>mggarofalo/renovate-config:automerge` SHALL have patch, minor and digest updates squash-merged by Renovate itself, and only after every status check on the pull request has succeeded. The preset SHALL NOT use GitHub's own auto-merge, which waits only for required checks.

#### Scenario: Passing minor update
- **WHEN** a minor update's pull request has every check green
- **THEN** Renovate squash-merges it on a later run

#### Scenario: Failing check that is not required
- **WHEN** a patch update's pull request has a failed check that the branch ruleset does not require
- **THEN** Renovate does not merge it

### Requirement: Presets pass Renovate's validator
Every preset file in the repository SHALL pass `renovate-config-validator --strict --no-global`, and CI SHALL fail a pull request that breaks this.

#### Scenario: Unknown option
- **WHEN** a pull request adds an option Renovate does not know to `default.json`
- **THEN** the `Validate presets` check fails

### Requirement: The .NET SDK version in global.json is never merged automatically
The automerge preset SHALL NOT merge an update of the SDK version in a repository's `global.json`, whatever its update type. Renovate SHALL open that update as its own pull request, separate from other .NET packages, and leave it for a person to merge.

#### Scenario: SDK patch released with other .NET packages
- **WHEN** a new .NET SDK patch and new patch versions of other .NET packages are available in a repository that extends the automerge preset
- **THEN** Renovate opens one pull request for the SDK version in `global.json` and does not merge it, and merges the other packages' pull request once every check has passed
