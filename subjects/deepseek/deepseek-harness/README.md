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

## Documents

- [cordis/user-guide.md](cordis/user-guide.md) — user-facing manual: a complete plugin workflow from declarations and
  dependencies through configuration, lifecycle, events, composition, and diagnostics.
- [cordis/implementation.md](cordis/implementation.md) — implementation analysis: the plugin runtime path, dependency
  epoch, service resolution, traceable/shadow binding, reversible effects, events, and loader boundaries.

## Revision Note

The subject was rewritten on 2026-11-25 as two complementary reports. Both follow the currently pinned
`dsh-v0.2.1-rc.3` source and do not depend on the retired component-by-component report set.

## Source Index

- Git repository `https://github.com/deepseek-ai/deepseek-harness`, release tag `dsh-v0.2.1-rc.3`, commit
  `1f81c047fc48fa190a683e469daa699857e9afe8`; imported 2026-09-14, upgraded and re-checked 2026-10-26.
- Pinned read-only copy: [sources/deepseek-harness](sources/deepseek-harness)<!-- doctidex: {cross-boundary-point: sources/deepseek-harness} -->
