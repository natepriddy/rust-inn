# ADR-002: Renderer and Input Strategy

## Status
Accepted

## Date
2026-06-20

## Context
The game needs a window, a pixel drawing surface, and input handling.
Several options were evaluated:

- **minifb:** Minimal pixel buffer. No controller support. Known Wayland/
  Gamescope compatibility issues (relevant for Steam Deck, a v2 target).
- **SDL2:** Battle-tested C bindings. Controller support built in. More
  setup overhead. Cross-platform.
- **macroquad:** Pure Rust. Simple API. Controller support via gilrs
  integration. WASM capable. Active maintenance.
- **winit + pixels:** Most correct, most setup. Raw window + GPU-backed
  pixel buffer. Overkill for v1.

Controller support (Steam Deck) is explicitly a v2 concern. v1 targets
desktop mouse and keyboard only. However, the input architecture must not
make adding controller support expensive later.

## Decision

**Renderer:** macroquad  
**Input v1:** macroquad keyboard + mouse  
**Input v2:** gilrs added to inn_renderer for controller support  
**Input abstraction:** PlayerAction enum in inn_renderer/src/input.rs

All game logic receives PlayerAction values. No system in inn_domain or
inn_game ever references a keyboard key or mouse button directly.

## Consequences

**Positive:**
- macroquad is simple enough to not distract from Rust learning
- PlayerAction abstraction makes controller support a one-file addition
- WASM support available with no code changes (stretch goal)
- inn_domain has zero renderer dependencies — enforced by Cargo

**Negative:**
- macroquad is an external dependency (unavoidable for windowing)
- gilrs will be a second dependency when controller support is added
- macroquad's pixel-level API is less ergonomic than higher-level engines

## Controller Addition Plan (v2)
1. Add gilrs to inn_renderer/Cargo.toml
2. Add controller branch to input::collect_actions()
3. UI pass to verify all actions reachable without mouse
4. No other files change
