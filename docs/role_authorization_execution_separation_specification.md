# ASTRA — Role Authorization and Execution Separation Specification

**Version:** 1.0  
**Status:** Review Draft  
**Scope:** Memory System and Security Controller  
**Date:** 2027-01-01

## 1. Purpose

This document defines the separation of responsibilities between permission requesters, authorization authorities, and operation executors in Astra's Memory System.

It complements:

- `access_permission_role_mapping_contract.md`
- `role_permission_matrix.md`
- `authorization_policy_evaluation_specification.md`
- `unified_permission_taxonomy_mapping_specification.md`
- `security_controller_interface_contract.md`

Its purpose is to prevent self-authorization, privilege escalation, unauthorized execution, and responsibility conflicts.

This specification does not authorize implementation, permission grants, database migration, or destructive operations.

## 2. Fundamental Separation Principles

The following principles are mandatory:

1. Requesting permission does not grant permission.
2. Only the Security Controller makes the final authorization decision.
3. The Memory Governance Controller executes only explicitly approved operations.
4. The requester must not modify or expand an approved authorization.
5. Authorization and execution must remain independently identifiable and auditable.
6. A component must not approve its own request.
7. Multiple roles held by one actor do not automatically combine into unrestricted permissions.
8. Missing, invalid, expired, revoked, or unverifiable authorization must prevent execution.

## 3. Responsibility Categories

The architecture separates three responsibility categories.

| Responsibility | Meaning | Authority |
|---|---|---|
| Permission Request | Submit an operation for authorization | Eligible requester |
| Authorization Decision | Approve, deny, or return an indeterminate result | Security Controller |
| Operation Execution | Perform an approved operation | Authorized executor |

These responsibilities must remain logically separate even if some technical components are hosted within the same application.

Physical separation of processes or machines is not prescribed by this document.

## 4. Role Responsibilities

### 4.1 OWNER

The OWNER may:

- Request READ access to their own PRIVATE memories.
- Request CREATE and UPDATE operations within approved boundaries.
- Request memory sharing.
- Submit DELETE_REQUEST.
- Request other operations where the role matrix permits.

The OWNER may not:

- Directly approve their own authorization request.
- Execute DELETE_EXECUTE solely because they own the memory.
- Override Security Controller decisions.
- Bypass audit or recovery requirements.

Ownership establishes a relationship to the memory, not unrestricted execution authority.

### 4.2 AUTHORIZED_RECIPIENT

The AUTHORIZED_RECIPIENT may:

- Request READ access to explicitly shared memories.
- Submit other requests only where separately permitted by policy.

The recipient may not:

- Expand their own sharing scope.
- Grant permissions to additional recipients.
- Modify or delete shared memory without separate authorization.
- Treat shared access as ownership.

### 4.3 ASTRA_INTERNAL_SERVICE

An ASTRA_INTERNAL_SERVICE may:

- Request operations required for an approved internal purpose.
- Perform only operations allowed by its assigned role and authorization.

It may not:

- Assume access to PRIVATE or SHARED memory.
- Approve its own requests.
- Expand its own service permissions.
- Treat internal identity as unrestricted trust.

### 4.4 MEMORY_REVIEWER

A MEMORY_REVIEWER may:

- Request REVIEW access to eligible PENDING_REVIEW memories.
- Submit review findings and supporting evidence.
- Request VERIFY operations when separately permitted.

The reviewer may not:

- Treat review access as automatic verification authority.
- Modify unrelated memory records.
- Bypass evidence requirements.
- Approve their own privileged verification requests.

### 4.5 MEMORY_GOVERNANCE_CONTROLLER

The MEMORY_GOVERNANCE_CONTROLLER is responsible for executing approved memory operations.

It may:

- Validate the approved authorization constraints.
- Execute an operation after receiving valid approval.
- Reject requests that do not match approved constraints.
- Record execution outcomes.
- Stop execution when authorization becomes invalid.

It may not:

- Make final authorization decisions.
- Approve its own requests.
- Change the approved target, scope, purpose, or operation.
- Convert DENIED or INDETERMINATE into APPROVED.
- Execute operations without valid authorization.
- Bypass deletion, audit, or recovery controls.

The controller is an execution authority, not an authorization authority.

### 4.6 SECURITY_CONTROLLER

The SECURITY_CONTROLLER is the sole final authorization authority.

It is responsible for:

- Validating actor identity and role eligibility.
- Evaluating permissions and access scopes.
- Evaluating target and purpose restrictions.
- Applying memory lifecycle and verification policies.
- Returning APPROVED, DENIED, or INDETERMINATE.
- Defining the constraints of approved operations.
- Recording authorization decisions.
- Revoking authorization when required.

The Security Controller must not use its own privileged status as a reason to bypass applicable governance controls.

Privileged policy changes require separately defined governance and independent audit requirements.

## 5. Role Responsibility Matrix

| Role | Request | Final Authorization | Execute |
|---|---|---|---|
| OWNER | Conditional | No | Conditional |
| AUTHORIZED_RECIPIENT | Restricted | No | No direct privileged execution |
| ASTRA_INTERNAL_SERVICE | Conditional | No | Conditional |
| MEMORY_REVIEWER | Conditional | No | Conditional |
| MEMORY_GOVERNANCE_CONTROLLER | Operational requests only | No | Approved operations |
| SECURITY_CONTROLLER | Policy-governed | Yes | No automatic execution authority |

**Important clarification:**

The EXECUTE column does not grant unrestricted operation rights.

Execution remains subject to the canonical permission taxonomy, role eligibility, approved target, scope, purpose, and applicable security policy.

## 6. Authorization and Execution Workflow

Every protected operation must follow this logical sequence:

1. An eligible actor submits a permission request.
2. The request is validated for required information.
3. The Security Controller evaluates the request.
4. The Security Controller returns APPROVED, DENIED, or INDETERMINATE.
5. The approved authorization constraints are preserved.
6. The Memory Governance Controller verifies that the execution request matches the approved constraints.
7. The controller revalidates authorization validity and revocation status.
8. The operation is executed only when all required checks succeed.
9. The execution outcome is recorded separately from the authorization decision.

Any mismatch or uncertainty must stop execution.

## 7. Self-Authorization Prevention

The following controls are mandatory:

- A requester cannot approve their own request.
- An executor cannot change an authorization decision.
- A role assignment cannot be used to bypass the authorization process.
- A Security Controller policy change cannot rely solely on the privileges being changed.
- A previous approval cannot authorize a different target or operation.
- A revoked role cannot be used to execute previously approved operations where revocation invalidates that authority.

The detailed independent approval model for privileged Security Controller policy changes remains subject to separate review.

## 8. Multiple Role Handling

An actor may hold multiple conceptual roles, but permissions must not be combined automatically.

For each request:

1. Identify the actor.
2. Identify the role under which the request is made.
3. Validate the role assignment.
4. Evaluate the permission under that role.
5. Apply all relevant restrictions.
6. Submit the request to the Security Controller.

Where role conflicts exist, the more restrictive applicable policy must prevail unless a separately approved policy explicitly defines otherwise.

## 9. High-Risk Operation Separation

The following operations require enhanced separation and explicit authorization:

- DELETE_EXECUTE
- RESTORE
- VERIFY
- SHARE
- BACKUP
- AUDIT_READ
- Security policy changes.
- Bulk memory modifications.

For critical operations, a separate requester and executor should be preferred where technically and operationally feasible.

Whether a second independent actor must be mandatory remains an unresolved decision.

## 10. Audit Requirements

The system must maintain traceability across:

- Requesting actor.
- Active role.
- Requested permission.
- Target and access scope.
- Authorization decision.
- Authorization constraints.
- Executing component.
- Execution outcome.
- Revocation or failure events.

Authorization decisions and execution outcomes must remain separate audit events.

Audit access and modification must follow independent access-control rules.

## 11. Unresolved Decisions

The following issues require additional review:

1. Whether OWNER may directly execute low-risk operations after authorization or must always use the Memory Governance Controller.
2. Whether high-risk operations require a different requester and executor.
3. Whether MEMORY_REVIEWER may submit VERIFY requests or only review findings.
4. How independent approval for Security Controller policy changes will be enforced.
5. Whether a separate emergency execution process is necessary.
6. How role revocation affects already approved but not yet executed operations.

No unresolved decision may be silently treated as approved.

## 12. Implementation Approval Gate

Implementation must not begin until:

- This responsibility separation is reviewed and approved.
- The existing role matrix is reconciled with this specification.
- Authorization and execution interfaces are reviewed.
- High-risk operation controls are resolved.
- Revocation behavior is defined.
- Audit requirements are reconciled.
- The user explicitly approves implementation.

## 13. Final Governance Requirement

No actor, role, internal service, or execution component may independently grant itself authority.

The Security Controller remains the sole final authorization authority.

The Memory Governance Controller must execute only operations that have been explicitly approved and remain valid at execution time.

Astra must preserve the separation between requesting, authorizing, and executing throughout the entire Memory System lifecycle.
