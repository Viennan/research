# Research Documents

Scoped guidance for everything under `subjects/`. The root `AGENTS.md` still applies.

## Groups and Subjects

```text
subjects/
└── <group>/
    ├── README.md            # the group's scope and its subject index
    └── <subject>/
        ├── README.md        # question or scope, status, source index
        ├── sources/         # relative symlinks to pinned Git checkouts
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

## Sources

- List each source in the subject's `README.md`. For Git sources, give the repository URL, full commit, access date,
  and local link. Include a tag or branch name when it helps readers identify the revision. For papers and other web
  material, give the URL and access date. Keep a local copy when a finding depends on that exact artifact.
- Keep a short relative symlink `sources/<name>` for each Git checkout cited by the subject. Use a lowercase hyphenated
  name and point the symlink to the commit directory under `.doctidex/share/git/`. Keep the symlink in Git alongside
  the recorded pin. Cite the specific source file through the symlink using a relative Markdown link.
- When a source symlink is unresolved after cloning, load its recorded pin from the repository root using the
  [restore workflow](../.agents/skills/doctidex/docs/user/references.md#load-recorded-pins).
- Treat pinned checkouts as read-only evidence. Use a separate checkout at the same commit for edits or experiments
  that write files.

## Writing

- Before drafting or substantially revising a code analysis report, read
  [research-code-analysis-reports](../.agents/skills/research-code-analysis-reports/SKILL.md). Use it to select the
  reader path, define the problem, domain entities and services, build a progressive explanation of workflows and data
  flow, define working vocabulary that has no standalone source type, present public contracts before internal
  mechanisms, connect the design to source excerpts, and review completeness before handoff. For a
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
