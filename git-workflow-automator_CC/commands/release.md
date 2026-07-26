---
description: Full release workflow — version bump, changelog update, tag, and GitHub release creation
allowed-tools: Bash(git tag:*), Bash(git log:*), Bash(git describe:*), Bash(git push:*), Bash(git status:*), Bash(git diff:*), Bash(git remote:*), Bash(gh release:*), Bash(gh release create:*), Bash(npm version:*), Read, Write, Glob
---

## Context

- Current branch: !`git branch --show-current`
- Git status: !`git status`
- Latest tag: !`git describe --tags --abbrev=0 2>/dev/null || echo "no tags"`
- Commits since latest tag: !`git log --oneline $(git describe --tags --abbrev=0 2>/dev/null)..HEAD 2>/dev/null || git log --oneline -30`
- Full commit messages since latest tag: !`git log --format="%h %s%n%b" $(git describe --tags --abbrev=0 2>/dev/null)..HEAD 2>/dev/null || git log --format="%h %s%n%b" -30`
- CHANGELOG.md content: !`head -80 CHANGELOG.md 2>/dev/null || echo "no changelog"`
- Project type: !`ls package.json 2>/dev/null && echo "node" || (ls Cargo.toml 2>/dev/null && echo "rust") || (ls go.mod 2>/dev/null && echo "go") || (ls setup.py 2>/dev/null && echo "python") || echo "generic"`
- package.json version (if exists): !`cat package.json 2>/dev/null | grep '"version"' | head -1 || echo "no package.json"`

## Your Task

Execute a complete release workflow. Follow each step carefully.

### Step 1: Verify Readiness

Before proceeding, verify:
- [ ] Working directory is clean (no uncommitted changes)
- [ ] On the correct branch (usually `main` or `master`)
- [ ] All tests pass (check CI if available)
- [ ] No release-blocking issues open

If the working directory is dirty, inform the user to commit or stash changes first.
If not on main/master, ask the user if they want to continue on this branch.

### Step 2: Determine Version Bump

Analyze commits since the last tag and recommend a version bump:

| Condition | Bump Type |
|-----------|-----------|
| Any `BREAKING CHANGE:` in commit bodies | **MAJOR** (`1.x.x` → `2.0.0`) |
| Any `feat:` commits | **MINOR** (`x.1.x` → `x.2.0`) |
| Only `fix:`, `docs:`, `chore:`, etc. | **PATCH** (`x.x.1` → `x.x.2`) |
| First release | **`0.1.0`** |

Present the recommendation to the user with the new version number:
```
Recommended version: v{MAJOR}.{MINOR}.{PATCH}
Previous version: {previous}
Bump type: {major/minor/patch}

Commits included in this release:
- feat: ... (MINOR trigger)
- fix: ...
- chore: ...
```

Ask the user to confirm the version. If the project has a `package.json`, also update the version there.

### Step 3: Update CHANGELOG.md

1. If `[Unreleased]` section exists in CHANGELOG.md:
   - Replace `## [Unreleased]` with `## [X.Y.Z] - YYYY-MM-DD` (using today's date)
   - Add a new empty `## [Unreleased]` section above it
2. If no CHANGELOG.md exists, run the `/changelog` workflow first
3. If there are no entries under `[Unreleased]`, generate them from commits

### Step 4: Final Confirmation

Show a clear summary before executing the release:

```
📦 Release Summary
─────────────────────
Version:    v1.2.0
Previous:   v1.1.0
Branch:     main
Commits:    12 commits included
Changelog:  Updated with X entries

⚠️  This will:
  1. Create git tag v1.2.0
  2. Push tag to origin
  3. Create GitHub Release

Proceed? (yes/no)
```

### Step 5: Execute Release

Once confirmed, run these actions in sequence:

1. **Create and push the tag:**
   ```bash
   git tag -a vX.Y.Z -m "Release vX.Y.Z"
   git push origin vX.Y.Z
   ```

2. **Create GitHub Release:**
   ```bash
   gh release create vX.Y.Z \
     --title "vX.Y.Z" \
     --notes "<changelog content for this version>"
   ```

3. **Output the release URL** clearly to the user.

### Step 6: Post-Release

- Confirm the release was created successfully
- Provide the release URL
- Suggest next steps (e.g., merge to main if on a release branch, update develop branch)

### Important Rules

- Never skip the confirmation step — releases are permanent
- Always verify the tag doesn't already exist before creating
- If `gh` CLI is not authenticated, tell the user and provide manual instructions
- For Node.js projects, also update `package.json` version and mention `npm publish`
- For monorepos, be specific about which package is being released
