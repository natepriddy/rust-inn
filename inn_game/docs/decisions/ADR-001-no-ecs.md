# ADR-001: No ECS Framework

## Status
Accepted

## Date
2026-06-20

## Context
This is a Rust learning project. ECS frameworks (primarily Bevy) are the
dominant choice for Rust game development. Bevy's architecture uses proc
macros, system queries, and a plugin model that abstracts Rust's ownership
patterns behind framework magic.

For an experienced engineer learning Rust, these abstractions would obscure
the borrow checker, ownership, and lifetime lessons that are the primary
learning goals of this project.

## Decision
No ECS framework. Hand-rolled structs, enums, and a manual game loop.
World owns all entities via HashMaps. Systems are plain functions.

## Consequences

**Positive:**
- Ownership and borrow checker lessons surface immediately and directly
- Errors are in our code, not the framework
- No framework version churn or breaking API changes
- Simpler mental model — what you write is what runs
- Easier to reason about simulation state

**Negative:**
- More boilerplate for entity management
- No built-in parallelism (not needed at this scale)
- Will hit borrow checker walls faster (this is the point)
- May want to revisit if the project grows past ~10 cities

## Revisit Condition
If managing cross-entity relationships in simulation becomes unworkable at
scale (post v2), evaluate Bevy ECS for the simulation layer only, keeping
inn_domain pure.
