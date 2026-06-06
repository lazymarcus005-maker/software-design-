ต่อไปคือ **Change Management ระหว่าง Sprint** ครับ

เพราะในงานจริง Story เข้า Sprint แล้วมักเจอ:

```text
requirement เปลี่ยน
API contract เปลี่ยน
dependency response ไม่ตรง spec
Mobile ต้องการ field เพิ่ม
QA เจอ case ใหม่
external service delay
```

ถ้าไม่มี rule จะกลายเป็น scope creep ทันที

---

# 1. หลักคิด

```text
Sprint ไม่ใช่ห้ามเปลี่ยน 100%
แต่ทุก change ต้องถูกประเมิน impact ก่อนทำ
```

ทุก change ต้องตอบ 4 คำถาม:

```text
1. เปลี่ยนอะไร?
2. กระทบ Story/Task/API/Test อะไร?
3. ยังจบใน Sprint ได้ไหม?
4. ต้อง update document / estimate / GitLab issue ไหม?
```

---

# 2. Change Type

## Type A: Minor Change

ตัวอย่าง:

```text
- เปลี่ยน wording บน UI
- เพิ่ม label
- เปลี่ยน display format เล็กน้อย
- แก้ mock response sample ให้ตรง contract
```

แนวทาง:

```text
ทำใน Sprint ได้
update document
ไม่ต้อง re-estimate ใหญ่
แจ้งทีมใน daily/refinement note
```

---

## Type B: Contract Change

ตัวอย่าง:

```text
- เพิ่ม field response
- เปลี่ยน enum
- เปลี่ยน nullable rule
- เปลี่ยน HTTP status
- เปลี่ยน error code
```

แนวทาง:

```text
ต้อง impact analysis
ต้อง review Mobile + Backend + QA
ต้อง update API Contract
ต้อง update Mock Response
ต้อง update Test Cases
ต้อง update GitLab Issue/MR
```

ถ้า impact ใหญ่:

```text
split เป็น new Story หรือ move ไป Sprint ถัดไป
```

---

## Type C: Scope Change

ตัวอย่าง:

```text
จากแค่ view summary
เพิ่มให้จ่ายเบี้ยด้วย
```

แนวทาง:

```text
ห้ามยัดเข้า Story เดิมทันที
สร้าง Story ใหม่ หรือปรับ Sprint Backlog ผ่าน PO + Team
```

ควรทำแบบนี้:

```text
Current Story:
User can view life insurance summary

New Story:
User can pay life insurance premium
```

---

## Type D: Dependency Change / Blocker

ตัวอย่าง:

```text
insurance-platform-api ยังไม่พร้อม
AS400 response field เปลี่ยน
payment-platform timeout สูงกว่าที่ตกลง
```

แนวทาง:

```text
ใช้ stub/mock ถ้า contract ยังใช้ได้
เปิด Integration Story ถ้าของจริงยังไม่พร้อม
เปิด Spike ถ้า contract ยังไม่ชัด
```

---

# 3. Change Decision Rule

ใช้ตารางนี้เลย:

| สถานการณ์                              | ทำยังไง                             |
| -------------------------------------- | ----------------------------------- |
| เปลี่ยนเล็ก ไม่กระทบ contract          | ทำใน Story เดิม                     |
| เปลี่ยน contract แต่ impact ต่ำ        | ทำใน Story เดิม + update docs/tests |
| เปลี่ยน contract และกระทบหลายทีม       | re-plan / split story               |
| เพิ่ม business scope ใหม่              | เปิด Story ใหม่                     |
| dependency ไม่พร้อม แต่ contract พร้อม | ใช้ stub + เปิด Integration Story   |
| dependency contract ไม่พร้อม           | เปิด Spike                          |
| change ทำให้ Story ไม่จบ Sprint        | เอาออกจาก Sprint หรือ split         |

---

# 4. เอกสารที่ต้อง update เมื่อมี Change

ถ้าเปลี่ยน API:

```text
04-api-contract.openapi.yaml
05-mock-response.json
06-data-mapping.md
07-dependency-contract.md
08-error-catalog.md
09-test-cases.md
```

ถ้าเปลี่ยน UI:

```text
03-ui-behavior.md
05-mock-response.json ถ้า field กระทบ
09-test-cases.md
```

ถ้าเปลี่ยน dependency:

```text
02-impact-analysis.md
07-dependency-contract.md
10-mock-stub-contract.md ถ้ามี
13-resilience-spec.md ถ้ามี
09-test-cases.md
```

ถ้าเปลี่ยน release behavior:

```text
15-release-rollback-plan.md
observability / feature flag config
```

---

# 5. GitLab/Jira ต้อง update อะไร

ทุก change ควร trace ได้

ใน Jira Story:

```text
- เพิ่ม comment: change request
- update AC ถ้ากระทบ behavior
- update attachment/doc version
- update scope ถ้าจำเป็น
```

ใน GitLab Issue:

```text
- update issue checklist
- update branch/MR description
- link doc version ใหม่
- เพิ่ม label ถ้าเป็น blocker/change
```

Label ที่แนะนำ:

```text
change:contract
change:scope
blocked:dependency
needs:po-decision
needs:qa-review
```

---

# 6. Change Log ต้องมี

ในแต่ละ Story Package ควรมีท้ายไฟล์ หรือแยกไฟล์:

```text
00-change-log.md
```

ตัวอย่าง:

```markdown
# Change Log

| Date | Change | Impact | Decision | Owner |
|---|---|---|---|---|
| 2026-06-06 | Add paymentStatus to summary API | API/Mobile/QA | Include in SP1 | Backend Lead |
| 2026-06-07 | insurance-platform not ready | Dependency | Use approved stub, create integration story | Tech Lead |
| 2026-06-08 | Add canPayPremium field | Contract | Move to SP3 | PO + Team |
```

---

# 7. Sprint Change Control แบบ practical

ถ้ามี change กลาง Sprint ให้ทำ mini flow นี้:

```text
1. Raise change
2. Tech Lead / Dev Lead ทำ impact analysis
3. PO ตัดสิน business priority
4. QA ประเมิน test impact
5. Team ตัดสินว่า:
   - ทำใน Story เดิม
   - split Story
   - move to next Sprint
   - open Spike
6. Update docs
7. Update Jira/GitLab
```

ไม่ควรให้ dev รับ change ปากเปล่าแล้วแก้เลย

---

# 8. ตัวอย่าง

## Case: Mobile ขอเพิ่ม `canPayPremium` ใน Summary API

เดิม SP1:

```json
{
  "hasLifeInsurance": true,
  "paymentStatus": "UNPAID"
}
```

Mobile ขอเพิ่ม:

```json
{
  "canPayPremium": true
}
```

ต้องถาม:

```text
field นี้ derive จาก paymentStatus ได้ไหม?
ต้อง call cxpayment เพิ่มไหม?
ถ้าต้อง call cxpayment แปลว่า scope กระทบ SP3 หรือไม่?
```

ถ้า derive ได้จาก paymentStatus:

```text
ทำใน SP1 ได้
update API contract/mock/test
```

ถ้าต้อง call cxpayment:

```text
ไม่ควรยัด SP1
ย้ายไป SP3 หรือเปิด Enabler
```

---

# 9. สรุป Rule

```text
Change เล็ก → ทำได้ แต่ update doc

Change ที่กระทบ API contract → ต้อง review Mobile/Backend/QA

Change ที่เพิ่ม dependency → ต้อง impact analysis

Change ที่เพิ่ม business scope → เปิด Story ใหม่

Change ที่ทำให้จบ Sprint ไม่ได้ → split หรือ move

Change ปากเปล่า → ไม่ควรทำ
```

สรุปสั้นสุด:

```text
ทุก change ต้องมี impact analysis + decision + document update + trace ใน Jira/GitLab
```
