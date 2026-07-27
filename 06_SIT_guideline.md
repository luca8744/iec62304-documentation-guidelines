# Software Integration & Integration Testing – Guideline

## Standard Reference
IEC 62304 §5.6

## What It Is

Integration testing verifies that software items **work together correctly** when combined. It targets the interfaces identified in the SAD.

## Required Content (Class C)

### 1. Integration Plan
- Order of integration (which items are combined first)
- Integration strategy: big-bang, top-down, bottom-up, or sandwich
- Environment (target hardware, simulator, etc.)

### 2. Integration Test Plan
- One or more test cases per interface (IF-001 through IF-010)
- Focus on data exchange correctness, timing, error propagation
- Hardware-in-the-loop tests where needed

### 3. Integration Test Results
- Pass/fail per test case
- Anomalies found and resolution
- Regression test results

## Integration Strategy for Embedded

For a typical bare-metal firmware project:

```
Phase 1: HAL + Device Drivers
  → Verify low-level peripheral communication (SPI, I²C, UART, CAN, etc.)
  → Verify timers, GPIO, interrupt sources

Phase 2: BSP / Driver Layer
  → Each BSP driver on real hardware → correct behavior
  → Read/write operations with real devices
  → NVM (EEPROM/Flash) read/write with integrity check

Phase 3: Application Layer
  → Core application logic + callbacks → correct data produced
  → Configuration load/save → integrity verified
  → Command processing → correct output

Phase 4: System Integration
  → Full communication with controller (or simulator)
  → End-to-end: input event → system receives data
  → End-to-end: system command → output applied
```

## Test Cases per Interface

For each interface IF-xxx identified in the SAD, define at least one test case covering:
- Normal path (correct data exchange)
- Error path (what happens when one side fails)
- Timing (latency within spec)

| Interface | Test Focus | Suggested Method |
|-----------|-----------|------------------|
| SW item → SW item | Callback fires with correct data | Target / host test |
| Application → Driver | Correct low-level operation triggered | Target test |
| Driver → Hardware | Signal/register values correct | Logic analyzer / oscilloscope |
| NVM interface | Data persists across power cycle | Power cycle test |
| Communication bus | Frames sent/received correctly | Bus analyzer |

## Tips

- Test integration on target hardware as early as possible
- Use bus analyzers/simulators for protocol-based interfaces
- Test error propagation: what happens if a lower layer fails mid-sequence?
- Document the test setup (HW version, connections, tools used)
- Photos/screenshots of the test setup are valuable evidence

## Common Audit Findings

- No integration test plan (just "we tested it on the bench")
- Tests don't cover error paths across interfaces
- No documentation of test environment/setup
- Integration tests not repeated after code changes (no regression)

## Template Structure

```
1. Purpose
2. Integration Strategy
3. Integration Order and Phases
4. Test Environment (hardware, tools, connections)
5. Test Cases per Interface:
   - Test ID
   - Interface under test
   - Setup / Preconditions
   - Procedure
   - Expected Result
   - Pass/Fail criteria
6. Test Results
7. Anomaly Log
8. Regression Test Summary
```
