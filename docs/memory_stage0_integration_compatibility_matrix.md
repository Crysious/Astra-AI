# ASTRA — Memory Stage 0 Integration and Compatibility Matrix

**Version:** 0.1  
**Status:** Proposed / Review Draft  
**Date:** 2027-01-01  
**Governing Policy:** `docs/memory_stage0_policy_contract.md`

## 1. Purpose

This document records how the approved Memory System Stage 0 policy baseline relates to the supporting authorization, lifecycle, data-model, audit, and identity specifications.

Its purpose is to:

- Identify the governing policy source.
- Distinguish approved policy requirements from proposed technical designs.
- Preserve compatibility with the existing SQLite architecture and legacy data.
- Prevent draft terminology or implementation proposals from being treated as approved policy.
- Define documentation and implementation gates for the remaining Stage 0 work.

This document is an integration and traceability aid. It does not replace, silently amend, or independently approve any governing policy or technical specification.

## 2. Document Authority and Precedence

### 2.1 Governing baseline

`docs/memory_stage0_policy_contract.md` is the governing policy baseline for Memory System implementation. Its current status is **Approved Policy Baseline — Pending Document Integration**.

Where a supporting technical document is incomplete, proposed, or inconsistent with that baseline, the approved Stage 0 policy remains controlling until an explicit policy amendment is reviewed and approved.

### 2.2 Supporting documents

The following documents provide supporting architecture, mappings, interfaces, or implementation detail. Their contents must be interpreted according to their own status labels.

| Document | Current role | Compatibility rule |
|---|---|---|
| `docs/access_permission_role_mapping_contract.md` | Proposed role, permission, and scope model | Do not treat proposed role mappings as approved grants |
| `docs/role_permission_matrix.md` | Proposed role-to-permission request eligibility | Request eligibility is not final authorization or execution authority |
| `docs/role_authorization_execution_separation_specification.md` | Responsibility separation design | Apply approved governance requirements; do not assume unresolved implementation mechanics |
| `docs/unified_permission_taxonomy_mapping_specification.md` | Proposed canonical permission vocabulary and legacy mapping | Mapping remains a proposal until separately approved |
| `docs/security_controller_interface_contract.md` | Security Controller interface design | Interface details do not override the Stage 0 authorization policy |
| `docs/authorization_policy_evaluation_specification.md` | Authorization evaluation design | Proposed evaluation details must remain compatible with the default-deny baseline |
| `docs/authorization_decision_audit_traceability_specification.md` | Audit and traceability design | Apply approved audit requirements; retain unresolved technical details as open |
| `docs/authorization_threat_model_security_test_specification.md` | Threat model and security test requirements | Test proposals do not by themselves authorize implementation |
| `docs/authorization_execution_lifecycle_specification.md` | End-to-end authorization and execution lifecycle | Proposed lifecycle detail supplements, but does not replace, approved policy |
| `docs/memory_data_model.md` | Memory schema and SQLite technical design | Review Draft; schema proposals do not authorize database migration |
| `docs/memory_identity_architecture.md` | Memory-to-identity influence boundaries | Identity influence must remain subordinate to approved authorization and human-governance requirements |
| `memory/README.md` | Memory subsystem overview and principles | General architecture guidance must be reconciled with the Stage 0 baseline |

### 2.3 Conflict handling

If two documents appear to conflict:

1. Preserve the explicit approved Stage 0 policy requirement.
2. Preserve separately approved governance decisions that clarify or strengthen that policy.
3. Do not infer approval from a newer document date, version number, or more detailed technical description.
4. Record the conflict and affected documents.
5. Resolve the conflict through a reviewed document amendment before implementing the affected behavior.
6. If the applicable requirement cannot be established, fail closed for the affected protected operation.

No supporting document may grant itself higher authority by describing a proposed design as mandatory.

## 3. Approval-State Classification

For integration purposes, requirements must be classified as follows:

- **Approved policy:** A requirement explicitly established by the Stage 0 policy baseline or a separately approved governance decision.
- **Approved clarification:** A user-approved governance decision that clarifies or strengthens an existing policy requirement without silently deciding its implementation mechanism.
- **Proposed specification:** A supporting document whose status remains Proposed, Review Draft, or Approval Required.
- **Open implementation decision:** A technical choice explicitly left unresolved and requiring a separate design decision.
- **Implementation evidence required:** A requirement whose actual enforcement cannot be established by documentation alone and must be demonstrated through code review and tests.

A requirement may be approved at the policy level while its technical enforcement mechanism remains open.

## 4. Approved Policy and Governance Requirements

The following requirements are treated as governing constraints for compatible design and future implementation.

### 4.1 Authorization and access

- The Security Controller is the sole final authorization authority for Memory System operations.
- Missing, invalid, expired, ambiguous, or unverifiable authorization must fail closed.
- Roles and access scopes do not independently grant operation permissions.
- Access scope and operation permission must be evaluated independently.
- Unknown or unsupported actors, roles, permissions, and scopes must not be granted access.
- Authorization approval does not itself perform an operation.
- The operation executed must remain within the approved target, purpose, operation, and scope.

### 4.2 Requester and executor responsibility

- High-risk operations require distinct requester and executor responsibilities.
- A requester must not directly execute the same high-risk operation under the same authorization.
- The executor's independence and authority must be verifiable.
- The technical enforcement mechanism remains an implementation decision; it must not weaken or remove the responsibility-separation requirement.
- A previously approved request must not proceed if the current role, permission, session, or authorization is revoked, withdrawn, expired, or otherwise invalid at execution time.

### 4.3 Memory lifecycle and retrieval

- `validity_status` and `verification_status` are independent dimensions.
- Changing one status dimension must not silently change the other.
- Ordinary retrieval must enforce ACTIVE validity, expiration, authorization, compatible access scope, and suitability of verification status.
- EXPIRED, ARCHIVED, PENDING_REVIEW, and DELETED memories are excluded from ordinary retrieval.
- SUPERSEDED memories are excluded from current authoritative retrieval.
- CONFLICTED and DISPUTED memories must not be treated as established facts or authoritative identity inputs.
- PENDING_REVIEW access is limited to an explicitly authorized review workflow.
- Expiration must be evaluated at retrieval time using a trustworthy UTC time source.

### 4.4 State changes, audit, and deletion

- Every state transition requires authorization and validation against the applicable transition rules.
- State changes and their required audit events must be committed atomically.
- Audit events must preserve the relevant status dimension, actor, authorization reference, reason, UTC timestamp, outcome, and correlation identifier.
- Deletion request authority does not automatically grant deletion execution authority.
- High-risk deletion follows requester/executor responsibility separation.
- Completed deletion must remove the deleted memory body from the active memory store and must not preserve that body in ordinary audit or deletion metadata.
- Backup restoration must not reintroduce previously deleted content.
- HMAC-based deletion reconciliation is a governing policy requirement; its algorithm parameters, key management, and retention details remain open until separately specified and approved.

### 4.5 Migration, backup, and recovery

- Existing SQLite data and identifiers must be preserved through controlled migrations.
- Schema changes must use explicit, versioned migrations.
- Existing databases must never be silently recreated or overwritten.
- Legacy values must be inspected before mapping; ambiguous values must be isolated for review.
- A verified backup, reviewed migration plan, and explicit approval are required before destructive database changes.
- Recovery must take place in an isolated environment before operational deployment.
- Recovery must reconcile approved deletion decisions and preserve the operational database if recovery fails.

### 4.6 Identity protection

- Memory records must not directly or automatically redefine Astra's core identity, fundamental values, or safety principles.
- Provenance, verification status, relevance, and uncertainty must accompany memory evidence used by identity-related processes.
- Unverified, conflicted, disputed, or superseded memories must not independently justify persistent identity changes.
- Significant identity changes remain subject to human review and documented approval.
- Authorization approval and human governance approval are distinct controls and neither substitutes for the other.

## 5. Permission Vocabulary Compatibility

### 5.1 Governing legacy vocabulary

The Stage 0 policy currently defines these permission names:

- `MEMORY_READ`
- `MEMORY_CREATE`
- `MEMORY_UPDATE`
- `MEMORY_VERIFY`
- `MEMORY_ARCHIVE`
- `MEMORY_DELETE`
- `MEMORY_BACKUP`
- `MEMORY_RESTORE`
- `MEMORY_AUDIT_READ`

These names remain the governing baseline until a canonical taxonomy and migration strategy are explicitly approved.

### 5.2 Proposed canonical vocabulary

The Unified Permission Taxonomy document proposes:

- `READ`
- `CREATE`
- `UPDATE`
- `REVIEW`
- `VERIFY`
- `ARCHIVE`
- `SHARE`
- `DELETE_REQUEST`
- `DELETE_EXECUTE`
- `BACKUP`
- `RESTORE`
- `AUDIT_READ`

This vocabulary is useful for design analysis but must not be treated as an approved replacement for the Stage 0 permission names while the taxonomy document remains a review draft.

### 5.3 Mapping status

| Stage 0 name | Proposed canonical name | Status and constraint |
|---|---|---|
| `MEMORY_READ` | `READ` | Proposed direct mapping; not yet a production migration rule |
| `MEMORY_CREATE` | `CREATE` | Proposed direct mapping; not yet a production migration rule |
| `MEMORY_UPDATE` | `UPDATE` | Proposed direct mapping; not yet a production migration rule |
| `MEMORY_VERIFY` | `VERIFY` | Proposed direct mapping; review and verification boundaries must remain distinct |
| `MEMORY_ARCHIVE` | `ARCHIVE` | Proposed direct mapping; state-transition authorization remains mandatory |
| `MEMORY_DELETE` | `DELETE_REQUEST` and `DELETE_EXECUTE` | Proposed split; must not be implemented as an automatic grant of both permissions |
| `MEMORY_BACKUP` | `BACKUP` | Proposed direct mapping; backup access remains separately authorized |
| `MEMORY_RESTORE` | `RESTORE` | Proposed direct mapping; restoration must reconcile deletion decisions |
| `MEMORY_AUDIT_READ` | `AUDIT_READ` | Proposed direct mapping; audit access remains separately controlled |
| No direct Stage 0 equivalent | `REVIEW` | Proposed addition; does not automatically grant VERIFY |
| No direct Stage 0 equivalent | `SHARE` | Proposed addition; sharing relationships and recipients require explicit authorization |

No implementation may infer permission from a name conversion alone. A mapping must preserve the actor, target, purpose, scope, risk, and approval constraints of the original operation.

## 6. Data Model Compatibility Requirements

The Stage 0 policy governs behavior regardless of the final physical schema.

The technical data model must preserve at least the following logical distinctions:

| Logical concern | Required compatibility behavior |
|---|---|
| Memory validity | Store and validate the approved validity state independently |
| Memory verification | Store and validate verification state independently from validity |
| Access scope | Preserve PRIVATE, SHARED, and ASTRA_INTERNAL semantics; reject unknown values |
| Expiration | Compare expiry against trustworthy UTC time during retrieval |
| Provenance | Preserve source records and explicit memory-to-source associations |
| Relations | Preserve valid relationships and evaluate dependencies during deletion |
| Reviews | Restrict pending-review content to authorized review workflows |
| Events | Identify which status dimension changed and preserve required audit context |
| Deletion | Do not retain deleted content in ordinary memory or audit metadata |
| Schema version | Use explicit migrations and reject unsupported future versions |

A physical column, table, index, or event schema is not approved solely because it appears in a Review Draft data-model document.

Existing schema and data must be inspected before migration design is finalized.

## 7. Retrieval Compatibility Contract

All ordinary retrieval paths must enforce equivalent eligibility rules, including:

- Single-record retrieval by identifier.
- List retrieval.
- Search and filtered retrieval.
- Context assembly for conversation or agent execution.
- Any future semantic or vector retrieval path.

A record identifier, search result, cached object, or relationship reference must not bypass authorization or lifecycle eligibility.

At minimum, ordinary retrieval must verify:

1. Current Security Controller authorization for the requested operation.
2. Actor, role, target, purpose, and access-scope compatibility.
3. `validity_status = ACTIVE`.
4. The record has not expired, using a trustworthy UTC time.
5. Verification status is suitable for the requested use.
6. The record is not excluded by conflict, dispute, supersession, or review restrictions.

If any required check is missing, unavailable, or uncertain, the record must not be returned through ordinary retrieval.

A separately authorized review workflow may access restricted records within its approved purpose and scope.

## 8. Audit and Execution Compatibility Contract

Authorization decisions, execution attempts, execution outcomes, state transitions, and recovery outcomes must remain distinguishable and traceable.

The supporting audit and lifecycle specifications may define more detailed event structures, but they must preserve these constraints:

- An approval is not proof that execution occurred.
- An execution result is not proof that the operation was authorized.
- Execution-time revalidation must use current role, permission, session, and authorization state.
- The approved target, operation, purpose, and scope must be bound to the request.
- Mandatory audit persistence failures must be handled according to the approved risk-based audit policy; high-risk operations must not proceed when their mandatory audit record cannot be durably persisted.
- Recovery of an audit record must not cause an already completed operation to execute again.
- Audit and deletion metadata must not preserve deleted memory content.

## 9. Implementation Phase Gates

Documentation approval and implementation authorization are separate.

| Gate | Required evidence before proceeding |
|---|---|
| Policy integration | Approved policy baseline and supporting documents reconciled; conflicts recorded |
| Schema and migration design | Current database inspected; legacy values and relationships inventoried; migration and rollback plan reviewed |
| Authorization integration | Security Controller contract and permission mapping approved for the relevant operations |
| Retrieval enforcement | All retrieval paths identified and tested against one eligibility contract |
| Lifecycle and audit | Transition rules, atomic audit behavior, and failure handling specified and tested |
| Deletion and recovery | Deletion scope, HMAC key lifecycle, backup reconciliation, and recovery controls specified and tested |
| Operational readiness | Regression, security, migration, recovery, and data-integrity evidence reviewed; explicit operational approval obtained |

No documentation update in this matrix authorizes database migration, code execution, destructive changes, production deployment, or permission grants.

## 10. Open Decisions

The following matters remain open and must be resolved in the relevant design review before implementation depends on them:

1. Final approval of the canonical permission taxonomy and migration mapping.
2. Detailed role-to-permission eligibility and access-scope mapping.
3. Exact Security Controller interface, token format, and validation protocol.
4. Technical enforcement mechanism for high-risk requester/executor separation.
5. Complete validity and verification transition graphs, including resolution of CONFLICTED and DISPUTED states.
6. Detailed PENDING_REVIEW roles, purposes, and evidence handling.
7. HMAC algorithm parameters, secret storage, rotation, retirement, and retention.
8. Exact deletion handling for shared sources, relations, reviews, search indexes, derived copies, and backups.
9. Final audit event schema and legacy audit migration strategy.
10. Canonical timestamp precision and database representation.
11. Backup encryption, key management, manifest format, and recovery reconciliation procedure.
12. Deletion-record retention and final disposal requirements.
13. Final schema mapping and migration plan for the existing SQLite database.

An open decision must not be resolved by assumption, by copying a proposed value into code, or by treating a draft document as approved.

## 11. Verification Checklist

Before the Stage 0 integration work is considered complete, reviewers must verify:

- [ ] The Stage 0 policy remains the governing baseline.
- [ ] Approved governance clarifications are represented without changing their scope.
- [ ] Proposed documents remain visibly marked as proposed or review drafts until approved.
- [ ] Legacy and proposed permission vocabularies are not silently conflated.
- [ ] The proposed MEMORY_DELETE split does not grant deletion execution implicitly.
- [ ] Validity and verification remain independent status dimensions.
- [ ] All ordinary retrieval paths share the same authorization and eligibility requirements.
- [ ] Deleted content is not retained in ordinary audit or deletion metadata.
- [ ] Migration preserves existing data and treats ambiguous legacy values conservatively.
- [ ] Backup restoration cannot reverse approved deletion decisions.
- [ ] Identity adaptation remains subordinate to verification, authorization, and human governance.
- [ ] All relevant open decisions are assigned to an explicit review before dependent implementation.
- [ ] No documentation approval is misrepresented as code, database, or operational approval.

## 12. Change Control

Changes to this matrix must identify:

- The affected governing or supporting documents.
- Whether the change alters policy, clarifies policy, or only changes technical design.
- Compatibility impact on existing code and stored data.
- Required migration, rollback, and test implications.
- The approval required before implementation.

Any proposed change to an approved policy must be reviewed and approved as a policy change. A technical specification update must not silently amend the governing policy.

---

**Core compatibility principle:** Approved policy governs behavior; technical specifications explain how that behavior may be implemented; implementation evidence must prove that the behavior is actually enforced.


## Approved Stage 0 Decisions — Integration Update (2027-01-01)

The 13 principal Stage 0 review topics have received design-level decisions or approved governing constraints. This does not mean every implementation detail is resolved, every supporting specification is fully approved, or that code, database migration, permission grants, or operational deployment is authorized.

The following principles are approved and must no longer be described as undecided policy principles: UTC ISO 8601 timestamps stored in SQLite as fixed-format TEXT with six fractional digits and trailing `Z`; rejection of timezone-naive input and UTC normalization of explicit-offset input; separation of source-origin and system-recorded timestamps; independent event identifiers/order information rather than timestamp-only ordering; authenticated envelope encryption; separation of KEK, DEK, and HMAC key roles; authenticated backup manifests; isolated recovery with HMAC deletion reconciliation; logical separation of deletion audit records and HMAC reconciliation records; purpose-specific retention and controlled final disposal; and inspection-led, versioned SQLite migration with verified backups and separate-copy testing.

The following remain open for dependent implementation: exact Security Controller interface/token protocol; detailed role-to-permission and scope mapping; technical enforcement of high-risk requester/executor separation; complete validity and verification transition graphs; PENDING_REVIEW roles, purposes, and evidence requirements; HMAC algorithm parameters and key-store/rotation implementation; detailed deletion handling for shared sources, relations, reviews, indexes, derived copies, and backups; physical audit-event schema and legacy-event mapping after database inspection; physical manifest format and key-store location; audit/legal retention periods; and final SQLite schema mapping and migration SQL after actual database inspection.

Approved policy principles do not constitute implementation evidence or operational authorization. Existing code and database must be inspected before implementation-dependent decisions are finalized.
