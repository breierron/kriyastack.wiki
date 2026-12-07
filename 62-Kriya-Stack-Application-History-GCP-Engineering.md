# Kriya Stack — Application History — GCP Engineering

> **Status:** Historical application context
> **Scope:** GCP guidance for the consuming prototype
> **Authority:** Application-specific prototype context; not current Kriya Stack infrastructure.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Engineering-Principles-GCP-Engineering.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.
This page gives repository-relevant guidance for Kriya Stack's current
personal prototype. Future deployed workloads are conditional considerations,
not commitments.

## Authentication and trust boundaries

- Keep credentials out of source control, browser code, logs, and fixtures.
- Use the local GCP CLI and Application Default Credentials for local
  development; do not pass credentials to the application runtime.
- Keep cloud access in a Node or server-side boundary rather than browser code.
- Prefer short-lived, narrowly scoped identities and review access regularly.

Sources:

- [Google Cloud authentication overview](https://cloud.google.com/docs/authentication)
- [Google Cloud IAM best practices](https://cloud.google.com/iam/docs/best-practices)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

## IAM and Cloud Storage

- Grant the smallest role that satisfies the task.
- Review who can read, write, delete, or change bucket policy.
- Prefer IAM-based access and uniform bucket-level access where appropriate.
- Do not put sensitive information in bucket or object names.
- Keep project and bucket selection explicit.

Sources:

- [Cloud Storage best practices](https://docs.cloud.google.com/storage/docs/best-practices)
- [Uniform bucket-level access](https://docs.cloud.google.com/storage/docs/uniform-bucket-level-access)

## Data integrity and migration

For workout persistence and migration:

- Keep writes explicit and observable.
- Do not silently fall back to local storage after a GCP error.
- Use generation checks or equivalent concurrency protection for shared
  manifests.
- Validate backups before import and verify cloud read-back afterward.
- Preview migration effects and define duplicate handling.
- Do not delete the local source automatically as part of migration.
- Document retention, deletion, and recovery expectations before treating cloud
  storage as authoritative.

These are project recommendations, not claims that Google Cloud requires a
specific file format or migration sequence.

## Reliability and error handling

- Set explicit deadlines where supported.
- Classify errors as transient, authorization, validation, quota, or permanent
  data errors.
- Retry only operations that are safe to retry, using bounded exponential
  backoff and jitter.
- Make writes idempotent where possible.
- Surface failures to the caller; do not turn cloud failure into apparent
  success.

Source: [Cloud Storage best practices - handling errors](https://docs.cloud.google.com/storage/docs/best-practices)

## Operational visibility

Before a deployed service depends on GCP:

- record enough structured context to diagnose failures without logging secrets
  or sensitive workout data;
- monitor failed reads, writes, imports, retries, authorization failures, and
  quota errors;
- define a small number of useful service indicators;
- document investigation and recovery steps.

Source: [Google Cloud Well-Architected Framework - Operational excellence](https://docs.cloud.google.com/architecture/framework/operational-excellence)

## Cost and scope control

- Use the smallest suitable GCP service and storage class.
- Estimate storage, operation, network-egress, and logging costs.
- Set budgets, billing alerts, and ownership before persistent deployment.
- Avoid production-grade redundancy or automation without a demonstrated need.
- Reassess the architecture when actual usage or reliability needs change.

Source: [Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework)

## Review checklist

- Is GCP solving a demonstrated need?
- Are credentials unavailable to browser code and source control?
- Is the identity least-privileged?
- Is bucket access IAM-based and reviewable?
- Are writes safe to retry?
- Are cloud failures visible to callers?
- Are migration and recovery steps validated?
- Are logs useful without exposing secrets?
- Are cost and operational complexity proportionate to current use?

## Context-dependent practices

The following should not be mandatory for the current prototype without an
explicit decision:

- multi-region replication;
- formal SLOs and 24/7 alerting;
- Terraform or another infrastructure-as-code system;
- Secret Manager for credentials intentionally kept in local ADC;
- Cloud Run, GKE, Cloud Functions, or another hosting platform;
- CMEK, VPC Service Controls, or enterprise landing-zone architecture.
