# User Guide Reports

Use this reference when the reader needs to understand and use a codebase or framework without first reading its
implementation.

## Outcome

The guide should let a new user complete the normal workflow and predict common runtime behavior from the document
alone. It is a user manual, not a renamed internal design note.

Do not assume the reader knows the source language's advanced features, the repository's vocabulary, or the order in
which its components become relevant. Introduce each concept at the point where the workflow first depends on it.

Existing official documentation is an authority for facts and terminology, not a ready-made report outline. Reuse its
accurate material, then fill the reader gaps it leaves: complete workflow, runtime/type connections, background,
failure behavior, limitations, and small working cases.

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
manual. These should synthesize the preceding explanation, not introduce a second checklist ritual.
