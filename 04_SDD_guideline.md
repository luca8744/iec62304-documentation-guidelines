# Software Detailed Design (SDD) – Guideline

## Standard Reference
IEC 62304 §5.4

## What It Is

The SDD provides enough detail for each software unit to be **implemented and verified** without ambiguity. It bridges the gap between architecture and code.

## Required Content (Class C)

### 1. Detailed Design for Each Unit (§5.4.1)
- Algorithms (pseudocode or flowcharts)
- Data structures (types, ranges, invariants)
- State machines (if any)
- Configuration and constants

### 2. Interfaces at Unit Level (§5.4.2)
- Public methods with full signatures
- Parameters, return values, error codes
- Pre-conditions and post-conditions

### 3. Relationship to Architecture (§5.4.3)
- Traceability back to SAD (which SWI, which interface)
- How the detailed design realizes the architectural intent

### 4. Data Integrity (Class C specific)
- How data is protected (CRC, checksums, redundancy)
- Error detection and handling at unit level
- Memory protection mechanisms

### 5. Concurrency and Timing
- Shared resources and protection mechanisms
- Worst-case timing analysis
- ISR vs main-loop interactions

## Level of Detail

The standard says: "sufficient to allow implementation." In practice for Class C:
- Every function with safety relevance needs pseudocode
- Every error path must be documented
- Data ranges and boundary conditions must be specified
- You should be able to write unit tests from this document alone

## What We Already Have

The SDD documents in this repository cover this for each device. They include:
- Algorithm pseudocode for all key operations
- Error handling table
- Timing constraints
- Concurrency analysis
- Gap analysis for unhandled conditions

## Tips

- Don't duplicate the source code — describe *behavior* and *intent*
- Focus on the non-obvious: error paths, edge cases, timing
- Include boundary values: "valid range 0x01–0x05", "timeout = 5ms"
- Document assumptions explicitly

## Common Audit Findings

- Design says one thing, code does another (documentation drift)
- Error handling is vaguely described ("errors are handled appropriately")
- No timing or concurrency analysis for Class C
- Missing boundary value documentation

## Template Structure

```
1. Purpose
2. Per-module sections:
   - Structure (class/struct definition)
   - Algorithms (pseudocode)
   - Interfaces (public API)
   - Error handling
   - Timing constraints
3. Data Types
4. Error Handling Summary (all modules)
5. Timing Constraints Summary
6. Concurrency Analysis
7. Defensive Programming Measures
8. Traceability to Architecture
9. Compliance Checklist
10. Open Items / Recommendations
```
