# Glossary

Terms as used in this project's documentation.

## Vulkan

**Vulkan 1.3** — the graphics/compute API; this engine targets its dynamic
rendering path.

**Dynamic rendering** — `vkCmdBeginRendering`/`VkRenderingInfo` render passes
without pre-created `VkRenderPass` objects (1.3 feature, used here).

**VulkanContext** — the engine class owning instance, debug messenger,
surface, physical/logical devices, queues, and the VMA allocator.

**Validation layers** — dev-build API-usage checkers; auto-disabled under
`NDEBUG`; violations routed to spdlog by severity.

**VMA (Vulkan Memory Allocator)** — AMD's allocation library; compiled into
`vulkan_context.cpp` (`VMA_IMPLEMENTATION`).

**Swapchain** — the presentable image queue; this engine's `Swapchain`
owns images/views/sync and handles recreate-on-resize.

**Triple buffering** — preferred image count of 3.

**Frames in flight** — 2 (`MAX_FRAMES_IN_FLIGHT`); deliberately independent
of image count.

**OUT_OF_DATE / SUBOPTIMAL** — swapchain results triggering recreation
(handled at acquire and present).

**Pipeline barrier** — image-layout transition command (undefined →
color-attachment → present-src).

**SPIR-V** — compiled shader bytecode; produced by glslangValidator (no
sources yet).

## Engine modules

**engine/core** — log (spdlog), assert, types (`u8/u32/f32/…`).

**engine/platform** — Window (SDL2 + surface), Input (scan codes), Timer
(elapsed/FPS).

**engine/render** — VulkanContext + Swapchain.

**Application** — `src/main.cpp`'s class: init sequence, frame loop, clean
shutdown.

## Build

**CMakePresets** — v6 configure/build presets (dev-debug, dev-release,
release; Ninja).

**vcpkg manifest** — `vcpkg.json` declaring 5 deps; toolchain from
`VCPKG_ROOT`.

**FetchContent** — CMake's git dependency mechanism (stb, unpinned —
flagged).

**Warnings-as-errors** — `/W4 /WX` (MSVC) and `-Wall -Wextra -Wpedantic
-Werror` (GCC/Clang); non-negotiable policy.

**glslangValidator** — the GLSL→SPIR-V compiler wired into the build
(currently no-op).

## Process & status

**lavapipe** — Mesa's software Vulkan renderer; the planned CI smoke
target.

**Traced** — verified in source during this restoration.

**CI** — none exists yet ([spec-ci.md](spec-ci.md)).

**ADR** — architecture decision record ([decisions.md](decisions.md)).