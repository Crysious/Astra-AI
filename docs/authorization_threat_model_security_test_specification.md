# ASTRA — Authorization Threat Model and Security Test Specification

**Version:** 1.1  
**Status:** Review Draft  
**Scope:** Memory System and Security Controller  
**Date:** 2027-01-01

## 1. Purpose

This document defines the threat model and security test requirements for Astra's authorization architecture.

Its purpose is to identify potential attacks, authorization failures, privilege misuse, and security weaknesses that could compromise the Memory System.

This specification establishes security requirements for future implementation and testing.

It does not authorize implementation, database migration, or destructive operations.

## 2. Security Principles

The following principles are mandatory:

1. The Security Controller remains the sole final authorization authority.
2. All authorization decisions must follow a default-deny policy.
3. Roles and access scopes do not independently grant execution permission.
4. Authorization and operation execution must remain separate.
5. High-risk operations require explicit authorization.
6. Authorization must be validated against the actual target and operation.
7. Security failures must not result in unauthorized access.
8. Security-relevant decisions and execution outcomes must be auditable.
9. Existing deletion and recovery protections must not be bypassed.
10. High-risk requester and executor responsibilities must be distinct.
11. Current role, permission, session, and authorization validity must be revalidated immediately before execution.
12. Mandatory audit persistence failure must block the associated high-risk operation.

## 3. Threat Actors and Trust Boundaries

Potential threat sources include:

- Unauthorized external users.
- Authenticated users attempting privilege escalation.
- Compromised or malfunctioning internal services.
- Misconfigured Memory Governance Controllers.
- Malicious or corrupted stored data.
- Replayed or modified authorization requests.
- Operators attempting unauthorized policy changes.

The following components must be treated as separate trust boundaries:

- User and external request interface.
- Security Controller.
- Memory Governance Controller.
- Memory Repository.
- Audit System.
- Backup and Recovery System.

No component may assume that another component's request is automatically trustworthy.

## 4. Threat Scenarios

### 4.1 Forged Authorization

**Threat:** An attacker fabricates an authorization response or modifies a response to appear approved.

**Required protection:**
- Authorization responses must be verifiable.
- The Memory Governance Controller must reject unverifiable responses.
- Missing or invalid authorization evidence must result in denial.

### 4.2 Privilege Escalation

**Threat:** An actor obtains permissions beyond their assigned role.

**Required protection:**
- Role assignments must be validated by the Security Controller.
- Role changes must be authorized and audited.
- A role must not grant permissions outside its approved boundaries.

### 4.3 Authorization Replay

**Threat:** An attacker reuses an earlier approval to execute an operation again.

**Required protection:**
- Authorization must be bound to its intended operation and target.
- Reuse restrictions must be enforced.
- Expired or revoked authorization must be rejected.

### 4.4 Target or Scope Substitution

**Threat:** An approved request is modified to access a different memory record or access scope.

**Required protection:**
- Authorization must be bound to the requested target and scope.
- Execution must verify that the actual operation matches the approved request.
- Any mismatch must result in denial.

### 4.5 Deletion Authorization Bypass

**Threat:** A component directly deletes memory without the required authorization.

**Required protection:**
- DELETE_REQUEST and DELETE_EXECUTE must remain separate permissions.
- Physical deletion must require explicit authorization.
- Repository-level operations must not bypass the Security Controller.

### 4.6 Unauthorized Pending Review Access

**Threat:** Ordinary retrieval exposes memory marked PENDING_REVIEW.

**Required protection:**
- Ordinary retrieval must exclude PENDING_REVIEW.
- Review access must require an authorized reviewer role and approved purpose.
- Review restrictions must be enforced at execution time.

### 4.7 Expiration and Revocation Race Conditions

**Threat:** An authorization is revoked or expires between approval and execution, but the operation still proceeds.

**Required protection:**
- Authorization validity must be checked at execution time.
- Expired and revoked approvals must not be accepted.
- Time comparisons must use trusted UTC timestamps.
- Untrustworthy time conditions must fail safely.

### 4.8 Requester/Executor Responsibility Bypass

**Threat:** The actor who requested a high-risk operation directly executes that same operation under the same authorization, or the system cannot establish that the executor is independent.

**Required protection:**
- Requester and executor responsibilities must be distinct for high-risk operations.
- The requester must not directly execute the same operation under the same authorization.
- The separation mechanism must be verifiable and auditable.
- If separation cannot be established, execution must be denied or fail indeterminately.
- The implementation may use two different human actors or an independently controlled technical executor, subject to separate technical approval.

### 4.9 OWNER Limited-Session Escalation

**Threat:** An OWNER uses a limited low-risk session to attempt a high-risk operation or relies on a session after its role or permission has been invalidated.

**Required protection:**
- OWNER limited sessions must exclude DELETE_REQUEST, DELETE_EXECUTE, RESTORE, SHARE, VERIFY, and other designated high-risk operations.
- The current role, permission, session, and authorization status must be revalidated immediately before execution.
- A revoked role, withdrawn permission, expired session, or otherwise invalidated authorization must block execution even if an earlier approval exists.

### 4.10 Audit Tampering or Loss

**Threat:** An attacker modifies, deletes, or prevents the recording of security audit events.

**Required protection:**
- Audit records must have integrity protections.
- Audit failures must be detectable.
- Security-critical operations must not silently continue when mandatory audit recording fails.

### 4.11 Fail-Open Behavior

**Threat:** A system error, timeout, missing response, or communication failure is interpreted as authorization.

**Required protection:**
- INDETERMINATE must never be interpreted as APPROVED.
- Missing responses must result in denial.
- No fallback mechanism may bypass the Security Controller.

### 4.12 Restore and Deletion Reconciliation Bypass

**Threat:** A deleted memory is restored from backup without completing the required deletion reconciliation.

**Required protection:**
- Restore operations must require explicit authorization.
- HMAC-based deletion reconciliation must be completed.
- Previously deleted content must not become accessible through an uncontrolled restore.

## 5. Security Test Categories

Future implementation must include tests covering the following categories.

| Category | Required verification |
|---|---|
| Authorization integrity | Forged and modified responses are rejected |
| Role enforcement | Unauthorized role escalation is denied |
| Replay protection | Reused approvals are rejected |
| Target binding | Target and scope substitution are rejected |
| Deletion controls | Unauthorized deletion is prevented |
| Review restrictions | PENDING_REVIEW is excluded from ordinary retrieval |
| Expiration | Expired authorization is rejected |
| Revocation | Revoked role, withdrawn permission, revoked authorization, or expired session is rejected at execution time |
| Requester/executor separation | Same requester cannot execute the same high-risk operation; unverifiable separation is rejected |
| Limited-session enforcement | OWNER limited sessions cannot perform designated high-risk operations |
| Audit integrity | Unauthorized audit modification is detected |
| Fail-closed behavior | Errors and missing responses cannot grant access |
| Recovery security | Restore cannot bypass deletion reconciliation |
| Multi-role conflicts | Conflicting role permissions are resolved safely |

## 6. Mandatory Negative Tests

The following conditions must always result in denial or safe failure:

- Missing authorization response.
- Invalid authorization response.
- INDETERMINATE decision.
- Expired authorization.
- Revoked authorization.
- Unrecognized actor.
- Unrecognized role.
- Unrecognized permission.
- Invalid access scope.
- Target mismatch.
- Unauthorized operation type.
- Missing mandatory audit capability.
- Mandatory audit record cannot be durably persisted for a high-risk operation.
- Untrusted system time.
- Failed deletion reconciliation.

No negative test may produce an unauthorized successful operation.

## 7. Security Test Execution Requirements

Before implementation is considered ready:

1. Each threat scenario must have at least one corresponding test.
2. Positive and negative authorization paths must be tested.
3. Execution-time authorization must be tested independently from initial approval, including role, permission, session, and authorization invalidation.
4. High-risk requester/executor responsibility separation and OWNER limited-session restrictions must be tested independently.
5. Repository-level bypass attempts must be tested.
6. Audit failure behavior must be tested, including mandatory audit persistence failure for high-risk operations.
7. Backup and recovery security must be tested.
8. Existing functionality must be checked for regressions.
9. Test results must be recorded and reviewable.

Passing these tests does not automatically authorize deployment or destructive database operations.

## 8. Security Failure Handling

Security failures must be handled according to these rules:

- Deny unauthorized operations.
- Preserve existing protected data.
- Record security failures when the audit system is available.
- Block the associated high-risk operation when mandatory audit persistence fails; emergency protective actions must not authorize the blocked operation.
- Avoid exposing private memory content in error messages.
- Prevent automatic retries from bypassing authorization.
- Require explicit review before resuming interrupted high-risk operations.

## 9. Unresolved Technical Decisions

The following decisions remain open and must be reviewed separately:

1. Authorization response signing and verification mechanism.
2. Authorization expiration and revocation propagation.
3. Replay prevention and unique request identification.
4. Trusted clock source and clock synchronization.
5. Audit integrity and tamper detection mechanism.
6. Security monitoring and alerting requirements.
7. Test automation framework and security test environment.
8. Backup reconciliation implementation details.

This document does not prescribe cryptographic algorithms or implementation protocols.

## 10. Implementation Approval Gates

Implementation must not begin until:

- This threat model is reviewed and approved.
- Unresolved technical decisions are addressed or explicitly deferred.
- Existing authorization documents are checked for consistency.
- Security test cases are mapped to implementation requirements.
- Existing database and repository behavior is reviewed.
- Migration and rollback plans are prepared where necessary.
- The user explicitly approves implementation.

## 11. Final Security Requirement

Astra must never treat convenience, availability, internal trust, or previous approval as a substitute for current authorization.

The Security Controller must remain the sole final authorization authority.

Any uncertainty concerning authorization must result in a safe denial rather than unauthorized execution.
