---
name: example-org-handbook-scaffolding-builder
description: Maintain this workspace's AGENTS.md hierarchy and managed Skills. Use before creating, revising, moving, or removing in-scope guidance.
---

# Workspace Scaffolding Builder

This guide helps maintain a small, discoverable set of workspace instructions.
To adopt it, reserve a prefix for the workspace and replace
`example-org-handbook-` in the frontmatter and scope. Save it as `SKILL.md` in
a directory matching its full name. Fill in the managed paths and authorized
edits, then link it from the root `AGENTS.md` where agents need it.

## Scope and authorization

Record the workspace root, managed `AGENTS.md` files or directory scopes, and
local Skill directories that use the reserved prefix `example-org-handbook-`.
This workflow covers creating, revising, reorganizing, moving, and removing
those files and updating their routing links. Read the applicable ancestor
guides and relevant Skills first.

Use the workspace owner's recorded authorization to determine which changes
you can make. An evidence-led correction can proceed within that grant.
Bring new policy, expanded authority, and changes to required review to the
workspace owner.

## Hierarchy and placement

The root guide owns workspace-wide rules, authority locations, and workflow
routing. A nested `AGENTS.md` extends its ancestors within its directory.
Read every applicable guide on the path to the work. State any authorized
local exception at the scope where it applies.

Prefer a small hierarchy, usually three levels or fewer including the root.
Introduce a deeper guide when a durable local boundary makes the instructions
clearer or reduces unrelated context. If there is a directory map or guide
inventory, keep it current and show the locations of scoped guides. Link to
Skills from relevant workflows.

Keep policy and local triggers in `AGENTS.md`. Extract recurring procedures
into a shared Skill. When instructions grow long or repetitive, tighten them,
move them to the owning scope, or replace repeated detail with references.
Preserve the constraints that still apply.

## Skill design

Name managed Skills with the reserved prefix. Match the directory name to
the frontmatter `name`. Check the full name and prefix against the Skills
visible to the agent, including user, plugin, and bundled Skills. Preserve
external Skill names. Update paths, frontmatter, links, and triggers together
during an authorized rename.

Write a concise description that distinguishes when the Skill is needed.
In the body, state its scope, important decisions, constraints, and checks.
Link to another Skill at the step that needs it. Record workspace-specific
assumptions where they affect execution, such as the actual path base,
required tools, authoritative inputs, or state that must survive a run.

## Skill trigger guidance

A trigger in `AGENTS.md` should tell the agent when a Skill applies in that scope.
Add information the description leaves implicit, such as a local artifact, an
indirect signal, a prerequisite, or required workflow order. Keep the procedure
in the Skill. For example, link to a link-review Skill when moving a page
requires reviewing inbound links even if its content is unchanged.

## Terminology and references

Use established terms when they make instructions clearer and shorter. Keep one
meaning per term and link to the passage that defines it when readers may lack
the context. Define a local term in its owning guide when it names a distinct
concept. Use the workspace's language conventions.

When local guidance relies on Doctidex, find the installed `doctidex` Skill and
link to its `SKILL.md` or the relevant packaged heading. Apply this to
scaffolding, workspace selection, CLI behavior, and reference workflows as
needed. State the local trigger or decision in the local file. Use the installed
documentation for the shared definition or behavior. Form each relative link
from the local file using it, and verify it against the actual installation.

## Evidence-led maintenance

Review guidance when a user corrects it, a repeatable tool result contradicts
it, a tool changes, or instructions grow long or duplicated. Trace the evidence
to the owning guide or Skill. Verify current behavior where practical.

Make the smallest authorized change. Clarify a trigger, correct a description
or procedure, remove stale wording, or extract shared guidance as appropriate.
Preserve unrelated policy and local edits. Record the observation and the
resulting change.

## Review

- Trace a representative task through its applicable guides and Skills.
- Confirm scoped guides extend their ancestors and triggers add useful local
  context.
- Verify Skill names, descriptions, managed prefixes, and links to definitions.
- Check that shared procedures have one home and that maps and inventories
  reflect the workspace.
- Report unresolved policy or authority decisions to the workspace owner.
