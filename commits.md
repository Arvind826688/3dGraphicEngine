# Commits — Convention & History

Commit conventions plus the verified development history grounding
[changelog.md](changelog.md).

## 1. Convention

Conventional Commits style: `type: imperative summary` (lowercase, no
trailing period, ≤72 chars). Types: `feat`, `fix`, `test`, `ci`, `docs`,
`chore`, `build`, `perf`, `refactor`, `style`.

## 2. Remote-first workflow note

Changes land via the GitHub Contents API (file-by-file commits). **Default
branch: `main`** — pushes and any future CI must target `main`.

## 3. Verified history

### v0.1.0 — foundation (as committed, 2026-12-18)
- Platform layer: SDL2 Window (move-only RAII, Vulkan surface, resize/
  minimized flags), Input (scan-code queries), Timer (tick/elapsed/FPS).
- Render core: VulkanContext (instance, `NDEBUG`-gated validation, debug
  messenger, surface, device selection w/ discrete preference, queues,
  VMA) + Swapchain (format/present-mode/extent selection, views, per-frame
  sync, recreate).
- Core: spdlog wrapper, asserts, types.
- Application: clear-color render loop (VK 1.3 dynamic rendering) with the
  known `GetSwapchainImage` bug, resize handling, ESC exit, FPS logs.
- Build: CMake 3.25 (vcpkg auto-toolchain), C++20, warnings-as-errors,
  GLM/NOMINMAX defines, 5 vcpkg deps + stb FetchContent (unpinned),
  `CMakePresets.json` (3 presets, Ninja), SPIR-V step (no shader sources),
  post-build shader copy, `.clang-format`.
- Docs: README (honest "In Progress"), `demo.html`, PR template.

### Documentation restoration (2026-12-19)
`docs:` batch adding the 22-file documentation system with README
cross-links. No CI gate exists to verify it; validated by the restoration's
own file-count and trace checks.

## 4. Lessons encoded

1. **Honest self-assessment pays off** — this repo's README said "In
   Progress" and was accurate; the restoration confirmed rather than
   corrected it.
2. **"Already owned" data structures should be reused, not re-queried** —
   `GetSwapchainImage` re-fetches what `Swapchain` holds; a reviewer-facing
   lesson now codified in the docs ([plan.md](plan.md) FR-14).
3. **Wired-but-empty systems must be labeled** — the SPIR-V step runs on an
   empty directory; the docs state it's a no-op until shaders exist.
4. **Unpinned dependencies are latent supply-chain risk** — stb@master
   flagged with a one-line fix ([roadmap.md](roadmap.md) §4).

## 5. Pending maintainer decisions (recorded, not acted on)

- LICENSE selection (MIT suggested to match the org) — roadmap §4.
- Pin stb to a tag — ADR-G3-6.
- CI scope (Linux-only vs +Windows day one) — roadmap §4.
- Headless `--frames N` smoke flag — CI companion.

## 6. Documentation commits

Docs land as `docs:` commits. Docs-only batches must not touch `engine/`,
`src/`, `shaders/`, or CMake files; the (future) CI matrix is the
no-regression guard once it lands ([spec-ci.md](spec-ci.md) §2).