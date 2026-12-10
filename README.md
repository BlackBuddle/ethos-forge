<!-- SPDX-License-Identifier: AGPL-3.0-or-later | Copyright (c) 2026 BlackBuddle -->

# `/ethos-forge` — 비독단적 아키텍처 철학·분해 프레임 및 `Slop Gate` 엔진

시스템의 목적, 장애 비용, 공학적 철학을 추상적인 표어("깔끔한 코드", "유연한 구조")가 아니라 **검증 가능한 아키텍처 불변식(Invariant), 명시적 비목표(Non-Goal), 자동 실패 오라클(`T0`/`E2`)**으로 컴파일하는 온디맨드(`disable-model-invocation: true`, 상시 컨텍스트 `0 B`) 에이전트 스킬입니다.

## 핵심 특징

- **과설계 차단 `SKIP` 가드**: 1~2파일 버그 수정, 문구·설정 변경, 이미 건강한 구조 내부의 일상 기능 추가는 즉시 `SKIP`하고 경량 경로로 넘깁니다. 신규 프로젝트, 대형 리팩토링, 경계 누수 해체(`T2-Design`)에서만 발동합니다.
- **비독단적 5대 분해 철학 + 반사실 A/B (`Layer 1`)**: 4계층 아키텍처나 경계별 분리를 무조건 강요하지 않습니다. **① 수직 슬라이스(기능별), ② Parnas 변동성/모듈, ③ 신뢰·장애·실시간 경계, ④ 데이터 지향 파이프라인, ⑤ 비분할(Co-location)** 5축(또는 주축 + 2차 강제 제약 하이브리드) 중 **Option A vs Option B**를 **변경 반사실(Change Counterfactual)**과 **장애 반사실(Failure Counterfactual)**로 대조합니다.
- **직교 행동·안전 렌즈 상한 (`Layer 2`)**: 단일 응집 단위당 최대 `2~3`개의 직교 렌즈만 선정하고, 상호 충돌하는 **모순 쌍(Contradiction Pairs)**(예: *Fail-Closed* ↔ *Graceful Degradation*, *Unix 미니멀리즘* ↔ *중첩 타입 래핑*)의 무분별한 혼합을 차단합니다.
- **하드 `Slop Gate` (`Layer 3`)**: 모호한 형용사(Adjective Smell), 공짜 점심 주장(Free-Lunch Smell — 비목표 누락), 반증 불가 선언(Unfalsifiable Smell — `T0`/`E2` 오라클 누락), 렌즈 비대화(`>3`)를 자동 기각하고 **4열 집행 계약표**로 컴파일한 뒤 `STATUS: NEEDS_USER` 승인 후에만 `docs/ETHOS.md`(`<= 80`줄)에 고정합니다.
- **선택적 읽기(Selective-Read) 토큰 절감**: `references/ethos-catalog.md`를 통째로 읽지 않고 `rg -n "^## |^### "`로 필요한 절만 슬라이스 열람합니다.

## 3계층 파이프라인

```mermaid
flowchart TD
    S["호출 (/ethos-forge)"] --> G{"Scope & SKIP Guard"}
    G -->|"1~2파일·일상 기능"| SK["SKIP → 경량 실행"]
    G -->|"신규·구조 전환·T2-Design"| L0["Layer 0: 4대 지배력 진단 (F1~F4)"]
    L0 --> L1["Layer 1: 5대 분해 철학 + 변경/장애 반사실 A/B"]
    L1 --> L2["Layer 2: 단위당 2~3 직교 렌즈 + 모순 쌍 점검"]
    L2 --> L3["Layer 3: Hard Slop Gate → 4열 계약표 컴파일"]
    L3 --> U{"STATUS: NEEDS_USER 승인"}
    U -->|"승인"| W["docs/ETHOS.md (<=80줄) 고정 및 하위 스킬 인계"]
```

## 저장소 구조

| 파일 | 설명 |
|---|---|
| `SKILL.md` | `SKIP` 가드, 3계층 파이프라인, `Slop Gate` 규칙, 4열 계약표 형식 및 승인/인계 규약 |
| `references/ethos-catalog.md` | 4대 지배력 루브릭, 5대 분해 매트릭스·하이브리드 패턴, 9종 행동·안전 렌즈, 모순 쌍, `Slop Gate` 체크리스트, `docs/ETHOS.md` 템플릿 |
| `verify_manifest.py` | `MANIFEST.sha256` 생성(`--write`) 및 무결성 검증(`--verify`) 스크립트 (Python 3 표준 라이브러리) |
| `MANIFEST.sha256` | 전 파일 SHA-256 코드 지문 매니페스트 |
| `LICENSE` | GNU Affero General Public License v3.0 (`AGPL-3.0-or-later`) |

## 설치 및 설정

1. 사용 중인 에이전트의 스킬 폴더에 본 저장소를 복사하거나 클론합니다.
   - 예: `<AGENT_SKILLS_DIR>/ethos-forge/`
2. `SKILL.md`의 `<SKILL_DIR>`를 실제 설치 경로로 지정하고, 소유자 철학 기준선 파일이 있다면 `<AI_WIKI_DIR>/_meta/{worldview,arch-principles}.md`를 연결합니다(선택).

## 사용 예시

```text
/ethos-forge 신규 멀티에이전트 CLI 하네스 핵심 모듈 분해 및 안전 계약 수립
/ethos-forge ROS 2 제어 코어와 GUI 콘솔 간 결합 해체 및 경계 재설계
/ethos-forge 기존 모놀리스 서버의 수직 슬라이스 vs 4계층 전환 반사실 검토
```

## 코드 지문 및 무결성 검증

모든 소스·문서 파일에 `SPDX-License-Identifier: AGPL-3.0-or-later` 헤더와 `MANIFEST.sha256` 해시 지문이 포함되어 있습니다.

```bash
python verify_manifest.py --verify
```

정상 시 `MANIFEST_OK repo=BlackBuddle/ethos-forge files=...`를 출력하며 종료 코드 `0`을 반환합니다.

## 라이선스

Copyright (c) 2026 BlackBuddle.  
본 저장소는 **`AGPL-3.0-or-later`** ([LICENSE](LICENSE)) 라이선스를 따릅니다. 수정본 배포 또는 네트워크 서비스 제공 시 전체 소스 코드를 동일 `AGPL-3.0-or-later` 라이선스로 공개해야 하며, 원저작자 표시와 SPDX 헤더를 유지해야 합니다.
