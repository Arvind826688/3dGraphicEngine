# MathVisEngine (3D Graphics Engine) — Project Plan

**MathVisEngine** — a C++20 3D math visualization and rendering engine built
on Vulkan and SDL2.

> **Status: In Progress (honest, per the README's own framing).** The
> foundation is real and well-built — SDL2 windowing/input/timer, a Vulkan
> context with validation layers and VMA, and a fully synchronized swapchain
> — driven by an animated clear-color render loop. There is **no scene
> rendering yet**: the shaders directory is empty, no meshes/pipelines
> exist, and the "visualization" purpose has zero content today. No CI, no
> LICENSE. [plan.md](plan.md) §4 marks every claim; [roadmap.md](roadmap.md)
> sequences the path from clear-color loop to actual math visualization.

---

## 1. Objectives

1. **Math visualization engine** ("3D Math Visualization Engine for
   educational videos" — the CMake project description): render curves,
   surfaces, vector fields, and transformations for educational video
   production.
2. **Modern rendering foundation**: Vulkan 1.3 (dynamic rendering), SDL2
   windowing, C++20, clean module boundaries.
3. **Production-grade tooling**: CMake presets, vcpkg manifest, clang-format,
   warning-as-error builds.

## 2. Scope

### In scope
- Platform layer: `Window` (SDL2 + Vulkan surface), `Input` (keyboard scan
  codes), `Timer` (high-res, FPS).
- Render core: `VulkanContext` (instance + validation + physical/logical
  device + VMA allocator), `Swapchain` (format/present-mode selection,
  image views, per-frame semaphores + fences, recreate-on-resize, 2 frames
  in flight).
- Core utilities: spdlog wrapper, assertions, shared types.
- Build: CMake 3.25 presets (dev-debug/dev-release/release), vcpkg deps
  (vulkan, sdl2, glm, spdlog, vulkan-memory-allocator; stb via FetchContent),
  SPIR-V shader compilation (glslangValidator), `.clang-format`.
- Application: `main.cpp` render loop — acquire → dynamic rendering (VK 1.3)
  → present, animated clear color, ESC exit, resize handling, FPS logging.

### Out of scope (explicitly)
- **Scene/content systems** — not yet designed (the vision, not the
  present).
- Full math-visualization feature set (curves/surfaces/fields) — the
  roadmap builds toward it; nothing exists today.
- Editor/UI tooling beyond logging.
- Cross-platform CI (planned; no workflows exist).

## 3. Architecture (as implemented)

```mermaid
flowchart LR
    App["src/main.cpp (Application)"] --> Platform["engine/platform (Window, Input, Timer)"]
    App --> Render["engine/render (VulkanContext, Swapchain)"]
    Platform --> Core["engine/core (Log, Assert, Types)"]
    Render --> Core
    Render --> Vulkan["Vulkan SDK + VMA + SDL2 + GLM"]
```

## 4. Requirements (traceable, honest)

| # | Requirement | Status | Evidence |
|---|---|---|---|
| FR-1 | SDL2 window with Vulkan surface + resize/minimized flags | Implemented (traced) | `engine/platform/window.cpp` |
| FR-2 | Keyboard input (scan-code query API) | Implemented (traced) | `engine/platform/input.cpp` |
| FR-3 | High-res timer (elapsed, FPS, tick) | Implemented (traced) | `engine/platform/timer.cpp` |
| FR-4 | Vulkan instance + validation layers (debug-only auto) + debug messenger | Implemented (traced) | `vulkan_context.cpp::DebugCallback`, `NDEBUG` gate |
| FR-5 | Physical device selection (prefer discrete GPU) + queues | Implemented (traced) | `SelectPhysicalDevice` |
| FR-6 | Logical device + VMA allocator | Implemented (traced) | `CreateLogicalDevice`, `CreateAllocator` |
| FR-7 | Swapchain: format/present-mode/extent selection, image views | Implemented (traced) | `swapchain.cpp` |
| FR-8 | Frame sync: image-available + render-finished semaphores, in-flight fences (2 frames) | Implemented (traced) | `swapchain.h` |
| FR-9 | Resize handling (recreate swapchain; OUT_OF_DATE/SUBOPTIMAL paths) | Implemented (traced) | `main.cpp::HandleResize` |
| FR-10 | VK 1.3 dynamic rendering (clear-color pass with animated color) | Implemented (traced) | `main.cpp::RenderFrame` |
| FR-11 | Command pool + per-frame command buffers | Implemented (traced) | `CreateCommandBuffers` |
| FR-12 | SPIR-V shader compilation step (glslangValidator) | Wired, **no shader sources** | `shaders/.gitkeep` empty |
| FR-13 | Actual scene rendering (meshes, pipelines, math objects) | **Missing** | no pipeline/mesh code |
| FR-14 | Swapchain image access for render passes | **Buggy** — `GetSwapchainImage` re-queries all images every frame (stack array of 8; breaks if imageCount > 8) | `main.cpp:268` |
| FR-15 | CI | **Missing** | no `.github/workflows` |
| FR-16 | LICENSE | **Missing** | `license: null` |

## 5. Milestones

| Milestone | Status |
|---|---|
| M1 — Platform layer (window/input/timer) | Implemented (traced) |
| M2 — Vulkan context + VMA | Implemented (traced) |
| M3 — Swapchain + frame sync + resize | Implemented (traced) |
| M4 — Clear-color render loop (VK 1.3 dynamic rendering) | Implemented (traced) |
| M5 — Fix swapchain-image access bug | **Planned** — [roadmap.md](roadmap.md) §1 |
| M6 — First pipeline + triangle (graphics basics) | **Planned** — [roadmap.md](roadmap.md) §2 |
| M7 — Math visualization content (curves/fields) | **Planned** — [roadmap.md](roadmap.md) §3 |
| M8 — CI + LICENSE | **Planned** — [roadmap.md](roadmap.md) §4 |

## 6. Risks & mitigations

| Risk | Mitigation |
|---|---|
| `GetSwapchainImage` stack-array re-query (correctness bug) | roadmap §1 — expose images/views from `Swapchain` (it already owns them) |
| `MAX_FRAMES_IN_FLIGHT = 2` vs swapchain image count mismatch patterns | standard sync objects already per-frame; roadmap §1 review |
| Shaders dir empty → build's shader step is a no-op | roadmap §2 adds real shader sources |
| No CI → nothing verifies the toolchain (Vulkan SDK + vcpkg is a heavy build) | roadmap §4 — start with a Linux software-rendering (lavapipe/lvp) job |
| No LICENSE | roadmap §4 owner decision |
| Duplicated `-Wall` line in CMake (cosmetic) | roadmap §1 cleanup |
| stb FetchContent at `master` (unpinned) | roadmap §4 pin a tag for reproducibility |