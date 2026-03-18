# Testing Strategy

## Overview

Testing in the vertical slice focuses on stability of domain rules, progression logic, persistence, and the main user journeys. The goal is confidence, not test volume for its own sake.

## Unit Tests

Unit tests should cover:

- challenge evaluators
- progression rules
- persistence logic

### Challenge Evaluators

Each evaluator must be tested independently:

- HTML evaluator
- CSS evaluator
- JavaScript evaluator

### Progression

The project should test:

- mission availability resolution
- mission completion transitions
- zone completion logic

### Persistence

The storage layer should test:

- saving progress
- loading progress
- invalid data fallback
- version handling if needed

## Integration Tests

Integration tests should focus on:

- main pages
- mission flow
- challenge runners
- progress rehydration

Key targets:

- home page behavior with and without saved progress
- zone page mission states
- mission briefing page gating
- mission play page rendering the correct challenge runner
- result page feedback behavior

## E2E Tests

The first smoke flows should cover:

- completing the first mission
- completing the zone
- continuing from saved progress

These tests should validate the product loop from a user perspective, not implementation details.

## Out of Scope for Now

The following should not be prioritized yet:

- visual regression suites
- large snapshot coverage
- exhaustive copy testing
- multi-browser matrix beyond practical smoke validation
- performance micro-benchmarks
