# ASTRA — Unified Permission Taxonomy and Mapping Specification

**Version:** 1.0  
**Status:** Review Draft  
**Scope:** Memory System and Security Controller  
**Date:** 2027-01-01

## 1. Purpose

This document establishes a unified permission taxonomy for Astra's Memory System.

Its purpose is to reconcile the permission definitions in:

- `memory_stage0_policy_contract.md`
- `access_permission_role_mapping_contract.md`
- `role_permission_matrix.md`
- `authorization_policy_evaluation_specification.md`
- `memory_data_model.md`

This specification establishes consistent permission names, operation boundaries, and mappings between legacy and current permission definitions.

It does not authorize implementation, database migration, or permission grants.

## 2. Fundamental Authorization Principles

The following principles are mandatory:

1. The Security Controller remains the sole final authorization authority.
2. Permission definitions describe allowed request categories, not automatic execution rights.
3. Roles and access scopes do not independently grant permissions.
4. Authorization and execution must remain separate.
5. Every operation must be evaluated against its actor, role, target, scope, and purpose.
6. High-risk operations require explicit authorization.
7. Unknown or unsupported permissions must be denied.
8. Existing deletion, audit, and recovery protections must not be bypassed.

## 3. Unified Permission Taxonomy

The following permission categories establish the proposed canonical vocabulary.

| Canonical Permission | Purpose | Risk Classification |
|---|---|---|
| READ | Retrieve authorized memory | Standard |
| CREATE | Create a memory record | Standard |
| UPDATE | Modify an existing memory | Elevated |
| REVIEW | Review restricted or pending memory | Elevated |
| VERIFY | Change verification status | High |
| ARCHIVE | Archive eligible memory | Elevated |
| SHARE | Create or modify authorized sharing | High |
| DELETE_REQUEST | Request memory deletion | Elevated |
| DELETE_EXECUTE | Execute approved memory deletion | Critical |
| BACKUP | Create or access authorized backups | High |
| RESTORE | Restore memory from backup | Critical |
| AUDIT_READ | Read authorized audit records | High |

Risk classifications describe the level of control required. They do not independently determine authorization.

## 4. Legacy Permission Mapping

The following mapping reconciles the Stage 0 permission names with the canonical taxonomy.

| Stage 0 Permission | Canonical Permission | Mapping |
|---|---|---|
| MEMORY_READ | READ | Direct |
| MEMORY_CREATE | CREATE | Direct |
| MEMORY_UPDATE | UPDATE | Direct |
| MEMORY_VERIFY | VERIFY | Direct |
| MEMORY_ARCHIVE | ARCHIVE | Direct |
| MEMORY_DELETE | DELETE_REQUEST + DELETE_EXECUTE | Split |
| MEMORY_BACKUP | BACKUP | Direct |
| MEMORY_RESTORE | RESTORE | Direct |
| MEMORY_AUDIT_READ | AUDIT_READ | Direct |

The following permissions were introduced in subsequent governance documents:

- REVIEW
- SHARE
- DELETE_REQUEST
- DELETE_EXECUTE

These additions clarify operation boundaries and do not automatically grant new capabilities.

The MEMORY_DELETE mapping must never be interpreted as permission to execute deletion merely because a deletion request was approved.

## 5. Permission Definitions and Boundaries

### 5.1 READ

Allows retrieval of memory within an explicitly authorized target, scope, and purpose.

Restrictions:

- DELETED memory is excluded.
- PENDING_REVIEW is excluded from ordinary retrieval.
- Expired memory is excluded where expiration policy applies.
- SHARED memory requires recipient validation.

### 5.2 CREATE

Allows creation of memory records under an authorized purpose and access scope.

Creation must preserve source provenance and applicable verification requirements.

### 5.3 UPDATE

Allows modification of eligible memory records.

Updates must preserve applicable history, provenance, authorization references, and audit requirements.

### 5.4 REVIEW

Allows access to restricted memory for an explicitly authorized review purpose.

REVIEW does not automatically grant VERIFY authority.

### 5.5 VERIFY

Allows authorized changes to verification status.

Verification changes require applicable evidence, authorization, and audit records.

### 5.6 ARCHIVE

Allows an authorized lifecycle transition to ARCHIVED.

Archiving is not equivalent to deletion and must follow independently authorized state-transition rules.

### 5.7 SHARE

Allows creation or modification of explicitly authorized sharing relationships.

SHARE does not make memory public or automatically grant recipients modification or deletion permissions.

### 5.8 DELETE_REQUEST

Allows submission of a deletion request.

A deletion request does not authorize physical deletion.

### 5.9 DELETE_EXECUTE

Allows execution of a separately approved deletion operation.

The approved target and deletion scope must be enforced exactly.

### 5.10 BACKUP

Allows only explicitly authorized backup operations.

Backup access must preserve encryption, integrity, and access restrictions.

### 5.11 RESTORE

Allows restoration from an authorized and verified backup.

RESTORE must not bypass deletion reconciliation or reintroduce previously deleted content.

### 5.12 AUDIT_READ

Allows access to audit records within an explicitly authorized scope and purpose.

Ordinary memory permissions do not automatically grant audit access.

## 6. Permission Evaluation Requirements

Every authorization request must identify:

- Actor.
- Active role.
- Canonical permission.
- Target.
- Access scope.
- Purpose.
- Request timestamp.
- Request identifier or correlation reference.

The Security Controller must evaluate all applicable restrictions.

Only an APPROVED decision permits execution, and execution must match the approved constraints.

DENIED and INDETERMINATE decisions prohibit execution.

## 7. High-Risk Operation Requirements

The following operations require enhanced authorization controls:

- VERIFY
- SHARE
- DELETE_EXECUTE
- BACKUP
- RESTORE
- AUDIT_READ
- Bulk memory modifications.
- Security policy changes.

For every high-risk operation, the following requirements are mandatory:

1. Requester and executor responsibilities must be distinct.
2. The requester must not directly execute the same high-risk operation under the same authorization.
3. The Security Controller must retain sole final operation-level authorization authority.
4. Authorization, current role, permission, and session validity must be revalidated immediately before execution.
5. Mandatory audit persistence failure must prevent execution.

The responsibility separation requirement is mandatory and must not be interpreted as an optional enhanced control.

The technical mechanism used to enforce this separation remains subject to separate design approval. Possible approaches include two independent human actors or a separately controlled technical execution component.

The use of a technical execution component does not remove the requirement for distinct requester and executor responsibilities.

No role, permission, session authorization, or previous approval may bypass these requirements.

## 8. Role and Permission Separation

This taxonomy does not independently define which role receives which permission.

Role eligibility remains governed by:

- `access_permission_role_mapping_contract.md`
- `role_permission_matrix.md`

The Security Controller must evaluate role eligibility and all applicable restrictions for each request.

No role may bypass the final authorization decision.

## 9. Compatibility and Migration Requirements

Before implementation:

1. Existing permission names must be inventoried.
2. Existing database values and application references must be inspected.
3. Legacy permission values must not be silently converted.
4. MEMORY_DELETE must not be automatically converted into unrestricted DELETE_EXECUTE.
5. Unknown or ambiguous values must be isolated for review.
6. Any migration must be versioned, reversible where feasible, and separately approved.
7. Existing tests and compatibility requirements must be preserved.

This document does not authorize any database migration.

## 10. Unresolved Decisions

The following issues require additional review:

1. Whether BACKUP should be divided into BACKUP_CREATE, BACKUP_READ, and BACKUP_VERIFY.
2. Whether ARCHIVE and RESTORE require separate lifecycle governance roles.
3. Whether AUDIT_READ requires an independent audit role.
4. Whether bulk operations require a separate permission category.
5. Which technical mechanism must enforce the already-approved separation of requester and executor responsibilities for high-risk operations, including whether particular operation classes require two independent human actors or may use a separately controlled technical executor.
6. Whether permission names should be stored as canonical strings or stable internal identifiers.

The requirement for distinct requester and executor responsibilities is already established governance policy. Only its technical enforcement mechanism remains unresolved.

No unresolved decision may be silently treated as approved.

## 11. Implementation Approval Gate

Implementation must not begin until:

- This taxonomy is reviewed and approved.
- Role-to-permission mappings are reconciled.
- Legacy permission compatibility is reviewed.
- Database and application references are inspected.
- Migration and rollback plans are prepared.
- The user explicitly approves implementation.

## 12. Final Authorization Requirement

The permission taxonomy defines what may be requested, not what may be executed.

The Security Controller remains the sole final authorization authority.

No permission, role, access scope, previous approval, or internal service identity may independently override this requirement.
