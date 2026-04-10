# Day 8 — Service & Networking 심화

> **날짜**: 2026-04-15 (수)
> **도메인**: Services & Networking (20%)
> **목표**: Service 내부 동작 원리 + 디버깅 마스터

---

## 🎯 학습 목표

1. **kube-proxy의 3가지 모드**(iptables, IPVS, userspace)를 비교하고, ClusterIP의 가상 IP + DNAT 원리를 설명할 수 있습니다.
2. **CoreDNS의 DNS 해석 과정**(Pod → /etc/resolv.conf → CoreDNS → SVC record)을 이해하고, Service 이름으로 통신하는 원리를 설명할 수 있습니다.
3. **Endpoints / EndpointSlice**와 Pod readiness의 연동 관계를 파악하고, Headless Service + StatefulSet 조합의 실무 사례를 적용할 수 있습니다.
4. **Service 디버깅 패턴**(port 불일치, namespace 간 통신, targetPort 오류 등)을 마스터하여 마이크로서비스 간 통신 장애를 빠르게 해결할 수 있습니다.

---

## 📚 개념 정리

### 1. Service의 내부 동작

```
[Client Pod]
     │
     │ "web-svc"로 요청
     ▼
[CoreDNS] → web-svc.day8.svc.cluster.local 해석
     │
     │ ClusterIP 반환
     ▼
[kube-proxy의 iptables/IPVS 규칙]
     │
     │ DNAT: ClusterIP:port → 특정 Pod IP:targetPort
     ▼
[Backend Pod]
```

**핵심**: Service IP는 가상 IP(Virtual IP)입니다. 어떤 네트워크 인터페이스에도 바인딩되어 있지 않습니다. kube-proxy가 노드의 iptables 또는 IPVS에 규칙을 추가하여, 해당 가상 IP로 들어오는 트래픽을 실제 Pod IP로 DNAT(Destination NAT) 처리합니다.

#### ClusterIP 가상 IP + DNAT 원리

ClusterIP가 할당되면 다음과 같은 과정이 일어납니다:

1. API Server가 Service 객체를 생성하고 ClusterIP를 할당합니다.
2. kube-proxy가 해당 Service의 변경을 watch하고 있다가, 노드의 네트워크 규칙을 업데이트합니다.
3. Client Pod이 ClusterIP로 패킷을 보내면, 커널의 netfilter(iptables) 또는 IPVS가 **DNAT**을 수행합니다.
4. 패킷의 목적지 IP가 ClusterIP에서 Backend Pod IP로 변경되어 전달됩니다.
5. 응답 패킷은 conntrack 테이블을 통해 원래 경로로 역변환(reverse NAT)됩니다.

```
[Client Pod 10.42.0.10] ---> [ClusterIP 10.96.0.50:80]
                                    │ DNAT by kube-proxy rules
                                    ▼
                              [Pod 10.42.0.5:8080]  (targetPort)
```

#### kube-proxy 3가지 모드 비교

| 항목 | **userspace** (레거시) | **iptables** (기본값) | **IPVS** (고성능) |
|------|----------------------|---------------------|-------------------|
| 동작 방식 | kube-proxy 프로세스가 직접 트래픽 프록시 | 커널 iptables 규칙으로 DNAT | 커널 IPVS 모듈로 L4 로드밸런싱 |
| 성능 | 느림 (userspace ↔ kernelspace 전환) | 보통 (규칙 수에 비례하여 느려짐) | 빠름 (해시 테이블 기반, O(1) 조회) |
| 로드밸런싱 | Round-Robin | 랜덤 (iptables probability) | RR, LC, WRR, SH 등 다양한 알고리즘 |
| Service 수 증가 시 | 성능 급격히 저하 | 규칙 수 증가로 지연 발생 (수천 개 이상) | 안정적인 성능 유지 |
| 사용 시점 | 거의 사용하지 않습니다 | 대부분의 클러스터 기본값입니다 | 대규모 클러스터(Service 1000+ 개)에서 권장합니다 |

> **CKAD 시험 팁**: 시험에서 kube-proxy 모드를 직접 변경하는 문제는 나오지 않지만, "Service가 어떻게 동작하는가?"라는 개념 문제가 출제됩니다. "kube-proxy가 iptables 규칙을 통해 DNAT 한다"를 반드시 기억하세요.

### 2. CoreDNS 역할과 DNS 해석 과정

Kubernetes 클러스터 내에서 Service 이름으로 통신할 수 있는 이유는 CoreDNS 덕분입니다. Pod이 Service 이름을 요청하면 다음 과정을 거칩니다:

```
[Pod] → /etc/resolv.conf 확인
         nameserver 10.96.0.10  (CoreDNS ClusterIP)
         search day8.svc.cluster.local svc.cluster.local cluster.local
              │
              ▼
[CoreDNS Pod] → Kubernetes API를 통해 Service/Endpoints 조회
              │
              ▼
         A 레코드 반환: web-svc.day8.svc.cluster.local → 10.96.0.50 (ClusterIP)
```

**DNS 레코드 형식**:
- **ClusterIP Service**: `<svc>.<ns>.svc.cluster.local` → ClusterIP (A 레코드)
- **Headless Service**: `<svc>.<ns>.svc.cluster.local` → 각 Pod IP들 (A 레코드 여러 개)
- **StatefulSet + Headless**: `<pod-name>.<svc>.<ns>.svc.cluster.local` → 개별 Pod IP

**search 도메인 동작 원리**:
Pod 내에서 `web-svc`만 호출하면, `/etc/resolv.conf`의 search 항목에 따라 자동으로 다음 순서로 해석을 시도합니다:
1. `web-svc.day8.svc.cluster.local` (같은 namespace)
2. `web-svc.svc.cluster.local`
3. `web-svc.cluster.local`

> **CKAD 시험 팁**: 다른 namespace의 Service에 접근할 때는 반드시 `<svc>.<namespace>` 형식을 사용하세요. 예: `web-svc.production`. 같은 namespace라면 `web-svc`만으로 충분합니다.

### 3. Endpoints vs EndpointSlice

#### Endpoints 객체

Service와 별도로 존재하며, "이 Service가 어떤 Pod IP들과 연결되어 있는지"를 저장합니다.

```bash
k get endpoints web-svc -o yaml
```

```yaml
apiVersion: v1
kind: Endpoints
metadata:
  name: web-svc
subsets:
- addresses:
  - ip: 10.42.0.5
  - ip: 10.42.0.6
  - ip: 10.42.0.7
  ports:
  - port: 80
    protocol: TCP
```

#### EndpointSlice (Kubernetes 1.21+ 기본)

Endpoints의 확장판입니다. 대규모 클러스터에서 Endpoints 객체가 너무 커지는 문제를 해결합니다.

```bash
k get endpointslices -l kubernetes.io/service-name=web-svc
```

| 항목 | Endpoints | EndpointSlice |
|------|-----------|---------------|
| 크기 제한 | 하나의 객체에 모든 endpoint 포함 | 기본 100개씩 분할 |
| 성능 | Service에 Pod 수백 개일 때 업데이트 비용 큼 | 변경된 슬라이스만 업데이트하여 효율적 |
| 토폴로지 | 지원하지 않습니다 | Zone 기반 토폴로지 힌트 지원 |
| 사용 시점 | 레거시 호환, 소규모 클러스터 | Kubernetes 1.21+ 기본값 |

**Endpoints가 비어있다면**:
- selector와 일치하는 Pod이 없거나
- Pod이 NotReady 상태이거나
- Pod의 readinessProbe가 실패 중

### 4. Pod readiness와 Endpoints 연동

이 부분은 매우 중요합니다. Pod의 readiness 상태가 Endpoints에 직접 영향을 미칩니다.

```
Pod 생성 → 컨테이너 시작 → readinessProbe 성공 → Ready=True
                                                      │
                                                      ▼
                                            Endpoints에 Pod IP 추가
                                                      │
                                            kube-proxy 규칙 업데이트
                                                      │
                                            트래픽 수신 시작
```

```
readinessProbe 실패 → Ready=False → Endpoints에서 Pod IP 제거
                                          │
                                    kube-proxy 규칙 업데이트
                                          │
                                    트래픽 수신 중단 (Pod는 삭제되지 않음)
```

**핵심 포인트**: readinessProbe가 실패하면 Pod은 **Running** 상태를 유지하지만, **Ready=0/1**이 되어 Endpoints에서 제거됩니다. 이는 livenessProbe와 다릅니다. livenessProbe 실패 시에는 Pod이 재시작됩니다.

> **CKAD 시험 팁**: "Service에 연결된 Pod이 트래픽을 못 받고 있다"는 문제가 나오면, 가장 먼저 `k get endpoints <svc>`를 확인하세요. Endpoints가 비어있으면 label 미스매치 또는 readinessProbe 실패입니다.

### 5. Headless Service

`clusterIP: None`인 Service입니다.

**특징**:
- ClusterIP가 할당되지 않습니다
- DNS 조회 시 ClusterIP가 아닌 **Pod IP들이 직접 반환**됩니다
- 로드밸런싱은 클라이언트가 직접 처리합니다
- StatefulSet의 stable network identity를 제공합니다

```bash
# Headless Service에 nslookup
nslookup web-headless
# Address: 10.42.0.5  ← Pod IP 직접
# Address: 10.42.0.6
# Address: 10.42.0.7
```

#### Headless + StatefulSet 실무 사례: DB 클러스터

실무에서 Headless Service가 가장 많이 쓰이는 대표적인 사례는 데이터베이스 클러스터입니다.

**예: MySQL Primary-Replica 클러스터**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
  - port: 3306
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql    # Headless Service 이름과 매칭
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        ports:
        - containerPort: 3306
```

이렇게 구성하면 각 Pod에 **고정된 DNS 이름**이 부여됩니다:
- `mysql-0.mysql.default.svc.cluster.local` → Primary
- `mysql-1.mysql.default.svc.cluster.local` → Replica 1
- `mysql-2.mysql.default.svc.cluster.local` → Replica 2

**왜 Headless가 필요한가요?**
- 일반 Service는 랜덤하게 Pod을 선택하므로, "Primary에만 쓰기"가 불가능합니다.
- Headless + StatefulSet 조합이면 각 Pod을 개별적으로 접근할 수 있습니다.
- Pod이 재시작되어도 같은 DNS 이름을 유지합니다 (mysql-0은 항상 mysql-0).

### 6. ExternalName Service

외부 DNS 이름의 alias 역할을 합니다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.example.com
```

이제 Pod에서 `external-db`로 접근하면 `db.example.com`으로 CNAME redirect됩니다. 외부 서비스의 주소가 변경되어도 Service YAML만 수정하면 모든 Pod에 반영됩니다.

### 7. Service 디버깅 순서 ⭐

```
1. k get svc                          → Service 존재하나요?
2. k get endpoints <svc>              → Endpoint가 잡혀있나요?
3. 비어있다면:
   k describe svc <svc>               → selector 확인
   k get pods --show-labels           → Pod의 실제 label 확인
4. label 일치 여부 비교
5. Pod이 Ready 상태인가요?             → readinessProbe 확인
6. port/targetPort 맞나요?            → describe svc에서 확인
7. namespace 올바른가요?               → FQDN으로 접근 시도
```

---

## 🛠 실습

```bash
k create ns day8 && kn day8
```

### 실습 1 — Endpoints 관찰

```bash
# Deployment + Service 생성
k create deploy web --image=nginx --replicas=3
k expose deploy web --port=80 --name=web-svc

# Endpoints 확인
k get endpoints web-svc
k describe endpoints web-svc

# Pod IP들과 비교
k get pods -o wide
```

**기대 결과**: endpoints에 표시된 IP 목록이 `k get pods -o wide`의 IP 컬럼과 정확히 일치합니다.

**동작 원리**: Endpoint Controller가 Service의 selector(`app=web`)와 일치하는 Ready 상태의 Pod IP를 자동으로 수집하여 Endpoints 객체에 기록합니다.

### 실습 2 — Endpoints가 비어있는 상황 1: selector 망가뜨리기

```bash
# 잘못된 라벨
k label deploy web app=broken --overwrite
k rollout restart deploy web

k get endpoints web-svc
# ENDPOINTS: <none>

# 디버깅
k describe svc web-svc | grep Selector
# Selector: app=web

k get pods --show-labels
# 라벨: app=broken (안 맞음)

# 복구
k label deploy web app=web --overwrite
k rollout restart deploy web
k get endpoints web-svc
```

**기대 결과**: 라벨을 `broken`으로 변경하면 endpoints가 `<none>`이 되고, `web`으로 복구하면 다시 Pod IP들이 채워집니다.

### 실습 3 — Endpoints가 비어있는 상황 2: readinessProbe 실패

`bad-readiness.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: bad-pod
  labels:
    app: bad
spec:
  containers:
  - name: nginx
    image: nginx
    readinessProbe:
      httpGet:
        path: /not-exist
        port: 80
      initialDelaySeconds: 2
```

```bash
k apply -f bad-readiness.yaml
k expose pod bad-pod --port=80 --name=bad-svc

# Pod은 Running이지만 Ready=0/1
k get pods bad-pod
# NAME      READY   STATUS    RESTARTS   AGE
# bad-pod   0/1     Running   0          30s

# Endpoints 비어있음
k get endpoints bad-svc
# NAME      ENDPOINTS   AGE
# bad-svc   <none>      10s
```

**기대 결과**: Pod의 STATUS는 Running이지만 READY 컬럼이 0/1입니다. Endpoints는 비어있습니다.

**동작 원리**: nginx는 `/not-exist` 경로에 404를 반환합니다. readinessProbe는 2xx~3xx를 성공으로 간주하므로, 404는 실패 처리됩니다. Ready=False가 되어 Endpoints에서 제외됩니다.

### 실습 4 — Headless Service

```bash
k create svc clusterip web-headless --tcp=80:80 $do > headless.yaml
```

`headless.yaml`에서 `clusterIP: None` 추가:
```yaml
spec:
  clusterIP: None
  selector:
    app: web
  ports:
  - port: 80
```

```bash
k apply -f headless.yaml

k run debug --image=busybox --rm -it --restart=Never -- sh
# 안에서:
nslookup web-headless
# Pod IP들이 직접 반환

nslookup web-svc
# Service의 ClusterIP 반환

exit
```

**기대 결과**:
- `web-headless` → 3개의 Pod IP가 직접 반환됩니다 (10.42.0.5, 10.42.0.6, 10.42.0.7)
- `web-svc` → 1개의 ClusterIP가 반환됩니다 (10.96.x.x)

### 실습 5 — ExternalName Service

`external.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-google
spec:
  type: ExternalName
  externalName: www.google.com
```

```bash
k apply -f external.yaml

k run debug --image=busybox --rm -it --restart=Never -- sh
nslookup external-google
# CNAME으로 www.google.com 반환
exit
```

### 실습 6 — 마이크로서비스 간 통신 장애 디버깅 시나리오

**시나리오**: frontend Pod이 backend Service에 연결할 수 없다는 보고가 들어왔습니다. 원인을 찾아 해결하세요.

**환경 구성**:
```bash
# Backend 서비스 생성
k create deploy backend --image=nginx --replicas=2
k expose deploy backend --port=8080 --target-port=80 --name=backend-svc

# Frontend Pod 생성
k run frontend --image=busybox --restart=Never --command -- sleep 3600
```

**장애 재현 및 디버깅**:
```bash
# 1단계: frontend에서 backend 접근 시도
k exec frontend -- wget -qO- --timeout=3 backend-svc:8080
# 성공! 이제 장애를 만들어보겠습니다.

# 2단계: backend의 라벨을 변경하여 장애 발생
k label deploy backend app=wrong --overwrite
k rollout restart deploy backend

# 3단계: 다시 접근 시도
k exec frontend -- wget -qO- --timeout=3 backend-svc:8080
# wget: download timed out  ← 실패!

# 4단계: 디버깅 시작
k get svc backend-svc
# → Service 존재 확인

k get endpoints backend-svc
# → ENDPOINTS: <none>  ← 원인 발견!

k describe svc backend-svc | grep Selector
# Selector: app=backend

k get pods --show-labels | grep backend
# app=wrong  ← 미스매치!

# 5단계: 복구
k label deploy backend app=backend --overwrite
k rollout restart deploy backend

# 6단계: 복구 확인
k get endpoints backend-svc
# → Endpoints 다시 채워짐

k exec frontend -- wget -qO- --timeout=3 backend-svc:8080
# 성공!
```

**동작 원리**: Service의 selector(`app=backend`)와 Pod의 실제 label(`app=wrong`)이 불일치하면, Endpoint Controller가 매칭되는 Pod을 찾지 못해 Endpoints가 비게 됩니다. kube-proxy는 빈 Endpoints에 대해 트래픽을 전달할 대상이 없으므로 연결이 타임아웃됩니다.

### 정리

```bash
k delete ns day8
```

---

## 🔧 트러블슈팅 시나리오

### 시나리오 1: port와 targetPort 불일치

```yaml
# 잘못된 설정
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080    # nginx는 80에서 리스닝하는데 8080을 지정!
```

**증상**: Endpoints는 정상적으로 채워져 있지만, 접근하면 `Connection refused`가 발생합니다.

**디버깅**:
```bash
k get endpoints web-svc
# 10.42.0.5:8080, 10.42.0.6:8080  ← Endpoints 있음

k exec debug -- wget -qO- --timeout=3 web-svc
# Connection refused

# Pod에서 실제 리스닝 포트 확인
k exec <pod-name> -- ss -tlnp
# *:80  ← 실제로는 80에서 리스닝

# targetPort을 80으로 수정하여 해결
```

**핵심**: Endpoints가 있는데 연결이 안 되면 **targetPort**를 의심하세요.

> **CKAD 시험 팁**: `port`는 Service가 노출하는 포트이고, `targetPort`는 Pod 컨테이너의 실제 리스닝 포트입니다. 생략하면 port와 동일한 값이 사용됩니다. 시험에서 실수하기 쉬운 부분이니 항상 확인하세요.

### 시나리오 2: namespace 간 통신 실패

```bash
# namespace-a에 frontend, namespace-b에 backend
k create ns ns-a && k create ns ns-b
k create deploy frontend --image=busybox -n ns-a -- sleep 3600
k create deploy backend --image=nginx -n ns-b
k expose deploy backend --port=80 --name=backend-svc -n ns-b
```

**잘못된 접근** (같은 namespace처럼 호출):
```bash
k exec -n ns-a deploy/frontend -- wget -qO- --timeout=3 backend-svc
# wget: bad address 'backend-svc'  ← DNS 해석 실패!
```

**올바른 접근** (namespace 포함):
```bash
k exec -n ns-a deploy/frontend -- wget -qO- --timeout=3 backend-svc.ns-b
# 성공!
```

**동작 원리**: Pod의 `/etc/resolv.conf`에 있는 search 도메인은 해당 Pod이 속한 namespace를 기준으로 생성됩니다. ns-a의 Pod에서 `backend-svc`를 호출하면 `backend-svc.ns-a.svc.cluster.local`을 먼저 찾으므로 실패합니다. `backend-svc.ns-b`를 사용하면 `backend-svc.ns-b.svc.cluster.local`로 정확히 해석됩니다.

> **CKAD 시험 팁**: namespace 간 통신 문제가 나오면 `<service-name>.<namespace>` 형식을 사용하세요. FQDN(`<svc>.<ns>.svc.cluster.local`)까지 쓸 필요는 없지만, 알아두면 디버깅에 유용합니다.

### 시나리오 3: targetPort 문자열 참조 오류

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: http    # 이름으로 참조
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  template:
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
          name: web-port    # "http"가 아니라 "web-port"!
```

**증상**: Service의 targetPort `http`와 컨테이너의 port name `web-port`가 불일치하여 Endpoints에 포트가 정상적으로 매핑되지 않습니다.

**해결**: 컨테이너의 `name`을 `http`로 맞추거나, Service의 `targetPort`를 숫자 `80`으로 변경하세요.

---

## 🎯 미니 챌린지 (10분)

```
1. "challenge8" 네임스페이스를 생성하세요
2. nginx Deployment를 만드세요 (replicas=3, label=app=web)
3. ClusterIP Service "web-svc"를 만들고 endpoints를 확인하세요
4. Headless Service "web-headless"를 만드세요 (clusterIP: None)
5. 임시 Pod에서 두 Service를 nslookup하여 차이를 확인하세요
6. Deployment의 라벨을 broken으로 바꿔서 web-svc의 endpoints가 비는 것을 확인하세요
7. 복구하세요
8. 다른 namespace에서 web-svc에 FQDN으로 접근해보세요
9. 정리하세요
```

---

## ✅ 자가 점검

### 개념
- [ ] Service의 ClusterIP는 어떻게 동작하나요? (kube-proxy + iptables + DNAT)
- [ ] kube-proxy의 3가지 모드(iptables, IPVS, userspace) 차이는 무엇인가요?
- [ ] CoreDNS의 DNS 해석 과정을 설명할 수 있나요? (resolv.conf → CoreDNS → A record)
- [ ] Endpoints vs EndpointSlice의 차이는 무엇인가요?
- [ ] Endpoints가 비어있을 때 확인할 3가지는 무엇인가요?
- [ ] Headless Service는 언제 사용하나요? StatefulSet과 조합하면 어떤 이점이 있나요?
- [ ] nslookup으로 일반 vs Headless Service 결과 차이는 무엇인가요?
- [ ] port와 targetPort의 차이를 설명할 수 있나요?
- [ ] 다른 namespace의 Service에 접근하려면 DNS 이름을 어떻게 구성하나요?

### 명령어
- [ ] `k get endpoints <svc>`
- [ ] `k get endpointslices -l kubernetes.io/service-name=<svc>`
- [ ] `k describe svc <svc> | grep Selector`
- [ ] `k get pods --show-labels`
- [ ] `k exec <pod> -- nslookup <svc>`
- [ ] `k exec <pod> -- cat /etc/resolv.conf`
- [ ] Headless Service YAML 작성

---

## 📖 참고 문서

- [Service Internals](https://kubernetes.io/docs/concepts/services-networking/service/#virtual-ips-and-service-proxies)
- [Headless Services](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services)
- [CoreDNS in Kubernetes](https://kubernetes.io/docs/tasks/administer-cluster/coredns/)
- [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [Debugging Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)

## 📝 문제 풀이

- [CKAD-exercises: Services](https://github.com/dgkanatsios/CKAD-exercises/blob/main/e.services.md) — 후반부

---

## 💡 오늘의 핵심 한 줄

> **Endpoints 비어있음 = label 미스매치 or Pod NotReady** — 두 가지만 기억하면 90% 해결됩니다. 나머지 10%는 port/targetPort 불일치와 namespace 문제입니다.
