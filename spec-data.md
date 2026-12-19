# Spec — Data (spec-data)

Vulkan resources, shaders, and configuration data.

## 1. Vulkan resources (owned, lifecycle-traced)

| Resource | Owner | Notes |
|---|---|---|
| VkInstance + debug messenger | `VulkanContext` | validation auto-off in `NDEBUG` |
| VkSurfaceKHR | `VulkanContext` (via SDL) | SDL2-owned window handle |
| VkPhysicalDevice / VkDevice / queues | `VulkanContext` | discrete-GPU preference |
| VmaAllocator | `VulkanContext` | `VMA_IMPLEMENTATION` compiled here |
| VkSwapchainKHR + images + views | `Swapchain` | triple-buffer preference; recreated on resize |
| Semaphores + fences (per frame ×2) | `Swapchain` | acquire/render sync |
| VkCommandPool + buffers | `Application` (main.cpp) | RESET_COMMAND_BUFFER_BIT, one per frame in flight |

## 2. Shader data (currently empty)

- `shaders/` holds only `.gitkeep` — the CMake SPIR-V step globs
  `*.vert/*.frag/*.comp` and compiles nothing.
- Post-build copy: `shaders/` → binary dir (no-op today).
- Planned sources ([roadmap.md](roadmap.md) §2): `triangle.vert/.frag`,
  later curve/surface/field shaders.

## 3. Configuration data

| Source | Content |
|---|---|
| `WindowConfig` (in code) | title "MathVis Engine", 1280×720 |
| `VulkanContextConfig` | enableValidation=true (debug), preferDiscreteGPU=true |
| `SwapchainConfig` | vsync=true, preferredImageCount=3 |
| `CMakePresets.json` | Ninja generator, compile-commands export, 3 build types |
| `vcpkg.json` | mathvis-engine 0.1.0 + 5 deps |

No runtime config files exist — everything is compile-time/in-code
(documented; a config-file surface is unnecessary for the current stage).

## 4. Runtime output data

| Kind | Destination |
|---|---|
| Logs | console via spdlog (stdout/stderr) |
| No files written | engine writes nothing to disk |

## 5. Data lifecycle

```
init → window → instance/surface/device → allocator → swapchain → command bufs
loop → acquire → [dynamic rendering clear] → submit → present → next frame
resize → WaitIdle → swapchain.Recreate
shutdown → WaitIdle → destroy pool → swapchain/context/window teardown
```

Ordering matters (destroy in reverse-init order; `WaitIdle` before
swapchain teardown) — documented in `main.cpp::Shutdown` (traced).