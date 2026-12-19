# README — MathVisEngine (3D Graphics Engine)

A C++20 3D math visualization and rendering engine built on Vulkan and
SDL2.

![C++20](https://img.shields.io/badge/C%2B%2B-20-blue)
![Vulkan](https://img.shields.io/badge/Vulkan-1.3-red)
![License](https://img.shields.io/badge/license-TODO-yellow)

**Status: In Progress** — windowing, input, timer, Vulkan context
(validation + VMA) and a fully synchronized swapchain are implemented and
driven by an animated clear-color render loop (Vulkan 1.3 dynamic
rendering). Scene rendering (shaders/pipelines/meshes) is not yet started —
the honest status table is [plan.md](plan.md) §4.

## Key Capabilities (Verified in Source)

- **Platform Layer** (`engine/platform/`): Window management (`window.cpp`,
  SDL2 + Vulkan surface, resize flags), input handling (`input.cpp`),
  high-resolution timer (`timer.cpp`, FPS).
- **Vulkan Rendering Core** (`engine/render/`): `VulkanContext`
  initialization with validation layers (debug-gated) and physical-device
  selection, `Swapchain` management with format/present-mode selection,
  per-frame semaphores + fences (2 frames in flight), and recreate-on-
  resize — Vulkan Memory Allocator (VMA) integrated.
- **Core Utilities** (`engine/core/`): Logging (`spdlog` wrapper),
  assertions, shared types.
- **Build & Presets**: CMake 3.25+, `CMakePresets.json` (dev-debug /
  dev-release / release), `vcpkg.json` manifest, SPIR-V shader compilation
  (glslangValidator), `.clang-format`, warnings-as-errors.
- ⚠️ Known issue: `Application::GetSwapchainImage` re-queries all swapchain
  images per frame — fix planned ([roadmap.md](roadmap.md) §1).

## Architecture

```mermaid
flowchart LR
    App["src/main.cpp (Application)"] --> Platform["engine/platform (Window, Input, Timer)"]
    App --> Render["engine/render (VulkanContext, Swapchain)"]
    Platform --> Core["engine/core (Log, Assert, Types)"]
    Render --> Core
    Render --> Vulkan["Vulkan SDK + VMA + SDL2 + GLM"]
```

## Quick Start

### Prerequisites
- C++20 compiler, CMake 3.25+, Vulkan SDK, and `vcpkg` (`VCPKG_ROOT` set)

### Build
```powershell
cmake --preset dev-debug
cmake --build --preset dev-debug
```

Run: `build/dev-debug/bin/MathVisEngine` — a window with an animated
clear-color background; ESC exits.

## Documentation

| Document | Purpose |
|---|---|
| [plan.md](plan.md) | Objectives, scope, honest status table |
| [roadmap.md](roadmap.md) | Bug-fix → first render → math content → tooling |
| [changelog.md](changelog.md) | Version history (Keep a Changelog) |
| [spec-engine.md](spec-engine.md) | Vulkan context, swapchain, render loop |
| [spec-backend.md](spec-backend.md) | Modules, CMake, vcpkg |
| [spec-data.md](spec-data.md) | Vulkan resources & shaders |
| [spec-ux.md](spec-ux.md) | Window/interaction model |
| [spec-delivery.md](spec-delivery.md) | Build & release process |
| [spec-ci.md](spec-ci.md) | CI plan |
| [spec-errors.md](spec-errors.md) | Error handling |
| [spec-i18n.md](spec-i18n.md) | Localization posture |
| [spec-visual.md](spec-visual.md) | Presentation standards |
| [spec-start.md](spec-start.md) | Getting-started guide |
| [security.md](security.md) | Threat model (local app) |
| [privacy-policy.md](privacy-policy.md) | Data handling |
| [terms-of-service.md](terms-of-service.md) | Usage terms |
| [research-log.md](research-log.md) | Research sources & findings |
| [glossary.md](glossary.md) | Terminology |
| [decisions.md](decisions.md) | Architecture decision records |
| [commits.md](commits.md) | Commit conventions & history |
| [play-listing.md](play-listing.md) | Hands-on scenarios |

## Tech Stack
- C++20, Vulkan 1.3, SDL2, GLM, `spdlog`, Vulkan Memory Allocator,
  CMake 3.25+, vcpkg.

## License
No license file is currently present in this repository — tracked as a
maintainer decision in [commits.md](commits.md) §5.