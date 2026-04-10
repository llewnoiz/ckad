# Day 17 — 약점 집중 보강

> **날짜**: 2026-04-24 (금)
> **목표**: killer.sh 1차의 약점 완전 해결
> **시간**: 3시간

---

## 🎯 오늘의 목적

내일 killer.sh 2차 응시 전, 약점만 집중 보강.

---

## 🛠 보강 워크플로우

### Step 1 — 약점 토픽 yaml 반복 (1.5시간)

Day 16에서 정리한 약점 토픽을 새 yaml로 반복 작성.

**연습 방법**:
1. 새 네임스페이스 생성
2. 약점 토픽의 yaml을 처음부터 작성 (외워서)
3. 적용 후 동작 확인
4. 정리
5. 5~10번 반복

```bash
# 예: SecurityContext 약점인 경우
for i in 1 2 3 4 5; do
  k create ns drill$i && kn drill$i
  
  # yaml 작성 (외워서)
  cat <<EOF > p.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: app
    image: nginx
    securityContext:
      runAsNonRoot: true
      allowPrivilegeEscalation: false
EOF
  
  k apply -f p.yaml
  k exec secure-pod -- id
  
  k delete ns drill$i
done
```

### Step 2 — 시간 측정 (45분)

Day 13의 속도 챌린지를 다시 측정. 1차 측정과 비교.

```markdown
| 챌린지 | 1차 (Day 13) | 4차 (Day 17) | 개선율 |
|--------|--------------|--------------|--------|
| Deploy + NodePort | 1m20s | 50s | 38% ↓ |
| ConfigMap envFrom | 2m10s | 1m15s | 42% ↓ |
| ...
```

### Step 3 — CKAD-exercises 약점 섹션 재풀이 (45분)

- 약점 도메인의 섹션만 골라서 재풀이
- 답 안 보고
- 못 푼 문제 다시 분석

---

## 📋 보강 우선순위 (예시)

```markdown
## 4/24 보강 계획

### Critical (오늘 무조건)
1. NetworkPolicy default deny 패턴 → 5번 반복 작성
2. RBAC verbs 외우기 → 카드 만들기

### Major (시간 되면)
1. Probes 3종 yaml 패턴
2. PVC 매뉴얼 작성

### 시간 되면 한 번 더
1. CKAD-exercises Services 섹션
```

---

## ✅ Day 17 체크리스트

- [ ] 약점 토픽 5~10번 반복 작성
- [ ] 속도 챌린지 재측정 (개선 확인)
- [ ] CKAD-exercises 약점 섹션 재풀이
- [ ] 약점 노트 업데이트
- [ ] 내일 killer.sh 2차 컨디션 준비

---

## 💡 오늘의 핵심 한 줄

> **약점을 외워라** — 외운 후 손가락이 알아서 칠 때까지 반복. 그게 시험 합격의 차이.
