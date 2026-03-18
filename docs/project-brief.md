# Project Brief

## Product Vision

Patchworld is a learning experience designed to make programming feel interactive, visual, and meaningful. Instead of presenting isolated quizzes, the product teaches programming by placing the player inside a damaged digital world that can only be repaired through code-related reasoning.

## Game Concept

The player acts as a system repair specialist restoring broken interfaces, signals, and control panels. Each mission focuses on one clear learning objective and one primary interaction. Progress is expressed through visible repair of a digital environment rather than abstract score systems.

## Educational Goal

The initial learning focus is frontend fundamentals:

- HTML structure and semantics
- CSS styling and visual hierarchy
- JavaScript basics for UI behavior

The long-term objective is to support progression toward junior full stack understanding, but the project starts with a tightly scoped web-only learning slice.

## Value Proposition

Patchworld aims to stand out by combining:

- real programming concepts
- visual feedback tied to interface repair
- short, controlled missions
- a safe preview system with no arbitrary code execution
- clean progression through meaningful interaction

## Vertical Slice Scope

The first deliverable is a single-zone vertical slice composed of:

- one small introductory zone
- three missions
- one HTML mission
- one CSS mission
- one JavaScript basic mission
- one zone completion screen
- simple local progress persistence

It intentionally excludes backend, auth, cloud sync, rewards systems, free-form code editing, and any unsafe execution model.

## Design Philosophy

The project is built around clarity, maintainability, and validation of the core product loop before expansion. The first implementation should prove that the game loop, learning value, preview system, and architecture are all viable.

## Project Principles

### Clean Architecture

Domain rules should stay isolated from rendering and UI orchestration. The project should grow through stable modules and explicit contracts, not through ad hoc coupling.

### Domain/UI Separation

React components present information and capture interaction, but domain evaluation, progress rules, and content interpretation must stay outside components.

### Learning Through Interaction

Every mission should teach through doing. The player should change something, observe the result, and understand why that result matters.

### Safe Visual Preview

Previews must be controlled and deterministic:

- HTML through allowed structures and slots
- CSS through approved style tokens
- JavaScript through internal state simulation

No `eval`, no arbitrary code execution, and no free-form sandboxing in the vertical slice.
