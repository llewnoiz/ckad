# Day 2 — Deployment + Service

> **도메인**: App Deployment (20%) + Services & Networking (20%)
> **목표**: Deployment 라이프사이클 마스터 + Service 4종 이해

---

## 🎯 학습 목표

이 강의를 완료하면 다음을 수행할 수 있습니다:

1. **Deployment의 3계층 구조**(Deployment → ReplicaSet → Pod)를 이해하고, 각 계층이 담당하는 역할을 정확하게 설명할 수 있습니다
2. **Rolling Update의 내부 동작 원리**를 ReplicaSet 교체 과정 단계별로 설명하고, maxSurge/maxUnavailable 파라미터를 활용하여 배포 전략을 설계할 수 있습니다
3. **Service 4종**(ClusterIP, NodePort, LoadBalancer, ExternalName)의 차이를 이해하고, kube-proxy/iptables 기반 로드밸런싱 동작 원리를 설명할 수 있습니다
4. **Service 트러블슈팅** 시 selector-label 불일치, targetPort 불일치, readinessProbe 실패 등의 문제를 체계적으로 진단하고 해결할 수 있습니다

---

## 📚 개념 정리

### 1. Deployment — Pod의 매니저

#### 왜 Deployment를 쓰는가?

실무에서 Pod을 직접 만들면 다음과 같은 문제가 발생합니다:

| 문제 상황 | Pod 단독 사용 시 | Deployment 사용 시 |
|-----------|------------------|-------------------|
| Pod이 비정상 종료됨 | 자동 재생성 안 됨 → 서비스 다운 | 자동으로 새 Pod 생성 → 서비스 유지 |
| 트래픽 증가로 확장 필요 | 수동으로 하나씩 생성해야 함 | `k scale` 한 줄로 확장 |
| 새 버전 배포 | 기존 Pod 삭제 → 새 Pod 생성 (다운타임 발생) | Rolling Update로 무중단 배포 |
| 새 버전에 버그 발견 | 수동으로 이전 버전 재배포 | `k rollout undo` 한 줄로 롤백 |

> **실무 시나리오**: 여러분의 팀에서 운영 중인 웹 서비스가 있습니다. 새벽 3시에 서버 Pod이 OOM(Out of Memory)으로 죽었습니다. Pod을 직접 만들었다면 아무도 모르는 사이 서비스가 다운되지만, Deployment로 관리하고 있었다면 Kubernetes가 자동으로 새 Pod을 띄워 서비스가 유지됩니다. 이것이 Deployment를 사용하는 가장 기본적인 이유입니다.

#### 3계층 구조 ⭐

Deployment는 직접 Pod을 관리하지 않습니다. 중간에 ReplicaSet이라는 계층이 있습니다. 이 구조를 이해하는 것이 Rolling Update와 Rollback을 이해하는 핵심입니다.

```
Deployment ──manages──▶ ReplicaSet ──manages──▶ Pods
   (전략 정의)             (개수 보장)            (실제 워크로드)
```

각 계층의 역할을 자세히 살펴보겠습니다:

| 계층 | 책임 | 구체적인 동작 |
|------|------|--------------|
| **Deployment** | "nginx:1.26 3개 띄워줘, rolling으로 업데이트" 같은 의도 선언 | 이미지 변경 시 새 ReplicaSet 생성, 이전 ReplicaSet 보존(롤백용) |
| **ReplicaSet** | "Pod 3개 항상 유지" 책임. 죽으면 재생성 | Pod 수가 desired보다 적으면 생성, 많으면 삭제. selector로 관리 대상 Pod 식별 |
| **Pod** | 실제 컨테이너 실행 | 하나 이상의 컨테이너를 묶어 실행하는 최소 배포 단위 |

확인하세요:
```bash
k get deploy,rs,pods   # 3계층 한 번에 보기
```

> **왜 ReplicaSet이 중간에 필요한가?** Deployment가 직접 Pod을 관리하면 이전 버전의 Pod 구성 정보를 보존할 수 없습니다. ReplicaSet이 각 버전의 Pod 템플릿을 보관하고 있기 때문에 롤백이 가능합니다. 즉, ReplicaSet은 "버전별 Pod 설계도"라고 생각하면 됩니다.

#### Deployment → ReplicaSet → Pod 전체 흐름도

아래는 사용자 요청부터 실제 Pod 생성까지의 전체 흐름입니다. 각 단계에서 어떤 컴포넌트가 동작하는지 주의 깊게 살펴보세요:

```
사용자
  │
  ▼
kubectl create deploy web --image=nginx --replicas=3
  │
  ▼
API Server  ──저장──▶  etcd (Deployment 오브젝트 저장)
  │
  ▼
Deployment Controller (Control Plane에서 watch)
  │  "새 Deployment 발견! ReplicaSet을 만들어야 함"
  │  Deployment spec의 pod template을 기반으로 RS 생성
  ▼
ReplicaSet 생성 (web-7d9f4b5c6)
  │
  ▼
ReplicaSet Controller (Control Plane에서 watch)
  │  "새 ReplicaSet 발견! replicas=3인데 Pod이 0개. 3개 만들어야 함"
  │  Pod template에서 Pod spec을 복사하여 Pod 오브젝트 생성
  ▼
Pod 3개 생성 요청
  │
  ▼
Scheduler (Control Plane에서 watch)
  │  "nodeName이 없는 Pod 발견! 적절한 Node에 배치해야 함"
  │  리소스 상황, affinity, taint/toleration 등을 고려하여 Node 선택
  ▼
kubelet (선택된 Node에서 실행)
  │  "내 Node에 배정된 Pod 발견! 컨테이너를 실행해야 함"
  │  Container Runtime(containerd)에 컨테이너 생성 지시
  ▼
컨테이너 실행 → Pod Ready
```

이 흐름을 이해하면, `k get events`로 문제를 추적할 때 어느 단계에서 실패했는지 빠르게 파악할 수 있습니다. 예를 들어 "FailedScheduling" 이벤트가 보이면 Scheduler 단계에서 문제가 생긴 것이고, "Failed to pull image"가 보이면 kubelet 단계에서 문제가 생긴 것입니다.

> **CKAD 시험 팁**: `k get events --sort-by=.metadata.creationTimestamp`를 사용하면 시간순으로 이벤트를 볼 수 있습니다. 문제 원인 추적에 매우 유용합니다.

**개념 요약표 — Deployment 기본**

| 항목 | 핵심 내용 |
|------|----------|
| Deployment의 목적 | Pod의 선언적 관리, 무중단 배포, 롤백 |
| 3계층 | Deployment → ReplicaSet → Pod |
| ReplicaSet의 역할 | 버전별 Pod 템플릿 보관 + 개수 보장 |
| Deployment Controller | API Server를 watch하며 ReplicaSet 생성/관리 |
| Scheduler의 역할 | Pod을 적절한 Node에 배치 |
| kubelet의 역할 | 배정된 Pod의 컨테이너를 실제로 실행 |

---

### 2. Rolling Update의 동작 원리

#### 기본 동작 흐름

이미지를 변경하면 내부에서 무슨 일이 벌어지는지 단계별로 살펴보겠습니다.

> **시나리오**: 여러분의 팀에서 웹 애플리케이션의 v2를 배포하려고 합니다. 현재 nginx:1.25가 3개의 Pod으로 운영 중이고, nginx:1.26으로 업데이트해야 합니다. 서비스 중단 없이 배포해야 합니다.

#### ReplicaSet 교체 과정 상세

Rolling Update의 핵심은 **두 개의 ReplicaSet이 동시에 존재**하면서 점진적으로 교체된다는 것입니다. 아래 과정에서 Deployment Controller가 어떻게 두 RS의 replicas를 조절하는지 주목하세요:

```
[Step 1] 초기 상태
  RS-old (nginx:1.25)  replicas=3  → Pod-A, Pod-B, Pod-C  (모두 Running)
  클라이언트 트래픽 → Service → Pod-A, Pod-B, Pod-C
  
  Deployment Controller 관점:
    - 현재 RS: web-aaa111 (nginx:1.25), DESIRED=3, CURRENT=3, READY=3

[Step 2] k set image deploy/web nginx=nginx:1.26 실행
  Deployment Controller가 Pod template 변경을 감지
  새로운 ReplicaSet(RS-new) 생성 (replicas=0)
  
  Deployment Controller 관점:
    - RS-old (web-aaa111): DESIRED=3, CURRENT=3, READY=3
    - RS-new (web-bbb222): DESIRED=0, CURRENT=0, READY=0  ← 방금 생성됨

[Step 3] 점진적 교체 시작 — 1차
  Deployment Controller가 RS-new의 replicas를 0 → 1로 증가시킵니다
  RS-new의 ReplicaSet Controller가 새 Pod-D(nginx:1.26)를 생성합니다
  
  Pod-D가 Ready 상태가 될 때까지 대기합니다
  (readinessProbe를 통과해야 Ready로 전환됩니다)
  
  Pod-D Ready 확인 → Deployment Controller가 RS-old replicas를 3 → 2로 감소시킵니다
  RS-old의 ReplicaSet Controller가 Pod-A를 종료합니다
  
  현재 상태:
    - RS-old: DESIRED=2, CURRENT=2, READY=2 (Pod-B, Pod-C)
    - RS-new: DESIRED=1, CURRENT=1, READY=1 (Pod-D)
  트래픽: Service → Pod-B, Pod-C, Pod-D

[Step 4] 점진적 교체 — 2차
  RS-new replicas: 1 → 2  (새 Pod-E 생성)
  Pod-E Ready 확인 → RS-old replicas: 2 → 1  (Pod-B 종료)
  
  현재 상태:
    - RS-old: DESIRED=1, CURRENT=1, READY=1 (Pod-C)
    - RS-new: DESIRED=2, CURRENT=2, READY=2 (Pod-D, Pod-E)
  트래픽: Service → Pod-C, Pod-D, Pod-E

[Step 5] 점진적 교체 — 3차 (마지막)
  RS-new replicas: 2 → 3  (새 Pod-F 생성)
  Pod-F Ready 확인 → RS-old replicas: 1 → 0  (Pod-C 종료)
  
  현재 상태:
    - RS-old: DESIRED=0, CURRENT=0, READY=0 (Pod 없음)
    - RS-new: DESIRED=3, CURRENT=3, READY=3 (Pod-D, Pod-E, Pod-F)
  트래픽: Service → Pod-D, Pod-E, Pod-F

[Step 6] 최종 상태
  RS-old (nginx:1.25)  replicas=0  → (Pod 없음, 하지만 RS 오브젝트는 보존)
  RS-new (nginx:1.26)  replicas=3  → Pod-D, Pod-E, Pod-F
  
  Deployment의 .status.conditions:
    - Available: True
    - Progressing: True (reason: NewReplicaSetAvailable)
```

`k get rs`로 보면 두 ReplicaSet이 동시에 보이는 이유가 바로 이것입니다. 이전 ReplicaSet은 replicas=0 상태로 보존되어 롤백에 사용됩니다.

> **핵심 포인트**: 새 Pod이 **Ready 상태**가 되어야만 이전 Pod을 종료합니다. 이것이 "무중단 배포"가 보장되는 핵심 메커니즘입니다. readinessProbe를 올바르게 설정하는 것이 안정적인 Rolling Update의 전제 조건입니다.

#### RS 교체 과정에서 내부적으로 일어나는 일

Rolling Update 중 Deployment Controller는 다음 조건들을 동시에 만족시키며 RS를 교체합니다:

```
조건 1: 전체 Pod 수 ≤ replicas + maxSurge
조건 2: 사용 불가 Pod 수 ≤ maxUnavailable
조건 3: 새 Pod이 Ready 상태가 되어야 다음 단계 진행

Deployment Controller의 루프:
  while RS-old.replicas > 0:
    1. RS-new.replicas += 1 (maxSurge 범위 내에서)
    2. 새 Pod Ready 대기
    3. RS-old.replicas -= 1 (maxUnavailable 범위 내에서)
```

#### maxSurge / maxUnavailable

이 두 파라미터로 Rolling Update의 속도와 안전성을 조절합니다:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%         # 원본보다 최대 25% 더 많은 Pod 가능
    maxUnavailable: 25%   # 원본보다 최대 25% 적게 가능
```

replicas=4인 경우의 예시:

| 파라미터 | 값 (25%) | 의미 | 실제 동작 |
|----------|---------|------|----------|
| maxSurge | 1개 (4 x 25%) | 동시에 최대 5개 Pod 존재 가능 | 새 Pod을 먼저 생성 → 빠른 배포 |
| maxUnavailable | 1개 (4 x 25%) | 최소 3개 Pod은 항상 Running | 이전 Pod 종료 허용 범위 |

**배포 전략 패턴**:

| 전략 | maxSurge | maxUnavailable | 특징 | 적합한 상황 |
|------|----------|---------------|------|-----------|
| 안전 우선 | 1 | 0 | 항상 원본 이상의 Pod 유지. 느리지만 안전 | 금융, 결제 등 가용성이 최우선인 서비스 |
| 속도 우선 | 50% | 50% | 빠르게 교체하지만 순간적으로 가용 Pod 감소 | 내부 도구, 배치 서비스 등 |
| 기본값 | 25% | 25% | 균형 잡힌 전략 | 일반적인 웹 서비스 |
| Blue-Green 유사 | 100% | 0 | 전체 새 Pod 생성 후 한꺼번에 교체 | 리소스 여유가 있고 빠른 전환이 필요한 경우 |

> **CKAD 시험 팁**: maxSurge와 maxUnavailable의 기본값은 둘 다 25%입니다. 백분율 대신 정수로도 설정할 수 있습니다. 시험에서 "최소 3개의 Pod이 항상 가용해야 한다" 같은 조건이 나오면, maxUnavailable을 계산하여 적용하세요.

---

### 3. Rollback이 가능한 이유

이전 ReplicaSet들이 (replicas=0인 상태로) **보존**되기 때문입니다.

```
Revision 1: RS-v1 (replicas=0)   ← 옛날 버전
Revision 2: RS-v2 (replicas=0)
Revision 3: RS-v3 (replicas=3)   ← 현재
```

`k rollout undo`는 옛날 RS의 replicas를 다시 올리고 현재 RS를 0으로 내리는 동작입니다. 실질적으로는 다시 한번 Rolling Update가 실행되는 것과 같습니다.

> **실무 시나리오**: 금요일 오후에 배포한 v3에서 심각한 버그가 발견되었습니다. 원인 파악에는 시간이 걸리지만, 서비스는 즉시 복구해야 합니다. `k rollout undo deploy/web`으로 30초 만에 v2로 롤백할 수 있습니다. 이것이 가능한 이유는 RS-v2가 replicas=0으로 보존되어 있기 때문입니다.

#### Rollback 내부 동작 상세

`k rollout undo deploy/web` 실행 시 내부 동작을 단계별로 살펴보겠습니다:

```
[현재 상태]
  RS-v2 (replicas=0, nginx:1.25)  ← 보존된 이전 버전
  RS-v3 (replicas=3, nginx:1.26)  ← 현재 활성

[rollout undo 실행]
  1. Deployment Controller가 RS-v2의 Pod template을 Deployment의 pod template으로 복사합니다
  2. Pod template이 변경되었으므로 Rolling Update가 트리거됩니다
  3. RS-v2가 이미 존재하므로 새 RS를 만들지 않고 RS-v2를 재활용합니다
  4. RS-v2 replicas: 0 → 1 → 2 → 3 (점진적 증가)
  5. RS-v3 replicas: 3 → 2 → 1 → 0 (점진적 감소)

[최종 상태]
  RS-v2 (replicas=3, nginx:1.25)  ← 다시 활성화됨
  RS-v3 (replicas=0, nginx:1.26)  ← 보존됨
  
  주의: Revision 번호가 새로 부여됩니다 (Revision 4가 됨)
```

#### revisionHistoryLimit

보존되는 ReplicaSet의 수는 `revisionHistoryLimit`으로 제어합니다 (기본값: 10).

```yaml
spec:
  revisionHistoryLimit: 5   # 최근 5개 ReplicaSet만 보존
```

이 값을 0으로 설정하면 롤백이 불가능해지므로 주의하세요. 프로덕션 환경에서는 최소 3 이상을 권장합니다.

> **CKAD 시험 팁**: `k rollout history deploy/web`으로 모든 revision을 조회하고, `k rollout history deploy/web --revision=2`로 특정 revision의 상세 정보를 확인할 수 있습니다. 시험에서 "특정 버전으로 롤백하라"는 문제가 나올 수 있으므로 이 패턴을 익혀두세요.

**개념 요약표 — Rolling Update & Rollback**

| 항목 | 핵심 내용 |
|------|----------|
| Rolling Update 원리 | 새 RS 생성 → 새 Pod Ready 확인 → 이전 Pod 종료 반복 |
| 무중단 보장 조건 | 새 Pod의 Ready 확인 후 이전 Pod 종료 |
| maxSurge | 동시에 존재할 수 있는 추가 Pod 수 |
| maxUnavailable | 업데이트 중 줄어들 수 있는 Pod 수 |
| Rollback 원리 | 이전 RS(replicas=0 보존)의 replicas를 다시 올림 |
| Rollback 내부 동작 | 이전 RS의 Pod template을 Deployment에 복사 → Rolling Update 트리거 |
| revisionHistoryLimit | 보존할 이전 RS 수 (기본 10) |

---

### 4. Service — 안정적인 네트워크 추상화

#### 왜 필요한가?

Pod의 문제를 구체적인 시나리오로 살펴보겠습니다:

> **시나리오**: 프론트엔드 Pod이 백엔드 Pod(IP: 10.42.0.5)에 직접 연결하고 있었습니다. 백엔드 Pod이 OOM으로 죽고 새로 생성되자 IP가 10.42.0.9로 바뀌었습니다. 프론트엔드는 여전히 10.42.0.5로 요청을 보내고 있어 "Connection refused" 에러가 발생합니다.

Pod의 근본적인 문제:
- IP가 휘발성 (Pod 재생성 시 변경)
- 여러 개라 클라이언트가 어디에 보낼지 모름
- Pod이 늘어나거나 줄어들 때 클라이언트가 알 수 없음

Service가 해결하는 것:
- **안정적인 가상 IP** (ClusterIP) — Pod이 재생성되어도 변하지 않습니다
- **안정적인 DNS 이름** — IP 대신 이름으로 접근할 수 있습니다
- **자동 로드밸런싱** — 여러 Pod에 트래픽을 분산합니다
- **자동 엔드포인트 관리** — Pod이 추가/삭제되면 자동으로 반영합니다

#### Service가 Pod을 찾는 메커니즘

Service가 어떤 Pod에 트래픽을 보낼지 결정하는 과정을 상세하게 살펴보겠습니다:

```
Service 생성 (selector: app=web)
        │
        ▼
Endpoints Controller가 API Server를 watch합니다
        │
        │  "selector: app=web에 해당하는 Pod을 찾아야 함"
        │
        ▼
조건 확인:
  1. Pod의 label이 selector와 일치하는가? (app=web)
  2. Pod이 Running 상태인가?
  3. Pod의 readinessProbe를 통과했는가?
  4. Pod에 deletionTimestamp가 없는가? (종료 중이 아닌가?)
        │
        │  모든 조건을 만족하는 Pod만 선택
        ▼
Endpoints 오브젝트 업데이트:
  Endpoints: [10.42.0.5:80, 10.42.0.6:80, 10.42.0.7:80]
        │
        ▼
kube-proxy가 Endpoints 변경을 감지 → iptables 규칙 업데이트
        │
        ▼
실제 트래픽 라우팅 가능
```

Service는 selector만 보고, label이 일치하면서 건강한 Pod의 IP를 endpoints로 자동 등록합니다.

> **중요**: Endpoints에 등록되려면 Pod이 Running 상태이고 readinessProbe를 통과해야 합니다. 이것이 Service가 "건강한 Pod에만 트래픽을 보내는" 메커니즘입니다. readinessProbe가 설정되지 않은 경우, Pod이 Running 상태가 되면 바로 Endpoints에 등록됩니다.

#### kube-proxy와 iptables 동작 원리

Service의 로드밸런싱이 실제로 어떻게 동작하는지 상세하게 살펴보겠습니다:

```
클라이언트 Pod (10.42.1.10)
  │
  │  요청: curl web-svc:80
  ▼
CoreDNS
  │  web-svc → 10.43.100.5 (ClusterIP) 반환
  ▼
클라이언트 Pod이 10.43.100.5:80으로 패킷 전송
  │
  ▼
커널의 netfilter/iptables (kube-proxy가 생성한 규칙)
  │
  │  Chain KUBE-SERVICES:
  │    -d 10.43.100.5/32 -p tcp --dport 80 → KUBE-SVC-XXXXX
  │
  │  Chain KUBE-SVC-XXXXX (Service의 로드밸런싱 체인):
  │    -m statistic --mode random --probability 0.333
  │       → KUBE-SEP-AAA (Pod-1 endpoint)
  │    -m statistic --mode random --probability 0.500
  │       → KUBE-SEP-BBB (Pod-2 endpoint)
  │    → KUBE-SEP-CCC (Pod-3 endpoint, 나머지 전부)
  │
  │  Chain KUBE-SEP-AAA:
  │    DNAT --to-destination 10.42.0.5:80
  │
  ▼
패킷의 목적지가 10.42.0.5:80으로 변환 (DNAT)
  │
  ▼
실제 Pod으로 트래픽 전달
```

**kube-proxy의 역할을 정리하면 다음과 같습니다:**

| 항목 | 설명 |
|------|------|
| 실행 위치 | 모든 노드에서 DaemonSet으로 실행됩니다 |
| 하는 일 | Service/Endpoints 변경을 watch하여 iptables 규칙을 생성/업데이트합니다 |
| 안 하는 일 | 실제 트래픽을 프록시하지 않습니다 (iptables 모드 기준) |
| 로드밸런싱 방식 | iptables의 random 확률 기반 (균등 분배) |
| 규칙 갱신 시점 | Pod 추가/삭제, Service 변경 시 자동으로 갱신됩니다 |

> **CKAD 시험 팁**: kube-proxy의 동작 원리를 깊이 물어보는 문제는 CKAD에서 잘 나오지 않지만, Service가 왜 동작하는지의 배경 지식으로 이해해두면 트러블슈팅에 도움이 됩니다.

#### 전체 아키텍처 흐름도: Deploy → RS → Pod → Svc → Client

아래는 Deployment 생성부터 클라이언트의 트래픽이 Pod에 도달하기까지의 전체 흐름입니다. 이 흐름도를 통해 각 컴포넌트의 역할과 연결 관계를 파악하세요:

```
[배포 흐름] ──────────────────────────────────────────────────────

kubectl create deploy web --image=nginx:1.26 --replicas=3
  │
  ▼
API Server → etcd 저장
  │
  ▼
Deployment Controller: RS 생성
  │
  ▼
ReplicaSet Controller: Pod 3개 생성
  │
  ▼
Scheduler: 각 Pod을 적절한 Node에 배치
  │
  ▼
kubelet: 컨테이너 실행
  │
  ▼
Pod-1 (10.42.0.5, label: app=web) ──┐
Pod-2 (10.42.0.6, label: app=web) ──┤
Pod-3 (10.42.0.7, label: app=web) ──┘


[서비스 흐름] ──────────────────────────────────────────────────────

kubectl expose deploy web --port=80 --name=web-svc
  │
  ▼
API Server → etcd에 Service 오브젝트 저장 (ClusterIP: 10.43.100.5)
  │
  ├──▶ Endpoints Controller:
  │      selector(app=web)와 일치하는 Running+Ready Pod 탐색
  │      Endpoints 오브젝트 생성: [10.42.0.5:80, 10.42.0.6:80, 10.42.0.7:80]
  │
  └──▶ kube-proxy (모든 노드):
         Endpoints 변경 감지 → iptables 규칙 생성
         10.43.100.5:80 → DNAT → {10.42.0.5, 10.42.0.6, 10.42.0.7}:80


[클라이언트 트래픽 흐름] ─────────────────────────────────────────────

Client Pod
  │
  │  curl web-svc.default.svc.cluster.local:80
  ▼
CoreDNS: web-svc → 10.43.100.5 (ClusterIP)
  │
  ▼
iptables (DNAT): 10.43.100.5:80 → 10.42.0.6:80 (랜덤 선택)
  │
  ▼
Pod-2 (10.42.0.6) → nginx 응답 반환
  │
  ▼
Client Pod이 응답 수신
```

**개념 요약표 — Service 기본**

| 항목 | 핵심 내용 |
|------|----------|
| Service의 목적 | 안정적인 IP/DNS + 로드밸런싱 + 자동 엔드포인트 관리 |
| Pod 찾는 방법 | selector와 Pod label 매칭 |
| Endpoints 등록 조건 | Running 상태 + readinessProbe 통과 |
| 실제 로드밸런싱 | kube-proxy가 iptables 규칙 생성, 커널에서 NAT 처리 |
| 트래픽 경로 | Client → CoreDNS → iptables(DNAT) → Pod |

---

### 5. Service 4종 ⭐

| 타입 | 용도 | 외부 접근 | 사용 시나리오 |
|------|------|-----------|-------------|
| **ClusterIP** | 클러스터 내부 통신 (기본) | ❌ | 프론트엔드 → 백엔드 API 호출 |
| **NodePort** | 노드 IP의 30000~32767 포트 노출 | ✅ | 개발/테스트 환경에서 외부 접근 필요 시 |
| **LoadBalancer** | 클라우드 LB 자동 생성 | ✅ | 프로덕션 환경에서 외부 트래픽 수신 |
| **ExternalName** | 외부 DNS 이름의 alias | — | 클러스터 외부 DB(예: RDS)에 내부 DNS로 접근 |

각 타입의 관계를 이해하는 것이 중요합니다:

```
LoadBalancer ⊃ NodePort ⊃ ClusterIP

LoadBalancer를 만들면:
  - ClusterIP 자동 할당 ✅
  - NodePort 자동 할당 ✅
  - 클라우드 LB 생성 ✅

NodePort를 만들면:
  - ClusterIP 자동 할당 ✅
  - NodePort 할당 ✅
  - 클라우드 LB 생성 ❌
```

#### 각 타입별 트래픽 경로

각 Service 타입에서 트래픽이 어떻게 Pod에 도달하는지 살펴보세요:

```
ClusterIP:
  클러스터 내 Pod → ClusterIP(iptables) → Pod

NodePort:
  외부 클라이언트 → NodeIP:30xxx → iptables → Pod
  클러스터 내 Pod → ClusterIP(iptables) → Pod  (내부 접근도 가능)

LoadBalancer:
  외부 클라이언트 → Cloud LB → NodeIP:30xxx → iptables → Pod
  클러스터 내 Pod → ClusterIP(iptables) → Pod  (내부 접근도 가능)

ExternalName:
  클러스터 내 Pod → DNS CNAME 조회 → 외부 서비스의 실제 DNS
  (iptables/kube-proxy 관여하지 않음)
```

#### Headless Service

`clusterIP: None`으로 설정합니다. DNS 조회 시 ClusterIP 대신 **Pod IP들이 직접 반환**됩니다.

일반 Service vs Headless Service 비교:

| 항목 | 일반 ClusterIP Service | Headless Service |
|------|----------------------|-----------------|
| ClusterIP | 할당됨 (예: 10.43.100.5) | None |
| DNS 응답 | ClusterIP 1개 반환 | Pod IP 여러 개 반환 |
| 로드밸런싱 | kube-proxy가 수행 | 클라이언트가 직접 선택 |
| 용도 | 일반 웹 서비스 | StatefulSet, 특정 Pod 직접 연결 |

용도:
- StatefulSet (DB 같은 stateful 워크로드)에서 각 Pod에 고유한 DNS 이름이 필요할 때
- 클라이언트가 특정 Pod에 직접 연결해야 할 때

**개념 요약표 — Service 4종**

| 타입 | ClusterIP | NodePort | 외부 LB | 주요 용도 |
|------|-----------|----------|---------|----------|
| ClusterIP | ✅ | ❌ | ❌ | 내부 통신 |
| NodePort | ✅ | ✅ (30000-32767) | ❌ | 개발/테스트 외부 접근 |
| LoadBalancer | ✅ | ✅ | ✅ | 프로덕션 외부 트래픽 |
| ExternalName | ❌ | ❌ | ❌ | 외부 서비스 DNS alias |
| Headless | None | ❌ | ❌ | StatefulSet, 직접 Pod 연결 |

---

### 6. DNS 패턴 ⭐

Kubernetes 클러스터 내에서 Service에 접근하는 DNS 패턴입니다:

```
같은 네임스페이스 내:
  web-svc

다른 네임스페이스에서:
  web-svc.day2

풀네임 (FQDN):
  web-svc.day2.svc.cluster.local
```

DNS 패턴 구조 분석:

```
<service-name>.<namespace>.svc.<cluster-domain>
     │              │        │        │
     │              │        │        └── 클러스터 도메인 (기본: cluster.local)
     │              │        └── "svc"는 Service임을 나타냄
     │              └── Service가 속한 네임스페이스
     └── Service 이름
```

#### DNS 조회가 동작하는 과정

```
1. Pod 내부의 /etc/resolv.conf 확인:
   nameserver 10.43.0.10        ← CoreDNS의 ClusterIP
   search day2.svc.cluster.local svc.cluster.local cluster.local

2. "web-svc"로 요청 시:
   CoreDNS에 "web-svc.day2.svc.cluster.local" 조회 (search 도메인 자동 추가)
   
3. "web-svc.other-ns"로 요청 시:
   CoreDNS에 "web-svc.other-ns.svc.cluster.local" 조회

4. CoreDNS가 Service의 ClusterIP 반환
```

> **CKAD 시험 팁**: FQDN 패턴(`<svc>.<ns>.svc.cluster.local`)은 반드시 외워야 합니다. 시험에서 "다른 네임스페이스의 Service에 접근하라"는 문제가 자주 출제됩니다. 같은 네임스페이스에서는 Service 이름만으로 충분하지만, 다른 네임스페이스의 Service에 접근할 때는 최소한 `<svc>.<ns>` 형태를 사용해야 합니다.

---

### 7. Service 디버깅 순서 ⭐

"Service에 접근이 안 돼요"라는 문제는 CKAD 시험의 핵심 실습 유형입니다. 체계적인 디버깅 순서를 익혀두세요:

```
1. k get svc                       → Service가 존재하는가?
2. k get endpoints <svc>           → endpoint가 잡혀있는가?
3. 비어있다면:
   k describe svc <svc>            → selector 확인
   k get pods --show-labels        → Pod의 실제 라벨 확인
4. 라벨 일치 여부 비교
5. 라벨이 일치하는데도 안 된다면:
   k get pods                      → Pod이 Running 상태인가?
   k describe pod <pod>            → readinessProbe 실패 여부 확인
6. 포트 확인:
   k describe svc <svc>            → targetPort가 Pod의 containerPort와 일치하는가?
```

대부분의 문제는 selector와 Pod label이 안 맞아서 발생합니다. 그 다음으로 흔한 원인은 targetPort 불일치입니다.

#### Service endpoint 안 잡히는 시나리오 상세 분석

실제로 Endpoints가 비어있는 경우, 원인을 5가지 카테고리로 분류하여 진단할 수 있습니다:

| 원인 카테고리 | 증상 | 진단 명령어 | 해결 방법 |
|-------------|------|-----------|----------|
| **1. selector-label 불일치** | Endpoints: `<none>` | `k describe svc` → Selector 확인, `k get pods --show-labels` → label 확인 | Pod label 또는 Service selector 수정 |
| **2. Pod이 없음** | Endpoints: `<none>`, Pod 0개 | `k get pods` → Pod이 없음 | Deployment replicas 확인, Pod 생성 확인 |
| **3. Pod이 Running이 아님** | Endpoints: `<none>`, Pod 있지만 Pending/CrashLoop | `k get pods` → STATUS 확인, `k describe pod` → Events 확인 | Pod 문제 해결 (이미지, 리소스, 볼륨 등) |
| **4. readinessProbe 실패** | Endpoints: `<none>`, Pod Running이지만 Ready=0/1 | `k describe pod` → Conditions/Events에서 readiness 실패 확인 | readinessProbe 설정 수정 (경로, 포트, 타임아웃) |
| **5. 네임스페이스 불일치** | Endpoints: `<none>` | Service와 Pod이 같은 NS에 있는지 확인 | 같은 네임스페이스에 배치 |

**시나리오별 상세 디버깅 예시**:

```bash
# 시나리오 A: selector-label 불일치
k describe svc web-svc
# 출력: Selector: app=web
k get pods --show-labels
# 출력: app=web-app  ← "web" vs "web-app" 불일치!

# 해결:
k label pod <pod-name> app=web --overwrite
# 또는 Service의 selector를 수정

# 시나리오 B: readinessProbe 실패
k get pods
# 출력: web-xxx  1/1  Running  0  5m  ← Running인데...
k get endpoints web-svc
# 출력: <none>  ← Endpoints가 비어있음
k describe pod web-xxx
# Events: Readiness probe failed: Get "http://10.42.0.5:8080/health": connection refused
# → readinessProbe의 포트가 잘못 설정됨

# 시나리오 C: targetPort 불일치 (Endpoints는 잡혔는데 접근 불가)
k get endpoints web-svc
# 출력: 10.42.0.5:8080  ← Endpoints는 있음
k exec debug-pod -- curl web-svc:80
# 출력: Connection refused
k describe svc web-svc
# TargetPort: 8080  ← Service가 Pod의 8080 포트로 보내지만
k describe pod web-xxx | grep "Container Port"
# Port: 80  ← Pod은 80 포트에서 리스닝!
```

> **CKAD 시험 팁**: 디버깅 문제가 나오면, 가장 먼저 `k get endpoints <svc>`를 확인하세요. Endpoints가 비어있으면 selector-label 불일치가 원인입니다. Endpoints가 있는데 접근이 안 되면 포트 설정을 확인하세요. 이 순서만 기억해도 Service 문제의 90%를 해결할 수 있습니다.

**개념 요약표 — DNS & 디버깅**

| 항목 | 핵심 내용 |
|------|----------|
| 같은 NS 내 DNS | `<svc-name>` |
| 다른 NS DNS | `<svc-name>.<namespace>` |
| FQDN | `<svc-name>.<namespace>.svc.cluster.local` |
| 디버깅 1순위 | `k get endpoints` — 비어있으면 selector 문제 |
| 디버깅 2순위 | targetPort와 containerPort 일치 여부 |
| 디버깅 3순위 | Pod이 Running+Ready 상태인지 확인 |
| 디버깅 4순위 | Service와 Pod이 같은 네임스페이스인지 확인 |

---

## 🛠 실습

### 사전 준비

```bash
k create ns day2 && kn day2
```

> **CKAD 시험 팁**: `$do` alias(`--dry-run=client -o yaml`)는 시험에서 YAML 생성 시 필수입니다. `alias do='--dry-run=client -o yaml'`을 시험 시작 시 설정하세요. 이 강의의 실습에서도 `$do`를 활용합니다.

---

### 실습 1 — Deployment 생성과 스케일

> **시나리오 배경**: 여러분은 새로운 웹 서비스를 배포하는 인프라 엔지니어입니다. 프로젝트팀에서 nginx 기반 웹 서버를 3개의 Pod으로 시작해달라는 요청이 들어왔습니다. 이후 트래픽 증가가 예상되므로 스케일 업/다운을 연습합니다.

```bash
# Deployment 생성 (imperative)
k create deploy web --image=nginx:1.25 --replicas=3

# 3계층 한 번에 보기
k get deploy,rs,pods
```

**기대 결과**:
```
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web   3/3     3            3           10s

NAME                            DESIRED   CURRENT   READY   AGE
replicaset.apps/web-xxxx        3         3         3       10s

NAME                       READY   STATUS    RESTARTS   AGE
pod/web-xxxx-aaaaa         1/1     Running   0          10s
pod/web-xxxx-bbbbb         1/1     Running   0          10s
pod/web-xxxx-ccccc         1/1     Running   0          10s
```

> **동작 원리**: `k create deploy` 명령어가 Deployment 오브젝트를 생성하면, Deployment Controller가 이를 감지하고 ReplicaSet을 생성합니다. ReplicaSet Controller가 다시 이를 감지하고 3개의 Pod을 생성합니다. 이 모든 과정이 선언적으로 자동 처리됩니다.

```bash
# 상세 정보
k describe deploy web

# 스케일 업 — 트래픽 증가 대응
k scale deploy web --replicas=5
k get pods -w   # 실시간 변화 관찰 (Ctrl+C로 중단)
```

**기대 결과**: 기존 3개 Pod은 유지되고, 2개의 새 Pod이 추가로 생성됩니다.

> **동작 원리**: `k scale`은 ReplicaSet의 replicas만 변경합니다. Pod 템플릿이 바뀌지 않았으므로 새 ReplicaSet이 생성되지 않고, 기존 ReplicaSet에서 부족한 Pod만 추가 생성합니다.

```bash
# 스케일 다운 — 비용 절감
k scale deploy web --replicas=2
k get pods
```

**기대 결과**: 5개 중 3개의 Pod이 Terminating → 최종 2개만 Running.

---

### 실습 2 — Rolling Update

> **시나리오 배경**: 운영 중인 웹 서비스(nginx:1.25)에 보안 패치가 포함된 새 버전(nginx:1.26)이 릴리스되었습니다. 보안팀에서 즉시 업데이트를 요청했지만, 서비스 중단 없이 배포해야 합니다.

```bash
# 현재 이미지 확인
k describe deploy web | grep Image
```

**기대 결과**: `Image: nginx:1.25`

```bash
# 이미지 업데이트
k set image deploy/web nginx=nginx:1.26

# 롤아웃 상태 (실시간 진행 확인)
k rollout status deploy/web
```

**기대 결과**:
```
Waiting for deployment "web" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
deployment "web" successfully rolled out
```

```bash
# 두 ReplicaSet이 보임
k get rs
```

**기대 결과**:
```
NAME            DESIRED   CURRENT   READY   AGE
web-aaaa1111    0         0         0       5m    ← 이전 RS (replicas=0, 보존됨)
web-bbbb2222    2         2         2       30s   ← 새 RS (현재 활성)
```

> **동작 원리**: 이미지가 변경되면 Deployment Controller가 새 ReplicaSet을 생성하고, 이전 RS의 replicas를 점진적으로 줄이면서 새 RS의 replicas를 늘립니다. 이전 RS는 replicas=0 상태로 보존되어 롤백에 사용됩니다.

```bash
# 새 Pod들 확인
k describe deploy web | grep Image
```

**기대 결과**: `Image: nginx:1.26`

---

### 실습 3 — 실패한 업데이트 → 롤백 ⭐

> **시나리오 배경**: 개발팀에서 릴리스 파이프라인 설정 실수로 존재하지 않는 이미지 태그(nginx:9.9.9-broken)를 배포해버렸습니다. 모니터링 대시보드에서 Pod 이상을 감지했고, 서비스 장애가 확산되기 전에 빠르게 롤백해야 합니다.

```bash
# 일부러 실패하는 이미지로 업데이트
k set image deploy/web nginx=nginx:9.9.9-broken

# 롤아웃이 멈춤 (timeout 옵션으로 빠르게 확인)
k rollout status deploy/web --timeout=10s
```

**기대 결과**: `error: timed out waiting for the condition`

```bash
# Pod 상태 확인 (ImagePullBackOff)
k get pods
```

**기대 결과**: 새로 생성된 Pod이 `ImagePullBackOff` 또는 `ErrImagePull` 상태. 기존 Pod 중 일부는 여전히 Running (maxUnavailable 덕분에 전체 장애 방지).

> **동작 원리**: maxUnavailable 기본값(25%)에 의해 최소한의 이전 Pod이 유지됩니다. Rolling Update는 새 Pod이 Ready 상태가 되어야 이전 Pod을 종료하므로, 실패한 업데이트에서는 모든 이전 Pod이 종료되지 않습니다. 이것이 Rolling Update의 안전장치입니다.

```bash
# 롤백!
k rollout undo deploy/web

# 정상화 확인
k get pods
k describe deploy web | grep Image
```

**기대 결과**: 모든 Pod이 Running, 이미지가 nginx:1.26으로 복원.

```bash
# 롤아웃 히스토리
k rollout history deploy/web
```

**기대 결과**: 여러 revision이 표시됩니다. 각 revision이 어떤 변경이었는지 확인할 수 있습니다.

```bash
# 특정 리비전으로 롤백
k rollout undo deploy/web --to-revision=1
```

> **CKAD 시험 팁**: `k rollout undo deploy/<name>` (직전 버전), `k rollout undo deploy/<name> --to-revision=N` (특정 버전) — 이 두 패턴은 반드시 손에 익혀두세요. 시험에서 "이전 버전으로 롤백하라"는 문제가 나오면 5초 안에 입력할 수 있어야 합니다.

**실습 요약표 — Deployment 라이프사이클**

| 작업 | 명령어 | 핵심 포인트 |
|------|--------|------------|
| 생성 | `k create deploy web --image=nginx --replicas=3` | 3계층 자동 생성 |
| 스케일 | `k scale deploy web --replicas=5` | 같은 RS에서 Pod 추가/삭제 |
| 업데이트 | `k set image deploy/web nginx=nginx:1.26` | 새 RS 생성, 점진적 교체 |
| 상태 확인 | `k rollout status deploy/web` | 배포 진행 상황 실시간 확인 |
| 롤백 | `k rollout undo deploy/web` | 이전 RS 재활성화 |
| 특정 버전 롤백 | `k rollout undo deploy/web --to-revision=N` | 지정 revision의 RS 재활성화 |
| 히스토리 | `k rollout history deploy/web` | 모든 revision 조회 |

---

### 실습 4 — Service 4종 만들어보기

> **시나리오 배경**: 배포한 웹 서비스에 대해 다양한 접근 방식을 설정해야 합니다. 백엔드 팀은 내부 통신용 Service를, QA 팀은 외부에서 테스트할 수 있는 Service를 요청했습니다. 추가로 StatefulSet 준비를 위해 Headless Service도 만들어봅니다.

```bash
# 1. ClusterIP (기본) — 클러스터 내부에서만 접근 가능
k expose deploy web --port=80 --name=web-clusterip
k get svc web-clusterip
```

**기대 결과**:
```
NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
web-clusterip   ClusterIP   10.43.100.5    <none>        80/TCP    5s
```

> **동작 원리**: ClusterIP가 기본값인 이유는 대부분의 Service가 클러스터 내부 통신에 사용되기 때문입니다. 예를 들어 프론트엔드 → 백엔드 API, 백엔드 → 캐시 서버 등. 외부 노출은 보안 위험이 있으므로 명시적으로 선택해야 합니다.

```bash
# 2. NodePort — 노드의 특정 포트로 외부 접근 허용
k expose deploy web --port=80 --type=NodePort --name=web-nodeport
k get svc web-nodeport
# 30000번대 포트 할당 확인
```

**기대 결과**:
```
NAME           TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
web-nodeport   NodePort   10.43.200.3    <none>        80:31234/TCP   5s
```

> **동작 원리**: 30000~32767 범위는 Kubernetes가 NodePort용으로 예약한 포트입니다. Well-known 포트(0~1023)나 시스템 포트와 충돌을 방지하기 위함입니다. `--node-port=31000`으로 특정 포트를 지정할 수도 있습니다.

```bash
# 3. LoadBalancer (K3d에선 pending - 정상)
k expose deploy web --port=80 --type=LoadBalancer --name=web-lb
k get svc web-lb
```

**기대 결과**: EXTERNAL-IP가 `<pending>`으로 표시됩니다. 클라우드 환경이 아니므로 실제 LB가 생성되지 않습니다.

```bash
# 4. Headless Service
k create svc clusterip web-headless --tcp=80:80 $do > headless.yaml
```

`headless.yaml` 수정 — `clusterIP: None` 추가하세요:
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

**기대 결과**:
```
NAME           TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
web-headless   ClusterIP   None         <none>        80/TCP    5s
```

**실습 요약표 — Service 4종**

| Service | 생성 명령어 | CLUSTER-IP | 외부 접근 |
|---------|-----------|-----------|----------|
| web-clusterip | `k expose deploy web --port=80` | 10.43.x.x | ❌ |
| web-nodeport | `k expose deploy web --port=80 --type=NodePort` | 10.43.x.x | ✅ (30000번대) |
| web-lb | `k expose deploy web --port=80 --type=LoadBalancer` | 10.43.x.x | ✅ (LB IP) |
| web-headless | YAML 직접 작성 (clusterIP: None) | None | ❌ |

---

### 실습 5 — DNS 동작 확인 ⭐

> **시나리오 배경**: 다른 네임스페이스의 Pod에서 우리 웹 서비스에 접근할 수 있는지 확인해야 합니다. DNS 이름으로 접근하는 방법과, 일반 Service/Headless Service의 DNS 응답 차이를 확인합니다. 이 실습을 통해 Kubernetes DNS 패턴을 체화합니다.

```bash
# 임시 디버그 Pod 띄우기
k run debug --image=busybox --rm -it --restart=Never -- sh
```

```bash
# 안에서 실행:

# 일반 Service의 DNS 조회
nslookup web-clusterip
```

**기대 결과**:
```
Name:   web-clusterip.day2.svc.cluster.local
Address: 10.43.100.5    ← Service의 ClusterIP (하나의 가상 IP)
```

```bash
# Headless Service의 DNS 조회
nslookup web-headless
```

**기대 결과**:
```
Name:   web-headless.day2.svc.cluster.local
Address: 10.42.0.5      ← Pod IP 직접 반환
Address: 10.42.0.6      ← 여러 개의 Pod IP가 모두 반환됨
```

> **동작 원리**: 일반 Service는 ClusterIP를 가지므로 DNS가 그 IP 하나를 반환합니다. 실제 로드밸런싱은 iptables에서 수행합니다. Headless Service는 ClusterIP가 없으므로 DNS가 모든 Pod IP를 직접 반환하고, 클라이언트가 어떤 Pod에 연결할지 선택합니다.

```bash
# FQDN으로 접근 테스트
wget -qO- web-clusterip
wget -qO- web-clusterip.day2.svc.cluster.local

exit
```

**기대 결과**: nginx 기본 HTML 페이지가 출력됩니다.

---

### 실습 6 — Service 디버깅 (핵심 실습)

> **시나리오 배경**: 운영팀에서 "web-clusterip Service에 접근이 안 됩니다"라는 장애 신고가 들어왔습니다. 고객 대면 서비스이므로 5분 안에 원인을 찾아 해결해야 합니다. 아래 단계에 따라 체계적으로 디버깅하세요.

#### Step 1: 정상 상태 확인

```bash
k get endpoints web-clusterip
# Pod IP들이 잡혀있어야 함
```

**기대 결과**: `ENDPOINTS: 10.42.0.5:80,10.42.0.6:80` (Pod IP가 표시됨)

#### Step 2: 일부러 장애 상황 만들기

```bash
# selector와 안 맞는 라벨로 변경
k label deploy web app=broken --overwrite
k rollout restart deploy web

# 잠시 후 endpoints 비어있음 확인
k get endpoints web-clusterip
```

**기대 결과**: `ENDPOINTS: <none>`

> **동작 원리**: Service(web-clusterip)의 selector는 `app=web`이지만, Pod의 label이 `app=broken`으로 변경되었습니다. selector와 label이 일치하지 않으므로 Endpoints Controller가 어떤 Pod도 등록하지 않습니다.

#### Step 3: 체계적 디버깅

```bash
# 1. Service의 selector 확인
k describe svc web-clusterip | grep Selector
# Selector: app=web
```

```bash
# 2. Pod의 실제 라벨 확인
k get pods --show-labels
# 라벨: app=broken  ← 안 맞음!
```

```bash
# 3. 원인 파악: Service는 app=web을 찾고 있지만, Pod은 app=broken 라벨을 가지고 있음
```

#### Step 4: 복구

```bash
# 라벨 복구
k label deploy web app=web --overwrite
k rollout restart deploy web

# 다시 확인
k get endpoints web-clusterip
# Pod IP들이 다시 잡힘
```

**기대 결과**: `ENDPOINTS: 10.42.0.x:80,10.42.0.x:80` (Pod IP가 다시 표시됨)

#### 추가 트러블슈팅: 포트 불일치 시나리오

> **시나리오 배경**: Endpoints에 Pod이 잡혀있는데도 접근이 안 되는 경우입니다. 이 경우는 selector-label은 정상이므로, 포트 설정을 의심해야 합니다.

```bash
# Service의 targetPort와 Pod의 containerPort가 다른 경우:
# Service: targetPort=8080 → Pod: containerPort=80 → 연결 실패

# 확인 방법:
k describe svc web-clusterip
# TargetPort: 80/TCP 확인

k describe pod <pod-name> | grep -A2 "Port:"
# Container Port: 80/TCP 확인

# 두 포트가 일치해야 정상 작동합니다.
```

> **CKAD 시험 팁**: 포트 관련 용어를 혼동하지 마세요. `port`는 Service가 노출하는 포트, `targetPort`는 Service가 Pod으로 보내는 포트, `containerPort`는 Pod 내 컨테이너가 리스닝하는 포트입니다. `targetPort`와 `containerPort`가 일치해야 합니다.

**실습 요약표 — Service 디버깅**

| 단계 | 명령어 | 확인 사항 |
|------|--------|----------|
| 1 | `k get svc` | Service 존재 여부 |
| 2 | `k get endpoints <svc>` | Endpoints 유무 (가장 중요!) |
| 3 | `k describe svc <svc>` | selector 확인 |
| 4 | `k get pods --show-labels` | Pod label 확인 |
| 5 | selector vs label 비교 | 불일치 여부 판단 |
| 6 | 포트 확인 | targetPort == containerPort |

---

### 실습 7 — NodePort 외부 접근 (K3d)

> **시나리오 배경**: 개발팀에서 로컬 환경에서 웹 서비스에 브라우저로 접근하고 싶다는 요청이 왔습니다. NodePort Service를 통한 외부 접근 방법과 port-forward를 활용한 대안을 확인합니다.

```bash
# NodePort 확인
k get svc web-nodeport
# PORT(S): 80:31234/TCP  ← 31234가 NodePort
```

```bash
# K3d에서 외부 접근하려면 cluster 만들 때 포트 매핑이 필요한데,
# 새로 만들기 귀찮으면 port-forward로 대체
k port-forward svc/web-nodeport 8080:80
# 새 터미널에서: curl localhost:8080
```

**기대 결과**: nginx 기본 페이지 HTML이 출력됩니다.

> **동작 원리**: `k port-forward`는 kubectl이 프록시 역할을 하는 임시 터널입니다. NodePort는 Kubernetes 자체의 네트워크 기능입니다. 시험에서는 주로 Service를 만들고 확인하는 것이 목적이므로, port-forward를 사용해도 괜찮습니다.

---

### 정리

```bash
k delete deploy --all
k delete svc --all
k delete ns day2
```

---

## 🎯 미니 챌린지 (15분 타이머)

> 아래 과제를 순서대로 수행하세요. 가능한 한 공식 문서를 참고하지 않고 진행합니다.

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

**시간 기준**:
- 10분 이내: 우수 -- 시험에서 시간 여유가 있을 것입니다
- 15분 이내: 합격 수준 -- 조금 더 연습하면 좋습니다
- 15분 초과: 어디서 막혔는지 기록하고, 해당 부분을 반복 연습하세요

> **CKAD 시험 팁**: 실제 시험에서는 이 정도 난이도의 문제를 5분 이내에 풀어야 합니다. imperative 명령어를 손에 익히는 것이 핵심입니다. `k create deploy`, `k expose`, `k set image`, `k rollout undo` -- 이 4개 명령어의 조합으로 Deployment/Service 문제의 대부분을 해결할 수 있습니다.

---

## ✅ 자가 점검

### 개념
- [ ] Deployment, ReplicaSet, Pod의 관계는?
- [ ] Rolling update 중 두 ReplicaSet이 동시에 존재하는 이유는?
- [ ] 새 Pod이 Ready 상태가 되어야 이전 Pod이 종료되는 메커니즘을 설명할 수 있는가?
- [ ] maxSurge와 maxUnavailable의 역할 차이는?
- [ ] `k rollout undo`가 가능한 메커니즘은?
- [ ] `k rollout undo` 실행 시 내부에서 일어나는 RS 교체 과정을 설명할 수 있는가?
- [ ] Service가 어떤 Pod에 트래픽을 보낼지 어떻게 결정하나?
- [ ] kube-proxy/iptables가 Service 로드밸런싱에서 하는 역할은?
- [ ] ClusterIP, NodePort, LoadBalancer 사용 시나리오 차이는?
- [ ] 각 Service 타입별 트래픽 경로를 설명할 수 있는가?
- [ ] Headless Service는 일반 Service와 무엇이 다른가?
- [ ] DNS 풀네임 패턴은? (외워야 함)
- [ ] Service에 endpoint가 안 잡힐 때 5가지 원인 카테고리를 설명할 수 있는가?
- [ ] Deploy → RS → Pod → Svc → Client 전체 흐름을 그릴 수 있는가?

### 명령어 (보지 않고 칠 수 있어야 합니다)
- [ ] `k create deploy web --image=nginx --replicas=3`
- [ ] `k scale deploy web --replicas=5`
- [ ] `k set image deploy/web nginx=nginx:1.26`
- [ ] `k rollout status deploy/web`
- [ ] `k rollout history deploy/web`
- [ ] `k rollout history deploy/web --revision=2`
- [ ] `k rollout undo deploy/web`
- [ ] `k rollout undo deploy/web --to-revision=2`
- [ ] `k expose deploy web --port=80 --type=NodePort`
- [ ] `k get endpoints web-svc`
- [ ] `k describe svc web-svc | grep Selector`
- [ ] `k get pods --show-labels`

---

## 📖 참고 문서

- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Connecting Applications with Services](https://kubernetes.io/docs/tutorials/services/connect-applications-service/)
- [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)

## 📝 문제 풀이

- [CKAD-exercises: Pod Design](https://github.com/dgkanatsios/CKAD-exercises/blob/main/d.pod_design.md)
- [CKAD-exercises: Services](https://github.com/dgkanatsios/CKAD-exercises/blob/main/e.services.md) -- 처음 절반만

---

## 💡 오늘의 핵심 한 줄

> **`k expose deploy <name> --port=80 --type=ClusterIP`** + **selector <-> label 매칭** -- Service 문제의 90%는 이 두 가지로 풀린다.
