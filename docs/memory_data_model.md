# Astra Memory Data Model and SQLite Implementation Specification

Version: 1.1  
Status: Technical Design Specification — Review Draft  
Last Updated: 2026-12-31

## 1. Purpose

This document defines the technical data model and implementation architecture for Astra's Memory System.

It translates the Memory System Architecture, Memory-Identity Architecture, and approved Stage 0 Policy Contract into a practical SQLite-based design.

The objectives are to establish:

- Reliable persistent memory storage.
- Structured memory classification.
- Source provenance and verification tracking.
- Context-aware memory retrieval.
- Memory conflict detection and resolution.
- Controlled memory correction and deletion.
- Backup, restoration, and integrity verification.
- Separation between memory operations and identity governance.
- Security Controller authorization enforcement.
- Auditable and permission-controlled memory management.

This document defines intended architecture and implementation requirements. Features described here must not be considered implemented until working code and verification evidence exist.

The approved Stage 0 Policy Contract is the governing policy baseline. If this technical specification conflicts with that contract, the policy contract takes precedence.

## 2. Design Principles

The Memory Data Model must follow these principles:

1. Data Integrity: Preserve consistency and prevent accidental corruption.
2. Provenance: Maintain traceable information about memory sources.
3. Verification: Distinguish verified information from assumptions and interpretations.
4. Privacy: Minimize unnecessary storage of sensitive information.
5. Separation: Keep memory data separate from Astra's core identity and security policies.
6. Reversibility: Support controlled correction and recovery.
7. Accountability: Record important memory operations.
8. Least Privilege: Restrict access according to assigned permissions.
9. Portability: Prefer standard formats and maintainable database structures.
10. Human Oversight: Require appropriate human approval for important operations.
11. Authorization Integrity: Enforce Security Controller decisions without independent permission escalation.
12. Fail-Closed Operation: Deny protected operations when authorization cannot be verified.
13. Deletion Integrity: Prevent deleted information from returning through backups or derived data.
14. Auditability: Preserve traceable records of important operations without retaining deleted content unnecessarily.

## 3. Initial Technology Stack

The initial implementation should use:

- Programming Language: Python 3.12.
- Database: SQLite.
- Database Interface: Python sqlite3.
- Structured Data Exchange: JSON.
- Text Search: SQLite FTS5, when available.
- Testing: Pytest.
- Logging: Python logging.
- Version Control: Git and GitHub.

The initial system should operate without requiring a separate database server.

Vector search and external knowledge databases may be introduced in later development stages.

Technology choices must remain compatible with Astra's available hardware and operating budget.

## 4. Memory Data Architecture

The Memory System should initially contain the following logical components.

### 4.1 Memory Repository

Responsible for:

- Creating memory records.
- Retrieving memory records.
- Updating authorized metadata.
- Managing memory status.
- Applying retention policies.
- Enforcing approved access scope restrictions.

The repository must not independently authorize protected operations.

### 4.2 Source Registry

Responsible for:

- Recording memory origins.
- Preserving source metadata.
- Connecting memories to their supporting evidence.
- Supporting provenance verification.
- Identifying source records shared by multiple memories.

### 4.3 Memory Retrieval Engine

Responsible for:

- Searching relevant memories.
- Applying access restrictions.
- Filtering by verification and validity.
- Checking expiration.
- Enforcing authorization decisions.
- Ranking eligible results according to relevance.

A memory identifier alone must never grant access.

### 4.4 Memory Validation Engine

Responsible for:

- Evaluating source reliability.
- Managing verification states.
- Detecting conflicting information.
- Identifying outdated records.
- Preparing review requests.
- Preserving verification evidence.

The Validation Engine may recommend status changes but must not bypass required authorization.

### 4.5 Memory Governance Controller

Responsible for:

- Coordinating memory governance operations.
- Processing correction and deletion requests.
- Preparing authorization requests.
- Coordinating approved backup and recovery operations.
- Maintaining appropriate audit records.
- Enforcing authorization decisions issued by the Security Controller.

The Memory Governance Controller is not an independent final authorization authority.

The Security Controller is the sole final authorization authority for protected Memory System operations.

### 4.6 Identity Integration Interface

Responsible for:

- Providing eligible memories to the Identity Adaptation Layer.
- Communicating verification status and provenance.
- Enforcing identity influence boundaries.
- Preventing direct memory-based modification of core identity.

The Identity Integration Interface must not independently authorize identity changes.

Human approval for important identity changes and Security Controller authorization are separate requirements.

## 5. Database Structure

The initial SQLite database should use the following logical tables:

| Table | Purpose |
|---|---|
| memories | Main memory records |
| memory_sources | Source and provenance information |
| memory_source_links | Relationships between memories and sources |
| memory_relations | Relationships between memories |
| memory_events | Memory operation and audit history |
| memory_reviews | Pending verification and review tasks |
| memory_deletion_records | Minimal deletion and backup reconciliation records |

Each table must have a clearly defined responsibility.

The database should use foreign key constraints and appropriate indexes.

SQLite foreign key enforcement must be explicitly enabled for each database connection.

The initial implementation must preserve the existing seven-table architecture unless an approved migration requires a documented change.

## 6. Memory Record Schema

### 6.1 Main Memory Fields

The memories table should contain:

| Field | Type | Purpose |
|---|---|---|
| memory_id | TEXT | Unique memory identifier |
| memory_type | TEXT | Memory category |
| content | TEXT | Memory content |
| verification_status | TEXT | Verification state |
| validity_status | TEXT | Current validity |
| confidence | REAL | Confidence assessment |
| relevance | REAL | Relevance assessment |
| identity_influence_level | INTEGER | Permitted identity influence level |
| access_scope | TEXT | Authorized access scope |
| created_at | TEXT | Creation timestamp |
| updated_at | TEXT | Last update timestamp |
| last_verified_at | TEXT | Last verification timestamp |
| expires_at | TEXT | Optional expiration timestamp |
| supersedes_memory_id | TEXT | Optional previous memory reference |

All timestamps must use the canonical UTC representation defined in Section 9.

The memory identifier must remain stable throughout the record's lifecycle.

### 6.2 Memory Types

The initial supported memory types are:

- SHORT_TERM
- LONG_TERM
- EPISODIC
- SEMANTIC
- PREFERENCE
- PROCEDURAL
- REFLECTIVE

The system must validate memory types against an explicitly maintained list.

New memory types must be introduced through controlled schema or configuration updates.

### 6.3 Verification States

The system must support:

- UNVERIFIED
- PARTIALLY_VERIFIED
- VERIFIED
- CONFLICTED
- DISPUTED
- SUPERSEDED

Verification status must never be inferred solely from repeated exposure to the same information.

A transition to VERIFIED requires sufficient evidence and an authorized verification decision.

Automatic promotion to VERIFIED is prohibited.

### 6.4 Validity States

The initial validity states are:

- ACTIVE
- EXPIRED
- ARCHIVED
- PENDING_REVIEW
- DELETED

DELETED may be used as an internal processing state.

After approved deletion is completed, the deleted memory body and associated personal information must be physically removed from the active memory store.

A completed deletion must not require retaining an ordinary memory row containing deleted content.

### 6.5 Confidence and Relevance

Confidence and relevance must be stored as separate assessments.

Both values should use a normalized range from 0.0 to 1.0.

Confidence represents the system's assessment of the reliability of a memory.

Relevance represents its usefulness for a particular task or context.

Neither value independently establishes factual certainty.

### 6.6 Validity and Verification Independence

Validity status and verification status represent two independent dimensions.

Validity status determines whether a memory is eligible for use according to lifecycle, expiration, and governance conditions.

Verification status represents available evidence, reliability assessment, and unresolved uncertainty.

The two dimensions must not be treated as interchangeable.

Examples:

- ACTIVE + VERIFIED: Potentially eligible for ordinary retrieval, subject to authorization, access scope, and expiration.
- ACTIVE + CONFLICTED: Retained but excluded from ordinary factual reuse and authoritative identity adaptation.
- ACTIVE + DISPUTED: Retained for authorized review but not treated as established fact.
- EXPIRED + VERIFIED: Previously verified information that is no longer eligible for ordinary retrieval.
- ACTIVE + SUPERSEDED: A record that has been replaced and must not be treated as the current authoritative version.

A verification status change must not automatically change validity status.

A validity status change must not automatically establish or invalidate factual verification.

### 6.7 Validity Lifecycle Rules

The following lifecycle rules apply:

- ACTIVE → ARCHIVED: Allowed through an authorized archival operation.
- ACTIVE → EXPIRED: Applied when the expiration boundary is reached.
- EXPIRED → ACTIVE: Allowed only after authorized revalidation.
- ARCHIVED → ACTIVE: Allowed only through an authorized restoration operation.
- Any non-DELETED validity state → DELETED: Allowed only through the approved deletion procedure.
- PENDING_REVIEW → ACTIVE: Allowed after required review and applicable authorization.
- PENDING_REVIEW → ARCHIVED or DELETED: Allowed only through the corresponding authorized governance procedure.

DELETED is terminal for ordinary application operations.

Deleted memory content must not be restored through ordinary retrieval or backup restoration.

Verification transitions must be handled separately according to Section 15.

Every authorized lifecycle transition must produce an audit event containing the affected status dimension, reason, actor, authorization reference, timestamp, and outcome.

### 6.8 Expiration Policy

All expiration comparisons must use UTC.

A memory is expired when:

`expires_at <= current_utc_time`

This rule must be applied during retrieval, regardless of whether a background maintenance process has updated the stored validity status.

An expired memory must not be returned through ordinary retrieval.

A maintenance operation may update its stored validity status to EXPIRED and record the corresponding event.

Expiration does not constitute deletion.

Reactivation requires authorized revalidation. The operation must evaluate information freshness, source provenance, and the expiration reason before returning the memory to ACTIVE.

If trustworthy current time cannot be established, expiration-dependent retrieval must fail safely.

## 7. Source Provenance Model

The memory_sources table should preserve information about the origin of each memory.

Recommended fields:

| Field | Type | Purpose |
|---|---|---|
| source_id | TEXT | Unique source identifier |
| source_type | TEXT | Source classification |
| source_reference | TEXT | Optional reference to original evidence |
| source_timestamp | TEXT | Original source timestamp |
| recorded_at | TEXT | Time the source was registered |
| reliability_assessment | REAL | Source reliability assessment |
| verification_notes | TEXT | Non-sensitive verification notes |

Supported source classifications:

- DIRECT_USER_STATEMENT
- SYSTEM_OBSERVATION
- VERIFIED_EXTERNAL_SOURCE
- TOOL_OUTPUT
- AGENT_INTERPRETATION
- INFERENCE_OR_HYPOTHESIS

A memory may have multiple supporting sources.

Source records must preserve their original provenance when memory content is corrected or superseded.

Sensitive source material should not be copied unnecessarily into the database.

External references should be retained only when they are useful, accessible, and permitted.

### 7.1 Shared Source Handling

A source may be associated with multiple memory records.

Deletion of one memory must not automatically delete a shared source that remains necessary for other valid memories.

The deletion process must:

- Identify all memory-source associations.
- Remove associations within the approved deletion scope.
- Determine whether the source remains referenced.
- Preserve source records required by other memories.
- Remove source material only when authorized and no remaining permitted dependency requires it.

The exact treatment of independently sensitive shared source material requires a separate deletion policy decision.

## 8. Memory Relationships

The memory_relations table should represent connections between memory records.

Initial relationship types:

- RELATED_TO
- DUPLICATE_OF
- CONFLICTS_WITH
- SUPERSEDES
- SUPPORTS
- DERIVED_FROM

Recommended fields:

- relation_id
- source_memory_id
- target_memory_id
- relation_type
- created_at
- explanation

The system must prevent invalid self-references and verify that both referenced memory records exist.

Conflicting memories must remain identifiable until an authorized resolution process is completed.

A relationship must not automatically change either memory's verification status.

### 8.1 Relationship Deletion

When a memory is deleted:

- Relationships exclusively associated with the deleted memory must be removed within the approved deletion scope.
- Relationships involving another surviving memory must be evaluated.
- A surviving memory must not be deleted solely because a related memory was deleted.
- Any required relationship changes must be included in the deletion audit.

## 9. Memory Event and Audit Model

The memory_events table should record important operations.

Recommended fields:

- event_id
- memory_id
- event_type
- actor_id
- authorization_reference
- event_timestamp
- previous_validity_status
- new_validity_status
- previous_verification_status
- new_verification_status
- reason
- correlation_id
- outcome
- metadata

Initial event types:

- MEMORY_CREATED
- MEMORY_ACCESSED
- MEMORY_VERIFIED
- MEMORY_UPDATED
- MEMORY_CONFLICT_DETECTED
- MEMORY_SUPERSEDED
- MEMORY_ARCHIVED
- MEMORY_DELETION_REQUESTED
- MEMORY_DELETION_APPROVED
- MEMORY_DELETED
- MEMORY_RESTORED
- MEMORY_REVALIDATED
- MEMORY_BACKUP_CREATED
- MEMORY_RECOVERY_COMPLETED
- MEMORY_RECOVERY_FAILED

Audit records must not unnecessarily retain deleted memory content or sensitive personal information.

Ordinary agents must not modify or delete protected audit records.

Audit records must be protected by appropriate filesystem permissions and access controls.

An audit table alone does not provide tamper-proof logging. Stronger integrity protection may be introduced as the security architecture develops.

### 9.1 Status Change Audit Requirements

Status change events must explicitly identify the status dimension being modified.

The event record must distinguish:

- Previous validity status.
- New validity status.
- Previous verification status.
- New verification status.

A status change must never be recorded without identifying which status dimension was affected.

The audit record must also include:

- Actor identity.
- Authorization reference.
- Event timestamp in UTC.
- Reason for the transition.
- Operation outcome.
- Correlation identifier.

When both status dimensions change in one authorized operation, both changes must be explicitly recorded.

An unchanged status dimension must preserve its existing value.

Status changes and their corresponding audit events must be committed within the same database transaction.

If either operation fails, the entire transaction must be rolled back.

### 9.2 Legacy Audit Event Compatibility

Existing events using generic `previous_status` and `new_status` fields must not be assigned to a status dimension without reliable evidence.

Migration must:

- Preserve original event identifiers.
- Preserve original timestamps and event types.
- Preserve original actor and authorization references.
- Classify legacy status dimensions only when reliably identifiable.
- Retain ambiguous legacy status values in a documented compatibility representation.
- Avoid fabricating missing status information.

The exact legacy-event migration mechanism must be approved before implementation.

## 10. Memory Review Queue

The memory_reviews table should manage information requiring additional evaluation.

Recommended fields:

- review_id
- memory_id
- review_type
- review_reason
- requested_by
- assigned_reviewer
- review_status
- created_at
- completed_at
- resolution_reference

Review types may include:

- SOURCE_VERIFICATION
- CONFLICT_RESOLUTION
- USER_CLARIFICATION
- EXPIRATION_REVIEW
- SENSITIVITY_REVIEW
- IDENTITY_INFLUENCE_REVIEW

Review status:

- PENDING
- IN_PROGRESS
- APPROVED
- REJECTED
- DEFERRED

A review queue entry is not itself an authorization.

### 10.1 Review Access

PENDING_REVIEW memories are excluded from ordinary conversation and ordinary retrieval.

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

## 11. Initial SQLite Schema

The following SQL represents the proposed logical schema for the next implementation stage.

It is a design specification, not an instruction to recreate or overwrite an existing database.

Existing database contents must be inspected before any migration.

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS memory_sources (
    source_id TEXT PRIMARY KEY,
    source_type TEXT NOT NULL,
    source_reference TEXT,
    source_timestamp TEXT,
    recorded_at TEXT NOT NULL,
    reliability_assessment REAL,
    verification_notes TEXT,

    CHECK (
        reliability_assessment IS NULL
        OR reliability_assessment BETWEEN 0.0 AND 1.0
    )
);

CREATE TABLE IF NOT EXISTS memories (
    memory_id TEXT PRIMARY KEY,
    memory_type TEXT NOT NULL,
    content TEXT NOT NULL,

    verification_status TEXT NOT NULL
        DEFAULT 'UNVERIFIED',

    validity_status TEXT NOT NULL
        DEFAULT 'ACTIVE',

    confidence REAL,
    relevance REAL,

    identity_influence_level INTEGER
        NOT NULL DEFAULT 0,

    access_scope TEXT NOT NULL
        DEFAULT 'PRIVATE',

    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    last_verified_at TEXT,
    expires_at TEXT,

    supersedes_memory_id TEXT,

    FOREIGN KEY (supersedes_memory_id)
        REFERENCES memories(memory_id),

    CHECK (
        memory_type IN (
            'SHORT_TERM',
            'LONG_TERM',
            'EPISODIC',
            'SEMANTIC',
            'PREFERENCE',
            'PROCEDURAL',
            'REFLECTIVE'
        )
    ),

    CHECK (
        verification_status IN (
            'UNVERIFIED',
            'PARTIALLY_VERIFIED',
            'VERIFIED',
            'CONFLICTED',
            'DISPUTED',
            'SUPERSEDED'
        )
    ),

    CHECK (
        validity_status IN (
            'ACTIVE',
            'EXPIRED',
            'ARCHIVED',
            'PENDING_REVIEW',
            'DELETED'
        )
    ),

    CHECK (
        access_scope IN (
            'PRIVATE',
            'SHARED',
            'ASTRA_INTERNAL'
        )
    ),

    CHECK (
        confidence IS NULL
        OR confidence BETWEEN 0.0 AND 1.0
    ),

    CHECK (
        relevance IS NULL
        OR relevance BETWEEN 0.0 AND 1.0
    ),

    CHECK (
        identity_influence_level BETWEEN 0 AND 3
    )
);

CREATE TABLE IF NOT EXISTS memory_source_links (
    memory_id TEXT NOT NULL,
    source_id TEXT NOT NULL,

    PRIMARY KEY (memory_id, source_id),

    FOREIGN KEY (memory_id)
        REFERENCES memories(memory_id),

    FOREIGN KEY (source_id)
        REFERENCES memory_sources(source_id)
);

CREATE TABLE IF NOT EXISTS memory_relations (
    relation_id TEXT PRIMARY KEY,
    source_memory_id TEXT NOT NULL,
    target_memory_id TEXT NOT NULL,
    relation_type TEXT NOT NULL,
    created_at TEXT NOT NULL,
    explanation TEXT,

    FOREIGN KEY (source_memory_id)
        REFERENCES memories(memory_id),

    FOREIGN KEY (target_memory_id)
        REFERENCES memories(memory_id),

    CHECK (source_memory_id <> target_memory_id),

    CHECK (
        relation_type IN (
            'RELATED_TO',
            'DUPLICATE_OF',
            'CONFLICTS_WITH',
            'SUPERSEDES',
            'SUPPORTS',
            'DERIVED_FROM'
        )
    )
);

CREATE TABLE IF NOT EXISTS memory_events (
    event_id TEXT PRIMARY KEY,
    memory_id TEXT,
    event_type TEXT NOT NULL,
    actor_id TEXT NOT NULL,
    authorization_reference TEXT,
    event_timestamp TEXT NOT NULL,

    previous_validity_status TEXT,
    new_validity_status TEXT,

    previous_verification_status TEXT,
    new_verification_status TEXT,

    reason TEXT,
    correlation_id TEXT,
    outcome TEXT NOT NULL,
    metadata TEXT,

    FOREIGN KEY (memory_id)
        REFERENCES memories(memory_id)
        ON DELETE SET NULL
);

CREATE TABLE IF NOT EXISTS memory_reviews (
    review_id TEXT PRIMARY KEY,
    memory_id TEXT NOT NULL,
    review_type TEXT NOT NULL,
    review_reason TEXT,
    requested_by TEXT NOT NULL,
    assigned_reviewer TEXT,
    review_status TEXT NOT NULL DEFAULT 'PENDING',
    created_at TEXT NOT NULL,
    completed_at TEXT,
    resolution_reference TEXT,

    FOREIGN KEY (memory_id)
        REFERENCES memories(memory_id)
);

CREATE TABLE IF NOT EXISTS memory_deletion_records (
    deletion_id TEXT PRIMARY KEY,
    deletion_scope TEXT NOT NULL,

    target_reference TEXT NOT NULL,
    reference_algorithm TEXT NOT NULL,
    reference_key_version TEXT NOT NULL,

    requested_by TEXT NOT NULL,
    authorization_reference TEXT,

    requested_at TEXT NOT NULL,
    completed_at TEXT,

    deletion_status TEXT NOT NULL,
    backup_cleanup_status TEXT NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_memories_type
ON memories(memory_type);

CREATE INDEX IF NOT EXISTS idx_memories_verification
ON memories(verification_status);

CREATE INDEX IF NOT EXISTS idx_memories_validity
ON memories(validity_status);

CREATE INDEX IF NOT EXISTS idx_memories_access_scope
ON memories(access_scope);

CREATE INDEX IF NOT EXISTS idx_memories_updated
ON memories(updated_at);

CREATE INDEX IF NOT EXISTS idx_memory_sources_type
ON memory_sources(source_type);

CREATE INDEX IF NOT EXISTS idx_memory_relations_source
ON memory_relations(source_memory_id);

CREATE INDEX IF NOT EXISTS idx_memory_relations_target
ON memory_relations(target_memory_id);

CREATE INDEX IF NOT EXISTS idx_memory_events_timestamp
ON memory_events(event_timestamp);

CREATE INDEX IF NOT EXISTS idx_memory_events_correlation
ON memory_events(correlation_id);

CREATE INDEX IF NOT EXISTS idx_memory_reviews_status
ON memory_reviews(review_status);
```

### 11.1 Schema Limitations and Implementation Requirements

The proposed SQL does not implement authorization by itself.

SQLite CHECK constraints validate permitted values but do not replace Security Controller authorization.

The HMAC reference fields identify the algorithm and key version used for reconciliation. They must not contain secret key material.

The exact HMAC parameters, key storage, key rotation, and retention requirements remain subject to a separate approved specification.

The schema must be reviewed against the existing database before migration.

The SQL above must not be applied directly to an existing database using destructive table recreation.

## 12. Memory Storage Workflow

The initial memory creation process should follow these steps:

1. Receive a memory candidate.
2. Identify its source.
3. Classify its memory type.
4. Evaluate privacy and sensitivity.
5. Check for existing duplicates.
6. Identify possible conflicts.
7. Determine its initial verification status.
8. Determine its validity and access scope.
9. Request required authorization from the Security Controller.
10. Validate the authorization context.
11. Store the memory and source relationship in a database transaction.
12. Record the creation event.
13. Verify successful persistence.

Memory creation must fail safely if required validation or authorization is unavailable.

A failed transaction must not leave partially created memory records.

The Memory System must not grant itself permission to create or modify records.

## 13. Memory Retrieval Workflow

Memory retrieval should follow this sequence:

1. Receive the current task context.
2. Identify the requesting actor or agent.
3. Request the required authorization from the Security Controller.
4. Validate the authorization decision and context.
5. Determine permitted memory categories and access scopes.
6. Search eligible records.
7. Exclude deleted and inaccessible records.
8. Evaluate validity and expiration.
9. Apply verification-state restrictions.
10. Rank eligible memories by relevance and reliability.
11. Return memory content with provenance and uncertainty information.
12. Record access events where required.

The default retrieval policy should prioritize:

- Relevant and valid memories.
- Appropriate source reliability.
- Verification status.
- Contextual relevance.
- Recency when the information is time-sensitive.
- Compatibility with the authorized access scope.

Memory retrieval must not silently convert assumptions into facts.

### 13.1 Default Retrieval Eligibility

Ordinary single-record retrieval and ordinary list retrieval must apply identical eligibility rules.

A memory is eligible for ordinary retrieval only when:

1. Its validity status is ACTIVE.
2. Its expiration timestamp is absent or later than the current UTC time.
3. The Security Controller has approved MEMORY_READ for the requesting context.
4. Its access scope is compatible with the requesting context.
5. Its verification status is suitable for the intended use.

The following validity states must be excluded from ordinary retrieval:

- ARCHIVED
- EXPIRED
- PENDING_REVIEW
- DELETED

SUPERSEDED verification records are excluded from current authoritative retrieval.

CONFLICTED and DISPUTED memories must not be automatically treated as established facts or authoritative identity inputs.

They may be returned through a separately authorized review or uncertainty-analysis operation, with their verification status clearly identified.

Authorized historical retrieval may expose ARCHIVED or EXPIRED records for review purposes.

Historical retrieval must not expose deleted memory content.

A memory identifier alone must never grant access to a record.

### 13.2 Access Scope Enforcement

The initial access scopes are:

- PRIVATE
- SHARED
- ASTRA_INTERNAL

PRIVATE represents owner-associated memory.

SHARED represents memory explicitly authorized for designated recipients or modules.

ASTRA_INTERNAL represents memory reserved for authorized Astra internal operations.

SHARED does not mean public access.

Access scope defines the permitted audience or context. It does not independently grant an operation permission.

All access must be approved by the Security Controller.

Unknown or unsupported scope values must be rejected.

### 13.3 Deleted Memory Retrieval Restrictions

DELETED memory content must not be returned through:

- Ordinary retrieval.
- Historical retrieval.
- Identity integration.
- Ordinary logs.
- Recovery workflows.

Deletion records may retain only the minimum information necessary for accountability and backup reconciliation.

The deletion process must ensure that deleted personal information is not reintroduced through backup restoration.

## 14. Memory Search Strategy

The initial search implementation should use SQLite queries and indexes.

FTS5 may be introduced for full-text keyword retrieval.

Search results should support:

- Keyword relevance.
- Memory type filtering.
- Verification filtering.
- Validity filtering.
- Time-based filtering.
- Access scope filtering.
- Authorization filtering.

Search ranking must not rely exclusively on confidence scores or recency.

A later implementation may combine keyword retrieval with vector-based semantic retrieval.

Vector similarity must not be treated as evidence of factual accuracy.

Authorization and eligibility checks must be applied before returning search results.

## 15. Memory Verification Workflow

Verification must be a controlled operation.

The system should evaluate:

1. Source classification.
2. Source reliability.
3. Original context.
4. Supporting evidence.
5. Conflicting information.
6. Information freshness.
7. Relevance to the intended use.

Verification status transitions must be recorded and authorized.

### 15.1 Verification Progression

Evidence-supported verification may progress through:

UNVERIFIED → PARTIALLY_VERIFIED → VERIFIED

A transition to VERIFIED requires sufficient evidence and an authorized verification decision.

Automatic promotion to VERIFIED is prohibited.

### 15.2 Conflict Handling

When contradictory evidence is identified, the affected memory may transition to CONFLICTED through an authorized process.

CONFLICTED memories must not be treated as established facts or authoritative identity inputs.

Conflict resolution requires additional evidence and an authorized review decision.

### 15.3 Dispute Handling

A legitimate dispute may cause a memory to enter DISPUTED.

A dispute must not be automatically dismissed because of elapsed time.

Resolution requires additional evidence and an authorized review decision.

### 15.4 Superseded Memories

When a newer valid memory replaces an older memory, the older memory may be marked SUPERSEDED through an authorized transition.

SUPERSEDED records must be linked to their valid replacement records whenever applicable.

SUPERSEDED does not independently authorize deletion of the original record.

### 15.5 Revalidation

Revalidation of an EXPIRED memory must evaluate the current reliability of its sources and the continued validity of its content.

A previously VERIFIED record must not automatically return to VERIFIED status solely because it was verified before expiration.

All verification transitions must preserve supporting evidence, reasons, actor identity, authorization reference, and appropriate audit history.

### 15.6 Transition Graph Approval

The complete verification transition graph remains an implementation prerequisite.

In particular, permitted transitions out of CONFLICTED and DISPUTED require an additional approved specification.

No implementation may invent unsupported transition paths.

## 16. Memory Correction

When an incorrect memory is identified:

1. Identify the affected record.
2. Preserve relevant provenance.
3. Evaluate the correction evidence.
4. Request the required authorization.
5. Mark the original record with an appropriate status where applicable.
6. Create or update the corrected record through an authorized procedure.
7. Establish the relationship between the original and corrected records.
8. Review dependent memories.
9. Record the operation.
10. Verify the final result.

Important corrections must not silently erase historical evidence.

A corrected memory must not automatically become VERIFIED without appropriate supporting evidence.

The Memory System must not independently authorize correction operations.

## 17. Memory Deletion

Deletion must follow the approved Stage 0 Policy Contract and applicable security governance.

Deletion is a governed operation, not an ordinary validity-status update.

### 17.1 Request and Execution Separation

Deletion must use a two-stage authorization structure:

1. A user or authorized actor submits a deletion request.
2. The Security Controller validates the actor, target, and requested scope.
3. The Security Controller grants or denies final execution authorization.
4. The Memory System executes only the approved deletion scope.
5. The result is verified and recorded.

Deletion request authority does not automatically grant deletion execution authority.

The Memory System must fail closed when execution authorization cannot be verified.

### 17.2 Deletion Workflow

The deletion workflow should:

1. Receive a deletion request.
2. Verify the requesting authority.
3. Identify the target memory.
4. Identify dependent and derived records.
5. Evaluate shared source and relationship dependencies.
6. Determine the deletion scope.
7. Obtain final Security Controller authorization.
8. Prevent unauthorized retrieval while an approved deletion is being processed.
9. Remove affected memory content and applicable personal information.
10. Process related source links, relationships, search indexes, and derived copies.
11. Generate the required HMAC-based deletion reconciliation reference.
12. Record the deletion outcome without retaining deleted content.
13. Verify that deleted information is no longer accessible through normal operations.

### 17.3 Physical Deletion

After approved deletion is completed:

- Remove the deleted memory content and applicable personal information from the active database.
- Remove associated source-link records within the approved deletion scope.
- Preserve shared sources required by other valid memories.
- Remove affected search-index entries and derived copies.
- Do not retain deleted content in audit metadata, deletion records, ordinary logs, or recovery manifests.
- Retain only minimum deletion-processing information required for accountability and backup reconciliation.
- Restrict access to deletion records.
- Apply an approved retention and disposal policy.

A completed deletion must not require retaining an ordinary memory row containing the deleted content.

DELETED may be used as an internal processing state.

### 17.4 Related Data and Shared Dependencies

Deletion must evaluate:

- memory_sources
- memory_source_links
- memory_relations
- memory_reviews
- memory_events
- Search indexes
- Derived copies
- Backup copies

Data exclusively associated with the deleted memory must be removed when required by the approved deletion scope.

Shared source records must not be removed if other valid memories still depend on them.

Deletion affecting another memory requires impact assessment and additional authorization.

The exact handling of shared sensitive source material remains subject to a separate approved specification.

### 17.5 Minimal Deletion Records

Deletion records must not retain the deleted memory body or unnecessary personal information.

Only the minimum information required for deletion verification, auditing, and backup reconciliation may be retained.

The deletion record is the authoritative record of completed deletion.

## 18. HMAC-Based Deletion Reconciliation

Astra will use HMAC-based non-identifying reference values to reconcile deletion decisions during backup restoration.

Requirements:

- Original memory identifiers must not be retained directly in ordinary deletion records.
- HMAC references must be generated using a protected secret key.
- References must be used only for authorized deletion reconciliation.
- Access to references and secret keys must be restricted.
- Key rotation and key retirement must be supported by an approved procedure.
- Retention duration must be explicitly defined.
- References must not be treated as completely anonymous information.
- HMAC reconciliation must not expose deleted memory content.

The HMAC mechanism must prevent previously deleted memories from being reintroduced through backup restoration.

The exact algorithm parameters, key storage mechanism, rotation strategy, and retention period remain open technical decisions.

Secret key material must never be stored in ordinary memory tables or deletion records.

## 19. Backup and Recovery

The initial system should support:

- Scheduled database backups.
- Manual backups before major changes.
- Database integrity checks.
- Controlled restoration.
- Deletion consistency after restoration.

SQLite's backup API or another transactionally safe backup method should be preferred over copying an active database file without coordination.

### 19.1 Backup Requirements

- Backup creation requires Security Controller authorization.
- Backup files must be encrypted.
- Backup access must be restricted.
- Each backup must record its schema version.
- Each backup must record its UTC creation timestamp.
- Backup integrity must be verifiable.
- Backup retention and disposal must follow an approved policy.

### 19.2 Recovery Workflow

The recovery workflow should:

1. Detect the failure.
2. Restrict affected memory operations.
3. Identify the last trusted backup.
4. Verify backup integrity.
5. Obtain required Security Controller restoration authorization.
6. Restore into an isolated recovery environment.
7. Validate schema compatibility.
8. Apply authorized corrections and deletion decisions made after the backup.
9. Reconcile HMAC deletion references.
10. Revalidate recovered records.
11. Treat unverified recovered records as UNVERIFIED.
12. Verify database integrity and application behavior.
13. Apply the restored database to operations only after required checks pass.
14. Record the recovery result.

A backup must never automatically reverse an authorized deletion.

If recovery fails, the existing operational database must remain preserved.

The backup encryption format, key management, manifest structure, and deletion reconciliation procedure require a separate implementation specification.

## 20. Security and Access Control

The Memory System must follow least-privilege access principles.

Initial permission categories:

- MEMORY_READ
- MEMORY_CREATE
- MEMORY_UPDATE
- MEMORY_VERIFY
- MEMORY_ARCHIVE
- MEMORY_DELETE
- MEMORY_BACKUP
- MEMORY_RESTORE
- MEMORY_AUDIT_READ

### 20.1 Final Authorization Authority

The Security Controller is the sole final authorization authority for Memory System operations.

The Memory System must enforce authorization decisions issued by the Security Controller.

The Memory Governance Controller may coordinate and enforce approved decisions but must not independently grant permissions.

Access scope does not independently grant operation permissions.

### 20.2 Authorization Context

An authorization context must provide sufficient information to validate:

- Actor identity.
- Requested operation.
- Required permission.
- Operation purpose.
- Authorization reference.
- Authorization decision.
- Issue and expiration information.
- Correlation identifier.

The exact Security Controller interface and token format remain subject to a separate approved technical specification.

### 20.3 Fail-Closed Requirements

If authorization is missing, invalid, expired, ambiguous, or unverifiable, the operation must be denied.

No production operation may rely on an implicit authorization fallback.

The Core and Memory Agent must not grant themselves additional permissions.

### 20.4 Additional Security Requirements

- Validate all database inputs.
- Use parameterized SQL queries.
- Protect database files through operating system permissions.
- Protect credentials and configuration secrets.
- Restrict access to backups.
- Avoid exposing sensitive memory content in ordinary logs.
- Use transactions for important multi-table operations.
- Restrict audit access.
- Validate authorization for every protected operation.

SQLite does not provide application-level authorization by itself.

The application must enforce permissions independently while using the Security Controller as the final authorization authority.

Database encryption must be evaluated before storing sensitive persistent information. Standard SQLite should not be assumed to encrypt its database files automatically.

## 21. Identity Integration Restrictions

The Memory System may provide information to the Identity Adaptation Layer.

However:

- Memory records cannot directly modify core identity.
- User preferences must remain distinct from Astra's own values.
- Unverified memories must not independently justify persistent identity changes.
- Conflicted and disputed records must not independently support identity adaptation.
- Superseded memories must not be treated as current authoritative evidence.
- Significant identity changes must follow Identity Change Governance.
- Required Human Operator approval and independent Security Controller authorization must remain separate.

The Identity Adaptation Layer must receive memory provenance, verification status, relevance, and influence level together with any proposed evidence.

The Security Controller authorizes protected operations. Human approval governs important identity decisions. Neither requirement replaces the other.

## 22. Data Integrity and Migration

The database implementation must support controlled schema evolution.

Requirements:

- Maintain an explicit schema version.
- Use explicit versioned migration scripts.
- Back up the database before important migrations.
- Validate migrated records.
- Preserve valid identifiers and relationships.
- Record migration outcomes.
- Provide a recovery path for failed migrations.
- Reject unsupported future schema versions.
- Never silently recreate or overwrite an existing database.

The system must use database transactions for operations involving multiple related records.

Foreign key enforcement must be enabled and tested for every database connection.

Database integrity should be periodically checked using SQLite integrity checking facilities.

### 22.1 Migration Safety

Migrations must:

- Preserve existing memory content.
- Preserve memory identifiers.
- Preserve valid source associations.
- Preserve valid memory relationships.
- Preserve historical audit information.
- Handle legacy access scope values explicitly.
- Handle legacy audit status fields without inventing status dimensions.
- Preserve deletion consistency.
- Roll back failed migrations.

Existing `RESTRICTED` access scope values must not be automatically converted to `PRIVATE`.

Legacy values must be inspected and mapped only when their original meaning is sufficiently established.

Ambiguous values must be isolated for review.

Existing `previous_status` and `new_status` audit fields must not be assigned to validity or verification dimensions without reliable evidence.

### 22.2 Migration Gate

Before any migration:

1. Inspect the current database schema.
2. Inspect existing data and status values.
3. Identify foreign key dependencies.
4. Create and verify a backup.
5. Review the migration plan.
6. Obtain explicit approval for the migration.
7. Execute the migration transactionally.
8. Verify data integrity and application behavior.
9. Preserve rollback capability.

A schema document update does not authorize a database migration.

## 23. Testing Requirements

The implementation must include automated tests for the following areas.

### 23.1 Storage Tests

- Create a memory record.
- Retrieve a memory record.
- Validate required fields.
- Reject invalid memory types.
- Reject invalid verification states.
- Reject invalid validity states.
- Reject invalid access scope values.
- Reject invalid confidence values.
- Verify transaction rollback after failure.

### 23.2 Provenance Tests

- Associate multiple sources with one memory.
- Retrieve source information.
- Preserve source timestamps.
- Verify that missing provenance is handled safely.
- Preserve shared sources when another memory still references them.

### 23.3 Retrieval Tests

- Retrieve relevant memories.
- Exclude deleted records.
- Exclude expired records.
- Apply verification filters.
- Enforce access scope restrictions.
- Enforce Security Controller authorization.
- Preserve uncertainty labels.
- Reject unknown access scope values.
- Verify that a memory identifier alone does not grant access.

### 23.4 Verification Tests

- Validate supported status transitions.
- Detect conflicting records.
- Prevent repeated identical sources from being treated as independent evidence.
- Preserve verification history.
- Reject unauthorized transitions.
- Prevent automatic promotion to VERIFIED.
- Verify controlled dispute resolution.
- Verify SUPERSEDED handling.

### 23.5 Correction and Deletion Tests

- Correct inaccurate information.
- Preserve relevant historical relationships.
- Process authorized deletion requests.
- Reject unauthorized deletion execution.
- Verify separate request and execution authorization.
- Prevent deleted information from being returned.
- Verify related-data deletion scope.
- Preserve shared sources when required.
- Verify deletion audit records contain no deleted memory body.
- Verify HMAC deletion reconciliation.

### 23.6 Recovery Tests

- Create and restore an encrypted backup.
- Detect corrupted database files.
- Reapply deletion decisions after restoration.
- Revalidate restored records.
- Prevent unverified recovered records from becoming verified automatically.
- Preserve the existing operational database after recovery failure.

### 23.7 Security Tests

- Test unauthorized database access.
- Test SQL injection resistance.
- Test permission boundaries.
- Test restricted audit access.
- Test failure when authorization services are unavailable.
- Test invalid and expired authorization contexts.
- Test that access scope does not independently grant permissions.

### 23.8 Lifecycle, Expiration, and Audit Tests

- Verify that ordinary single-record and list retrieval apply identical eligibility rules.
- Verify that ARCHIVED, EXPIRED, PENDING_REVIEW, and DELETED records are excluded from ordinary retrieval.
- Verify that `expires_at <= current_utc_time` excludes a memory immediately.
- Verify consistent UTC timestamp parsing and comparison.
- Verify authorized revalidation before EXPIRED memories return to ACTIVE.
- Verify authorized restoration before ARCHIVED memories return to ACTIVE.
- Verify that CONFLICTED, DISPUTED, and SUPERSEDED records are not treated as established facts in ordinary retrieval or identity adaptation.
- Verify that status audit events identify the affected status dimension.
- Verify that audit events preserve actor, authorization reference, reason, timestamp, outcome, and correlation identifier.
- Verify that status changes and audit events succeed or fail within one transaction.
- Verify that legacy audit events are preserved without fabricated status dimensions.

### 23.9 Migration Tests

- Verify migration from the existing schema version.
- Preserve existing memory identifiers and content.
- Verify explicit handling of legacy access scope values.
- Verify ambiguous legacy values are not silently converted.
- Preserve legacy audit event information.
- Reject unsupported future schema versions.
- Verify rollback after migration failure.
- Verify foreign key integrity after migration.

## 24. Development Phases

The Memory System should be implemented progressively.

### Phase 1: Database Foundation

- Inspect existing SQLite schema and data.
- Define the migration baseline.
- Implement versioned migration support.
- Implement connection management.
- Enable foreign key enforcement.
- Implement basic storage and retrieval.
- Add initial automated tests.

### Phase 2: Structured Memory Management

- Implement memory classification.
- Implement source provenance.
- Implement verification states.
- Implement validity management.
- Implement access scope validation.
- Implement memory relationships.

### Phase 3: Retrieval and Validation

- Implement indexed retrieval.
- Introduce FTS5 when appropriate.
- Implement verification filters.
- Implement expiration checks.
- Implement access restrictions.
- Implement conflict detection.
- Implement authorized review workflows.

### Phase 4: Governance and Security

- Integrate Security Controller authorization.
- Implement authorization context validation.
- Implement controlled correction.
- Implement authorized deletion.
- Implement audit records.
- Implement access restrictions.
- Verify fail-closed behavior.

### Phase 5: Recovery and Reliability

- Implement encrypted backups.
- Implement integrity verification.
- Implement controlled restoration.
- Implement HMAC deletion reconciliation.
- Implement deletion consistency.
- Complete recovery testing.

### Phase 6: Advanced Retrieval and Integration

- Integrate Memory with Core.
- Introduce context-aware retrieval.
- Evaluate semantic search.
- Integrate the Identity Adaptation Layer.
- Measure retrieval quality and resource efficiency.

Each phase must pass its defined verification criteria before being considered complete.

No phase may bypass unresolved policy requirements relevant to its operations.

## 25. Operational Performance and Resource Management

The initial system should remain lightweight.

Requirements:

- Avoid unnecessary database connections.
- Use indexed queries.
- Limit retrieved memory volume.
- Avoid repeated full-database scans.
- Monitor database size and query performance.
- Use batch operations when appropriate.
- Avoid unnecessary external API calls.
- Keep vector search optional.

Performance improvements must be supported by measurements.

Memory quantity must not take priority over retrieval quality, privacy, and reliability.

## 26. Completion Criteria

The initial Memory System implementation may be considered functionally complete only when:

- SQLite storage operates reliably.
- Memory records preserve their provenance.
- Verification states are enforced.
- Retrieval respects validity, expiration, access scope, and authorization.
- Security Controller authorization is enforced.
- Conflicts can be identified and reviewed.
- Authorized corrections operate correctly.
- Authorized deletion is effective.
- HMAC deletion reconciliation is verified.
- Backup and restoration are verified.
- Deleted information does not reappear after restoration.
- Database migrations preserve existing data.
- Automated tests pass.
- Important operations are traceable.
- Security restrictions have been tested.
- Known limitations are documented.

Operational approval requires separate Human Operator review.

Documentation alone does not establish implementation or operational readiness.

## 27. Open Decisions — Additional Approval Required

The following implementation details remain unresolved and must not be silently assumed.

1. Exact Security Controller interface, authorization token format, and validation protocol.
2. Detailed permission mapping for each access scope and actor type.
3. HMAC algorithm parameters, secret storage, rotation, retirement, and retention period.
4. Complete verification transition graph, including permitted transitions out of CONFLICTED and DISPUTED.
5. Detailed review roles and permitted purposes for PENDING_REVIEW.
6. Whether deletion requests and execution approvals require separate actors in high-risk cases.
7. Exact deletion handling for shared sources, relationships, reviews, and derived copies.
8. Final SQLite audit event column names and migration strategy for legacy events.
9. Canonical timestamp precision and database representation.
10. Backup encryption format, key management, manifest structure, and deletion reconciliation procedure.
11. Deletion record retention and final disposal requirements.
12. Legacy access scope mapping and treatment of ambiguous values.

These decisions must be resolved before the corresponding implementation phase begins.

## 28. Implementation and Change Control

This specification must be implemented incrementally.

Before any implementation change:

- Identify affected existing files and database structures.
- Review compatibility with the approved Stage 0 Policy Contract.
- Identify data migration risks.
- Define tests and expected outcomes.
- Obtain approval for the proposed change.

Changes to existing databases require explicit approval separate from documentation approval.

No destructive database operation may occur without a verified backup, reviewed migration plan, and explicit approval.

Each implementation phase must include test results, verification evidence, and a review of its impact on the existing architecture.

## 29. Long-Term Vision

The Memory System should become a reliable foundation for Astra's continuity, learning, and controlled development.

Its long-term capabilities should include:

- Accurate long-term memory.
- Context-aware retrieval.
- Evidence-based knowledge management.
- Reliable procedural memory.
- Controlled self-evaluation.
- Secure memory governance.
- Efficient semantic retrieval.
- Consistent Identity integration.

Memory capabilities should grow together with verification, privacy, security, and human oversight.

The ultimate objective is not to store as much information as possible, but to preserve and retrieve information that is genuinely useful, reliable, authorized, and appropriate.

---

Project: Astra-AI  
Document: Memory Data Model and SQLite Implementation Specification  
Version: 1.1  
Status: Technical Design Specification — Review Draft  
Governing Policy: ASTRA — Memory System Stage 0 Policy Contract


## Approved Stage 0 Governance Clarifications — 2027-01-01

This addendum records approved design principles that govern this Review Draft. It does not establish implementation completion or authorize database changes.

### Canonical timestamps

All system timestamps use UTC ISO 8601 and are stored in SQLite as fixed-format TEXT with exactly six fractional-second digits and a trailing `Z` (for example, `2027-01-01T08:30:15.123456Z`). Timezone-naive inputs are rejected; explicit-offset inputs are normalized to UTC. Precision finer than microseconds must not be silently rounded or truncated. Source-origin time is distinct from Astra-recorded time. Timestamp ordering alone does not establish event order; use independent event identifiers or explicit ordering information where deterministic sequencing is required.

### Backup and recovery

Use authenticated encryption with envelope encryption. KEK, per-backup DEK, and HMAC reconciliation keys are separate by purpose. The manifest records backup identity, format/schema versions, UTC creation timestamp, encryption parameters, key identifier/version, and integrity information, and the manifest itself is authenticated. Recovery occurs in isolation, validates the backup and schema, reapplies HMAC deletion reconciliation, and preserves the existing operational database on failure. Validation and operational cutover are separate decisions. SQLite backups must capture a consistent database state, including relevant WAL/journal state where applicable.

### Deletion records

Deletion audit records and HMAC reconciliation records are logically separate. Do not retain deleted content, unnecessary personal information, or original memory identifiers in deletion records. Audit records follow separately approved audit/legal retention periods. HMAC references remain until all relevant backups and copies are verified as no longer recoverable. Key rotation/retirement must preserve verifiability of required references. Final disposal requires separate Security Controller approval, execution, verification, and audit.

### Migration

Inspect the actual SQLite database before finalizing physical schema mapping or migration SQL. Create explicit mappings; isolate ambiguous legacy values for review. Use explicit versioned migrations, verified pre-migration backups, separate-copy migration tests, data-integrity checks, and regression tests. Never silently recreate or overwrite an existing database. This addendum does not authorize a migration.

These approved principles supersede earlier open-decision wording in this document only to the extent of the policy/design principles stated here. Algorithm parameters, physical manifest format, key-store location, retention periods, and other unspecified implementation details remain open.
