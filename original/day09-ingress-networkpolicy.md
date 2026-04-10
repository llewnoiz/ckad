# Day 9 — Ingress + NetworkPolicy

> **날짜**: 2026-04-16 (목)
> **도메인**: Services & Networking (20%)
> **목표**: L7 라우팅 + 트래픽 제어 마스터 (Phase 1 종료)

---

## 📚 개념 정리

### 1. Ingress = L7 라우터

**Service vs Ingress**:

| | Service (L4) | Ingress (L7) |
|---|---|---|
| 동작 계층 | TCP/UDP | HTTP/HTTPS |
| 라우팅 기준 | IP/Port | Host, Path, Header |
| TLS 종료 | ❌ | ✅ |
| 외부 노출 | NodePort/LB | URL 기반 |

### 2. Ingress Controller

**중요**: Ingress 리소스만 만들어선 동작 안 함. **Ingress Controller**가 실제 라우팅 수행.

대표적인 Controller:
- **nginx-ingress** (가장 많이 사용)
- **traefik** (K3d 기본)
- **HAProxy**
- **Istio Gateway**

K3d는 traefik이 기본 설치.

### 3. 라우팅 패턴

**Path-based**:
```
example.com/app1  → Service A
example.com/app2  → Service B
```

**Host-based**:
```
app1.example.com  → Service A
app2.example.com  → Service B
```

**조합**:
```
foo.com/api  → API Service
foo.com/web  → Web Service
bar.com/     → Bar Service
```

### 4. PathType

| 타입 | 의미 |
|------|------|
| `Exact` | 정확히 일치 |
| `Prefix` | 접두사 일치 (가장 많이 사용) |
| `ImplementationSpecific` | 컨트롤러마다 다름 |

### 5. NetworkPolicy

**기본 동작**:
- NetworkPolicy 없음 → 모든 트래픽 허용
- NetworkPolicy 적용 → 명시한 것만 허용 (default deny)

**구조**:
```yaml
spec:
  podSelector: {}        # 정책 적용할 Pod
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

### 6. NetworkPolicy 셀렉터 3가지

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

### 7. Default Deny 패턴 ⭐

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

이후 필요한 트래픽만 별도 NetworkPolicy로 허용.

### 8. Gateway API (v1.34 신규)

Ingress의 차세대 표준. 아직 시험 비중은 작음.
- GatewayClass, Gateway, HTTPRoute, TCPRoute 등
- 더 풍부한 모델, 명확한 역할 분리
- 시험에선 기본 개념만 알면 OK

---

## 🛠 실습

```bash
k create ns day9 && kn day9
```

### 실습 1 — Ingress (imperative)

```bash
# 기반 Service 2개
k create deploy app1 --image=nginx
k expose deploy app1 --port=80
k create deploy app2 --image=httpd
k expose deploy app2 --port=80

# imperative로 Ingress 생성
k create ingress my-ing \
  --rule="example.com/app1*=app1:80" \
  --rule="example.com/app2*=app2:80"

k get ingress
k describe ingress my-ing
```

### 실습 2 — 복잡한 Ingress (yaml)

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

### 실습 3 — NetworkPolicy default deny

```bash
# 테스트용 Pod
k run server --image=nginx --labels=role=server
k expose pod server --port=80

# NetworkPolicy 없을 때 - 접근 가능
k run client1 --image=busybox --rm -it --restart=Never -- wget -qO- --timeout=3 server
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

# 이제 차단됨
k run client2 --image=busybox --rm -it --restart=Never -- wget -qO- --timeout=3 server
# timeout
```

> ⚠️ K3d 기본 CNI(flannel)는 NetworkPolicy 미지원일 수 있음. 동작 안 해도 정상, 시험 환경에선 동작.

### 실습 4 — 특정 라벨만 허용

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

# frontend 라벨 → 성공
k run frontend --image=busybox --labels=role=frontend --rm -it --restart=Never -- wget -qO- --timeout=3 server

# 라벨 없음 → 실패
k run other --image=busybox --rm -it --restart=Never -- wget -qO- --timeout=3 server
```

### 실습 5 — Egress 제어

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

이 정책의 의미: `role=restricted` Pod이 DNS만 + `role=server`의 80 포트만 가능.

### 정리

```bash
k delete ns day9
```

---

## 🎯 미니 챌린지 (15분)

```
1. "challenge9" 네임스페이스 생성
2. 두 개의 Deployment + Service 만들기:
   - "api" (nginx)
   - "web" (httpd)
3. Ingress 만들기:
   - foo.com/api → api Service
   - foo.com/web → web Service
4. NetworkPolicy 만들기:
   - api Pod에 대해 default deny
   - role=client 라벨을 가진 Pod만 api 접근 허용
5. role=client Pod로 접근 → 성공
6. 라벨 없는 Pod로 접근 → 실패
7. 정리
```

---

## ✅ 자가 점검

### 개념
- [ ] Service와 Ingress의 차이는?
- [ ] Ingress 리소스만 만들면 동작하나? (NO, Controller 필요)
- [ ] PathType의 종류와 차이는?
- [ ] NetworkPolicy 미적용 vs 적용 트래픽 차이?
- [ ] Default deny 패턴은 어떻게 만드나?
- [ ] podSelector가 `{}`이면? (모든 Pod 대상)

### 명령어
- [ ] `k create ingress <n> --rule="..."`
- [ ] NetworkPolicy yaml 작성 (default deny)
- [ ] NetworkPolicy yaml 작성 (특정 label 허용)

---

## 📖 참고 문서

- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/) ← 30분 정독 권장

## 📝 문제 풀이

- [CKAD-exercises: Services](https://github.com/dgkanatsios/CKAD-exercises/blob/main/e.services.md) — NetworkPolicy 부분

---

## 💡 오늘의 핵심 한 줄

> **`podSelector: {}`** = 모든 Pod 대상. NetworkPolicy default deny의 핵심 트릭.

---

# 🎉 Phase 1 완료!

Day 1~9까지 끝났다면 CKAD 토픽의 80%를 다룬 셈입니다. 내일부터 Phase 2 (심화 + 통합)로 넘어갑니다.
