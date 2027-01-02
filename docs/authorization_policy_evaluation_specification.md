# Authorization Policy Evaluation Specification

Version: 1.1  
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
10. For high-risk operations, verify that requester and executor responsibilities are distinct and that the proposed execution mechanism satisfies the approved separation controls.
11. Record the decision in the audit system.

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

For every high-risk operation, requesting and executing responsibilities must be distinct. The requester must not directly execute the same operation under the same authorization. The technical mechanism may use two different human actors or an independently controlled technical executor; its independence must be verifiable and auditable. If separation cannot be established, the request must be denied or treated as indeterminate, and execution is prohibited.

## 8. Authorization Enforcement

An authorization decision must be bound to the approved constraints, including:

- Actor
- Operation
- Target
- Access Scope
- Purpose
- Authorization validity period
- Current role assignment and permission status
- Current session validity, where applicable
- Any applicable revocation or authorization invalidation
- Verified requester/executor separation for high-risk operations

Immediately before execution, the system must revalidate the actor's current role, required permission, session validity, and authorization status. If a role is revoked, a permission is withdrawn, a session expires, or authorization is otherwise invalidated after approval, the pending operation must not proceed. If any required constraint differs between the approved request and the execution request, execution must be blocked and a new authorization decision obtained.

Expired, revoked, or otherwise invalidated authorization must not be used. Unavailable, incomplete, or uncertain validation must fail closed.

## 9. Failure Handling

The system must fail closed when authorization cannot be reliably established. Examples include:

- Security Controller unavailable.
- Authentication failure.
- Policy store unavailable or unreadable.
- Time validation failure.
- Authorization data mismatch.
- Failure of an audit function required by the applicable policy.
- Failure to durably persist a mandatory audit record for a high-risk operation.

A failure must never cause automatic permission expansion, implicit approval, or a fallback that bypasses the Security Controller. If mandatory audit persistence fails, the associated high-risk operation must be blocked; an emergency protective procedure may perform only its separately authorized protective actions and must not authorize the blocked operation.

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
6. Technical handling and recovery of required audit-recording failures, without weakening the mandatory block on high-risk operations.
7. Whether additional approval controls are required for selected operations, distinct from the mandatory requester/executor responsibility separation.
8. Governance and independent controls for Security Controller policy changes.

## 12. Implementation Gate

This document defines a logical authorization evaluation process.

It does not authorize implementation of an authentication system, policy engine, database changes, or deletion functionality.

All implementation requires separate technical review and explicit approval.
## Integrated Clarifications: Role Eligibility, Scope, and Actual-Actor Separation

The policy evaluation process must distinguish role eligibility, data-access scope, final authorization, and execution authority. All applicable conditions must be satisfied; none substitutes for another.

### Role and Scope Evaluation

After authenticating the actor and validating the current role assignment, the evaluator must establish that the role is eligible to submit the requested operation. It must then validate the exact target, access scope, purpose, and evidence.

The following scope boundaries apply:

- OWNER: own PRIVATE targets, subject to separately approved sharing and governance rules.
- AUTHORIZED_RECIPIENT: only explicitly shared targets and operations, within the share's validity and restrictions.
- ASTRA_INTERNAL_SERVICE: only designated ASTRA_INTERNAL targets and approved service purposes.
- MEMORY_REVIEWER: only designated review targets and purposes.
- MEMORY_GOVERNANCE_CONTROLLER: only constraints covered by a valid authorization for coordination or execution; forwarding must preserve the original requester's identity.
- SECURITY_CONTROLLER: no default ordinary memory-body access; only separately specified minimum decision-relevant metadata may be considered.
- GOVERNANCE_AUTHORITY: no ordinary memory access or Memory System execution authority.

Shared access does not transfer ownership. A recipient's request to remove their own shared access is not a deletion request against the original memory and must not be inferred from DELETE_REQUEST.

### Controller and Execution Separation

The SECURITY_CONTROLLER alone makes the final authorization decision for protected operations. The MEMORY_GOVERNANCE_CONTROLLER coordinates and executes only within the approved constraints and cannot create or expand authorization.

For high-risk operations, requester/executor separation must be evaluated using the actual responsible actor and independently controlled execution boundary. Multiple roles, account aliases, sessions, or component labels do not establish independence when they are controlled by the same responsible actor. If separation cannot be verified, return DENIED or INDETERMINATE and prohibit execution.

The common enhanced-control baseline includes DELETE_EXECUTE, RESTORE, VERIFY status changes, SHARE grants or scope changes, BACKUP, AUDIT_READ, bulk memory modifications, and security-policy changes. Whether a particular operation additionally requires a second human approval remains a separate policy decision.

These clarifications preserve the existing fail-closed behavior, execution-time revalidation, and mandatory audit requirements.
