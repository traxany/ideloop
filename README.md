# ideloop — Continuous Idea Exploration Loop

> Codex Automations 기반 아이디어 지속 생성 프로세스

---

## 1. 목적

**ideloop**는 Codex Automations를 활용하여 **사람의 지속적인 개입 없이도** 아이디어를 계속 생성하고 발전시키는 자동 루프다. 루프는 하나의 아이디어를 완성하면 종료되는 것이 아니라, 다음 아이디어 생성을 이어가는 **지속적 탐색 시스템**이다.

| 원칙 | 설명 |
|------|------|
| **Human-Optional** | 사람의 guidance가 있으면 활용하고, 없어도 작업을 멈추지 않는다 |
| **Single Active Loop** | 동시에 하나의 아이디어 루프만 실행된다 |
| **Duplicate Guard** | 기존 아이디어와 중복되지 않는 새로운 아이디어를 생성한다 |
| **Maturation** | 각 아이디어는 반복 검증·확장을 통해 성숙된다 |
| **Continuous** | 하나의 루프가 끝나도 전체 탐색 시스템은 멈추지 않는다 |

---

## 2. 핵심 개념 (Domain Concepts)

![핵심 도메인 개념](svg/01_domain_concepts.svg)

---

## 3. 전체 프로세스 흐름

![전체 프로세스 흐름도](svg/02_process_flow.svg)

---

## 4. Dual-Mode Enrichment 구조

![Dual-Mode Enrichment](svg/03_dual_mode_enrichment.svg)

---

## 5. Idea Dossier 구조

![Idea Dossier 구조](svg/04_idea_dossier.svg)

---

## 6. 실행 단계 요약표

| # | 단계 | 설명 | 정책 |
|---|------|------|------|
| 1 | **실행 가능 여부 확인** | 진행 중인 루프 탐지 | Single Active Loop |
| 2 | **Guidance 확인** | 우선순위 guidance 선택 | Guidance Consumption |
| 3 | **Fallback Ideation** | guidance 없을 때 기본 생성 | 사전 정의 범위·규칙 적용 |
| 4 | **초기 아이디어 생성** | 문제·사용자·가치·방향 포함한 초안 | Idea Draft |
| 5 | **중복 검사** | 기존 아이디어와 비교 | Duplicate Guard |
| 6 | **Idea Maturation Loop** | Validation + Divergent 교차 반복 | Safety Cap (최대 10회) |
| 7 | **Idea Dossier 생성** | 최종 보고 문서 저장 | 압축·비교 가능한 구조 |
| 8 | **루프 재시작** | 전체 탐색 시스템 지속 | Continuous Exploration |

---

## 7. 핵심 요약

> **ideloop는 guidance를 우선 활용하되 guidance가 없어도 멈추지 않고,
> 하나의 아이디어를 반복적으로 발전시켜 최종 보고 문서로 남긴 뒤
> 다시 새로운 아이디어 생성을 계속하는 지속적 탐색 루프이다.**
