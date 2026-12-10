<!-- SPDX-License-Identifier: AGPL-3.0-or-later | Copyright (c) 2026 BlackBuddle -->
# `/ethos-forge` Reference Catalog — Forces, Decomposition Axes, Ethos Lenses & Slop Gate

Use `rg -n "^## |^### " references/ethos-catalog.md` (or `grep -nE "^## |^### "`) to locate the exact section needed, then read only that line range.

---

## 1. Layer 0 — Four Dominant Forces Diagnostic Rubric

Score each force (`High / Medium / Low`) from actual repository evidence (existing project docs, directory tree, `git log --stat`, incident/test history) rather than guesswork:

| Force | Evidence Questions (Static / Runtime) | When `High`, What It Demands |
|---|---|---|
| **F1. Blast Radius & Timing** | Does a fault trigger hardware actuation, authz/secret leak, irreversible data loss, or real-time loop jitter (`Hz` overrun)? | Hard **Trust / Failure / Timing Boundary** takes precedence over convenience splits. |
| **F2. Axis of Change (Volatility)** | In recent commits or roadmap, do edits cluster around *new user workflows* (feature churn) or *swapping drivers/APIs/UI stacks* (tech churn)? | Feature churn -> **Vertical Slice**; Tech/vendor churn -> **Parnas Volatility / Port-Adapter**. |
| **F3. Data-Flow & Determinism** | Is correctness defined by reproducible transforms, bounded latency/RAM, or numeric/protocol fidelity? | **Data-Oriented / Functional Pipeline** with zero hidden mutable state or I/O in hot stages. |
| **F4. Ownership & Coordination** | Do multiple developers or parallel coding agents need disjoint file ownership to avoid merge conflicts? | Align module/slice boundaries with **Disjoint File Ownership** (Inverse Conway). |

---

## 2. Layer 1 — Five Decomposition Philosophies & Hierarchical Hybrids

### 2.1 Core Decomposition Matrix

| Decomposition Axis | Primary Criterion | Excels When | Failure Mode When Misapplied | Typical Structural Oracle |
|---|---|---|---|---|
| **1. Vertical Slice (Feature-Based)** | End-to-end user scenario cohesion | Independent features added/removed frequently (apps, CRUD/SaaS, UI tools) | Duplicated security/authz rules or cross-feature spaghetti imports | Static: zero cross-slice internal imports (`slices/A` never imports `slices/B` internals) |
| **2. Volatility / Module (Parnas)** | Information hiding behind likely-to-change decisions (unidirectional layered architecture is a classic instance) | Hardware/driver/protocol/LLM-provider swaps, multi-entrypoint apps (GUI+CLI+Service) | Shotgun surgery (touching 5 folders for 1 small feature) | Static: unidirectional DAG import lint (`core` has `0` adapter/UI/OS imports) |
| **3. Trust, Failure & Timing Boundary** | Security privilege, blast radius, real-time `Hz` isolation | Robotics actuation, crypto/auth, privilege elevation, payment/external sends | Excessive IPC/serialization latency and debug friction on low-risk code | Static + Executable: privilege boundary check, watchdog/timeout fault injection, zero blocking I/O in RT loop |
| **4. Data-Oriented / Functional Pipeline** | Pure data transformations & memory/state layout | Signal processing, control loops, compilers, parsers, renderers, batch ETL | Awkward fit for irregular stateful UI or ad-hoc business workflow exceptions | Static + Executable: pure-stage determinism test (identical input -> bit/tolerance-identical output), `0` side-effect imports |
| **5. Co-location / Minimalism (Non-Splitting)** | Minimum indirection & cognitive load | Small CLIs, scripts, prototypes, `< 1,500 LOC` single-purpose tools | Turning into an untestable God-file once `> 1,500 LOC` or `2+` entrypoints appear | Static: LOC ceiling / God-file trigger (`> 1,500L` triggers incremental ratchet split) |

### 2.2 Common Hierarchical Hybrid Patterns (Primary Cut + Secondary Hard Constraint)
- **Apps / SaaS / Dev Tools**: Primary = *Vertical Slice* (features) + Secondary Hard Constraint = *Trust Boundary* (shared authz/crypto/billing core) + *Volatility Port* (external API/LLM adapter).
- **Robotics / Cyber-Physical**: Primary Hard Constraint = *Real-Time & Safety Boundary* (RT control vs non-RT UI/cloud); inside RT = *Data Pipeline* (`sensor -> state -> control -> safe-gate`); inside UI/Operator Console = *Vertical Slice*.
- **Multi-Entrypoint Desktop/Mobile (GUI + CLI + Daemon)**: Primary = *Volatility / Unidirectional Core-Adapter* + Secondary = *Trust Boundary* on OS/IPC/privilege layer.

### 2.3 Counterfactual Scenario Template (Mandatory in Layer 1 A/B)
For every Option A vs Option B decomposition proposal, answer both concretely:
1. **Change Counterfactual**: *"Suppose we add 1 new feature X OR swap external dependency Y: count the touched directories/modules and cross-boundary contracts under A vs B."*
2. **Failure Counterfactual**: *"Suppose component Z throws `NaN`, hangs 30 s, or receives forged input: trace the blast radius under A vs B."*

---

## 3. Layer 2 — Behavioral & Safety Ethos Lens Library & Contradiction Pairs

### 3.1 Curated Engineering Ethos Lenses (Max 2–3 Per Coherent Unit)

| Lens | Code / Structure Invariant (1 Line) | Explicit Non-Goal (Sacrifice) | Concrete Verification Oracle (Static / Executable) |
|---|---|---|---|
| **Fail-Closed Safety** | Any missing precondition, timeout, `NaN`, or parse failure transitions to safe-stop/deny—never silent pass-through. | Sacrifices best-effort availability on ambiguous inputs. | Executable: fault-injection tests (timeout, `NaN`, null/malformed auth, watchdog expiry) assert deny/safe-stop. |
| **Graceful Isolation / Antifragile** | Non-critical subsystem failure degrades locally behind a circuit-breaker/fallback without crashing core workflow. | Sacrifices strict all-or-nothing consistency for peripheral features. | Executable: kill/timeout non-critical dependency; core path returns healthy degraded response (`0` unhandled crash). |
| **Parse, Don't Validate** | Parse untrusted external bytes/strings once at the boundary into validated domain types; internal functions reject raw unvalidated primitives. | Sacrifices quick ad-hoc dict/string passing across internal helpers. | Static + Executable: typecheck (`mypy`/`tsc`/`rustc`) + boundary fuzz tests prove invalid payloads fail before reaching core. |
| **Functional Core, Imperative Shell** | Pure domain logic holds zero I/O, clock, RNG, or OS calls; thin shell injects I/O snapshots and executes returned commands. | Sacrifices inline convenience (`fetch()`/`fs` directly inside handlers). | Static + Unit: core unit suite runs in `<2 s` with `0` network/FS/OS imports (import-lint enforced). |
| **Unix Composability & Minimalism** | Prefer narrow, text/schema-explicit interfaces and stdlib/existing primitives over speculative frameworks or plugin layers. | Sacrifices premature extensibility and enterprise abstraction patterns. | Static: dependency count cap + Drop Test (no single-implementation abstraction layers without an active 2nd caller). |
| **Local-First & User Sovereignty** | Primary state lives in user-owned inspectable local files/DBs; cloud/remote sync is optional, explicit, and revocable. | Sacrifices zero-setup multi-device auto-magic without explicit sync setup. | Executable: offline execution test (`0` outbound calls required for core functions) + readable export/backup check. |
| **Calm Tech & Human Agency** | Surface only actionable anomalies/decisions; never spam notifications, hijack focus, or take silent irreversible actions. | Sacrifices continuous live dashboards and autonomous silent background mutations. | Executable / Target: irreversible actions require explicit confirmation gate; idle/normal runs emit `0` modal interruptions. |
| **Wide Eyes, Narrow Hands** | Expand read-only telemetry, diffs, and diagnostics freely; gate all mutations, actuation, and external sends behind reversible `--dry-run` / explicit approval boundaries. | Sacrifices 1-click unattended auto-remediation on risky targets. | Executable: `--dry-run` produces `0` side effects; mutation paths fail without explicit authorization/confirmation. |
| **Environment Oracle > Plausibility** | Resolve algorithmic, performance, and reliability choices by automated test/sim/benchmark oracles rather than intuitive narratives. | Sacrifices fast subjective sign-off without reproducible benchmarks. | Executable: deterministic benchmark/sim/regression command exits `0` and beats baseline before promotion. |

### 3.2 Contradiction Pairs (Do NOT Mix in the Same Unit Without an Explicit Tie-Breaker)
- **Fail-Closed Safety** ↔ **Graceful Isolation / Antifragile**: Resolve by splitting *safety/authz path* (Fail-Closed) from *peripheral/UI telemetry path* (Graceful Isolation).
- **Unix Minimalism / Co-location** ↔ **Parse-don't-validate / Strict Layering**: Resolve by scoping strict type/layer walls ONLY at untrusted external boundaries, keeping internal code lean.
- **Local-First Sovereignty** ↔ **Centralized Single Source of Truth**: Resolve by declaring an explicit conflict/sync authority per entity.
- **Calm Tech (Low Interrupt)** ↔ **High-Frequency Operator Alerting**: Resolve by classifying alerts into *Safety-Critical (interrupt)* vs *Diagnostic (pull-only log)*.

---

## 4. Layer 3 — `Slop Gate` Rejection Checklist & `docs/ETHOS.md` Template

### 4.1 Hard `Slop Gate` (Reject & Rewrite If Any Check Triggers)
1. **Adjective Smell**: Contains unmeasurable words ("clean", "elegant", "modern", "Zen", "robust", "scalable") without a concrete structural rule.
2. **Free-Lunch Smell**: Claims a benefit without naming a real **Explicit Non-Goal** (what convenience, speed, or flexibility is intentionally given up).
3. **Unfalsifiable Smell**: Cannot name a single static lint/import check, executable test/fault-injection command, or observable diff/metric that fails if a future PR breaks the rule.
4. **Lens Bloat Smell**: More than `3` ethos lenses assigned to the same coherent unit.
5. **Dogma Smell**: Forces a single architectural cut (such as 4-layer) without showing Layer 1 counterfactual comparison.

### 4.2 Compact `docs/ETHOS.md` Template (`<= 80` lines, Written ONLY After User Approval)

```markdown
# Architectural Ethos & Decomposition Contract — <Project>

- **Status**: Locked (<YYYY-MM-DD>, approved by user)
- **Scope**: <project or subsystem>
- **Execution Discipline**: <chosen decomposition style> + fail-fast static/unit/integration verification

## 1. Dominant Forces Snapshot
- **F1 Blast Radius / Timing**: <High|Med|Low> — <1-line evidence>
- **F2 Axis of Change**: <Feature churn | Tech/vendor churn | Mixed> — <1-line evidence>
- **F3 Data-Flow / Determinism**: <High|Med|Low> — <1-line evidence>
- **F4 Ownership / Coordination**: <High|Med|Low> — <1-line evidence>

## 2. Chosen Decomposition Axis (Selected Over Rejected Alternative)
- **Primary Cut**: <e.g., Vertical Slice by user feature>
- **Secondary Hard Constraint**: <e.g., Trust Boundary around auth/crypto>
- **Rejected Alternative & Why**: <1-line summary from counterfactuals>

## 3. Enforceable Ethos Contract (Max 2–3 Lenses Per Unit)

| Scope | Principle | Code / Structure Invariant (1 Line) | Explicit Non-Goal | Verification Oracle (Static / Executable) |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

## 4. Revision Trigger
Re-open this contract ONLY when a Dominant Force flips (e.g., single entrypoint -> multi-entrypoint, `<1,500 LOC` -> God-file, or new safety/authz boundary introduced).
```
