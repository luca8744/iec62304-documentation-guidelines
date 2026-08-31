# IEC 62304 — Document Flow & Test Traceability

## Schema generale dello standard, non specifico di un progetto

---

## 1. Flow Documentale Completo

```
╔═══════════════════════════════════════════════════════════════════════════════════╗
║                        IEC 62304:2006/Amd1:2015                                  ║
║                   Software Life Cycle for Medical Devices                         ║
╚═══════════════════════════════════════════════════════════════════════════════════╝


  ┌─────────────────────────────────────────────────────────────────────────────┐
  │                        RISK MANAGEMENT (ISO 14971)                          │
  │  Hazard Analysis → Risk Estimation → Risk Control → Residual Risk           │
  │  Produce: Risk Analysis Report, FMEA, Hazard Log                           │
  └────────┬────────────────────────────────────┬───────────────────────────────┘
           │ genera hazard e risk controls       │ verifica mitigazioni
           ▼                                     ▼
  ┌─────────────────────────────────────────────────────────────────────────────┐
  │  §5.1  SOFTWARE DEVELOPMENT PLAN (SDP)                                      │
  │  Definisce: processi, strumenti, standard di codifica, strategie di test,   │
  │  gestione configurazione, classi di sicurezza (A/B/C)                       │
  └────────┬────────────────────────────────────────────────────────────────────┘
           │
           ▼
  ╔═════════════════════════════════════════════════════════════════════════════╗
  ║  §5.2  SOFTWARE REQUIREMENTS ANALYSIS                                      ║
  ║                                                                             ║
  ║  Input:  System Requirements (da IEC 60601-1 o system-level spec)          ║
  ║          Risk Control Measures (da ISO 14971)                               ║
  ║                                                                             ║
  ║  Output: SOFTWARE REQUIREMENTS SPECIFICATION (SRS)                         ║
  ║          · Requisiti funzionali                                             ║
  ║          · Requisiti di performance                                         ║
  ║          · Requisiti di interfaccia                                         ║
  ║          · Requisiti di sicurezza (derivati da risk analysis)               ║
  ║          · Ogni requisito deve essere: univoco, verificabile, tracciabile   ║
  ╚════════════╤════════════════════════════════════════════════════════════════╝
               │
               ▼
  ╔═════════════════════════════════════════════════════════════════════════════╗
  ║  §5.3  SOFTWARE ARCHITECTURAL DESIGN                                       ║
  ║                                                                             ║
  ║  Output: SOFTWARE ARCHITECTURE DOCUMENT (SAD)                              ║
  ║          · Decomposizione in Software Items                                 ║
  ║          · Interfacce tra Software Items                                    ║
  ║          · Identificazione SOUP                                             ║
  ║          · Allocazione requisiti → software items                           ║
  ║          · Meccanismi di sicurezza                                          ║
  ║                                                                             ║
  ║  ⚠ Obbligatorio per Class B e C. Non richiesto per Class A.               ║
  ╚════════════╤════════════════════════════════════════════════════════════════╝
               │
               ▼
  ╔═════════════════════════════════════════════════════════════════════════════╗
  ║  §5.4  SOFTWARE DETAILED DESIGN                                            ║
  ║                                                                             ║
  ║  Output: SOFTWARE DETAILED DESIGN (SDD)                                    ║
  ║          · Design di ogni Software Unit                                     ║
  ║          · Algoritmi, strutture dati, interfacce interne                    ║
  ║          · Pseudocodice o descrizione dettagliata                           ║
  ║          · Ogni unit deve essere tracciabile ad un Software Item (SAD)      ║
  ║                                                                             ║
  ║  ⚠ Obbligatorio SOLO per Class C. Non richiesto per Class A e B.          ║
  ╚════════════╤════════════════════════════════════════════════════════════════╝
               │
               ▼
  ╔═════════════════════════════════════════════════════════════════════════════╗
  ║  §5.5  SOFTWARE UNIT IMPLEMENTATION & VERIFICATION                         ║
  ║                                                                             ║
  ║  Output: Source Code + UNIT TEST RESULTS                                   ║
  ║                                                                             ║
  ║  ┌──────────────────────────────────────────────────────────────────────┐  ║
  ║  │  UNIT TEST — A cosa si riferiscono?                                  │  ║
  ║  │                                                                      │  ║
  ║  │  Si riferiscono al SOFTWARE DETAILED DESIGN (SDD, §5.4)             │  ║
  ║  │                                                                      │  ║
  ║  │  Ogni unit test verifica che una SOFTWARE UNIT (la più piccola      │  ║
  ║  │  porzione di software testabile indipendentemente) si comporti      │  ║
  ║  │  come descritto nel Detailed Design.                                │  ║
  ║  │                                                                      │  ║
  ║  │  Traceability: SDD § → Software Unit → Unit Test Case → Result     │  ║
  ║  │                                                                      │  ║
  ║  │  Cosa verificano:                                                    │  ║
  ║  │  · Correttezza degli algoritmi descritti nel SDD                    │  ║
  ║  │  · Gestione dei casi limite e valori boundary                       │  ║
  ║  │  · Gestione errori e condizioni di fault                            │  ║
  ║  │  · Conformità alle interfacce definite nel SDD                      │  ║
  ║  │  · Copertura del codice (statement, branch, MC/DC per Class C)     │  ║
  ║  └──────────────────────────────────────────────────────────────────────┘  ║
  ║                                                                             ║
  ║  ⚠ Unit verification obbligatoria per Class C.                             ║
  ║    Per Class B: richiesta ma con meno rigore.                              ║
  ║    Per Class A: non esplicitamente richiesta.                              ║
  ╚════════════╤════════════════════════════════════════════════════════════════╝
               │
               ▼
  ╔═════════════════════════════════════════════════════════════════════════════╗
  ║  §5.6  SOFTWARE INTEGRATION & INTEGRATION TESTING                          ║
  ║                                                                             ║
  ║  Output: INTEGRATION TEST RESULTS                                          ║
  ║                                                                             ║
  ║  ┌──────────────────────────────────────────────────────────────────────┐  ║
  ║  │  INTEGRATION TEST — A cosa si riferiscono?                           │  ║
  ║  │                                                                      │  ║
  ║  │  Si riferiscono al SOFTWARE ARCHITECTURE (SAD, §5.3)                │  ║
  ║  │                                                                      │  ║
  ║  │  Ogni integration test verifica che le INTERFACCE tra Software      │  ║
  ║  │  Items funzionino come definito nell'architettura.                  │  ║
  ║  │                                                                      │  ║
  ║  │  Traceability: SAD Interface → Integration Test → Result            │  ║
  ║  │                                                                      │  ║
  ║  │  Cosa verificano:                                                    │  ║
  ║  │  · Comunicazione corretta tra moduli (es. formato messaggi)     │  ║
  ║  │  · Protocolli di interfaccia rispettati                             │  ║
  ║  │  · Timing tra componenti                                             │  ║
  ║  │  · Gestione errori cross-module                                      │  ║
  ║  │  · Interazione con SOUP (librerie terze)                            │  ║
  ║  └──────────────────────────────────────────────────────────────────────┘  ║
  ║                                                                             ║
  ║  ⚠ Obbligatorio per Class B e C.                                           ║
  ╚════════════╤════════════════════════════════════════════════════════════════╝
               │
               ▼
  ╔═════════════════════════════════════════════════════════════════════════════╗
  ║  §5.7  SOFTWARE SYSTEM TESTING                                             ║
  ║                                                                             ║
  ║  Output: SYSTEM TEST RESULTS                                               ║
  ║                                                                             ║
  ║  ┌──────────────────────────────────────────────────────────────────────┐  ║
  ║  │  FUNCTIONAL / SYSTEM TEST — A cosa si riferiscono?                   │  ║
  ║  │                                                                      │  ║
  ║  │  Si riferiscono ai SOFTWARE REQUIREMENTS (SRS, §5.2)               │  ║
  ║  │                                                                      │  ║
  ║  │  Ogni test funzionale/di sistema verifica che un REQUISITO          │  ║
  ║  │  software sia stato implementato correttamente nel prodotto         │  ║
  ║  │  finale (o quasi-finale).                                            │  ║
  ║  │                                                                      │  ║
  ║  │  Traceability: SRS REQ → System Test Case → Test Result             │  ║
  ║  │                                                                      │  ║
  ║  │  Cosa verificano:                                                    │  ║
  ║  │  · Ogni requisito funzionale è soddisfatto                          │  ║
  ║  │  · Requisiti di performance rispettati (timing, throughput)         │  ║
  ║  │  · Requisiti di sicurezza implementati (risk controls)              │  ║
  ║  │  · Comportamento in condizioni di errore                             │  ║
  ║  │  · Usabilità (se applicabile)                                        │  ║
  ║  │  · Test eseguiti sull'ambiente target (o equivalente validato)      │  ║
  ║  └──────────────────────────────────────────────────────────────────────┘  ║
  ║                                                                             ║
  ║  ⚠ Obbligatorio per TUTTE le classi (A, B, C).                            ║
  ╚════════════╤════════════════════════════════════════════════════════════════╝
               │
               ▼
  ╔═════════════════════════════════════════════════════════════════════════════╗
  ║  §5.8  SOFTWARE RELEASE                                                    ║
  ║                                                                             ║
  ║  Output: Release Notes, Version Archive, Release Checklist                 ║
  ║  Verifica: tutta la documentazione è completa, test passati,               ║
  ║  anomalie note documentate, configurazione congelata.                       ║
  ╚═════════════════════════════════════════════════════════════════════════════╝
```

---

## 2. Traceability Chain Completa

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   SYSTEM     │     │   SOFTWARE   │     │  ARCHITECTURE│     │   DETAILED   │
│   REQUIREMENTS│────►│  REQUIREMENTS│────►│   (SAD)      │────►│   DESIGN     │
│   (SYS)      │     │   (SRS)      │     │   SW Items   │     │   (SDD)      │
│              │     │              │     │   Interfaces  │     │   SW Units   │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │                    │
       │                    │                    │                    │
       ▼                    ▼                    ▼                    ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│              │     │   SYSTEM     │     │ INTEGRATION  │     │   UNIT       │
│  (System     │     │   TEST       │     │   TEST       │     │   TEST       │
│   Validation)│     │   §5.7       │     │   §5.6       │     │   §5.5       │
│              │     │              │     │              │     │              │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘

       ▲                    ▲                    ▲                    ▲
       │                    │                    │                    │
   Verifica che         Verifica che          Verifica che        Verifica che
   il SISTEMA           ogni REQUISITO        le INTERFACCE       ogni UNITÀ
   soddisfi le          software sia          tra SW Items        si comporti
   esigenze utente      implementato          funzionino          come nel
   (IEC 60601-1)        correttamente         correttamente       Detailed Design
```

---

## 3. Modello a V (V-Model) — IEC 62304

```
    DEFINIZIONE                                              VERIFICA
    (lato sinistro)                                          (lato destro)

    System Requirements ─────────────────────────────► System Validation
         (SYS)                                          (IEC 60601-1)
              │                                    ▲
              ▼                                    │
    Software Requirements ───────────────────► System Test (§5.7)
         (SRS, §5.2)                            verifica SRS
              │                            ▲
              ▼                            │
    Architecture Design ────────────► Integration Test (§5.6)
         (SAD, §5.3)                   verifica Interfacce SAD
              │                    ▲
              ▼                    │
    Detailed Design ──────────► Unit Test (§5.5)
         (SDD, §5.4)            verifica Software Units SDD
              │             ▲
              ▼             │
         ┌─────────────┐
         │  SOURCE CODE │
         │  (§5.5)      │
         └─────────────┘
```

---

## 4. Cosa Testa Ogni Livello — Riepilogo

| Livello di Test | Clausola | Si riferisce a | Cosa verifica | Obbligatorio |
|----------------|----------|---------------|---------------|-------------|
| **Unit Test** | §5.5 | **SDD** (Detailed Design) | Singola software unit: algoritmo, logica, boundary, error handling | Class C (obbligatorio), Class B (raccomandato) |
| **Integration Test** | §5.6 | **SAD** (Architecture) | Interfacce tra software items, protocolli, timing cross-module, SOUP interaction | Class B e C |
| **System Test** | §5.7 | **SRS** (Requirements) | Ogni requisito software: funzionale, performance, sicurezza, error handling | **Tutte** (A, B, C) |

---

## 5. Dettaglio: Unit Test (§5.5)

### A cosa si tracciano

```
SDD §7.3 "CRC32 Algorithm"          ──────►  UT-001: test_crc32_known_vectors()
  └─ descrive: polynomial, init,              UT-002: test_crc32_empty_input()
     final XOR, bit order                     UT-003: test_crc32_max_length()

SDD §7.5 "Output Value Limiter"      ──────►  UT-010: test_value_clamp_at_max()
  └─ descrive: clamp(0, MAX_VALUE),           UT-011: test_value_negative_input()
     ramp rate, emergency stop                UT-012: test_emergency_stop_immediate()

SDD §8.2 "State Machine transitions" ──────►  UT-020: test_init_to_operational()
  └─ descrive: stati, transizioni,            UT-021: test_reject_cmd_in_init()
     guard conditions                          UT-022: test_fault_from_any_state()
```

### Criteri di accettazione per Class C

| Criterio | Requisito Class C |
|----------|------------------|
| Code coverage (statement) | Tipicamente ≥ 80% (definito nel SDP) |
| Code coverage (branch) | Tipicamente ≥ 80% |
| MC/DC coverage | Raccomandato per funzioni safety-critical |
| Boundary value analysis | Richiesto |
| Equivalence partitioning | Richiesto |
| Error guessing / fault injection | Raccomandato |

---

## 6. Dettaglio: System / Functional Test (§5.7)

### A cosa si tracciano

```
SRS REQ-001 "The system shall           ──────►  ST-001: Verify actuator stops
  stop the actuator within 100ms                   within 100ms of alarm trigger
  of a safety alarm"                               (measured with oscilloscope)

SRS REQ-002 "The system shall           ──────►  ST-002: Apply CRC-corrupted
  reject corrupted configuration                  config file, verify system
  data (CRC failure → default)"                   falls back to defaults

SRS REQ-S003 "Operational commands       ──────►  ST-003: Send speed command
  shall be accepted only in                       during Init state, verify
  Operational state"                              rejection response
```

### Criteri di accettazione

| Criterio | Requisito |
|----------|----------|
| Copertura requisiti | 100% dei requisiti SRS devono avere almeno un test |
| Requisiti di sicurezza | 100% coperti, con tracciabilità a hazard (ISO 14971) |
| Ambiente di test | Target hardware (o giustificazione per emulatore) |
| Pass/Fail esplicito | Ogni test deve avere un criterio pass/fail misurabile |
| Anomalie | Tutte documentate e valutate per impatto sulla sicurezza |

---

## 7. Documenti di Supporto (Cross-Cutting)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     DOCUMENTI TRASVERSALI                                    │
│                                                                              │
│  ┌──────────────────────┐  ┌──────────────────────┐                        │
│  │ TRACEABILITY MATRIX  │  │ SOUP REGISTER         │                        │
│  │ SYS → SRS → SWI →   │  │ · Componenti terzi    │                        │
│  │ SDD → Source → Test  │  │ · Versioni pinned     │                        │
│  │ Bidirezionale        │  │ · Rischio e anomalie  │                        │
│  └──────────────────────┘  └──────────────────────┘                        │
│                                                                              │
│  ┌──────────────────────┐  ┌──────────────────────┐                        │
│  │ CONFIGURATION MGMT   │  │ ANOMALY / PROBLEM     │                        │
│  │ (§8)                  │  │ RESOLUTION (§9)       │                        │
│  │ · Version control     │  │ · Bug tracking         │                        │
│  │ · Change control      │  │ · Impact analysis      │                        │
│  │ · Baseline management │  │ · Corrective action    │                        │
│  └──────────────────────┘  └──────────────────────┘                        │
│                                                                              │
│  ┌──────────────────────┐  ┌──────────────────────┐                        │
│  │ SOFTWARE MAINTENANCE  │  │ RISK MANAGEMENT FILE │                        │
│  │ PLAN (§6)             │  │ (§7, ISO 14971)      │                        │
│  │ · Post-market changes │  │ · Hazard → REQ → Test│                        │
│  │ · Regression strategy │  │ · Residual risk       │                        │
│  └──────────────────────┘  └──────────────────────┘                        │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Requisiti per Classe di Sicurezza

| Attività | §IEC 62304 | Class A | Class B | Class C |
|----------|-----------|---------|---------|---------|
| Software Development Plan | §5.1 | ✓ | ✓ | ✓ |
| Software Requirements (SRS) | §5.2 | ✓ | ✓ | ✓ |
| Architecture Design (SAD) | §5.3 | — | ✓ | ✓ |
| Detailed Design (SDD) | §5.4 | — | — | ✓ |
| Unit Implementation | §5.5 | ✓ | ✓ | ✓ |
| **Unit Verification (Unit Test)** | §5.5.5 | — | Raccomandata | **✓ Obbligatoria** |
| **Integration Testing** | §5.6 | — | **✓** | **✓** |
| **System Testing** | §5.7 | **✓** | **✓** | **✓** |
| Software Release | §5.8 | ✓ | ✓ | ✓ |
| Risk Management | §7 | ✓ | ✓ | ✓ |
| Configuration Management | §8 | ✓ | ✓ | ✓ |
| Problem Resolution | §9 | ✓ | ✓ | ✓ |

---

## 9. Ciclo di Vita Riassuntivo

```
     ┌────────────────────────────────────────────────────────────────┐
     │                                                                │
     │   PLAN (§5.1)                                                  │
     │     │                                                          │
     │     ▼                                                          │
     │   REQUIREMENTS (§5.2)  ◄──── Risk Controls (ISO 14971, §7)   │
     │     │                                                          │
     │     ▼                                                          │
     │   ARCHITECTURE (§5.3)  ◄──── SOUP identification              │
     │     │                                                          │
     │     ▼                                                          │
     │   DETAILED DESIGN (§5.4)                                       │
     │     │                                                          │
     │     ▼                                                          │
     │   IMPLEMENTATION (§5.5)                                        │
     │     │                        ┌─────────────────────────┐      │
     │     ├── Unit Test ──────────►│ verifica vs SDD         │      │
     │     │                        └─────────────────────────┘      │
     │     ▼                        ┌─────────────────────────┐      │
     │   INTEGRATION (§5.6)        │                         │      │
     │     ├── Integration Test ──►│ verifica vs SAD (IF)    │      │
     │     │                        └─────────────────────────┘      │
     │     ▼                        ┌─────────────────────────┐      │
     │   SYSTEM TEST (§5.7)        │                         │      │
     │     ├── Functional Test ───►│ verifica vs SRS         │      │
     │     │                        └─────────────────────────┘      │
     │     ▼                                                          │
     │   RELEASE (§5.8)                                               │
     │     │                                                          │
     │     ▼                                                          │
     │   MAINTENANCE (§6)  ◄──── Problem Resolution (§9)             │
     │                                                                │
     └────────────────────────────────────────────────────────────────┘
```

---

## 10. Nota sulla Terminologia IEC 62304

| Termine | Definizione |
|---------|------------|
| **Software System** | L'intero software del dispositivo medico |
| **Software Item** | Parte identificabile del software system (un modulo, un componente) — definito nel SAD |
| **Software Unit** | La più piccola porzione testabile indipendentemente — definita nel SDD |
| **SOUP** | Software of Unknown Provenance — librerie terze, OS, driver non sviluppati in-house |
| **Software Safety Class** | A (nessun contributo a hazard), B (contributo non-grave), C (contributo a morte/lesione grave) |

---

*Documento informativo sullo standard IEC 62304:2006/Amd1:2015. Non sostituisce la lettura dello standard ufficiale.*
