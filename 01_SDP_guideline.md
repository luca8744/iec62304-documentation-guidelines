# Software Development Plan (SDP) – Guideline

## Standard Reference
IEC 62304 §5.1

## What It Is

The SDP is the **master plan** that governs your entire software development lifecycle. It defines *how* you develop, verify, and maintain the software. Auditors will read this first to understand your process.

## Required Content (Class C)

### 1. Software Development Process
- Development model (V-model, iterative, agile-hybrid, etc.)
- Phases and milestones
- Entry/exit criteria for each phase

### 2. Software Safety Classification
- Declare Class C and reference the risk analysis that justifies it
- If different subsystems have different classes, document the segregation

### 3. Tools and Infrastructure
- Compiler, version, optimization flags
- IDE, debugger
- Static analysis tools (if any)
- Build system / CI pipeline

### 4. Configuration Management Reference
- Point to SCM plan (or include it)
- Version control system used (git, branching strategy)
- How baselines are established

### 5. Deliverables
- List all documents you will produce (the list in this guidelines folder)
- Link to templates or naming conventions

### 6. Standards, Methods, and Coding Guidelines
- Coding standard (MISRA C++, custom, etc.)
- Code review process
- Design patterns or architectural constraints

### 7. Verification Activities
- Unit testing strategy (coverage targets, tools)
- Integration testing strategy
- System testing strategy
- Review/inspection process

### 8. Risk Management Activities
- How SW risk analysis integrates with ISO 14971
- Who is responsible for SW hazard analysis
- When risk assessment is updated

### 9. Documentation Management
- How documents are approved and version-controlled
- Review and approval workflow

### 10. Roles and Responsibilities
- SW architect, developers, testers, QA
- Independence requirements for verification

## Tips

- Keep it concise. The SDP should be 10-20 pages, not a book.
- Reference other documents rather than repeating their content.
- Make sure timing/schedule is realistic and matches your actual process.
- For small teams, one person can hold multiple roles — just declare it.

## Common Audit Findings

- SDP says "unit tests will be performed" but no evidence of unit tests exists
- Coding standard is referenced but not enforced (no tooling, no review records)
- SDP describes a V-model but actual development was iterative — keep it honest
- Missing or vague entry/exit criteria

## Template Structure

```
1. Purpose and Scope
2. References (standards, related docs)
3. Definitions and Abbreviations
4. Software Safety Classification
5. Development Model and Lifecycle
6. Deliverables
7. Tools and Environment
8. Coding Standards
9. Verification Strategy
10. Risk Management Integration
11. Configuration Management
12. Roles and Responsibilities
13. Schedule and Milestones
```
