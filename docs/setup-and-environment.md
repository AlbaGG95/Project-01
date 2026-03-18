# Setup And Environment Guide

This guide defines how to prepare and use this repository from any device with a consistent workflow.

## 1. Environment Requirements

- Node.js: use an LTS release (recommended: Node.js 22 LTS)
- Git: required
- Visual Studio Code: recommended editor
- Recommended shell: Git Bash (do not use PowerShell for npm workflow)

## 2. Known Issues And Fixes

### PowerShell ExecutionPolicy

In some Windows setups, PowerShell blocks script execution and commands like `npm`, `npx`, and `pnpm` fail because they resolve to `.ps1` wrappers.

Use one of these options:

- Preferred: run commands in Git Bash
- Alternative: use `npm.cmd`, `npx.cmd`, and `pnpm.cmd` in PowerShell

### Node Non-LTS Versions

Non-LTS Node versions may work, but can introduce compatibility differences.

- Recommendation: use Node.js LTS
- Not a hard blocker for documentation-only phases

### Python (Optional)

Python is not required for the current vertical slice setup phase.

## 3. Bootstrapping From Zero

Run these commands:

```bash
git clone https://github.com/AlbaGG95/Project-01.git
cd Project-01
git checkout dev
git pull
```

## 4. Mandatory Git Workflow

- Do not work directly on `main`
- Use `dev` as the base development branch
- Use `feature/*` branches for isolated implementation work

Example flow:

```bash
git checkout dev
git pull
git checkout -b feature/name-of-feature
```

## 5. Development Workflow For This Project

Work in small, validated steps:

1. Define the exact change for the current step.
2. Execute only that step.
3. Validate console output before moving on.
4. Use optimized prompts and reusable documentation for reproducible work.
5. Commit after each correct step.
6. Do not continue while errors are unresolved.

## 6. Multi-Device Notes

- Always run `git pull` before starting work.
- Always verify active branch is `dev` before editing.
- Never assume local state is current.
- Avoid conflicts by never developing directly on `main`.
