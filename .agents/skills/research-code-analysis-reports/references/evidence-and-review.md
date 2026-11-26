# Evidence and Review

Use this checklist before handing off a code analysis report.

## Evidence

- The report uses the revision it claims to study, and prior conclusions were rechecked rather than copied.
- Source-dependent claims link to specific files or lines; repository-level source rules and boundary annotations are
  respected.
- Each subject-specific concept and named source entity has a source link on its first substantive appearance in the
  report.
- A cross-module report links to the module user reports or equivalent consumer guidance for concepts that require
  deeper module knowledge.
- A substantial module is covered by both a consumer-facing report and an implementation report, or the report states
  why a combined treatment is sufficient.
- A completed cross-module report lists and links every load-bearing module report on its main path.
- A module implementation report starts from and accounts for the contracts and concepts in its user report.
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
- Concept relationships are connected at causal transitions without repeated formulaic summary headings.
- Core concepts are explained concretely enough to be applied, not merely listed or renamed with invented jargon.
- Implementation prose explains design and cooperation before referring readers to source; source links are evidence,
  not a substitute for the explanation.
- Pseudocode, reduced source, tables, or diagrams expose non-obvious order, ownership, state, or failure rules where
  prose alone would be weaker.
- The final concept synthesis covers every central concept and its relationships without becoming an inventory.

## Mainline Self-Containment

- A reader can follow the main design path without opening the source.
- Every difficult implementation path follows from concepts already established in the report.
- Source links let the reader verify the design, not discover the design for the first time.
- The report carries enough conceptual information that it could plausibly guide a redesign of the module or system
  slice, even though it need not be written as a requirements document.

## Final Check

Ask whether a reader can now explain the governing design, perform the main workflow or navigate the main runtime path,
recognize the most important limits, and recover where each central concept is defined without opening the source
first. If not, identify the missing causal link or navigation link and strengthen that part rather than adding another
summary section.
