# 📚 Day 5 — Week 1 복습 세션

---

## 🎯 학습 목표

1. **핵심 개념 정착** — Day 1~4에서 다룬 Pod, Deployment, ConfigMap/Secret, Security/RBAC 개념을 반복 실습으로 체화합니다.
2. **약점 파악** — 체크리스트와 시간 측정을 통해 아직 불완전한 영역을 구체적으로 식별합니다.
3. **시간 관리 감각** — 각 미션에 목표 시간을 설정하고 실제 소요 시간을 비교하여 시험 페이스를 만들어 갑니다.

---

## 📋 Day 1~4 복습 체크리스트

아래 체크리스트를 **개념 이해도 / 명령어 숙련도 / YAML 작성 능력** 세 분류로 나누어 점검하세요. 하나라도 체크가 안 되면 해당 Day 자료를 다시 확인합니다.

### 🟦 개념 이해도

- [ ] Pod가 일회성이며 IP가 휘발성인 이유를 설명할 수 있다
- [ ] 네임스페이스 격리 개념을 설명할 수 있다
- [ ] ClusterIP, NodePort, LoadBalancer, Headless 차이를 설명할 수 있다
- [ ] DNS 풀네임 패턴을 외우고 있다: `<svc>.<ns>.svc.cluster.local`
- [ ] Secret이 base64 인코딩일 뿐 암호화가 아님을 이해하고 있다
- [ ] ConfigMap 3가지 생성 방식(literal, file, env-file) 차이를 설명할 수 있다
- [ ] Role vs ClusterRole 사용 케이스를 구분할 수 있다
- [ ] Resource Requests vs Limits 차이를 설명할 수 있다

### 🟩 명령어 숙련도

- [ ] `kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml` — alias 없이 칠 수 있다
- [ ] `k set image deploy/web nginx=nginx:1.26` — 보지 않고 칠 수 있다
- [ ] `k rollout status / history / undo` 시리즈를 사용할 수 있다
- [ ] `k exec`로 Pod 내부에 들어갈 수 있다
- [ ] Pod에 라벨 추가, 필터링, 삭제를 할 수 있다
- [ ] Secret 디코딩 명령어를 알고 있다 (`base64 -d`)
- [ ] `k auth can-i`를 사용할 수 있다
- [ ] Service에 endpoint가 안 잡힐 때 디버깅 순서를 알고 있다

### 🟨 YAML 작성 능력

- [ ] env, envFrom, volume mount 3가지 패턴을 직접 작성할 수 있다
- [ ] SecurityContext 주요 필드 5개 이상을 YAML로 작성할 수 있다
- [ ] Role과 RoleBinding을 imperative 명령으로 만들 수 있다
- [ ] requests/limits가 포함된 Pod YAML을 작성할 수 있다

---

## 🛠 복습 미션 — 시나리오: "새 프로젝트 환경을 처음부터 구축합니다"

여러분은 `review` 라는 이름의 새 프로젝트 네임스페이스를 할당받았습니다. 아무것도 없는 상태에서 웹 서비스 환경을 처음부터 구축하세요.

> **CKAD 시험 팁**: 시험에서는 공식 문서 참고가 허용됩니다. 하지만 이전에 작성한 YAML을 보지 않고 연습해야 실력이 늡니다. 오늘도 **공식 문서 참고는 OK, 어제 만든 YAML은 보지 마세요.**

```bash
k create ns review && kubectl config set-context --current --namespace=review
```

### 미션 1 — Pod 생성과 라벨링 ★☆☆ (목표 5분)

**핵심 포인트**: `kubectl run` 으로 빠르게 Pod를 만들고, 라벨 셀렉터로 필터링하는 기본기를 확인합니다.

- nginx Pod를 만드세요
- 라벨 `app=web, env=dev`를 추가하세요
- `env=dev` 라벨로 필터링하여 Pod가 조회되는지 확인하세요

**기대 결과**: `k get po -l env=dev` 실행 시 nginx Pod 1개가 출력됩니다.

| 항목 | 값 |
|------|------|
| 목표 시간 | 5분 |
| 실제 소요 시간 | ___분 |

---

### 미션 2 — Deployment + Service 구성 ★★☆ (목표 7분)

**핵심 포인트**: Deployment 생성 → Service 노출 → 접근 테스트 → 이미지 롤백까지 전체 흐름을 빠르게 수행합니다.

- 3 replicas의 httpd Deployment를 만드세요
- ClusterIP Service로 노출하세요
- 임시 Pod(`busybox` 또는 `curl`)으로 Service 접근을 테스트하세요
- 이미지를 업데이트한 뒤 롤백하세요

**기대 결과**: `k rollout history deploy/<name>` 에서 REVISION 2개가 보이고, 현재 이미지가 원래 버전으로 복구되어 있습니다.

| 항목 | 값 |
|------|------|
| 목표 시간 | 7분 |
| 실제 소요 시간 | ___분 |

---

### 미션 3 — ConfigMap + Secret 주입 ★★☆ (목표 7분)

**핵심 포인트**: ConfigMap과 Secret을 만들고 Pod에 `envFrom`으로 주입한 뒤 exec로 확인하는 전 과정을 연습합니다.

- ConfigMap을 만드세요 (literal, 키 3개)
- Secret을 만드세요 (generic, 키 1개)
- Pod를 만들고 `envFrom`으로 둘 다 주입하세요
- `k exec`로 환경변수가 들어갔는지 확인하세요

**기대 결과**: Pod 내부에서 `env` 실행 시 ConfigMap의 3개 키와 Secret의 1개 키가 모두 출력됩니다.

| 항목 | 값 |
|------|------|
| 목표 시간 | 7분 |
| 실제 소요 시간 | ___분 |

> **CKAD 시험 팁**: `envFrom`은 ConfigMap과 Secret 전체를 한 번에 주입할 수 있어서 시험에서 시간을 크게 절약해 줍니다. `env`의 `valueFrom`과 혼동하지 마세요.

---

### 미션 4 — RBAC 설정 ★★★ (목표 7분)

**핵심 포인트**: ServiceAccount → Role → RoleBinding 연결 체인을 빠르게 만들고 권한을 검증합니다.

- ServiceAccount `worker`를 생성하세요
- Role: pods에 대한 get, list, watch 권한을 부여하세요
- RoleBinding으로 SA에 연결하세요
- `k auth can-i`로 권한을 확인하세요

**기대 결과**: `k auth can-i get pods --as=system:serviceaccount:review:worker` 가 `yes`를 반환합니다.

| 항목 | 값 |
|------|------|
| 목표 시간 | 7분 |
| 실제 소요 시간 | ___분 |

---

### 미션 5 — SecurityContext + 리소스 제한 ★★☆ (목표 5분)

**핵심 포인트**: SecurityContext 필드와 resources 블록을 YAML로 정확히 작성하는 능력을 확인합니다.

- `runAsUser=1000`, `runAsNonRoot=true`가 적용된 Pod를 만드세요
- requests/limits를 추가하세요 (memory 64Mi/128Mi, cpu 100m/200m)

**기대 결과**: `k describe po <name>` 에서 Security Context와 Limits/Requests가 정확히 표시됩니다.

| 항목 | 값 |
|------|------|
| 목표 시간 | 5분 |
| 실제 소요 시간 | ___분 |

> **CKAD 시험 팁**: SecurityContext는 Pod 레벨(`spec.securityContext`)과 컨테이너 레벨(`spec.containers[].securityContext`)이 별개입니다. `runAsUser`는 두 곳 모두 설정 가능하지만 컨테이너 레벨이 우선합니다.

---

**총 목표 시간**: 31분 — 각 미션 후 실제 소요 시간을 반드시 기록하세요.

---

## ⏰ 복습 세션 시간 배분

| 시간 | 활동 |
|------|------|
| 1.5h | 복습 미션 5개 실행 + 소요 시간 기록 |
| 30m | 약점 노트 작성 (아래 템플릿 활용) |
| 30m | 약점 항목 재실습 — 체크 안 된 항목 집중 반복 |
| 30m | Day 6(Multi-container) 학습 자료 사전 읽기 |

---

## 📝 약점 노트 템플릿

`notes/weak-points.md` 파일을 만들고 아래 형식으로 기록하세요. 이 노트는 Week 2 약점 보강 단계에서 핵심 자료가 됩니다.

```markdown
# 약점 노트

## 날짜별 기록
<!-- 복습할 때마다 날짜를 추가하세요 -->

### YYYY-MM-DD

## 1. 자주 까먹는 YAML 필드
| 필드/패턴 | 헷갈리는 부분 | 올바른 형태 |
|-----------|-------------|-----------|
| volumeMounts vs volumes | 위치 헷갈림 | volumeMounts는 containers 안, volumes는 spec 안 |
| valueFrom.configMapKeyRef | envFrom.configMapRef와 혼동 | 단일 키: valueFrom, 전체: envFrom |
| ... | ... | ... |

## 2. 시간이 오래 걸리는 작업
| 작업 | 현재 소요 시간 | 목표 시간 | 병목 원인 |
|------|-------------|---------|---------|
| SecurityContext YAML 작성 | 5분 | 2분 | 필드명 기억 안 남 |
| ... | ... | ... | ... |

## 3. 헷갈리는 개념
| 개념 A | 개념 B | 핵심 차이 |
|--------|--------|---------|
| Role | ClusterRole | Role은 네임스페이스 한정, ClusterRole은 클러스터 범위 |
| Requests | Limits | Requests는 스케줄링 기준, Limits는 런타임 상한 |
| ... | ... | ... |

## 4. 자주 틀리는 명령어
| 틀린 명령어 | 올바른 명령어 | 메모 |
|------------|------------|------|
| ... | ... | ... |

## 5. 다시 읽을 공식 문서
- [ ] Security Context — https://kubernetes.io/docs/tasks/configure-pod-container/security-context/
- [ ] RBAC — https://kubernetes.io/docs/reference/access-authn-authz/rbac/
- [ ] ...

## 6. 미션별 소요 시간 추이
| 미션 | 1차 | 2차 | 3차 | 목표 |
|------|-----|-----|-----|------|
| 미션 1 (Pod) | ___분 | ___분 | ___분 | 5분 |
| 미션 2 (Deploy) | ___분 | ___분 | ___분 | 7분 |
| 미션 3 (CM/Secret) | ___분 | ___분 | ___분 | 7분 |
| 미션 4 (RBAC) | ___분 | ___분 | ___분 | 7분 |
| 미션 5 (Security) | ___분 | ___분 | ___분 | 5분 |
```

---

## ✅ 세션 완료 체크

- [ ] 5개 미션 모두 완료
- [ ] 각 미션 소요 시간 기록 완료
- [ ] 약점 노트 1개 항목 이상 작성
- [ ] 목표 시간 초과 미션 재실습 완료
- [ ] Day 6(Multi-container) 학습 자료 사전 확인 완료

---

## 💡 오늘의 핵심 한 줄

> **반복이 답입니다** — 새로운 것을 배우는 것보다, 어제 배운 것을 한 번 더 만져보는 것이 시험 합격에 더 가깝습니다.
