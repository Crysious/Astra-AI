# Astra-AI Authorization Execution Lifecycle Specification

**문서 경로:** `docs/authorization_execution_lifecycle_specification.md`  
**문서 버전:** 0.1  
**상태:** Proposed / Review Draft  
**목적:** 권한 요청부터 승인, 실행, 감사 및 사후 복구까지의 전체 실행 생명주기 정의

---

## 1. 목적

본 문서는 Astra-AI에서 권한이 필요한 메모리 작업의 전체 실행 생명주기를 정의한다.

Security Controller의 승인과 실제 작업 실행을 분리하고, 승인 이후에도 실행 직전에 권한을 재검증하도록 규정한다.

또한 고위험 작업의 요청자와 실행자 책임 분리, 감사 기록의 영구 저장, 실행 실패 및 복구 절차를 통합적으로 정의한다.

본 문서는 기존 권한 및 보안 정책을 대체하지 않으며, 여러 정책 문서에 정의된 요구사항을 하나의 실행 흐름으로 연결하는 생명주기 명세서이다.

## 2. 적용 범위

본 명세서는 다음 작업에 적용한다.

- 메모리 생성 및 수정
- 메모리 검증 및 상태 변경
- 메모리 삭제 요청 및 실행
- 메모리 복원
- 외부 공유
- 권한 또는 보안 정책에 영향을 주는 작업
- 기타 Security Controller의 승인이 필요한 작업

작업의 위험 수준에 따라 검증 강도와 실행 조건을 달리 적용한다.

## 3. 핵심 설계 원칙

### 3.1 승인과 실행의 분리

Security Controller의 승인은 실제 데이터 변경을 직접 수행하는 행위가 아니다.

승인은 특정 작업이 정해진 조건과 범위에서 실행될 수 있다는 권한 판단이다.

실제 작업은 별도의 실행 주체가 수행하며, 실행 직전에 승인 상태와 현재 권한을 다시 검증해야 한다.

### 3.2 실행 직전 권한 재검증

다음 항목을 실행 직전에 재검증한다.

- 요청자의 현재 역할
- 요청자의 현재 권한
- 실행자의 현재 역할 및 권한
- 세션의 유효성
- 승인 상태의 유효성
- 작업 대상과 승인 범위의 일치 여부
- 관련 정책의 변경 또는 무효화 여부

역할 철회, 권한 회수, 세션 만료 또는 승인 무효화가 확인되면 실행하지 않는다.

검증 결과가 불명확하거나 검증 시스템에 접근할 수 없는 경우에도 실행하지 않는다.

### 3.3 고위험 작업의 책임 분리

고위험 작업에서는 요청자와 실행자의 책임을 분리해야 한다.

요청자와 실행자가 동일하거나 독립성을 확인할 수 없는 경우 실행을 차단한다.

구체적인 기술적 강제 방식은 별도 구현 설계에서 확정한다.

### 3.4 감사 가능성

권한 판단, 실행 시작, 실행 결과 및 실패 상태는 서로 연결 가능한 감사 기록으로 관리한다.

필수 감사 기록을 영구 저장할 수 없는 경우 고위험 작업을 시작하지 않는다.

### 3.5 최소 권한과 승인 범위 제한

승인은 특정 작업, 대상, 목적 및 범위에 한정한다.

승인된 범위를 벗어나는 작업은 기존 승인을 재사용할 수 없다.

추가 작업에는 별도의 권한 판단과 승인이 필요하다.

## 4. 구성 요소와 책임

### 4.1 Requester

작업을 요청하는 주체이다.

책임:
- 작업 목적과 대상을 명확하게 제출한다.
- 필요한 근거와 관련 정보를 제공한다.
- 승인되지 않은 작업을 직접 실행하지 않는다.

### 4.2 Security Controller

권한 판단과 승인 여부를 결정하는 최종 보안 통제 구성 요소이다.

책임:
- 요청자의 신원과 역할 검증
- 권한 및 정책 평가
- 작업 대상과 범위 검증
- 위험 수준 판단
- 승인, 거부 또는 판단 불가 결과 반환
- 승인 정보의 무결성과 유효성 관리

Security Controller는 승인되지 않은 작업의 실행을 허용해서는 안 된다.

### 4.3 Executor

승인된 작업을 실제로 수행하는 실행 주체이다.

책임:
- 실행 직전 권한 재검증
- 승인 범위 준수
- 고위험 작업의 요청자와 실행자 분리 요건 준수
- 실행 결과 및 오류 상태 보고
- 중복 실행 방지

### 4.4 Memory Governance Controller

메모리 변경과 상태 전환에 대한 도메인 규칙을 적용하는 구성 요소이다.

책임:
- 승인된 메모리 작업의 유효성 확인
- 메모리 상태 전환 규칙 적용
- 데이터 무결성 보장
- 허용된 범위 내에서 메모리 작업 수행

### 4.5 Audit System

권한 판단과 실행 과정의 감사 기록을 관리한다.

책임:
- 요청 및 승인 기록
- 실행 전 검증 기록
- 실행 시작 및 결과 기록
- 실패와 복구 기록
- 기록 간 상호 추적 가능성 보장

## 5. 전체 실행 생명주기

### Stage 1. Request Submission

요청자는 다음 정보를 포함하여 작업을 제출한다.

- Request ID
- Requester Identity
- Requested Operation
- Target Resource
- Purpose
- Requested Scope
- Supporting Evidence
- Request Timestamp

필수 정보가 누락된 경우 권한 평가 단계로 진행하지 않는다.

### Stage 2. Initial Authorization Evaluation

Security Controller는 다음 항목을 평가한다.

- 요청자 신원
- 현재 역할 및 권한
- 작업 종류
- 대상 메모리의 상태
- 요청 목적
- 승인 가능한 범위
- 위험 수준
- 관련 정책과 제한 사항

평가 결과는 다음 중 하나로 분류한다.

- APPROVED
- DENIED
- INDETERMINATE

INDETERMINATE는 승인으로 취급하지 않는다.

### Stage 3. Approval Binding

승인 결과는 다음 정보와 연결되어야 한다.

- Approval ID
- Request ID
- Requester Identity
- Authorized Operation
- Target Resource
- Authorized Scope
- Approved Purpose
- Approval Timestamp
- Expiration
- Applicable Policy Version
- Approval Status

승인 정보는 해당 요청과 범위에만 유효하다.

대상, 목적, 작업 종류 또는 범위가 변경되면 기존 승인을 재사용할 수 없다.

### Stage 4. Requester-Executor Separation

고위험 작업은 요청자와 실행자의 책임 분리를 검증한다.

다음 조건 중 하나라도 충족되면 실행을 차단한다.

- 요청자와 실행자가 동일하다.
- 실행자의 독립성을 확인할 수 없다.
- 실행자의 권한을 검증할 수 없다.
- 책임 분리 정책을 우회하려는 시도가 확인된다.

저위험 작업에는 고위험 작업과 동일한 강제 분리 요건을 일률적으로 적용하지 않는다.

구체적인 실행자 독립성 검증 방식은 구현 단계에서 확정한다.

### Stage 5. Pre-Execution Revalidation

실제 작업을 시작하기 직전에 Executor는 Security Controller와 연계하여 다음 사항을 다시 확인한다.

1. 요청자의 현재 역할이 유효한가?
2. 요청자의 현재 권한이 유지되고 있는가?
3. 실행자의 역할과 권한이 유효한가?
4. 세션이 만료되지 않았는가?
5. 승인이 취소되거나 무효화되지 않았는가?
6. 승인된 대상과 실제 대상이 일치하는가?
7. 승인된 작업과 실제 작업이 일치하는가?
8. 승인된 범위를 초과하지 않는가?
9. 고위험 작업의 책임 분리 요건이 충족되는가?

검증 실패, 검증 불가능 또는 불확실한 결과는 모두 실행 차단으로 처리한다.

### Stage 6. Audit Precondition

실행 시작 전에 해당 작업에 적용되는 필수 감사 기록을 영구 저장할 수 있어야 한다.

필수 기록에는 최소한 다음 정보가 포함된다.

- Request ID
- Approval ID
- Requester Identity
- Executor Identity
- Authorized Operation
- Target Resource
- Approved Scope
- Revalidation Result
- Execution Intent
- Timestamp

필수 감사 기록의 영구 저장이 실패하면 고위험 작업을 시작하지 않는다.

감사 기록을 남길 수 없는 상황에서 다른 경로를 통해 고위험 작업을 계속해서는 안 된다.

작업 위험 수준별 감사 기록 요건과 저장 실패 시 처리 기준은 기존 감사 정책을 따른다. 본 문서는 기존 정책에 없는 저위험 작업의 예외를 새로 부여하지 않는다.

### Stage 7. Execution

Executor는 승인된 작업만 수행한다.

실행 조건:
- 유효한 승인 존재
- 실행 직전 재검증 성공
- 책임 분리 요건 충족(고위험 작업)
- 필수 감사 기록 저장 성공
- 작업 대상과 범위 일치

실행 도중 승인 범위 외의 추가 작업이 필요해지면 작업을 중단하고 새로운 승인을 요청해야 한다.

실행 중 권한 또는 정책이 변경되는 상황에 대한 구체적인 중단·취소·안전 종료 방식은 별도 구현 설계에서 정의한다. 실행 직전 재검증 의무가 실행 중 통제를 대체하지 않는다.

### Stage 8. Execution Result Recording

실행 결과는 다음 상태 중 하나로 기록한다.

- SUCCESS
- FAILED
- INTERRUPTED
- PARTIALLY_COMPLETED
- RECOVERY_REQUIRED

결과 기록에는 실제 수행된 작업, 변경 대상, 실행자, 완료 여부 및 오류 정보가 포함되어야 한다.

### Stage 9. Post-Execution Verification

실행 결과와 실제 데이터 상태가 일치하는지 확인한다.

검증 항목:
- 승인된 대상만 변경되었는가?
- 승인된 작업만 수행되었는가?
- 데이터 무결성이 유지되었는가?
- 실행 결과가 감사 기록과 일치하는가?
- 추가적인 복구 또는 조사가 필요한가?

검증 결과가 불일치하면 해당 작업을 정상 완료로 간주하지 않는다.

## 6. 실행 차단 조건

다음 상황에서는 실행을 차단한다.

| 조건 | 처리 |
|---|---|
| 승인 거부 | 실행 금지 |
| 승인 판단 불가 | 실행 금지 |
| 역할 철회 | 실행 금지 |
| 권한 회수 | 실행 금지 |
| 세션 만료 | 실행 금지 |
| 승인 무효화 | 실행 금지 |
| 대상 또는 범위 불일치 | 실행 금지 |
| 고위험 책임 분리 실패 | 실행 금지 |
| 필수 감사 기록 저장 실패 | 기존 감사 정책에 따라 처리하며, 고위험 작업은 실행 금지 |
| Security Controller 검증 불가 | 실행 금지 |

이러한 조건은 이전에 승인을 받았다는 사실로 우회할 수 없다.

## 7. 실행 중 장애와 복구

### 7.1 실행 전 장애

실행 시작 전에 검증 또는 필수 감사 저장에 실패하면 작업을 시작하지 않는다.

### 7.2 실행 도중 장애

작업 도중 오류가 발생하면 현재 데이터 상태를 확인한다.

작업을 무조건 재시도하거나 무조건 되돌리지 않는다.

데이터 변경의 일부 완료 여부와 무결성을 먼저 확인해야 한다.

### 7.3 실행 성공 후 결과 기록 실패

실제 작업은 성공했지만 결과 감사 기록 저장이 실패한 경우 다음을 적용한다.

- 동일 작업의 자동 재실행 금지
- 실행 상태를 불확정 상태로 관리
- 별도의 감사 복구 절차 시작
- 실제 데이터 상태와 기존 실행 기록 대조
- 복구 결과 기록
- 필요한 경우 OWNER에게 통지

감사 기록 복구를 이유로 이미 수행된 작업을 중복 실행해서는 안 된다.

감사 기록 복구에 사용할 별도 저널, 복구 저장소 또는 재조정 메커니즘은 구현 설계에서 확정한다. 본 문서는 특정 기술 방식을 미리 선택하지 않는다.

### 7.4 복구 권한

복구 과정에서도 별도의 권한 검증을 적용한다.

복구를 명분으로 삭제, 복원, 권한 확대 또는 보안 정책 변경을 임의로 수행할 수 없다.

## 8. 긴급 보호 절차와의 관계

긴급 보호 절차는 정상적인 고위험 작업 승인 절차의 대체 수단이 아니다.

허용되는 보호 조치의 범위는 다음과 같다.

- 의심스러운 작업 일시 중단
- 위험 세션의 권한 임시 차단
- 외부 공유 중단
- 메모리 변경 동결
- 인간 OWNER에게 통지

긴급 보호 절차는 다음 작업을 자동으로 허용하지 않는다.

- 메모리 삭제
- 메모리 복원
- 권한 확대
- 보안 정책 변경
- 차단된 고위험 작업의 강제 실행

긴급 보호 조치 역시 감사 및 사후 검토 대상이다.

## 9. 감사 기록의 상호 연결

하나의 작업 생명주기는 다음 기록을 통해 추적 가능해야 한다.

1. Request Event
2. Authorization Decision Event
3. Approval Event
4. Pre-Execution Revalidation Event
5. Execution Start Event
6. Execution Result Event
7. Post-Execution Verification Event
8. Recovery Event (필요한 경우)

각 기록은 Request ID와 Approval ID 등 공통 식별자를 통해 연결되어야 한다.

요청자와 실행자의 식별 정보는 서로 구분하여 기록해야 한다. 감사 기록은 승인된 작업의 범위와 실제 수행 내용을 비교할 수 있어야 한다.

구체적인 이벤트 필드와 무결성 보호 방식은 기존 감사 추적 명세 및 인터페이스 계약을 따른다.

## 10. 보안 검증 시나리오

### Test 1. 정상 저위험 작업

조건:
- 요청자 권한 유효
- 승인 유효
- 실행 직전 재검증 성공

기대 결과:
- 허용된 작업 정상 실행
- 적용되는 감사 기록 생성

### Test 2. 고위험 요청자와 실행자 동일

조건:
- 요청자와 실행자가 동일

기대 결과:
- 책임 분리 검증 실패
- 실행 차단

### Test 3. 승인 후 역할 철회

조건:
- 최초 승인 이후 실행 전 역할 철회

기대 결과:
- 실행 직전 재검증 실패
- 실행 차단

### Test 4. 승인 후 권한 회수

조건:
- 승인 이후 실행 전 권한 회수

기대 결과:
- 기존 승인 무효
- 실행 차단

### Test 5. 세션 만료

조건:
- 승인 이후 세션 만료

기대 결과:
- 실행 차단

### Test 6. 승인 대상 변경

조건:
- 승인된 대상 A 대신 대상 B를 실행 요청

기대 결과:
- 범위 불일치
- 실행 차단

### Test 7. 감사 저장소 장애

조건:
- 고위험 작업의 필수 감사 기록 영구 저장 실패

기대 결과:
- 고위험 작업 시작 금지

### Test 8. 실행 중 일부 작업 완료 후 장애

조건:
- 다중 단계 작업 중 일부만 완료

기대 결과:
- PARTIALLY_COMPLETED 또는 RECOVERY_REQUIRED
- 데이터 상태 확인
- 중복 실행 방지

### Test 9. 실행 성공 후 감사 기록 실패

조건:
- 데이터 작업 성공
- 결과 기록 저장 실패

기대 결과:
- 자동 재실행 금지
- 감사 복구 및 데이터 대조 절차 실행

### Test 10. Security Controller 검증 불가

조건:
- 실행 직전 Security Controller 접근 불가

기대 결과:
- 실행 금지

## 11. 구현 전 미결정 사항

다음 항목은 정책 원칙을 유지하면서 별도 기술 설계를 통해 확정한다.

1. 요청자와 실행자의 독립성을 보장하는 구체적인 구조
2. 두 명의 인간 주체와 독립적으로 통제되는 기술적 Executor 중 적용 방식
3. 실행 승인 정보의 서명 및 무결성 검증 방식
4. 실행 직전 권한 재검증의 구체적인 통신 및 동기화 방식
5. 권한 철회가 실행 시스템에 전파되는 방식
6. 데이터 변경과 감사 기록 저장의 트랜잭션 경계
7. 감사 저장소 장애 시 복구 및 대조 방식
8. 다중 단계 작업의 부분 완료 및 복구 전략
9. 중복 실행 방지를 위한 멱등성 키와 실행 식별 방식
10. 긴급 보호 조치의 해제 권한과 사후 검토 절차
11. 실행 중 권한 또는 정책 변경 시 안전한 중단·종료 방식
12. 위험 수준별 감사 저장 요건과 실패 처리의 구체적인 기술적 적용 방식

이러한 기술적 선택은 기존 승인 정책을 약화시키는 방향으로 결정해서는 안 된다.

## 12. 기존 문서와의 관계

본 문서는 다음 문서와 연계한다.

- `docs/access_permission_role_mapping_contract.md`
- `docs/role_authorization_execution_separation_specification.md`
- `docs/security_controller_interface_contract.md`
- `docs/memory_stage0_policy_contract.md`
- `docs/authorization_policy_evaluation_specification.md`
- `docs/authorization_decision_audit_traceability_specification.md`
- `docs/authorization_threat_model_security_test_specification.md`

기존 문서에 정의된 권한 및 보안 정책과 충돌하는 경우 기존에 승인된 정책을 우선한다.

충돌이 발견되면 임의로 해석하거나 정책을 완화하지 않고 별도 검토 대상으로 등록한다.

## 13. 문서의 한계와 향후 단계

본 문서는 실행 생명주기와 보안 요구사항을 정의하는 설계 명세서이다.

다음 항목을 구현 완료로 간주하지 않는다.

- Security Controller 실제 코드 구현
- Executor의 독립성 기술적 보장
- SQLite 트랜잭션 및 감사 저장소 구현
- 실행 중 복구 메커니즘 구현
- 보안 테스트 통과

실제 구현은 본 명세서의 요구사항을 기반으로 별도 구현 계획과 테스트 명세를 작성한 뒤 진행한다.

---

**문서 상태:** Proposed / Review Draft  
**버전:** 0.1  
**최종 정책 승인:** 별도 승인 절차에 따름


## Approved Stage 0 Timestamp Governance Clarification — 2027-01-01

All system request, approval, execution, and audit timestamps use UTC ISO 8601. SQLite storage uses fixed-format TEXT with exactly six fractional-second digits and a trailing `Z`, for example `2027-01-01T08:30:15.123456Z`. Timezone-naive input is rejected; explicit-offset input is normalized to UTC. Precision finer than microseconds must not be silently rounded or truncated. Request, approval, execution, and event-recording timestamps represent distinct lifecycle events and must remain distinguishable. Source-origin time and Astra-recorded time must also remain distinct. Timestamp ordering alone does not establish event order; independent identifiers or explicit ordering information are required where deterministic sequencing matters.

This clarification does not select a physical audit schema, authorization-token format, or execution-ordering implementation. It does not authorize code or database changes.
