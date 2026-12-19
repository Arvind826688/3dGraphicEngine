# Spec — Engine (spec-engine)

The rendering engine: context, swapchain, frame loop.

## 1. VulkanContext (`engine/render/vulkan_context.*`, 344 lines impl)

Init sequence (each step fails fast with LOG_ERROR):

| Step | Detail |
|---|---|
| CreateInstance | required extensions from SDL (`SDL_Vulkan_GetInstanceExtensions`), validation layer list in debug (`NDEBUG` auto-disables), debug messenger via `EXT` utils |
| DebugCallback | severity-routed to LOG_ERROR/WARN/DEBUG |
| CreateSurface | `SDL_Vulkan_CreateSurface` |
| SelectPhysicalDevice | suitability check + discrete-GPU preference; stores queue families (graphics/present) |
| CreateLogicalDevice | device extensions (swapchain), features |
| CreateAllocator | VMA with `VMA_IMPLEMENTATION` |

Shutdown: `WaitIdle` → destroy allocator → device → messenger/instance →
surface. Destructor calls `Shutdown()` (idempotent pattern).

## 2. Swapchain (`engine/render/swapchain.*`)

| Concern | Mechanism |
|---|---|
| Format choice | preferred surface format fallback |
| Present mode | vsync (FIFO) honoring `SwapchainConfig::vsync`; mailbox/fifo fallbacks |
| Extent | clamp to capabilities |
| Images/views | preferred 3 (triple buffer); views per image |
| Sync | `imageAvailableSemaphores` + `renderFinishedSemaphores` + `inFlightFences`, per frame, `MAX_FRAMES_IN_FLIGHT = 2` |
| Recreate | `CleanupSwapchain` → create (resize/OUT_OF_DATE/SUBOPTIMAL paths) |
| Frame rotation | `NextFrame()` modulo frames-in-flight |

Non-copyable RAII; `IsValid()` guard.

## 3. Application frame (`src/main.cpp`, 297 lines)

```
PollEvents → Tick → ESC? → resize? → minimized? skip
RenderFrame:
  AcquireNextImage → OUT_OF_DATE? recreate
  reset+begin cmd buffer (per current frame)
  barrier UNDEFINED → COLOR_ATTACHMENT_OPTIMAL
  vkCmdBeginRendering (VK 1.3): clear color animated by timer
    (blue channel 0.1+0.05·sin t, green 0.2+0.1·sin 0.7t)
  set viewport/scissor → vkCmdEndRendering
  barrier COLOR_ATTACHMENT_OPTIMAL → PRESENT_SRC
  submit (wait imageAvailable, signal renderFinished, fence)
  Present → handle OUT_OF_DATE/SUBOPTIMAL → NextFrame
  FPS log every 2 s
```

## 4. The known bug (FR-14)

`GetSwapchainImage(index)` calls `vkGetSwapchainImagesKHR` into a **stack
array of 8** on **every call** — wasteful and breaks for imageCount > 8.
`Swapchain` already owns `m_images`; the fix (roadmap §1) is a
`GetImage(index)` accessor. The bug is currently harmless (3 images < 8)
but wrong.

## 5. Sync contract (the invariant)

- One image-acquire semaphore + one render-finished semaphore + one fence
  **per frame in flight**, rotated by `GetCurrentFrame()`.
- Submit waits on image-available, signals render-finished, fences the
  frame.
- `WaitIdle` before any swapchain teardown/recreate.

Any Vulkan change must preserve this ([spec-engine.md](spec-engine.md) §3,
[decisions.md](decisions.md) ADR-G3-2).

## 6. Complexity

| Path | Cost |
|---|---|
| frame | O(1) Vulkan calls; the bug adds O(imageCount) query — removed in §1 |
| resize | full swapchain recreate (wait-idle + destroy + create) |