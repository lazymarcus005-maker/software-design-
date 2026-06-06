ต่อไปคือ **Versioning ของ API / Contract / Document** ครับ

เพราะเราคุยไปแล้วว่า Story แต่ละ Sprint อาจแก้ API ซ้ำ เช่น:

```text
SP1: cxmyloan API A v1.0
SP3: cxmyloan API A updated
```

ถ้าไม่มี versioning จะงงทันทีว่า Mobile ใช้ contract ไหน, QA test ตามไฟล์ไหน, MR ไหนเปลี่ยนอะไร

---

# 1. หลักคิด

```text
API Contract / Document ต้อง version ได้
Story ต้อง reference version ที่ใช้
Change ต้องมี changelog
```

เป้าหมายคือ trace ได้แบบนี้:

```text
Jira Story LIFE-101
→ API Contract cxmyloan.summary v1.0
→ GitLab MR !88
→ Test Case TC-001
```

หรือ:

```text
Jira Story LIFE-203
→ API Contract cxmyloan.summary v1.1
→ Change: add canPayPremium
→ GitLab MR !144
→ Regression Test TC-001, TC-009
```

---

# 2. Versioning ระดับ API

แนะนำใช้ 2 ชั้น:

```text
Public API Version
Contract Revision
```

## Public API Version

อยู่ใน path หรือ header:

```http
/api/v1/loans/{loanId}/life-insurance/summary
```

ใช้เมื่อมี breaking change ใหญ่

## Contract Revision

อยู่ในเอกสาร / changelog:

```text
cxmyloan.summary.openapi.yaml
Contract Version: 1.1
```

ใช้ track การเปลี่ยนแปลงระหว่าง Sprint

---

# 3. ตัวอย่าง Version

## SP1

```text
Story: User can view life insurance summary
API: GET /api/v1/loans/{loanId}/life-insurance/summary
Contract Version: 1.0
```

Response:

```json
{
  "loanId": "LN123456",
  "hasLifeInsurance": true,
  "policyNo": "POL987654",
  "insuranceStatus": "ACTIVE",
  "premiumAmount": 1200.00,
  "paymentStatus": "UNPAID"
}
```

## SP3 มี requirement เพิ่ม

เพิ่ม field:

```json
{
  "canPayPremium": true
}
```

ถ้าเป็น backward compatible:

```text
API Path: /api/v1/loans/{loanId}/life-insurance/summary
Contract Version: 1.1
Change Type: Non-breaking
```

ไม่ต้องขึ้น `/v2` เพราะแค่เพิ่ม optional field

---

# 4. Breaking vs Non-breaking Change

## Non-breaking Change

ทำใน `/v1` ได้ แต่ต้อง update contract revision

ตัวอย่าง:

```text
- เพิ่ม optional field
- เพิ่ม enum ใหม่ แต่ consumer handle unknown ได้
- เพิ่ม error code ใหม่ที่ไม่เปลี่ยน behavior หลัก
- เพิ่ม metadata object
```

## Breaking Change

ควรขึ้น `/v2` หรือทำ compatibility layer

ตัวอย่าง:

```text
- rename field
- delete field
- change data type
- change meaning ของ field
- เปลี่ยน HTTP status จาก 200 เป็น 404
- เปลี่ยน enum เดิมจน consumer พัง
- required field ใหม่ใน request
```

---

# 5. Document Versioning

ทุก Story Package ควรมีไฟล์นี้:

```text
00-change-log.md
```

ตัวอย่าง:

```markdown
# Change Log

| Version | Date | Story | Change | Type | Owner |
|---|---|---|---|---|---|
| 1.0 | 2026-06-06 | LIFE-101 | Initial summary contract | Initial | Backend Lead |
| 1.1 | 2026-06-20 | LIFE-203 | Add canPayPremium | Non-breaking | Backend Lead |
| 2.0 | 2026-07-01 | LIFE-301 | Rename policyNo to policyNumber | Breaking | Tech Lead |
```

---

# 6. Story ต้อง reference contract version

ใน `02-impact-analysis.md` หรือ `04-api-contract.openapi.yaml` ต้องเขียนชัด:

```markdown
## Impacted APIs

| Service | API | Contract Version | Change Type |
|---|---|---:|---|
| cxmyloan | summary API | 1.1 | update |
| cxmyinsurance | policy detail API | 1.0 | use |
| cxpayment | create payment API | 1.0 | new |
```

แบบนี้ QA และ Mobile รู้ว่า test ตาม version ไหน

---

# 7. Naming ที่แนะนำ

```text
services/cxmyloan/api-a.summary.openapi.yaml
services/cxmyloan/api-a.summary.changelog.md
services/cxmyloan/api-a.summary.examples.json
```

หรือถ้าอยากเก็บ version เป็น folder:

```text
services/cxmyloan/summary/
├── v1/
│   ├── openapi.yaml
│   ├── examples.json
│   └── changelog.md
└── v2/
    ├── openapi.yaml
    └── changelog.md
```

แบบแรกง่ายกว่า
แบบสองเหมาะเมื่อมี breaking version หลายชุด

---

# 8. Versioning Rule ที่ควรใช้ในทีม

```text
เพิ่ม optional field
→ contract revision +0.1

เปลี่ยน behavior ภายใน แต่ response เดิม
→ contract revision +0.1 + test update

เปลี่ยน field/type/status ที่ทำ consumer พัง
→ new API version v2 หรือ compatibility plan

แก้ typo/doc/sample ไม่กระทบ code
→ patch/change log note

ทุก change
→ update changelog + link Jira Story + link MR
```

---

# 9. GitLab MR ต้องระบุ version

ใน MR description ควรมี:

```markdown
## Contract Change

API:
GET /api/v1/loans/{loanId}/life-insurance/summary

Contract:
v1.0 → v1.1

Change Type:
Non-breaking

Change:
- add canPayPremium
- add paymentEligibility

Related Story:
LIFE-203
```

---

# 10. สรุปสั้นสุด

```text
API path version ใช้กับ breaking change ใหญ่
Contract revision ใช้ track change ระหว่าง story/sprint
Story ต้องอ้าง contract version
Document ต้องมี changelog
MR ต้องบอก contract change
Breaking change ต้องมี compatibility plan
```

สำหรับทีมคุณ ผมแนะนำใช้มาตรฐานนี้:

```text
/api/v1/... คงไว้ถ้า backward compatible
Contract Version 1.0 → 1.1 → 1.2
ขึ้น /api/v2 เฉพาะ breaking change
```
