# Unit Test – Guideline

## Standard Reference
IEC 62304 §5.5 (Software Unit Implementation and Verification)

## What It Is

Unit tests verify that individual software units behave correctly in isolation, independent of hardware. They are the primary method of dynamic verification for Class C software under IEC 62304.

This guideline defines the rules, conventions, and architecture for writing unit tests across all HLM firmware modules.

---

## 1. Scope

Unit tests SHALL cover:
- Application layer logic (state machines, calculations, protocol handling, error management)
- Shared libraries (hlm_can_network, hlm_cplink, hlm_backend_common)
- Bootloader logic

Unit tests SHALL NOT cover:
- `main.cpp` (wiring/initialization — verified by integration testing)
- Hardware drivers (`Drivers/BSP/`, `Drivers/STM32G4/`) — these are verified by inspection or target testing
- Startup assembly code

---

## 2. Framework and Tools

| Tool | Version | Purpose |
|------|---------|---------|
| Catch2 | v3.4.0 | Test framework (BDD-style, fixtures, sections) |
| Trompeloeil | v47 | Mock framework (integrates with Catch2) |
| CMake | ≥ 3.14 | Build system for host-PC test builds |
| gcov / lcov | latest | Code coverage measurement |
| GCC or MSVC | latest | Host compiler (not arm-none-eabi) |

All dependencies are fetched via CMake `FetchContent` — no manual installation required.

---

## 3. Project Structure

Each firmware module SHALL have a `Tests/` directory:

```
ModuleName/
├── Control/
│   ├── Application/    ← production code (compiled in tests)
│   └── Drivers/        ← NOT compiled in tests
├── Tests/
│   ├── CMakeLists.txt
│   ├── fakes/          ← fake implementations (clock, timers)
│   ├── mocks/          ← mock implementations (BSP, transport)
│   ├── test_<unit>.cpp ← test files
│   └── config/         ← test-specific configuration headers
└── ...
```

The test build:
- Compiles `Application/*.cpp` from the production codebase (unchanged)
- Links against mock/fake files instead of real `Drivers/BSP/*.cpp`
- Runs on host PC (Windows, Linux, macOS)

---

## 4. Naming Conventions

### Test files

```
test_<unit_name>.cpp
```

Examples: `test_cover.cpp`, `test_motor.cpp`, `test_settings.cpp`, `test_servo_regulation.cpp`

### Test cases

```cpp
TEST_CASE("REQ-<MODULE>-<NUMBER>: <brief description>", "[module][category]")
```

Categories (tags):
- `[safety]` — tests for REQ-xxx-Sxxx requirements
- `[functional]` — normal operational behavior
- `[error]` — error handling and fault detection
- `[boundary]` — boundary value tests
- `[state]` — state machine transitions

### Examples

```cpp
TEST_CASE("REQ-CLAMP-043: sensor disagreement 1500ms triggers CoverBroken", "[clamp][safety]")
TEST_CASE("REQ-PUMP-014: LPM to RPM conversion formula", "[pump][functional]")
TEST_CASE("REQ-GWBATT-003: BMS absence > 1000ms triggers BMSFault", "[gateway][error]")
```

### Mock files

```
mock_<dependency_name>.cpp
mock_<dependency_name>.h   (if test helpers are needed)
```

### Fake files

```
fakes/clock.cpp          ← controllable system clock
fakes/interface.h        ← fake CAN interface
```

---

## 5. Hardware Isolation Strategy

### 5.1 Link-Time Substitution (preferred)

The production code includes a BSP header (e.g., `"BSP/Cover.h"`). In the test build, a mock implementation provides the same symbols:

| Build | File compiled |
|-------|--------------|
| Production (ARM) | `Drivers/BSP/Cover.cpp` (reads real GPIO) |
| Test (PC) | `Tests/mocks/mock_bsp_cover.cpp` (returns controllable values) |

**No `#ifdef TEST` needed. No changes to production code.**

### 5.2 Constructor Injection (already in place)

Most Application classes receive their dependencies via constructor:

```cpp
Motor(solo::Transport& transport);
Cover(bsp::Cover cover);
Clamp(ClampModel&, Motor&, Cover&, LEDStrip&);
```

In tests, pass mock objects directly.

### 5.3 Interface-Based Injection (for complex cases)

Used in the bootloader: `Bootloader(config, hal::IFlash& flash, FirmwareLoader loader)`.

Apply when a dependency has complex behavior worth mocking with Trompeloeil (expectations, call counts, sequences).

### 5.4 When to use which

| Dependency Type | Strategy | Example |
|-----------------|----------|---------|
| Simple BSP (read sensor, set GPIO) | Link-time substitution | `bsp::Cover`, `bsp::Temperature` |
| Transport/Protocol (CAN, SPI, UART) | Constructor injection + Trompeloeil mock | `solo::Transport`, `hlm::InterfaceCAN` |
| Complex subsystem with multiple operations | Interface-based injection | `hal::IFlash`, `ICanBus` |
| Free functions in namespace | Link-time substitution | `bsp::psv::voltage()`, `sensor::process()` |

---

## 6. What to Test

### 6.1 Mandatory (for all modules)

| Category | What | Example |
|----------|------|---------|
| State machine transitions | All valid + invalid transitions | Motor: Idle → Calibration → Ready → Error |
| Error handling | Error detection, propagation, recovery | 3 consecutive SOLO failures → Error state |
| Boundary values | Min, max, off-by-one | RPM range 0-250, timeout at exactly 1500ms |
| Safety interlocks | Conditions that block operations | Cover open → reject motor commands |
| CRC/integrity | Validation + failure behavior | CRC mismatch → apply defaults |
| Timeout/watchdog | Timing-based fault detection | BMS absence > 1000ms |

### 6.2 Recommended (high value)

| Category | What |
|----------|------|
| Command processing | NMT commands, property get/set |
| Protocol parsing | CAN frame encoding/decoding |
| Persistence | EEPROM save/load cycle with CRC |
| Event emission | Correct events raised on state changes |

### 6.3 Not Required (covered by other verification methods)

| Category | Verification Method |
|----------|-------------------|
| Pin configuration | Inspection |
| ISR priorities | Inspection |
| Timing precision (exact ms) | Analysis (profiling/logic analyzer) |
| UI layout/appearance | Demonstration |

---

## 7. Test Structure Pattern

Use Catch2 `TEST_CASE_METHOD` with fixtures for shared setup:

```cpp
struct MotorFixture
{
  MotorFixture() {
    // Reset clock, configure mocks
    setSystemClockTick(std::chrono::milliseconds::zero());
  }

  mock::SoloTransport transport;
  Motor motor{transport};
};

TEST_CASE_METHOD(MotorFixture, "REQ-PUMP-012: speed range 0-250 RPM", "[pump][boundary]")
{
  motor.setState(Motor::State::Ready);

  SECTION("valid: set speed within range") {
    motor.setSpeedReference(250);
    REQUIRE(motor.speedReference() == 250);
  }

  SECTION("valid: zero speed") {
    motor.setSpeedReference(0);
    REQUIRE(motor.speedReference() == 0);
  }

  SECTION("not ready: speed change rejected") {
    motor.setState(Motor::State::Idle);
    motor.setSpeedReference(100);
    REQUIRE(motor.speedReference() == 0); // unchanged
  }
}
```

---

## 8. Coverage Targets

| Scope | Statement | Branch | Justification |
|-------|-----------|--------|---------------|
| Safety requirements (REQ-xxx-Sxxx) | 100% | 100% | IEC 62304 Class C |
| Functional requirements | ≥ 90% | ≥ 80% | Good practice |
| Shared libraries | ≥ 90% | ≥ 80% | Foundation for all modules |
| Non-safety utility code | ≥ 80% | ≥ 60% | Acceptable |

Uncovered paths SHALL be documented with justification in the SUIV report.

---

## 9. Independence Requirements

| Activity | Rule |
|----------|------|
| Test authoring | Preferably different person than code author |
| Test review | Mandatory — at least one reviewer |
| Test execution | Automated (CI or manual `ctest`) — no subjective judgment |

For small teams: the same person MAY write code and tests, provided that:
- Tests are reviewed by another team member
- Coverage targets are met
- Safety-critical tests are additionally reviewed by the quality responsible

---

## 10. Traceability

Each test SHALL be traceable to at least one SRS requirement:
- Via the test name: `"REQ-CLAMP-043: ..."`
- Via tags: `[safety]`, `[clamp]`
- In the traceability matrix: Test ID → Requirement ID → Pass/Fail

A requirement may have multiple tests (normal, error, boundary cases).

---

## 11. Forbidden Practices

| Practice | Why |
|----------|-----|
| `#ifdef TEST` in production code | Breaks the principle that you test the real code |
| Testing `main.cpp` | It's wiring code — verified by integration testing |
| Tests that depend on execution order | Catch2 may reorder; each test must be independent |
| Tests that require hardware | Unit tests run on PC only |
| Dynamic memory in mock setup (if avoidable) | Mirrors production constraint (no dynamic alloc) |
| Ignoring test failures | All failures must be investigated and resolved |

---

## 12. Continuous Integration

When CI is available:

```yaml
# Example: GitLab CI
unit_tests:
  stage: test
  script:
    - cmake --preset gcc
    - cmake --build build/gcc --config Debug
    - ctest --test-dir build/gcc --output-on-failure
  artifacts:
    reports:
      junit: build/gcc/junit-report.xml
```

Tests SHALL be executed:
- On every commit to a module (if CI available)
- Before every release build
- After any change to shared libraries (hlm_can_network, hlm_cplink, elib)

---

## 13. Common Audit Findings (what to avoid)

| Finding | How to prevent |
|---------|---------------|
| Tests exist but don't cover safety paths | Tag safety tests, track coverage per requirement |
| No evidence of test execution | Keep CI logs or manual test reports |
| Mock doesn't match real interface | Use same header file — link-time substitution guarantees API match |
| Tests always pass (never actually assert) | Review tests — every test must have `REQUIRE` or `CHECK` |
| 100% coverage claimed but paths are trivial | Focus coverage on decision points, not LOC |
| Tests written after the fact, not maintained | Run tests in CI; broken tests block merge |

---

## 14. Reference Implementations

The following modules already have working test suites that serve as examples:

| Module | What to learn from it |
|--------|----------------------|
| `hlm_can_network/tests/` | Fixture pattern, mock node, fake clock, Trompeloeil usage |
| `hlm_cplink/tests/` | Watchdog testing, time manipulation, property tests |
| `hlm_backend_bootloader/Tests/` | Interface-based mocking (IFlash), CRC mock, full CMake setup |
| `hlm_backend_common/tests/` | CMakePresets for gcc/msvc/arm, project structure |

---

## Template Reference

- Test report template: `05_TEMPLATE_SUIV.md`
- Verification strategy template: `15_TEMPLATE_Verification_Strategy.md`
