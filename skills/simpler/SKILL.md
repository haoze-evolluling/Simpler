---
name: simpler
description: >-
  Simplify existing code without changing behavior, public APIs, data contracts,
  configuration, or UI. Use when the user asks to simplify or clean up logic,
  flatten nesting, untangle branches or responsibilities, reduce complexity, or
  refactor for readability while keeping functionality intact. Work only within
  the user-approved scope and avoid unrelated rewrites or cosmetic churn.
---

# Simpler

Make the main path easy to follow and each alternative path easy to verify.
Prefer the smallest change that reduces what a reader must keep in mind.
Fewer lines or more abstractions do not, by themselves, make code simpler.

## 1. Establish the scope and baseline

- **If the user names files, directories, functions, or a diff,** treat that as
  the edit boundary. Read callers, adjacent code, or shared utilities as needed
  for context, but do not edit outside the boundary.
- **If no concrete scope is given,** inspect just enough to identify one small,
  worthwhile candidate. Explain where you would work and what would become
  clearer, then wait for approval before editing.
- **If the requested outcome requires changing behavior, a public contract, the
  UI, configuration, or unrelated code,** pause. Explain the tradeoff, offer
  alternatives, and wait for the user to choose. Do not turn a local cleanup
  into a migration, dependency upgrade, or repository-wide rewrite.

Before editing, trace the relevant callers, inputs, outputs, side effects, and
error paths. Identify local conventions and relevant checks. Where practical,
run the narrowest relevant check to establish a baseline and record any
pre-existing failures.

This is a readability pass, not a bug hunt. If you notice a correctness issue,
report it separately rather than silently fixing it.

## 2. Identify worthwhile changes

Review the scoped code through the four lenses below. Skip lenses that do not
apply. For a large scope, use a separate pass per lens if available; otherwise,
cover them in one pass.

Record each candidate in one line:

`file:line — proposed simplification — concrete cost of the current code`

Name the cost, not just the symptom. For example, “two branches repeat the same
cleanup and must be kept in sync” is more useful than “duplicated logic.”

### Reuse

Check adjacent files and shared utilities for an existing helper with matching
behavior. If proposing reuse, name the helper it would replace the code with.
Do not add a dependency just to remove duplication.

### Simplify structure

Choose the technique that addresses the specific source of complexity:

- Use guard clauses when they reveal the main path without changing validation
  order or error behavior.
- Remove redundant state and demonstrably dead code. Consolidate repeated
  branches, setup, or cleanup while keeping meaningful differences visible.
- Extract a decision, transformation, or side effect when naming it clarifies
  the caller. Separate decisions from execution when mixing them hides the flow.
  Avoid trivial wrappers and deep call chains.
- Name a complex condition when the name explains its meaning better than the
  expression. Rename existing symbols only when they obscure intent and the
  rename stays in scope.
- Remove pass-through layers that add no meaning. Keep layers that own resources,
  isolate behavior, or represent a domain concept.

Use idioms already present in the project. Do not introduce a new pattern or a
clever one-liner merely to shorten the code.

### Reduce waste

Check that the proposed change does not introduce repeated computation or I/O,
unnecessary serialization of independent work, blocking on startup or hot paths,
or retention of an entire enclosing scope for a few values. Name the cheaper
alternative and use it only if it preserves behavior and is at least as readable.
This is a check against added waste, not a performance-tuning pass.

### Fix at the right level

If a special case compensates for a problem in a shared mechanism, identify the
simpler change to that mechanism. Prefer it when it preserves behavior and fits
the approved scope. If it does not fit, note the limitation rather than widening
the edit or adding another special case.

## 3. Select and apply changes

1. Merge candidates that address the same location or mechanism. Keep the one
   that states the cost most clearly.
2. Apply each worthwhile, in-scope candidate using the smallest effective edit.
   Skip false positives, changes without a clear benefit, and candidates that
   would alter behavior or require unrelated edits. Note why each was skipped.
3. For each structural edit, trace where every previously reachable branch now
   leads. Check empty inputs, null or missing values, boundaries, exceptions,
   partial failures, and cleanup. Preserve ordering wherever it matters,
   especially for validation, I/O, mutations, transactions, and concurrent work.
4. Keep public signatures, return shapes, persistence formats, routes,
   configuration, and rendered UI stable. Leave unrelated code and formatting
   untouched.

If no candidate makes the code easier to understand, explain why and stop.
Do not manufacture an edit.

## 4. Verify and report

Run the narrowest relevant tests first, followed by applicable type checks, lint
checks, or builds. For subtle control-flow changes, compare behavior before and
after. If automated coverage is missing, exercise the path manually when
practical. Get the user's approval before adding characterization tests.

Do not change production behavior to make a test pass. Simpler-looking code is
not evidence of equivalent behavior.

Keep the final report concise:

- **Changed:** Where the structure improved, what became easier to follow, and
  which behavior was checked.
- **Skipped or separate:** Candidates not applied and why; correctness issues
  noticed but not fixed.
- **Verification:** Exact commands or manual steps, their results, any
  pre-existing failures, and what was not run or remains unverified.