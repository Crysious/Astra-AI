# ASTRA — Memory System Stage 0 Policy Contract

Version: 1.1  
Status: Approved Policy Baseline — Pending Document Integration  
Last Updated: 2027-01-01

## 1. Purpose and Scope

This document establishes the mandatory policy contract for implementing the Astra Memory System.

It defines authorization, access control, memory lifecycle, verification, deletion, auditing, time handling, database migration, backup, and recovery requirements.

All subsequent implementation phases must comply with this contract.

This document defines policy requirements. It does not prematurely prescribe implementation details that remain unresolved.

## 2. Authorization Authority

### 2.1 Final Authority

The Security Controller is the sole final authorization authority for Memory System operations.

The Memory System must enforce authorization decisions issued by the Security Controller.

The Memory System must not independently grant permissions or bypass authorization requirements.

### 2.2 Authorization Context

An authorization context must provide sufficient information to validate:

- Actor identity.
- Requested operation.
- Required permission.
- Operation purpose.
- Authorization reference.
- Authorization decision.
- Issue and expiration information.
- Correlation identifier.

### 2.3 Fail-Closed Principle

If authorization is missing, invalid, expired, ambiguous, or unverifiable, the operation must be denied.

No production operation may rely on an implicit authorization fallback.

## 3. Permission Categories

The initial permission categories are:

- MEMORY_READ
- MEMORY_CREATE
- MEMORY_UPDATE
- MEMORY_VERIFY
- MEMORY_ARCHIVE
- MEMORY_DELETE
- MEMORY_BACKUP
- MEMORY_RESTORE
- MEMORY_AUDIT_READ

The Security Controller determines whether an actor may perform each operation.

A permission must not be inferred solely from an access scope.

## 4. Access Scope Policy

The initial standardized access scopes are:

### PRIVATE

Memory belonging to an individual owner.

Access is restricted to authorized operations performed within the owner's permitted context.

### SHARED

Memory explicitly authorized for sharing with designated recipients or modules.

SHARED does not mean public access.

### ASTRA_INTERNAL

Memory reserved for authorized Astra internal operations.

It must remain separated from ordinary user-facing memory retrieval.

### Common Requirements

- All scopes require Security Controller authorization.
- Access scope defines the permitted audience or context, not an independent permission grant.
- Scope restrictions must be enforced during retrieval and modification.
- Unknown or unsupported scope values must be rejected.
- Existing legacy values must be inspected before migration.
- Ambiguous legacy values must be isolated for review rather than silently converted.

## 5. Independent Memory Status Dimensions

Memory validity and verification are independent status dimensions.

### 5.1 validity_status

Allowed values:

- ACTIVE
- EXPIRED
- ARCHIVED
- PENDING_REVIEW
- DELETED

### 5.2 verification_status

Allowed values:

- UNVERIFIED
- PARTIALLY_VERIFIED
- VERIFIED
- CONFLICTED
- DISPUTED
- SUPERSEDED

Changing one dimension must not implicitly change the other.

Each dimension must have independently validated transition rules.

## 6. Verification Policy

### 6.1 Verification Progression

Evidence-supported verification may progress through:

UNVERIFIED → PARTIALLY_VERIFIED → VERIFIED

A transition to VERIFIED must require sufficient evidence and an authorized verification decision.

Automatic promotion to VERIFIED is prohibited.

### 6.2 Conflict Detection

When contradictory evidence is identified, the affected memory must be eligible for transition to CONFLICTED.

CONFLICTED memories must not be automatically reused as established facts or as authoritative inputs for identity adaptation.

### 6.3 Dispute Handling

A legitimate dispute may cause a memory to enter DISPUTED.

A dispute must not be automatically dismissed because of elapsed time.

Resolution requires additional evidence and an authorized review decision.

### 6.4 Superseded Memories

When a newer, valid memory replaces an older memory, the older memory may be marked SUPERSEDED through an authorized transition.

Superseded content must not be treated as the current authoritative memory.

### 6.5 Audit Requirements

Every verification status change must record its evidence reference, actor, authorization reference, reason, timestamp, and outcome.

## 7. Pending Review Policy

PENDING_REVIEW memories are excluded from ordinary conversation and retrieval.

Access is permitted only to an explicitly authorized review role for an approved review purpose.

The Security Controller must authorize and control review access.

Review outcomes must distinguish at least:

- Approved.
- Revision requested.
- Rejected.

Until review is completed:

- The memory must not be treated as a verified fact.
- The memory must not be used as an authoritative identity input.
- The memory must not silently influence Astra's behavioral principles.

Review access and decisions must be auditable.

## 8. Ordinary Retrieval Eligibility

Ordinary retrieval must require all of the following:

- validity_status is ACTIVE.
- The memory has not expired.
- MEMORY_READ authorization is valid.
- The access scope is compatible with the requesting context.
- Verification status is suitable for the requested use.

The following validity states are excluded from ordinary retrieval:

- EXPIRED
- ARCHIVED
- PENDING_REVIEW
- DELETED

SUPERSEDED memories are excluded from current authoritative retrieval.

CONFLICTED and DISPUTED memories must not be automatically used as established facts or authoritative identity inputs.

A separate, explicitly authorized review workflow may access restricted memories when necessary.

## 9. Expiration and Time Handling

### 9.1 UTC Standard

All memory-related timestamps must use UTC.

The canonical representation is ISO 8601 with an explicit UTC indicator.

Example:

`2026-12-31T09:15:00Z`

Timezone-naive timestamps must not be accepted as canonical stored values.

### 9.2 Expiration Boundary

A memory is expired when:

`expires_at <= current_utc_time`

Expiration eligibility must be checked during retrieval, even if a maintenance process has not yet updated the stored validity status.

### 9.3 Reactivation

An expired memory may return to ACTIVE only after authorized revalidation.

Expiration must never be interpreted as deletion.

### 9.4 Clock Reliability

If the system cannot establish a trustworthy current time, expiration-dependent operations must fail safely.

Authorization decisions that depend on time validity must also fail safely when time cannot be verified.

## 10. State Transition Authorization

Every state transition must be independently authorized.

A transition request must include:

- Current state.
- Requested state.
- Status dimension.
- Actor.
- Required permission.
- Reason.
- Authorization reference.
- Correlation identifier.

The Security Controller must approve the operation.

The Memory System must reject invalid transitions.

State changes and their corresponding audit events must be committed atomically.

No status transition may silently bypass the authorization or audit process.

## 11. Deletion Governance

### 11.1 Request and Execution Separation

Deletion must use a two-stage authorization structure.

1. A user or authorized actor submits a deletion request.
2. The Security Controller validates the actor, target, and requested scope.
3. The Security Controller grants or denies final execution authorization.
4. The Memory System executes only the approved deletion scope.
5. The result is verified and recorded.

Deletion request authority does not automatically grant deletion execution authority.

For high-risk operations, requesting and executing responsibilities must be distinct. The requester must not directly execute the same high-risk operation under the same authorization. The technical enforcement mechanism remains open for separate implementation review; it may use two different human actors or an independently controlled technical executor whose independence can be verified and audited.

### 11.2 Physical Deletion

After approved deletion, the target memory body and associated personal data must be physically removed from the active memory store.

DELETED may be used as an internal processing state.

A completed deletion must not require retaining an ordinary memory row containing the deleted content.

The deletion record, rather than a retained memory body, is the authoritative record of completed deletion.

### 11.3 Related Data

Deletion must consider:

- memory_sources
- memory_source_links
- memory_relations
- memory_reviews
- memory_events
- Derived copies and other persisted representations

Data exclusively associated with the deleted memory must be removed when required by the approved deletion scope.

Shared source records must not be removed if other valid memories still depend on them.

Only the affected memory's association should be removed where appropriate.

Deletion affecting other memories requires impact assessment and additional authorization.

### 11.4 Minimal Deletion Records

Deletion records must not retain the deleted memory body or unnecessary personal information.

Only the minimum information required for deletion verification, auditing, and backup reconciliation may be retained.

Retention duration and exact record fields remain subject to an additional approved specification.

## 12. HMAC-Based Deletion Reconciliation

Astra will use HMAC-based non-identifying reference values to reconcile deletion decisions during backup restoration.

Requirements:

- Original memory identifiers must not be retained directly in ordinary deletion records.
- HMAC references must be generated using a protected secret key.
- References must be used only for authorized deletion reconciliation.
- Access to references and secret keys must be restricted.
- Key rotation and key retirement must be supported by an approved procedure.
- Retention duration must be explicitly defined.
- Reconciliation references must not be treated as completely anonymous information.

The HMAC mechanism must prevent previously deleted memories from being reintroduced through backup restoration.

## 13. Audit Event Requirements

Every relevant operation must generate an auditable event.

The audit model must independently represent both status dimensions.

Required information includes:

- Previous validity status.
- New validity status.
- Previous verification status.
- New verification status.
- Actor identifier.
- Authorization reference.
- Reason.
- UTC occurrence timestamp.
- Operation outcome.
- Correlation identifier.

An unchanged status dimension must preserve its existing value.

Audit records must not unnecessarily retain deleted memory content or personal information.

### 13.1 Atomicity

A status change and its corresponding audit event must be committed in the same database transaction.

If either operation fails, the entire transaction must roll back.

The system must not report a successful state change when the corresponding required audit event has not been persisted.

## 14. Source Provenance Requirements

Memory creation and verification must preserve source provenance.

Requirements include:

- Authorized source registration.
- Source validation.
- Explicit memory-to-source associations.
- Support for multiple sources.
- Traceability of evidence used in verification.
- Authorized access to source information.

Source records shared by multiple memories must be handled according to their remaining dependencies during deletion.

## 15. Database Migration Safety

All database schema changes must use explicit, versioned migrations.

Requirements:

- Preserve existing memory data.
- Preserve memory identifiers.
- Preserve valid relationships.
- Execute migrations transactionally.
- Roll back failed migrations.
- Reject unsupported future schema versions.
- Never silently recreate or overwrite an existing database.
- Complete backup and validation before destructive changes.
- Verify data integrity after migration.
- Run existing and newly required regression tests.

Migration scripts must be repeatable or must explicitly detect and reject an already-applied migration.

The existing SQLite architecture remains the baseline unless a separately approved architecture change is made.

## 16. Backup and Recovery Safety

### 16.1 Backup

- Backup creation requires Security Controller authorization.
- Backup files must be encrypted.
- Backup access must be restricted.
- Each backup must record its schema version and UTC creation timestamp.
- Backup integrity must be verifiable.

### 16.2 Recovery

Recovery must initially take place in an isolated environment.

Before operational deployment, the system must:

- Validate backup integrity.
- Verify schema compatibility.
- Verify data integrity.
- Verify memory relationships.
- Reconcile HMAC deletion references.
- Reapply previously approved deletion decisions.
- Verify audit consistency.

A deleted memory must not be restored merely because it exists in an older backup.

### 16.3 Recovery Authorization

Operational restoration requires Security Controller authorization.

Recovery execution and its outcome must be recorded.

If recovery fails, the existing operational database must remain preserved.

## 17. Test and Compatibility Requirements

The implementation must preserve the existing test suite while adding tests for:

- Authorization success and denial.
- Missing, invalid, and expired authorization contexts.
- Access scope enforcement.
- Ordinary retrieval eligibility.
- Independent validity and verification status changes.
- Invalid transition rejection.
- Verification and dispute resolution.
- PENDING_REVIEW access restrictions.
- UTC parsing and expiration boundaries.
- Physical deletion and related-data handling.
- HMAC deletion reconciliation.
- Audit event correctness.
- Transaction atomicity and rollback.
- Migration compatibility and failure recovery.
- Backup integrity and restoration.
- Reapplication of deletion decisions.

Production code must not contain test-only authorization bypasses.

Tests may use isolated test authorization fixtures, provided they cannot be enabled as production authorization mechanisms.

## 18. Open Decisions — Additional Approval Required

The following implementation details are not yet finalized.

1. Exact Security Controller interface, authorization token format, and validation protocol.
2. Detailed permission mapping for each access scope and actor type.
3. HMAC algorithm parameters, secret storage, rotation, retirement, and retention period.
4. Complete verification transition graph, including all permitted transitions out of CONFLICTED and DISPUTED.
5. Detailed access roles and permitted purposes for PENDING_REVIEW.
6. The technical mechanism for enforcing mandatory requester/executor responsibility separation in high-risk operations, including whether two different human actors or an independently controlled technical executor is appropriate.
7. Exact deletion handling for shared sources, relationships, reviews, and derived copies.
8. Final SQLite audit event column names and migration strategy for legacy events.
9. Canonical timestamp parsing, precision, and database representation.
10. Backup encryption format, key management, manifest structure, and deletion reconciliation procedure.
11. Deletion record retention and final disposal requirements.

No implementation may silently assume that an unresolved decision has been approved.

## 19. Implementation Gate

Implementation may begin only when:

- This policy contract has been reviewed and approved.
- Required open decisions for the relevant implementation phase have been resolved.
- Existing database and code have been inspected.
- A verified backup and rollback strategy are available.
- The implementation plan has been approved.

Implementation must proceed incrementally.

Each phase must include tests, verification results, and a review of its impact on existing architecture.

No destructive database operation may occur without explicit approval.

## 20. Architectural Principle

The Astra Memory System must preserve the following principle:

**Memory is not authority. Stored information must never override authorization, evidence, security policy, or human-approved governance.**

The Security Controller retains final authorization authority.

The Memory System is responsible for enforcing approved decisions, preserving provenance, protecting data integrity, and maintaining auditable operations.

Astra must remain transparent, secure, verifiable, and accountable throughout memory creation, retrieval, modification, deletion, backup, and recovery.


## Approved Stage 0 Governance Clarifications — 2027-01-01

The following clarifications are approved and supersede any earlier wording in this document that describes these policy principles as undecided:

### Timestamp representation

All system timestamps use UTC ISO 8601. SQLite stores timestamps as fixed-format TEXT with exactly six fractional-second digits and a trailing `Z`, for example `2027-01-01T08:30:15.123456Z`. Timezone-naive input is rejected; input with an explicit offset is normalized to UTC. Precision finer than microseconds must not be silently rounded or truncated. Source-origin time and Astra-recorded time remain distinct. Timestamp ordering alone does not establish event order; independent identifiers or explicit ordering information are required where deterministic order matters.

### Backup encryption and recovery

Backup data uses authenticated encryption with an envelope-encryption structure. KEK, per-backup DEK, and HMAC reconciliation keys are separated by purpose. Key identifiers and versions are recorded without exposing secret material. The backup manifest records backup identity, format/schema versions, UTC creation time, encryption parameters, key identifier/version, and integrity information; the manifest itself is authenticated. Recovery occurs in isolation, validates integrity and schema compatibility, reapplies deletion decisions through HMAC reconciliation, and does not authorize operational cutover merely because validation succeeded. SQLite backups must represent a consistent database state, including relevant journal/WAL state where applicable.

### Deletion-record retention and disposal

Deletion audit records and HMAC deletion-reconciliation records are logically separate. Deletion records must not retain deleted content, unnecessary personal information, or original memory identifiers. Audit records follow separately approved audit and legal retention periods. HMAC references remain until every relevant backup and copy is verified as no longer recoverable. HMAC key rotation or retirement must preserve verification of all still-required references. Final disposal requires separate Security Controller approval, execution, verification, and audit.

### SQLite migration safety

The actual existing SQLite schema and stored data are authoritative inputs to final migration design. Existing-to-new mappings must be explicit; ambiguous values are isolated for review. Schema changes use explicit, versioned migrations. A verified backup is required before migration, migration is tested on a separate copy, and existing databases must never be silently recreated or overwritten. Physical schema and migration SQL remain subject to actual database inspection and separate approval.

The following earlier open-decision topics are therefore resolved at the policy/design-principle level: timestamp precision and representation; backup encryption and recovery principles; deletion-record retention and disposal principles. Their remaining physical formats, algorithm parameters, key-store choices, retention periods, and operational schedules remain technical decisions where not explicitly specified above.
