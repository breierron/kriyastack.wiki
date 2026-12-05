# Proposed Priority Checklist

This checklist covers every currently open Issue and groups work into approval-gated iterations. Start each iteration only when Ron prompts Sutra to do so, and begin the next iteration after all PRs in the current iteration are merged. Inclusion here is not approval to implement. Each Issue still needs Ron's explicit scope approval in its comments before implementation or review. Ron retains final product and merge authority.

Sutra coordinates the work and handoffs: Karma implements, Dharma reviews, and Vidya provides cited research when needed. For parallel work, use separate worktrees, assign ownership of any shared files, and integrate the latest `main` before review. Sutra presents PRs for Ron's review and never merges them.

## Iteration 1 — Local foundation and approval workflow

**Issues:**

- [x] [#19 — Add a browser workout repository/service layer](https://github.com/breierron/kriyastack/issues/19) — closed; [PR #30](https://github.com/breierron/kriyastack/pull/30) merged.
- [x] [#21 — Require Ron approval in Issue comments before agent execution](https://github.com/breierron/kriyastack/issues/21) — closed; [PR #28](https://github.com/breierron/kriyastack/pull/28) merged.

Iteration 1 is complete. #19 retains a local-storage adapter; it does not add cloud storage.

**Completed iteration prompt:**

```text
Sutra, start Iteration 1: #19 and #21. Verify each Issue has Ron's explicit scope approval; proceed only on approved Issues. Coordinate Karma's implementation and Dharma's review in separate worktrees. Keep #19 to the small local workout service/repository boundary and preserve existing records; do not add cloud storage. For #21, implement only its approved scope. Identify shared-file overlap and assign ownership before coding. Integrate the latest main before review, then present the PRs to me. Do not merge.
```

## Iteration 2 — Pagination and cloud-storage research

**Issues:**

- [ ] [#27 — Paginate the workout table](https://github.com/breierron/kriyastack/issues/27) — its #19 prerequisite is complete.
- [ ] [#20 — Move workout persistence to cloud storage](https://github.com/breierron/kriyastack/issues/20) — research/design in this iteration; implementation only in Iteration 4 after Ron's decisions.

Begin after Iteration 1 is merged and verify the required Issue approvals. #27 should paginate only the table client-side (25 rows); keep the calendar and unscheduled list complete. For #20, research and assess options only—no provider choice or cloud implementation until Ron decides authentication, migration, privacy, conflict, offline, export/deletion, and cost requirements.

**Prompt:**

```text
Sutra, start Iteration 2 after Iteration 1 is merged: initiate approved work on #27 and the approved research/design phase of #20. Coordinate #27 implementation with Karma and Dharma review; use #19's repository API, paginate the table client-side at 25 rows, and keep the calendar and unscheduled list complete. For #20, have Vidya return current provider documentation with citations and Dharma assess the tradeoffs. Do not choose a provider or implement cloud storage until I record those decisions and approve the implementation scope. Present any PR for my review; do not merge.
```

## Iteration 3 — Reassess UI modularization

**Issue:**

- [ ] [#16 — Modularize the browser workout view](https://github.com/breierron/kriyastack/issues/16) — #19 is complete; blocked by #27.

Start after pagination is merged. Reassess the resulting code first; if no distinct, useful UI refactor remains, report that and recommend closing the Issue instead of creating unnecessary work.

**Prompt:**

```text
Sutra, start Iteration 3 after #19 and #27 are merged. Verify Ron's explicit approval for #16, then have Dharma assess whether a separate UI modularization is still useful after the service layer and pagination. If there is a clear remaining boundary, coordinate only that approved refactor with Karma and Dharma review. Otherwise, report the evidence and recommend closing #16. Present any PR for my review; do not merge.
```

## Iteration 4 — Cloud-storage implementation, only after decisions

**Issue:** [#20 — Move workout persistence to cloud storage](https://github.com/breierron/kriyastack/issues/20). This phase is conditional on the research/design work, Ron's explicit provider and data-policy decisions in the Issue, and renewed approval of the implementation scope. Do not proceed if those decisions are not recorded.

**Prompt:**

```text
Sutra, start the implementation phase of #20 only after its research is complete and I have recorded the provider, authentication, migration, privacy, conflict, offline, export/deletion, and cost decisions in the Issue and explicitly approved implementation. Coordinate Karma's work and Dharma's review against those decisions. Protect existing workout data and report migration or conflict risks before code changes. Present the PR for my review; do not merge.
```

## Final review iteration

**Issues:**

- [ ] [#17 — Conduct a repository security review](https://github.com/breierron/kriyastack/issues/17)
- [ ] [#18 — Review agent roles and workflows using lessons learned](https://github.com/breierron/kriyastack/issues/18)

Start after the planned implementation work (#16, #19, #20, #21, and #27) is merged and both review Issues have Ron's explicit approval. These reviews may run in parallel. The security review reports findings only; remediation requires separate approval. The workflow review reports evidence-based recommendations for Ron's decision.

**Prompt:**

```text
Sutra, start the final review iteration after #16, #19, #20, #21, and #27 are complete and merged, and after I explicitly approve #17 and #18. Run #17 through the dedicated security-review agent as a read-only review of this repository's code and workflows; report evidence, impact, severity, and mitigations without changing code. Have Dharma conduct #18 using evidence from the completed Issues and PRs, and report prioritized recommendations or no change needed. Do not remediate or change workflows. Bring both reports to me for decisions.
```

## Parked, informational

- [ ] [#5 — Track absence of an independent QA/test role](https://github.com/breierron/kriyastack/issues/5) remains open but is not on the implementation critical path. Ron can keep it for future consideration or close it; no work starts without his direction.

## Recent related work

- [x] [PR #29 — Add Vidya to the README role table](https://github.com/breierron/kriyastack/pull/29) merged, including the Vidya avatar.
- [ ] [#31 — Add Vidya avatar to role presentation](https://github.com/breierron/kriyastack/issues/31) remains open despite the merged PR.
- [ ] [#32 — Update Wiki checklist after Iteration 1 merges](https://github.com/breierron/kriyastack/issues/32) remains open.
