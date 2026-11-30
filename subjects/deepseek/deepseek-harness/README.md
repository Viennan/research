# deepseek-harness

## Scope

DeepSeek Harness (`dsh`), the open-source agent harness published by DeepSeek AI, studied at release tag
`dsh-v0.2.1-rc.3`, and Cordis, the vendored plugin framework it is built on (`vendor/cordis/`).

## Status

active

## Questions

- How does a user write, compose, configure, and operate Cordis plugins without first reading the implementation?
- How does Cordis Loader turn persisted entry trees into running plugin Fibers, and what does its readiness contract guarantee?
- How is Cordis implemented: which runtime path, ownership rules, and TypeScript layers explain its non-obvious
  behavior?
- How does the vendored Cordis HMR service classify source changes, trace module dependencies, replace affected
  Loader plugins, and handle cache/runtime failure?
- How does a DSH profile become the concrete plugin tree described by its bundles and patch layers?
- How do Session, AgentLoop, prompt assembly, LLM streaming, and tool execution carry one task from input to result?
- How do capability seams, agent scopes, subagents, and application surfaces extend the same host runtime?

## Documents

- [dsh/overview.md](dsh/overview.md) — navigation map for the DSH body, its governing invariants, and the planned
  analysis sequence from boot composition through execution, capabilities, surfaces, and design review.
- [cordis/user-guide.md](cordis/user-guide.md) — user-facing manual: a complete plugin workflow from declarations and
  dependencies through configuration, lifecycle, events, composition, and diagnostics.
- [cordis/loader.md](cordis/loader.md) — design recovery for Loader entries, module import, Fiber mapping, volatile
  updates, file-backed Include trees, isolation, and readiness boundaries.
- [cordis/implementation.md](cordis/implementation.md) — implementation analysis: the plugin runtime path, dependency
  epoch, service resolution, traceable/shadow binding, reversible effects, events, and loader boundaries.
- [cordis/hmr.md](cordis/hmr.md) — design recovery for vendored Cordis HMR: module graph analysis, cache eviction,
  plugin runtime replacement, rollback limits, and the downstream DSH application case.

## Revision Note

The Cordis section was rewritten on 2026-11-25 as two complementary reports. On 2026-11-27 the missing Loader design
was added using the newer domain-model and shared-language format, and the DSH-body research was reset to a
design-recovery route in `dsh/overview.md`; the earlier startup composition report and fixed module dossiers were
retired. On 2026-11-30 the host-side DSH HMR path was added, separating source partial reload from profile
recomposition and documenting their different rollback and restart boundaries. The Cordis HMR report was then
refocused on `vendor/hmr`; DSH Profile and package recomposition remain a downstream application case rather than
part of the vendor module's domain model. Future DSH reports use content-led scopes and progressive domain-model
analysis.

## Source Index

- Git repository `https://github.com/deepseek-ai/deepseek-harness`, release tag `dsh-v0.2.1-rc.3`, commit
  `1f81c047fc48fa190a683e469daa699857e9afe8`; imported 2026-09-14, upgraded 2026-11-26, re-checked
  2026-11-30.
- Pinned read-only copy: [sources/deepseek-harness](sources/deepseek-harness)<!-- doctidex: {cross-boundary-point: sources/deepseek-harness} -->
