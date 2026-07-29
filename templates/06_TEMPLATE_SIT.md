# Software Integration Test Report – SIT-<COMP>-001

| Field | Value |
|-------|-------|
| Document ID | SIT-<COMP>-001 |
| Component | <Component Name> |
| Product | <Product Name> |
| Safety Class | C |
| Revision | 0.1 |
| Date | YYYY-MM-DD |
| Author | <Name> |
| Approved by | <Name> |

---

## 1. Purpose

This document records integration testing for <Component Name>,
verifying software items work together as described in SAD-<COMP>-001.

---

## 2. Integration Strategy

**Approach:** <Bottom-up / Top-down / Sandwich>

| Phase | Items Integrated | Focus |
|-------|-----------------|-------|
| 1 | HAL + Drivers | Peripheral communication |
| 2 | BSP Layer | Driver behavior on HW |
| 3 | Application | Core logic + drivers |
| 4 | System | End-to-end communication |

---

## 3. Test Environment

| Item | Description |
|------|-------------|
| Target hardware | <Board, revision, serial> |
| Firmware version | <Version under test> |
| Tools | <Bus analyzer, oscilloscope> |

---

## 4. Test Cases per Interface

### 4.1 IF-001: <Interface description>

| Test ID | Scenario | Setup | Procedure | Expected | Actual | P/F |
|---------|----------|-------|-----------|----------|--------|-----|
| IT-<COMP>-001 | Normal | <Setup> | <Steps> | <Expected> | | ☐ |
| IT-<COMP>-002 | Error | <Setup> | <Steps> | <Handled> | | ☐ |
| IT-<COMP>-003 | Timing | <Setup> | <Steps> | < Xms | | ☐ |

---

## 5. Traceability (SAD Interface → Test)

| SAD Interface | Test IDs | Status |
|---------------|----------|--------|
| IF-001 | IT-<COMP>-001, -002, -003 | ☐ |

---

## 6. Results Summary

| Phase | Total | Pass | Fail | Blocked |
|-------|-------|------|------|---------|
| Phase 1 | | | | |
| **Total** | | | | |

---

## 7. Anomaly Log

| ID | Test ID | Description | Severity | Resolution | Status |
|----|---------|-------------|----------|------------|--------|
| AN-<COMP>-001 | IT-xxx | <Desc> | <Sev> | <Fix> | ☐ |

---

## 8. Conclusion

**Integration test status:** ☐ PASS / ☐ FAIL / ☐ CONDITIONAL PASS

---

## Revision History

| Rev | Date | Author | Changes |
|-----|------|--------|---------|
| 0.1 | YYYY-MM-DD | <Name> | Initial draft |
