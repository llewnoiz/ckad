# Day 11 — Helm + CRD + 통합 복습

> **목표**: Helm 기본 개념과 실무 배포 흐름을 이해하고, CRD/Operator 패턴을 파악하며, Day 1~10 전 범위를 종합 실습으로 점검합니다.

---

## 🎯 학습 목표

1. Helm의 필요성을 이해하고, Chart 구조와 템플릿 문법을 설명할 수 있습니다.
2. `helm install`, `helm upgrade`, `helm rollback` 등 주요 명령을 활용하여 애플리케이션을 배포/관리할 수 있습니다.
3. CRD와 Operator 패턴의 관계를 이해하고, `kubectl api-resources`와 `kubectl explain`으로 리소스를 탐색할 수 있습니다.
4. Day 1~10에서 다룬 Pod, Deployment, Service, ConfigMap, Secret, RBAC, Volume, Ingress, NetworkPolicy, Probe 등을 종합적으로 구성할 수 있습니다.

---

## 📚 개념 정리

### 1. Helm — Kubernetes 패키지 매니저

#### 왜 Helm이 필요한가?

실무에서 하나의 애플리케이션을 Kubernetes에 배포하려면 수십 개의 YAML 파일이 필요합니다. 예를 들어, 간단한 웹 애플리케이션이라도 다음과 같은 리소스를 각각 정의해야 합니다.

- Deployment (애플리케이션 Pod 관리)
- Service (내부 네트워크 노출)
- ConfigMap / Secret (설정 및 민감 데이터)
- Ingress (외부 트래픽 라우팅)
- HPA (오토스케일링)
- PVC (영속 스토리지)
- ServiceAccount + Role + RoleBinding (보안)

이 YAML 파일들을 일일이 `kubectl apply`로 적용하면 다음과 같은 문제가 발생합니다.

- **버전 관리 어려움**: 어떤 조합이 언제 배포되었는지 추적이 불가합니다.
- **환경별 차이 관리**: dev / staging / production마다 값만 다른 YAML을 복사해서 관리해야 합니다.
- **롤백 어려움**: 문제 발생 시 이전 상태로 되돌리기가 복잡합니다.

Helm은 이러한 문제를 해결합니다. 여러 YAML을 하나의 **Chart**로 묶고, **values** 파일로 환경별 차이를 관리하며, **Release** 히스토리로 롤백을 지원합니다.

#### 핵심 용어

| 용어 | 의미 |
|------|------|
| **Chart** | Helm 패키지. YAML 템플릿들의 모음으로, 애플리케이션 배포에 필요한 모든 리소스를 포함합니다. |
| **Repository** | Chart 저장소. Bitnami, ArtifactHub 등 공개 저장소가 대표적입니다. |
| **Release** | 클러스터에 배포된 Chart 인스턴스. 같은 Chart를 다른 values로 여러 번 설치하면 각각 별도의 Release가 됩니다. |
| **Values** | Chart에 전달하는 변수. 이미지 태그, 레플리카 수, 서비스 타입 등을 커스터마이징합니다. |

#### Chart 구조 상세

Helm Chart는 다음과 같은 디렉터리 구조를 가집니다.

```
mychart/
├── Chart.yaml          # Chart 메타데이터 (이름, 버전, 설명)
├── values.yaml         # 기본 변수 값 정의
├── templates/          # Kubernetes YAML 템플릿들
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── _helpers.tpl    # 재사용 가능한 템플릿 헬퍼
│   └── NOTES.txt       # 설치 후 출력될 안내 메시지
├── charts/             # 의존 Chart들
└── .helmignore         # 패키징 시 제외할 파일
```

- **Chart.yaml**: Chart의 이름, 버전, appVersion(실제 앱 버전), 의존성 등을 정의합니다.
- **values.yaml**: 템플릿에서 참조할 기본값을 정의합니다. 사용자가 오버라이드하지 않으면 이 값이 적용됩니다.
- **templates/**: Go 템플릿 문법을 사용한 Kubernetes 매니페스트 파일들이 위치합니다.

#### 템플릿 문법 기초

Helm 템플릿은 Go 템플릿 엔진을 사용합니다. 자주 쓰이는 패턴을 살펴보세요.

```yaml
# templates/deployment.yaml 예시
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-app
  labels:
    app: {{ .Values.app.name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Values.app.name }}
  template:
    spec:
      containers:
        - name: {{ .Values.app.name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.service.port }}
```

```yaml
# values.yaml 예시
replicaCount: 3
app:
  name: myapp
image:
  repository: nginx
  tag: "1.25"
service:
  port: 80
  type: ClusterIP
```

- `{{ .Values.xxx }}`: values.yaml에서 정의한 값을 참조합니다.
- `{{ .Release.Name }}`: Release 이름을 참조합니다. 동일 Chart의 다중 배포 시 이름 충돌을 방지합니다.
- `{{ .Chart.Name }}`: Chart.yaml에 정의된 Chart 이름을 참조합니다.

#### Values 오버라이드 방법

values.yaml의 기본값을 배포 시 변경하는 두 가지 방법이 있습니다.

**방법 1: `--set` 플래그 (간단한 값 변경)**
```bash
helm install my-app ./mychart --set replicaCount=5 --set image.tag="2.0"
```

**방법 2: `-f` 플래그 (파일 기반 오버라이드)**
```bash
# production-values.yaml
replicaCount: 10
image:
  tag: "2.0"
service:
  type: LoadBalancer

helm install my-app ./mychart -f production-values.yaml
```

| 비교 항목 | `--set` | `-f` (파일) |
|-----------|---------|-------------|
| 사용 시점 | 값 1~2개 빠르게 변경 | 환경별 설정 관리 |
| 가독성 | 명령어가 길어지면 떨어짐 | YAML 구조로 명확 |
| 버전 관리 | 어려움 | Git으로 관리 가능 |
| 우선순위 | `-f`보다 높음 | `--set`보다 낮음 |

> **CKAD 시험 팁**: 시험에서 Helm 문제가 나오면 `helm install`, `helm upgrade --set`, `helm list`, `helm uninstall` 네 가지를 확실히 숙지하세요. values 오버라이드는 `--set`이 간편합니다.

#### 주요 명령어

```bash
helm repo add <name> <url>        # 레포 추가
helm repo update                  # 레포 업데이트
helm search repo <keyword>        # 차트 검색
helm install <release> <chart>    # 설치
helm upgrade <release> <chart>    # 업그레이드
helm rollback <release> <rev>     # 롤백 (리비전 번호 지정)
helm list                         # 설치된 release 목록
helm uninstall <release>          # 제거
helm show values <chart>          # 기본 values 확인
helm history <release>            # 릴리스 히스토리 (리비전 목록)
helm template <release> <chart>   # 실제 배포 없이 렌더링된 YAML 확인
```

---

### 2. CRD (Custom Resource Definition)와 Operator 패턴

#### CRD란 무엇인가?

CRD는 Kubernetes API를 확장하여 새로운 리소스 타입을 정의하는 방법입니다. 기본 K8s에는 `Deployment`, `Service`, `Pod` 같은 빌트인 리소스만 있지만, CRD를 사용하면 `Database`, `Backup`, `Certificate` 같은 사용자 정의 리소스를 만들 수 있습니다.

#### Operator 패턴 상세

Operator는 CRD + Custom Controller의 조합입니다.

| 구성 요소 | 역할 |
|-----------|------|
| **CRD** | 새로운 리소스 타입을 K8s API에 등록합니다. |
| **Custom Controller** | 해당 리소스를 지속적으로 watch하면서 원하는 상태(desired state)와 현재 상태(actual state)를 일치시킵니다. |
| **Operator** | CRD + Controller의 조합. 도메인 지식이 포함된 자동화 로직을 수행합니다. |

#### 실무에서 자주 만나는 Operator 사례

**Prometheus Operator**
- CRD: `ServiceMonitor`, `PrometheusRule`, `Alertmanager`
- 동작: `ServiceMonitor` 리소스를 생성하면, Operator가 자동으로 Prometheus 설정을 업데이트하여 해당 서비스의 메트릭을 수집합니다.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app-monitor
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
    - port: metrics
      interval: 30s
```

**Cert-Manager**
- CRD: `Certificate`, `ClusterIssuer`, `Issuer`
- 동작: `Certificate` 리소스를 생성하면, Operator가 Let's Encrypt 등 CA에서 자동으로 TLS 인증서를 발급하고 갱신합니다.

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: my-tls-cert
spec:
  secretName: my-tls-secret
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - myapp.example.com
```

> **CKAD 시험 팁**: CRD를 직접 작성하는 문제는 거의 출제되지 않습니다. `kubectl get crd`, `kubectl api-resources`로 조회하는 방법과 CRD/Operator의 관계를 개념적으로 이해하면 충분합니다.

#### `kubectl explain` 활용법 상세

`kubectl explain`은 리소스 필드의 정확한 이름과 타입을 확인할 때 매우 유용합니다. 공식 문서를 브라우저에서 찾는 것보다 빠릅니다.

```bash
# 리소스의 최상위 필드 확인
k explain pod
k explain deployment

# 중첩 필드 탐색 (점으로 구분)
k explain pod.spec
k explain pod.spec.containers
k explain pod.spec.containers.livenessProbe
k explain pod.spec.containers.livenessProbe.httpGet
k explain pod.spec.securityContext

# --recursive 옵션: 모든 하위 필드를 트리 형태로 출력
k explain pod.spec --recursive | head -50

# 특정 API 버전 지정
k explain deployment --api-version=apps/v1
```

**자주 사용하는 explain 조합**:

| 상황 | 명령어 |
|------|--------|
| Probe 필드명 확인 | `k explain pod.spec.containers.livenessProbe` |
| Volume 타입 확인 | `k explain pod.spec.volumes` |
| SecurityContext 필드 | `k explain pod.spec.securityContext` |
| Ingress rule 구조 | `k explain ingress.spec.rules` |
| Container 리소스 설정 | `k explain pod.spec.containers.resources` |

> **CKAD 시험 팁**: 시험 중 YAML 필드명이 기억나지 않을 때 `kubectl explain`을 적극 활용하세요. `--recursive` 옵션으로 전체 구조를 훑어보고, 필요한 필드를 찾으면 해당 경로로 상세 설명을 확인하는 것이 가장 빠른 방법입니다.

```bash
# 모든 리소스 타입 조회
k api-resources                    # 전체 목록
k api-resources --namespaced=true  # Namespace-scoped만
k api-resources --namespaced=false # Cluster-scoped만
k api-resources --api-group=apps   # 특정 API 그룹만

# CRD 목록 조회
k get crd
```

---

## 🛠 실습 1: Helm 기초 명령어

### Helm 설치 및 확인

```bash
brew install helm
helm version
```

### Helm 사용 흐름

```bash
# 1. Bitnami 레포 추가
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# 2. 차트 검색
helm search repo nginx

# 3. 차트의 기본 values 보기
helm show values bitnami/nginx | head -30

# 4. 설치
helm install my-nginx bitnami/nginx

# 5. 확인
helm list
k get deploy,svc,pod | grep my-nginx

# 6. 업그레이드 (values 변경)
helm upgrade my-nginx bitnami/nginx --set service.type=ClusterIP

# 7. 히스토리 확인
helm history my-nginx

# 8. 롤백
helm rollback my-nginx 1

# 9. 제거
helm uninstall my-nginx
```

---

## 🛠 실습 2: 모니터링 도구 Helm 배포 시나리오

### 시나리오

여러분은 개발팀으로부터 "Kubernetes 클러스터의 메트릭을 수집하고 대시보드로 확인할 수 있는 모니터링 시스템을 구축해 달라"는 요청을 받았습니다. Prometheus + Grafana 스택을 Helm으로 배포하세요.

### Step 1: 레포 추가 및 차트 확인

```bash
# Prometheus 커뮤니티 차트 레포 추가
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# 사용 가능한 차트 검색
helm search repo prometheus-community
```

### Step 2: 기본 values 확인

```bash
# kube-prometheus-stack 차트의 기본값 확인
helm show values prometheus-community/kube-prometheus-stack | head -50
```

### Step 3: 커스텀 values로 설치

```bash
# 네임스페이스 생성
k create ns monitoring

# 커스텀 values로 설치
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=7d
```

### Step 4: 배포 결과 확인

```bash
# Release 목록
helm list -n monitoring

# 생성된 리소스 확인
k get all -n monitoring

# CRD 확인 (Prometheus Operator가 CRD를 생성함)
k get crd | grep monitoring
```

### 기대 결과

- `helm list -n monitoring`에 `monitoring` Release가 `deployed` 상태로 표시됩니다.
- `k get pod -n monitoring`에서 Prometheus, Grafana, Alertmanager Pod이 Running 상태입니다.
- `k get crd`에서 `servicemonitors.monitoring.coreos.com`, `prometheusrules.monitoring.coreos.com` 등의 CRD가 확인됩니다.

### 동작 원리

1. `helm install` 실행 시, Chart의 templates/ 디렉터리에 있는 YAML 템플릿들이 values와 결합하여 실제 Kubernetes 매니페스트로 렌더링됩니다.
2. 렌더링된 매니페스트에는 Deployment, Service, ConfigMap뿐 아니라 **CRD 정의**와 **Operator Deployment**도 포함됩니다.
3. Prometheus Operator가 배포되면, `ServiceMonitor` 같은 CR(Custom Resource)을 watch하며 Prometheus 설정을 자동으로 관리합니다.
4. `--set`으로 전달한 `grafana.adminPassword`는 values.yaml의 해당 필드를 오버라이드하여, Grafana 접속 비밀번호가 `admin123`으로 설정됩니다.

### Step 5: 업그레이드 및 롤백 연습

```bash
# 업그레이드: Grafana 서비스를 NodePort로 변경
helm upgrade monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword=admin123 \
  --set grafana.service.type=NodePort

# 히스토리 확인
helm history monitoring -n monitoring

# 문제 발생 가정 → 롤백
helm rollback monitoring 1 -n monitoring

# 정리
helm uninstall monitoring -n monitoring
k delete ns monitoring
```

> **CKAD 시험 팁**: 시험에서 Helm 차트를 직접 만들 일은 없습니다. 주어진 차트를 `helm install`로 설치하고, `--set`으로 값을 변경하며, `helm upgrade`/`helm rollback`으로 관리하는 흐름을 연습하세요.

---

## 🛠 실습 3: CRD 및 API 리소스 탐색

```bash
# 모든 리소스 타입
k api-resources | head -30

# Namespace-scoped만
k api-resources --namespaced=true | head -20

# Cluster-scoped만
k api-resources --namespaced=false | head -20

# 특정 그룹만
k api-resources --api-group=apps
k api-resources --api-group=networking.k8s.io

# CRD 목록 (Operator가 설치되어 있지 않으면 비어있을 수 있습니다)
k get crd

# kubectl explain으로 리소스 필드 탐색
k explain pod
k explain pod.spec
k explain pod.spec.containers
k explain pod.spec.containers.livenessProbe
k explain ingress.spec.rules --recursive
```

---

## 🔁 종합 실습: Day 1~10 전 범위 점검

Day 1~10에서 학습한 모든 토픽을 새 네임스페이스에서 처음부터 작성합니다. **이전에 작성한 YAML 파일을 참고하지 않고**, 공식 문서와 `kubectl explain`만 사용하세요.

```bash
k create ns review11 && kubectl config set-context --current --namespace=review11
```

### 미션 1: Pod + Deployment + Service (Day 1~2) — 목표 5분

- nginx Deployment를 생성하세요 (replicas: 3).
- NodePort Service로 노출하세요.
- 임시 Pod(`busybox`)에서 Service DNS로 접근 테스트하세요.

```bash
# 힌트
k create deploy nginx --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml
k expose deploy nginx --port=80 --type=NodePort
k run test --image=busybox --rm -it --restart=Never -- wget -qO- http://nginx
```

### 미션 2: ConfigMap + Secret (Day 3) — 목표 5분

- ConfigMap을 literal 방식으로 생성하세요 (키 3개: `APP_ENV=production`, `LOG_LEVEL=info`, `MAX_RETRY=3`).
- Secret을 generic으로 생성하세요 (키 1개: `DB_PASS=s3cret`).
- Pod을 만들고 `envFrom`으로 ConfigMap과 Secret을 모두 주입하세요.
- `kubectl exec`로 환경변수가 올바르게 들어갔는지 확인하세요.

### 미션 3: RBAC (Day 4) — 목표 7분

- ServiceAccount `worker`를 생성하세요.
- Role을 만드세요: pods에 대한 `get`, `list`, `watch` 권한.
- RoleBinding으로 ServiceAccount에 Role을 연결하세요.
- `kubectl auth can-i`로 권한을 확인하세요.

```bash
# 힌트
k auth can-i get pods --as=system:serviceaccount:review11:worker
```

### 미션 4: SecurityContext + Resources (Day 4) — 목표 5분

- Pod에 `runAsUser: 1000`, `runAsNonRoot: true`를 적용하세요.
- Container에 `requests`(memory: 64Mi, cpu: 100m)와 `limits`(memory: 128Mi, cpu: 200m)를 설정하세요.

### 미션 5: Multi-container Pod — Sidecar 패턴 (Day 6) — 목표 7분

- 메인 컨테이너가 `/var/log/app.log`에 로그를 기록합니다.
- 사이드카 컨테이너가 해당 로그를 `tail -f`로 출력합니다.
- `emptyDir` 볼륨을 공유하세요.

```bash
# 메인 컨테이너 command 힌트
command: ["/bin/sh", "-c", "while true; do echo $(date) Hello >> /var/log/app.log; sleep 5; done"]
# 사이드카 command 힌트
command: ["/bin/sh", "-c", "tail -f /var/log/app.log"]
```

### 미션 6: PVC + Volume (Day 7) — 목표 5분

- PVC를 생성하세요 (100Mi, accessModes: ReadWriteOnce).
- PVC를 마운트하는 Pod을 만드세요.

### 미션 7: Path-based Ingress (Day 9) — 목표 7분

- 두 개의 Deployment + Service를 만드세요 (app1, app2).
- Ingress를 만들어 `/api` -> app1, `/web` -> app2로 라우팅하세요.

```bash
# 힌트: pathType 지정 필수
k explain ingress.spec.rules.http.paths.pathType
```

### 미션 8: Liveness + Readiness Probe (Day 10) — 목표 5분

- Pod에 `livenessProbe`(httpGet, path: /, port: 80)와 `readinessProbe`(exec, command: cat /tmp/healthy)를 모두 추가하세요.

### 총 목표 시간: 46분

각 미션 완료 후 실제 소요 시간을 기록하세요. 목표 시간을 초과한 미션은 해당 토픽을 다시 복습해야 합니다.

> **CKAD 시험 팁**: 실제 시험은 2시간에 15~20문제입니다. 문제당 평균 6~8분 안에 풀어야 합니다. 위 미션의 목표 시간은 이 속도 기준으로 설정되어 있으므로, 시간 내 완료하는 연습이 중요합니다.

---

## 📝 복습 결과 정리 가이드

종합 실습이 끝나면 다음 항목을 정리하세요.

### 시간 초과한 미션

어떤 미션에서 목표 시간을 초과했는지, 그 원인은 무엇인지 기록합니다.

```
예시)
- 미션 5 (sidecar): 12분 소요 (목표 7분)
  - 원인: command/args 형식 혼동
  - 대응: command는 배열 형식, args는 별도 필드임을 재정리
```

### 자주 헷갈리는 YAML 필드

```
예시)
- volumeMounts vs volumes 위치 (containers 아래 vs spec 아래)
- valueFrom.configMapKeyRef vs envFrom.configMapRef
- livenessProbe.httpGet.path vs livenessProbe.exec.command
```

### 다시 확인할 공식 문서 목록

미션 중 문서를 찾느라 시간이 걸렸던 토픽을 기록하세요.

---

## ✅ Day 11 자가 점검

- [ ] Helm의 Chart, Repository, Release의 차이를 설명할 수 있습니까?
- [ ] Chart 디렉터리 구조에서 values.yaml과 templates/의 역할을 구분할 수 있습니까?
- [ ] `{{ .Values.xxx }}` 템플릿 문법의 동작 방식을 이해합니까?
- [ ] `--set`과 `-f`를 이용한 values 오버라이드의 차이를 알고 있습니까?
- [ ] `helm install`과 `helm upgrade`의 차이를 설명할 수 있습니까?
- [ ] CRD와 Operator의 관계를 설명할 수 있습니까?
- [ ] Prometheus Operator, Cert-Manager 등 실무 Operator 사례를 알고 있습니까?
- [ ] `kubectl explain`으로 리소스 필드를 효율적으로 탐색할 수 있습니까?
- [ ] 종합 실습 8개 미션을 46분 이내에 완료할 수 있습니까?

---

## 📖 참고 문서

- [Helm Documentation](https://helm.sh/docs/)
- [Helm Chart Template Guide](https://helm.sh/docs/chart_template_guide/)
- [Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Operator Pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [kubectl explain](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_explain/)

---

## 💡 오늘의 핵심 한 줄

> **`kubectl explain <resource>.<field>` + `helm show values <chart>`** — YAML 필드가 기억나지 않을 때와 Chart 설정값을 확인할 때, 이 두 명령이 가장 빠른 해결책입니다.
