# Day 11 — Helm + CRD + 통합 복습

> **날짜**: 2026-04-18 (토)
> **목표**: Helm 기본 + CRD 조회 + Day 1~10 통합 복습
> **시간**: 토요일 4~5시간 가능

---

## 📚 개념 정리 (오전 1.5시간)

### 1. Helm — Kubernetes 패키지 매니저

**왜 필요한가?** 복잡한 앱은 여러 K8s 리소스로 구성됩니다 (Deployment + Service + ConfigMap + Secret + Ingress). 이걸 묶어서 한 번에 배포/업데이트/롤백하기 위한 도구.

**핵심 용어**:

| 용어 | 의미 |
|------|------|
| **Chart** | Helm 패키지 (yaml 템플릿 모음) |
| **Repository** | Chart 저장소 |
| **Release** | 클러스터에 배포된 Chart 인스턴스 |
| **Values** | Chart에 전달하는 변수 (커스터마이징) |

같은 Chart를 다른 values로 여러 번 install 가능 → 여러 Release 생성.

**주요 명령**:
```bash
helm repo add <name> <url>      # 레포 추가
helm repo update                # 레포 업데이트
helm search repo <keyword>      # 차트 검색
helm install <release> <chart>  # 설치
helm upgrade <release> <chart>  # 업그레이드
helm rollback <release> <rev>   # 롤백
helm list                       # 설치된 release 목록
helm uninstall <release>        # 제거
helm show values <chart>        # 기본 values
```

### 2. CRD (Custom Resource Definition)

**무엇인가?** K8s API를 확장해서 새로운 리소스 타입을 만드는 방법.

**예시**: 기본 K8s엔 `Deployment`, `Service`만 있지만, CRD로 `Database`, `Backup`, `CronTab` 같은 사용자 정의 리소스 가능.

**Operator 패턴의 기반**:
- CRD = 새로운 리소스 타입 정의
- Controller = 그 리소스를 watch하고 동작 수행
- 둘을 합치면 Operator

**시험 범위**: CRD 직접 만들 일은 거의 없음. `k api-resources`, `k get crd`로 조회만 알면 OK.

```bash
k api-resources                    # 모든 리소스 타입
k api-resources --namespaced=true  # namespace-scoped만
k get crd                          # 설치된 CRD 목록
k explain <resource>               # 리소스 상세 설명
```

---

## 🛠 실습 (오전 1시간)

### Helm 설치

```bash
brew install helm
helm version
```

### Helm 사용

```bash
# Bitnami 레포 추가
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# 차트 검색
helm search repo nginx

# 차트의 기본 values 보기
helm show values bitnami/nginx | head -30

# 설치
helm install my-nginx bitnami/nginx

# 확인
helm list
k get deploy,svc,pod | grep my-nginx

# 업그레이드 (values 변경)
helm upgrade my-nginx bitnami/nginx --set service.type=ClusterIP

# 히스토리
helm history my-nginx

# 롤백
helm rollback my-nginx 1

# 제거
helm uninstall my-nginx
```

### CRD 조회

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

# CRD 목록 (대부분 비어있을 것)
k get crd

# 리소스 상세 설명 (★ 시험에서 yaml 필드 확인할 때 유용)
k explain pod
k explain pod.spec
k explain pod.spec.containers
k explain pod.spec.containers.livenessProbe
```

---

## 🔁 통합 복습 (오후 2~3시간)

Day 1~10의 모든 토픽을 새 네임스페이스에서 처음부터 만들기. **이전 yaml 파일 보지 말 것**, 공식 문서만 참고.

```bash
k create ns review11 && kn review11
```

### 미션 1 (Day 1~2) — 5분 목표
- nginx Deployment 만들기 (3 replicas)
- NodePort Service로 노출
- 임시 Pod으로 접근 테스트

### 미션 2 (Day 3) — 5분 목표
- ConfigMap 만들기 (literal 방식, 키 3개)
- Secret 만들기 (generic, 키 1개)
- Pod 만들고 envFrom으로 둘 다 주입
- 환경변수 들어갔는지 확인

### 미션 3 (Day 4) — 7분 목표
- ServiceAccount `worker` 생성
- Role: pods의 get, list, watch
- RoleBinding으로 SA에 연결
- `k auth can-i`로 권한 확인

### 미션 4 (Day 4) — 5분 목표
- runAsUser=1000, runAsNonRoot=true가 적용된 Pod
- requests/limits 추가 (memory: 64Mi/128Mi, cpu: 100m/200m)

### 미션 5 (Day 6) — 7분 목표
- Multi-container Pod (sidecar 패턴)
- 메인 컨테이너가 /var/log/app.log에 쓰고
- 사이드카가 그걸 tail로 출력
- emptyDir 볼륨 공유

### 미션 6 (Day 7) — 5분 목표
- PVC 만들기 (100Mi, RWO)
- PVC 사용하는 Pod 만들기

### 미션 7 (Day 9) — 7분 목표
- 두 Service에 대한 path-based Ingress
- /api → app1, /web → app2

### 미션 8 (Day 10) — 5분 목표
- Pod에 liveness (httpGet)와 readiness (exec) 모두 추가

**총 목표 시간**: 46분

각 미션 후 실제 소요 시간 기록.

---

## 📝 약점 노트 업데이트

`notes/weak-points.md`에 추가:

```markdown
## Day 11 통합 복습 결과 (4/18)

### 시간 초과한 미션
- 미션 5 (sidecar): 12분 (목표 7분)
  - 원인: command 형식 매번 헷갈림
  - 해결: command/args 차이 다시 정리

### 자주 까먹는 yaml 필드
- volumeMounts vs volumes 위치
- valueFrom.configMapKeyRef vs envFrom.configMapRef

### 다시 읽을 공식 문서
- [ ] ...
```

---

## ✅ Day 11 자가 점검

- [ ] Helm Chart, Repository, Release의 차이는?
- [ ] `helm install`과 `helm upgrade`의 차이는?
- [ ] CRD는 어떤 명령으로 조회하나?
- [ ] `k explain`은 언제 쓰나?
- [ ] 통합 복습에서 가장 시간이 오래 걸린 미션은? 왜?

---

## 📖 참고 문서

- [Helm Documentation](https://helm.sh/docs/)
- [Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)

---

## 💡 오늘의 핵심 한 줄

> **`k explain <resource>.<field>`** — yaml 필드가 헷갈릴 때 공식 문서보다 빠른 방법.
