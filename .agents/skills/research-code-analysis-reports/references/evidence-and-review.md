# Evidence and Review

Use this checklist before handoff.

## Design Completeness

- The report starts from a concrete problem or requirement.
- Important entities are defined in their own passages, with every load-bearing field, identity, lifecycle, and
  invariants explained.
- Important services state their responsibilities, exposed operations, state changes, side effects, and failure
  behavior.
- At least one concrete operation case shows how data moves through the entities and services.
- The primary workflow and data flow can be understood from the report without opening the source.
- The large framework comes before local details and exceptional paths.
- Difficult paths follow from the established domain model rather than appearing as unexplained source behavior.
- Entity and service relationships are reconnected at major transitions without repeated formulaic summary headings.

## Organization

- Major sections form a progressive argument; they are not independent FAQ entries.
- A report with several sections uses numbered headings that make hierarchy visible without relying on renderer
  styling.
- Tables summarize or compare; no table is the sole definition of the domain model.
- Source excerpts use the source language, include explanatory comments, and are not replaced by links alone.

## Source Bridge

- Source excerpts are reduced, annotated, and clearly marked as rewritten when necessary.
- Comments explain design intent, ownership, ordering, or failure consequences rather than restating syntax.
- Pseudocode, diagrams, types, and source excerpts reinforce one explanation instead of duplicating each other.
- Each source-dependent claim links to the fixed revision and relevant file or line.
- An entity or service owned by a child-module report links that report on first substantive appearance.
- Every load-bearing child report on a system-path report's main flow is complete or calibrated for the same revision.

## Navigation

- Subject-specific entities, services, values, and source identifiers link to their owning definition on first
  substantive appearance.
- Links to related reports are used when they deepen the explanation without hiding the current report's main model.
- The report does not impose a fixed user-guide, implementation, module, or cross-module document category.

## Evidence

- The revision studied is explicitly identified.
- Observations from source, tests, documentation, and inference are distinguishable.
- Important limitations, unexecuted paths, and conflicting evidence are stated.
- Quotations and excerpts remain short enough to serve the explanation.

## Final Check

A reader should be able to explain:

- the problem and design constraints;
- the entities, values, and services and how they relate;
- what each entity's fields and lifecycle mean;
- the main workflow and data flow;
- how the annotated source realizes that design;
- the important failure boundaries and limits.

If that is not possible, deepen the domain-model passages or the design-to-source bridge rather than adding another
summary, another table, or shortening the report.
