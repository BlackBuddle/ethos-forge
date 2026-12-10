---
name: ethos-forge
description: "Non-dogmatic architectural philosophy & decomposition framing engine (/ethos-forge <project/scope>): diagnoses 4 Dominant Forces, proposes A/B decomposition philosophies with change/failure counterfactuals, selects 2-3 orthogonal behavioral/safety ethos lenses per coherent unit, and compiles them through a strict Slop Gate into enforceable Invariant + Non-Goal + T0/E2 Oracle contracts. On-demand only (0 B always-on)."
argument-hint: "<대상 프로젝트/모듈 또는 아키텍처 전환 목표>"
disable-model-invocation: true
---
<!-- SPDX-License-Identifier: AGPL-3.0-or-later | Copyright (c) 2026 BlackBuddle -->

# `/ethos-forge` — Non-Dogmatic Decomposition & Architectural Ethos Engine

Translate system purpose, failure costs, and engineering philosophy into **enforceable architectural invariants and verification oracles**—never abstract slogans.

---

## 0. Scope & Mandatory `SKIP` Guard (Prevent Over-Engineering)

Use `/ethos-forge` **ONLY** at high-leverage, hard-to-reverse architectural junctures:
- Starting a greenfield project or major subsystem,
- Executing a structural refactoring / modularization / architecture overhaul,
- Untangling recurring coupling, boundary leaks, or conflicting design rules (`T2-Design`).

**IMMEDIATELY `SKIP` (and hand off to `taste-recall` or direct execution)** if the task is:
- A 1–2 file bugfix, copy/style tweak, config bump, or disposable 10-min spike,
- A routine single-feature addition inside an already healthy, settled architecture.

---

## 1. Strict Selective-Read Token Rule (`references/ethos-catalog.md`)

`<SKILL_DIR>` = `<path-to-installed-ethos-forge-skill>`

- **NEVER bulk-read all of `references/ethos-catalog.md`** unless strictly needed. First inspect headings:
  ```powershell
  rg -n "^## |^### " "<SKILL_DIR>/references/ethos-catalog.md"
  ```
  Then `read_file` ONLY the needed `StartLine`..`EndLine` section(s).

---

## 2. Three-Layer Non-Dogmatic Pipeline

### Layer 0 — Context Grounding & Four Dominant Forces Diagnosis
1. **Read-Only Evidence Gathering**:
   - Read target project orientation (`GEMINI.md`/`CLAUDE.md`, `docs/ARCHITECTURE.md`, `openspec/`, top-level directory layout, and `git log --stat -n 15` if Git repo to measure real change coupling).
   - Read owner baseline (if present): `<AI_WIKI_DIR>/_meta/worldview.md` and `<AI_WIKI_DIR>/_meta/arch-principles.md`.
2. **Diagnose the 4 Dominant Forces** (consult `ethos-catalog.md` Section 1):
   - **F1. Blast Radius & Timing Asymmetry**: Can a bug cause physical hazard, key/authz breach, data corruption, or real-time deadline misses?
   - **F2. Axis of Change (Volatility)**: Over the next 6 months, will churn come mostly from *adding independent user features*, or from *swapping vendors/hardware/protocols/UI frameworks*?
   - **F3. Data-Flow Density & Determinism**: Do throughput, latency, memory layout, or deterministic replay dominate correctness?
   - **F4. Parallel Ownership & Coordination Cost**: Must multiple people or `/dispatch` workers edit disjoint areas simultaneously?

### Layer 1 — Ontology of Decomposition (How to Cut — NEVER Dogmatic)
Consult `ethos-catalog.md` Section 2. Treat decomposition itself as a philosophical choice among 5 axes (or a hierarchical combination of **1 primary cut + 1 secondary hard constraint**):
1. **Vertical Slice (Feature-Based)** — cohesion around end-to-end user scenarios.
2. **Volatility / Module (Parnas Information Hiding)** — walls behind rapidly changing external tech/vendors.
3. **Trust, Failure & Timing Boundary** — hard isolation across safety, security, or real-time Hz domains.
4. **Data-Oriented / Functional Pipeline** — pure data transforms & deterministic state transitions.
5. **Co-location / Minimalism (Non-Splitting)** — minimize indirection when scale does not justify splits.

**Mandatory Anti-Dogma Rule (`Conventions != laws`)**:
- **NEVER dictate a single decomposition axis unilaterally.**
- Present **Option A vs Option B** decomposition architectures (marking one recommended) backed by **2 concrete Counterfactual Scenarios**:
  - *Change Counterfactual*: "Adding 1 typical new feature vs swapping 1 volatile external dependency — how many files/modules must change under A vs B?"
  - *Failure Counterfactual*: "If the highest-risk component hangs, returns `NaN`/garbage, or leaks state — what is the blast radius under A vs B?"

### Layer 2 — Operational & Safety Ethos (How to Behave Inside Each Cut)
Consult `ethos-catalog.md` Section 3.
- Select **at most 2–3 orthogonal ethos lenses per coherent boundary/subsystem** (typically `1` primary purpose lens + `1–2` boundary/safety lenses).
- Check the **Contradiction Pairs** table so mutually opposing principles (e.g., *Fail-Closed* vs *Graceful Degradation*, *Unix Minimalism* vs *Heavy Type-Boundary Wrapping*) are NEVER mixed inside the same unit without an explicit tie-breaker.
- Complex multi-domain systems may assign distinct `2`-lens pairs to distinct subsystems (only if Layer 1 justified splitting those subsystems!).

### Layer 3 — `Slop Gate` -> Enforceable 4-Column Contract -> `NEEDS_USER` Lock
Consult `ethos-catalog.md` Section 4.

**Hard `Slop Gate` (Zero Tolerance for Abstract Slogans)**:
Reject and rewrite ANY ethos statement that:
- Uses decorative adjectives without a structural constraint ("clean", "Zen", "elegant", "robust", "maintainable"),
- Lacks an **Explicit Non-Goal** (if nothing is intentionally sacrificed, it is a platitude, not a tie-breaker),
- Lacks a **Concrete Structural or Behavioral Oracle (`T0`/`E2`)** that can empirically fail when code violates the ethos.

Compile every surviving decision into a **4-Column Architectural Ethos Contract**:

| Principle / Cut | Code & Structure Invariant (1 Line) | Explicit Non-Goal (What We Sacrifice) | Verification Oracle (`T0` / `E2`) |
|---|---|---|---|
| *(e.g., Trust Boundary + Fail-Closed)* | *(exact import/state/fallback invariant)* | *(exact convenience/feature traded away)* | *(exact lint, `rg`, unit/fault-injection command)* |

**Approval & Handoff Gate (`STATUS: NEEDS_USER`)**:
1. Present the Layer 0–3 proposal concisely in Korean (Rule 7 공문체) with A/B decomposition choice and the 4-Column Contract.
2. **STOP before writing `docs/ETHOS.md` or modifying project code/specs.** Wait for explicit user approval.
3. Upon approval:
   - Write the locked contract (`<= 80` lines) to `<project>/docs/ETHOS.md` (or embed in the active `openspec/` design header if the project uses OpenSpec without a separate `ETHOS.md`).
   - Route execution cleanly to the matching downstream skill without conflict:
     - **4-Layer Unidirectional cut selected** -> hand off structural execution & `T0-T5` setup to `layered-architecture`.
     - **Other cut selected (Vertical Slice / Pipeline / Co-location)** -> follow the locked `ETHOS.md` boundaries directly while retaining `T0-T5` Fail-Fast test discipline.
     - **Numerical/algorithmic/control/AI limit bottleneck detected** -> hand off bottleneck to `/theory-forge`.
     - **Ongoing routine features** -> hand off back to lightweight `taste-recall`.

---

## 3. Safety & Reporting Guardrails
- Never dilute `Rules 1–3`, `safety_gate.py`, or `E2`/`E3` verification gates under philosophical framing.
- Never emulate abstract or sci-fi persona rhetoric in technical replies.
- Report all findings, A/B trade-offs, and contracts in concise Korean (Rule 7 공문체) with clickable `file:///` links and exact `E0`–`E3` evidence tags.
