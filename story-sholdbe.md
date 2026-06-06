ได้ครับ สรุปแนวทางที่เราจะไปแบบชัด ๆ

---

# 1. แนวทาง Story ที่ควรใช้

## หลักหลัก

ให้ใช้แนวทาง:

```text
Business Story เป็นแกนหลัก
Mobile / Backend / QA แยกเป็น Task ใต้ Story
Backend Capability / Enabler แยกเป็น Story เฉพาะเมื่อมีเหตุผลจริง
```

ไม่ควรแยก Story ตามทีมตั้งแต่แรก เช่น Mobile Story / Backend Story / QA Story ถ้างานนั้นทำเพื่อจบ business outcome เดียวกัน

---

# 2. โครง Backlog ที่แนะนำ

```text
Portfolio / Product
└── Application Team Backlog

    ├── Product Area: Mobile Finance App
    │   └── Epic: Life Insurance Feature
    │       ├── Story: User can view life insurance summary
    │       │   ├── Task: Finalize API contract
    │       │   ├── Task: Mobile create summary component
    │       │   ├── Task: Mobile implement with mock response
    │       │   ├── Task: cxmyloan expose summary API
    │       │   ├── Task: cxmyinsurance retrieve summary data
    │       │   ├── Task: Mobile integrate real API
    │       │   ├── Task: QA test summary scenarios
    │       │   └── Task: Update API contract / test evidence
    │       │
    │       ├── Story: User can view policy detail
    │       │   ├── Task: Finalize API contract
    │       │   ├── Task: Mobile create detail screen
    │       │   ├── Task: cxmyloan expose detail API
    │       │   ├── Task: cxmyinsurance retrieve policy detail
    │       │   ├── Task: Mobile integrate real API
    │       │   └── Task: QA test detail scenarios
    │       │
    │       └── Story: User can pay premium
    │           ├── Task: Finalize payment API contract
    │           ├── Task: Mobile create payment flow
    │           ├── Task: cxmyinsurance submit premium payment
    │           ├── Task: cxpayment integrate payment-platform-api
    │           ├── Task: Add idempotency / duplicate payment protection
    │           ├── Task: Mobile integrate real payment API
    │           └── Task: QA test payment scenarios

    ├── Product Area: Messaging Gateway System
    │   └── Epic: Gateway Reliability
    │       ├── Story: Retry failed outbound messages
    │       ├── Story: Store message audit log
    │       └── Story: Expose delivery metrics

    └── Product Area: Engineering Enablement
        ├── Epic: API Quality Standardization
        │   ├── Enabler: Add contract test pipeline
        │   ├── Enabler: Add traceId propagation
        │   └── Enabler: Add shared error response standard
        │
        └── Epic: Dependency Upgrade
            ├── Enabler: Upgrade Mobile library version
            ├── Enabler: Upgrade cxmyinsurance library version
            ├── Enabler: Upgrade cxmyloan library version
            └── Enabler: Regression test upgraded services
```

---

# 3. Rule การแยก Story / Task / Enabler / Spike

## ใช้ Business Story เมื่อ

เป็นสิ่งที่ user / PO review ได้เป็น business outcome

ตัวอย่าง:

```text
User can view life insurance summary
User can view policy detail
User can pay premium
```

---

## ใช้ Task เมื่อ

เป็นงานย่อยเพื่อทำให้ Business Story นั้น Done

ตัวอย่าง:

```text
Mobile create summary component
cxmyloan expose summary API
cxmyinsurance retrieve summary data
QA test summary scenarios
Update API contract
```

---

## ใช้ Backend Capability Story / Enabler เมื่อ

Backend work มี value แยกจาก Mobile journey หรือใหญ่พอที่จะ track แยก

ควรแยกเมื่อเข้าเงื่อนไขเหล่านี้:

```text
- API ใช้ซ้ำได้หลาย consumer
- มี external dependency ใหญ่ เช่น AS400 / payment-platform / insurance-platform
- มี technical risk สูง
- release แยกจาก Mobile ได้
- ต้อง track backend capacity แยก
- scope ใหญ่เกินเป็น task
```

ตัวอย่าง:

```text
cxmyinsurance provides reusable policy summary API
cxpayment supports idempotent premium payment
Add contract test pipeline
```

---

## ใช้ Spike เมื่อ

ยังไม่รู้คำตอบ ต้องทดลองหรือ validate ก่อน

ตัวอย่าง:

```text
Spike: Validate policy lookup from insurance-platform-api and AS400
Spike: Validate premium payment flow with payment-platform-api
```

Output ของ Spike ต้องมี:

```text
- conclusion
- recommendation
- API behavior
- risk
- decision
```

---

# 4. อายุของ Story

แนวทาง:

```text
1 Story ควรจบภายใน 1 Sprint
```

ถ้าเกิน 1 Sprint บ่อย ๆ แปลว่า Story ใหญ่เกินหรือ readiness ไม่พอ

Rule:

```text
1–3 points = เล็ก
5–8 points = ดี
13 points = ใหญ่แต่ยังรับได้
21+ points = ควร split
```

ถ้า Story ไม่จบใน Sprint:

```text
- ถือว่า Not Done
- ไม่ควรนับ point
- กลับไป refine / split / re-plan
```

---

# 5. Mobile ต้องรอ Backend ไหม

คำตอบ:

```text
Mobile ไม่ควรรอ Backend coding เสร็จ
แต่ต้องรอ API Contract ที่ stable พอ
```

Flow ที่ควรทำ:

```text
1. Finalize API Contract
2. Mobile coding with mock response
3. Backend coding from same contract
4. Contract test
5. Mobile integrate real API
6. QA E2E test
```

ดังนั้นใน Story ควรมี task แบบนี้:

```text
Task: Finalize API contract
Task: Mobile implement with mock response
Task: Backend implement API
Task: Mobile integrate real API
Task: QA verify E2E
```

Story จะ Done ได้ก็ต่อเมื่อ:

```text
Mobile + Backend integrate จริงแล้ว
QA verify แล้ว
```

ไม่ใช่ Done ตอน Mobile ทำ mock เสร็จ

---

# 6. เอกสารที่ต้องมี

แบ่งเป็น 3 ระดับ:

```text
Business Level
Design Level
Delivery Level
```

---

## A. Business Level

### 1. Business Requirement

ต้องตอบ:

```text
- business objective คืออะไร
- business value คืออะไร
- in scope คืออะไร
- out of scope คืออะไร
- user group คือใคร
```

ตัวอย่างไฟล์:

```text
01-business-requirement.md
```

---

### 2. User Story + Acceptance Criteria

ต้องมีทุก Story

```text
02-story-acceptance-criteria.md
```

ต้องมี:

```text
- User Story
- Acceptance Criteria
- happy path
- empty path
- error path
- business rule หลัก
```

ตัวอย่าง AC:

```gherkin
Given user has active life insurance
When user opens My Loan screen
Then system displays Life Insurance summary card

Given user has no life insurance
When user opens My Loan screen
Then system does not display Life Insurance summary card

Given insurance service timeout
When user opens My Loan screen
Then system displays retry/error state
```

---

## B. Design Level

### 3. UI / UX Behavior Spec

สำหรับ Mobile Dev

```text
03-ui-behavior.md
```

ต้องมี:

```text
- screen name
- component name
- display fields
- display rules
- loading state
- empty state
- error state
- timeout state
- retry behavior
```

ตัวอย่าง:

```text
hasLifeInsurance=true → show card
hasLifeInsurance=false → hide card
paymentStatus=UNPAID → show pay button
paymentStatus=PAID → hide pay button
```

---

### 4. API Contract

สำหรับ Mobile + Backend + QA ใช้ร่วมกัน

```text
04-api-contract.openapi.yaml
```

ต้องมี:

```text
- endpoint
- method
- path parameter
- query parameter
- request body
- response body
- error response
- HTTP status code
- field type
- enum
- nullable rule
- sample payload
```

---

### 5. Mock Response

เพื่อให้ Mobile coding ได้โดยไม่ต้องรอ Backend

อาจอยู่ใน API Contract หรือแยกไฟล์:

```text
05-mock-response.json
```

ต้องมีอย่างน้อย:

```text
- success response
- empty response
- error response
- timeout/error sample
```

---

### 6. Data Mapping Spec

สำหรับ Backend / QA

```text
06-data-mapping.md
```

ต้องมี:

```text
- target field
- source service
- source field
- mapping rule
- default value
- status mapping
- formatting rule
```

ตัวอย่าง:

```text
policy_status A → ACTIVE
policy_status E → EXPIRED
premium_amount → decimal 2 digits
next_due_date → yyyy-MM-dd
```

---

### 7. Dependency Contract

สำหรับ Microservice integration

```text
07-dependency-contract.md
```

ต้องมี:

```text
- service caller
- service provider
- endpoint
- purpose
- request/response
- timeout
- retry
- failure handling
```

ตัวอย่าง dependency:

```text
cxmyloan → cxmyinsurance
cxmyinsurance → insurance-platform-api
cxmyinsurance → as400-contract-api
cxmyinsurance → payment-platform-api
```

---

### 8. Error Catalog

สำหรับ Backend + Mobile + QA

```text
08-error-catalog.md
```

ต้องมี:

```text
- error code
- HTTP status
- meaning
- cause
- mobile behavior
- retryable หรือไม่
```

ตัวอย่าง:

```text
CUSTOMER_NOT_OWNER | 403 | Show generic error
INSURANCE_SERVICE_TIMEOUT | 504 | Show retry
INTERNAL_ERROR | 500 | Show generic error
```

---

### 9. Sequence Diagram

ควรมีเมื่อมีหลาย service

```text
09-sequence-diagram.md
```

ใช้แสดง flow เช่น:

```text
Mobile → cxmyloan → cxmyinsurance → insurance-platform-api → AS400
```

---

### 10. State Diagram / Status Mapping

ควรมีเมื่อมี status สำคัญ เช่น policy/payment

```text
10-state-transition.md
```

ตัวอย่าง:

```text
Policy:
PENDING → ACTIVE → EXPIRED
ACTIVE → CANCELLED

Payment:
UNPAID → PENDING → PAID
FAILED → PENDING → PAID
```

---

### 11. Security Spec

ควรมีทุก API ที่เกี่ยวกับข้อมูลลูกค้า/การเงิน

```text
11-security-spec.md
```

ต้องมี:

```text
- authentication
- authorization
- required scope
- ownership validation
- PII masking
- sensitive logging rule
```

---

### 12. Observability Spec

สำหรับ production support

```text
12-observability-spec.md
```

ต้องมี:

```text
- traceId
- structured log fields
- metrics
- dependency latency
- error code logging
- audit log requirement
```

---

### 13. Resilience Spec

ควรมีเมื่อ call dependency หลายตัว

```text
13-resilience-spec.md
```

ต้องมี:

```text
- timeout
- retry
- circuit breaker
- fallback
- idempotency
```

สำหรับ payment ต้องมี:

```text
- idempotency key
- duplicate payment protection
- retry rule
```

---

## C. Delivery Level

### 14. Test Plan / Test Cases

สำหรับ QA และ Dev

```text
14-test-cases.md
```

ต้องมี:

```text
- happy path
- empty case
- error case
- timeout case
- permission case
- regression case
- E2E case
```

ตัวอย่าง:

```text
TC-001 User has active policy → show card
TC-002 User has no policy → hide card
TC-003 Insurance timeout → show retry
TC-004 Customer not owner → no data leaked
```

---

### 15. Contract Test Spec

ควรมีถ้า Mobile/Backend coding parallel

```text
15-contract-test.md
```

ต้อง validate:

```text
- field exists
- field type correct
- enum correct
- nullable rule correct
- error schema correct
```

---

### 16. Release Checklist

```text
16-release-checklist.md
```

ต้องมี:

```text
- config พร้อม
- secret พร้อม
- API deployed
- mobile feature flag พร้อม
- smoke test ผ่าน
- monitoring พร้อม
- rollback plan พร้อม
```

---

### 17. Rollback Plan / Feature Flag

```text
17-rollback-plan.md
```

ต้องมี:

```text
- rollback trigger
- disable feature flag
- rollback backend service
- rollback mobile config
- known impact
```

---

# 7. Minimum Document Package ที่แนะนำจริง

ถ้าจะให้ practical ไม่เยอะเกินไป ผมแนะนำบังคับขั้นต่ำแบบนี้:

```text
life-insurance-summary/
├── 01-story-acceptance-criteria.md
├── 02-ui-behavior.md
├── 03-api-contract.openapi.yaml
├── 04-mock-response.json
├── 05-data-mapping.md
├── 06-dependency-contract.md
├── 07-error-catalog.md
└── 08-test-cases.md
```

ถ้า Story มีหลาย microservice / payment / external dependency ให้เพิ่ม:

```text
├── 09-sequence-diagram.md
├── 10-security-spec.md
├── 11-observability-spec.md
├── 12-resilience-spec.md
├── 13-contract-test.md
├── 14-release-checklist.md
└── 15-rollback-plan.md
```

---

# 8. Definition of Ready ก่อน Dev เริ่ม Coding

Story จะเข้า Sprint ได้เมื่อมี:

```text
[ ] Business goal ชัด
[ ] Acceptance Criteria ชัด
[ ] UI behavior ชัด
[ ] API contract reviewed
[ ] Mock response พร้อม
[ ] Data mapping ชัด
[ ] Dependency service ชัด
[ ] Error cases ชัด
[ ] Test data พร้อมหรือมีแผน
[ ] Security rule ชัด
[ ] Logging / trace requirement ชัด
[ ] QA รู้ว่าจะ test อะไร
```

ถ้าขาด 3 อย่างนี้ ห้ามเริ่ม coding:

```text
1. Acceptance Criteria
2. API Contract
3. Mock Response / Data Mapping
```

---

# 9. Definition of Done ของ Story

Story จะ Done ได้เมื่อ:

```text
[ ] Mobile implemented
[ ] Backend implemented
[ ] Mobile integrated real API
[ ] API response matches contract
[ ] QA test passed
[ ] Error / empty / loading state tested
[ ] Logs / traceId verified
[ ] API contract updated
[ ] Test evidence attached
[ ] Feature flag / release readiness checked
```

สำคัญที่สุด:

```text
Mobile mock done ≠ Story done
Backend API done ≠ Story done
QA E2E passed = Story close ได้
```

---

# 10. สรุป Final Direction

แนวทางที่เราจะใช้คือ:

```text
1. ใช้ Business Story เป็นแกน
2. แยก Mobile / Backend / QA เป็น Task
3. ให้ Mobile และ Backend coding parallel จาก API Contract
4. ไม่ให้ Mobile รอ Backend implementation
5. Story ต้องจบใน 1 Sprint
6. Story จะ Done เมื่อ integrate จริงและ QA verify แล้ว
7. Backend Capability / Enabler แยกเป็น Story เฉพาะเมื่อ reusable, risk สูง, หรือเป็นคนละ workstream
8. เอกสารต้องทำให้ทุกทีม coding/test จาก spec เดียวกันได้
```

สั้นที่สุด:

```text
Business Story เดียว
Contract-first
Parallel coding
Integration task
QA E2E
Done ภายใน Sprint
```

เอกสารขั้นต่ำ:

```text
Story + AC
UI Behavior
API Contract
Mock Response
Data Mapping
Dependency Contract
Error Catalog
Test Cases
```

เอกสารเพิ่มเมื่อซับซ้อน:

```text
Sequence Diagram
Security Spec
Observability Spec
Resilience Spec
Contract Test
Release / Rollback Plan
```
