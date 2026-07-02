# Installer Contribution Routing

During the v1.9 development cycle, the installer code was merged from [harvester/harvester-installer](https://github.com/harvester/harvester-installer) into the main [harvester/harvester](https://github.com/harvester/harvester) repo. Starting from v1.9, you can build the installer and ISO directly from the main repo.

Branches before v1.9 still follow the old contribution rules.

## New Features and Bug Fixes

Open PRs against `master` in `harvester/harvester`, then backport:

- To `v1.9+` branches in `harvester/harvester`
- To `v1.8`, `v1.7`, … branches in `harvester/harvester-installer`

If a fix is only needed by `v1.7` and `v1.8` branches, open PRs in `harvester/harvester-installer`.

## OS Bumps

| Target branch | Repo |
|---|---|
| `v1.9+` | `harvester/harvester` |
| `v1.8`, `v1.7`, … | `harvester/harvester-installer` |

## Existing PRs in harvester-installer

**master branch** — The master branch in `harvester/harvester-installer` is now locked. Reopen any pending PRs in `harvester/harvester`.

**Branches before v1.9** — No change. Reviews can continue in `harvester/harvester-installer`.
