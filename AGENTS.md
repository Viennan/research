# Research Repository Guide

## Purpose

This repository is a research workspace. Each investigation studies an external object — a source repository, a
technical blog post, a paper, or similar material — and produces notes that stay readable and traceable on their own.

Research writing lives in this repository's Git history. Doctidex records and loads the exact external Git commits
that support it.

## Layout

```text
.
├── AGENTS.md
├── .agents/skills/          # Doctidex and research Skills
├── .doctidex/
│   └── status.json          # recorded Git pins
└── subjects/                # research documents
    ├── AGENTS.md
    └── <group>/             # subjects that share an object of study
        ├── README.md
        └── <subject>/
            ├── README.md
            ├── sources/     # relative symlinks to pinned checkouts
            ├── <angle>.md
            └── <report-area>/
                ├── overview.md
                ├── <system-report>.md
                └── modules/
                    └── <module>/
                        └── <module-report>.md
```

An `AGENTS.md` file in a subdirectory is a **scoped guide**. It extends the root `AGENTS.md` within that directory.
Read the root guide and every scoped guide on the path to the work.

`subjects/<group>/` holds a **research group**: related subjects that share an object of study, each in its own
`subjects/<group>/<subject>/` directory. A group has a `README.md` naming its scope and listing its subjects.

## Sources

- Read the [bundled Doctidex Skill](.agents/skills/doctidex/SKILL.md) before finding, loading, or changing an external
  Git reference. Manage this repository's direct references from its root.
- Record the exact commit for any source cited in a report, and include `.doctidex/status.json` in the repository
  changes. See the [reference workflows](.agents/skills/doctidex/docs/user/references.md) for adding and restoring pins.
- Keep citations near the documents that rely on them. [Subject guidance](subjects/AGENTS.md#sources) defines the
  source index and how to link through `sources/`.

## Technical Analysis

- Identify the language of a source file before interpreting a construct. TypeScript (`.ts`, `.tsx`) and JavaScript
  (`.js`, `.mjs`, `.cjs`) are different layers here, even when they compile to the same runtime.
- For TypeScript, separate **type-level acceptance** from **runtime behavior**. A construct may compile because of an
  annotation, a type assertion (`as`, `satisfies`), an interface or declaration merge, generics, structural typing, or
  a `tsconfig` option; at runtime it still follows JavaScript semantics.
- Answer at the layer the question targets. Do not explain a TypeScript type-checking question with only a JavaScript
  runtime fact (for example, "functions are objects") when the actual reason is an earlier type assertion or
  declaration. When both layers matter, state them separately.
- If the language or type context is unclear, inspect the extension, imports, declarations, and `tsconfig` before
  answering.

## Agent Scaffolding

- Read [research-scaffolding-builder](.agents/skills/research-scaffolding-builder/SKILL.md) before changing an
  `AGENTS.md` or a Skill under `.agents/skills/`, including changes to where a guide routes a task.
- Follow [subject guidance](subjects/AGENTS.md#writing) before planning, drafting, or substantially revising a code
  analysis report. It routes module and system analyses through the report Skill.
- Use `doctidex install` from the repository root to install the bundled Skill. Follow the
  [Skill installation guide](.agents/skills/doctidex/docs/user/cli.md#skill-installation) when updating the bundle.

## Language

Write `AGENTS.md` and repository-owned Skills in English.

Research reports are primarily written in Chinese by default. Use Chinese for narrative prose, headings, table
descriptions, diagram annotations, and explanatory comments added to source excerpts. Keep source identifiers, file
paths, API and type names, service keys, configuration fields, commands, code literals, and quoted source syntax in
their original form. Introduce an established English term when precision requires it, but do not replace a report
section with a long English explanation.
