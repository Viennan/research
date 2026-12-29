# Workspace model and selection

A **workspace** is a directory used for a task. It may be a Git working-tree
root, a directory within a Git working tree, or an ordinary directory. A valid
`.doctidex/status.json` identifies a managed workspace. Its references can all
be unloaded, including immediately after distribution.

## What travels with a workspace

The manifest is the part of Doctidex state meant to travel with the
workspace. A recipient can inspect the declared pins after cloning or
copying it and restore the references needed for a task.

| Path | Purpose |
| --- | --- |
| `.doctidex/status.json` | Portable manifest of the workspace's direct recorded references. Each entry stores a remote locator, a typed selector, and the exact commit. |
| `.doctidex/share/git/` | Local worktrees and links that make loaded references visible. The owning root stores the physical worktrees. |
| `.doctidex/local/` | Private state in the owning root, including temporary declarations, current bindings, ownership, and incomplete operations. |
| `<doctidex-home>/share/git/` | Bare Git repositories that supply objects for worktrees across root workspaces. |

The manifest can also record the canonical bundled Skill directory in its
workspace-relative `skill.path` field. The active CLI checks that directory's
Skill version against its own version. A Skill carried inside a referenced
worktree remains external context and is not checked against the CLI operating
the owning root.

In a Git workspace, include `.doctidex/status.json` in version control. The CLI
maintains scoped ignore rules for `share/` and `local/`. Check the manifest's
`tracked` and `ignored` fields in `status`; staging and committing require
normal Git commands. In an ordinary workspace, include the manifest in the copy
you distribute. Generated worktrees, local state, and the home cache remain
local. Temporary references do not appear in the manifest.

Installing the Skill can initialize an eligible workspace so the canonical
Skill path can be recorded. When a manifest has no Skill record, `status`
reports the unregistered state and `doctidex install` can add the record while
preserving the reference declarations.

The effective Doctidex home defaults to `$HOME/.doctidex`. Set
`DOCTIDEX_HOME` to use a different cache. The CLI uses it when an operation
needs Git objects, and existing worktrees retain their recorded backing cache.
Keep the cache directory separate from workspace-managed storage. Cleanup of
local references does not prune the bare cache.

## Selected context and owning root

An **independent workspace** is its own owning root. A **referenced workspace**
is a loaded, commit-pinned installation containing a valid manifest at that
commit. An installed commit with no manifest is a **leaf**. Commands run within an
installation address that commit. They can list its direct references and
restore or unload local bindings. The owning root controls shared
installations, new declarations, and bulk cleanup. A retained worktree that is
no longer reachable must be loaded from its root before restoring through it.

Use `doctidex --workspace <directory> status` to verify an exact target before
operating on it. A relative directory is resolved from the caller's current
directory. The directory must already exist. For an installed checkout, pass
the top of that checkout, either by its returned browse path or physical path.

Without explicit selection, discovery starts from the physical current
directory. Doctidex checks installation ownership before ordinary workspace
discovery, so a branch or tag link and its physical checkout select the same
installed context.

| Starting location | Discovery and first add |
| --- | --- |
| Ordinary directory with a managed ancestor | The nearest managed ancestor is selected. Discovery stops at the user home or filesystem root. |
| Ordinary directory with no managed ancestor | A first successful add can initialize the current directory. |
| Inside a Git working tree | Discovery checks ancestors through the current working-tree root. An enclosing independent workspace beyond that root is outside discovery. |
| Fresh Git subdirectory with no manifest in its ancestry | Run from the Git root or pass an exact `--workspace` target before adding. `--workspace .` deliberately selects the subdirectory itself. |
| Verified installation, including via a generated link | The installed commit supplies the selected context and the registration supplies the owning root. It cannot become an independent root through implicit initialization. |

A malformed or unsupported nearer manifest stops ordinary discovery. Bare
repositories, Git administrative directories, and occupied managed paths are
ineligible for initialization. Help, Skill installation, status, listing,
restore, and removal never initialize the workspace. The first successful
`reference add` is the initialization entry point.

## Find the files you need

An installation lives at
`.doctidex/share/git/<host>/<owner>/<repository>/<commit>/` in its owning root.
Branch and tag paths link to that worktree. Directory separators in names form
real intermediate directories. For example, a branch called `release/v3`
maps to `branch~release/v3~`. A tag of the same name maps to
`tag~release/v3~`. Short aliases can exist when unambiguous. The CLI returns the
qualified path, which avoids choosing the wrong alias or commit.

The same repository and commit can serve several declaring workspaces in one
root. Their branch or tag links can still point to different pins. A path that
exists on disk may be an installation shared with another reference or an
orphan awaiting cleanup. Use the selected context's `reference list` to
confirm that the intended binding is loaded, then browse the returned path.

Doctidex fetches one history layer by default. If more parent history is needed
for reading a pinned reference, use `--depth` during a fetch-triggering command
or run a Git history-enrichment operation from the installed worktree that
leaves its current detached `HEAD` commit unchanged. History depth is local
cache state and is not recorded in the manifest.

For the manifest format and installation ownership rules, see the
[workspace model](../design/workspace-model.md).
