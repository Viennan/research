# Design Recovery Procedure

Use this reference when drafting or substantially revising a code analysis report.

## 1. Frame the Problem

Start from the requirement, not the source tree. Establish:

- the task or failure the system addresses;
- the actors and external consumers;
- the constraints that rule out simpler designs;
- the observable success condition;
- the failure or misuse the design must prevent.

This framing should be concrete enough that later design choices can be judged against it. Do not claim access to the
authors' private intent; label reconstructed requirements as inference.

## 2. Recover the Domain Model and Shared Language

The purpose of this step is not to list nouns and move on. It is to establish the entities, values, services, and
vocabulary a reader must use to understand later behavior without reopening the source.

### 2.1 Separate entities, values, and services

- An **entity** has an identity that remains meaningful while its state changes. It usually has a lifecycle,
  invariants, or behavior tied to that identity.
- A **value or record** has no independent lifecycle. Its meaning is the combination of its fields; replacing one
  instance with an equivalent instance is not normally observable.
- A **service** coordinates entities or exposes an operation that does not belong naturally to one entity. Its
  responsibility is defined by the workflow or state transitions it owns.

These terms are diagnostic tools, not a required vocabulary. Do not rename a registry into an “aggregate” or a
function into a “domain service” when that makes the explanation less direct.

### 2.2 Define every important entity in depth

Give each entity its own passage before presenting a summary table. Explain:

- its purpose and observable identity;
- every load-bearing field, including where its value comes from and when it changes;
- creation, normal transitions, and disposal;
- the operations or behavior exposed on the entity;
- invariants, invalid states, and failure conditions;
- ownership and relationships to other entities, values, and services.

Prefer a reduced declaration using the source language, with comments that explain meaning:

```ts
interface Job {
  id: JobId                    // survives status and worker changes
  priority: number             // influences selection, not identity
  status: 'queued' | 'running' | 'done'
  lease?: WorkerLease          // present only while a worker owns execution
}
```

The excerpt is useful because the prose can now explain why `lease` is optional, what creates it, and which
transitions remove it. Merely linking `Job` in source does not give the reader that model.

### 2.3 Explain services through concrete operations

For each important service, explain:

- what responsibility it owns and what it does not own;
- the public operations or service surface;
- which entities and values those operations read or change;
- inputs, outputs, side effects, ordering, and failure behavior;
- one small case that follows data through an operation.

For example, a scheduler's `submit` service may accept `JobSpec`, allocate a `JobId`, enqueue a `Job`, and return that
identity. A separate `claim` operation may attach a `WorkerLease` without changing job identity. Describing those two
cases is more useful than listing every method signature.

Group methods by the responsibility they serve. Avoid a function catalogue, but also avoid hiding the service's
surface behind a single abstract sentence.

### 2.4 Use tables after the explanation

A compact entity/service comparison table is useful for summarizing fields, identities, lifecycle states, or
relationships after the reader understands them. It is not a substitute for the definitions. A correct table must
preserve enough meaning that removing the surrounding prose would clearly make the report incomplete.

## 3. Build the Solution Workflow

Once the domain model is usable, show how its services construct the solution:

1. external input;
2. identity and validation;
3. entity creation or selection;
4. transformation or delegation between services;
5. persistence or external side effect;
6. settlement and cleanup.

For each transition identify the state owner and the condition that causes the next step. At each major handoff,
briefly reconnect the service to the entity state established earlier. Use a sequence or data-flow diagram when
ownership changes repeatedly.

Start from a stable case before adding retries, cancellation, recovery, or optimization.

## 4. Bridge to Source

Annotated source excerpts turn the design explanation into an implementation explanation.

Prepare an excerpt by selecting only:

- a contract that fixes fields or relationships;
- a guard that protects an invariant;
- an ordering constraint;
- a state transition;
- an ownership or cleanup boundary.

Remove unrelated diagnostics, platform branches, and repetitive code. Mark the excerpt as reduced or rewritten.
Rewrite comments around the actual code so the comments explain:

- why this order exists;
- what state or resource is owned;
- what the next subsystem observes;
- what failure would occur under a different order.

Example shape:

```ts
// The lease is created before execution starts so a worker crash leaves a recoverable identity.
const lease = leases.claim(job.id, worker.id)

try {
  // The job body owns only side effects; lease ownership remains with the scheduler.
  await execute(job)
  leases.commit(lease)
} catch (error) {
  // Releasing, rather than deleting, preserves the failed attempt for diagnosis.
  leases.release(lease, error)
}
```

The prose should explain the domain model this excerpt realizes. The code comments should not merely translate the
syntax into prose.

## 5. Explain Difficult Paths After the Framework

Reentrancy, duplicate delivery, partial failure, cancellation, migration, cache invalidation, and rollback belong after
the reader understands the main ownership model.

For each difficult path:

1. state the normal invariant;
2. show which event can violate it;
3. explain the design response;
4. show the reduced source or pseudocode that implements it;
5. describe the resulting guarantee and its remaining limit.

Do not introduce a difficult-path section as an isolated function walkthrough.

## 6. Handle Producer and Consumer Perspectives Together

Usage-facing and implementation-facing explanations are complementary views:

- the consumer view states the promises and vocabulary others may rely on;
- the implementation view explains how those promises are made true.

They may appear in one report or separate reports, whichever keeps the reader path clearer. When split, link the
companion at the point where the other mode becomes relevant.

When usage is spread across several modules, a single report may still own the complete explanation. A parent module
can be the right reader unit for its child modules.

Before finishing a report that spans several modules, identify the child reports that own its load-bearing entities
and services and write or calibrate them. On the first substantive appearance of such a model element, link both its source definition
and the child report. The current report still needs enough explanation for its own narrative; the child report is for
deeper study, not a substitute for understanding the system path.

## 7. Finish the Shared Model

End with a synthesis that lets the reader explain the design:

- restate the governing problem;
- connect entities, services, and values through ownership and flow;
- name the design commitments that make the implementation coherent;
- state the important limits and failure boundaries.

A compact diagram may help, but every meaningful relationship still needs prose. Do not end with an alphabetical
glossary or package inventory.
