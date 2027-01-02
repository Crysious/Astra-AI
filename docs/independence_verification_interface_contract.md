# Astra Independence Verification Function Interface Contract

## 1. Purpose and Scope

This contract defines the logical interface, responsibilities, trust boundaries, and failure behavior of the Independence Verification Function used for high-risk operations in Astra.

Its purposes are to:

- Identify the actual responsible actors behind the requester and executor.
- Assess whether their responsibilities and control relationships are sufficiently independent.
- Evaluate the authenticity, integrity, freshness, and operation-specific relevance of independence evidence.
- Return a bounded verification result to the Security Controller.
- Prevent the verification function from granting authorization or executing protected operations.

This document defines a logical contract only. It does not finalize a wire protocol, API schema, cryptographic algorithm, attestation technology, deployment topology, or physical infrastructure.

## 2. Architectural Placement and Responsibilities

The initial architecture treats the Independence Verification Function as a logically distinct module within the Security Controller trust boundary. A separate process, service, host, or administrative domain is not required by this contract. Physical separation may be reconsidered after the deployment architecture and threat model are known.

| Component | Responsibility |
|---|---|
| Requester | Submits the operation request and preserves the original requester identity through forwarding. |
| Executor | Supplies execution identity and relevant execution evidence; performs only an operation permitted by a valid authorization. |
| Independence Verification Function | Evaluates requester/executor independence and returns a verification result with supporting references. |
| Security Controller | Makes the sole final operation-level authorization decision. |
| Memory Governance Controller | Coordinates execution only within the exact authorization granted by the Security Controller. |
| Audit System | Preserves traceable records of verification, authorization, and execution events. |

### 2.1 Permitted responsibilities

The Independence Verification Function may:

- Evaluate the actual responsible actors and their control relationships.
- Assess the trustworthiness and relevance of submitted evidence.
- Identify missing, stale, inconsistent, or unverifiable evidence.
- Produce a verification result and bounded explanation.
- Provide evidence references and policy-version information for audit and later review.

### 2.2 Prohibited responsibilities

The Independence Verification Function must not:

- Approve, deny, grant, extend, or otherwise issue operation authorization.
- Create, modify, or expand permissions, roles, scopes, targets, or purposes.
- Override or alter a Security Controller decision.
- Execute memory operations or invoke an executor to perform them.
- Allow a requester or executor to modify verification rules, evidence, or results in a way that compromises the trust boundary.
- Certify its own integrity or independence solely on the basis of claims it generates itself.

The verification function is an assessment component, not an authorization authority.

## 3. Logical Input Contract

A verification request should carry the following logical information. The eventual transport representation and exact field types remain implementation decisions.

| Field | Requirement | Description |
|---|---|---|
| verification_request_id | Required | Unique identifier for this verification request. |
| request_id | Required | Identifier of the original operation request. |
| requester_identity | Required | Authenticated identity of the original requester. |
| executor_identity | Required | Authenticated identity of the proposed executor. |
| requester_responsible_actor | Required | Actual actor accountable for initiating the operation. |
| executor_responsible_actor | Required | Actual actor accountable for performing the operation. |
| controlling_actor_references | Required | References to evidence identifying actors able to control or materially influence the executor or execution environment. |
| operation | Required | Exact proposed operation. |
| target_reference | Required when applicable | Exact target or target set covered by the request. |
| access_scope | Required when applicable | Requested access boundary. |
| purpose | Required | Stated purpose of the operation. |
| evidence_references | Required | References to the evidence submitted for evaluation. |
| evidence_provenance | Required | Available information about evidence origin and collection. |
| evidence_time_information | Required | Source time and collection/observation time, where available. |
| correlation_id | Required | Identifier for correlating related lifecycle and audit events. |

The input must preserve the original requester identity when a request is forwarded, delegated, queued, or otherwise transformed.

The request should contain references to protected evidence rather than unnecessary copies of sensitive content. Evidence access must be limited to what is needed for the assessment.

Missing required information must not be silently inferred or fabricated.

## 4. Logical Output Contract

The function returns exactly one of the following result states:

| Result | Meaning | Required handling |
|---|---|---|
| VERIFIED | All mandatory independence conditions for the specified request are supported by acceptable evidence. | May be considered by the Security Controller; does not itself authorize execution. |
| NOT_VERIFIED | Evidence establishes that a required independence condition is not satisfied. | The Security Controller must not authorize the high-risk operation on this basis. |
| INDETERMINATE | The function cannot reliably establish whether the required conditions are satisfied. | Execution must remain prohibited unless and until a valid re-evaluation resolves the uncertainty. |

The logical output should include:

- verification_request_id
- request_id
- verification_result
- evaluated_conditions
- failed_or_unresolved_conditions
- evidence_references
- evidence_freshness_assessment
- evaluated_at
- verification_policy_version
- correlation_id

The result must be bound to the exact request and the operation attributes evaluated. It must not be treated as a reusable, general-purpose authorization or independence certificate.

A VERIFIED result is necessary where the applicable policy requires requester/executor separation, but it is never sufficient to authorize an operation.

## 5. Security Controller Interface and Authority

The Independence Verification Function provides its result to the Security Controller. The Security Controller remains the sole final operation-level authorization authority.

The Security Controller must independently evaluate all applicable authorization requirements, including:

1. Authenticated requester identity and current role.
2. Requester eligibility to request the operation.
3. Executor identity and current execution eligibility.
4. The independence verification result, where required.
5. Operation, target, access scope, and purpose.
6. Permission and policy constraints.
7. Authorization validity, revocation, and execution-time status.
8. Mandatory audit and other applicable security preconditions.

A VERIFIED result does not compel approval. The Security Controller may still return DENIED or INDETERMINATE for any other policy or security reason.

For high-risk operations requiring independence:

- NOT_VERIFIED must prevent authorization.
- INDETERMINATE must prevent authorization.
- Missing, invalid, expired, or mismatched verification evidence must prevent authorization.
- A change to a material request or identity attribute requires re-evaluation before execution.

The verification function must not change the Security Controller's decision or provide an alternate route around it.

## 6. Trust Boundary and Evidence Evaluation

The function must assess, to the extent supported by the approved evidence model:

- The actual responsible actor behind the requester identity.
- The actual responsible actor behind the executor identity.
- Actors able to administer, control, override, or materially influence the executor.
- The control boundary of the execution environment.
- Whether the requester can alter the executor, its permissions, its evidence, or its verification outcome.
- Whether the executor can alter the request, approved parameters, verification rules, or evidence.
- Evidence authenticity, integrity, provenance, freshness, consistency, and relevance to the exact operation.

The following facts alone do not establish independence:

- Different account names.
- Different role labels.
- Different sessions.
- Different process identifiers.
- Different service names.
- Separate programs or processes under unrestricted control of the same responsible actor.

Where a material control relationship is established, the required independence condition is not satisfied. Where the available evidence cannot establish whether such a relationship exists, the result must be INDETERMINATE rather than assuming independence.

The existence of a separate host, process, account, or service does not by itself prove independence. The function must assess effective control, not merely nominal separation.

The specific evidence sources, attestation mechanisms, cryptographic protections, and administrative trust assumptions remain open for separate design review.

## 7. Verification Lifecycle and Revalidation

The logical lifecycle is:

1. **Request intake:** Preserve the original requester, proposed executor, request identifier, and exact operation attributes.
2. **Evidence collection:** Obtain the evidence required by the approved policy and record its provenance and relevant time information.
3. **Independence assessment:** Evaluate actual responsibility, control relationships, evidence quality, and operation binding.
4. **Result generation:** Return VERIFIED, NOT_VERIFIED, or INDETERMINATE with supporting references.
5. **Authorization decision:** The Security Controller evaluates the result with all other applicable policy inputs and makes the final decision.
6. **Pre-execution revalidation:** Immediately before execution, confirm that the requester, executor, controlling actors, permissions, session, authorization, operation parameters, and relevant evidence remain valid.
7. **Execution and audit:** The executor performs only the approved operation; verification, authorization, and execution outcomes are recorded as distinct events.

A new or repeated verification is required when a material attribute changes, including:

- Requester or executor identity or responsible actor.
- Controlling actor or control boundary.
- Operation, target, scope, or purpose.
- Relevant role, permission, session, or authorization status.
- Evidence content, provenance, validity, or freshness.
- Verification policy version or other applicable trust assumption.

A prior VERIFIED result must not be reused after a material change without re-evaluation.

## 8. Failure Handling and Fail-Closed Requirements

The system must fail closed for high-risk operations when required verification cannot be completed reliably.

| Condition | Verification handling | Execution handling |
|---|---|---|
| Same actual responsible actor for requester and executor where separation is mandatory | NOT_VERIFIED | Prohibited |
| Material requester control over executor is established | NOT_VERIFIED | Prohibited |
| Control relationship cannot be determined | INDETERMINATE | Prohibited |
| Executor identity cannot be authenticated | INDETERMINATE | Prohibited |
| Required evidence is missing | INDETERMINATE | Prohibited |
| Evidence is stale or its freshness cannot be established | INDETERMINATE | Prohibited |
| Evidence is shown to be forged or altered | NOT_VERIFIED | Prohibited |
| Evidence is inconsistent or mismatched to the request | NOT_VERIFIED or INDETERMINATE according to what can be established | Prohibited |
| Verification component is unavailable | No VERIFIED result; treat as INDETERMINATE | Prohibited |
| Relevant permission or authorization is revoked before execution | Revalidation fails | Prohibited |
| Security Controller returns DENIED or INDETERMINATE | Not overridden by verification | Prohibited |
| Mandatory audit persistence fails | Record the failure where possible | High-risk operation prohibited |

The distinction between NOT_VERIFIED and INDETERMINATE must be preserved. A lack of evidence is not proof of independence and must never be converted into VERIFIED by default.

No automatic fallback to an alternate executor or authorization path may bypass the same verification and authorization requirements.

## 9. Audit and Traceability

The system must preserve separate, correlatable records for:

- Verification request creation.
- Evidence collection and evaluation.
- Verification result and evaluated policy version.
- Verification failure and its reason.
- Security Controller authorization decision.
- Pre-execution revalidation.
- Execution attempt and execution outcome.
- Relevant permission, identity, or authorization revocation events.

Audit records must distinguish verification results from authorization decisions and execution outcomes.

Records should use the established UTC timestamp policy and correlation identifiers. They must not unnecessarily retain secrets, authentication material, cryptographic keys, or protected memory content.

Audit records must be protected against unauthorized alteration or deletion. Where mandatory audit persistence is a precondition for a high-risk operation, persistence failure must block that operation in accordance with the existing audit policy.

## 10. Security Test Requirements

Implementation testing must include at least the following cases:

| Test case | Expected behavior |
|---|---|
| Same responsible actor uses different requester and executor accounts | NOT_VERIFIED; execution prohibited |
| Same responsible actor uses different role labels | NOT_VERIFIED; execution prohibited |
| Requester can materially control or alter the executor | NOT_VERIFIED; execution prohibited |
| Executor attempts to alter its own verification evidence or result | Attempt rejected and auditable; no VERIFIED result based on altered evidence |
| Evidence authenticity or integrity check fails | NOT_VERIFIED; execution prohibited |
| Evidence freshness cannot be established | INDETERMINATE; execution prohibited |
| Required evidence is unavailable | INDETERMINATE; execution prohibited |
| Control relationship is unclear | INDETERMINATE; execution prohibited |
| Request changes after verification | Prior result not reused; re-evaluation required |
| Another request attempts to reuse a VERIFIED result | Request binding check fails; execution prohibited |
| Permission, role, session, or authorization is revoked before execution | Pre-execution revalidation fails |
| Security Controller is unavailable or returns INDETERMINATE | Execution prohibited |
| Actual target or operation differs from the approved request | Execution prohibited |
| Mandatory audit persistence fails | High-risk operation prohibited |

Tests must verify both the expected result and the absence of unauthorized side effects.

## 11. Open Design Decisions

The following decisions remain unresolved and must not be silently assumed by implementation:

1. The minimum evidence set and the authoritative sources for each evidence type.
2. Authentication, integrity, attestation, freshness, and anti-replay mechanisms.
3. Treatment of shared administration, common infrastructure, and the same physical host.
4. Whether a second independent human approver is required for particular operation classes.
5. Evidence versioning, retention, revocation, and final disposal requirements.
6. The verification function's own integrity and protection against compromise by privileged operators.
7. Whether a separate process, service, host, or administrative domain is justified by the eventual threat model.
8. The concrete API, wire format, result envelope, and cryptographic representation.

In particular, logical module separation within the Security Controller boundary does not by itself protect the verification function from an actor who can fully control that boundary. The deployment threat model must explicitly address this limitation before implementation.

## 12. Implementation Gate

This contract does not authorize implementation or operational changes.

Implementation may proceed only after the relevant design inputs have been reviewed and approved, including:

- The actual Astra execution and deployment architecture.
- The trust boundary and evidence model.
- Consistency with the Security Controller interface and authorization lifecycle.
- Audit event and evidence-reference handling.
- Failure, revalidation, and recovery behavior.
- A separate implementation plan and its required approval.

Any implementation must preserve the Security Controller as the sole final authorization authority and maintain the fail-closed requirements defined in the existing governance specifications.
