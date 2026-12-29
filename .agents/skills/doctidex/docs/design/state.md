# State publication and recovery

The root owns the coordinated view of its manifest, checked-out installations,
and generated links. A command working in a referenced context writes its
local bindings through that root. A portable copy restores from its manifest
and rebuilds the generated view.

## Coordination boundaries

Workspace operations coordinate per canonical root, including initial publication
before a manifest exists. An operation rechecks its context after acquiring
coordination. Roots may share Git objects, so access that changes a bare
repository or its worktree registrations also coordinates by cache path.
Workspace coordination precedes cache coordination. An operation holds at
most one cache entry at a time.

This contract applies to Doctidex processes using the same per-user runtime
directory. The runtime directory is selected through `XDG_RUNTIME_DIR` or
the system `/tmp` location. Filesystem browsers and external commands do not
participate in the protocol. They may observe individual links changing
during a batch and should keep managed paths under CLI control.

## Preparation and publication

A write plans its requested scope, checks expected file and link values, and
writes an operation record under the root's local state. It prepares any
missing installations before switching published bindings. The operation
record distinguishes work still in preparation from work ready to publish.

Once it is ready, the CLI applies the planned link and file changes and
performs any requested worktree reclamation. Changes use individual filesystem
replacements, so the operation record connects steps that span several paths.
The record is removed after completion. A successful on-demand restore
publishes its requested scope. Other unloaded references remain valid.

## Resume an interrupted write

An inspection can return `recovery-needed` while a prior write is incomplete.
A later write attempts recovery first. Incomplete preparation can be abandoned
and its known worktrees removed. Once publication has begun, recovery checks
the affected files and links against the recorded before and intended values
and resumes the recorded change. Unexpected content can prevent safe progress
and is reported for investigation. Downloaded Git objects can remain in the
cache after a failed operation.

Use [CLI diagnostics](../user/cli.md#diagnostics-and-recovery) for the
observable result. The publication protocol preserves user edits when
ownership or expected state cannot be established.
