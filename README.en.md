<!-- SPDX-License-Identifier: AGPL-3.0-or-later | Copyright (c) 2026 BlackBuddle -->

<div align="center">

<img src="assets/icon.svg" width="120" height="120" alt="ethos-forge icon">

<h1>ethos-forge</h1>

<p>Standalone, harness-agnostic architectural philosophy, counterfactual A/B decomposition, and hard Slop Gate engine for Claude Code · Codex · Cursor · Antigravity · Gemini CLI</p>

<p>
<a href="#at-a-glance">At a Glance</a> ·
<a href="#first-run-harness-adaptation">Harness Adaptation</a> ·
<a href="#three-layer-pipeline-and-decomposition-axes">Pipeline &amp; Axes</a> ·
<a href="#slop-gate-and-4-column-contract">Slop Gate</a> ·
<a href="#installation">Installation</a> ·
<a href="#code-fingerprint-and-integrity">Integrity</a>
</p>

<p><a href="README.md">한국어</a> · <b>English</b></p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-1f7a68" alt="License: AGPL-3.0"></a>
<a href="SKILL.md"><img src="https://img.shields.io/badge/version-1.1.0-1f7a68" alt="Version 1.1.0"></a>
<a href="#at-a-glance"><img src="https://img.shields.io/badge/always--on-0%20B-1f7a68" alt="0 B always-on"></a>
<a href="#installation"><img src="https://img.shields.io/badge/standalone-harness--agnostic-1f7a68" alt="Standalone harness-agnostic"></a>
<a href="MANIFEST.sha256"><img src="https://img.shields.io/badge/integrity-SHA--256-1f7a68" alt="SHA-256 Manifest"></a>
<a href="https://www.threads.com/@kimkyuho_98"><img src="https://img.shields.io/badge/follow-%40kimkyuho__98-000000?logo=threads&amp;logoColor=white" alt="Threads @kimkyuho_98"></a>
<a href="https://github.com/sponsors/BlackBuddle"><img src="https://img.shields.io/badge/sponsor-BlackBuddle-1f7a68?logo=githubsponsors&amp;logoColor=white" alt="GitHub Sponsors"></a>
</p>

</div>

`/ethos-forge` is a **zero-dependency, standalone** skill that eliminates two opposite failure modes in AI-assisted architecture: **abstract slogan slop** (*"clean, scalable, elegant"*) and **single-cut dogma** (*"always 4-layer"* or *"always split by boundary"*). It compiles system purpose and failure costs into **enforceable invariants, explicit non-goals, and failing static/executable oracles**, using **`0 B`** of always-on context (`disable-model-invocation: true`).

> [!TIP]
> If this skill helps sharpen your architecture boundaries, leaving a **⭐ Star** in the top right is much appreciated.

## At a Glance

- **Zero External Harness Dependencies (Drop-In Standalone)**: Works immediately after `git clone` in any agent setup with zero private scripts or fixed directories. Automatically discovers whichever orientation docs already exist (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `README.md`, `docs/ARCHITECTURE.md`, `docs/adr/`).
- **Optional First-Run Harness Adaptation**: On first invocation, asks whether to inspect your current harness using your active model and generate a local gitignored `harness-profile.md` overlay tailored to your workflow—or run in generic standalone mode.
- **Mandatory `SKIP` Guard**: Immediately skips 1–2 file bugfixes, copy/config tweaks, and routine feature additions inside an already healthy architecture.
- **Four Dominant Forces Diagnosis (`Layer 0`)**: Scores Blast Radius & Timing (`F1`), Axis of Change (`F2`), Data-Flow & Determinism (`F3`), and Parallel Ownership (`F4`) from real repository evidence (`git log`, directory layout, boundary code).
- **Non-Dogmatic 5-Axis Decomposition + Counterfactual A/B (`Layer 1`)**: Never dictates a single cut unilaterally. Compares **Option A vs Option B** with concrete **Change Counterfactuals** and **Failure Counterfactuals**.
- **Bounded Ethos Lenses & Contradiction Check (`Layer 2`)**: Caps each coherent unit at `2–3` orthogonal lenses and blocks mixing **Contradiction Pairs** (e.g., *Fail-Closed* vs *Graceful Degradation*) without an explicit tie-breaker.
- **Hard `Slop Gate` & User Approval Lock (`Layer 3`)**: Rejects any statement lacking an Explicit Non-Goal or a concrete failing static/executable oracle, then compiles approved rules into a compact `docs/ETHOS.md` (`<= 80` lines) only after user confirmation.
- **Selective-Read Token Discipline**: Lists headings in `references/ethos-catalog.md` and reads only the needed section slice.

## First-Run Harness Adaptation

On the first run of `/ethos-forge`, it asks one quick question before starting the architecture framing:

1. **`[1] Optimize for my harness now`**: Uses your own active model to inspect your environment in read-only mode (agent platform, shell, existing guideline/ADR/spec files, lint/test commands, preferred language), shows a preview, and writes a local gitignored **`harness-profile.md`** inside the skill folder.
2. **`[2] Use generic standalone mode`**: Writes a minimal `mode: standalone` profile so future runs never prompt again.

- Upstream `SKILL.md` and `references/` remain unmodified, so `git pull` stays conflict-free and `verify_manifest.py --verify` continues to pass.
- Run `/ethos-forge --setup` anytime to refresh your local harness profile.

## Three-Layer Pipeline and Decomposition Axes

```mermaid
flowchart TD
    S["Invoke (/ethos-forge)"] --> O{"First run / harness-profile.md?"}
    O -->|"Missing (1-time choice)"| AD["Adapt to local harness or save standalone mode"]
    O -->|"Present"| G{"Scope & SKIP Guard"}
    AD --> G
    G -->|"1-2 files / Routine"| SK["SKIP → Direct Execution"]
    G -->|"Greenfield / Overhaul / Coupling"| L0["Layer 0: 4 Dominant Forces (F1-F4)"]
    L0 --> L1["Layer 1: 5 Decomposition Axes + Change/Failure Counterfactual A/B"]
    L1 --> L2["Layer 2: 2-3 Orthogonal Lenses + Contradiction Check"]
    L2 --> L3["Layer 3: Hard Slop Gate → 4-Column Contract"]
    L3 --> U{"User Approval Gate"}
    U -->|"Approved"| W["Lock docs/ETHOS.md (<=80 lines)"]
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

`Layer 3`'s `Slop Gate` rejects and rewrites any statement showing **Adjective Smell**, **Free-Lunch Smell** (missing Explicit Non-Goal), **Unfalsifiable Smell** (missing static/executable oracle), **Lens Bloat (`>3`)**, or **Dogma Smell** (no counterfactual A/B). Surviving decisions compile into a 4-column contract:

| Principle / Cut | Code & Structure Invariant (1 Line) | Explicit Non-Goal (What We Sacrifice) | Verification Oracle (Static / Executable) |
|---|---|---|---|
| *(e.g.) Trust Boundary + Fail-Closed* | Every external input/auth path fails closed (`deny`) on parse error or timeout—never silent pass-through | Sacrifices best-effort availability on ambiguous inputs | Executable: fault-injection tests (timeout, `NaN`, forged payload) assert `deny` |

## Installation

Clone into your agent's skills directory—zero manual configuration required.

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

### Other Agents (Cursor · Gemini CLI · Custom Harnesses)

Clone into your project or global skills folder and register [`SKILL.md`](SKILL.md).

## Requirements

| Component | Requirement |
|---|---|
| Skill execution (`/ethos-forge`) | Any markdown-skill coding agent (Claude Code, Codex, Cursor, Antigravity, Gemini CLI) |
| Integrity verification (`verify_manifest.py`) | Python 3.11+ (standard library only) |

## Quick Start

```text
/ethos-forge Frame module decomposition and trust boundaries for a new multi-agent CLI
/ethos-forge Decouple ROS 2 control core from desktop operator console
/ethos-forge Evaluate Vertical Slice vs layered architecture counterfactuals for an existing service
/ethos-forge --setup   # Re-run local harness adaptation (harness-profile.md)
```

## Repository Structure

| File | Purpose |
|---|---|
| [`assets/icon.svg`](assets/icon.svg) | Repository vector icon (`128×128`) |
| [`SKILL.md`](SKILL.md) | First-run harness adaptation, `SKIP` guard, 3-layer pipeline, `Slop Gate`, 4-column contract |
| [`references/ethos-catalog.md`](references/ethos-catalog.md) | 4-Force rubric, 5-axis matrix, 9 engineering ethos lenses, contradiction pairs, `Slop Gate` checklist, `docs/ETHOS.md` template |
| [`README.md`](README.md) | Korean documentation |
| [`README.en.md`](README.en.md) | English documentation |
| [`verify_manifest.py`](verify_manifest.py) | SHA-256 manifest generator (`--write`) and verifier (`--verify`) (auto-skips local `harness-profile.md`) |
| [`MANIFEST.sha256`](MANIFEST.sha256) | Full-repository SHA-256 code-fingerprint manifest |
| [`LICENSE`](LICENSE) | GNU Affero General Public License v3.0 (`AGPL-3.0-or-later`) |

## Code Fingerprint and Integrity

Every distributed file carries `SPDX-License-Identifier: AGPL-3.0-or-later` and is checksummed in `MANIFEST.sha256`. Cross-platform line endings are pinned via `.gitattributes` (`* text=auto eol=lf`), and local `harness-profile.md` overlays are excluded automatically.

```bash
python verify_manifest.py --verify
```

Expected output: `MANIFEST_OK repo=BlackBuddle/ethos-forge files=...` with exit code `0`.

## Related Standalone Skill (Optional)

- **[theory-forge](https://github.com/BlackBuddle/theory-forge)**: Standalone first-principles theory discovery and multi-seed falsification skill for breaking algorithmic, control, signal, and systems ceilings.

## Sponsor and License

- **Sponsor**: If this skill helps your workflow, you can support ongoing development via [GitHub Sponsors](https://github.com/sponsors/BlackBuddle).
- **License**: Copyright (c) 2026 BlackBuddle. Licensed under **GNU AGPL-3.0-or-later** ([LICENSE](LICENSE)). If you distribute a modified version or provide it as a network service, you must release the full source under the same license and preserve copyright and SPDX notices.
