# Doctidex CLI Reference

This reference describes the installed CLI's commands and output. For an
introduction to selecting a workspace and loading a reference, begin with
the [User Guide](README.md). Use `doctidex --version` to identify the CLI
and `doctidex --help` for its built-in synopsis.

## Invocation

```text
doctidex --help
doctidex --version
doctidex install [--path <skills-directory>]
doctidex [--workspace <existing-directory>] <command> [arguments]
```

Supply `--workspace` before a workspace command. The target must already
exist. Resolve relative paths from the invocation directory. With no flag,
the CLI uses [context discovery](workspace.md#selected-context-and-owning-root).
Supply a typed selector of the form `branch:<name>`, `tag:<name>`, or
`commit:<full-id>` wherever a command takes `<selector>`. Quote a shell
argument that contains special characters or whitespace. See the
[selector and URL rules](references.md#identify-and-inspect-a-reference).

`DOCTIDEX_HOME` overrides the default cache at `$HOME/.doctidex`. A relative
override is resolved from the invocation directory. Cache-dependent commands
require a usable path. For details, see [where state is stored](workspace.md#what-travels-with-a-workspace).

Fetch-triggering commands accept `--depth <depth>`. The default is `1`, which
fetches the selected commit and its tree without requiring parent history. A
positive integer requests that many history layers. `--depth full` and
`--depth 0` request complete history. The option applies to `reference add`,
`reference update`, and `restore`, and is not recorded in workspace state.

## Skill installation

`doctidex install [--path <skills-directory>]` installs the bundled
`doctidex/` Skill. The default destination is `.agents/skills/` relative
to the invocation directory. Use `--path` to select a directory directly.
Installation can initialize an eligible workspace when it needs to record the
canonical Skill path and rejects an installed reference as a destination.

On success, `path` is the path to the installed `SKILL.md`. The directory
also contains the User Guide and Design Reference. An identical bundle can be
installed again without changing local files. The installation records the
canonical Skill directory in `.doctidex/status.json`.

When the existing `doctidex/` directory is a recognized older bundle,
installation places the current bundle in `doctidex/<cli-version>/` and returns
an `upgradeRequired` result with a migration diagnostic. Read the staged Skill,
update the workspace scaffolding and the canonical `doctidex/` directory,
verify that its frontmatter version matches the CLI, and remove the staging
directory. The CLI preserves the old canonical files while this work is in
progress. An existing destination with an unrecognized identity or a
conflicting staging directory is reported as occupied.

Only the manifest-recorded canonical Skill is active for Doctidex guidance.
The version-named directory is a migration staging directory and must not be
used as a second active Skill.

## Inspect a context

`doctidex status` reports recognition and availability, including in a
directory where no managed workspace has been initialized.
`doctidex reference list` requires a recognized context. Both report direct
references when the context is managed. They do not fetch missing pins.

Successful workspace results identify the selected `workspace`, its owning
`root`, its `role` (`root`, `referenced`, or `leaf`), and its `state`.
The state describes recognition at the workspace level.

Results also include `skill` for the owning root. It reports the canonical
`path`, observed `version`, expected CLI `expectedVersion`, and
`compatibility`. A missing version is `legacy`, a different version is
`mismatched`, and a missing or unrecognized installation is reported
separately. `matched-with-staging` means the active Skill is compatible and a
stale staging directory still needs removal.

| State | Meaning |
| --- | --- |
| `managed` | The context is managed or is a verified installation. Local reference availability is reported separately. |
| `unmanaged` | No managed workspace metadata was recognized. |
| `invalid` | A recognized manifest or reserved path conflicts with the workspace contract. |
| `unsupported` | The manifest declares an unsupported format. |
| `recovery-needed` | A previous write requires reconciliation. |

Entries in `references` contain `url`, `selector` with `kind` and `value`,
`commit`, `recorded`, and `availability`. The availability can be `loaded`,
`unloaded`, or `conflict`. Loaded entries include a filesystem `path`.
In an independent Git workspace, inspect `tracked` for the manifest.
When it is untracked, `ignored` indicates whether Git also ignores it.
These flags concern workspace distribution. `recorded` concerns a
single reference's presence in the manifest.

## Add and update

```text
doctidex [--workspace <directory>] reference add <url> <selector> [--record] [--depth <depth>]
doctidex [--workspace <directory>] reference update <url> <branch-or-tag> [--depth <depth>]
```

Run either command in the owning root. `add` loads one reference.
If there is no saved binding, it resolves the selector and creates a
temporary declaration by default. `--record` writes the pin to the
manifest or promotes an existing temporary declaration. Repeated adds
preserve the pin. The first successful add can initialize an eligible
workspace.

`update` resolves the branch or tag of an existing reference and retains
its recorded or temporary status. A commit selector has no update operation.
Both commands return the requested entry in `references`, with its pin and
local availability. Add `--depth` when the operation needs a different fetch
depth. See [adding and promoting references](references.md#add-record-or-update).

## Restore

```text
doctidex [--workspace <directory>] restore [--depth <depth>] [--ref <url> <selector> … | --direct | --all]
```

Choose one scope. Repeat the `--ref` pair for a batch of selected direct
references. The default, `--direct`, requests all direct entries.
`--all` also follows declarations in the pinned commits. The scope starts
from the selected context, including within a reachable referenced
workspace. Restore uses saved commits. Its `references` result describes
the requested direct entries. Within a loaded installation, use
`reference list` to inspect that installation's outgoing bindings. Add
`--depth` when missing pins need a different fetch depth. See [restoration
workflows](references.md#load-recorded-pins).

## Remove

```text
doctidex [--workspace <directory>] reference remove --ref <url> <selector> … [--forget | --temporary]
doctidex [--workspace <directory>] reference remove --keep-direct | --all-temporary | --all | --auto
```

Choose one scope. Selected unload works in a root or referenced context.
Select the owning root for bulk cleanup or when using `--forget` to
delete recorded entries. The selected modifiers `--forget` and
`--temporary` are mutually exclusive. See the
[removal mode table](references.md#unload-and-reclaim) for the effects on
bindings, declarations, and worktrees.

The result includes `removed` for named declarations or bindings selected
by the operation and `reclaimed` for reclaimed installations. Inspect
the remaining bindings with `reference list`.

## Diagnostics and recovery

Normal commands emit a JSON object on standard output. Help and version
emit plain text. A command failure exits with status 1 and writes a
`doctidex:` diagnostic to standard error. A successful `status` can report
`invalid`, `unsupported`, or `recovery-needed`. Inspect the JSON state
before treating the workspace as ready for writes.

For selection errors, inspect the reported workspace and root. For a
malformed or unsupported manifest, verify the directory and CLI version
and preserve the manifest while investigating. When a requested pin cannot
be fetched, check the locator, Git authentication, and availability of the
saved commit. An unloaded reference in scope for future work can remain
unloaded until it is needed.

A shallow fetch failure does not trigger an automatic full-history retry. Retry
with a greater depth, `--depth full`, or `--depth 0`. You can also enrich the
history from an installed reference worktree with a Git fetch operation that
leaves its current detached `HEAD` commit unchanged.

When Skill compatibility is not `matched`, ordinary reference mutations are
blocked. Use `status` to inspect the owning root's Skill record and run
`doctidex install` to prepare an upgrade. `status`, `reference list`, `install`,
`--help`, and `--version` remain available as assistive commands. A Skill
record in a referenced worktree is external context and does not block commands
because its version differs from the CLI used by the owning root. This does not
replace the referenced worktree's own applicable `AGENTS.md` files and Skills.
Read those instructions when reading or evaluating material from the referenced
worktree.

A conflicting temporary and recorded pin requires selecting which declaration
to keep. If the temporary pin is expendable, remove it with selected
`--temporary` and restore the recorded pin. Keep user files and edits when
investigating a path or worktree conflict.

A later write attempts to reconcile an operation in `recovery-needed` state
before starting new work. Retry the intended write and inspect its result.
If a diagnostic identifies unexpected changes at a managed path, preserve the
local state while investigating. The [state protocol](../design/state.md)
explains the preparation and publication boundaries.
