# Day 8 — Service & Networking 심화

> **날짜**: 2026-04-15 (수)
> **도메인**: Services & Networking (20%)
> **목표**: Service 내부 동작 원리 + 디버깅 마스터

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
[kube-proxy의 iptables 규칙]
     │
     │ DNAT: ClusterIP → 특정 Pod IP
     ▼
[Backend Pod]
```

**핵심**: Service IP는 가상이며, 실제로는 kube-proxy가 노드의 iptables(또는 IPVS)에 규칙을 추가해서 트래픽을 Pod IP로 redirect합니다.

### 2. Endpoints 객체

Service와 별도로 존재. "이 Service가 어떤 Pod IP들과 연결되어 있는지" 저장.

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

**Endpoints가 비어있다면**:
- selector와 일치하는 Pod이 없거나
- Pod이 NotReady 상태이거나
- Pod의 readinessProbe가 실패 중

### 3. Headless Service

`clusterIP: None`인 Service.

**특징**:
- ClusterIP가 할당되지 않음
- DNS 조회 시 ClusterIP가 아닌 **Pod IP들이 직접 반환**
- 로드밸런싱은 클라이언트가 직접 처리
- StatefulSet의 stable network identity 제공

```bash
# Headless Service에 nslookup
nslookup web-headless
# Address: 10.42.0.5  ← Pod IP 직접
# Address: 10.42.0.6
# Address: 10.42.0.7
```

### 4. ExternalName Service

외부 DNS 이름의 alias 역할.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.example.com
```

이제 Pod에서 `external-db`로 접근하면 `db.example.com`으로 CNAME.

### 5. Service 디버깅 순서 ⭐

```
1. k get svc                          → Service 존재?
2. k get endpoints <svc>              → endpoint 잡혀있나?
3. 비어있다면:
   k describe svc <svc>               → selector 확인
   k get pods --show-labels           → Pod의 실제 label 확인
4. label 일치 여부 비교
5. Pod이 Ready 상태인가?               → readinessProbe 확인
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

# Pod은 Running이지만 Ready=0
k get pods bad-pod

# Endpoints 비어있음
k get endpoints bad-svc
```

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

### 정리

```bash
k delete ns day8
```

---

## 🎯 미니 챌린지 (10분)

```
1. "challenge8" 네임스페이스 생성
2. nginx Deployment 만들기 (replicas=3, label=app=web)
3. ClusterIP Service "web-svc" 만들고 endpoints 확인
4. Headless Service "web-headless" 만들기 (clusterIP: None)
5. 임시 Pod에서 두 Service nslookup으로 차이 확인
6. Deployment의 라벨을 broken으로 바꿔서 web-svc의 endpoints가 빈다는 것 확인
7. 복구
8. 정리
```

---

## ✅ 자가 점검

### 개념
- [ ] Service의 ClusterIP는 어떻게 동작하나? (kube-proxy + iptables)
- [ ] Endpoints가 비어있을 때 확인할 3가지는?
- [ ] Headless Service는 언제 쓰나?
- [ ] nslookup으로 일반 vs Headless Service 결과 차이는?

### 명령어
- [ ] `k get endpoints <svc>`
- [ ] `k describe svc <svc> | grep Selector`
- [ ] `k get pods --show-labels`
- [ ] Headless Service yaml 작성

---

## 📖 참고 문서

- [Service Internals](https://kubernetes.io/docs/concepts/services-networking/service/#virtual-ips-and-service-proxies)
- [Headless Services](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services)

## 📝 문제 풀이

- [CKAD-exercises: Services](https://github.com/dgkanatsios/CKAD-exercises/blob/main/e.services.md) — 후반부

---

## 💡 오늘의 핵심 한 줄

> **Endpoints 비어있음 = label 미스매치 or Pod NotReady** — 두 가지만 기억하면 90% 해결.
