# deepseek-harness

## Scope

DeepSeek Harness (`dsh`), the open-source agent harness published by DeepSeek AI, studied at release tag
`dsh-v0.2.1-rc.3`, and Cordis, the vendored plugin framework it is built on (`vendor/cordis/`).

## Status

active

## Questions

- How does a user write, compose, configure, and operate Cordis plugins without first reading the implementation?
- How is Cordis implemented: which runtime path, ownership rules, and TypeScript layers explain its non-obvious
  behavior?
- How does a DSH profile become the concrete plugin tree described by its bundles and patch layers?
- How do Session, AgentLoop, prompt assembly, LLM streaming, and tool execution carry one task from input to result?
- How do capability seams, agent scopes, subagents, and application surfaces extend the same host runtime?

## Documents

- [dsh/overview.md](dsh/overview.md) — navigation map for the DSH body, its governing invariants, and the planned
  analysis sequence from boot composition through execution, capabilities, surfaces, and design review.
- [dsh/composition.md](dsh/composition.md) — implementation analysis: how a profile becomes a concrete Host plugin
  tree, how bundle and user patch layers compose, how package resolution and Loader activation work, and where the
  Web Client tree and reload boundaries sit.
- [dsh/modules/README.md](dsh/modules/README.md) — module-report index and current research queue.
- [dsh/modules/app-cli/user-guide.md](dsh/modules/app-cli/user-guide.md) — CLI consumer model: invocation modes, argument
  ownership, profile launch, diagnostics, and process behavior.
- [dsh/modules/app-cli/implementation.md](dsh/modules/app-cli/implementation.md) — CLI internals: argument domains,
  dispatch, profile runner handoff, and process lifecycle.
- [dsh/modules/app-boot/user-guide.md](dsh/modules/app-boot/user-guide.md) — consumer contract for application
  launchers, Desktop Host, embedders, and tests that use app-boot.
- [dsh/modules/app-boot/implementation.md](dsh/modules/app-boot/implementation.md) — app-boot internals: profile and
  patch loading, package resolution, root Include, startup audit, and recomposition.
- [dsh/modules/client-modules/user-guide.md](dsh/modules/client-modules/user-guide.md) — browser-plugin consumer model:
  `dsh.client`, boot graph, bundle delivery, and lazy module loading.
- [dsh/modules/client-modules/implementation.md](dsh/modules/client-modules/implementation.md) — client-modules
  internals: Host graph composition, bundle routing, factory registration, and browser materialization.
- [cordis/user-guide.md](cordis/user-guide.md) — user-facing manual: a complete plugin workflow from declarations and
  dependencies through configuration, lifecycle, events, composition, and diagnostics.
- [cordis/implementation.md](cordis/implementation.md) — implementation analysis: the plugin runtime path, dependency
  epoch, service resolution, traceable/shadow binding, reversible effects, events, and loader boundaries.

## Revision Note

The Cordis section was rewritten on 2026-11-25 as two complementary reports. DSH-body research now uses a three-level
structure: an overview for routes, cross-module reports for system paths, and module folders with consumer and
implementation reports for concept depth. The startup slice now has app-cli, app-boot, and client-modules dossiers.

## Source Index

- Git repository `https://github.com/deepseek-ai/deepseek-harness`, release tag `dsh-v0.2.1-rc.3`, commit
  `1f81c047fc48fa190a683e469daa699857e9afe8`; imported 2026-09-14, upgraded and re-checked 2026-11-26.
- Pinned read-only copy: [sources/deepseek-harness](sources/deepseek-harness)<!-- doctidex: {cross-boundary-point: sources/deepseek-harness} -->
