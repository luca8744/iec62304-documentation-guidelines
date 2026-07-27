# Traceability Matrix – Guideline

## Standard Reference
IEC 62304 §5.1.1 (referenced throughout)

## What It Is

The traceability matrix proves that **every requirement is designed, implemented, and tested** — and nothing is left dangling. It's the backbone of your 62304 evidence package.

## Required Traceability Chains (Class C)

```
System Requirement → Software Requirement → Architecture (SWI) → Detailed Design → Code → Unit Test → Integration Test → System Test
       ↕                    ↕                                                           ↕
  Risk Analysis ←───── Safety Requirement ──────────────────────────────────────→ Safety Test
```

### Minimum Required Chains

| From | To | Purpose |
|------|----|---------|
| System Req → SW Req | Shows SW requirements derive from system needs |
| SW Req → SAD (SWI) | Shows which module implements which requirement |
| SAD → SDD | Shows architecture is detailed |
| SDD → Source Code | Shows code implements the design |
| SW Req → Test Case | Shows every requirement is tested |
| Test Case → Test Result | Shows tests were executed |
| Hazard → SW Req | Shows risks are mitigated by requirements |
| SOUP → Requirements | Shows SOUP has requirements placed on it |

## Format Options

### Option A: Single Matrix (small projects)

| Req ID | Title | SWI | SDD § | Source File | Unit Test | Integration Test | System Test | Result |
|--------|-------|-----|-------|-------------|-----------|-----------------|-------------|--------|
| REQ-COMP-001 | Sensor data reporting | SWI-003 | §4.2 | SensorModule.cpp | UT-003 | IT-001 | ST-001 | PASS |

### Option B: Multiple Linked Matrices (larger projects)

1. **Requirements → Design:** Req ID → SWI → SDD section
2. **Requirements → Code:** Req ID → Source file/function
3. **Requirements → Tests:** Req ID → Test case ID → Result
4. **Risks → Requirements:** Hazard ID → Req ID

### Option C: Tool-Based (recommended for scaling)

Use a requirements management tool (DOORS, Polarion, Jama, or even a spreadsheet with hyperlinks) that:
- Assigns unique IDs to all items
- Tracks links between items
- Can generate coverage reports
- Flags missing links (gaps)

## Coverage Analysis

The matrix should answer:
- **Forward traceability:** Every requirement has at least one test → no untested requirements
- **Backward traceability:** Every test traces back to a requirement → no unnecessary tests
- **Design coverage:** Every requirement maps to at least one SWI → no unimplemented requirements
- **Risk coverage:** Every safety requirement traces to a hazard → no unmotivated safety requirements

## Tips

- Start the matrix early — don't leave it until release time
- Use consistent ID schemes across all documents
- A simple spreadsheet works fine for small projects (5-30 requirements)
- Generate the matrix semi-automatically (scripts that extract IDs and links)
- Highlight gaps in red — makes auditor review easy

## Common Audit Findings

- Requirements exist with no test coverage
- Test cases exist with no link to requirements (what are they verifying?)
- Design elements not traced to any requirement
- Safety requirements not traced to risk analysis
- Matrix is out of date (doesn't reflect current code/requirements)

## Example (generic embedded firmware)

| Req ID | Description | SWI | Test ID | Status |
|--------|-------------|-----|---------|--------|
| REQ-COMP-001 | Report sensor data via communication bus | SWI-003, SWI-005 | ST-001, IT-001 | — |
| REQ-COMP-002 | Apply output command received via bus | SWI-002, SWI-004 | ST-002, IT-003 | — |
| REQ-COMP-003 | CRC32 integrity on NVM data | SWI-007, SWI-008 | UT-007, ST-005 | — |
| REQ-COMP-004 | Abort on clock configuration mismatch | SWI-001 | UT-001, ST-010 | — |
| REQ-COMP-005 | Accept commands only in Operational state | SWI-005 | ST-006, IT-002 | — |
| REQ-COMP-006 | Bootloader entry on command | SWI-009 | ST-008 | — |

## Template Structure

```
1. Purpose
2. Traceability Scheme (diagram showing linked artifacts)
3. ID Conventions
4. Forward Traceability Matrix (Requirement → Test)
5. Backward Traceability Matrix (Test → Requirement)
6. Design Traceability (Requirement → SWI → Code)
7. Risk Traceability (Hazard → Requirement → Test)
8. Coverage Summary
9. Gap Analysis
```
