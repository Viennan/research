# Work with existing scaffolding

Use this workflow when instructions are hard to find, a local procedure
is repeated, or observed behavior contradicts the guidance.

1. Identify the affected scope and read the root and applicable nested
   `AGENTS.md` files. Find the Skills and authoritative references they use.
2. Put the correction where it applies. Keep shared policy in the root,
   durable local rules in the relevant scope, and reusable procedures in
   a Skill. Use the workspace's reserved prefix for any managed Skill. A
   [scoped trigger](docs/design/scaffolding.md#skill-trigger-guidance) should
   explain what makes a Skill relevant to that directory's work.
3. Check a representative task. Verify that the agent discovers the applicable
   guides, picks the intended Skill, and can follow its links. Bring changes
   to policy or edit authority to the workspace owner.

Use the [scaffolding model](docs/design/scaffolding.md) for definitions and
architecture, including scope, inheritance, managed Skill naming, and bounded
adaptation.

To establish a maintenance workflow, adapt the
[scaffolding-builder template](scaffolding-builder-template.md) into a
workspace-local `SKILL.md`. Record the managed scope and reserved prefix, then
link the builder from the root guide where agents need it. If a builder already
exists, improve the existing workflow with the owner's authorization.

When a new local guide or Skill uses Doctidex concepts or commands, locate the
installed bundle and link from the local file to its entry point or the
specific packaged section. A local instruction can describe when to load a
particular set of references and point to the
[reference workflows](docs/user/references.md) for the procedure. Check the
actual installed path and heading from the location of each local file. See
[terminology and reference links](docs/design/scaffolding.md#terminology-and-reference-links).

## Upgrade the installed Doctidex Skill

When the CLI reports that the installed Skill version differs from the CLI,
run `doctidex install` and read the version-named staging Skill it reports.
Use its current guidance to review the applicable `AGENTS.md` files and managed
Skills, then update the canonical Doctidex Skill and any local scaffolding that
depends on the older guidance. Verify that the canonical frontmatter version
matches the CLI, remove the staging directory, and run `doctidex status`.

The manifest-recorded canonical Skill is the only active Doctidex Skill for the
owning workspace's CLI operations. A staging directory is temporary. A
referenced worktree can carry a different Skill version because its files are
external context, but read and follow that worktree's applicable `AGENTS.md`
files and Skills when reading or evaluating its contents.
