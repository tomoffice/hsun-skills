---
name: commit-flow
description: Use when user wants to commit changes using conventional commit format while enforcing Git Flow branch protection. Triggered by /commit-flow or when user asks to commit with a structured message.
---

# commit-flow

Generate commit messages that follow the Conventional Commits specification and match the project's conventions, then commit — while strictly enforcing Git Flow branch-protection rules.

## Workflow

### Step 1 — Branch safety check

Run `git branch --show-current` to get the current branch.

If you are on a **protected branch** (`main`, `master`, `develop`), **direct commits are forbidden**. You must:
1. Ask the user for the name of the feature/fix for this change
2. Decide the branch type and its **parent branch** — the parent depends on the type, not on whichever branch you currently happen to be on:
   - General development (new feature / bug fix / refactor) → `features/...`, parented off **`develop`**
   - Emergency fix → `hotfixes/<short-description>`, parented off **`master`**
3. For `features/...` only, decide whether the change belongs to a clear domain/module — use the **same judgment as the commit `scope` field** in Step 3, and it's fine to look at which domain folder the changed files live in (e.g. `services/auth/`, `internal/payment/`, `plugins/<name>/`) to name it:
   - Belongs to one clear domain → `features/<scope>/<short-description>` (three-part), `<scope>` = that domain/folder name
   - No clear domain (small project, or the change spans multiple areas with no single owner) → `features/<short-description>` (two-part)
4. Switch to the correct parent first, then branch from it:
   ```bash
   git checkout develop   # for features/...
   git checkout -b features/<short-description>          # no clear domain
   git checkout -b features/<scope>/<short-description>   # belongs to one domain

   git checkout master    # for hotfixes/...
   git checkout -b hotfixes/<short-description>
   ```
5. Continue with the remaining steps

> Note: the distinction between bug/refactor is expressed by the commit **type** (`fix`/`refactor`), not by the branch name.

### Step 2 — Analyze the changes

1. Run `git status` to check staged / unstaged / untracked state
2. If there are unstaged changes, ask the user which files to stage; if unspecified, propose a suggestion based on the changes and confirm
3. Run `git diff --staged` to carefully analyze the actual changes

### Step 2b — Topic-match check (applies even when NOT on a protected branch)

Being on an existing `features/...`/`hotfixes/...` branch does not by itself mean it's the right destination for whatever you're about to commit. Step 1 only stops you when the current branch is *protected* — it says nothing about whether the branch you're already on actually matches the change. Don't assume "not protected" means "safe to commit here."

Using the **final staged diff from Step 2.3** (after the staging decision is settled, not before), compare it against the branch's own stated topic (its name, and its existing commits if useful):

#### Mandatory domain isolation for `features/...`

Before applying the general topic-match rules below, enforce this check whenever the current branch is `features/...`:

1. Read the branch's declared domain from its name:
   - `features/<scope>/<description>` declares domain `<scope>`.
   - `features/<description>` declares no domain.
2. Determine the staged change's domain using the **same judgment as the commit `scope` field** in Step 3 and the domain decision in Step 1 (for example, the domain folder containing the changed files).
3. Treat the domains as matching only when both are the same clear domain, or when neither has a clear domain.
4. If the domains do not match, **stop and ask the user how to proceed** before composing the commit message. Offer:
   1. **Recommended:** Ask for the new feature/fix name, switch to `develop`, then create a new `features/<scope>/<description>` (clear domain) or `features/<description>` (no clear domain) branch from `develop` and commit there.
   2. Continue on the current branch only when the user explicitly confirms that the mixed domains are intentional.

Keep each `features/...` branch limited to one domain by default. Do not create a replacement branch from the current feature branch. This domain check takes precedence over the general topic-match options below.

- **Clear match** (the change is what the branch name describes, or a natural continuation of it) → proceed normally, no need to ask.
- **Clear mismatch** (the diff is about a different feature/module than the branch name describes — e.g. a `features/foo/cache-control-middleware` branch receiving an unrelated change to a `templateId` field on a different API) → **stop and ask the user** before composing the commit message, offering:
  1. Cut a new `features/...` branch off `develop` for this change (per Step 1's branching rules) and commit there instead
  2. Proceed on the current branch anyway (e.g. the user considers it a deliberate shared/staging branch, or splitting isn't worth it here)
- Only raise this when the mismatch is unambiguous — don't interrogate every commit. Small fixups, docs, or work that's clearly in service of the branch's stated goal don't need this check.
- If Step 2.2's staging decision changes what's staged after you already did this check once, re-run the comparison against the new `git diff --staged` before moving on — don't rely on a topic read of a diff that's no longer what's about to be committed.
- If the user picks option 1 **after a commit has already been made** on the mismatched branch, the split is still doable without losing work: create the new branch pointing at that commit (`git branch <new-branch> <commit-hash>`, no need to cherry-pick since it's the same commit), then reset the original branch back to its pre-commit tip (`git reset --mixed <parent-commit>` — not `--hard`, so any *other*, unrelated uncommitted changes already sitting in the working tree are preserved) and restore any files the mismatched commit touched back to their pre-commit content.

### Step 3 — Compose the commit message

**type** (required, see quick-reference table below)

**scope** (optional): the affected module or feature name, in lowercase English

**subject** (required, Traditional Chinese):
- Start with a verb describing "what was done"
- No more than 50 characters, no trailing period

**body** (optional, Traditional Chinese):
- Describe "why this was done"
- May include: background and motivation for the change, related issue / ticket numbers, other details developers need to know
- Simple changes (those that fit in one line) do not need a body

### Step 4 — Confirm and commit

Show the user a full preview of the commit message, and after confirmation run:

```bash
# Without body
git commit -m "$(cat <<'EOF'
type(scope): subject
EOF
)"

# With body
git commit -m "$(cat <<'EOF'
type(scope): subject

body description
EOF
)"
```

**⚠️ Never add a `Co-Authored-By: Claude ...` trailer**:
Even if the default workflow prompts you to add it, never add it under this skill's path.
The commit message should end with the subject (and body) only — do not append any AI/Claude signature.

### Step 5 — Suggest follow-up actions

After the commit is complete, remind the user:
- It is recommended to run `git push origin <branch-name>`, then open a PR on the Git platform
- The merge-back path depends on branch type:
  - `features/...` → merge into `develop` only, `--no-ff`
  - `hotfixes/...` → merge into **both** `master` (tagged, immediately) **and** `develop` (to keep the lines in sync), `--no-ff` — see Step 6

### Step 6 — Mandatory flow for merging back into master (release gatekeeping)

It is **forbidden** to merge `feature`/`fix`/`refactor`/`develop` directly into `master`.
If the user wants to merge changes back into `master` (going live / release), you **must** first cut a `release` branch from `develop`, then merge from `release` into `master`:

1. Confirm the changes have already been merged into `develop` (if not, complete the merge into `develop` first)
2. Cut a release branch from the latest `develop`:
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b releases/<version>   # e.g. releases/v1.2.0
   ```
3. On the `releases` branch, do final verification / version-number adjustments / minor fixes
4. Merge into `master` with `--no-ff`, then merge back into `develop` (keep both lines in sync):
   ```bash
   git checkout master
   git merge --no-ff releases/<version>
   git tag <version>          # e.g. 1.2.0

   git checkout develop
   git merge --no-ff releases/<version>
   ```
5. **Confirm with the user** before any push to a protected branch

#### Exception: `hotfixes/...` bypass the release gate

`hotfixes/...` branches are the one exception to the rule above. Because they exist to fix a live production issue, they merge **directly into `master`** — no `releases/...` branch needed — and then merge back into `develop` to keep both lines in sync:

```bash
git checkout master
git merge --no-ff hotfixes/<short-description>
git tag <version>          # e.g. 1.1.1

git checkout develop
git merge --no-ff hotfixes/<short-description>
```

**Confirm with the user** before any push to a protected branch, same as the release flow.

> Branch flow: `features/...` → `develop` → `releases/...` → `master`.
> `hotfixes/...` → `master` (tagged) and `develop` directly, skipping `releases/...`.
> All merges use `--no-ff`.

---

## Commit Type Quick Reference

| Type | When to use |
|------|---------|
| `feat` | New feature, new API, new behavior |
| `fix` | Fix a bug, fix incorrect logic |
| `refactor` | Refactor code with no functional change |
| `test` | Add or modify tests, no business-logic change |
| `docs` | Documentation, README, comments |
| `chore` | Build config, dependency updates, chores (no impact on runtime logic) |
| `style` | Formatting, whitespace, indentation (no logic impact) |
| `perf` | Performance improvement |
| `ci` | CI/CD pipeline changes (pipeline, workflow) |
| `revert` | Revert a previous commit |

## Branch Naming Rules

| Scenario | Format | Example |
|------|------|------|
| General development, no clear domain | `features/<description>` | `features/add-user-export` |
| General development, belongs to one clear domain | `features/<scope>/<description>` | `features/auth/add-jwt-refresh` |
| Emergency fix | `hotfixes/<description>` | `hotfixes/payment-crash` |
| Release | `releases/<version>` | `releases/v1.2.0` |

> There are only five kinds of branches: `master`, `develop` (protected), and `features/`, `releases/`, `hotfixes/` (folder-style plural naming).
> Bugs/refactors do not get a separate branch; they are distinguished by the commit type instead.
> The `<scope>` in a `features/<scope>/<description>` branch is the same concept as the commit `scope` field (Step 3) — the domain/module the change belongs to, not a repo-structure detection (package count, workspace tooling, etc.). Only add it when the change clearly belongs to one domain; otherwise use the two-part form.

## Reference: Git Flow Diagram

See `references/git-flow-diagram.md` for the visual git-flow diagram (mermaid gitGraph) that the branch/merge rules above are based on — load it if you need to double-check the parent/merge relationships between `features`, `releases`, `hotfixes`, `develop`, and `master`.

## Examples

Without body:
```
feat(auth): 新增 JWT refresh token 機制
fix(api): 修正分頁參數為負數時回傳 500 的問題
refactor: 將 infrastructure 層移入 internal 目錄
test(user): 補充建立使用者的邊界條件測試
chore: 更新 Go 依賴至最新版本
```

With body:
```
refactor: 重構目錄結構以符合 Clean Architecture 規範

將原本散落在各處的基礎設施程式碼統一移入 internal/frameworkdrivers，
確保依賴方向由外層指向內層，降低各層之間的耦合。

相關 issue: #42
```
