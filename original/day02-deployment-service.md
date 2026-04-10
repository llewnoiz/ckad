# Day 2 — Deployment + Service

> **날짜**: 2026-04-09 (목)
> **도메인**: App Deployment (20%) + Services & Networking (20%)
> **목표**: Deployment 라이프사이클 마스터 + Service 4종 이해

---

## 📚 개념 정리

### 1. Deployment — Pod의 매니저

#### 왜 Deployment를 쓰는가?

Pod을 직접 만들면 안 되는 이유:
- Pod이 죽으면 끝 (자동 재생성 X)
- 여러 개 만들기 번거로움
- 업데이트 / 롤백 불가능

Deployment는 이 모든 걸 해결합니다:
- 원하는 replicas 수를 항상 유지
- 이미지 업데이트 시 무중단 배포
- 이전 버전으로 롤백 가능

#### 3계층 구조 ⭐

```
Deployment ──manages──▶ ReplicaSet ──manages──▶ Pods
   (전략 정의)             (개수 보장)            (실제 워크로드)
```

각 계층의 역할:

| 계층 | 책임 |
|------|------|
| **Deployment** | "nginx:1.26 3개 띄워줘, rolling으로 업데이트" 같은 의도 선언 |
| **ReplicaSet** | "Pod 3개 항상 유지" 책임. 죽으면 재생성 |
| **Pod** | 실제 컨테이너 실행 |

확인:
```bash
k get deploy,rs,pods   # 3계층 한 번에 보기
```

### 2. Rolling Update의 동작 원리

이미지를 바꾸면 무슨 일이 벌어지는가?

```
Step 1: 기존 ReplicaSet (RS-old, replicas=3)
Step 2: Deployment가 새 ReplicaSet 생성 (RS-new, replicas=0)
Step 3: 점진적으로:
        - RS-new replicas++  (새 Pod 1개 생성)
        - 새 Pod이 Ready되면 RS-old replicas--  (옛 Pod 1개 삭제)
        - 반복...
Step 4: 최종: RS-old replicas=0, RS-new replicas=3
```

`k get rs`로 보면 두 ReplicaSet이 동시에 보이는 이유입니다.

#### maxSurge / maxUnavailable

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%         # 원본보다 최대 25% 더 많은 Pod 가능
    maxUnavailable: 25%   # 원본보다 최대 25% 적게 가능
```

### 3. Rollback이 가능한 이유

이전 ReplicaSet들이 (replicas=0인 상태로) **보존**되기 때문.

```
Revision 1: RS-v1 (replicas=0)   ← 옛날 버전
Revision 2: RS-v2 (replicas=0)
Revision 3: RS-v3 (replicas=3)   ← 현재
```

`k rollout undo`는 옛날 RS의 replicas를 다시 올리고 현재 RS를 0으로 내리는 동작.

### 4. Service — 안정적인 네트워크 추상화

#### 왜 필요한가?

Pod의 문제:
- IP가 휘발성 (Pod 재생성 시 변경)
- 여러 개라 클라이언트가 어디에 보낼지 모름

Service가 해결:
- 안정적인 가상 IP (ClusterIP)
- 안정적인 DNS 이름
- 자동 로드밸런싱

#### Service가 Pod을 찾는 메커니즘

```
Service (selector: app=web)
        │
        ▼
Endpoints: [10.42.0.5, 10.42.0.6, 10.42.0.7]
        │
        ▼
실제 Pod들 (label: app=web)
```

Service는 selector만 보고, label이 일치하는 Pod의 IP를 endpoints로 자동 등록합니다.

### 5. Service 4종 ⭐

| 타입 | 용도 | 외부 접근 | 시험 빈도 |
|------|------|-----------|-----------|
| **ClusterIP** | 클러스터 내부 통신 (기본) | ❌ | ⭐⭐⭐ |
| **NodePort** | 노드 IP의 30000~32767 포트 노출 | ✅ | ⭐⭐⭐ |
| **LoadBalancer** | 클라우드 LB 자동 생성 | ✅ | ⭐ |
| **ExternalName** | 외부 DNS 이름의 alias | — | ⭐ |

#### Headless Service

`clusterIP: None`으로 설정. DNS 조회 시 ClusterIP 대신 **Pod IP들이 직접 반환**.

용도:
- StatefulSet (DB 같은 stateful 워크로드)
- 클라이언트가 특정 Pod에 직접 연결해야 할 때

### 6. DNS 패턴 ⭐

```
같은 네임스페이스 내:
  web-svc

다른 네임스페이스에서:
  web-svc.day2

풀네임 (FQDN):
  web-svc.day2.svc.cluster.local
```

**시험에서 자주 묻는 부분**: 풀네임 패턴을 외워두세요.

### 7. Service 디버깅 순서 ⭐

"Service에 접근이 안 돼요"라는 문제가 시험에 자주 나옵니다. 디버깅 순서:

```
1. k get svc                       → Service가 존재하는가?
2. k get endpoints <svc>           → endpoint가 잡혀있는가?
3. 비어있다면:
   k describe svc <svc>            → selector 확인
   k get pods --show-labels        → Pod의 실제 라벨 확인
4. 라벨 일치 여부 비교
```

대부분의 문제는 selector와 Pod label이 안 맞아서 발생합니다.

---

## 🛠 실습

### 사전 준비

```bash
k create ns day2 && kn day2
```

---

### 실습 1 — Deployment 생성과 스케일

```bash
# Deployment 생성 (imperative)
k create deploy web --image=nginx:1.25 --replicas=3

# 3계층 한 번에 보기
k get deploy,rs,pods

# 상세 정보
k describe deploy web

# 스케일 업
k scale deploy web --replicas=5
k get pods -w   # 실시간 변화 관찰 (Ctrl+C로 중단)

# 스케일 다운
k scale deploy web --replicas=2
k get pods
```

### 실습 2 — Rolling Update

```bash
# 현재 이미지 확인
k describe deploy web | grep Image

# 이미지 업데이트
k set image deploy/web nginx=nginx:1.26

# 롤아웃 상태 (실시간 진행 확인)
k rollout status deploy/web

# 두 ReplicaSet이 보임
k get rs

# 새 Pod들 확인
k describe deploy web | grep Image
```

### 실습 3 — 실패한 업데이트 → 롤백 ⭐

```bash
# 일부러 실패하는 이미지로 업데이트
k set image deploy/web nginx=nginx:9.9.9-broken

# 롤아웃이 멈춤 (timeout 옵션으로 빠르게 확인)
k rollout status deploy/web --timeout=10s

# Pod 상태 확인 (ImagePullBackOff)
k get pods

# 롤백!
k rollout undo deploy/web

# 정상화 확인
k get pods
k describe deploy web | grep Image

# 롤아웃 히스토리
k rollout history deploy/web

# 특정 리비전으로 롤백
k rollout undo deploy/web --to-revision=1
```

### 실습 4 — Service 4종 만들어보기

```bash
# 1. ClusterIP (기본)
k expose deploy web --port=80 --name=web-clusterip
k get svc web-clusterip

# 2. NodePort
k expose deploy web --port=80 --type=NodePort --name=web-nodeport
k get svc web-nodeport
# 30000번대 포트 할당 확인

# 3. LoadBalancer (K3d에선 pending - 정상)
k expose deploy web --port=80 --type=LoadBalancer --name=web-lb
k get svc web-lb

# 4. Headless Service
k create svc clusterip web-headless --tcp=80:80 $do > headless.yaml
```

`headless.yaml` 수정 — `clusterIP: None` 추가:
```yaml
spec:
  clusterIP: None
  selector:
    app: web
  ports:
  - port: 80
```

```bash
k apply -f headless.yaml
k get svc web-headless
# CLUSTER-IP가 None으로 표시됨
```

### 실습 5 — DNS 동작 확인 ⭐

```bash
# 임시 디버그 Pod 띄우기
k run debug --image=busybox --rm -it --restart=Never -- sh

# 안에서:
nslookup web-clusterip
# Address: 10.43.x.x  ← Service ClusterIP

nslookup web-headless
# Address: 10.42.x.x  ← Pod IP (Headless라 직접)
# Address: 10.42.x.x
# Address: 10.42.x.x

# HTTP 접근
wget -qO- web-clusterip
wget -qO- web-clusterip.day2.svc.cluster.local

exit
```

### 실습 6 — Service 디버깅 (★ 시험 단골)

정상 상태 확인:
```bash
k get endpoints web-clusterip
# Pod IP들이 잡혀있어야 함
```

일부러 망가뜨리기:
```bash
# selector와 안 맞는 라벨로 변경
k label deploy web app=broken --overwrite
k rollout restart deploy web

# 잠시 후 endpoints 비어있음 확인
k get endpoints web-clusterip
# ENDPOINTS: <none>
```

디버깅 흐름:
```bash
# 1. Service의 selector 확인
k describe svc web-clusterip | grep Selector
# Selector: app=web

# 2. Pod의 실제 라벨 확인
k get pods --show-labels
# 라벨: app=broken  ← 안 맞음!

# 3. 복구
k label deploy web app=web --overwrite
k rollout restart deploy web

# 4. 다시 확인
k get endpoints web-clusterip
# Pod IP들이 다시 잡힘
```

### 실습 7 — NodePort 외부 접근 (K3d)

```bash
# NodePort 확인
k get svc web-nodeport
# PORT(S): 80:31234/TCP  ← 31234가 NodePort

# K3d에서 외부 접근하려면 cluster 만들 때 포트 매핑이 필요한데,
# 새로 만들기 귀찮으면 port-forward로 대체
k port-forward svc/web-nodeport 8080:80
# 새 터미널에서: curl localhost:8080
```

---

### 정리

```bash
k delete deploy --all
k delete svc --all
k delete ns day2
```

---

## 🎯 미니 챌린지 (15분 타이머)

```
1. "challenge2" 네임스페이스 생성
2. nginx:1.25 이미지로 "frontend" Deployment 생성 (replicas: 4)
3. frontend를 ClusterIP Service로 노출 (port: 80, name: frontend-svc)
4. 이미지를 nginx:1.26-alpine으로 업데이트
5. k rollout status로 업데이트 진행 확인
6. 임시 Pod으로 frontend-svc.challenge2.svc.cluster.local 접근 테스트
7. 이전 버전(nginx:1.25)으로 롤백
8. 현재 이미지가 nginx:1.25인지 확인
9. 네임스페이스 전체 삭제
```

10분 안에 끝나면 매우 우수, 15분 이내면 합격, 그 이상이면 어디서 막혔는지 노트.

---

## ✅ 자가 점검

### 개념
- [ ] Deployment, ReplicaSet, Pod의 관계는?
- [ ] Rolling update 중 두 ReplicaSet이 동시에 존재하는 이유는?
- [ ] `k rollout undo`가 가능한 메커니즘은?
- [ ] Service가 어떤 Pod에 트래픽을 보낼지 어떻게 결정하나?
- [ ] ClusterIP, NodePort, LoadBalancer 사용 시나리오 차이는?
- [ ] Headless Service는 일반 Service와 무엇이 다른가?
- [ ] DNS 풀네임 패턴은? (외워야 함)
- [ ] Service에 endpoint가 안 잡힐 때 디버깅 순서는?

### 명령어 (보지 않고 칠 수 있어야 함)
- [ ] `k create deploy web --image=nginx --replicas=3`
- [ ] `k scale deploy web --replicas=5`
- [ ] `k set image deploy/web nginx=nginx:1.26`
- [ ] `k rollout status deploy/web`
- [ ] `k rollout history deploy/web`
- [ ] `k rollout undo deploy/web`
- [ ] `k rollout undo deploy/web --to-revision=2`
- [ ] `k expose deploy web --port=80 --type=NodePort`
- [ ] `k get endpoints web-svc`
- [ ] `k describe svc web-svc | grep Selector`

---

## 📖 참고 문서

- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Connecting Applications with Services](https://kubernetes.io/docs/tutorials/services/connect-applications-service/)
- [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)

## 📝 문제 풀이

- [CKAD-exercises: Pod Design](https://github.com/dgkanatsios/CKAD-exercises/blob/main/d.pod_design.md)
- [CKAD-exercises: Services](https://github.com/dgkanatsios/CKAD-exercises/blob/main/e.services.md) — 처음 절반만

---

## 💡 오늘의 핵심 한 줄

> **`k expose deploy <name> --port=80 --type=ClusterIP`** + **selector ↔ label 매칭** — Service 문제의 90%는 이 두 가지로 풀린다.
