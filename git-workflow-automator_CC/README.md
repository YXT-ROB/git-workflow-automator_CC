# Git Workflow Automator

🚀 A Claude Code plugin that automates the entire git workflow — from smart commits to releases.

Turn vague intentions like "commit my changes" or "cut a release" into properly formatted Conventional Commits, comprehensive PRs, user-friendly changelogs, and tagged releases.

## Installation

```bash
# Clone into your Claude Code plugins directory
git clone https://github.com/YXT-ROB/git-workflow-automator_CC.git \
  ~/.claude/plugins/claude-code-git-workflow-automator
```

Or use the Claude Code plugin registry:

```bash
claude plugins install claude-code-git-workflow-automator
```

## Commands

### `/smart-commit` — Intelligent Commits

Analyzes your staged and unstaged changes, generates a well-formed [Conventional Commits](https://www.conventionalcommits.org/) message, and commits everything in one step.

```bash
# Just type:
/smart-commit

# Claude will:
# 1. Analyze your changes (files, code, context)
# 2. Detect the commit type (feat, fix, refactor, etc.)
# 3. Infer the scope from changed files
# 4. Generate a properly formatted commit message
# 5. Stage and commit all changes
```

**Example output:**
```
feat(auth): add OAuth2 login support

Implement Google and GitHub OAuth2 login flow with JWT token management.
Users can now sign in with their existing Google/GitHub accounts.

Closes #42
```

**Features:**
- 🔍 Deep change analysis — understands *what* changed and *why*
- 🏷️ Auto-detects commit type and scope
- 📝 Generates body and footer when needed
- 🎨 Matches your repository's existing commit style
- 🛡️ Never commits secret files (.env, credentials, keys, tokens)
- 🚫 Breaks down large diffs into intentional changes

### `/pr` — Pull Request Creation

Creates a comprehensive, well-structured pull request with a generated description, test plan, and linked issues.

```bash
# When your branch is ready:
/pr

# Claude will:
# 1. Create a feature branch (if on main/master)
# 2. Analyze all branch commits
# 3. Generate a structured PR description
# 4. Detect and link related issues
# 5. Push and create the PR via gh CLI
```

**Generated PR includes:**
- 📋 Summary of changes
- 🔧 Detailed change breakdown by module
- 💡 Motivation and context
- ✅ Verifiable test plan checklist
- 📸 Screenshot placeholder (for UI changes)
- 🔗 Auto-linked issues (from branch names and commits)

### `/changelog` — Changelog Management

Generates or updates `CHANGELOG.md` following the [Keep a Changelog](https://keepachangelog.com/) format.

```bash
# Generate or update changelog:
/changelog
```

**Features:**
- 📊 Auto-categorizes commits: Added / Changed / Fixed / Removed / Security
- 🏷️ Groups by semantic version tags
- ✍️ User-friendly language — not raw commit messages
- 🔄 Appends to existing changelog or creates a new one
- 🔗 Links to issues and PRs when available

### `/release` — Release Orchestration

Full release workflow: version bump → changelog update → tag → GitHub Release.

```bash
/release
```

**Features:**
- 📈 Smart version bump recommendation (major / minor / patch)
- ✅ Release readiness check (clean working directory, on main branch)
- 📝 Automatic changelog update
- 🏷️ Git tag creation and push
- 🎉 GitHub Release with release notes
- 🔒 Confirmation gate before executing

## Quick Start

### Typical Workflow

```bash
# 1. Write your code
# ...

# 2. Commit with a smart message
/smart-commit

# 3. Write more code, commit again
/smart-commit

# 4. When feature is complete, create a PR
/pr

# 5. After PR is merged, generate changelog
/changelog

# 6. When ready to ship, cut a release
/release
```

## Requirements

| Command | Requirements |
|---------|-------------|
| `/smart-commit` | Git |
| `/pr` | Git + [GitHub CLI](https://cli.github.com/) (`gh`) |
| `/changelog` | Git (tags recommended) |
| `/release` | Git + [GitHub CLI](https://cli.github.com/) (`gh`) |

Install GitHub CLI:
```bash
# macOS
brew install gh

# Windows
winget install --id GitHub.cli

# Linux
sudo apt install gh  # Debian/Ubuntu
```

Authenticate:
```bash
gh auth login
```

## Configuration

No configuration required. The plugin works out of the box and adapts to your repository's conventions.

For monorepos, the scope is automatically inferred from file paths.

## FAQ

### How is this different from the built-in `/commit` command?

The built-in `/commit` provides basic commit functionality. `/smart-commit` adds:
- Conventional Commits compliance
- Automatic type and scope detection
- Body and footer generation for complex changes
- Context-aware descriptions (the "why" not just the "what")
- Style matching with your repo's existing commits

### Can I customize the commit format?

Yes! `/smart-commit` learns from your last 10 commits and matches their style automatically.

### Does `/release` work without npm/Node.js?

Yes. `/release` is language-agnostic. It detects your project type and adapts accordingly.

### What if GitHub CLI isn't installed?

`/pr` and `/release` will detect missing `gh` and provide the generated content for manual creation.

### Can I use this in a monorepo?

Yes. Scopes are automatically inferred from changed file paths, and you can always edit the generated message.

## License

MIT

## Author

YXT-ROB

## Contributing

Contributions welcome! Please open an issue or PR on GitHub.
