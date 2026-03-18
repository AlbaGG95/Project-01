# Patchworld

Patchworld is a web-based educational game/application where the player learns programming by repairing a damaged digital world through interactive interface recovery challenges.

## Current Status

This repository currently contains project planning and product/design documentation for the vertical slice.

The application itself has not been scaffolded yet, so there is no `package.json`, no installable frontend, and no runnable local app at this stage.

## Planned Stack

- React
- Vite
- TypeScript
- Tailwind CSS
- React Router
- Context + `useReducer`
- `localStorage`
- Vitest
- React Testing Library
- Playwright

## Repository Structure

```text
docs/       Product, architecture, testing, and workflow documentation
planning/   Backlog, roadmap, and task breakdown
prompts/    Reusable prompts for future implementation work
```

## Prerequisites For Another Device

Install these tools before continuing development on a different machine:

1. Git
2. Node.js LTS
3. npm
4. A code editor such as Visual Studio Code

Notes:

- npm is included with Node.js.
- If you want to use the same terminal-oriented workflow, PowerShell is recommended on Windows.
- Playwright browsers will only be needed after the frontend project is created.

## Clone The Repository

```bash
git clone https://github.com/AlbaGG95/Project-01.git
cd Project-01
```

## Recommended Git Setup

If Git is not configured yet on the new device:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## Current Setup After Cloning

Right now there are no project dependencies to install because the repository is still in the documentation/design phase.

That means after cloning you can immediately open the folder and continue working on:

- documentation in `docs/`
- planning in `planning/`
- reusable prompts in `prompts/`

## When The Frontend Is Created

Once the React/Vite app is scaffolded in this repository, the expected setup on another device will be:

```bash
npm install
npx playwright install
npm run dev
```

These commands are not available yet because the application source code has not been added.

## Development Workflow

Branch strategy defined for the project:

- `main` -> stable branch
- `dev` -> base development branch
- `feature/*` -> isolated work branches

Recommended flow:

1. Pull the latest changes
2. Work from `dev` or a `feature/*` branch
3. Commit small, clear increments
4. Push changes back to GitHub regularly

## License

See the `LICENSE` file in the repository.
