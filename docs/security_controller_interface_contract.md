# ASTRA — Security Controller Interface Contract

Version: 1.1  
Status: Approved Interface Contract — Technical Details Pending  
Last Updated: 2027-01-01

## 1. Purpose and Scope

This document defines the logical interface contract between Astra's Security Controller and Memory System.

It establishes the information required for authorization requests, the decision outcomes returned by the Security Controller, execution constraints, and audit requirements.

This document is a logical interface contract. It does not yet prescribe a transport protocol, token format, cryptographic algorithm, or concrete software API.

The approved Stage 0 Policy Contract remains the governing policy baseline. If this document conflicts with the Stage 0 Policy Contract, the policy contract takes precedence.

## 2. Authority and Responsibilities

### 2.1 Security Controller

The Security Controller is the sole final authorization authority for protected Memory System operations.

It is responsible for:

- Evaluating the actor, requested operation, target, purpose, and applicable policy.
- Approving or denying the requested operation.
- Defining the exact scope of an approval.
- Defining the validity period of an approval.
- Providing an authorization reference that can be validated by the Memory System.

### 2.2 Memory Governance Controller

The Memory Governance Controller is responsible for:

- Preparing authorization requests.
- Sending requests to the Security Controller through an approved interface.
- Receiving and validating authorization decisions.
- Coordinating only the operations covered by a valid approval.
- Recording execution outcomes.

It must not independently grant permissions, modify an authorization decision, or expand an approved scope.

### 2.3 Memory Repository

The Memory Repository performs storage and retrieval operations only within the authorization and policy constraints enforced by the Memory System.

It must not treat possession of a memory identifier, database access, or an access-scope label as authorization.

### 2.4 Audit System

The Audit System records relevant authorization and execution events while minimizing retention of memory content and personal information.

## 3. Authorization Request Contract

An authorization request must contain sufficient information for the Security Controller to evaluate the requested operation.

The logical request fields are:

| Field | Requirement | Description |
|---|---|---|
| request_id | Required | Unique identifier for this authorization request |
| actor_id | Required | Identity of the requesting actor or component |
| operation | Required | Exact operation being requested |
| target_reference | Required when applicable | Identifier or bounded reference for the target |
| access_scope | Required when applicable | Requested scope: PRIVATE, SHARED, or ASTRA_INTERNAL |
| purpose | Required | Reason and intended purpose of the operation |
| permission | Required | Required permission category |
| requested_at | Required | Request timestamp in canonical UTC format |
| correlation_id | Required | Identifier linking related operations and events |

The request must not include memory body content unless it is strictly necessary for the Security Controller's decision and explicitly permitted by policy.

The request must not imply approval merely because it is well-formed or successfully delivered.

The Security Controller must independently validate the request and the actor's authority.

## 4. Authorization Decision Contract

The Security Controller must return one of the following logical outcomes:

- APPROVED: The requested operation is authorized within the explicitly approved scope and validity period.
- DENIED: The requested operation is not authorized.
- INDETERMINATE: The Security Controller cannot establish a trustworthy authorization decision.

DENIED and INDETERMINATE must both prevent the protected operation from proceeding.

An INDETERMINATE result must never be interpreted as approval or converted into an implicit fallback authorization.

### 4.1 Approval Information

An APPROVED response must provide sufficient information to validate and constrain execution.

The logical response fields are:

| Field | Requirement | Description |
|---|---|---|
| request_id | Required | Identifier of the request being decided |
| decision | Required | APPROVED, DENIED, or INDETERMINATE |
| authorization_reference | Required for APPROVED | Unique reference to the authorization decision |
| approved_operation | Required for APPROVED | Exact operation authorized |
| approved_scope | Required for APPROVED | Exact target and permitted scope |
| issued_at | Required | Decision issue time in UTC |
| expires_at | Required for APPROVED | Authorization expiration time in UTC |
| correlation_id | Required | Request correlation identifier |

A denial or indeterminate response should include a safe reason code where available. It must not expose protected policy details or sensitive information unnecessarily.

The exact response encoding, signature, and token representation remain subject to a separate technical decision.

## 5. Execution Enforcement

Before executing a protected operation, the Memory System must verify that:

1. The decision is APPROVED.
2. The authorization reference is valid and can be trusted.
3. The request identifier and correlation identifier match the operation.
4. The actor is the actor covered by the approval.
5. The operation matches the approved operation.
6. The target and scope are within the approved scope.
7. The authorization remains valid and has not expired, been revoked, or otherwise invalidated.
8. The actor's current role assignment and required permission remain valid.
9. The session remains valid, where session-based authorization applies.
10. All applicable Memory System policies and state-transition rules are satisfied.

These checks must be performed immediately before execution, not merely at initial approval. If a role is revoked, a permission is withdrawn, a session expires, or authorization is otherwise invalidated after approval but before execution, the pending operation must not proceed. If any current-state check is unavailable, incomplete, or uncertain, execution must fail closed.

An authorization decision must not be reused for a different actor, operation, target, purpose, or scope.

The Memory System must not expand, reinterpret, or transfer an approval.

If any required validation fails, the operation must be denied.

A valid authorization is necessary but does not override data-integrity rules, lifecycle restrictions, verification requirements, or other governing policies.

## 6. High-Risk Operations

Deletion, restoration, backup access, and other operations designated as high-risk must use their applicable dedicated governance procedures.

In particular:

- A deletion request does not itself authorize deletion execution.
- The Security Controller must provide final execution authorization for the approved deletion scope.
- A restoration approval must not bypass HMAC-based deletion reconciliation.
- Backup or recovery authorization must not permit disclosure or use beyond its approved purpose.
- Any operation affecting additional memories or shared data beyond the approved target requires a new authorization decision.

High-risk operations require separation between requesting and executing responsibilities. The requester must not directly execute the same high-risk operation under the same authorization.

This is a mandatory governance requirement, not an open policy decision. The technical mechanism remains open: separation may be enforced through two different human actors or an independently controlled technical executor, provided the independence can be verified and audited. Requester/executor separation does not by itself settle whether a separate approving actor is required.

## 7. Failure Handling and Default Deny

The Memory System must deny protected operations when:

- The authorization response is missing.
- The decision is DENIED or INDETERMINATE.
- The response is malformed or cannot be validated.
- The authorization reference is invalid.
- The approval is expired.
- The actor, operation, target, purpose, or scope does not match.
- The Security Controller is unavailable and no valid authorization can be established.
- The system cannot establish trustworthy time where time validation is required.

No production operation may rely on an implicit authorization fallback.

Failure handling must preserve existing data and must not leave partially completed protected operations. Where a database operation and its audit event are required to be atomic, both must commit together or both must roll back.

## 8. Audit Requirements

Relevant authorization and execution events must record, as applicable:

- Request identifier.
- Actor identifier.
- Requested operation.
- Target reference, minimized where necessary.
- Permission category and access scope.
- Purpose.
- Authorization decision.
- Authorization reference.
- UTC timestamps.
- Correlation identifier.
- Execution outcome.
- Safe failure or denial reason code.

Audit records must not unnecessarily retain memory body content, secrets, authorization tokens, or personal information.

Authorization events and execution events must be distinguishable. A successful authorization decision must not be recorded as proof that the requested operation was successfully executed.

Audit records must be protected against unauthorized modification or deletion.

## 9. Security Requirements

The implementation must preserve the following requirements:

- Default deny.
- Least privilege.
- Explicit operation and target scope.
- Actor and purpose validation.
- Authorization expiration and current validity validation.
- Execution-time revalidation of current role, permission, and session status.
- Mandatory separation of requester and executor responsibilities for high-risk operations.
- Protection against forged or altered authorization decisions.
- Protection against replay or unauthorized reuse.
- Fail-closed behavior when validation is unavailable.
- Separation of authorization from execution.
- Auditable decisions and outcomes.
- No permission escalation by Memory System components.

The concrete cryptographic and protocol mechanisms must be selected and reviewed before production implementation.

## 10. Open Technical Decisions

The following items remain unresolved and require separate technical review and approval:

1. Communication mechanism between the Security Controller and Memory System.
2. Authorization response authenticity and integrity mechanism, including signature or equivalent validation.
3. Token or authorization-reference format and whether a separate token is required.
4. Token storage, replay prevention, revocation, and reuse rules.
5. Authorization validity periods and clock-trust requirements.
6. Actor identity establishment and authentication.
7. Exact permission-to-operation mapping and access-scope enforcement rules.
8. Security Controller availability, timeout, retry, and recovery behavior.
9. The technical mechanism for enforcing high-risk requester/executor responsibility separation, including whether two different human actors or an independently controlled technical executor is appropriate.
10. Exact request and response serialization and version compatibility.

No implementation may silently assume that an unresolved decision has been approved.

## 11. Implementation Gate and Change Control

This contract defines the approved logical interface baseline, not proof of an implemented or operational authorization system.

Before implementation:

- Resolve the technical decisions required for the relevant implementation phase.
- Inspect existing code and database compatibility.
- Define positive, negative, expiry, scope-mismatch, replay, and failure-path tests.
- Confirm that test authorization fixtures cannot be enabled in production.
- Obtain approval for the implementation plan.

Changes to authorization semantics, approved scope, or final authority require explicit review and approval.

No database migration or destructive operation is authorized by approval of this interface contract.

## 12. Governing Principle

**The Security Controller decides. The Memory System enforces. The Audit System records.**

No Memory System component may independently grant, expand, or bypass a protected-operation authorization.

Project: Astra-AI  
Document: Security Controller Interface Contract  
Version: 1.1  
Status: Approved Interface Contract — Technical Details Pending  
Governing Policy: ASTRA — Memory System Stage 0 Policy Contract
## Integrated Interface Clarifications: Request Identity, Scope, and Execution Responsibility

The logical interface must preserve the distinction between the original requesting actor, the Security Controller's authorization decision, and the component that executes the approved operation.

### Request and Decision Context

The authorization request and its associated decision must make it possible to validate, as applicable:

- The original responsible requester and authenticated actor identity.
- The role under which request eligibility is claimed.
- The exact operation and permission category.
- The target reference and access scope.
- The stated purpose and required supporting evidence.
- The component proposing or coordinating execution, where distinct from the requester.
- The correlation between the request, authorization decision, execution attempt, and audit events.

A forwarding or coordinating component must not replace the original requester identity. The MEMORY_GOVERNANCE_CONTROLLER does not gain independent request eligibility or final authorization authority merely by preparing or transmitting a request.

### Scope and Data Minimization

The SECURITY_CONTROLLER has no default access to ordinary memory-body content. The interface should provide only the minimum decision-relevant metadata required by policy. Any metadata access must be purpose-bound, minimized, and separately specified; it must not be treated as general READ permission.

The interface must preserve the distinction between PRIVATE, SHARED, and ASTRA_INTERNAL targets and must not infer access from possession of a target reference or scope label.

### High-Risk Execution Responsibility

For high-risk operations, the interface and associated audit evidence must support verification that requester and executor responsibilities are held by distinct actual responsible actors or by an independently controlled technical execution component. Different role names, account aliases, or component labels alone are insufficient.

If independence cannot be established, authorization must be DENIED or INDETERMINATE and execution prohibited. The SECURITY_CONTROLLER's approval authority does not itself grant execution authority.

The common enhanced-control baseline includes DELETE_EXECUTE, RESTORE, VERIFY status changes, SHARE grants or scope changes, BACKUP, AUDIT_READ, bulk memory modifications, and security-policy changes. The specific technical proof mechanism, token fields, and transport representation remain open for separate technical review and approval.

Shared-access removal by a recipient is distinct from deletion of the original memory and must not be inferred from DELETE_REQUEST. Its operation and permission mapping require explicit definition before implementation.
