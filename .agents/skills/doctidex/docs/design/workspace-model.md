# Workspace model

A workspace is identified locally by the physical path of its directory.
It becomes a managed workspace when it contains a valid portable manifest.
Neither the presence of a Git working tree nor the availability of referenced
files determines whether it is managed.

A **workspace context** consists of the selected workspace and its owning root.
The selected workspace determines which declarations a command sees. The
owning root controls local bindings and worktrees. For an independent
workspace these directories are the same. An installed commit can declare
its own references and act as a **referenced workspace**. An installed commit
with no manifest is a **leaf**. Both use the root that installed them.

## Manifest format

The regular file `.doctidex/status.json` is the portable manifest. Its
`formatVersion` is independent of the CLI version. Version 1 defines a
`references` array of direct recorded declarations. An empty array is valid.

```json
{
  "formatVersion": 1,
  "skill": {
    "path": ".agents/skills/doctidex"
  },
  "references": [
    {
      "url": "https://github.com/example/guide.git",
      "selector": { "kind": "branch", "value": "release/v3" },
      "commit": "0123456789abcdef0123456789abcdef01234567"
    }
  ]
}
```

The optional `skill.path` records the canonical Doctidex Skill directory
relative to the owning workspace. It uses `/` separators and cannot escape the
workspace. A manifest without this field is a legacy unregistered workspace
until `doctidex install` records its Skill path. The manifest format remains
version 1.

Each declaration stores a credential-free remote locator, a selector of kind
`branch`, `tag`, or `commit`, and a full lowercase 40- or 64-character hex
commit ID. A commit selector must equal the saved commit. A branch and a tag
with the same name can coexist. The combination of normalized repository
identity and typed selector must be unique in this array.

The manifest belongs to the declaring workspace. It does not carry transitive
references, temporary declarations, checkout paths, or local availability.
Doctidex writes recorded entries in deterministic order. In a Git workspace the
user stages and commits the manifest. A pinned referenced workspace obtains
its declarations from the committed tree, so its local view cannot change
those pins.

The active Skill check applies to the owning root of the current command. A
manifest committed inside a referenced worktree can carry its own Skill path
and version, but the current CLI does not compare that metadata. Referenced
worktrees are external context and can use a different CLI and Skill version.

## Context selection

Discovery first checks whether the physical starting path lies in a managed
installation. Ownership requires a matching entry in the root's local index
and a worktree whose location, backing Git repository, and pin agree with that
entry. This check crosses the installed checkout's Git boundary. For example,
entering a generated branch link and entering its physical checkout select
the same context. An unresolved ownership claim under a managed share is a
conflict.

For independent workspaces, `--workspace` selects the exact existing
directory. An implicit selection searches ancestors for the nearest manifest,
ending at the Git working-tree root inside Git and before the user home or
filesystem root outside Git. An invalid or unsupported candidate stops the
search. Git administrative areas cannot become workspaces.

A first reference add can initialize an eligible directory. Skill installation
can also initialize an eligible workspace when it needs to record the
canonical Skill path. For implicit selection, a fresh Git workspace can
initialize at the working-tree root and a fresh ordinary workspace at the
current directory. An explicit selection can name a Git subdirectory. Reads,
restore, and removal do not initialize workspaces. The CLI checks reserved
paths before publication and revalidates context under root coordination.

## Storage boundaries

The root records temporary declarations, installation ownership, published
bindings, and incomplete operations under `.doctidex/local/`. Local links
live under each declaring workspace's `.doctidex/share/git/`. The root
also stores shared worktrees there. The CLI manages Git ignore rules for the
root's generated state. A distributed workspace needs its manifest to regain
its references. Recipients can decide which references to load.

The effective Doctidex home supplies a bare Git repository per identity at
`share/git/<host>/<owner>/<repository>/`. Use `DOCTIDEX_HOME` to override
`$HOME/.doctidex`. The cache has no authority over which references a
workspace records. Each installation keeps its registered backing cache.

See [workspace selection and browsing](../user/workspace.md) for user-facing
discovery rules and [publication and recovery](state.md) for write boundaries.
