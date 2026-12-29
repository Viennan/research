# Reference workflows

Use this guide after checking the selected workspace and owning root. See
[workspace selection](workspace.md#selected-context-and-owning-root) and
[inspection results](cli.md#inspect-a-context).

## Identify and inspect a reference

Within a context, a repository identity and a typed selector identify a
reference. Use `branch:main`, `tag:v3.0.0`, or `commit:<full-id>`. A branch
and a tag of the same name are separate selectors. For a commit selector,
supply the full lowercase Git object ID. For branch and tag selectors, use
the literal name without `refs/heads/` or `refs/tags/`.

Use a Git HTTP(S) or SSH locator with a repository owner or namespace.
Equivalent locators such as `https://github.com/example/guide.git` and
`git@github.com:example/guide.git` identify the same repository. Doctidex
normalizes the host, default port, and final `.git` suffix. Preserve path case,
namespace, and non-default ports. Host aliases and mirrors may be separate
identities. Use Git credential configuration for authenticated access.

```sh
doctidex --workspace . reference list
```

Inspect `recorded`, `commit`, `availability`, and `path` for the relevant
entry. A recorded entry can be unloaded without making the workspace invalid.

## Add, record, or update

Use the owning root. Adding loads one direct reference. A new reference is
temporary unless you provide `--record`.

```sh
doctidex reference add https://github.com/example/guide.git branch:main
doctidex reference add https://github.com/example/guide.git branch:main --record
doctidex reference add https://github.com/example/guide.git branch:main --depth 5
```

The second add promotes the existing temporary reference at its current pin.
Repeating the add without `--record` preserves the current pin and any existing
recorded status. To deliberately follow a newer branch or tag, use:

```sh
doctidex reference update https://github.com/example/guide.git branch:main
```

Update requires an existing branch or tag reference. It resolves the current
remote selector and keeps the existing recorded or temporary status. If both
the old and the new commit are useful, add a separate `commit:<full-id>`
reference for the old pin before updating.

Fetch depth is an operation option. Omit it for the default one-layer shallow
fetch. Use a positive integer for a bounded history, or use `--depth full` and
`--depth 0` for complete history. Doctidex does not record the option in the
manifest or reference identity. If the requested commit is already in the
cache, Doctidex reuses it without fetching again.

## Load recorded pins

Choose one mode per invocation. A batch preserves loaded references outside
its scope and keeps the declarations intact. In the root, direct scope covers
recorded references and surviving temporary declarations. Inside an installed
workspace, it uses that commit's recorded direct references.

| Mode | Scope |
| --- | --- |
| Repeated `--ref <url> <selector>` | The named direct references in this context. Use this when you know which references the task needs. |
| No option or `--direct` | All direct references in this context, without expanding their outgoing manifests. |
| `--all` | All direct and transitive references reachable from this context. Use when the task needs that wider context. |

```sh
doctidex restore \
  --ref https://github.com/example/guide.git branch:main \
  --ref https://github.com/example/api.git tag:v3.0.0
```

Use `--depth 0` or `--depth full` when restore needs complete history:

```sh
doctidex restore --depth full --direct
```

Restore resolves the saved pin from cached objects or fetches that exact commit.
It reports a missing commit when Git cannot obtain it. Maintenance of a
branch or tag on the remote does not change the record. A failed restore
batch preserves previously loaded bindings.

The default shallow fetch is sufficient for files and metadata at the pinned
commit. When parent history is needed, enter the installed reference worktree
and use a Git history-enrichment operation such as `git fetch --deepen` or
`git fetch --unshallow`. Preserve the worktree's current detached `HEAD` commit
while doing so. The additional objects remain local cache state and do not
change the recorded reference.

For nested exploration, use the path returned for a loaded reference and run
`doctidex status` there. If the role is `referenced`, list its outgoing
references and restore the ones needed for the task. If the role is `leaf`,
that commit declares no outgoing references. Root worktrees are reused, even
when two referenced workspaces bind the same name to different commits.

### Share a workspace with a pinned reference

Add or promote the reference with `--record`, then inspect the saved
`commit` with `reference list`. In Git, include `.doctidex/status.json`
when you stage and commit the workspace's changes. In an ordinary
workspace, include the manifest when copying the workspace. A recipient
can run `reference list` immediately and restore the needed pins later.
See [what travels with a workspace](workspace.md#what-travels-with-a-workspace).

## Unload and reclaim

Selected removal can address direct references in either a root or referenced
workspace. Bulk modes require the owning root. For all modes, declarations in
`.doctidex/status.json` survive unless selected removal includes `--forget`.

| Mode | Effect |
| --- | --- |
| `--ref <url> <selector>` | Unload a selected binding. If temporary, remove its local declaration as well. Repeat `--ref` for multiple selections. |
| Selected `--forget` | From the root, unload and remove the named recorded declarations. A later restore cannot use those deleted entries. |
| Selected `--temporary` | Select a temporary declaration when a recorded and temporary pin have the same key. Preserve the recorded pin. |
| `--all-temporary` | Clear the root's temporary declarations and bindings, including temporary entries that are already unloaded. Shared installations remain available to loaded recorded bindings. |
| `--auto` | Reclaim orphan installations unreachable through loaded references. |
| `--keep-direct` | Keep the root's currently loaded direct references and their installations. Unload descendant bindings and reclaim installations outside that set. |
| `--all` | Unload all local references, reclaim installations, and clear temporary declarations at the root. Recorded pins remain available for restore. |

Selected removal and `--all-temporary` can leave an orphan worktree. Run
`--auto` to reclaim it when appropriate. A worktree still needed by another
loaded reference stays available. If cleanup reports edited files or
unrecognized ownership, inspect the reported path and preserve the local data.
