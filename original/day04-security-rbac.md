# Day 4 — Security + RBAC + Resources

> **날짜**: 2026-04-11 (토)
> **도메인**: App Env, Config & Security (25%)
> **목표**: 컨테이너 권한 제어 + RBAC 4종 + 리소스 관리
> **시간**: 토요일이라 4시간 가능

---

## 📚 개념 정리

### 1. SecurityContext

컨테이너의 권한과 보안 설정. **Pod 레벨**과 **Container 레벨** 두 군데에서 설정 가능.

**주요 필드**:

| 필드 | 의미 | 예시 |
|------|------|------|
| `runAsUser` | 실행 UID | `1000` |
| `runAsGroup` | 실행 GID | `3000` |
| `runAsNonRoot` | root 금지 (true면 UID 0 거부) | `true` |
| `fsGroup` | 볼륨 파일의 그룹 ID | `2000` |
| `readOnlyRootFilesystem` | 루트 FS 읽기 전용 | `true` |
| `allowPrivilegeEscalation` | 권한 상승 허용 | `false` |
| `capabilities` | Linux capability | `add: ["NET_ADMIN"]` |
| `privileged` | 특권 모드 | `true` (위험) |

**Pod vs Container 레벨**:
- Pod 레벨: 모든 컨테이너에 적용
- Container 레벨: 해당 컨테이너에만 적용 (Pod 레벨 override)

### 2. ServiceAccount

Pod이 K8s API 서버에 접근할 때 사용하는 신원.

- 모든 Pod은 기본적으로 `default` ServiceAccount 사용
- ServiceAccount는 namespace-scoped
- API 서버 인증 토큰을 자동 마운트: `/var/run/secrets/kubernetes.io/serviceaccount/token`

### 3. RBAC 4종 리소스 ⭐

| 리소스 | 범위 | 정의 |
|--------|------|------|
| **Role** | namespace | 네임스페이스 내 권한 정의 |
| **ClusterRole** | cluster | 클러스터 전체 권한 정의 |
| **RoleBinding** | namespace | Role → Subject 연결 |
| **ClusterRoleBinding** | cluster | ClusterRole → Subject 연결 |

**조합 패턴**:
- Role + RoleBinding → 특정 ns에서 동작
- ClusterRole + ClusterRoleBinding → 클러스터 전역
- ClusterRole + RoleBinding → ClusterRole의 권한을 특정 ns에서만 (재사용)

**Role 구성**:
```yaml
rules:
- apiGroups: [""]              # core API group은 ""
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
```

**verbs**: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`

### 4. Resource Requests vs Limits

**Requests** (요청): 스케줄러가 노드 배치 결정에 사용
- "최소한 이만큼 필요해"
- 노드 가용 = 노드 전체 - 모든 Pod의 requests 합

**Limits** (제한): 실제 사용 가능한 최대값
- 메모리 초과 → **OOMKilled** (강제 종료)
- CPU 초과 → **Throttling** (속도 제한, 종료 X)

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"      # 0.25 CPU
  limits:
    memory: "128Mi"
    cpu: "500m"      # 0.5 CPU
```

**단위**:
- CPU: `1` = 1 core, `500m` = 0.5 core
- Memory: `Mi` (메비바이트), `Gi` (기비바이트)

### 5. ResourceQuota vs LimitRange

| | ResourceQuota | LimitRange |
|---|---|---|
| 범위 | Namespace 전체 | 개별 Pod/Container |
| 용도 | ns 총 자원 제한 | Pod 기본값 + 최대/최소 |
| 예시 | "ns에서 CPU 총 10개" | "각 Pod 최대 2GB" |

---

## 🛠 실습

```bash
k create ns day4 && kn day4
```

### 실습 1 — SecurityContext

```bash
k run secure-pod --image=nginx $do > secure.yaml
```

`secure.yaml` 수정:
```yaml
spec:
  securityContext:        # Pod 레벨
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: nginx
    image: nginx
    securityContext:      # Container 레벨
      runAsNonRoot: true
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
        add: ["NET_BIND_SERVICE"]
```

```bash
k apply -f secure.yaml
k exec secure-pod -- id
# uid=1000 gid=3000 groups=2000
```

### 실습 2 — ServiceAccount + RBAC

```bash
# ServiceAccount 생성
k create sa my-sa

# Role 생성 (imperative)
k create role pod-reader \
  --verb=get,list,watch \
  --resource=pods,pods/log

# RoleBinding으로 SA에 연결
k create rolebinding read-pods \
  --role=pod-reader \
  --serviceaccount=day4:my-sa

# 권한 확인
k auth can-i get pods --as=system:serviceaccount:day4:my-sa
# yes

k auth can-i delete pods --as=system:serviceaccount:day4:my-sa
# no

k auth can-i get pods --as=system:serviceaccount:day4:my-sa -n other-ns
# no (Role은 namespace-scoped)

# Pod에 SA 할당
k run pod-with-sa --image=nginx --serviceaccount=my-sa $do > pod-sa.yaml
k apply -f pod-sa.yaml
```

### 실습 3 — ClusterRole + ClusterRoleBinding

```bash
k create clusterrole node-reader --verb=get,list --resource=nodes
k create clusterrolebinding read-nodes \
  --clusterrole=node-reader \
  --serviceaccount=day4:my-sa

k auth can-i get nodes --as=system:serviceaccount:day4:my-sa
# yes (cluster-scoped)
```

### 실습 4 — Resource Requests/Limits

```bash
k run resource-pod --image=nginx $do > resource.yaml
```

수정:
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
        memory: "128Mi"
        cpu: "500m"
```

```bash
k apply -f resource.yaml
k describe pod resource-pod | grep -A 5 "Limits\|Requests"
```

### 실습 5 — ResourceQuota

```bash
k create quota my-quota --hard=cpu=2,memory=2Gi,pods=10
k describe quota my-quota

# Quota 초과 시 시도
# k run too-much --image=nginx --requests=cpu=5  # 실패
```

### 정리

```bash
k delete ns day4
```

---

## 🎯 미니 챌린지 (15분)

```
1. "challenge4" 네임스페이스 생성
2. ServiceAccount "deployer" 생성
3. Role 만들기:
   - apiGroups: ["apps"], resources: ["deployments"]
   - verbs: ["get", "list", "create", "update", "delete"]
4. RoleBinding으로 deployer SA에 연결
5. k auth can-i로 deployer SA의 권한 확인:
   - create deployments? YES
   - delete pods? NO
6. SecurityContext가 적용된 Pod 만들기:
   - runAsUser=2000, runAsNonRoot=true
   - resources.requests: memory 64Mi, cpu 100m
   - resources.limits: memory 128Mi, cpu 200m
7. 정리
```

---

## ✅ 자가 점검

### 개념
- [ ] runAsUser와 runAsNonRoot의 차이는?
- [ ] Pod 레벨과 Container 레벨 SecurityContext 우선순위?
- [ ] Role과 ClusterRole의 차이와 사용 시나리오?
- [ ] `k auth can-i`는 언제 쓰나?
- [ ] 메모리 limit과 CPU limit 초과 시 동작 차이?
- [ ] Requests와 Limits 중 스케줄링에 영향을 주는 것은?

### 명령어
- [ ] `k create sa <n>`
- [ ] `k create role <n> --verb=... --resource=...`
- [ ] `k create rolebinding <n> --role=... --serviceaccount=ns:sa`
- [ ] `k auth can-i <verb> <resource> --as=system:serviceaccount:ns:sa`
- [ ] resources.requests/limits yaml 작성

---

## 📖 참고 문서

- [Configure a Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

## 📝 문제 풀이

- [CKAD-exercises: Configuration](https://github.com/dgkanatsios/CKAD-exercises/blob/main/b.configuration.md) — Security 부분

---

## 💡 오늘의 핵심 한 줄

> **`k auth can-i`** — 권한 디버깅의 시작이자 끝. 시험에서 체크용으로 자주 쓴다.
