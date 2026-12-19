# Spec — i18n (spec-i18n)

Localization posture for the engine.

## 1. Current state (and why)

- **UI language:** English only — log strings and a window title.
- **No user-facing text surface** — an engine at this stage has no menus,
  labels, or dialogs to localize.

## 2. What is already locale-safe

| Aspect | State |
|---|---|
| Logging | ASCII English via spdlog |
| Numeric formatting | spdlog/fmt locale-independent by default |
| Vulkan strings | API-defined (English) |
| No file I/O | nothing locale-dependent on disk |

## 3. Boundaries (documented, accepted)

- The window title "MathVis Engine" is a compile-time literal — fine for
  a dev tool.
- No RTL/Unicode surfaces exist.

## 4. Rules for contributors

1. Keep log messages ASCII English (they're for developers; localization
   would harm grep-ability).
2. Any future UI (math-object labels, config panel) must route strings
   through a single table from day one — no hardcoded scatter.
3. Never format floats with locale-dependent streams (GLM/fmt defaults are
   correct — keep them).

## 5. Revisit triggers

Open an ADR before localizing only if the engine grows a user-facing
application layer (labels on visualized math objects for educational
videos could plausibly need it). Estimated shape: a string table +
`fmt`-based rendering — a MINOR ([spec-delivery.md](spec-delivery.md) §6).