# Privacy Policy

**Effective date:** 2026-12-19 · **Project:** MathVisEngine · **Maintainer:**
Arvind826688 (UnnatSystems)

## 1. Scope

This policy covers the MathVisEngine **software** (source, binaries, docs)
and its **repository** on GitHub.

## 2. The short version

The engine **collects nothing**. It opens a window, talks to your graphics
driver via Vulkan, logs to the console, and writes nothing to disk. There
are no accounts, no telemetry, no crash reporting, no network calls at
runtime. When you close the window, nothing remains.

## 3. Data the software processes

| Data | Where | Lifetime |
|---|---|---|
| Console log lines | stdout/stderr | gone when the terminal closes |
| GPU/driver interaction | via the Vulkan API to your installed drivers | nothing persisted by the engine |
| Nothing else | — | — |

The only network activity in the entire project happens at **build time**
(vcpkg package downloads, stb FetchContent) — never at runtime.

## 4. Build-time network (for transparency)

- vcpkg downloads declared dependencies from configured registries.
- CMake FetchContent clones `stb` from GitHub (planned to be pinned —
  [security.md](security.md) §4).

No user data is involved in either.

## 5. Data the project's infrastructure processes (GitHub)

Repository interactions are governed by [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement).
The planned CI builds public source on runners — no user data exists in the
repository, and no secrets are used. Please don't attach real
screenshots/logs with personal paths to issues — sanitized excerpts only.

## 6. Your rights

- There is no personal data to access, export, rectify, or erase — the
  engine is stateless.
- Repository data (commits/issues you authored) is handled via GitHub's
  processes — open an issue and the maintainer will assist.
- The project performs no processing of personal data on behalf of its
  users ([research-log.md](research-log.md) R4).

## 7. Children

Developer tooling; no personal data is collected from anyone.

## 8. Changes

Material changes land as commits to this file with a new effective date and
a [changelog.md](changelog.md) note. Any feature adding telemetry, crash
reporting, or persistence (none is planned — [plan.md](plan.md) §2) would
require a plan revision, an ADR, and a fresh review of this policy first.

## 9. Contact

Open an issue at https://github.com/Arvind826688/3dGraphicEngine/issues.