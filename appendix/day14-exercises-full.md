# Day 14 — CKAD-exercises 1회독

> **날짜**: 2026-04-21 (화)
> **목표**: CKAD-exercises 7개 섹션 전체 풀기 + 통과율 분석
> **시간**: 4시간 풀 집중

---

## 🎯 오늘의 목적

지금까지 배운 모든 토픽을 한 번에 점검. Phase 2의 마지막 날이자 모의시험 진입 전 최종 점검.

---

## 📋 진행 방법

### 시간 배분 (4시간)
- 풀이: 3시간
- 오답 정리: 1시간

### 풀이 규칙

1. **답 보지 말고 먼저 시도**
2. **3분 룰**: 막히면 답 확인 후 다시 풀어보기
3. **빠른 패턴 우선**: imperative + `$do` 활용
4. **yaml은 외운 것 우선, 정 모르면 공식 문서**

### 섹션 순서 (난이도순)

1. [Core Concepts](https://github.com/dgkanatsios/CKAD-exercises/blob/main/a.core_concepts.md) — 가장 기본
2. [Configuration](https://github.com/dgkanatsios/CKAD-exercises/blob/main/b.configuration.md) — ConfigMap/Secret/RBAC
3. [Multi-container Pods](https://github.com/dgkanatsios/CKAD-exercises/blob/main/c.multi_container_pods.md) — 짧음
4. [Pod Design](https://github.com/dgkanatsios/CKAD-exercises/blob/main/d.pod_design.md) — Deployment/Job
5. [Observability](https://github.com/dgkanatsios/CKAD-exercises/blob/main/f.observability.md) — Probes/Logs
6. [Services and Networking](https://github.com/dgkanatsios/CKAD-exercises/blob/main/e.services.md) — 가장 길음
7. [State Persistence](https://github.com/dgkanatsios/CKAD-exercises/blob/main/g.state.md) — PV/PVC

---

## 📝 기록 양식

각 섹션마다 이 양식으로 기록:

```markdown
## Section 1: Core Concepts

### 결과
- 총 문제: 13
- 답 안 보고 푼 문제: 9
- 답 보고 푼 문제: 3
- 못 푼 문제: 1
- 소요 시간: 28분

### 헷갈린 패턴
- Pod에 명령어와 인자를 동시에 줄 때 yaml 형식
- ...

### 다시 봐야 할 개념
- ...
```

---

## 🎯 종합 분석 (마지막 1시간)

7개 섹션 모두 끝나면 종합 분석:

```markdown
## CKAD-exercises 1회독 결과 (4/21)

### 도메인별 통과율
- Core Concepts: 9/13 (69%)
- Configuration: 14/22 (64%)
- Multi-container: 5/5 (100%) ✅
- Pod Design: 12/17 (71%)
- Observability: 6/9 (67%)
- Services: 11/19 (58%) ⚠️
- State: 6/8 (75%)

### 종합 통과율: 63/93 (68%)

### 가장 약한 영역
1. Services & Networking
   - NetworkPolicy 패턴 헷갈림
   - Ingress yaml 외우기 어려움

2. Configuration
   - RBAC verbs 자주 까먹음

### 다음 액션 (Day 15부터)
- killer.sh 1차 응시
- Services 도메인 집중 보강
- 약점 yaml 패턴 카드 만들기
```

---

## 💡 통과율 기준

- **80%+** → 매우 좋음. killer.sh 자신 있게 도전
- **60~80%** → 정상 진도. 약점 보강하면 합격권
- **60% 이하** → 페이스 조절 필요. Day 15~16에 약점 집중

---

## ⚠️ 주의사항

- Day 14는 가장 빡센 날. 충분한 수면과 식사 필수
- 4시간 풀로 못 채워도 OK. 양보다 질
- 모든 문제를 다 풀려고 하지 말 것 (시간 안에 가능한 만큼)
- 마지막 1시간 분석이 가장 중요. 풀이만 하고 분석 안 하면 효과 없음

---

## ✅ Day 14 체크리스트

- [ ] CKAD-exercises 7개 섹션 모두 시도
- [ ] 도메인별 통과율 기록
- [ ] 가장 약한 도메인 1~2개 식별
- [ ] Day 15~17 보강 계획 수립
- [ ] 충분한 수면 (다음날 모의시험)

---

## 💡 오늘의 핵심 한 줄

> **실패는 진단이다** — 못 푼 문제는 부끄러운 게 아니라 배울 기회다. 정확한 진단이 합격의 열쇠.
