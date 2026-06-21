# Inn Game — Claude Context

## What This Is

A pixel-based inn management game built in Rust. The player runs a single inn
on a city street, serving adventurers heading into a nearby dungeon and
survivors returning from it. The primary goal is learning Rust through a
vertical slice TDD approach. The game is the vehicle, not the destination.

---

## Key Decisions

Full ADRs in docs/decisions/. Summary:

| ADR | Decision |
|---|---|
| 001 | No ECS framework — hand-rolled structs and game loop |
| 002 | macroquad for rendering, PlayerAction enum for input abstraction |
| 003 | TDD first, render after tests green, one slice at a time |
| 004 | Three-crate workspace: inn_domain / inn_renderer / inn_game |
| 005 | Auto-assign rooms, no manual placement UI in v1 |
| 006 | World owns all entities via HashMap, relationships use newtype IDs |

---

## Current Slice

**Slice 1 — Room grid, room states, pixel render**

```
[ ] Room struct, RoomType, RoomState (inn_domain)
[ ] Inn struct with room_ids (inn_domain)
[ ] Unit tests passing
[ ] Integration tests passing
[ ] Room grid renders in inn_renderer
[ ] Wired in inn_game/main.rs
[ ] Committed
```

---

## Domain Language

Full definitions in docs/GLOSSARY.md. Quick reference:

- **Adventurer** — guest heading TO dungeon, stays 1 night
- **Survivor** — guest returning FROM dungeon, stays until healed
- **Condition** — room health 0–100, degrades per occupied night
- **Day** — core time unit, four phases: Morning / Midday / Evening / Night
- **Gold** — sole currency, zero = game over
- **Reputation** — inn standing 0–100, affects daily guest count

---

## Codebase Layout

```
crates/
  inn_domain/src/
    lib.rs              public API re-exports
    inn/
      mod.rs            Inn struct + impl
      rooms.rs          Room, RoomType, RoomState
      staff.rs          Staff, Role
    guest/
      mod.rs            Guest struct + impl
      needs.rs          Need, NeedType
      status.rs         GuestStatus enum
    dungeon/
      mod.rs            Dungeon struct
      spawner.rs        spawn logic
    world/
      mod.rs            World, City
      progression.rs    scoring, milestone
    simulation/
      mod.rs            tick, phase transitions
      events.rs         GameEvent enum
    error.rs            InnError enum
    ids.rs              RoomId, GuestId, StaffId newtypes
  inn_domain/tests/
    inn_tests.rs
    simulation_tests.rs

  inn_renderer/src/
    input.rs            PlayerAction enum, input translation
    renderer.rs         Renderer, draw_frame
    grid.rs             room tile drawing
    hud.rs              gold/day/rep display
    street.rs           neighbor buildings
    screens/grade.rs    day 30 milestone screen

  inn_game/src/
    main.rs             game loop, wires everything
```

---

## Hard Rules

- **inn_domain has zero external dependencies. Ever.**
- **No unwrap() in non-test code.** Use Result<T, InnError>.
- **No inheritance patterns.** Traits + composition only.
- **Tests before implementation.** No exceptions.
- **No .clone() to escape a borrow problem.** Fix the ownership design.
- **No magic numbers.** All GDD values live in constants.rs.
- **Relationships are IDs.** Never store direct references between entities.

---

## Rust Patterns in Use

**Newtype IDs**
```rust
struct RoomId(usize);   // not raw usize
```

**Enums carry data**
```rust
enum GuestStatus {
    Arriving,
    Sleeping(RoomId),
    Healing { hp: u8, nights_remaining: u8 },
    Departing { satisfaction: i32 },
}
```

**All fallible ops return Result**
```rust
fn check_in(&mut self, guest_id: GuestId) -> Result<RoomId, InnError>
```

**Systems return events, never mutate directly**
```rust
fn tick_needs(guests: &HashMap<..>, staff: &HashMap<..>) -> Vec<GameEvent>
```

---

## How to Help

- Suggest idiomatic Rust — call out C#/Java patterns disguised as Rust
- Remind me to write the test before the implementation
- Flag any dependency being added to inn_domain
- Prefer composition over inheritance in all suggestions
- Reference the GDD for numbers — never suggest hardcoded values
- Stay within the current slice scope unless explicitly asked to look ahead
- If I'm fighting the borrow checker, show me the idiomatic solution —
  don't suggest Rc/RefCell as a first resort

---

## Documents

| Doc | Purpose |
|---|---|
| docs/PRD.md | What we're building, scope, slices |
| docs/GDD.md | How it plays, all numbers and formulas |
| docs/ARD.md | How it's built, crate structure, patterns |
| docs/GLOSSARY.md | Canonical domain term definitions |
| docs/decisions/ | One ADR per non-obvious decision |
