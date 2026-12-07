# Kriya Stack — Engineering Principles — Clean Code

> **Status:** Current guidance
> **Scope:** Clean-code practices
> **Authority:** Explanatory guidance only; no runtime changes are implied.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Engineering-Principles-Clean-Code.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.
Clean code is code whose intent, boundaries, failure behavior, and likely
change points are easy for another engineer to understand.

For Kriya Stack, clean code does not mean maximum abstraction or mandatory
modern syntax. It means code that is appropriately simple, testable, safe to
change, and consistent with the current browser/Node prototype.

## Practices

### Make intent visible

Use domain names and explicit transformations. Prefer `planned`, `completed`,
`plannedDate`, and `actualWorkoutDate` over vague names such as `data` or
`value`.

### Keep functions cohesive

A function should have one clear responsibility at its current abstraction
level. Useful boundaries in this repository include:

- `app.js`: page orchestration and event handling;
- `workout-service.js`: state changes and persistence coordination;
- `workout-view.js`: presentation and formatting;
- persistence adapters: storage-specific I/O.

This does not impose a universal function-length limit.

### Preserve boundaries

- Browser code must not load Node-only GCP helpers.
- Persistence details belong behind the service or adapter boundary.
- Presentation formatting should not mutate application state.
- Credentials and cloud configuration must not enter browser-delivered code.
- Do not add abstractions for hypothetical future features.

### Prefer simple, demonstrated solutions

Before adding a framework, generic abstraction, or integration, identify the
present problem it solves. Prefer direct code and explicit data flow when they
are sufficient.

### Handle errors deliberately

- Validate user and imported data at boundaries.
- Preserve useful error context.
- Do not silently discard failed writes.
- Distinguish invalid input, unavailable storage, and persistence failure where
  callers can respond differently.
- Document intentional fallbacks, such as loading an empty state after malformed
  local storage.

### Comment the "why"

Comments should explain compatibility constraints, security boundaries,
invariants, intentional fallbacks, or non-obvious decisions. They should not
merely restate obvious code.

### Refactor in small, behavior-preserving steps

Refactoring should preserve externally observable behavior unless behavior
change is explicit. Tests should protect behavior before restructuring code.

Source: [Martin Fowler - Refactoring](https://martinfowler.com/books/refactoring.html)

### Test behavior and boundaries

Tests should protect user-visible behavior and important boundaries, including
state transitions, persistence failures, import behavior, date handling, and
view behavior. Do not require tests for every private line or mandate a testing
framework without a project decision.

### Protect secrets as part of code quality

Credentials, API keys, ADC files, tokens, and private configuration do not
belong in source, browser assets, logs, or fixtures. Keep secret handling at the
server or local-process boundary and use the narrowest practical access.

Source: [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

## Review checklist

- Can another engineer explain the code's purpose quickly?
- Are names and boundaries meaningful?
- Is the change limited to one coherent concern?
- Are behavior changes covered by focused tests?
- Are errors and fallback behavior intentional?
- Did the change add abstraction only for a demonstrated need?
- Are secrets and trust boundaries protected?
- Do comments explain rationale rather than syntax?

## Not rules by themselves

The following are not universal requirements without project adoption and
evidence:

- a fixed maximum function length;
- mandatory classes, functional programming, or dependency injection;
- mandatory arrow functions or modules;
- a specific formatter, quote style, semicolon policy, or linter;
- zero duplication under all circumstances;
- rewriting existing ES5-compatible code merely to use newer syntax.
