# Vertical Slice Spec

## Overview

The vertical slice is the first fully playable and testable product cut. It validates the core gameplay loop, the learning format, the preview system, and the project architecture without introducing unnecessary complexity.

## Initial Zone

### Terminal de Arranque

The first zone is a small damaged startup terminal that controls access to the surrounding digital district. It is visually compact, easy to understand, and ideal for demonstrating structure, style, and behavior in a single coherent object.

Narratively, the player restores the terminal in three steps:

1. rebuild its structure
2. restore visual clarity
3. reactivate system interaction

## Missions

### HTML Mission

**Theme:** reconstruir estructura del panel

The player repairs the structural layout of the terminal by assigning correct semantic roles to fixed slots in a controlled template. The mission teaches that HTML organizes content and gives meaning to interface parts.

### CSS Mission

**Theme:** mejorar claridad visual del panel

The player adjusts layout and styling through controlled options. The mission teaches that CSS affects readability, hierarchy, spacing, and visual state without changing content structure.

### JavaScript Mission

**Theme:** reactivar interacción del sistema

The player repairs a broken interaction through a safe internal state simulation. The mission teaches event-driven behavior, state transitions, and visible UI updates.

## Safe Preview System

The preview system is intentionally constrained.

### HTML Preview

- uses controlled nodes and slots
- renders only allowed structures
- never injects arbitrary HTML

### CSS Preview

- applies approved classes or style tokens
- switches among predefined visual states
- never accepts raw CSS input

### JavaScript Preview

- uses internal state transitions
- simulates behavior through predefined actions
- never runs user-provided JavaScript

## Gameplay Loop

The core loop of the vertical slice is:

zone -> briefing -> reto -> resultado -> desbloqueo

This loop must be visible, understandable, and persistent through local progress storage.
