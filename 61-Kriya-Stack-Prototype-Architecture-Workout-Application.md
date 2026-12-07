# Kriya Stack — Prototype Architecture — Workout Application

> **Status:** Historical application context
> **Scope:** Workout application prototype architecture
> **Authority:** Application-specific historical context; not current Kriya Stack architecture.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Kriya-Stack-Prototype-Architecture.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.
> **Design document — not implementation authorization.**
> This page records the approved architecture baseline for the personal,
> non-production prototype. It does not authorize application-code changes,
> credential creation, deployment, bucket mutation, or automatic deletion of
> local data.

## Purpose and scope

Kriya Stack is a personal betterment application beginning with planning
workouts, recording what happened, and learning from the difference. This
document defines the smallest useful persistence design beyond the current
browser-only skateboard:

1. **Local Storage mode** — the current local browser mode remains supported.
2. **GCP mode** — a future personal mode stores versioned Parquet snapshots in
   Google Cloud Storage.

The design is intentionally personal-only, GCP-oriented, and non-production.
It preserves user control and portability while avoiding a service fleet,
multi-user product, or generalized data platform.

## Current implementation focus

Ron has narrowed the first implementation increment to a useful personal,
non-production prototype:

- polish the frontend and split functionality into clear pages;
- provide common navigation shared by all app pages;
- edit and delete individual workout records;
- provide a clearly separated **Delete all test data** action for development
  convenience; and
- save and load personal app data in `gs://kriyastack-dev-workouts` through the
  local ADC helper boundary described below.

The internal development Wikidiary is not visible in the application, is not
part of app navigation, and must not be mixed with workout or other app data.
It remains internal development material only.

### Initial implementation scope

This documentation records the following bounded acceptance criteria for the
initial implementation; it does not authorize application-code changes:

1. The app presents clear pages with common navigation and keeps each page's
   purpose understandable.
2. A user can edit and delete one workout record, with the result visible after
   reload in the selected persistence mode.
3. **Delete all test data** is a distinct, clearly labeled development action;
   it is not combined with single-record deletion and is not an automatic
   cleanup path.
4. Local mode remains available, and GCP mode saves and loads personal data in
   `gs://kriyastack-dev-workouts` through the local ADC helper; ADC credentials
   never reach browser JavaScript.
5. GCP data continues to use the approved versioned `WorkoutRecord`, immutable
   Parquet snapshots, manifest, and generation-checked current pointer.
6. Cloud failures remain visible, with manual retry or re-entry and no silent
   Local Storage fallback or automatic local-data clearing.
7. The internal development Wikidiary is absent from the app UI, navigation,
   runtime storage, and workout-data model.

These criteria are intentionally limited to the first implementation step.
They do not require production deployment or production operations.

## Current local skateboard and future GCP mode

### Current skateboard

The current application is a direct-open browser application. Its service
persists separate planned and completed arrays under the
`kriyaStack.activities.v1` Local Storage key. IDs are generated locally.
Strava CSV imports are additive and use the Strava activity ID to skip
duplicates. There is no current authentication, cloud adapter, migration
protocol, or runtime backup service.

### Future GCP mode

The future mode uses:

- GCP project: `kriyastack-dev`
- Bucket: `gs://kriyastack-dev-workouts`
- Location: US multi-region
- Storage class: STANDARD
- Uniform bucket-level access
- Public access prevention
- Ordinary seven-day soft-delete protection
- No retention lock or required object versioning
- Personal ownership: Ron only
- Online-only cloud reads and writes

The first GCP boundary is a **local authenticated helper** using Google
Application Default Credentials (ADC). ADC credentials must never be exposed to
browser JavaScript. A deployed browser-authenticated origin is future work, not
part of this prototype baseline.

## Application architecture

The browser UI and orchestration layer owns forms, view state, mode selection,
status messages, and explicit retry/re-entry prompts. A persistence selector
chooses exactly one adapter for each operation:

- **Local Storage adapter** reads and writes the existing browser-local copy.
- **GCP/Parquet adapter** calls the local ADC helper; the helper performs
  authenticated Cloud Storage operations and returns structured results.

The cloud adapter does not silently fall back to Local Storage after a failed
cloud operation. The Local Storage copy remains untouched during migration and
after a cloud failure.

```mermaid
flowchart TD
    UI["Browser UI and orchestration<br/>Plan / Record / Import / status"]
    Config["Configuration values and toggles<br/>mode = local | gcp<br/>project, bucket, region, schema version"]
    Selector["Persistence selector<br/>chooses exactly one adapter"]
    Local["Local Storage adapter<br/>kriyaStack.activities.v1"]
    Helper["Local ADC helper boundary<br/>authenticated local process<br/>ADC never reaches browser JS"]
    GCP["GCP / Parquet adapter<br/>online-only cloud reads and writes"]
    Bucket["Cloud Storage bucket<br/>gs://kriyastack-dev-workouts<br/>US multi-region, STANDARD"]
    Snap["Immutable Parquet snapshot<br/>workouts/v1/owner=personal/snapshots/&lt;id&gt;/"]
    Manifest["Manifest and current pointer<br/>manifests/&lt;id&gt;.json<br/>manifests/current.json"]
    Record["Versioned WorkoutRecord<br/>planned + actual + provenance"]
    Reflection["Separate reflections / wikidiary records<br/>append-safe, not workout facts"]
    Backup["Downloadable JSON backup<br/>migration and provider-independent recovery"]
    Migration["Migration flow<br/>backup -> preview/validate -> import -> read-back verify"]
    Error["Visible error and manual retry<br/>no silent fallback, no indefinite retry"]
    Provenance["Provenance<br/>stable record id, source, import id,<br/>created/updated metadata"]

    UI --> Config
    UI --> Selector
    Selector -->|local mode| Local
    Selector -->|gcp mode| GCP
    Local --> Record
    Local --> Backup
    GCP --> Helper
    Helper --> Bucket
    Bucket --> Snap
    Bucket --> Manifest
    Snap --> Record
    Manifest -->|identifies complete snapshot| Snap
    Manifest -->|generation-checked update| Bucket
    Record --> Provenance
    Record -. separate related data .-> Reflection
    UI --> Migration
    Migration --> Backup
    Migration --> Selector
    GCP -->|failure or generation conflict| Error
    Error --> UI
```

The diagram shows logical boundaries, not a commitment to a specific local
helper framework or deployment topology.

## Object model

### WorkoutRecord

The canonical logical object is a small, versioned `WorkoutRecord`. It has one
stable record identity and distinct planned and actual sections:

```json
{
  "schemaVersion": 1,
  "id": "stable-record-id",
  "planned": {
    "title": "Easy run",
    "date": "2026-12-06",
    "activityType": "run"
  },
  "actual": {
    "date": "2026-12-06",
    "activityType": "run",
    "distance": {
      "value": 5,
      "unit": "km"
    },
    "metrics": {
      "elapsedTime": null,
      "movingTime": null,
      "averageHeartRate": null
    }
  },
  "provenance": {
    "source": "manual",
    "sourceId": null,
    "createdAt": "2026-12-06T00:00:00Z",
    "updatedAt": "2026-12-06T00:00:00Z"
  }
}
```

The example is illustrative, not a required literal payload. Unknown values
remain unknown (`null` or an omitted field according to the schema rules);
dates and metrics are never guessed. Activity-specific data stays
activity-specific:

- running may contain distance, duration, pace, heart-rate, and imported
  source fields;
- strength may contain exercises and sets;
- other activities may contain their own bounded fields without forced
  sets/reps.

Planned and actual activity are related but not conflated. A completed record
may retain the planned record ID/title link, while an imported activity may
have no planned counterpart.

### Reflections and internal development Wikidiary

Historical workout facts remain separate from later reflections. Reflections
are append-safe related records, suitable for dated observations or curated
durable knowledge. The internal development Wikidiary is a separate working
space: it is not user-facing, not linked from app navigation, not loaded by the
application, and not stored in the workout/app-data objects or manifests. It is
not included in the initial persistence implementation.

## Object layout

The cloud mode writes complete immutable snapshots. A recommended layout is:

```text
workouts/
  v1/
    owner=personal/
      snapshots/
        2026-12-06T193116Z-<snapshot-id>/
          actualDate=2026-12-06/
            part-000.parquet
          plannedDate=2026-12-07/
            part-000.parquet
          undated/
            part-000.parquet
      manifests/
        2026-12-06T193116Z-<snapshot-id>.json
        current.json
```

Partition selection is deterministic: actual date first, otherwise planned
date, otherwise `undated`. The snapshot is immutable once published. A later
write creates a new snapshot rather than mutating old Parquet parts.

## Manifest format

The manifest identifies the complete readable snapshot and provides integrity
metadata:

```json
{
  "manifestVersion": 1,
  "schemaVersion": 1,
  "owner": "personal",
  "snapshotId": "2026-12-06T193116Z-<snapshot-id>",
  "createdAt": "2026-12-06T19:31:16Z",
  "recordCount": 42,
  "parts": [
    {
      "object": "workouts/v1/owner=personal/snapshots/<snapshot-id>/actualDate=2026-12-06/part-000.parquet",
      "rowCount": 10,
      "sha256": "<hash>"
    }
  ]
}
```

`manifests/current.json` is a small current pointer containing the current
manifest identity and generation metadata. Updating it uses a Cloud Storage
generation-match precondition. A generation conflict is visible and requires
reload/review; it must not silently overwrite another current pointer or
discard data.

## Read and write flows

### Local mode

1. The selector chooses Local Storage.
2. The adapter loads and normalizes the local state.
3. A user action creates or updates a `WorkoutRecord`.
4. The adapter writes the local serialized state.
5. A local write failure is shown to the user; the application does not invent
   missing data.

### GCP read

1. The selector chooses GCP mode.
2. The UI requests the current snapshot through the GCP adapter.
3. The local ADC helper authenticates as Ron and reads `current.json`.
4. The helper reads and verifies the manifest's Parquet parts and hashes.
5. The adapter returns records to the UI.

### GCP write

1. The UI/orchestration layer produces a new logical record set.
2. The adapter writes new Parquet parts under a new snapshot ID.
3. The adapter writes the immutable manifest.
4. The adapter updates `manifests/current.json` with the expected generation.
5. The adapter reads back the current pointer and manifest before reporting
   success.

No cloud write mutates the previous snapshot. A lost response must be
investigated using stable IDs and provenance before re-entry, rather than
blindly creating a second copy.

## Migration flow

Migration is explicit and additive until the user deliberately chooses a
future cleanup action:

1. Download a JSON backup from the local state.
2. Preview the proposed import and validate schema, IDs, dates, links,
   provenance, and activity-specific fields.
3. Show duplicate handling explicitly; do not silently overwrite or discard.
4. Import into a new cloud snapshot.
5. Read back the current manifest and records.
6. Report success only after verification.
7. Leave Local Storage intact. There is no automatic local clear.

The JSON backup is provider-independent and is also the deliberate restore
format. It is not a replacement for the immutable Parquet snapshot history.

## Failure behavior

The prototype favors visible, understandable failure over hidden recovery:

- authentication, permission, quota, network, malformed-data, and cloud
  read/write errors are shown clearly;
- a cloud failure does not silently fall back to Local Storage;
- Local Storage is left unchanged after a failed cloud operation;
- the user is told to resolve the problem and retry or re-enter the workout;
- there is no indefinite automatic retry, automatic rollback, or invented data;
- current-pointer generation conflicts require reload/review;
- migration does not clear local data automatically;
- a response-loss case requires checking stable IDs/provenance before retrying.

This is not a production recovery system. The application does not promise
background synchronization, conflict merging, or guaranteed recovery from
every provider outage.

## Configuration values and toggles

The initial configuration surface is deliberately small:

| Value | Prototype baseline |
| --- | --- |
| Persistence mode | `local` or `gcp` |
| GCP project | `kriyastack-dev` |
| Bucket | `gs://kriyastack-dev-workouts` |
| Location | `US` multi-region |
| Storage class | `STANDARD` |
| Schema version | `1` |
| Owner scope | `personal` |
| Cloud write policy | online-only |
| Authentication | local ADC helper |
| Local fallback after cloud failure | disabled |
| Automatic runtime recovery | disabled |

ADC configuration belongs to the local environment and must not be stored in
the repository, browser storage, page source, or client-side configuration.

## Explicit non-goals

The following production or product concerns are deferred, not requirements
for this initial implementation:

- multi-user accounts, teams, or cross-account isolation;
- deployed browser authentication or browser-exposed service credentials;
- offline queues, background synchronization, or automatic conflict merging;
- automatic recovery, rollback, or indefinite retry;
- complex retention, backup, recovery, or monitoring/SLO services;
- Apache Iceberg, Spark, a database, API service, or generalized lakehouse;
- a user-facing reflections or Wikidiary product;
- production availability, on-call operations, or a generalized multi-domain
  activity model.

The prototype still does not authorize credentials creation, deployment,
bucket mutation, or any application-code change merely by documenting this
architecture.

## Open future work

Future work may be considered only when evidence justifies expanding beyond the
prototype:

1. Implement the approved adapter boundary and migration flow in a separate,
   explicitly approved implementation Issue.
2. Decide whether a deployed origin and browser authentication are worth the
   added operational and security complexity.
3. Add tested export/restore and verified deletion workflows.
4. Establish a small operational policy for cost alerts, quota failures, and
   backup verification.
5. Revisit conflict handling if concurrent use becomes real.
6. Add reflections/wikidiary records when their user value and boundaries are
   clear.
7. Reassess storage technology only if Parquet snapshots stop being the
   simplest adequate solution.

The skateboard remains the source of learning. Future architecture should be
expanded incrementally: skateboard -> scooter -> bicycle -> car.
