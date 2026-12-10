<!-- SPDX-License-Identifier: AGPL-3.0-or-later | Copyright (c) 2026 BlackBuddle -->

<div align="center">

<img src="assets/icon.svg" width="120" height="120" alt="ethos-forge icon">

<h1>ethos-forge</h1>

<p>Non-dogmatic architectural philosophy, counterfactual A/B decomposition, and hard Slop Gate engine for Claude Code · Codex · Antigravity</p>

<p>
<a href="#at-a-glance">At a Glance</a> ·
<a href="#three-layer-pipeline-and-decomposition-axes">Pipeline &amp; Axes</a> ·
<a href="#slop-gate-and-4-column-contract">Slop Gate</a> ·
<a href="#installation">Installation</a> ·
<a href="#quick-start">Quick Start</a> ·
<a href="#code-fingerprint-and-integrity">Integrity</a>
</p>

<p><a href="README.md">한국어</a> · <b>English</b></p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-1f7a68" alt="License: AGPL-3.0"></a>
<a href="SKILL.md"><img src="https://img.shields.io/badge/version-1.0.0-1f7a68" alt="Version 1.0.0"></a>
<a href="#at-a-glance"><img src="https://img.shields.io/badge/always--on-0%20B-1f7a68" alt="0 B always-on"></a>
<a href="#installation"><img src="https://img.shields.io/badge/Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Antigravity-skill-1f7a68" alt="Claude Code, Codex, Antigravity skill"></a>
<a href="MANIFEST.sha256"><img src="https://img.shields.io/badge/integrity-SHA--256-1f7a68" alt="SHA-256 Manifest"></a>
<a href="https://www.threads.com/@kimkyuho_98"><img src="https://img.shields.io/badge/follow-%40kimkyuho__98-000000?logo=threads&amp;logoColor=white" alt="Threads @kimkyuho_98"></a>
<a href="https://github.com/sponsors/BlackBuddle"><img src="https://img.shields.io/badge/sponsor-BlackBuddle-1f7a68?logo=githubsponsors&amp;logoColor=white" alt="GitHub Sponsors"></a>
</p>

</div>

`/ethos-forge` eliminates two opposite failure modes in AI-assisted architecture: **abstract slogan slop** (*"clean, scalable, elegant"*) and **single-cut dogma** (*"always 4-layer"* or *"always split by boundary"*). It compiles system purpose and failure costs into **enforceable invariants, explicit non-goals, and failing `T0`/`E2` oracles**, using **`0 B`** of always-on context (`disable-model-invocation: true`).

> If this skill helps sharpen your architecture boundaries, leaving a **Star** is much appreciated.

## At a Glance

- **Mandatory `SKIP` Guard**: Immediately skips 1–2 file bugfixes, copy/config tweaks, and routine feature additions inside an already healthy architecture. Activates only at high-leverage, hard-to-reverse architectural junctures (`T2-Design`).
- **Four Dominant Forces Diagnosis (`Layer 0`)**: Scores Blast Radius & Timing (`F1`), Axis of Change (`F2`), Data-Flow & Determinism (`F3`), and Parallel Ownership (`F4`) from real repository evidence (`git log`, directory layout, boundary code).
- **Non-Dogmatic 5-Axis Decomposition + Counterfactual A/B (`Layer 1`)**: Never dictates a single cut unilaterally. Compares **Option A vs Option B** with concrete **Change Counterfactuals** and **Failure Counterfactuals**.
- **Bounded Ethos Lenses & Contradiction Check (`Layer 2`)**: Caps each coherent unit at `2–3` orthogonal lenses and blocks mixing **Contradiction Pairs** (e.g., *Fail-Closed* vs *Graceful Degradation*) without an explicit tie-breaker.
- **Hard `Slop Gate` & `NEEDS_USER` Lock (`Layer 3`)**: Rejects any statement lacking an Explicit Non-Goal or a concrete failing `T0`/`E2` oracle, then compiles approved rules into a compact `docs/ETHOS.md` (`<= 80` lines) only after user confirmation.
- **Selective-Read Token Discipline**: Inspects `references/ethos-catalog.md` headings via `rg -n "^## |^### "` and reads only the needed section slice.

## Three-Layer Pipeline and Decomposition Axes

```mermaid
flowchart TD
    S["Invoke (/ethos-forge)"] --> G{"Scope & SKIP Guard"}
    G -->|"1-2 files / Routine"| SK["SKIP → Direct Execution"]
    G -->|"Greenfield / Overhaul / T2-Design"| L0["Layer 0: 4 Dominant Forces (F1-F4)"]
    L0 --> L1["Layer 1: 5 Decomposition Axes + Change/Failure Counterfactual A/B"]
    L1 --> L2["Layer 2: 2-3 Orthogonal Lenses + Contradiction Check"]
    L2 --> L3["Layer 3: Hard Slop Gate → 4-Column Contract"]
    L3 --> U{"STATUS: NEEDS_USER Approval"}
    U -->|"Approved"| W["Lock docs/ETHOS.md (<=80 lines) & Handoff"]
```

### Five Decomposition Philosophies

| Decomposition Axis | Primary Criterion | Excels When | Failure Mode When Misapplied |
|---|---|---|---|
| **1. Vertical Slice (Feature-Based)** | End-to-end user scenario cohesion | Frequent addition/removal of independent features (apps, SaaS) | Duplicated security/authz rules and cross-slice spaghetti imports |
| **2. Volatility / Module (Parnas)** | Information hiding behind volatile tech/vendors | Swapping drivers, protocols, LLM backends, multi-entrypoint apps | Shotgun surgery touching 5 folders for 1 small feature |
| **3. Trust, Failure & Timing Boundary** | Security privilege, blast radius, real-time `Hz` isolation | Robotics actuation, crypto/auth, payments, external sends | Excessive IPC/serialization latency on low-risk code |
| **4. Data-Oriented / Pipeline** | Pure data transforms and deterministic state transitions | Signal processing, control loops, parsers, compilers, batch ETL | Awkward fit for irregular stateful UI or ad-hoc workflows |
| **5. Co-location / Minimalism** | Minimum indirection and cognitive load | `< 1,500 LOC` single-purpose CLIs, scripts, prototypes | Untestable God-file once scale or entrypoints grow |

*(Complex multi-domain systems combine `1 primary cut + 1 secondary hard constraint` as a hierarchical hybrid.)*

## Slop Gate and 4-Column Contract

`Layer 3`'s `Slop Gate` rejects and rewrites any statement showing **Adjective Smell**, **Free-Lunch Smell** (missing Explicit Non-Goal), **Unfalsifiable Smell** (missing `T0`/`E2` oracle), **Lens Bloat (`>3`)**, or **Dogma Smell** (no counterfactual A/B). Surviving decisions compile into a 4-column contract:

| Principle / Cut | Code & Structure Invariant (1 Line) | Explicit Non-Goal (What We Sacrifice) | Verification Oracle (`T0` / `E2`) |
|---|---|---|---|
| *(e.g.) Trust Boundary + Fail-Closed* | Every external input/auth path fails closed (`deny`) on parse error or timeout—never silent pass-through | Sacrifices best-effort availability on ambiguous inputs | `E2`: fault-injection tests (timeout, `NaN`, forged payload) assert `deny` |

## Installation

### Claude Code

```bash
git clone https://github.com/BlackBuddle/ethos-forge.git ~/.claude/skills/ethos-forge
```

### Codex

```bash
git clone https://github.com/BlackBuddle/ethos-forge.git ~/.codex/skills/ethos-forge
```

### Antigravity

```bash
git clone https://github.com/BlackBuddle/ethos-forge.git ~/.gemini/config/skills/ethos-forge
```

### Optional Placeholders

- `<SKILL_DIR>`: Installed path of `ethos-forge` (referenced in `SKILL.md`)
- `<AI_WIKI_DIR>/_meta/{worldview,arch-principles}.md`: Owner worldview and engineering principles baseline (optional)

## Requirements

| Component | Requirement |
|---|---|
| Skill execution (`/ethos-forge`) | Claude Code, Codex, or Antigravity (`rg` recommended) |
| Integrity verification (`verify_manifest.py`) | Python 3.11+ (standard library only) |

## Quick Start

```text
/ethos-forge Frame module decomposition and trust boundaries for a new multi-agent CLI harness
/ethos-forge Decouple ROS 2 control core from desktop operator console
/ethos-forge Evaluate Vertical Slice vs 4-Layer counterfactuals for an existing backend service
```

## Repository Structure

| File | Purpose |
|---|---|
| [`assets/icon.svg`](assets/icon.svg) | Repository vector icon (`128×128`) |
| [`SKILL.md`](SKILL.md) | `SKIP` guard, 3-layer pipeline, `Slop Gate`, 4-column contract, and approval handoff |
| [`references/ethos-catalog.md`](references/ethos-catalog.md) | 4-Force rubric, 5-axis matrix, 9 engineering ethos lenses, contradiction pairs, `Slop Gate` checklist, `docs/ETHOS.md` template |
| [`README.md`](README.md) | Korean documentation |
| [`README.en.md`](README.en.md) | English documentation |
| [`verify_manifest.py`](verify_manifest.py) | SHA-256 manifest generator (`--write`) and verifier (`--verify`) |
| [`MANIFEST.sha256`](MANIFEST.sha256) | Full-repository SHA-256 code-fingerprint manifest |
| [`LICENSE`](LICENSE) | GNU Affero General Public License v3.0 (`AGPL-3.0-or-later`) |

## Code Fingerprint and Integrity

Every file carries `SPDX-License-Identifier: AGPL-3.0-or-later` and is checksummed in `MANIFEST.sha256`. Cross-platform line endings are pinned via `.gitattributes` (`* text=auto eol=lf`).

```bash
python verify_manifest.py --verify
```

Expected output: `MANIFEST_OK repo=BlackBuddle/ethos-forge files=...` with exit code `0`.

## Sponsor and License

- **Sponsor**: If this skill helps your workflow, you can support ongoing development via [GitHub Sponsors](https://github.com/sponsors/BlackBuddle).
- **License**: Copyright (c) 2026 BlackBuddle. Licensed under **GNU AGPL-3.0-or-later** ([LICENSE](LICENSE)). If you distribute a modified version or provide it as a network service, you must release the full source under the same license and preserve copyright and SPDX notices.
