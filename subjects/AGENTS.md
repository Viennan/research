# Research Documents

Scoped guidance for everything under `subjects/`. The root `AGENTS.md` still applies.

## Groups and Subjects

```text
subjects/
└── <group>/
    ├── README.md            # the group's scope and its subject index
    └── <subject>/
        ├── README.md        # question or scope, status, source index
        ├── sources/         # this subject's Refs into imported external revisions
        ├── <angle>.md       # subject-level findings, comparisons, open questions
        └── <report-area>/
            ├── overview.md
            ├── <system-report>.md
            └── modules/
                └── <module>/
                    └── <module-report>.md
```

- One directory per [research group](../AGENTS.md): `subjects/<group>/`, lowercase hyphenated, named for the object or
  theme its subjects share. `README.md` in a group directory states the group's scope and lists its subjects.
- One directory per subject inside its group: `subjects/<group>/<subject>/`, lowercase hyphenated, named for the object
  or question under study rather than the tool used to study it.
- `README.md` in a subject directory is its entry point. It states the question or scope, the current status
  (`planned`, `active`, `paused`, or `done`), and that subject's source index.
- `sources/` holds the Refs this subject reads: one directory per pinned source, created through the Twin Skill. It is
  the only managed path inside a subject directory; create it on first use and never edit inside it.
- Research documents are named for the reader question or design angle they cover. They may sit beside the subject
  entry point or form a **report area** such as `dsh/`; an area's `overview.md` and system-level reports stay at its
  root.
- One report may explain a single module, a parent module coordinating children, or a system path spanning several
  modules. Its scope remains content-led; do not impose user-guide, implementation, or document-type categories.
- A child-module report belongs in a dedicated child-report subdirectory, one directory per module, for example
  `<report-area>/modules/<module>/`. Do not place child-module reports beside the parent overview or system report.
- The area overview or subject `README.md` must identify the child-report hierarchy so every child report is
  discoverable from its system report.
- Before writing a system-level or cross-module report, inventory every involved submodule. If a child-module report
  does not exist, complete it first; if it exists, review and revise it as needed against the same fixed revision.
  Follow the child-first review in
  [research-code-analysis-reports](../.agents/skills/research-code-analysis-reports/SKILL.md#require-child-reports-before-system-synthesis).

## Source Index

- List every source the subject used, imported Installations and external URLs alike, with its identifier and fixed
  revision or URL plus the date it was read.
- Cite the specific source path or URL for each claim that depends on it. A citation into `sources/...` follows the
  boundary annotation rule in the root `AGENTS.md`.

## Imported Sources

- Installation and Ref content is read-only. To build, run, patch, or otherwise experiment with imported code, create
  a Worktree through the Twin Skill rather than editing the Installation, the Ref path inside the subject directory, or
  the installed content.
- Managed Worktrees live under `.doctidex-git/worktrees/`, outside the subject directory. Copy a result into the
  subject directory only when a finding depends on it.

## Writing

- Before drafting or substantially revising a code analysis report, read
  [research-code-analysis-reports](../.agents/skills/research-code-analysis-reports/SKILL.md). Use it to select the
  reader path, define the problem, domain entities and services, build a progressive explanation of workflows and data
  flow, define working vocabulary that has no standalone source type, present public contracts before internal
  mechanisms, bridge the design to annotated source evidence, and review completeness before handoff. For a
  system-level or cross-module report, first follow its child-first inventory and review; do not write the system
  report as a substitute for missing involved child-module reports.
- Use concrete configuration and operation cases to show how inputs become domain objects and changed state. Prefer a
  contextual source excerpt with rewritten comments over an abstract diagram when the reader needs to understand an
  implementation detail; do not turn the implementation section into an FAQ or a signature catalogue.
- Treat public entry points as the report's organizing spine. For each internal helper, private transition, or
  exported internal seam, state the public operation and call chain that reaches it, so the reader can locate the
  implementation inside the module's intended use pattern.
- Identify the source file's language before interpreting a construct, and keep TypeScript's compile-time rules
  separate from JavaScript's runtime semantics; see [Technical Analysis](../AGENTS.md).
- Write for a reader who does not have the source open: state what was checked, what held, and what did not.
- Keep evidence and interpretation distinguishable, and mark anything inferred, unverified, or already stale.
- Summarize rather than pasting long verbatim excerpts, and quote only what a finding needs.
- Prefer one document per question over one document per browsing session.
