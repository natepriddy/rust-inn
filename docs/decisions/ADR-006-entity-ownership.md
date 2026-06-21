# ADR-006: Entity Ownership Strategy

## Status
Accepted

## Date
2026-06-20

## Context
In a naive implementation, Inn would own a Vec<Room>, City would own Inn,
and World would own Vec<City>. This creates deeply nested ownership that
causes borrow checker pain when simulation systems need to mutate entities
across different parts of the tree simultaneously.

Example problem:
```rust
// This fails — can't borrow inn mutably while iterating guests
for guest in &self.city.inn.guests {
    self.city.inn.assign_room(guest);
}
```

At v1 scale (one city, six rooms) this is manageable with workarounds.
At v2 scale (multiple cities, concurrent simulation) it becomes
architecturally blocking.

## Decision
World owns all entities via HashMap. Relationships between entities use
newtype ID references, never direct ownership or Rust references.

```rust
struct World {
    cities:   HashMap<CityId,    City>,
    inns:     HashMap<InnId,     Inn>,
    rooms:    HashMap<RoomId,    Room>,
    guests:   HashMap<GuestId,   Guest>,
    staff:    HashMap<StaffId,   Staff>,
    dungeons: HashMap<DungeonId, Dungeon>,
}

// Inn references rooms by ID, does not own them
struct Inn {
    room_ids:  Vec<RoomId>,
    staff_ids: Vec<StaffId>,
}

// Room references occupant by ID, does not own them
struct Room {
    occupant: Option<GuestId>,
}
```

Systems borrow only the HashMaps they need:
```rust
fn tick_needs(
    guests: &mut HashMap<GuestId, Guest>,
    staff:  &HashMap<StaffId, Staff>,
) -> Vec<GameEvent> { ... }
// World is never borrowed as a whole
```

## Consequences

**Positive:**
- Clean borrow splitting — systems borrow only what they touch
- Natural path to simulation layers at scale
- Serialization friendly — plain data, no Rc/RefCell at data layer
- Multiple cities add entries to existing HashMaps, no structural change
- Consistent pattern across all entity relationships

**Negative:**
- Slightly more boilerplate than direct ownership in v1
- Lookups require passing World context or the relevant HashMap
- ID management (generation, recycling) is our responsibility

## ID Generation
v1: monotonic counter per entity type, stored in World.
No recycling in v1 — departed guests keep their ID, just removed from
the active HashMap. IDs are never reused within a session.

## Revisit Condition
If HashMap lookup overhead becomes measurable at scale, evaluate
generational arena (e.g. slotmap crate). Not a v1 concern.
