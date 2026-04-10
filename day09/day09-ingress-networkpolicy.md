# Day 9 — Ingress + NetworkPolicy

> **날짜**: 2026-04-16 (목)
> **도메인**: Services & Networking (20%)
> **목표**: L7 라우팅 + 트래픽 제어 마스터 (Phase 1 종료)

---

## 🎯 학습 목표

이 강의를 마치면 다음을 할 수 있습니다:

1. **Ingress 리소스를 선언적/명령적 방식으로 생성**하고, Path-based / Host-based 라우팅을 구성할 수 있습니다.
2. **Ingress Controller의 동작 원리**(nginx 설정 자동 생성 흐름)를 설명하고, TLS termination을 설정할 수 있습니다.
3. **NetworkPolicy의 AND/OR 논리**를 정확히 이해하고, default deny + whitelist 패턴을 작성할 수 있습니다.
4. **Egress 정책**을 작성하여 Pod의 아웃바운드 트래픽을 제어할 수 있습니다.

---

## 📚 개념 정리

### 1. Ingress = L7 라우터

Ingress는 클러스터 외부에서 들어오는 HTTP/HTTPS 트래픽을 클러스터 내부 Service로 라우팅하는 L7 수준의 리소스입니다. Service(L4)와 비교하면 다음과 같습니다.

**Service vs Ingress**:

| | Service (L4) | Ingress (L7) |
|---|---|---|
| 동작 계층 | TCP/UDP | HTTP/HTTPS |
| 라우팅 기준 | IP/Port | Host, Path, Header |
| TLS 종료 | ❌ | ✅ |
| 외부 노출 | NodePort/LB | URL 기반 |

Service의 NodePort나 LoadBalancer 타입은 서비스 하나당 하나의 포트 또는 IP를 소비합니다. 반면 Ingress는 **하나의 진입점**으로 여러 서비스를 URL 규칙에 따라 분배할 수 있어, 리소스 효율과 관리 편의성 모두에서 유리합니다.

왜 이것이 중요한지 구체적으로 생각해 보세요. 마이크로서비스 아키텍처에서 10개의 서비스가 있다고 가정합니다. LoadBalancer 타입 Service를 사용하면 클라우드 Load Balancer 10개가 필요하고, 비용이 10배로 늘어납니다. 반면 Ingress를 사용하면 **Load Balancer 1개**로 URL 규칙만 다르게 설정하여 10개의 서비스를 모두 라우팅할 수 있습니다.

### 2. Ingress Controller 동작 원리 (심화)

**중요**: Ingress 리소스만 만들어서는 동작하지 않습니다. **Ingress Controller**가 클러스터에 설치되어 있어야 실제 라우팅이 수행됩니다.

대표적인 Controller:
- **nginx-ingress** — 가장 널리 사용되며 CKAD 시험 환경에서도 기본 제공됩니다
- **traefik** — K3d/K3s 기본 내장 Controller입니다
- **HAProxy** — 고성능 리버스 프록시 기반입니다
- **Istio Gateway** — 서비스 메시와 통합하여 사용합니다

#### nginx-ingress의 설정 자동 생성 과정 (상세)

nginx Ingress Controller가 어떻게 동작하는지 단계별로 살펴봅니다.

```
[사용자]                    [K8s API Server]              [Ingress Controller Pod]
   |                              |                              |
   |-- kubectl apply Ingress ---->|                              |
   |                              |                              |
   |                              |<--- Watch (List & Watch) ----|
   |                              |                              |
   |                              |---- Ingress 이벤트 전달 ---->|
   |                              |                              |
   |                              |     1. Ingress 스펙을 파싱합니다
   |                              |     2. rules[]를 순회하며
   |                              |        nginx server{} 블록을 생성합니다
   |                              |     3. backend Service의 Endpoints를
   |                              |        조회하여 upstream을 구성합니다
   |                              |     4. nginx.conf 파일을 렌더링합니다
   |                              |     5. nginx -s reload를 실행합니다
   |                              |                              |
[외부 클라이언트] ----HTTP 요청----> [nginx가 Host/Path 매칭] ---> [Backend Service]
```

핵심 포인트를 정리합니다:

- Ingress Controller는 **Kubernetes API를 Watch**하여 Ingress 리소스 변경을 실시간으로 감지합니다.
- 변경이 감지되면 **내부 템플릿 엔진**을 사용하여 nginx.conf를 재생성합니다.
- 이 과정에서 backend Service의 **Endpoints**(실제 Pod IP 목록)도 함께 조회합니다.
- 설정 파일이 생성되면 **nginx reload** 명령으로 무중단 적용합니다.

구체적으로, 아래와 같은 Ingress 리소스를 생성하면:

```yaml
spec:
  rules:
  - host: foo.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-svc
            port:
              number: 80
```

Controller가 내부적으로 다음과 유사한 nginx 설정 블록을 생성합니다:

```nginx
# nginx-ingress가 자동 생성하는 설정 (실제로는 더 복잡합니다)
upstream api-svc-80 {
    server 10.244.1.5:8080;   # api-svc의 Endpoint Pod IP들
    server 10.244.2.3:8080;
}

server {
    server_name foo.example.com;

    location /api {
        proxy_pass http://api-svc-80;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

이 과정이 **완전 자동**으로 이루어지기 때문에, 사용자는 Ingress YAML만 작성하면 됩니다. nginx 설정 파일을 직접 수정할 필요가 없습니다.

> **CKAD 시험 팁**: Ingress Controller의 동작 원리를 이해하면 트러블슈팅이 쉬워집니다. Ingress가 동작하지 않을 때 "Controller가 API를 Watch하고 있는지", "Endpoints가 존재하는지"를 확인하는 것이 핵심입니다.

### 3. 라우팅 패턴

**Path-based** — 같은 도메인의 경로로 분기합니다:
```
example.com/app1  → Service A
example.com/app2  → Service B
```

**Host-based** — 서브도메인으로 분기합니다:
```
app1.example.com  → Service A
app2.example.com  → Service B
```

**조합** — 두 방식을 함께 사용할 수 있습니다:
```
foo.com/api  → API Service
foo.com/web  → Web Service
bar.com/     → Bar Service
```

실무에서는 Path-based와 Host-based를 조합하는 경우가 가장 많습니다. 예를 들어, 마이크로서비스별로 도메인을 분리하면서 각 도메인 내에서 API 버전별로 경로를 분기하는 패턴을 자주 사용합니다.

### 4. PathType

| 타입 | 의미 | 예시 |
|------|------|------|
| `Exact` | 정확히 일치해야 합니다 | `/api`만 매칭, `/api/v1`은 불일치 |
| `Prefix` | 접두사 일치 (가장 많이 사용) | `/api`가 `/api`, `/api/v1`, `/api/users` 모두 매칭 |
| `ImplementationSpecific` | 컨트롤러마다 다릅니다 | IngressClass에 따라 동작이 달라집니다 |

`Prefix` 매칭에서 주의할 점이 있습니다. `/api`라는 Prefix는 `/api`, `/api/`, `/api/v1`에 매칭되지만, `/apiserver`에는 매칭되지 **않습니다**. 경로 세그먼트(`/`) 단위로 비교하기 때문입니다. 즉, `/api`는 `/api` 뒤에 `/`가 오거나 문자열이 끝나는 경우에만 매칭됩니다.

> **CKAD 시험 팁**: CKAD에서는 거의 항상 `Prefix`를 사용합니다. `Exact`가 필요한 경우 문제에서 명시적으로 요구합니다.

### 5. TLS Termination (심화)

Ingress는 HTTPS 트래픽의 TLS 종료(termination) 지점 역할을 합니다. **TLS termination**이란 암호화된 HTTPS 연결을 Ingress Controller에서 복호화하여, 내부 클러스터 네트워크에서는 평문(HTTP)으로 통신하는 패턴을 말합니다.

```
                      [TLS Termination 지점]
                              ↓
Client ---[HTTPS/443]---> Ingress Controller ---[HTTP/80]---> Backend Service
         암호화된 트래픽    (인증서로 복호화)      평문 트래픽
```

이 패턴을 사용하는 이유는 다음과 같습니다:
- **인증서 관리 단순화**: 각 Service마다 인증서를 배포할 필요 없이, Ingress Controller 한 곳에서만 관리합니다.
- **성능 최적화**: TLS handshake와 암복호화는 CPU를 많이 사용합니다. 이 부담을 Ingress Controller에 집중시키고, 내부 통신은 빠른 HTTP로 처리합니다.
- **인증서 자동 갱신**: cert-manager 같은 도구와 연동하면 Let's Encrypt 인증서를 자동 발급/갱신할 수 있습니다.

TLS를 설정하려면 먼저 인증서를 Secret으로 저장합니다:

```bash
# TLS Secret 생성
kubectl create secret tls my-tls-secret \
  --cert=tls.crt \
  --key=tls.key
```

그리고 Ingress 리소스에 `tls` 섹션을 추가합니다:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-ingress
spec:
  tls:
  - hosts:
    - foo.example.com
    secretName: my-tls-secret    # 위에서 만든 Secret
  rules:
  - host: foo.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app1
            port:
              number: 80
```

**동작 원리**: Ingress Controller가 `my-tls-secret`에서 인증서와 키를 읽어 nginx의 `ssl_certificate` / `ssl_certificate_key` 설정에 반영합니다. 이후 `foo.example.com`으로 들어오는 HTTPS 요청을 복호화한 뒤 backend로 전달합니다.

내부적으로 nginx에 생성되는 설정은 다음과 같습니다:

```nginx
server {
    listen 443 ssl;
    server_name foo.example.com;

    ssl_certificate     /etc/nginx/ssl/my-tls-secret/tls.crt;
    ssl_certificate_key /etc/nginx/ssl/my-tls-secret/tls.key;

    location / {
        proxy_pass http://app1-upstream;
    }
}

# HTTP → HTTPS 리다이렉트 (대부분의 Controller가 기본 제공)
server {
    listen 80;
    server_name foo.example.com;
    return 301 https://$host$request_uri;
}
```

> **CKAD 시험 팁**: `kubectl create secret tls` 명령어를 반드시 기억하세요. 시험에서 TLS Ingress 문제가 나오면 Secret 생성이 선행 단계입니다. `tls` 섹션의 `hosts`와 `rules`의 `host`가 **반드시 일치**해야 합니다.

### 6. Ingress vs Gateway API 비교 (상세)

Gateway API는 Ingress의 차세대 표준으로, Kubernetes v1.24부터 점진적으로 도입되고 있습니다. Ingress의 한계를 해결하기 위해 설계되었습니다.

**Ingress의 한계**:
- 단일 리소스에 모든 설정이 집중되어 **역할 분리가 불가능**합니다.
- HTTP/HTTPS만 지원하며, gRPC나 TCP/UDP 라우팅은 annotation에 의존합니다.
- 헤더 기반 라우팅, 트래픽 분할 등 고급 기능은 **Controller별 annotation이 달라** 이식성이 떨어집니다.

**Gateway API의 해결 방법**:

| 비교 항목 | Ingress | Gateway API |
|-----------|---------|-------------|
| 리소스 구조 | Ingress 단일 리소스 | GatewayClass → Gateway → HTTPRoute (계층 분리) |
| 역할 분리 | 없음 (하나의 YAML에 모두 기술) | 인프라팀(GatewayClass), 플랫폼팀(Gateway), 개발팀(HTTPRoute) |
| 프로토콜 | HTTP/HTTPS 위주 | HTTP, gRPC, TCP, UDP, TLS 모두 지원 |
| 헤더 기반 라우팅 | 컨트롤러별 annotation 의존 | 표준 스펙에 포함 |
| 트래픽 분할 | 미지원 (annotation 의존) | 표준 스펙에 포함 (weight 기반 canary) |
| 크로스 네임스페이스 | 미지원 | ReferenceGrant로 안전하게 지원 |
| 성숙도 | GA, 안정적 | v1.0 GA (2023~), 빠르게 확산 중 |

Gateway API의 **계층 구조**를 이해하는 것이 핵심입니다:

```
[GatewayClass]     ← 인프라팀이 관리 (어떤 Controller를 사용할지)
       ↓
[Gateway]          ← 플랫폼팀이 관리 (리스너, 포트, TLS 설정)
       ↓
[HTTPRoute]        ← 개발팀이 관리 (라우팅 규칙, 백엔드 매핑)
```

이렇게 분리하면 각 팀이 자신의 책임 범위만 관리할 수 있어, 대규모 조직에서 특히 유리합니다.

```yaml
# Gateway API 예시 (참고용)
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: my-route
spec:
  parentRefs:
  - name: my-gateway
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /api
    backendRefs:
    - name: api-svc
      port: 80
      weight: 90      # 트래픽의 90%
    - name: api-svc-v2
      port: 80
      weight: 10      # 트래픽의 10% (canary)
```

위 예시에서 볼 수 있듯이, Gateway API에서는 **weight 기반 트래픽 분할**이 표준 스펙의 일부입니다. Ingress에서는 이를 위해 Controller별 annotation을 사용해야 했습니다.

> **CKAD 시험 팁**: CKAD에서 Gateway API는 아직 비중이 작습니다. 기본 개념(GatewayClass, Gateway, HTTPRoute의 계층 구조)만 알아두면 충분합니다. Ingress에 집중하세요. 다만, "Ingress와 Gateway API의 차이"를 묻는 이론 문제가 나올 수 있으니 위 비교표의 핵심 포인트는 숙지하세요.

### 7. NetworkPolicy

#### 기본 동작

NetworkPolicy는 Pod 수준의 방화벽입니다:
- NetworkPolicy **없음** → 모든 트래픽이 허용됩니다 (기본값)
- NetworkPolicy **적용** → 명시한 것만 허용됩니다 (whitelist 방식)

이 두 가지 상태의 차이를 정확히 이해하세요. NetworkPolicy가 **하나라도** Pod에 적용되면, 해당 방향(Ingress/Egress)의 트래픽은 기본적으로 **모두 차단**됩니다. 그리고 정책에서 명시적으로 허용한 트래픽만 통과할 수 있습니다.

#### CNI 플러그인 의존성 (심화)

**매우 중요**: NetworkPolicy는 **CNI(Container Network Interface) 플러그인이 지원해야만** 동작합니다. NetworkPolicy는 Kubernetes API에 리소스를 정의하는 것일 뿐이고, 실제 패킷 필터링은 CNI 플러그인이 수행합니다.

| CNI 플러그인 | NetworkPolicy 지원 | 특징 |
|-------------|-------------------|------|
| **Calico** | ✅ 완전 지원 | CKAD 시험 환경에서 주로 사용, iptables/eBPF 기반 |
| **Cilium** | ✅ 완전 지원 | eBPF 기반 고성능, L7 정책도 지원 |
| **Weave Net** | ✅ 지원 | 설치가 간단합니다 |
| **Flannel** | ❌ 미지원 | K3d 기본 CNI, L3 네트워킹만 제공 |

**왜 CNI에 의존하는가?**

Kubernetes 자체는 NetworkPolicy 리소스의 **스펙만 정의**합니다. 실제 네트워크 트래픽을 차단하거나 허용하는 것은 각 노드에서 동작하는 CNI 플러그인의 역할입니다. Calico는 iptables 규칙을 생성하여 트래픽을 필터링하고, Cilium은 eBPF 프로그램을 커널에 로드하여 처리합니다.

따라서 Flannel처럼 NetworkPolicy를 지원하지 않는 CNI를 사용하면, NetworkPolicy 리소스는 **API에 저장되지만 실제로 아무런 효과가 없습니다**. 이것은 심각한 보안 위험이 될 수 있으므로, 운영 환경에서는 반드시 NetworkPolicy를 지원하는 CNI를 사용하세요.

시험 환경에서는 Calico 등 NetworkPolicy를 지원하는 CNI가 설치되어 있으므로 정상 동작합니다. 로컬 K3d/minikube에서 테스트할 때 동작하지 않는다면 CNI 플러그인을 확인하세요.

> **CKAD 시험 팁**: 시험 환경에서는 NetworkPolicy가 정상 동작합니다. 로컬 환경에서 "정책을 적용했는데 트래픽이 여전히 통과한다"면 CNI 문제일 가능성이 높습니다. 시험에서는 이 부분을 걱정할 필요가 없습니다.

#### 리소스 구조

```yaml
spec:
  podSelector: {}        # 정책을 적용할 대상 Pod (비어있으면 모든 Pod)
  policyTypes:           # Ingress / Egress / 둘 다
  - Ingress
  - Egress
  ingress:               # 들어오는 트래픽 규칙
  - from: ...
    ports: ...
  egress:                # 나가는 트래픽 규칙
  - to: ...
    ports: ...
```

### 8. NetworkPolicy 셀렉터 3가지

트래픽의 출발지/목적지를 지정하는 방법은 세 가지입니다:

```yaml
ingress:
- from:
  # 1. Pod 라벨로 선택
  - podSelector:
      matchLabels:
        role: frontend
  
  # 2. Namespace로 선택
  - namespaceSelector:
      matchLabels:
        env: prod
  
  # 3. IP 블록
  - ipBlock:
      cidr: 172.17.0.0/16
      except:
      - 172.17.1.0/24
```

각 셀렉터의 사용 시나리오를 정리합니다:
- **podSelector**: 같은 네임스페이스 내에서 특정 역할의 Pod만 허용할 때 사용합니다.
- **namespaceSelector**: 다른 네임스페이스의 Pod을 허용할 때 사용합니다. 예: monitoring 네임스페이스의 Prometheus가 메트릭을 수집하도록 허용하는 경우.
- **ipBlock**: 클러스터 외부의 특정 IP 대역을 허용/차단할 때 사용합니다. 예: 사내 VPN 대역만 접근 허용.

### 9. NetworkPolicy AND/OR 논리 (핵심!)

이 부분은 시험에서 가장 혼동하기 쉬운 영역입니다. `from` 배열의 **요소 배치**에 따라 AND와 OR이 달라집니다.

#### OR 조건 — 배열 요소가 분리된 경우 (하이픈이 각각 있음)

```yaml
ingress:
- from:
  - podSelector:          # ← 첫 번째 배열 요소 (하이픈 있음)
      matchLabels:
        role: frontend
  - namespaceSelector:    # ← 두 번째 배열 요소 (하이픈 있음)
      matchLabels:
        env: prod
```

의미: `role=frontend`인 Pod **또는(OR)** `env=prod` 네임스페이스의 아무 Pod.
→ 두 조건 중 **하나만 만족**하면 허용됩니다.

JSON으로 변환하면 구조가 더 명확합니다:
```json
"from": [
  { "podSelector": { "matchLabels": { "role": "frontend" } } },
  { "namespaceSelector": { "matchLabels": { "env": "prod" } } }
]
```
→ 배열에 **두 개의 독립적인 객체**가 있습니다. 각 객체가 하나의 조건이고, 배열 요소 간은 OR입니다.

#### AND 조건 — 하나의 배열 요소 안에 함께 있는 경우 (하이픈이 하나)

```yaml
ingress:
- from:
  - podSelector:          # ← 하나의 배열 요소 안에 두 셀렉터
      matchLabels:
        role: frontend
    namespaceSelector:    # ← 같은 요소 (하이픈 없음!)
      matchLabels:
        env: prod
```

의미: `env=prod` 네임스페이스에 있으면서 **동시에(AND)** `role=frontend`인 Pod.
→ 두 조건을 **모두 만족**해야 허용됩니다.

JSON으로 변환하면:
```json
"from": [
  {
    "podSelector": { "matchLabels": { "role": "frontend" } },
    "namespaceSelector": { "matchLabels": { "env": "prod" } }
  }
]
```
→ 배열에 **하나의 객체**가 있고, 그 객체 안에 두 셀렉터가 있습니다. 같은 객체 안의 셀렉터는 AND입니다.

#### 정리: 기억하기 쉬운 규칙

```
from 배열의 각 요소 사이       → OR  (하이픈이 각각 있으면 OR)
from 배열의 한 요소 안의 셀렉터 → AND (하이픈이 하나면 AND)
```

이 규칙은 `from`뿐만 아니라 `to`에도 동일하게 적용됩니다.

> **CKAD 시험 팁**: YAML에서 `-` (하이픈) 하나의 차이로 의미가 완전히 달라집니다. 문제를 풀 때 "OR인가 AND인가"를 반드시 확인하세요. 시험에서 이 부분을 노린 문제가 출제됩니다. 헷갈리면 JSON으로 변환해서 생각하세요.

### 10. Default Deny 패턴

**모든 ingress 차단**:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}      # 빈 selector = 모든 Pod
  policyTypes:
  - Ingress
  # ingress 규칙 없음 = 모두 차단
```

**모든 egress 차단**:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
spec:
  podSelector: {}
  policyTypes:
  - Egress
  # egress 규칙 없음 = 모두 차단
```

**모든 ingress + egress 차단**:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

이후 필요한 트래픽만 별도 NetworkPolicy로 허용하는 것이 **Zero Trust 네트워크** 패턴의 기본입니다.

### 11. 실무 보안 패턴: Zero Trust 네트워크 (심화)

Zero Trust는 "아무것도 신뢰하지 않는다"는 원칙입니다. 전통적인 네트워크 보안은 "내부 네트워크는 신뢰하고, 외부만 방어한다"(Castle-and-Moat 모델)는 가정에 기반했습니다. 하지만 컨테이너 환경에서는 Pod이 동적으로 생성/소멸되므로, 내부 통신도 기본적으로 차단하고 필요한 것만 명시적으로 허용해야 합니다.

**전형적인 Zero Trust 구현 단계**:

```
1단계: 네임스페이스별 default-deny-all 적용
       → "모든 것을 차단한다"가 출발점입니다
2단계: 서비스 간 필요한 통신만 whitelist로 허용
       → 서비스 의존성 맵을 기반으로 정책을 작성합니다
3단계: DNS(UDP 53) egress는 대부분 허용 필요
       → 서비스 디스커버리를 위해 kube-dns 접근이 필수입니다
4단계: 외부 API 호출이 필요한 Pod만 해당 IP/포트 egress 허용
       → 최소 권한 원칙(Principle of Least Privilege)을 적용합니다
```

예시 — 3-tier 아키텍처:
```
[frontend] --허용--> [backend] --허용--> [database]
[frontend] ---차단---> [database]    ← 직접 접근 불가
[backend]  ---차단---> [외부 인터넷]  ← 외부 호출 차단
```

이 패턴을 구현하려면:
- default-deny-all을 네임스페이스에 적용합니다.
- frontend → backend: backend Pod에 `from: frontend` ingress 허용 정책을 추가합니다.
- backend → database: database Pod에 `from: backend` ingress 허용 정책을 추가합니다.
- 각 Pod에 DNS egress를 허용합니다.
- frontend에만 외부 ingress (Ingress Controller로부터의 트래픽)를 허용합니다.

**주의사항**: Zero Trust를 구현할 때 가장 흔한 실수는 **DNS egress를 빠뜨리는 것**입니다. DNS를 허용하지 않으면 Pod이 서비스 이름(`my-svc.default.svc.cluster.local`)을 IP로 변환할 수 없어 모든 서비스 간 통신이 실패합니다.

---

## 🛠 실습

```bash
k create ns day9 && kn day9
```

### 실습 1 — 외부 트래픽을 URL 경로별로 라우팅하기 (imperative)

> **시나리오**: 여러분은 A 회사의 DevOps 엔지니어입니다. 운영팀에서 다음과 같은 요청이 왔습니다. "example.com 도메인으로 들어오는 트래픽을 경로에 따라 다른 서비스로 보내야 합니다. `/app1` 경로는 nginx 기반 서비스로, `/app2` 경로는 httpd 기반 서비스로 라우팅해 주세요."
>
> 현재 상황: 클러스터에 nginx Ingress Controller가 이미 설치되어 있습니다.

```bash
# Step 1: 기반 Service 2개를 생성합니다
k create deploy app1 --image=nginx
k expose deploy app1 --port=80
k create deploy app2 --image=httpd
k expose deploy app2 --port=80

# Step 2: imperative 방식으로 Ingress를 생성합니다
k create ingress my-ing \
  --rule="example.com/app1*=app1:80" \
  --rule="example.com/app2*=app2:80"

# Step 3: 결과를 확인합니다
k get ingress
k describe ingress my-ing
```

**기대 결과**:
- `k get ingress`에서 `my-ing`이 보이고, HOSTS에 `example.com`이 표시됩니다.
- `k describe ingress my-ing`에서 다음 라우팅 규칙을 확인할 수 있습니다:
  - `/app1` → `app1:80`
  - `/app2` → `app2:80`

**동작 원리**: `--rule` 플래그의 형식은 `"host/path=service:port"`입니다. 경로 끝의 `*`는 Prefix 매칭을 의미합니다 (PathType이 Prefix로 설정됩니다). Ingress Controller가 이 규칙을 감지하면 내부 프록시 설정(nginx.conf 등)을 자동으로 업데이트합니다.

실제로 트래픽이 흐르는 경로를 따라가 봅니다:
```
1. 외부 클라이언트가 example.com/app1로 HTTP 요청을 보냅니다
2. DNS가 Ingress Controller의 외부 IP로 해석됩니다
3. Ingress Controller(nginx)가 Host: example.com, Path: /app1을 확인합니다
4. 규칙에 매칭되는 backend인 app1 Service의 Endpoints(Pod IP)로 프록시합니다
5. app1 Pod이 응답을 반환합니다
```

> **CKAD 시험 팁**: `k create ingress --rule` 명령어는 빠르게 Ingress를 만들 수 있는 핵심 명령입니다. 형식을 반드시 외우세요: `--rule="host/path=service:port"`. 경로 끝에 `*`를 붙이면 Prefix, 안 붙이면 Exact가 됩니다.

### 실습 2 — Host + Path 조합 Ingress (YAML)

> **시나리오**: 서비스가 확장되어 두 개의 도메인을 사용하게 되었습니다. `foo.example.com`에서는 경로별 라우팅이 필요하고, `bar.example.com`은 모든 트래픽을 하나의 서비스로 보내야 합니다.

`complex-ing.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: complex-ing
spec:
  rules:
  - host: foo.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: app1
            port:
              number: 80
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: app2
            port:
              number: 80
  - host: bar.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app1
            port:
              number: 80
```

```bash
k apply -f complex-ing.yaml
k describe ingress complex-ing
```

**기대 결과**:
- `describe` 출력에서 세 개의 라우팅 규칙이 보입니다:
  - `foo.example.com/api` → `app1:80`
  - `foo.example.com/web` → `app2:80`
  - `bar.example.com/` → `app1:80`

**동작 원리**: `rules` 배열의 각 요소가 하나의 `host`에 대응합니다. 한 host 안에 여러 `paths`를 정의하면 경로별 분기가 이루어집니다. Ingress Controller는 이를 종합하여 하나의 프록시 설정으로 병합합니다.

### 실습 3 — TLS Ingress 설정

> **시나리오**: 보안팀에서 모든 외부 트래픽을 HTTPS로 전환하라는 요구사항을 전달했습니다. `secure.example.com` 도메인에 TLS를 적용하세요.

```bash
# Step 1: 자체 서명 인증서를 생성합니다 (실습용)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=secure.example.com"

# Step 2: TLS Secret을 생성합니다
k create secret tls secure-tls --cert=tls.crt --key=tls.key
```

`tls-ingress.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-ingress
spec:
  tls:
  - hosts:
    - secure.example.com
    secretName: secure-tls
  rules:
  - host: secure.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app1
            port:
              number: 80
```

```bash
k apply -f tls-ingress.yaml
k describe ingress secure-ingress
```

**기대 결과**:
- `describe` 출력의 TLS 섹션에 `secure.example.com`과 Secret 이름 `secure-tls`가 표시됩니다.
- HTTPS 요청은 Ingress Controller에서 복호화되고, backend인 `app1:80`에는 HTTP로 전달됩니다.

**동작 원리**: Ingress Controller가 `secure-tls` Secret에서 인증서와 키를 읽어 TLS listener를 설정합니다. `tls.hosts`에 명시된 도메인과 일치하는 요청만 해당 인증서로 처리됩니다.

### 실습 4 — NetworkPolicy Default Deny

> **시나리오**: 보안 감사 결과, 네임스페이스 내 모든 Pod 간 통신이 무제한으로 열려 있다는 지적을 받았습니다. 먼저 모든 인바운드 트래픽을 차단하고, 필요한 것만 허용하는 Zero Trust 모델을 적용하세요.

```bash
# 테스트용 서버 Pod을 생성합니다
k run server --image=nginx --labels=role=server
k expose pod server --port=80

# NetworkPolicy 없을 때 — 접근이 가능합니다
k run client1 --image=busybox --rm -it --restart=Never -- wget -qO- --timeout=3 server
# → nginx 기본 페이지가 출력됩니다
```

`deny-all.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

```bash
k apply -f deny-all.yaml

# 이제 차단됩니다
k run client2 --image=busybox --rm -it --restart=Never -- wget -qO- --timeout=3 server
# → timeout 발생 (기대 결과)
```

**기대 결과**:
- `deny-all.yaml` 적용 전: `wget`이 성공하여 nginx HTML 출력
- 적용 후: `wget: download timed out` 메시지 출력

**동작 원리**: `podSelector: {}`는 네임스페이스의 **모든 Pod**를 대상으로 합니다. `policyTypes: [Ingress]`를 선언하면서 `ingress` 규칙을 비워두면, 어떤 인바운드 트래픽도 허용되지 않습니다.

> ⚠️ **참고**: K3d 기본 CNI(flannel)는 NetworkPolicy를 지원하지 않습니다. 로컬에서 동작하지 않아도 정상이며, 시험 환경(Calico 등)에서는 정상 동작합니다.

### 실습 5 — 특정 라벨의 Pod만 허용

> **시나리오**: Default deny를 적용한 뒤, `role=frontend` 라벨을 가진 Pod만 server에 접근할 수 있도록 허용해야 합니다.

`allow-frontend.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
spec:
  podSelector:
    matchLabels:
      role: server
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: frontend
    ports:
    - protocol: TCP
      port: 80
```

```bash
k apply -f allow-frontend.yaml

# frontend 라벨이 있는 Pod → 성공
k run frontend --image=busybox --labels=role=frontend --rm -it --restart=Never -- wget -qO- --timeout=3 server
# → nginx 기본 페이지 출력

# 라벨이 없는 Pod → 실패
k run other --image=busybox --rm -it --restart=Never -- wget -qO- --timeout=3 server
# → timeout
```

**기대 결과**:
- `role=frontend` Pod: nginx HTML 정상 출력
- 라벨 없는 Pod: timeout

**동작 원리**: 이 NetworkPolicy는 `role=server` Pod에 대해서만 적용됩니다(`podSelector`). 해당 Pod으로 들어오는 트래픽 중 출발지가 `role=frontend`이고 목적지 포트가 TCP/80인 경우만 허용합니다. 여기서 `from`과 `ports`는 **AND 관계**입니다 — 둘 다 만족해야 트래픽이 통과합니다.

### 실습 6 — Egress 제어

> **시나리오**: 보안 요구사항에 따라 `role=restricted` Pod은 DNS 조회와 server Pod의 80 포트만 접근할 수 있어야 합니다. 그 외 모든 아웃바운드 통신을 차단하세요.

`egress-policy.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: egress-allow-dns
spec:
  podSelector:
    matchLabels:
      role: restricted
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: UDP
      port: 53
  - to:
    - podSelector:
        matchLabels:
          role: server
    ports:
    - protocol: TCP
      port: 80
```

**동작 원리**: 이 정책은 `role=restricted` Pod에 두 가지 egress 규칙을 적용합니다:
- **첫 번째 규칙**: 모든 네임스페이스(`namespaceSelector: {}`)의 UDP 53 포트(DNS) 허용
- **두 번째 규칙**: `role=server` Pod의 TCP 80 포트 허용

`egress` 배열의 두 요소는 **OR 관계**입니다 — 둘 중 하나만 만족하면 허용됩니다. 각 요소 내부의 `to`와 `ports`는 **AND 관계**입니다.

> **CKAD 시험 팁**: Egress 정책을 만들 때 DNS(UDP 53) 허용을 빠뜨리면 Pod이 서비스 이름으로 통신할 수 없게 됩니다. Egress deny를 적용할 때 DNS 허용을 항상 함께 추가하세요. TCP 53도 함께 허용하면 더 안전합니다 (512바이트 초과 DNS 응답은 TCP를 사용합니다).

### 정리

```bash
k delete ns day9
```

---

## 🔧 트러블슈팅: Ingress 설정했는데 접근이 안 될 때

Ingress를 만들었는데 외부에서 접근이 되지 않는 경우, 다음 체크리스트를 순서대로 확인하세요. 이 순서는 트래픽이 흐르는 경로를 따라가며 확인하는 것입니다.

### 체크리스트

| 순서 | 확인 항목 | 명령어 | 왜 확인하는가 |
|------|----------|--------|--------------|
| 1 | Ingress Controller Pod이 Running인가? | `k get pods -n ingress-nginx` | Controller가 없으면 라우팅 자체가 불가합니다 |
| 2 | Backend Service가 존재하는가? | `k get svc` | Ingress가 참조하는 Service가 있어야 합니다 |
| 3 | Service에 Endpoints가 있는가? | `k get endpoints <svc-name>` | Endpoints가 비어있으면 요청을 전달할 Pod이 없습니다 |
| 4 | Ingress의 backend service 이름/포트가 정확한가? | `k describe ingress <name>` | 오타가 가장 흔한 원인입니다 |
| 5 | IngressClass가 올바른가? | `k get ingressclass` | 멀티 Controller 환경에서 클래스 미지정 시 무시될 수 있습니다 |
| 6 | Host/Path 규칙이 요청과 일치하는가? | `k describe ingress <name>` | Host 헤더나 경로가 정확히 일치해야 합니다 |

### 실전 트러블슈팅 시나리오

**상황**: Ingress를 생성했는데 `curl example.com/app1`로 접근하면 404 Not Found가 반환됩니다.

**진단 과정**:

```bash
# 1. Ingress Controller가 실행 중인지 확인합니다
k get pods -n ingress-nginx
# → Running 상태인지 확인

# 2. Ingress 리소스를 상세 확인합니다
k describe ingress my-ing
# → Events 섹션에 에러가 있는지 확인
# → Backend 열에 <error: endpoints not found>가 있는지 확인

# 3. Backend Service의 Endpoints를 확인합니다
k get endpoints app1
# → ENDPOINTS 열이 비어있으면 Pod에 문제가 있습니다

# 4. Pod이 정상 동작하는지 확인합니다
k get pods -l app=app1
# → Running 상태인지, READY가 맞는지 확인

# 5. Service에서 직접 접근해 봅니다 (Ingress를 우회하여 테스트)
k run test --image=busybox --rm -it --restart=Never -- wget -qO- app1
# → 이것이 성공하면 Ingress 설정 문제, 실패하면 Service/Pod 문제
```

### 흔한 실수 패턴

**1. Service 이름 오타**
```yaml
# 잘못된 예 — Service 이름이 실제와 다릅니다
backend:
  service:
    name: app-svc     # 실제 Service 이름은 app1
    port:
      number: 80
```
→ `k describe ingress`에서 backend에 `<error: endpoints "app-svc" not found>` 표시

**2. Service 포트 불일치**
```yaml
# Service는 8080을 노출하는데 Ingress에서 80을 참조합니다
backend:
  service:
    name: app1
    port:
      number: 80    # Service의 port가 아닌 targetPort를 적으면 안 됩니다
```
→ Service의 `spec.ports[].port` 값을 사용해야 합니다. `targetPort`가 아닙니다.

**3. Ingress Controller가 없는 상태에서 Ingress 생성**
→ 리소스는 만들어지지만 실제 라우팅이 동작하지 않습니다. `k get pods -n ingress-nginx`로 Controller 존재 여부를 확인하세요.

**4. IngressClass 미지정 (멀티 Controller 환경)**
```yaml
metadata:
  annotations:
    kubernetes.io/ingress.class: nginx   # 또는 spec.ingressClassName: nginx
```
→ IngressClass가 여러 개인 경우 명시하지 않으면 Controller가 무시할 수 있습니다.

**5. NetworkPolicy가 Ingress Controller의 트래픽을 차단**
→ default deny를 적용한 네임스페이스에서 Ingress를 사용하려면, Ingress Controller Pod(보통 `ingress-nginx` 네임스페이스)으로부터의 ingress 트래픽을 **명시적으로 허용**해야 합니다.

```yaml
# Ingress Controller로부터의 트래픽을 허용하는 NetworkPolicy
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: ingress-nginx
```

> **CKAD 시험 팁**: 시험에서 Ingress가 동작하지 않으면 가장 먼저 `k describe ingress`를 실행하세요. Events 섹션과 Backend의 Endpoints 상태가 대부분의 원인을 알려줍니다. 다음으로 `k get endpoints <svc>`를 확인하세요. 이 두 명령이면 90%의 문제를 진단할 수 있습니다.

---

## 🎯 미니 챌린지 (15분)

```
1. "challenge9" 네임스페이스를 생성하세요
2. 두 개의 Deployment + Service를 만드세요:
   - "api" (nginx, port 80)
   - "web" (httpd, port 80)
3. Ingress를 만드세요:
   - foo.com/api → api Service
   - foo.com/web → web Service
4. NetworkPolicy를 만드세요:
   - api Pod에 대해 default deny (ingress)
   - role=client 라벨을 가진 Pod만 api의 80 포트 접근 허용
5. role=client 라벨이 있는 Pod로 api에 접근하세요 → 성공해야 합니다
6. 라벨 없는 Pod로 api에 접근하세요 → 실패해야 합니다
7. 정리: 네임스페이스를 삭제하세요
```

---

## ✅ 자가 점검

### 개념
- [ ] Service(L4)와 Ingress(L7)의 핵심 차이를 설명할 수 있습니까?
- [ ] Ingress 리소스만 만들면 동작합니까? (아닙니다, Controller가 필요합니다)
- [ ] Ingress Controller는 어떤 과정으로 nginx.conf를 생성하고 적용합니까?
- [ ] PathType 세 가지(Exact, Prefix, ImplementationSpecific)의 차이는?
- [ ] TLS termination이란 무엇이며, 왜 사용합니까?
- [ ] TLS Ingress를 만들기 위해 필요한 리소스 두 가지는? (Secret + Ingress)
- [ ] Ingress와 Gateway API의 핵심 차이 3가지를 말할 수 있습니까?
- [ ] NetworkPolicy가 없을 때와 있을 때 트래픽 동작의 차이는?
- [ ] Default deny 패턴은 어떻게 만듭니까? (`podSelector: {}` + 빈 ingress 규칙)
- [ ] NetworkPolicy `from` 배열에서 AND와 OR은 어떻게 구분합니까?
- [ ] 어떤 CNI 플러그인이 NetworkPolicy를 지원합니까?
- [ ] Zero Trust 네트워크 패턴의 구현 단계를 설명할 수 있습니까?

### 명령어
- [ ] `k create ingress <name> --rule="host/path=service:port"`
- [ ] `k create secret tls <name> --cert=<file> --key=<file>`
- [ ] NetworkPolicy YAML 작성 — default deny
- [ ] NetworkPolicy YAML 작성 — 특정 label 허용
- [ ] NetworkPolicy YAML 작성 — egress deny + DNS 허용
- [ ] `k describe ingress <name>` — 트러블슈팅 첫 번째 명령

---

## 📖 참고 문서

- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/) — 30분 정독 권장

## 📝 문제 풀이

- [CKAD-exercises: Services](https://github.com/dgkanatsios/CKAD-exercises/blob/main/e.services.md) — NetworkPolicy 부분

---

## 💡 오늘의 핵심 한 줄

> **`podSelector: {}`** = 모든 Pod 대상. NetworkPolicy default deny의 핵심 트릭. 그리고 `from` 배열에서 **하이픈 하나의 차이가 AND와 OR을 가른다**는 것을 절대 잊지 마세요.

---

# 🎉 Phase 1 완료!

Day 1~9까지 끝났다면 CKAD 토픽의 80%를 다룬 것입니다. 여기까지 온 것만으로도 대단합니다. 핵심 개념(Pod, Deployment, Service, ConfigMap, Secret, RBAC, Volume, Job, Ingress, NetworkPolicy)을 모두 다루었습니다. 내일부터 Phase 2 (심화 + 통합)로 넘어갑니다. Phase 2에서는 이 개념들을 조합하여 실전 문제를 풀어봅니다. 수고하셨습니다!
