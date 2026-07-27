# SOUP Management – Guideline

## Standard Reference
IEC 62304 §8 (Software of Unknown Provenance)

## What It Is

SOUP is any software (or software item) that is already developed and not developed for the purpose of being incorporated into the medical device. It includes libraries, OS components, drivers, and third-party code.

**Important:** SOUP is not inherently "bad" — it just requires explicit management because you didn't develop it under your own QMS.

## Required Content (Class C)

### 1. SOUP Identification

For each SOUP item:
| Field | Description |
|-------|-------------|
| Name | Library/component name |
| Manufacturer | Who developed it |
| Version | Exact version used (commit hash, tag, release number) |
| Purpose | Why it's used in the device |
| Where obtained | URL, repository, vendor |

### 2. Functional and Performance Requirements on SOUP (§5.3.3)
- What you expect the SOUP to do correctly
- Performance requirements placed on it
- Example: "CMSIS must provide correct SystemCoreClock after PLL configuration"

### 3. Hardware/Software Compatibility
- Supported MCU families
- Compiler compatibility
- Memory/resource requirements

### 4. SOUP Anomaly Assessment (§7.1.3)
- Check known bug lists, errata, release notes
- Assess if known anomalies affect your use case
- Document assessment ("anomaly XYZ does not affect our usage because...")

### 5. SOUP Verification
- How you verify SOUP works correctly in your system
- Options:
  - Integration testing covers SOUP behavior
  - Review manufacturer's test reports
  - Targeted testing of SOUP functions you use
  - Published compliance certifications

## SOUP Inventory Example

| SOUP | Version | Manufacturer | Requirements Placed | Anomaly Assessment |
|------|---------|-------------|--------------------|--------------------|
| MCU Core (e.g., CMSIS) | x.x | MCU vendor / ARM | Correct interrupt handling, cycle counter | Review vendor errata |
| MCU HAL / SDK | x.y.z | MCU vendor | Correct peripheral register definitions | Check errata sheet |
| Internal utility library | commit | Internal team | Thread-safe data structures, accurate timekeeping | Verify in integration testing |
| Protocol library | commit | Internal team | Correct frame handling, state machine | Verify in integration testing |

**Note:** If internal libraries are developed under the same QMS, they may not qualify as SOUP — they could be treated as internally developed software items. Document the classification decision explicitly.

## When SOUP Changes

If you update a SOUP version:
1. Document the version change
2. Review release notes for the new version (breaking changes? bug fixes?)
3. Assess impact on your requirements
4. Re-run integration and system tests
5. Update traceability (SOUP version → test results)

## Tips

- Pin exact versions. Never use "latest" in a medical device.
- Use git submodules or vendored copies for full traceability
- If a SOUP item has a safety certification (e.g., SIL), document it
- Minimal SOUP usage = less risk and less documentation burden

## Common Audit Findings

- SOUP used but not listed in the SOUP register
- No version tracking (can't reproduce which version was in which release)
- Known anomalies not assessed
- No functional requirements placed on SOUP (just "we use it")
- SOUP updated without impact analysis or regression testing

## Template Structure

```
1. Purpose
2. SOUP Identification Table
3. Per-SOUP Assessment:
   - Name and version
   - Manufacturer
   - Purpose in the device
   - Functional requirements placed on it
   - Performance requirements
   - Known anomalies assessment
   - Verification strategy
4. SOUP Change Procedure
5. Monitoring Plan (how to track new anomalies/updates)
```
