# Architecture

## Architectural Principles

### Domain Logic Separate from React

Game rules, challenge evaluation, preview interpretation, and progression logic must live outside React components. React is responsible for presentation, interaction wiring, and page composition.

### Pure Challenge Evaluators

Each challenge type should have its own pure evaluator. Evaluation must be deterministic, easy to test, and free from UI concerns.

### Content Separate from UI

Mission definitions, zone data, and preview metadata must be authored as content. UI components should consume content, not define it.

### Encapsulated Persistence

Access to localStorage should be wrapped behind a storage service so persistence can be changed or extended later without rewriting UI or domain logic.

### Minimal Global State

Global state should only contain what truly needs to persist across pages:

- active zone
- active mission
- unlocked/completed mission state
- saved progress metadata

Local interaction state stays inside each feature.

## Planned Structure

```text
src/
  app/
  routes/
  pages/
  components/
  features/
  domain/
  content/
  services/
  types/
  assets/
  styles/
  test/
```

## Layer Responsibilities

### `app/`

App shell, providers, top-level composition.

### `routes/`

Route registration, navigation guards, route-level composition.

### `pages/`

Page-level screens such as home, zone, mission briefing, mission play, result, and zone completion.

### `components/`

Reusable presentational building blocks with narrow responsibilities.

### `features/`

Feature-oriented UI modules such as map, mission flow, and progress handling.

### `domain/`

Pure business logic:

- challenge evaluation
- progression rules
- preview transformations

### `content/`

Static authored content:

- zones
- missions
- preview metadata

### `services/`

Infrastructure adapters such as storage access.

### `types/`

Shared type definitions and domain contracts.

### `assets/`

Static media and visual resources.

### `styles/`

Global styles, design tokens, and app-level styling foundations.

### `test/`

Test utilities, fixtures, and shared test setup.

## Why This Architecture

This structure supports clean growth from the vertical slice without overengineering. It keeps the domain testable, the UI simple, the content maintainable, and the persistence replaceable. It also makes the project understandable to new contributors and AI tools without relying on hidden conversation context.
