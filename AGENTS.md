# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for the repositories under github.com/mggarofalo. README.md says what each preset does and how a repository uses it.

## Rules

- A merged change here takes effect in every repository that extends the presets, at the Renovate app's next run. Treat a preset edit as a change to all of them.
- Before describing or relying on a Renovate option, read its page at docs.renovatebot.com. Do not work from memory.
- Validate before pushing: `npx --yes --package renovate -- renovate-config-validator --strict --no-global default.json automerge.json`.
- A change to what the presets make Renovate do starts as an OpenSpec change (`openspec/`), and `openspec/specs/update-policy/spec.md` is updated in the same PR. Check with `openspec validate --all --strict`.
- Work is tracked in the Plane project Mini Ops (`MINI`), through the `plane` CLI.

## Git

- `main` only accepts pull requests; both CI checks must pass. Squash-merge.
- Work in a worktree at `.claude/worktrees/<flat-name>`, never in the main checkout.
- Commit messages follow Conventional Commits.
