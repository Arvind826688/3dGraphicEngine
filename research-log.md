# Research Log

Sources consulted and findings applied during the documentation restoration
(2026-12-19). Format: what was researched → what was learned → where it
landed.

## R1 — Repo-state facts (verified, not assumed)

**Sources:**
- The repository API: tree (~24 files), metadata (`license: null`, default
  branch `main`), run history (**empty** — no workflow file).

**Findings applied:**
- The README's "In Progress (core windowing, input, timer, and Vulkan
  swapchain/context implemented)" framing is **accurate** — verified by
  reading the sources; this is one of the few repos whose self-description
  held up. Documented as-is with the status table
  ([plan.md](plan.md) §4).
- **Bug found during audit:** `Application::GetSwapchainImage` re-queries
  all swapchain images into a fixed 8-slot stack array **per frame** —
  correct only while imageCount ≤ 8; `Swapchain` already owns the images.
  Flagged FR-14 ([plan.md](plan.md)), roadmap §1.
- **Shaders directory is empty** (`.gitkeep`) while the CMake SPIR-V step
  is wired and waiting — no scene rendering exists at all (clear-color
  only).
- No CI (no workflows; empty runs); no LICENSE; `stb` fetched at
  unpinned `master`; duplicated `-Wall` line in CMakeLists (cosmetic).

## R2 — Vulkan 1.3 dynamic rendering & swapchain sync (authoritative patterns)

**Sources:**
- Vulkan 1.3 dynamic rendering (`vkCmdBeginRendering`/`VkRenderingInfo`)
  — the app uses it correctly for the clear pass (attachment infos,
  loadOp CLEAR/storeOp STORE, pipeline barriers around the pass).
- Canonical swapchain sync: acquire-semaphore → render-semaphore →
  per-frame fence rotation, frames-in-flight independent of image count,
  OUT_OF_DATE/SUBOPTIMAL handling at both acquire and present.

**Findings applied:**
- The swapchain's design (2 frames in flight vs 3 images, per-frame sync
  objects, recreate paths) matches the canonical pattern — documented as
  the invariant any change must preserve ([spec-engine.md](spec-engine.md)
  §5). The frames-in-flight ≠ image-count distinction is explicitly noted
  so future contributors don't "fix" it wrongly ([roadmap.md](roadmap.md)
  §1.3).

## R3 — CMakePresets + vcpkg manifest modern flow

**Sources:**
- CMake presets v6 (configure+build presets, Ninja base), vcpkg
  manifest-mode (`vcpkg.json`) with toolchain auto-detection.

**Findings applied:**
- The build system is modern and CI-ready — the presets are the CI
  commands ([spec-ci.md](spec-ci.md) §2); `VCPKG_ROOT` handling documented
  ([spec-start.md](spec-start.md) §1).
- The stb FetchContent at `master` is the one supply-chain soft spot —
  pinned-tag fix proposed ([security.md](security.md) §4,
  [roadmap.md](roadmap.md) §4).

## R4 — OSS/GDPR framing for a stateless desktop app

**Sources:**
- [TermsFeed – Will GDPR affect open-source projects?](https://www.termsfeed.com/blog/gdpr-open-source/)
- [GDPR.eu – privacy notice guidelines](https://gdpr.eu/privacy-notice/)

**Findings applied:**
- A stateless engine (no file/network/user data) means there is no
  personal-data surface at all; the privacy policy documents runtime
  statelessness and discloses build-time downloads
  ([privacy-policy.md](privacy-policy.md) §2–4).

## Accuracy checks performed during restoration

- Read `main.cpp` (297 lines) fully — verified the render loop, sync
  contract, resize paths, FPS logging, and found the image-query bug.
- Read `vulkan_context.cpp` (344 lines) — verified the init sequence,
  `NDEBUG`-gated validation, VMA compilation unit, and queue setup.
- Read `swapchain.h` — verified the sync-object layout and the
  frames-in-flight constant before documenting the invariant.
- Read `CMakeLists.txt` + presets + `vcpkg.json` — verified versions,
  packages, defines, and the empty-shader no-op before documenting the
  build.
- Confirmed via tree that `shaders/` contains only `.gitkeep` and that no
  workflow exists.

## Open questions raised (tracked, not decided)

1. LICENSE selection (MIT suggested to match the org) — roadmap §4.
2. CI scope: Linux-only first vs. Windows matrix day one — roadmap §4.
3. Headless smoke flag (`--frames N`) — tiny app addition, owner call.