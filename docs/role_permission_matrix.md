# Role-to-Permission Matrix

Version: 1.2  
Status: Proposed — Approval Required  
Date: 2027-01-01

## 1. Purpose

This document defines the relationship between Astra Memory System roles and canonical permission categories.

The matrix distinguishes permission request eligibility from final authorization and operation execution.

A role or permission assignment does not automatically grant execution authority. The Security Controller remains the sole final authorization authority for protected Memory System operations.

This document must be interpreted together with:

- `access_permission_role_mapping_contract.md`
- `role_authorization_execution_separation_specification.md`
- `authorization_policy_evaluation_specification.md`
- `unified_permission_taxonomy_mapping_specification.md`
- `security_controller_interface_contract.md`

This document does not authorize implementation, permission grants, database migrations, or destructive operations.

## 2. Permission Mapping

The canonical permission categories are:

- READ
- CREATE
- UPDATE
- REVIEW
- VERIFY
- ARCHIVE
- SHARE
- DELETE_REQUEST
- DELETE_EXECUTE
- BACKUP
- RESTORE
- AUDIT_READ

The following terms describe request eligibility:

- **Conditional:** The role may submit a request when the target, purpose, scope, evidence, and applicable policy conditions are satisfied.
- **Restricted:** The role may submit a request only under explicitly defined conditions and additional authorization controls.
- **Not permitted:** The role has no default eligibility to request the operation under this matrix.
- **Policy-governed:** The Security Controller evaluates the request under applicable policy. This designation does not grant automatic permission.
- **Governance-only:** The role may participate in governance review but receives no corresponding Memory System operation permission.

### 2.1 Role-to-Permission Request Matrix

| Role | READ | CREATE | UPDATE | REVIEW | VERIFY | ARCHIVE | SHARE | DELETE_REQUEST | DELETE_EXECUTE | BACKUP | RESTORE | AUDIT_READ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| OWNER | Conditional | Conditional | Conditional | Restricted | Restricted | Not permitted | Conditional | Conditional | Not permitted | Not permitted | Restricted | Not permitted |
| AUTHORIZED_RECIPIENT | Conditional | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted | Restricted | Not permitted | Not permitted | Not permitted | Not permitted |
| ASTRA_INTERNAL_SERVICE | Conditional | Conditional | Conditional | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted |
| MEMORY_REVIEWER | Restricted | Not permitted | Not permitted | Conditional | Restricted | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted |
| MEMORY_GOVERNANCE_CONTROLLER | Restricted | Conditional | Conditional | Conditional | Conditional | Conditional | Conditional | Conditional | Conditional | Conditional | Conditional | Conditional |
| SECURITY_CONTROLLER | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed |
| GOVERNANCE_AUTHORITY | Governance-only | Governance-only | Governance-only | Governance-only | Governance-only | Governance-only | Governance-only | Governance-only | Governance-only | Governance-only | Governance-only | Governance-only |

**Important:** The table defines request eligibility, not automatic authorization. A `Conditional`, `Restricted`, or `Policy-governed` entry never bypasses Security Controller evaluation.

`GOVERNANCE_AUTHORITY` is included to represent independent policy governance. Its governance responsibilities do not create Memory System permissions.

## 3. Role-Specific Restrictions

### 3.1 OWNER

The OWNER may:

- Request access to their own PRIVATE memories.
- Request CREATE and UPDATE operations within approved boundaries.
- Request memory sharing.
- Submit DELETE_REQUEST.
- Request other operations where explicitly permitted by policy.
- Use a limited session authorization for eligible low-risk operations when issued by the Security Controller, excluding DELETE_REQUEST, DELETE_EXECUTE, RESTORE, SHARE, VERIFY, and other designated high-risk operations.

The OWNER may not:

- Directly approve their own authorization request.
- Execute DELETE_EXECUTE solely because they own the memory.
- Use low-risk session authorization for DELETE_REQUEST, DELETE_EXECUTE, RESTORE, SHARE, VERIFY, or other designated high-risk operations.
- Override Security Controller decisions.
- Bypass audit or recovery requirements.
- Expand, transfer, or independently renew session permissions.

A limited session authorization must specify:

1. Permitted memory targets.
2. Permitted operations.
3. Authorized purpose.
4. Expiry.
5. Applicable restrictions.

The session must be invalidated when the relevant role is revoked, permission is withdrawn, or the session expires.

All operations performed under the session must be audited.

The OWNER session mechanism does not replace the Security Controller as the final authorization authority.

### 3.2 AUTHORIZED_RECIPIENT

The AUTHORIZED_RECIPIENT may:

- Request READ access to memories explicitly shared with that recipient.
- Submit DELETE_REQUEST only where separately permitted by policy.

The recipient may not:

- Expand their own sharing scope.
- Grant permissions to additional recipients.
- Modify, verify, archive, or delete shared memory without separate authorization.
- Treat shared access as ownership.

### 3.3 ASTRA_INTERNAL_SERVICE

An ASTRA_INTERNAL_SERVICE may:

- Request operations required for an explicitly approved internal purpose.
- Perform only operations allowed by its assigned role and valid authorization.

It may not:

- Assume access to PRIVATE or SHARED memory.
- Approve its own requests.
- Expand its own service permissions.
- Treat internal identity as unrestricted trust.

### 3.4 MEMORY_REVIEWER

A MEMORY_REVIEWER may:

- Request REVIEW access to eligible PENDING_REVIEW memories.
- Submit review findings and supporting evidence.
- Submit a VERIFY request when separately authorized and when sufficient supporting evidence is provided.

The reviewer may not:

- Treat REVIEW access as automatic verification authority.
- Treat a review finding or VERIFY request as completed verification.
- Modify unrelated memory records.
- Bypass evidence requirements.
- Approve their own privileged verification requests.

A VERIFY request remains subject to Security Controller authorization and separately defined verification controls.

The reviewer's submission does not determine the verification outcome.

### 3.5 MEMORY_GOVERNANCE_CONTROLLER

The MEMORY_GOVERNANCE_CONTROLLER is responsible for executing approved Memory System operations.

It may:

- Validate approved authorization constraints.
- Execute operations after receiving valid approval.
- Reject requests that do not match approved constraints.
- Revalidate current authorization and role status immediately before execution.
- Record execution outcomes.
- Stop execution when authorization becomes invalid.
- Apply narrowly scoped emergency protective controls where explicitly permitted by an approved emergency policy.

It may not:

- Make final operation-level authorization decisions.
- Approve its own requests.
- Change approved targets, scopes, purposes, or operations.
- Convert DENIED or INDETERMINATE into APPROVED.
- Execute operations without valid authorization.
- Bypass deletion, audit, or recovery controls.
- Treat an emergency condition as authorization for deletion, restoration, privilege expansion, or security-policy changes.

### 3.6 SECURITY_CONTROLLER

The SECURITY_CONTROLLER is the sole final authorization authority for protected Memory System operations.

It is responsible for:

- Validating actor identity and role eligibility.
- Evaluating permissions and access scopes.
- Evaluating target and purpose restrictions.
- Applying memory lifecycle and verification policies.
- Returning APPROVED, DENIED, or INDETERMINATE.
- Defining approved operation constraints.
- Recording authorization decisions.
- Revoking authorization when required.
- Issuing and invalidating limited OWNER session authorizations within approved policy.

The Security Controller must not use its privileged status to bypass governance controls.

Changes to Security Controller policies require independent governance review. Important policy changes also require the human OWNER's final approval.

The Security Controller must not unilaterally expand its own authority.

### 3.7 GOVERNANCE_AUTHORITY

The GOVERNANCE_AUTHORITY is a separate logical component responsible for independent governance review of Security Controller authorization-policy changes.

It may:

- Independently review proposed privileged policy changes.
- Evaluate the security impact and scope of proposed changes.
- Record governance review findings and decisions.
- Submit important policy changes for the human OWNER's final approval.
- Preserve traceability between proposals, independent reviews, human approvals, and resulting policy changes.

It may not:

- Make final authorization decisions for individual Memory System operations.
- Grant itself Memory System permissions.
- Execute Memory System operations.
- Replace the Security Controller's operation-level authorization responsibility.
- Unilaterally make a proposed policy change effective.

Its technical implementation, membership, deployment boundary, and detailed approval workflow remain subject to separate design review.

## 4. Authorization Evaluation Sequence

Every protected operation must undergo the following logical checks:

1. Identify and authenticate the requesting actor.
2. Verify assigned and currently valid roles.
3. Evaluate permission eligibility under the applicable role.
4. Evaluate target, access scope, purpose, and evidence requirements.
5. Submit the request to the Security Controller for final authorization.
6. Preserve the approved operation constraints.
7. Verify that the execution request matches the approved constraints.
8. Revalidate authorization, current role, permission, session validity, and revocation status immediately before execution.
9. Execute only when all required checks succeed.
10. Record the execution outcome separately from the authorization decision.

DENIED and INDETERMINATE decisions prohibit execution.

Any mismatch, revocation, expiry, invalidation, or uncertainty must stop execution.

A previous approval does not override a later role revocation, permission withdrawal, session expiry, or authorization invalidation.

## 5. Responsibility Separation

### 5.1 Responsibility Categories

| Responsibility | Meaning | Authority |
|---|---|---|
| Permission Request | Submit an operation for authorization | Eligible requester |
| Authorization Decision | Approve, deny, or return an indeterminate result | Security Controller |
| Operation Execution | Perform an approved operation | Authorized executor |
| Policy Governance Review | Independently review proposed Security Controller policy changes | GOVERNANCE_AUTHORITY |
| Important Policy Approval | Provide mandatory final approval for important policy changes | Human OWNER |

### 5.2 High-Risk Operation Separation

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

The requirement for distinct requester and executor responsibilities is mandatory.

The technical mechanism used to enforce this separation remains subject to separate implementation review. It may involve two independent human actors or a separately controlled technical execution component, depending on the operation class and approved security design.

No implementation mechanism may eliminate the requirement for distinct requester and executor responsibilities.

No OWNER low-risk session authorization may be used for high-risk operations.

### 5.3 Execution Eligibility Matrix

| Role | Final Operation Authorization | Execution Eligibility |
|---|---|---|
| OWNER | No | Eligible low-risk session operations only, within approved constraints |
| AUTHORIZED_RECIPIENT | No | No direct privileged execution |
| ASTRA_INTERNAL_SERVICE | No | Only within valid approved authorization |
| MEMORY_REVIEWER | No | Only within valid approved authorization |
| MEMORY_GOVERNANCE_CONTROLLER | No | Approved operations and explicitly permitted protective containment |
| SECURITY_CONTROLLER | Yes | No automatic execution authority |
| GOVERNANCE_AUTHORITY | No | No Memory System operation execution |

The execution eligibility column does not grant unrestricted operation rights.

All execution remains subject to canonical permission eligibility, approved target, scope, purpose, authorization validity, and applicable security policy.

## 6. Multiple Role Handling

An actor may hold multiple conceptual roles, but permissions must not be automatically combined.

For each request:

1. Identify the actor.
2. Identify the role under which the request is made.
3. Validate the role assignment.
4. Evaluate the permission under that role.
5. Apply all relevant restrictions.
6. Submit the request to the Security Controller.

Where role conflicts exist, the more restrictive applicable policy prevails unless a separately approved policy explicitly defines otherwise.

Role revocation and permission withdrawal must be reflected in execution-time revalidation, including for previously approved but not yet executed operations.

## 7. Emergency Protective Procedure

A narrowly scoped emergency procedure may be used to contain imminent security or data-integrity risks.

Permitted protective actions may include:

- Temporarily pausing suspicious operations.
- Temporarily blocking risky session permissions.
- Temporarily suspending external sharing.
- Freezing data-changing operations.
- Notifying the human OWNER.

Emergency status must not automatically authorize:

- DELETE_REQUEST.
- DELETE_EXECUTE.
- RESTORE.
- Privilege or permission expansion.
- Security Controller policy changes.
- Other operations requiring ordinary or enhanced authorization.

Emergency protective actions must be limited in scope and duration, recorded in the audit trail, and subjected to post-incident review.

Trigger conditions, release authority, maximum duration, and review deadlines require a separately approved detailed policy.

## 8. Audit Requirements

The system must maintain traceability across:

- Requesting actor.
- Active role.
- Requested permission.
- Target and access scope.
- Purpose and supporting evidence, where applicable.
- Authorization decision.
- Approved authorization constraints.
- Session authorization identifier and expiry, where applicable.
- Governance review and human approval records for policy changes.
- Emergency trigger and protective actions, where applicable.
- Executing component.
- Execution-time revalidation result.
- Execution outcome.
- Revocation and failure events.

Authorization decisions and execution outcomes must remain separate audit events.

Audit access and modification must follow independent access-control rules.

Failure to persist mandatory audit records must prevent high-risk operations in accordance with the applicable audit policy.

## 9. Resolved Governance Decisions

The following policy directions are established and must not remain listed as undecided permissions:

1. OWNER may use limited Security Controller-issued session authorization for eligible low-risk operations.
2. High-risk requester and executor responsibilities must be distinct.
3. MEMORY_REVIEWER may submit separately authorized VERIFY requests with sufficient supporting evidence.
4. Security Controller policy changes require independent governance review, with mandatory human OWNER final approval for important changes.
5. Emergency procedures permit narrowly scoped protective containment only.
6. Authorization, current role, permission, and session validity must be revalidated immediately before execution.

These decisions do not eliminate the need for separate technical design and implementation approval.

## 10. Remaining Open Decisions

The following implementation details remain unresolved:

1. Which internal services may request CREATE and UPDATE operations, and under what service-specific restrictions.
2. Exact duration, renewal, and revocation mechanics for limited OWNER session authorizations.
3. Which high-risk operation classes require a second independent human rather than a separately controlled technical executor.
4. The technical implementation, membership, and deployment boundary of GOVERNANCE_AUTHORITY.
5. Emergency trigger conditions, maximum duration, release authority, and post-incident review deadlines.
6. Concurrency handling when role revocation or permission withdrawal occurs at the same time as execution.
7. The precise method for proving that execution-time authorization revalidation is current and cannot be bypassed by stale or replayed approval.
8. Detailed independent audit access and separation controls.
9. Any additional permission categories or service-specific permissions required by future approved designs.

No unresolved implementation detail may weaken the approved governance decisions or be treated as implicitly approved.

## 11. Implementation Gate

This matrix defines a proposed logical authorization model.

Implementation must not begin until:

- This matrix is reviewed and explicitly approved.
- Its role definitions are reconciled with the role authorization and execution separation specification.
- Canonical permission taxonomy alignment is confirmed.
- High-risk operation controls are resolved.
- Session authorization constraints are specified.
- Governance Authority responsibilities and approval workflow are defined.
- Emergency protective controls are specified.
- Revocation and execution-time revalidation behavior is defined.
- Audit requirements are reconciled.
- The human OWNER explicitly approves implementation.

This document does not authorize permission grants, code changes, database migrations, or destructive operations.

## 12. Final Governance Requirement

No actor, role, internal service, or execution component may independently grant itself authority.

The Security Controller remains the sole final authorization authority for protected Memory System operations.

The GOVERNANCE_AUTHORITY provides independent governance review for Security Controller policy changes, with mandatory human OWNER final approval for important changes.

The Memory Governance Controller must execute only operations that have been explicitly approved and remain valid at execution time.

Emergency procedures may support protective containment only and must not bypass authorization requirements.

Astra must preserve the separation between requesting, authorizing, governing policy changes, and executing throughout the entire Memory System lifecycle.
## 13. Integrated Role, Scope, and Responsibility Clarifications

This section clarifies the interpretation of the existing matrix. It does not grant new permissions or authorize implementation.

### 13.1 Request Eligibility Is Not Execution Authority

The request-eligibility matrix must not be interpreted as an execution-permission matrix. A role's ability to submit or coordinate a request does not itself authorize execution.

- The SECURITY_CONTROLLER is the final authorization authority. Its authority to decide does not make it an ordinary requester or executor of memory operations.
- The MEMORY_GOVERNANCE_CONTROLLER is primarily an execution and coordination component. It must act on an authorization request from the original responsible requester or preserve that requester's identity and responsibility when forwarding a request. It does not acquire independent requester eligibility merely by preparing or transmitting the request.
- Any existing matrix entry that appears to give either controller blanket request eligibility must be interpreted subject to these restrictions. A future change to the underlying permission taxonomy or request eligibility requires separate approval.

### 13.2 Access-Scope Boundaries

Role eligibility is always bounded by the target's access scope:

- OWNER: only the OWNER's own PRIVATE targets, except where a separate, explicit sharing or governance rule applies.
- AUTHORIZED_RECIPIENT: only the exact targets and operations explicitly shared with that recipient, for the duration and conditions of the share. Shared access does not confer ownership or authority over the original memory.
- ASTRA_INTERNAL_SERVICE: only explicitly designated ASTRA_INTERNAL targets and approved service purposes. It has no implied access to PRIVATE or SHARED targets.
- MEMORY_REVIEWER: only explicitly designated review targets and the approved review purpose; review access does not grant general READ or VERIFY authority.
- MEMORY_GOVERNANCE_CONTROLLER: only the targets and operations covered by a valid authorization and its execution responsibilities.
- SECURITY_CONTROLLER: no default access to ordinary memory bodies. It may receive only the minimum decision-relevant metadata permitted by a separately defined interface and policy.
- GOVERNANCE_AUTHORITY: no ordinary memory access or Memory System execution authority.

### 13.3 Shared-Access Removal Is Not Memory Deletion

An AUTHORIZED_RECIPIENT's request to stop or remove their own shared access must not be interpreted as a request to delete, archive, or alter the original memory. The existing DELETE_REQUEST entry does not independently establish a new shared-access-removal permission. The operation type and authorization path for shared-access removal require explicit definition before implementation.

### 13.4 Actual-Actor Separation for High-Risk Operations

For high-risk operations, requester/executor separation is evaluated using the actual responsible actor and independently controlled execution boundary, not merely role names, service labels, or account aliases. Holding multiple roles does not establish independence. If independence cannot be verified, the result must be DENIED or INDETERMINATE and execution is prohibited.

### 13.5 Unified High-Risk Classification

The shared baseline for enhanced controls includes DELETE_EXECUTE, RESTORE, VERIFY status changes, SHARE grants or scope changes, BACKUP, AUDIT_READ, bulk memory modifications, and security-policy changes. Read-only access to audit data remains subject to its own least-privilege controls. This classification does not by itself settle whether a second human approval is required for any particular operation.

No clarification in this section overrides the Security Controller's final authorization authority, execution-time revalidation, mandatory audit controls, or any other previously approved governance requirement.
