# Spec — Delivery (spec-delivery)

Build, distribution, release process.

## 1. Packaging shape

| Aspect | Value |
|---|---|
| Type | desktop engine binary (developer-facing; no installer) |
| Toolchain | CMake 3.25 presets + Ninja + vcpkg manifest |
| Artifacts | `bin/MathVisEngine` + runtime Vulkan/SDL2 DLLs (Windows) |
| Version | 0.1.0 (CMake + vcpkg.json, kept in sync) |
| Distribution | source only today; no releases/tags |

## 2. Build recipes (presets)

```powershell
cmake --preset dev-debug ; cmake --build --preset dev-debug   # dev loop
cmake --preset release  ; cmake --build --preset release      # optimized
```

## 3. Release process (checklist — proposed to start)

1. CI green (configure + build + headless smoke) — [spec-ci.md](spec-ci.md).
2. [changelog.md](changelog.md) updated; version bumped in CMakeLists +
   vcpkg.json.
3. Tag `vX.Y.Z`; attach built binaries (Windows + Linux) to the release.
4. Docs cross-links intact.

## 4. Environment & secrets

- Requires `VCPKG_ROOT`; Vulkan SDK for loader/headers (validation layers
  for dev).
- No secrets, no network at runtime (only stb fetch at configure).
- stb at `master` is an unreproducible supply-chain pin — roadmap §4 pins
  a tag.

## 5. Rollback

Binary rollback = previous release artifact; source = git checkout. No
persistent data (engine writes nothing to disk).

## 6. Platform matrix

| Platform | Status |
|---|---|
| Windows (MSVC 2022) | primary (defines, presets target it) |
| Linux (GCC/Clang) | expected (`-Werror` path); CI candidate |
| macOS | untested (MoltenVK would be required — out of scope) |