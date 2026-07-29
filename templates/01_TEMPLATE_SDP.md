# Software Development Plan – SDP-<PRJ>-001

| Field | Value |
|-------|-------|
| Document ID | SDP-<PRJ>-001 |
| Product | <Product Name> |
| Revision | 0.1 |
| Date | YYYY-MM-DD |
| Author | <Name> |
| Approved by | <Name> |

---

## 1. Purpose and Scope

This document defines the software development plan for <Product Name>, governing all development, verification, and maintenance activities.

---

## 2. References

| Document | Title |
|----------|-------|
| IEC 62304:2006/Amd1:2015 | Medical device software – Software life cycle processes |
| ISO 14971:2019 | Application of risk management to medical devices |
| SYS-<PRJ>-001 | System Requirements Specification |

---

## 3. Definitions and Abbreviations

| Term | Definition |
|------|-----------|
| SDP | Software Development Plan |
| SRS | Software Requirements Specification |
| SAD | Software Architecture Design |
| SDD | Software Detailed Design |
| SOUP | Software of Unknown Provenance |

---

## 4. Software Safety Classification

| Component | Class | Justification |
|-----------|-------|---------------|
| <Component> | C | <Reference to risk analysis> |

---

## 5. Development Model and Lifecycle

<Describe the development model (V-model, iterative, agile-hybrid).>

### 5.1 Phases and Milestones

| Phase | Entry Criteria | Exit Criteria | Deliverables |
|-------|---------------|---------------|--------------|
| Requirements | System Req approved | SRS reviewed | SRS |
| Architecture | SRS approved | SAD reviewed | SAD |
| Detailed Design | SAD approved | SDD reviewed | SDD |
| Implementation | SDD approved | Code review + unit tests pass | Source code |
| Integration Testing | Units verified | All IT pass | IT Report |
| System Testing | Integration verified | All ST pass | ST Report |
| Release | All tests pass | Release checklist complete | Release package |

---

## 6. Deliverables

| Document | IEC 62304 Clause | Template |
|----------|-----------------|----------|
| SRS | §5.2 | 02_TEMPLATE_SRS.md |
| SAD | §5.3 | 03_TEMPLATE_SAD.md |
| SDD | §5.4 | 04_TEMPLATE_SDD.md |
| SUIV Report | §5.5 | 05_TEMPLATE_SUIV.md |
| SIT Report | §5.6 | 06_TEMPLATE_SIT.md |
| SST Report | §5.7 | 07_TEMPLATE_SST.md |
| Release Record | §5.8 | 08_TEMPLATE_SRel.md |

---

## 7. Tools and Environment

| Tool | Purpose | Version |
|------|---------|---------|
| <Compiler> | Build | <Version> |
| <IDE> | Development | <Version> |
| <Static analysis tool> | Code quality | <Version> |
| <Test framework> | Unit testing | <Version> |
| Git | Version control | <Version> |

---

## 8. Coding Standards

| Standard | Scope | Enforcement |
|----------|-------|-------------|
| <e.g., MISRA C++:2023> | All production code | <Static analysis tool> |

---

## 9. Verification Strategy

### 9.1 Unit Testing
- Coverage target: ≥ 100% statement coverage on safety-critical paths, ≥ 80% branch overall
- Tool: <Test framework>
- Responsibility: Developer + independent reviewer

### 9.2 Integration Testing
- Strategy: Bottom-up (HAL → Driver → Application)
- Environment: Target hardware
- Tool: <Bus analyzer, etc.>

### 9.3 System Testing
- Environment: Production hardware
- Independence: Tester ≠ developer
- Coverage: All SRS requirements

### 9.4 Code Review
- All code reviewed before merge
- Checklist: <Reference>

---

## 10. Risk Management Integration

- SW hazard analysis per ISO 14971
- Safety requirements traced from hazards to SRS
- Safety tests verify risk control measures
- Risk analysis updated at each design phase

---

## 11. Configuration Management

- Tool: Git
- Branching: main (release) / develop / feature branches
- Baselines: Git tags at each release

---

## 12. Roles and Responsibilities

| Role | Person | Responsibilities |
|------|--------|-----------------|
| SW Architect | <Name> | Architecture, design reviews |
| Developer | <Name> | Implementation, unit tests |
| Tester | <Name> | Integration and system tests |
| QA / Reviewer | <Name> | Document review, process compliance |

---

## 13. Schedule and Milestones

| Milestone | Target Date | Status |
|-----------|-------------|--------|
| SRS Complete | YYYY-MM-DD | |
| SAD Complete | YYYY-MM-DD | |
| Implementation Complete | YYYY-MM-DD | |
| Verification Complete | YYYY-MM-DD | |
| Release | YYYY-MM-DD | |

---

## Revision History

| Rev | Date | Author | Changes |
|-----|------|--------|---------|
| 0.1 | YYYY-MM-DD | <Name> | Initial draft |
