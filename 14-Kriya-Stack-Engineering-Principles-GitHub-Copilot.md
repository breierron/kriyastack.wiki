# Kriya Stack — Engineering Principles — GitHub and Copilot

> **Status:** Current guidance
> **Scope:** GitHub and Copilot platform practices
> **Authority:** Does not change agent behavior or platform configuration.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Engineering-Principles-GitHub-Copilot-Platform.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.

![KARMA कर्म — Karma, lemma karman. Dictionary gloss: action, work, deed, function, duty, practice. A light Wiki and document header using the Karma role icon; project metaphor: ascending steps for approved implementation.](https://raw.githubusercontent.com/breierron/kriyastack/main/assets/headers/karma-wiki-light.svg)
**Karma** — implementation update.

> **Repository authority:** The current agent-facing platform guidance is canonical in the repository’s [GitHub and Copilot](https://github.com/breierron/kriyastack/blob/main/docs/process/github-copilot.md) document on `main`. This Wiki page remains the human-facing explanation and preserves its source links, dates, status, and authority boundaries.
>
> **Ownership:** Owner: Sutra. Reviewers: Vidya / Dharma / Ron. Review when related guidance changes. Added by Karma under [Issue #111](https://github.com/breierron/kriyastack/issues/111); it does not configure GitHub/Copilot or authorize implementation or merge.
>
> **Revision record (2026-12-09):** Authored by authenticated account `@breierron` in the Karma role. Editorial/advisory revision adds the repository authority link and ownership context while retaining the prior guidance, status, provenance, uncertainty, and non-authorization boundary. Product behavior remains subject to current GitHub/Copilot evidence.

<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/vidya.png" width="48" alt="Vidya: a teal magnifying glass and evidence diamonds above an open book."> **Vidya**

# GitHub and Copilot as the Software-Creation Platform

**Status:** Advisory internal engineering guidance

Kriya Stack uses GitHub and Copilot as the primary platform for creating
software. GitHub is the system of record for consequential work. Copilot and
its agents are bounded collaborators that help people inspect context, refine
work, research, implement approved changes, and prepare reviews.

This platform and authority model is Kriya Stack local guidance. The cited
GitHub documentation supports the capabilities described here but does not
itself establish Kriya Stack's approval or merge rules.

## Traceable work

A consequential change should be understandable from its GitHub record:

1. **Issue:** captures the problem, intended outcome, acceptance criteria,
   constraints, and unresolved questions.
2. **Repository guidance:** records durable conventions, boundaries, agent
   responsibilities, and testing instructions.
3. **Pull request:** contains the proposed implementation, linked Issue,
   validation evidence, review discussion, and remaining risks.
4. **Merge:** occurs only after human review and the final human merge
   decision.

Local tools perform edits and tests, but local conversations and files are not
the system of record for consequential decisions.

## Roles and authority

Agents may research, refine, implement approved work, review, and prepare
documentation within a bounded role. Agent comments and avatars identify
project-role content; they do not create separate GitHub identities or formal
human approvals.

Copilot-generated code and reviews remain subject to normal validation.
Automated or agent review is an additional perspective, not a substitute for
human review or merge authority.

Internal development guidance—`.github/agents`, `.github/skills`, repository
instructions, Issues, pull requests, and Wiki pages—is not application runtime
behavior and must remain separate from the product being developed.

## Durable principles

- Keep consequential decisions and implementation history in GitHub.
- Use small, reviewable changes linked to bounded work.
- Preserve human approval and merge authority.
- Treat agents as advisory collaborators with explicit scopes.
- Separate development tooling from application runtime behavior.

## Context-dependent practices

Sutra, Dharma, Karma, and Vidya have current project roles; their names and
exact responsibilities may evolve. A trivial change may not need an Issue, and
automatic Copilot review may be useful without being required.

## Sources

- [Tracking your work with issues](https://docs.github.com/en/issues/tracking-your-work-with-issues)
- [About pull requests](https://docs.github.com/en/pull-requests/get-started/about-pull-requests)
- [Custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions)
- [Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review)

**Publication provenance:** Issue [#67](https://github.com/breierron/kriyastack/issues/67),
Wiki commit `0082f14`.

These sources support the broad principles. Current product behavior and
availability remain subject to GitHub plan and release changes.
