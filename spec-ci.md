# Spec — CI (spec-ci)

Current state: **none**. The plan.

## 1. Current state (verified)

- No `.github/workflows/` file (only the PR template under `.github/`).
- Run history **empty**.
- The build needs a heavy toolchain (Vulkan SDK + vcpkg deps) — CI must
  prove that resolves on a clean runner.

## 2. Planned pipeline (roadmap §4)

```yaml
triggers:  push → main, pull_request → main
permissions: contents: read

jobs:
  build (ubuntu-latest)
    - apt: vulkan-sdk (or lunarg apt repo), ninja-build, glslang-tools
    - setup vcpkg (bootstrap; cache ~/.cache/vcpkg)
    - cmake --preset dev-debug     (configure; vcpkg manifest restore)
    - cmake --build --preset dev-debug
    - smoke: xvfb-run ./build/dev-debug/bin/MathVisEngine --frames 60
      (headless via lavapipe/llvmpipe; exits after N frames — flag to add)
  build-windows (windows-latest)
    - choco: vulkan-sdk; vcpkg bootstrap + cache
    - cmake --preset release && cmake --build --preset release
```

## 3. Gate design

| Gate | Catches |
|---|---|
| CMake configure | toolchain/manifest resolution, missing packages |
| Build (warnings-as-errors) | all compile warnings — strict by design |
| Headless smoke (Linux) | instance/device/swapchain init on lavapipe; loop + clean shutdown |
| Windows build | the MSVC `/WX` path |

## 4. What's missing (honest)

| Gap | Plan |
|---|---|
| No CI at all | roadmap §4 |
| No headless-frame flag (app loops forever) | a `--frames N`/auto-exit env is a tiny app addition — roadmap §4 companion |
| No Dependabot | add for GitHub Actions + vcpkg basics |
| stb unpinned | roadmap §4 |
| No tests | golden-image on lavapipe once §2's triangle lands (roadmap §3.1) |

## 5. Hygiene rules

1. CI is the only place "the toolchain works" is proven — keep the matrix
   green.
2. Docs-only pushes keep CI green (they skip the build gates).
3. Warning-as-error policy is not relaxed to make CI pass.