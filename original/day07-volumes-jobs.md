# Day 7 — Volumes + PV/PVC + Job

> **날짜**: 2026-04-14 (화)
> **도메인**: App Design & Build (20%)
> **목표**: 영구 저장 + Job/CronJob 마스터

---

## 📚 개념 정리

### 1. Volume 종류와 수명

| 타입 | 수명 | 데이터 보존 | 용도 |
|------|------|-------------|------|
| `emptyDir` | Pod | Pod 삭제 시 사라짐 | 컨테이너 간 임시 공유 |
| `hostPath` | Node | Pod 삭제해도 노드에 남음 | 노드 파일 접근 |
| `configMap` | ConfigMap 존재 | 영구 | 설정 주입 |
| `secret` | Secret 존재 | 영구 | 민감 정보 주입 |
| `persistentVolumeClaim` | PV 정책에 따름 | 영구 가능 | 영구 데이터 |

### 2. PV / PVC / StorageClass

**3계층 구조**:

```
StorageClass    (관리자 정의 - 동적 프로비저닝 템플릿)
     │
     ▼ provisions
PersistentVolume (실제 스토리지 자원)
     │
     ▼ binds with
PersistentVolumeClaim (사용자 요청)
     │
     ▼ used by
Pod (volumes에서 PVC 참조)
```

**역할 분리**:
- **PV**: 클러스터 관리자가 정의 (또는 동적 생성). "이 클러스터엔 100GB 있어"
- **PVC**: 개발자가 정의. "내 Pod엔 10GB 필요해"
- **K8s가 자동 매칭**: PVC 요구사항과 맞는 PV를 자동 바인딩

**바인딩 조건**:
1. AccessMode 일치
2. PVC의 storage 요청 ≤ PV의 capacity
3. StorageClass 일치 (있는 경우)
4. Selector 일치 (있는 경우)

### 3. Access Modes

| 모드 | 의미 |
|------|------|
| `ReadWriteOnce` (RWO) | 하나의 노드에서 읽기/쓰기 |
| `ReadOnlyMany` (ROX) | 여러 노드에서 읽기만 |
| `ReadWriteMany` (RWX) | 여러 노드에서 읽기/쓰기 |

### 4. Job vs CronJob

**Job**:
- 완료까지 실행되는 일회성 작업
- 성공할 때까지 재시도 (`backoffLimit`)
- 병렬 실행 가능 (`parallelism`, `completions`)

**CronJob**:
- 스케줄에 따라 Job 생성
- cron 표현식 사용

```
* * * * *
│ │ │ │ │
│ │ │ │ └── 요일 (0-7)
│ │ │ └──── 월 (1-12)
│ │ └────── 일 (1-31)
│ └──────── 시 (0-23)
└────────── 분 (0-59)
```

자주 쓰는 스케줄:
- `*/5 * * * *` — 매 5분
- `0 * * * *` — 매시 정각
- `0 0 * * *` — 매일 자정
- `0 0 * * 0` — 매주 일요일

---

## 🛠 실습

```bash
k create ns day7 && kn day7
```

### 실습 1 — emptyDir 공유

`emptydir.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-data
spec:
  containers:
  - name: writer
    image: busybox
    command: ['sh', '-c', 'echo "from writer" > /data/message; sleep 3600']
    volumeMounts:
    - name: shared
      mountPath: /data
  - name: reader
    image: busybox
    command: ['sh', '-c', 'sleep 5; cat /data/message; sleep 3600']
    volumeMounts:
    - name: shared
      mountPath: /data
  volumes:
  - name: shared
    emptyDir: {}
```

```bash
k apply -f emptydir.yaml
k logs shared-data -c reader
# from writer
```

### 실습 2 — PV와 PVC

`pv.yaml`:
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  hostPath:
    path: /tmp/data
```

`pvc.yaml`:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 100Mi
```

```bash
k apply -f pv.yaml
k apply -f pvc.yaml

# Bound 상태 확인
k get pv
k get pvc
```

### 실습 3 — Pod에서 PVC 사용

`pod-with-pvc.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: data
      mountPath: /usr/share/nginx/html
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: my-pvc
```

```bash
k apply -f pod-with-pvc.yaml
k exec pvc-pod -- ls /usr/share/nginx/html
```

### 실습 4 — Job

```bash
# imperative 생성
k create job hello --image=busybox -- echo "Hello CKAD"

# 상태
k get jobs
k get pods

# 로그
k logs job/hello

# Job 삭제 (Pod도 함께 삭제됨)
k delete job hello
```

### 실습 5 — 병렬 Job

`parallel-job.yaml`:
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: parallel-job
spec:
  parallelism: 3      # 동시 실행 3개
  completions: 6      # 총 6번 성공
  backoffLimit: 4     # 재시도 한계
  template:
    spec:
      containers:
      - name: worker
        image: busybox
        command: ['sh', '-c', 'echo "Hello from $HOSTNAME"; sleep 5']
      restartPolicy: Never
```

```bash
k apply -f parallel-job.yaml
k get jobs -w
```

### 실습 6 — CronJob

```bash
# 매 1분마다
k create cronjob hello-cron \
  --image=busybox \
  --schedule="*/1 * * * *" \
  -- echo "Tick at $(date)"

# 상태
k get cronjobs
k get jobs -w

# 수동 트리거 (cron 기다리지 않고)
k create job manual --from=cronjob/hello-cron
```

### 정리

```bash
k delete ns day7
k delete pv my-pv
```

---

## 🎯 미니 챌린지 (10분)

```
1. "challenge7" 네임스페이스 생성
2. PV 만들기 (500Mi, RWO, hostPath: /tmp/ckad)
3. PVC 만들기 (200Mi, RWO) → Bound 확인
4. Pod 만들기 (nginx, /usr/share/nginx/html에 PVC 마운트)
5. Job 만들기:
   - busybox 이미지
   - "task done" 출력
   - 로그로 확인
6. CronJob 만들기:
   - 매 2분마다 실행
   - busybox로 date 출력
7. 정리
```

---

## ✅ 자가 점검

### 개념
- [ ] emptyDir과 hostPath의 차이는?
- [ ] PVC가 Pending 상태일 때 무엇을 확인하나?
- [ ] ReadWriteOnce와 ReadWriteMany의 차이는?
- [ ] Job과 일반 Pod의 차이는?
- [ ] CronJob의 cron 표현식 의미는?

### 명령어
- [ ] `k create job <n> --image=... -- <command>`
- [ ] `k create cronjob <n> --image=... --schedule="..." -- <command>`
- [ ] PVC yaml 작성 (accessModes, requests.storage)
- [ ] Pod에서 PVC 마운트 yaml

---

## 📖 참고 문서

- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)

## 📝 문제 풀이

- [CKAD-exercises: State Persistence](https://github.com/dgkanatsios/CKAD-exercises/blob/main/g.state.md)

---

## 💡 오늘의 핵심 한 줄

> **PV는 관리자, PVC는 사용자** — 역할 분리의 핵심. 시험에선 보통 PVC만 만들면 된다.
