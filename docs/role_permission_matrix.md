# Role-to-Permission Matrix

Version: 1.0  
Status: Proposed — Approval Required

## 1. Purpose

This document defines the proposed mapping between Astra Memory System roles and permission categories.

The matrix defines which operations a role may request under specified conditions. It does not automatically grant execution authority. The Security Controller remains the sole final authorization authority.

## 2. Permission Mapping

The terms in this matrix have the following meanings:

- **Conditional:** The role may request the operation when the target, purpose, scope, and applicable policy checks are satisfied.
- **Restricted:** The role may request the operation only for an explicitly authorized purpose and target.
- **Not permitted:** The role has no default authority to request this operation under this matrix.
- **Policy-governed:** The Security Controller evaluates the request under applicable policy; the role does not gain an automatic grant.

| Role | READ | CREATE | UPDATE | REVIEW | VERIFY | SHARE | DELETE_REQUEST | DELETE_EXECUTE | RESTORE |
|---|---|---|---|---|---|---|---|---|---|
| OWNER | Conditional | Conditional | Conditional | Restricted | Restricted | Conditional | Conditional | Not permitted | Restricted |
| AUTHORIZED_RECIPIENT | Conditional | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted | Restricted | Not permitted | Not permitted |
| ASTRA_INTERNAL_SERVICE | Conditional | Conditional | Conditional | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted | Not permitted |
| MEMORY_REVIEWER | Restricted | Not permitted | Not permitted | Conditional | Restricted | Not permitted | Not permitted | Not permitted | Not permitted |
| MEMORY_GOVERNANCE_CONTROLLER | Restricted | Conditional | Conditional | Conditional | Conditional | Conditional | Conditional | Conditional | Conditional |
| SECURITY_CONTROLLER | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed | Policy-governed |

No matrix entry overrides the requirement for final Security Controller authorization.

## 3. Role-Specific Restrictions

### OWNER

- May request access to their own PRIVATE memories, subject to identity, ownership, and policy validation.
- SHARED scope requires separate recipient and scope validation.
- Deletion request and deletion execution remain separate operations.
- Ownership alone does not bypass Security Controller authorization.

### AUTHORIZED_RECIPIENT

- May request READ access only to memories explicitly shared with that recipient.
- Sharing does not grant modification, verification, or deletion authority.
- DELETE_REQUEST is restricted to cases explicitly permitted by policy and does not authorize execution.

### ASTRA_INTERNAL_SERVICE

- May request only the memory operations required for an explicitly authorized internal purpose.
- Internal service status does not grant automatic access to PRIVATE or SHARED memories.
- Service identity, target, purpose, and scope must be validated.

### MEMORY_REVIEWER

- May request access to PENDING_REVIEW memories only for an authorized review purpose.
- Review activity and final verification-state changes are separate.
- VERIFY requests require a separate authorization decision and applicable evidence.

### MEMORY_GOVERNANCE_CONTROLLER

- Executes and manages memory operations that have been approved.
- Cannot approve its own requests or expand an authorization.
- Must enforce the approved actor, operation, target, scope, and validity period.

### SECURITY_CONTROLLER

- Is the sole final authorization authority.
- Must evaluate requests under the applicable security policy.
- Must not bypass authorization controls merely because an operation is associated with its own role.
- Any privileged policy-management actions require explicit governance and audit controls.

## 4. Authorization Evaluation Sequence

Every request must undergo the following logical checks:

1. Identify and authenticate the requesting actor.
2. Verify the actor's assigned and currently valid role or roles.
3. Evaluate the requested permission, target, access scope, and purpose.
4. Submit the request to the Security Controller for a final decision.
5. Permit execution only when the decision is APPROVED and the execution request exactly matches the approved constraints.

DENIED and INDETERMINATE decisions prohibit execution.

## 5. Conflict and Exception Handling

- Multiple roles do not automatically result in the union of all associated permissions.
- Conflicting permissions must be resolved using the more restrictive applicable policy unless an explicitly approved policy defines otherwise.
- Unknown roles, permissions, targets, or scopes are denied by default.
- Revoked roles or authorizations cannot be used for subsequent requests.
- Any operation outside the approved target, scope, purpose, or validity period requires a new authorization.
- Operations subject to audit must record both the authorization decision and the execution outcome.

## 6. Open Decisions

The following issues require separate approval before implementation:

1. Whether an OWNER reading their own PRIVATE memory requires authorization for every operation or may use a policy-bounded session authorization.
2. Which internal services may request CREATE and UPDATE operations.
3. Whether MEMORY_REVIEWER may receive any VERIFY authority or may only submit review outcomes.
4. How permissions should be resolved when one actor holds multiple roles.
5. What governance and independent audit controls apply to privileged Security Controller policy-management actions.

## 7. Implementation Gate

This matrix is a proposed logical authorization model. It does not authorize permission grants, code changes, database migrations, or destructive operations.

Technical implementation requires separate design review, resolution of applicable open decisions, and explicit approval.
