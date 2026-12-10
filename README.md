<!-- SPDX-License-Identifier: AGPL-3.0-or-later | Copyright (c) 2026 BlackBuddle -->

<div align="center">

<img src="assets/icon.svg" width="120" height="120" alt="ethos-forge 아이콘">

<h1>ethos-forge</h1>

<p>비독단적 분해 철학·반사실 A/B·하드 Slop Gate로 검증 가능한 아키텍처 계약을 컴파일하는 독립형 AI 코딩 스킬 (Claude Code · Codex · Cursor · Antigravity · Gemini CLI)</p>

<p>
<a href="#한눈에-보기">한눈에 보기</a> ·
<a href="#최초-실행-시-내-하네스-자동-최적화">하네스 최적화</a> ·
<a href="#3계층-파이프라인과-5대-분해-축">3계층 · 분해 축</a> ·
<a href="#slop-gate와-4열-계약표">Slop Gate</a> ·
<a href="#설치">설치</a> ·
<a href="#코드-지문-및-무결성-검증">코드 지문</a>
</p>

<p><b>한국어</b> · <a href="README.en.md">English</a></p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-1f7a68" alt="License: AGPL-3.0"></a>
<a href="SKILL.md"><img src="https://img.shields.io/badge/version-1.1.0-1f7a68" alt="Version 1.1.0"></a>
<a href="#한눈에-보기"><img src="https://img.shields.io/badge/always--on-0%20B-1f7a68" alt="0 B always-on"></a>
<a href="#설치"><img src="https://img.shields.io/badge/standalone-harness--agnostic-1f7a68" alt="Standalone harness-agnostic"></a>
<a href="MANIFEST.sha256"><img src="https://img.shields.io/badge/integrity-SHA--256-1f7a68" alt="SHA-256 Manifest"></a>
<a href="https://www.threads.com/@kimkyuho_98"><img src="https://img.shields.io/badge/follow-%40kimkyuho__98-000000?logo=threads&amp;logoColor=white" alt="Threads @kimkyuho_98"></a>
<a href="https://github.com/sponsors/BlackBuddle"><img src="https://img.shields.io/badge/sponsor-BlackBuddle-1f7a68?logo=githubsponsors&amp;logoColor=white" alt="GitHub Sponsors"></a>
</p>

</div>

`/ethos-forge`는 아키텍처 설계에서 흔히 나타나는 두 가지 함정—**추상적인 미사여구("깔끔한·유연한·견고한 구조")**와 **단일 분할 교조("무조건 4계층" 또는 "무조건 경계 분리")**—을 동시에 제거하는 **완전 독립형(Zero-Dependency)** 스킬입니다. 시스템의 목적과 장애 비용을 **불변식(Invariant) · 명시적 비목표(Non-Goal) · 자동 실패 오라클(정적 린트 / 실행 테스트)**로 컴파일하며, `disable-model-invocation: true`로 상시 컨텍스트 **`0 B`**를 유지합니다.

> [!TIP]
> 아키텍처 기준을 세우는 데 도움이 된다면 우측 상단 **⭐ Star**를 남겨 주시면 큰 힘이 됩니다.

## 한눈에 보기

- **외부 하네스 의존성 0개 (Drop-In Standalone)**: 특정 에이전트·개인 디렉터리·별도 오케스트레이터 없이 `git clone` 직후 바로 동작하며, 프로젝트에 이미 있는 문서(`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `README.md`, `docs/ARCHITECTURE.md`, `docs/adr/`)를 자동 탐색합니다.
- **최초 실행 시 내 하네스 맞춤형 최적화(선택)**: 처음 호출할 때 현재 사용 중인 하네스와 모델로 로컬 오버레이(`harness-profile.md`, gitignored)를 생성해 본인 워크플로우에 딱 맞게 최적화할지 묻습니다.
- **과설계 차단 `SKIP` 가드**: 1~2파일 버그 수정, 문구·설정 변경, 이미 건강한 구조 내부의 일상 기능 추가는 즉시 `SKIP`하고 경량 경로로 넘깁니다.
- **4대 지배력 진단 (`Layer 0`)**: 피해 범위·시점(`F1`), 변경 축(`F2`), 데이터 흐름·결정성(`F3`), 병렬 소유권(`F4`)을 저장소 실측 근거(`git log`, 디렉터리, 경계 코드)로 판정합니다.
- **비독단적 5대 분해 철학 + 반사실 A/B (`Layer 1`)**: 단일 분해 축을 강요하지 않고 **Option A vs Option B**를 **변경 반사실(Change Counterfactual)**과 **장애 반사실(Failure Counterfactual)**로 비교합니다.
- **직교 렌즈 상한 & 모순 쌍 검증 (`Layer 2`)**: 응집 단위당 `2~3`개 직교 렌즈만 선정하고, *Fail-Closed* ↔ *Graceful Degradation* 같은 상충 원칙의 무분별한 혼합을 차단합니다.
- **하드 `Slop Gate` & 사용자 승인 고정 (`Layer 3`)**: 비목표나 정적/실행 오라클이 없는 선언을 자동 기각한 뒤 4열 계약표로 컴파일하여 사용자 승인 후에만 `docs/ETHOS.md`(`<= 80`줄)에 기록합니다.
- **선택적 읽기(Selective-Read)**: `references/ethos-catalog.md`를 통째로 읽지 않고 필요한 절만 슬라이스 열람합니다.

## 최초 실행 시 내 하네스 자동 최적화

설치 후 `/ethos-forge`를 처음 실행하면 본 작업에 앞서 1회만 확인합니다.

1. **`[1] 내 하네스에 맞춰 최적화`**: 현재 실행 중인 사용자 본인의 모델이 작업 환경(에이전트 플랫폼, 셸, 기존 지침·ADR·스펙 문서, 테스트/린트 명령, 선호 언어)을 읽기 전용으로 탐색하고, 사용자 확인을 거쳐 스킬 폴더 내 **`harness-profile.md`**(gitignored)를 생성합니다.
2. **`[2] 범용 독립 모드로 사용`**: 최적화 없이 `mode: standalone`만 기록해 이후 재질문 없이 바로 실행합니다.

- 원본 `SKILL.md`와 `references/`는 수정하지 않으므로 `git pull` 충돌이 없고 `verify_manifest.py --verify` 무결성 검증도 그대로 통과합니다.
- 나중에 환경이 바뀌면 `/ethos-forge --setup`으로 언제든 다시 최적화할 수 있습니다.

## 3계층 파이프라인과 5대 분해 축

```mermaid
flowchart TD
    S["호출 (/ethos-forge)"] --> O{"최초 실행 / harness-profile.md?"}
    O -->|"없음 (1회 선택)"| AD["내 하네스 최적화 or 범용 모드 저장"]
    O -->|"있음"| G{"Scope & SKIP Guard"}
    AD --> G
    G -->|"1~2파일·일상 기능"| SK["SKIP → 직접 구현"]
    G -->|"신규·구조 전환·대규모 리팩터링"| L0["Layer 0: 4대 지배력 진단 (F1~F4)"]
    L0 --> L1["Layer 1: 5대 분해 축 + 변경/장애 반사실 A/B"]
    L1 --> L2["Layer 2: 단위당 2~3 직교 렌즈 + 모순 쌍 점검"]
    L2 --> L3["Layer 3: Hard Slop Gate → 4열 집행 계약표"]
    L3 --> U{"사용자 승인 게이트"}
    U -->|"승인"| W["docs/ETHOS.md (<=80줄) 고정"]
```

### 5대 분해 철학 매트릭스

| 분해 축 | 핵심 기준 | 강점 영역 | 오적용 시 실패 모드 |
|---|---|---|---|
| **1. Vertical Slice (기능별)** | 종단 사용자 시나리오 응집 | 독립 기능 추가·삭제가 잦은 앱·SaaS | 보안·인가 규칙 중복 및 슬라이스 간 스파게티 import |
| **2. Volatility / Module (Parnas)** | 변동 가능성이 큰 외부 기술 은닉 | 드라이버·프로토콜·LLM 교체, 다중 진입점(GUI+CLI) | 작은 기능 1개에 폴더 5개를 건드리는 산탄총 수정 |
| **3. Trust · Failure · Timing Boundary** | 보안 권한, 피해 반경, 실시간 `Hz` 격리 | 로봇 구동, 암호·인증, 결제·외부 전송 | 저위험 로직까지 과도한 IPC·직렬화 지연 유발 |
| **4. Data-Oriented / Pipeline** | 순수 데이터 변환과 결정론적 상태 전이 | 신호처리, 제어 루프, 파서, 컴파일러, 배치 ETL | 비정형 상태 UI·예외적 업무 흐름에 부자연스러움 |
| **5. Co-location / Minimalism** | 간접화·인지 부하 최소화 | `< 1,500 LOC` 단일 목적 CLI·스크립트·프로토타입 | 규모 초과 시 테스트 불가한 거대 파일화 |

*(복합 시스템은 `주 분해 축 1개 + 2차 강제 제약 1개`의 계층 하이브리드로 조합합니다.)*

## Slop Gate와 4열 계약표

`Layer 3`의 `Slop Gate`는 **① 형용사 남발(Adjective Smell), ② 공짜 점심(비목표 누락), ③ 반증 불가(정적/실행 오라클 누락), ④ 렌즈 과다(`>3`), ⑤ 교조적 분할(반사실 A/B 누락)** 중 하나라도 걸리면 즉시 기각·재작성합니다. 통과한 결정은 아래 4열 표로 컴파일됩니다.

| 원칙 / 분할 축 | 코드 · 구조 불변식 (1줄) | 명시적 비목표 (포기하는 것) | 검증 오라클 (정적 / 실행) |
|---|---|---|---|
| *(예) Trust Boundary + Fail-Closed* | 모든 외부 입력·권한 경로는 경계 파싱 실패 시 즉시 거부(`deny`)하며 기본 통과 금지 | 모호한 입력에 대한 최선형(best-effort) 가용성 포기 | 실행 테스트: 타임아웃·`NaN`·변조 페이로드 장애 주입 테스트가 `deny` 단언 |

## 설치

어느 AI 코딩 에이전트에서나 아래처럼 스킬 디렉터리에 클론하면 추가 설정 없이 바로 동작합니다.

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

### 기타 에이전트 (Cursor · Gemini CLI 등)

저장소를 프로젝트 또는 전역 스킬 폴더에 클론한 뒤 [`SKILL.md`](SKILL.md)를 스킬/규칙으로 등록합니다.

## 요구 사항

| 항목 | 필요 조건 |
|---|---|
| 스킬 실행 (`/ethos-forge`) | Claude Code, Codex, Cursor, Antigravity, Gemini CLI 등 마크다운 스킬 지원 에이전트 |
| 코드 지문 검증 (`verify_manifest.py`) | Python 3.11 이상 (표준 라이브러리만 사용) |

## 빠른 시작

```text
/ethos-forge 신규 멀티에이전트 CLI의 핵심 모듈 분해 및 신뢰 경계 계약 수립
/ethos-forge ROS 2 제어 코어와 데스크톱 콘솔 간 결합 해체 및 실시간 경계 재설계
/ethos-forge 기존 백엔드 서비스의 수직 슬라이스 vs 계층 분리 반사실(A/B) 검토
/ethos-forge --setup   # 로컬 하네스 최적화 프로필(harness-profile.md) 재설정
```

## 저장소 구조

| 파일 | 역할 |
|---|---|
| [`assets/icon.svg`](assets/icon.svg) | 저장소 벡터 아이콘 (`128×128`) |
| [`SKILL.md`](SKILL.md) | 최초 실행 하네스 최적화 온보딩, `SKIP` 가드, 3계층 파이프라인, `Slop Gate`, 4열 계약표 규약 |
| [`references/ethos-catalog.md`](references/ethos-catalog.md) | 4대 지배력 루브릭, 5대 분해 매트릭스, 9종 행동·안전 렌즈, 모순 쌍, `Slop Gate` 체크리스트, `docs/ETHOS.md` 템플릿 |
| [`README.md`](README.md) | 한국어 문서 |
| [`README.en.md`](README.en.md) | 영문 문서 (English documentation) |
| [`verify_manifest.py`](verify_manifest.py) | `MANIFEST.sha256` 생성(`--write`) 및 무결성 검증(`--verify`) 도구 (`harness-profile.md` 자동 제외) |
| [`MANIFEST.sha256`](MANIFEST.sha256) | 전 파일 SHA-256 코드 지문 매니페스트 |
| [`LICENSE`](LICENSE) | GNU Affero General Public License v3.0 (`AGPL-3.0-or-later`) |

## 코드 지문 및 무결성 검증

모든 배포 파일은 `SPDX-License-Identifier: AGPL-3.0-or-later` 헤더와 `MANIFEST.sha256` SHA-256 해시로 무결성을 보장하며, `.gitattributes`(`* text=auto eol=lf`)로 OS 간 줄바꿈 해시 변조를 방지합니다. 사용자별 `harness-profile.md`는 로컬 전용 오버레이로 자동 제외됩니다.

```bash
python verify_manifest.py --verify
```

정상 검증 시 `MANIFEST_OK repo=BlackBuddle/ethos-forge files=...`와 함께 종료 코드 `0`을 반환합니다.

## 관련 독립 스킬 (선택)

- **[theory-forge](https://github.com/BlackBuddle/theory-forge)**: 알고리즘·제어·신호·시스템 병목을 이론적 한계와 다중 시드 반증 엔진으로 돌파할 때 독립적으로 활용할 수 있습니다.

## 후원 및 라이선스

- **후원**: 이 스킬이 워크플로우에 도움이 된다면 [GitHub Sponsors](https://github.com/sponsors/BlackBuddle)로 후원을 남길 수 있습니다.
- **라이선스**: Copyright (c) 2026 BlackBuddle. 본 저장소는 **GNU AGPL-3.0-or-later** ([LICENSE](LICENSE))를 따릅니다. 수정본을 배포하거나 네트워크 서비스로 제공할 때는 전체 소스 코드를 동일 라이선스로 공개해야 하며, 원저작자 표시와 SPDX 헤더를 유지해야 합니다.
