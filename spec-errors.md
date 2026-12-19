# Spec — Errors (spec-errors)

Error handling across the engine.

## 1. Error taxonomy

| Layer | Kind | Mechanism |
|---|---|---|
| Init | window/Vulkan/swapchain/command-buffer failure | each `Init` returns bool + LOG_ERROR; `main` returns 1 |
| Vulkan runtime | validation messages | debug callback → LOG_ERROR/WARN/DEBUG by severity |
| Swapchain | OUT_OF_DATE / SUBOPTIMAL | handled at acquire **and** present → `HandleResize` |
| Swapchain | other acquire errors | LOG_ERROR + skip frame (no crash) |
| Window | minimize | render skipped (no present of garbage) |
| Shutdown | ordering | `WaitIdle` before teardown; destructor-invoked, idempotent `Shutdown()` |
| Asserts | internal invariant breaks | `assert.h` macros (debug-gated) |

## 2. Failure-degradation ladder

| Failure | Degradation |
|---|---|
| Validation warnings | logged, engine continues (dev builds) |
| Acquire error (non-OOO) | frame skipped, loop continues |
| Present OOO/SUBOPTIMAL | swapchain recreated next frame |
| Init failure | clean exit code 1, logs explain the step |

## 3. The swapchain-image bug (error-adjacent)

`GetSwapchainImage` (main.cpp) — a fixed 8-slot stack array refilled per
call — is **silently correct only while imageCount ≤ 8**. It is the
engine's one latent error path ([plan.md](plan.md) FR-14, roadmap §1).

## 4. Sync-error prevention (design-level)

The per-frame semaphore/fence rotation and wait-idle-before-teardown rules
make the classic Vulkan hazards (present-before-render, destroy-in-use)
structurally prevented rather than handled
([spec-engine.md](spec-engine.md) §5).

## 5. Known gaps (documented, roadmap)

| Gap | Path |
|---|---|
| No crash handler / minidump | desktop dev tool — acceptable; noted |
| Asserts are debug-only | release asserts become no-ops (standard) |
| No retry/backoff on device-lost | VK_ERROR_DEVICE_LOST currently falls into "skip frame" — revisit with real rendering |
| No `--frames N` exit flag for CI smoke | roadmap §4 companion |

## 6. Message change policy

Log messages are English and developer-facing; no UI strings exist. Any
new user-facing output (e.g., a config window) rides with the i18n rules
([spec-i18n.md](spec-i18n.md) §4).