# Inn Game — Product Requirements Document

## Vision

A pixel-based inn management game where the player runs a single inn on a city
street, serving adventurers heading into a nearby dungeon and survivors limping
back out. The game is a 30-day scored challenge that continues indefinitely after
the milestone.

---

## Player Fantasy

The player feels like a shrewd innkeeper who profits from the chaos of dungeon
life — not by swinging a sword, but by making sure every adventurer has a warm
bed and every survivor has a room to heal in. Success comes from smart upgrades,
the right staff hire, and reading the flow of the dungeon.

---

## Target Platform

- **v1:** Windows, Mac, Linux desktop — mouse and keyboard
- **v2:** Steam Deck — controller via gilrs
- **Stretch:** Browser via WASM

---

## Core Loop

```
Morning
  Dungeon activity determines how many guests arrive today
  Guests auto-assign to available rooms

Midday
  Staff fulfill guest needs (food, rest, healing)
  Staff skill determines fulfillment speed
  Unmet needs reduce guest satisfaction

Evening
  Adventurers depart for the dungeon
  Survivors return — some injured, stay multiple nights

Night
  Nightly charges applied to all guests
  Room condition degrades per occupied night
  Staff wages deducted
  Day advances
```

---

## Win / Loss

| Condition | Result |
|---|---|
| Gold reaches zero | Loss — inn closes |
| Reach day 30 | Milestone — scored and graded |
| After day 30 | Game continues indefinitely |

The day 30 milestone awards a grade based on gold and reputation. The game does
not end — this seeds future expansion (new city unlocks) without changing v1
scope.

---

## Scope

### In — v1

**The City**
- One street, fixed layout
- Four neighbor buildings with passive effects
  - Blacksmith → increases warrior-type adventurer arrivals
  - Apothecary → survivors heal faster
  - Guild Hall → steady baseline adventurer demand
  - Tavern → competes for non-adventurer guests, reduces footfall

**The Dungeon**
- One dungeon at the end of the street
- Difficulty increases every 5 days
- Higher difficulty → more adventurers → higher survivor ratio over time
- Early game: mostly adventurers; late game: mix of adventurers and survivors

**The Inn**
- Fixed location, cannot be moved
- Starts with 6 rooms
- Three room types: Bunk, Private, Suite
- Rooms auto-assign to arriving guests
- Room condition degrades each occupied night
- Rooms below condition threshold require repair (costs gold)

**Guests**
- Two types:
  - Adventurer: heading to dungeon, stays one night, standard rate
  - Survivor: returning from dungeon, stays until healed, premium rate
- Satisfaction tracked per guest
- Low satisfaction → bad reputation impact on departure

**Staff**
- Player (always present, base fulfillment)
- One hireable helper — Cook OR Cleaner, not both in v1
  - Cook: guests' needs met faster, higher satisfaction
  - Cleaner: rooms degrade slower, lower repair costs

**Economy**
- Gold in: nightly room charges, survivor premium
- Gold out: staff wages (daily), room repairs (on condition threshold)
- No other income or expense types in v1

**Progression**
- Day 30 milestone: score calculated, grade awarded (S / A / B / C / F)
- Game continues after day 30
- Reputation tracked — seeds v2 city unlock, not implemented in v1

### Out — v1 (explicitly deferred)

- Multiple cities or world map
- Second staff hire
- Supply chain (food, ale, linens)
- Named recurring guests
- Random events
- Guild rivalry mechanics
- Save / load
- Combat of any kind
- Crafting
- Controller input
- Steam publishing

---

## Vertical Slices

Each slice = domain logic proven by tests + rendering added after green.
A slice is not done until both are complete.

| Slice | Domain | Renders |
|---|---|---|
| 1 | Room struct, states, Inn struct | Room grid with state colors |
| 2 | Guest arrival, auto-assign, departure | Guest appears in room tile |
| 3 | Gold tracking, nightly charge, staff wages | HUD: gold, day counter |
| 4 | Survivor type, multi-night stay, healing rate | Room shows guest type |
| 5 | Dungeon difficulty, spawn rate, day cycle | Dungeon activity indicator |
| 6 | Room degradation, condition, repair cost | Condition visible on tile |
| 7 | Staff hire, role effect on fulfillment | Staff panel |
| 8 | Neighbor building passive effects | Street view with buildings |
| 9 | Day 30 milestone, score, grade calculation | Grade screen |
| 10 | Balance pass, number tuning, feel | Polish pass |

---

## Success Criteria

v1 is done when:

- A player can open the game cold and understand the loop within 2 minutes
- The 30-day run is completable with meaningful decisions at each stage
- Loss by gold-zero feels fair, not arbitrary
- The game runs at stable 60fps on a mid-range desktop
- All slices have passing test coverage in inn_domain
- Mouse and keyboard are the only required input devices

---

## Out of Scope Forever

- Combat
- Crafting
- Multiplayer
- Procedural city generation
- Any mechanic requiring the player to leave the inn screen in v1
