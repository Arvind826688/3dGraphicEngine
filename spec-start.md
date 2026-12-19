# Spec — Getting Started (spec-start)

Zero to a running engine, then contributing.

## 1. Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Compiler | C++20 (MSVC 2022 / GCC 13+ / Clang 16+) | warnings-as-errors enforced |
| CMake | 3.25+ | presets require it |
| Ninja | (preset generator) | or override generator |
| Vulkan SDK | runtime + loader | validation layers for dev builds |
| vcpkg | with `VCPKG_ROOT` set | manifest-mode deps auto-install |

## 2. Build (preset flow)

```powershell
cmake --preset dev-debug        # configure (Ninja, Debug)
cmake --build --preset dev-debug
# or:
cmake --preset release
cmake --build --preset release
```

Presets: `dev-debug` (Debug + validation), `dev-release` (RelWithDebInfo for
profiling), `release` (optimized). vcpkg installs sdl2/vulkan/glm/spdlog/
vulkan-memory-allocator automatically from `vcpkg.json`; stb is fetched
from GitHub (unpinned `master` — roadmap §4).

Binary: `build/<preset>/bin/MathVisEngine`.

## 3. Run

```
MathVisEngine
```

Expected: a 1280×720 window with a slowly animated clear-color background
(VK 1.3 dynamic rendering), FPS logged every 2 s at DEBUG level, ESC to
quit. Resize works (swapchain recreate); minimizing skips rendering.

## 4. Project sketch

```
CMakeLists.txt / CMakePresets.json / vcpkg.json / .clang-format
engine/
  core/     log (spdlog), assert, types
  platform/ window (SDL2+Vk surface), input, timer
  render/   vulkan_context (instance/device/VMA), swapchain (sync objects)
shaders/    (empty — .gitkeep; SPIR-V step waits for sources)
src/main.cpp  (Application: init → loop → shutdown)
demo.html     (standalone web demo page)
```

## 5. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `find_package(Vulkan REQUIRED)` fails | SDK missing / no loader | install Vulkan SDK; ensure `VULKAN_SDK` env |
| vcpkg deps fail to resolve | `VCPKG_ROOT` unset | set it; or pass `-DCMAKE_TOOLCHAIN_FILE=...` explicitly |
| Preset not found | CMake < 3.25 | upgrade CMake (presets v6) |
| Validation errors at startup | driver/layer mismatch | install SDK's validation layer; check `vkconfig` |
| Build fails with `-Werror` | warnings treated as errors (by design) | fix the warning; do not lower flags |
| Black window / crash on acquire | the known `GetSwapchainImage` bug pattern | roadmap §1 |
| Shader targets missing | `shaders/` empty (only `.gitkeep`) | expected; roadmap §2 adds sources |

## 6. Contributor quick-path

1. Read [plan.md](plan.md) §4 — the status table; the swapchain-image bug
   (FR-14) is the first code task.
2. `cmake --preset dev-debug && cmake --build --preset dev-debug` green.
3. Follow [commits.md](commits.md); `.clang-format` is enforced style.
4. Vulkan changes must preserve the per-frame sync contract
   ([spec-engine.md](spec-engine.md) §4).