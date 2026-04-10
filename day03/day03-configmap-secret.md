# Day 3 — ConfigMap + Secret

> **도메인**: Application Environment, Configuration & Security (25%)
> **주제**: 애플리케이션 설정 분리와 민감 정보 관리

---

## 🎯 학습 목표

이 강의를 마치면 다음을 수행할 수 있습니다:

1. **12-Factor App 원칙**에 기반하여 코드와 설정을 분리해야 하는 이유를 설명할 수 있습니다.
2. **ConfigMap과 Secret**을 `--from-literal`, `--from-file`, `--from-env-file` 3가지 방식으로 생성할 수 있습니다.
3. **env, envFrom, volume mount** 3가지 주입 방식의 동작 차이를 이해하고, 상황에 따라 올바른 방식을 선택할 수 있습니다.
4. **Secret의 보안 한계**(base64 != 암호화, etcd 평문 저장)를 인식하고, 실무 보완 방안(Sealed Secrets, External Secrets 등)을 설명할 수 있습니다.

---

## 📚 개념 정리

### 1. 왜 설정을 분리하는가? — 12-Factor App 원칙 심화

[12-Factor App](https://12factor.net/config)은 Heroku 공동 창립자 Adam Wiggins가 제안한 현대 SaaS 애플리케이션 개발 방법론입니다. 총 12가지 원칙 중 **Factor III: Config**는 다음과 같이 말합니다:

> "설정(config)은 코드와 엄격히 분리되어야 하며, 환경(environment)에 저장되어야 합니다."

여기서 말하는 "설정"이란, 배포 환경(deploy)마다 달라질 수 있는 **모든 것**을 의미합니다. 데이터베이스 URL, 외부 서비스 인증 정보, 로그 레벨 등이 해당합니다. 반면 코드 내부의 라우팅 테이블이나 Spring의 Bean 정의처럼 환경과 무관하게 고정되는 것은 "설정"이 아닙니다.

이 원칙이 Kubernetes에서 왜 중요한지 실무 사례로 살펴보겠습니다.

#### 실무 사례: 동일 이미지, 다른 환경

```
┌──────────────────────────────────────────────────────────┐
│              동일한 컨테이너 이미지: myapp:1.2.3           │
├──────────┬──────────────┬──────────────┬─────────────────┤
│          │   dev        │   staging    │   production    │
├──────────┼──────────────┼──────────────┼─────────────────┤
│ DB_HOST  │ localhost    │ db.stg.local │ db.prod.local   │
│ DB_PORT  │ 3306         │ 3306         │ 3306            │
│ LOG_LEVEL│ debug        │ info         │ warn            │
│ API_KEY  │ dev-key-xxx  │ stg-key-xxx  │ prod-key-xxx    │
└──────────┴──────────────┴──────────────┴─────────────────┘
```

하나의 이미지를 빌드한 뒤, 환경별로 ConfigMap과 Secret만 다르게 구성하면 됩니다. 환경마다 이미지를 따로 빌드하는 것은 12-Factor 원칙에 어긋납니다.

**설정을 분리해야 하는 핵심 이유**:

| 이유 | 설명 |
|------|------|
| **이미지 재사용** | 같은 이미지를 dev/staging/prod에서 설정만 바꿔 배포합니다. 환경별 이미지를 따로 빌드하지 않습니다. |
| **보안** | 비밀번호, API 키 등 민감 정보를 코드에 하드코딩하면 Git 이력에 남습니다. 반드시 외부로 분리해야 합니다. |
| **변경 민첩성** | 설정 변경 시 이미지 재빌드/재배포 없이 ConfigMap/Secret만 업데이트하면 됩니다. |
| **관심사 분리** | 개발자는 코드에, 운영팀은 설정에 집중할 수 있습니다. |

Kubernetes는 이 원칙을 **ConfigMap**(비민감 설정)과 **Secret**(민감 정보)이라는 두 가지 리소스로 구현합니다.

> **CKAD 시험 팁**: 시험에서 12-Factor를 직접 묻지는 않지만, ConfigMap/Secret을 빠르게 생성하고 Pod에 주입하는 속도가 합격의 핵심입니다. `kubectl create cm`과 `kubectl create secret generic` 명령어를 반복 연습하세요.

---

### 2. ConfigMap

ConfigMap은 **비민감 설정 데이터**를 key-value 쌍 또는 파일 형태로 저장하는 Kubernetes 리소스입니다.

#### 생성 방식 3가지

```bash
# 방식 1. --from-literal: 직접 key=value 입력
kubectl create configmap db-config \
  --from-literal=DB_HOST=mysql \
  --from-literal=DB_PORT=3306

# 방식 2. --from-file: 파일 내용 전체를 하나의 value로 저장
#   → key = 파일명 (app.properties), value = 파일 내용 전체
kubectl create configmap app-config --from-file=app.properties

# 방식 3. --from-env-file: .env 형식 파일의 각 줄을 개별 key-value로 저장
#   → 파일 안의 KEY=VALUE가 각각 독립적인 키로 분리됩니다
kubectl create configmap env-config --from-env-file=.env
```

> **`--from-file` vs `--from-env-file` 차이를 반드시 구분하세요.**
>
> | 옵션 | 결과 key 개수 | key 이름 | value |
> |------|-------------|---------|-------|
> | `--from-file=app.properties` | 1개 | `app.properties` | 파일 내용 전체 (여러 줄) |
> | `--from-env-file=.env` | 파일 내 줄 수만큼 | 각 줄의 KEY | 각 줄의 VALUE |

> **CKAD 시험 팁**: `--from-literal` 방식이 시험에서 가장 자주 사용됩니다. 여러 키를 한 번에 넣으려면 `--from-literal`을 반복해서 사용하세요. `--dry-run=client -o yaml`과 조합하면 YAML 뼈대를 빠르게 생성할 수 있습니다.

---

### 3. Secret

Secret은 **민감 정보**(비밀번호, API 키, TLS 인증서 등)를 저장하는 리소스입니다.

#### Secret 타입

| 타입 | 용도 | 생성 명령 |
|------|------|----------|
| `Opaque` (generic) | 일반 key-value (비밀번호, API 키 등) | `kubectl create secret generic` |
| `kubernetes.io/dockerconfigjson` | Private registry 인증 정보 | `kubectl create secret docker-registry` |
| `kubernetes.io/tls` | TLS 인증서 + 개인 키 | `kubectl create secret tls` |
| `kubernetes.io/service-account-token` | ServiceAccount 토큰 | 자동 생성 (수동 생성 가능) |

#### ⚠️ Secret의 보안 한계와 실무 대안

Secret에 대해 반드시 알아야 할 사실이 있습니다:

```bash
# Secret은 base64 "인코딩"일 뿐, "암호화"가 아닙니다!
$ echo "s3cret123" | base64
czNjcmV0MTIz

$ echo "czNjcmV0MTIz" | base64 -d
s3cret123    # ← 누구나 디코딩 가능
```

**Kubernetes Secret의 보안 한계**:

| 한계 | 설명 |
|------|------|
| **base64 ≠ 암호화** | etcd에 평문(base64)으로 저장됩니다. etcd 접근 권한이 있으면 모든 Secret을 읽을 수 있습니다. |
| **RBAC 의존** | Secret 접근 제어는 전적으로 RBAC에 의존합니다. RBAC 설정이 느슨하면 보안이 무력화됩니다. |
| **감사 추적 부재** | 기본 설정에서는 누가 어떤 Secret을 읽었는지 추적이 어렵습니다. Audit Policy를 별도로 설정해야 합니다. |
| **네트워크 노출** | API 서버와 kubelet 간 통신이 TLS로 보호되지 않는 환경에서는 Secret이 네트워크 상에서 노출될 수 있습니다. |

**실무에서 사용하는 보안 강화 방안**:

| 방안 | 설명 | 적용 난이도 |
|------|------|------------|
| **EncryptionConfiguration** | etcd에 저장될 때 AES-CBC/AES-GCM 등으로 암호화합니다. Kubernetes 내장 기능이지만 kube-apiserver 설정 변경이 필요합니다. | 중간 |
| **Sealed Secrets** (Bitnami) | 클러스터 공개키로 Secret을 암호화하여 Git에 안전하게 커밋할 수 있습니다. GitOps 워크플로우에 특히 적합합니다. | 낮음 |
| **External Secrets Operator** | AWS Secrets Manager, HashiCorp Vault, Azure Key Vault 등 외부 시스템에서 Secret을 동기화합니다. 실제 비밀은 클러스터 밖에 저장됩니다. | 중간 |
| **CSI Secret Store Driver** | Secret Store CSI Driver로 Vault/Azure KeyVault 등의 값을 Volume으로 직접 마운트합니다. Secret 오브젝트 자체를 생성하지 않을 수도 있습니다. | 높음 |
| **HashiCorp Vault** | 전용 비밀 관리 서비스로, 동적 Secret 생성, 자동 만료, 감사 로깅 등 가장 강력한 기능을 제공합니다. | 높음 |

> **CKAD 시험 팁**: 시험에서는 기본 Secret(Opaque) 생성과 주입만 출제됩니다. 하지만 "Secret은 base64 인코딩일 뿐 암호화가 아니다"라는 사실은 반드시 기억하세요. 면접에서도 자주 묻는 질문입니다.

---

### 4. Pod에 주입하는 3가지 방법 ⭐⭐⭐

이 부분은 CKAD 시험의 핵심 영역입니다. 세 가지 방식의 동작 차이를 정확히 이해해야 합니다.

#### env / envFrom / volume mount 동작 차이 다이어그램

```
┌─────────────────────────────────────────────────────────────────┐
│                    ConfigMap / Secret                            │
│                   ┌──────────────────┐                          │
│                   │ DB_HOST = mysql   │                          │
│                   │ DB_PORT = 3306    │                          │
│                   │ password = s3cret │                          │
│                   └──────┬───────────┘                          │
│            ┌─────────────┼──────────────┐                       │
│            ▼             ▼              ▼                        │
│    ┌──── (A) env ───┐ ┌─(B) envFrom─┐ ┌──(C) volume mount──┐   │
│    │                │ │              │ │                     │   │
│    │ 개별 키 선택    │ │ 전체 키 주입  │ │ 파일로 마운트       │   │
│    │                │ │              │ │                     │   │
│    │ env:           │ │ envFrom:     │ │ volumeMounts:       │   │
│    │ - name: DB_HOST│ │ - configMap  │ │ - mountPath:        │   │
│    │   valueFrom:   │ │     Ref:     │ │   /etc/config       │   │
│    │     configMap  │ │     name: cm │ │                     │   │
│    │       KeyRef:  │ │              │ │ volumes:            │   │
│    │       name: cm │ │              │ │ - configMap:        │   │
│    │       key: ... │ │              │ │     name: cm        │   │
│    └────────────────┘ └──────────────┘ └─────────────────────┘   │
│                                                                  │
│    컨테이너 내부에서의 모습:                                        │
│    (A) $DB_HOST       (B) $DB_HOST    (C) /etc/config/DB_HOST    │
│         = "mysql"          $DB_PORT        내용: mysql             │
│                            $password       /etc/config/DB_PORT    │
│                            모두 환경변수     내용: 3306              │
│                                            /etc/config/password   │
│                                            내용: s3cret            │
│                                                                  │
│    동적 업데이트:                                                   │
│    (A) ❌ 불가          (B) ❌ 불가     (C) ✅ 자동 (~60초 지연)    │
│    Pod 재시작 필요      Pod 재시작 필요   kubelet이 주기적 동기화     │
└──────────────────────────────────────────────────────────────────┘
```

#### 3가지 방식 상세 비교

| 비교 항목 | (A) `env` | (B) `envFrom` | (C) `volume mount` |
|-----------|-----------|---------------|-------------------|
| **주입 형태** | 환경변수 (개별 선택) | 환경변수 (전체) | 파일 시스템 |
| **키 선택** | 필요한 키만 골라서 | 모든 키 자동 | 모든 키 자동 (items로 선택 가능) |
| **키 이름 변경** | `name:` 필드로 변경 가능 | 불가 (원본 키 그대로, prefix만 가능) | `items[].path`로 변경 가능 |
| **동적 업데이트** | ❌ Pod 재시작 필요 | ❌ Pod 재시작 필요 | ✅ 자동 (kubelet sync 주기, ~60초) |
| **YAML 길이** | 키마다 5~6줄 | 2~3줄 | 6~10줄 |
| **주요 사용처** | DB 연결 정보 등 소수의 값 | 환경 전체 설정 일괄 주입 | nginx.conf 등 설정 파일, 동적 반영 필요 시 |

---

#### 방법 A — `env` (개별 값 주입)

```yaml
spec:
  containers:
  - name: app
    image: nginx
    env:
    - name: DATABASE_HOST          # 컨테이너 안에서 사용할 환경변수 이름
      valueFrom:
        configMapKeyRef:
          name: db-config          # ConfigMap 이름
          key: DB_HOST             # ConfigMap 안의 키
    - name: DATABASE_PASSWORD      # 환경변수 이름을 원하는 대로 지정 가능
      valueFrom:
        secretKeyRef:
          name: db-secret          # Secret 이름
          key: password            # Secret 안의 키
```

**핵심 포인트**:
- `name:` 필드로 환경변수 이름을 원본 키와 다르게 지정할 수 있습니다. (위 예시: `DB_HOST` → `DATABASE_HOST`)
- 필요한 키만 선택적으로 주입합니다.
- YAML이 길어지지만, 어떤 값이 주입되는지 명시적으로 확인할 수 있습니다.

---

#### 방법 B — `envFrom` (전체 주입)

```yaml
spec:
  containers:
  - name: app
    image: nginx
    envFrom:
    - configMapRef:
        name: db-config            # db-config의 모든 키가 환경변수로 주입
    - secretRef:
        name: db-secret            # db-secret의 모든 키가 환경변수로 주입
      prefix: SECRET_              # 선택사항: 접두사 추가 → SECRET_password
```

**핵심 포인트**:
- ConfigMap/Secret의 모든 키가 한꺼번에 환경변수로 주입됩니다.
- `prefix` 필드를 사용하면 충돌을 방지할 수 있습니다. (예: `password` → `SECRET_password`)
- 불필요한 키도 함께 주입되므로 주의가 필요합니다.

---

#### 방법 C — `volume mount` (파일로 마운트)

```yaml
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: config-vol
      mountPath: /etc/config       # 이 디렉토리 아래에 파일로 마운트
      readOnly: true
  volumes:
  - name: config-vol
    configMap:
      name: db-config
```

마운트 결과:
```
/etc/config/
├── DB_HOST        ← 파일 (내용: mysql)
├── DB_PORT        ← 파일 (내용: 3306)
├── ..data/        ← 심볼릭 링크 (동적 업데이트의 핵심)
└── ..2026_04_10/  ← 실제 데이터 디렉토리 (타임스탬프)
```

**핵심 포인트**:
- 각 key가 **파일명**이 되고, value가 **파일 내용**이 됩니다.
- `mountPath`에 기존 디렉토리를 지정하면 해당 디렉토리의 기존 내용이 가려집니다(masked).
- `subPath`를 사용하면 특정 파일만 마운트할 수 있지만, 동적 업데이트가 비활성화됩니다.
- Secret을 volume으로 마운트할 때는 반드시 `readOnly: true`를 설정하는 것이 보안 모범 사례입니다.

> **CKAD 시험 팁**: volume mount 시 ConfigMap과 Secret의 YAML 차이에 주의하세요. ConfigMap은 `configMap.name`을 사용하고, Secret은 `secret.secretName`을 사용합니다. `name`과 `secretName`을 혼동하면 에러가 발생합니다.

---

### 5. Volume Mount의 동적 업데이트 원리 ⭐

Volume mount 방식의 가장 큰 장점은 **ConfigMap/Secret 변경 시 Pod를 재시작하지 않아도 자동으로 반영된다**는 것입니다.

#### 동작 원리

```
[ConfigMap 업데이트]
        │
        ▼
   kubelet이 주기적으로 감지 (sync period, 기본 ~60초)
        │
        ▼
   새 데이터로 새 디렉토리 생성: ..2026_04_10_new/
        │
        ▼
   ..data 심볼릭 링크를 원자적(atomic)으로 교체
   (..data → ..2026_04_10_new/)
        │
        ▼
   기존 디렉토리 삭제: ..2026_04_10_old/
        │
        ▼
   애플리케이션이 파일을 다시 읽으면 새 값 확인 가능
```

이 원자적 심볼릭 링크 교체 방식 덕분에, 파일이 중간 상태(half-written)로 읽히는 것을 방지할 수 있습니다.

**주의사항**:
- 업데이트 반영까지 최대 **kubelet sync period + watch cache 전파 지연** 시간이 소요됩니다 (기본값 기준 수십 초 ~ 수 분).
- `subPath`로 마운트한 경우에는 **동적 업데이트가 되지 않습니다**. `subPath`는 개별 파일을 직접 바인드하기 때문에 심볼릭 링크 교체 메커니즘이 작동하지 않습니다.
- 애플리케이션이 파일을 주기적으로 다시 읽어야 변경이 반영됩니다 (예: nginx는 `reload` 명령 필요).
- **환경변수 방식(env, envFrom)은 동적 업데이트가 불가능**합니다. 반드시 Pod를 재시작해야 합니다.

> **CKAD 시험 팁**: "ConfigMap 변경 후 Pod에 반영하려면?"이라는 문제가 출제될 수 있습니다. volume mount는 자동 반영(지연 있음)되지만, env/envFrom은 Pod를 재시작해야 합니다. `subPath` 마운트도 자동 반영이 되지 않는다는 점을 기억하세요.

---

## 🛠 실습 — 시나리오: DB 연결 정보를 안전하게 관리

### 시나리오 배경

여러분은 `myapp`이라는 웹 애플리케이션을 운영하고 있습니다. 이 앱은 MySQL 데이터베이스에 연결해야 하며, 다음 정보가 필요합니다:

- **비민감 정보** (ConfigMap으로 관리): DB 호스트, 포트, 애플리케이션 설정
- **민감 정보** (Secret으로 관리): DB 비밀번호

이 정보를 ConfigMap과 Secret으로 분리한 뒤, 3가지 주입 방식(env, envFrom, volume mount)으로 Pod에 전달하는 과정을 실습합니다.

### 사전 준비

```bash
# 실습 전용 네임스페이스 생성 및 전환
kubectl create ns day3
kubectl config set-context --current --namespace=day3
```

---

### 실습 1 — ConfigMap 3가지 생성 방식

#### 시나리오
MySQL 데이터베이스에 연결하는 애플리케이션을 배포하려 합니다. DB 연결 정보, 애플리케이션 설정 파일, 환경 변수 파일 세 가지 형태의 설정을 ConfigMap으로 생성합니다.

#### 실습 명령

```bash
# 방식 1. --from-literal: 개별 key-value 직접 지정
kubectl create configmap db-config \
  --from-literal=DB_HOST=mysql \
  --from-literal=DB_PORT=3306

# 방식 2. --from-file: 파일 내용을 통째로 하나의 value로 저장
cat > /tmp/app.properties <<EOF
app.name=MyApp
app.version=1.0
server.port=8080
EOF
kubectl create configmap app-config --from-file=/tmp/app.properties

# 방식 3. --from-env-file: 파일의 각 줄을 개별 key-value로 저장
cat > /tmp/.env <<EOF
LOG_LEVEL=info
TIMEOUT=30
EOF
kubectl create configmap env-config --from-env-file=/tmp/.env
```

#### 기대 결과 확인

```bash
# ConfigMap 목록 확인
kubectl get cm
# 출력: db-config, app-config, env-config 3개가 보입니다

# 각 ConfigMap의 데이터 구조를 비교합니다
kubectl describe cm db-config
# → Data에 DB_HOST, DB_PORT 각각 별도 키로 저장됨

kubectl get cm app-config -o yaml
# → Data에 "app.properties" 라는 단일 키, value는 파일 내용 전체

kubectl get cm env-config -o yaml
# → Data에 LOG_LEVEL, TIMEOUT 각각 별도 키로 저장됨
```

#### 동작 원리 설명
- `--from-literal`: 명령줄에서 직접 key=value를 입력합니다. 소수의 설정값에 적합합니다.
- `--from-file`: 파일명이 key가 되고, 파일 전체 내용이 value가 됩니다. nginx.conf, application.yml 같은 설정 파일을 통째로 저장할 때 사용합니다.
- `--from-env-file`: 파일 내의 `KEY=VALUE` 각 줄이 독립된 key-value로 분리됩니다. `.env` 파일 형태의 설정에 적합합니다.

---

### 실습 2 — Secret 생성 및 디코딩

#### 시나리오
애플리케이션이 사용할 데이터베이스 비밀번호를 Secret으로 관리합니다. Secret이 base64 인코딩일 뿐이라는 사실을 직접 확인합니다.

#### 실습 명령

```bash
# Generic Secret 생성
kubectl create secret generic db-secret \
  --from-literal=password=s3cret123

# Secret 확인 — 기본 출력에서는 값이 숨겨져 있습니다
kubectl get secret db-secret -o yaml
# → data.password: czNjcmV0MTIz  (base64 인코딩된 값)

# base64 디코딩으로 원본 값 확인
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d
# 기대 출력: s3cret123

# Docker Registry Secret 생성 (Private Registry 인증용)
kubectl create secret docker-registry regcred \
  --docker-server=myregistry.com \
  --docker-username=user \
  --docker-password=pass

# TLS Secret 생성 (인증서가 있는 경우)
# kubectl create secret tls my-tls --cert=cert.pem --key=key.pem
```

#### 동작 원리 설명
- `kubectl create secret generic` 명령은 입력값을 자동으로 base64 인코딩합니다.
- YAML로 Secret을 직접 작성할 때는 `data:` 필드에 base64 인코딩된 값을, 또는 `stringData:` 필드에 평문을 넣을 수 있습니다.
- `stringData`는 적용 시 자동으로 base64로 변환되어 `data`에 저장됩니다.

```yaml
# YAML로 Secret 생성 시 두 가지 방법
apiVersion: v1
kind: Secret
metadata:
  name: db-secret-yaml
type: Opaque
data:
  password: czNjcmV0MTIz          # base64 인코딩된 값
stringData:
  api-key: my-plain-text-key       # 평문 (자동 인코딩됨)
```

> **CKAD 시험 팁**: Secret 디코딩 명령을 반드시 암기하세요: `kubectl get secret <name> -o jsonpath='{.data.<key>}' | base64 -d`. 시험에서 Secret 값을 확인하라는 문제가 자주 출제됩니다.

---

### 실습 3 — 방법 A: env로 개별 주입

#### 시나리오
Pod에 DB_HOST(ConfigMap)와 DB_PASSWORD(Secret)를 환경변수로 주입합니다. 환경변수 이름을 원본 키와 다르게 지정하여, 키 이름 변경 기능을 확인합니다.

#### 실습 명령

```bash
# Pod YAML 생성
kubectl run app-env --image=nginx --dry-run=client -o yaml > /tmp/app-env.yaml
```

`/tmp/app-env.yaml`을 아래와 같이 수정합니다:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-env
  namespace: day3
spec:
  containers:
  - name: nginx
    image: nginx
    env:
    - name: DATABASE_HOST            # 원본 키(DB_HOST)와 다른 이름 사용 가능
      valueFrom:
        configMapKeyRef:
          name: db-config
          key: DB_HOST
    - name: DATABASE_PORT
      valueFrom:
        configMapKeyRef:
          name: db-config
          key: DB_PORT
    - name: DATABASE_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

```bash
kubectl apply -f /tmp/app-env.yaml

# 환경변수 확인
kubectl exec app-env -- env | grep DATABASE
```

#### 기대 결과

```
DATABASE_HOST=mysql
DATABASE_PORT=3306
DATABASE_PASSWORD=s3cret123
```

#### 동작 원리 설명
- `configMapKeyRef` / `secretKeyRef`를 통해 특정 키만 선택적으로 주입합니다.
- `name:` 필드의 값이 컨테이너 내 환경변수 이름이 됩니다. 원본 ConfigMap의 키 이름과 무관하게 자유롭게 지정할 수 있습니다.
- Secret에서 주입된 값은 컨테이너 내부에서 평문으로 보입니다 (base64 디코딩은 kubelet이 자동 처리).

---

### 실습 4 — 방법 B: envFrom으로 전체 주입

#### 시나리오
하나의 Pod에 ConfigMap 전체와 Secret 전체를 한꺼번에 환경변수로 주입합니다. 모든 키가 자동으로 들어오는 것을 확인합니다.

#### 실습 명령

```bash
kubectl run app-envfrom --image=nginx --dry-run=client -o yaml > /tmp/app-envfrom.yaml
```

`/tmp/app-envfrom.yaml`을 아래와 같이 수정합니다:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-envfrom
  namespace: day3
spec:
  containers:
  - name: nginx
    image: nginx
    envFrom:
    - configMapRef:
        name: db-config
    - secretRef:
        name: db-secret
```

```bash
kubectl apply -f /tmp/app-envfrom.yaml

# 주입된 환경변수 확인
kubectl exec app-envfrom -- env | grep -E "DB_|password"
```

#### 기대 결과

```
DB_HOST=mysql
DB_PORT=3306
password=s3cret123
```

#### 동작 원리 설명
- `envFrom`은 지정된 ConfigMap/Secret의 **모든 key-value 쌍**을 한꺼번에 환경변수로 주입합니다.
- 키 이름을 변경할 수 없습니다. 원본 키 이름이 그대로 환경변수 이름이 됩니다.
- 여러 ConfigMap/Secret에서 같은 키 이름이 있으면 나중에 선언된 것이 우선합니다.
- `prefix` 필드를 활용하면 키 이름 충돌을 예방할 수 있습니다.

> **CKAD 시험 팁**: env와 envFrom의 YAML 패턴을 반드시 암기하세요. `env` → `valueFrom` → `configMapKeyRef`/`secretKeyRef` 구조와, `envFrom` → `configMapRef`/`secretRef` 구조는 시험에서 매우 자주 출제됩니다. 외우지 않으면 시간 낭비가 큽니다.

---

### 실습 5 — 방법 C: volume mount (파일로 마운트)

#### 시나리오
ConfigMap과 Secret을 각각 파일 시스템의 디렉토리에 마운트합니다. 각 키가 파일명이 되고, 값이 파일 내용이 되는 것을 확인합니다.

#### 실습 명령

```bash
kubectl run app-vol --image=nginx --dry-run=client -o yaml > /tmp/app-vol.yaml
```

`/tmp/app-vol.yaml`을 아래와 같이 수정합니다:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-vol
  namespace: day3
spec:
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
    - name: config
      mountPath: /etc/config
      readOnly: true
    - name: secret
      mountPath: /etc/secret
      readOnly: true
  volumes:
  - name: config
    configMap:
      name: db-config
  - name: secret
    secret:
      secretName: db-secret
```

```bash
kubectl apply -f /tmp/app-vol.yaml

# 마운트된 디렉토리 구조 확인
kubectl exec app-vol -- ls -la /etc/config
kubectl exec app-vol -- cat /etc/config/DB_HOST
# 기대 출력: mysql

kubectl exec app-vol -- cat /etc/config/DB_PORT
# 기대 출력: 3306

kubectl exec app-vol -- ls -la /etc/secret
kubectl exec app-vol -- cat /etc/secret/password
# 기대 출력: s3cret123
```

#### 기대 결과

```
# ls -la /etc/config 출력 (심볼릭 링크 구조)
lrwxrwxrwx  ... DB_HOST -> ..data/DB_HOST
lrwxrwxrwx  ... DB_PORT -> ..data/DB_PORT
lrwxrwxrwx  ... ..data  -> ..2026_04_10_xxxxx
```

#### 동작 원리 설명
- 각 key는 **파일명**이 되고, 각 value는 **파일 내용**이 됩니다.
- `..data`라는 심볼릭 링크가 실제 데이터 디렉토리를 가리킵니다. 업데이트 시 이 링크만 원자적으로 교체됩니다.
- **주의**: `mountPath`에 기존 디렉토리를 지정하면, 해당 디렉토리의 기존 내용이 가려집니다(masked). `subPath`를 사용하면 특정 파일만 마운트할 수 있지만, 동적 업데이트가 비활성화됩니다.

---

### 실습 정리

```bash
kubectl delete ns day3
```

---

## 🔧 트러블슈팅 시나리오

### 시나리오: ConfigMap/Secret 이름 오타로 인한 Pod 실패

실무와 시험에서 자주 발생하는 문제입니다. ConfigMap이나 Secret의 이름을 잘못 참조하면 Pod가 어떻게 되는지 확인합니다.

#### 재현 단계

```bash
kubectl create ns trouble
kubectl config set-context --current --namespace=trouble

# ConfigMap은 "db-config"로 생성
kubectl create configmap db-config --from-literal=DB_HOST=mysql

# Pod에서 오타로 "db-confg" (i 누락)를 참조
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: broken-pod
spec:
  containers:
  - name: app
    image: nginx
    env:
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: db-confg          # ← 오타! 존재하지 않는 ConfigMap
          key: DB_HOST
EOF
```

#### 증상 확인

```bash
kubectl get pod broken-pod
# STATUS: CreateContainerConfigError

kubectl describe pod broken-pod
# Events에서 다음 메시지 확인:
# Warning  Failed  ...  Error: configmap "db-confg" not found
```

#### 주입 방식별 실패 동작 차이

| 주입 방식 | ConfigMap/Secret 없을 때 동작 |
|-----------|------------------------------|
| `env` + `configMapKeyRef` | `CreateContainerConfigError` — Pod가 시작되지 않습니다 |
| `env` + `optional: true` | Pod가 정상 시작되지만 해당 환경변수가 설정되지 않습니다 |
| `envFrom` + `configMapRef` | Pod가 시작되지만 Warning 이벤트가 기록됩니다 |
| `volume mount` | Pod가 `ContainerCreating` 상태에서 멈춥니다 |

#### optional 필드를 활용한 방어적 설정

```yaml
env:
- name: DB_HOST
  valueFrom:
    configMapKeyRef:
      name: db-config
      key: DB_HOST
      optional: true              # ConfigMap이 없어도 Pod 시작 가능
```

#### 진단 순서

1. `kubectl describe pod <name>` — Events 섹션에서 에러 메시지를 확인하세요.
2. `kubectl get cm` / `kubectl get secret` — 리소스 존재 여부를 확인하세요.
3. 이름 대소문자, 오타, 네임스페이스 일치 여부를 점검하세요.
4. ConfigMap/Secret의 key 이름도 정확한지 확인하세요 (`kubectl describe cm <name>`).

```bash
# 정리
kubectl delete ns trouble
```

> **CKAD 시험 팁**: Pod가 `CreateContainerConfigError` 또는 `ContainerCreating` 상태에서 멈추면, 가장 먼저 `kubectl describe pod`로 Events를 확인하세요. ConfigMap/Secret 이름 오타가 원인인 경우가 대부분입니다. 리소스 이름은 복사-붙여넣기하는 습관을 들이면 실수를 줄일 수 있습니다.

---

## 🎯 미니 챌린지 (10분)

아래 과제를 시간 내에 완료하세요. 답을 보지 않고 직접 YAML을 작성하는 것이 중요합니다.

```
1. "challenge3" 네임스페이스를 생성하세요.
2. ConfigMap "app-cm"을 생성하세요: APP_ENV=prod, APP_VERSION=2.0
3. Secret "app-sec"를 생성하세요: api_key=xyz123
4. Pod "myapp" (nginx 이미지)을 생성하되:
   - APP_ENV는 env(개별 주입)로 주입하세요.
   - app-sec은 envFrom(전체 주입)으로 주입하세요.
5. 컨테이너 안에서 env 명령으로 APP_ENV와 api_key 값을 모두 확인하세요.
6. 네임스페이스를 삭제하여 정리하세요.
```

> **힌트**: `env`와 `envFrom`을 하나의 Pod spec에서 동시에 사용할 수 있습니다. 두 필드는 서로 독립적으로 동작합니다.

> **CKAD 시험 팁**: `--dry-run=client -o yaml`을 적극 활용하세요. `kubectl create cm my-cm --from-literal=key=val --dry-run=client -o yaml > cm.yaml` 명령으로 YAML 뼈대를 빠르게 생성한 뒤 편집하면 시간을 절약할 수 있습니다. 시험 중 접속 가능한 공식 문서에서 "Configure a Pod to Use a ConfigMap" 페이지를 빠르게 찾을 수 있도록 미리 익혀 두세요.

---

## ✅ 자가 점검

### 개념 이해도 확인

- [ ] 12-Factor App에서 설정 분리를 강조하는 이유를 설명할 수 있습니까?
- [ ] ConfigMap과 Secret의 차이점은 무엇입니까?
- [ ] Secret은 정말 안전합니까? base64 인코딩과 암호화의 차이를 설명할 수 있습니까?
- [ ] etcd에 Secret이 어떻게 저장되며, 이를 보완하는 방법(Sealed Secrets, External Secrets 등)을 설명할 수 있습니까?
- [ ] `--from-file`과 `--from-env-file`의 결과 차이를 설명할 수 있습니까?
- [ ] env, envFrom, volume mount의 장단점과 동적 업데이트 여부를 설명할 수 있습니까?
- [ ] ConfigMap을 volume으로 마운트하면 디렉토리 구조가 어떻게 됩니까?
- [ ] subPath로 마운트하면 동적 업데이트가 왜 되지 않습니까?
- [ ] ConfigMap/Secret 이름 오타 시 Pod 상태는 어떻게 됩니까?

### 명령어 숙련도 확인

- [ ] `kubectl create cm <name> --from-literal=KEY=VAL` — 손으로 입력할 수 있습니까?
- [ ] `kubectl create secret generic <name> --from-literal=password=xxx` — 오타 없이 작성 가능합니까?
- [ ] `kubectl get secret <name> -o jsonpath='{.data.key}' | base64 -d` — 디코딩 명령을 암기했습니까?
- [ ] env / envFrom / volume mount YAML 패턴을 공식 문서 없이 작성할 수 있습니까?
- [ ] ConfigMap volume과 Secret volume의 YAML 차이(`name` vs `secretName`)를 구분할 수 있습니까?

---

## 📖 참고 문서

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Configure a Pod to Use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)
- [Distribute Credentials Securely Using Secrets](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/)
- [Encrypting Secret Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
- [12-Factor App: Config](https://12factor.net/config)
- [External Secrets Operator](https://external-secrets.io/)

## 📝 문제 풀이

- [CKAD-exercises: Configuration](https://github.com/dgkanatsios/CKAD-exercises/blob/main/b.configuration.md) — 전반부

---

## 💡 오늘의 핵심 한 줄

> **ConfigMap은 설정, Secret은 민감 정보. env는 개별, envFrom은 전체, volume mount는 파일 + 동적 업데이트. 이 세 가지 주입 방식을 손에 익힐 때까지 반복하세요.**
