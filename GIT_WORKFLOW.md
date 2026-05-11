# Monorepo Git Management Guide

**Project:** Staff Platform (Nest API + Next Web via Turborepo)  
**Last Updated:** May 11, 2026

---

## Overview

This guide establishes git workflows, branching strategies, commit conventions, and automation for your monorepo. Goal: maintain clean history, clear intent, and prevent broken builds from merging incomplete work.

---

## 1. Branching Strategy

### Main Branches
- **`main`** (protected)
  - Production-ready code only
  - All tests must pass
  - Only merge from PRs with reviews
  - Tag releases here

- **`develop`** (optional, recommended for larger teams)
  - Integration branch for features
  - May be less stable than main
  - If omitted, use main directly

### Feature Branches
Naming convention: `<type>/<scope>-<description>`

**Types:**
- `feat/` – New feature
- `fix/` – Bug fix
- `refactor/` – Code refactoring without behavior change
- `test/` – Test-related changes only
- `docs/` – Documentation only
- `chore/` – Tooling, config, dependencies
- `perf/` – Performance improvement

**Scope:** (optional but recommended)
- `api-` – API changes only
- `web-` – Web changes only
- `infra-` – Infrastructure/DevOps
- `shared-` – Changes affecting both apps

**Examples:**
```
feat/api-add-user-endpoints
fix/web-homepage-layout-bug
chore/api-update-typescript
refactor/web-extract-card-component
test/e2e-add-checkout-flow
docs/update-readme
perf/api-optimize-database-query
```

### Workflow

```
main (protected)
  ↑
PR: feature-branch → main (requires review + all checks pass)
  ↓
feature branches (e.g., feat/api-add-endpoints)
  ↓
Local work
```

**Step-by-step:**
1. Create branch from `main`
2. Make changes in one or both apps
3. Commit with semantic messages (see section 2)
4. Push to origin
5. Open PR with description
6. GitHub Actions validates (tests, lint, coverage)
7. Code review (at least 1 approval)
8. Merge with "Squash and merge" or "Rebase and merge"
9. Delete feature branch

---

## 2. Commit Message Conventions

Use conventional commits for clarity and automated changelog generation.

### Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type & Scope
Same as branch naming – required.

### Subject Line Rules
- Imperative mood ("add", not "added" or "adds")
- Start lowercase (unless proper noun)
- No period at end
- Max 50 characters
- Examples:
  - `feat(api): add user authentication endpoint`
  - `fix(web): correct button styling on mobile`
  - `refactor(api): extract service layer`
  - `test(web): add checkout E2E test`
  - `docs: update README with testing guide`

### Body (Optional)
- Explain *why*, not what (what is in diff)
- Wrap at 72 characters
- Separate from subject by blank line
- Example:
  ```
  feat(api): add pagination to user list endpoint

  Users were unable to view more than 100 items.
  Pagination allows configurable page sizes.
  ```

### Footer (Optional)
- Reference issues: `Closes #123`, `Fixes #456`
- Breaking changes: `BREAKING CHANGE: field renamed from X to Y`
- Example:
  ```
  fix(api): handle null user gracefully

  Prevents 500 error when user not found.

  Closes #42
  ```

### Commits to Avoid
- `git commit -am "."` or `"fix"`
- Mixing unrelated changes in one commit
- Committing generated files (dist, .next, coverage)

### Good Commit History
```
feat(api): add user authentication
feat(web): implement login page
refactor(api): extract auth service
test(api): add auth unit tests
docs: update authentication docs
```

### Bad Commit History
```
fix stuff
wip
updates
more fixes
cleanup
final
```

---

## 3. Pull Request Guidelines

### PR Title Format
Same as commit messages:
```
feat(api): add user authentication endpoint
```

### PR Description Template
```markdown
## Description
Brief summary of what this PR does.

## Why?
Explain the motivation or problem this solves.

## Changes
- Change 1
- Change 2
- Change 3

## Testing
Describe how to test these changes locally.

## Checklist
- [ ] Tests pass locally (`npm run test`)
- [ ] No console errors or warnings
- [ ] Updated documentation if needed
- [ ] Code follows project style guide
- [ ] No breaking changes (or documented)

## Related Issues
Closes #123
```

### PR Review Checklist
Reviewers should verify:
- [ ] Code is readable and follows conventions
- [ ] Tests are included and passing
- [ ] No hardcoded values (use env vars)
- [ ] No secrets committed (no API keys, passwords)
- [ ] Performance impact considered
- [ ] Accessibility considered (web changes)
- [ ] Documentation updated

---

## 4. `.gitignore` Configuration

Ensure workspace-level and per-app gitignore are consistent.

**Root `.gitignore`:**
```
# Dependencies
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Build outputs
dist/
.next/
build/
out/

# Environment
.env
.env.local
.env.*.local

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db

# Testing
coverage/
.nyc_output/
.jest-cache/

# Turbo
.turbo/
```

Verify no per-app overrides conflict with root gitignore.

---

## 5. Automated Checks with Husky + Lint-Staged

Prevent bad commits and PRs with pre-commit and pre-push hooks.

### Installation & Setup

Already included in backlog (Phase 1), but here's the config:

```bash
# Install husky and lint-staged
npm install --save-dev husky lint-staged

# Initialize husky
npx husky install

# Add pre-commit hook
npx husky add .husky/pre-commit "npx lint-staged"

# Add pre-push hook
npx husky add .husky/pre-push "npm run test"
```

### `.lintstagedrc.js` (in root)
```javascript
export default {
  '*.{ts,tsx}': ['eslint --fix', 'prettier --write'],
  '*.{json,md,yml}': ['prettier --write'],
  'package.json': ['npx sort-package-json']
};
```

### Effect
- **Pre-commit:** Auto-fixes formatting, lints staged files only (fast)
- **Pre-push:** Runs full test suite before push (safety net)

---

## 6. Protected Branches & Status Checks

Configure GitHub branch protection to enforce quality:

### Settings (Admin only)
1. Go to **Settings → Branches → Branch Protection Rules**
2. Create rule for `main`
3. Enable:
   - ✅ Require a pull request before merging
   - ✅ Dismiss stale PR approvals when new commits are pushed
   - ✅ Require status checks to pass before merging
     - Lint workflow
     - Type-check workflow
     - Test workflow
     - Coverage workflow
   - ✅ Require branches to be up to date before merging
   - ✅ Require code reviews (at least 1 approval)
   - ⚠️ Require review from code owners (if team grows)
   - ✅ Restrict who can push to matching branches (main for admins only)

### CODEOWNERS File (`.github/CODEOWNERS`)
```
# Root
*.md @narottamdattatrey

# API app
/apps/api/ @narottamdattatrey

# Web app
/apps/web/ @narottamdattatrey

# Infrastructure
/.github/ @narottamdattatrey
turbo.json @narottamdattatrey
package.json @narottamdattatrey
```

---

## 7. Tagging & Releases

Use semantic versioning: `v<MAJOR>.<MINOR>.<PATCH>`

### Tagging Workflow
```bash
# After merge, create annotated tag
git tag -a v1.0.0 -m "Release version 1.0.0"

# Push tag to origin
git push origin v1.0.0

# View all tags
git tag -l

# View tag details
git show v1.0.0
```

### Release Notes
Create GitHub Release with:
- What changed (features, fixes, breaking changes)
- How to upgrade/migrate
- Known issues
- Contributors

---

## 8. Monorepo-Specific Commands

### View Changes Affecting Specific App
```bash
# Changes in API only
git log --oneline -- apps/api/

# Changes in Web only
git log --oneline -- apps/web/

# See diff for API
git diff main -- apps/api/src/

# See files changed in Web
git diff --name-only main -- apps/web/
```

### View Commits by Type
```bash
# All features
git log --oneline --grep="^feat" main

# All fixes
git log --oneline --grep="^fix" main

# All docs changes
git log --oneline --grep="^docs" main
```

### Merged vs Unmerged Branches
```bash
# See branches merged into main
git branch --merged main

# See branches NOT yet merged
git branch --no-merged main

# Delete merged branches locally
git branch --merged main | grep -v main | xargs git branch -d
```

### Cherry-pick from Another Branch
```bash
# If a fix in develop needs to go to main immediately
git cherry-pick <commit-hash>
git push origin main
```

---

## 9. Handling Merge Conflicts in Monorepo

Since apps are separate, conflicts are rare unless both touched same file.

### If Conflict Occurs
```bash
# Fetch latest
git fetch origin

# Rebase your branch on main (preferred over merge)
git rebase origin/main

# Resolve conflicts (IDE or command line)
# - Keep both versions if different apps
# - Decide on conflicts in shared files (package.json, README)

# Stage resolved files
git add .

# Complete rebase
git rebase --continue

# Force push to your branch (since history changed)
git push origin <your-branch> --force-with-lease
```

### Avoiding Conflicts
- Keep changes in your app (api or web)
- Don't modify root package.json unless necessary
- Coordinate with team if both modifying same file

---

## 10. Commit History Best Practices

### Before Pushing to Main
Clean up local commits:

```bash
# Interactive rebase last 5 commits
git rebase -i HEAD~5

# Options:
# pick   = keep commit
# squash = combine with previous
# reword = change commit message
# drop   = delete commit
```

### Examples
- Squash typo fixes into their main commit
- Reword if commit message was unclear
- Reorder if commits are out of logical order

### After Push (Don't Do This)
- Don't force push to main
- Don't rewrite history on main
- Use `git revert` to undo commits on main instead

---

## 11. CI/CD Integration

GitHub Actions should validate commits before merge:

### Required Checks (Enforced)
```yaml
# .github/workflows/pr-checks.yml
name: PR Checks

on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run test

  coverage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run test:coverage
      - uses: codecov/codecov-action@v3
```

---

## 12. Daily Git Workflows

### Start Work on New Feature
```bash
# Get latest from main
git checkout main
git pull origin main

# Create feature branch
git checkout -b feat/api-new-endpoint

# Make changes...

# Check status
git status

# Stage and commit
git add apps/api/src/my-new-file.ts
git commit -m "feat(api): add new endpoint for user creation"

# Push to origin
git push -u origin feat/api-new-endpoint
```

### Sync With Main Before Pushing
```bash
# Fetch latest changes
git fetch origin

# Rebase on main (cleaner history than merge)
git rebase origin/main

# If conflicts, resolve and continue
git add .
git rebase --continue

# Force push (safe on feature branches)
git push origin <branch> --force-with-lease
```

### Create Pull Request
1. Go to GitHub
2. Click "Compare & pull request"
3. Fill in PR description (use template)
4. Request reviewers
5. Wait for CI to pass
6. Request review
7. Merge once approved (usually "Squash and merge")

### After Merge
```bash
# Go back to main
git checkout main

# Update local main
git pull origin main

# Delete local feature branch
git branch -d feat/api-new-endpoint

# Delete remote branch
git push origin -d feat/api-new-endpoint
```

---

## 13. Troubleshooting

### "Committed to wrong branch"
```bash
# Undo last commit but keep changes
git reset --soft HEAD~1
git checkout -b correct-branch
git commit -m "..."
```

### "Accidentally committed to main"
```bash
# Create new branch from current main
git branch fix-branch

# Reset main to before bad commit
git reset --hard origin/main

# Move to fix-branch and push properly
git checkout fix-branch
git push -u origin fix-branch
# Then create PR
```

### "Lost a commit"
```bash
# See all commits (even if not in current branch)
git reflog

# Recover lost commit
git reset --hard <commit-hash>
```

### "Need to undo a merge commit"
```bash
# Revert the merge commit (creates new commit)
git revert -m 1 <merge-commit-hash>
git push origin main
```

---

## 14. Team Guidelines

### Code Review Expectations
- **Turnaround:** Review within 4 hours (async-friendly)
- **Scope:** Small PRs preferred (review time <30 min)
- **Constructive feedback:** Suggest, don't demand
- **Approve when:** Correctness + style + tests + no regressions

### PR Size Guidelines
- **Small:** <200 lines (ideal)
- **Medium:** 200-500 lines (acceptable)
- **Large:** >500 lines (break into smaller PRs)

### Commit Size
- One logical change per commit
- If you're using "and" or "also" in commit message → split it

### When to Squash vs Rebase
- **Squash:** PR has multiple work-in-progress commits (clean up for main)
- **Rebase:** PR history is already clean and tells a story (preserve commits)
- **Merge:** Complex multi-commit work you want to keep separated (rare)

---

## 15. Reference Commands Cheatsheet

```bash
# Branching
git checkout -b <branch>              # Create and switch to branch
git branch -a                         # List all branches (local + remote)
git branch -d <branch>                # Delete branch (safe)
git branch -D <branch>                # Force delete

# Staging & Committing
git add <file>                        # Stage specific file
git add -A                            # Stage all changes
git commit -m "message"               # Commit with message
git commit --amend                    # Modify last commit

# Syncing
git fetch origin                      # Get remote changes (no merge)
git pull origin main                  # Fetch + merge
git rebase origin/main                # Fetch + rebase (preferred)
git push origin <branch>              # Push to remote

# Viewing History
git log --oneline -10                 # Last 10 commits
git log --graph --all --oneline       # Visual commit graph
git diff main                         # Show changes vs main
git show <commit>                     # View specific commit

# Undo/Recovery
git reset --soft HEAD~1               # Undo last commit, keep changes
git reset --hard HEAD~1               # Undo last commit, discard changes
git revert <commit>                   # Create new commit undoing changes
git reflog                            # See all commits (even deleted)

# Tags
git tag -a v1.0.0 -m "Release"       # Create annotated tag
git push origin v1.0.0                # Push tag
git tag -l                            # List all tags
```

---

## Checklist: Before Every Push

- [ ] Ran `npm run lint` locally and fixed issues
- [ ] Ran `npm run test` locally and all pass
- [ ] Commit messages follow conventions (type(scope): message)
- [ ] Changes are focused on one logical task
- [ ] No console.log or debugger statements left
- [ ] No hardcoded values (use env vars or config)
- [ ] No API keys, passwords, or secrets in code
- [ ] If database changes, migration documented
- [ ] If API changes, endpoint and contract documented
- [ ] Branch is up-to-date with main (rebased if needed)

---

## Setting Up Now

Run these commands to enable git hooks and protection:

```bash
# Install husky and lint-staged
npm install --save-dev husky lint-staged

# Initialize husky
npx husky install

# Add pre-commit hook (auto-fix formatting)
npx husky add .husky/pre-commit "npx lint-staged"

# Add pre-push hook (run tests before push)
npx husky add .husky/pre-push "npm run test"

# Commit hook files
git add .husky .lintstagedrc.js
git commit -m "chore: add git hooks for code quality"
git push origin main
```

Then in GitHub:
1. Settings → Branches → Add Rule for `main`
2. Enable status checks and code reviews
3. Create `.github/CODEOWNERS` file

---

## Summary

| Aspect | Recommendation |
|--------|---|
| **Branching** | Feature branches from main, `type/scope-description` naming |
| **Commits** | Conventional commits (`type(scope): message`) |
| **PR Size** | <500 lines per PR (prefer <200) |
| **Reviews** | At least 1 approval before merge |
| **Merge Strategy** | Squash for multi-commit PRs, Rebase for clean history |
| **Hooks** | Husky pre-commit (lint/format) + pre-push (test) |
| **Protection** | main branch: require checks + review + up-to-date |
| **Tags** | Semantic versioning (v1.0.0) for releases |

---

**Questions to Discuss:**
1. Team size – will you need CODEOWNERS for code review routing?
2. Release cadence – how often do you tag/release?
3. Commit message linting – enforce via husky or rely on reviews?
4. Merge strategy preference – squash, rebase, or merge?
5. Monorepo CI – should PRs fail if only one app has issues, or only changed app?

