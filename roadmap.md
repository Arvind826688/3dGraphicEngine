# Roadmap

Future work for **MathVisEngine**, strictly within the declared scope: a
C++20/Vulkan/SDL2 3D math visualization engine. The foundation exists; the
roadmap sequences from bug-fix → first render → math content → tooling.
Nothing here expands scope — the "math visualization for educational
videos" purpose is the CMake project description already.

Legend: 🔎 researched (see [research-log.md](research-log.md)) · 🧪 test strategy known · 📄 spec exists

## Next (v0.2.0) — correctness first

### 1. Fix swapchain image access (the known bug) 🧪
`Application::GetSwapchainImage` re-queries **all** swapchain images into a
stack array of 8 **every frame** — incorrect (per-frame cost), fragile
(breaks if the swapchain returns more than 8 images), and redundant
(`Swapchain` already owns `m_images`). Expose `Swapchain::GetImage(index)`
and delete the helper.
- Tests: cannot unit-test Vulkan headless easily; assert via CI build +
  a lavapipe smoke run (§4).

### 1.2 CMake cleanup 📄
Remove the duplicated `-Wall -Wextra -Wpedantic -Werror` line (appears
twice in the non-MSVC branch); consider `target_compile_options` per target
instead of global `add_compile_options`.

### 1.3 Swapchain sizing review 📄
`Swapchain::MAX_FRAMES_IN_FLIGHT = 2` is independent of the swapchain's
image count (preferred 3) — correct per the canonical pattern (frames-in-
flight ≠ images), but document the distinction in `swapchain.h` so future
contributors don't "fix" it wrongly.

## Then (v0.3.0) — first real rendering

### 2. Graphics pipeline + triangle 🧪
The shaders directory is empty (`.gitkeep`) while the CMake SPIR-V step
waits for sources. Add: `triangle.vert`/`triangle.frag`, a
`GraphicsPipeline` abstraction (shader modules, render pass — or dynamic-
rendering attachment info — viewport/scissor), vertex buffer via VMA, and
draw it in `RenderFrame` between `vkCmdBeginRendering`/`vkCmdEndRendering`
(the dynamic-rendering scaffolding already exists).
- This is the smallest complete render; every later feature builds on it.

### 2.2 Buffer & memory management utilities 🧪
`Buffer`/`Image` RAII wrappers over VMA (create/map/upload with staging),
aligned to the existing allocator. The engine has VMA but zero usage beyond
`vmaCreateAllocator`.

### 2.3 Depth buffer + MSAA 📄
Required for 3D math objects; dynamic rendering supports depth attachments
natively.

## Later (v0.4.0+) — the actual purpose: math visualization

### 3.1 Math content primitives 🧪
Parametric curves (helix, Lissajous), surfaces (parametric patches), vector
fields (arrows/glyphs), coordinate frames/gizmos — GLM is already a
dependency and unused. Each is a `Drawable` over the pipeline from §2.
- Tests: golden-image comparisons on lavapipe (software Vulkan) in CI.

### 3.2 Camera + math object transforms 📄
Orbit camera (the `Input`/`Timer` layers exist), per-object model matrices,
GLM uniform buffers.

### 3.3 Video-friendly output 📄
Deterministic frame stepping (fixed-step render for frame-perfect capture)
and offscreen render-to-image — the "educational videos" purpose stated in
the CMake description.

## Then — tooling & hygiene

### 4. CI + LICENSE + pinning 🧪
- CI: Linux job with vcpkg + Vulkan SDK (or lavapipe) → configure/build
  presets → run the binary headless for N frames (smoke). The presets and
  vcpkg manifest make this straightforward.
- LICENSE (MIT suggested to match the org) — owner decision.
- Pin `stb` FetchContent to a tag (currently `master` — unreproducible).
- Add Dependabot (gradle → cmake/vcpkg ecosystems as supported).

## Explicitly out of scope (do not add without a plan revision)

Full game-engine features (physics, audio, ECS) · editor GUI · multi-API
abstraction (D3D12/Metal) · video encoding in-engine.

## Release checklist (every version)

1. CI green (configure + build + smoke) — [spec-ci.md](spec-ci.md)
2. [changelog.md](changelog.md) updated (Keep a Changelog)
3. Version bumped in CMakeLists + vcpkg.json (kept in sync)
4. [commits.md](commits.md) convention respected; docs cross-links intact