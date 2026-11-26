# Module Implementation Analysis Reports

Use this reference when the reader needs to understand, modify, review, debug, or contribute to a complex module or
codebase. Cross-module reports use [cross-module analysis](cross-module-analysis.md) instead.

## Outcome

The report should recover the implementation's governing design and enough of its execution structure that a reader
can navigate the source with intent. It is not a line-by-line walkthrough, a symbol inventory, or a substitute for API
documentation. Its information should approach what a maintainer would need to redesign the module from its concept
model and contracts, even though the document need not be written as a requirements specification.

Read the module user report before drafting. Use its external promises and concept model as the questions the
implementation analysis must answer.

## Map Contracts to Design

Begin by identifying the user-facing contracts that the implementation must realize. Build a small correspondence in
your notes, and expose it in the report when the mapping is not obvious:

| Consumer knowledge | Implementation question |
|---|---|
| identity a consumer uses | what owns that identity and how is it keyed or scoped? |
| operation a consumer calls | what state transition or pipeline realizes it? |
| lifecycle promise | which objects own disposal, reconnect, rollback, or persistence? |
| extension seam | where is registration accepted, validated, and unwound? |
| failure guarantee | where is the decision made and what remains observable after failure? |

Do not start the body with a source file sequence. Start with the design concepts and the cooperation that makes the
external model true.

## Explain the Concept Model

Name the small set of concepts that generate the implementation:

- the input or request model;
- the central state owner;
- the identity, lookup, or registry key;
- the cooperation or execution boundary;
- the lifecycle and disposal owner;
- the failure containment boundary;
- the extension seam, when present.

Explain each concept in prose before showing detailed code. State what it owns, what changes it, who observes it, and
which other concepts depend on it. Use a diagram when the relationships span several owners; use a table when exact
field or role comparisons matter.

## Find the Runtime Spine

Trace one representative operation through its real state changes. Useful spines include:

- request or call to result;
- mount to activation to teardown;
- input to transformed or persisted output;
- event production to listener effect;
- initialization to reload or recovery.

At each step, record the object that owns the state, the key used to retrieve or update it, and the condition that
causes the next transition. This usually reveals whether the system is best explained as a pipeline, state machine,
dependency graph, reconciler, scheduler, or nested ownership system.

Do not organize the report as "one section per class" when the classes cooperate in one runtime path. Explain the path,
then deepen individual components where their local rules become important.

Link the first substantive appearance of each implementation concept and each named source entity as required by the
main Skill. In implementation reports this commonly includes the central service, registry, context or scope type,
data structure, state transition, event, configuration field, and entry function. The first prose explanation should
make both the entity's role and its source location recoverable.

## Show Cooperation Through Pseudocode and Reduced Source

Use pseudocode to expose the essential sequence, ownership transfer, or state update without reproducing a full
implementation. Keep it close to the actual design and label omissions. A useful form is:

```text
input -> validate -> reserve owner -> publish state -> run effect -> commit or roll back
```

Prefer pseudocode when the source is dominated by diagnostics, platform handling, or plumbing that obscures the design.
Use a reduced source excerpt when exact type constraints, guards, event waterfalls, or disposal order are the design.
Annotate the excerpt with the decisions a reader should notice, then link the full source location.

Never make a chapter's cognitive work consist of mapping its prose back to functions the reader still has to inspect.

## Recover Design Commitments

Look for choices that constrain many later details:

- identity used as a registry key;
- ownership and disposal order;
- dependency identity versus dependency value;
- scope inheritance and isolation;
- synchronization and reentrancy policy;
- type-level contracts that disappear at runtime;
- error containment and partial-failure behavior;
- extension points that sit outside the obvious public API.

Express these as invariants or trade-offs and show where the implementation enforces them. Distinguish deliberate
coarseness from a missing optimization when the evidence supports that reading.

When an implementation choice appears weak or cumbersome, first state the observable constraint and likely cause. An
alternative design or improvement idea is welcome when it helps understanding, but label it as analysis rather than
retroactively presenting it as the author's intent.

Explain difficult paths as consequences of the established concept model. A section such as "why recomposition stops
rows before publishing a new resolution" belongs here only after the report has introduced rows, resolution
publication, lifecycle ownership, and restart. The difficulty should be a design tension the reader can now reason
about, not a surprise introduced from source.

## Explain Difficult Code at the Decision Point

Spend depth on paths that are hard to reconstruct from names or API docs: hidden argument binding, proxy traps,
decorators that create runtime objects, event dispatch modes, nested cleanup, concurrent state reconciliation, and
configuration hot-update exceptions.

Use a reduced excerpt with comments when the exact branch order matters. State the preconditions, the observable
effect, and the failure or reentrancy consequence. Avoid reproducing a whole function when only one branch explains
the design.

## Separate Design from Debt

Identify:

- invariants that hold across the primary path;
- implementation-local workarounds and local modifications;
- interfaces or comments that no longer match runtime behavior;
- dormant extension surfaces with little or no product use;
- paths verified by tests from paths derived only by reading code.

These distinctions help contributors decide whether a behavior is intentional, accidental, or safe to change.

## Make the Source Navigable

Finish with a short reading order that follows increasing causal depth, not alphabetical file order. Name the few
functions or data structures that unlock the next layer, and link the exact fixed-revision sources used. Before this
reading order, include the report's concept synthesis required by the main Skill. Explain the concepts and their
relationships rather than presenting only a glossary.
