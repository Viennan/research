# Evidence and Review

Use this checklist before handing off a code analysis report.

## Evidence

- The report uses the revision it claims to study, and prior conclusions were rechecked rather than copied.
- Source-dependent claims link to specific files or lines; repository-level source rules and boundary annotations are
  respected.
- Code observations, documentation claims, inferred intent, and unverified behavior are distinguishable.
- Type-level acceptance is not presented as runtime enforcement, and runtime facts do not substitute for a type-system
  explanation when the question is type-level.
- Excerpts are short, relevant, and annotated; omitted or rewritten code is labeled.
- Existing tests or probes were run when practical. If they were not run, the report says so and explains what remains
  inferred.
- Conflicts between source, comments, declarations, and docs are explicit.

## Reader Fit

- The chosen report mode matches the reader's task.
- A user guide assumes no access to source and covers the complete normal workflow.
- An implementation analysis follows the runtime or design spine and explains difficult paths at the point where they
  become relevant.
- Advanced mechanics are not used as unexplained prerequisites.
- The report does not force readers through a fixed template that repeats process rules or labels.

## Structure and Style

- Headings describe the subject's actual questions rather than abstract document scaffolding.
- Diagrams are used only where topology, state, or branching is materially clearer than prose or code, and every
  meaningful element is explained.
- The prose is direct and proportionate. Repeated disclaimers, ceremonial motivation, and invented mental-model jargon
  are removed.
- A long report has numbered headings and a compact high-level table of contents.
- Links, anchors, examples, and source indexes resolve.

## Final Check

Ask whether a reader can now explain the governing design, perform the main workflow or navigate the main runtime path,
and recognize the most important limits without opening the source first. If not, identify the missing causal link and
strengthen that part rather than adding another summary section.
