# Access Permission and Role Mapping Contract

Version: 1.0  
Status: Proposed — Approval Required

## 1. Purpose

This document defines the logical relationship between actors, roles, permissions, and access scopes within Astra's Memory System.

Its purpose is to prevent unauthorized memory access, modification, disclosure, and deletion.

## 2. Fundamental Authorization Principles

- Every operation must identify its requesting actor.
- Every actor must have an explicitly assigned and verifiable role.
- Roles do not automatically grant unrestricted permissions.
- Access scope and operation permission must be evaluated independently.
- The Security Controller remains the sole final authorization authority.
- Unknown actors, roles, permissions, or scopes must be denied by default.

## 3. Proposed Logical Roles

The roles below are conceptual definitions for future implementation. They do not represent existing implemented accounts or services.

| Role | Responsibility |
|---|---|
| OWNER | User who owns the relevant personal memory |
| AUTHORIZED_RECIPIENT | Explicitly designated recipient of shared memory |
| ASTRA_INTERNAL_SERVICE | Internal Astra operational service |
| MEMORY_REVIEWER | Authorized reviewer for memories pending review |
| MEMORY_GOVERNANCE_CONTROLLER | Executes and manages approved memory operations |
| SECURITY_CONTROLLER | Final authority for access and operation authorization |

## 4. Access Scope Mapping

### PRIVATE

- Access is limited to an authorized owner context.
- It is not automatically disclosed to another user or internal service.
- Operations require Security Controller authorization.

### SHARED

- Access is limited to explicitly designated AUTHORIZED_RECIPIENT actors.
- The recipient and permitted operation scope must be checked independently.
- Sharing does not automatically grant modification or deletion permission.

### ASTRA_INTERNAL

- Access is limited to authorized Astra internal services.
- It is not automatically exposed through ordinary user retrieval.
- Internal service status does not grant access to every memory.

## 5. Permission Categories

Logical permissions are separated as follows:

- READ: Read memory.
- CREATE: Create memory.
- UPDATE: Modify memory.
- REVIEW: Review memory pending review.
- VERIFY: Change verification status.
- SHARE: Set or change sharing scope.
- DELETE_REQUEST: Request deletion.
- DELETE_EXECUTE: Execute an approved deletion.
- RESTORE: Restore from backup.

Each permission must be evaluated together with the actor, role, target, access scope, and stated purpose.

## 6. Special Restrictions

- PENDING_REVIEW memories cannot be accessed through ordinary READ permission.
- REVIEW permission applies only to authorized review purposes and targets.
- DELETE_REQUEST does not automatically authorize DELETE_EXECUTE.
- RESTORE cannot bypass existing deletion decisions or HMAC-based deletion reconciliation.
- ASTRA_INTERNAL access does not automatically include PRIVATE or SHARED access.

## 7. Authorization Decision

The Security Controller makes the final decision for every authorization request.

- APPROVED: Only the approved operation may execute.
- DENIED: Execution is prohibited.
- INDETERMINATE: Execution is prohibited until authorization can be determined.

Even an approved request must be rejected if its actor, operation, target, or scope differs from the approval.

## 8. Role Assignment and Revocation

- Roles must be assigned through an explicit registration and approval process.
- Role assignment and changes must be audited.
- A principal whose role or authorization has been revoked cannot perform subsequent operations.
- Unknown or unverifiable roles are denied by default.
- A role change does not automatically expand existing authorization.

## 9. Audit Requirements

The following activities must be auditable:

- Role assignment and revocation.
- Authorization approval and denial.
- Access-scope changes.
- Memory access where required by policy.
- Review and verification status changes.
- Deletion requests and execution.
- Recovery operations.

Audit records should include actor, role, permission, scope, authorization reference, outcome, UTC timestamp, and correlation ID, subject to data-minimization requirements.

## 10. Open Technical Decisions

The following decisions require separate approval before implementation:

1. The actual association between roles and user or service identities.
2. The authority responsible for assigning and revoking roles.
3. Whether multiple roles may be held by one actor.
4. The default permission mapping for each role.
5. Shared-recipient identification and expiration policy.
6. Permission-cache behavior and revocation propagation.
7. Authentication between internal services.
8. Handling of existing sessions after role changes.

## 11. Implementation Gate

This document defines the logical authorization model.

It does not authorize actual permission grants, database changes, migrations, or implementation of deletion functionality.

All technical implementation must undergo separate review and explicit approval.
