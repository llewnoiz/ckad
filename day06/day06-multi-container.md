# Day 6 — Multi-container Pod 패턴 + Init Container 완전 정복

> **날짜**: 2026-04-13 (월)
> **도메인**: App Design & Build (20%)
> **목표**: Multi-container 패턴 4종(Sidecar, Ambassador, Adapter, Init)을 실무 관점에서 이해하고, Pod 내부 통신 원리와 트러블슈팅까지 마스터합니다.

---

## 🎯 학습 목표

이 강의를 마치면 다음을 할 수 있습니다:

1. **Pod 내 다중 컨테이너가 필요한 상황을 판단**하고, 적절한 패턴(Sidecar / Ambassador / Adapter)을 선택할 수 있습니다.
2. **Init Container의 실행 순서와 실패 동작을 정확히 설명**하고, 실무에서 DB 마이그레이션, 의존성 대기, 설정 다운로드 등에 활용할 수 있습니다.
3. **Pod 내 network namespace 공유 원리**를 이해하고, 컨테이너 간 `localhost` 통신과 `emptyDir` 볼륨 공유를 구현할 수 있습니다.
4. **`kubectl logs -c`와 `kubectl exec -c`를 자유자재로 사용**하여 멀티 컨테이너 Pod을 디버깅할 수 있습니다.

---

## 📚 개념 정리

### 1. 왜 Pod 안에 컨테이너를 여러 개 넣나요?

Kubernetes의 기본 원칙은 **1 Pod = 1 컨테이너**입니다. 하지만 다음과 같은 상황에서는 하나의 Pod 안에 여러 컨테이너를 배치하는 것이 올바른 설계입니다:

| 조건 | 설명 | 예시 |
|------|------|------|
| **밀접한 결합** | 두 프로세스가 항상 함께 동작해야 합니다 | 웹 앱 + 로그 수집기 |
| **동일 스케일링** | 함께 스케일 아웃/인 되어야 합니다 | 앱 서버 + 캐시 프록시 |
| **localhost 통신** | 네트워크 지연 없이 통신해야 합니다 | 앱 + 로컬 프록시 |
| **파일 공유** | 동일 볼륨에서 실시간으로 데이터를 주고받아야 합니다 | 앱(로그 생산) + Fluentd(로그 소비) |

> **판단 기준**: "이 두 컨테이너가 서로 다른 노드에서 실행되면 동작하지 않는가?" — 그렇다면 같은 Pod에 넣으세요. 그렇지 않다면 별도 Pod으로 분리하세요.

---

### 2. Pod 내부 통신 원리 — Network Namespace 공유

멀티 컨테이너 Pod을 이해하려면 **Pod 내부에서 컨테이너들이 어떻게 자원을 공유하는지**를 먼저 알아야 합니다.

#### pause 컨테이너와 Network Namespace

Pod가 생성될 때 Kubernetes는 가장 먼저 **pause 컨테이너**(인프라 컨테이너)를 실행합니다. 이 pause 컨테이너가 Network Namespace를 소유하고, 이후 생성되는 모든 앱 컨테이너가 이 namespace에 조인합니다. pause 컨테이너는 아무런 작업도 하지 않고 단지 namespace를 유지하는 역할만 수행합니다.

```
┌──────────────────── Pod ────────────────────┐
│                                              │
│  ┌──────────┐    ┌──────────┐               │
│  │Container A│    │Container B│               │
│  │ :8080     │    │ :9090     │               │
│  └─────┬────┘    └─────┬────┘               │
│        │               │                     │
│  ══════╧═══════════════╧══════════           │
│        Network Namespace (공유)               │
│        - 동일 IP 주소                         │
│        - 동일 포트 공간                       │
│        - localhost로 상호 접근                 │
│        - pause 컨테이너가 소유                │
│                                              │
│  ──────────────────────────────              │
│        Volume (emptyDir 등 공유)              │
│                                              │
│  PID Namespace: 기본 분리                     │
│    (shareProcessNamespace: true로 공유 가능)  │
└──────────────────────────────────────────────┘
```

**핵심 원리를 하나씩 살펴보겠습니다**:

- **Network Namespace 공유**: 같은 Pod 안의 모든 컨테이너는 **동일한 네트워크 네임스페이스**를 사용합니다. 이는 Linux 커널 수준에서 네트워크 인터페이스, IP 주소, 포트 범위를 공유한다는 의미입니다. 따라서 Container A가 포트 8080을 열면, Container B에서 `localhost:8080`으로 접근할 수 있습니다.

- **포트 충돌 주의**: 같은 네트워크 네임스페이스를 공유하므로, 두 컨테이너가 동일한 포트를 바인딩하면 충돌이 발생합니다. 반드시 서로 다른 포트를 사용하세요.

- **Volume 공유**: `emptyDir`, `hostPath`, `configMap` 등의 볼륨을 동일한 이름으로 마운트하면 파일 시스템을 통해 데이터를 공유할 수 있습니다. 각 컨테이너의 mountPath는 달라도 됩니다 — 중요한 것은 volume 이름이 동일해야 한다는 점입니다.

- **PID Namespace**: 기본적으로 분리되어 있습니다. `shareProcessNamespace: true`를 Pod 스펙에 설정하면 서로의 프로세스를 볼 수 있습니다. 디버깅이나 프로세스 모니터링 시 유용합니다.

- **IPC Namespace**: 기본적으로 공유됩니다. 따라서 세마포어, 공유 메모리 등 IPC 메커니즘을 컨테이너 간에 사용할 수 있습니다.

```yaml
# Container A에서 Container B로 접근하는 방법
# (Container B가 포트 9090에서 리스닝 중일 때)
curl localhost:9090
```

> **CKAD 시험 팁**: 같은 Pod 내 컨테이너 간 통신에는 Service나 DNS 설정이 필요 없습니다. 단순히 `localhost:<port>`로 접근하면 됩니다. 이 원리를 이해하고 있으면 Ambassador, Sidecar 패턴 문제를 빠르게 풀 수 있습니다.

---

### 3. 주요 패턴 4가지

#### 패턴 1 — Sidecar (사이드카)

메인 컨테이너의 기능을 **보조하고 확장**하는 컨테이너입니다. 메인 앱의 코드를 수정하지 않고도 부가 기능을 덧붙일 수 있다는 것이 핵심 장점입니다.

```
┌────────────── Pod ──────────────┐
│  ┌────────┐      ┌───────────┐ │
│  │  App   │      │  Sidecar  │ │
│  │(메인)  │      │ (보조)    │ │
│  └───┬────┘      └─────┬─────┘ │
│      │    emptyDir      │       │
│      └──────────────────┘       │
└─────────────────────────────────┘
```

**실무 사례**:

| Sidecar | 역할 | 설명 |
|---------|------|------|
| **Fluentd / Filebeat** | 로그 수집 | 앱이 파일에 쓴 로그를 읽어 Elasticsearch, CloudWatch 등으로 전송합니다 |
| **Envoy Proxy** | 서비스 메시 | Istio에서 자동 주입되며, mTLS, 트래픽 라우팅, 관측성을 담당합니다 |
| **Git-sync** | 설정 동기화 | Git 리포지토리에서 최신 설정 파일을 주기적으로 다운로드합니다 |
| **Vault Agent** | 시크릿 주입 | HashiCorp Vault에서 시크릿을 가져와 공유 볼륨에 기록합니다 |

**Fluentd 사이드카 실무 구성 예시**:

실제 운영 환경에서 Fluentd 사이드카를 사용하는 경우, 다음과 같은 구조로 구성합니다:

```yaml
containers:
- name: app
  image: my-app:latest
  volumeMounts:
  - name: app-logs
    mountPath: /var/log/app
- name: fluentd
  image: fluentd:v1.16
  env:
  - name: FLUENT_ELASTICSEARCH_HOST
    value: "elasticsearch.logging.svc"
  volumeMounts:
  - name: app-logs
    mountPath: /var/log/app
    readOnly: true          # 읽기 전용으로 마운트합니다
  - name: fluentd-config
    mountPath: /fluentd/etc
volumes:
- name: app-logs
  emptyDir: {}
- name: fluentd-config
  configMap:
    name: fluentd-conf
```

Fluentd는 `/var/log/app` 디렉토리의 파일을 tail하여 Elasticsearch로 전송합니다. 앱 코드에는 로그 전송 로직이 전혀 포함되지 않으므로, 로그 수집 방식을 변경하더라도 앱을 재배포할 필요가 없습니다.

> **Istio와 Envoy Sidecar**: 서비스 메시 환경에서는 Envoy proxy가 Pod마다 자동 주입(injection)됩니다. `istio-proxy`라는 이름의 sidecar 컨테이너가 추가되어 모든 inbound/outbound 트래픽을 가로챕니다. 이것이 가장 대표적인 sidecar 패턴의 실무 적용 사례입니다.

---

#### 패턴 2 — Ambassador (앰버서더)

메인 컨테이너의 **외부 서비스 접근을 대리(proxy)**하는 컨테이너입니다. 메인 앱은 항상 `localhost`로만 요청하고, Ambassador가 실제 외부 엔드포인트로 라우팅합니다.

```
┌──────────────── Pod ────────────────┐
│  ┌──────┐  localhost  ┌───────────┐ │        ┌──────────────┐
│  │ App  │ ──────────→ │Ambassador │ │ ─────→ │ 외부 서비스   │
│  │      │   :6379     │  (proxy)  │ │        │ (Redis 등)   │
│  └──────┘             └───────────┘ │        └──────────────┘
└─────────────────────────────────────┘
```

**Ambassador 프록시의 장점**:

1. **환경 독립성**: 메인 앱 코드에는 `localhost:6379`만 하드코딩하면 됩니다. 개발/스테이징/프로덕션 환경에서 실제 Redis 엔드포인트가 달라도 Ambassador 설정만 변경하면 됩니다.
2. **연결 관리 위임**: Ambassador가 커넥션 풀링, 재연결, 로드밸런싱을 담당합니다. 메인 앱은 단순한 연결 로직만 구현하면 됩니다.
3. **보안 강화**: TLS 터미네이션을 Ambassador에서 처리하므로, 메인 앱은 평문 통신만 하면 됩니다.
4. **서비스 디스커버리 추상화**: 앱은 항상 `localhost`만 바라보므로, 실제 서비스 위치가 변경되어도 앱을 재배포할 필요가 없습니다.

**실무 사례**: `kubectl proxy`, `cloud-sql-proxy`(GCP Cloud SQL 접근), `redis-proxy`(Redis Cluster 접근), `pgbouncer`(PostgreSQL 커넥션 풀링) 등이 대표적입니다.

> **CKAD 시험 팁**: Ambassador 패턴 문제에서는 "앱이 localhost로 접근하고, 프록시가 외부로 전달한다"는 구조를 파악하는 것이 핵심입니다. 두 컨테이너가 같은 Pod에 있고, 하나가 프록시 역할을 한다면 Ambassador 패턴입니다.

---

#### 패턴 3 — Adapter (어댑터)

메인 컨테이너의 출력 **데이터 형식을 변환**하는 컨테이너입니다. 표준화된 인터페이스를 제공하여 모니터링, 로깅 시스템과의 통합을 용이하게 합니다.

```
┌──────────────── Pod ──────────────────┐
│  ┌──────┐            ┌──────────────┐ │        ┌────────────┐
│  │ App  │ ─(custom)→ │   Adapter    │ │ ─────→ │ Prometheus │
│  │      │   format   │ (변환기)     │ │  std   │ Server     │
│  └──────┘            └──────────────┘ │ format └────────────┘
└───────────────────────────────────────┘
```

**Prometheus Exporter 패턴** (가장 대표적인 Adapter 사례):

많은 레거시 애플리케이션은 자체 형식으로 메트릭을 노출합니다. Prometheus는 특정 형식(`metric_name{label="value"} numeric_value`)을 요구합니다. Adapter 컨테이너가 앱의 자체 메트릭을 읽어 Prometheus 형식으로 변환하여 `/metrics` 엔드포인트로 노출합니다.

**실무 사례**:

| Adapter | 역할 |
|---------|------|
| **redis-exporter** | Redis INFO 명령 결과를 Prometheus 메트릭으로 변환합니다 |
| **nginx-prometheus-exporter** | nginx stub_status를 Prometheus 형식으로 변환합니다 |
| **mysqld-exporter** | MySQL의 SHOW STATUS 결과를 Prometheus 형식으로 변환합니다 |
| **custom log adapter** | 비정형 로그를 JSON 구조화 로그로 변환합니다 |

**Adapter 패턴의 핵심 가치**: 앱 코드를 전혀 수정하지 않고도 외부 모니터링/로깅 시스템과 통합할 수 있습니다. 앱은 자신만의 형식으로 데이터를 출력하면 되고, 변환은 Adapter가 담당합니다.

---

#### 패턴 4 — Init Container (초기화 컨테이너)

메인 컨테이너가 시작되기 **전에** 실행되는 **일회성 컨테이너**입니다. 초기화 작업이 모두 성공해야만 메인 컨테이너가 시작됩니다.

```
시간 흐름 →

┌─────────┐   ┌─────────┐   ┌──────────────────────┐
│ Init #1 │ → │ Init #2 │ → │    Main Container    │
│ (완료)  │   │ (완료)  │   │    (계속 실행)       │
└─────────┘   └─────────┘   └──────────────────────┘
  순차 실행      순차 실행      모든 Init 성공 후 시작
```

**일반 컨테이너와의 차이점**:

| 특성 | Init Container | 일반 Container |
|------|---------------|----------------|
| 실행 시점 | 메인 컨테이너 **이전** | Pod 생성 시 동시 |
| 실행 순서 | **순차 실행** (정의 순서대로) | 동시 시작 |
| 완료 조건 | **모든 Init이 성공(exit 0)해야** 메인 시작 | N/A |
| 실행 횟수 | **1회** (성공하면 종료) | 계속 실행 (restartPolicy에 따라) |
| 실패 시 | Pod 재시작 정책에 따라 **재시도** | restartPolicy에 따름 |
| 프로브 지원 | 지원하지 않음 | liveness, readiness, startup 프로브 지원 |
| 리소스 | 별도 requests/limits 설정 가능 | 별도 설정 |

**실무 활용 사례**:

| 사례 | Init Container 역할 | 설명 |
|------|---------------------|------|
| **DB 마이그레이션** | `flyway` / `liquibase` / `alembic` 실행 | 앱 시작 전에 DB 스키마를 최신 버전으로 마이그레이션합니다 |
| **설정 다운로드** | S3, Git에서 설정 파일 fetch | 앱이 필요로 하는 설정 파일을 원격 저장소에서 공유 볼륨에 다운로드합니다 |
| **의존성 대기** | `nslookup` / `curl` 반복 | DB, 메시지 큐 등 외부 서비스가 준비될 때까지 대기합니다 |
| **권한 설정** | `chmod` / `chown` 실행 | 마운트된 볼륨의 파일 권한을 앱에 맞게 조정합니다 |
| **인증서 생성** | `openssl` 명령 실행 | 자체 서명 인증서를 생성하여 공유 볼륨에 저장합니다 |

**DB 마이그레이션 Init Container 실무 예시**:

```yaml
spec:
  initContainers:
  - name: db-migrate
    image: my-app:latest
    command: ['python', 'manage.py', 'migrate', '--noinput']
    env:
    - name: DATABASE_URL
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: url
    # DB 마이그레이션 전용 리소스를 별도로 설정합니다
    resources:
      requests:
        cpu: "100m"
        memory: "256Mi"
  containers:
  - name: app
    image: my-app:latest
    command: ['gunicorn', 'myapp.wsgi']
```

이 패턴을 사용하면 앱이 항상 최신 DB 스키마 위에서 시작되는 것을 보장할 수 있습니다. 마이그레이션이 실패하면 앱은 아예 시작되지 않으므로, 불일치 상태를 방지할 수 있습니다.

---

### 4. Kubernetes 1.28+ Sidecar Containers (KEP-753)

> **주목할 새 기능**: Kubernetes 1.28부터 **네이티브 Sidecar Container** 기능이 베타로 도입되었습니다.

기존에는 sidecar를 일반 `containers` 목록에 넣었기 때문에, sidecar의 시작/종료 순서를 제어할 수 없었습니다. 예를 들어 Istio의 envoy proxy가 아직 준비되지 않았는데 메인 앱이 먼저 요청을 보내는 문제가 있었습니다.

**새로운 방식**: `initContainers`에 `restartPolicy: Always`를 설정하면, 해당 컨테이너는 **Init 단계에서 시작되지만 종료되지 않고 메인 컨테이너와 함께 계속 실행**됩니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: native-sidecar-example
spec:
  initContainers:
  - name: log-collector          # 네이티브 sidecar
    image: fluentd:latest
    restartPolicy: Always        # 이 설정이 핵심!
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log
  containers:
  - name: app
    image: my-app:latest
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log
  volumes:
  - name: shared-logs
    emptyDir: {}
```

**기존 방식 vs 네이티브 Sidecar 비교**:

| 특성 | 기존 방식 (containers) | 네이티브 Sidecar (initContainers + restartPolicy: Always) |
|------|----------------------|----------------------------------------------------------|
| 시작 순서 | 메인과 동시 시작 | 메인보다 **먼저 시작** |
| 종료 순서 | 메인과 동시 종료 | 메인보다 **나중에 종료** |
| Job 호환성 | sidecar 때문에 Job 완료 안 됨 | 메인 완료 시 sidecar도 정상 종료 |
| 준비 상태 보장 | 보장 안 됨 | sidecar가 준비된 후 메인 시작 |

**장점**:
- Sidecar가 메인 컨테이너보다 **먼저 시작**되고 **나중에 종료**됩니다.
- Job/CronJob에서 메인 컨테이너가 완료되어도 sidecar 때문에 Pod이 종료되지 않는 문제가 해결됩니다.
- `kubectl describe pod`에서 init container로 명확히 구분됩니다.

> **CKAD 시험 팁**: 시험 환경에서 이 기능이 사용 가능할 수 있습니다. `restartPolicy: Always`를 `initContainers`에 설정한다는 키워드를 기억해 두세요. 다만 전통적인 `containers` 섹션에 사이드카를 추가하는 방식이 여전히 주로 출제됩니다.

---

## 🛠 실습

### 사전 준비

```bash
kubectl create ns day6
kubectl config set-context --current --namespace=day6
```

> 이하 실습에서 `k`는 `kubectl`의 alias입니다.

---

### 실습 1 — Sidecar 패턴: 마이크로서비스 로그 중앙 수집

#### 시나리오

여러분은 마이크로서비스 팀의 DevOps 엔지니어입니다. 앱 팀에서 로그를 파일로만 출력하는 레거시 앱을 운영하고 있습니다. 앱 코드를 수정하지 않으면서 로그를 중앙 수집 시스템으로 보내야 합니다. Sidecar 컨테이너가 앱의 로그 파일을 실시간으로 읽어 stdout으로 출력하도록 구성하세요. 실제 운영 환경에서는 이 sidecar가 Fluentd나 Filebeat가 되어 Elasticsearch로 로그를 전송합니다.

#### 구성

`sidecar.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-logger
  labels:
    pattern: sidecar
spec:
  containers:
  - name: app
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      i=0
      while true; do
        echo "$(date '+%Y-%m-%d %H:%M:%S') [INFO] Processing request #$i" >> /var/log/app.log
        i=$((i+1))
        sleep 2
      done
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log
  - name: log-collector
    image: busybox:1.36
    command:
    - sh
    - -c
    - tail -f /var/log/app.log
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log
  volumes:
  - name: shared-logs
    emptyDir: {}
```

#### 실행 및 검증

```bash
# 1. Pod 생성
k apply -f sidecar.yaml

# 2. Pod이 Running인지 확인 (READY 2/2 — 컨테이너 2개 모두 실행 중)
k get pods app-with-logger
# NAME              READY   STATUS    RESTARTS   AGE
# app-with-logger   2/2     Running   0          10s

# 3. app 컨테이너 로그 확인 (직접 stdout 출력이 없으므로 비어 있음)
k logs app-with-logger -c app
# (출력 없음 — 앱은 파일에만 씁니다)

# 4. log-collector(sidecar) 컨테이너 로그 확인 ★
k logs app-with-logger -c log-collector
# 2026-04-13 10:00:00 [INFO] Processing request #0
# 2026-04-13 10:00:02 [INFO] Processing request #1
# ...

# 5. 실시간 로그 스트리밍 (-f 옵션)
k logs app-with-logger -c log-collector -f
# (Ctrl+C로 종료)

# 6. 특정 컨테이너에 exec으로 접속하여 파일 확인
k exec app-with-logger -c app -- cat /var/log/app.log

# 7. 전체 컨테이너 로그를 한번에 보기
k logs app-with-logger --all-containers
```

#### 기대 결과

`log-collector` 컨테이너의 로그에서 다음과 같은 출력을 확인할 수 있습니다:

```
2026-04-13 10:00:00 [INFO] Processing request #0
2026-04-13 10:00:02 [INFO] Processing request #1
2026-04-13 10:00:04 [INFO] Processing request #2
...
```

#### 동작 원리

1. `app` 컨테이너가 `/var/log/app.log` 파일에 2초마다 로그를 기록합니다. stdout이 아닌 파일에 쓰기 때문에, `k logs -c app`으로는 아무것도 보이지 않습니다.
2. `log-collector` 컨테이너가 `tail -f`로 같은 파일을 실시간 모니터링합니다. tail의 출력은 stdout으로 나가므로, `k logs -c log-collector`로 확인할 수 있습니다.
3. 두 컨테이너는 `shared-logs`라는 `emptyDir` 볼륨을 공유하므로, 같은 파일에 접근할 수 있습니다.
4. `emptyDir`는 Pod이 노드에 스케줄링될 때 생성되고, **Pod이 삭제되면 함께 사라집니다**.
5. 실무에서는 `log-collector` 대신 **Fluentd/Fluent Bit** 이미지를 사용하여 Elasticsearch, CloudWatch, Datadog 등으로 로그를 전송합니다.

> **CKAD 시험 팁**: `k logs <pod> -c <container>` 문법을 반드시 외우세요. 멀티 컨테이너 Pod에서 `-c` 플래그 없이 `k logs`를 실행하면 에러가 발생합니다. `--all-containers` 플래그도 알아두면 유용합니다.

---

### 실습 2 — Init Container: 순차 초기화

#### 시나리오

앱 서버가 시작되기 전에 두 단계의 초기화 작업이 필요합니다. 1단계에서 설정 파일을 다운로드하고, 2단계에서 DB 스키마를 확인합니다. 모든 초기화가 완료된 후에만 앱이 시작되도록 구성하세요.

`init.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:
  - name: init-download-config
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      echo ">> Downloading config from remote..."
      sleep 3
      echo "server.port=8080" > /work-dir/app.conf
      echo ">> Config download complete."
    volumeMounts:
    - name: config-vol
      mountPath: /work-dir
  - name: init-check-db
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      echo ">> Checking database readiness..."
      sleep 3
      echo ">> Database is ready."
  containers:
  - name: app
    image: nginx:1.25
    volumeMounts:
    - name: config-vol
      mountPath: /etc/app
  volumes:
  - name: config-vol
    emptyDir: {}
```

#### 실행 및 검증

```bash
# 1. Pod 생성 및 초기화 과정 실시간 관찰
k apply -f init.yaml && k get pods init-demo -w
# NAME        READY   STATUS            RESTARTS   AGE
# init-demo   0/1     Init:0/2          0          1s
# init-demo   0/1     Init:1/2          0          4s
# init-demo   0/1     PodInitializing   0          8s
# init-demo   1/1     Running           0          9s
# (Ctrl+C로 종료)

# 2. 각 init 컨테이너 로그 확인
k logs init-demo -c init-download-config
# >> Downloading config from remote...
# >> Config download complete.

k logs init-demo -c init-check-db
# >> Checking database readiness...
# >> Database is ready.

# 3. init이 다운로드한 설정 파일이 메인 컨테이너에서 보이는지 확인
k exec init-demo -- cat /etc/app/app.conf
# server.port=8080
```

#### 동작 원리

1. `init-download-config`가 먼저 실행되어 설정 파일을 `/work-dir/app.conf`에 저장합니다.
2. 1번이 성공(exit 0)하면 `init-check-db`가 실행됩니다.
3. 2번도 성공하면 메인 `app` 컨테이너(nginx)가 시작됩니다.
4. 메인 컨테이너는 같은 볼륨을 `/etc/app`에 마운트하여 init이 준비한 설정 파일을 사용합니다.

---

### 실습 3 — Init Container: 외부 의존성 대기 (실무 핵심 패턴)

#### 시나리오

앱 서버가 시작되려면 `db-svc`라는 데이터베이스 서비스가 먼저 준비되어야 합니다. Init container가 DNS 조회를 반복하면서 DB 서비스가 등록될 때까지 대기하도록 구성하세요.

`wait-for-service.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wait-app
spec:
  initContainers:
  - name: wait-for-db
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      echo "Waiting for db-svc to be available..."
      until nslookup db-svc.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do
        echo "$(date) - db-svc not found, retrying in 2s..."
        sleep 2
      done
      echo "db-svc is available!"
  containers:
  - name: app
    image: nginx:1.25
```

#### 실행 및 검증

```bash
# 1. Pod 생성 (init 단계에서 대기하게 됩니다)
k apply -f wait-for-service.yaml

# 2. Pod 상태 확인 — Init:0/1에서 멈춰 있음
k get pods wait-app
# NAME       READY   STATUS     RESTARTS   AGE
# wait-app   0/1     Init:0/1   0          10s

# 3. init 컨테이너 로그로 대기 상황 확인
k logs wait-app -c wait-for-db -f
# Waiting for db-svc to be available...
# 2026-04-13 10:05:00 - db-svc not found, retrying in 2s...
# 2026-04-13 10:05:02 - db-svc not found, retrying in 2s...
# (Ctrl+C)

# 4. DB 서비스를 생성하여 init을 통과시킵니다
k create deploy db --image=nginx:1.25
k expose deploy db --port=80 --name=db-svc

# 5. 잠시 후 Pod 상태 다시 확인 — Running으로 전환됨
k get pods wait-app
# NAME       READY   STATUS    RESTARTS   AGE
# wait-app   1/1     Running   0          45s
```

#### 동작 원리

`nslookup db-svc`가 성공할 때까지(즉, Kubernetes DNS에 서비스가 등록될 때까지) init 컨테이너가 루프를 반복합니다. `db-svc` Service가 생성되면 DNS 조회가 성공하고, init이 종료(exit 0)되면서 메인 컨테이너가 시작됩니다.

---

### 실습 4 — Ambassador 패턴: 로컬 프록시

#### 시나리오

앱 컨테이너는 항상 `localhost:80`으로만 요청합니다. Ambassador(여기서는 nginx)가 해당 요청을 받아 실제 외부 서비스로 전달합니다. 앱 코드에서 외부 서비스 주소를 몰라도 되는 구조를 확인하세요.

`ambassador.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ambassador-demo
  labels:
    pattern: ambassador
spec:
  containers:
  - name: app
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      echo "App started. Sending requests to ambassador on localhost..."
      while true; do
        echo "--- $(date) ---"
        wget -qO- http://localhost:80 2>&1 | head -5
        sleep 5
      done
  - name: ambassador
    image: nginx:1.25
```

#### 실행 및 검증

```bash
# 1. Pod 생성
k apply -f ambassador.yaml

# 2. app 컨테이너 로그 확인 — localhost:80으로 요청한 결과가 보입니다
k logs ambassador-demo -c app
# --- 2026-04-13 10:10:00 ---
# <!DOCTYPE html>
# <html>
# <head>
# <title>Welcome to nginx!</title>

# 3. ambassador 컨테이너의 접근 로그 확인
k logs ambassador-demo -c ambassador
```

#### 동작 원리

`app`과 `ambassador`(nginx)는 같은 Pod에 있으므로 network namespace를 공유합니다. `app`이 `localhost:80`으로 요청하면, 같은 네임스페이스 안에서 리스닝 중인 `ambassador`(nginx)가 응답합니다. 별도의 네트워크 설정이나 Service 리소스 없이도 `localhost`로 바로 통신이 가능합니다.

---

### 정리

```bash
k delete ns day6
```

---

## 🔧 트러블슈팅 가이드: Init Container 실패 디버깅

Init container가 실패하면 Pod은 **영원히 `Init:X/Y` 상태에 머물며 메인 컨테이너가 시작되지 않습니다**. 다음 순서로 문제를 진단하세요.

### Step 1 — Pod 상태 확인

```bash
k get pods
# NAME        READY   STATUS       RESTARTS   AGE
# my-app      0/1     Init:0/2     5          3m
#                     ^^^^^^^^     ^
#                     Init 멈춤    재시작 반복 = Init 실패 중
```

상태 코드별 의미:
- `Init:0/2` → 첫 번째 init이 아직 실행 중이거나 실패했습니다.
- `Init:1/2` → 첫 번째는 성공, 두 번째에서 문제가 발생했습니다.
- `Init:Error` → init 컨테이너가 에러로 종료되었습니다.
- `Init:CrashLoopBackOff` → init이 반복적으로 실패하고 있습니다.

### Step 2 — Pod 이벤트 확인 (가장 중요!)

```bash
k describe pod my-app
```

하단의 `Events` 섹션에서 다음을 확인하세요:
- `Back-off restarting failed container` — 컨테이너가 크래시합니다.
- `ImagePullBackOff` — 이미지를 찾을 수 없습니다.
- `FailedScheduling` — 리소스가 부족합니다.

### Step 3 — Init 컨테이너 로그 확인

```bash
# 실패한 init 컨테이너의 로그 확인
k logs my-app -c init-step1

# 이전 실행(재시작 전)의 로그 확인
k logs my-app -c init-step1 --previous
```

### Step 4 — 흔한 실패 원인과 해결책

| 증상 | 원인 | 해결 |
|------|------|------|
| `Init:CrashLoopBackOff` | command 오타, 스크립트 에러 | `k logs -c <init>` 로 에러 메시지 확인 |
| `Init:0/1`에서 무한 대기 | 의존 서비스 미존재 | `nslookup`, `curl` 대상이 실제 존재하는지 확인 |
| `Init:ImagePullBackOff` | 이미지 이름/태그 오류 | `k describe pod`에서 이미지명 확인 |
| Init 성공 후 메인 시작 안 됨 | 메인 컨테이너 자체 문제 | `k logs <pod> -c <main>` 확인 |
| 볼륨 데이터가 없음 | volumeMounts 이름 불일치 | init과 main의 volume name이 동일한지 확인 |
| init 컨테이너 exit code 1 | 스크립트 내 명령어 실패 | `set -e` 사용 여부, 명령어 경로 확인 |

### Step 5 — YAML 검증 팁

```bash
# YAML 문법 오류를 사전에 확인합니다 (dry-run)
k apply -f init.yaml --dry-run=client

# 서버 사이드 검증
k apply -f init.yaml --dry-run=server
```

> **CKAD 시험 팁**: `k describe pod`의 Events 섹션은 가장 강력한 디버깅 도구입니다. Init container 관련 문제가 나오면 반드시 `describe`부터 확인하세요. `--previous` 플래그도 재시작된 컨테이너의 이전 로그를 볼 때 유용합니다.

---

## 📌 CKAD 시험 전략 총정리

> **시험에서 Multi-container / Init container 문제는 거의 매번 출제됩니다. 아래 내용을 반드시 숙지하세요.**

### 빈출 유형

1. **"기존 Pod에 sidecar 컨테이너를 추가하세요"** — Pod YAML을 편집하여 `containers` 목록에 새 컨테이너를 추가합니다.
2. **"Init container를 추가하여 특정 작업을 수행하세요"** — `initContainers` 필드를 추가합니다.
3. **"두 컨테이너가 emptyDir 볼륨을 공유하도록 하세요"** — 양쪽 컨테이너에 동일한 volume name으로 `volumeMounts`를 설정합니다.

### 필수 암기 명령어

```bash
# 특정 컨테이너 로그 보기 (★ 가장 자주 사용)
kubectl logs <pod> -c <container-name>

# 특정 컨테이너에서 명령 실행
kubectl exec <pod> -c <container-name> -- <command>

# 모든 컨테이너 로그 한번에 보기
kubectl logs <pod> --all-containers

# Pod 상태 실시간 모니터링 (init 진행 확인)
kubectl get pods -w

# Pod 이벤트 확인 (디버깅 필수)
kubectl describe pod <pod>
```

### YAML 작성 시 주의사항

```yaml
spec:
  initContainers:          # ← 's' 빼먹지 마세요! initContainer (X) initContainers (O)
  - name: init-task
    image: busybox:1.36    # ← 태그 명시 권장
    command: ['sh', '-c', 'echo hello']  # ← command, 아래처럼도 가능
    # command:
    # - sh
    # - -c
    # - echo hello
    volumeMounts:          # ← volume 공유 시 반드시 양쪽에 설정
    - name: shared
      mountPath: /data
  containers:              # ← 메인 컨테이너
  - name: app
    image: nginx:1.25
    volumeMounts:
    - name: shared         # ← init과 동일한 volume name
      mountPath: /data
  volumes:
  - name: shared
    emptyDir: {}           # ← 시험에서 99% emptyDir 사용
```

### 시간 절약 전략

1. **`kubectl explain`을 활용하세요**:
   ```bash
   kubectl explain pod.spec.initContainers
   kubectl explain pod.spec.containers.volumeMounts
   ```
2. **기존 Pod YAML을 추출하여 편집하세요**:
   ```bash
   kubectl get pod existing-pod -o yaml > pod.yaml
   # 편집 후 기존 Pod 삭제 → 재생성
   kubectl delete pod existing-pod
   kubectl apply -f pod.yaml
   ```
3. **emptyDir는 가장 간단한 공유 볼륨**입니다. 시험에서 99% `emptyDir: {}`를 사용합니다.

> **CKAD 시험 팁**: Pod은 immutable 리소스이므로 컨테이너를 추가하려면 삭제 후 재생성해야 합니다. `kubectl edit pod`으로 수정하면 임시 파일이 저장되는데, 그 파일 경로를 복사하여 `kubectl apply -f /tmp/...`으로 재생성하는 방법도 있습니다.

---

## 🎯 미니 챌린지 (10분 목표)

아래 요구사항을 YAML로 작성하고 배포하세요. 시험처럼 문서 참조 없이 도전해 보세요.

```
1. "challenge6" 네임스페이스를 생성하세요.

2. Pod "data-pipeline"을 다음 스펙으로 생성하세요:
   - Init container "init-data":
     - image: busybox:1.36
     - /data/source.txt에 "raw data from init" 문자열을 기록합니다
     - /data를 emptyDir 볼륨에 마운트합니다
   - Main container "processor":
     - image: busybox:1.36
     - /data/source.txt를 읽어 stdout에 출력한 후 sleep 3600합니다
     - /data를 같은 emptyDir 볼륨에 마운트합니다

3. 검증:
   - kubectl logs data-pipeline -c processor 결과에서 "raw data from init" 문자열이 보여야 합니다
   - kubectl exec data-pipeline -c processor -- cat /data/source.txt 로도 확인 가능합니다

4. 네임스페이스를 삭제하여 정리하세요:
   kubectl delete ns challenge6
```

<details>
<summary><b>풀이 보기 (클릭)</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: data-pipeline
  namespace: challenge6
spec:
  initContainers:
  - name: init-data
    image: busybox:1.36
    command: ['sh', '-c', 'echo "raw data from init" > /data/source.txt']
    volumeMounts:
    - name: shared
      mountPath: /data
  containers:
  - name: processor
    image: busybox:1.36
    command: ['sh', '-c', 'cat /data/source.txt && sleep 3600']
    volumeMounts:
    - name: shared
      mountPath: /data
  volumes:
  - name: shared
    emptyDir: {}
```

```bash
kubectl create ns challenge6
kubectl apply -f data-pipeline.yaml
kubectl logs data-pipeline -n challenge6 -c processor
# raw data from init
kubectl delete ns challenge6
```

</details>

---

## ✅ 자가 점검

### 개념 이해도

- [ ] Sidecar, Ambassador, Adapter 패턴의 차이를 각각 한 문장으로 설명할 수 있습니까?
- [ ] Pod 내 컨테이너들이 network namespace를 공유한다는 것의 의미를 설명할 수 있습니까?
- [ ] pause 컨테이너의 역할과 Network Namespace 소유 원리를 설명할 수 있습니까?
- [ ] Init container가 실패하면 Pod에 어떤 일이 일어나는지 설명할 수 있습니까?
- [ ] emptyDir 볼륨은 언제 생성되고, 언제 삭제됩니까?
- [ ] Kubernetes 1.28+의 네이티브 Sidecar Container 기능(`restartPolicy: Always`)을 설명할 수 있습니까?
- [ ] 같은 Pod의 두 컨테이너가 같은 포트를 사용하면 어떤 일이 발생합니까?
- [ ] Fluentd 사이드카가 로그를 수집하는 동작 원리를 설명할 수 있습니까?
- [ ] Prometheus Exporter가 Adapter 패턴인 이유를 설명할 수 있습니까?

### 명령어 숙달

- [ ] `kubectl logs <pod> -c <container>` — 특정 컨테이너 로그 조회
- [ ] `kubectl logs <pod> --all-containers` — 전체 컨테이너 로그 조회
- [ ] `kubectl logs <pod> -c <container> --previous` — 이전 실행 로그 조회
- [ ] `kubectl exec <pod> -c <container> -- <command>` — 특정 컨테이너에서 명령 실행
- [ ] `kubectl get pods -w` — Pod 상태 변화 실시간 모니터링
- [ ] `kubectl describe pod <pod>` — 이벤트 및 상세 정보 확인
- [ ] `kubectl explain pod.spec.initContainers` — 필드 설명 조회

### YAML 작성

- [ ] `spec.initContainers` 필드를 올바르게 작성할 수 있습니까?
- [ ] `emptyDir` 볼륨과 `volumeMounts`를 양쪽 컨테이너에 설정할 수 있습니까?
- [ ] `command`와 `args`의 차이를 이해하고, 올바르게 사용할 수 있습니까?
- [ ] 네이티브 Sidecar(`initContainers` + `restartPolicy: Always`)를 작성할 수 있습니까?

---

## 📖 참고 문서

- [Multi-container Pods](https://kubernetes.io/docs/concepts/workloads/pods/#how-pods-manage-multiple-containers) — Pod 내 다중 컨테이너 개요
- [Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/) — Init Container 공식 문서
- [Sidecar Containers (1.28+)](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) — 네이티브 Sidecar 기능
- [Shared Process Namespace](https://kubernetes.io/docs/tasks/configure-pod-container/share-process-namespace/) — PID 네임스페이스 공유
- [Pod Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/) — Pod 네트워킹 원리

## 📝 문제 풀이

- [CKAD-exercises: Multi-container Pods](https://github.com/dgkanatsios/CKAD-exercises/blob/main/c.multi_container_pods.md)

---

## 💡 오늘의 핵심 한 줄

> **`-c <container-name>`** — 멀티 컨테이너 Pod에서는 `logs`, `exec` 모두 반드시 컨테이너를 지정하세요. 지정하지 않으면 에러가 발생하거나 의도하지 않은 컨테이너에 접근하게 됩니다.
