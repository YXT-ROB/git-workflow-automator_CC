---
name: git-workflow-automator
description: This skill should be used when the user asks to "commit", "create a PR", "generate changelog", "make a release", "发布版本", "提交代码", or discusses git workflow automation. It provides smart Conventional Commits generation, PR description creation, changelog management, and release orchestration.
version: 1.0.0
---

# Git Workflow Automator

Streamline the entire git workflow — from commit to release — with smart automation.

## I/O Contract

- **Input**: User intent to commit changes, create a PR, generate changelog, or perform a release.
- **Output**: Completed git operation (commit, PR, changelog file, or release tag).
- **Confirmation gates**: Release workflow always requires confirmation; other operations are direct.

## When to Activate

Activate this skill when the user:
- Says "commit", "提交", "commit changes", "make a commit"
- Asks to "create a PR", "open a pull request", "提交 PR"
- Requests "generate changelog", "update changelog", "更新日志"
- Wants to "make a release", "release a new version", "发布版本", "cut a release"
- Has staged/unstaged changes and discusses what to do with them
- Mentions git workflow or branch management in the context of shipping code

## Workflow Routing

Based on user intent, guide them to the appropriate command:

| User Intent | Command to Use |
|-------------|----------------|
| "I want to commit my changes" | `/smart-commit` |
| "Create a PR for this branch" | `/pr` |
| "Generate/update the changelog" | `/changelog` |
| "Release a new version" | `/release` |

## Progressive Guidance

### When User Wants to Commit

1. Check if there are changes to commit (`git status`, `git diff`)
2. If no changes, tell the user
3. If changes exist, analyze them:
   - What files changed
   - What is the nature of the change
4. Generate a Conventional Commits message with:
   - Proper type (feat, fix, chore, etc.)
   - Scope inferred from changed files
   - Descriptive, imperative-mood description
   - Body for complex changes
   - Footer for breaking changes or issue references
5. Stage and commit in one operation

### When User Wants a PR

1. Check current branch and changes vs base
2. If on main/master, create a descriptive feature branch first
3. If there are uncommitted changes, suggest committing first
4. Analyze all branch commits to understand the full change
5. Generate a PR with:
   - Conventional-commits style title
   - Structured description (Summary → Changes → Motivation → Test Plan)
   - Auto-linked issues
6. Push and create PR via `gh pr create`
7. Return the PR URL

### When User Wants Changelog

1. Check for existing CHANGELOG.md
2. Get all tags and commits since last tag
3. Classify commits into changelog categories:
   - `feat` → Added
   - `fix` → Fixed
   - `perf`, `refactor` → Changed
   - Security fixes → Security
   - `BREAKING CHANGE` → Changed (with note)
4. Write user-friendly entries (not raw commit messages)
5. Either create new or update existing CHANGELOG.md
6. Show summary of what was documented

### When User Wants a Release

1. Verify working directory clean and on correct branch
2. Analyze commits since last tag → recommend version bump
3. Show release summary and require confirmation
4. Update CHANGELOG.md (convert Unreleased → version)
5. Create and push git tag
6. Create GitHub Release with changelog notes
7. Provide release URL and next steps

## Commit Convention Reference

| Type | When to Use |
|------|-------------|
| `feat` | New feature or functionality |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `style` | Formatting, whitespace (no code change) |
| `refactor` | Code restructuring (no feature/fix) |
| `perf` | Performance improvement |
| `test` | Adding/updating tests |
| `chore` | Tooling, dependencies, build |
| `ci` | CI/CD configuration |
| `build` | Build system changes |

## Working Principles

- **Analyze before acting**: Always read and understand the changes before generating messages
- **Match repository style**: Learn from recent commits and match the existing convention
- **Be concise but complete**: Short descriptions for trivial changes, detailed bodies for complex ones
- **Never commit secrets**: Check for .env files, credentials, tokens, private keys
- **User-friendly output**: Translate technical changes into human-readable descriptions for changelogs
- **Safety first**: Releases require explicit confirmation; commits and PRs are direct but reversible

## Hard Rules

- Never commit files containing secrets (.env, credentials.json, private keys, tokens, passwords)
- Never create a release without user confirmation
- Never push to main/master directly — always create a branch for PR workflow
- Always verify `gh` CLI availability before attempting GitHub operations
- If the working directory is dirty during release, stop and tell the user
- Match the commit message style of the existing repository
- Changelog entries must be user-friendly, not raw commit messages
