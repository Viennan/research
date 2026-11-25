---
name: research-code-analysis-reports
description: Plan, write, and review reader-facing code analysis reports that recover a codebase's high-level design, usage model, and non-obvious implementation paths. Use when an investigation must explain an unfamiliar or complex codebase for users, maintainers, contributors, or design reviewers.
---

# Research Code Analysis Reports

This is a guide, not a script. It governs the substance of code analysis reports; the applicable `AGENTS.md` files
remain authoritative for repository layout, sources, citations, and cross-boundary links.

## Deliberate Goal

Treat a code analysis report as a design-recovery argument, not an inventory of files or symbols. Its outcome is to
help a reader understand what problem the codebase addresses, which design commitments make the implementation
coherent, and what those commitments imply for use, extension, maintenance, or change.

Code volume may make complete human review impractical. Use source inspection, official documentation, tests, and
reasoned inference to build the strongest account available, while keeping evidence distinguishable from
interpretation. Do not claim access to the author's actual intent; label reconstructed intent and alternatives as
inference.

## Choose the Reader

Start by identifying the reader's task. Most substantial investigations need one or both of these complementary
deliverables:

- **User guide:** the reader wants to use the codebase without first reading its source. Cover the complete normal
  workflow, concepts encountered along that path, background assumptions, declarations or imports that connect type
  and runtime behavior, configuration, lifecycle, failure modes, and limits.
- **Implementation analysis:** the reader wants to modify, review, debug, or contribute. Recover the main runtime path,
  data and ownership model, invariants, difficult state transitions, and non-obvious implementation decisions. Explain
  enough code to make the design executable in the reader's mind without attempting line-by-line coverage.

Do not force both audiences into one document when their questions differ materially. Use separate documents when that
keeps each path coherent, and make the relation between them clear through the subject index.

For detailed writing guidance, read only the matching reference:

- [User guide](references/user-guide.md)
- [Implementation analysis](references/implementation-analysis.md)

Before handoff, apply [Evidence and review](references/evidence-and-review.md).

## Establish the Governing Story

Before drafting, identify the smallest story that explains how the codebase actually works. It may be a usage pattern,
an execution path, a state machine, a data flow, a trust boundary, or a composition rule. Organize the report around
that story rather than around the source tree or an abstract taxonomy.

Let concepts enter when the governing story needs them. For example, explain a core call form before the abstractions it
invokes, then use that form to derive ownership, lifetime, and extension semantics. A reader should be able to answer
what happens next and why without already knowing the implementation.

Read the pinned code for the current investigation. Earlier reports are hypotheses and navigation aids, not authority;
recheck their claims against the relevant revision before carrying them forward.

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
