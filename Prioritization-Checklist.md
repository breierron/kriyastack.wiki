# Temporary issue and PR prioritization plan

_Last refreshed: 2026-12-04_

Use this page to work through the current open backlog in dependency order. This is a recommended sequence, not a change to GitHub labels. Refresh issue and PR states as work completes.

## Approval rule

Before implementation or other consequential project changes, make sure the relevant Issue has an explicit Ron approval comment naming the scope being approved. An example is: **“Approved: proceed with the scope and acceptance criteria in this Issue.”** Research and issue refinement may happen before approval; code, Wiki publication, and other consequential writes wait for it. If the approved scope changes, get renewed approval. Ron makes all merge and final approval decisions.

Start by reviewing [#21 - Require Ron approval in Issue comments before agent execution](https://github.com/breierron/kriyastack/issues/21) and recording Ron's sign-off there. The current Wiki plan was published at Ron's direct request.

## Recommended sequence

### 1. Finish the active Strava PR

- [ ] Review [PR #11 - feat: import Strava runs from CSV](https://github.com/breierron/kriyastack/pull/11), linked to [Issue #9](https://github.com/breierron/kriyastack/issues/9).
- [ ] Check the current diff and run the relevant tests; the last observed PR status was open, mergeable, with no review decision or status checks reported.
- [ ] Request Dharma's review and record it on the Issue/PR as appropriate.
- [ ] Ron decides whether to merge. Do not merge automatically.

### 2. Establish review and research workflows

- [ ] [#10 - Record Dharma reviews and refinements on Issues](https://github.com/breierron/kriyastack/issues/10): implement and verify attributable review comments and refinement summaries.
- [ ] [#14 - Add a documentation research agent](https://github.com/breierron/kriyastack/issues/14): define the version-aware, source-citing research role and invocation workflow. Wiki drafts require Ron's explicit approval before publication.

### 3. Resolve agent identity and activity

- [ ] [#12 - Establish thematic personas and avatar identities](https://github.com/breierron/kriyastack/issues/12): Ron selects the human-role name and avatar direction in comments before implementation.
- [ ] [#13 - Show agent identities and activity in GitHub comments and the CLI](https://github.com/breierron/kriyastack/issues/13): start only after #12; use approved images and clear text fallbacks.

### 4. Deliver workout views, then storage foundations

- [ ] [#15 - Add toggleable table and calendar views for workouts](https://github.com/breierron/kriyastack/issues/15): includes backward-compatible planned, completed, and imported workout models; optional planned dates; editable actual completion dates; unscheduled visibility; table/calendar toggle.
- [ ] [#19 - Add a browser workout repository/service layer](https://github.com/breierron/kriyastack/issues/19): blocked by #15; keep local storage behind a small service boundary and preserve existing records.
- [ ] [#20 - Move workout persistence to cloud storage](https://github.com/breierron/kriyastack/issues/20): blocked by #15 and #19. Dharma recommends options; Ron approves provider, authentication, migration, privacy, conflict, offline, and cost decisions before implementation.
- [ ] [#16 - Modularize the browser workout view](https://github.com/breierron/kriyastack/issues/16): blocked by #15 and #19. Reassess after those tasks and do only UI modularity that remains useful; close if the service layer resolves the concern.

### 5. Run the deferred reviews

- [ ] [#17 - Conduct a repository security review](https://github.com/breierron/kriyastack/issues/17): blocked by #9, #10, #12-#16, #19, #20, and #21. Review only after the planned changes are complete; track remediation separately.
- [ ] [#18 - Review agent roles and workflows using lessons learned](https://github.com/breierron/kriyastack/issues/18): blocked by #9, #10, #12-#16, #19, #20, and #21. Dharma reports recommendations; Ron decides what to change.

### Informational item

- [ ] [#5 - Track absence of an independent QA/test role](https://github.com/breierron/kriyastack/issues/5) is explicitly informational. Ron decides whether to keep it open for future consideration or close it; it does not block implementation work.

## Open-work inventory at refresh

| Item | Status / dependency |
| --- | --- |
| [PR #11](https://github.com/breierron/kriyastack/pull/11) | Open; implements Issue #9 |
| [#5](https://github.com/breierron/kriyastack/issues/5) | Open; informational only |
| [#9](https://github.com/breierron/kriyastack/issues/9) | Open; linked to PR #11 |
| [#10](https://github.com/breierron/kriyastack/issues/10) | Open |
| [#12](https://github.com/breierron/kriyastack/issues/12) | Open; owner name/art approval needed |
| [#13](https://github.com/breierron/kriyastack/issues/13) | Open; blocked by #12 |
| [#14](https://github.com/breierron/kriyastack/issues/14) | Open |
| [#15](https://github.com/breierron/kriyastack/issues/15) | Open |
| [#16](https://github.com/breierron/kriyastack/issues/16) | Open; blocked by #15 and #19 |
| [#17](https://github.com/breierron/kriyastack/issues/17) | Open; deferred security review |
| [#18](https://github.com/breierron/kriyastack/issues/18) | Open; deferred workflow review |
| [#19](https://github.com/breierron/kriyastack/issues/19) | Open; blocked by #15 |
| [#20](https://github.com/breierron/kriyastack/issues/20) | Open; blocked by #15 and #19 |
| [#21](https://github.com/breierron/kriyastack/issues/21) | Open; approval-gate workflow |

## Completion and cleanup

- [ ] Recheck that every actionable Issue and PR above is complete or has an explicit Ron-approved disposition.
- [ ] Decide whether informational Issue #5 should remain open or close.
- [ ] After the plan is complete, delete this temporary **Prioritization Checklist** Wiki page. Keep the **Home** landing page unless Ron asks otherwise.