# Reference graph and materialization

A **reference** is an outgoing declaration in a workspace from a repository
identity and typed selector to its pinned commit. A recorded reference lives
in that workspace's manifest. A temporary reference belongs to an independent
root's local state. Resolving a branch or tag supplies a pin. A repeated add
or restore preserves that pin. Updating an existing branch or tag deliberately
resolves it again.

An **installation** is a detached Git worktree identified by owning root,
repository identity, and commit. Within a root, multiple references can
share one installation. Two roots can share the home cache while owning
independent installations. Repository identity is based on host, namespace,
and repository path, with the normalization rules in the
[selector reference](../user/references.md#identify-and-inspect-a-reference).
Git authentication and transport rewriting are handled when accessing the
remote.

## Project references onto the filesystem

A root installation is stored at
`.doctidex/share/git/<host>/<owner>/<repository>/<commit>/`. The selected
context's qualified revision link gives the agent a path for its binding.
Branch and tag names use separate prefixes and keep intermediate directory
components. A tail marker distinguishes the terminal link from a directory
prefix. Branch `release` and branch `release/v3`, for instance, can be
mapped to `branch~release~` and `branch~release/v3~` when both pins are
recorded. Short aliases are secondary and depend on uniqueness in that
context. A root commit reference can use the installation path directly.

A reference is **loaded** when its published binding and verified target
are usable. An absent worktree or binding leaves a reference **unloaded**.
An occupied path or a conflicting target can prevent materialization. The
manifest remains the source of portable declarations. A visible installation
path alone does not establish a loaded binding.

## Restore a selected scope

Selected restoration plans only named direct bindings. Direct restoration
plans all direct bindings. A recursive restore follows the declarations at
each pinned target commit.
The traversal records each edge and expands a repository and commit pair
once per batch. It retains a back edge without expanding its target again.
A reference back to the editable root's repository can point to a detached
snapshot of that repository. The editable root and the snapshot keep their
own declarations.

For example, two referenced workspaces can both declare `Guide` on `main`
at different pins. Recursion installs both commits in the owning root and
publishes a different link in each declaring workspace. If both declare the
same pin, the links share a worktree. Batches reuse existing installations and
may reuse committed manifests read on earlier runs. Unloaded references
outside the requested scope need no fetch or traversal.

When a requested pin is absent, restore asks Git for the exact commit.
Failure to obtain it leaves the declaration intact. Preparation failure
leaves the prior loaded bindings available. See
[publication and recovery](state.md) for failures during publication itself.

## Remove bindings and reclaim installations

Selected unload removes a local binding. Root-local temporary declarations
can be cleared in bulk. Recorded declarations remain available for restore
unless the caller explicitly forgets them. The loaded graph can therefore be
smaller than the declared graph.

Automatic cleanup starts at the root and marks every installation reachable
through loaded bindings. Root-owned installations outside that set are
orphans, including members of a disconnected cycle. Cleanup can reclaim
verified, clean orphan worktrees without opening or fetching unloaded
references. A reachable installation remains available through its surviving
bindings. A modified worktree or an ambiguous path blocks reclamation.
See [removal modes](../user/references.md#unload-and-reclaim).
