# Authorization Decision Audit and Traceability Specification

Version: 1.1  
Status: Proposed — Approval Required

## 1. Purpose

This specification defines audit and traceability requirements for Security Controller authorization decisions and the outcomes of operations performed under those decisions.

Its objectives are to:

- Improve transparency of authorization decisions.
- Detect unauthorized access and attempts to bypass authorization.
- Verify consistency between approved requests and executed operations.
- Support investigation of security incidents.
- Preserve long-term system reliability and accountability.

## 2. Core Principles

1. All security-significant authorization decisions must be auditable.
2. Both approvals and denials must be recorded.
3. Authorization decisions and execution outcomes must be recorded separately.
4. Audit records must be protected against unauthorized alteration or deletion.
5. Access to audit records must itself be controlled and auditable.
6. Memory content and personal information must not be unnecessarily duplicated in audit records.
7. Audit-system failures must never become a path to bypass security validation.

## 3. Audit Event Categories

The following event categories are proposed:

| Event | Description |
|---|---|
| AUTH_REQUESTED | Authorization request received |
| AUTH_APPROVED | Authorization request approved |
| AUTH_DENIED | Authorization request denied |
| AUTH_INDETERMINATE | Authorization decision could not be determined |
| EXECUTION_STARTED | Approved operation execution started |
| EXECUTION_COMPLETED | Operation completed |
| EXECUTION_FAILED | Operation failed |
| AUTH_REVOKED | Authorization revoked |
| ROLE_CHANGED | Actor role changed |
| POLICY_CHANGED | Security policy changed |
| SECURITY_FAILURE | Security function failure detected |

The event taxonomy must be versioned and aligned with the approved Memory Data Model before implementation.

## 4. Audit Record Structure

Each audit event should contain the following fields where applicable:

| Field | Purpose |
|---|---|
| event_id | Unique event identifier |
| event_type | Event category |
| request_id | Authorization request identifier |
| actor_id | Requesting actor |
| role | Role evaluated at decision time |
| operation | Requested operation |
| target_reference | Reference to the target resource |
| access_scope | Evaluated access scope |
| permission | Requested permission |
| decision | Authorization outcome |
| reason_code | Decision reason category |
| authorization_reference | Reference to the authorization, when applicable |
| timestamp_utc | UTC event timestamp |
| correlation_id | Identifier linking related events |
| execution_result | Execution outcome, when applicable |
| integrity_reference | Integrity verification metadata, when implemented |

Fields that do not apply to a particular event may be omitted or represented according to a documented schema. Sensitive content must not be copied merely to populate an audit field.

## 5. Separation of Decision and Execution

Authorization decisions and operation execution must be represented by separate events.

For example:

1. An OWNER submits a DELETE_REQUEST.
2. The Security Controller evaluates and records the request decision.
3. A separate DELETE_EXECUTE authorization is requested where required.
4. The Security Controller evaluates and records that decision.
5. The Memory Governance Controller executes only the approved operation.
6. The execution outcome is recorded separately.

Request, decision, and execution events must remain linked through stable request, authorization, and correlation references. A decision record must not be treated as proof that execution succeeded.

## 6. Audit Integrity

The following controls are required:

- Unique event identifiers.
- UTC timestamps.
- Integrity verification metadata.
- Separate authorization controls for alteration and deletion of audit records.
- Traceability between related audit events.
- Detection and alerting for integrity verification failures.

The specific cryptographic mechanism, including whether to use a hash chain or digital signatures, remains an open technical decision. No specific algorithm or key-management design is prescribed by this logical specification.

## 7. Access Control for Audit Records

- Ordinary users must not receive unrestricted access to audit records merely through their ordinary memory permissions.
- Authorized audit personnel may access records only within an explicitly approved scope and purpose.
- ASTRA_INTERNAL_SERVICE may access only the minimum audit information required for its approved operational purpose.
- The Security Controller must enforce access policy for audit-record access.
- Ordinary memory UPDATE or DELETE permissions must not authorize modification or deletion of audit records.
- Audit-record access and administrative actions must themselves be auditable, subject to a defined non-recursive audit strategy.

## 8. Failure and Recovery

The following conditions must be recorded as security events where recording remains possible:

- Audit record persistence failure.
- Integrity verification failure.
- Suspected event loss or sequence discontinuity.
- System time inconsistency.
- Unauthorized access attempt.
- Audit-data recovery failure.

If a required audit record cannot be durably recorded, the associated high-risk operation must be blocked. No emergency policy, alternate workflow, or operational exception may authorize that high-risk operation to proceed without the mandatory audit record and valid Security Controller authorization.

A separately authorized emergency protective procedure may still perform narrowly scoped protective actions, such as pausing suspicious activity, temporarily blocking risky session permissions, suspending external sharing, freezing memory changes, or notifying the human OWNER. Such protective actions do not authorize deletion, restoration, privilege expansion, security-policy changes, or continuation of the blocked high-risk operation. Emergency actions must themselves be recorded when possible and reviewed afterward.

Recovery procedures must preserve existing records and verify integrity before restored audit data is trusted.

## 9. Retention and Privacy

- Audit retention periods must be defined by a separately approved policy.
- Unnecessary personal information and memory bodies must not be stored in audit records.
- Expired records must be handled through an authorized and auditable process.
- Backup and recovery must preserve audit integrity and access restrictions.
- Links between audit records and HMAC-based deletion reconciliation must minimize disclosure of identifying information.
- Retention, legal obligations, and deletion requirements must be reconciled before implementing automatic expiration or deletion.

## 10. Open Technical Decisions

The following decisions require separate approval before implementation:

1. Physical storage architecture for audit records.
2. Use of hash chains, digital signatures, or another integrity mechanism.
3. Retention periods and automated expiration policy.
4. Permissions for audit-record search, viewing, and export.
5. Independent audit verification process.
6. Detection of duplicate, missing, or reordered events.
7. Evidence-preservation procedure during security incidents.
8. Recovery policy for audit-store failures.
9. Non-recursive auditing strategy for audit access and administration.

## 11. Implementation Gate

This document defines logical audit and traceability requirements.

It does not authorize creation of an audit database, cryptographic implementation, changes to existing event tables, or automated deletion of audit records.

All implementation requires separate technical review, compatibility assessment against the approved Memory Data Model, and explicit approval.


## Approved Stage 0 Governance Clarifications — 2027-01-01

System timestamps use UTC ISO 8601. When stored in SQLite, timestamps use fixed-format TEXT with exactly six fractional-second digits and a trailing `Z` (for example, `2027-01-01T08:30:15.123456Z`). Timezone-naive values are rejected; explicit-offset values are normalized to UTC. Precision finer than microseconds must not be silently rounded or truncated. Source-origin time is distinct from the time Astra records the event or source. Timestamp ordering alone does not guarantee event order; stable identifiers and explicit ordering information are used where deterministic sequencing is required.

Deletion audit records and HMAC deletion-reconciliation records are logically separate and follow distinct retention purposes. Audit records follow separately approved audit and legal retention periods. HMAC references remain available until all relevant backups and copies are verified as no longer recoverable. Final disposal requires separate authorization, execution, verification, and audit. These clarifications do not decide the physical audit storage architecture, integrity mechanism, exact retention periods, or other open technical decisions in this specification.
