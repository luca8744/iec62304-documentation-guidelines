# Software Problem Resolution – Guideline

## Standard Reference
IEC 62304 §7 (referenced as §9 in some editions)

## What It Is

A process for **identifying, documenting, evaluating, and resolving** software problems (bugs, anomalies, defects) throughout the software lifecycle, including post-market.

## Required Content (Class C)

### 1. Problem Resolution Process
- How problems are reported (by whom, through what channel)
- How they are assessed (severity, impact on safety)
- How they are resolved (fix, workaround, accept)
- How resolution is verified
- How affected parties are notified

### 2. Problem Report Content
Each problem report must include:
- Unique identifier
- Date reported
- Reporter
- Description (steps to reproduce)
- Severity classification
- Impact on safety (does this affect a hazardous situation?)
- Root cause analysis (for Class C)
- Resolution (fix, workaround, defer, won't fix)
- Verification of resolution
- Affected versions
- Fixed in version

### 3. Severity Classification

| Severity | Definition |
|----------|-----------|
| Critical | Could lead to hazardous situation or system failure |
| Major | Significant degradation of functionality |
| Minor | Cosmetic or minor behavioral issue |
| Enhancement | Not a defect — feature request |

### 4. Trend Analysis (Class C)
- Track problem rates over time
- Identify recurring problem types
- Feed back into process improvement

## Integration with Risk Management

For each problem:
1. **Assess safety impact:** Could this cause harm to the patient/operator?
2. **If yes:** Trigger risk management process (ISO 14971)
3. **Evaluate:** Is existing risk control still adequate?
4. **Decide:** Immediate field action, or fix in next release?

## Practical Implementation

Use a **bug tracker** (GitHub Issues, Jira, GitLab Issues, or a spreadsheet):

```
ID: BUG-COMP-003
Title: Communication queue race condition
Severity: Major
Safety Impact: Low (worst case: one message lost)
Description: Circular buffer is not thread-safe; ISR and main loop
             access without critical section protection
Root Cause: Design oversight — missing concurrency protection
Resolution: Add critical section around queue read operation
Verified: Unit test + integration test under high communication load
Affected: v1.0.0 – v1.2.0
Fixed in: v1.3.0
```

## Tips

- Keep problem reports even for issues found during development (shows rigor)
- Don't delete or re-number problems — maintain the audit trail
- Critical/safety-related problems should have root cause analysis documented
- Link problem reports to code commits (git commit message references bug ID)

## Common Audit Findings

- No formal problem tracking (issues "fixed" without any record)
- Safety impact not assessed for each problem
- No root cause analysis for critical issues
- Problems found in testing not tracked through to resolution
- No trend analysis or process improvement loop

## Template Structure

```
1. Purpose
2. Problem Resolution Process (flowchart)
3. Roles and Responsibilities
4. Severity Classification
5. Safety Impact Assessment Procedure
6. Problem Report Template
7. Root Cause Analysis Method
8. Verification of Resolution
9. Trend Analysis and Metrics
10. Problem Register (or reference to tracking tool)
```
