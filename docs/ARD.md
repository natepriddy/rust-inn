# Inn Game — Architecture Reference Document

## Overview

Inn Game is a Rust learning project structured as a pixel-based inn management
game. The architecture prioritizes idiomatic Rust patterns, clean module
boundaries, and a TDD-first development workflow. The game is the vehicle;
learning Rust ownership and type system patterns is the goal.

---

## Workspace Structure

```
inn_game/                        ← Cargo workspace root
  Cargo.toml                     ← workspace manifest, no code
  CLAUDE.md                      ← AI assistant context
  .cursorrules                   ← Cursor coding assistant rules
  .gitignore

  docs/
    PRD.md
    GDD.md
    ARD.md                       ← this document
    GLOSSARY.md
    decisions/
      ADR-001-no-ecs.md
      ADR-002-renderer-input.md
      ADR-003-tdd-vertical-slices.md
      ADR-004-workspace-structure.md
      ADR-005-auto-assign-rooms.md
      ADR-006-entity-ownership.md

  crates/
    inn_domain/                  ← pure game logic, zero dependencies
      Cargo.toml
      src/
        lib.rs                   ← public API surface, re-exports
        inn/
          mod.rs                 ← Inn struct, impl
          rooms.rs               ← Room, RoomType, RoomState
          staff.rs               ← Staff, Role
        guest/
          mod.rs                 ← Guest struct, impl
          needs.rs               ← Need, NeedType
          status.rs              ← GuestStatus enum
        dungeon/
          mod.rs                 ← Dungeon struct
          spawner.rs             ← guest spawn logic
        world/
          mod.rs                 ← World, City
          progression.rs         ← day 30 milestone, scoring
        simulation/
          mod.rs                 ← tick, phase transitions
          events.rs              ← GameEvent enum
        error.rs                 ← InnError enum (all error types)
        ids.rs                   ← RoomId, GuestId, StaffId newtypes
      tests/
        inn_tests.rs             ← integration tests, public API only
        simulation_tests.rs

    inn_renderer/                ← rendering + input, depends on inn_domain
      Cargo.toml
      src/
        lib.rs
        input.rs                 ← PlayerAction enum, input translation
        renderer.rs              ← Renderer struct, draw_frame
        grid.rs                  ← room tile drawing
        hud.rs                   ← gold, day, reputation display
        street.rs                ← neighbor buildings backdrop
        screens/
          mod.rs
          grade.rs               ← day 30 milestone screen

    inn_game/                    ← binary entry point
      Cargo.toml
      src/
        main.rs                  ← game loop, wires domain + renderer
```

---

## Crate Responsibilities

### inn_domain
- All game logic, rules, formulas
- Zero external dependencies — enforced by Cargo manifest
- Fully covered by unit and integration tests
- Never imports inn_renderer or inn_game
- Exposes clean public API via lib.rs re-exports

### inn_renderer
- Rendering and input only
- Reads inn_domain types, never mutates game state directly
- Translates raw input to PlayerAction enum
- Passes PlayerActions up to inn_game for dispatch
- Dependencies: inn_domain, macroquad

### inn_game
- Game loop ownership
- Wires PlayerActions from renderer to domain mutations
- The only place that mutates World and calls draw_frame
- Dependencies: inn_domain, inn_renderer

---

## Dependency Rule

```
inn_domain    →  nothing
inn_renderer  →  inn_domain, macroquad
inn_game      →  inn_domain, inn_renderer

inn_domain must never import macroquad or inn_renderer.
Cargo enforces this — any violation is a compile error.
```

---

## Entity Ownership Model

All entities are owned by World via HashMap. Relationships between entities
use ID references (newtypes over usize), never direct ownership or Rust
references across structs.

```rust
// World is the single owner of all entities
struct World {
    cities:   HashMap<CityId,    City>,
    inns:     HashMap<InnId,     Inn>,
    rooms:    HashMap<RoomId,    Room>,
    guests:   HashMap<GuestId,   Guest>,
    staff:    HashMap<StaffId,   Staff>,
    dungeons: HashMap<DungeonId, Dungeon>,
    day:      u32,
    gold:     i64,
}

// Relationships are IDs, not references
struct Inn {
    room_ids:  Vec<RoomId>,
    staff_ids: Vec<StaffId>,
}

struct Room {
    occupant: Option<GuestId>,
}
```

This pattern enables clean borrow splitting in simulation systems — systems
borrow only the HashMaps they need, not World as a whole.

---

## Simulation Architecture

Systems are pure functions. They take borrowed slices of World data and return
GameEvents. They never call each other directly.

```
Morning phase:
  spawn_system(dungeon, neighbors) → Vec<GameEvent>

Midday phase:
  needs_system(guests, staff)      → Vec<GameEvent>

Evening phase:
  dungeon_system(dungeon, parties) → Vec<GameEvent>

Night phase:
  charge_system(rooms, guests)     → Vec<GameEvent>
  degrade_system(rooms)            → Vec<GameEvent>
  wages_system(staff, gold)        → Vec<GameEvent>
  advance_day_system(world)        → Vec<GameEvent>
```

inn_game collects all events and applies state mutations after each phase.
Systems never mutate — they only observe and produce events.

---

## Input Architecture

Input is abstracted behind a PlayerAction enum. The game loop never knows
what device triggered an action.

```
Raw input (macroquad)
  ↓
input::collect_actions()
  ↓
Vec<PlayerAction>
  ↓
main.rs dispatch
  ↓
World mutation
```

Controller support (v2) requires only changes to collect_actions() in
inn_renderer/src/input.rs. No inn_domain changes. No main.rs changes.

---

## Test Strategy

| Test Type | Location | Scope |
|---|---|---|
| Unit tests | Same file as implementation | Private + public, single struct |
| Integration tests | inn_domain/tests/ | Public API only, cross-module |
| No tests | inn_renderer | Rendering not unit tested in v1 |

**TDD rule:** Tests are written before implementation. No exceptions.
A slice is not started until the first failing test exists.
A slice is not done until all tests pass and rendering is complete.

**Coverage target:** All public functions in inn_domain have at least one test.
All error paths have at least one test.

---

## Vertical Slice Rule

Each slice follows this exact sequence:

```
1. Write failing tests (red)
2. Write minimum implementation to pass (green)
3. Refactor if needed (refactor)
4. Add rendering in inn_renderer
5. Wire in inn_game/main.rs
6. Commit
```

No rendering code is written for a slice until its domain tests are green.
No slice is started until the previous slice is committed.

---

## Key Rust Patterns in Use

**Newtype IDs**
`RoomId(usize)` not `usize`. Prevents passing wrong ID to wrong function.
Derive: Debug, Clone, Copy, PartialEq, Eq, Hash.

**Error enum**
Single `InnError` enum in error.rs. All fallible functions return
`Result<T, InnError>`. No unwrap() in non-test code.

**Enums carry data**
`GuestStatus::Healing { hp: u8, nights_remaining: u8 }` not separate fields.
`RoomState::Occupied(GuestId)` not a boolean + optional ID.

**Event-driven simulation**
Systems return `Vec<GameEvent>`. Caller applies mutations.
No system calls another system directly.

**pub(crate) visibility**
Fields needed across modules within inn_domain use pub(crate).
Fields not needed outside their module are private.
Only the public API surface uses pub.

---

## Constants

All GDD numbers live in inn_domain/src/constants.rs (added Slice 3).
No magic numbers in implementation files.

```rust
pub const STARTING_GOLD: i64 = 50;
pub const BUNK_NIGHTLY_RATE: i64 = 5;
pub const PRIVATE_NIGHTLY_RATE: i64 = 12;
pub const SUITE_NIGHTLY_RATE: i64 = 25;
pub const SURVIVOR_RATE_MULTIPLIER: f32 = 1.5;
pub const ROOM_START_CONDITION: u8 = 100;
pub const ROOM_REPAIR_THRESHOLD: u8 = 30;
pub const DUNGEON_DIFFICULTY_STEP_DAYS: u32 = 5;
pub const MILESTONE_DAY: u32 = 30;
// ... all GDD numbers
```

---

## Future Considerations

These are not v1 scope but the architecture must not close the door on them.

- **Multiple cities:** World already uses HashMaps keyed by CityId. Adding
  cities is additive, no structural change.
- **Save/load:** Structs contain no function pointers or Rc/RefCell at the
  data layer. serde derives can be added when needed.
- **Controller input:** Isolated to collect_actions() in inn_renderer.
- **Simulation budget:** SimulationPriority per city can be added to World
  without breaking existing systems.
- **WASM:** macroquad supports wasm32-unknown-unknown. No architectural
  changes required.
