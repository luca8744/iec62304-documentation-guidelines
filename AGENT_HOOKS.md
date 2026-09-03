# Agent Hooks – Project Rules

## Purpose

This document defines automation rules (hooks) enforced by any agent working on this documentation project. These complement AGENT_CONSTITUTION.md.

---

## Hook 1: Protect Guidelines & README

**Rule:** Do NOT modify any file inside `guidelines/` or `62304/README.md` unless the user **explicitly** requests it.

**Protected paths:**
- `guidelines/*` (all files)
- `62304/README.md`

**Behavior:**
- Editing a protected file requires explicit user request in the current message.
- Implicit reasons are NOT sufficient.
- Creating new files in `guidelines/` also blocked unless requested.

**Rationale:** Guidelines are stable reference docs. Changes require deliberate human decision.

### Kiro Implementation

```json
{
  "name": "Protect Guidelines & README",
  "version": "1.0.0",
  "when": {
    "type": "preToolUse",
    "toolTypes": ["write"]
  },
  "then": {
    "type": "askAgent",
    "prompt": "Check if this write targets 'guidelines/' or '62304/README.md'. If yes, DENY unless user explicitly asked."
  }
}
```

### For Other Agents

> **PROTECTED:** Do not modify `guidelines/*` or `62304/README.md` unless explicitly requested.

---

## Hook 2: 62304 Compliance Check (Manual)

**Rule:** When manually triggered (after completing a doc update), verify all modified `62304/**/*.md` files against AGENT_CONSTITUTION.

**Trigger:** Manual (userTriggered) — via Agent Hooks panel button.

**When to use:** AFTER finishing a documentation session, NOT during edits.

**Checks performed:**
1. **Readability** — Not telegraphic. SRS 300-600 lines, SAD 450-750, SDD 600-900.
2. **Rationale** — Every REQ has rationale (why, not just what).
3. **ID Conventions** — REQ-COMP-NNN, REQ-COMP-SNNN, SWI-NNN, IF-NNN, SM-NNN, HAZ-COMP-NNN, OI-NNN.
4. **Traceability** — L1 (SRS→SYS), L2 (safety REQ→HAZ), L3 (REQ→SWI). Tables present.
5. **Safety** — Every SM-xxx names the hazard mitigated.
6. **SDD specifics** — Concurrency analysis, error handling, Open Items, Class C checklist.
7. **Header** — Document type, Product, FW version, Standard, Safety class, Doc ID, Revision.
8. **Style** — "shall" mandatory, UPPERCASE pseudocode, English.
9. **Source files** — Every SWI has source file reference in SAD/SDD.

**Behavior:** Report violations or confirm compliance per document.

### Kiro Implementation

```json
{
  "name": "62304 Compliance Check (Manual)",
  "version": "1.0.0",
  "when": {
    "type": "userTriggered"
  },
  "then": {
    "type": "askAgent",
    "prompt": "User triggered compliance check. Read guidelines/AGENT_CONSTITUTION.md, then verify all recently modified 62304/**/*.md files. Check: readability, rationale, IDs, traceability, safety, SDD specifics, header, style, source files. Report violations or confirm."
  }
}
```

### For Other Agents

> **POST-SESSION CHECK:** After completing documentation updates, verify all modified `62304/**/*.md` against AGENT_CONSTITUTION. Check all 9 criteria above. Report violations.

---

## Hook 3: Sync Support Documents (Manual)

**Rule:** When manually triggered, re-align all supporting/cross-cutting documents to reflect the current state of the 62304 documentation package.

**Trigger:** Manual (userTriggered) — via Agent Hooks panel button.

**When to use:** After any session that creates, expands, or modifies SRS/SAD/SDD documents. Typically every 10-15 minutes of active documentation work.

**Documents updated:**

| Document | Action |
|----------|--------|
| `62304/system/SYS-HLM-001_System_Requirements.md` | Ensure allocation matrix, downward traceability, and requirement status match actual SRS content |
| `62304/COMPONENT_REGISTRY.md` | Sync component list, versions, shared library usage |
| `62304/DEPENDENCY_MAP.md` | Update Documentation↔Source table, dependency matrix |
| `62304/TRACEABILITY_MATRIX.md` | Update all chains (SYS→SRS→SWI→SDD→Source), safety, SOUP, coverage |
| `62304/IEC62304_COMPLIANCE.md` | Create or update: document inventory, clause mapping, coverage status |
| `62304/TRACEABILITY_CROSS_CHECK_REPORT.md` | Bidirectional cross-check: SRS Trace fields vs SYS-HLM-001 §6/§7. Update mismatch report. |

**Checks performed:**
1. All documented components appear in COMPONENT_REGISTRY
2. DEPENDENCY_MAP §6 shows SRS✓/SAD✓/SDD✓ for existing documents
3. SYS allocation matrix includes all devices with documented SRS
4. TRACEABILITY_MATRIX has safety chains for all components with safety requirements
5. Coverage rules C1-C9 status reflects reality (design chains vs. pending tests)
6. Revision numbers incremented on any modified support document
7. Cross-check: every REQ Trace field in SRS matches corresponding §7 row in SYS-HLM-001
8. Cross-check: every REQ listed in §7 exists in SRS with matching Trace field
9. Cross-check: §6 allocation ✓ implies §7 row exists with ≥1 REQ
10. Cross-check: Protective CPU reqs (P0xx) tracing to SYS-HLM-S0xx appear in §7 rows
11. Cross-check: SYS-HLM IDs in SRS Trace fields match actual system document IDs exactly

**Behavior:** Read all SRS/SAD/SDD in the workspace, then update support documents to match. Never invent — derive from existing content only.

### Kiro Implementation

```json
{
  "name": "Sync Support Documents",
  "version": "1.0.0",
  "when": {
    "type": "userTriggered"
  },
  "then": {
    "type": "askAgent",
    "prompt": "Aggiorna i documenti di supporto (SYS-HLM-001, COMPONENT_REGISTRY, DEPENDENCY_MAP, TRACEABILITY_MATRIX, IEC62304_COMPLIANCE, TRACEABILITY_CROSS_CHECK_REPORT) affinché riflettano lo stato attuale di tutti gli SRS/SAD/SDD nel workspace 62304/. Per il Cross-Check Report: confronta i Trace field di ogni SRS con §6/§7 di SYS-HLM-001, verifica coerenza bidirezionale, aggiorna mismatch. Leggi i documenti esistenti, verifica coerenza, aggiorna. Segui la agent_constitution."
  }
}
```

### For Other Agents

> **SUPPORT DOC SYNC:** After modifying the 62304 documentation package, update SYS-HLM-001 (allocation + traceability), COMPONENT_REGISTRY, DEPENDENCY_MAP, TRACEABILITY_MATRIX, IEC62304_COMPLIANCE, and TRACEABILITY_CROSS_CHECK_REPORT to reflect current state. For the Cross-Check Report: verify bidirectional consistency between SRS Trace fields and SYS-HLM-001 §6/§7, update mismatch findings. Derive all content from existing documents — never invent.

---

## Hook 4: Bump Document Revisions (Manual)

**Rule:** When manually triggered, check all `62304/**/*.md` files for content changes and increment their revision number.

**Trigger:** Manual (userTriggered) — via Agent Hooks panel button "Bump Document Revisions".

**When to use:** After completing a substantive modification to one or more documents. NOT after every save — only when you consider the editing session complete.

**Mechanism:**
1. A SHA-256 hash of each document's content (excluding the `| Revision |` line) is stored in `.kiro/revision_hashes.json`
2. On trigger, the script compares current hashes against the stored snapshot
3. If content has changed → revision is incremented (+0.1 minor, or +1.0 with `--major`)
4. The snapshot is updated with the new hash
5. Opening a file without modifying it does NOT trigger a bump (hash unchanged)

**Script:** `bump_revision.py` in workspace root.

**Usage:**
- `python bump_revision.py` — Minor bump (+0.1) for all changed files
- `python bump_revision.py --major` — Major bump (+1.0) for all changed files
- `python bump_revision.py --status` — Show which files changed without bumping
- `python bump_revision.py --init` — Reset all docs to rev 0.1 (first-time setup)

**Circular avoidance:** The hash is computed on file content EXCLUDING the `| Revision | x.x |` line, so bumping the revision itself does not trigger a new bump on the next run.

### Kiro Implementation

```json
{
  "name": "Bump Document Revisions",
  "version": "1.0.0",
  "when": {
    "type": "userTriggered"
  },
  "then": {
    "type": "runCommand",
    "command": "python bump_revision.py"
  }
}
```

### For Other Agents

> **REVISION MANAGEMENT:** After completing documentation edits, run `python bump_revision.py` to increment revision numbers on all modified documents. Use `--major` for structural changes. Use `--status` to check what changed. The snapshot file `.kiro/revision_hashes.json` tracks document state between bumps.

---

## Hook 5: Export to DOCX (Manual)

**Rule:** When manually triggered, convert all IEC 62304 Markdown documents from `62304/` into Word (.docx) format in `62304_doc/`, preserving the same folder structure. The output filename includes the revision suffix (`_rX.Y`) read from `.kiro/revision_hashes.json`.

**Trigger:** Manual (userTriggered) — via Agent Hooks panel button "Export to DOCX".

**When to use:** After completing documentation updates and bumping revisions, when you need distributable .docx copies for regulatory submission or external review.

**Requirements:**
- `pip install python-docx markdown`

**Script:** `export_to_docx.py` in workspace root.

**Usage:**
- `python export_to_docx.py` — Export all .md files from `62304/` to `62304_doc/`
- `python export_to_docx.py pump` — Export only files matching "pump" in their path
- `python export_to_docx.py --clean` — Remove old exports before converting

**Behavior:**
1. Scans `62304/` recursively for all `.md` files
2. Reads the revision for each file from `.kiro/revision_hashes.json`
3. Converts each to `.docx` using `python-docx` (parses Markdown headings, tables, lists, code blocks, inline formatting)
4. Writes output to `62304_doc/` with the same relative folder structure, appending `_rX.Y` to the filename
5. Reports success/failure count

**Output structure:**
```
62304_doc/
├── pump/
│   ├── SRS-PUMP-001_Software_Requirements_r0.1.docx
│   ├── SAD-PUMP-001_Software_Architecture_Design_r0.1.docx
│   └── SDD-PUMP-001_Software_Detailed_Design_r0.1.docx
├── clamp/
│   └── ...
├── shared/
│   └── ...
└── ...
```

### Kiro Implementation

```json
{
  "name": "Export to DOCX",
  "version": "1.0.0",
  "when": {
    "type": "userTriggered"
  },
  "then": {
    "type": "runCommand",
    "command": "python export_to_docx.py"
  }
}
```

### For Other Agents

> **DOCX EXPORT:** To generate Word documents for regulatory submission, run `python export_to_docx.py`. Requires `python-docx` and `markdown` packages. Output goes to `62304_doc/` mirroring the `62304/` folder structure with revision suffix `_rX.Y` in filenames. Use a filter argument (e.g., `pump`) to export a single module.

---

## Hook 6: Update SOUP Register (Manual)

**Rule:** When manually triggered, scan all sourcecode projects for current SOUP versions and search for known CVEs, then update `62304/SOUP_REGISTER.md`.

**Trigger:** Manual (userTriggered) — via Agent Hooks panel button "Update SOUP Register".

**When to use:** Periodically (at least quarterly), or after any SOUP version change (submodule update, HAL upgrade, library bump).

**Steps performed:**

### Step 1 — Version Discovery

Scan all projects in `sourcecode/` to identify current SOUP versions:

| SOUP Item | Where to find version |
|-----------|----------------------|
| hlm_can_network | `Modules/hlm_can_network/CMakeLists.txt` → `project(... VERSION x.y.z)` |
| hlm_cplink | `Modules/hlm_cplink/CMakeLists.txt` → `project(... VERSION x.y.z)` |
| hlm_backend_common | `Modules/hlm_common/CMakeLists.txt` → `project(... VERSION x.y.z)` |
| elib | `Modules/elib/CMakeLists.txt` → `project(elib VERSION x.y.z)` |
| SOLO Library | `Modules/SOLO/CMakeLists.txt` → `project(solo VERSION x.y.z)` |
| CMSIS-Core | `Common/CMSIS/Core/cmsis_version.h` → `__CM_CMSIS_VERSION_MAIN` / `_SUB` |
| STM32G4xx HAL | `Common/Drivers/STM32G4/Cube/stm32g4xx_hal.c` → `__STM32G4xx_HAL_VERSION_*` defines |

### Step 2 — CVE Search

Search for known vulnerabilities affecting each commercial/vendor SOUP:

1. Web search: `CVE CMSIS ARM cortex-m vulnerability`
2. Web search: `CVE STM32 HAL stmicroelectronics security advisory`
3. Web search: `SOLO motor controller CVE` (if applicable)
4. Check ST security advisories: `st.com/resource/en/security_advisory/`

### Step 3 — CVE Assessment

For each CVE found, assess applicability considering HLM constraints:
- STM32G491CE is **Cortex-M4 (ARMv7-M)** — no TrustZone, no CMSE
- **No USB, no CRYP, no Ethernet, no wireless** peripherals used
- Compiled with **arm-none-eabi-gcc** (not LLVM/Clang)
- **Bare-metal** — no RTOS, no FreeRTOS, no Linux
- Only peripherals: FDCAN, SPI, I2C, USART, ADC, TIM, GPIO, EXTI, CRC

### Step 4 — Update SOUP_REGISTER.md

Update `62304/SOUP_REGISTER.md`:
- Update version fields if any SOUP version changed
- Update §4 SOUP Version Summary table
- Add new CVEs to anomaly assessment tables with **NVD link** format: `[CVE-YYYY-NNNNN](https://nvd.nist.gov/vuln/detail/CVE-YYYY-NNNNN)`
- For ST advisories use direct PDF link from st.com
- Document assessment rationale (affects / does not affect + why)
- **Keep existing CVE entries** — append new ones, never remove old assessments
- Add assessment date at the bottom of the file

**If a CVE DOES affect HLM:** Mark clearly with `**Yes**` in the table, add severity (CVSS), affected components, and a **Mitigation Plan** row describing the remediation action and timeline.

### Kiro Implementation

```json
{
  "name": "Update SOUP Register",
  "version": "1.0.0",
  "when": {
    "type": "userTriggered"
  },
  "then": {
    "type": "askAgent",
    "prompt": "Scan sourcecode/ for current SOUP versions (gitmodules, CMakeLists, HAL headers, cmsis_version.h). Search web for CVEs affecting CMSIS, STM32 HAL, SOLO. Assess each CVE against HLM constraints (Cortex-M4 ARMv7-M, no TrustZone, no USB/CRYP, GCC toolchain, bare-metal). Update 62304/SOUP_REGISTER.md with versions, CVE tables with NVD links, and assessment date."
  }
}
```

### For Other Agents

> **SOUP REGISTER UPDATE:** Periodically scan `sourcecode/` for SOUP versions and search NVD/ST advisories for CVEs. Update `62304/SOUP_REGISTER.md` with current versions and CVE anomaly assessment. Each CVE entry must include: NVD link, description, "Affects HLM?" column, rationale. HLM constraints: Cortex-M4 ARMv7-M, no TrustZone, no USB/CRYP, GCC, bare-metal.


---

## Hook 7: Regenerate System Dependency Graph (Manual)

**Rule:** When manually triggered, regenerate `hlm_system_graph.html` by reading the current state of all documentation (COMPONENT_REGISTRY, DEPENDENCY_MAP, all SDDs) and producing an updated interactive Cytoscape.js graph.

**Trigger:** Manual (userTriggered) — via Agent Hooks panel button "Regenerate System Graph".

**When to use:** After adding/removing a device module, changing library versions, modifying internal project structure, or updating dependency relationships.

**Output:** `hlm_system_graph.html` at workspace root — self-contained, opens in browser.

**Graph specification:**

### Data extraction
1. Read `62304/COMPONENT_REGISTRY.md` → device list, codes, MCU, FW versions, source repos
2. Read `62304/DEPENDENCY_MAP.md` → library dependencies, dependency matrix
3. Read all `62304/*/SDD-*` files → internal folder structure from source file references

### Graph structure
- **Shared libraries** as nodes: elib, hlm_common, hlm_can_network, hlm_cplink, bootloader
- **Device firmware** as compound (parent) nodes containing internal module children
- **Internal modules** as child nodes (folders: Common, Control/*, Protective, Drivers, Modules/*, Tools)
- **Edges** from devices to libraries based on dependency matrix

### Color rules
- **Same folder name = same color everywhere** (deterministic hash-to-hue)
- Device nodes: pastel backgrounds by type (dual=pink, single=orange, linux=teal)
- Libraries: green background
- Bootloader: yellow background

### Features required
- Layout: Force (cose-bilkent), Tree (dagre), Circle
- Detail levels: Simple (devices only) / Detail (with internal modules)
- Focus mode: double-click device → zoom to its internals + connected libs; ← Back to return
- Light/dark theme toggle
- Export: ↓ PNG (with legend baked in) and ↓ PDF (print dialog with legend)
- Legend: bottom-right, auto-generated from node types + unique module names
- Info panel: click node → shows details + connected nodes list

### Technical stack
- Cytoscape.js 3.28+
- cytoscape-cose-bilkent 4.1+
- cytoscape-dagre 2.5+
- All from unpkg CDN, no build step

### Kiro Implementation

```json
{
  "name": "Regenerate System Graph",
  "version": "1.0.0",
  "when": {
    "type": "userTriggered"
  },
  "then": {
    "type": "askAgent",
    "prompt": "Regenerate hlm_system_graph.html. Read 62304/COMPONENT_REGISTRY.md, 62304/DEPENDENCY_MAP.md, and all SDD files to extract: device list, library deps, internal folder structures. Generate a self-contained HTML with Cytoscape.js graph following guidelines/14_System_Graph_guideline.md specs. Same-name folders must have same color (hash-based). Include: force/tree/circle layouts, simple/detail levels, focus mode (dblclick), light/dark theme, PNG+PDF export with legend, info panel on click."
  }
}
```

### For Other Agents

> **SYSTEM GRAPH:** To regenerate the interactive dependency graph, read COMPONENT_REGISTRY, DEPENDENCY_MAP, and all SDDs. Produce `hlm_system_graph.html` using Cytoscape.js with deterministic colors (same name = same color), compound nodes for devices with internal module children, library dependency edges, focus mode, theme toggle, and PNG/PDF export with embedded legend. Follow `guidelines/14_System_Graph_guideline.md`.

---

## Hook 8: Generate Verifica Prompts (Manual)

**Rule:** When manually triggered, generate (or regenerate) a prompts file (`verifica/00_PROMPTS.md`) containing one self-contained prompt per software component in the project. Each prompt, when pasted into a new Kiro session, produces the corresponding pre-audit verification file.

**Trigger:** Manual (userTriggered) — via Agent Hooks panel button "Generate Verifica Prompts".

**When to use:** When you need to (re)generate the full set of pre-audit verification files for all components. Copy each prompt into a separate Kiro session to run them in parallel.

**Component discovery:**
The hook scans `62304/COMPONENT_REGISTRY.md` (or equivalent project manifest) to determine the list of components and their source documents (SRS, SAD, SDD). Components without a SAD get adapted prompts (SRS + SDD only).

**Output file:** `verifica/00_PROMPTS.md`

**Verification file format (per prompt):**
- Header with component info table (FW, MCU/Platform, Node, Safety Class, SAD ref, SDD ref)
- For EVERY requirement in the SRS: verbatim text, Trace UP (→system-level req), Trace DOWN (→SWI), SAD/SDD section reference, verdict ✅ or ⚠️ with explanation
- Summary finding table: # | Severity | Req | Problem | Action
- Final score: X/Y ✅ | N findings (by severity)

**Usage workflow:**
1. Trigger this hook (or open `verifica/00_PROMPTS.md` directly)
2. Open N separate Kiro sessions (one per component)
3. Paste one prompt per session
4. Each session generates one `verifica/XX_SHORTID_verifica.md` file
5. All sessions run independently — maximum parallelism

**Prompt template (each prompt follows this structure):**
```
Genera il file verifica/XX_SHORTID_verifica.md per il componente COMPONENT_NAME.
Documenti sorgente:
- SRS: <path to SRS>
- SAD: <path to SAD> (if exists)
- SDD: <path to SDD>

Formato (usa verifica/01_ENCHUB_verifica.md come riferimento):
- Header con tabella info componente
- Per OGNI requisito del SRS: testo verbatim, Trace UP, Trace DOWN, rif. SAD/SDD, verdetto
- Tabella riepilogo finding: # | Sev | Req | Problema | Azione
- Score: X/Y ✅ | N finding (severità)

Regole: basati SOLO sui documenti, non inventare. Segna ⚠️ se SDD non copre un req,
timing worst=budget, SOUP imprecise, open items, contraddizioni.
Copri TUTTI i requisiti. Scrivi il file completo con fs_write.
```

### Kiro Implementation

```json
{
  "name": "Generate Verifica Prompts",
  "version": "1.0.0",
  "when": {
    "type": "userTriggered"
  },
  "then": {
    "type": "askAgent",
    "prompt": "Scan 62304/COMPONENT_REGISTRY.md to get the full list of components (name, short ID, folder, available docs). Generate verifica/00_PROMPTS.md with one self-contained prompt per component. Each prompt instructs the agent to read the component's SRS+SAD+SDD, verify every requirement against architecture and design, and write the verification file. Use the first existing verification file in verifica/ as format reference. Components without SAD get adapted prompts (SRS+SDD only). Number prompts sequentially matching the verifica file numbering."
  }
}
```

### For Other Agents

> **VERIFICA PROMPTS:** To regenerate pre-audit verification files, use `verifica/00_PROMPTS.md`. Each prompt is independent — paste into a separate session for parallel execution. The hook dynamically discovers components from `62304/COMPONENT_REGISTRY.md`. Format reference: the first existing verification file in `verifica/`.

---

## Hook 9: Traceability Consistency Check (Automatic)

**Rule:** Whenever a system/software requirements document or a test-traceability document is saved, automatically run the traceability consistency checkers to detect broken bidirectional traceability early.

**Trigger:** Automatic (fileEdited) — on save of any requirements or traceability Markdown document.

**File patterns:**
- `**/*Requirements*.md` (system + module requirements specifications)
- `**/*Traceability*.md` (traceability tables / cross-check reports)
- `**/*_SYS_REQ*.md` (system-test → SYS/REQ traceability)

**When to use:** Continuously, as a lightweight safety net during editing. The checks are read-only and do not modify any document.

**Checks performed (per IEC 62304 bidirectional traceability expectations):**
1. **SYS → REQ present in both traceability and summary** — every system requirement decomposes into at least one downstream software requirement.
2. **REQ → SYS present** — every software requirement traces up to at least one system requirement in the module summary.
3. **REQ ↔ SYS alignment** — the SYS set for each REQ is identical across the inline trace column, the module upward-traceability summary, and the system-level downward-traceability section.
4. **Test → SYS coverage** — every verification test row references at least one system requirement (no orphan tests).
5. **SYS → Test coverage** — every system requirement whose verification method is "System Test" is exercised by at least one test; requirements verified by other methods are reported separately, not as failures.

**Behavior:** Runs two read-only checker scripts in sequence and prints their reports. A non-zero real-discrepancy count signals that traceability must be repaired before the document set is considered consistent.

### Kiro Implementation

```json
{
  "name": "IEC 62304 Traceability Check",
  "version": "1.0.0",
  "when": {
    "type": "fileEdited",
    "patterns": ["**/*Requirements*.md", "**/*Traceability*.md", "**/*_SYS_REQ*.md"]
  },
  "then": {
    "type": "runCommand",
    "command": "python 62304/check_traceability.py ; python verification_plan/check_test_coverage.py"
  }
}
```

> **Note:** The two checker scripts are project-agnostic with respect to content — they parse whatever system requirements, module SRS, and test-traceability tables exist in the repository and report consistency findings. Adapt the script paths and the file patterns to the repository layout if it differs.

### For Other Agents

> **TRACEABILITY SAFETY NET:** On save of any requirements or traceability document, run the REQ↔SYS consistency checker and the test-coverage checker. Treat any *real* discrepancy (excluding known shared-notation false positives) as a defect to fix before closing the editing session. The checks are read-only.
