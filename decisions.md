# Decisions (Architecture Decision Records)

Significant decisions with lasting consequences, newest last. Format:
context → decision → consequences → status. Verified against the code before
recording.

---

## ADR-G3-1: Vulkan 1.3 dynamic rendering over classic render passes

- **Status:** Accepted (initial design; reaffirmed)
- **Context:** Vulkan 1.0 render-pass objects vs 1.3 dynamic rendering.
- **Decision:** Use `vkCmdBeginRendering`/`VkRenderingInfo` with attachment
  infos and manual layout barriers.
- **Consequences:** (+) Less boilerplate; modern path; simpler framebuffer
  management later. (−) Requires 1.3 devices/drivers (reasonable in 2026);
  barrier correctness is manual (the code does it correctly — traced).

## ADR-G3-2: Frames-in-flight (2) independent of swapchain image count (3)

- **Status:** Accepted (initial design; documented invariant)
- **Context:** It's tempting to tie sync objects to image count; the
  canonical pattern separates them.
- **Decision:** `MAX_FRAMES_IN_FLIGHT = 2` with per-frame semaphores/fences;
  swapchain may present 3 images.
- **Consequences:** (+) Correct backpressure (CPU never runs a full image
  ahead); (−) must be understood by contributors — documented in
  [spec-engine.md](spec-engine.md) §5 and flagged so it isn't "fixed"
  wrongly ([roadmap.md](roadmap.md) §1.3).

## ADR-G3-3: Validation layers auto-disabled in release (`NDEBUG`)

- **Status:** Accepted (initial design)
- **Context:** `VulkanContextConfig::enableValidation` exists, but shipping
  validation in release is a performance/tampering risk.
- **Decision:** `#ifdef NDEBUG → validation forced off` regardless of
  config.
- **Consequences:** (+) Clean release builds; (−) release-mode API misuse
  is silent — acceptable for a dev-facing engine; noted in
  [spec-errors.md](spec-errors.md) §5.

## ADR-G3-4: spdlog + severity-routed validation output

- **Status:** Accepted (initial design)
- **Context:** Raw Vulkan debug callbacks vs a logging framework.
- **Decision:** `DebugCallback` maps ERROR→LOG_ERROR, WARNING→LOG_WARN,
  INFO→LOG_DEBUG; all engine logging through the spdlog wrapper.
- **Consequences:** (+) Single output channel; grep-able; (−) console-only
  (no file logs — noted, acceptable).

## ADR-G3-5: Module-per-concern CMake libraries

- **Status:** Accepted (initial design)
- **Context:** One flat target vs layered libraries.
- **Decision:** `engine_core`/`engine_platform`/`engine_render` library
  targets + the exe; dependency direction enforced by linking.
- **Consequences:** (+) Clear boundaries; testable layers later;
  (−) slightly more CMake (already written).

## ADR-G3-6: Pin stb to a tag (PROPOSED)

- **Status:** Proposed (2026-12-19, documentation pass)
- **Context:** `FetchContent_Declare(stb … GIT_TAG master)` is mutable —
  any upstream push changes builds.
- **Proposal:** Pin to a release tag (e.g. a dated master commit) —
  reproducibility ([security.md](security.md) §4, [roadmap.md](roadmap.md)
  §4).
- **Decision needed from:** repo owner (trivial). No action in this docs
  pass.

## ADR-G3-7: English-only developer tooling

- **Status:** Accepted (2026-12-19, documentation pass)
- **Context:** Logs and window title are the only text; no user-facing UI
  exists.
- **Decision:** English-only logs; any future UI strings go through a
  table ([spec-i18n.md](spec-i18n.md) §4).
- **Consequences:** (+) No plumbing; grep-able errors.