# Day 10 — Observability (Probes + 디버깅)

> **날짜**: 2026-04-17 (금)
> **도메인**: Application Observability & Maintenance (15%)
> **목표**: 3가지 Probe + 디버깅 명령어 마스터

---

## 📚 개념 정리

### 1. 3가지 Probe ⭐

**Liveness Probe** — "컨테이너가 살아있나?"
- 실패 시 → 컨테이너 **재시작** (Pod은 유지)
- 데드락 감지에 사용
- 너무 민감하게 설정하면 무한 재시작 위험

**Readiness Probe** — "트래픽 받을 준비됐나?"
- 실패 시 → Service의 **endpoint에서 제외** (재시작 X)
- 시작 시 초기화 시간 필요한 앱에 필수
- DB 연결 끊긴 동안 트래픽 차단할 때 유용

**Startup Probe** — "시작이 끝났나?"
- 실패 시 → 컨테이너 재시작
- **다른 Probe를 일시 정지**시킴
- 시작이 느린 레거시 앱에 사용

| Probe | 실패 시 동작 | Service 영향 | 사용 시점 |
|-------|-------------|-------------|-----------|
| Liveness | 재시작 | 없음 | 데드락 감지 |
| Readiness | endpoint 제외 | 트래픽 차단 | 일시적 장애 |
| Startup | 재시작 | 없음 | 느린 시작 |

### 2. Probe 검사 방식 3가지

```yaml
# 1. httpGet
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080

# 2. tcpSocket
readinessProbe:
  tcpSocket:
    port: 3306

# 3. exec
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
```

### 3. Probe 타이밍 파라미터

| 필드 | 의미 | 기본값 |
|------|------|--------|
| `initialDelaySeconds` | 첫 검사 전 대기 | 0 |
| `periodSeconds` | 검사 주기 | 10 |
| `timeoutSeconds` | 검사 타임아웃 | 1 |
| `successThreshold` | 성공 판정 연속 횟수 | 1 |
| `failureThreshold` | 실패 판정 연속 횟수 | 3 |

### 4. 디버깅 도구 모음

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
k describe pod <pod>            # ★ Events 섹션이 핵심
k get events --sort-by=.lastTimestamp
k get events -w
k get pod <pod> -o yaml
```

**리소스 사용량**:
```bash
k top node
k top pod
k top pod -A
k top pod --containers
```
> ⚠️ `k top`은 metrics-server 필요

### 5. 주요 Pod 상태

| 상태 | 의미 | 원인 |
|------|------|------|
| `ImagePullBackOff` | 이미지 가져오기 실패 | 이미지 이름 오타, registry 인증 |
| `CrashLoopBackOff` | 시작 후 즉시 죽음 (반복) | 명령어 오류, app crash |
| `Pending` (오래) | 스케줄링 불가 | 리소스 부족, taint, nodeSelector |
| `OOMKilled` | 메모리 limit 초과 | limit 부족 |

### 6. 디버깅 순서 ⭐

```
1. k get pods                          → 상태 확인
2. k describe pod <pod>                → Events 섹션
3. k logs <pod>                        → 컨테이너 로그
4. k logs <pod> --previous             → 재시작 전 로그
5. k get events --sort-by=.lastTimestamp  → 클러스터 이벤트
6. k exec <pod> -- sh                  → 직접 확인
```

---

## 🛠 실습

```bash
k create ns day10 && kn day10
```

### 실습 1 — Liveness Probe (httpGet)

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
```

### 실습 2 — Readiness Probe로 트래픽 제어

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

# Pod은 Running이지만 Ready=0/1
k get pods

# Endpoints 비어있음
k get endpoints ready-svc

# 파일 만들어서 ready 만들기
k exec readiness-demo -- touch /tmp/ready

# 잠시 후
k get pods         # Ready=1/1
k get endpoints ready-svc   # Pod IP 등록됨

# 다시 ready 해제
k exec readiness-demo -- rm /tmp/ready
k get pods         # Ready=0/1
k get endpoints ready-svc   # 다시 비워짐
```

### 실습 3 — Liveness 실패 → 재시작 관찰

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

# 30초 후 파일 사라지면 liveness 실패
k get pods -w
# RESTARTS 카운트 증가

k describe pod liveness-fail | tail -20
# Events에서 "Liveness probe failed"
```

### 실습 4 — 디버깅 시나리오 1: ImagePullBackOff

```bash
k run bad-image --image=nginx-typo:v999

k get pods
# bad-image  0/1  ImagePullBackOff

k describe pod bad-image | tail -15
# Events에서 "Failed to pull image"

k get events --sort-by=.lastTimestamp | tail -5
```

### 실습 5 — 디버깅 시나리오 2: CrashLoopBackOff

```bash
k run crashing --image=busybox -- sh -c "echo starting; exit 1"

k get pods
# crashing  0/1  CrashLoopBackOff

k logs crashing
# starting

# 이전 인스턴스 로그
k logs crashing --previous

k describe pod crashing | tail -15
```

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

# 컨테이너 지정 안 하면 에러
k logs multi-log
# error: a container name must be specified

# 컨테이너별
k logs multi-log -c app1
k logs multi-log -c app2

# 모든 컨테이너 동시
k logs multi-log --all-containers
```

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
5. 정리
```

---

## ✅ 자가 점검

### 개념
- [ ] Liveness vs Readiness Probe의 차이는?
- [ ] Startup Probe는 언제 쓰나?
- [ ] CrashLoopBackOff일 때 디버깅 순서는?
- [ ] `k logs --previous`는 언제 쓰나?
- [ ] Readiness Probe 실패 시 Service 영향은?
- [ ] ImagePullBackOff 원인 찾는 명령어는?

### 명령어
- [ ] livenessProbe / readinessProbe yaml 작성
- [ ] `k logs <pod> --previous`
- [ ] `k describe pod <pod>` 후 Events 섹션 보기
- [ ] `k get events --sort-by=.lastTimestamp`

---

## 📖 참고 문서

- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)

## 📝 문제 풀이

- [CKAD-exercises: Observability](https://github.com/dgkanatsios/CKAD-exercises/blob/main/f.observability.md)

---

## 💡 오늘의 핵심 한 줄

> **describe → logs → events** — 디버깅의 3종 세트. 이 순서면 95% 해결.
