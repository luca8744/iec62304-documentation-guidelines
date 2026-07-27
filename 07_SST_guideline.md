# Software System Testing – Guideline

## Standard Reference
IEC 62304 §5.7

## What It Is

System testing verifies that the **complete software system** meets all requirements in the SRS. It is the final software-level verification before release.

## Required Content (Class C)

### 1. System Test Plan
- Test cases covering all SRS requirements
- Test environment (final target hardware)
- Pass/fail criteria
- Roles (tester independence from developer — required for Class C)

### 2. System Test Cases
- Derived directly from SRS requirements
- Each requirement must have at least one test case
- Include both normal and abnormal/boundary scenarios

### 3. System Test Results
- Execution evidence (logs, screenshots, data captures)
- Pass/fail status per test case
- Traceability: requirement → test case → result

## Test Categories

### Functional Tests
- Each SRS functional requirement exercised
- End-to-end scenarios (user input event → system receives and processes it)

### Performance Tests
- Timing requirements verified (polling interval, response time, latency)
- Communication throughput under load
- Latency measurements

### Robustness Tests
- Invalid incoming messages (wrong ID, corrupted payload)
- Communication bus errors (disconnect, inject errors)
- Power interruption during NVM write
- Input events beyond expected rate or range

### Safety Tests
- Verify all safety mechanisms (SM-xxx)
- Simulate fault conditions and verify safe-state behavior
- Verify fail-safe handling of corrupted data

### Regression Tests
- Subset of tests run after every code change
- Should cover all safety requirements at minimum

## Independence Requirement (Class C)

IEC 62304 §5.7.1 for Class C: System testing should be performed by persons **different from those who implemented** the software, or at minimum with documented objectivity measures.

Options:
- Different team member executes tests
- Automated test scripts (removes subjective judgment)
- Documented test procedure that anyone can follow

## Tips

- Use requirement IDs in test case names for easy traceability
- Automate what you can (command generation, result logging)
- Test on final production hardware, not just dev boards
- Include negative tests (what happens when things go wrong)
- Record firmware version, hardware version, date, tester for each run

## Common Audit Findings

- Not all requirements have corresponding test cases (gaps in traceability)
- Only "happy path" tested, no error/boundary scenarios
- Same person wrote code and tested it (no independence)
- Test environment differs from production hardware
- No regression testing after fixes

## Template Structure

```
1. Purpose
2. Test Environment
   - Hardware version / serial number
   - Firmware version under test
   - Tools (CAN analyzer, oscilloscope, etc.)
   - Test setup diagram
3. Test Cases:
   - Test ID
   - Requirement(s) verified
   - Preconditions
   - Steps
   - Expected Result
   - Actual Result
   - Pass/Fail
   - Evidence reference
4. Results Summary (pass rate, open issues)
5. Traceability Matrix (Requirement → Test → Result)
6. Approval signatures
```
