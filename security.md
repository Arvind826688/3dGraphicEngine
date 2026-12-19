# Security (security.md)

Threat model for MathVisEngine — a **local desktop Vulkan application** with
no network, no file I/O, and no user data.

## 1. Security stance (plain statement)

The engine opens a window, initializes Vulkan, renders a clear color, and
exits on ESC. It reads no files, writes no files, opens no sockets, and
handles no user data. The attack surface is essentially the graphics
driver boundary plus build-time supply chain.

## 2. Threat model (STRIDE-lite)

| Threat | Vector | Status |
|---|---|---|
| Spoofing | n/a (no identity/network) | n/a |
| Tampering | n/a (no persisted state) | n/a |
| Repudiation | n/a | n/a |
| Information disclosure | none — no data exists to disclose; crash logs are console-only | **n/a** |
| DoS | malformed swapchain/driver states → handled paths (OUT_OF_DATE/SUBOPTIMAL) | **Bounded** (traced) |
| Elevation | none requested | n/a |

## 3. Native-code safety (the real surface)

| Risk | Bound |
|---|---|
| Vulkan API misuse (validation layer catches) | validation enabled in dev builds (`NDEBUG`-gated); debug callback routes violations to LOG_ERROR |
| Buffer/image lifetime bugs | RAII + wait-idle-before-teardown contract; the known `GetSwapchainImage` bug is functional (not security) and fixed in roadmap §1 |
| Assert bypass in release | `assert.h` debug-gated — standard; invariants must not carry security meaning in release |

## 4. Supply chain

| Vector | Posture |
|---|---|
| vcpkg deps (sdl2, vulkan, glm, spdlog, VMA) | manifest-pinned by vcpkg baseline |
| **stb via FetchContent @ `master`** | **unpinned** — a mutable-tag supply-chain risk; roadmap §4 pins a commit |
| CI (planned) | least-privilege `permissions: contents: read` |

## 5. Reporting

Personal educational project — no bounty/SLA. Open an issue at
https://github.com/Arvind826688/3dGraphicEngine/issues. No pre-existing
SECURITY.md exists in this repo — this file is the security doc of record.