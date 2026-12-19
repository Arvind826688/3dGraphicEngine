# Spec — Visual (spec-visual)

Presentation standards for the engine and its docs.

## 1. Visual contract (current, traced)

| Element | Spec |
|---|---|
| Window | 1280×720, title "MathVis Engine", Vulkan surface |
| Clear color | animated: `b = 0.1`, `g = 0.1 + 0.05·sin t`, base `0.2 + 0.1·sin 0.7t` — a slow blue drift |
| Rendering | VK 1.3 dynamic rendering, loadOp CLEAR / storeOp STORE |
| Viewport/scissor | full swapchain extent, depth 0–1 |
| Present | FIFO (vsync=true), triple-buffer preference |

## 2. Code presentation standards

| Aspect | Standard |
|---|---|
| Formatting | `.clang-format` (committed) |
| Warnings | `-Werror`/`/WX` — zero-warning policy |
| Types | engine aliases (`u8/u32/f32/f64`) over raw builtins |
| Naming | `PascalCase` types, `camelCase` methods, `m_` members, `s_` statics |
| RAII | move-only resources; `Shutdown()` idempotent; destructor-invoked |

## 3. Documentation standards

- Mermaid diagrams match the module graph (README's, kept accurate).
- Statuses exactly: **Implemented (traced)**, **Planned**, **Proposed**,
  **Out of scope** — the clear-color loop is implemented; scene rendering
  is Planned ([plan.md](plan.md) §4).
- Kebab-case doc filenames; tables over prose for config catalogs.

## 4. Badges (README header)

| Badge | Source |
|---|---|
| C++20 / Vulkan 1.3 | static shields (verified versions) |
| CI | none exists — omitted until a workflow passes |
| License | TODO shield (honest — no LICENSE yet) |

## 5. Demo page (`demo.html`)

A standalone 10 KB HTML demo — treated as marketing/preview material, not
engine functionality; documented in the README as such.