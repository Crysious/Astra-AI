# ASTRA — High-Risk Requester/Executor Independence Verification Specification

**Version:** 1.0  
**Status:** Approved Design Specification — Implementation Not Authorized  
**Scope:** Memory System and Security Controller  
**Date:** 2027-01-02

## 1. Purpose

This specification defines requirements for verifying that requester and executor responsibilities are genuinely independent for high-risk Memory System operations.

It is intended to prevent:

- One responsible actor from performing both requester and executor responsibilities merely by changing roles, accounts, aliases, sessions, or component labels.
- An execution component from falsely presenting itself as independent.
- An actor from unilaterally granting or expanding execution authority.
- An unverified technical executor from being treated as independent.
- Execution of an operation that differs from the operation approved by the Security Controller.

This specification defines verification requirements only. It does not assert that independence has already been technically implemented or proven, and it does not authorize implementation, permission grants, database migration, or operational changes.

## 2. Related Governance Documents

This specification complements:

- `security_controller_interface_contract.md`
- `role_authorization_execution_separation_specification.md`
- `authorization_policy_evaluation_specification.md`
- `authorization_execution_lifecycle_specification.md`
- `authorization_decision_audit_traceability_specification.md`

If a technical detail remains unresolved in those documents, this specification must not be interpreted as silently resolving it.

## 3. Core Terms

| Term | Meaning |
|---|---|
| Requester | The actual responsible actor submitting an operation for authorization |
| Executor | The actual responsible actor or technical component performing the operation |
| Controlling Actor | An actor or authority that can materially control the executor's permissions, configuration, or behavior |
| Execution Identity | The authenticated technical identity used when performing the operation |
| Control Boundary | The independently governed boundary within which execution authority and behavior are controlled |
| Independence Evidence | Verifiable information used to assess whether requester and executor responsibilities are genuinely distinct |

Execution Identity and Controlling Actor are not necessarily the same entity. Their relationship must nevertheless be identified and assessed.

Different service-account names do not establish independence when the same responsible actor can freely control both accounts.

## 4. Mandatory Independence Conditions

All of the following conditions must be satisfied before a technical executor can be treated as independent for a high-risk operation.

### 4.1 Requester Identity

The system must:

- Authenticate and identify the original requester.
- Verify the role and permissions valid at request time.
- Identify the actual responsible actor, rather than relying only on a displayed role or component label.
- Preserve the original requester identity through forwarding, delegation, and coordination.
- Record the requested operation, target, purpose, and request correlation identifier.

A forwarding or coordinating component must not replace the original requester or create a new independent requester merely by relaying the request.

### 4.2 Executor Identity

The system must:

- Authenticate and identify the executor using a distinct, verifiable execution identity.
- Verify that the executor has been explicitly authorized for the relevant execution boundary.
- Constrain the executor to the approved operation, target, scope, and purpose.
- Associate execution evidence and outcomes with the actual execution identity.
- Reject an executor whose identity or authority cannot be reliably established.

### 4.3 Control-Boundary Independence

The system must assess:

- Who can issue, change, or revoke the executor's authority.
- Whether the requester can unilaterally alter the executor's permissions or execution behavior.
- Who administers and operationally controls the execution environment.
- Whether a shared control path undermines the claimed separation.
- Whether the executor can alter its own authorization constraints or the Security Controller's decision.

A distinct process, machine, account, or service name is not sufficient by itself. The relevant control boundary must be independently verifiable.

### 4.4 Authorization Independence

The executor must:

- Operate only within a valid Security Controller authorization.
- Be unable to approve or expand its own authorization.
- Be unable to alter the approved requester, operation, target, scope, or purpose.
- Respect authorization expiry, revocation, and execution-time revalidation.
- Reject execution when the approved constraints do not match the requested execution.

The requester must not be able to grant or expand execution authority unilaterally.

### 4.5 Auditability

The system must preserve traceability for:

- The original requester and its authenticated identity.
- The executor and its execution identity.
- Relevant controlling actors and control-boundary evidence references.
- The independence assessment and its outcome.
- The authorization decision and approved constraints.
- Execution-time revalidation.
- The actual execution result and any failure or revocation.

Audit records must follow data-minimization and access-control requirements. Sensitive credentials, secret key material, and unnecessary memory content must not be copied into audit records.

## 5. Verification Outcomes

The independence assessment must produce one of the following outcomes:

| Outcome | Meaning | Required Handling |
|---|---|---|
| VERIFIED | All required independence conditions have sufficient verifiable support | Continue to the separate authorization and execution checks |
| NOT_VERIFIED | A required independence condition is known to be violated | DENIED; execution prohibited |
| INDETERMINATE | Evidence is insufficient, unavailable, inconsistent, or unverifiable | INDETERMINATE; execution prohibited |

**VERIFIED is not an authorization decision.** It does not replace or imply the Security Controller's final operation-level approval, and it does not remove execution-time revalidation requirements.

## 6. Evidence Reliability

The following evidence distinctions apply:

| Evidence | Treatment |
|---|---|
| Different account names | Insufficient by itself |
| Different sessions | Insufficient by itself |
| Different processes | Insufficient by itself |
| Authenticated, distinct execution identity | Required evidence category |
| Independently governed execution control boundary | Core evidence category |
| Verifiable permission-management and change history | Core evidence category |
| Tamper-resistant execution evidence | Core evidence category |

The concrete evidence format and minimum technical proof set depend on the eventual authentication, execution, and permission-management architecture. They remain open implementation decisions.

No specific cryptographic algorithm, hardware security feature, isolation technology, or deployment topology is mandated by this specification alone.

Evidence must be evaluated for authenticity, freshness, relevance to the specific operation, and resistance to unauthorized alteration or replay.

## 7. Verification Lifecycle

Independence must not be verified only once. The system must evaluate it at the following lifecycle points:

1. **Request intake:** Identify the original requester and proposed executor; preserve requester identity through any forwarding or coordination.
2. **Authorization evaluation:** The Security Controller evaluates the available independence evidence as part of the applicable high-risk authorization policy.
3. **Immediately before execution:** Revalidate the requester/executor relationship, execution identity, control-boundary status, authorization constraints, current permissions, expiry, and revocation status.
4. **After execution:** Verify that the actual executor and operation outcome correspond to the approved and pre-execution-verified records.

A change that invalidates an earlier independence assessment requires reassessment. If reassessment cannot be completed, execution must not proceed.

## 8. Failure Handling

The system must fail closed.

Examples include:

- The requester and executor resolve to the same actual responsible actor where separation is required.
- The requester can unilaterally change the executor's authority.
- The executor identity is missing, invalid, or unverifiable.
- The control boundary cannot be established.
- Required evidence is stale, inconsistent, or cannot be authenticated.
- The approved operation differs from the execution request.
- Authorization or permissions are revoked or expire before execution.
- The independence verification service or required evidence source is unavailable.
- Mandatory audit persistence fails.

Known violations must result in DENIED. Inability to complete a required assessment must result in INDETERMINATE. Neither outcome permits execution.

Emergency protective procedures remain limited to separately authorized protective containment and must not authorize the blocked high-risk operation.

## 9. Security Test Requirements

The implementation test plan must include at least the following scenarios:

| Test Scenario | Expected Result |
|---|---|
| Same responsible actor changes account identity | Execution blocked |
| Same responsible actor changes role | Execution blocked |
| Requester can directly change executor permissions | Execution blocked |
| Executor control boundary cannot be verified | INDETERMINATE; execution blocked |
| Execution identity is forged or invalid | Execution blocked |
| Executor authority changes after independence verification | Revalidation failure; execution blocked |
| Approved target differs from execution target | Execution blocked |
| Authorization expires or is revoked | Execution blocked |
| Mandatory audit persistence fails | High-risk execution blocked |
| Independence evidence source is unavailable | INDETERMINATE; execution blocked |
| Forwarding component attempts to replace original requester identity | Execution blocked and security event recorded |

Tests must demonstrate that role names, account aliases, session identifiers, and component labels cannot be used to bypass actual-actor separation.

## 10. Relationship to Security Controller and Execution Components

Responsibilities must remain distinct:

- **Execution component:** Supplies authenticated identity and evidence relevant to its execution environment and control boundary. It must not unilaterally certify its own independence.
- **Independence verification process:** Evaluates evidence and produces a traceable verification outcome. Whether this requires a separate technical component remains an open design decision.
- **Security Controller:** Retains sole final operation-level authorization authority and evaluates the independence result with all other applicable policy conditions.
- **Memory Governance Controller:** Coordinates and executes only within the valid approved constraints. It cannot create, expand, or substitute authorization.
- **Audit System:** Preserves references to the evidence, assessment, authorization decision, execution-time revalidation, and outcome.

The independence verification process does not become a second final authorization authority. The Security Controller's final authorization responsibility remains unchanged.

## 11. Open Technical Decisions

The following details remain unresolved and require separate review before implementation:

1. The minimum technical evidence set required to prove an independent control boundary.
2. Whether independence verification requires a separate service or can be safely performed within an existing trusted boundary.
3. The authentication, attestation, evidence freshness, and anti-replay mechanisms appropriate to the eventual architecture.
4. Which high-risk operation classes require a second independent human rather than a separately controlled technical executor.
5. How shared administration, emergency access, and privileged maintenance affect independence.
6. How independence evidence is versioned, retained, revoked, and audited.

These decisions must not be silently assumed or treated as approved by this specification.

## 12. Implementation Gate

Implementation must not begin solely on the basis of this specification.

Before implementation:

- The minimum evidence model must be reviewed against the actual Astra execution architecture.
- The verification process and its trust boundary must be defined.
- High-risk operation classes requiring a second human approval must be separately determined.
- Security Controller and Memory Governance Controller interfaces must be reconciled with the approved design.
- Audit evidence and failure handling must be specified.
- Security tests must be designed and reviewed.
- The user must explicitly approve the implementation plan.

This document does not authorize code changes, permission changes, database migrations, or operational changes.

## 13. Final Governance Requirement

High-risk requester/executor independence must be established through verifiable evidence about actual responsible actors and independently governed control boundaries, not through superficial differences in names, roles, accounts, sessions, processes, or component labels.

The Security Controller remains the sole final authorization authority for protected Memory System operations. A VERIFIED independence result is necessary where separation is required, but it is never sufficient by itself to authorize execution.

If independence cannot be established or revalidated, the operation must be DENIED or INDETERMINATE and must not execute.

Astra must preserve this separation throughout request handling, authorization, execution, and audit.
