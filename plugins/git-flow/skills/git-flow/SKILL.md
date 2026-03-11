---
name: git-flow
description: Git-flow branching model using raw git commands. Manages feature, release, hotfix, and bugfix branches with --no-ff merges, automatic version tagging, conventional commits, and ticket ID branch naming. Use when the user wants to start or finish a git-flow branch, create a release, apply a hotfix, follow git-flow branching strategy, or needs guidance on branch naming and commit conventions. Also handles cases where branches already exist.
---

# Git Flow

Implement the git-flow branching model using raw git commands (no git-flow CLI extension).

## Workflow Decision Tree

1. Determine the operation:
   - **Start new work** → Ask for branch type (feature, bugfix, release, hotfix), then follow the corresponding "Start" workflow
   - **Finish current work** → Detect branch type from current branch prefix, then follow the corresponding "Finish" workflow
   - **Work on existing branch** → Detect branch type, continue working with correct commit conventions
   - **Commit message help** → See commit conventions in [references/commit-conventions.md](references/commit-conventions.md)

## Branch Naming

Ask the user for a **ticket ID** when creating feature or bugfix branches. Ticket ID is optional — the user may not use a ticket system.

| Branch type | With ticket | Without ticket |
|---|---|---|
| `feature/` | `feature/PROJ-123-short-description` | `feature/short-description` |
| `bugfix/` | `bugfix/PROJ-456-fix-description` | `bugfix/fix-description` |
| `release/` | `release/1.2.0` | `release/1.2.0` |
| `hotfix/` | `hotfix/fix-description` | `hotfix/fix-description` |

Rules:
- Lowercase, hyphen-separated
- Keep descriptions to 2-4 words
- Release versions follow semver (`MAJOR.MINOR.PATCH`)

## Feature Workflow

### Start

```bash
git checkout develop
git pull origin develop
git checkout -b feature/<ticket-id>-<description>
```

### Finish

```bash
git checkout develop
git pull origin develop
git merge --no-ff feature/<branch-name>
git push origin develop
git branch -d feature/<branch-name>
git push origin --delete feature/<branch-name>
```

## Release Workflow

### Start

Ask the user for the **version number** (semver).

```bash
git checkout develop
git pull origin develop
git checkout -b release/<version>
```

On the release branch, only allow: version bumps, changelog updates, and minor bug fixes. No new features.

### Finish

```bash
# Merge into main and tag
git checkout main
git pull origin main
git merge --no-ff release/<version>
git tag -a v<version> -m "Release v<version>"
git push origin main --tags

# Back-merge into develop
git checkout develop
git pull origin develop
git merge --no-ff release/<version>
git push origin develop

# Cleanup
git branch -d release/<version>
git push origin --delete release/<version>
```

## Hotfix Workflow

### Start

Hotfixes branch from `main` (production).

```bash
git checkout main
git pull origin main
git checkout -b hotfix/<description>
```

### Finish

Ask the user for the **patch version number** to tag.

```bash
# Merge into main and tag
git checkout main
git pull origin main
git merge --no-ff hotfix/<description>
git tag -a v<version> -m "Hotfix v<version>"
git push origin main --tags

# Back-merge into develop
git checkout develop
git pull origin develop
git merge --no-ff hotfix/<description>
git push origin develop

# Cleanup
git branch -d hotfix/<description>
git push origin --delete hotfix/<description>
```

If a `release/*` branch currently exists, merge the hotfix into the release branch instead of develop.

## Bugfix Workflow

### Start

```bash
git checkout develop
git pull origin develop
git checkout -b bugfix/<ticket-id>-<description>
```

### Finish

```bash
git checkout develop
git pull origin develop
git merge --no-ff bugfix/<branch-name>
git push origin develop
git branch -d bugfix/<branch-name>
git push origin --delete bugfix/<branch-name>
```

## Working on Existing Branches

When the user is already on a branch or asks to finish a branch they created themselves:

1. Run `git branch --show-current` to detect the current branch
2. Match the prefix (`feature/`, `release/`, `hotfix/`, `bugfix/`) to determine the workflow
3. Apply the correct "Finish" workflow for that branch type
4. If the branch doesn't match any prefix, ask the user which workflow to follow

## Commit Conventions

Use **Conventional Commits** for all commit messages. Quick reference:

```
<type>(<scope>): <short description>
```

Primary types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `ci`, `build`, `style`

Match commit type to branch type:
- `feature/*` → primarily `feat` commits
- `bugfix/*`, `hotfix/*` → primarily `fix` commits
- `release/*` → primarily `chore` and `fix` commits

For full reference with examples, see [references/commit-conventions.md](references/commit-conventions.md).

## Safety Rules

- ALWAYS pull before merging to avoid conflicts
- ALWAYS use `--no-ff` to preserve branch history
- NEVER force-push to `main` or `develop`
- NEVER commit directly to `main` — use hotfix branches
- Confirm with the user before pushing to remote or deleting remote branches
- If merge conflicts occur, help the user resolve them before completing the merge
