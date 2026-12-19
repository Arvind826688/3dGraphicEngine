# Spec — Backend Services & Interfaces (spec-backend)

Modules, CMake, vcpkg, presets.

## 1. Module layout

| Module | CMake target | Contents |
|---|---|---|
| `engine/core` | `engine_core` | log (spdlog wrapper), assert, types |
| `engine/platform` | `engine_platform` | window (SDL2), input, timer |
| `engine/render` | `engine_render` | vulkan_context, swapchain |
| `src/main.cpp` | `MathVisEngine` | Application (the only consumer today) |

Each `engine/*` has its own `CMakeLists.txt` (library targets); the exe
links all three; include dir is `engine/`.

## 2. CMake contract (`CMakeLists.txt`, 3.25)

| Aspect | Value |
|---|---|
| Project | MathVisEngine 0.1.0 — "3D Math Visualization Engine for educational videos" |
| Standard | C++20 required, extensions off |
| Warnings | MSVC `/W4 /WX /permissive-`; else `-Wall -Wextra -Wpedantic -Werror` (line duplicated — roadmap §1.2) |
| Defines | NOMINMAX, WIN32_LEAN_AND_MEAN, GLM_ENABLE_EXPERIMENTAL, GLM_FORCE_CXX20 |
| Packages | Vulkan, SDL2 (CONFIG), glm (CONFIG), spdlog (CONFIG), VulkanMemoryAllocator (CONFIG) |
| FetchContent | stb @ `master` (unpinned — roadmap §4) |
| Shader step | glslangValidator glob → SPIR-V custom target (no-op; shaders empty) |
| Post-build | copy `shaders/` → binary dir |
| Output dirs | `bin/`, `lib/` under build dir |

## 3. Presets (`CMakePresets.json`, version 6)

| Preset | Type | Notes |
|---|---|---|
| base (hidden) | Ninja | compile-commands export |
| dev-debug | Debug | "validation and sanitizers" (per description) |
| dev-release | RelWithDebInfo | profiling |
| release | Release | optimized |

Build presets mirror the configure presets.

## 4. vcpkg manifest (`vcpkg.json`)

`mathvis-engine` 0.1.0 — deps: vulkan, sdl2, glm, spdlog,
vulkan-memory-allocator. Toolchain auto-set from `VCPKG_ROOT` when not
explicitly provided.

## 5. Public interfaces (headers)

| Header | Surface |
|---|---|
| `window.h` | `WindowConfig`, `Window` (Init/Shutdown/PollEvents/resize+minimized flags, move-only) |
| `input.h` | `Input::IsKeyPressed(SDL_Scancode)` |
| `timer.h` | `Timer` (Reset/Tick/GetElapsedTime(F)/GetFPS) |
| `vulkan_context.h` | `VulkanContextConfig`, `VulkanContext` (Init/Shutdown/WaitIdle/device+queue getters) |
| `swapchain.h` | `SwapchainConfig`, `Swapchain` (Init/Recreate/Shutdown/Acquire/Present/NextFrame + getters) |
| `log.h` | `InitLogging`, LOG_TRACE/DEBUG/INFO/WARN/ERROR |
| `assert.h` | engine assert macros |
| `types.h` | `u8/u16/u32/i32/f32/f64` aliases |

## 6. Dependencies & supply chain

| Dep | Version | Via |
|---|---|---|
| Vulkan | SDK | system + find_package |
| SDL2 | vcpkg | CONFIG |
| glm | vcpkg | CONFIG (currently unused in code — reserved for math) |
| spdlog | vcpkg | CONFIG |
| VulkanMemoryAllocator | vcpkg | CONFIG |
| stb | master | FetchContent (unpinned) |

## 7. Observability

spdlog console logging with severity routing from the Vulkan debug
callback; FPS logs every 2 s (DEBUG). No file logs, no metrics.