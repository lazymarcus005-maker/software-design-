ต่อไปคือ **Environment Flow: DEV → SIT → UAT → PROD**
ส่วนนี้สำคัญมาก เพราะจะกำหนดว่า **mock/stub ใช้ได้ถึงไหน**, ใคร verify, และเมื่อไหร่ถึงเรียกว่า release-ready

---

# 1. Environment Flow ที่แนะนำ

```text
Local
  ↓
DEV
  ↓
SIT
  ↓
UAT
  ↓
PROD
```

ความหมาย:

```text
Local = dev coding/test เครื่องตัวเอง
DEV = รวม code เบื้องต้นของทีม
SIT = integration test ระหว่าง service
UAT = business/user acceptance
PROD = production จริง
```

---

# 2. ใช้ Mock / Stub ได้ถึงไหน

## Local

ใช้ mock/stub ได้เต็มที่

```text
Allowed:
- mock response
- stub dependency
- fake token
- local config
- simulator
```

เป้าหมาย:

```text
dev coding ได้เร็ว
unit/component test ผ่าน
```

---

## DEV

ใช้ stub ได้ ถ้า dependency ยังไม่พร้อม

```text
Allowed:
- service stub
- approved mock response
- simulator
```

แต่ต้องชัดว่า:

```text
DEV Done ≠ Production Ready
```

เป้าหมาย:

```text
ทีม dev verify flow เบื้องต้น
Mobile call backend ได้
Backend call stub ได้
```

---

## SIT

ควรใช้ real dependency เป็นหลัก

```text
Preferred:
- real cxmyloan
- real cxmyinsurance
- real cxpayment
- real customer-api
- real insurance-platform-api
- real AS400 test endpoint
- real payment-platform test endpoint
```

แต่ถ้า dependency ยังไม่พร้อม อนุญาต approved stub ได้เฉพาะกรณี:

```text
- contract stable แล้ว
- stub behavior ถูก approve
- limitation documented
- มี Integration Story ตามมา
```

เป้าหมาย:

```text
prove service integration
prove error/timeout behavior
prove contract compatibility
```

---

## UAT

ควรใช้ real dependency เท่านั้น หรือใกล้เคียง production มากที่สุด

```text
Allowed:
- real service
- test data
- feature flag
```

ไม่ควรใช้ stub ยกเว้นได้รับ approval เป็น exception

เป้าหมาย:

```text
business verify ได้จริง
user journey ใกล้ production
```

---

## PROD

ห้ามใช้ mock/stub ใน business path จริง

```text
Allowed:
- feature flag
- fallback behavior
- circuit breaker
- graceful degradation
```

ไม่ใช่:

```text
mock response
hardcoded data
stub service
```

---

# 3. Environment Gate

## DEV Gate

ผ่านเมื่อ:

```text
[ ] Code build ผ่าน
[ ] Unit test ผ่าน
[ ] API/component test ผ่าน
[ ] Mobile call backend ได้
[ ] Backend call dependency stub/real ได้
[ ] Contract ตรง
```

---

## SIT Gate

ผ่านเมื่อ:

```text
[ ] Services deploy ครบ
[ ] Config ถูกต้อง
[ ] Real/stub dependency ระบุชัด
[ ] Integration test ผ่าน
[ ] Contract test ผ่าน
[ ] Error/timeout case ผ่าน
[ ] TraceId วิ่งครบ flow
[ ] QA evidence แนบแล้ว
```

---

## UAT Gate

ผ่านเมื่อ:

```text
[ ] Business scenario ผ่าน
[ ] Test data พร้อม
[ ] User/PO verify แล้ว
[ ] No critical/high defect
[ ] Feature flag configured
[ ] Release note พร้อม
```

---

## PROD Gate

ผ่านเมื่อ:

```text
[ ] Release checklist ผ่าน
[ ] Rollback plan พร้อม
[ ] Monitoring/dashboard พร้อม
[ ] Alert พร้อม
[ ] Support runbook พร้อม
[ ] Smoke test plan พร้อม
[ ] Approval ครบ
```

---

# 4. ตัวอย่าง Life Insurance Flow

## Sprint 1: Summary

### DEV

```text
Mobile → cxmyloan → cxmyinsurance → insurance-platform-stub
```

ใช้ได้ เพราะ dependency อาจยังไม่พร้อม

### SIT

```text
Mobile → cxmyloan → cxmyinsurance → insurance-platform-api SIT
```

ถ้า insurance-platform ยังไม่พร้อม:

```text
Mobile → cxmyloan → cxmyinsurance → approved insurance-platform-stub
```

แต่ต้องเปิด follow-up:

```text
Story: Integrate life insurance summary with real insurance-platform-api
```

### UAT

```text
Mobile → cxmyloan → cxmyinsurance → insurance-platform-api UAT
```

ควรเป็น real dependency

---

# 5. Config Strategy

ทุก environment ต้องแยก config

```text
DEV:
CXMYINSURANCE_BASE_URL=https://dev-cxmyinsurance
INSURANCE_PLATFORM_BASE_URL=https://dev-insurance-stub

SIT:
CXMYINSURANCE_BASE_URL=https://sit-cxmyinsurance
INSURANCE_PLATFORM_BASE_URL=https://sit-insurance-platform

UAT:
CXMYINSURANCE_BASE_URL=https://uat-cxmyinsurance
INSURANCE_PLATFORM_BASE_URL=https://uat-insurance-platform

PROD:
CXMYINSURANCE_BASE_URL=https://prod-cxmyinsurance
INSURANCE_PLATFORM_BASE_URL=https://prod-insurance-platform
```

ห้าม hardcode endpoint ใน code

---

# 6. Test Data ต่อ Environment

ต้องมี owner ชัด

```text
DEV:
dev team สร้าง/seed data ได้

SIT:
QA + backend เตรียม integration data

UAT:
BA/QA/Business เตรียม business scenario data

PROD:
ห้ามสร้าง test data มั่ว
ใช้ smoke test แบบ controlled
```

สำหรับ Life Insurance ควรมี test data:

```text
- user with active policy
- user with no policy
- user with expired policy
- user with unpaid premium
- user with paid premium
- invalid owner
- dependency timeout case ถ้า simulator รองรับ
```

---

# 7. Release with Feature Flag

Feature finance ควรมี feature flag

```text
life_insurance_summary_enabled
life_insurance_detail_enabled
life_insurance_payment_enabled
```

ใช้เพื่อ:

```text
- deploy backend ล่วงหน้า
- hide mobile entry point
- rollout บางกลุ่ม user
- rollback โดยไม่ต้อง redeploy
```

ตัวอย่าง:

```text
Backend deploy แล้ว
Mobile release แล้ว
แต่ flag = false
เปิด flag เฉพาะ internal user ก่อน
```

---

# 8. Promotion Rule

ไม่ควร promote code ถ้า gate ก่อนหน้ายังไม่ผ่าน

```text
DEV passed → promote SIT
SIT passed → promote UAT
UAT passed → release PROD
```

ถ้ามี exception ต้องมี approval และ risk note

ตัวอย่าง exception:

```text
SIT ใช้ approved stub เพราะ insurance-platform-api delay
Decision:
- allow SIT testing with stub
- block UAT until real dependency ready
```

---

# 9. Environment Matrix

| Environment | Mock/Stub      | Real Dependency | Main Owner     | Purpose             |
| ----------- | -------------- | --------------- | -------------- | ------------------- |
| Local       | Yes            | Optional        | Dev            | Coding/unit test    |
| DEV         | Yes            | Optional        | Dev Team       | Team integration    |
| SIT         | Exception only | Preferred       | QA/Dev         | Service integration |
| UAT         | Avoid          | Required        | QA/Business    | Acceptance          |
| PROD        | No             | Required        | DevOps/Support | Real users          |

---

# 10. สรุป Rule

```text
Local/DEV:
ใช้ mock/stub ได้เพื่อ unblock dev

SIT:
ใช้ real dependency เป็นหลัก
stub ได้เฉพาะ approved + documented

UAT:
ควรใช้ real dependency เท่านั้น

PROD:
ห้าม mock/stub ใน business path
ใช้ feature flag/fallback แทน
```

สรุปสั้นสุด:

```text
Mock/Stub ใช้เพื่อ dev speed
SIT ใช้พิสูจน์ integration
UAT ใช้พิสูจน์ business acceptance
PROD ต้อง real และ monitor ได้
```
