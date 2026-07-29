# Software Architecture Design – SAD-<COMP>-001

| Field | Value |
|-------|-------|
| Document ID | SAD-<COMP>-001 |
| Component | <Component Name> |
| Product | <Product Name> |
| Safety Class | C |
| Revision | 0.1 |
| Date | YYYY-MM-DD |
| Author | <Name> |
| Approved by | <Name> |

---

## 1. Purpose

This document describes the software architecture for the <Component Name> firmware, defining software item decomposition, interfaces, and safety mechanisms.

---

## 2. System Overview / Context Diagram

<Diagram showing the component in context with other system elements.>

---

## 3. Architecture

### 3.1 Execution Model

<Describe: bare-metal super-loop, RTOS task-based, event-driven, etc.>

### 3.2 Layered Architecture Diagram

```
┌─────────────────────────────┐
│       Application Layer      │
├─────────────────────────────┤
│       Service Layer          │
├─────────────────────────────┤
│       Driver / BSP Layer     │
├─────────────────────────────┤
│       HAL / Hardware         │
└─────────────────────────────┘
```

---

## 4. Software Item Decomposition

| SWI ID | Name | Layer | Description | Source Files |
|--------|------|-------|-------------|--------------|
| SWI-001 | <Module name> | Application | <Description> | <file.c/.h> |
| SWI-002 | <Module name> | Driver | <Description> | <file.c/.h> |

---

## 5. Interfaces

### 5.1 Internal Interfaces

| IF ID | From (SWI) | To (SWI) | Mechanism | Data | Direction |
|-------|-----------|----------|-----------|------|-----------|
| IF-001 | SWI-001 | SWI-002 | Function call | <data type> | → |

### 5.2 External Interfaces

| IF ID | From/To | Protocol | Data | Timing |
|-------|---------|----------|------|--------|
| IF-EXT-001 | <External system> | <Protocol> | <Messages> | <Timing> |

---

## 6. Module Details

### 6.1 <Module Name> (SWI-001)

**Purpose:** <What this module does>

**Responsibilities:**
- <Responsibility 1>
- <Responsibility 2>

**Interfaces provided:**
- <Function/callback signatures>

**Requirements implemented:** REQ-<COMP>-001, REQ-<COMP>-002

---

## 7. Interrupt / Priority Management

| IRQ | Source | Handler (SWI) | Priority | Latency Budget |
|-----|--------|---------------|----------|----------------|
| <IRQ name> | <Peripheral> | SWI-xxx | <Priority level> | <µs> |

---

## 8. Resource Management

### 8.1 Memory Map

| Region | Start | Size | Usage |
|--------|-------|------|-------|
| Flash | 0x0800_0000 | <size> | Application code |
| RAM | 0x2000_0000 | <size> | Variables, stack, heap |

### 8.2 Peripheral Allocation

| Peripheral | Used by (SWI) | Purpose |
|------------|---------------|---------|
| <Timer X> | SWI-xxx | <Purpose> |

---

## 9. Safety Mechanisms

| SM ID | Mechanism | Hazard Mitigated | SWI Responsible |
|-------|-----------|------------------|-----------------|
| SM-001 | <e.g., Watchdog timer> | HAZ-<COMP>-xxx | SWI-xxx |

---

## 10. Operational Sequences

### 10.1 Startup Sequence

```
1. Hardware init (clocks, GPIOs)
2. Driver init (peripherals)
3. Self-test
4. Enter operational state
```

### 10.2 Normal Operation

<Sequence diagram or description of the main operational flow.>

---

## 11. External Dependencies / SOUP

| SOUP | Version | Purpose | Requirements Placed |
|------|---------|---------|---------------------|
| <Library> | <x.y.z> | <Purpose> | <What it must do> |

---

## 12. Configuration Parameters

| Parameter | Type | Range | Default | Stored in |
|-----------|------|-------|---------|-----------|
| <Param> | <Type> | <Range> | <Default> | <NVM/Flash> |

---

## 13. Constraints and Assumptions

- <Constraint or assumption 1>
- <Constraint or assumption 2>

---

## 14. Traceability

| SRS Requirement | Implemented by (SWI) |
|-----------------|---------------------|
| REQ-<COMP>-001 | SWI-001, SWI-003 |

---

## Revision History

| Rev | Date | Author | Changes |
|-----|------|--------|---------|
| 0.1 | YYYY-MM-DD | <Name> | Initial draft |
