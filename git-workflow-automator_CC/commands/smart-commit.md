---
description: Generate a smart Conventional Commits message and create a git commit
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*), Bash(git diff:*), Bash(git log:*)
---

## Context

- Current git status: !`git status`
- Staged changes: !`git diff --cached`
- Unstaged changes: !`git diff`
- Current branch: !`git branch --show-current`
- Recent commits (for style reference): !`git log --oneline -10`
- Git remote: !`git remote -v`

## Your Task

Based on the changes above, generate a smart commit message and create a single git commit.

### Commit Message Guidelines

1. **Analyze the changes deeply** to understand what was changed and why:
   - Look at which files were modified and what the actual code changes are
   - Identify the primary purpose of the changes
   - Detect if this is a new feature, bug fix, refactor, documentation, etc.

2. **Generate a Conventional Commits message** following this format:
   ```
   <type>[optional scope]: <description>

   [optional body]

   [optional footer(s)]
   ```

3. **Type selection rules:**
   - `feat`: A new feature or functionality added
   - `fix`: A bug fix
   - `docs`: Documentation only changes
   - `style`: Changes that do not affect the meaning of the code (formatting, whitespace, etc.)
   - `refactor`: A code change that neither fixes a bug nor adds a feature
   - `perf`: A code change that improves performance
   - `test`: Adding missing tests or correcting existing tests
   - `chore`: Changes to build process, dependencies, tooling, CI, etc.
   - `ci`: Changes to CI configuration files and scripts
   - `build`: Changes that affect the build system or external dependencies

4. **Scope detection:**
   - Infer the scope from the changed file paths (e.g., `auth`, `api`, `ui`, `db`, `config`)
   - If changes span multiple areas, pick the most significant one or omit scope
   - If a monorepo, use the package/module name as scope

5. **Description rules:**
   - Use imperative mood ("add" not "added" or "adds")
   - Keep it concise (≤72 characters recommended)
   - Start with lowercase
   - No period at the end
   - Be descriptive but brief

6. **Body (when needed):**
   - Add a body when the change needs more context
   - Explain the "why" not just the "what"
   - Include breaking changes if any
   - Reference issues or tickets if found in branch name or changes

7. **Footer (when applicable):**
   - `BREAKING CHANGE:` for breaking changes with migration notes
   - `Closes #123`, `Fixes #456` for issue references
   - `Reviewed-by:` if relevant

### Examples

Good commit messages:
```
feat(auth): add OAuth2 login support

Implement Google and GitHub OAuth2 login flow with JWT token management.
Users can now sign in with their existing Google/GitHub accounts.

Closes #42
```

```
fix(api): resolve race condition in user creation

The user creation endpoint had a race condition when two requests
arrived simultaneously with the same email. Added a database-level
unique constraint and proper error handling.

Fixes #128
```

```
refactor(db): migrate from raw SQL to ORM queries

Replaced all raw SQL queries in the user module with ORM-based
queries for better maintainability and type safety.
```

```
chore(deps): update express to v4.19.0
```

### Important Rules

- Match the commit style of the recent commits in this repository
- If the repository uses a different commit convention, adapt accordingly
- Stage all changed files before committing (`git add .`)
- If there are no changes to commit, inform the user and do nothing
- Never commit files that look like secrets (.env, credentials, private keys, tokens)
- Create the commit in a single operation — do not ask for confirmation
