# Day 12 — 약점 파악

> **날짜**: 2026-04-19 (일)
> **목표**: 약점 식별 + 가벼운 보강
> **시간**: 일요일 무리 금지 (2시간)

---

## 🎯 오늘의 목적

새 토픽 학습 없음. 약점만 짚고 넘어가는 날.

---

## 📋 약점 진단 워크플로우

### Step 1 — 도메인별 자가 평가 (30분)

5개 도메인 각각에 대해 1~5점 점수 매기기:

```markdown
## 도메인 자가 평가 (4/19 기준)

### App Env, Config & Security (25%)
- ConfigMap 주입: ★★★☆☆
- Secret: ★★★★☆
- SecurityContext: ★★☆☆☆ ← 약점
- RBAC: ★★★☆☆
- Resources/Quota: ★★★☆☆

### App Design & Build (20%)
- Multi-container: ★★★★☆
- PV/PVC: ★★☆☆☆ ← 약점
- Job/CronJob: ★★★☆☆

### App Deployment (20%)
- Deployment 라이프사이클: ★★★★☆
- Rolling update/rollback: ★★★★☆
- Helm: ★★★☆☆

### Services & Networking (20%)
- Service 4종: ★★★★☆
- Ingress: ★★★☆☆
- NetworkPolicy: ★★☆☆☆ ← 약점

### Observability & Maintenance (15%)
- Probes: ★★★☆☆
- 디버깅: ★★★★☆
- Logs/Events: ★★★★☆
```

★★★ 이하인 항목 = 약점.

### Step 2 — 약점 토픽 1~2개 선정

예시:
- **약점 1**: SecurityContext (자주 까먹는 필드)
- **약점 2**: NetworkPolicy (yaml 패턴 기억 안 남)

### Step 3 — 공식 문서 다시 정독 (1시간)

선정한 약점 토픽의 공식 문서를 처음부터 정독.

체크 포인트:
- 모든 필드의 의미 파악
- 예제 yaml 따라 작성
- 왜 그런 동작을 하는지 이해

### Step 4 — 해당 도메인 CKAD-exercises 재풀이 (30분)

답 안 보고 다시 풀기.

---

## ⏰ 시간 배분

| 시간 | 활동 |
|------|------|
| 30m | 자가 평가 |
| 1h | 공식 문서 정독 + 약점 토픽 보강 |
| 30m | CKAD-exercises 재풀이 |
| 1h | AI/ML 학습 |

**오늘은 새 토픽 학습 금지. 무리 금지.**

---

## 📝 약점 노트 업데이트

`notes/weak-points.md`에 오늘 정리한 약점 토픽 + 학습 계획 추가.

---

## ✅ Day 12 체크

- [ ] 5개 도메인 자가 평가 완료
- [ ] 약점 토픽 1~2개 선정
- [ ] 공식 문서 정독 완료
- [ ] CKAD-exercises 해당 섹션 재풀이
- [ ] Day 13 계획 수립 (약점 보강 위주)

---

## 💡 오늘의 핵심 한 줄

> **솔직한 자가 평가** — 약점을 인정해야 보강할 수 있다. 자존심 내려놓고 객관적으로.
