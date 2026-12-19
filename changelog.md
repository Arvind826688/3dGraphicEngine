# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] — correctness + first render planned

Documented in [roadmap.md](roadmap.md) §1–2; **no code changed** during the
documentation restoration. Summary:

- Fix the swapchain-image access bug (`GetSwapchainImage` re-queries all
  images per frame into a fixed 8-slot stack array).
- CMake cleanup (duplicated warning flags), stb pinning.
- First real pipeline + triangle (shaders dir is currently empty), VMA
  buffer wrappers.
- CI (vcpkg + Vulkan/lavapipe), LICENSE.

## [0.1.0] — foundation (as committed, 2026-12-18)

### Added
- **Platform layer** (`engine/platform/`): `Window` (SDL2, Vulkan surface
  creation, resize/minimized flags, move-only RAII), `Input` (SDL scan-code
  keyboard queries), `Timer` (high-resolution tick, elapsed, FPS).
- **Vulkan context** (`engine/render/vulkan_context.cpp`, 344 lines):
  instance + extension checks, validation layers gated on `NDEBUG` +
  config, debug messenger with severity-routed logging, surface creation
  via SDL, physical-device selection (discrete-GPU preference), logical
  device + queues, VMA allocator (`VMA_IMPLEMENTATION`).
- **Swapchain** (`engine/render/swapchain.*`): surface format/present-mode/
  extent selection (triple-buffer preference), image views, per-frame
  semaphores + in-flight fences (`MAX_FRAMES_IN_FLIGHT = 2`),
  `AcquireNextImage`/`Present`, `Recreate` on resize, non-copyable RAII.
- **Core** (`engine/core/`): spdlog-based logging (`InitLogging`, LOG_*),
  assert macros, shared types (`u8/u32/f32/f64`, …).
- **Application** (`src/main.cpp`, 297 lines): init sequence (window →
  Vulkan → swapchain → command pool/buffers), render loop with VK 1.3
  dynamic rendering (clear-color attachment, animated color via timer),
  acquire/submit/present with OUT_OF_DATE/SUBOPTIMAL handling, resize +
  minimized handling, ESC exit, periodic FPS logging.
- **Build**: CMake 3.25 (vcpkg toolchain auto-detect via `VCPKG_ROOT`),
  C++20, warnings-as-errors (`/W4 /WX /permissive-` MSVC; `-Wall -Wextra
  -Wpedantic -Werror` else — duplicated line noted), NOMINMAX/
  WIN32_LEAN_AND_MEAN/GLM defines, packages (Vulkan, SDL2, glm, spdlog,
  VulkanMemoryAllocator), stb via FetchContent, `CMakePresets.json`
  (Ninja; dev-debug/dev-release/release), SPIR-V compilation via
  glslangValidator (no-op until shaders exist), post-build shader copy,
  config summary. `vcpkg.json` manifest. `.clang-format`. `.gitignore`.
- **Docs**: README (honest "In Progress"), `demo.html` (10 KB standalone
  demo page), PR template.

### Known gaps (documented, not yet addressed)
- Swapchain-image access bug in `main.cpp` (`GetSwapchainImage`).
- Shaders directory empty — the SPIR-V build step has no inputs; no
  pipelines/meshes exist (clear-color only).
- No CI; no LICENSE; `stb` fetched at `master` (unpinned).
- Duplicated warning-flag line in CMakeLists.

[0.1.0]: https://github.com/Arvind826688/3dGraphicEngine/releases/tag/v0.1.0