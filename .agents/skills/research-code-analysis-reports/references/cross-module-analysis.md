# Cross-Module Implementation Reports

Use this reference when a report follows one system-level operation across several modules. The result is an
implementation analysis with an explicit consumer-facing reading path, not a directory tour or a substitute for
module-level reports.

## Outcome

The reader should be able to explain how modules cooperate to produce an observable system behavior, identify which
module owns each decision or state transition, and know which module reports to open for deeper concept knowledge.

The report should also surface the external usage model created by that cooperation: what a user, caller, operator, or
downstream module must understand because no single module can explain it alone.

Before drafting, list the modules that carry the main path. Each must have a user report and implementation report,
either new or calibrated from an existing study. A cross-module report is not complete while its load-bearing module
concepts can only be recovered by following function names into source.

## Follow One System Operation

Choose a representative operation and trace it through real boundaries:

- entry or request;
- composition or lookup;
- state creation and ownership transfer;
- external capability or stream;
- commit, failure, retry, or teardown.

At each boundary, separate three things:

1. the concept contributed by one module;
2. the handoff contract between modules;
3. the observable consequence for a user or downstream consumer.

Use one compact flow to orient the reader, then deepen the difficult boundaries in prose.

## Include the User-Side Path

The user-side part of a cross-module report is usually about coordination that module reports cannot explain alone:

- which composition choices change the whole behavior;
- which lifecycle or ordering rules cross module boundaries;
- which failures are isolated and which invalidate the system;
- what an operator or consumer must know to use the composed result safely;
- which module user reports provide the full vocabulary and normal usage model.

Link to module user reports where they exist. If they do not exist yet, state the missing module knowledge and keep
only enough explanation here to make the cross-module path intelligible. Future module reports should replace duplicate
detail, not force the cross-module report to become a collection of unrelated tutorials.

At completion, replace the "missing module knowledge" state with actual links or with a deliberate exclusion that does
not carry the main path.

## Recover Cross-Module Concepts

Name the concepts that become meaningful only when modules meet, such as a composed runtime tree, a shared durable
fact, a resolved capability, a transaction boundary, or a product surface. Explain each through its role in the
observed flow:

- which module creates it;
- which later module consumes or mutates it;
- what identity, ordering, or lifetime guarantees the handoff;
- what fails when the assumption is broken.

Do not turn every local module concept into a shallow definition. Link the module report and retain only the detail the
cross-module path needs.

The cross-module concept map should name which module supplies each concept and which later module consumes or changes
it. Where a user-visible rule depends on coordination, explain that rule in the cross-module report even if every
individual mechanism is delegated to a module report.

## Keep the Reading Path Proportional

A cross-module report should contain enough implementation depth to explain the system path and enough user-side
knowledge to explain the composed usage model. It should not attempt line-by-line coverage of every participating
module.

Use a small end-to-end diagram or pseudocode trace as the backbone. Then deepen only the handoffs where identity,
ownership, ordering, or failure changes owner. The report should remain self-contained at the mainline level, while
module reports supply full concept explanations and implementation evidence.

At causal transitions, connect new concepts to the established flow in ordinary prose. Use a short core-insight
paragraph when it makes a non-obvious ownership or failure relationship easier to remember. Avoid recurring
"relationship recap" sections that restate the same pattern.

End with a concept map that explains how the participating module concepts form the system behavior, followed by a
short reading order that points to the module user and implementation reports needed for deeper study.
