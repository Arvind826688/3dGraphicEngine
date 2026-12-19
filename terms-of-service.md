# Terms of Service

**Effective date:** 2026-12-19 · **Project:** MathVisEngine · **Maintainer:**
Arvind826688 (UnnatSystems)

These terms govern use of the MathVisEngine **source code, binaries,
documentation, and repository services** (issues, PRs). By cloning, building,
or contributing, you agree to them. **The repository currently carries no
LICENSE file** — until one is added ([roadmap.md](roadmap.md) §4), default
copyright terms apply: all rights reserved by the author, with implicit
permission for personal/educational use of the code as published.

## 1. What this software is (and is not)

A **developer-facing Vulkan/SDL2 engine foundation** (window, input, timer,
context, swapchain, clear-color loop) heading toward math visualization. It
is not: a finished product, a game, a content pipeline, or a guarantee of
GPU compatibility across all drivers.

## 2. Acceptable use (repository services)

- Be civil; no harassment, hate, or abuse ([GitHub Community Guidelines](https://docs.github.com/en/site-policy/github-terms/github-community-guidelines) as baseline).
- No spam, advertising, or malicious payloads; no CI abuse.
- Sanitize logs/screenshots before attaching (no personal paths).

The maintainer may remove content or restrict repository features for
violations.

## 3. Contributions

- Welcome within the documented scope ([plan.md](plan.md) §2) — the
  swapchain-image fix ([roadmap.md](roadmap.md) §1) is the priority code
  task; scene rendering follows §2's sequence.
- Contribution licensing awaits the LICENSE decision (§1).
- Conventions: [commits.md](commits.md); `.clang-format` enforced;
  warnings-as-errors policy is not negotiable.
- Vulkan changes must preserve the per-frame sync contract
  ([spec-engine.md](spec-engine.md) §5).

## 4. Warranty and liability

Provided **"AS IS", WITHOUT WARRANTY OF ANY KIND** (and without a license
grant beyond the implicit personal-use permission noted in §1); the authors
are **not liable** for any claim or damages — including GPU driver issues,
crashes from validation-layer-detected API misuse, and the known
swapchain-image bug until fixed.

## 5. Availability

Best-effort, zero-SLA personal project. No releases exist yet; the release
checklist ([spec-delivery.md](spec-delivery.md) §3) starts once CI lands.

## 6. Third-party services

- **GitHub** hosts the project under [GitHub's Terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service).
- Build-time package downloads (vcpkg, stb) come from their respective
  hosts; the engine itself contacts **no third-party services** at runtime
  ([privacy-policy.md](privacy-policy.md) §3).

## 7. Changes to these terms

Changes land as commits to this file with a new effective date and a
[changelog.md](changelog.md) note. Continued use of repository services
after a change constitutes acceptance.

## 8. Contact

Open an issue at https://github.com/Arvind826688/3dGraphicEngine/issues.