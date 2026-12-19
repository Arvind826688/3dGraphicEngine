# Play Listing — Hands-on Scenarios

Guided, self-verifying scenarios for MathVisEngine. Each play: goal, steps,
expected outcome. **No CI exists yet** — Play 1 is the verification gap;
the rest trace the actual implemented foundation.

## Play 1 — Preset build (the current verification ceiling)

- **Goal:** prove the toolchain resolves on your machine.
- **Steps:** set `VCPKG_ROOT` → `cmake --preset dev-debug && cmake --build
  --preset dev-debug`.
- **Expected:** vcpkg installs sdl2/vulkan/glm/spdlog/VMA; warnings-as-
  errors build passes; `build/dev-debug/bin/MathVisEngine` exists.
- **Why Play 1:** CI doesn't exist yet ([spec-ci.md](spec-ci.md) §1) —
  this is the only verification today.

## Play 2 — The clear-color smoke run

- **Goal:** the engine's full lifecycle.
- **Steps:** run the binary → watch ~10 s → ESC.
- **Expected:** 1280×720 window with a slowly drifting blue background;
  INFO logs for each init step; FPS logged every 2 s (DEBUG); clean
  shutdown log; exit code 0.

## Play 3 — Resize + minimize resilience

- **Goal:** the swapchain recreate path.
- **Steps:** drag-resize the window several times → minimize → restore →
  close.
- **Expected:** no validation errors; swapchain recreates (OUT_OF_DATE/
  SUBOPTIMAL handled); minimized frames skip rendering; no crash on
  restore.

## Play 4 — Validation layer in action

- **Goal:** confirm debug-gated validation works.
- **Steps:** build `dev-debug`, temporarily break an API call order (in a
  scratch branch) → run.
- **Expected:** `[Vulkan] …` LOG_ERROR lines from the debug callback;
  release builds (`NDEBUG`) show nothing.

## Play 5 — The swapchain-image bug observation (pre-fix)

- **Goal:** see the documented bug.
- **Steps:** set a debugger breakpoint on `GetSwapchainImage` → run.
- **Expected:** the function re-queries `vkGetSwapchainImagesKHR` into an
  8-slot stack array on **every frame** — harmless at 3 images, wrong by
  design; fixed by roadmap §1 ([plan.md](plan.md) FR-14).

## Play 6 — Shader step is a no-op (verify emptiness)

- **Goal:** confirm the SPIR-V wiring waits for sources.
- **Steps:** `cmake --preset release` → inspect the `shaders` custom
  target.
- **Expected:** glob finds no `*.vert/*.frag/*.comp` (only `.gitkeep`) →
  no SPIR-V outputs; post-build copy is a directory copy of `.gitkeep`.

## Play 7 — Contributor onboarding path

- **Goal:** clone → green → first meaningful change.
- **Steps:**
  1. Plays 1–3. 2. Read [plan.md](plan.md) §4 (status table) +
     [spec-engine.md](spec-engine.md) §5 (the sync invariant).
  3. Take the [roadmap.md](roadmap.md) §1 fix (expose `Swapchain::GetImage`)
     — the highest-value first PR.
  4. Follow [commits.md](commits.md); `.clang-format` enforced.
- **Exit:** preset build green on your branch; CI green once it exists.