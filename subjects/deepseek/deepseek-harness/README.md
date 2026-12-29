# deepseek-harness

## Scope

DeepSeek Harness (`dsh`), the open-source agent harness published by DeepSeek AI, studied at release tag
`dsh-v0.2.1-rc.3`, and Cordis, the vendored plugin framework it is built on (`vendor/cordis/`).

## Status

active

## Questions

- How does a Cordis plugin mount wait for services, execute in its scope, and dispose or restart when providers change?
- How does Cordis Loader turn persisted entry trees into running plugin Fibers, and what does its readiness contract guarantee?
- How does the vendored Cordis HMR service classify source changes, trace module dependencies, replace affected
  Loader plugins, and handle cache/runtime failure?
- How does a DSH profile become the concrete plugin tree described by its bundles and patch layers?
- How do Session, AgentLoop, prompt assembly, LLM streaming, and tool execution carry one task from input to result?
- How do capability seams, agent scopes, subagents, and application surfaces extend the same host runtime?

## Documents

- [dsh/overview.md](dsh/overview.md) — navigation map for the DSH body, its governing invariants, and the planned
  analysis sequence from boot composition through execution, capabilities, surfaces, and design review.
- [dsh/composition-and-startup.md](dsh/composition-and-startup.md) — a beginner-oriented path from `dsh <profile>` to
  the Host and browser page, followed by ordered bundle/patch composition, package resolution, plugin activation,
  Web URL publication, Client loading, failure classification, and restart boundaries.
- [dsh/modules/README.md](dsh/modules/README.md) — child report index and introductory vocabulary for Host, browser,
  HTML, JavaScript bundles, Client plugins, and the Web startup reports.
- [Cordis research index](cordis/overview.md) links the
  [core plugin lifecycle report](cordis/modules/core/plugin-lifecycle.md), the Loader configuration report, and the HMR
  report.

## Revision Note

The Cordis section was rewritten on 2026-11-25 as two complementary reports. On 2026-11-27 the missing Loader design
was added using the newer domain-model and shared-language format, and the DSH-body research was reset to a
design-recovery route in `dsh/overview.md`; the earlier startup composition report and fixed module dossiers were
retired. On 2026-11-30 the host-side DSH HMR path was added, separating source partial reload from profile
recomposition and documenting their different rollback and restart boundaries. The Cordis HMR report was then
refocused on `vendor/hmr`; DSH Profile and package recomposition remain a downstream application case rather than
part of the vendor module's domain model. On 2026-12-01 the first DSH-body stage was completed as
`dsh/composition-and-startup.md` plus the `dsh/modules/` child reports for `app-cli`, `app-boot`, `web-app`,
`client-modules`, and `client-web`, rebuilding the profile-to-Host path and the optional Web Host-to-Client handoff
around the current source model. Future DSH reports use content-led scopes and progressive domain-model analysis.
The Cordis core reports were consolidated on 2026-12-01 around one plugin mount and its activation, service calls,
restart, and cleanup. The Cordis index connects that report to the Loader and HMR analyses.
On 2026-12-07, the DSH composition report and Web-related child reports were reorganized for readers new to browser development. They now introduce the Host/browser split, HTML, DOM, JavaScript bundles, module factories, and the separate Host and Client startup checkpoints before the implementation details.

## Source Index

- Git repository `https://github.com/deepseek-ai/deepseek-harness`, release tag `dsh-v0.2.1-rc.3`, commit
  `1f81c047fc48fa190a683e469daa699857e9afe8`; imported 2026-09-14, upgraded 2026-11-26, re-checked
  2026-12-01. [Pinned checkout](sources/deepseek-harness).
- Historical revision of the same repository, release tag `dsh-v0.1.5-rc.2`, commit
  `fb2c4b9e698e30edb738bca4cf0618587db7d203`, read 2026-09-17.
  [Pinned checkout](sources/deepseek-harness-v0.1.5-rc.2).
