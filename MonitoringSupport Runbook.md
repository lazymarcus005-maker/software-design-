ต่อไปคือ **Monitoring / Support Runbook** ครับ
ส่วนนี้คุมว่าหลัง release แล้ว ถ้า user เจอปัญหา ทีมจะตรวจสอบและแก้ไขยังไง

---

# 1. หลักคิด

```text
Release เสร็จ ≠ งานจบ
Production ต้อง monitor ได้ และ support ต้อง trace ได้
```

สำหรับ Microservice Web API ต้องตอบให้ได้ว่า:

```text
request นี้ผ่าน service ไหนบ้าง
พังที่ service ไหน
error code คืออะไร
dependency ไหน timeout
user กระทบกี่คน
ต้อง rollback หรือแค่ปิด feature flag
```

---

# 2. สิ่งที่ต้อง monitor

สำหรับ Life Insurance Feature:

```text
Mobile → cxmyloan → cxmyinsurance → cxpayment / insurance-platform / AS400
```

ควร monitor อย่างน้อย:

```text
1. API traffic
2. Success rate
3. Error rate
4. Latency
5. Dependency timeout
6. Payment failure rate
7. Duplicate payment
8. Mobile crash/error
9. Feature flag status
```

---

# 3. Metrics ที่ควรมี

## Summary API

```text
life_insurance_summary_request_total
life_insurance_summary_success_total
life_insurance_summary_error_total
life_insurance_summary_latency_ms
life_insurance_summary_timeout_total
```

## Detail API

```text
life_insurance_detail_request_total
life_insurance_detail_success_total
life_insurance_detail_error_total
life_insurance_detail_latency_ms
```

## Payment API

```text
life_insurance_payment_request_total
life_insurance_payment_success_total
life_insurance_payment_failed_total
life_insurance_payment_pending_total
life_insurance_payment_duplicate_total
life_insurance_payment_latency_ms
```

## Dependency

```text
dependency_insurance_platform_timeout_total
dependency_as400_timeout_total
dependency_payment_platform_timeout_total
dependency_customer_api_error_total
```

---

# 4. Logs ที่ต้องมี

ทุก request ควรมี structured log แบบนี้:

```json
{
  "timestamp": "2026-06-06T10:30:00+07:00",
  "service": "cxmyloan",
  "traceId": "abc-123",
  "spanId": "span-001",
  "endpoint": "GET /loans/{loanId}/life-insurance/summary",
  "customerId": "C***123",
  "loanId": "LN123456",
  "policyNo": "POL***654",
  "statusCode": 200,
  "latencyMs": 245,
  "errorCode": null,
  "dependency": "cxmyinsurance"
}
```

ถ้า error:

```json
{
  "service": "cxmyinsurance",
  "traceId": "abc-123",
  "endpoint": "GET /insurance/life/policies/by-loan/{loanId}",
  "errorCode": "INSURANCE_PLATFORM_TIMEOUT",
  "dependency": "insurance-platform-api",
  "dependencyLatencyMs": 5000,
  "statusCode": 504
}
```

---

# 5. TraceId ต้องวิ่งครบ Flow

ต้อง propagate traceId:

```text
Mobile
→ cxmyloan
→ cxmyinsurance
→ insurance-platform-api
→ AS400
```

หรือ payment:

```text
Mobile
→ cxmyinsurance
→ cxpayment
→ payment-platform-api
```

ถ้า support ได้ traceId จาก user หรือ log ต้องค้นได้ครบทั้ง flow

```text
traceId = abc-123
```

แล้วเห็นว่า:

```text
cxmyloan success
cxmyinsurance timeout
insurance-platform-api no response
```

---

# 6. Dashboard ที่ควรมี

Dashboard สำหรับ feature นี้ควรมี:

```text
Life Insurance Summary
- request count
- success rate
- error rate
- p95 latency
- timeout count

Life Insurance Detail
- request count
- success rate
- error rate
- p95 latency

Life Insurance Payment
- payment success
- payment failed
- payment pending
- duplicate payment
- payment timeout

Dependencies
- insurance-platform latency/error
- AS400 latency/error
- payment-platform latency/error
- customer-api latency/error

Feature Flags
- summary flag status
- detail flag status
- payment flag status
```

---

# 7. Alert Rule ตัวอย่าง

## Summary / Detail

```text
Error rate > 5% for 10 minutes
→ alert backend/support

p95 latency > 3s for 10 minutes
→ alert backend/support

insurance-platform timeout > threshold
→ alert integration owner
```

## Payment

```text
payment failed rate > 3% for 5 minutes
→ alert payment/support

duplicate payment detected > 0
→ critical alert

payment pending spike
→ alert backend/payment owner

payment-platform timeout > threshold
→ alert payment-platform owner
```

Payment ต้องเข้มกว่า view flow เพราะกระทบเงินจริง/ธุรกรรม

---

# 8. Support Runbook ต้องมีอะไร

ไฟล์แนะนำ:

```text
support-runbook.md
```

เนื้อหาควรมี:

```text
1. Feature overview
2. Services involved
3. Feature flags
4. Common error codes
5. How to search logs
6. How to trace request
7. How to check dependency health
8. How to verify payment status
9. Rollback / disable feature steps
10. Escalation contact
```

---

# 9. ตัวอย่าง Support Runbook

```markdown
# Support Runbook: Life Insurance Feature

## Services
- mobile-app
- cxmyloan
- cxmyinsurance
- cxpayment
- insurance-platform-api
- as400-contract-api
- payment-platform-api

## Feature Flags
- life_insurance_summary_enabled
- life_insurance_detail_enabled
- life_insurance_payment_enabled

## Common Errors

| Error Code | Meaning | Action |
|---|---|---|
| CUSTOMER_NOT_OWNER | User cannot access this loan | Verify customer/loan mapping |
| LIFE_INSURANCE_NOT_FOUND | No policy found | Check policy data |
| INSURANCE_PLATFORM_TIMEOUT | Insurance platform timeout | Check dependency dashboard |
| AS400_CONTRACT_NOT_FOUND | Contract binding missing | Escalate to AS400 owner |
| PAYMENT_PLATFORM_TIMEOUT | Payment timeout | Check payment-platform status |
| PAYMENT_DUPLICATED | Duplicate payment request | Check idempotency log |

## Log Search
Search by:
- traceId
- loanId
- policyNo masked
- paymentId
- errorCode

## First Response Checklist
[ ] Get traceId / timestamp / customerId / loanId
[ ] Check feature flag status
[ ] Check cxmyloan logs
[ ] Check cxmyinsurance logs
[ ] Check dependency dashboard
[ ] Check payment status if payment issue
[ ] Decide: retry / wait / rollback flag / escalate
```

---

# 10. Incident Decision Rule

ใช้ rule แบบนี้:

```text
View summary/detail error
→ ถ้า error rate ต่ำ: monitor + investigate
→ ถ้า error rate สูง: disable summary/detail flag

Payment error
→ ถ้า payment failed spike: disable payment flag
→ ถ้ามี duplicate payment: disable payment immediately + incident
→ ถ้า payment pending spike: pause payment + reconcile
```

---

# 11. Escalation Matrix

ควรมี owner ชัด:

```text
cxmyloan issue
→ Backend Loan Team

cxmyinsurance issue
→ Backend Insurance Team

cxpayment issue
→ Payment Team

insurance-platform-api issue
→ Insurance Platform Owner

AS400 issue
→ Core System / AS400 Owner

payment-platform-api issue
→ Payment Platform Owner

Mobile crash
→ Mobile Team

Feature flag rollback
→ DevOps / Release Manager
```

---

# 12. Production Smoke Test หลัง Release

หลังเปิด flag ต้อง smoke test:

```text
[ ] Summary card visible for active policy user
[ ] No-policy user does not show card
[ ] Detail page opens
[ ] Payment button hidden/shown correctly
[ ] Payment disabled if flag off
[ ] Logs show traceId
[ ] Dashboard receives metrics
[ ] Error rate normal
```

สำหรับ payment:

```text
[ ] Test controlled payment flow
[ ] Verify payment status
[ ] Verify no duplicate transaction
[ ] Verify payment log/trace
```

---

# 13. Evidence หลัง Release

ต้องเก็บ:

```text
- release version
- flag status
- smoke test result
- dashboard result
- error rate
- latency
- incident/known issue
- approver
```

ตัวอย่าง:

```markdown
# Post Release Evidence

Feature: Life Insurance Summary
Release Time: 2026-06-06 22:00
Flag: life_insurance_summary_enabled=true
Smoke Test: Passed
Error Rate: 0.2%
p95 Latency: 450ms
Known Issue: None
Approver: PO / QA Lead / Tech Lead
```

---

# 14. สรุปสั้นสุด

```text
Monitoring บอกว่าระบบปกติไหม
Log/Trace บอกว่าพังตรงไหน
Runbook บอกว่า support ต้องทำอะไร
Alert บอกว่าเมื่อไหร่ต้องรีบแก้
Feature Flag ช่วยหยุดผลกระทบทันที
```

Rule สำคัญ:

```text
ทุก production feature ต้องมี dashboard + alert + runbook + rollback action
```

หัวข้อถัดไปควรเป็น **Traceability Matrix** เพื่อเชื่อมทุกอย่างตั้งแต่ Jira Story → Document → GitLab Issue → MR → Test → Release Evidence.
