# Software Unit Implementation & Verification Report - SUIV-<COMP>-001

| Field | Value |
|-------|-------|
| Document ID | SUIV-<COMP>-001 |
| Component | <Component Name> |
| Product | <Product Name> |
| Safety Class | C |
| Revision | 0.1 |
| Date | YYYY-MM-DD |
| Author | <Name> |
| Approved by | <Name> |

---

## 1. Purpose

This document records the unit-level verification activities for <Component Name>, demonstrating that each software unit conforms to its detailed design (SDD-<COMP>-001).

---

## 2. Scope

| Module (SWI) | Verification Method | Status |
|--------------|-------------------|--------|
| SWI-001 - <Name> | Unit test + Code review | [ ] |
| SWI-002 - <Name> | Unit test + Static analysis | [ ] |

---

## 3. Test Environment and Tools

| Item | Description | Version |
|------|-------------|---------|
| Test framework | <e.g., Catch2, Unity, Google Test> | <version> |
| Compiler | <e.g., arm-none-eabi-gcc> | <version> |
| Static analysis | <e.g., PC-lint, cppcheck> | <version> |
| Coverage tool | <e.g., gcov, BullseyeCoverage> | <version> |
| Target / Host | <Target HW or host-based> | - |

---

## 4. Test Strategy per Module

### 4.1 <Module Name> (SWI-001)

**Design reference:** SDD-<COMP>-001 section 2

**Test approach:**
- Dynamic unit testing (GIVEN/WHEN/THEN)
- Mocking: <what is mocked>
- Focus areas: error paths, boundary values, state transitions

**Acceptance criteria:**
- All test cases pass
- Statement coverage >= 100% on safety paths
- Branch coverage >= 80% overall

---

## 5. Test Cases

### 5.1 <Module Name> (SWI-001)

| Test ID | Function | Scenario | Preconditions | Input | Expected | Actual | P/F |
|---------|----------|----------|---------------|-------|----------|--------|-----|
| UT-<COMP>-001 | <func()> | Normal operation | <Setup> | <Input> | <Expected> | | [ ] |
| UT-<COMP>-002 | <func()> | Error: <condition> | <Setup> | <Invalid> | <Error handled> | | [ ] |
| UT-<COMP>-003 | <func()> | Boundary: min/max | <Setup> | <Boundary> | <Expected> | | [ ] |

### 5.2 <Module Name> (SWI-002)

| Test ID | Function | Scenario | Preconditions | Input | Expected | Actual | P/F |
|---------|----------|----------|---------------|-------|----------|--------|-----|
| UT-<COMP>-0xx | <func()> | <Scenario> | <Setup> | <Input> | <Expected> | | [ ] |

---

## 6. Traceability (SDD -> Unit Test)

| SDD Section | SWI / Function | Test IDs |
|-------------|---------------|----------|
| section 2.2 - Algorithm X | SWI-001 / function_a() | UT-<COMP>-001, -002 |
| section 2.4 - Error handling | SWI-001 / function_a() | UT-<COMP>-003 |
| section 3.2 - Algorithm Y | SWI-002 / function_b() | UT-<COMP>-010 |

---

## 7. Coverage Report Summary

| Module | Statement Coverage | Branch Coverage | Target Met |
|--------|-------------------|----------------|------------|
| SWI-001 | xx% | xx% | [ ] |
| SWI-002 | xx% | xx% | [ ] |
| **Overall** | **xx%** | **xx%** | [ ] |

**Uncovered paths justification:**

| Uncovered Path | Reason | Risk Assessment |
|----------------|--------|-----------------|
| <Function/line> | <Why not covered> | <Safety impact> |

---

## 8. Static Analysis Summary

| Tool | Configuration | Warnings Found | Resolved | Justified |
|------|--------------|----------------|----------|-----------|
| <Tool> | <Ruleset> | <N> | <N> | <N> |

**Unresolved warnings justification:**

| Warning | Location | Justification |
|---------|----------|---------------|
| <Warning text> | <File:line> | <Why acceptable> |

---

## 9. Code Review Records

| Module | Reviewer | Date | Findings | Status |
|--------|----------|------|----------|--------|
| SWI-001 | <Name> | YYYY-MM-DD | <N findings> | Resolved |
| SWI-002 | <Name> | YYYY-MM-DD | <N findings> | Resolved |

---

## 10. Deviations and Justifications

| Deviation | Justification | Risk Impact | Approved by |
|-----------|---------------|-------------|-------------|
| <e.g., Coverage < target> | <Why acceptable> | <Impact> | <Name> |

---

## 11. Conclusion

| Criterion | Met |
|-----------|-----|
| All unit tests pass | [ ] |
| Coverage targets met | [ ] |
| Static analysis clean or justified | [ ] |
| Code review completed | [ ] |
| All findings resolved or justified | [ ] |

**Verification status:** [ ] PASS / [ ] FAIL / [ ] CONDITIONAL PASS

---

## Revision History

| Rev | Date | Author | Changes |
|-----|------|--------|---------|
| 0.1 | YYYY-MM-DD | <Name> | Initial draft |
