# Implementation Analysis Reports

Use this reference when the reader needs to understand, modify, review, debug, or contribute to a complex codebase.

## Outcome

The report should recover the implementation's governing design and enough of its execution structure that a reader
can navigate the source with intent. It is not a line-by-line walkthrough, a symbol inventory, or a substitute for API
documentation.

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
functions or data structures that unlock the next layer, and link the exact fixed-revision sources used.
