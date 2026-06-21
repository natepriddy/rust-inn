# ADR-005: Auto-Assignment of Rooms

## Status
Accepted

## Date
2026-06-20

## Context
The player needs a way to get guests into rooms. Two models were considered:

**Manual assignment:** Player directly assigns each arriving guest to a room.
Strategic — the player optimizes room type vs guest type. Complex — requires
a drag/click assignment UI, hover states, selection management.

**Auto-assignment:** The simulation assigns rooms automatically on arrival.
Player focus shifts to upgrade decisions, staff hiring, and room type mix.
Simpler to implement. Fewer input dependencies.

Given that v1 targets mouse and keyboard with eventual controller support,
and that the primary learning goal is Rust (not UI complexity), manual
assignment introduces unnecessary UI complexity in v1.

## Decision
Auto-assign on arrival. Assignment algorithm owned by inn_domain.

**v1 algorithm:**
1. Filter rooms: condition > 0, unoccupied
2. Adventurers and Survivors both assigned to cheapest available room
3. If no rooms available: guest leaves, reputation -5

**Strategic depth preserved via:**
- Room type mix decisions (how many bunks vs suites to build)
- Upgrade decisions affect assignment outcomes
- Staff hiring affects how long rooms stay usable

## Consequences

**Positive:**
- No assignment UI needed in v1
- Controller-friendly by default (no drag/drop)
- Assignment algorithm is testable in inn_domain
- Player focus on meaningful strategic decisions

**Negative:**
- Removes tactical moment-to-moment decisions
- Algorithm may feel wrong in edge cases (survivor in suite)

## Upgrade Path (v2)
A "room preference" upgrade could allow survivors to be assigned to better
rooms automatically, adding strategic depth without manual assignment UI.
Manual override could be added as a late-game unlock, not a v1 requirement.
