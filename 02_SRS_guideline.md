# Software Requirements Specification (SRS) – Guideline

## Standard Reference
IEC 62304 §5.2

## What It Is

The SRS defines **what** the software must do. Every requirement must be testable, traceable, and unambiguous. This is the foundation for all downstream activities: design, implementation, and testing.

## Required Content (Class C)

### 1. Functional Requirements
Each requirement must specify:
- A unique identifier (e.g., REQ-COMP-001)
- The function to be performed
- Input/output behavior
- Performance criteria (if applicable)

### 2. Performance and Timing Requirements
- Response times, throughput, latency
- Polling rates, update frequencies
- Worst-case timing budgets

### 3. Interface Requirements
- External interfaces (communication protocol, message formats)
- Hardware interfaces (peripheral addresses, GPIO, timer configurations)
- User interfaces (physical controls, feedback indicators)

### 4. Safety Requirements
- Derived from risk analysis (ISO 14971)
- Requirements implementing risk control measures
- Must be explicitly traced to hazards

### 5. Security Requirements (if applicable)
- Authentication, access control
- Message filtering, node addressing

### 6. SOUP Requirements
- Functional and performance requirements on SOUP items
- Hardware/software compatibility requirements

### 7. Requirements for Operation and Maintenance
- Firmware update mechanism
- Diagnostic capabilities
- Configuration management (serial number, device ID, etc.)

## How to Write Good Requirements

### Format

Use the **enriched tabular format** for all requirements, grouped by functional area:

```
| ID | Requirement | Rationale | Priority | V | Trace |
|----|-------------|-----------|----------|---|-------|
| REQ-COMP-001 | The firmware shall <action> <object> <condition>. | Why this is needed | M | T | SYS-PRJ-001 |
```

Column definitions:
- **ID**: REQ-COMP-NNN (or REQ-COMP-SNNN for safety requirements)
- **Requirement**: Full "shall" statement — one behavior per row
- **Rationale**: Brief explanation of design intent or safety justification
- **Priority**: M = Mandatory, O = Optional
- **V**: T = Test, I = Inspection, A = Analysis, D = Demonstration, Me = Measurement
- **Trace**: SYS-xxx (system req) and/or HAZ-xxx (hazard)

### Example
```
| ID | Requirement | Rationale | Priority | V | Trace |
|----|-------------|-----------|----------|---|-------|
| REQ-COMP-012 | The firmware shall report sensor readings within 200 ms of measurement, ±1 LSB resolution. | Real-time monitoring requires timely data delivery. | M | T | SYS-PRJ-034 |
```

### Rules
- One requirement per statement (no "and" linking two different behaviors)
- Use "shall" for mandatory, "should" for recommended, "may" for optional
- Avoid subjective terms ("fast", "reliable", "user-friendly")
- Every requirement must have a verification method

## Derivation Sources

For an existing codebase, derive requirements from:
1. **System requirements** (what does the system expect from this component?)
2. **Code analysis** (what does the code actually do? → reverse-engineer)
3. **Risk analysis** (what must the SW do to mitigate hazards?)
4. **Regulatory** (IEC 60601-1, IEC 62304 itself, applicable particular standards)

## Tips

- Number requirements sequentially; don't re-use numbers after deletion
- Group by category (functional, interface, safety, performance)
- Keep a "rationale" field for non-obvious requirements
- Version the SRS — when requirements change, update the version

## Common Audit Findings

- Requirements that are not testable ("the system shall be reliable")
- Missing safety requirements (risk analysis identifies hazards but SRS doesn't address them)
- No traceability to system requirements or risk analysis
- Requirements written after implementation (not illegal, but requires careful justification)
- Ambiguous requirements with multiple interpretations

## Template Structure

```
1. Purpose and Scope
2. References
3. Definitions
4. System Overview (brief context)
5. Functional Requirements
   5.1 Primary function
   5.2 Secondary function(s)
   5.3 Communication
   5.4 Configuration / Persistent Settings
   5.5 Firmware Update Support
6. Interface Requirements
7. Performance Requirements
8. Safety Requirements
9. SOUP Requirements
10. Traceability to System Requirements
```
