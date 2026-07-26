---
description: Generate or update CHANGELOG.md following Keep a Changelog format from git history
allowed-tools: Bash(git tag:*), Bash(git log:*), Bash(git describe:*), Bash(git rev-list:*), Read, Write, Glob
---

## Context

- Git tags (latest 20): !`git tag --sort=-creatordate | head -20`
- Latest tag: !`git describe --tags --abbrev=0 2>/dev/null || echo "no tags"`
- Latest tag date: !`git log -1 --format=%ai $(git describe --tags --abbrev=0 2>/dev/null) 2>/dev/null || echo "unknown"`
- Commits since latest tag: !`git log --oneline $(git describe --tags --abbrev=0 2>/dev/null)..HEAD 2>/dev/null || git log --oneline -50`
- Has existing CHANGELOG.md: !`test -f CHANGELOG.md && echo "yes" || echo "no"`
- Existing CHANGELOG.md (if exists): !`head -50 CHANGELOG.md 2>/dev/null || echo "no changelog"`

## Your Task

Generate or update CHANGELOG.md following the [Keep a Changelog](https://keepachangelog.com/) format.

### Format Specification

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- <new features>

### Changed
- <changes in existing functionality>

### Deprecated
- <soon-to-be removed features>

### Removed
- <now removed features>

### Fixed
- <any bug fixes>

### Security
- <vulnerability fixes>

## [X.Y.Z] - YYYY-MM-DD

...
```

### Classification Rules

Categorize each commit since the last tag:

| Commit Type | Changelog Section |
|-------------|-------------------|
| `feat:` | **Added** |
| `fix:` | **Fixed** |
| `perf:` | **Changed** |
| `refactor:` | **Changed** |
| `style:` | Usually omit (minor formatting) |
| `docs:` | **Changed** (or omit if trivial) |
| `test:` | Usually omit (internal only) |
| `chore:` | Usually omit (internal tooling) |
| `ci:` | **Changed** (or **Added** if new CI) |
| `build:` | **Changed** |
| `BREAKING CHANGE:` | **Changed** with breaking change note |
| Security fixes | **Security** |

### If No CHANGELOG.md Exists

Create a new CHANGELOG.md with:
1. The header and format description
2. An `[Unreleased]` section based on commits since the latest tag
3. A section for each existing tag with commits categorized accordingly

### If CHANGELOG.md Exists

1. Read the existing file to understand its structure
2. Update the `[Unreleased]` section with new commits since last tag
3. If there's a pending release, offer to convert `[Unreleased]` to a dated version section

### Output

- Write the updated CHANGELOG.md to disk
- Show a summary of what was added/changed

### Guidelines

- Write entries in user-friendly language, not raw commit messages
- Group related commits into single changelog entries
- Use the present tense ("Add feature" not "Added feature")
- Link to issue/PR numbers when available
- Remove duplicate or trivial entries
- If there are no notable changes for end users, state that clearly
