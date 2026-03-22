# CLAUDE.md

This file provides guidance to Claude and other AI assistants when working with this repository.

## Repository Overview

This is a newly initialized Git repository (`gh2smith/root`) with no source code committed yet. This CLAUDE.md was created to establish conventions and workflows from the outset.

- **Remote origin:** `http://local_proxy@127.0.0.1:43037/git/gh2smith/root`
- **Git signing:** SSH-signed commits required (configured automatically via git config)

## Git Workflow

### Branch Conventions

- Feature branches must follow the pattern: `claude/<description>-<sessionId>`
- Always push with `-u` to set upstream tracking: `git push -u origin <branch-name>`
- Never push directly to `main`/`master` without explicit user approval
- Never force-push to shared/main branches

### Commit Style

- Write clear, descriptive commit messages in the imperative mood (e.g., "Add authentication module")
- Keep the subject line under 72 characters
- GPG/SSH signing is enabled and required — do not use `--no-gpg-sign`
- Do not use `--no-verify` to bypass pre-commit hooks

### Merge Strategy

- Prefer rebase over merge for feature branches to keep a clean history
- Never use `git rebase -i` (interactive rebase requires terminal input)

## Development Conventions (to be updated as the project evolves)

> As source code is added to this repository, update the sections below to reflect the actual project structure.

### Project Structure

```
(to be documented once source files are added)
```

### Technology Stack

- (to be documented)

### Build & Run

```bash
# (to be documented)
```

### Testing

```bash
# (to be documented)
```

### Linting & Formatting

```bash
# (to be documented)
```

## AI Assistant Guidelines

### General Principles

- **Read before modifying:** Always read a file before editing it to understand existing context.
- **Minimal changes:** Only change what is directly requested; avoid refactoring surrounding code.
- **No speculative features:** Do not add features, error handling, or abstractions not explicitly asked for.
- **No backward-compatibility shims:** Remove unused code entirely rather than commenting it out.
- **Security:** Never introduce command injection, SQL injection, XSS, or other OWASP Top 10 vulnerabilities.

### File Operations

- Prefer editing existing files over creating new ones.
- Do not create README or documentation files unless explicitly asked.
- Do not add comments, docstrings, or type annotations to code that was not changed.

### Risky Actions Requiring User Confirmation

Always confirm before:
- Deleting files or directories
- Force-pushing or resetting git history
- Dropping databases or running destructive migrations
- Modifying CI/CD pipelines
- Pushing to branches other than the designated feature branch

### Codebase Search

- Use `Glob` for file pattern searches (not `find`/`ls`)
- Use `Grep` for content searches (not `grep`/`rg`)
- Use `Read` to read files (not `cat`/`head`/`tail`)

## Updating This File

When the project grows, update this file to include:
1. Actual directory structure and module descriptions
2. Build, test, and lint commands
3. Environment variable documentation (reference `.env.example`, never commit secrets)
4. Dependency management instructions
5. Deployment process
6. Code style / linting rules enforced by the project
