# System Requirements Specification – SYS-<PRJ>-001

| Field | Value |
|-------|-------|
| Document ID | SYS-<PRJ>-001 |
| Product | <Product Name> |
| Revision | 0.1 |
| Date | YYYY-MM-DD |
| Author | <Name> |
| Approved by | <Name> |

---

## 1. Purpose and Scope

This document defines the system-level requirements for <Product Name>. It is the top-level reference from which all device-level software requirements are derived.

---

## 2. System Description

### 2.1 Intended Use

<Describe the clinical intended use of the device.>

### 2.2 Operating Environment

<Describe the physical and clinical environment.>

### 2.3 User Profiles

| User | Role | Training |
|------|------|----------|
| <User type> | <Role description> | <Expected training> |

---

## 3. System Architecture Overview

### 3.1 Subsystem / Node Map

| Subsystem | Function | Communication |
|-----------|----------|---------------|
| <Subsystem A> | <Primary function> | <Bus/protocol> |

### 3.2 Communication Architecture

<Describe bus topology, protocols, redundancy.>

---

## 4. Functional Requirements

### 4.1 Clinical Functions

| ID | Requirement | Rationale | Allocation | V |
|----|-------------|-----------|------------|---|
| SYS-<PRJ>-001 | The system shall <verb> <object> <condition>. | <Why> | <Subsystem(s)> | T |

### 4.2 Operator Interface Functions

| ID | Requirement | Rationale | Allocation | V |
|----|-------------|-----------|------------|---|
| SYS-<PRJ>-0xx | The system shall <verb> <object> <condition>. | <Why> | <Subsystem(s)> | T |

### 4.3 Communication Functions

| ID | Requirement | Rationale | Allocation | V |
|----|-------------|-----------|------------|---|
| SYS-<PRJ>-0xx | The system shall <verb> <object> <condition>. | <Why> | <Subsystem(s)> | T |

---

## 5. Performance Requirements

| ID | Requirement | Rationale | Allocation | V |
|----|-------------|-----------|------------|---|
| SYS-<PRJ>-0xx | The system shall <verb> <object> <condition>. | <Why> | <Subsystem(s)> | Me |

---

## 6. Interface Requirements

### 6.1 Internal (Inter-Subsystem)

| ID | Requirement | Rationale | Allocation | V |
|----|-------------|-----------|------------|---|
| SYS-<PRJ>-IF0xx | <Interface requirement> | <Why> | <Subsystem(s)> | T |

### 6.2 External (Power, Sensors, Hospital Network)

| ID | Requirement | Rationale | Allocation | V |
|----|-------------|-----------|------------|---|
| SYS-<PRJ>-IF0xx | <Interface requirement> | <Why> | <Subsystem(s)> | T |

---

## 7. Safety Requirements (from ISO 14971)

| ID | Requirement | Rationale | Hazard Ref | Allocation | V |
|----|-------------|-----------|------------|------------|---|
| SYS-<PRJ>-S001 | The system shall <safety action>. | <Risk control rationale> | HAZ-xxx | <Subsystem(s)> | T |

---

## 8. Regulatory Requirements

| Standard | Requirement | How Addressed |
|----------|-------------|---------------|
| IEC 60601-1 | <Clause> | <How> |
| IEC 62304 | <Clause> | <How> |

---

## 9. Allocation Matrix (System Req → Subsystem)

| SYS Req | Subsystem A | Subsystem B | Subsystem C |
|---------|:-----------:|:-----------:|:-----------:|
| SYS-<PRJ>-001 | ✓ | | |
| SYS-<PRJ>-002 | ✓ | ✓ | |

---

## 10. Traceability to Intended Use / Risk Analysis

| SYS Req | Source |
|---------|--------|
| SYS-<PRJ>-001 | Intended use statement §2.1 |
| SYS-<PRJ>-S001 | HAZ-xxx (ISO 14971 risk analysis) |

---

## Revision History

| Rev | Date | Author | Changes |
|-----|------|--------|---------|
| 0.1 | YYYY-MM-DD | <Name> | Initial draft |
