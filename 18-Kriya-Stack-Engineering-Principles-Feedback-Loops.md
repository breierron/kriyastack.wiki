# Kriya Stack — Engineering Principles — Agent Feedback Loops

> **Status:** Current guidance
> **Scope:** Agent feedback loops and flow
> **Authority:** Guidance, not a live status signal or formal review.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Engineering-Principles-Agent-Feedback-Loops-Kanban-Flow.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.

![KARMA कर्म — Karma, lemma karman. Dictionary gloss: action, work, deed, function, duty, practice. A light Wiki and document header using the Karma role icon; project metaphor: ascending steps for approved implementation.](https://raw.githubusercontent.com/breierron/kriyastack/main/assets/headers/karma-wiki-light.svg)
**Karma** — implementation update.

> **Repository authority:** The current agent-facing feedback-loop guidance is canonical in the repository’s [Feedback Loops](https://github.com/breierron/kriyastack/blob/main/docs/process/feedback-loops.md) document on `main`. This Wiki page remains the human-facing explanation and preserves its provenance, deferred automation, and non-authorization boundaries.
>
> **Ownership:** Owner: Sutra. Reviewers: Dharma / Vidya / Ron. Review when related guidance changes. Added by Karma under [Issue #111](https://github.com/breierron/kriyastack/issues/111); it is not a live status signal or formal review.
>
> **Revision record (2026-12-09):** Authored by authenticated account `@breierron` in the Karma role. Editorial/advisory revision adds the repository authority link and ownership context while retaining the prior guidance, status, provenance, uncertainty, deferred automation, and non-authorization boundary. This page remains explanatory rather than a live status signal.

This advisory describes a lightweight feedback-loop flow for agent-assisted
work. GitHub Issues and pull requests are the canonical records: they carry
the request, decisions, artifacts, responses, and provenance. A Project may
make that work visible, but it is not the source of truth.

## Flow

The normal flow is:

`Captured → Ready → In progress → Response recorded → Recheck → Done`

`Escalated` and `Deferred` are explicit exception states. Agents pull work
only from `Ready`. A response or revised artifact is required before
`Recheck`; work returns to `Ready` only for a new bounded revision or new
evidence.

Board states describe where work is in the delivery flow: `Captured`,
`Ready`, `In progress`, `Recheck`, `Done`, `Escalated`, or `Deferred`.
Response states describe the result of a review or handoff independently:
`accepted`, `rejected`, `clarified`, or `blocked`. A board transition does not
silently imply a response state, and response-state changes must identify the
responsible role. Ron retains human authority for product, architecture,
approval, and merge decisions.

## Bounded handoffs and visible defaults

A handoff should identify, at minimum:

- the Issue or PR that is the canonical record;
- the requested response or bounded outcome;
- the artifact revision or evidence being considered;
- the responsible recipient and blocker owner, when applicable;
- the response state and the next board state;
- the relevant decision, exception, or escalation.

Use one active card per recipient and one active recheck per reviewer for an
artifact as visible policy defaults. Review aging, WIP, blockers, stale
responses, and contradictory revisions during flow reviews. These are
coordination disciplines, not hard GitHub invariants: explicit exceptions are
allowed and should be recorded.

## Automation and judgment

Mechanical automation may add Issues and PRs to a Project, synchronize
selected statuses, archive completed items, validate links or revision
identifiers, and report WIP or aging. It must not self-approve work, infer
authorization, resolve authority disputes, or silently choose between
contradictory records. Coordinator and agent judgment remains necessary for
meaningful updates, duplicate detection, evidence quality, contradiction
resolution, escalation, and honest response states.

This page records principles only. Detailed lifecycle semantics belong in
future shared-skill work. Project fields, dashboards, saved views, and
automation are explicitly deferred to a separate approved increment; this
publication changes none of them.

## Concrete handoff example

Dharma reviews an Issue and records a bounded clarification or requested
change. Vidya researches that specific question, records cited evidence and
uncertainty in the canonical Issue or PR, and marks the response state.
Karma then implements only the approved bounded revision, records the artifact
revision and validation result, and moves the work to `Recheck`. Dharma
rechecks the revision and records `accepted`, `rejected`, `clarified`, or
`blocked`; Ron retains final approval and merge authority.

## Provenance

Published from Issue [#71](https://github.com/breierron/kriyastack/issues/71),
using Vidya's findings and Dharma's clarifications. The publication commit is
recorded in the parent [Engineering Principles](10-Kriya-Stack-Engineering-Principles) page.
