# Software Detailed Design – SDD-<COMP>-001

| Field | Value |
|-------|-------|
| Document ID | SDD-<COMP>-001 |
| Component | <Component Name> |
| Product | <Product Name> |
| Safety Class | C |
| Revision | 0.1 |
| Date | YYYY-MM-DD |
| Author | <Name> |
| Approved by | <Name> |

---

## 1. Purpose

This document provides the detailed design for each software unit of <Component Name>, sufficient to allow implementation and unit-level verification.

---

## 2. Module: <Module Name> (SWI-001)

### 2.1 Structure

```cpp
class <ClassName> {
public:
    <return_type> <method>(<parameters>);
private:
    <type> <member>;
};
```

### 2.2 Algorithms

**<Function name>:**

```
FUNCTION <function_name>(input):
    IF <precondition not met>:
        RETURN error_code
    <step 1>
    <step 2>
    IF <error condition>:
        <error handling>
    RETURN result
END FUNCTION
```

### 2.3 Interfaces (Public API)

| Method | Parameters | Return | Preconditions | Postconditions |
|--------|-----------|--------|---------------|----------------|
| <method> | <params> | <return> | <precond> | <postcond> |

### 2.4 Error Handling

| Error Condition | Detection | Response | Safety Impact |
|-----------------|-----------|----------|---------------|
| <Error> | <How detected> | <Action taken> | <Impact> |

### 2.5 Timing Constraints

| Operation | WCET | Budget | Measured |
|-----------|------|--------|----------|
| <Operation> | <µs> | <µs> | <µs> |

---

## 3. Module: <Module Name> (SWI-002)

<Repeat sections 2.1–2.5 for each module.>

---

## 4. Data Types

| Type | Definition | Range | Usage |
|------|-----------|-------|-------|
| <Type name> | <Structure> | <Valid range> | <Where used> |

---

## 5. Error Handling Summary

| Module | Error | Detection | Recovery | Fallback |
|--------|-------|-----------|----------|----------|
| SWI-001 | <Error> | <How> | <Action> | <Safe state> |

---

## 6. Timing Constraints Summary

| Path | Trigger | Deadline | WCET |
|------|---------|----------|------|
| <Critical path> | <Event> | <ms/µs> | <ms/µs> |

---

## 7. Concurrency Analysis

| Shared Resource | Accessed by | Protection | Risk if Unprotected |
|-----------------|-------------|------------|---------------------|
| <Resource> | <ISR / main loop / task> | <Critical section / mutex> | <Consequence> |

---

## 8. Defensive Programming Measures

| Measure | Applied to | Purpose |
|---------|-----------|---------|
| Range check | All external inputs | Prevent out-of-bounds |
| CRC verification | NVM reads | Detect corruption |
| Watchdog refresh | Main loop | Detect hang |

---

## 9. Traceability to Architecture

| SDD Section | SAD Item (SWI) | SAD Interface (IF) |
|-------------|----------------|-------------------|
| §2 | SWI-001 | IF-001 |
| §3 | SWI-002 | IF-002 |

---

## 10. Compliance Checklist

| Check | Status | Notes |
|-------|--------|-------|
| All SWI from SAD have detailed design | ☐ | |
| All public interfaces documented | ☐ | |
| All error paths documented | ☐ | |
| Timing analysis for safety paths | ☐ | |
| Concurrency analysis complete | ☐ | |
| Boundary values specified | ☐ | |

---

## 11. Open Items / Recommendations

| ID | Description | Priority | Status |
|----|-------------|----------|--------|
| OI-001 | <Open item> | <H/M/L> | Open |

---

## Revision History

| Rev | Date | Author | Changes |
|-----|------|--------|---------|
| 0.1 | YYYY-MM-DD | <Name> | Initial draft |
