ต่อไปคือ **Branch / MR / Review Policy** ครับ
ส่วนนี้จะคุมคุณภาพ code ก่อน merge และทำให้ trace จาก Story → GitLab → Release ชัด

---

# 1. หลักคิด

```text
1 Jira Story
→ หลาย GitLab Issues ตาม repo/service
→ 1 Issue ต่อ 1 Branch
→ 1 Branch ต่อ 1 MR
→ MR ต้อง review/test ก่อน merge
```

ตัวอย่าง:

```text
Jira Story: LIFE-101 User can view life insurance summary

GitLab Issues:
- mobile-app#101
- cxmyloan#202
- cxmyinsurance#303

Branches:
- feature/LIFE-101-summary-card
- feature/LIFE-101-summary-api
- feature/LIFE-101-policy-summary

MRs:
- [LIFE-101] Implement summary card
- [LIFE-101] Expose summary API
- [LIFE-101] Retrieve policy summary
```

---

# 2. Branch Naming

ใช้ format มาตรฐาน:

```text
<type>/<jira-key>-<short-description>
```

ตัวอย่าง:

```text
feature/LIFE-101-summary-api
feature/LIFE-101-policy-detail
fix/LIFE-101-error-mapping
chore/LIFE-203-update-openapi
hotfix/LIFE-301-payment-duplicate
```

ประเภท branch:

```text
feature = feature ใหม่
fix = bug fix
chore = config/doc/refactor เล็ก
hotfix = production urgent fix
spike = ทดลอง/PoC
```

---

# 3. MR Naming

ใช้ format:

```text
[JIRA-KEY] Short action
```

ตัวอย่าง:

```text
[LIFE-101] Expose life insurance summary API
[LIFE-101] Implement life insurance summary card
[LIFE-203] Add canPayPremium to summary contract
```

---

# 4. MR Description Template

ทุก MR ควรมี template แบบนี้:

```markdown
## Related Work
Jira Story: LIFE-101
GitLab Issue: #202
Docs: /life-insurance-feature/stories/sp1-view-life-insurance-summary/

## Scope
- Added GET /loans/{loanId}/life-insurance/summary
- Added cxmyinsurance client
- Added summary response mapper

## Out of Scope
- Payment
- Policy detail
- Claim/cancel policy

## Contract Change
API:
GET /api/v1/loans/{loanId}/life-insurance/summary

Contract Version:
v1.0

Change Type:
New API

## Test Evidence
- Unit test: passed
- API test: passed
- Contract test: passed
- Local/SIT smoke test: passed

## Risk
- Depends on cxmyinsurance availability
- Uses approved insurance-platform stub in SIT

## Checklist
- [ ] Code follows story scope
- [ ] API contract updated
- [ ] Error handling implemented
- [ ] Logs/traceId added
- [ ] Tests added/updated
- [ ] No secret/PII in logs
- [ ] Docs updated
```

---

# 5. Review Policy

## Backend MR ต้อง review โดย

```text
- Backend Lead หรือ senior dev อย่างน้อย 1 คน
- Tech Lead ถ้ามี API contract / architecture impact
- QA ถ้ามี test behavior หรือ error case สำคัญ
- Security ถ้าแตะ auth/PII/payment
```

## Mobile MR ต้อง review โดย

```text
- Mobile Lead หรือ senior mobile dev
- QA ถ้า UI behavior/error state เปลี่ยน
- Backend reviewer ถ้า API integration behavior สำคัญ
```

## Contract MR ต้อง review โดย

```text
- Backend Lead
- Mobile Lead
- QA Lead
- Tech Lead
```

---

# 6. MR Size Policy

MR ควรเล็กพอให้ review ได้จริง

แนวทาง:

```text
Good MR:
- 1 issue
- 1 responsibility
- review ได้ใน 30–60 นาที
- test scope ชัด
```

ควร split MR ถ้า:

```text
- แตะหลาย service/module ที่ไม่เกี่ยวกัน
- review ยากเกิน 60 นาที
- มีทั้ง refactor + feature ปนกัน
- rollback บางส่วนไม่ได้
- มี contract change ใหญ่ + implementation ใหญ่ใน MR เดียว
```

---

# 7. Merge Gate

ก่อน merge ต้องผ่าน:

```text
[ ] Pipeline passed
[ ] Unit tests passed
[ ] Lint/static analysis passed
[ ] No critical security finding
[ ] Reviewer approved
[ ] API contract updated if needed
[ ] Test evidence attached
[ ] MR linked to GitLab Issue/Jira Story
[ ] No unresolved discussion
```

สำหรับ microservice API เพิ่ม:

```text
[ ] Contract test passed
[ ] Error catalog updated
[ ] Dependency timeout/retry implemented
[ ] TraceId/logging verified
```

สำหรับ payment เพิ่ม:

```text
[ ] Idempotency tested
[ ] Duplicate request tested
[ ] Retry behavior reviewed
```

---

# 8. Merge Strategy

แนะนำ:

```text
feature branch → develop/main integration branch → release branch → production
```

ตัวอย่าง:

```text
feature/LIFE-101-summary-api
→ develop
→ release/life-insurance-r1
→ main/master
```

ถ้าทีมใช้ trunk-based:

```text
feature branch สั้น
merge เข้า main บ่อย
ใช้ feature flag คุมการเปิดใช้งาน
```

---

# 9. Document Change MR

ถ้าเปลี่ยน contract/doc สำคัญ ควรมี MR หรือ commit ชัดเจน ไม่แก้เอกสารลอย ๆ

ตัวอย่าง:

```text
chore/LIFE-101-update-api-contract
```

หรือรวมกับ implementation MR ได้ถ้า scope เดียวกัน

แต่ถ้า API contract ต้องให้ Mobile เริ่มก่อน Backend coding:

```text
MR 1: [LIFE-101] Add life insurance summary API contract
MR 2: [LIFE-101] Implement life insurance summary API
```

แบบนี้ช่วยให้ Mobile เริ่มจาก contract ได้เร็ว

---

# 10. GitLab Issue Checklist

ในแต่ละ Issue ควรมี checklist เช่น:

```markdown
## Scope
- Implement summary API in cxmyloan

## Related
Jira: LIFE-101
Docs: /stories/sp1-view-life-insurance-summary/

## Tasks
- [ ] Review Story + AC
- [ ] Review API Contract
- [ ] Implement endpoint
- [ ] Implement mapper
- [ ] Implement dependency client
- [ ] Implement error handling
- [ ] Add unit test
- [ ] Add API/component test
- [ ] Update OpenAPI
- [ ] Open MR
- [ ] Address review comments
- [ ] Merge
```

---

# 11. สรุปมาตรฐานที่ควรใช้

```text
GitLab Issue = engineering work ต่อ repo/service
1 Issue → 1 Branch → 1 MR เป็น default

Branch:
feature/LIFE-101-summary-api

MR:
[LIFE-101] Expose life insurance summary API

MR ต้องมี:
- Jira link
- GitLab issue link
- doc link
- scope/out of scope
- contract change
- test evidence
- risk
- checklist

Merge ได้เมื่อ:
- pipeline ผ่าน
- review approve
- test evidence มี
- docs updated
- contract/error/log/security ไม่หลุด
```

หัวข้อถัดไปควรเป็น **Environment Flow: DEV → SIT → UAT → PROD + ใช้ Mock/Stub ได้ถึงตรงไหน**.
