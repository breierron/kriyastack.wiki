# Kriya Stack — Engineering Principles — Architecture to Issues and PRs

> **Status:** Current guidance
> **Scope:** Architecture-to-Issue and pull-request workflow
> **Authority:** Does not replace Ron’s approval gate or merge authority.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Engineering-Principles-Architecture-to-Issues-PRs.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.

![KARMA कर्म — Karma, lemma karman. Dictionary gloss: action, work, deed, function, duty, practice. A light Wiki and document header using the Karma role icon; project metaphor: ascending steps for approved implementation.](https://raw.githubusercontent.com/breierron/kriyastack/main/assets/headers/karma-wiki-light.svg)
**Karma** — implementation update.

> **Repository authority:** The current agent-facing delivery guidance is canonical in the repository’s [Architecture to Issues and Pull Requests](https://github.com/breierron/kriyastack/blob/main/docs/process/architecture-to-issues.md) document on `main`. This Wiki page remains the human-facing explanation and preserves its historical source links, uncertainty, and extraction boundaries.
>
> **Ownership:** Owner: Sutra. Reviewers: Dharma / Vidya / Ron. Review when related guidance changes. Added by Karma under [Issue #111](https://github.com/breierron/kriyastack/issues/111); it does not authorize repository creation, migration, deletion, or merge.
>
> **Revision record (2026-12-09):** Authored by authenticated account `@breierron` in the Karma role. Editorial/advisory revision adds the repository authority link and ownership context while retaining the prior guidance, status, provenance, uncertainty, and non-authorization boundary. Formal ADR tools and Wiki publication workflows remain optional unless separately adopted.

<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/vidya.png" width="48" alt="Vidya: a teal magnifying glass and evidence diamonds above an open book."> **Vidya**

# Architecture Documents to Issues and Pull Requests

**Status:** Advisory internal engineering guidance

Architecture documentation explains **why**. Issues and pull requests show
**what was approved, changed, and validated**.

This framing and the approval sequence are Kriya Stack local guidance. GitHub
documentation supports the Issue and pull request capabilities but does not
establish Ron's authority or the project's approval gate.

## The delivery path

1. **Architecture note or decision draft:** state context, problem, options,
   constraints, tradeoffs, recommendation, non-goals, and uncertainty.
2. **Issue refinement:** translate the selected direction into one bounded
   outcome with acceptance criteria, risks, and open questions.
3. **Human approval:** obtain explicit approval on that same Issue. Research
   and recommendation do not authorize implementation.
4. **Implementation pull request:** link the Issue, describe the change,
   document validation and limitations, and identify relevant implications.
5. **Specialist review:** obtain applicable review and resolve or escalate
   findings.
6. **Human decision:** Ron performs final review and decides whether to merge.
7. **Record the result:** distinguish proposed, accepted, deferred, and
   rejected options after the decision is actually made.

Architecture documents should not silently become requirements. If scope,
constraints, acceptance criteria, or implementation approach materially
changes after approval, pause and obtain revised approval on the same Issue.

## Boundary before extraction

Before extracting code, define the intended repository, responsibility, and
ownership boundaries. Inventory the relevant files, tests, dependencies,
runtime assumptions, documentation, interfaces, and current owners before
moving anything.

Classify the inventory before implementing the transition. Keep
classification, boundary approval, repository creation, migration, validation,
plugin or runtime implementation, and deletion as separate decisions with
separately visible scope.

Preserve the evidence needed to review the decision: source links and file
references, compatibility assumptions, migration risks, intentional breaks,
unresolved ownership, and preservation decisions. Use non-destructive
checkpoints—inventory, review, and validation—before destructive work.

A research result or approved boundary is not extraction authorization. Require
fresh approval for repository creation, migration, plugin implementation or
runtime integration, and deletion. If scope, constraints, acceptance criteria,
or implementation approach materially changes, obtain renewed approval on the
same relevant Issue.

This principle generalizes the approved extraction-boundary work in
[#54](https://github.com/breierron/kriyastack/issues/54). It does not replace
the existing delivery path or Kriya Stack's local approval authority.

**Rationale and scope:** Issue [#54](https://github.com/breierron/kriyastack/issues/54)'s
inventory preserved application boundaries, runtime and data assumptions,
risks, links, and intentional-break decisions before any move. Its Dharma
review separately emphasized exact manifests, ownership/runtime resolution,
validation, and fresh approval. This research can run in parallel with
[#55](https://github.com/breierron/kriyastack/issues/55) and
[#56](https://github.com/breierron/kriyastack/issues/56) because it is
advisory and non-destructive; it authorizes neither repository
creation/migration in #55 nor plugin implementation in #56.

**Overlap:** This supplements, rather than duplicates, the existing principles
to record reasoning, link Issues/PRs, expose uncertainty, reconcile records
with project state, and preserve human authority. GitHub Issues and PRs, the
same-Issue approval gate, role names, and the `#53 → #54 → (#55/#56)` sequence
are current Kriya Stack practices, not universal engineering laws.

**Sources:** [Engineering Principles](10-Kriya-Stack-Engineering-Principles),
sections “How to apply these principles” and “Durable principles and local
conventions”; [Architecture Documents to Issues and Pull Requests](17-Kriya-Stack-Engineering-Principles-Architecture-to-Issues-PRs),
sections “The delivery path” and “Durable principles”; [Issue #54](https://github.com/breierron/kriyastack/issues/54),
Karma inventory and Dharma review; [Issue #55](https://github.com/breierron/kriyastack/issues/55);
[Issue #56](https://github.com/breierron/kriyastack/issues/56); Google
Engineering Practices, “Small CLs,”
https://google.github.io/eng-practices/review/developer/small-cls.html
(accessed 2026-12-07).

Publication remains subject to Ron's separate approval on this Issue or an
explicitly linked publication Issue.

## Durable principles

- Record significant architectural reasoning and alternatives.
- Link decisions to the Issues and pull requests that enact them.
- Keep proposals, approvals, implementation, review, and merge distinct.
- Make non-goals, uncertainty, and deferred work visible.
- Reconcile architecture records with resulting project state.
- Preserve human decision and merge authority.

## Context-dependent practices

GitHub Issues and pull requests are the lightweight work record. `Closes
#<number>` is appropriate when a pull request completes an Issue. Formal ADR
tools, project boards, templates, and Wiki publication workflows are optional
unless separately adopted.

## Sources

- [Tracking your work with issues](https://docs.github.com/en/issues/tracking-your-work-with-issues)
- [About pull requests](https://docs.github.com/en/pull-requests/get-started/about-pull-requests)
- [Kriya Stack README](https://github.com/breierron/kriyastack/blob/main/README.md)

**Publication provenance:** Issue [#69](https://github.com/breierron/kriyastack/issues/69);
Wiki commit `4af5117`.
