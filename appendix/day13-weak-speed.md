# Day 13 — 약점 집중 + 속도 훈련

> **날짜**: 2026-04-20 (월)
> **목표**: 약점 토픽 완전 보강 + 명령어 입력 속도 향상

---

## 🛠 약점 집중 훈련 (2시간)

Day 12에서 선정한 약점 토픽을 **반복 작성**합니다. 한 번 쓰고 끝이 아니라 같은 패턴을 5~10번 반복.

### 예시: SecurityContext 약점인 경우

10번 반복 연습:

```bash
# 매번 새 네임스페이스
k create ns drill1 && kn drill1
k run pod1 --image=nginx $do > p.yaml

# yaml 손으로 작성 (외워서)
vi p.yaml
# 추가:
# securityContext:
#   runAsUser: 1000
#   runAsGroup: 3000
#   fsGroup: 2000
#   runAsNonRoot: true

k apply -f p.yaml
k exec pod1 -- id   # 확인

# 정리
k delete ns drill1

# drill2, drill3, ... 반복
```

**목표**: 10번째 시도엔 yaml 작성 30초 이내.

### 예시: NetworkPolicy 약점인 경우

5가지 패턴을 각각 작성:

1. Default deny all ingress
2. Default deny all egress
3. 특정 라벨 Pod만 ingress 허용
4. 특정 namespace에서만 ingress 허용
5. DNS만 egress 허용

각 패턴을 외워서 yaml로 작성.

---

## ⚡ 속도 측정 (1시간)

명령어 입력 속도를 측정하면서 훈련.

```bash
k create ns speed && kn speed
```

### 챌린지 1 (목표: 1분)
- nginx Deployment 만들기 (3 replicas)
- NodePort Service로 노출

```bash
k create deploy web --image=nginx --replicas=3
k expose deploy web --port=80 --type=NodePort
```

### 챌린지 2 (목표: 90초)
- ConfigMap 생성 (3개 키)
- Pod 생성하면서 envFrom으로 주입

### 챌린지 3 (목표: 90초)
- Job 생성, 5번 완료, 병렬 2

### 챌린지 4 (목표: 2분)
- PVC 생성 (100Mi)
- 그 PVC를 사용하는 Pod 생성

### 챌린지 5 (목표: 2분)
- ServiceAccount 생성
- Role + RoleBinding으로 pods get/list 권한 부여
- `k auth can-i`로 확인

### 챌린지 6 (목표: 90초)
- Pod에 liveness (httpGet)와 readiness (tcpSocket) 추가

### 챌린지 7 (목표: 90초)
- Multi-container Pod (sidecar)
- emptyDir 공유

### 챌린지 8 (목표: 2분)
- Path-based Ingress 만들기 (2개 service)

각 챌린지 측정 후 노트:
- 실제 소요 시간
- 막힌 부분
- 헷갈린 yaml 필드

---

## 📝 속도 기록표

`notes/speed-records.md`:

```markdown
# 속도 챌린지 기록

## Day 13 (4/20)

| 챌린지 | 목표 | 1차 | 2차 | 3차 |
|--------|------|-----|-----|-----|
| 1. Deploy + NodePort | 1분 | 1m20s | 1m05s | 55s |
| 2. ConfigMap envFrom | 90s | 2m10s | 1m45s | 1m20s |
| ...
```

매일 같은 챌린지를 반복하면서 기록 갱신.

---

## ✅ Day 13 체크리스트

- [ ] 약점 토픽 yaml을 보지 않고 작성 가능
- [ ] 모든 속도 챌린지 목표 시간 안에 완료
- [ ] alias / `$do` 패턴이 자연스러움
- [ ] kubectl 자동완성 적극 활용 중

---

## 💡 오늘의 핵심 한 줄

> **반복이 속도를 만든다** — 같은 명령어를 10번 치면 11번째는 손가락이 알아서 친다.
