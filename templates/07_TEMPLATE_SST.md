# Software System Test Report – SST-<COMP>-001

| Field | Value |
|-------|-------|
| Document ID | SST-<COMP>-001 |
| Component | <Component Name> |
| Product | <Product Name> |
| Safety Class | C |
| Revision | 0.1 |
| Date | YYYY-MM-DD |
| Author (Tester) | <Name> |
| Approved by | <Name> |

---

## 1. Purpose

System testing for <Component Name>, verifying all SRS requirements on production HW.
Independence: Tester independent from developer per IEC 62304 §5.7.

---

## 2. Test Environment

| Item | Description |
|------|-------------|
| Target hardware | <Board, revision, serial> |
| Firmware version | <Version under test> |
| Tools | <CAN analyzer, oscilloscope> |
| Date | YYYY-MM-DD |

---

## 3. Functional Tests

| Test ID | Req | Preconditions | Steps | Expected | Actual | P/F |
|---------|-----|---------------|-------|----------|--------|-----|
| ST-<COMP>-001 | REQ-<COMP>-001 | <Setup> | <Steps> | <Expected> | | ☐ |

---

## 4. Safety Tests

| Test ID | Req | Hazard | Steps | Expected | Actual | P/F |
|---------|-----|--------|-------|----------|--------|-----|
| ST-<COMP>-S01 | REQ-<COMP>-S001 | HAZ-xxx | <Inject> | <Safe> | | ☐ |

---

## 5. Performance Tests

| Test ID | Req | Procedure | Expected | Actual | P/F |
|---------|-----|-----------|----------|--------|-----|
| ST-<COMP>-P01 | REQ-<COMP>-P001 | <Measure> | <Threshold> | | ☐ |

---

## 6. Robustness Tests

| Test ID | Scenario | Steps | Expected | Actual | P/F |
|---------|----------|-------|----------|--------|-----|
| ST-<COMP>-R01 | Invalid input | <Steps> | <Graceful> | | ☐ |

---

## 7. Traceability

| SRS Requirement | Test ID(s) | Result |
|-----------------|-----------|--------|
| REQ-<COMP>-001 | ST-<COMP>-001 | ☐ |

Coverage: xx / xx requirements (xx%)

---

## 8. Results Summary

| Category | Total | Pass | Fail |
|----------|-------|------|------|
| Functional | | | |
| Safety | | | |
| Performance | | | |
| Robustness | | | |

---

## 9. Approval

| Role | Name | Date |
|------|------|------|
| Tester | <Name> | YYYY-MM-DD |
| QA | <Name> | YYYY-MM-DD |

---

## Revision History

| Rev | Date | Author | Changes |
|-----|------|--------|---------|
| 0.1 | YYYY-MM-DD | <Name> | Initial draft |
