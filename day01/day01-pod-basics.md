# Day 1 — Setup + Pod 기초

> **도메인**: Application Design & Build (Pod 부분)
> **대상**: CKAD 시험 준비 수강생
> **소요 시간**: 약 2시간 (개념 50분 + 실습 60분 + 챌린지 10분)

---

## 🎯 학습 목표

이 강의를 마치면 다음을 할 수 있습니다:

- **Kubernetes 클러스터의 구조**를 설명하고, API 요청이 Pod 생성까지 이어지는 흐름을 이해합니다.
- **Pod의 라이프사이클**과 핵심 특성(일회성, IP 휘발성, 공유 자원)을 설명할 수 있습니다.
- **Imperative + Declarative 조합 패턴**(dry-run → yaml 수정 → apply)을 손에 익혀 시험에서 빠르게 사용합니다.
- **Label/Selector**를 활용하여 리소스를 분류하고 필터링할 수 있습니다.
- **Namespace**를 사용한 리소스 격리와 cluster-scoped 리소스의 차이를 구분합니다.

---

## 📚 개념 정리

### 1. Kubernetes란?

Kubernetes(K8s)는 **컨테이너 오케스트레이션 플랫폼**입니다. 한 문장으로 요약하면 "수많은 컨테이너를 어디에, 어떻게, 얼마나 띄울지 자동으로 관리하는 시스템"입니다.

#### 왜 필요한가? — 실무 시나리오

여러분이 쇼핑몰 백엔드를 운영한다고 가정해 봅시다. Docker 컨테이너 10개를 3대의 서버에 직접 배포하고 있습니다. 다음과 같은 문제가 매일 발생합니다:

| 상황 | Docker만 사용 | Kubernetes 사용 |
|------|--------------|----------------|
| 컨테이너가 OOM으로 죽음 | 수동 재시작 또는 스크립트 작성 | **자동 재시작** (restartPolicy) |
| 서버 1대가 다운 | 수동으로 다른 서버에 컨테이너 이전 | **자동 재배치** (Scheduler) |
| 트래픽 급증 (블랙프라이데이) | 수동 스케일아웃 | **자동 스케일링** (HPA) |
| 새 버전 배포 중 장애 | 롤백 스크립트 직접 작성 | **자동 롤백** (Deployment) |
| 설정값 변경 | 모든 서버에 SSH 접속하여 변경 | **ConfigMap/Secret으로 중앙 관리** |

Kubernetes는 이러한 운영 부담을 **선언형(Declarative) 방식**으로 해결합니다. "원하는 상태"를 정의하면 Kubernetes가 "현재 상태"를 그에 맞추어 자동으로 조정합니다.

#### 섹션 요약

| 키워드 | 설명 |
|--------|------|
| 컨테이너 오케스트레이션 | 다수 컨테이너의 배포, 스케일링, 관리를 자동화 |
| 선언형 관리 | "원하는 상태"를 선언하면 K8s가 현재 상태를 자동 조정 |
| 자동 복구 | 컨테이너 장애 시 자동 재시작 및 재배치 |

---

### 2. 클러스터 구조와 API 요청 흐름

Kubernetes 클러스터는 **Control Plane**과 **Worker Node**로 구성됩니다. 각 컴포넌트의 역할을 정확히 이해하면 디버깅 시 "내 요청이 어디서 막혔는가"를 빠르게 파악할 수 있습니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                        Control Plane                            │
│                                                                 │
│  ┌──────────────┐  ┌──────────┐  ┌───────────┐  ┌───────────┐  │
│  │ kube-apiserver│  │   etcd   │  │ scheduler │  │ controller│  │
│  │ (API 게이트  │  │ (상태    │  │ (배치     │  │ -manager  │  │
│  │  웨이)       │  │  저장소) │  │  결정)    │  │ (상태조정)│  │
│  └──────┬───────┘  └─────┬────┘  └─────┬─────┘  └─────┬─────┘  │
│         │                │             │               │        │
│         └────────────────┴─────────────┴───────────────┘        │
│                          │                                      │
└──────────────────────────┼──────────────────────────────────────┘
                           │ (HTTPS)
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
   │ Worker Node 1│  │ Worker Node 2│  │ Worker Node 3│
   │             │  │             │  │             │
   │  kubelet    │  │  kubelet    │  │  kubelet    │
   │  kube-proxy │  │  kube-proxy │  │  kube-proxy │
   │  containerd │  │  containerd │  │  containerd │
   │             │  │             │  │             │
   │  [Pod][Pod] │  │  [Pod][Pod] │  │  [Pod]      │
   └─────────────┘  └─────────────┘  └─────────────┘
```

#### 각 컴포넌트의 역할

| 컴포넌트 | 위치 | 역할 |
|----------|------|------|
| **kube-apiserver** | Control Plane | 모든 요청의 관문. kubectl, kubelet, 다른 컴포넌트 모두 API 서버를 통해 통신합니다. |
| **etcd** | Control Plane | 클러스터의 모든 상태를 저장하는 분산 키-값 저장소입니다. |
| **kube-scheduler** | Control Plane | 새로 생성된 Pod을 어느 노드에 배치할지 결정합니다. (자원, affinity, taint 등 고려) |
| **controller-manager** | Control Plane | 다양한 컨트롤러(Deployment, ReplicaSet 등)를 실행하여 "원하는 상태 = 현재 상태"를 유지합니다. |
| **kubelet** | Worker Node | 각 노드에서 Pod의 실행을 관리합니다. 컨테이너 런타임에 명령을 전달합니다. |
| **kube-proxy** | Worker Node | 서비스의 네트워크 규칙을 관리합니다. (iptables 또는 IPVS) |
| **container runtime** | Worker Node | 실제 컨테이너를 실행합니다. (containerd, CRI-O 등) |

#### `kubectl run nginx --image=nginx` 실행 시 내부 흐름

`k run nginx --image=nginx`를 입력하면 내부적으로 다음과 같은 과정이 일어납니다:

```
사용자: k run nginx --image=nginx
    │
    ▼
① kubectl이 Pod 매니페스트를 생성하여 API 서버에 POST 요청 전송
    │
    ▼
② kube-apiserver가 요청을 인증(Authentication), 인가(Authorization),
   어드미션 컨트롤(Admission Control)을 거쳐 검증
    │
    ▼
③ 검증 통과 → etcd에 Pod 오브젝트 저장 (status: Pending)
    │
    ▼
④ kube-scheduler가 새 Pending Pod을 감지
   → 노드 자원, affinity, taint 등 평가
   → 최적 노드 선택 → Pod의 nodeName 필드 업데이트
    │
    ▼
⑤ 해당 노드의 kubelet이 자신에게 할당된 새 Pod을 감지
   → containerd에게 컨테이너 생성 명령
    │
    ▼
⑥ containerd가 이미지 pull → 컨테이너 시작
    │
    ▼
⑦ kubelet이 Pod 상태를 Running으로 업데이트 → API 서버 → etcd 반영
```

이 흐름을 알면 "Pod이 왜 Pending인가?" → Scheduler 문제(자원 부족, taint), "왜 ImagePullBackOff인가?" → 노드에서 이미지 pull 실패 등의 디버깅이 직관적이 됩니다.

> **CKAD 시험 팁**: CKAD는 개발자 시험이라 Control Plane을 직접 다루지 않습니다. 하지만 `kubectl describe pod`의 Events 섹션을 읽을 때 이 흐름을 알면 문제 원인을 빠르게 파악할 수 있습니다.

#### 섹션 요약

| 구분 | 핵심 포인트 |
|------|------------|
| Control Plane | API 서버(관문), etcd(저장), Scheduler(배치), Controller Manager(조정) |
| Worker Node | kubelet(Pod 관리), kube-proxy(네트워크), container runtime(실행) |
| 요청 흐름 | kubectl → API 서버 → etcd → Scheduler → kubelet → containerd |

---

### 3. Pod = Kubernetes 최소 실행 단위

Pod은 Kubernetes에서 **생성하고 관리할 수 있는 가장 작은 배포 단위**입니다. 하나의 Pod 안에는 하나 이상의 컨테이너가 들어갑니다.

#### 왜 컨테이너를 직접 안 쓰고 Pod으로 감싸는가?

**이유 1: 공유 자원 — Sidecar 패턴의 기반**

같은 Pod 내 컨테이너들은 다음을 공유합니다:

- **네트워크 네임스페이스**: 같은 IP를 사용하며, 서로 `localhost`로 접근 가능합니다.
- **볼륨**: 같은 스토리지를 마운트하여 데이터를 교환할 수 있습니다.
- **IPC 네임스페이스**: 프로세스 간 통신이 가능합니다.

이 특성 덕분에 **sidecar 패턴**(로그 수집, 프록시, 모니터링 에이전트)을 자연스럽게 구현할 수 있습니다.

```
┌──────────────── Pod (IP: 10.42.0.15) ────────────────┐
│                                                       │
│  ┌─────────────────┐    ┌─────────────────────────┐   │
│  │ app container   │    │ sidecar container       │   │
│  │ (nginx:1.27)    │    │ (fluentd — 로그 수집)   │   │
│  │                 │    │                         │   │
│  │ :80 ◄──────────►│    │ localhost:80에서         │   │
│  │                 │    │ 로그를 읽어 전송         │   │
│  └────────┬────────┘    └────────┬────────────────┘   │
│           │                      │                    │
│           └──────┬───────────────┘                    │
│                  ▼                                    │
│          [공유 볼륨: /var/log/nginx]                   │
└───────────────────────────────────────────────────────┘
```

**이유 2: 추상화 레이어**

Pod은 컨테이너 런타임(containerd, CRI-O 등)에 종속되지 않는 Kubernetes 고유의 추상화 단위입니다. 런타임이 바뀌어도 Pod 명세는 그대로 사용할 수 있습니다.

#### Pod 라이프사이클

Pod은 생성부터 종료까지 다음과 같은 Phase를 거칩니다:

```
  생성 요청
     │
     ▼
  Pending ──────── (스케줄링 대기 / 이미지 다운로드 중)
     │
     ▼
  Running ──────── (1개 이상의 컨테이너가 실행 중)
     │
     ├──► Succeeded ── (모든 컨테이너가 정상 종료, exit 0)
     │
     └──► Failed ───── (컨테이너가 비정상 종료, exit != 0)
```

**자주 보게 되는 컨테이너 상태**:

| 상태 | 의미 | 주요 원인 |
|------|------|-----------|
| **Pending** | 스케줄링 대기 중 | 노드 자원 부족, 이미지 pull 대기 |
| **Running** | 정상 실행 중 | — |
| **CrashLoopBackOff** | 반복적으로 시작-종료-재시작 | 앱 오류, 잘못된 command, 설정 누락 |
| **ImagePullBackOff** | 이미지 pull 실패 | 이미지 이름 오타, private registry 인증 실패 |
| **ErrImagePull** | 이미지 pull 첫 실패 | 이미지 존재하지 않음 |
| **OOMKilled** | 메모리 초과로 종료 | 컨테이너 메모리 제한 초과 |
| **Completed** | 정상 종료 | Job/CronJob의 정상 완료 |

#### Pod의 핵심 특성 (반드시 기억하세요)

1. **일회용(Ephemeral)**: Pod이 죽으면 같은 Pod이 부활하지 않습니다. 새로운 Pod이 새로운 이름과 IP로 생성됩니다.
2. **IP 휘발성**: 새 Pod = 새 IP입니다. 그래서 Pod IP에 직접 의존하면 안 됩니다 → **Service** 오브젝트가 필요합니다.
3. **직접 만드는 일은 거의 없음**: 실무에서는 Deployment, StatefulSet 같은 컨트롤러가 Pod을 관리합니다. Pod을 직접 만드는 경우는 디버깅이나 일회성 작업뿐입니다.

> **CKAD 시험 팁**: 시험에서는 Pod을 직접 생성하는 문제가 자주 나옵니다. 하지만 실무에서는 Deployment를 통해 관리한다는 점을 기억하세요. 시험 문제에서 "create a Pod"이라고 하면 `k run`을 사용하고, "create a Deployment"라고 하면 `k create deployment`를 사용합니다.

#### 섹션 요약

| 키워드 | 설명 |
|--------|------|
| Pod | K8s 최소 배포 단위. 1개 이상의 컨테이너 포함 |
| 공유 자원 | 같은 Pod 내 컨테이너는 네트워크, 볼륨, IPC를 공유 |
| 라이프사이클 | Pending → Running → Succeeded/Failed |
| 일회성 | Pod은 재생성되지 않고, 새 Pod이 새 IP로 생성됨 |

---

### 4. Namespace = 가상 클러스터 분리

Namespace는 하나의 물리 클러스터 안에서 **리소스를 논리적으로 격리**하는 단위입니다.

#### 왜 필요한가? — 실무 시나리오

여러분의 회사에서 하나의 Kubernetes 클러스터를 **개발팀, QA팀, 운영팀**이 함께 사용한다고 가정합시다. 팀마다 같은 이름의 리소스(예: `nginx` Pod)를 만들 수 있어야 하고, 서로의 리소스를 실수로 삭제하면 안 됩니다. Namespace는 이러한 격리를 제공합니다.

```
┌──────────────────── Kubernetes 클러스터 ────────────────────┐
│                                                             │
│  ┌─── ns: dev ───┐  ┌─── ns: staging ─┐  ┌── ns: prod ──┐ │
│  │ Pod: nginx    │  │ Pod: nginx      │  │ Pod: nginx   │ │
│  │ Svc: web-svc  │  │ Svc: web-svc    │  │ Svc: web-svc │ │
│  │ CM: app-config│  │ CM: app-config  │  │ CM: app-config│ │
│  └───────────────┘  └─────────────────┘  └──────────────┘ │
│                                                             │
│  [Cluster-scoped: Node, PV, ClusterRole — 격리 안 됨]       │
└─────────────────────────────────────────────────────────────┘
```

#### 격리되는 것 vs 격리되지 않는 것

| 구분 | 리소스 예시 |
|------|------------|
| **Namespace-scoped** (격리됨) | Pod, Service, Deployment, ConfigMap, Secret, PVC, Role, RoleBinding, ServiceAccount |
| **Cluster-scoped** (격리 안 됨) | Node, PersistentVolume, ClusterRole, ClusterRoleBinding, Namespace 자체, StorageClass |

#### 기본 제공 Namespace

| Namespace | 용도 |
|-----------|------|
| `default` | 명시적으로 namespace를 지정하지 않으면 여기에 생성됩니다. |
| `kube-system` | Kubernetes 시스템 컴포넌트가 실행됩니다. (coredns, kube-proxy 등) |
| `kube-public` | 모든 사용자가 읽을 수 있는 공개 리소스입니다. |
| `kube-node-lease` | 노드의 heartbeat 정보를 저장합니다. |

> **CKAD 시험 팁**: 시험에서 문제마다 다른 namespace를 사용하는 경우가 많습니다. 문제를 풀기 전에 반드시 `kubectl config set-context --current --namespace=<ns>`로 올바른 namespace로 전환하세요. 잘못된 namespace에서 작업하면 채점이 되지 않습니다.

#### 섹션 요약

| 키워드 | 설명 |
|--------|------|
| Namespace | 리소스를 논리적으로 격리하는 가상 클러스터 |
| Namespace-scoped | Pod, Service, ConfigMap 등 대부분의 리소스 |
| Cluster-scoped | Node, PV, ClusterRole 등 클러스터 전역 리소스 |

---

### 5. Label & Selector

Kubernetes에서는 ID 참조 대신 **라벨 매칭**으로 리소스를 연결합니다. 이것은 Kubernetes의 가장 핵심적인 메커니즘 중 하나입니다.

#### 왜 필요한가? — 실무 시나리오

Deployment가 "나의 Pod은 어떤 것인가?"를 판단할 때, Service가 "트래픽을 어디로 보낼 것인가?"를 결정할 때, 모두 **Label Selector**를 사용합니다.

```yaml
# Deployment의 selector
selector:
  matchLabels:
    app: web          # ← "app=web 라벨을 가진 Pod이 나의 자식이다"

# Pod Template의 labels
metadata:
  labels:
    app: web          # ← 이 라벨이 있어야 Deployment에 소속됨
```

```
┌── Deployment (selector: app=web) ──────────────────────────────┐
│                                                                │
│   Pod (app=web) ✅ 관리됨                                       │
│   Pod (app=web) ✅ 관리됨                                       │
│   Pod (app=api) ❌ 관리 안 됨 (라벨 불일치)                       │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

#### Label vs Annotation

| 항목 | Label | Annotation |
|------|-------|------------|
| **용도** | 리소스 분류 및 선택 | 메타데이터 첨부 (도구, 설명용) |
| **Selector 사용** | 가능 (matchLabels) | 불가 |
| **예시** | `app: web`, `env: prod` | `description: "메인 웹서버"`, `build-version: "abc123"` |
| **값 제한** | 63자 이내, 알파벳/숫자/- _.로 시작·끝 | 제한 없음 (긴 JSON도 가능) |

#### Selector 문법 정리

| 문법 | 의미 | 예시 |
|------|------|------|
| 등호 | 정확히 일치 | `-l app=web` |
| 부등호 | 불일치 | `-l env!=prod` |
| 집합 기반 (in) | 값이 집합에 포함 | `-l 'tier in (frontend, backend)'` |
| 집합 기반 (notin) | 값이 집합에 미포함 | `-l 'tier notin (test)'` |
| 다중 조건 | AND 조합 | `-l 'app=web,env=prod'` |

> **주의**: Kubernetes에서 "왜 안 되지?" 싶을 때 **70%는 Label 미스매치**입니다. Service가 Pod에 트래픽을 보내지 않거나, Deployment가 Pod을 인식하지 못하는 경우 항상 Label을 먼저 확인하세요.

#### 섹션 요약

| 키워드 | 설명 |
|--------|------|
| Label | 리소스에 부착하는 키-값 쌍. 분류 및 선택에 사용 |
| Selector | Label을 기준으로 리소스를 필터링하는 메커니즘 |
| Annotation | 선택에 사용되지 않는 메타데이터 첨부용 키-값 쌍 |

---

### 6. Imperative vs Declarative

Kubernetes 리소스를 관리하는 두 가지 방식을 이해해야 합니다.

| 방식 | 설명 | 예시 | 장점 | 단점 |
|------|------|------|------|------|
| **Imperative (명령형)** | "이것을 해라"고 직접 명령 | `k run`, `k create`, `k scale` | 빠르고 간단함 | 재현 어려움, 히스토리 없음 |
| **Declarative (선언형)** | "이런 상태여야 한다"를 파일로 선언 | `k apply -f file.yaml` | 버전관리 가능, 재현 가능 | YAML 작성 시간 필요 |

#### 왜 필요한가? — 실무 시나리오

실무에서는 **Declarative**가 표준입니다. Git에 YAML 파일을 커밋하고, CI/CD 파이프라인에서 `kubectl apply`를 실행하여 배포합니다. (GitOps)

하지만 CKAD 시험에서는 YAML을 처음부터 손으로 쓰기에는 시간이 부족합니다. 따라서 **Imperative로 YAML 스캐폴드를 생성하고, 필요한 부분만 수정한 뒤 Declarative로 적용하는 하이브리드 패턴**이 가장 효율적입니다.

#### 시험 황금 패턴 (반드시 체득하세요)

```bash
# Step 1: Imperative로 YAML 뽑기 (실제 생성하지 않음)
k run nginx --image=nginx --dry-run=client -o yaml > pod.yaml

# Step 2: 필요한 부분 수정
vim pod.yaml

# Step 3: Declarative로 적용
k apply -f pod.yaml
```

이 세 단계를 **손가락이 자동으로 칠 때까지** 반복 연습하세요. CKAD 시험 전체에서 가장 자주 사용하는 패턴입니다.

#### 섹션 요약

| 키워드 | 설명 |
|--------|------|
| Imperative | 직접 명령을 내리는 방식 (`k run`, `k create`) |
| Declarative | 원하는 상태를 YAML로 정의하고 `k apply`로 적용 |
| 황금 패턴 | dry-run으로 YAML 생성 → vim으로 수정 → apply로 적용 |

---

### 7. dry-run 옵션 이해

`--dry-run=client` 옵션은 **"실제로 생성하지 말고 YAML만 출력해 달라"**는 의미입니다. 여기에 `-o yaml`을 조합하면 리소스 템플릿을 빠르게 만들 수 있습니다.

#### dry-run의 두 가지 모드

| 옵션 | 동작 |
|------|------|
| `--dry-run=client` | 클라이언트(kubectl)에서만 검증. API 서버에 요청을 보내지 않습니다. |
| `--dry-run=server` | API 서버에 요청을 보내어 검증하지만, 실제 저장(etcd)은 하지 않습니다. |

CKAD 시험에서는 `--dry-run=client`가 더 빠르고 실용적입니다.

> **CKAD 시험 팁**: 매번 `--dry-run=client -o yaml`을 타이핑하기 번거로우므로, 환경 변수로 등록하여 사용합니다.
>
> ```bash
> export do="--dry-run=client -o yaml"
>
> # 사용 예:
> k run nginx --image=nginx $do > pod.yaml
> k create deployment web --image=nginx $do > deploy.yaml
> ```
>
> 시험 시작 직후 가장 먼저 이 alias를 세팅하세요. (시험 환경에서 `.bashrc`에 추가하면 터미널을 새로 열어도 유지됩니다.)

#### 섹션 요약

| 키워드 | 설명 |
|--------|------|
| `--dry-run=client` | 클라이언트에서만 검증, API 서버 미전송 |
| `--dry-run=server` | API 서버에서 검증, etcd 미저장 |
| `$do` alias | `--dry-run=client -o yaml`을 환경변수로 저장하여 빠른 사용 |

---

## 🛠 실습

> **실습 전 안내**: 모든 실습은 순서대로 진행합니다. 각 실습의 **시나리오**, **수행 단계**, **기대 결과**, **왜 이렇게 동작하는지** 설명을 확인하세요.

### 사전 준비

#### Step 1 — K3d 클러스터 생성

```bash
# K3d 설치 (이미 했다면 스킵)
brew install k3d

# 클러스터 생성 (약 30초)
k3d cluster create ckad

# 노드 확인
kubectl get nodes
```

**기대 결과**:
```
NAME                 STATUS   ROLES                  AGE   VERSION
k3d-ckad-server-0    Ready    control-plane,master   30s   v1.31.x+k3s1
```

**왜 이렇게 동작하는가**: K3d는 Docker 컨테이너 안에서 K3s(경량 Kubernetes)를 실행합니다. 실제 VM 없이도 로컬에서 완전한 Kubernetes 클러스터를 사용할 수 있습니다.

```bash
# 시스템 Pod 확인 (모두 Running이어야 합니다)
kubectl get pods -n kube-system
```

**기대 결과**: `coredns`, `local-path-provisioner`, `metrics-server` 등이 모두 `Running` 상태여야 합니다.

#### Step 2 — Alias 세팅

```bash
echo 'alias k=kubectl' >> ~/.zshrc
echo 'alias kn="kubectl config set-context --current --namespace"' >> ~/.zshrc
echo 'export do="--dry-run=client -o yaml"' >> ~/.zshrc
echo 'source <(kubectl completion zsh)' >> ~/.zshrc
echo 'complete -o default -F __start_kubectl k' >> ~/.zshrc
source ~/.zshrc
```

**확인**:
```bash
k version --short    # 'k' 단축 동작 확인
echo $do             # --dry-run=client -o yaml 출력되어야 합니다
```

> **CKAD 시험 팁**: 실제 시험 환경에서는 `alias k=kubectl`과 자동완성이 이미 설정되어 있습니다. 하지만 `$do` alias는 직접 설정해야 합니다. 시험 시작 후 바로 `export do="--dry-run=client -o yaml"`을 입력하세요.

---

### 실습 1 — 첫 Pod 만들기

#### 시나리오

> 당신은 DevOps 엔지니어입니다. 개발팀에서 "day1"이라는 전용 네임스페이스에 nginx 웹서버를 띄워달라고 요청했습니다. Pod의 상태를 확인하고, 컨테이너 내부에 접속하여 nginx가 정상적으로 동작하는지 검증하세요.

#### 수행 단계

```bash
# 1. 연습용 네임스페이스 생성
k create ns day1

# 2. 현재 컨텍스트의 기본 네임스페이스를 day1으로 변경
kn day1

# 3. Imperative로 Pod 생성
k run nginx --image=nginx:1.27

# 4. Pod 상태 확인 — 기본
k get pods

# 5. Pod 상태 확인 — 상세 (IP, Node 정보 포함)
k get pods -o wide

# 6. Pod의 전체 YAML 정의 확인
k get pod nginx -o yaml | head -30

# 7. Pod 상세 정보 (Events 포함)
k describe pod nginx

# 8. Pod 컨테이너 내부 접속
k exec -it nginx -- sh

# 컨테이너 내부에서:
ls /usr/share/nginx/html    # index.html이 보여야 합니다
curl localhost:80            # nginx 기본 페이지 출력
ps aux                       # nginx 프로세스 확인
exit

# 9. 컨테이너 로그 확인
k logs nginx
```

#### 기대 결과

| 명령어 | 기대 결과 |
|--------|----------|
| `k get pods` | `nginx` Pod이 `Running` 상태, `READY 1/1` |
| `k get pods -o wide` | Pod IP(예: 10.42.0.x), Node 이름 확인 가능 |
| `k exec -it nginx -- sh` → `curl localhost:80` | nginx 기본 환영 페이지 HTML 출력 |
| `k logs nginx` | nginx 접속 로그 출력 |

#### 왜 이렇게 동작하는가

- `k run nginx --image=nginx:1.27`은 **Imperative 명령**으로 Pod 오브젝트를 직접 생성합니다.
- `k exec`은 kubelet을 통해 컨테이너 내부에 프로세스를 실행합니다. `-it` 플래그는 Interactive + TTY를 의미합니다.
- `k logs`는 컨테이너의 stdout/stderr를 읽어옵니다. 컨테이너가 로그를 stdout으로 출력해야 확인 가능합니다.

---

### 실습 2 — dry-run 패턴 연습

#### 시나리오

> 팀에서 busybox 컨테이너를 사용한 디버깅 Pod을 만들어달라고 요청했습니다. 단, YAML 파일로 관리할 수 있어야 합니다. dry-run 패턴을 사용하여 YAML을 먼저 생성하고, 이를 적용하세요.

#### 수행 단계

```bash
# 1. busybox Pod의 YAML 생성 (실제 생성하지 않음)
k run busybox --image=busybox $do --command -- sleep 3600 > busybox.yaml

# 2. 생성된 YAML 확인
cat busybox.yaml

# 3. YAML로 Pod 생성
k apply -f busybox.yaml

# 4. Pod 상태 확인
k get pods

# 5. busybox 컨테이너에서 명령 실행
k exec busybox -- hostname
k exec busybox -- date

# 6. 정리
k delete pod busybox
```

#### 기대 결과

| 명령어 | 기대 결과 |
|--------|----------|
| `cat busybox.yaml` | `kind: Pod`, `image: busybox`, `command: ["sleep", "3600"]`이 포함된 YAML |
| `k get pods` | `busybox` Pod이 `Running` 상태 |
| `k exec busybox -- hostname` | `busybox` 출력 |

#### 왜 이렇게 동작하는가

- `--dry-run=client`는 kubectl이 API 서버에 요청을 보내지 않고 YAML만 생성합니다.
- `--command -- sleep 3600`에서 `--`는 "kubectl 옵션의 끝"을 의미하며, 그 뒤의 모든 것이 컨테이너에서 실행할 명령어입니다.
- busybox는 기본 명령이 `sh`인데 바로 종료되므로, `sleep 3600`으로 1시간 동안 살아있게 합니다. 이것이 없으면 Pod이 즉시 `Completed`로 전환됩니다.

> **CKAD 시험 팁**: `$do`를 사용하면 `k run busybox --image=busybox $do --command -- sleep 3600 > busybox.yaml`처럼 한 줄로 YAML을 뽑을 수 있습니다. 이 패턴은 시험에서 초 단위로 시간을 절약해 줍니다.

---

### 실습 3 — YAML 수정 후 적용 패턴

#### 시나리오

> 팀에서 Redis 서버를 배포해야 합니다. 환경변수로 `APP_MODE=production`과 `APP_VERSION=1.0`을 설정해야 합니다. dry-run으로 기본 YAML을 생성하고, 환경변수를 추가한 후 적용하세요.

#### 수행 단계

```bash
# 1. Redis Pod YAML 생성
k run redis --image=redis:7 $do > redis.yaml
```

`redis.yaml`을 열어 `env` 필드를 추가합니다:

```bash
vim redis.yaml
```

다음과 같이 `containers` 섹션에 `env`를 추가하세요:

```yaml
spec:
  containers:
  - name: redis
    image: redis:7
    env:                          # ← 이 부분을 추가
    - name: APP_MODE
      value: "production"
    - name: APP_VERSION
      value: "1.0"
```

```bash
# 2. 수정된 YAML 적용
k apply -f redis.yaml

# 3. 환경변수 확인
k exec redis -- env | grep APP_
```

#### 기대 결과

```
APP_MODE=production
APP_VERSION=1.0
```

#### 왜 이렇게 동작하는가

- `env` 필드는 컨테이너 시작 시 환경변수를 주입합니다. Docker의 `-e` 옵션과 동일한 역할입니다.
- `k exec redis -- env`는 컨테이너 내부에서 `env` 명령을 실행하여 모든 환경변수를 출력합니다. `grep APP_`로 우리가 설정한 변수만 필터링합니다.
- 실무에서는 환경변수를 직접 YAML에 넣기보다 **ConfigMap**이나 **Secret**을 사용합니다. (Day 3에서 다룹니다.)

---

### 실습 4 — Label 다루기

#### 시나리오

> 클러스터에 여러 종류의 Pod이 실행되고 있습니다. 운영팀에서 "프론트엔드" Pod만 빠르게 조회하고 싶어합니다. Label을 사용하여 Pod을 분류하고 필터링하는 방법을 익히세요.

#### 수행 단계

```bash
# 1. 라벨 추가
k label pod nginx tier=frontend env=dev

# 2. 등호 기반 필터링
k get pods -l tier=frontend
k get pods -l env=dev

# 3. 모든 라벨 표시
k get pods --show-labels

# 4. 집합 기반 selector
k get pods -l 'tier in (frontend, backend)'
k get pods -l env!=prod
k get pods -l 'tier=frontend,env=dev'    # AND 조건

# 5. 라벨 변경 (--overwrite 필수)
k label pod nginx env=staging --overwrite

# 6. 변경 확인
k get pod nginx --show-labels

# 7. 라벨 제거 (키 뒤에 - 붙이기)
k label pod nginx env-

# 8. 제거 확인
k get pod nginx --show-labels
```

#### 기대 결과

| 명령어 | 기대 결과 |
|--------|----------|
| `k get pods -l tier=frontend` | nginx Pod만 출력 |
| `k get pod nginx --show-labels` (변경 후) | `env=staging,tier=frontend` |
| `k get pod nginx --show-labels` (제거 후) | `tier=frontend` (env 없음) |

#### 왜 이렇게 동작하는가

- Label은 K8s 리소스의 메타데이터에 부착되는 **키-값 쌍**입니다. 리소스 생성 후에도 자유롭게 추가/수정/삭제가 가능합니다.
- `--overwrite` 플래그 없이 이미 존재하는 라벨을 변경하면 에러가 발생합니다. 이는 실수로 라벨을 덮어쓰는 것을 방지하기 위함입니다.
- 라벨 제거 시 `key-` 구문은 "이 키를 삭제해 달라"는 의미입니다. (값이 아닌 키 자체를 제거)

---

### 실습 5 — Namespace 격리 확인

#### 시나리오

> 팀에서 새로운 프로젝트를 위해 별도의 네임스페이스가 필요합니다. 같은 이름의 Pod이 서로 다른 네임스페이스에 공존할 수 있는지 확인하세요.

#### 수행 단계

```bash
# 1. 별도 네임스페이스 생성
k create ns day1-other

# 2. 새 네임스페이스에 같은 이름의 Pod 생성 (충돌하지 않음)
k run nginx --image=nginx -n day1-other

# 3. 각 네임스페이스의 Pod 확인
k get pods -n day1
k get pods -n day1-other

# 4. 전체 네임스페이스에서 nginx Pod 조회
k get pods --all-namespaces | grep nginx
```

#### 기대 결과

```
day1          nginx   1/1   Running   0   ...
day1-other    nginx   1/1   Running   0   ...
```

두 개의 `nginx` Pod이 서로 다른 네임스페이스에 독립적으로 존재합니다.

#### 왜 이렇게 동작하는가

- 네임스페이스는 **이름 충돌을 방지**합니다. 같은 네임스페이스 안에서는 같은 종류의 리소스가 같은 이름을 가질 수 없지만, 다른 네임스페이스에서는 가능합니다.
- `--all-namespaces` (또는 `-A`)는 모든 네임스페이스의 리소스를 조회합니다.
- 네임스페이스 간에도 네트워크 통신은 가능합니다. (NetworkPolicy로 별도 차단하지 않는 한) 서비스 DNS는 `<service>.<namespace>.svc.cluster.local` 형태입니다.

---

### 실습 6 — Pod 상태 이상 관찰 및 디버깅

#### 시나리오

> 동료가 "Pod이 제대로 뜨지 않아요"라고 보고했습니다. 의도적으로 실패하는 Pod을 만들어 보면서 디버깅 방법을 익히세요.

#### Case A: 잘못된 이미지 이름 (ImagePullBackOff)

```bash
# 1. 존재하지 않는 이미지로 Pod 생성
k run bad-image --image=nginx-typo

# 2. 상태 변화를 실시간으로 관찰 (Ctrl+C로 종료)
k get pods -w
```

**기대 결과**:
```
NAME        READY   STATUS              RESTARTS   AGE
bad-image   0/1     ContainerCreating   0          2s
bad-image   0/1     ErrImagePull        0          5s
bad-image   0/1     ImagePullBackOff    0          18s
```

```bash
# 3. Events 섹션에서 원인 확인
k describe pod bad-image | tail -20
# → "Failed to pull image "nginx-typo"" 메시지 확인

# 4. 정리
k delete pod bad-image
```

**왜 이렇게 동작하는가**: kubelet이 containerd에게 이미지 pull을 요청했으나, `nginx-typo`라는 이미지가 Docker Hub에 존재하지 않습니다. 첫 실패 시 `ErrImagePull`, 이후 재시도 간격을 점점 늘리며 `ImagePullBackOff` 상태가 됩니다.

#### Case B: 잘못된 명령어 (CrashLoopBackOff)

```bash
# 1. 존재하지 않는 명령어로 Pod 생성
k run bad-cmd --image=busybox --command -- /bin/nonexistent

# 2. 상태 관찰
k get pods -w
```

**기대 결과**:
```
NAME      READY   STATUS              RESTARTS   AGE
bad-cmd   0/1     ContainerCreating   0          2s
bad-cmd   0/1     Error               0          3s
bad-cmd   0/1     CrashLoopBackOff    1          18s
```

```bash
# 3. 로그 확인 (이전 실행 로그)
k logs bad-cmd --previous

# 4. Events 확인
k describe pod bad-cmd | tail -15

# 5. 정리
k delete pod bad-cmd
```

**왜 이렇게 동작하는가**: 컨테이너가 시작되자마자 `/bin/nonexistent` 명령을 찾지 못하고 종료됩니다 (exit code != 0). Kubernetes의 기본 `restartPolicy: Always`에 의해 재시작을 시도하지만, 매번 같은 이유로 실패합니다. 재시작 간격이 점점 길어지며(10s → 20s → 40s → ...) `CrashLoopBackOff` 상태가 됩니다.

#### Case C: 리소스 부족으로 인한 OOMKilled (참고)

```bash
# 메모리 제한을 매우 작게 설정하여 OOM 유발
k run oom-test --image=nginx $do > oom.yaml
```

`oom.yaml`에 다음을 추가하세요:

```yaml
spec:
  containers:
  - name: oom-test
    image: nginx
    resources:
      limits:
        memory: "5Mi"     # 매우 작은 메모리 제한
```

```bash
k apply -f oom.yaml
k get pods -w
# → OOMKilled 상태 관찰
k describe pod oom-test | tail -20

# 정리
k delete pod oom-test
rm oom.yaml
```

**왜 이렇게 동작하는가**: nginx는 시작에 약 20-30Mi의 메모리가 필요한데, 5Mi로 제한했으므로 커널의 OOM Killer가 프로세스를 강제 종료합니다.

> **CKAD 시험 팁**: 시험에서 Pod이 정상적으로 뜨지 않으면 다음 순서로 디버깅하세요:
> 1. `k get pods` — 현재 상태 확인
> 2. `k describe pod <name>` — Events 섹션에서 원인 파악
> 3. `k logs <name>` — 컨테이너 로그 확인 (CrashLoopBackOff이면 `--previous` 추가)

#### 디버깅 치트시트

| 상태 | 확인 명령어 | 흔한 원인 |
|------|------------|-----------|
| ImagePullBackOff | `k describe pod` → Events | 이미지 이름 오타, private registry 인증 |
| CrashLoopBackOff | `k logs --previous` | 잘못된 command, 설정 누락, 앱 버그 |
| Pending | `k describe pod` → Events | 노드 자원 부족, nodeSelector 불일치 |
| OOMKilled | `k describe pod` → Last State | memory limit 너무 작음 |
| CreateContainerConfigError | `k describe pod` → Events | ConfigMap/Secret 참조 오류 |

---

### 정리

```bash
# 모든 실습 리소스 정리
k delete pod --all -n day1
k delete ns day1
k delete ns day1-other
```

---

## 🎯 미니 챌린지 (10분 타이머)

> 타이머를 10분으로 설정한 뒤 아래 문제를 순서대로 풀어보세요. 시험처럼 문서를 검색하지 않고 기억만으로 풀어야 합니다.

#### 문제

```
1. "challenge1" 네임스페이스를 생성하세요.
2. 기본 네임스페이스를 "challenge1"으로 전환하세요.
3. nginx:1.27 이미지로 "web" Pod을 생성하세요.
4. "web" Pod에 라벨을 추가하세요: tier=front, env=test
5. tier=front 라벨로 Pod을 필터링하여 조회하세요.
6. busybox Pod을 dry-run으로 yaml 파일(busybox.yaml)로 생성하세요.
   (명령어: sleep 3600)
7. busybox.yaml에 환경변수 USER=ckad를 추가한 후 적용하세요.
8. busybox 컨테이너 안에서 echo $USER를 실행하여 "ckad"가 출력되는지 확인하세요.
9. 모든 리소스를 정리하세요. (네임스페이스 삭제)
```

#### 풀이 힌트 (먼저 시도한 후 확인하세요)

<details>
<summary>힌트 보기</summary>

```bash
# 1
k create ns challenge1

# 2
kn challenge1

# 3
k run web --image=nginx:1.27

# 4
k label pod web tier=front env=test

# 5
k get pods -l tier=front

# 6
k run busybox --image=busybox $do --command -- sleep 3600 > busybox.yaml

# 7 (vim으로 env 추가 후)
k apply -f busybox.yaml

# 8
k exec busybox -- sh -c 'echo $USER'

# 9
k delete ns challenge1
```

</details>

**10분 안에 끝나면 Day 1 합격입니다.**

---

## 🔥 심화 트러블슈팅 챌린지

아래 YAML을 적용하면 Pod이 정상적으로 뜨지 않습니다. 원인을 찾고 수정하세요.

#### 챌린지 1: 이미지 문제

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug1
spec:
  containers:
  - name: app
    image: ngnix:latest    # ← 어딘가 문제가 있습니다
```

<details>
<summary>정답 보기</summary>

**원인**: 이미지 이름이 `ngnix`로 오타입니다. 올바른 이름은 `nginx`입니다.

**수정**: `image: nginx:latest`

**디버깅 방법**: `k describe pod debug1` → Events에서 "Failed to pull image" 확인

</details>

#### 챌린지 2: 명령어 문제

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug2
spec:
  containers:
  - name: app
    image: busybox
    command: ["sleeeep", "3600"]    # ← 어딘가 문제가 있습니다
```

<details>
<summary>정답 보기</summary>

**원인**: `sleeeep`은 존재하지 않는 명령어입니다. `sleep`이 올바릅니다.

**수정**: `command: ["sleep", "3600"]`

**디버깅 방법**: `k logs debug2` 또는 `k logs debug2 --previous`에서 "exec: sleeeep: not found" 확인

</details>

#### 챌린지 3: 포트 충돌 문제

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug3
spec:
  containers:
  - name: web1
    image: nginx
    ports:
    - containerPort: 80
  - name: web2
    image: nginx
    ports:
    - containerPort: 80    # ← 같은 Pod 안에서 같은 포트?
```

<details>
<summary>정답 보기</summary>

**원인**: 같은 Pod 내의 컨테이너는 네트워크 네임스페이스를 공유하므로, 두 컨테이너가 같은 포트(80)를 바인딩하려 하면 두 번째 컨테이너가 실패합니다.

**수정**: 두 번째 컨테이너의 nginx 설정을 바꾸거나, 다른 이미지를 사용합니다.

**디버깅 방법**: `k describe pod debug3` → 두 번째 컨테이너의 상태가 CrashLoopBackOff, `k logs debug3 -c web2`에서 "bind: address already in use" 확인

</details>

---

## ✅ 자가 점검

### 개념 확인

아래 질문에 답할 수 있어야 합니다. 답변을 적어보고 틀린 부분이 있는지 확인하세요.

- [ ] Pod 안에 컨테이너가 여러 개 들어갈 수 있는 이유와 공유하는 자원 3가지는?
- [ ] Pod IP가 휘발성인 이유는? 이 문제를 해결하기 위해 무엇을 사용하나?
- [ ] `k run` 뒤에 `$do`를 붙이면 어떻게 되나?
- [ ] `--dry-run=client`와 `--dry-run=server`의 차이는?
- [ ] 네임스페이스가 격리하지 못하는 리소스 3개는?
- [ ] K8s에서 Label이 중요한 이유는? Label과 Annotation의 차이는?
- [ ] Imperative와 Declarative 패턴을 언제 어떻게 조합하나?
- [ ] Pod이 CrashLoopBackOff 상태일 때 디버깅 순서는?
- [ ] `kubectl run nginx --image=nginx` 입력 시 내부적으로 일어나는 6단계 흐름을 설명할 수 있나?

### 명령어 (보지 않고 칠 수 있어야 합니다)

- [ ] `k run nginx --image=nginx --dry-run=client -o yaml > pod.yaml`
- [ ] `k get pods -l tier=frontend --show-labels`
- [ ] `k label pod nginx env=dev`
- [ ] `k label pod nginx env-` (삭제)
- [ ] `k label pod nginx env=staging --overwrite` (변경)
- [ ] `k exec -it nginx -- sh`
- [ ] `k logs nginx`
- [ ] `k logs nginx --previous`
- [ ] `k describe pod nginx`
- [ ] `k get pods --all-namespaces`
- [ ] `k config set-context --current --namespace=<ns>`

---

## 📖 참고 문서

시험 중에도 Kubernetes 공식 문서를 참조할 수 있습니다. 아래 페이지의 위치를 미리 익혀두세요.

| 주제 | URL |
|------|-----|
| Pod 개념 | [kubernetes.io/docs/concepts/workloads/pods/](https://kubernetes.io/docs/concepts/workloads/pods/) |
| Pod 라이프사이클 | [kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) |
| Namespace | [kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) |
| Labels & Selectors | [kubernetes.io/docs/concepts/overview/working-with-objects/labels/](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) |
| kubectl Cheat Sheet | [kubernetes.io/docs/reference/kubectl/cheatsheet/](https://kubernetes.io/docs/reference/kubectl/cheatsheet/) |

## 📝 추가 문제 풀이

- [CKAD-exercises: Core Concepts](https://github.com/dgkanatsios/CKAD-exercises/blob/main/a.core_concepts.md)

---

## 💡 오늘의 핵심 한 줄

> **`k run <name> --image=<image> --dry-run=client -o yaml > file.yaml`** — 이 패턴이 CKAD 시험 전체의 50%입니다. 손가락이 자동으로 칠 때까지 반복하세요.

---

## 📋 Day 1 학습 완료 체크리스트

| 항목 | 완료 |
|------|------|
| 클러스터 구조와 API 요청 흐름을 설명할 수 있다 | [ ] |
| Pod을 Imperative/Declarative로 생성할 수 있다 | [ ] |
| dry-run → vim → apply 패턴이 손에 익었다 | [ ] |
| Label 추가/변경/삭제/필터링을 자유롭게 할 수 있다 | [ ] |
| Namespace 생성과 전환이 자연스럽다 | [ ] |
| ImagePullBackOff, CrashLoopBackOff 디버깅을 할 수 있다 | [ ] |
| 미니 챌린지를 10분 내에 완료했다 | [ ] |

모든 항목에 체크하셨다면 Day 2로 넘어가세요!
