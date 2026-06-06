ต่อไปคือ **Test Data Management** ครับ
ส่วนนี้สำคัญมากสำหรับ Finance / Microservice เพราะต่อให้ code เสร็จ แต่ไม่มี data ที่ถูกต้อง QA ก็ verify ไม่ได้

---

# 1. หลักคิด

```text
Test Data ต้องถูกเตรียมตั้งแต่ Refinement
ไม่ใช่รอถึง QA แล้วค่อยหา
```

สำหรับแต่ละ Story ต้องรู้ล่วงหน้าว่า:

```text
ต้องใช้ customer แบบไหน
ต้องใช้ loan แบบไหน
ต้องใช้ policy แบบไหน
ต้องใช้ payment status แบบไหน
ต้องใช้ dependency response แบบไหน
```

---

# 2. Test Data ควรอยู่ใน Story Package

เพิ่ม section ใน:

```text
09-test-cases.md
```

หรือแยกเป็นไฟล์:

```text
10-test-data.md
```

ตัวอย่าง:

```markdown
# Test Data: Life Insurance Summary

| Scenario | Customer | Loan | Policy | Payment | Expected |
|---|---|---|---|---|---|
| Active policy | C001 | LN001 | Active | Unpaid | Show card |
| No policy | C002 | LN002 | None | N/A | Hide card |
| Expired policy | C003 | LN003 | Expired | N/A | Show expired |
| Paid premium | C004 | LN004 | Active | Paid | Hide pay button |
| Invalid owner | C005 | LN999 | Active | N/A | 403 |
```

---

# 3. Owner ของ Test Data

ควรกำหนดชัดแบบนี้:

```text
BA/PO
- ระบุ business scenario

QA
- ระบุ test case และ expected result

Backend
- เตรียม seed data / DB data / dependency stub

Mobile
- ใช้ mock data validate UI state

DevOps
- config environment / stub endpoint / secret

External System Owner
- เตรียมข้อมูลใน insurance-platform / AS400 / payment-platform
```

---

# 4. Test Data ตาม Environment

## Local / DEV

ใช้ mock/seed ได้เต็มที่

```text
- mock JSON
- local seed script
- stub API
- fake customer/loan/policy
```

เป้าหมาย:

```text
Dev coding และ unit/component test
```

---

## SIT

ควรมี data ที่ service integration ใช้ร่วมกัน

```text
- customer จริงใน customer-api SIT
- loan จริงใน cxmyloan SIT
- policy จริงหรือ approved stub ใน insurance-platform SIT
- payment test account ใน payment-platform SIT
```

เป้าหมาย:

```text
QA verify cross-service flow
```

---

## UAT

ควรเป็น business-like data

```text
- scenario ใกล้ production
- business validate ได้
- data owner approve
```

เป้าหมาย:

```text
PO/Business verify user journey
```

---

## PROD

ห้ามสร้าง test data มั่ว ๆ

```text
- ใช้ smoke test แบบ controlled
- ใช้ internal/test account ที่ approved
- ห้ามกระทบเงินจริง/customer จริง
```

---

# 5. ชุด Test Data ขั้นต่ำสำหรับ Life Insurance

สำหรับ Feature นี้ควรมีอย่างน้อย:

```text
1. Customer with active loan + active life policy + unpaid premium
2. Customer with active loan + no life policy
3. Customer with active loan + expired policy
4. Customer with active loan + cancelled policy
5. Customer with active loan + paid premium
6. Customer with invalid ownership
7. Customer with dependency timeout scenario
8. Customer with payment failed scenario
9. Customer with duplicate payment scenario
```

ถ้าไม่มี data พวกนี้ QA จะ test ได้แค่ happy path ซึ่งไม่พอ

---

# 6. Test Data ID ต้องถูก trace ได้

ควรบันทึกในเอกสาร:

```markdown
| Scenario | Env | CustomerId | LoanId | PolicyNo | Notes |
|---|---|---|---|---|---|
| Active unpaid | SIT | C-SIT-001 | LN-SIT-001 | POL-SIT-001 | Main happy path |
| No policy | SIT | C-SIT-002 | LN-SIT-002 | - | Empty state |
| Expired policy | SIT | C-SIT-003 | LN-SIT-003 | POL-SIT-003 | Expired badge |
```

แต่ระวัง:

```text
ห้ามใส่ข้อมูล PII จริงในเอกสาร
mask citizenId / phone / email เสมอ
```

---

# 7. ถ้า Test Data ไม่มี ทำยังไง

## กรณีสร้างได้เอง

เปิด Task:

```text
Task: Prepare SIT test data for life insurance summary
```

Owner:

```text
QA + Backend
```

---

## กรณีต้องพึ่ง external team

เปิด Dependency Task:

```text
Task: Request insurance-platform SIT policy data
```

หรือ blocker:

```text
Blocked by insurance-platform team
```

---

## กรณีระบบจริงยังไม่มี data

ใช้ stub/simulator ชั่วคราว:

```text
Story: Verify life insurance summary using approved stub data
```

แล้วเปิด follow-up:

```text
Story: Verify life insurance summary using real SIT data
```

---

# 8. Test Data Refresh / Stability

ปัญหาที่เจอบ่อย:

```text
วันนี้ test ผ่าน
พรุ่งนี้ data หาย / status เปลี่ยน / policy expired
```

ควรมี rule:

```text
- test data ต้องมี owner
- ห้ามแก้ shared test data โดยไม่แจ้ง
- มี seed script ถ้าทำได้
- มี refresh plan
- มี data reset plan สำหรับ payment test
```

โดยเฉพาะ payment:

```text
ต้อง reset หรือสร้าง transaction ใหม่ได้
ไม่งั้น duplicate/idempotency test จะทำซ้ำไม่ได้
```

---

# 9. เพิ่มใน Definition of Ready

Story เข้า Sprint ได้ควรมี:

```text
[ ] Test scenarios identified
[ ] Test data needed identified
[ ] Test data owner assigned
[ ] Stub data available if real data unavailable
[ ] Known data limitation documented
```

ถ้าไม่มี test data และไม่มีแผน:

```text
Story ยังไม่ Ready
```

---

# 10. สรุปสั้นสุด

```text
Test Data ต้อง plan ตั้งแต่ก่อน Sprint
ไม่ใช่รอ QA ตอนท้าย

ทุก Story ต้องมี:
- scenario
- expected result
- customer/loan/policy/payment data
- owner
- environment
- limitation

ถ้า real data ไม่มี:
- ใช้ stub ได้
- แต่ต้องเปิด follow-up real integration/test story
```

หัวข้อถัดไปควรเป็น **Release Strategy / Feature Flag** เพราะจะต่อจาก environment และ test data ไปสู่การปล่อย production แบบปลอดภัย.
