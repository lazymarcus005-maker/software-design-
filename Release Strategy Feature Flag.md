ต่อไปคือ **Release Strategy / Feature Flag** ครับ
ส่วนนี้คุมว่า backend/mobile deploy ยังไงให้ปลอดภัย โดยเฉพาะกรณี microservice หลายตัว release ไม่พร้อมกัน

---

# 1. หลักคิด

```text
Deploy ≠ Release
```

ความหมาย:

```text
Deploy = เอา code ขึ้น environment
Release = เปิดให้ user ใช้งานจริง
```

ดังนั้นทีมควร deploy code ล่วงหน้าได้ แต่ยังไม่เปิด feature จนกว่าจะพร้อม

---

# 2. ทำไมต้องใช้ Feature Flag

ในเคส Life Insurance มีหลายส่วน:

```text
Mobile App
cxmyloan
cxmyinsurance
cxpayment
insurance-platform-api
as400-contract-api
payment-platform-api
```

ถ้าทุกอย่างต้องพร้อมพร้อมกัน จะเสี่ยงมาก

Feature Flag ช่วยให้:

```text
- deploy backend ก่อนได้
- mobile release ก่อนได้
- ปิด feature ได้ถ้ามีปัญหา
- เปิดเฉพาะ internal user ได้
- เปิดทีละกลุ่ม user ได้
- rollback โดยไม่ต้อง deploy ใหม่
```

---

# 3. Feature Flag ที่แนะนำ

สำหรับ Life Insurance ควรแยก flag ตาม capability:

```text
life_insurance_summary_enabled
life_insurance_detail_enabled
life_insurance_payment_enabled
```

ไม่ควรมี flag เดียวใหญ่ ๆ แบบ:

```text
life_insurance_enabled
```

เพราะถ้า payment มีปัญหา แต่ summary/detail ใช้ได้ จะปิดแค่ payment ไม่ได้

---

# 4. ตัวอย่าง Flag Behavior

## Summary Flag

```text
life_insurance_summary_enabled = true
→ Mobile แสดง Life Insurance card

life_insurance_summary_enabled = false
→ Mobile ซ่อน Life Insurance card
```

## Detail Flag

```text
life_insurance_detail_enabled = true
→ User กดเข้า detail ได้

life_insurance_detail_enabled = false
→ ซ่อนปุ่ม/disable navigation
```

## Payment Flag

```text
life_insurance_payment_enabled = true
→ แสดงปุ่มจ่ายเบี้ย

life_insurance_payment_enabled = false
→ ซ่อนปุ่มจ่ายเบี้ย แต่ยังดูข้อมูลได้
```

---

# 5. Release Plan ตาม Sprint

## Sprint 1: Summary

Deploy:

```text
cxmyinsurance summary API
cxmyloan summary API
mobile summary card
```

Release:

```text
เปิด flag เฉพาะ internal user ก่อน
```

Flag:

```text
life_insurance_summary_enabled=true for internal
life_insurance_summary_enabled=false for all users
```

---

## Sprint 2: Detail

Deploy:

```text
cxmyinsurance detail API
cxmyloan detail API
mobile detail screen
```

Release:

```text
เปิด detail ให้กลุ่ม internal / pilot users
```

Flag:

```text
life_insurance_detail_enabled=true
```

---

## Sprint 3: Payment

Deploy:

```text
cxpayment integration
cxmyinsurance payment API
mobile payment flow
```

Release:

```text
เปิด payment ช้ากว่า summary/detail
```

Flag:

```text
life_insurance_payment_enabled=false initially
```

แล้วค่อยเปิด:

```text
internal users → pilot users → 10% users → 50% users → 100%
```

---

# 6. Deployment Order

สำหรับ microservice ควร deploy จาก dependency ล่างขึ้นบน

ตัวอย่าง payment flow:

```text
payment-platform-api config ready
↓
cxpayment
↓
cxmyinsurance
↓
cxmyloan
↓
mobile app / remote config
↓
feature flag enabled
```

สำหรับ summary flow:

```text
insurance-platform-api / AS400 ready
↓
cxmyinsurance
↓
cxmyloan
↓
mobile
↓
feature flag enabled
```

---

# 7. Backward Compatibility

เพราะ mobile/backend อาจ release ไม่พร้อมกัน ต้องทำ API ให้ backward compatible

ควรทำ:

```text
- เพิ่ม optional field ได้
- field เดิมห้ามลบทันที
- enum ใหม่ mobile ต้อง handle unknown ได้
- response เดิมต้องยังใช้ได้
- mobile ต้องไม่ crash ถ้า field หาย/null
```

ไม่ควรทำ:

```text
- rename field ทันที
- delete field ทันที
- เปลี่ยน type field
- เปลี่ยน meaning field โดยไม่ version
```

---

# 8. Release Gate

ก่อนเปิด flag ต้องผ่าน checklist:

```text
[ ] Backend deployed
[ ] Mobile version ready
[ ] API contract verified
[ ] SIT/UAT passed
[ ] Test data verified
[ ] Monitoring dashboard ready
[ ] Error alert ready
[ ] Rollback plan ready
[ ] Support runbook ready
[ ] PO/Business approval received
```

สำหรับ payment เพิ่ม:

```text
[ ] Idempotency verified
[ ] Duplicate payment test passed
[ ] Payment reconciliation checked
[ ] Timeout/failure behavior verified
```

---

# 9. Rollback Strategy

ควรมี rollback 2 ระดับ

## Level 1: Feature Flag Rollback

ใช้ก่อนเสมอ

```text
life_insurance_payment_enabled=false
```

ผลลัพธ์:

```text
ซ่อน payment feature ทันที
ไม่ต้อง redeploy
summary/detail ยังใช้ได้
```

## Level 2: Service Rollback

ใช้เมื่อ backend code มีปัญหาหนัก

```text
rollback cxmyinsurance version
rollback cxmyloan version
rollback cxpayment version
```

---

# 10. Rollback Trigger

กำหนด trigger ไว้ชัด:

```text
- error rate สูงผิดปกติ
- payment failed rate สูง
- duplicate payment detected
- latency เกิน threshold
- mobile crash increase
- external dependency timeout spike
- complaint/call center spike
```

ตัวอย่าง:

```text
ถ้า payment error rate > 5% ภายใน 15 นาที
→ ปิด life_insurance_payment_enabled
```

---

# 11. Release Evidence

หลัง release ต้องเก็บ evidence:

```text
- deployed version
- enabled flag
- release time
- smoke test result
- dashboard screenshot/link
- error rate after release
- rollback status
- approver
```

ตัวอย่าง:

```markdown
# Release Evidence: Life Insurance Summary

Release Date: 2026-06-06
Mobile Version: 5.21.0
cxmyloan Version: 1.14.0
cxmyinsurance Version: 2.8.0

Feature Flag:
life_insurance_summary_enabled=true

Smoke Test:
Passed

Monitoring:
Error rate normal
Latency normal

Approver:
PO / Tech Lead / QA Lead
```

---

# 12. GitLab/Jira Tracking

ใน Jira Story หรือ Release ticket ควรมี:

```text
- release version
- feature flag name
- deployment order
- rollback plan
- smoke test checklist
- release evidence
```

ใน GitLab MR ควรระบุ:

```text
Feature Flag:
life_insurance_summary_enabled

Release Note:
Deploy safe while flag is off
```

---

# 13. สรุป Rule

```text
Deploy code ก่อนได้
แต่ Release feature ต้องผ่าน flag/gate

แยก flag ตาม capability:
summary / detail / payment

เปิด feature แบบ progressive:
internal → pilot → percentage rollout → all users

Rollback แรกควรใช้ feature flag
Rollback service ใช้เมื่อจำเป็น

ทุก release ต้องมี evidence
```

สรุปสั้นสุด:

```text
Feature Flag ทำให้ release ปลอดภัย
Deploy ได้ก่อน เปิดจริงทีหลัง
มีปัญหาให้ปิด feature ก่อน rollback code
```
