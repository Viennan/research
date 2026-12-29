# Using Doctidex

Doctidex organizes AI agent workspaces with guidance for scoped `AGENTS.md` files
and Skills, and loads pinned Git references on demand. It works in Git working
trees and ordinary directories.

## Get started

Use Node.js 24 or newer and Git on PATH. To install the stable package from npm,
run `npm install --global @wh3r0/doctidex`.

From a Doctidex source checkout, run `npm pack` to build a local archive,
then `npm install --global <archive.tgz>` to install it. Run `doctidex --help`
to see the available commands.

From the intended workspace, run:

```sh
doctidex install
doctidex status
```

Have your agent read the installed `.agents/skills/doctidex/SKILL.md`. Its
scaffolding guide and local builder template can be used before any references
are configured. The CLI and workspace reference documents are included too. Use
`doctidex install --path <directory>` for a different Skills directory.

To explore a new reference, replace the example URL and branch with the ones
needed for the task:

```sh
doctidex reference add https://github.com/example/guide.git branch:main
doctidex reference list
```

Browse the returned path. This example creates a temporary reference. If the
workspace already records the reference, use `restore --ref <url> <selector>`
to load its existing pin. See [reference workflows](references.md) before
recording, updating, or removing it.

## Documentation

- [Workspace model and selection](workspace.md) covers portable state, local
  paths, and choosing the correct root or referenced context.
- [Reference workflows](references.md) covers selecting commits, recording
  pins, restoring on demand, and reclaiming installations.
- [CLI interface and recovery](cli.md) covers syntax, Skill installation,
  results, diagnostics, and recovery.
- [Design Reference](../design/README.md) explains the scaffolding model,
  workspace ownership, and reference invariants.
