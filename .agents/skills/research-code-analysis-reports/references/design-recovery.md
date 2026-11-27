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

## 2. Build the Concept Space

Identify the concepts that make the system coherent. A concept is more than a type name: it is a unit of meaning,
state, ownership, and behavior.

For each concept, capture:

| Aspect | Question |
|---|---|
| purpose | what problem does it solve? |
| fields / state | what does it own or carry? |
| identity | how is it found, compared, scoped, or replaced? |
| creation | which actor or workflow creates it? |
| output | what does it expose or transform? |
| lifecycle | when does it start, update, settle, and dispose? |
| invariants | what must remain true? |
| relationships | which concepts own, consume, select, or constrain it? |

Use a concept table when several concepts share fields. Use real type excerpts when field precision matters. Use a
small ownership or dependency diagram when relationships are not linear.

Do not reduce a concept to a one-line slogan. A reader who cannot predict how a concept behaves from its description
does not yet have the concept model.

Record its consumer perspective alongside its implementation structure. State which module, application, plugin, or
person consumes the concept, what it may rely on, and what remains an internal detail. When the consumer is another
module, that module is the user for this purpose.

### Generic example

For a job scheduler, a sufficient concept model might include:

| Concept | Owned state | Identity | Relationship |
|---|---|---|---|
| Job | requested work, priority, status | `JobId` | queued in a Queue and assigned to a WorkerLease |
| Queue | ordered pending jobs | logical queue name | selects the next Job |
| WorkerLease | worker, expiration, heartbeat | `(JobId, WorkerId)` | prevents two workers from executing the same Job |

That table is useful because it predicts behavior: replacing a worker does not change the job identity; an expired
lease permits reassignment; queue order is independent from job state.

## 3. Build the Solution Workflow

Once the concept space is clear, show how the concepts construct the solution:

1. external input;
2. identity and validation;
3. state creation and ownership;
4. main transformation or delegation;
5. persistence or external side effect;
6. settlement and cleanup.

For each transition identify the state owner and the condition that causes the next step. Use a sequence or data-flow
diagram when ownership changes repeatedly.

Start at the whole-system scale. Explain the main happy path before adding retries, cancellation, recovery, or
optimization.

At each major handoff, briefly reconnect the current concepts to those established earlier. The goal is continuity:
the reader should know which concept owns the state, which one observes it, and why the next step is possible. Weave
this into the narrative or a diagram rather than repeating a formulaic summary section.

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

The prose should explain the concept model this excerpt realizes. The code comments should not merely translate the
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

- the consumer view states the promises and concepts others may rely on;
- the implementation view explains how those promises are made true.

They may appear in one report or separate reports, whichever keeps the reader path clearer. When split, link the
companion at the point where the other mode becomes relevant.

When usage is spread across several modules, a single report may still own the complete explanation. A parent module
can be the right reader unit for its child modules.

Before finishing a report that spans several modules, identify the child reports that own its load-bearing concepts
and write or calibrate them. On the first substantive appearance of such a concept, link both its source definition
and the child report. The current report still needs enough explanation for its own narrative; the child report is for
deeper study, not a substitute for understanding the system path.

## 7. Finish the Concept Model

End with a synthesis that lets the reader explain the design:

- restate the governing problem;
- connect the core concepts through ownership and flow;
- name the design commitments that make the implementation coherent;
- state the important limits and failure boundaries.

A compact diagram may help, but every meaningful relationship still needs prose. Do not end with an alphabetical
glossary or package inventory.
