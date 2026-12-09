# Kriya Stack — Engineering Principles — Agent Knowledge

> **Status:** Current guidance
> **Scope:** Agent knowledge and context architecture
> **Authority:** Explanatory guidance; repository files and approved Issues control implementation.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Engineering-Principles-Agent-Knowledge-Architecture.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.

![KARMA कर्म — Karma, lemma karman. Dictionary gloss: action, work, deed, function, duty, practice. A light Wiki and document header using the Karma role icon; project metaphor: ascending steps for approved implementation.](https://raw.githubusercontent.com/breierron/kriyastack/main/assets/headers/karma-wiki-light.svg)
**Karma** — implementation update.

> **Repository authority:** The current agent-facing knowledge model is canonical in the repository’s [Knowledge Model](https://github.com/breierron/kriyastack/blob/main/docs/architecture/knowledge-model.md) on `main`. This Wiki page remains the human-facing explanation and preserves its provenance, uncertainty, and approval boundary.
>
> **Ownership:** Owner: Vidya. Reviewers: Dharma / Ron. Review when related guidance changes. Added by Karma under [Issue #111](https://github.com/breierron/kriyastack/issues/111); this link does not authorize implementation or change the approval boundary.
>
> **Revision record (2026-12-09):** Authored by authenticated account `@breierron` in the Karma role. Editorial/advisory revision adds the repository authority link and ownership context while retaining the prior guidance, status, provenance, uncertainty, and non-authorization boundary. The repository document is the current agent-facing source; this Wiki page remains explanatory.

<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/vidya.png" width="48" alt="Vidya: a teal magnifying glass and evidence diamonds above an open book."> **Vidya**

# Agent Knowledge Architecture

**Status:** Advisory internal engineering guidance

Kriya Stack should use layered knowledge so agents can distinguish current
authority from helpful but unconfirmed context.

The hierarchy below is Kriya Stack local governance. GitHub's support for
custom instructions varies by client and feature, and instructions are not
guaranteed to be followed.

## Knowledge layers

1. **Authoritative project records:** current repository files, approved Issue
   comments, pull requests, and published Wiki pages. Wiki pages are
   authoritative records of documented guidance, but do not override
   repository instructions, Issue approval, or Ron's authority.
2. **Reusable repository guidance:** `README.md`, `docs/`, `.github/agents`,
   `.github/skills`, and applicable custom instructions.
3. **Task context:** the current Issue, pull request, files, tests,
   constraints, and explicit user request.
4. **External evidence:** current official documentation, standards, and other
   clearly identified sources.
5. **Agent output:** research, recommendations, summaries, and drafts that
   remain advisory until accepted into an authoritative record.

Agents should resolve conflicts by checking the current authoritative record.
Memory, prior summaries, and handoffs are leads rather than proof. Guidance
should be specific enough to guide work without silently governing unrelated
tasks.

## Durable and contextual knowledge

Durable principles include approval, security, separation of concerns,
evidence, and review. Context-dependent practices include current agent names,
file paths, test commands, model choices, pricing, and product features.
Keeping those categories distinct reduces stale guidance and makes updates
safer.

Agent knowledge must not leak internal workflow assumptions into the
application. Application behavior must not be inferred from agent instructions
unless the repository explicitly documents that connection.

## Durable principles

- Authority depends on source and currentness, not agent confidence.
- Preserve provenance and uncertainty.
- Prefer small, composable knowledge layers.
- Keep internal development guidance separate from product behavior.
- Update stale guidance when the underlying project changes.

## Context-dependent practices

`README.md` provides project orientation, `.github/agents` defines role
behavior, `.github/skills` provides reusable workflow guidance, and Ron's
explicit same-Issue approval authorizes bounded implementation or publication
under the current project process.

## Sources

- [Custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions)
- [Customize Copilot for your project](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-copilot-overview)
- [Role attribution guidance](https://github.com/breierron/kriyastack/blob/main/docs/role-attribution.md)

**Publication provenance:** Issue [#67](https://github.com/breierron/kriyastack/issues/67),
Wiki commit `0082f14`.
