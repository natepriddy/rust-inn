# Inn Game — Game Design Document

## Core Numbers

These are tuning values. They will change during Slice 10 balance pass.
All formulas are defined here. Implementation must reference GDD not hardcode.

---

## Time

| Unit | Definition |
|---|---|
| Day | Core simulation unit. One day = one full loop. |
| Phase | Morning / Midday / Evening / Night. Four phases per day. |
| Tick | One update cycle. Multiple ticks per phase. |

---

## Room Types

| Type | Nightly Rate | Capacity | Condition Loss / Night | Repair Cost Formula |
|---|---|---|---|---|
| Bunk | 5g | 1 guest | 15 | (100 - condition) × 1g |
| Private | 12g | 1 guest | 10 | (100 - condition) × 2g |
| Suite | 25g | 1 guest | 7 | (100 - condition) × 3g |

**Condition rules:**
- All rooms start at condition 100
- Condition degrades each night the room is occupied
- At condition ≤ 30 → repair prompt shown, room flagged
- At condition 0 → room unusable, no guests assigned
- Repair restores condition to 100

---

## Guest Types

### Adventurer
- Origin: Guild Hall / street traffic
- Stay: exactly 1 night
- Needs: Rest, Food
- Base rate: room nightly rate
- Satisfaction decay: 10 per unmet need per phase
- Departure: morning after arrival

### Survivor
- Origin: Dungeon exit
- Stay: until healed (see healing formula)
- Needs: Rest, Food, Healing
- Rate: room nightly rate × 1.5 (premium, rounded up)
- Satisfaction decay: 15 per unmet need per phase
- Departure: morning after fully healed

**Survivor healing formula:**
```
base_healing_rate   = 25 hp per night
apothecary_bonus    = +10 hp per night if Apothecary neighbor present
cook_bonus          = +5 hp per night if Cook on staff
starting_hp         = 100 - (dungeon_difficulty × 5), min 10
nights_to_heal      = ceil(starting_hp / total_healing_rate)
```

---

## Dungeon

| Day Range | Difficulty | Adventurers / Day | Survivor Ratio |
|---|---|---|---|
| 1–5 | 1 | 2–3 | 10% |
| 6–10 | 2 | 3–4 | 20% |
| 11–15 | 3 | 4–5 | 30% |
| 16–20 | 4 | 5–6 | 40% |
| 21–25 | 5 | 6–7 | 50% |
| 26–30 | 6 | 7–8 | 55% |
| 30+ | 7 | 8–10 | 60% |

Adventurer count is a random value within the range, rolled each morning.
Survivor ratio is applied to returning parties (not same-day arrivals).

---

## Staff

### Player (always present)
- Fulfillment rate: 1 need per phase
- No wage

### Cook
- Wage: 8g per day
- Effect: fulfillment rate +2 needs per phase (total 3)
- Healing bonus: +5 hp per night for survivors
- Hire cost: 20g (one-time)

### Cleaner
- Wage: 6g per day
- Effect: condition loss per night reduced by 5 for all rooms
- Hire cost: 15g (one-time)

**Staff rule:** Only one hire slot in v1. Firing costs nothing. Rehiring costs
the one-time hire cost again.

---

## Neighbor Buildings

### Blacksmith (passive)
- Increases warrior-type adventurer arrivals by 20%
- Warriors have higher gold, pay suite rate even in bunk
- No implementation cost — baked into spawn weights

### Apothecary (passive)
- Survivor healing rate +10 hp per night
- Stacks with Cook bonus

### Guild Hall (passive)
- Guarantees minimum 2 adventurers per day regardless of dungeon roll
- Prevents complete dead days early game

### Tavern (passive, negative)
- Reduces non-adventurer footfall by 1 guest per day
- In v1 all guests are adventurers or survivors so effect is minimal
- Placeholder for v2 merchant guest type

---

## Economy Formulas

**Daily gold in:**
```
gold_in = sum of (room_rate × nights_stayed) for all departing guests
```

**Daily gold out:**
```
gold_out = staff_wages + sum of repair_costs_triggered
```

**Net per day:**
```
net = gold_in - gold_out
```

**Starting gold:** 50g

**Loss condition:** gold < 0 at end of any night phase

---

## Satisfaction and Reputation

**Guest satisfaction:**
- Starts at 100 on arrival
- Decays 10–15 per unmet need per phase
- Boosted +10 if room condition > 80 on arrival
- Final satisfaction recorded on departure

**Inn reputation:**
```
reputation += (final_satisfaction - 50) / 10   on each departure
// positive departure = +reputation
// negative departure = -reputation
reputation clamped: 0 to 100
```

**Reputation effects (v1, passive only):**
- Reputation > 70: +1 adventurer per day (word of mouth)
- Reputation < 30: -1 adventurer per day (bad word of mouth)

---

## Day 30 Milestone Score

```
score = gold + (reputation × 10) + (days_survived × 5)
```

| Grade | Score |
|---|---|
| S | 1500+ |
| A | 1000–1499 |
| B | 600–999 |
| C | 300–599 |
| F | 0–299 |

Grade screen shown at end of day 30. Game continues after dismissal.

---

## Room Assignment Algorithm

Auto-assign on guest arrival:

```
1. Filter rooms: condition > 0, unoccupied
2. If Adventurer:  assign cheapest available room
3. If Survivor:    assign cheapest available room
                   (suite preference is a v2 upgrade)
4. If no rooms available: guest leaves
                          reputation -5 (turned away penalty)
```

---

## Difficulty Tuning Targets

These are the intended player experience benchmarks:

| Days | Target State |
|---|---|
| 1–5 | Player is comfortable, learning the loop, gold positive |
| 6–15 | First real decisions: repair vs save, hire vs not |
| 16–25 | Survivors straining capacity, rooms cycling fast |
| 26–30 | Sustained pressure, no slack, every room matters |
| 30+ | Stable chaos — player is in control but never coasting |
