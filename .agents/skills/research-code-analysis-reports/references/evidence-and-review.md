# Evidence and Review

Use this checklist before handoff.

## Design Completeness

- The report starts from a concrete problem or requirement.
- The concept space explains meaning, fields or state, identity, ownership, lifecycle, invariants, and relationships.
- The primary workflow and data flow can be understood from the report without opening the source.
- The large framework comes before local details and exceptional paths.
- Difficult paths follow from the established concept model rather than appearing as unexplained source behavior.
- Concept relationships are reconnected at major transitions without repeated formulaic summary headings.

## Source Bridge

- Source excerpts are reduced, annotated, and clearly marked as rewritten when necessary.
- Comments explain design intent, ownership, ordering, or failure consequences rather than restating syntax.
- Pseudocode, diagrams, types, and source excerpts reinforce one explanation instead of duplicating each other.
- Each source-dependent claim links to the fixed revision and relevant file or line.
- A concept owned by a child-module report links that report on first substantive appearance.
- Every load-bearing child report on a system-path report's main flow is complete or calibrated for the same revision.

## Navigation

- Subject-specific concepts and source identifiers link to their owning definition on first substantive appearance.
- Links to related reports are used when they deepen a concept without hiding the current report's main explanation.
- The report does not impose a fixed user-guide, implementation, module, or cross-module document category.

## Evidence

- The revision studied is explicitly identified.
- Observations from source, tests, documentation, and inference are distinguishable.
- Important limitations, unexecuted paths, and conflicting evidence are stated.
- Quotations and excerpts remain short enough to serve the explanation.

## Final Check

A reader should be able to explain:

- the problem and design constraints;
- the central concepts and how they relate;
- the main workflow and data flow;
- how the annotated source realizes that design;
- the important failure boundaries and limits.

If that is not possible, improve the concept space or the design-to-source bridge rather than merely adding another
summary or shortening the report.
