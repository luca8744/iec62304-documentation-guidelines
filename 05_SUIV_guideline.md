# Software Unit Implementation & Verification – Guideline

## Standard Reference
IEC 62304 §5.5

## What It Is

This covers two activities:
1. **Implementation:** Writing code that conforms to the detailed design
2. **Verification:** Proving that each software unit works correctly in isolation

## Required Content (Class C)

### 1. Software Unit Verification Plan
- Which units will be tested
- Test method for each unit (code review, static analysis, dynamic test)
- Acceptance criteria (pass/fail, coverage targets)
- Tools used

### 2. Verification Results
- Test cases with expected vs actual results
- Coverage reports (statement, branch, MC/DC depending on risk)
- Static analysis reports
- Code review records

### 3. Coding Standards Compliance
- Evidence that coding standard was applied
- Tool reports (if using automated checking)
- Deviation justifications

## Verification Methods (Class C Requirements)

| Method | When to Use | Evidence |
|--------|-------------|----------|
| Code review | All units | Review checklist, reviewer signature |
| Static analysis | All units | Tool report (warnings resolved or justified) |
| Unit testing | Safety-relevant units (minimum) | Test cases + results |
| Coverage analysis | Safety-relevant units | Coverage report |

### Coverage Targets for Class C
- **Statement coverage:** ≥ 100% for safety-critical paths
- **Branch coverage:** Recommended ≥ 80% overall, 100% for safety paths
- **MC/DC:** Not required by 62304 but may be required by notified body

## Unit Test Structure

```
TEST_CASE("<SWI-ID> - <function> - <scenario>")
{
    // GIVEN: setup / preconditions
    // WHEN: action under test
    // THEN: expected outcome (assert)
}
```

### Example
```
TEST_CASE("SWI-007 - DataStore::load - CRC mismatch zeroes field")
{
    // GIVEN: storage contains data with wrong CRC
    MockStorage storage;
    storage.setData(0x00, someData, dataSize);
    storage.setData(offsetCRC, wrongCRC, 4);

    DataStore store(storage);

    // WHEN: load is called
    bool result = store.load();

    // THEN: load succeeds but field is zeroed (fail-safe)
    REQUIRE(result == true);
    REQUIRE(store.data() == defaultValue);
}
```

## Tips

- Test error paths, not just happy paths
- Test boundary values (min, max, out-of-range inputs)
- For hardware-dependent code, use mocks/stubs at the HAL boundary
- Keep test code under version control alongside source
- Run tests automatically (CI) whenever possible

## Common Audit Findings

- Tests exist but don't cover safety-relevant paths
- No evidence of code review (even informal review should be recorded)
- Coverage report shows untested error handlers
- Static analysis warnings ignored without justification
- Tests written by the same person who wrote the code (independence concern)

## Template Structure

```
1. Purpose
2. Scope (which units are covered)
3. Test Environment and Tools
4. Test Strategy per Module
5. Acceptance Criteria
6. Test Cases (per SWI):
   - Test ID
   - SWI / Function under test
   - Preconditions
   - Input / Action
   - Expected Result
   - Actual Result
   - Pass/Fail
7. Coverage Report Summary
8. Static Analysis Summary
9. Code Review Records
10. Deviations and Justifications
```
