# Software Release – Guideline

## Standard Reference
IEC 62304 §5.8

## What It Is

The software release process ensures that the software delivered for use in the medical device is **complete, verified, and properly identified**. It's the formal handoff from development to production/deployment.

## Required Content (Class C)

### 1. Release Checklist
Verify before release:
- [ ] All planned requirements implemented
- [ ] All verification activities completed (unit, integration, system)
- [ ] All anomalies resolved or formally accepted
- [ ] Traceability matrix complete (requirements → design → code → tests)
- [ ] Known residual anomalies documented with risk assessment
- [ ] SOUP versions documented and validated
- [ ] Software version number assigned
- [ ] Release notes prepared
- [ ] Configuration management baseline established

### 2. Release Documentation
- Software version identification (version.h → 1.2.0)
- Build environment description (compiler version, flags, tools)
- Build reproducibility evidence (same source → same binary)
- Release notes (changes since last release, known issues)

### 3. Residual Anomaly Assessment
- List of known bugs/limitations
- Risk assessment of each (why is it acceptable to release with this issue?)
- Plan for resolution (if any)

### 4. Archive
- Source code baseline (tagged in git)
- Build artifacts (binary, map file, etc.)
- All verification records
- All documentation at the state of release

## Build Reproducibility

For Class C, you should demonstrate that the same source produces the same binary:
- Document exact compiler version and flags
- Document exact SOUP versions
- Ideally: hash the binary and store it alongside the release

## Tips

- Automate the build process (Makefile/script that produces the release binary)
- Tag the git repository at each release
- Keep a CHANGELOG for human-readable release history
- Don't release with unresolved High-priority anomalies without formal risk acceptance

## Common Audit Findings

- No formal release process (developer just "gives the binary" to production)
- Build cannot be reproduced months later (tool versions not recorded)
- Known issues not documented or risk-assessed
- Release version doesn't match version in code
- Missing traceability evidence at time of release

## Template Structure

```
1. Purpose
2. Release Identification
   - Software version
   - Build date
   - Git tag / commit hash
   - Compiler and tool versions
3. Release Checklist (signed off)
4. Verification Summary
   - Unit test pass rate
   - Integration test pass rate
   - System test pass rate
5. Known Residual Anomalies
   - ID, description, severity, risk assessment, resolution plan
6. Release Notes
   - New features
   - Bug fixes
   - Known limitations
7. Approval Signatures
```
