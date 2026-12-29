---
name: research-scaffolding-builder
description: "Maintain research's AGENTS.md hierarchy and research-* Skills. Use before creating, revising, moving, or removing repository guidance or changing a Skill trigger."
---

# Research Scaffolding Builder

Use this guide to keep research instructions discoverable and proportionate to the work they support. Apply the bundled
[Doctidex scaffolding workflow](../doctidex/scaffolding.md) with the repository decisions below.

## Scope and authority

This Skill covers the [root guide](../../../AGENTS.md), scoped guides under `subjects/`, and locally managed Skills
under `.agents/skills/research-*`. Read the applicable guides and affected Skills before editing. Make changes within
the workspace owner's authorization and raise unresolved policy or authority decisions with the owner. Manage the
Doctidex bundle through its [installation workflow](../doctidex/docs/user/cli.md#skill-installation).

## Place guidance where agents need it

- Keep repository-wide policy, the layout map, and Skill routing in the root guide. Show the root and every scoped
  guide in the map. Add a scoped guide when a subtree needs durable instructions of its own.
- Tie each Skill trigger to a local artifact, decision, or prerequisite. Put repeated procedures in the Skill that
  owns them and link to that Skill from the relevant guide.
- Reserve the `research-` prefix for this repository's Skills. Match the lowercase, hyphenated directory name and
  frontmatter `name`. Keep descriptions specific enough to distinguish when each Skill applies. Write guides and
  repository-owned Skills in English.
- When guidance depends on Doctidex, state the local decision and link to the installed section that defines the
  shared behavior. Follow the bundle's [terminology and link guidance](../doctidex/docs/design/scaffolding.md#terminology-and-reference-links).

## Review a representative task

Trace the task from the root through each applicable scoped guide to the relevant Skill. Check that its trigger,
paths, and links work from the guide that uses them. Verify that the layout map reflects the workspace and each
locally managed Skill's name and directory agree.
