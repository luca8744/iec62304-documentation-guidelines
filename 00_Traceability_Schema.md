# Traceability Schema – IEC 62304 Class C

## Purpose

This document defines **how traceability works** across all 62304 deliverables for any medical device firmware project: which items link to which, the direction of the links, and the ID conventions to adopt.

---

## 1. Master Traceability Diagram

```
                         ┌──────────────────────┐
                         │   ISO 14971          │
                         │   Risk Management    │
                         │   File               │
                         └──────────┬───────────┘
                                    │
                          HAZ-xxx   │  (hazard → safety req)
                                    ▼
┌────────────────┐     ┌──────────────────────┐     ┌────────────────────┐
│  System        │────→│  Software            │────→│  Software          │
│  Requirements  │     │  Requirements (SRS)  │     │  Architecture (SAD)│
│  (SYS-PRJ-xxx) │     │  REQ-COMP-xxx        │     │  SWI-xxx, IF-xxx   │
└────────────────┘     └──────────┬───────────┘     └──────────┬─────────┘
                           │      │                            │
                           │      │                            ▼
                           │      │              ┌──────────────────────┐
                           │      │              │  Software Detailed   │
                           │      │              │  Design (SDD)        │
                           │      │              │  (algorithms, APIs)  │
                           │      │              └──────────┬───────────┘
                           │      │                         │
                           │      │                         ▼
                           │      │              ┌──────────────────────┐
                           │      │              │  Source Code         │
                           │      │              │  (files, functions)  │
                           │      │              └──────────┬───────────┘
                           │      │                         │
                           ▼      ▼                         ▼
                    ┌─────────────────────────────────────────────┐
                    │              VERIFICATION                    │
                    │  ┌─────────┐ ┌─────────┐ ┌──────────────┐  │
                    │  │Unit Test│ │Integr.  │ │System Test   │  │
                    │  │UT-xxx   │ │Test     │ │ST-xxx        │  │
                    │  │         │ │IT-xxx   │ │              │  │
                    │  └─────────┘ └─────────┘ └──────────────┘  │
                    └─────────────────────────────────────────────┘
```

---

## 2. Document Flow Diagram

```
┌───────────────────────────────────────────────────────────────────────────┐
│                          62304 DOCUMENT FLOW                               │
│                                                                            │
│  ┌─────────┐       ┌─────────┐       ┌─────────┐       ┌─────────┐      │
│  │   SYS   │──────→│   SRS   │──────→│   SAD   │──────→│   SDD   │      │
│  │ (system)│       │ (device)│       │ (device)│       │ (device)│      │
│  └────┬────┘       └────┬────┘       └────┬────┘       └────┬────┘      │
│       │                  │                  │                  │           │
│       │    ┌─────────┐   │   ┌──────────┐  │                  │           │
│       └───→│  RISK   │───┘   │  SOUP    │──┘                  │           │
│            │(ISO14971)│       │Management│                     │           │
│            └─────────┘       └──────────┘                     │           │
│                                                                │           │
│                                                    ┌───────────▼────────┐ │
│                                                    │   Source Code      │ │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐       └───────────┬────────┘ │
│  │   SST   │←───│   SIT   │←───│  SUIV   │←──────────────────┘          │
│  │ (system │    │(integr. │    │ (unit   │                               │
│  │  test)  │    │  test)  │    │  test)  │                               │
│  └────┬────┘    └────┬────┘    └────┬────┘                               │
│       │              │              │                                     │
│       ▼              ▼              ▼                                     │
│  ┌──────────────────────────────────────────────────┐                    │
│  │              RELEASE (SRel)                       │                    │
│  │  Traceability matrix complete + all tests pass   │                    │
│  └──────────────────────────────────────────────────┘                    │
│                                                                            │
│  Supporting processes (continuous throughout the lifecycle):               │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                               │
│  │   SCM   │    │   SPR   │    │   SDP   │                               │
│  │(config  │    │(problem │    │(dev plan│                               │
│  │ mgmt)   │    │ resolut)│    │  )      │                               │
│  └─────────┘    └─────────┘    └─────────┘                               │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Link Types and Direction

| Link | From | To | Meaning | Mandatory (Class C) |
|------|------|----|---------|---------------------|
| L1 | System Req (SYS-xxx) | SW Req (REQ-xxx) | SW requirement derives from system need | Yes |
| L2 | Hazard (HAZ-xxx) | SW Req (REQ-xxx) | Requirement mitigates a risk | Yes (for safety reqs) |
| L3 | SW Req (REQ-xxx) | SWI-xxx | Requirement allocated to architecture module | Yes |
| L4 | SWI-xxx | SDD section | Architecture item detailed in SDD | Yes |
| L5 | SDD section | Source file/function | Design implemented in code | Yes |
| L6 | SW Req (REQ-xxx) | Test Case (UT/IT/ST-xxx) | Requirement verified by test | Yes |
| L7 | Test Case | Test Result | Test was executed | Yes |
| L8 | IF-xxx | IT-xxx | Interface verified by integration test | Yes |
| L9 | SM-xxx | ST-xxx | Safety mechanism verified by system test | Yes |
| L10 | SOUP-xxx | REQ-xxx | Requirements placed on SOUP item | Yes |

---

## 4. ID Convention

Adapt `<PRJ>` (project acronym) and `<COMP>` (component acronym) to your project.

| Artifact | ID Format | Example | Document |
|----------|-----------|---------|----------|
| System Requirement | `SYS-<PRJ>-<NNN>` | SYS-DEV-001 | System Requirements |
| System Safety Req | `SYS-<PRJ>-S<NNN>` | SYS-DEV-S012 | System Requirements |
| Software Requirement | `REQ-<COMP>-<NNN>` | REQ-CTRL-012 | SRS |
| Safety SW Requirement | `REQ-<COMP>-S<NNN>` | REQ-CTRL-S001 | SRS |
| Hazard | `HAZ-<COMP>-<NNN>` | HAZ-CTRL-003 | Risk Management |
| Software Item | `SWI-<NNN>` | SWI-005 | SAD |
| Interface | `IF-<NNN>` | IF-003 | SAD |
| Safety Mechanism | `SM-<NNN>` | SM-007 | SAD |
| Unit Test | `UT-<COMP>-<NNN>` | UT-CTRL-042 | Verification Report |
| Integration Test | `IT-<COMP>-<NNN>` | IT-CTRL-008 | Integration Test Report |
| System Test | `ST-<COMP>-<NNN>` | ST-CTRL-015 | System Test Report |
| Problem Report | `BUG-<COMP>-<NNN>` | BUG-CTRL-003 | Problem Resolution Log |
| SOUP Item | `SOUP-<COMP>-<NNN>` | SOUP-CTRL-001 | SOUP Management |

---

## 5. Coverage Rules (Class C)

| Rule | Description | Gap = Audit Finding |
|------|-------------|---------------------|
| C1 | Every REQ-xxx has ≥1 test (UT, IT, or ST) | Untested requirement |
| C2 | Every safety REQ traces to a HAZ-xxx | Unmotivated safety requirement |
| C3 | Every HAZ-xxx with SW cause has ≥1 REQ | Unmitigated software hazard |
| C4 | Every REQ-xxx maps to ≥1 SWI | Unimplemented requirement |
| C5 | Every SWI appears in the SDD | Undocumented design |
| C6 | Every IF-xxx has ≥1 IT-xxx | Untested interface |
| C7 | Every SM-xxx has ≥1 ST-xxx | Unverified safety mechanism |
| C8 | Every test has a recorded result | Unexecuted test |
| C9 | Every SOUP-xxx has requirements placed on it | Uncontrolled SOUP |

---

## 6. Practical Example: Full Chain

```
SYS-<PRJ>-S002: "Persistent configuration data shall be protected with integrity check"
    │
    │ [L1: derives]
    ▼
REQ-<COMP>-031: "NVM data shall be protected by CRC32; mismatch → zeroed (fail-safe)"
    │
    │ [L3: allocated to]          [L6: verified by]
    ▼                                    │
SWI-007 (Settings module)                │
SWI-008 (CRC module)                     │
SM-002 (CRC on NVM)                     │
    │                                    ▼
    │ [L4: detailed in]          UT-<COMP>-007: "CRC mismatch → field zeroed"
    ▼                            IT-<COMP>-005: "Write + reboot → data intact"
SDD §8.3 (load algorithm)       ST-<COMP>-005: "Config survives reset"
SDD §8.4 (save algorithm)
    │
    │ [L5: implemented in]
    ▼
Settings.cpp, CRC.cpp
```

---

*These guidelines apply to any IEC 62304 Class C embedded firmware project.*
