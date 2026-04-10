# Day 4 — Security + RBAC + Resources

> **도메인**: App Env, Config & Security (25%)
> **목표**: 컨테이너 권한 제어 + RBAC 4종 + 리소스 관리

---

## 🎯 학습 목표

이 강의를 완료하면 다음을 수행할 수 있습니다:

1. **SecurityContext**를 활용하여 Pod/Container 수준의 보안 정책을 설정하고, 컨테이너 탈출/권한 상승 공격에 대비하는 방어 설정을 구성할 수 있습니다.
2. **인증(Authentication)과 인가(Authorization)**의 차이를 명확히 이해하고, ServiceAccount가 API 서버와 통신하는 전체 흐름을 설명할 수 있습니다.
3. **RBAC 4종 리소스**(Role, ClusterRole, RoleBinding, ClusterRoleBinding)를 imperative 방식으로 생성하고, 적절한 조합 패턴을 선택할 수 있습니다.
4. **Resource Requests/Limits**를 설정하고, QoS 클래스(Guaranteed, Burstable, BestEffort)가 어떻게 결정되는지 설명할 수 있습니다.

---

## 📚 개념 정리

### 1. SecurityContext — 컨테이너 보안의 첫 번째 방어선

SecurityContext는 컨테이너의 권한과 보안 설정을 제어하는 핵심 메커니즘입니다. **Pod 레벨**과 **Container 레벨** 두 곳에서 설정할 수 있으며, Container 레벨 설정이 Pod 레벨 설정을 override합니다.

#### 주요 필드 상세

| 필드 | 의미 | 예시 | 설명 |
|------|------|------|------|
| `runAsUser` | 실행 UID | `1000` | 컨테이너 프로세스의 사용자 ID를 지정합니다 |
| `runAsGroup` | 실행 GID | `3000` | 컨테이너 프로세스의 기본 그룹 ID를 지정합니다 |
| `runAsNonRoot` | root 실행 금지 | `true` | UID 0으로 실행 시도 시 컨테이너 시작을 거부합니다 |
| `fsGroup` | 볼륨 파일의 그룹 ID | `2000` | 마운트된 볼륨의 파일 소유 그룹을 설정합니다 |
| `readOnlyRootFilesystem` | 루트 FS 읽기 전용 | `true` | 컨테이너가 자체 파일시스템에 쓰기를 할 수 없게 합니다 |
| `allowPrivilegeEscalation` | 권한 상승 허용 | `false` | setuid 바이너리 등을 통한 권한 상승을 차단합니다 |
| `capabilities` | Linux capability 제어 | `add: ["NET_ADMIN"]` | 세분화된 커널 권한을 부여/제거합니다 |
| `privileged` | 특권 모드 | `true` (매우 위험) | 호스트의 모든 디바이스에 접근 가능합니다 |

#### Pod 레벨 vs Container 레벨 우선순위

```
Pod SecurityContext (기본값 역할)
  └── Container SecurityContext (override)
       └── 최종 적용 값
```

- **Pod 레벨**: `spec.securityContext` — 모든 컨테이너에 공통 적용됩니다.
- **Container 레벨**: `spec.containers[].securityContext` — 해당 컨테이너에만 적용되며, Pod 레벨 설정보다 우선합니다.
- 예를 들어 Pod 레벨에서 `runAsUser: 1000`을 설정하고, 특정 Container에서 `runAsUser: 2000`을 설정하면 해당 컨테이너는 UID 2000으로 실행됩니다.

#### 🔒 실무 보안 사례: 왜 SecurityContext가 중요한가?

**컨테이너 탈출 공격(Container Escape)**

컨테이너가 root(UID 0)로 실행되면, 커널 취약점을 통해 호스트 시스템으로 탈출할 수 있습니다. 실제 사례를 살펴보세요:

- **CVE-2019-5736**: runc 취약점으로 root 권한 컨테이너에서 호스트의 runc 바이너리를 덮어쓰고 호스트에서 임의 명령을 실행할 수 있었습니다.
- **CVE-2020-15257**: containerd 취약점으로 호스트 네트워크 네임스페이스에 접근 가능했습니다.
- `privileged: true`로 실행된 컨테이너는 호스트 커널에 직접 접근이 가능하므로, 공격자가 호스트 파일시스템을 마운트하거나 다른 Pod의 트래픽을 탈취할 수 있습니다.

**권한 상승(Privilege Escalation)**

`allowPrivilegeEscalation: true`(기본값)인 경우, 컨테이너 내부에서 setuid 바이너리를 실행하여 root 권한을 획득할 수 있습니다. 공격자가 컨테이너에 침입한 후 `sudo`, `su` 등의 바이너리를 이용하여 권한을 상승시키는 것을 방지하려면 반드시 `false`로 설정하세요.

**실무 최소 보안 권장 설정**:

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
```

이 설정은 "최소 권한 원칙(Principle of Least Privilege)"을 따르는 기본 보안 기준선입니다.

#### 🐧 Linux Capabilities 간략 설명

전통적인 Unix 시스템에서는 프로세스 권한이 "root(전능)" 또는 "일반 사용자(제한적)" 두 가지뿐이었습니다. Linux Capabilities는 root의 권한을 약 40개의 세분화된 권한으로 분리한 메커니즘입니다.

| Capability | 의미 | 사용 예시 |
|------------|------|-----------|
| `NET_BIND_SERVICE` | 1024 미만 포트 바인딩 | 웹 서버가 80번 포트를 사용해야 할 때 |
| `NET_ADMIN` | 네트워크 설정 변경 | iptables 규칙 수정, 인터페이스 설정 |
| `SYS_TIME` | 시스템 시간 변경 | NTP 동기화 |
| `SYS_PTRACE` | 다른 프로세스 추적 | 디버거 연결 |
| `DAC_OVERRIDE` | 파일 접근 제어 무시 | 파일 권한 무시하고 읽기/쓰기 |
| `SYS_ADMIN` | 매우 광범위한 관리 권한 | 마운트, cgroup 등 (사용을 피하세요) |

**모범 사례**: 모든 capability를 먼저 `drop: ["ALL"]`로 제거한 뒤, 필요한 것만 `add`로 추가하세요.

> **CKAD 시험 팁**: `capabilities`는 **Container 레벨**에서만 설정 가능합니다. Pod 레벨에는 `capabilities` 필드가 없으므로, Pod 레벨에 쓰면 에러가 발생합니다.

```yaml
# Container 레벨에서만 가능
containers:
- name: my-app
  securityContext:
    capabilities:
      drop: ["ALL"]           # 모든 capability 제거
      add: ["NET_BIND_SERVICE"]  # 필요한 것만 추가
```

---

### 2. ServiceAccount — Pod의 신원(Identity)

ServiceAccount는 Pod이 Kubernetes API 서버에 접근할 때 사용하는 신원(Identity)입니다.

#### 핵심 특징

- 모든 Pod은 기본적으로 `default` ServiceAccount를 사용합니다.
- ServiceAccount는 **namespace-scoped** 리소스입니다.
- API 서버 인증 토큰이 자동으로 Pod에 마운트됩니다: `/var/run/secrets/kubernetes.io/serviceaccount/token`
- `automountServiceAccountToken: false`로 자동 마운트를 비활성화할 수 있습니다. 불필요한 API 접근을 차단하려면 이 설정을 적용하세요.

#### 🔗 인증(Authentication) vs 인가(Authorization) 구분

Kubernetes의 API 접근 제어는 **3단계**로 이루어집니다. 이 구분을 명확히 이해하는 것이 RBAC를 올바르게 사용하는 기초입니다.

```
Client 요청
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 1단계: 인증 (Authentication) — "누구인가?"       │
│   - ServiceAccount 토큰 검증                     │
│   - X.509 인증서 검증                            │
│   - OIDC 토큰 검증                               │
│   → 실패 시: 401 Unauthorized                    │
└────────────────────┬────────────────────────────┘
                     ▼
┌─────────────────────────────────────────────────┐
│ 2단계: 인가 (Authorization) — "권한이 있는가?"   │
│   - RBAC: Role/ClusterRole 기반 권한 확인        │
│   - ABAC, Webhook 등 다른 모드도 존재            │
│   → 실패 시: 403 Forbidden                      │
└────────────────────┬────────────────────────────┘
                     ▼
┌─────────────────────────────────────────────────┐
│ 3단계: Admission Control — "정책에 부합하는가?"  │
│   - LimitRanger, ResourceQuota 등               │
│   - Mutating/Validating Webhook                  │
│   → 실패 시: 요청 거부                           │
└────────────────────┬────────────────────────────┘
                     ▼
              요청 처리 (etcd 저장)
```

#### 📊 ServiceAccount → API 서버 통신 흐름

아래는 Pod 내부에서 API 서버로 요청이 전달되는 전체 과정입니다:

```
┌─────────────────────────────────────────────────────────────────┐
│ Pod (ServiceAccount: my-sa)                                     │
│                                                                 │
│  ┌───────────────────────────────────────────────────────┐      │
│  │ /var/run/secrets/kubernetes.io/serviceaccount/         │      │
│  │   ├── token      ← SA의 JWT 토큰 (인증에 사용)        │      │
│  │   ├── ca.crt     ← API 서버 CA 인증서                 │      │
│  │   └── namespace  ← 현재 네임스페이스 이름              │      │
│  └───────────────────────────────────────────────────────┘      │
│                          │                                      │
│       kubectl / curl / SDK 가 토큰을 읽어서                      │
│       Authorization: Bearer <token> 헤더에 포함                  │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTPS 요청
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ kube-apiserver                                                  │
│                                                                 │
│  1) 인증: JWT 토큰에서 SA 정보 추출                              │
│     → system:serviceaccount:<namespace>:<sa-name>               │
│                                                                 │
│  2) 인가: RBAC에서 해당 SA에 바인딩된 Role/ClusterRole 확인       │
│     → Role에 정의된 verbs/resources와 요청 매칭                   │
│                                                                 │
│  3) Admission: 추가 정책 확인                                    │
│                                                                 │
│  4) 처리: etcd에 읽기/쓰기                                       │
└─────────────────────────────────────────────────────────────────┘
```

**핵심 포인트**: ServiceAccount는 **인증(1단계)** 을 담당하고, RBAC Role/Binding은 **인가(2단계)** 를 담당합니다. 이 둘은 별개의 메커니즘이며, SA가 존재한다고 해서 자동으로 권한이 부여되지는 않습니다.

---

### 3. RBAC 4종 리소스 ⭐

RBAC(Role-Based Access Control)은 Kubernetes에서 "누가(Subject) 무엇을(Resource) 어떻게(Verb) 할 수 있는가"를 정의하는 인가 메커니즘입니다.

#### RBAC 4종 리소스 요약

| 리소스 | 범위 | 역할 |
|--------|------|------|
| **Role** | namespace | 특정 네임스페이스 내에서의 권한 규칙을 정의합니다 |
| **ClusterRole** | cluster 전체 | 클러스터 전역 또는 비-네임스페이스 리소스의 권한 규칙을 정의합니다 |
| **RoleBinding** | namespace | Role(또는 ClusterRole)을 Subject에 연결합니다 |
| **ClusterRoleBinding** | cluster 전체 | ClusterRole을 Subject에 연결하여 클러스터 전역에 적용합니다 |

#### RBAC 조합 패턴 (3가지)

| 조합 | 효과 | 사용 사례 |
|------|------|-----------|
| **Role + RoleBinding** | 특정 ns에서만 동작 | 개발팀이 자기 ns에서만 Pod 관리 |
| **ClusterRole + ClusterRoleBinding** | 클러스터 전역 | 모니터링 SA가 모든 ns의 Pod 조회 |
| **ClusterRole + RoleBinding** | ClusterRole 권한을 특정 ns에서만 적용 (재사용 패턴) | 공통 역할을 여러 ns에서 재사용 |

> **주의**: Role + ClusterRoleBinding 조합은 존재하지 않습니다. RoleBinding은 항상 특정 namespace에 속하고, ClusterRoleBinding은 ClusterRole만 참조할 수 있습니다.

#### Role 구성 상세

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
- apiGroups: [""]              # core API group은 빈 문자열 ""
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]          # apps 그룹 (Deployment, ReplicaSet 등)
  resources: ["deployments"]
  verbs: ["get", "list"]
```

**API Groups 참고**:

| apiGroup | 포함 리소스 |
|----------|------------|
| `""` (core) | pods, services, configmaps, secrets, persistentvolumeclaims 등 |
| `"apps"` | deployments, replicasets, statefulsets, daemonsets |
| `"batch"` | jobs, cronjobs |
| `"networking.k8s.io"` | ingresses, networkpolicies |

**사용 가능한 verbs**:

| Verb | 의미 | HTTP 메서드 |
|------|------|------------|
| `get` | 단일 리소스 조회 | GET (특정 리소스) |
| `list` | 리소스 목록 조회 | GET (컬렉션) |
| `watch` | 변경 사항 감시 | GET (watch=true) |
| `create` | 리소스 생성 | POST |
| `update` | 리소스 전체 수정 | PUT |
| `patch` | 리소스 부분 수정 | PATCH |
| `delete` | 단일 리소스 삭제 | DELETE (특정 리소스) |
| `deletecollection` | 리소스 일괄 삭제 | DELETE (컬렉션) |

#### Subject 종류

RoleBinding/ClusterRoleBinding에서 권한을 부여받는 대상(Subject)은 3가지입니다:

| Subject 종류 | 예시 | 설명 |
|-------------|------|------|
| **User** | `jane` | 외부 인증 시스템의 사용자 |
| **Group** | `dev-team` | 사용자 그룹 |
| **ServiceAccount** | `system:serviceaccount:dev:my-sa` | Pod이 사용하는 신원 |

> **CKAD 시험 팁**: RBAC 문제는 imperative 명령으로 풀면 30초 안에 끝납니다. YAML을 직접 작성하지 마세요. `k create role`, `k create rolebinding` 명령을 반드시 외워두세요.

---

### 4. Resource Requests & Limits

#### Requests와 Limits의 역할

| | Requests (요청) | Limits (제한) |
|---|---|---|
| **의미** | "최소한 이만큼 필요합니다" | "최대 이만큼까지 사용할 수 있습니다" |
| **사용 주체** | kube-scheduler (노드 배치 결정) | kubelet (런타임 제한 적용) |
| **CPU 초과 시** | — | **Throttling** (속도 제한, 프로세스는 계속 실행) |
| **메모리 초과 시** | — | **OOMKilled** (프로세스 강제 종료) |

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"      # 0.25 CPU 코어
  limits:
    memory: "128Mi"
    cpu: "500m"      # 0.5 CPU 코어
```

**단위 참고**:
- **CPU**: `1` = 1 vCPU/코어, `500m` = 0.5 코어, `100m` = 0.1 코어
- **메모리**: `Ki` (키비바이트), `Mi` (메비바이트), `Gi` (기비바이트) — 2의 거듭제곱 기반
- `M`(메가바이트)과 `Mi`(메비바이트)는 다릅니다. `128Mi` = 134,217,728 bytes, `128M` = 128,000,000 bytes

#### 🏷 QoS 클래스 (Quality of Service)

Kubernetes는 Pod의 requests/limits 설정에 따라 자동으로 QoS 클래스를 부여합니다. 노드에 메모리 압박(Memory Pressure)이 발생하면 QoS 클래스에 따라 **축출(Eviction) 우선순위**가 결정됩니다.

| QoS 클래스 | 조건 | 축출 우선순위 |
|------------|------|--------------|
| **Guaranteed** | 모든 컨테이너의 requests = limits (CPU, Memory 모두) | 가장 나중에 축출 (가장 안전) |
| **Burstable** | requests < limits 이거나, 일부 컨테이너만 설정 | 중간 |
| **BestEffort** | requests와 limits가 모두 미설정 | 가장 먼저 축출 (가장 위험) |

**Guaranteed 예시** — requests와 limits가 동일합니다:

```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "500m"
  limits:
    memory: "128Mi"    # requests와 동일
    cpu: "500m"        # requests와 동일
```

**Burstable 예시** — requests < limits이거나 일부만 설정합니다:

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"
  limits:
    memory: "128Mi"    # requests보다 큼
    cpu: "500m"        # requests보다 큼
```

**BestEffort 예시** — 아무것도 설정하지 않습니다:

```yaml
resources: {}          # requests, limits 모두 없음
```

> **실무 권장**: 프로덕션 워크로드에는 최소한 Burstable 이상을 설정하세요. BestEffort Pod은 노드 리소스가 부족할 때 가장 먼저 종료됩니다.

**QoS 클래스 확인 방법**:

```bash
kubectl get pod <pod-name> -o jsonpath='{.status.qosClass}'
```

> **CKAD 시험 팁**: QoS 클래스는 직접 설정하는 것이 아니라 requests/limits 값에 의해 자동 결정됩니다. `kubectl describe pod`의 `QoS Class` 필드로 확인할 수 있습니다.

---

### 5. ResourceQuota vs LimitRange

| | ResourceQuota | LimitRange |
|---|---|---|
| **범위** | Namespace 전체 | 개별 Pod/Container |
| **용도** | ns 내 총 자원 사용량 제한 | Pod/Container의 기본값, 최대/최소 설정 |
| **예시** | "이 ns에서 CPU 총합 10코어" | "각 컨테이너 최대 2Gi 메모리" |
| **강제력** | 초과 시 새 Pod 생성 거부 | 미설정 시 기본값 주입 또는 범위 초과 거부 |

---

## 🛠 실습

```bash
k create ns day4 && kn day4
```

### 실습 1 — SecurityContext (시나리오 기반)

#### 📋 시나리오

> 보안팀에서 다음과 같은 컨테이너 보안 정책을 내려보냈습니다:
>
> 1. 모든 컨테이너는 **non-root**로 실행할 것
> 2. **권한 상승(Privilege Escalation)을 금지**할 것
> 3. 불필요한 Linux capability를 모두 제거하되, 웹 서버의 경우 **NET_BIND_SERVICE**만 허용할 것
> 4. 루트 파일시스템은 **읽기 전용**으로 설정할 것
>
> 이 정책에 맞는 nginx Pod을 배포하세요.

**Step 1: YAML 생성**

```bash
k run secure-pod --image=nginx $do > secure.yaml
```

**Step 2: `secure.yaml` 수정**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: day4
spec:
  securityContext:             # Pod 레벨 — 모든 컨테이너에 공통 적용
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: nginx
    image: nginx
    securityContext:           # Container 레벨 — 이 컨테이너에만 적용
      runAsNonRoot: true
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
        add: ["NET_BIND_SERVICE"]
    volumeMounts:
    - name: tmp
      mountPath: /tmp
    - name: cache
      mountPath: /var/cache/nginx
    - name: run
      mountPath: /var/run
  volumes:                     # readOnlyRootFilesystem 때문에 쓰기 필요한 경로는 emptyDir
  - name: tmp
    emptyDir: {}
  - name: cache
    emptyDir: {}
  - name: run
    emptyDir: {}
```

> **참고**: `readOnlyRootFilesystem: true` 설정 시 nginx가 `/var/cache/nginx`, `/var/run` 등에 쓰기를 시도하므로 emptyDir 볼륨을 마운트해야 합니다. 실무에서도 자주 만나는 패턴입니다.

**Step 3: 적용 및 확인**

```bash
k apply -f secure.yaml
k exec secure-pod -- id
```

**기대 결과**:

```
uid=1000 gid=3000 groups=2000
```

**추가 확인 — 읽기 전용 파일시스템 테스트**:

```bash
k exec secure-pod -- touch /test-file
```

**기대 결과**:

```
touch: cannot touch '/test-file': Read-only file system
```

#### 동작 원리 정리

| 설정 | 동작 원리 |
|------|-----------|
| `runAsUser: 1000` | 컨테이너 프로세스가 UID 1000으로 실행됩니다 |
| `runAsNonRoot: true` | kubelet이 컨테이너 시작 전에 UID가 0이 아닌지 확인합니다. UID 0이면 Pod이 시작되지 않습니다 |
| `readOnlyRootFilesystem: true` | 루트 FS가 읽기 전용이 되므로 쓰기 필요한 경로는 emptyDir로 마운트해야 합니다 |
| `capabilities: drop: ["ALL"]` | 모든 Linux capability를 제거한 뒤 필요한 것만 add합니다 |
| `allowPrivilegeEscalation: false` | setuid 바이너리 등을 통한 권한 상승이 차단됩니다 |

> **CKAD 시험 팁**: `readOnlyRootFilesystem: true`를 설정하면 nginx 등의 이미지가 CrashLoopBackOff에 빠질 수 있습니다. 이 경우 emptyDir 볼륨으로 쓰기 경로를 확보하세요.

---

### 실습 2 — ServiceAccount + RBAC (시나리오 기반)

#### 📋 시나리오

> 개발팀의 CI/CD 파이프라인에서 사용할 ServiceAccount를 생성해야 합니다. 이 SA는 `day4` 네임스페이스에서 **Pod을 조회(get, list, watch)**하고 **로그를 확인(pods/log)**할 수 있어야 하지만, Pod을 **삭제하거나 생성하는 것은 금지**되어야 합니다.

**Step 1: ServiceAccount 생성**

```bash
k create sa my-sa
```

**Step 2: Role 생성 (imperative)**

```bash
k create role pod-reader \
  --verb=get,list,watch \
  --resource=pods,pods/log
```

**Step 3: RoleBinding으로 SA에 연결**

```bash
k create rolebinding read-pods \
  --role=pod-reader \
  --serviceaccount=day4:my-sa
```

> **주의**: `--serviceaccount` 값은 반드시 `<namespace>:<sa-name>` 형식이어야 합니다.

**Step 4: 권한 확인**

```bash
# Pod 조회 권한 — 예상: yes
k auth can-i get pods --as=system:serviceaccount:day4:my-sa

# Pod 삭제 권한 — 예상: no
k auth can-i delete pods --as=system:serviceaccount:day4:my-sa

# 다른 네임스페이스에서의 조회 — 예상: no (Role은 namespace-scoped)
k auth can-i get pods --as=system:serviceaccount:day4:my-sa -n other-ns
```

**기대 결과**:

```
yes
no
no
```

**Step 5: Pod에 SA 할당**

```bash
k run pod-with-sa --image=nginx --serviceaccount=my-sa $do > pod-sa.yaml
k apply -f pod-sa.yaml
```

**확인 — Pod 내부에서 마운트된 토큰**:

```bash
k exec pod-with-sa -- cat /var/run/secrets/kubernetes.io/serviceaccount/token
```

> **CKAD 시험 팁**: `k auth can-i` 명령은 시험에서 RBAC 설정이 올바른지 빠르게 검증하는 데 필수적입니다. `--as` 플래그로 특정 SA의 관점에서 권한을 확인하세요.

---

### 실습 3 — ClusterRole + ClusterRoleBinding

#### 📋 시나리오

> 모니터링 시스템이 모든 노드의 상태를 조회해야 합니다. 노드(nodes)는 클러스터 수준 리소스이므로 ClusterRole이 필요합니다.

```bash
# ClusterRole 생성 — nodes 조회 권한
k create clusterrole node-reader --verb=get,list --resource=nodes

# ClusterRoleBinding으로 SA에 연결
k create clusterrolebinding read-nodes \
  --clusterrole=node-reader \
  --serviceaccount=day4:my-sa

# 확인 — 예상: yes (cluster-scoped)
k auth can-i get nodes --as=system:serviceaccount:day4:my-sa
```

**기대 결과**:

```
yes
```

---

### 실습 4 — Resource Requests/Limits + QoS 확인

#### 📋 시나리오

> 프로덕션 환경에서 안정적인 서비스 운영을 위해 Guaranteed QoS 클래스를 가진 Pod과 Burstable QoS 클래스를 가진 Pod을 각각 생성하고, QoS 클래스가 올바르게 부여되는지 확인하세요.

**Guaranteed Pod 생성**:

```bash
k run guaranteed-pod --image=nginx $do > guaranteed.yaml
```

수정하세요:

```yaml
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"     # requests와 동일
        cpu: "250m"          # requests와 동일
```

**Burstable Pod 생성**:

```bash
k run burstable-pod --image=nginx $do > burstable.yaml
```

수정하세요:

```yaml
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"     # requests보다 큼
        cpu: "500m"          # requests보다 큼
```

```bash
k apply -f guaranteed.yaml
k apply -f burstable.yaml

# QoS 클래스 확인
k get pod guaranteed-pod -o jsonpath='{.status.qosClass}'
# 기대 결과: Guaranteed

k get pod burstable-pod -o jsonpath='{.status.qosClass}'
# 기대 결과: Burstable

# 상세 리소스 확인
k describe pod guaranteed-pod | grep -A 5 "Limits\|Requests\|QoS"
```

---

### 실습 5 — ResourceQuota

```bash
# Namespace 전체 리소스 할당량 설정
k create quota my-quota --hard=cpu=2,memory=2Gi,pods=10

# 할당량 확인
k describe quota my-quota
```

**기대 결과** (describe 출력):

```
Name:       my-quota
Namespace:  day4
Resource    Used  Hard
--------    ----  ----
cpu         ...   2
memory      ...   2Gi
pods        ...   10
```

**Quota 초과 테스트**:

```bash
# 이미 큰 리소스를 요청하는 Pod 생성 시도
k run too-much --image=nginx --requests=cpu=5
# 기대 결과: 실패 — "exceeded quota" 에러
```

---

### 정리

```bash
k delete ns day4
```

---

## 🔧 트러블슈팅: RBAC 권한 부족 시나리오

실무와 시험에서 자주 만나는 RBAC 관련 에러 상황과 해결 방법을 정리합니다.

### 시나리오 A: "Forbidden" 에러

**증상**:

```bash
k get pods --as=system:serviceaccount:dev:ci-sa
```

```
Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:dev:ci-sa"
cannot list resource "pods" in API group "" in the namespace "dev"
```

**진단 순서**:

```bash
# 1. SA가 존재하는지 확인합니다
k get sa ci-sa -n dev

# 2. SA에 바인딩된 Role/ClusterRole을 확인합니다
k get rolebinding -n dev -o wide
k get clusterrolebinding -o wide | grep ci-sa

# 3. Role의 rules가 올바른지 확인합니다
k describe role <role-name> -n dev

# 4. 특정 권한을 테스트합니다
k auth can-i list pods --as=system:serviceaccount:dev:ci-sa -n dev
```

**흔한 원인과 해결**:

| 원인 | 해결 |
|------|------|
| RoleBinding이 없음 | `k create rolebinding` 실행 |
| Role에 해당 verb가 없음 | Role 수정하여 verb 추가 |
| namespace 불일치 | RoleBinding과 Role이 같은 ns에 있는지 확인 |
| SA 이름 오타 | `--serviceaccount=<ns>:<sa>` 형식 확인 |
| apiGroups 누락 | Deployment는 `apps`, Pod은 `""` 등 확인 |

### 시나리오 B: ClusterRole + RoleBinding 혼동

**증상**: ClusterRole을 만들었는데 다른 namespace에서 권한이 없습니다.

**원인**: ClusterRole을 **RoleBinding**으로 바인딩하면 해당 namespace에서만 유효합니다. 모든 namespace에서 유효하게 하려면 **ClusterRoleBinding**을 사용해야 합니다.

```bash
# 특정 ns에서만 유효 (RoleBinding)
k create rolebinding view-pods-dev \
  --clusterrole=pod-reader \
  --serviceaccount=dev:my-sa \
  -n dev

# 모든 ns에서 유효 (ClusterRoleBinding)
k create clusterrolebinding view-pods-all \
  --clusterrole=pod-reader \
  --serviceaccount=dev:my-sa
```

### 시나리오 C: apiGroups 설정 오류

**증상**: Deployment에 대한 Role을 만들었는데 `Forbidden` 에러가 발생합니다.

**원인**: Deployment는 core API group(`""`)이 아니라 `apps` 그룹에 속합니다.

```yaml
# 잘못된 설정
rules:
- apiGroups: [""]                # core group — pods, services 등
  resources: ["deployments"]     # Deployment는 여기 없습니다!
  verbs: ["get", "list"]

# 올바른 설정
rules:
- apiGroups: ["apps"]            # Deployment가 속한 그룹
  resources: ["deployments"]
  verbs: ["get", "list"]
```

**리소스가 어느 apiGroup에 속하는지 확인하는 방법**:

```bash
k api-resources | grep deployment
# deployments    deploy    apps/v1    true    Deployment
```

> **CKAD 시험 팁**: RBAC 문제에서 가장 많이 틀리는 부분은 `apiGroups`입니다. Pod, Service, ConfigMap 등 core 리소스는 `[""]`, Deployment, StatefulSet 등은 `["apps"]`, Ingress는 `["networking.k8s.io"]`입니다. `k api-resources`로 빠르게 확인하세요.

---

## 🎯 미니 챌린지 (15분)

아래 과제를 시간을 재며 수행하세요. 시험 환경과 유사하게 `kubectl` 공식 문서만 참고 가능합니다.

```
1. "challenge4" 네임스페이스 생성
2. ServiceAccount "deployer" 생성
3. Role "deploy-manager" 만들기:
   - apiGroups: ["apps"], resources: ["deployments"]
   - verbs: ["get", "list", "create", "update", "delete"]
4. RoleBinding "deploy-access"로 deployer SA에 연결
5. k auth can-i로 deployer SA의 권한 확인:
   - create deployments → 기대 결과: YES
   - delete pods → 기대 결과: NO
   - get deployments -n default → 기대 결과: NO (namespace-scoped)
6. SecurityContext가 적용된 Pod "secure-app" 만들기:
   - runAsUser=2000, runAsNonRoot=true
   - allowPrivilegeEscalation=false
   - capabilities: drop ALL
   - resources.requests: memory 64Mi, cpu 100m
   - resources.limits: memory 128Mi, cpu 200m
7. QoS 클래스가 무엇인지 확인 (Burstable)
8. 정리: challenge4 네임스페이스 삭제
```

---

## 📌 시험 팁 모음

> **CKAD 시험 팁**: RBAC 문제는 imperative 명령으로 풀면 30초 안에 끝납니다. YAML을 직접 작성하지 마세요. `k create role`, `k create rolebinding`, `k create clusterrole`, `k create clusterrolebinding` 명령을 완벽히 외우세요.

> **CKAD 시험 팁**: 핵심 명령어 패턴을 암기하세요.
> ```bash
> # Role 생성 — 한 줄로 끝
> k create role NAME --verb=get,list --resource=pods
>
> # RoleBinding — serviceaccount는 ns:name 형식
> k create rolebinding NAME --role=ROLE --serviceaccount=NS:SA
>
> # 권한 확인 — 반드시 --as 사용
> k auth can-i VERB RESOURCE --as=system:serviceaccount:NS:SA
> ```

> **CKAD 시험 팁**: 자주 하는 실수를 주의하세요.
> 1. `--serviceaccount`에서 namespace를 빼먹음: `my-sa` (X) → `dev:my-sa` (O)
> 2. apiGroups 혼동: Deployment는 `"apps"`, Pod은 `""` (빈 문자열)
> 3. `capabilities`를 Pod 레벨에 쓰려고 시도 — **Container 레벨에서만 가능**합니다
> 4. `runAsNonRoot: true`만 설정하고 `runAsUser`를 지정하지 않으면, 이미지 기본 사용자가 root인 경우 Pod이 시작되지 않습니다

> **CKAD 시험 팁**: `k auth can-i` 활용법을 숙지하세요.
> ```bash
> # 특정 SA의 권한 확인
> k auth can-i get pods --as=system:serviceaccount:ns:sa
>
> # 현재 사용자가 할 수 있는 모든 것 조회
> k auth can-i --list
>
> # 특정 SA가 특정 ns에서 할 수 있는 모든 것
> k auth can-i --list --as=system:serviceaccount:ns:sa -n target-ns
> ```

> **CKAD 시험 팁**: 시험 중 다음 페이지를 빠르게 찾을 수 있도록 북마크하세요:
> - Security Context: `kubernetes.io/docs` → Tasks → Configure a Security Context for a Pod
> - RBAC: `kubernetes.io/docs` → Reference → API Access Control → Using RBAC Authorization
> - Resources: `kubernetes.io/docs` → Concepts → Configuration → Resource Management

---

## ✅ 자가 점검

### 개념 확인

- [ ] `runAsUser`와 `runAsNonRoot`의 차이를 설명할 수 있나요? (`runAsUser`는 특정 UID를 강제, `runAsNonRoot`는 UID 0만 거부)
- [ ] Pod 레벨과 Container 레벨 SecurityContext의 우선순위를 알고 있나요?
- [ ] `capabilities`가 Pod 레벨이 아닌 Container 레벨에서만 설정 가능하다는 것을 기억하나요?
- [ ] 인증(Authentication)과 인가(Authorization)의 차이를 설명할 수 있나요?
- [ ] Role과 ClusterRole의 차이와 3가지 조합 패턴을 설명할 수 있나요?
- [ ] ServiceAccount 토큰이 Pod 안에서 어디에 마운트되는지 알고 있나요?
- [ ] 메모리 limit 초과 시(OOMKilled)와 CPU limit 초과 시(Throttling)의 동작 차이를 아나요?
- [ ] QoS 클래스 3가지(Guaranteed, Burstable, BestEffort)의 조건과 축출 우선순위를 아나요?
- [ ] Requests와 Limits 중 스케줄링에 영향을 주는 것은 무엇인가요? (Requests)
- [ ] 컨테이너 탈출 공격이 가능한 보안 설정은 무엇인가요?

### 명령어 확인

- [ ] `k create sa <name>`
- [ ] `k create role <name> --verb=... --resource=...`
- [ ] `k create rolebinding <name> --role=... --serviceaccount=ns:sa`
- [ ] `k create clusterrole <name> --verb=... --resource=...`
- [ ] `k create clusterrolebinding <name> --clusterrole=... --serviceaccount=ns:sa`
- [ ] `k auth can-i <verb> <resource> --as=system:serviceaccount:ns:sa`
- [ ] `k get pod <name> -o jsonpath='{.status.qosClass}'`
- [ ] resources.requests/limits YAML 작성

---

## 📖 참고 문서

- [Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Managing Resources for Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Linux Capabilities](https://man7.org/linux/man-pages/man7/capabilities.7.html) (참고용)
- [Pod Quality of Service Classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)

## 📝 문제 풀이

- [CKAD-exercises: Configuration](https://github.com/dgkanatsios/CKAD-exercises/blob/main/b.configuration.md) — Security 부분
- [Killer.sh CKAD Simulator](https://killer.sh/) — 실전 시뮬레이터에서 RBAC 문제를 반복 연습하세요

---

## 💡 오늘의 핵심 한 줄

> **SecurityContext로 컨테이너를 잠그고, RBAC로 API 접근을 통제하고, Resources로 자원을 관리하세요. 이 세 가지가 Kubernetes 보안의 삼각 기둥입니다.**
