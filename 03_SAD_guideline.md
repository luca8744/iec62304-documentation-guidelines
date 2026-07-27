# Software Architecture Design (SAD) – Guideline

## Standard Reference
IEC 62304 §5.3

## What It Is

The SAD describes the **structure** of the software: how it is decomposed into software items, how they interact, and how the architecture addresses safety and performance needs.

## Required Content (Class C)

### 1. Software Items Identification (§5.3.1)
- Decompose the software into identifiable items (modules, components)
- Each item needs: ID, name, description, source file reference
- Decomposition must be to a level where units can be independently verified

### 2. Software Item Interfaces (§5.3.2)
- All interfaces between software items
- External interfaces (buses, protocols)
- Data exchanged, direction, mechanism (callback, function call, message, shared memory)

### 3. SOUP Identification (§5.3.3)
- All third-party software used
- For each SOUP: name, version, manufacturer, purpose, functional requirements placed on it

### 4. Functional Properties (§5.3.4)
- How requirements are allocated to software items
- Which items implement which requirements

### 5. Behavior Under Fault Conditions (§5.3.4)
- What happens when a module fails
- Safety mechanisms (redundancy, CRC, watchdog, safe states)
- Error propagation and containment

### 6. Segregation (§5.3.4)
- How safety-critical items are separated from non-critical ones
- If items share resources, how interference is prevented

### 7. Hardware-Software Interaction
- Peripheral usage, memory map, interrupt structure
- Shared resources and access arbitration

## What We Already Have

The SAD documents in this repository cover all the above for each device. Use them as reference when creating SADs for new devices.

## Tips

- Use diagrams (layered architecture, block diagrams, sequence diagrams)
- Keep architectural decisions explicit ("we chose X because Y")
- The SAD should be readable by someone who hasn't seen the code
- Focus on "why" and "what", not "how" (that's the SDD's job)

## Common Audit Findings

- Missing interfaces (especially interrupt-based ones)
- SOUP not identified or version not documented
- No discussion of fault behavior ("happy path only" architecture)
- Architecture document doesn't match actual code structure

## Template Structure

```
1. Purpose
2. System Overview / Context Diagram
3. Architecture (Execution Model, Layered Diagram)
4. Software Item Decomposition (Table)
5. Interfaces (Internal + External)
6. Module Details (one subsection per major SWI)
7. Interrupt / Priority Management
8. Resource Management (Memory, Peripherals)
9. Safety Mechanisms
10. Operational Sequences (key scenarios)
11. External Dependencies / SOUP
12. Configuration Parameters
13. Constraints and Assumptions
14. Traceability
```
