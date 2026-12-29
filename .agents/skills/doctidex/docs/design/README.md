# Doctidex Design Reference

Doctidex organizes the instructions and knowledge available to agents in a
workspace. Scaffolding defines how agents discover and apply instructions.
External references make knowledge from Git repositories available at fixed
revisions. A workspace can use either capability independently.

## Architecture

The workspace's `AGENTS.md` hierarchy and Skills govern agent work. The
[scaffolding model](scaffolding.md) defines their scopes, placement, discovery,
and maintenance authority. The CLI distributes the guidance and the
workspace owner determines which local changes agents may make.

External references separate portable intent from local availability. The
[workspace model](workspace-model.md) defines the manifest and explains how
a command selects its context and finds the owning root. The
[reference graph](reference-graph.md) defines how declarations become local
bindings and how roots share installations and recover disk space.

The [state protocol](state.md) describes publication, process coordination,
and recovery. Its guarantees apply to CLI commands that share the relevant
coordination boundaries. For command syntax and user-facing behavior, use
the [User Guide](../user/README.md).
