# Day 10 — Observability (Probes + 디버깅)

> **날짜**: 2026-04-17 (금)
> **도메인**: Application Observability & Maintenance (15%)
> **목표**: 3가지 Probe + 디버깅 명령어 마스터

---

## 🎯 학습 목표

1. **Liveness / Readiness / Startup Probe의 역할과 상호작용을 설명할 수 있습니다.**
2. **Probe 타이밍 파라미터를 상황에 맞게 튜닝하고, 잘못된 설정이 초래하는 문제를 예측할 수 있습니다.**
3. **CrashLoopBackOff, OOMKilled, Pending 등 주요 장애 상태를 체계적으로 디버깅할 수 있습니다.**
4. **describe → logs → events 3종 세트를 활용하여 운영 환경의 Pod 장애를 신속하게 진단합니다.**

---

## 📚 개념 정리

### 1. Probe가 왜 필요한가? — 실무 장애 사례

Kubernetes에서 Probe를 설정하지 않으면 어떤 일이 벌어지는지, 실무에서 자주 발생하는 두 가지 장애 사례를 먼저 살펴보세요.

**사례 A: 무응답 서버 (데드락)**
- Java 애플리케이션에서 Thread Pool이 고갈되어 HTTP 응답을 하지 못하는 상황이 발생합니다.
- 프로세스 자체는 살아있으므로 컨테이너 상태는 `Running`으로 표시됩니다.
- Liveness Probe가 없으면 Kubernetes는 이 Pod이 정상이라고 판단하고, Service는 계속 트래픽을 보냅니다.
- **결과**: 사용자에게 504 Gateway Timeout이 계속 발생하지만, Pod은 재시작되지 않습니다.

**사례 B: 초기화 지연 (Slow Start)**
- Spring Boot 애플리케이션이 기동 시 캐시 워밍업에 60초가 걸립니다.
- Readiness Probe 없이 배포하면, 아직 초기화가 끝나지 않은 Pod에 트래픽이 들어옵니다.
- **결과**: 배포 직후 일시적으로 500 에러가 급증하는 "배포 디핑(deployment dip)" 현상이 발생합니다.

이 두 가지 사례가 바로 Probe가 존재하는 이유입니다. Probe는 "컨테이너 프로세스가 살아있는가"가 아니라 **"애플리케이션이 정상 동작하고 있는가"**를 판단하는 메커니즘입니다.

---

### 2. 3가지 Probe 상세 ⭐

**Liveness Probe** — "컨테이너가 살아있나?"
- 실패 시 → 컨테이너 **재시작** (Pod은 유지됩니다)
- 데드락, 무한 루프 등 애플리케이션이 응답 불가능한 상태를 감지합니다
- 너무 민감하게 설정하면 무한 재시작 위험이 있습니다
- `restartPolicy`에 따라 재시작 동작이 결정됩니다

**Readiness Probe** — "트래픽 받을 준비됐나?"
- 실패 시 → Service의 **Endpoint에서 제외**됩니다 (재시작하지 않습니다)
- 시작 시 초기화 시간이 필요한 앱에 필수입니다
- DB 연결이 끊긴 동안 트래픽을 차단할 때 유용합니다
- Pod의 `Ready` condition이 `False`로 변경됩니다

**Startup Probe** — "시작이 끝났나?"
- 실패 시 → 컨테이너 재시작
- **다른 Probe(Liveness, Readiness)를 일시 정지**시킵니다
- 시작이 느린 레거시 앱에 사용합니다
- Startup Probe가 성공해야 비로소 Liveness/Readiness Probe가 동작을 시작합니다

| Probe | 실패 시 동작 | Service 영향 | 대표 사용 시점 |
|-------|-------------|-------------|---------------|
| Liveness | 컨테이너 재시작 | 없음 | 데드락, 무한루프 감지 |
| Readiness | Endpoint 제외 | 트래픽 차단 | 일시적 장애, 초기화 대기 |
| Startup | 컨테이너 재시작 | 없음 | 느린 시작 (레거시 앱) |

---

### 3. kubelet Probe 실행 내부 과정

Probe가 실제로 어떤 흐름으로 동작하는지 이해하면 장애 분석에 큰 도움이 됩니다.

```
[kubelet]
   │
   ├── Startup Probe 설정 있음?
   │       ├── YES → Startup Probe 반복 실행
   │       │          ├── 성공 → Liveness/Readiness Probe 시작
   │       │          └── failureThreshold 초과 → 컨테이너 Kill & 재시작
   │       └── NO → 즉시 Liveness/Readiness Probe 시작
   │
   ├── Liveness Probe 실행 (periodSeconds 간격)
   │       ├── 성공 → 아무 일 없음 (successThreshold 확인)
   │       └── failureThreshold 연속 실패 → 컨테이너 Kill & 재시작
   │
   └── Readiness Probe 실행 (periodSeconds 간격)
           ├── 성공 → Pod를 Service Endpoint에 등록
           └── failureThreshold 연속 실패 → Endpoint에서 제거 (재시작 X)
```

**핵심 포인트**:
- kubelet이 각 Probe를 **독립적으로** 실행합니다 (별도 goroutine)
- Probe 실행은 **노드의 kubelet**이 담당합니다 (API 서버가 아닙니다)
- httpGet Probe의 경우, kubelet이 직접 HTTP 요청을 보냅니다
- exec Probe의 경우, 컨테이너 내부에서 명령을 실행합니다

---

### 4. 3가지 Probe 상호작용: Startup → Liveness/Readiness

Probe 간의 상호작용 순서를 반드시 이해하세요. 이것이 핵심입니다.

```
컨테이너 시작
    │
    ▼
┌──────────────────────────────────┐
│  Phase 1: Startup Probe 구간     │
│  - Liveness Probe: 비활성        │
│  - Readiness Probe: 비활성       │
│  - Startup Probe만 동작          │
│  - failureThreshold × period     │
│    만큼의 시간 동안 시작 허용     │
└──────────────────────────────────┘
    │ Startup Probe 성공!
    ▼
┌──────────────────────────────────┐
│  Phase 2: 정상 운영 구간         │
│  - Liveness Probe: 활성 ✅       │
│  - Readiness Probe: 활성 ✅      │
│  - Startup Probe: 더 이상 실행 X │
└──────────────────────────────────┘
```

**왜 Startup Probe가 필요한가?**
- Liveness Probe만으로는 "아직 시작 중인 것"과 "죽은 것"을 구분할 수 없습니다.
- `initialDelaySeconds`를 크게 잡으면? → 시작은 보호하지만 **정상 운영 중 장애 감지가 늦어집니다**.
- Startup Probe를 사용하면 시작 구간과 운영 구간의 Probe 전략을 **분리**할 수 있습니다.

**실무 예시**: Spring Boot 앱이 기동에 최대 120초 소요
```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: 8080
  failureThreshold: 30    # 30 × 5초 = 150초 시작 허용
  periodSeconds: 5
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 10        # 시작 후에는 10초마다 체크
  failureThreshold: 3      # 30초 내 복구 안 되면 재시작
```

---

### 5. Probe 검사 방식 3가지

```yaml
# 1. httpGet — 가장 많이 사용합니다
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
    httpHeaders:           # 필요 시 헤더 추가 가능
    - name: X-Custom
      value: check

# 2. tcpSocket — DB, Redis 등 포트만 열리면 되는 경우
readinessProbe:
  tcpSocket:
    port: 3306

# 3. exec — 파일 존재 여부, 커스텀 스크립트 등
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
```

> **CKAD 시험 팁**: 시험에서 가장 자주 출제되는 방식은 `httpGet`과 `exec`입니다. `tcpSocket`은 상대적으로 적지만 3가지 모두 YAML 작성이 가능해야 합니다.

---

### 6. Probe 타이밍 파라미터 튜닝 가이드

| 필드 | 의미 | 기본값 | 설명 |
|------|------|--------|------|
| `initialDelaySeconds` | 첫 검사 전 대기 | 0 | 컨테이너 시작 후 첫 Probe까지 대기 시간 |
| `periodSeconds` | 검사 주기 | 10 | Probe 반복 간격 |
| `timeoutSeconds` | 검사 타임아웃 | 1 | Probe 응답 대기 시간 (초과 시 실패) |
| `successThreshold` | 성공 판정 연속 횟수 | 1 | 이 횟수만큼 연속 성공해야 "성공" |
| `failureThreshold` | 실패 판정 연속 횟수 | 3 | 이 횟수만큼 연속 실패해야 "실패" |

**튜닝 가이드 — 흔한 실수와 권장 설정**:

| 설정 | 너무 빡빡하면 | 너무 느슨하면 |
|------|-------------|-------------|
| `periodSeconds` 짧게 (1~2초) | kubelet 부하 증가, 일시적 지연에 과민 반응 | 장애 감지 지연 |
| `failureThreshold` 낮게 (1) | 순간적 부하에도 재시작/Endpoint 제거 | 장애 Pod이 오래 남아 있음 |
| `timeoutSeconds` 짧게 (1초) | 느린 응답을 장애로 오판 | 실제 행(hang)을 늦게 감지 |

**권장 조합 예시**:

```yaml
# 일반 웹 서비스 (응답 빠른 경우)
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3
  # → 장애 감지까지 최대 10×3 = 30초

# 무거운 앱 (초기화 오래 걸리는 경우)
startupProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 10
  failureThreshold: 30   # 300초(5분) 시작 허용
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 15
  timeoutSeconds: 5
  failureThreshold: 3
  # → 시작 후 장애 감지까지 최대 15×3 = 45초
```

> **CKAD 시험 팁**: 시험에서는 `initialDelaySeconds`, `periodSeconds`, `failureThreshold` 3개를 가장 자주 지정합니다. 기본값을 외워두면 빠르게 판단할 수 있습니다.

---

### 7. Pod Phase / Container State 관계 다이어그램

Pod의 상태는 **Pod Phase**와 **Container State**가 조합되어 결정됩니다. 이 관계를 정확히 이해하세요.

```
Pod Phase (pod.status.phase)
├── Pending    ← 스케줄링 전, 또는 이미지 Pull 중
├── Running    ← 최소 1개 컨테이너가 Running
├── Succeeded  ← 모든 컨테이너 정상 종료 (exit 0)
├── Failed     ← 최소 1개 컨테이너 비정상 종료
└── Unknown    ← 노드 통신 불가

Container State (pod.status.containerStatuses[].state)
├── Waiting    ← 아직 시작되지 않음 (이미지 Pull, 초기화 등)
│     └── reason: ContainerCreating, ImagePullBackOff, CrashLoopBackOff
├── Running    ← 정상 실행 중
└── Terminated ← 종료됨
      └── reason: Completed, Error, OOMKilled
```

**Pod Phase가 Running인데 문제가 있는 경우**:
- `Ready: 0/1` → Readiness Probe 실패 (트래픽 안 들어감)
- `RESTARTS: 5` → Liveness Probe 반복 실패 (재시작 반복)
- Phase는 Running이지만 컨테이너가 `CrashLoopBackOff` 상태일 수 있습니다

```bash
# Pod Phase 확인
k get pod <pod> -o jsonpath='{.status.phase}'

# Container State 상세 확인
k get pod <pod> -o jsonpath='{.status.containerStatuses[0].state}'
```

---

### 8. 디버깅 도구 모음

**로그 보기**:
```bash
k logs <pod>                    # 컨테이너 로그
k logs <pod> -c <container>     # 특정 컨테이너
k logs <pod> --previous         # 이전 인스턴스 로그 (재시작 후)
k logs <pod> -f                 # 실시간 follow
k logs <pod> --tail=50          # 마지막 50줄
k logs <pod> --since=1h         # 1시간 이내
k logs -l app=web               # 라벨로 여러 Pod
```

**상태 확인**:
```bash
k describe pod <pod>            # ★ Events 섹션이 핵심입니다
k get events --sort-by=.lastTimestamp
k get events -w                 # 실시간 이벤트 watch
k get pod <pod> -o yaml         # 전체 Pod spec 확인
```

**리소스 사용량**:
```bash
k top node                      # 노드별 CPU/메모리
k top pod                       # Pod별 CPU/메모리
k top pod -A                    # 전체 네임스페이스
k top pod --containers          # 컨테이너별 사용량
```
> ⚠️ `k top`은 metrics-server가 설치되어 있어야 동작합니다.

> **CKAD 시험 팁**: 시험 환경에는 metrics-server가 설치되어 있으므로 `k top` 명령어를 자유롭게 사용할 수 있습니다. 리소스 사용량 확인 문제가 출제되면 바로 활용하세요.

---

### 9. 주요 Pod 상태와 원인

| 상태 | 의미 | 주요 원인 |
|------|------|----------|
| `ImagePullBackOff` | 이미지 가져오기 실패 | 이미지 이름 오타, registry 인증 실패, 네트워크 문제 |
| `CrashLoopBackOff` | 시작 후 즉시 종료 반복 | 명령어 오류, app crash, 설정 파일 누락 |
| `Pending` (장시간) | 스케줄링 불가 | 리소스 부족, taint, nodeSelector 불일치, PVC 미바인드 |
| `OOMKilled` | 메모리 limit 초과 | memory limit 부족, 메모리 릭 |
| `CreateContainerConfigError` | 컨테이너 설정 오류 | ConfigMap/Secret 없음, 잘못된 환경변수 참조 |

---

### 10. 디버깅 순서 ⭐

```
1. k get pods                          → 상태 확인 (STATUS, READY, RESTARTS)
2. k describe pod <pod>                → Events 섹션 확인 (가장 중요!)
3. k logs <pod>                        → 컨테이너 로그
4. k logs <pod> --previous             → 재시작 전 로그 (CrashLoopBackOff 시)
5. k get events --sort-by=.lastTimestamp  → 클러스터 전체 이벤트
6. k exec <pod> -- sh                  → 컨테이너 내부 직접 확인
```

---

## 🔥 트러블슈팅 체계적 디버깅 플로차트

아래 플로차트를 따라가면 대부분의 Pod 장애를 체계적으로 해결할 수 있습니다.

### CrashLoopBackOff 디버깅

```
Pod STATUS = CrashLoopBackOff
    │
    ▼
k logs <pod> --previous 로 이전 로그 확인
    │
    ├── 앱 에러 메시지 있음
    │     └── 코드 또는 설정 문제 → 앱 수정 또는 ConfigMap/Secret 확인
    │
    ├── "exec format error"
    │     └── 이미지 아키텍처 불일치 (ARM vs AMD64)
    │
    ├── "Permission denied"
    │     └── SecurityContext 확인, 파일 권한 확인
    │
    └── 로그 없음 (즉시 종료)
          └── command/args 확인 → 올바른 entrypoint인지 검증
              k describe pod <pod> → Container 섹션의 Command 확인
```

### OOMKilled 디버깅

```
Pod 재시작 + describe에서 "OOMKilled" 확인
    │
    ▼
k describe pod <pod> → Last State: Terminated (OOMKilled)
    │
    ├── resources.limits.memory 확인
    │     └── 너무 낮으면 → limit 증가
    │
    ├── 앱의 실제 메모리 사용량 확인
    │     └── k top pod <pod> --containers
    │
    └── 메모리 릭 의심
          └── 앱 프로파일링 필요 (Kubernetes 외부 문제)
```

### Pending 디버깅

```
Pod STATUS = Pending (오래 지속)
    │
    ▼
k describe pod <pod> → Events 섹션 확인
    │
    ├── "Insufficient cpu/memory"
    │     └── 클러스터 리소스 부족 → 노드 추가 또는 request 줄이기
    │
    ├── "didn't match Pod's node affinity/selector"
    │     └── nodeSelector/affinity 설정 확인 → 매칭되는 노드 있는지 확인
    │
    ├── "had taint ... that the pod didn't tolerate"
    │     └── toleration 추가 또는 taint 제거
    │
    └── "persistentvolumeclaim ... not found" / "unbound"
          └── PVC가 올바른지, PV가 존재하는지 확인
```

### ImagePullBackOff 디버깅

```
Pod STATUS = ImagePullBackOff / ErrImagePull
    │
    ▼
k describe pod <pod> → Events에서 에러 메시지 확인
    │
    ├── "repository does not exist"
    │     └── 이미지 이름/태그 오타 → 수정
    │
    ├── "unauthorized: authentication required"
    │     └── imagePullSecrets 설정 확인
    │
    └── "dial tcp: lookup ... no such host"
          └── 네트워크 문제 또는 registry URL 오류
```

> **CKAD 시험 팁**: 시험에서 디버깅 문제가 나오면 **반드시 `k describe pod`의 Events 섹션부터** 확인하세요. 90% 이상의 단서가 여기에 있습니다. `k logs`는 컨테이너가 한 번이라도 시작된 경우에만 유효합니다.

---

## 🛠 실습

```bash
k create ns day10 && kn day10
```

### 실습 시나리오: "운영 서비스 간헐적 무응답 → Health Check 구성"

**상황 설명**:
운영 중인 웹 서비스가 간헐적으로 무응답 상태에 빠집니다. 프로세스는 살아있지만 HTTP 응답을 하지 못합니다. 또한 배포 직후 아직 초기화가 끝나지 않은 Pod에 트래픽이 들어가는 문제도 있습니다. Health Check를 구성하여 이 두 가지 문제를 해결하세요.

**기대 결과**:
1. 무응답 Pod은 자동으로 재시작됩니다 (Liveness Probe)
2. 초기화 완료 전까지는 트래픽을 받지 않습니다 (Readiness Probe)
3. Service Endpoint는 Ready 상태인 Pod만 포함합니다

---

### 실습 1 — Liveness Probe (httpGet): 무응답 서버 자동 복구

**동작 원리**: kubelet이 주기적으로 `/` 경로에 HTTP GET 요청을 보냅니다. 200~399 응답이면 성공, 그 외에는 실패입니다. `failureThreshold`번 연속 실패하면 컨테이너를 재시작합니다.

`liveness-http.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-http
spec:
  containers:
  - name: nginx
    image: nginx
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 10
      failureThreshold: 3
```

```bash
k apply -f liveness-http.yaml
k describe pod liveness-http | grep -A 5 Liveness

# 기대 결과: Liveness probe가 성공하므로 RESTARTS = 0
k get pods
```

---

### 실습 2 — Readiness Probe로 트래픽 제어: 초기화 완료 전 트래픽 차단

**동작 원리**: Readiness Probe가 실패하면 Pod의 IP가 Service Endpoint에서 제거됩니다. 파일 `/tmp/ready`가 존재해야 Probe가 성공합니다. 이를 통해 "준비 완료" 신호를 제어합니다.

`readiness-demo.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-demo
  labels:
    app: ready-test
spec:
  containers:
  - name: app
    image: nginx
    readinessProbe:
      exec:
        command:
        - cat
        - /tmp/ready
      initialDelaySeconds: 5
      periodSeconds: 5
```

```bash
k apply -f readiness-demo.yaml
k expose pod readiness-demo --port=80 --name=ready-svc

# 1단계: Pod은 Running이지만 Ready=0/1 (Readiness 실패 중)
k get pods
# NAME             READY   STATUS    RESTARTS   AGE
# readiness-demo   0/1     Running   0          10s

# Endpoints가 비어있음 → 트래픽이 이 Pod으로 가지 않습니다
k get endpoints ready-svc
# NAME        ENDPOINTS   AGE
# ready-svc   <none>      5s

# 2단계: 파일을 만들어서 "준비 완료" 신호 보내기
k exec readiness-demo -- touch /tmp/ready

# 5~10초 후 확인
k get pods         # Ready=1/1 로 변경됨
k get endpoints ready-svc   # Pod IP가 등록됨

# 3단계: ready 해제 → 다시 트래픽 차단
k exec readiness-demo -- rm /tmp/ready
k get pods         # Ready=0/1 로 변경됨
k get endpoints ready-svc   # 다시 비워짐
```

**이 실습의 핵심**: Readiness Probe는 컨테이너를 재시작하지 않고, Service Endpoint 등록만 제어합니다. 일시적 장애(DB 연결 끊김 등)에서 트래픽을 차단했다가 복구되면 자동으로 다시 받는 구조입니다.

---

### 실습 3 — Liveness 실패 → 재시작 관찰

**동작 원리**: 컨테이너가 시작 후 30초간은 `/tmp/healthy` 파일이 존재하여 Probe가 성공합니다. 30초 후 파일이 삭제되면 Probe가 실패하고, `failureThreshold`(3회) 연속 실패 후 kubelet이 컨테이너를 재시작합니다.

`liveness-fail.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-fail
spec:
  containers:
  - name: app
    image: busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
```

```bash
k apply -f liveness-fail.yaml

# 30초 후 파일 사라지면 liveness 실패 시작
# 약 45초(30초 + 5초×3) 후 첫 번째 재시작 발생
k get pods -w
# NAME            READY   STATUS    RESTARTS   AGE
# liveness-fail   1/1     Running   0          30s
# liveness-fail   1/1     Running   1          50s   ← 재시작!

k describe pod liveness-fail | tail -20
# Events에서 "Liveness probe failed: cat: can't open '/tmp/healthy'" 확인
```

**기대 결과**: RESTARTS 카운트가 계속 증가하는 것을 확인할 수 있습니다. 이것이 바로 Liveness Probe의 동작입니다 — 실패 시 자동 재시작으로 무응답 상태에서 복구합니다.

---

### 실습 4 — 디버깅 시나리오 1: ImagePullBackOff

```bash
k run bad-image --image=nginx-typo:v999

k get pods
# bad-image  0/1  ImagePullBackOff

k describe pod bad-image | tail -15
# Events에서 "Failed to pull image" 메시지 확인

k get events --sort-by=.lastTimestamp | tail -5
```

**진단 포인트**: `describe`의 Events에서 "repository does not exist" 또는 "manifest unknown" 메시지를 확인합니다. 이미지 이름이나 태그를 수정하면 해결됩니다.

---

### 실습 5 — 디버깅 시나리오 2: CrashLoopBackOff

```bash
k run crashing --image=busybox -- sh -c "echo starting; exit 1"

k get pods
# crashing  0/1  CrashLoopBackOff

k logs crashing
# starting

# 이전 인스턴스 로그 (재시작 전 로그 확인)
k logs crashing --previous

k describe pod crashing | tail -15
# Last State: Terminated, Reason: Error, Exit Code: 1
```

**진단 포인트**: `exit 1`로 비정상 종료하므로 kubelet이 반복 재시작합니다. `--previous` 플래그로 이전 인스턴스의 로그를 볼 수 있습니다. 이것은 CrashLoopBackOff 디버깅에서 가장 중요한 명령어입니다.

---

### 실습 6 — 멀티 컨테이너 로그

```bash
k apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: multi-log
spec:
  containers:
  - name: app1
    image: busybox
    command: ['sh', '-c', 'while true; do echo "app1: $(date)"; sleep 5; done']
  - name: app2
    image: busybox
    command: ['sh', '-c', 'while true; do echo "app2: $(date)"; sleep 5; done']
EOF

# 컨테이너 지정 안 하면 에러 발생
k logs multi-log
# error: a container name must be specified

# 컨테이너별 로그 확인
k logs multi-log -c app1
k logs multi-log -c app2

# 모든 컨테이너 동시에 확인
k logs multi-log --all-containers
```

> **CKAD 시험 팁**: 멀티 컨테이너 Pod에서 로그를 볼 때 반드시 `-c <container>` 플래그를 사용하세요. `--all-containers` 플래그도 유용하지만, 특정 컨테이너의 로그만 봐야 하는 경우가 더 많습니다.

---

### 정리

```bash
k delete ns day10
```

---

## 🎯 미니 챌린지 (10분)

```
1. "challenge10" 네임스페이스 생성
2. nginx Pod 만들기:
   - livenessProbe: httpGet, /, 80포트, 5초 후 시작, 10초 주기
   - readinessProbe: tcpSocket, 80포트, 2초 후 시작
3. describe로 두 probe 모두 적용 확인
4. 일부러 실패하는 Pod 생성: image=nginx-bad
   → describe와 events로 원인 찾기
5. busybox Pod을 만들어 30초 후 exit 1로 종료하게 설정
   → CrashLoopBackOff 확인 후 logs --previous로 원인 분석
6. 정리
```

> **CKAD 시험 팁**: 미니 챌린지를 반드시 시간을 재면서 풀어보세요. 실제 시험에서는 Probe YAML을 빠르게 작성하는 속도가 관건입니다. `k run`으로 Pod을 먼저 만들고, `k edit`으로 Probe를 추가하는 것도 좋은 전략입니다.

---

## ✅ 자가 점검

### 개념
- [ ] Liveness vs Readiness Probe의 차이를 한 문장으로 설명할 수 있나요?
- [ ] Startup Probe는 언제, 왜 사용하나요?
- [ ] 3가지 Probe의 실행 순서(Startup → Liveness/Readiness)를 설명할 수 있나요?
- [ ] CrashLoopBackOff일 때 디버깅 순서는?
- [ ] `k logs --previous`는 언제 사용하나요?
- [ ] Readiness Probe 실패 시 Service에 미치는 영향은?
- [ ] ImagePullBackOff 원인을 찾는 명령어는?
- [ ] Probe 타이밍을 너무 빡빡하게 설정하면 어떤 문제가 발생하나요?
- [ ] Pod Phase가 Running인데 Ready가 0/1인 상황을 설명할 수 있나요?

### 명령어
- [ ] livenessProbe / readinessProbe / startupProbe YAML 작성
- [ ] `k logs <pod> --previous`
- [ ] `k describe pod <pod>` 후 Events 섹션 보기
- [ ] `k get events --sort-by=.lastTimestamp`
- [ ] `k top pod` 으로 리소스 사용량 확인

---

## 📖 참고 문서

- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

## 📝 문제 풀이

- [CKAD-exercises: Observability](https://github.com/dgkanatsios/CKAD-exercises/blob/main/f.observability.md)

---

## 💡 오늘의 핵심 한 줄

> **describe → logs → events** — 디버깅의 3종 세트. 이 순서면 95% 해결합니다.
