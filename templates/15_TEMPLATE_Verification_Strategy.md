# Software Verification Strategy — SVS-HLM-001

| Field | Value |
|-------|-------|
| Document ID | SVS-HLM-001 |
| Product | <Product Name> |
| Safety Class | C |
| Revision | 0.1 |
| Date | YYYY-MM-DD |
| Author | <Name> |
| Reviewed by | <SW Quality Manager> |
| Approved by | <Risk Manager> |

---

## 1. Purpose

This document defines the criteria and rationale for selecting verification methods for each software requirement across all modules of the HLM system. It ensures that:

- Verification method assignment is systematic, traceable, and auditable
- Safety-related requirements receive verification proportional to their risk contribution
- The approach complies with IEC 62304, IEC 60601-1, ISO 14971, and ISO 13485

This document governs the verification activities documented in:
- SUIV (Software Unit Implementation & Verification)
- SIT (Software Integration Testing)
- SST (Software System Testing)

---

## 2. Normative References

| Standard | Clause | Relevance |
|----------|--------|-----------|
| IEC 62304:2006/Amd1:2015 | §5.5, §5.6, §5.7, §5.8 | Software verification and validation process |
| IEC 60601-1:2005+A1+A2 | §4.1 | Defines verification methods (Test, Analysis, Inspection, Demonstration) |
| ISO 14971:2019 | §7.2, §7.4 | Verification of risk control measures |
| ISO 13485:2016 | §7.3.6, §7.3.7 | Design verification and validation |
| IEC 62304 | §4.3 | Software safety classification |

---

## 3. Definitions of Verification Methods

### 3.1 Test (T) — Dynamic Verification

Execution of the software unit, module, or system under controlled conditions, comparing actual results against expected results.

**Includes:**
- Unit tests (host-based, mocked hardware dependencies)
- Integration tests (module interaction on host or target)
- System tests (full system on target hardware)
- Automated regression tests (CI/CD)

**Evidence produced:** Test report with pass/fail, coverage report

### 3.2 Analysis (A) — Analytical Verification

Evaluation through calculation, modeling, simulation, or instrumented measurement — without requiring full functional execution of the requirement.

**Includes:**
- Worst-case execution time (WCET) analysis
- Stack usage analysis (static or measured)
- Timing analysis (profiling, logic analyzer)
- Memory footprint analysis
- Code complexity metrics
- Formal verification (if applicable)

**Evidence produced:** Analysis report with methodology, tools, results, pass/fail criteria

### 3.3 Inspection / Review (I) — Static Verification

Examination of design artifacts, source code, or configuration against defined criteria, performed by qualified personnel.

**Includes:**
- Code review (peer review or formal inspection)
- Design review (architecture, interfaces)
- Configuration audit (pin assignments, peripheral setup, ISR priorities)
- Static analysis tool output (MISRA, lint)
- Checklist-based inspection

**Evidence produced:** Review record with reviewer name, date, findings, resolution

### 3.4 Demonstration (D) — Observational Verification

Functional operation of the software on the target system, where the result is observed by qualified personnel (not measured programmatically).

**Includes:**
- UI visual verification (layout, colors, navigation)
- Operator workflow validation
- Multi-language display verification
- End-to-end scenarios requiring human judgment

**Evidence produced:** Demonstration protocol, observer signature, photo/video evidence (if applicable)

---

## 4. Assignment Criteria

### 4.1 Decision Rules

The verification method for each requirement SHALL be assigned according to the following rules, applied in priority order:

| Priority | Rule | Assigned Method |
|----------|------|-----------------|
| 1 | Requirement mitigates a risk identified in Risk Management (ISO 14971) | **Test** (mandatory) + at least one additional method |
| 2 | Requirement has measurable, deterministic behavior (logic, calculations, state transitions, protocol parsing, error handling) | **Test** |
| 3 | Requirement specifies timing, performance, memory, throughput constraints | **Analysis** |
| 4 | Requirement defines hardware configuration, peripheral setup, memory layout, ISR priorities, coding constraints | **Inspection** |
| 5 | Requirement describes operator-observable behavior requiring human judgment | **Demonstration** |

### 4.2 Safety Class Escalation Rules

| Safety Class | Minimum Verification Rigor |
|--------------|---------------------------|
| **Class C** | All functional requirements: Test. Safety-critical paths: Test + one additional method (Analysis or Inspection). Review alone is NEVER sufficient for functional or safety requirements. |
| **Class B** | Functional requirements: Test or Analysis. Inspection acceptable only for configuration/architectural constraints. |
| **Class A** | Any single method is acceptable. |

### 4.3 Mandatory Dual Verification

The following categories of requirements SHALL be verified with **two independent methods**:

| Category | Primary Method | Secondary Method |
|----------|---------------|-----------------|
| Risk control measures (ISO 14971 §7.2) | Test | Analysis or Inspection |
| Safety requirements (REQ-xxx-S0xx) | Test | Analysis or Inspection |
| Watchdog / timeout mechanisms | Test | Analysis (timing) |
| CRC / integrity checks | Test | Inspection (algorithm review) |
| Fault detection / propagation | Test | Integration Test or Demonstration |

### 4.4 When Review/Inspection is Acceptable as Sole Method

Inspection alone is acceptable ONLY for:
- Hardware pin/peripheral configuration (verified by inspection of initialization code)
- Memory map layout (verified by linker script inspection)
- ISR priority assignments (verified by code inspection)
- Coding standard compliance (verified by static analysis tools)
- Architectural constraints ("no dynamic allocation") — verified by static analysis + review
- Interface definitions that are not safety-critical

**NEVER acceptable alone for:**
- Any requirement traced to a risk control measure
- Any requirement with prefix `REQ-xxx-Sxxx` (safety)
- Any requirement describing runtime behavior

---

## 5. Traceability to Risk Management

Each requirement traced to a hazardous situation or risk control measure in the Risk Management file SHALL have:

| Field | Required |
|-------|----------|
| Requirement ID | Yes |
| Associated Hazard / Risk ID | Yes |
| Risk Control Measure reference | Yes |
| Verification Method (primary) | Test (mandatory) |
| Verification Method (secondary) | Analysis, Inspection, or Demonstration |
| Test ID(s) | Yes |
| Verification Status | Pass / Fail / Pending |

---

## 6. Verification Method Assignment Matrix (Template)

| Req ID | Description (brief) | Safety Class | Risk Linked | Primary Method | Secondary Method | Justification |
|--------|---------------------|--------------|-------------|----------------|-----------------|---------------|
| REQ-xxx-001 | <description> | C | Yes / No | T / A / I / D | T / A / I / D / — | <Why this method> |
| REQ-xxx-002 | <description> | C | Yes | T | I | Risk mitigation requires Test; Inspection confirms HW config |
| REQ-xxx-S001 | <safety requirement> | C | Yes | T | A | Safety: Test for functional behavior + Analysis for timing bound |

---

## 7. Tools and Infrastructure

| Purpose | Tool | Version | Qualification |
|---------|------|---------|---------------|
| Unit test framework | <Unity / Catch2 / Google Test> | <ver> | <Tool qualification ref or justification> |
| Mock generation | <CMock / FFF / manual> | <ver> | — |
| Code coverage | <gcov / BullseyeCoverage> | <ver> | — |
| Static analysis | <PC-lint / cppcheck / Polyspace> | <ver> | — |
| Timing analysis | <Logic analyzer / profiler> | <ver> | — |
| WCET analysis | <aiT / RapiTime / manual> | <ver> | — |
| CI/CD platform | <Jenkins / GitLab CI / GitHub Actions> | <ver> | — |

### 7.1 Tool Qualification

Per IEC 62304 §5.6.7, tools used to verify safety-critical requirements SHALL be qualified or their output independently verified. Qualification evidence:

- Tool validation report (or reference to vendor documentation)
- Known limitations and workarounds
- Version under configuration management

---

## 8. Coverage Targets

| Level | Statement | Branch | MC/DC | Applicability |
|-------|-----------|--------|-------|---------------|
| Safety-critical paths (REQ-xxx-Sxxx) | 100% | 100% | Recommended | All Class C modules |
| Functional requirements | ≥ 90% | ≥ 80% | Not required | All modules |
| Non-safety utility code | ≥ 80% | ≥ 60% | Not required | Shared libraries |

Uncovered paths SHALL be documented with justification and risk assessment.

---

## 9. Independence Requirements

| Activity | Independence Level | Justification |
|----------|-------------------|---------------|
| Unit test authoring | Same team, different person preferred | IEC 62304 §5.5.2 |
| Code review | Different person than author (mandatory) | IEC 62304 §5.5.3 |
| Integration testing | Same team acceptable | — |
| System testing | Independent QA recommended | ISO 13485 §7.3.6 |
| Verification Strategy approval | Risk Manager + QA Manager | Independence from development |

---

## 10. Verification Execution Sequence

```
┌─────────────────────────────────────────────────────────┐
│ 1. Verification Strategy (this document) — approved     │
├─────────────────────────────────────────────────────────┤
│ 2. Unit Verification (SUIV)                             │
│    - Unit tests (host-based)                            │
│    - Static analysis                                    │
│    - Code review                                        │
│    - Coverage analysis                                  │
├─────────────────────────────────────────────────────────┤
│ 3. Integration Testing (SIT)                            │
│    - Module interaction tests                           │
│    - Communication protocol tests                       │
│    - CPLink / CAN integration                           │
├─────────────────────────────────────────────────────────┤
│ 4. System Testing (SST)                                 │
│    - Full system on target hardware                     │
│    - Demonstration activities                           │
│    - Performance / timing analysis                      │
├─────────────────────────────────────────────────────────┤
│ 5. Traceability Cross-Check                             │
│    - All requirements have verification evidence        │
│    - All risk controls are verified                     │
│    - Coverage targets met or justified                  │
└─────────────────────────────────────────────────────────┘
```

---

## 11. Handling Deviations

If a requirement cannot be verified with the assigned method:

1. Document the deviation (requirement ID, intended method, actual method)
2. Provide technical justification
3. Perform risk assessment of the deviation
4. Obtain approval from Risk Manager
5. Record in Deviation Log (Section 12)

### Deviation Log

| Req ID | Intended Method | Actual Method | Justification | Risk Impact | Approved by | Date |
|--------|----------------|---------------|---------------|-------------|-------------|------|
| | | | | | | |

---

## 12. Review and Maintenance

This document SHALL be reviewed:
- At project start (initial approval)
- When new modules are added
- When safety classification changes
- When risk management is updated
- At each design review milestone

---

## 13. Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Author (SW Engineer) | | | |
| SW Quality Manager | | | |
| Risk Manager | | | |
| Project Manager | | | |

---

## Revision History

| Rev | Date | Author | Changes |
|-----|------|--------|---------|
| 0.1 | YYYY-MM-DD | <Name> | Initial draft |
