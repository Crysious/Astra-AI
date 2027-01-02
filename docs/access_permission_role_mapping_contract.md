# Access Permission and Role Mapping Contract

Version: 1.2  
Status: Proposed — Approval Required  
Document Type: Authorization Architecture Contract

## 1. Purpose

This document defines the logical relationship between actors, roles, permissions, and access scopes within Astra's Memory System.

Its purpose is to prevent unauthorized memory access, modification, disclosure, verification, restoration, and deletion.

This contract establishes the foundational role and permission model used by the Security Controller and related authorization components.

It must remain consistent with:

- `docs/role_permission_matrix.md`
- `docs/role_authorization_execution_separation_specification.md`
- `docs/unified_permission_taxonomy_mapping_specification.md`
- `docs/security_controller_interface_contract.md`

## 2. Fundamental Authorization Principles

Astra's authorization architecture must follow these principles:

- Every operation must identify its requesting actor.
- Every actor must have an explicitly assigned and verifiable role.
- Roles do not automatically grant unrestricted permissions.
- Access scope and operation permission must be evaluated independently.
- The Security Controller remains the sole final authorization authority for Memory System operations.
- Governance review does not replace Security Controller authorization.
- Authorization to request an operation does not automatically authorize its execution.
- Unknown actors, roles, permissions, or scopes must be denied by default.
- Authorization must be revalidated immediately before execution.
- Uncertain authorization or validation results must fail closed.
- All required authorization and execution events must be auditable.

## 3. Logical Role Definitions

The following roles are conceptual definitions for the authorization architecture. They do not represent existing implemented accounts or services.

| Role | Responsibility |
|---|---|
| OWNER | User who owns the relevant personal memory |
| AUTHORIZED_RECIPIENT | Explicitly designated recipient of shared memory |
| ASTRA_INTERNAL_SERVICE | Authorized internal Astra service |
| MEMORY_REVIEWER | Reviews memories pending review and may submit separately authorized verification requests |
| MEMORY_GOVERNANCE_CONTROLLER | Executes and manages approved memory operations within its assigned authority |
| SECURITY_CONTROLLER | Sole final authority for Memory System operation authorization |
| GOVERNANCE_AUTHORITY | Independently reviews Security Controller policy changes |

### 3.1 OWNER

- Owns the relevant personal memory.
- May submit permitted operation requests.
- May receive limited session-based authorization for eligible low-risk operations.
- Does not automatically possess unrestricted execution authority.
- Cannot use limited session authorization to bypass high-risk operation controls.

### 3.2 AUTHORIZED_RECIPIENT

- Receives access only to explicitly shared memories.
- Must be individually identifiable and authorized.
- May perform only operations explicitly permitted for the relevant shared scope.
- Does not acquire ownership or unrestricted modification rights.

### 3.3 ASTRA_INTERNAL_SERVICE

- Performs explicitly authorized internal operations.
- Must identify its service identity and assigned role.
- Internal service status does not grant unrestricted access to PRIVATE or SHARED memories.
- Must remain subject to Security Controller authorization.

### 3.4 MEMORY_REVIEWER

- Reviews designated memories pending review.
- May submit a VERIFY request only when separately authorized and supported by sufficient evidence.
- Review findings and evidence do not independently grant verification authority.
- Cannot independently determine or approve the final verification outcome.

### 3.5 MEMORY_GOVERNANCE_CONTROLLER

- Executes approved memory operations within its assigned operational scope.
- Must verify that the required authorization exists before execution.
- Cannot independently expand its own permissions.
- Cannot override a Security Controller denial or an invalidated authorization.

### 3.6 SECURITY_CONTROLLER

- Evaluates authorization requests.
- Issues final authorization decisions for Memory System operations.
- Validates actor, role, permission, target, scope, purpose, and relevant restrictions.
- Revalidates authorization immediately before execution.
- Must fail closed when authorization cannot be reliably established.
- Cannot unilaterally expand its own authority or security policy.

### 3.7 GOVERNANCE_AUTHORITY

- Independently reviews proposed Security Controller policy changes.
- Must be logically separate from the Security Controller.
- Does not receive Memory System operation permissions merely by holding this governance role.
- Does not replace the Security Controller as the final authorization authority for Memory System operations.
- Important policy changes require mandatory final approval by the human OWNER.
- Its implementation, membership, and review workflow remain subject to separate technical decisions.

## 4. Access Scope Mapping

Access scope and operation permission must always be evaluated independently.

### 4.1 PRIVATE

- Access is limited to an authorized owner context.
- It must not be automatically disclosed to another user or internal service.
- Each operation requires applicable Security Controller authorization.
- Ownership alone does not bypass operation-specific restrictions.

### 4.2 SHARED

- Access is limited to explicitly designated AUTHORIZED_RECIPIENT actors.
- Recipient identity, sharing scope, and permitted operations must be checked independently.
- Sharing does not automatically grant modification, verification, restoration, or deletion permission.
- Sharing must not be extended to additional recipients without authorization.

### 4.3 ASTRA_INTERNAL

- Access is limited to explicitly authorized Astra internal services.
- Internal service status does not automatically grant access to PRIVATE or SHARED memories.
- Each internal operation remains subject to role, permission, target, and scope validation.

## 5. Canonical Permission Categories

The authorization model uses the following twelve canonical permission categories:

| Permission | Meaning |
|---|---|
| READ | Read memory |
| CREATE | Create memory |
| UPDATE | Modify memory |
| REVIEW | Review memory pending review |
| VERIFY | Perform an authorized verification operation |
| ARCHIVE | Archive memory |
| SHARE | Set or change sharing scope |
| DELETE_REQUEST | Request deletion |
| DELETE_EXECUTE | Execute an approved deletion |
| BACKUP | Perform only explicitly authorized backup operations |
| RESTORE | Restore from backup |
| AUDIT_READ | Read authorized audit records |

These permission names define operation categories. They do not independently grant authorization.

Each permission must be evaluated together with:

- Requesting actor
- Current role assignment
- Target memory or resource
- Access scope
- Operation purpose
- Current authorization policy
- Applicable risk classification
- Required evidence and approval references

The canonical permission taxonomy must remain consistent with `docs/unified_permission_taxonomy_mapping_specification.md`.

## 6. Special Restrictions

### 6.1 PENDING_REVIEW

- PENDING_REVIEW memories must not be accessed through ordinary READ permission.
- REVIEW is limited to explicitly authorized review purposes and targets.
- Review access must not be interpreted as unrestricted access to all memory content.

### 6.2 Verification

- VERIFY is a controlled operation.
- MEMORY_REVIEWER may submit a verification request only when separately authorized and supported by sufficient evidence.
- A reviewer's findings do not constitute final verification approval.
- The Security Controller retains final authorization authority.
- Verification execution must follow the applicable verification controls and audit requirements.

### 6.3 Deletion

- DELETE_REQUEST and DELETE_EXECUTE are separate permissions.
- A deletion request does not authorize deletion execution.
- DELETE_EXECUTE requires independent authorization and all applicable high-risk safeguards.
- No role may bypass the established deletion governance or audit requirements.

### 6.4 Backup and Restoration

- BACKUP and RESTORE are separate permission categories.
- RESTORE is a high-risk operation and cannot be authorized through OWNER's limited low-risk session authorization.
- Restoration must not bypass existing deletion decisions, integrity controls, or HMAC-based deletion reconciliation.
- Restoration requires separate authorization and applicable execution safeguards.

### 6.5 Sharing

- SHARE requires explicit authorization.
- A sharing operation must identify the recipient, target, scope, and applicable duration or expiration policy.
- Existing sharing authorization must not be interpreted as permission to expand sharing to additional recipients.

### 6.6 Internal Access

- ASTRA_INTERNAL access does not automatically include PRIVATE or SHARED access.
- Internal services must operate only within explicitly assigned and authorized scopes.

## 7. OWNER Limited Session Authorization

The OWNER may receive limited session-based authorization for eligible low-risk operations.

This authorization must satisfy all of the following requirements:

- It must be explicitly issued by the Security Controller.
- It must identify the target memories or resources.
- It must specify the permitted operations.
- It must state the authorization purpose.
- It must include an expiration condition.
- It must remain subject to audit requirements.
- It must not permit privilege expansion.

Limited session authorization must not include high-risk operations, including:

- DELETE_REQUEST
- DELETE_EXECUTE
- RESTORE
- SHARE
- VERIFY
- Other operations classified as high-risk by the applicable security policy

The session becomes invalid when:

- The role is revoked.
- A relevant permission is withdrawn.
- The session expires.
- Its authorization is otherwise invalidated.

A previously approved operation must not execute using a session that is no longer valid.

## 8. High-Risk Operation Responsibility Separation

High-risk operations require separation between requesting and executing responsibilities.

Examples include:

- DELETE_EXECUTE
- RESTORE
- VERIFY
- SHARE
- BACKUP
- AUDIT_READ
- Security policy changes
- Bulk memory modifications

The requester and executor responsibilities must be distinct for these operations.

The requester must not directly execute the same high-risk operation under the same authorization.

The requester and executor responsibilities must remain distinct. The technical mechanism used to enforce this separation remains subject to separate implementation approval.

Low-risk operations do not require mandatory requester/executor separation unless the applicable policy specifies otherwise.

The following implementation details remain open for separate approval:

- Whether separation requires two different human actors.
- Whether an independently controlled technical executor can satisfy the separation requirement.
- How independence is verified and recorded.

## 9. Authorization Decision

The Security Controller makes the final authorization decision for every Memory System operation.

Possible decisions:

- APPROVED: Only the specifically approved operation may proceed.
- DENIED: Execution is prohibited.
- INDETERMINATE: Execution is prohibited until authorization can be reliably determined.

An approved authorization must be bound to its relevant actor, role, operation, target, scope, and purpose.

Execution must be rejected if any required attribute differs from the approved request.

### 9.1 Execution-Time Revalidation

Immediately before execution, the system must revalidate:

- Current actor identity.
- Current role assignment.
- Current permission status.
- Authorization validity.
- Session validity, where applicable.
- Target and scope consistency.
- Any applicable revocation or policy changes.

If a role is revoked, a permission is withdrawn, a session expires, or authorization is otherwise invalidated before execution, the pending operation must not proceed even if it was previously approved.

If validation is unavailable, incomplete, or uncertain, execution must fail closed.

## 10. Role Assignment and Revocation

- Roles must be assigned through an explicit registration and approval process.
- Role assignment and changes must be auditable.
- Role revocation must invalidate subsequent operations that depend on the revoked role.
- Unknown or unverifiable roles must be denied by default.
- A role change must not automatically expand existing authorization.
- Role and permission changes must be reflected in execution-time validation.
- Existing sessions must not retain authority after the relevant role or permission has been invalidated.

The actual identity-binding and role-management mechanisms remain subject to separate implementation approval.

## 11. Governance of Security Policy Changes

Security Controller policy changes must undergo independent governance review.

The Governance Authority must be logically separate from the Security Controller.

Important policy changes require:

1. A documented change proposal.
2. Independent Governance Authority review.
3. Human OWNER final approval.
4. Security Controller policy activation through an authorized process.
5. Auditable records of the proposal, review, approval, and activation.

The Security Controller must not unilaterally expand its own authority, weaken its mandatory controls, or bypass the independent review process.

Governance review does not grant the Governance Authority permission to authorize or execute ordinary Memory System operations.

## 12. Emergency Protective Procedure

A narrowly scoped emergency procedure may be used for protective actions when suspicious or potentially harmful activity is detected.

Permitted protective actions may include:

- Pausing suspicious operations.
- Temporarily blocking risky session permissions.
- Suspending external sharing.
- Freezing memory changes.
- Notifying the human OWNER.

Emergency protective authority does not automatically authorize:

- DELETE_REQUEST.
- DELETE_EXECUTE.
- RESTORE.
- Privilege expansion.
- Security policy changes.
- Bypassing mandatory authorization or audit controls.

Emergency actions must be recorded and followed by a post-incident review.

Trigger conditions, release authority, duration limits, and detailed implementation remain subject to separate approval.

## 13. Audit Requirements

The following activities must be auditable:

- Role assignment and revocation.
- Permission grant and withdrawal.
- Authorization approval, denial, and indeterminate outcomes.
- Execution-time revalidation results.
- Access-scope changes.
- Memory access where required by policy.
- Review and verification requests and outcomes.
- Archive operations.
- Sharing operations.
- Deletion requests and execution.
- Backup and restoration operations.
- Security policy changes and governance reviews.
- Emergency protective actions.

Audit records should include, subject to data-minimization requirements:

- Actor identity.
- Role.
- Permission.
- Target and scope.
- Authorization reference.
- Requester and executor identities where applicable.
- Decision and execution outcome.
- UTC timestamp.
- Correlation ID.
- Relevant policy or session reference.

Mandatory audit persistence failure must block high-risk operations. No silent bypass is permitted.

## 14. Open Technical Decisions

The following implementation details remain unresolved and require separate review and approval:

1. The actual association between roles and user or service identities.
2. The authority and workflow responsible for assigning and revoking roles.
3. Whether multiple roles may be held by one actor and how conflicts are resolved.
4. Shared-recipient identification and expiration policy.
5. Permission-cache behavior and revocation propagation.
6. Authentication between internal services.
7. Handling of existing sessions after role or permission changes.
8. The technical implementation, membership, and review workflow of GOVERNANCE_AUTHORITY.
9. Whether high-risk requester/executor separation requires two human actors or may use an independently controlled technical component.
10. Emergency protective procedure trigger, release, and duration rules.

The default role-to-permission mapping is defined in `docs/role_permission_matrix.md` and is not an unresolved decision in this contract.

## 15. Implementation Gate

This document defines the logical authorization model.

It does not authorize:

- Actual permission grants.
- Database schema changes.
- Database migrations.
- Production authorization changes.
- Implementation of deletion or restoration functionality.
- Automatic privilege expansion.
- Bypassing existing Security Controller controls.

All technical implementation must undergo separate review, testing, and explicit approval.

Any implementation must remain consistent with the approved Security Controller interface and related authorization specifications.
## Integrated Clarifications: Role Eligibility, Access Scope, and Shared Access

This section clarifies how role eligibility and access scopes interact. It does not grant permissions or authorize implementation.

### Role Eligibility and Scope Must Both Be Satisfied

A request is eligible only when both the role's approved request eligibility and the target's permitted access scope are satisfied. Neither a role assignment nor a scope label is sufficient by itself to authorize access.

- OWNER access is limited to the OWNER's own PRIVATE targets, subject to separately approved sharing and governance rules.
- AUTHORIZED_RECIPIENT access is limited to the exact targets, operations, purpose, and validity period explicitly granted through sharing. SHARED access does not transfer ownership or create permission to modify, verify, archive, delete, or reshare the original memory.
- ASTRA_INTERNAL_SERVICE access is limited to explicitly designated ASTRA_INTERNAL targets and approved service purposes. Internal identity does not imply access to PRIVATE or SHARED data.
- MEMORY_REVIEWER access is limited to explicitly designated review targets and purposes. REVIEW does not itself grant general READ or completed VERIFY authority.
- MEMORY_GOVERNANCE_CONTROLLER access is limited to the target and operation constraints of a valid authorization being executed or coordinated.
- SECURITY_CONTROLLER has no default access to ordinary memory content. Any decision-relevant metadata access must be separately specified, minimized, purpose-bound, and authorized; it must not be treated as general READ permission.
- GOVERNANCE_AUTHORITY has no default ordinary memory-content access and no Memory System operation execution authority.

### Controller Responsibilities

The SECURITY_CONTROLLER makes the final authorization decision. The MEMORY_GOVERNANCE_CONTROLLER coordinates and executes only within a valid decision and must preserve the identity and responsibility of the original requester. Neither component may expand the approved target, purpose, operation, or scope.

### Shared-Access Removal

Removal of an AUTHORIZED_RECIPIENT's own shared access is distinct from deletion or modification of the original memory. It must not be inferred from DELETE_REQUEST. A dedicated operation type, permission mapping, and audit treatment must be explicitly defined and approved before implementation.

### High-Risk Responsibility Separation

High-risk requester/executor separation is assessed against the actual responsible actor and the independently controlled execution boundary. Different role names or service aliases held or controlled by the same actor do not establish independence. Unverifiable separation requires DENIED or INDETERMINATE and prohibits execution.

The common enhanced-control baseline includes DELETE_EXECUTE, RESTORE, VERIFY status changes, SHARE grants or scope changes, BACKUP, AUDIT_READ, bulk memory modifications, and security-policy changes. Operation-specific approval requirements remain subject to separate policy decisions.
