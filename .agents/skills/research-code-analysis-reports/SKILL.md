---
name: research-code-analysis-reports
description: Plan, write, and review design-first cross-module and module reports with explicit consumer contracts, source-linked concepts, pseudocode or diagrams, and evidence-backed implementation analysis. Use when an investigation must explain an unfamiliar or complex codebase for users, maintainers, contributors, or design reviewers.
---

# Research Code Analysis Reports

This is a guide, not a script. It governs the substance of code analysis reports; the applicable `AGENTS.md` files
remain authoritative for repository layout, sources, citations, and cross-boundary links.

## Deliberate Goal

Treat a code analysis report as a design-recovery argument, not an inventory of files or symbols. Its outcome is to
help a reader understand what problem the codebase addresses, which design commitments make the implementation
coherent, and what those commitments imply for use, extension, maintenance, or change.

A strong report carries information comparable to the requirements, concepts, and design decisions that could have
produced the code. It need not adopt a requirements-document format; it must contain enough design substance that a
reader can understand why the software is structured as it is without reconstructing the design from source.

Code volume may make complete human review impractical. Use source inspection, official documentation, tests, and
reasoned inference to build the strongest account available, while keeping evidence distinguishable from
interpretation. Do not claim access to the author's actual intent; label reconstructed intent and alternatives as
inference.

## Choose the Report Scope

Start by deciding whether the investigation is cross-module or module-level. They answer different questions and
should not be forced into one document.

A **cross-module report** follows one system-level operation across several modules. It is naturally an implementation
analysis, because its central work is explaining module boundaries, data flow, ownership, and runtime coordination. It
must also carry the user-facing knowledge that only becomes clear across modules: the external usage model, the
consequences for callers and operators, and links to the relevant module reports. A cross-module report does not need
to teach every internal concept in full; when a module concept becomes load-bearing, link its module report and keep
only the detail needed to understand the system-level path.

A **module user report** explains the external use model a module constructs. Its user may be a human, an application,
or another module. For a purely internal module, its consumers are its users. Cover the concepts a consumer must know,
the normal call or composition form, inputs and outputs, ownership and lifecycle, failure behavior, extension points,
and limits. State the design promises and concept model that the implementation report must explain. Do not describe
private implementation mechanics unless they change how consumers must use the module.

A **module implementation report** explains how the module fulfills and constrains that usage model. Recover the
runtime path, state ownership, invariants, difficult transitions, error containment, and design trade-offs. Start from
the interfaces, promises, and concepts introduced by the module user report, then explain the design mechanisms that
realize them. It should be readable as the implementation companion to the module user report, not as a second user
guide or a function-by-function source tour.

For substantial modules, produce both reports. If a module is small enough that two documents would duplicate each
other, state why the combined treatment is appropriate. Use one folder per module under a `modules/` directory in the
subject unless repository guidance defines another layout:

```text
modules/<module>/
├── user-guide.md
└── implementation.md
```

A module folder may group several packages only when they form one coherent external usage model and one coherent
implementation boundary.

For detailed writing guidance, read only the matching reference:

- [Cross-module analysis](references/cross-module-analysis.md)
- [User and consumer guide](references/user-guide.md)
- [Implementation analysis](references/implementation-analysis.md)

Before handoff, apply [Evidence and review](references/evidence-and-review.md).

## Correspond User and Implementation Content

Treat the module user report as the statement of externally meaningful promises and concepts. The implementation report
must account for those promises and concepts through design: data ownership, control flow, state transitions,
cooperation rules, extension mechanisms, and failure containment.

The correspondence may be explicit through a compact table mapping a consumer-facing promise to its implementation
mechanism, or implicit through matching section concepts. In either case, a reader must be able to answer:

- what the user of this module can rely on;
- which implementation design makes that reliance possible;
- which part of the source is evidence for that design;
- what constraint or failure exists because of the design.

Do not create an implementation section merely by walking through functions named in the user report.

## Make Concepts Navigable

Each report is read on its own. On the first substantive appearance of a subject-defined concept in that report, link
the concept to its owning location in the studied source repository. A directory link is appropriate for a capability
that spans a package; prefer a file link for a specific interface, type, function, class, variable, event, service key,
configuration field, or lifecycle state, and add a line fragment when the repository supports it.

Apply the same rule to source identifiers quoted in prose, tables, diagrams, and examples: the first occurrence of a
function, class, type, variable, event, or service key should be a link. A Markdown table cell can carry the link; for
a code block or diagram that cannot, introduce and link the identifier in the surrounding prose first. Later mentions
do not need repeated links unless a new evidence claim needs its own navigation. Follow the repository's cross-boundary
annotation rules at every source link.

Do not invent a glossary entry for a generic language or protocol concept that the studied source does not own. When
such a term matters, link an authoritative external definition or explain it locally. A report's source links should
show where its subject vocabulary comes from, not decorate ordinary prose.

## Make Source Evidence, Not the Narrative

Source code supports a design explanation; it does not replace one. Do not serialize a chapter as a sequence of
function names, inputs, returns, and source links. Explain the concept model and cooperation first, then use compact
source excerpts, pseudocode, tables, or diagrams to make the non-obvious decision inspectable.

Use pseudocode when it exposes the important order, state ownership, or branch without preserving incidental code
details. Use a source excerpt when the exact contract or branch order matters and prose would be less precise. Label
rewritten or abridged forms. Link the corresponding source after the explanation.

A difficult implementation path should follow from the report's established design framework: show which concept or
cross-concept constraint makes the path non-obvious, then explain how the code resolves it. Do not introduce a "why"
section from an isolated function that the reader has not been given concepts to reason about.

## Build Concept Relationships

Introduce each concept when the governing story first needs it, then explicitly reconnect it to the established model.
At causal transitions, weave the connection into the prose: name the new concept, say what it depends on or owns, and
show what it enables next. Do not create a repeated "relationship summary" heading or append a formulaic recap after
every section. A compact table or diagram is useful only when several relationships are easier to compare at once.

Use a "core insight" sparingly when it crystallizes a non-obvious relationship, but express the insight as a concrete
claim about ownership, identity, ordering, lifetime, or failure. Avoid invented metaphors and grand terminology that
raise the reader's interpretation cost.

End the report with a key-concept synthesis that explains the central concepts and how they fit together. The synthesis
may use a diagram or comparison table, but each important concept needs an intelligible explanation: what problem it
solves, what it owns or transforms, and why another concept depends on it. Do not turn this into an alphabetical
glossary, a bare list, or a package inventory.

## Recover Module Concepts

For a module-level report, identify the small set of concepts that carry the module's design before drafting. A useful
concept model commonly includes the module's request or input, its central state owner, its identity or registry key,
the main transformation or execution boundary, its lifecycle, and the failure boundary that consumers must respect.

Explain each concept at the point where the workflow needs it:

- what problem it solves and what would be missing without it;
- what it owns, transforms, or exposes;
- how a consumer encounters it;
- what invariant or failure mode follows from it;
- how it relates to the other module concepts.

Keep the set small and concrete. Do not rename ordinary mechanisms with house jargon merely to make them sound like
design concepts.

## Establish the Governing Story

Before drafting, identify the smallest story that explains how the codebase actually works. It may be a usage pattern,
an execution path, a state machine, a data flow, a trust boundary, or a composition rule. Organize the report around
that story rather than around the source tree or an abstract taxonomy.

Let concepts enter when the governing story needs them. For example, explain a core call form before the abstractions it
invokes, then use that form to derive ownership, lifetime, and extension semantics. A reader should be able to answer
what happens next and why without already knowing the implementation.

Read the pinned code for the current investigation. Earlier reports are hypotheses and navigation aids, not authority;
recheck their claims against the relevant revision before carrying them forward.

## Advance by Vertical Slices

An **overview** selects research and reading routes, not the full findings. A **cross-module report** follows one of
those routes through several modules. Module reports deepen the concepts encountered on that route.

Advance them together. When an overview schedules a cross-module question, identify the modules that carry its
load-bearing concepts and queue their user and implementation reports. Do not wait for every module report before
drafting a cross-module path, but do not let the cross-module report substitute for module study. Update the overview
and module index as reports land, and use cross-module reports to link module user reports wherever consumer knowledge
becomes necessary.

A cross-module report is complete only when every module whose concepts carry its main path has a module user report
and an implementation report, either newly written or calibrated from an existing study. Explicitly list the coverage
in the module index or report handoff. "Not every module in the repository" means the queue can grow in later vertical
slices; it does not permit a finished cross-module report to leave its own load-bearing modules unexplained.

## Write for Comprehension

Prefer a content-led narrative over a repeated template. Use a standard section only when the subject naturally calls
for it. Avoid headings and prose that describe the writing process, repeat repository rules, or genuflect to a
"mental model" the report is supposed to produce.

Use code excerpts when they communicate a contract, branch, state transition, or ownership rule more precisely than
prose. Annotate the excerpt with focused comments and state what is omitted or rewritten. A diagnostic excerpt need not
be independently compilable.

Use diagrams sparingly. A state machine, nested ownership graph, or multi-branch control flow may justify a diagram;
a short code path usually does not. Every state, transition, or edge that carries semantic meaning must also be
explained in prose.

For long reports with several major sections, number headings, use hierarchical subsection numbers, and include a
compact high-level table of contents. Prefer explicit anchors when automatic anchors would depend on renderer-specific
handling of punctuation or inline code.

## Keep the Layers Honest

Identify the source language and type context before interpreting a construct. Separate compile-time acceptance from
runtime behavior, documentation claims from observed code, and framework convention from user API. When a repository
uses type assertions, declaration merging, decorators, proxies, code generation, or configuration to bridge layers,
state which layer supplies which guarantee.

Mark observations that were not executed, scenarios not covered by tests, and behavior derived only from control flow.
Run accessible tests or minimal probes when they can materially settle a claim; do not present reasoning as execution.

## Evidence and Maintenance

Cite the specific source location or document that supports each source-dependent claim. Keep quotations short and
serve a finding. Record the fixed revision and review date according to the repository's source-index rules.

When implementation behavior conflicts with comments, declarations, or documentation, report the conflict rather than
silently choosing the more convenient version. Distinguish an unused or dormant surface from a working primary path.

Prefer one report per reader question. If a document becomes a repository tour, split it by the decisions readers must
make, not by file or class boundaries.
