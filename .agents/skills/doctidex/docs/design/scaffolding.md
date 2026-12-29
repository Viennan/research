# Scaffolding model

**Scaffolding** is the set of `AGENTS.md` files and Skills that guide agents in
a workspace. It combines directory-scoped instructions with procedures that
agents load when a task needs them. The workspace determines policy, language,
and maintenance authority. Doctidex provides this model and guidance for applying
it with the workspace's existing agent tools.

## Scope and inheritance

The **root guide** is the workspace's root `AGENTS.md`. It states workspace-wide
rules, identifies authoritative documents, and routes common workflows. A
**scoped guide** is an `AGENTS.md` in a subdirectory. Its scope is that directory
and its descendants. It extends the applicable ancestor guidance. To work on a
path, read the root guide and every scoped guide from the root to that path.
An authorized local exception needs to state where it applies.

Check how the host agent discovers guides and Skills. If automatic discovery
omits an applicable guide, read it explicitly or link to it from the relevant
guidance. Preserve useful existing conventions. Refer unresolved policy or
authority conflicts to the workspace owner. When consulting material from an
external reference, use the active workspace's guidance to decide how to
act on it.

Prefer a small, shallow hierarchy, usually three levels or fewer including the
root. Add a scoped guide for a durable distinction in instructions, workflow
selection, or context loading. A deeper hierarchy can make a real boundary
clearer when a parent guide has grown unwieldy. If a directory diagram or scoped
guide inventory is useful, keep it aligned with the workspace tree. Show the
paths that help agents navigate and use workflow links to find individual Skills.

## Instruction placement

A **Skill** contains an on-demand workflow. Its `SKILL.md` frontmatter
description identifies when to load it. The body explains its scope, decisions,
prerequisites, and review checks. If a workflow needs another Skill or document,
link it at the step that uses it.

| Information | Place it in |
| --- | --- |
| Workspace-wide policy, authority locations, and common workflow routing | Root guide |
| Durable subtree rules and scope-specific workflow triggers | Scoped guide |
| A reusable procedure, its decision points, and verification | Skill |
| A maintained definition, specification, or tool interface | Its authoritative reference |

When several scopes repeat a procedure, give it one home in a Skill and retain
the useful routing details in each guide. Review long or repetitive guides and
guidance affected by tooling changes. A revision can tighten wording, move
instructions to the owning scope, extract a procedure, or point to an updated
reference. Check that the applicable constraints survive the change.

## Skill trigger guidance

A **Skill trigger** is a rule in an applicable guide that helps the agent decide
when to load a Skill. Include a trigger when it adds information that is
difficult to infer from the Skill description, such as an affected artifact,
an indirect signal, a prerequisite, or the order of two workflows. Keep the
general invocation criteria in the description and the procedure in the body.

For example, a compatibility Skill can describe how to review public API
changes. A scoped guide can require that review when the module's generated
types change, including when the public API files are untouched. The scoped
rule gives the agent a concrete reason to load the Skill. During review, check
both that a qualifying task discovers the Skill and that an unrelated task
can proceed without loading it.

## Terminology and reference links

An **authoritative reference** owns a definition or behavior. Use an
established term consistently when it makes guidance shorter and easier to
follow. Link to its defining passage when an agent may lack the context to
understand it. Introduce a local term only when it names a distinct local
concept, and define it at the owning guide or reference. Choose a language
consistent with the workspace.

For Doctidex behavior, the authority available in a consumer workspace is the
installed Skill and its packaged guides. A local guide can link to the Skill
entry for general discovery or to the relevant heading for a precise rule.
For example, a workflow that loads pinned documentation can state which
references the task needs, then point to
[loading saved pins](../user/references.md#load-recorded-pins) for restore
behavior. Other useful destinations include
[workspace selection](../user/workspace.md#selected-context-and-owning-root)
and the [CLI reference](../user/cli.md).

Use the actual installed Skill path as seen from the local file that links to
it. A relative path copied from the bundle's own files has a different base.
Resolve and check links in the consumer workspace, including any heading
anchors. Keep local guidance focused on the local decision or trigger. The
bundled reference supplies the shared definition or command contract.

## Name managed Skills

A **managed Skill** is a local Skill the workspace owner has designated for
maintenance under its scaffolding policy. Reserve a stable prefix for those
Skills and record it with the managed directories in the root guide or the
builder it links to. Choose a distinctive team or workspace identifier made of
lowercase letters, digits, and hyphens, with a trailing hyphen. Apply it to all
managed Skills, including the local builder. For example,
`example-org-handbook-` yields `example-org-handbook-scaffolding-builder`.

Match the Skill directory name to its frontmatter `name`. Check the full name
and prefix against other Skills visible in the intended discovery scope,
including user, workspace, plugin, and bundled Skills. Choose another prefix
when an unrelated family already uses or overlaps it. Preserve externally
supplied Skill names. The prefix makes the family recognizable. Its declared
scope and the owner's authorization determine which files can be maintained.

For an authorized rename, update the directory, frontmatter, links, and
triggers together. Verify that the new name resolves to one Skill and
unrelated Skills remain discoverable.

## Adapt within granted authority

**Bounded adaptation** is the workspace owner's grant to maintain specified
guides and Skills within stated limits. A **scaffolding builder** is a local
Skill that spells out how that maintenance works. Record the managed paths,
allowed edits, evidence required, and review authority. The owner's grant is
the basis of permission.

A user correction, a repeatable mismatch between a tool and its guidance, a
documented tool change, or substantial duplication can warrant review. Read
the applicable guides and relevant Skills, trace the evidence to the owning
instruction, and make the smallest authorized correction. This may mean
clarifying a local trigger, adjusting a Skill description, moving shared
material, or updating obsolete tool guidance. Preserve unrelated rules and
local edits.

Verify that scopes still compose, names and links resolve, terminology agrees
with its references, and a representative task discovers the intended workflow.
Report the evidence and the correction. Bring unresolved policy decisions or
changes to edit authority or required review to the workspace owner.
