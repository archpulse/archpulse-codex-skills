---
name: auto-committer
description: Stages and commits changes to the repository with a high-quality, descriptive commit message. Use when a task is completed and the user wants to persist the changes to Git history.
---

# Auto-Committer

## Overview

This skill automates the final step of the development lifecycle: committing your work. It intelligently stages modified files, generates a descriptive commit message based on the actual code changes, and performs the commit. It prioritizes atomic, well-documented commits and enforces safety checks to prevent sensitive data from being committed.

## Core Agent Loop

### 1. Identify Modified Files
Run `git status --short` to see what has changed. Verify that the changes align with the task just completed.

### 2. Intelligent Staging
- **Selective Staging:** Do not blindly run `git add .`. Instead, stage only the files related to the task.
- **Safety Filter:** Explicitly check if any staged files match sensitive patterns (e.g., `.env`, `*.pem`, `secrets.json`). If found, UNSTAGE them and warn the user.
- **Commands:** Use `git add <file_path>` for each relevant file.

### 3. Generate Commit Message
Analyze the diff of the staged changes using `git diff --cached`. Generate a commit message following the **Conventional Commits** standard:
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Changes that do not affect the meaning of the code (white-space, formatting, etc)
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools and libraries

**Format:**
```
<type>(optional scope): <description>

[optional body]

[optional footer(s)]
```

### 4. Execute Commit
Run the commit command: `git commit -m "<message>"`.

## Workflow Example

1. **User:** "I'm done with the login logic, commit it."
2. **Agent:**
   - Runs `git status` -> `modified: src/auth/login.ts`.
   - Runs `git add src/auth/login.ts`.
   - Runs `git diff --cached` -> [analyzes changes].
   - **Commit Message:** `feat(auth): implement basic login validation and JWT generation`
   - Runs `git commit -m "feat(auth): implement basic login validation and JWT generation"`.
   - **Output:** "Successfully committed changes: feat(auth): implement basic login validation and JWT generation".

## Constraints
- **NEVER** use `--force` or `--no-verify`.
- **NEVER** commit files that contain API keys, secrets, or credentials.
- **NEVER** commit if there is a merge conflict.
- Always provide a summary of what was committed.
