# System Requirements Specification – Guideline

## Standard Reference
- IEC 62304 §5.2 requires SW requirements to be **derived from** system requirements
- IEC 60601-1 §14 (PEMS) requires system-level requirements for programmable systems
- ISO 14971 feeds hazards into system requirements as safety constraints

## What It Is

The System Requirements define **what the complete system must do** at the top level, before decomposition into individual devices/subsystems. They are the source from which all device-level software requirements are derived.

Without this document, you cannot demonstrate the L1 link in the traceability chain:
```
SYS-xxx → REQ-xxx → SWI → Code → Test
```

## Scope

The System Requirements cover the **whole medical device** — not just one subsystem. They describe:
- What the device does (clinical function)
- How the operator interacts with it
- How subsystems communicate and cooperate
- Performance and safety constraints at system level

Each device's SRS then takes the relevant system requirements and decomposes them into device-specific software requirements.

## Required Content

### 1. System Functional Requirements
- Clinical functions (primary device function, safety functions)
- Operator interface functions (controls, displays, alarms)
- Communication between subsystems

### 2. System Performance Requirements
- Throughput, rates, tolerances relevant to clinical function
- Response times at operator level
- Update rates for displays and controls

### 3. System Interface Requirements
- Internal bus architecture (communication protocol, topology)
- External interfaces (power supply, sensors, actuators)
- Operator interface (physical controls, displays)

### 4. System Safety Requirements
- Derived from ISO 14971 risk analysis
- Alarm conditions and responses
- Safe states for each subsystem
- Redundancy and independence requirements

### 5. Regulatory and Standards Requirements
- IEC 60601-1 general requirements
- IEC 60601-2-xx (particular standard applicable to your device type)
- Biocompatibility, EMC, electrical safety at system level

### 6. System Architecture (high-level)
- Subsystem/node map (which devices, which bus, which functions)
- Allocation of functions to subsystems

---

## Relationship to Device-Level Documents

```
┌──────────────────────────────────────────────────────────────┐
│         SYSTEM REQUIREMENTS (SYS-<PRJ>-xxx)                  │
│                                                               │
│  SYS-PRJ-001: "The operator shall control <function>          │
│                 via <input mechanism>"                        │
│                                                               │
│  SYS-PRJ-002: "Subsystems shall communicate via              │
│                 <protocol> with <latency> latency"            │
│                                                               │
│  SYS-PRJ-003: "The system shall provide <feedback>           │
│                 to the operator"                              │
└─────────┬────────────────────┬───────────────────────────────┘
          │                    │                    │
          ▼                    ▼                    ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│   Subsystem A    │  │   Subsystem B    │  │   Subsystem C    │
│   SRS            │  │   SRS            │  │   SRS            │
│   REQ-SUBA-xxx   │  │   REQ-SUBB-xxx   │  │   REQ-SUBC-xxx   │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

### Derivation Example

```
SYS-PRJ-001: "The operator shall control <parameter>
              via <input> with visual feedback"
    │
    ├──→ REQ-SUBA-001: "Report input delta within Xms"
    ├──→ REQ-SUBA-002: "Set indicator as commanded by controller"
    ├──→ REQ-SUBB-015: "Process input delta"
    └──→ REQ-SUBC-008: "Apply output within Yms of command"
```

One system requirement often generates requirements across **multiple subsystems**.

---

## ID Convention

| Level | Format | Example |
|-------|--------|---------|
| System Requirement | `SYS-<PRJ>-<NNN>` | SYS-DEV-001 |
| System Safety Req | `SYS-<PRJ>-S<NNN>` | SYS-DEV-S012 |
| System Interface Req | `SYS-<PRJ>-IF<NNN>` | SYS-DEV-IF003 |

Replace `<PRJ>` with a short project/product acronym (e.g., DEV, PROD, MYD).

---

## How to Write System Requirements

### Format

```
SYS-<PRJ>-<NNN>: <Title>
The system shall <verb> <object> <constraint/condition>.
Rationale: <why this is needed>
Source: <clinical need / standard / risk analysis>
Allocation: <which subsystem(s) are responsible>
Verification: System test / Clinical evaluation / Analysis
```

### Categories to Cover

| Category | Examples |
|----------|---------|
| Operator Input | Physical controls, buttons, knobs, touchscreen |
| Operator Feedback | Visual indicators, display, audio alarms |
| Actuator Control | Motor, pump, valve, heater/cooler |
| Communication | Internal bus parameters, message timing, error handling |
| Data Management | Patient data, event log, configuration |
| Safety | Alarms, safe states, redundancy, watchdog |
| Startup/Shutdown | Boot sequence, self-test, graceful shutdown |
| Maintenance | Firmware update, calibration, diagnostics |

---

## Allocation Matrix (System Req → Subsystem)

| SYS Req | Subsystem A | Subsystem B | Subsystem C | ... |
|---------|:-----------:|:-----------:|:-----------:|-----|
| SYS-PRJ-001 | ✓ | ✓ | | |
| SYS-PRJ-002 | ✓ | ✓ | ✓ | |

This matrix shows which subsystems implement each system requirement and drives the derivation of device-level SRS documents.

---

### Tips

- Write system requirements from the **user/clinical perspective**, not the implementation perspective
- Don't describe HOW (that's design) — describe WHAT and WHY
- Involve clinical application engineers for functional requirements
- Involve risk management for safety requirements
- Keep it technology-agnostic where possible
- Review system requirements with the whole team — they affect everyone

## Common Audit Findings

- No system requirements exist (subsystem SRS written in isolation)
- System requirements are too implementation-specific (design disguised as requirements)
- No allocation to subsystems (impossible to trace downstream)
- Safety requirements not derived from risk analysis
- System requirements written after device development (traceability is retrofitted)

---

## Template Structure

```
1. Purpose and Scope
2. System Description
   - Intended use
   - Operating environment
   - User profiles
3. System Architecture Overview
   - Subsystem/node map
   - Communication architecture
4. Functional Requirements
   - By clinical function
   - By operator interaction (controls, feedback, alarms)
5. Performance Requirements
6. Interface Requirements
   - Internal (inter-subsystem communication)
   - External (power, sensors, hospital network)
7. Safety Requirements (from ISO 14971)
8. Regulatory Requirements
9. Allocation Matrix (System Req → Subsystem)
10. Traceability to Intended Use / Risk Analysis
```
