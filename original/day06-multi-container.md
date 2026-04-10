# Day 6 — Multi-container + Init container

> **날짜**: 2026-04-13 (월)
> **도메인**: App Design & Build (20%)
> **목표**: Multi-container 패턴 4종 + Init container 마스터

---

## 📚 개념 정리

### 1. 왜 Pod 안에 컨테이너를 여러 개?

기본은 1 Pod = 1 컨테이너지만, 다음 경우엔 여러 개:

- **밀접하게 결합된 컴포넌트** (앱 + 로그 수집기)
- **함께 스케일되어야 하는 컴포넌트**
- **localhost 통신이 필요한 컴포넌트**
- **공유 볼륨이 필요한 컴포넌트**

### 2. 주요 패턴 4가지

#### 패턴 1 — Sidecar (사이드카)

메인 컨테이너를 보조하는 컨테이너.

**예시**: 앱이 파일에 로그 쓰고, 사이드카가 그 파일을 외부로 전송

```
┌─── Pod ────┐
│ ┌──┐ ┌──┐ │
│ │app│ │log│ │
│ └──┘ └──┘ │
│   ↑    ↑  │
│   └emptyDir┘ (공유 볼륨)
└────────────┘
```

#### 패턴 2 — Ambassador

외부 서비스 접근을 대리하는 컨테이너.

**예시**: 메인 앱은 `localhost:6379`로 Redis 접근, ambassador가 실제 Redis 클러스터로 프록시

#### 패턴 3 — Adapter

데이터 형식을 변환하는 컨테이너.

**예시**: 메인 앱이 자기만의 메트릭 형식으로 출력, adapter가 Prometheus 형식으로 변환

#### 패턴 4 — Init container

메인 컨테이너 시작 전에 실행되는 일회성 컨테이너.

**일반 컨테이너와의 차이**:
- 순차 실행 (정의 순서대로)
- 모든 init이 성공해야 메인 시작
- 메인 컨테이너 시작 후엔 종료된 상태

**용도**:
- DB 마이그레이션
- 외부 서비스 대기 (DB 준비될 때까지)
- 설정 파일 다운로드
- 권한 설정

### 3. 컨테이너 간 통신

같은 Pod 내 컨테이너들은:

- **네트워크 공유**: 같은 IP, `localhost`로 서로 접근
- **볼륨 공유**: emptyDir 등으로 파일 공유
- **PID 공유 불가** (기본): 서로의 프로세스는 못 봄

```yaml
# 컨테이너 A에서 컨테이너 B 접근:
curl localhost:8080
```

---

## 🛠 실습

```bash
k create ns day6 && kn day6
```

### 실습 1 — Sidecar 패턴

`sidecar.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-logger
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'i=0; while true; do echo "$(date) log entry $i" >> /var/log/app.log; i=$((i+1)); sleep 2; done']
    volumeMounts:
    - name: logs
      mountPath: /var/log
  - name: logger
    image: busybox
    command: ['sh', '-c', 'tail -f /var/log/app.log']
    volumeMounts:
    - name: logs
      mountPath: /var/log
  volumes:
  - name: logs
    emptyDir: {}
```

```bash
k apply -f sidecar.yaml

# 컨테이너별로 로그 보기 (★ 시험 자주 나옴)
k logs app-with-logger -c app
k logs app-with-logger -c logger

# 컨테이너별 exec
k exec app-with-logger -c app -- ls /var/log
k exec app-with-logger -c logger -- cat /var/log/app.log
```

### 실습 2 — Init container

`init.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:
  - name: init-step1
    image: busybox
    command: ['sh', '-c', 'echo "Step 1..."; sleep 3; echo "Step 1 done"']
  - name: init-step2
    image: busybox
    command: ['sh', '-c', 'echo "Step 2..."; sleep 3; echo "Step 2 done"']
  containers:
  - name: main
    image: nginx
```

```bash
k apply -f init.yaml

# 초기화 진행 관찰
k get pods -w
# Init:0/2 → Init:1/2 → PodInitializing → Running

# 각 init 컨테이너 로그
k logs init-demo -c init-step1
k logs init-demo -c init-step2
```

### 실습 3 — Init container로 외부 의존성 대기

`wait-for-service.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wait-app
spec:
  initContainers:
  - name: wait-for-db
    image: busybox
    command: ['sh', '-c', 'until nslookup db-svc; do echo waiting for db; sleep 2; done']
  containers:
  - name: app
    image: nginx
```

```bash
k apply -f wait-for-service.yaml

# Pod이 init 단계에서 멈춰있음
k get pods
# wait-app  0/1  Init:0/1  ...

# 로그 확인
k logs wait-app -c wait-for-db -f
# waiting for db
# (Ctrl+C)

# db 서비스 만들기
k create deploy db --image=nginx
k expose deploy db --port=80 --name=db-svc

# 잠시 후 init 통과
k get pods
```

### 실습 4 — Ambassador 패턴 (간단)

`ambassador.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ambassador-demo
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'while true; do wget -qO- localhost:80; sleep 5; done']
  - name: ambassador
    image: nginx
```

```bash
k apply -f ambassador.yaml
k logs ambassador-demo -c app
# nginx welcome page HTML 출력
```

### 정리

```bash
k delete ns day6
```

---

## 🎯 미니 챌린지 (10분)

```
1. "challenge6" 네임스페이스 생성
2. Pod "data-pipeline" 생성:
   - Init container "init-data": busybox로 /data/source.txt에 "raw data" 쓰기
   - 메인 컨테이너 "processor": busybox로 /data/source.txt 읽어서 출력 후 sleep 3600
   - 둘이 emptyDir 공유
3. processor 컨테이너 로그에서 "raw data" 확인
4. 정리
```

---

## ✅ 자가 점검

### 개념
- [ ] Sidecar와 Init container의 차이는?
- [ ] 같은 Pod 내 컨테이너끼리 어떻게 통신하나?
- [ ] emptyDir는 언제 사라지나? (Pod 삭제 시)
- [ ] Init container가 실패하면?
- [ ] 멀티 컨테이너 Pod에서 특정 컨테이너 로그만 보려면?

### 명령어
- [ ] `k logs <pod> -c <container>`
- [ ] `k exec <pod> -c <container> -- <command>`
- [ ] `k logs <pod> --all-containers`
- [ ] yaml에 initContainers 작성
- [ ] yaml에 emptyDir + volumeMounts 작성

---

## 📖 참고 문서

- [Multi-container Pods](https://kubernetes.io/docs/concepts/workloads/pods/#how-pods-manage-multiple-containers)
- [Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)

## 📝 문제 풀이

- [CKAD-exercises: Multi-container Pods](https://github.com/dgkanatsios/CKAD-exercises/blob/main/c.multi_container_pods.md)

---

## 💡 오늘의 핵심 한 줄

> **`-c <container>`** — 멀티 컨테이너 Pod에선 logs와 exec 모두 컨테이너 지정 필수.
