# Software Configuration Management – SCM-<PRJ>-001

| Field | Value |
|-------|-------|
| Document ID | SCM-<PRJ>-001 |
| Product | <Product Name> |
| Revision | 0.1 |
| Date | YYYY-MM-DD |
| Author | <Name> |
| Approved by | <Name> |

---

## 1. Purpose

Configuration management process for <Product Name>.

---

## 2. Configuration Items

| Category | Items |
|----------|-------|
| Source code | All production code |
| Documents | All 62304 deliverables |
| SOUP | Third-party libraries |
| Tools | Compiler, IDE, test tools |
| Build scripts | Makefile, CI config |
| Test cases | Test specifications |

---

## 3. Version Control

| Item | Value |
|------|-------|
| Tool | Git |
| Repository | <URL> |
| Branching | main / develop / feature |

---

## 4. Change Control Process

1. Change Request
2. Impact Analysis
3. Review & Approval
4. Implementation (feature branch)
5. Verification (test + review)
6. Merge (pull request)
7. Baseline Update (if release)

---

## 5. Baseline Management

| Type | When | Identifier |
|------|------|------------|
| Release | Formal release | Git tag vX.Y.Z |
| Document | Approval | Revision number |

---

## 6. SOUP Management

| SOUP | Version | Tracking | Update Procedure |
|------|---------|----------|------------------|
| <Lib> | <x.y.z> | Git submodule | Impact analysis → test |

---

## 7. Tools Under Control

| Tool | Version | Purpose |
|------|---------|---------|
| <Compiler> | <ver> | Build |
| <IDE> | <ver> | Development |

---

## Revision History

| Rev | Date | Author | Changes |
|-----|------|--------|---------|
| 0.1 | YYYY-MM-DD | <Name> | Initial draft |
