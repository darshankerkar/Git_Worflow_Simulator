# Contributing to Git Workflow Simulator

This repository models a professional GitHub workflow for a small team. It is intended to show how feature branches, pull requests, code reviews, merge conflicts, and release tagging work together.

## Team workflow overview

### Branch strategy

- `main` is the protected stable branch.
- Feature work is created on topic branches named:
  - `feature/<id>-<short-description>`
  - `bugfix/<id>-<short-description>`
  - `hotfix/<id>-<short-description>`

### GitHub branch rules (recommended)

Configure branch protection rules for `main`:

- Require pull requests before merging
- Require at least one or two approving reviews
- Require status checks to pass
- Dismiss stale pull request approvals when new commits are pushed
- Restrict who can push directly to `main`
- Require branch up-to-date before merging

## Simulated 3-person workflow

### Roles

1. **Developer A** - creates the feature branch and implements the change.
2. **Developer B** - reviews the pull request and verifies the code.
3. **Release Manager** - verifies merge readiness, resolves conflicts if needed, and tags the release.

### Workflow steps

1. Create a feature branch from `main`:

   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/102-add-user-guide
   ```

2. Commit work on the feature branch:

   ```bash
   git add .
   git commit -m "Add contributor guide section"
   git push origin feature/102-add-user-guide
   ```

3. Open a pull request to `main`.
4. Add a clear description and link any relevant issues.
5. Assign reviewers and use the PR checklist.

### Code review expectations

Reviewers should:

- Confirm the change matches project goals
- Verify tests or validation steps are included
- Check for style, clarity, and maintainability
- Comment on any questions or required fixes

### Merge conflict handling

If the branch is behind `main`, update your branch before merging:

```bash
git checkout feature/102-add-user-guide
git fetch origin
git merge origin/main
# or git rebase origin/main
```

Resolve any conflicts, then continue:

```bash
git add <resolved-files>
git commit
git push origin feature/102-add-user-guide
```

If the PR still shows conflicts on GitHub, refresh the branch and repeat.

### Merging the PR

After approvals and passing checks:

- Use `Squash and merge` or `Merge commit` depending on team policy.
- Preserve a clean `main` history.
- Delete the feature branch after merging.

### Release tagging

For a completed release, tag the `main` branch:

```bash
git checkout main
git pull origin main
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

Use semantic versioning for release tags:

- `v1.0.0` — major release
- `v1.1.0` — minor release with new features
- `v1.1.1` — patch release for bug fixes

## Helpful files

- `.github/PULL_REQUEST_TEMPLATE.md` — PR quality checklist.
- `.github/CODEOWNERS` — recommended reviewer assignment.
- `workflow-simulator.py` — run the simulation script for the workflow.

## Suggested collaboration example

1. Developer A creates `feature/102-add-user-guide`.
2. Developer B reviews the PR.
3. Release Manager merges after approval and tags `v1.0.0`.

Thank you for collaborating under this workflow model.
