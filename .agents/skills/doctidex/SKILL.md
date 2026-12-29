---
name: doctidex
version: 3.1.0
description: Organize AI agent workspaces with scoped AGENTS.md files, reusable Skills, and pinned Git references. Use when establishing or improving agent guidance or when finding, loading, or managing external context.
---

# Doctidex

Doctidex organizes two kinds of workspace context. **Scaffolding** makes
applicable instructions and procedures discoverable through scoped
`AGENTS.md` files and Skills. **External references** make relevant Git
material available at pinned commits. Both help agents load the context a
task calls for and make the workspace easier for people to review.

## Establish or improve local guidance

Read the guides that apply to the task and identify where the workspace
keeps reusable procedures. Use the [scaffolding workflow](scaffolding.md)
to organize or revise those instructions within the authority granted by the
workspace owner. It leads to a [local builder template](scaffolding-builder-template.md)
for workspaces that want an ongoing maintenance Skill.

When local guides rely on Doctidex, link to this installed Skill or the
packaged section that defines the behavior. Keep the local trigger or decision
in the workspace's own guidance.

## Work with pinned references

Run `doctidex status` to establish the selected workspace and owning root, then
`doctidex reference list` to find the relevant direct references. A reference
can be recorded and unloaded. Load the pins the task needs and follow the
reported paths. Treat material inside a reference as external context and
apply the active workspace's instructions when deciding how to use it.

Use the [reference workflows](docs/user/references.md) to choose between
restoring, adding, updating, and unloading. Check
[workspace selection](docs/user/workspace.md#selected-context-and-owning-root)
before writing from a subdirectory or an installed reference.

Doctidex fetches one history layer by default because most tasks only need the
tree and files at the pinned commit. Use `--depth <positive-integer>` for a
bounded history, or `--depth full` and `--depth 0` for complete history, on
`reference add`, `reference update`, or `restore`. Fetch depth is local cache
state and is not recorded in the workspace manifest or reference identity.

When parent history is needed for reading a pinned reference, use a Git
history-enrichment operation from its installed worktree, such as
`git fetch --deepen` or `git fetch --unshallow`. Preserve the worktree's current
detached `HEAD` commit. The additional history remains local cache state.

## Look up precise behavior

The installed guides match the CLI that supplied this Skill.
`doctidex --version` identifies the CLI. Consult the
[User Guide](docs/user/README.md) for usage and the
[CLI Reference](docs/user/cli.md) for syntax, results, and diagnostics.
The [Design Reference](docs/design/README.md) defines workspace ownership,
the reference graph, state publication, and scaffolding.

## Upgrade this Skill

The `version` in this file's frontmatter identifies the CLI version this Skill
supports. Doctidex records the canonical Skill directory in the owning
workspace's `.doctidex/status.json` and checks that version before ordinary
reference changes.

When the CLI reports a Skill mismatch, run `doctidex install`. If the existing
`doctidex/` directory is recognized, the CLI places the new bundle in a
version-named child directory and reports its path. Read that staged Skill and
its bundled guides before changing the workspace's `AGENTS.md` hierarchy,
managed Skills, links, triggers, or the old bundled Skill.

Bring the canonical `doctidex/` directory to the reported CLI version, preserve
intentional local guidance, remove the version-named staging directory, and
run `doctidex status`. Only the manifest-recorded canonical Skill is the active
Doctidex Skill. The staging directory is temporary and must not remain as a
second active copy.

When a command starts inside a referenced worktree, use the owning root's
active Doctidex Skill for Doctidex CLI operations and Skill compatibility
checks. Also read and follow the referenced worktree's applicable
`AGENTS.md` files and Skills when reading or evaluating material from that
worktree. The referenced repository may carry a different
Doctidex Skill version because it is external context for the current task.
