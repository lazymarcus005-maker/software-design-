ต่อไปคือ **Traceability Matrix** ครับ
ตัวนี้ใช้เชื่อมทุกอย่างตั้งแต่ requirement ถึง production evidence

---

# 1. หลักคิด

Traceability Matrix คือ table ที่ตอบว่า:

```text
Story นี้อ้างเอกสารไหน
แก้ service/API ไหน
อยู่ GitLab issue ไหน
merge ด้วย MR ไหน
test case ไหนพิสูจน์
release version ไหน
evidence อยู่ตรงไหน
```

เป้าหมายคือเวลาถามว่า:

```text
Feature นี้ทำอะไรไปบ้าง?
API นี้เปลี่ยนจาก Story ไหน?
Bug นี้มาจาก MR ไหน?
QA test case ไหน cover?
Release แล้ว monitor ตรงไหน?
```

ทีมตอบได้ทันที

---

# 2. Flow ที่ต้อง trace

```text
Epic
→ Story
→ Story Document Package
→ Impacted Service/API
→ GitLab Issue
→ Branch
→ Merge Request
→ Test Case
→ Test Evidence
→ Release Evidence
→ Support/Runbook
```

---

# 3. Traceability Matrix ตัวอย่าง

## Story: LIFE-101 User can view life insurance summary

| Layer            | Reference                                                                                          |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| Epic             | LIFE-EPIC-001 Life Insurance Feature                                                               |
| Story            | LIFE-101 User can view life insurance summary                                                      |
| Sprint           | Sprint 1                                                                                           |
| Story Docs       | `/stories/sp1-view-life-insurance-summary/`                                                        |
| API Contract     | `cxmyloan/api-a.summary.openapi.yaml v1.0`                                                         |
| Mock Response    | `05-mock-response.json`                                                                            |
| Data Mapping     | `06-data-mapping.md`                                                                               |
| Error Catalog    | `08-error-catalog.md`                                                                              |
| Services         | `mobile-app`, `cxmyloan`, `cxmyinsurance`                                                          |
| Dependencies     | `customer-api`, `insurance-platform-api`, `as400-contract-api`                                     |
| GitLab Milestone | `LIFE-SP1 View Summary`                                                                            |
| GitLab Issues    | `mobile-app#101`, `cxmyloan#202`, `cxmyinsurance#303`                                              |
| Branches         | `feature/LIFE-101-summary-card`, `feature/LIFE-101-summary-api`, `feature/LIFE-101-policy-summary` |
| MRs              | `mobile-app!55`, `cxmyloan!88`, `cxmyinsurance!91`                                                 |
| Test Cases       | `TC-LIFE-SUM-001` to `TC-LIFE-SUM-008`                                                             |
| Test Evidence    | `/evidence/sit/life-summary/`                                                                      |
| Release Version  | `mobile 5.21.0`, `cxmyloan 1.14.0`, `cxmyinsurance 2.8.0`                                          |
| Feature Flag     | `life_insurance_summary_enabled`                                                                   |
| Monitoring       | `Life Insurance Dashboard / Summary Panel`                                                         |
| Runbook          | `/runbooks/life-insurance-support.md`                                                              |

---

# 4. Matrix แบบหลาย Story

| Epic           | Story            | Sprint | Docs           | APIs                                            | GitLab Issues                       | MRs                   | Test Cases       | Release |
| -------------- | ---------------- | ------ | -------------- | ----------------------------------------------- | ----------------------------------- | --------------------- | ---------------- | ------- |
| Life Insurance | LIFE-101 Summary | SP1    | `/sp1-summary` | `cxmyloan A v1.0`, `cxmyinsurance D/E/F v1.0`   | `mobile#101`, `loan#202`, `ins#303` | `!55`, `!88`, `!91`   | `TC-SUM-001~008` | R1      |
| Life Insurance | LIFE-102 Detail  | SP2    | `/sp2-detail`  | `cxmyloan B/C v1.0`, `cxmyinsurance A/B/C v1.0` | `mobile#104`, `loan#205`, `ins#306` | `!60`, `!94`, `!99`   | `TC-DET-001~010` | R1      |
| Life Insurance | LIFE-103 Payment | SP3    | `/sp3-payment` | `cxpayment A/B/C v1.0`, `cxmyloan A/B/C v1.1`   | `mobile#110`, `pay#301`, `ins#330`  | `!72`, `!120`, `!131` | `TC-PAY-001~015` | R2      |

---

# 5. ควรเก็บ Matrix ไว้ที่ไหน

แนะนำเก็บในระดับ Feature/Epic:

```text
life-insurance-feature/
├── epic/
├── stories/
├── services/
├── evidence/
├── runbooks/
└── traceability-matrix.md
```

เพราะ matrix ต้องเห็นภาพรวมข้ามหลาย Story

---

# 6. Template ที่ใช้ได้เลย

```markdown
# Traceability Matrix: Life Insurance Feature

| Field | Value |
|---|---|
| Epic | |
| Story | |
| Sprint | |
| Story Docs | |
| Impacted Services | |
| Impacted APIs | |
| Contract Version | |
| Dependencies | |
| GitLab Milestone | |
| GitLab Issues | |
| Branches | |
| Merge Requests | |
| Test Cases | |
| Test Evidence | |
| Release Version | |
| Feature Flag | |
| Monitoring Dashboard | |
| Runbook | |
| Notes / Risk | |
```

---

# 7. ใครเป็น Owner

```text
Owner หลัก: Tech Lead / SA
Contributor: Mobile Lead, Backend Lead, QA Lead, DevOps
Reviewer: PO/BA, QA Lead, Release Manager
Consumer: Dev, QA, Support, Auditor
```

ทำไม Tech Lead/SA เป็น owner:

```text
เพราะต้องเห็นทั้ง Story, service, API, code, test, release
```

---

# 8. ใช้ตอนไหน

## ก่อน Sprint

ใช้ดูว่า Story พร้อมไหม:

```text
Story มี docs ครบไหม
API contract มีไหม
dependency ชัดไหม
```

## ระหว่าง Sprint

ใช้ track progress:

```text
Issue/MR ไหนยังไม่เสร็จ
API ไหนยังไม่ update
test case ไหนยังไม่ผ่าน
```

## ก่อน Release

ใช้ release checklist:

```text
ทุก Story มี MR merge แล้วไหม
QA evidence ครบไหม
feature flag พร้อมไหม
runbook พร้อมไหม
```

## หลัง Production

ใช้ support/audit:

```text
ปัญหานี้มาจาก Story ไหน
MR ไหนแก้
test case ไหนควร cover
```

---

# 9. Rule สำคัญ

```text
ถ้าไม่มี traceability
ทีมจะรู้แค่ว่า “งานเสร็จ”
แต่ไม่รู้ว่า “เสร็จครบไหม”
```

ดังนั้นทุก Story ควรมี reference ครบ:

```text
Story → Docs → APIs → GitLab Issues → MRs → Test Cases → Evidence
```

---

# 10. สรุปสั้นสุด

```text
Traceability Matrix = แผนที่เชื่อมงานทั้งหมด
```

ใช้เพื่อ:

```text
ตามงาน
กันตกหล่น
ตรวจ release readiness
debug production
audit ย้อนหลัง
```

สำหรับทีมคุณ ผมแนะนำให้ทำไฟล์เดียวระดับ Feature:

```text
traceability-matrix.md
```

แล้ว update ทุกครั้งที่มี Story, API, GitLab issue, MR, test evidence หรือ release evidence เพิ่มขึ้น.
