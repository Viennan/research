---
name: research-code-analysis-reports
description: "Recover a codebase as a readable design narrative: problem, domain entities and services, working vocabulary, public contracts and usage patterns, then contextual source-backed internals. Use for module reports and system or cross-module analyses; every involved child module must have a report before the system report is completed."
---

# Research Code Analysis Reports

This is a guide, not a script. Applicable `AGENTS.md` files remain authoritative for repository layout, source
indexing, and cross-boundary links.

## Outcome

A report should let a reader understand the design that produced the code, not merely what files and symbols exist.
Its information content should approach a requirements and design document:

- what problem the system must solve;
- which domain entities, values, and services the authors invented or adopted;
- what each one means, owns, exposes, and relates to;
- which public interfaces the module exposes and which usage patterns they support;
- how those interfaces compose into the primary workflow and data flow;
- how the implementation realizes that design;
- which constraints, failure modes, and trade-offs follow.

The document need not use a requirements-template format. It must be complete enough that the reader can reason about
the solution without first reconstructing it from source.

## Organize by Reader Comprehension

Do not choose a fixed article category before writing. Usage guidance and implementation explanation are content
modes, not mandatory document types.

- A reader-facing passage explains how to use or operate the system: inputs, outputs, promises, configuration,
  lifecycle, failure behavior, and limits.
- An implementation-facing passage explains how the system realizes those promises: entities, ownership,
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

Choose the report scope from the domain model and reader path. A system-path report may need to explain child entities
and services directly to keep its main story coherent, then link deeper child reports instead of duplicating their
full contract.

When an entity or service is owned by a child-module report, the system-path report should link that child report on
its first substantive appearance and pair it with the source-owned definition. A cross-module entity or service
should lead to its module analysis when one exists; the overview or report index should identify it.

### Require child reports before system synthesis

A system-level or cross-module report has a report dependency layer. Before writing its substantive analysis, inventory
every submodule whose source contract, ownership, state, workflow, implementation, or failure behavior the report must
explain to answer its question. Every such submodule is **involved**, even when the system report can summarize its
behavior without becoming a full module dossier.

The inventory is a prerequisite, not a suggestion:

- If an involved child module has no research report, complete that child-module report first.
- If one already exists, review it against the same fixed revision and revise it when it is incomplete, stale, or
  inconsistent with the system behavior being analyzed.
- Establish and link the child reports before synthesizing the system report's main workflow. The system report still
  explains enough of each child for its own narrative; the linked report owns the deeper contract.
- Record enough of the hierarchy in the overview or report index that a reader can find each child report from the
  system report.

A later stage may add another child report, but that does not retroactively satisfy this rule. If a new involved
submodule is discovered, write or calibrate its report and reopen the affected system analysis before declaring the
system report complete. A system report is not a substitute for the child-module reports it depends on.

## Recover a Domain Model and Shared Language

The goal is not to produce an inventory of nouns or fill in a DDD template. Recover the vocabulary a reader needs in
order to reason about the code with the same entities and services the authors use.

First distinguish the roles that materially matter:

- **Domain entity:** has an identity that survives state changes, plus a lifecycle and meaningful behavior or
  invariants.
- **Value or record:** has no independent lifecycle; its meaning comes from the fields it carries.
- **Domain or application service:** coordinates entities or exposes an operation that does not belong naturally to
  one entity.

Use labels only when they clarify behavior. The source's established names remain the shared vocabulary; do not
rename ordinary mechanisms to make them sound architectural.

For each entity, explain it in its own passage:

- why it exists and what identity selects it;
- every load-bearing field: meaning, source, valid values, default, and whether it may change;
- who creates it, what owns it, and how its state evolves;
- what operations it permits, what invariants it protects, and how it is removed;
- which other entities or services consume it.

Represent its contract with a type declaration using the source language and rewritten explanatory comments. A prose
description without fields is usually too vague; a type excerpt without prose is not an explanation. Source links are
evidence, not a substitute for either.

For each service, explain:

- its responsibility and the lifecycle or workflow it coordinates;
- the operations it exposes and which entities they read or change;
- inputs, outputs, side effects, ordering, and failure behavior;
- a small concrete case that follows data through one operation and shows the before/after state.

Use a short source-derived example or pseudocode when it makes the operation more intuitive. Avoid a method-by-method
catalogue; group operations by the job they perform.

Tables are useful after the explanation for comparison, invariants, or compact relationship summaries. A single table
must not carry the entire domain model. Use a diagram only when several ownership or flow relations are easier to see
than to describe.

### Define working vocabulary, including terms without source types

Do not assume every important term is a declared TypeScript entity, class, or service. Code comments, README prose and
implementation workflows often introduce **working terms** such as “row”, “layer”, “generation”, “tree”, “roster”, or
“surface”. A frequently repeated working term needs its own explanation even when it has no standalone exported type.

For each working term, state:

- the concrete object or relation a reader should picture;
- whether it is a code-defined type, a value inside another type, a filesystem/process concept, or a report
  vocabulary word;
- its identity or selection key;
- its owner and lifetime;
- how it relates to nearby entities and how it changes.

If a term appears frequently, define it at the first useful entry point and reuse it consistently. Do not promote a
working word into a domain entity merely to sound formal, and do not leave a frequently repeated word unexplained
merely because it is absent from exported declarations.

When a working term describes a filesystem or process relationship, show the concrete directory, path, or owner. For
example, “profile-local `node_modules`” must be tied to the profile directory and the package manager that creates it,
not left as an unlocated shorthand.

## Build a Progressive Argument

Do not assemble independent FAQ sections. Each major section should establish something the next section needs. When
the subject changes scale, state explicitly what has been established and which question remains.

For reports with more than a few sections:

- number major headings and nested subsections, such as `## 3 ...`, `### 3.2 ...`;
- keep numbering stable when cross-referencing another section;
- use a compact reading path only when it helps navigation.

Headings should state the argument or question, not merely name a source file. A useful progression commonly moves
from one domain entity, to the collection or aggregate that owns it, to the services that operate on them, then to
larger workflows and difficult paths. Adapt that progression to the subject rather than turning it into a template.

## Follow the Design Recovery Order

Use [design recovery](references/design-recovery.md) for the detailed writing procedure. The governing order is:

1. **Frame the problem.** Identify actors, constraints, success conditions, and what fails without the design.
2. **Recover the domain model.** Define entities, values, services, and the vocabulary that connects them.
3. **Expose the public contract.** State exposed operations/services and show the expected consumer pattern with a
   concrete case.
4. **Explain composition and workflow.** Show how public operations transform domain state and hand work between
   owners; use module composition as the system-level evidence.
5. **Bridge to implementation.** Use contextual source excerpts, reorganized comments, and pseudocode only where it
   adds real abstraction.
6. **Deepen difficult paths.** Explain recovery, cancellation, concurrency, and fallback after the model is usable.
7. **Synthesize.** Restate the shared language and the design commitments that make the implementation coherent.

Do not reverse this order into a source walkthrough. Source navigation supports the design explanation; it cannot
replace it.

## Explain Public Contracts Before Internal Mechanics

After the domain model is usable, a module-level report should make the module's consumer-facing contract explicit
before explaining its internals. Summarize the public entry points, exported services, operations, input/output values,
owners, ordering rules, and failure behavior. Show the expected usage pattern and one concrete case that follows data
through a public operation. A case should show what changes, not merely restate a signature or quote its comment.

The public interface section is an entry and an organizing spine, not a summary that can be forgotten in the remaining
sections. For every important public entry point, explain the caller, preconditions, internal delegation, observable
result, side effects, and failure boundary. A lower-level exported helper is still traceable: identify the public
operation or service method that normally reaches it, or explain why it is a separate embedding seam. Do not introduce
an internal helper in the design narrative without placing it on that path.

Only after that consumer pattern is clear, explain the internal mechanisms that make the contract true. Organize the
mechanism around the established entities and lifecycle rather than as an FAQ or a method-by-method catalogue. Use
reduced source excerpts with enough surrounding context to show the relevant guard, ordering, state transition, or
ownership boundary; add rewritten comments that explain the design consequence. A one-line excerpt usually lacks
enough context unless the line itself is the entire contract or invariant.

Each implementation section should lead with the public operation that triggers it and then descend into the private
or lower-level helpers. This lets the reader know whether a helper is part of profile loading, resolution, boot,
recomposition, browser roster construction, or another public behavior. Add an explicit call-chain diagram or source
excerpt when more than one public operation composes the behavior.

For a system-level or cross-module report, build the main narrative from the child modules' public contracts. Explain
which module produces a value, which module consumes it, how interaction changes ownership, and which system-level
interface or pattern emerges from the composition. This composition is evidence for the meaning and intended use of
the child interfaces, not merely a call graph.

## Bridge Design to Source

Use source excerpts as the bridge from design to implementation:

- select only the lines that expose a contract, ownership rule, transition, or ordering constraint;
- reduce unrelated code and mark omissions;
- rewrite comments so they explain the design decision, not merely restate syntax;
- pair the excerpt with prose that explains what the reader should notice;
- link the full source after the design explanation.
- retain enough surrounding code to show the actual guard, ordering, transition, or ownership boundary; do not
  substitute an abstract diagram for an implementation detail that needs contextual source.

Do not serialize a chapter as a list of function names or a source tour. If the source excerpt can be removed without
losing a design explanation, the prose is incomplete.

Use a diagram for topology, pseudocode for important order, a type excerpt for fields and relationships, and a reduced
source excerpt for implementation constraints. These forms should reinforce one domain model rather than restate each
other.

## Make the Shared Vocabulary Navigable

Each report is read on its own. On the first substantive appearance of a subject-defined entity, service, or named source
entity—including a function, class, type, variable, event, service key, configuration field, or lifecycle state—link
the owning location in the studied repository. Use a file and line fragment for a named entity; a directory is
appropriate for a capability spanning a package. Apply the same rule inside prose, tables, examples, and the
explanation around diagrams. Later references need links only for a new evidence claim.

When a related report owns the deeper domain model, link it on the first substantive appearance as described
under report scopes. Do not require a particular document split merely to create links, and do not let the link
replace the explanation needed by the current reader path.

Do not invent terminology for ordinary mechanisms. Once an entity, value, service, or operation is named, keep using
that term consistently; synonym drift destroys the shared language. Use the source's established names unless a
shorter reader-facing term is clearly explained and consistently useful.

## Preserve Completeness

Do not compress a difficult design into a short summary merely to keep one document small. A report may be long when
the subject requires it.

Split only when the split improves a reader's path through the material, and make the relation between documents clear
from the subject index. A complete domain model and a coherent main workflow take priority over a fixed page budget.

Before handoff, apply [evidence and review](references/evidence-and-review.md).
