# ADR-004: Cargo Workspace Structure

## Status
Accepted

## Date
2026-06-20

## Context
The project needs a structure that enforces the dependency rule
(domain has no renderer dependencies), enables independent testing of
game logic, and scales cleanly to multiple cities and simulation complexity
in future versions.

Options considered:
- **Single crate:** Simple, but no enforced boundaries. Renderer and domain
  can bleed together. Everything recompiles on any change.
- **Two crates (domain + app):** Cleaner, but rendering and game loop
  concerns mix in the app crate.
- **Three crates (domain + renderer + game):** Clean separation. Cargo
  enforces the dependency rule. Each crate has a single responsibility.

## Decision
Three-crate Cargo workspace:

```
inn_domain    pure logic, zero dependencies
inn_renderer  rendering + input, depends on inn_domain + macroquad
inn_game      binary, depends on inn_domain + inn_renderer
```

## Crate Responsibilities

**inn_domain**
Game rules, entities, simulation logic. The game design lives here.
Cargo manifest has no [dependencies] section. Ever.

**inn_renderer**
Everything the player sees and how they interact. Reads domain state.
Never mutates domain state directly.

**inn_game**
The game loop. Owns the World. Receives PlayerActions from renderer.
Applies mutations. Calls draw_frame. The only place with full access.

## Consequences

**Positive:**
- inn_domain can be tested with `cargo test -p inn_domain` in isolation
- Cargo enforces dependency rule at compile time — not a convention
- inn_renderer and inn_game changes never require inn_domain recompile
- Clean separation mirrors the TDD slice workflow
- Future: simulation server could use inn_domain with no renderer

**Negative:**
- More Cargo.toml files to maintain
- Path dependencies require keeping relative paths correct
- Slightly more ceremony for simple cross-crate type sharing

## Daily Commands
```bash
cargo test -p inn_domain        # test domain in isolation
cargo test                      # full suite
cargo run -p inn_game           # run the game
cargo build                     # build all crates
cargo watch -x "test -p inn_domain"  # watch mode during TDD
```
