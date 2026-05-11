# Git Workflow Quick Reference

## Daily Workflow

### 1. Start a new feature
```bash
git checkout main
git pull origin main
git checkout -b feat/api-my-feature
```

### 2. Make changes and commit
```bash
git status
git add .
git commit -m "feat(api): add new feature"
```

### 3. Push and create PR
```bash
git push -u origin feat/api-my-feature
# Go to GitHub and create PR
```

### 4. After review approval
```bash
# Merge via GitHub (Squash and merge recommended)
# Or merge locally:
git checkout main
git pull origin main
git branch -d feat/api-my-feature
```

---

## Commit Message Quick Rules

| Type | Example | Scope |
|------|---------|-------|
| `feat` | `feat(api): add user endpoint` | new feature |
| `fix` | `fix(web): button styling bug` | bug fix |
| `docs` | `docs: update README` | documentation |
| `refactor` | `refactor(api): extract service` | code reorganization |
| `test` | `test(web): add E2E for login` | test changes |
| `perf` | `perf(api): optimize query` | performance |
| `chore` | `chore: update dependencies` | maintenance |

✅ **Good:** `feat(api): add authentication middleware`  
❌ **Bad:** `fix stuff`, `update`, `wip`

---

## Branch Naming

**Format:** `<type>/<scope>-<description>`

### Types
- `feat/` – new feature
- `fix/` – bug fix
- `refactor/` – code reorganization
- `test/` – test changes
- `docs/` – documentation
- `chore/` – configuration/dependencies
- `perf/` – performance

### Scopes
- `api-` – API changes
- `web-` – Web changes
- `infra-` – Infrastructure
- `shared-` – Both apps

**Examples:**
```
feat/api-add-user-service
fix/web-mobile-nav-bug
chore/update-dependencies
docs/add-testing-guide
```

---

## Common Commands

```bash
# View your changes
git status
git diff

# Undo uncommitted changes
git checkout <file>

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1

# Update branch with latest main
git fetch origin
git rebase origin/main

# View commit history
git log --oneline -10
git log --graph --all --oneline

# Delete local branch
git branch -d <branch>

# Delete remote branch
git push origin -d <branch>
```

---

## Before Every Push

- [ ] `npm run lint` passes
- [ ] `npm run test` passes
- [ ] Commit message follows convention
- [ ] Changes are focused (one logical task)
- [ ] No console.log or debugger statements
- [ ] No API keys or secrets in code

---

## If Something Goes Wrong

**Committed to wrong branch:**
```bash
git reset --soft HEAD~1
git checkout -b correct-branch
git commit -m "..."
```

**Need to sync with main:**
```bash
git fetch origin
git rebase origin/main
git push origin <branch> --force-with-lease
```

**Lost a commit:**
```bash
git reflog
git reset --hard <commit-hash>
```

---

**Full Guide:** See [GIT_WORKFLOW.md](./GIT_WORKFLOW.md)
