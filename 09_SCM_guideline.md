# Software Configuration Management (SCM) – Guideline

## Standard Reference
IEC 62304 §6

## What It Is

SCM ensures that software items, documents, and tools are **identified, controlled, and traceable** throughout their lifecycle. It answers "what version do we have?" at any point in time.

## Required Content (Class C)

### 1. Configuration Identification
- What is under configuration control:
  - Source code
  - Documents (all 62304 deliverables)
  - SOUP items and versions
  - Tools (compiler, IDE, test tools)
  - Build scripts and configuration files
  - Test cases and results

### 2. Change Control
- How changes are proposed, reviewed, approved, and implemented
- Who authorizes changes
- Impact analysis before change (which requirements, tests affected?)
- Regression testing after change

### 3. Configuration Status Accounting
- Current version of each item
- History of changes (git log is adequate)
- Baseline identification (releases, milestones)

### 4. Configuration Audits
- Verify that the actual configuration matches what's documented
- Part of release process

## Practical Implementation with Git

For a small team using git:

| SCM Requirement | Git Implementation |
|-----------------|-------------------|
| Version identification | Git commit hash + semantic versioning in `version.h` or equivalent |
| Change history | Git log |
| Baselines | Git tags (e.g., `v1.2.0`) |
| Change control | Pull requests with review requirement |
| Branching | `main` = release-ready, feature branches for development |
| Build reproducibility | Tag + documented toolchain = reproducible build |
| Document versioning | Same repository (or linked repo) with git tracking |

### Branching Strategy (Suggested)

```
main          ←── always releasable, tagged at each release
  └── develop ←── integration branch
       ├── feature/xxx  ←── individual features
       └── bugfix/xxx   ←── bug fixes
```

## SOUP Version Control

| SOUP | Version | How Tracked |
|------|---------|-------------|
| MCU vendor SDK | x.y.z | Git submodule or vendored copy |
| RTOS (if any) | x.y.z | Git submodule or vendored copy |
| Internal shared library | commit hash | Git submodule |
| Third-party library | tag or commit hash | Git submodule |

## Tips

- Use `.gitmodules` for external dependencies
- Lock SOUP versions — don't use "latest" in production
- Document the toolchain in a file (e.g., `TOOLCHAIN.md` or in SDP)
- Automate version number injection into the binary

## Common Audit Findings

- No traceability between document versions and code versions
- SOUP updated without impact analysis
- No formal change control (anyone can push to main)
- Build tools not version-controlled or documented
- Documents stored separately from code with no cross-referencing

## Template Structure

```
1. Purpose and Scope
2. Configuration Items (list of controlled items)
3. Identification Scheme
   - Naming conventions
   - Version numbering scheme
4. Version Control System
   - Tool (git)
   - Repository structure
   - Branching strategy
5. Change Control Process
   - Change request → review → approval → implementation → verification
6. Baseline Management
   - When baselines are created
   - What constitutes a baseline
7. SOUP Management
   - Version tracking
   - Update procedure
8. Tools Under Configuration Control
9. Audits
```
