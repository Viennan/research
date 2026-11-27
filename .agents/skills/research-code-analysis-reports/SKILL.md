---
name: research-code-analysis-reports
description: "Reconstruct a codebase as a readable design system: problem and requirements, concept space, workflows and data flow, then annotated source evidence. Use when explaining complex software for users, maintainers, contributors, or design reviewers."
---

# Research Code Analysis Reports

This is a guide, not a script. Applicable `AGENTS.md` files remain authoritative for repository layout, source
indexing, and cross-boundary links.

## Outcome

A report should let a reader understand the design that produced the code, not merely what files and symbols exist.
Its information content should approach a requirements and design document:

- what problem the system must solve;
- which concepts the authors invented or adopted;
- what each concept means, owns, exposes, and relates to;
- how the concepts compose into the primary workflow and data flow;
- how the implementation realizes that design;
- which constraints, failure modes, and trade-offs follow.

The document need not use a requirements-template format. It must be complete enough that the reader can reason about
the solution without first reconstructing it from source.

## Organize by Reader Comprehension

Do not choose a fixed article category before writing. Usage guidance and implementation explanation are content
modes, not mandatory document types.

- A reader-facing passage explains how to use or operate the system: inputs, outputs, promises, configuration,
  lifecycle, failure behavior, and limits.
- An implementation-facing passage explains how the system realizes those promises: concepts, ownership,
  coordination, state transitions, persistence, cancellation, and recovery.

“User” is a content perspective, not a document category. It is the external usage pattern and knowledge constructed
by a module, service, or system path. For an internal module, the modules that consume it are its users. A
cross-module report therefore needs the consumer-facing consequences that are hard to see inside one child module,
even when its main narrative explains implementation.

One report may contain both modes when they share one governing story. Separate documents when readers need different
paths through a large body of material, not merely because the content mentions both usage and implementation.

The same rule applies to module scope. A report about one package and a report about a parent module coordinating
children are both valid report scopes. Cross-module analysis is a content relationship, not a required document type.

## Coordinate Report Scopes

Choose the report scope from the concept space and reader path. A system-path report may need to explain child
concepts directly to keep its main story coherent, then link deeper child reports instead of duplicating their full
contract.

When a concept is owned by a child-module report, the system-path report should link that child report on the
concept's first substantive appearance and pair it with the source-owned definition. A cross-module concept should
lead to its module analysis when one exists; the overview or report index should identify it.

Before completing a report that spans modules, write or calibrate every child report that owns a load-bearing concept
on its main path. This requirement applies to the report's scope, not to the whole repository. A later stage may add
more child reports; a finished system-path report may not leave its own central concepts without a deeper explanation.

## Follow the Design Recovery Order

Use [design recovery](references/design-recovery.md) for the detailed writing procedure. The governing order is:

1. **Frame the problem.** Identify the job, actors, constraints, success conditions, and what fails without the
   design.
2. **Build the concept space.** Define the small set of concepts that make the solution coherent.
3. **Explain the solution construction.** Show the main control flow and data flow using those concepts.
4. **Bridge to implementation.** Use reduced source, pseudocode, diagrams, and reorganized comments to show how the
   design is realized.
5. **Deepen difficult paths.** Place reentrancy, recovery, cancellation, failure, and similar details after the reader
   has the concepts needed to understand them.
6. **Synthesize.** End with a coherent explanation of the concept model and its limits, not an inventory.

Do not reverse this order into a source walkthrough. Source navigation supports the design explanation; it cannot
replace it.

## Establish the Concept Space

For every important concept, state enough to make it usable:

- its name and purpose;
- the state or fields it owns;
- the identity used to find or compare it;
- inputs, outputs, and the actor that creates it;
- its lifecycle and disposal behavior;
- invariants and failure conditions;
- relationships to other concepts.

A phrase such as "the registry manages plugins" is insufficient. Explain what a registry entry contains, what key
selects it, who owns its lifetime, what another subsystem observes, and how replacement or removal behaves.

Use a compact table for field and relationship comparisons, a type declaration for a contract, and a diagram when
multiple concepts have a nontrivial ownership or flow relation. Do not use one medium exclusively when another makes
the design materially clearer.

## Explain the Solution Construction

After introducing the concepts, show how they build the whole:

- the main end-to-end workflow;
- the data that moves and where it is stored;
- which concept owns each transition;
- the boundary where one subsystem hands work to another;
- the stable paths that must hold before discussing exceptional paths.

Start with the large framework, then fill details. A reader should know what the system is doing and why before
encountering local branches, helper objects, or recovery corner cases.

Pseudocode is useful when code order is obscured by diagnostics, platform plumbing, or configuration. A sequence of
generic steps is not enough when the actual flow has meaningful ownership, barriers, or state transitions.

## Keep Concept Relationships Visible

At natural boundaries between major phases, reconnect the concepts already introduced: state which ownership or
dependency relation now matters, what changed, and what it enables next. Put this synthesis in the surrounding
prose or in a small diagram; do not create a repeated “relationship summary” heading after every section.

A “core insight” is useful only when it states a concrete relationship about ownership, identity, ordering, lifetime,
or failure. Use it sparingly and avoid invented terminology that makes the model harder to remember.

## Bridge Design to Source

Use source excerpts as the bridge from design to implementation:

- select only the lines that expose a contract, ownership rule, transition, or ordering constraint;
- reduce unrelated code and mark omissions;
- rewrite comments so they explain the design decision, not merely restate syntax;
- pair the excerpt with prose that explains what the reader should notice;
- link the full source after the design explanation.

Do not serialize a chapter as a list of function names or a source tour. If the source excerpt can be removed without
losing a design explanation, the prose is incomplete.

Use a diagram for topology, pseudocode for important order, a type excerpt for fields and relationships, and a reduced
source excerpt for implementation constraints. These forms should reinforce one concept model rather than restate each
other.

## Make Concepts Navigable

Each report is read on its own. On the first substantive appearance of a subject-defined concept or named source
entity—including a function, class, type, variable, event, service key, configuration field, or lifecycle state—link
the owning location in the studied repository. Use a file and line fragment for a named entity; a directory is
appropriate for a capability spanning a package. Apply the same rule inside prose, tables, examples, and the
explanation around diagrams. Later references need links only for a new evidence claim.

When a related report owns the deeper concept model, link it on the first substantive concept appearance as described
under report scopes. Do not require a particular document split merely to create links, and do not let the link
replace the explanation needed by the current reader path.

Do not invent terminology for ordinary mechanisms. Use the source's established names unless a shorter reader-facing
term is clearly explained and consistently useful.

## Preserve Completeness

Do not compress a difficult design into a short summary merely to keep one document small. A report may be long when
the subject requires it.

Split only when the split improves a reader's path through the material, and make the relation between documents clear
from the subject index. A complete concept space and a coherent main workflow take priority over a fixed page budget.

Before handoff, apply [evidence and review](references/evidence-and-review.md).
