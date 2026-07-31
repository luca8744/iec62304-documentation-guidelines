# 14 – System Dependency Graph Guideline

## Purpose

This guideline defines how to create, maintain, and extend the **HLM System Dependency Graph** — an interactive HTML visualization (Cytoscape.js) that shows all firmware modules, shared libraries, sub-projects, and internal folder structures. The graph serves as the primary tool for:

- **Ownership analysis**: identifying natural boundaries for team responsibility
- **Impact analysis**: understanding which modules are affected by library changes
- **Onboarding**: giving new team members a visual overview of the system
- **Architecture review**: spotting coupling hotspots and shared dependencies

---

## Output File

```
hlm_system_graph.html
```

Located at the workspace root. Self-contained HTML (no server needed), loads libraries from CDN. Open directly in any modern browser.

---

## Data Sources

The graph data is extracted from:

| Source | What to extract |
|--------|----------------|
| `62304/COMPONENT_REGISTRY.md` | Device list, codes, MCU, FW versions, source repos |
| `62304/DEPENDENCY_MAP.md` | Library dependencies, CAN topology, dependency matrix |
| `62304/*/SDD-*` files | Internal folder structure, SWI source file paths |
| `62304/*/SAD-*` files | Architecture layers, sub-project boundaries |

---

## Graph Structure

### Node Types

| Type | Color | Shape | Description |
|------|-------|-------|-------------|
| `device-dual` | Red (#e57373) | RoundRect | Dual-CPU device firmware |
| `device-single` | Orange (#ffb74d) | RoundRect | Single-CPU device firmware |
| `device-linux` | Cyan (#4dd0e1) | RoundRect | Linux application |
| `library` | Green (#81c784) | RoundRect | Shared library |
| `bootloader` | Yellow (#fff176) | RoundRect | Shared bootloader firmware |
| `internal` | Varies by role | RoundRect | Internal module/folder |

### Internal Module Colors

| Role | Color | Examples |
|------|-------|---------|
| Control CPU folders | Blue (#64b5f6) | Control/Application, Control/HLM |
| Protective CPU folders | Purple (#ce93d8) | Protective/Application |
| Common (shared Ctrl+Prot) | Light green (#a5d6a7) | Common/ |
| Tools/Build | Yellow (#fff176) | Tools/ |
| Drivers/BSP/Modules | Gray (#90a4ae) | Drivers/BSP, Modules/SOLO |
| Linux app modules | Cyan (#4dd0e1) | source/can, source/managers |

### Edge Types

| Label | Color | Style | Meaning |
|-------|-------|-------|---------|
| `uses` | Gray | Solid | Standard library dependency |
| `master` | Purple | Solid | CPLink master role |
| `slave` | Blue | Solid | CPLink slave role |
| `boot` | Yellow | Dashed | Bootloader dependency |
| `subset` | Gray | Dotted | Partial library usage |
| `SPI master-slave` | Cyan | Solid thick | Physical SPI link |

---

## Detail Levels

The graph supports three zoom levels via the UI buttons:

1. **Overview** — Device blocks + shared libraries only
2. **Sub-projects** (default) — Internal folders as child nodes inside devices
3. **Internal Modules** — Same (expandable in future with file-level granularity)

---

## How to Update the Graph

### Adding a New Device Module

1. Add node to the `devices` array in `buildElements()`:
```javascript
{ id: 'newdev', label: 'New Device\n(0xNN)', type: 'device-dual', canNet: true, cplink: true }
```

2. Add internal modules to `moduleDetails`:
```javascript
newdev: {
  name: 'New Device (repo_name)', source: 'repo_name',
  modules: [
    { id: 'newdev_common', folder: 'Common', desc: 'Shared Ctrl+Prot code', color: '#a5d6a7' },
    { id: 'newdev_ctrl_app', folder: 'Control/Application', desc: 'Main app logic', color: '#64b5f6' },
    { id: 'newdev_prot_app', folder: 'Protective/Application', desc: 'Safety monitoring', color: '#ce93d8' },
    { id: 'newdev_tools', folder: 'Tools', desc: 'Build tools', color: '#fff176' }
  ]
}
```

3. The library edges are auto-generated based on `canNet` and `cplink` flags.

### Adding a New Shared Library

Add to the library section in `buildElements()`:
```javascript
els.push({ data: { id: 'new_lib', label: 'new_lib\nvX.Y.Z', type: 'library', group: 'library',
  info: 'Description | Source: repo' }});
```

Then add edges from consumers.

### Modifying Internal Modules

Update the `moduleDetails` object for the target device. Each module entry has:
- `id`: unique identifier (must be globally unique)
- `folder`: displayed label (the folder path)
- `desc`: shown in info panel on click
- `color`: hex color from the role table above

---

## When to Update

Update the graph when:

- A new device firmware is added to the system
- A shared library is added or its version changes
- Internal project structure changes (new folders, renamed modules)
- Library dependency relationships change (see DEPENDENCY_MAP.md)
- A module is split or merged for ownership purposes

---

## Technical Stack

| Component | Version | Purpose |
|-----------|---------|---------|
| Cytoscape.js | 3.28+ | Graph rendering, layout, interaction |
| cytoscape-cose-bilkent | 4.1+ | Force-directed layout with compound nodes |
| cytoscape-dagre | 2.5+ | Hierarchical (top-down) layout |
| dagre | 0.8+ | DAG layout engine |

All loaded from unpkg CDN. No build step required.

---

## Interaction Guide

| Action | Effect |
|--------|--------|
| Click node | Show info panel + highlight connections |
| Click background | Reset highlights, close panel |
| Drag node | Reposition (persists until layout change) |
| Scroll wheel | Zoom in/out |
| Click+drag background | Pan |
| Detail Level buttons | Show/hide internal modules |
| Layout buttons | Re-arrange all nodes |
| Checkboxes | Toggle visibility by group |

---

## Ownership Analysis Tips

Use the graph to identify ownership boundaries by looking for:

1. **Low coupling clusters** — groups of modules with few edges between them
2. **Shared library consumers** — who would be impacted by a library change
3. **Identical Protective CPUs** — all follow the same pattern, one team can own all
4. **Common folders** — the coupling point between Ctrl and Prot within a device
5. **Transport layers** — nearly identical across all devices, centralizable
6. **SOLO motor users** — Pump and Clamp share the motor driver pattern
7. **Gateway pattern** — GW PSU, GW Battery, GW Medicon share architectural pattern
8. **UI cluster** — Main UI + Cockpit Protective + Pump UI form the user-facing group
