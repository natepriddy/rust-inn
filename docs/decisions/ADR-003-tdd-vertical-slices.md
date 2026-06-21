# ADR-003: TDD with Vertical Slices

## Status
Accepted

## Date
2026-06-20

## Context
This is a learning project. Two risks exist simultaneously:

1. Writing untested code that is hard to refactor as Rust patterns clarify
2. Writing domain logic that is never visually validated, losing motivation

Pure TDD (logic only) solves risk 1 but loses momentum.
Pure visual development solves risk 2 but produces untested, fragile code.

## Decision
Vertical slice model: each slice proves domain logic with tests first,
then adds a thin rendering layer to make it visible.

**Slice sequence (non-negotiable):**
1. Write failing test (red)
2. Write minimum implementation to pass (green)
3. Refactor if needed
4. Add rendering in inn_renderer (only after green)
5. Wire in inn_game/main.rs
6. Commit — slice is done

**Rules:**
- No rendering code written for a slice until domain tests are green
- No slice started until previous slice is committed
- No test written after its implementation
- unwrap() permitted in test code only

## Consequences

**Positive:**
- Borrow checker lessons surface in test code before game loop complexity
- Always have a runnable, visually checkable state
- Each commit is a meaningful milestone
- Motivation maintained through visible progress
- Domain logic is independently verifiable without running the game

**Negative:**
- Slower initial progress than writing the game directly
- Rendering sometimes reveals domain design flaws requiring test updates
- Discipline required — easy to skip tests when momentum is high

## Test Placement
- Unit tests: colocated in the same file as the implementation
- Integration tests: inn_domain/tests/ directory
- No tests in inn_renderer (rendering not unit tested in v1)
