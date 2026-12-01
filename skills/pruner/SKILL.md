---
name: pruner
description: >-
  Remove redundant code without changing behavior, public APIs, data contracts,
  configuration, or UI. Use when the user asks to delete dead, unused,
  unreachable, duplicated, obsolete, or commented-out code, unused imports,
  files, assets, or dependencies, or to clean up leftovers after a feature or
  migration. Applies to requests such as "delete redundant code," "clean up
  unused code," "remove dead code," and "delete unused
  functions/files/dependencies." Work only within the user-approved scope, and
  delete only code that has evidence of being unused.
---


# Pruner


Delete code that is definitely unused and whose removal will not change any
observable behavior. "Looks unused" is not the same as "is unused." Every
deletion needs evidence. It is better to delete less and flag items as
uncertain than to find out about a wrong deletion through a production incident.


## 1. Establish scope and baseline


- **If the user specifies files, directories, modules, symbols, or a diff**,
  treat that as the deletion boundary. To confirm references, you may read or
  search the entire repository, but do not delete code outside the boundary.
- **If no specific scope is given**, investigate only enough to find a small,
  valuable set of candidates. State what you intend to delete and on what
  basis, then wait for the user's approval before acting.
- **Pause in the following cases**: the deletion involves public APIs, exported
  symbols, configuration options, dependency manifests, database schemas or
  migrations, routes, UI, or feature flags, or would affect consumers outside
  the repository. In these cases, explain the impact and trade-offs, offer
  alternatives (for example, marking as deprecated first), and wait for the
  user to choose. Do not expand a local cleanup into a migration, a dependency
  upgrade, or a repository-wide rewrite.


Before making changes, confirm the following:


- Where the project's entry points are: main, CLI, routes, task scheduling,
  plugin registration, the package's exports.
- How the project is built and released, and which files are generated
  artifacts.
- The static analysis tools the project already has, such as the linter's
  unused rules, type checking, knip / ts-prune / vulture / deadcode, etc.


When feasible, run the narrowest relevant checks to establish a baseline, and
record any pre-existing failures.


This skill only deletes; it does not refactor or hunt for bugs. When you find a
correctness issue, report it separately; do not fix it in passing. If you find
code that "should be called but isn't," it may be a bug rather than redundancy;
report it to the user instead of deleting it outright.


## 2. Identify candidates


Review the in-scope code from the perspectives below; perspectives that do not
apply can be skipped. When the scope is large, go through each perspective
separately if feasible; otherwise cover them all in one pass.


Record each candidate as one line:


`file:line — deletion target — evidence of redundancy — confidence (confirmed / likely / uncertain)`


Evidence must be specific. For example, "a repository-wide search for
`parseLegacy` hits only the definition; it does not appear in exports,
configuration, or strings" is far more useful than "nobody uses it."


### Unreferenced code


Unused functions, classes, methods, variables, parameters, types, imports,
constants, files, styles, static assets, and test fixtures.


- First use the compiler, type checker, or the project's existing tools to find
  candidates, then confirm them manually.
- When searching, look for more than the symbol name: also search for its
  string form, its file path, and its transformed forms (such as kebab-case,
  snake_case, capitalized first letter, etc.).


### Unreachable code


- Statements after `return`, `throw`, or `break`.
- Branches whose condition is always true or always false.
- Cases already ruled out by the type system.
- Catch or fallback logic that can never be triggered.


When confirming "always true/false," trace every source of the value, including
configuration, environment variables, and remote flags. As long as a flag's
value can change at runtime, the code does not count as unreachable.


### Duplicate implementations


Multiple implementations with exactly the same functionality. Delete the
copies, switch callers to the one that is kept, and state which one is kept.


- Merge only implementations whose behavior is truly identical. When there are
  subtle differences (edge cases, error handling, side effects), do not delete;
  list them as "uncertain" instead.


### Stale leftovers


- Old branches behind feature flags that have been fully rolled out.
- Compatibility layers for platforms or versions that are no longer supported.
- Deprecated interfaces with no remaining callers.
- Commented-out code blocks.
- Old implementations left behind after a migration is complete.


Notes:


- Removing a feature flag is a configuration change and requires user approval.
- If commented-out code comes with an explanation, such as "temporarily
  disabled, see issue #123," confirm with the user before deleting it.


### Dependencies and peripheral artifacts


Unused third-party dependencies, scripts, build configuration entries, CI
steps, and documentation examples that reference deleted code.


- Modifying a dependency manifest or lockfile is a configuration change and
  requires user approval.
- Lockfiles may only be updated through the package manager; do not edit them
  by hand.


### Hidden-reference checklist


Before marking a candidate as "confirmed," rule out each of the following kinds
of reference one by one:


- Reflection, dynamic import / require, `getattr`, looking up classes or
  methods by string.
- Dependency injection containers, decorator or annotation registration, plugin
  or hook mechanisms.
- Imports with side effects (imported only to run registration logic).
- Route tables, configuration files, templates, serialization or ORM field
  names, message or event names.
- The package's public exports, CLI entry points, callers outside the
  repository or in other services.
- Scripts, CI, Dockerfile, Makefile, scheduled jobs.
- Conditional compilation, platform-specific files, modules loaded by
  environment.
- Tests, mocks, fixtures, documentation examples.
- Framework convention-based calls: lifecycle methods, conventional file names,
  magic methods, symbols re-exported through `__all__` or `index`.


As long as there is a dynamic mechanism that cannot be ruled out, the
confidence can be at most "likely."


## 3. Select and execute


1. Merge candidates that point to the same target, keeping the record with the
   strongest evidence.
2. Directly delete only candidates that are at the "confirmed" level and within
   the approved scope. List the "likely" and "uncertain" candidates and leave
   the decision to the user. Note the reason for every candidate that is
   skipped.
3. Delete in small batches by category, for example imports and local variables
   first, then functions, and finally files. Each batch should be independently
   verifiable and revertible.
4. After deleting, check for newly orphaned code, such as helper functions and
   imports used only by the deleted functions. If it is still within scope,
   gather evidence by the same standard and continue deleting; if it is out of
   scope, just record it.
5. Do not touch the following:
   - Database migrations that have already been run.
   - Generated files: modify the source and regenerate, rather than deleting by
     hand.
   - Public signatures, return structures, persistence formats, routes,
     configuration, rendered UI.
   - Unrelated code and formatting.
6. For tests, delete only the parts that specifically test the deleted code,
   and list them in the report. Do not delete tests that are still meaningful
   just to make the tests pass.


If no candidate reaches the "confirmed" level, explain why and stop. Do not
force deletions just to produce output.


## 4. Verify and report


Verification order: first run the narrowest relevant tests, then run type
checking, lint, and the build; if needed, package the project to confirm that
no modules are missing.


- After deleting, search again for the deleted symbols to confirm there are no
  leftover references.
- For parts that involve dynamic loading, actually run the relevant entry
  points when feasible.
- Before adding new checking tools or characterization tests, get the user's
  approval first.


Deleting code is not evidence of behavioral equivalence. A successful compile
only shows that there are no static references; it cannot prove that there are
no runtime references.


Keep the report concise:


- **Deleted**: what was deleted, the evidence for each item, and any tests or
  artifacts deleted along with it.
- **Kept or pending confirmation**: candidates that were not deleted and why
  (insufficient confidence, out of scope, involving configuration or public
  APIs), plus any correctness issues found but not fixed.
- **Verification**: the specific commands or manual steps performed, the
  results, pre-existing failures, and anything not run or still unverifiable
  (especially dynamic references and callers outside the repository).