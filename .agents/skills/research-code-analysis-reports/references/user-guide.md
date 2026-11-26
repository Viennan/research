# User and Consumer Guide Reports

Use this reference when the reader needs to understand and use a module, codebase, or framework without first reading
its implementation. A module's user may also be another module: its user report should state the usage model and
knowledge that downstream modules rely on.

## Outcome

The guide should let a consumer complete the normal workflow and predict common runtime behavior from the document
alone. It is a user manual, including when the consumer is another module, not a renamed internal design note.

The report should also establish the design promises that its implementation companion must explain: the concepts a
consumer works with, what those concepts own, which invariants the consumer can rely on, and which extension seams are
intended. This is a conceptual user model, not an API dump.

Do not assume the reader knows the source language's advanced features, the repository's vocabulary, or the order in
which its components become relevant. Introduce each concept at the point where the workflow first depends on it.

For an internal module, begin by identifying who consumes its constructed usage model. Cover the call forms,
configuration, return values, ownership, lifecycle, and failure guarantees those consumers must know. Private helpers
belong in the implementation report unless they change how a consumer must use the module.

Existing official documentation is an authority for facts and terminology, not a ready-made report outline. Reuse its
accurate material, then fill the reader gaps it leaves: complete workflow, runtime/type connections, background,
failure behavior, limitations, and small working cases.

Link each subject-specific term or user-visible capability when it first enters the workflow. Prefer the package,
declaration, configuration, or entry-point location that defines it. If the same concept needs both user guidance and
implementation navigation, choose the first link by the reader's task and add a separate source link when later
explaining implementation behavior.

When an implementation companion exists, link it at the point where a consumer promise becomes hard to understand
without design knowledge. State what the implementation report explains; do not make readers guess which document
answers the next question.

## Cover the Complete Path

Follow a realistic path from zero to a working extension or application. Depending on the object, cover:

- installation, entry point, or initial composition;
- the normal authoring or usage shape;
- declarations that provide static types, and the separate runtime operations they describe;
- how reusable capabilities are exposed, imported into the type surface, injected, located, or passed;
- configuration, defaults, validation, and update behavior;
- state ownership, sharing, isolation, and receiver or callback rules;
- lifecycle, registration, cleanup, reload, and teardown;
- observation or extension mechanisms;
- composition, packaging, environments, and diagnostics;
- limitations, anti-patterns, and what the user must handle themselves.

Include a concept only when the normal workflow requires it or when omitting it would make later behavior surprising.
Advanced features may be summarized with a pointer to authoritative API documentation instead of expanded in full.

At natural workflow boundaries, connect the concepts in prose and state what the next step consumes or produces. Avoid
adding a repeated summary heading after every subsection.

Prefer a small running example or a concept table that shows identity, ownership, input, output, and lifetime. A user
report should leave the reader with a usable mental model, not a collection of names.

## Choose Simple Cases

Use short examples that isolate one decision at a time. Prefer a coherent running example when it reduces repetition.
Show imports, declarations, exported fields, and configuration when they are part of the real workflow; do not hide
them behind "as usual".

Generated comments may explain a contract more clearly than source comments. Keep excerpts small enough that the
explanation remains visible.

## Explain Behavior, Not Mechanics First

State what the user observes and what guarantees the framework provides before explaining the proxy, compiler feature,
parser, or scheduler that implements it. Put implementation mechanics in a clearly optional explanation near the end
when they help users reason about difficult behavior.

For a hidden binding or dispatch rule, answer:

- which identity or scope is consulted;
- which context follows the caller and which follows the provider;
- what is shared and what is copied;
- when the rule changes and what breaks when the calling form changes.

## Add a Practical Restatement

End substantial guides with compact rules, diagnostics, or a decision sequence that helps a reader recover from the
manual. Include the key-concept synthesis required by the main Skill, explaining ownership, lifecycle, normal use, and
the relationships that matter to a consumer. This should synthesize the preceding explanation, not introduce a second
checklist ritual.
