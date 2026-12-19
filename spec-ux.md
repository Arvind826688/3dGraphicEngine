# Spec — UX (spec-ux)

The window/interaction model for an engine in its foundation stage.

## 1. Product shape

Today: a **Vulkan smoke-test window** — 1280×720, animated clear color,
ESC to quit. The UX surface is intentionally minimal; the product UX
(math-visualization viewing) arrives with scene content.

## 2. Interaction rules (traced)

| Action | Behavior |
|---|---|
| Launch | window opens (1280×720); validation on in dev builds |
| Resize | swapchain recreated; view updated |
| Minimize | render skipped (`IsMinimized` → continue) |
| ESC | loop exits cleanly (WaitIdle → teardown) |
| Close (X) | `PollEvents` returns false → same clean path |

## 3. Feedback

| Signal | Channel |
|---|---|
| Engine lifecycle | spdlog INFO (init/shutdown lines) |
| Vulkan validation | ERROR/WARN console via debug callback |
| Performance | FPS log every 2 s (DEBUG) |
| Visual | animated clear color (blue/green sinusoids) |

## 4. UX principles (for the engine stage)

1. **Fail loud, exit clean** — every init failure logs and returns false;
   shutdown is always ordered and idempotent.
2. **No hidden windows of death** — minimized frames skip render instead
   of presenting garbage; resize recreates before the next acquire.
3. **Determinism first** — the animation is a pure function of elapsed
   time (frame-independent).

## 5. UX anti-goals (scope)

No GUI/editor, no input beyond ESC, no fullscreen/mode switching, no
cursor capture — all out of scope until scene rendering exists
([roadmap.md](roadmap.md) §3 defines the real UX: orbit camera over math
objects).