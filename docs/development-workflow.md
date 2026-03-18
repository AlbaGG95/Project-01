# Development Workflow

## Branch Strategy

- `main` -> stable branch
- `dev` -> base development branch
- `feature/*` -> isolated work branches for new functionality

## Development Rules

- never work directly on `main`
- advance step by step
- validate console output before continuing
- keep commits small and clear
- use optimized prompts and reusable documentation
- verify each completed step before starting the next one

## Working Method

The project should be built in small, testable increments. Each new feature should be implemented only after its assumptions, contracts, and expected outputs are clear.

Recommended flow:

1. confirm the target change
2. implement the smallest viable increment
3. run the relevant verification
4. review outputs and errors
5. only then move to the next step

## Prompt Discipline

Prompt-driven collaboration should remain reproducible. Useful prompts, implementation prompts, and decision summaries should be preserved in the repository so future work does not depend on ephemeral chat context.
