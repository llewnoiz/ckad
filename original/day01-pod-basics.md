# Day 1 — Setup + Pod 기초

> **날짜**: 2026-04-08 (수)
> **도메인**: Application Design & Build (Pod 부분)
> **목표**: K8s 기본 개념 + Pod CRUD + dry-run 패턴 습득

---

## 📚 개념 정리

### 1. Kubernetes란?

컨테이너 오케스트레이션 플랫폼. "수많은 컨테이너를 어디에, 어떻게, 얼마나 띄울지 자동으로 관리하는 시스템".

**해결하는 문제**:
- 컨테이너가 죽으면 자동 재시작
- 여러 노드에 컨테이너 분산 배치
- 트래픽 분산 (로드밸런싱)
- 무중단 배포
- 설정 관리

### 2. 클러스터 구조

```
[Control Plane]
  ├── kube-apiserver       모든 요청의 관문
  ├── etcd                 클러스터 상태 저장소
  ├── scheduler            Pod을 어느 노드에 띄울지 결정
  └── controller-manager   상태 조정 (원하는 상태 = 실제 상태)

[Worker Nodes]
  ├── kubelet              Pod 실행 관리
  ├── kube-proxy           네트워크 규칙
  └── container runtime    containerd 등
```

CKAD는 **개발자 시험**이라 Control Plane을 직접 다루지 않지만, 디버깅 때 "내 요청이 어디로 가는가"를 알면 도움됩니다.

### 3. Pod = K8s 최소 실행 단위

#### 왜 컨테이너를 직접 안 쓰고 Pod로 감싸는가?

**이유 1: 공유 자원**
- 같은 Pod 내 컨테이너들은 **같은 IP**를 공유 (서로 localhost로 접근)
- **볼륨**도 공유 가능
- → sidecar 패턴 (로그 수집, 프록시) 구현 가능

**이유 2: 추상화 레이어**
- K8s가 컨테이너 런타임(containerd, CRI-O)에 종속되지 않게
- 한 단계 위에 Pod이라는 K8s 고유 단위를 둠

#### Pod의 핵심 특성 (꼭 기억)

1. **일회용**: Pod이 죽으면 같은 Pod이 부활하지 않고 새 Pod이 생성됨
2. **IP 휘발성**: 새 Pod = 새 IP. 그래서 직접 IP로 통신하면 안 됨 → Service 필요
3. **직접 만드는 일은 거의 없음**: Deployment 같은 컨트롤러가 관리

### 4. Namespace = 가상 클러스터 분리

한 클러스터 안에서 리소스를 논리적으로 격리.

**격리되는 것** (대부분 리소스):
- Pod, Service, Deployment, ConfigMap, Secret, PVC ...

**격리 안 되는 것** (cluster-scoped):
- Node, PersistentVolume, ClusterRole, Namespace 자체

**활용**: dev / staging / prod 환경 분리, 팀별 분리

### 5. Label & Selector

K8s는 ID 참조 대신 **라벨 매칭**으로 리소스를 연결합니다.

```yaml
# Deployment의 selector
selector:
  matchLabels:
    app: web

# 이 라벨을 가진 Pod들이 자동으로 자식이 됨
metadata:
  labels:
    app: web
```

**기억할 것**: K8s에서 "왜 안 되지?" 싶을 때 70%는 label 미스매치입니다.

### 6. Imperative vs Declarative

| 방식 | 예시 | 장점 | 단점 |
|------|------|------|------|
| Imperative (명령형) | `k run`, `k create`, `k scale` | 빠름, 간단 | 재현 어려움 |
| Declarative (선언형) | `k apply -f file.yaml` | 버전관리 가능 | 작성 시간 |

#### 시험 황금 패턴 ⭐

```bash
# 1. imperative로 yaml 뽑기 (실제 생성 X)
k run nginx --image=nginx --dry-run=client -o yaml > pod.yaml

# 2. yaml 손으로 수정
vim pod.yaml

# 3. declarative로 적용
k apply -f pod.yaml
```

이 패턴을 손가락이 자동으로 칠 때까지 반복. **가장 자주 쓰는 패턴**.

### 7. dry-run 옵션 이해

`--dry-run=client` 옵션은 "실제로 생성하지 말고 yaml만 출력해줘"라는 의미.

이걸 매번 치기 귀찮으니 alias로:
```bash
export do="--dry-run=client -o yaml"

# 사용:
k run nginx --image=nginx $do > pod.yaml
```

---

## 🛠 실습

### 사전 준비

#### Step 1 — K3d 클러스터 생성

```bash
# K3d 설치 (이미 했다면 스킵)
brew install k3d

# 클러스터 생성 (약 30초)
k3d cluster create ckad

# 노드 확인
kubectl get nodes
# k3d-ckad-server-0   Ready   control-plane,master   30s   v1.31.x+k3s1

# 시스템 Pod 확인 (모두 Running이어야 함)
kubectl get pods -n kube-system
```

#### Step 2 — alias 세팅 (.zshrc에 추가)

```bash
echo 'alias k=kubectl' >> ~/.zshrc
echo 'alias kn="kubectl config set-context --current --namespace"' >> ~/.zshrc
echo 'export do="--dry-run=client -o yaml"' >> ~/.zshrc
echo 'source <(kubectl completion zsh)' >> ~/.zshrc
echo 'complete -o default -F __start_kubectl k' >> ~/.zshrc
source ~/.zshrc
```

확인:
```bash
k version --short    # 'k' 단축 동작 확인
echo $do             # --dry-run=client -o yaml 출력
```

---

### 실습 1 — 첫 Pod 만들기

```bash
# 연습용 네임스페이스 생성
k create ns day1
kn day1   # 이후 모든 명령이 day1 네임스페이스에서 실행

# imperative로 Pod 생성
k run nginx --image=nginx:1.27

# 상태 확인
k get pods
k get pods -o wide   # IP, Node 정보 추가
k get pod nginx -o yaml | head -30   # 전체 정의

# Pod 상세 정보
k describe pod nginx | head -40

# Pod 안에 들어가기
k exec -it nginx -- sh
# 안에서:
ls /usr/share/nginx/html
ps aux
exit

# 컨테이너 로그
k logs nginx
```

### 실습 2 — dry-run 패턴 (★ 시험 핵심)

```bash
# busybox Pod의 yaml 생성 (sleep 명령으로 살아있게)
k run busybox --image=busybox $do --command -- sleep 3600 > busybox.yaml

# 생성된 yaml 확인
cat busybox.yaml

# 적용
k apply -f busybox.yaml

# 확인
k get pods

# 정리
k delete pod busybox
```

### 실습 3 — yaml 수정 후 적용 패턴

```bash
# redis Pod yaml 생성
k run redis --image=redis:7 $do > redis.yaml

# 환경변수 추가하려고 yaml 수정
vim redis.yaml
```

`redis.yaml`에 env 필드 추가:
```yaml
spec:
  containers:
  - name: redis
    image: redis:7
    env:
    - name: APP_MODE
      value: "production"
    - name: APP_VERSION
      value: "1.0"
```

```bash
k apply -f redis.yaml

# 환경변수 확인
k exec redis -- env | grep APP_
# APP_MODE=production
# APP_VERSION=1.0
```

### 실습 4 — Label 다루기

```bash
# 라벨 추가
k label pod nginx tier=frontend env=dev

# 라벨로 필터링
k get pods -l tier=frontend
k get pods -l env=dev
k get pods --show-labels

# 복잡한 selector
k get pods -l 'tier in (frontend, backend)'
k get pods -l env!=prod
k get pods -l 'tier=frontend,env=dev'

# 라벨 변경
k label pod nginx env=staging --overwrite

# 라벨 제거
k label pod nginx env-
```

### 실습 5 — Namespace 격리 확인

```bash
# 다른 네임스페이스 만들기
k create ns day1-other

# 같은 이름 Pod 생성 (충돌 안 됨)
k run nginx --image=nginx -n day1-other

# 두 Pod가 별개로 존재함
k get pods -n day1
k get pods -n day1-other
k get pods --all-namespaces | grep nginx
```

### 실습 6 — Pod Phase 관찰

```bash
# 일부러 잘못된 이미지로 Pod 생성
k run bad --image=nginx-typo

# 상태 변화 관찰
k get pods -w
# bad   0/1   ErrImagePull   ...
# bad   0/1   ImagePullBackOff   ...

# 디버깅
k describe pod bad | tail -15
# Events 섹션에서 "Failed to pull image" 확인

# 정리
k delete pod bad
```

---

### 정리

```bash
k delete pod --all -n day1
k delete ns day1
k delete ns day1-other
```

---

## 🎯 미니 챌린지 (10분 타이머)

타이머를 켜고 풀어보세요:

```
1. "challenge1" 네임스페이스 생성
2. nginx:1.27 이미지로 "web" Pod 생성
3. 라벨 추가: tier=front, env=test
4. tier=front 라벨로 Pod 필터링
5. busybox Pod을 dry-run으로 yaml 생성하고 (sleep 3600 명령)
   yaml에 환경변수 USER=ckad 추가 후 적용
6. busybox 컨테이너 안에서 echo $USER 실행해서 ckad 출력 확인
7. 모든 리소스 정리 (네임스페이스 삭제)
```

10분 안에 끝나면 Day 1 합격.

---

## ✅ 자가 점검

### 개념
- [ ] Pod 안에 컨테이너가 여러 개 들어갈 수 있는 이유는?
- [ ] Pod IP가 휘발성인 이유는?
- [ ] `k run` 뒤에 `$do`를 붙이면 어떻게 되나?
- [ ] 네임스페이스가 격리하지 못하는 리소스 3개는?
- [ ] K8s에서 라벨이 중요한 이유는?
- [ ] imperative와 declarative 패턴을 언제 어떻게 조합하나?

### 명령어 (보지 않고 칠 수 있어야 함)
- [ ] `k run nginx --image=nginx --dry-run=client -o yaml > pod.yaml`
- [ ] `k get pods -l tier=frontend --show-labels`
- [ ] `k label pod nginx env=dev`
- [ ] `k exec -it nginx -- sh`
- [ ] `k logs nginx`
- [ ] `k describe pod nginx`

---

## 📖 참고 문서

- [Pods 공식 문서](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

## 📝 문제 풀이

- [CKAD-exercises: Core Concepts](https://github.com/dgkanatsios/CKAD-exercises/blob/main/a.core_concepts.md)

---

## 💡 오늘의 핵심 한 줄

> **`k run --image= --dry-run=client -o yaml > file.yaml`** — 이 패턴이 시험 전체의 50%다.
