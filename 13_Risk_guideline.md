# Risk Management (Software Contribution) – Guideline

## Standard Reference
IEC 62304 links to ISO 14971 (Medical devices — Application of risk management)

## What It Is

This is not a standalone 62304 document, but the **software-specific contribution** to the overall risk management file. It ensures that software hazards are identified, assessed, and mitigated.

## Relationship to ISO 14971

```
ISO 14971 Risk Management Process
  │
  ├── Hazard Identification (includes SW-related hazards)
  ├── Risk Estimation (probability × severity)
  ├── Risk Evaluation (acceptable vs unacceptable)
  ├── Risk Control (includes SW risk control measures)
  │     └── → These become SAFETY REQUIREMENTS in the SRS
  └── Residual Risk Evaluation
```

## Required Content (Class C)

### 1. Software Hazard Analysis
- Identify hazardous situations that software can **cause** or **contribute to**
- Consider:
  - Incorrect output (wrong measurement reading → wrong clinical decision)
  - Failure to output (no data reported → operator unaware of critical change)
  - Unintended operation (command accepted in wrong state → unexpected actuator action)
  - Timing failures (late update → delayed operator feedback)

### 2. Software Causes of Hazards
For each hazard, identify potential software causes:
- Algorithm errors
- Communication failures (CAN message lost/corrupted)
- Data corruption (EEPROM, RAM)
- Timing violations
- Unhandled error conditions
- Concurrency issues

### 3. Risk Control Measures (Software)
For each unacceptable risk:
- Define a risk control measure
- Implement as a software requirement (traced to SRS)
- Verify the measure is effective (traced to tests)

### 4. Residual Risk Assessment
- After all controls: what risk remains?
- Is residual risk acceptable?
- Document justification

## Hazard Analysis Methods

### FMEA (Failure Mode and Effects Analysis)
For each software function:
| Function | Failure Mode | Effect | Severity | Probability | Detection | RPN | Control Measure |
|----------|-------------|--------|----------|------------|-----------|-----|-----------------|

### FTA (Fault Tree Analysis)
Top-down: start from hazard, identify all software causes (AND/OR tree)

### HAZOP
Guide words applied to software interfaces: NO, MORE, LESS, REVERSE, LATE, EARLY

## Example (generic embedded firmware)

| Hazard ID | Hazardous Situation | SW Cause | Severity | Prob. | Risk | Control Measure | SRS Req |
|-----------|--------------------|---------| ---------|-------|------|-----------------|---------|
| HAZ-COMP-001 | Wrong output due to incorrect sensor reading | Algorithm error | High | Low | Medium | Sensor range validation + sanity check | REQ-COMP-010 |
| HAZ-COMP-002 | Misleading indicator misleads operator | Command accepted in wrong state | Medium | Low | Low | State-based message filter | REQ-COMP-005 |
| HAZ-COMP-003 | Loss of communication with controller | Bus-off / silent failure | High | Low | Medium | Bus error detection + recovery | REQ-COMP-011 |
| HAZ-COMP-004 | Corrupted device configuration | NVM data corruption | Low | Low | Low | CRC32 on NVM data + fail-safe default | REQ-COMP-003 |
| HAZ-COMP-005 | System unresponsive | Main loop blocked | High | Very Low | Low | Watchdog timer | REQ-COMP-012 |

## Safety Classification Justification

When justifying the software safety class for a component:
- Identify which hazardous situations the software contributes to
- Assess the severity of harm that can result
- Consider whether other independent safety layers exist
- Document the reasoning: "This component is Class C because..."

Class C applies when software failure could **directly cause** a hazardous situation, or contribute to one where no independent safety layer prevents harm.

## Tips

- Involve clinical/application engineers in hazard identification
- Don't limit analysis to "what the software does wrong" — include "what happens if it does nothing"
- Trace every risk control measure to a verifiable requirement
- Review risk analysis when software changes (is the existing analysis still valid?)
- Keep risk management a living document — not a one-time exercise

## Common Audit Findings

- No software-specific hazard analysis (only system-level)
- Risk controls not traced to software requirements
- Risk controls not verified (no test evidence)
- Risk analysis not updated after design changes
- Severity/probability ratings not justified

## Template Structure

```
1. Purpose and Scope
2. Software Contribution to System Hazards
3. Hazard Analysis Table
   - Hazard ID
   - Description of hazardous situation
   - Software cause(s)
   - Severity / Probability / Risk Level
   - Risk control measure(s)
   - Traced to SRS requirement
   - Verification evidence
4. Residual Risk Assessment
5. Risk/Benefit Analysis (if residual risk is not negligible)
6. Risk Management Review Record
```
