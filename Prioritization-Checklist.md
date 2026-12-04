# Temporary issue and PR prioritization plan

_Last refreshed: 2026-12-04_

Use this page to work through the current open backlog in dependency order. This is a recommended sequence, not a change to GitHub labels. Refresh issue and PR states as work completes.

Each **Recommended prompt** is collapsed by default. Copy the prompt for the specific task only after checking its blockers and Ron's approval comment. Prompts allow research and refinement before approval, but not implementation or consequential writes.

## Coordinator, research, and review flow

- Start with Sutra for ordinary work. Sutra coordinates the handoffs; direct specialist conversations are for unique use cases.
- When a task needs unfamiliar or version-sensitive technical research, Sutra can explicitly delegate a bounded question to Vidya through Copilot. Pass the relevant repository/version context and ask for authoritative citations. Do not assume automatic Issue/comment triggers or direct agent-to-agent messaging. Vidya's findings are advisory; Wiki drafts require Ron's explicit approval before publication.
- After Karma pushes or updates a PR, Sutra initiates Dharma rereview before asking Ron to review. Route requested changes back to Karma and repeat, with a maximum of three rereview rounds; if unresolved, stop and escalate to Ron. After Dharma approves, present the PR to Ron. Never merge automatically.

## Approval rule

Before implementation or other consequential project changes, make sure the relevant Issue has an explicit Ron approval comment naming the scope being approved. An example is: **“Approved: proceed with the scope and acceptance criteria in this Issue.”** Research and issue refinement may happen before approval; code, Wiki publication, and other consequential writes wait for it. If the approved scope changes, get renewed approval. Ron makes all merge and final approval decisions.

Start by reviewing [#21 - Require Ron approval in Issue comments before agent execution](https://github.com/breierron/kriyastack/issues/21) and recording Ron's sign-off there. The current Wiki plan was published at Ron's direct request.

## Recommended sequence

### 1. Completed Strava PR

- [x] Review [PR #11 - feat: import Strava runs from CSV](https://github.com/breierron/kriyastack/pull/11), linked to [Issue #9](https://github.com/breierron/kriyastack/issues/9).
- [x] Check the current diff and run relevant tests; PR #11 was merged.
- [x] The pre-merge Dharma review step is no longer actionable after the merge.
- [x] Ron decided to merge PR #11.

### 2. Establish review and research workflows

- [x] [#10 - Record Dharma reviews and refinements on Issues](https://github.com/breierron/kriyastack/issues/10): implemented and verified through merged [PR #22](https://github.com/breierron/kriyastack/pull/22).
- [x] [#14 - Add a documentation research agent](https://github.com/breierron/kriyastack/issues/14): implemented as [Vidya](https://github.com/breierron/kriyastack/pull/23), merged and closed. Use the Coordinator, research, and review flow above for future work with Vidya.

### 3. Resolve agent identity and activity

- [ ] [#12 - Establish thematic personas and avatar identities](https://github.com/breierron/kriyastack/issues/12): Ron selects the human-role name and avatar direction in comments before implementation.

<details>
<summary>Recommended prompt for Issue #12</summary>

```text
Sutra, initiate Issue #12 and coordinate Dharma's review. Recommend a human-role name with meaning/context, distinct role personalities, and four coordinated abstract avatar concepts. Do not assume Ron's name or artwork choices. Do not have Karma edit the README, agent descriptions, or avatar assets until Ron explicitly approves the name and visual direction in this Issue's comments.
If Ron requests linguistic or cultural context for a name, explicitly ask Vidya for bounded, source-cited research. Distinguish project metaphors from literal translations; Ron makes the final choice.
```

</details>

- [ ] [#13 - Show agent identities and activity in GitHub comments and the CLI](https://github.com/breierron/kriyastack/issues/13): start only after #12; use approved images and clear text fallbacks.

<details>
<summary>Recommended prompt for Issue #13</summary>

```text
Sutra, initiate Issue #13 only after verifying that #12 is complete, its avatar assets are approved and available, and Ron has explicitly approved Issue #13. If the agreed activity signals depend on current GitHub or Copilot CLI capabilities, explicitly delegate a bounded research question to Vidya and use cited findings; do not assume automatic status detection. Coordinate Karma's implementation and Dharma's rereview flow. Use approved images in comment bodies with role labels; keep the actual GitHub account author clear. Use text-first CLI indicators and never claim live status the workflow cannot observe. Do not add dependencies or application UI.
```

</details>

### 4. Deliver workout views, then storage foundations

- [ ] [#15 - Add toggleable table and calendar views for workouts](https://github.com/breierron/kriyastack/issues/15): includes backward-compatible planned, completed, and imported workout models; optional planned dates; editable actual completion dates; unscheduled visibility; table/calendar toggle.

<details>
<summary>Recommended prompt for Issue #15</summary>

```text
Sutra, initiate Issue #15. Before implementation, verify that Ron explicitly approved it in the Issue comments. Coordinate Karma's implementation and Dharma's review. Implement the backward-compatible planned/completed/imported workout models and toggleable table/calendar views. Keep dates optional for manual plans, record an editable actual completion date defaulting to today, preserve imported Strava fields, and keep undated legacy records discoverable without guessing dates. If calendar-library or browser-capability questions remain, explicitly ask Vidya for focused, current, source-cited research; Dharma assesses the design, and no library is added without Ron's approval. Run focused tests and preserve direct-open browser use.
```

</details>

- [ ] [#19 - Add a browser workout repository/service layer](https://github.com/breierron/kriyastack/issues/19): blocked by #15; keep local storage behind a small service boundary and preserve existing records.

<details>
<summary>Recommended prompt for Issue #19</summary>

```text
Sutra, initiate Issue #19 only after #15 is complete and Ron explicitly approved it in the Issue comments. Coordinate Karma's implementation and Dharma's design review. Add only the small workout service/repository boundary in the Issue, with local storage as the adapter. Preserve kriyaStack.activities.v1 records, imported Strava behavior, and direct-open browser usage. Do not add cloud storage or authentication. Run the focused compatibility tests.
```

</details>

- [ ] [#20 - Move workout persistence to cloud storage](https://github.com/breierron/kriyastack/issues/20): blocked by #15 and #19. Dharma recommends options; Ron approves provider, authentication, migration, privacy, conflict, offline, and cost decisions before implementation.

<details>
<summary>Recommended prompt for Issue #20</summary>

```text
Sutra, initiate Issue #20 only after #15 and #19 are complete and Ron explicitly approved it. Have Vidya research current provider documentation and return cited, version-aware findings covering authentication, privacy/data region, migration, conflicts, offline behavior, export/deletion, and cost. Have Dharma assess the architecture and tradeoffs. Do not initiate implementation or choose a provider until Ron approves one in this Issue's comments. Never commit credentials or risk silent data loss.
```

</details>

- [ ] [#16 - Modularize the browser workout view](https://github.com/breierron/kriyastack/issues/16): blocked by #15 and #19. Reassess after those tasks and do only UI modularity that remains useful; close if the service layer resolves the concern.

<details>
<summary>Recommended prompt for Issue #16</summary>

```text
Sutra, initiate Issue #16 only after #15 and #19 are complete and Ron explicitly approved it. Inspect the resulting code and coordinate Dharma's assessment of remaining UI/presentation boundaries that would materially improve maintainability. Do not duplicate the service/repository work in #19. If no separate UI refactor is justified, report that and recommend closing the Issue; otherwise coordinate only the approved small refactor and preserve behavior.
```

</details>

### 5. Run the deferred reviews

- [ ] [#17 - Conduct a repository security review](https://github.com/breierron/kriyastack/issues/17): blocked by #9, #10, #12-#16, #19, #20, and #21. Review only after the planned changes are complete; track remediation separately.

<details>
<summary>Recommended prompt for Issue #17</summary>

```text
Sutra, initiate Issue #17 only after all listed blockers are complete and Ron has explicitly approved the review in this Issue's comments. Invoke the dedicated security-review agent for repository-controlled code and workflows. Report confirmed findings with evidence, impact, severity, and mitigations; distinguish concerns from confirmed issues. Do not test unrelated targets or change/remediate code. Leave prioritization and follow-up approval to Ron.
```

</details>

- [ ] [#18 - Review agent roles and workflows using lessons learned](https://github.com/breierron/kriyastack/issues/18): blocked by #9, #10, #12-#16, #19, #20, and #21. Dharma reports recommendations; Ron decides what to change.

<details>
<summary>Recommended prompt for Issue #18</summary>

```text
Sutra, initiate Issue #18 only after all listed blockers are complete and Ron has explicitly approved the review in comments. Have Dharma use evidence from the completed Issues/PRs to assess agent boundaries, handoffs, approvals, research, attribution, and workflow friction. Report what worked, specific lessons, and prioritized small recommendations—including “no change needed” where appropriate. Do not edit files or change workflows; Ron decides what to adopt.
```

</details>

### Informational item

- [ ] [#5 - Track absence of an independent QA/test role](https://github.com/breierron/kriyastack/issues/5) is explicitly informational. Ron decides whether to keep it open for future consideration or close it; it does not block implementation work.

## Open-work inventory at refresh

| Item | Status / dependency |
| --- | --- |
| [PR #11](https://github.com/breierron/kriyastack/pull/11) | Merged; implements Issue #9 |
| [PR #22](https://github.com/breierron/kriyastack/pull/22) | Merged; implements Issue #10 |
| [PR #23](https://github.com/breierron/kriyastack/pull/23) | Merged; implements Issue #14 and adds Vidya |
| [#5](https://github.com/breierron/kriyastack/issues/5) | Open; informational only |
| [#9](https://github.com/breierron/kriyastack/issues/9) | Open; linked to PR #11 |
| [#10](https://github.com/breierron/kriyastack/issues/10) | Closed; implemented by merged PR #22 |
| [#12](https://github.com/breierron/kriyastack/issues/12) | Open; owner name/art approval needed |
| [#13](https://github.com/breierron/kriyastack/issues/13) | Open; blocked by #12 |
| [#14](https://github.com/breierron/kriyastack/issues/14) | Closed; implemented by merged PR #23 |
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