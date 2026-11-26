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
        ├── modules/         # optional module-level studies
        │   └── <module>/
        │       ├── user-guide.md
        │       └── implementation.md
        └── <angle>.md       # findings, comparisons, reproductions, open questions
```

- One directory per [research group](../AGENTS.md): `subjects/<group>/`, lowercase hyphenated, named for the object or
  theme its subjects share. `README.md` in a group directory states the group's scope and lists its subjects.
- One directory per subject inside its group: `subjects/<group>/<subject>/`, lowercase hyphenated, named for the object
  or question under study rather than the tool used to study it.
- `README.md` in a subject directory is its entry point. It states the question or scope, the current status
  (`planned`, `active`, `paused`, or `done`), and that subject's source index.
- `sources/` holds the Refs this subject reads: one directory per pinned source, created through the Twin Skill. It is
  the only managed path inside a subject directory; create it on first use and never edit inside it.
- Cross-module documents sit beside the subject entry point, named for the system path or question they cover.
- Module-level studies live under `modules/<module>/` when the subject has a module map. A substantial module gets a
  consumer-facing `user-guide.md` and an `implementation.md`; a small module may combine them when the subject index
  explains why. Other findings, comparisons, reproductions, and open questions remain beside the entry point.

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
  cross-module or module scope, keep consumer and implementation reports distinct where needed, make concepts and
  source identifiers navigable, explain design before citing source as evidence, integrate concept relationships into
  the argument, ensure a cross-module report's load-bearing modules have reports, and review evidence before handoff.
- Identify the source file's language before interpreting a construct, and keep TypeScript's compile-time rules
  separate from JavaScript's runtime semantics; see [Technical Analysis](../AGENTS.md).
- Write for a reader who does not have the source open: state what was checked, what held, and what did not.
- Keep evidence and interpretation distinguishable, and mark anything inferred, unverified, or already stale.
- Summarize rather than pasting long verbatim excerpts, and quote only what a finding needs.
- Prefer one document per question over one document per browsing session.
