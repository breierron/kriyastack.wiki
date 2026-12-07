<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/vidya.png" width="48" alt="Vidya: a teal magnifying glass and evidence diamonds above an open book."> **Vidya**

# Architecture Documents to Issues and Pull Requests

**Status:** Advisory internal engineering guidance

Architecture documentation explains **why**. Issues and pull requests show
**what was approved, changed, and validated**.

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

- [Tracking your work with issues](https://docs.github.com/en/issues/tracking-your-work)
- [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/about-pull-requests)
- [Managing and standardizing pull requests](https://docs.github.com/en/pull-requests/reference/managing-and-standardizing-pull-requests)
- [Kriya Stack README](https://github.com/breierron/kriyastack/blob/main/README.md)

