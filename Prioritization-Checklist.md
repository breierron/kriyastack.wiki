# Proposed Priority Checklist

This checklist covers every currently open Issue and groups work into approval-gated iterations. Start each iteration only when Ron prompts Sutra to do so, and begin the next iteration after all PRs in the current iteration are merged. Inclusion here is not approval to implement. Each Issue still needs Ron's explicit scope approval in its comments before implementation or review. Ron retains final product and merge authority.

Sutra coordinates the work and handoffs: Karma implements, Dharma reviews, and Vidya provides cited research when needed. For parallel work, use separate worktrees, assign ownership of any shared files, and integrate the latest `main` before review. Sutra presents PRs for Ron's review and never merges them.

This update reflects merged PRs #28, #29, #30, #33, #34, and #36. It is documentation only; it does not start an iteration or authorize implementation.

## Iteration 1 — Local foundation and approval workflow

**Issues:**

- [x] [#19 — Add a browser workout repository/service layer](https://github.com/breierron/kriyastack/issues/19) — closed; [PR #30](https://github.com/breierron/kriyastack/pull/30) merged.
- [x] [#21 — Require Ron approval in Issue comments before agent execution](https://github.com/breierron/kriyastack/issues/21) — closed; [PR #28](https://github.com/breierron/kriyastack/pull/28) merged.

Iteration 1 is complete. #19 retains a local-storage adapter; it does not add cloud storage.

## Iteration 2 — Pagination and cloud-storage research

**Issues:**

- [x] [#27 — Paginate the workout table](https://github.com/breierron/kriyastack/issues/27) — closed; [PR #33](https://github.com/breierron/kriyastack/pull/33) merged.
- [x] [#20 — Move workout persistence to cloud storage](https://github.com/breierron/kriyastack/issues/20) — research/design complete; the approved prototype architecture is documented in the [Prototype Architecture Wiki](https://github.com/breierron/kriyastack/wiki/Kriya-Stack-Prototype-Architecture). Implementation remains deferred to separately approved implementation Issue(s).

Iteration 2 is complete. #27 paginates only the table client-side; the calendar and unscheduled list remain complete. #20 records the Local/GCP prototype direction, but does not itself authorize code changes.

## Iteration 3 — Reassess UI modularization

**Issue:**

- [x] [#16 — Modularize the browser workout view](https://github.com/breierron/kriyastack/issues/16) — closed; [PR #34](https://github.com/breierron/kriyastack/pull/34) merged.

Iteration 3 is complete. The Workouts presentation boundary was extracted into a view module. The later page/navigation work belongs to a separately approved implementation scope; it is not retroactively part of #16.

## Iteration 4 — Initial frontend implementation — complete

Issue #35 was separately approved, implemented in PR #36, reviewed by Dharma, and merged. It covered only:

- clear frontend pages and common navigation;
- editing and deleting individual workout records;
- a clearly separated **Delete all test data** development action;
- preservation of direct-open behavior, Local Storage mode, and the existing service boundary.

Cloud persistence, authentication, Wikidiary integration, frameworks, routers, and unrelated redesign remained outside this frontend increment.

## Iteration 5 — Personal GCP persistence implementation — complete

Issue #37 was separately approved, implemented in PR #38, reviewed by Dharma, and merged. It delivered:

- Local/GCP persistence selector;
- local ADC helper boundary;
- project `kriyastack-dev` and bucket `gs://kriyastack-dev-workouts`;
- versioned `WorkoutRecord` conversion;
- immutable Parquet snapshots, manifest, and generation-checked current pointer;
- JSON backup, validation/preview, duplicate handling, and read-back verification;
- visible failures, manual retry/re-entry, and no silent Local Storage fallback or automatic local clearing.

This increment excludes deployed browser authentication, multi-user support, offline sync, automated recovery, Iceberg, Spark, databases, production monitoring, and Wikidiary integration.

## Final review iteration — next

**Issues:**

- [ ] [#17 — Conduct a repository security review](https://github.com/breierron/kriyastack/issues/17)
- [ ] [#18 — Review agent roles and workflows using lessons learned](https://github.com/breierron/kriyastack/issues/18)

Start after the planned implementation work is merged and both review Issues have Ron's explicit approval. The security review reports findings only; remediation requires separate approval. The workflow review reports evidence-based recommendations for Ron's decision.

## Parked, informational

- [ ] [#5 — Track absence of an independent QA/test role](https://github.com/breierron/kriyastack/issues/5) remains open but is not on the implementation critical path. Ron can keep it for future consideration or close it; no work starts without his direction.

## Recent related work

- [x] [PR #28 — Require Issue-comment approval before agent execution](https://github.com/breierron/kriyastack/pull/28) merged; Issue #21 is complete.
- [x] [PR #29 — Add Vidya to the README role table](https://github.com/breierron/kriyastack/pull/29) merged; [Issue #31](https://github.com/breierron/kriyastack/issues/31) remains open pending Ron's closure decision.
- [x] [PR #30 — Add local browser workout service](https://github.com/breierron/kriyastack/pull/30) merged; Issue #19 is complete.
- [x] [PR #33 — Paginate the workout table](https://github.com/breierron/kriyastack/pull/33) merged; Issue #27 is complete.
- [x] [PR #34 — Refactor Workouts presentation into view module](https://github.com/breierron/kriyastack/pull/34) merged; Issue #16 is complete.
- [x] [PR #36 — Implement frontend navigation and local workout CRUD](https://github.com/breierron/kriyastack/pull/36) merged; Issue #35 is complete.
- [x] [PR #38 — Implement local and GCP WorkoutRecord persistence](https://github.com/breierron/kriyastack/pull/38) merged; Issue #37 is complete.
- [ ] [#32 — Update Wiki checklist after Iteration 1 merges](https://github.com/breierron/kriyastack/issues/32) is the bounded documentation update represented by this page revision and remains open pending Ron's closure decision.
