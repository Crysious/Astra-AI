# Authorization Policy Evaluation Specification

Version: 1.0  
Status: Proposed — Approval Required

## 1. Purpose

This specification defines the criteria and evaluation sequence used by the Security Controller to assess memory access and operation requests.

## 2. Core Principles

- The Security Controller is the sole final authorization authority.
- Every request must undergo explicit authorization checks.
- The default policy is DENY.
- Uncertain requests must not be approved.
- Roles and access scopes do not automatically grant execution authority.
- Approved constraints must be revalidated at execution time.

## 3. Authorization Request Validation

Each request must contain the following information:

| Field | Validation Requirement |
|---|---|
| actor_id | Identify the requesting principal |
| role | Verify an assigned and valid role |
| operation | Identify the requested operation |
| target_reference | Identify the target memory or resource |
| access_scope | Identify the requested access scope |
| purpose | State the purpose of the request |
| permission | Identify the requested permission |
| requested_at | Provide a UTC request timestamp |
| correlation_id | Provide a request-tracing identifier |

Missing, invalid, unverifiable, or inconsistent required information must result in denial or an indeterminate decision, with execution prohibited.

## 4. Policy Evaluation Sequence

The logical evaluation sequence is:

1. Validate request structure and required fields.
2. Authenticate and identify the actor.
3. Verify the actor's assigned and currently valid role.
4. Evaluate the requested permission.
5. Evaluate the access scope.
6. Validate the target and stated purpose.
7. Evaluate memory validity and verification states, including expiration.
8. Evaluate conflicts and applicable restrictions.
9. Produce the final authorization decision.
10. Record the decision in the audit system.

The Security Controller remains responsible for the final decision. This sequence does not delegate final authorization to the requesting component or Memory Governance Controller.

## 5. Decision Outcomes

| Outcome | Meaning | Execution |
|---|---|---|
| APPROVED | All applicable requirements are satisfied | Allowed only within approved constraints |
| DENIED | A policy requirement is violated or permission is absent | Prohibited |
| INDETERMINATE | Validation cannot be completed or required information is insufficient | Prohibited |

INDETERMINATE is not a temporary approval and must never be interpreted as permission to proceed.

## 6. Memory State Restrictions

Memory validity and verification status must be evaluated as independent dimensions.

- DELETED: Prohibit ordinary access to deleted memory content.
- EXPIRED: Prohibit ordinary retrieval and access when the expiration policy applies.
- PENDING_REVIEW: Restrict access to an authorized review purpose and role.
- CONFLICTED: Apply the applicable verification and conflict-resolution policy.
- DISPUTED: Do not treat the memory as an undisputed verified fact.
- SUPERSEDED: Exclude from ordinary retrieval where the approved retrieval policy requires it.

The exact operation-specific treatment of each state must remain consistent with the approved Memory Data Model and Stage 0 Policy Contract. A verification state must not silently override a validity restriction.

## 7. High-Risk Operations

The following operations require enhanced validation under applicable policy:

- DELETE_EXECUTE
- RESTORE
- Expansion of SHARE scope
- VERIFY status changes
- Bulk memory modifications
- Security policy changes

Deletion request and deletion execution must be authorized separately. A request approval must not be treated as execution approval.

## 8. Authorization Enforcement

An authorization decision must be bound to the approved constraints, including:

- Actor
- Operation
- Target
- Access Scope
- Purpose
- Authorization validity period

If any required constraint differs between the approved request and the execution request, execution must be blocked and a new authorization decision obtained.

Expired or revoked authorization must not be used.

## 9. Failure Handling

The system must fail closed when authorization cannot be reliably established. Examples include:

- Security Controller unavailable.
- Authentication failure.
- Policy store unavailable or unreadable.
- Time validation failure.
- Authorization data mismatch.
- Failure of an audit function required by the applicable policy.

A failure must never cause automatic permission expansion, implicit approval, or a fallback that bypasses the Security Controller.

The distinction between DENIED and INDETERMINATE should be retained in the decision record where it can be determined safely.

## 10. Audit Requirements

Authorization decisions must be auditable. Records should include:

- Request identifier.
- Requesting actor and role.
- Requested permission and access scope.
- Authorization outcome.
- Decision reason code.
- Authorization reference, when applicable.
- UTC decision timestamp.
- Execution outcome, when applicable.
- Correlation ID.

Sensitive memory content must not be unnecessarily copied into audit records. Audit data must follow applicable data-minimization and access-control policies.

## 11. Open Technical Decisions

The following decisions require separate approval before implementation:

1. Internal architecture of the policy evaluation engine.
2. Policy priority and conflict-resolution algorithm.
3. Authorization validity duration and expiration handling.
4. Revocation handling and interruption of in-progress operations.
5. Replay and duplicate-request prevention.
6. Handling of required audit-recording failures.
7. Whether multi-approver controls are required for selected operations.
8. Governance and independent controls for Security Controller policy changes.

## 12. Implementation Gate

This document defines a logical authorization evaluation process.

It does not authorize implementation of an authentication system, policy engine, database changes, or deletion functionality.

All implementation requires separate technical review and explicit approval.
