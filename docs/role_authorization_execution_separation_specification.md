# ASTRA — Role Authorization and Execution Separation Specification

**Version:** 1.2  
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
2. Only the Security Controller makes final operation-level authorization decisions.
3. The Memory Governance Controller executes only explicitly approved operations.
4. The requester must not modify or expand an approved authorization.
5. Authorization and execution must remain independently identifiable and auditable.
6. A component must not approve its own request.
7. Multiple roles held by one actor do not automatically combine into unrestricted permissions.
8. Missing, invalid, expired, revoked, or unverifiable authorization must prevent execution.
9. Authorization must be revalidated immediately before execution.
10. Emergency procedures may enable protective containment only; they must not create general or elevated operation authority.

## 3. Responsibility Categories

The architecture separates three responsibility categories.

| Responsibility | Meaning | Authority |
|---|---|---|
| Permission Request | Submit an operation for authorization | Eligible requester |
| Authorization Decision | Approve, deny, or return an indeterminate result for an operation | Security Controller |
| Operation Execution | Perform an approved operation | Authorized executor |

These responsibilities must remain logically separate even if some technical components are hosted within the same application.

Physical separation of processes or machines is not prescribed by this document. For high-risk operations, requester and executor responsibilities must be distinct. Whether this requires distinct human actors or independently controlled technical components is subject to a separate implementation decision.

## 4. Role Responsibilities

### 4.1 OWNER

The OWNER may:

- Request READ access to their own PRIVATE memories.
- Request CREATE and UPDATE operations within approved boundaries.
- Request memory sharing.
- Submit DELETE_REQUEST.
- Request other operations where the role matrix permits.
- Use a limited session authorization for eligible low-risk operations when issued by the Security Controller.

The OWNER may not:

- Directly approve their own authorization request.
- Execute DELETE_EXECUTE solely because they own the memory.
- Override Security Controller decisions.
- Bypass audit or recovery requirements.
- Expand, transfer, or renew session permissions without Security Controller authorization.
- Use a low-risk session authorization for DELETE_REQUEST, DELETE_EXECUTE, RESTORE, SHARE, VERIFY, or any other designated high-risk operation.

A limited session authorization must specify its permitted memory targets, operations, purpose, and expiry. It must be invalidated when the relevant role is revoked, permission is withdrawn, or the session expires. All operations performed under the session must be audited.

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
- Perform only operations allowed by its assigned role and valid authorization.

It may not:

- Assume access to PRIVATE or SHARED memory.
- Approve its own requests.
- Expand its own service permissions.
- Treat internal identity as unrestricted trust.

### 4.4 MEMORY_REVIEWER

A MEMORY_REVIEWER may:

- Request REVIEW access to eligible PENDING_REVIEW memories.
- Submit review findings and supporting evidence.
- Submit a VERIFY request when separately authorized to do so and when sufficient supporting evidence is provided.

The reviewer may not:

- Treat review access as automatic verification authority.
- Treat review findings or a VERIFY request as a completed verification.
- Modify unrelated memory records.
- Bypass evidence requirements.
- Approve their own privileged verification requests.

A VERIFY request remains subject to Security Controller authorization and the separately defined verification controls. The reviewer’s submission does not determine the verification outcome.

### 4.5 MEMORY_GOVERNANCE_CONTROLLER

The MEMORY_GOVERNANCE_CONTROLLER is responsible for executing approved memory operations.

It may:

- Validate the approved authorization constraints.
- Execute an operation after receiving valid approval.
- Reject requests that do not match approved constraints.
- Revalidate current authorization and role status immediately before execution.
- Record execution outcomes.
- Stop execution when authorization becomes invalid.
- Apply narrowly scoped emergency protective controls where explicitly permitted by an approved emergency policy.

It may not:

- Make final operation-level authorization decisions.
- Approve its own requests.
- Change the approved target, scope, purpose, or operation.
- Convert DENIED or INDETERMINATE into APPROVED.
- Execute operations without valid authorization.
- Bypass deletion, audit, or recovery controls.
- Treat an emergency condition as authorization for deletion, restoration, privilege expansion, or security-policy changes.

The controller is an execution authority, not the final operation-authorization authority.

### 4.6 SECURITY_CONTROLLER

The SECURITY_CONTROLLER is the sole final authorization authority for protected Memory System operations.

It is responsible for:

- Validating actor identity and role eligibility.
- Evaluating permissions and access scopes.
- Evaluating target and purpose restrictions.
- Applying memory lifecycle and verification policies.
- Returning APPROVED, DENIED, or INDETERMINATE.
- Defining the constraints of approved operations.
- Recording authorization decisions.
- Revoking authorization when required.
- Issuing and invalidating limited session authorizations within approved policy.

The Security Controller must not use its own privileged status as a reason to bypass applicable governance controls.

Changes to Security Controller policies must undergo independent governance review. Important policy changes also require final approval by the human owner. The Security Controller must not unilaterally expand its own authority.

### 4.7 GOVERNANCE_AUTHORITY

A separate logical GOVERNANCE_AUTHORITY must provide independent review and governance approval for changes to Security Controller authorization policies.

It is responsible for:

- Independently reviewing proposed privileged policy changes.
- Evaluating the security impact and scope of proposed changes.
- Recording its review and governance decision.
- Ensuring that important policy changes are submitted for the human owner’s final approval.
- Preserving traceability between the proposal, independent review, human approval, and resulting policy change.

The GOVERNANCE_AUTHORITY is distinct from the Security Controller. It does not replace the Security Controller as the sole final authority for individual Memory System operation authorization decisions.

The technical implementation, deployment boundary, membership, and detailed approval workflow of the GOVERNANCE_AUTHORITY remain subject to separate design review. No policy change may be treated as approved merely because it was proposed or reviewed.

## 5. Role Responsibility Matrix

| Role | Request | Final Operation Authorization | Execute |
|---|---|---|---|
| OWNER | Conditional | No | Limited low-risk session operations only, or through an authorized executor |
| AUTHORIZED_RECIPIENT | Restricted | No | No direct privileged execution |
| ASTRA_INTERNAL_SERVICE | Conditional | No | Conditional, within approved authorization |
| MEMORY_REVIEWER | Conditional, including separately authorized VERIFY requests | No | Conditional, within approved authorization |
| MEMORY_GOVERNANCE_CONTROLLER | Operational requests only | No | Approved operations and explicitly permitted protective containment |
| SECURITY_CONTROLLER | Policy-governed requests | Yes | No automatic execution authority |
| GOVERNANCE_AUTHORITY | Governance review submissions | No operation-level authorization | No Memory System operation execution |

**Important clarification:**

The EXECUTE column does not grant unrestricted operation rights.

Execution remains subject to the canonical permission taxonomy, role eligibility, approved target, scope, purpose, session constraints, and applicable security policy. OWNER session authorization is limited to low-risk operations and does not bypass the Security Controller’s authorization requirements.

## 6. Authorization and Execution Workflow

Every protected operation must follow this logical sequence:

1. An eligible actor submits a permission request.
2. The request is validated for required information.
3. The Security Controller evaluates the request.
4. The Security Controller returns APPROVED, DENIED, or INDETERMINATE.
5. The approved authorization constraints are preserved.
6. The Memory Governance Controller verifies that the execution request matches the approved constraints.
7. Immediately before execution, the controller revalidates the authorization, current role assignment, permission status, session validity where applicable, and revocation status.
8. The operation is executed only when all required checks succeed.
9. The execution outcome is recorded separately from the authorization decision.

Any mismatch, revocation, expiry, or uncertainty must stop execution. A prior approval does not override a later role revocation, permission withdrawal, session expiry, or authorization invalidation.

## 7. Self-Authorization Prevention

The following controls are mandatory:

- A requester cannot approve their own request.
- An executor cannot change an authorization decision.
- A role assignment cannot be used to bypass the authorization process.
- A Security Controller policy change cannot rely solely on the privileges being changed.
- A previous approval cannot authorize a different target or operation.
- A revoked role cannot be used to execute previously approved operations.
- The Security Controller cannot unilaterally expand its own authority.
- Governance review and required human-owner approval must be completed before important Security Controller policy changes take effect.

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

A role revocation or permission withdrawal must be reflected in execution-time revalidation, including for operations approved but not yet executed.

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

For high-risk operations:

- Requester and executor responsibilities must be distinct.
- The requester must not directly execute the same high-risk operation under the same authorization.
- The Security Controller retains final operation-level authorization.
- Execution-time authorization and role revalidation are mandatory.
- Mandatory audit persistence failure must prevent execution.

The requirement for distinct requester and executor responsibilities is mandatory. The technical mechanism used to enforce this separation remains subject to separate implementation review. It may involve two independent human actors or a separately controlled technical execution component, depending on the operation class and approved security design. No implementation mechanism may eliminate the requirement for distinct requester and executor responsibilities.

No OWNER low-risk session authorization may be used for these operations.

## 10. Emergency Protective Procedure

A narrowly scoped emergency procedure may be used to reduce or contain imminent security or data-integrity risks.

Permitted protective actions may include:

- Temporarily pausing suspicious operations.
- Temporarily blocking risky session permissions.
- Temporarily suspending external sharing.
- Freezing data-changing operations.
- Notifying the human owner of the emergency.

Emergency status must not automatically authorize:

- DELETE_REQUEST.
- DELETE_EXECUTE.
- RESTORE.
- Privilege or permission expansion.
- Security Controller policy changes.
- Any other operation that requires ordinary or enhanced authorization.

Emergency protective actions must be limited in scope and duration, recorded in the audit trail, and subjected to post-incident review. The conditions for triggering, ending, and reviewing emergency mode, including who may release a protective hold, require a separately approved detailed policy.

## 11. Audit Requirements

The system must maintain traceability across:

- Requesting actor.
- Active role.
- Requested permission.
- Target and access scope.
- Purpose.
- Authorization decision.
- Authorization constraints.
- Session authorization identifier and expiry, where applicable.
- Governance review and human approval records for policy changes.
- Emergency trigger, protective action, and post-incident review, where applicable.
- Executing component.
- Execution-time revalidation result.
- Execution outcome.
- Revocation or failure events.

Authorization decisions and execution outcomes must remain separate audit events.

Audit access and modification must follow independent access-control rules. Failure to persist mandatory audit records must prevent high-risk operations in accordance with the applicable audit policy.

## 12. Remaining Technical Decisions

The six governance questions previously identified have been resolved as policy directions in this specification. The following implementation details remain open and must not be silently assumed:

1. Exact duration, renewal, and revocation mechanics for limited OWNER session authorizations.
2. Which high-risk operation classes require a second independent human, rather than a separately controlled technical executor.
3. The technical implementation, membership, and deployment boundary of the GOVERNANCE_AUTHORITY.
4. Emergency trigger conditions, maximum duration, release authority, and post-incident review deadlines.
5. Concurrency handling when role revocation or permission withdrawal occurs at the same time as execution.
6. The precise method for proving that execution-time authorization revalidation is current and cannot be bypassed by a stale or replayed approval.

No unresolved implementation detail may weaken the approved governance decisions or be treated as implicitly approved.

## 13. Implementation Approval Gate

Implementation must not begin until:

- This responsibility separation and its six governance decisions are reviewed and approved.
- The existing role matrix is reconciled with this specification.
- Authorization and execution interfaces are reviewed.
- High-risk operation controls are resolved.
- Session authorization constraints are specified.
- Governance Authority responsibilities and approval workflow are defined.
- Emergency protective controls are specified.
- Revocation and execution-time revalidation behavior is defined.
- Audit requirements are reconciled.
- The user explicitly approves implementation.

## 14. Final Governance Requirement

No actor, role, internal service, or execution component may independently grant itself authority.

The Security Controller remains the sole final authorization authority for protected Memory System operations.

The GOVERNANCE_AUTHORITY provides independent governance review for Security Controller policy changes, with the human owner retaining mandatory final approval for important changes.

The Memory Governance Controller must execute only operations that have been explicitly approved and remain valid at execution time. Emergency procedures may support protective containment only and must not bypass authorization requirements.

Astra must preserve the separation between requesting, authorizing, governing policy changes, and executing throughout the entire Memory System lifecycle.
## Integrated Clarification: Separation by Actual Responsible Actor

The requester/executor separation requirement applies to the actual responsible actor and control boundary, not merely to the role names or technical labels presented in a request.

1. A single human or service principal must not satisfy both requester and executor responsibilities for the same high-risk operation by switching roles, accounts, aliases, sessions, or component names.
2. A technical executor may be treated as independent only when its identity, control boundary, authorization constraints, and execution evidence can be independently verified and audited.
3. A component that merely forwards, prepares, or coordinates a request must preserve the original requester's identity and responsibility. Forwarding does not create a new independent requester.
4. The MEMORY_GOVERNANCE_CONTROLLER is an execution/coordination component and must not convert its execution role into independent request eligibility or final authorization authority.
5. The SECURITY_CONTROLLER remains the final authorization authority and receives no execution authority merely by issuing an approval.
6. If actual-actor independence cannot be established, the operation must be DENIED or INDETERMINATE and must not execute.

The common high-risk baseline includes DELETE_EXECUTE, RESTORE, VERIFY status changes, SHARE grants or scope changes, BACKUP, AUDIT_READ, bulk memory modifications, and security-policy changes. This baseline does not itself determine whether a second human approval is required for a particular operation.

These clarifications do not select the concrete technical mechanism for proving independent control. That mechanism remains an implementation decision requiring separate review and approval.
