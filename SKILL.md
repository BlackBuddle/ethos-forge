---
name: ethos-forge
description: "Non-dogmatic architectural philosophy & decomposition framing engine (/ethos-forge [--setup] <project/scope>): diagnoses 4 Dominant Forces, proposes A/B decomposition philosophies with change/failure counterfactuals, selects 2-3 orthogonal behavioral/safety ethos lenses per coherent unit, and compiles them through a strict Slop Gate into enforceable Invariant + Non-Goal + Verification Oracle contracts. Standalone, harness-agnostic, on-demand only (0 B always-on)."
argument-hint: "[--setup] <target project/module or architectural goal>"
disable-model-invocation: true
---
<!-- SPDX-License-Identifier: AGPL-3.0-or-later | Copyright (c) 2026 BlackBuddle -->

# `/ethos-forge` — Non-Dogmatic Decomposition & Architectural Ethos Engine

Translate system purpose, failure costs, and engineering philosophy into **enforceable architectural invariants and falsifiable verification oracles**—never abstract slogans.

---

## 0. First-Run Harness Adaptation (Optional Local Overlay)

Check whether `harness-profile.md` exists alongside this `SKILL.md`:
- **If `harness-profile.md` exists** (and `--setup` / `--reconfigure` was NOT passed): read it (`<= 50` lines), apply the user's saved harness bindings (or generic standalone mode if `mode: standalone`), and proceed directly to Section 1.
- **If `harness-profile.md` does NOT exist (first run)** OR the user passes `--setup` / `--reconfigure`:
  1. Ask ONE concise question (in the user's language) before running the architectural framing:
     - **`[1] Optimize for my harness now`**: Inspect your current agent harness and workspace (read-only) using your active model, then save a local gitignored `harness-profile.md` overlay tailored to your setup.
     - **`[2] Use generic standalone mode`**: Skip optimization, record `mode: standalone` in `harness-profile.md` so this prompt is not repeated, and proceed immediately.
  2. **When `[1]` is chosen** (always run on the user's current active model; never modify upstream `SKILL.md` or `references/` so `git pull` and `verify_manifest.py` remain intact):
     - Perform a bounded **read-only** scan of the current environment: active agent platform & tools (subagents, search, shell OS), existing repo/user guideline files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/`, `docs/ARCHITECTURE.md`, `docs/adr/`, or local spec/wiki paths), test/lint commands, and preferred output language. **Never inspect `.env`, credentials, keys, or secrets.**
     - Show a concise preview of the proposed `harness-profile.md` (`<= 50` lines: platform, shell, guideline files to read, contract output path, downstream workflow hook, response language) and write it only after user confirmation.
     - Resume the user's requested `/ethos-forge` task immediately afterward.
  3. **When `[2]` is chosen**: write a 3-line `harness-profile.md` (`mode: standalone`, `onboarding: skipped`) and proceed directly to Section 1.

---

## 1. Scope & Mandatory `SKIP` Guard (Prevent Over-Engineering)

Use `/ethos-forge` **ONLY** at high-leverage, hard-to-reverse architectural junctures:
- Starting a greenfield project or major subsystem,
- Executing a structural refactoring, modularization, or architecture overhaul,
- Untangling recurring coupling, boundary leaks, or conflicting design rules.

**IMMEDIATELY `SKIP` (and proceed with direct execution)** if the task is:
- A 1–2 file bugfix, copy/style tweak, config bump, or disposable 10-minute spike,
- A routine single-feature addition inside an already healthy, settled architecture.

---

## 2. Selective-Read Token Rule (`references/ethos-catalog.md`)

Resolve paths relative to the directory containing this `SKILL.md`.
- **NEVER bulk-read all of `references/ethos-catalog.md`** unless strictly needed. First list headings:
  ```bash
  rg -n "^## |^### " references/ethos-catalog.md
  ```
  *(If `rg` is unavailable, use `grep -nE "^## |^### " references/ethos-catalog.md`.)*
- Then read **ONLY** the needed section line range(s).

---

## 3. Three-Layer Non-Dogmatic Pipeline

### Layer 0 — Context Grounding & Four Dominant Forces Diagnosis
1. **Read-Only Evidence Gathering (Auto-Discover Existing Docs)**:
   - Inspect whichever orientation docs already exist in the target repository (e.g., `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `README.md`, `docs/ARCHITECTURE.md`, `docs/adr/`, or paths listed in `harness-profile.md`), top-level directory layout, and `git log --stat -n 15` (if a Git repo) to measure real change coupling. Skip any file that does not exist—never fail on missing optional docs.
2. **Diagnose the 4 Dominant Forces** (consult `references/ethos-catalog.md` Section 1):
   - **F1. Blast Radius & Timing Asymmetry**: Can a bug cause physical hazard, authz/secret breach, data corruption, or real-time deadline misses?
   - **F2. Axis of Change (Volatility)**: Over the next 6 months, will churn come mostly from *adding independent user features*, or from *swapping vendors/hardware/protocols/UI frameworks*?
   - **F3. Data-Flow Density & Determinism**: Do throughput, latency, memory layout, or deterministic replay dominate correctness?
   - **F4. Parallel Ownership & Coordination Cost**: Must multiple people or parallel coding agents edit disjoint areas simultaneously?

### Layer 1 — Ontology of Decomposition (How to Cut — NEVER Dogmatic)
Consult `references/ethos-catalog.md` Section 2. Treat decomposition itself as a philosophical choice among 5 axes (or a hierarchical combination of **1 primary cut + 1 secondary hard constraint**):
1. **Vertical Slice (Feature-Based)** — cohesion around end-to-end user scenarios.
2. **Volatility / Module (Parnas Information Hiding)** — walls behind rapidly changing external tech/vendors.
3. **Trust, Failure & Timing Boundary** — hard isolation across safety, security, or real-time `Hz` domains.
4. **Data-Oriented / Functional Pipeline** — pure data transforms & deterministic state transitions.
5. **Co-location / Minimalism (Non-Splitting)** — minimize indirection when scale does not justify splits.

**Mandatory Anti-Dogma Rule (`Conventions != laws`)**:
- **NEVER dictate a single decomposition axis unilaterally.**
- Present **Option A vs Option B** decomposition architectures (marking one recommended) backed by **2 concrete Counterfactual Scenarios**:
  - *Change Counterfactual*: "Adding 1 typical new feature vs swapping 1 volatile external dependency — how many files/modules must change under A vs B?"
  - *Failure Counterfactual*: "If the highest-risk component hangs, returns `NaN`/garbage, or leaks state — what is the blast radius under A vs B?"

### Layer 2 — Operational & Safety Ethos (How to Behave Inside Each Cut)
Consult `references/ethos-catalog.md` Section 3.
- Select **at most 2–3 orthogonal ethos lenses per coherent boundary/subsystem** (typically `1` primary purpose lens + `1–2` boundary/safety lenses).
- Check the **Contradiction Pairs** table so mutually opposing principles (e.g., *Fail-Closed* vs *Graceful Degradation*, *Unix Minimalism* vs *Heavy Type-Boundary Wrapping*) are NEVER mixed inside the same unit without an explicit tie-breaker.
- Complex multi-domain systems may assign distinct `2`-lens pairs to distinct subsystems (only if Layer 1 justified splitting those subsystems).

### Layer 3 — `Slop Gate` -> Enforceable 4-Column Contract -> User Approval Lock
Consult `references/ethos-catalog.md` Section 4.

**Hard `Slop Gate` (Zero Tolerance for Abstract Slogans)**:
Reject and rewrite ANY ethos statement that:
- Uses decorative adjectives without a structural constraint ("clean", "Zen", "elegant", "robust", "maintainable"),
- Lacks an **Explicit Non-Goal** (if nothing is intentionally sacrificed, it is a platitude, not a tie-breaker),
- Lacks a **Concrete Verification Oracle** (a static lint/import rule or an executable test/fault-injection check) that can empirically fail when code violates the ethos.

Compile every surviving decision into a **4-Column Architectural Ethos Contract**:

| Principle / Cut | Code & Structure Invariant (1 Line) | Explicit Non-Goal (What We Sacrifice) | Verification Oracle (Static / Executable) |
|---|---|---|---|
| *(e.g., Trust Boundary + Fail-Closed)* | *(exact import/state/fallback invariant)* | *(exact convenience/feature traded away)* | *(exact lint, grep, or unit/fault-injection command)* |

**Approval & Lock Gate**:
1. Present the Layer 0–3 proposal concisely in the user's language with the Option A/B decomposition choice and the 4-Column Contract.
2. **STOP before writing `docs/ETHOS.md` or modifying project code/specs.** Wait for explicit user approval.
3. Upon approval:
   - Write the locked contract (`<= 80` lines) to `<project>/docs/ETHOS.md` (or the project contract path configured in `harness-profile.md`).
   - Follow the locked boundaries during implementation with fail-fast checks (static lint/import checks -> unit/fault-injection tests -> integration/real-target verification).

---

## 4. Self-Contained Safety, Evidence & Reporting Guardrails

- **Evidence Tiers**: Distinguish clearly between **(1) Static Analysis** (code/doc reading), **(2) Executable Check** (lint, unit test, fault injection, or benchmark exiting `0`), and **(3) Real-Target Verification** (live service, UI, or hardware check). Treat architectural deductions as hypotheses until executable checks confirm them.
- **Safety Gate**: Never overwrite existing project contracts, delete files, push externally, or touch secrets/`.env` without explicit user approval.
- **Reporting**: Respond concisely in the **user's language**, citing real file paths and line references. Never emulate abstract or sci-fi persona rhetoric in technical replies.
