---
description: Create a comprehensive Pull Request with generated description, test plan, and linked issues
allowed-tools: Bash(git checkout:*), Bash(git branch:*), Bash(git add:*), Bash(git status:*), Bash(git push:*), Bash(git commit:*), Bash(git diff:*), Bash(git log:*), Bash(git remote:*), Bash(gh pr create:*), Bash(gh pr view:*), Bash(gh issue list:*)
---

## Context

- Current branch: !`git branch --show-current`
- Git status: !`git status`
- Remote repository: !`git remote get-url origin 2>/dev/null || echo "no remote"`
- Default branch (main/master): !`git remote show origin 2>/dev/null | grep "HEAD branch" | cut -d ":" -f 2 | tr -d " " || echo "main"`
- Commits on this branch (vs base): !`git log --oneline origin/$(git remote show origin 2>/dev/null | grep "HEAD branch" | cut -d ":" -f 2 | tr -d " " || echo "main")..HEAD 2>/dev/null || git log --oneline -20`
- Files changed (vs base): !`git diff --stat origin/$(git remote show origin 2>/dev/null | grep "HEAD branch" | cut -d ":" -f 2 | tr -d " " || echo "main")..HEAD 2>/dev/null || git diff --stat HEAD~5..HEAD`
- Open issues: !`gh issue list --state open --limit 10 --json number,title 2>/dev/null || echo "gh not available"`

## Your Task

Create a comprehensive pull request. Follow these steps:

### Step 0: Branch Check

If currently on `main` or `master` branch, create a new feature branch:
- Generate a branch name from the nature of the changes (e.g., `feat/oauth2-login`, `fix/race-condition`, `refactor/db-queries`)
- Use `git checkout -b <branch-name>` to create and switch
- The branch name should be lowercase, hyphen-separated, and descriptive

### Step 1: Analyze Changes

Deeply analyze the branch changes to understand:
- **What changed**: File paths, modules, components affected
- **Why it changed**: The purpose and motivation
- **Impact**: Who does this affect and how

### Step 2: Generate PR Description

Create a PR description with these sections:

```markdown
## Summary

<2-3 bullet points summarizing the key changes at a high level>

## Changes

<Detailed breakdown of what was changed, organized by module/area>

- **Module/Area 1**: Description of changes
- **Module/Area 2**: Description of changes

## Motivation & Context

<Why this change is needed. Link to issues, feature requests, or discussions.>

## Test Plan

- [ ] <Test case 1 — specific and verifiable>
- [ ] <Test case 2>
- [ ] <Test case 3>

## Screenshots (if applicable)

<!-- Add screenshots here for UI changes -->

## Checklist

- [ ] Code follows project style guidelines
- [ ] Tests pass locally
- [ ] No new warnings or errors
- [ ] Documentation updated (if needed)
```

### Step 3: Link Issues

Automatically detect issue references:
- From branch name (e.g., `fix/issue-42` → #42)
- From commit messages
- Cross-reference with open issues list
- Add `Closes #{issue}` or `Related to #{issue}` in the PR body

### Step 4: Push and Create PR

1. Push the branch to origin: `git push -u origin <branch-name>`
2. Create the PR using `gh pr create`:
   - Use the generated PR title (conventional commit style, but adapted for PR title)
   - Use the generated PR body
   - Set base branch to the default branch
3. Output the PR URL clearly to the user

### PR Title Guidelines

- Format: `<type>(<scope>): <description>` (matching conventional commits)
- If multiple commits exist, summarize the overall change rather than listing individual commits
- Keep it informative and concise

### Important Rules

- Do not create a PR if there are no changes on the branch
- If `gh` CLI is not available, tell the user and provide the PR content for manual creation
- If there are uncommitted changes, offer to commit them first using `/smart-commit`
