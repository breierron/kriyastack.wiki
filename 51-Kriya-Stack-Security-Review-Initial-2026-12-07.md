# Kriya Stack — Security Review — Initial — 2026-12-07

> **Status:** Dated security record
> **Scope:** Initial security findings for the application prototype
> **Authority:** Historical evidence only; no finding is represented as remediated.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Initial-Securtity-Review.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.
**Date:** 2026-12-07  
**Repository:** `breierron/kriyastack`  
**Review type:** Read-only security review

## Scope

This review covered application data flows, Strava CSV import, browser
persistence, ADC and GCP boundaries, agent definitions, GitHub workflows, Wiki
handling, attribution guidance, and permission boundaries.

No confirmed exploitable vulnerability was identified. The items below are
security concerns and limitations that require owner decisions or separate
approved remediation work.

## Findings and concerns

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟡 MEDIUM | `workout-service.js` | 5-20 | Personal workout and Strava-derived data is stored unencrypted in browser `localStorage`. This is an expected prototype privacy boundary, but same-origin scripts or browser-profile access could read it. | 9/10 |
| 2 | 🟡 MEDIUM | `snapshot.js`, `gcp-persistence-helper.js` | 24-35, 75-111; 26-45 | Snapshot hashes and manifest digests detect accidental changes but do not provide cryptographic authenticity when data and integrity metadata share the same bucket. | 8/10 |
| 3 | 🟡 MEDIUM | `gcp-persistence-helper.js`, `README.md` | 10-14; 216-232 | ADC permissions depend on the runtime environment. No credential leakage was found, but the code does not independently constrain the effective principal or prevent use outside the documented local boundary. | 8/10 |

These are not confirmed public-access or exploitation findings. Their actual
impact depends on browser-origin trust, GCP IAM policy, bucket configuration,
and future deployment choices.

## Recommended mitigations

Recommendations do not authorize implementation:

- Document the browser-local privacy boundary and evaluate encrypted or
  server-side storage before shared or production use.
- Keep bucket IAM least-privileged and consider an independently trusted
  integrity mechanism if multiple principals or untrusted infrastructure will
  access the data.
- Restrict the ADC principal to required bucket operations and define an
  explicit environment/deployment boundary before enabling cloud persistence
  outside local development.

## Areas reviewed with no confirmed findings

- **Strava CSV import:** `strava-import.js`, `app.js`; imported values use DOM
  text APIs rather than HTML injection sinks, and no shell, SQL, URL-fetch, or
  code-evaluation path was found.
- **Date handling:** `workout-calendar.js`; date keys are syntactically and
  calendar validated.
- **Browser rendering:** `workout-view.js`; user/imported content is assigned
  through `textContent` or attributes.
- **GCP/browser boundary:** the browser does not load the GCP helper or receive
  ADC credentials.
- **Agent definitions and lifecycle skills:** approval and merge authority
  remain with Ron, and role labels do not imply independent identity or
  authority.
- **Attribution guidance:** the repository guidance does not grant external
  reuse permission for avatar assets.
- **Wiki handling:** guidance requires drafts rather than automatic publication,
  and no automatic Wiki trigger was found.

## Limitations

- No `.github/workflows` files are present, so workflow triggers, tokens, and
  permissions could not be assessed.
- GCP IAM policies, bucket ACLs, ADC contents, deployment configuration, and
  repository settings were not available.
- Node was unavailable, so the GCP Node test could not run. Available Strava
  import, approval-gate, and skills tests passed under their available runner.
- No external targets were tested.

## Conclusion

No confirmed exploitable vulnerability was identified. The principal security
boundaries requiring future owner decisions are browser-local unencrypted
health data, GCP IAM/ADC least privilege, and independently authenticated
snapshot integrity. Any remediation requires a separate approved Issue or PR.
