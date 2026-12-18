# MathVisEngine (3D Graphics Engine)

A C++20 3D math visualization and rendering engine built on Vulkan and SDL2.

**Status:** In Progress (core windowing, input, timer, and Vulkan swapchain/context implemented)

## Key Capabilities

- **Platform Layer** (`engine/platform/`): Window management (`window.cpp`), input handling (`input.cpp`), and high-resolution timer (`timer.cpp`).
- **Vulkan Rendering Core** (`engine/render/`): `VulkanContext` initialization with validation layers and `Swapchain` management using Vulkan Memory Allocator (VMA).
- **Core Utilities** (`engine/core/`): Logging (`spdlog` wrapper in `log.cpp`), assertions (`assert.h`), and shared types (`types.h`).
- **Build & Presets**: Configured with CMake 3.25+, `CMakePresets.json`, `vcpkg.json`, and `.clang-format`.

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
cmake --preset default
cmake --build --preset default
```

## Tech Stack
- C++20, Vulkan, SDL2, GLM, `spdlog`, Vulkan Memory Allocator (`vcpkg.json`), CMake.

## License
No license file is currently present in this repository.