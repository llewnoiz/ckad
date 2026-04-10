# Day 7 — Volumes + PV/PVC + Job

> **날짜**: 2026-04-14 (화)
> **도메인**: App Design & Build (20%)
> **목표**: 영구 저장 + Job/CronJob 마스터

---

## 🎯 학습 목표

1. **Volume 종류(emptyDir, hostPath, PVC)의 수명 주기를 설명하고 적절한 타입을 선택할 수 있습니다.**
2. **PV/PVC/StorageClass 3계층 구조를 이해하고, 동적 프로비저닝과 Reclaim Policy를 설정할 수 있습니다.**
3. **Job의 completions/parallelism/backoffLimit 조합을 활용하여 배치 워크로드를 설계할 수 있습니다.**
4. **CronJob의 concurrencyPolicy를 이해하고, 스케줄 기반 작업을 안정적으로 운영할 수 있습니다.**

---

## 📚 개념 정리

### 1. Volume 종류와 수명

컨테이너는 기본적으로 **Ephemeral(휘발성) 파일시스템**을 사용합니다. 컨테이너가 재시작되면 파일시스템은 초기 이미지 상태로 돌아갑니다. 따라서 데이터를 보존하려면 **Volume**을 별도로 마운트해야 합니다.

| 타입 | 수명 | 데이터 보존 | 용도 |
|------|------|-------------|------|
| `emptyDir` | Pod | Pod 삭제 시 사라짐 | 컨테이너 간 임시 공유 |
| `hostPath` | Node | Pod 삭제해도 노드에 남음 | 노드 파일 접근 |
| `configMap` | ConfigMap 존재 | 영구 | 설정 주입 |
| `secret` | Secret 존재 | 영구 | 민감 정보 주입 |
| `persistentVolumeClaim` | PV 정책에 따름 | 영구 가능 | 영구 데이터 |

#### 왜 영구 저장이 필요한가? — 실무 시나리오

**시나리오 1: 데이터베이스 Pod**
운영 환경에서 PostgreSQL Pod가 재시작되면 모든 테이블 데이터가 사라집니다. DB의 `/var/lib/postgresql/data` 디렉터리를 PVC로 마운트하면 Pod가 재시작되거나 다른 노드로 스케줄링되어도 데이터가 유지됩니다.

**시나리오 2: 파일 업로드 서비스**
사용자가 업로드한 이미지나 문서를 컨테이너 내부에 저장하면, Deployment가 롤링 업데이트될 때 모든 파일이 소실됩니다. PVC를 `/uploads` 경로에 마운트하면 안전하게 보존할 수 있습니다.

**시나리오 3: 로그 수집**
emptyDir를 사이드카 패턴과 함께 사용하여 애플리케이션 컨테이너가 `/var/log/app`에 쓴 로그를 로그 수집 컨테이너가 읽어서 외부로 전송합니다. Pod 수명 동안만 보존되면 충분한 경우에 적합합니다.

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

#### PV Controller 바인딩 과정 상세

PVC가 생성되면 **PV Controller**가 다음 과정을 수행합니다:

1. **PVC 감지**: kube-controller-manager 내부의 PersistentVolumeController가 새 PVC를 Watch합니다.
2. **후보 PV 탐색**: 아직 바인딩되지 않은(`Available` 상태) PV 목록에서 조건에 맞는 후보를 찾습니다.
3. **매칭 조건 평가** (아래 4가지 모두 충족해야 합니다):
   - AccessMode 일치
   - PVC의 storage 요청 <= PV의 capacity
   - StorageClass 이름 일치 (빈 문자열도 구분합니다)
   - label selector 일치 (PVC에 selector가 있는 경우)
4. **최적 PV 선택**: 조건을 만족하는 PV 중 **가장 작은 용량**의 PV를 선택합니다. (낭비 최소화)
5. **바인딩 완료**: PV의 `claimRef`에 PVC 정보를 기록하고, PV 상태를 `Bound`로 변경합니다.
6. **Pod 스케줄링**: Pod가 해당 PVC를 참조하면 kubelet이 노드에 Volume을 마운트합니다.

매칭되는 PV가 없으면 PVC는 **Pending** 상태로 남습니다. StorageClass가 지정되어 있으면 동적 프로비저닝이 시도됩니다.

#### StorageClass 동적 프로비저닝 상세

정적 프로비저닝은 관리자가 미리 PV를 만들어둬야 하므로 번거롭습니다. **동적 프로비저닝**은 PVC가 생성될 때 StorageClass의 provisioner가 자동으로 PV를 생성합니다.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs    # 클라우드별 provisioner
parameters:
  type: gp3                            # EBS 볼륨 타입
  fsType: ext4
reclaimPolicy: Delete                  # PVC 삭제 시 PV도 삭제
volumeBindingMode: WaitForFirstConsumer  # Pod 스케줄링 후 바인딩
allowVolumeExpansion: true             # 용량 확장 허용
```

**동적 프로비저닝 흐름**:
1. 개발자가 `storageClassName: fast-ssd`인 PVC를 생성합니다.
2. PV Controller가 해당 StorageClass의 provisioner를 호출합니다.
3. Provisioner가 실제 스토리지(예: AWS EBS)를 생성합니다.
4. 자동으로 PV 오브젝트가 만들어지고 PVC와 바인딩됩니다.

> **CKAD 시험 팁**: 시험 환경에서는 보통 default StorageClass가 설정되어 있습니다. PVC에 `storageClassName`을 생략하면 default StorageClass가 사용됩니다. `storageClassName: ""`으로 명시하면 동적 프로비저닝을 비활성화하고 정적 PV만 매칭합니다.

#### Reclaim Policy — PVC 삭제 후 PV는 어떻게 되는가?

PVC가 삭제되면 바인딩되어 있던 PV의 **Reclaim Policy**에 따라 후속 처리가 결정됩니다:

| Policy | 동작 | 용도 |
|--------|------|------|
| `Retain` | PV와 데이터 보존. PV는 `Released` 상태가 되며, 관리자가 수동으로 정리해야 재사용 가능 | 운영 DB 등 데이터 절대 유실 방지 |
| `Delete` | PV와 외부 스토리지(EBS 등) 모두 삭제 | 개발/테스트 환경 자동 정리 |
| `Recycle` | 데이터 삭제 후(`rm -rf /volume/*`) PV를 다시 `Available`로 변경. **Deprecated** — 대신 동적 프로비저닝 사용을 권장합니다 | (사용하지 마세요) |

> **CKAD 시험 팁**: 시험에서 PV를 직접 만들 때 `persistentVolumeReclaimPolicy` 필드를 명시하세요. 기본값은 StorageClass에 따라 다르며, 수동 생성 PV의 기본값은 `Retain`입니다.

### 3. Access Modes

| 모드 | 약어 | 의미 |
|------|------|------|
| `ReadWriteOnce` | RWO | 하나의 노드에서 읽기/쓰기 |
| `ReadOnlyMany` | ROX | 여러 노드에서 읽기만 |
| `ReadWriteMany` | RWX | 여러 노드에서 읽기/쓰기 |
| `ReadWriteOncePod` | RWOP | 하나의 Pod에서만 읽기/쓰기 (v1.29+) |

주의할 점: Access Mode는 **동시 접근을 제어하는 것이지 권한(permission)을 설정하는 것이 아닙니다.** 또한 모든 스토리지 백엔드가 모든 모드를 지원하는 것은 아닙니다. 예를 들어 AWS EBS는 RWO만 지원하고, NFS는 RWX를 지원합니다.

### 4. Job vs CronJob

#### Job — 완료형 워크로드

Job은 **지정된 횟수만큼 성공적으로 완료될 때까지** Pod를 실행하는 컨트롤러입니다. 일반 Pod와 달리 `restartPolicy`가 `Never` 또는 `OnFailure`여야 합니다.

**Job Controller 동작 원리 — completions/parallelism/backoffLimit 상호작용**:

| 필드 | 기본값 | 설명 |
|------|--------|------|
| `completions` | 1 | 총 몇 번 성공해야 Job이 완료되는지 설정합니다 |
| `parallelism` | 1 | 동시에 몇 개의 Pod를 실행할지 설정합니다 |
| `backoffLimit` | 6 | 실패 허용 횟수. 초과 시 Job은 `Failed` 상태가 됩니다 |

**동작 예시 (completions=6, parallelism=3, backoffLimit=4)**:
1. Job Controller가 최초 3개의 Pod를 동시에 생성합니다 (parallelism=3).
2. Pod가 성공하면 completions 카운터가 증가합니다.
3. 성공한 Pod 자리에 새 Pod가 생성되어 항상 parallelism 수만큼 유지합니다.
4. Pod가 실패하면 backoffLimit 카운터가 증가합니다.
5. backoffLimit(4)에 도달하면 남은 completions가 있어도 Job은 실패 처리됩니다.
6. 6번 모두 성공하면 Job은 `Complete` 상태가 됩니다.

**backoff 지연**: 실패 시 재시도 간격은 지수적으로 증가합니다 (10s, 20s, 40s, ..., 최대 6분). 이를 통해 일시적 장애 복구 시간을 확보합니다.

> **CKAD 시험 팁**: `k create job` 명령어로 빠르게 생성한 뒤 `k edit job`으로 completions/parallelism을 수정하는 것이 가장 빠릅니다. 단, 이미 실행 중인 Job의 completions는 변경할 수 없으니 주의하세요.

#### CronJob — 스케줄 기반 반복 작업

CronJob은 cron 스케줄에 따라 **주기적으로 Job을 생성**하는 상위 컨트롤러입니다.

```
* * * * *
│ │ │ │ │
│ │ │ │ └── 요일 (0-7, 0과 7 모두 일요일)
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

#### CronJob concurrencyPolicy 상세

이전 Job이 아직 실행 중인데 새 스케줄 시간이 도래하면 어떻게 할지를 `concurrencyPolicy`로 제어합니다:

| Policy | 동작 | 사용 사례 |
|--------|------|-----------|
| `Allow` (기본값) | 이전 Job 실행 여부와 무관하게 새 Job을 생성합니다 | 독립적인 작업 (예: 알림 발송) |
| `Forbid` | 이전 Job이 아직 실행 중이면 새 Job 생성을 건너뜁니다 | 중복 실행 시 문제가 되는 작업 (예: DB 백업) |
| `Replace` | 이전 Job을 종료하고 새 Job으로 교체합니다 | 최신 실행만 의미 있는 작업 (예: 캐시 갱신) |

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid          # 이전 백업이 끝나야 다음 실행
  startingDeadlineSeconds: 200       # 스케줄 시간 + 200초 내 시작 못하면 스킵
  successfulJobsHistoryLimit: 3      # 성공 Job 기록 3개 유지
  failedJobsHistoryLimit: 1          # 실패 Job 기록 1개 유지
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: postgres:15
            command: ['pg_dump', '-h', 'db-svc', '-U', 'admin', 'mydb']
          restartPolicy: OnFailure
```

> **CKAD 시험 팁**: CronJob YAML을 처음부터 쓰지 마세요. `k create cronjob --dry-run=client -o yaml`로 뼈대를 생성한 뒤 `concurrencyPolicy`, `successfulJobsHistoryLimit` 등을 추가하는 것이 훨씬 빠릅니다.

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

**동작 원리**: writer 컨테이너와 reader 컨테이너가 동일한 emptyDir 볼륨을 `/data`에 마운트합니다. 두 컨테이너는 같은 Pod 내에 있으므로 동일한 디스크 공간을 공유합니다. Pod가 삭제되면 emptyDir 데이터도 함께 사라집니다.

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
  persistentVolumeReclaimPolicy: Retain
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

**기대 결과**: PV가 1Gi, PVC가 100Mi를 요청했으므로 조건을 만족합니다. AccessMode도 RWO로 일치하므로 PVC는 `Bound` 상태가 됩니다.

### 실습 3 — 운영 DB 데이터를 Pod 재시작 후에도 유지하기 (시나리오 실습)

**시나리오**: nginx Pod에 PVC를 마운트하고, 데이터를 기록한 뒤 Pod를 삭제-재생성해도 데이터가 남아있는지 확인합니다.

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
# Step 1: Pod 생성 및 데이터 기록
k apply -f pod-with-pvc.yaml
k exec pvc-pod -- sh -c 'echo "persistent data" > /usr/share/nginx/html/index.html'
k exec pvc-pod -- cat /usr/share/nginx/html/index.html
# persistent data

# Step 2: Pod 삭제
k delete pod pvc-pod

# Step 3: 동일한 PVC를 참조하는 Pod 재생성
k apply -f pod-with-pvc.yaml

# Step 4: 데이터 잔존 확인
k exec pvc-pod -- cat /usr/share/nginx/html/index.html
# persistent data   <-- Pod를 삭제했다 재생성해도 데이터가 유지됩니다!
```

**동작 원리**: Pod가 삭제되어도 PVC와 PV는 그대로 남아있습니다. 새 Pod가 같은 PVC를 참조하면 기존 PV가 다시 마운트되므로 데이터가 보존됩니다. 이것이 StatefulSet이 DB 워크로드에 PVC를 사용하는 핵심 원리입니다.

**기대 결과**: Step 4에서 "persistent data"가 출력되면 성공입니다. emptyDir이었다면 Pod 삭제 시 데이터가 사라졌을 것입니다.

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
# 처음에 3개 Pod가 동시에 실행되고, 하나가 완료될 때마다 새 Pod가 생성됩니다.
# 총 6개가 성공하면 Job은 Complete 상태가 됩니다.
k get pods -l job-name=parallel-job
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

> **CKAD 시험 팁**: `k create job --from=cronjob/<name>`은 CronJob을 즉시 실행해볼 수 있는 매우 유용한 명령어입니다. 디버깅 시 스케줄을 기다리지 않아도 됩니다.

### 정리

```bash
k delete ns day7
k delete pv my-pv
```

---

## 🔧 트러블슈팅: PVC가 Pending 상태일 때

PVC가 `Pending` 상태에서 벗어나지 못하는 것은 가장 흔한 스토리지 관련 문제입니다. 아래 순서대로 원인을 진단하세요.

### 진단 명령어

```bash
# PVC 상태 확인
k get pvc
k describe pvc <pvc-name>   # Events 섹션을 반드시 확인하세요

# PV 상태 확인
k get pv

# StorageClass 확인
k get sc
```

### 주요 원인과 해결법

| 원인 | describe 출력 예시 | 해결법 |
|------|---------------------|--------|
| **Capacity 미스매치** | "no persistent volumes available for this claim" | PV의 capacity가 PVC 요청보다 크거나 같은지 확인합니다. PV 500Mi, PVC 1Gi이면 바인딩 불가입니다 |
| **AccessMode 미스매치** | "no persistent volumes available for this claim" | PV와 PVC의 accessModes가 일치하는지 확인합니다. PV가 RWO인데 PVC가 RWX를 요청하면 실패합니다 |
| **StorageClass 미스매치** | "storageclass \"fast\" not found" 또는 매칭 실패 | PVC의 `storageClassName`과 PV의 `storageClassName`이 정확히 같은지 확인합니다. 대소문자에 주의하세요 |
| **StorageClass 없음** | "no persistent volumes available" | `k get sc`로 클러스터에 StorageClass가 존재하는지 확인합니다. default SC가 없으면 `storageClassName: ""`을 명시해야 정적 PV와 매칭됩니다 |
| **PV가 이미 Bound** | "no persistent volumes available" | 해당 PV가 다른 PVC에 이미 바인딩되어 있는지 확인합니다. PV:PVC는 1:1 관계입니다 |
| **Provisioner 오류** | "failed to provision volume" | 동적 프로비저닝 사용 시 provisioner Pod가 정상 동작하는지 확인합니다 |

### 디버깅 실전 예시

```bash
# 1. PVC 상태와 이벤트 확인
k describe pvc my-pvc
# ... Events:
#   Warning  ProvisioningFailed  no persistent volumes available for this claim

# 2. PV 목록과 상태 확인
k get pv -o wide
# NAME   CAPACITY  ACCESS MODES  RECLAIM POLICY  STATUS     STORAGECLASS
# my-pv  500Mi     RWO           Retain          Available  standard

# 3. PVC 요구사항과 비교
k get pvc my-pvc -o yaml | grep -A5 resources
#   resources:
#     requests:
#       storage: 1Gi    <-- 1Gi 요청인데 PV는 500Mi --> 용량 부족!

# 4. 해결: PV 용량을 늘리거나 PVC 요청을 줄이세요
```

> **CKAD 시험 팁**: PVC Pending 문제는 시험에서 자주 출제됩니다. `k describe pvc`의 Events 섹션이 가장 중요한 단서를 제공합니다. 항상 capacity, accessMode, storageClassName 세 가지를 먼저 대조하세요.

---

## 🎯 미니 챌린지 (10분)

```
1. "challenge7" 네임스페이스 생성
2. PV 만들기 (500Mi, RWO, hostPath: /tmp/ckad)
3. PVC 만들기 (200Mi, RWO) → Bound 확인
4. Pod 만들기 (nginx, /usr/share/nginx/html에 PVC 마운트)
5. Pod 안에서 index.html 파일 생성 → Pod 삭제 → 재생성 → 파일 잔존 확인
6. Job 만들기:
   - busybox 이미지
   - "task done" 출력
   - completions: 3, parallelism: 2 설정
   - 로그로 확인
7. CronJob 만들기:
   - 매 2분마다 실행
   - busybox로 date 출력
   - concurrencyPolicy: Forbid 설정
8. 정리
```

---

## ✅ 자가 점검

### 개념
- [ ] emptyDir과 hostPath의 차이를 수명 관점에서 설명할 수 있습니까?
- [ ] PVC가 Pending 상태일 때 확인해야 할 3가지는 무엇입니까?
- [ ] ReadWriteOnce와 ReadWriteMany의 차이는 무엇이며, 어떤 스토리지가 RWX를 지원합니까?
- [ ] Job과 일반 Pod의 핵심 차이는 무엇입니까?
- [ ] CronJob의 concurrencyPolicy 3가지 옵션을 설명할 수 있습니까?
- [ ] Reclaim Policy의 Retain과 Delete의 차이를 설명할 수 있습니까?
- [ ] 동적 프로비저닝과 정적 프로비저닝의 차이는 무엇입니까?
- [ ] Job의 backoffLimit에 도달하면 어떤 일이 발생합니까?

### 명령어
- [ ] `k create job <n> --image=... -- <command>`
- [ ] `k create cronjob <n> --image=... --schedule="..." -- <command>`
- [ ] `k create job manual --from=cronjob/<name>`
- [ ] PVC yaml 작성 (accessModes, requests.storage, storageClassName)
- [ ] Pod에서 PVC 마운트 yaml
- [ ] `k describe pvc <name>` — Events 확인으로 Pending 원인 진단

---

## 📖 참고 문서

- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)

## 📝 문제 풀이

- [CKAD-exercises: State Persistence](https://github.com/dgkanatsios/CKAD-exercises/blob/main/g.state.md)

---

## 💡 오늘의 핵심 한 줄

> **PV는 관리자, PVC는 사용자** — 역할 분리의 핵심. 시험에선 보통 PVC만 만들면 된다. PVC가 Pending이면 capacity/accessMode/storageClassName 세 가지를 먼저 대조하세요.
