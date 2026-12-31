# Astra Memory Data Model and SQLite Implementation Specification

Version: 1.0  
Status: Technical Design Specification  
Last Updated: 2026-12-31

## 1. Purpose

This document defines the technical data model and initial implementation architecture for Astra's Memory System.

It translates the existing Memory System Architecture and Memory-Identity Architecture into a practical SQLite-based design.

The objectives are to establish:

- Reliable persistent memory storage.
- Structured memory classification.
- Source provenance and verification tracking.
- Context-aware memory retrieval.
- Memory conflict detection and resolution.
- Controlled memory correction and deletion.
- Backup, restoration, and integrity verification.
- Separation between memory operations and identity governance.
- Auditable and permission-controlled memory management.

This document defines the intended architecture and implementation requirements. Features described here must not be considered implemented until working code and verification evidence exist.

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

The Memory System should initially contain the following logical components:

### 4.1 Memory Repository

Responsible for:

- Creating memory records.
- Retrieving memory records.
- Updating authorized metadata.
- Managing memory status.
- Applying retention policies.

### 4.2 Source Registry

Responsible for:

- Recording memory origins.
- Preserving source metadata.
- Connecting memories to their supporting evidence.
- Supporting provenance verification.

### 4.3 Memory Retrieval Engine

Responsible for:

- Searching relevant memories.
- Applying access restrictions.
- Filtering by verification and validity.
- Ranking results according to relevance.

### 4.4 Memory Validation Engine

Responsible for:

- Evaluating source reliability.
- Managing verification states.
- Detecting conflicting information.
- Identifying outdated records.
- Preparing review requests.

### 4.5 Memory Governance Controller

Responsible for:

- Enforcing memory operation permissions.
- Processing correction and deletion requests.
- Coordinating backup and recovery.
- Maintaining appropriate audit records.

### 4.6 Identity Integration Interface

Responsible for:

- Providing eligible memories to the Identity Adaptation Layer.
- Communicating verification status and provenance.
- Enforcing identity influence boundaries.
- Preventing direct memory-based modification of core identity.

The Identity Integration Interface must not independently authorize identity changes.

## 5. Database Structure

The initial SQLite database should use the following logical tables:

| Table | Purpose |
|---|---|
| memories | Main memory records |
| memory_sources | Source and provenance information |
| memory_relations | Relationships between memories |
| memory_events | Memory operation history |
| memory_reviews | Pending verification and review tasks |
| memory_deletion_records | Minimal deletion and backup consistency records |

Each table must have a clearly defined responsibility.

The database should use foreign key constraints and appropriate indexes.

SQLite foreign key enforcement must be explicitly enabled for each database connection.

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

All timestamps should use UTC ISO 8601 format.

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

A status transition must preserve an appropriate record of the reason and supporting evidence.

### 6.4 Validity States

The initial validity states should be:

- ACTIVE
- EXPIRED
- ARCHIVED
- PENDING_REVIEW
- DELETED

DELETED records must not remain accessible through normal memory retrieval.

Where deletion is authorized, the memory content and associated personal information must be removed according to the applicable deletion procedure.

### 6.5 Confidence and Relevance

Confidence and relevance must be stored as separate assessments.

Both values should use a normalized range from 0.0 to 1.0.

Confidence represents the system's assessment of the reliability of a memory.

Relevance represents its usefulness for a particular task or context.

Neither value independently establishes factual certainty.

### 6.6 Validity and Verification Independence

Validity status and verification status represent two independent dimensions of a memory record.

**Validity status** determines whether a memory is eligible for use according to its lifecycle, expiration, and governance conditions.

**Verification status** represents the available evidence, reliability assessment, and unresolved uncertainty associated with the memory.

The two dimensions must not be treated as interchangeable.

Examples:

- ACTIVE + VERIFIED: Eligible for ordinary retrieval, subject to access permissions and expiration.
- ACTIVE + CONFLICTED: Retained but excluded from ordinary factual reuse and identity adaptation.
- ACTIVE + DISPUTED: Retained for review but not treated as established fact.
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
- PENDING_REVIEW → ACTIVE: Allowed after the required review is completed and the applicable authorization is obtained.
- PENDING_REVIEW → ARCHIVED or DELETED: Allowed only through the corresponding authorized governance procedure.

DELETED must be treated as a terminal state for ordinary application operations.

Deleted memory content must not be restored through normal memory recovery or backup restoration.

Verification status transitions must be handled separately according to Section 15.

Every authorized lifecycle transition must produce an audit event containing the reason, actor, authorization reference, timestamp, and outcome.

### 6.8 Expiration Policy

All expiration comparisons must use UTC.

A memory is expired when:

`expires_at <= current_utc_time`

This rule must be applied during retrieval, regardless of whether a background maintenance process has updated the stored validity status.

An expired memory must not be returned through ordinary retrieval.

A maintenance operation may update its stored validity status to EXPIRED and record the corresponding event.

Expiration does not constitute deletion.

Reactivation requires an authorized revalidation operation. The operation must evaluate information freshness, source provenance, and the expiration reason before returning the memory to ACTIVE.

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

## 9. Memory Event and Audit Model

The memory_events table should record important operations.

Recommended fields:

- event_id
- memory_id
- event_type
- actor_id
- authorization_reference
- event_timestamp
- previous_status
- new_status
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
- MEMORY_DELETED
- MEMORY_RESTORED
- MEMORY_REVALIDATED

Audit records must not unnecessarily retain deleted memory content or sensitive personal information.

Ordinary agents must not modify or delete protected audit records.

Audit records must be protected by appropriate filesystem permissions and access controls.

An audit table alone does not provide tamper-proof logging. Stronger integrity protection may be introduced as the security architecture develops.

### 9.1 Status Change Audit Requirements

Status change events must explicitly identify the status dimension being modified.

The event record should distinguish:

- Previous validity status.
- New validity status.
- Previous verification status.
- New verification status.

A status change must never be recorded without identifying which status dimension was affected.

The audit record should also include:

- Actor identity.
- Authorization reference.
- Event timestamp in UTC.
- Reason for the transition.
- Operation outcome.

When both status dimensions change in one authorized operation, both changes must be explicitly recorded.

Status changes and their corresponding audit events must be committed within the same database transaction.

If the operation fails, the transaction must be rolled back.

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

Important identity changes and critical memory operations must follow their separate authorization procedures.

A review queue entry is not itself an authorization.

## 11. Initial SQLite Schema

The following SQL defines the initial logical database structure.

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
        DEFAULT 'RESTRICTED',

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
    previous_status TEXT,
    new_status TEXT,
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

CREATE INDEX IF NOT EXISTS idx_memory_reviews_status
ON memory_reviews(review_status);
```

This schema is an initial design baseline, not a complete production-ready implementation.

Additional validation, migration handling, access controls, and transaction management are required.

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
9. Check whether authorization is required.
10. Store the memory and source relationship in a database transaction.
11. Record the creation event.
12. Verify successful persistence.

Memory creation must fail safely if required validation or authorization is unavailable.

A failed transaction must not leave partially created memory records.

## 13. Memory Retrieval Workflow

Memory retrieval should follow this sequence:

1. Receive the current task context.
2. Identify the requesting agent and its permissions.
3. Determine relevant memory categories.
4. Search eligible records.
5. Exclude deleted and inaccessible records.
6. Evaluate validity and expiration.
7. Apply verification-state restrictions.
8. Rank eligible memories by relevance and reliability.
9. Return memory content with provenance and uncertainty information.
10. Record access events where required.

The default retrieval policy should prioritize:

- Relevant and valid memories.
- Appropriate source reliability.
- Verification status.
- Contextual relevance.
- Recency when the information is time-sensitive.

Unverified or disputed information may be returned only when the task requires examination of uncertain evidence.

Such information must be explicitly labeled.

Memory retrieval must not silently convert assumptions into facts.

### 13.1 Default Retrieval Eligibility

Ordinary single-record retrieval and ordinary list retrieval must apply the same eligibility rules.

A memory is eligible for ordinary retrieval only when:

1. Its validity status is ACTIVE.
2. Its expiration timestamp is absent or later than the current UTC time.
3. The requesting agent has the required access permissions.
4. Its verification status does not prohibit the intended use.

The following records must be excluded from ordinary retrieval:

- ARCHIVED
- EXPIRED
- PENDING_REVIEW
- DELETED
- SUPERSEDED verification records

Records with CONFLICTED or DISPUTED verification status must not be treated as established facts or independently used for identity adaptation.

They may be returned through an appropriate review or uncertainty-analysis operation, with their verification status clearly identified.

Authorized historical retrieval may expose ARCHIVED or EXPIRED records for review purposes.

Historical retrieval must not expose deleted memory content.

A memory identifier alone must never grant access to a record.

All retrieval operations must enforce the applicable access permissions.

### 13.2 Deleted Memory Retrieval Restrictions

DELETED memory content must not be returned through ordinary retrieval, historical retrieval, or identity integration.

Deletion audit records may retain only the minimum information necessary for accountability and backup consistency.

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
- Access permission filtering.

Search ranking must not rely exclusively on confidence scores or recency.

A later implementation may combine keyword retrieval with vector-based semantic retrieval.

Vector similarity must not be treated as evidence of factual accuracy.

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

Verification status transitions must be recorded.

Examples:

- UNVERIFIED to PARTIALLY_VERIFIED.
- PARTIALLY_VERIFIED to VERIFIED.
- VERIFIED to CONFLICTED when contradictory evidence emerges.
- Any applicable state to DISPUTED when a legitimate dispute requires review.
- An older record to SUPERSEDED when a valid replacement is established.

Not every transition is automatic.

Important status changes may require independent review or Human Operator approval according to the applicable governance policy.

Repeated exposure to the same source must not be treated as independent corroboration.

### 15.1 Verification and Conflict Handling

Verification status must remain independent of validity status.

CONFLICTED and DISPUTED records must be retained for controlled review, but must not be treated as established facts for ordinary factual reuse or identity adaptation.

SUPERSEDED records must be linked to their valid replacement records whenever applicable.

A SUPERSEDED verification status indicates that a record has been replaced. It does not independently authorize deletion of the original record.

Revalidation of an EXPIRED memory must evaluate the current reliability of its sources and the continued validity of its content.

A previously VERIFIED record must not automatically return to VERIFIED status solely because it was verified before expiration.

All verification transitions must preserve supporting evidence, reasons, and appropriate audit history.

## 16. Memory Correction

When an incorrect memory is identified:

1. Identify the affected record.
2. Preserve relevant provenance.
3. Evaluate the correction evidence.
4. Mark the original record with an appropriate status.
5. Create or update the corrected record through an authorized procedure.
6. Establish the relationship between the original and corrected records.
7. Review dependent memories.
8. Record the operation.
9. Verify the final result.

Important corrections must not silently erase historical evidence.

A corrected memory must not automatically become VERIFIED without appropriate supporting evidence.

## 17. Memory Deletion

Deletion must follow the Memory System Architecture and Security Architecture.

Deletion is a governed operation, not an ordinary validity-status update. A DELETED status must not be used as a substitute for completing the approved deletion procedure.

The initial deletion workflow should:

1. Receive a deletion request.
2. Verify the requesting authority.
3. Identify the deletion scope.
4. Identify dependent and derived records.
5. Determine the required authorization.
6. Prevent unauthorized retrieval while processing an approved request.
7. Remove affected memory content and applicable copies.
8. Process related search indexes and backup copies.
9. Record the deletion outcome without unnecessarily retaining deleted content.
10. Verify that the deleted information is no longer accessible through normal operations.

Deletion records should contain only the minimum information required for accountability and backup consistency.

They must not become an alternative storage location for deleted personal information.

After an authorized deletion is completed:

- Remove the deleted memory content and applicable personal information from the active database.
- Remove associated source-link records and applicable source material when they are within the approved deletion scope.
- Remove affected search-index entries and other derived copies.
- Do not retain the deleted content in audit metadata, deletion records, ordinary logs, or recovery manifests.
- Retain only the minimum deletion-processing information necessary for accountability and backup consistency, such as a non-content operation reference, request and completion timestamps, authorization reference where necessary, processing outcome, and backup-cleanup status.
- Restrict access to deletion records and define their retention period separately.
- Ensure that backup restoration reapplies authorized deletion decisions made after the backup was created.

A DELETED memory record must not be reactivated or restored through ordinary application workflows. Any legally or operationally required retention exception must be separately authorized, narrowly scoped, documented, and must not make deleted content available to ordinary retrieval.

The system must define and test the deletion scope for source records shared by multiple memories before removing shared provenance data.

## 18. Backup and Recovery

The initial system should support:

- Scheduled database backups.
- Manual backups before major changes.
- Database integrity checks.
- Controlled restoration.
- Deletion consistency after restoration.

SQLite's backup API or another transactionally safe backup method should be preferred over copying an active database file without coordination.

The recovery workflow should:

1. Detect the failure.
2. Restrict affected memory operations.
3. Identify the last trusted backup.
4. Verify backup integrity.
5. Obtain required restoration authorization.
6. Restore into a controlled recovery location.
7. Apply authorized corrections and deletion decisions made after the backup.
8. Revalidate recovered records.
9. Treat unverified recovered records as UNVERIFIED.
10. Verify database integrity and application behavior.
11. Resume normal operations only after required checks pass.

A backup must never automatically reverse an authorized deletion.

Backup retention periods and cleanup procedures must be defined before operational deployment.

## 19. Security and Access Control

The Memory System must follow least-privilege access principles.

Suggested permission categories:

- MEMORY_READ
- MEMORY_CREATE
- MEMORY_UPDATE
- MEMORY_VERIFY
- MEMORY_ARCHIVE
- MEMORY_DELETE
- MEMORY_BACKUP
- MEMORY_RESTORE
- MEMORY_AUDIT_READ

Permission enforcement must be performed by the Security Controller or an independently enforced security layer.

The Core and Memory Agent must not grant themselves additional permissions.

Additional requirements:

- Validate all database inputs.
- Use parameterized SQL queries.
- Protect database files through operating system permissions.
- Protect credentials and configuration secrets.
- Restrict access to backups.
- Avoid exposing sensitive memory content in ordinary logs.
- Use transactions for important multi-table operations.
- Fail closed when mandatory authorization cannot be verified.

SQLite does not provide application-level authorization by itself.

The application must enforce permissions independently.

Database encryption must be evaluated before storing sensitive persistent information. Standard SQLite should not be assumed to encrypt its database files automatically.

## 20. Identity Integration Restrictions

The Memory System may provide information to the Identity Adaptation Layer.

However:

- Memory records cannot directly modify core identity.
- User preferences must remain distinct from Astra's own values.
- Unverified memories must not independently justify persistent identity changes.
- Conflicted and disputed records must not independently support identity adaptation.
- Significant identity changes must follow Identity Change Governance.
- Required Human Operator approval and independent Security Controller authorization must remain separate.

The Identity Adaptation Layer must receive memory provenance, verification status, relevance, and influence level together with any proposed evidence.

## 21. Data Integrity and Migration

The database implementation must support controlled schema evolution.

Requirements:

- Maintain a schema version.
- Use explicit migration scripts.
- Back up the database before important migrations.
- Validate migrated records.
- Preserve valid identifiers and relationships.
- Record migration outcomes.
- Provide a recovery path for failed migrations.

The system must use database transactions for operations involving multiple related records.

Foreign key enforcement must be enabled and tested for every database connection.

Database integrity should be periodically checked using SQLite integrity checking facilities.

## 22. Testing Requirements

The initial implementation must include automated tests for the following areas.

### 22.1 Storage Tests

- Create a memory record.
- Retrieve a memory record.
- Validate required fields.
- Reject invalid memory types.
- Reject invalid verification states.
- Reject invalid confidence values.
- Verify transaction rollback after failure.

### 22.2 Provenance Tests

- Associate multiple sources with one memory.
- Retrieve source information.
- Preserve source timestamps.
- Verify that missing provenance is handled safely.

### 22.3 Retrieval Tests

- Retrieve relevant memories.
- Exclude deleted records.
- Exclude expired records when appropriate.
- Apply verification filters.
- Enforce access restrictions.
- Preserve uncertainty labels.

### 22.4 Verification Tests

- Validate supported status transitions.
- Detect conflicting records.
- Prevent repeated identical sources from being treated as independent evidence.
- Preserve verification history.

### 22.5 Correction and Deletion Tests

- Correct inaccurate information.
- Preserve relevant historical relationships.
- Process authorized deletion.
- Reject unauthorized deletion.
- Prevent deleted information from being returned.
- Verify deletion consistency after backup restoration.

### 22.6 Recovery Tests

- Create and restore a backup.
- Detect corrupted database files.
- Reapply deletion decisions after restoration.
- Revalidate restored records.
- Prevent unverified recovered records from becoming verified automatically.

### 22.7 Security Tests

- Test unauthorized database access.
- Test SQL injection resistance.
- Test permission boundaries.
- Test restricted audit access.
- Test failure when authorization services are unavailable.

### 22.8 Lifecycle, Expiration, and Deletion Policy Tests

- Verify that ordinary single-record and list retrieval apply identical validity and expiration rules.
- Verify that ARCHIVED, EXPIRED, PENDING_REVIEW, and DELETED records are excluded from ordinary retrieval.
- Verify that expires_at equal to or earlier than the current UTC time excludes a memory immediately.
- Verify consistent UTC timestamp parsing and comparison.
- Verify that EXPIRED memories require authorized revalidation before returning to ACTIVE.
- Verify that ARCHIVED memories require authorized restoration before returning to ACTIVE.
- Verify that CONFLICTED, DISPUTED, and SUPERSEDED records are not treated as established facts in ordinary retrieval or identity adaptation.
- Verify that status audit events identify the affected status dimension and preserve actor, authorization reference, reason, timestamp, and outcome.
- Verify that status changes and audit events succeed or fail within one transaction.
- Verify that deleted memory content is not exposed through ordinary or historical retrieval.
- Verify that deletion records retain only the minimum permitted accountability information.
- Verify that backup restoration reapplies authorized deletion decisions and does not restore deleted memory content.

## 23. Development Phases

The Memory System should be implemented progressively.

### Phase 1: Database Foundation

- Create the SQLite database.
- Implement the initial schema.
- Implement connection management.
- Enable foreign key enforcement.
- Implement basic storage and retrieval.
- Add initial automated tests.

### Phase 2: Structured Memory Management

- Implement memory classification.
- Implement source provenance.
- Implement verification states.
- Implement validity management.
- Implement memory relationships.

### Phase 3: Retrieval and Validation

- Implement indexed retrieval.
- Introduce FTS5 when appropriate.
- Implement verification filters.
- Implement conflict detection.
- Implement review workflows.

### Phase 4: Governance and Security

- Implement permission enforcement.
- Implement controlled correction.
- Implement authorized deletion.
- Implement audit records.
- Implement access restrictions.

### Phase 5: Recovery and Reliability

- Implement scheduled backups.
- Implement integrity verification.
- Implement controlled restoration.
- Implement deletion consistency.
- Complete recovery testing.

### Phase 6: Advanced Retrieval and Integration

- Integrate Memory with Core.
- Introduce context-aware retrieval.
- Evaluate semantic search.
- Integrate the Identity Adaptation Layer.
- Measure retrieval quality and resource efficiency.

Each phase must pass its defined verification criteria before being considered complete.

## 24. Operational Performance and Resource Management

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

Memory quantity must not take priority over retrieval quality and reliability.

## 25. Completion Criteria

The initial Memory System implementation may be considered functionally complete only when:

- SQLite storage operates reliably.
- Memory records preserve their provenance.
- Verification states are enforced.
- Retrieval respects validity and permissions.
- Conflicts can be identified and reviewed.
- Authorized corrections operate correctly.
- Authorized deletion is effective.
- Backup and restoration are verified.
- Deleted information does not reappear after restoration.
- Automated tests pass.
- Important operations are traceable.
- Security restrictions have been tested.
- Known limitations are documented.

Operational approval requires separate Human Operator review.

Documentation alone does not establish implementation or operational readiness.

## 26. Long-Term Vision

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

The ultimate objective is not to store as much information as possible, but to preserve and retrieve the information that is genuinely useful, reliable, and appropriate.

---

Project: Astra-AI  
Document: Memory Data Model and SQLite Implementation Specification  
Version: 1.0  
Status: Technical Design Specification