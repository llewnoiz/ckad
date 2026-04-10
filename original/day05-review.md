# Day 5 — 복습 데이

> **날짜**: 2026-04-12 (일)
> **목표**: Day 1~4 토픽 정착도 확인, 약점 파악
> **시간**: 일요일은 무리 금지 (3시간 이내)

---

## 🎯 오늘의 목적

새 토픽 학습 없음. 지금까지 배운 것을 손에 정착시키는 날.

---

## 📋 Day 1~4 복습 체크리스트

### Day 1 — Pod 기초
- [ ] alias 없이 `kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml` 칠 수 있다
- [ ] Pod에 라벨 추가, 필터링, 삭제 가능
- [ ] `k exec`로 Pod 내부 들어갈 수 있다
- [ ] 네임스페이스 격리 개념 설명 가능
- [ ] Pod 일회성 + IP 휘발성 이해

### Day 2 — Deployment + Service
- [ ] 보지 않고 `k set image deploy/web nginx=nginx:1.26` 칠 수 있다
- [ ] `k rollout status/history/undo` 시리즈 사용 가능
- [ ] ClusterIP, NodePort, LoadBalancer, Headless 차이 설명 가능
- [ ] Service에 endpoint 안 잡힐 때 디버깅 순서 안다
- [ ] DNS 풀네임 패턴 외움: `<svc>.<ns>.svc.cluster.local`

### Day 3 — ConfigMap + Secret
- [ ] env, envFrom, volume mount 3가지 yaml 패턴 작성 가능
- [ ] ConfigMap 3가지 생성 방식 (literal, file, env-file) 안다
- [ ] Secret 디코딩 명령어 안다 (`base64 -d`)
- [ ] Secret이 base64일 뿐 암호화 아님을 안다

### Day 4 — Security + RBAC
- [ ] SecurityContext의 주요 필드 5개 이상 안다
- [ ] Role과 RoleBinding을 imperative로 만들 수 있다
- [ ] `k auth can-i` 사용 가능
- [ ] Resource Requests vs Limits 설명 가능

---

## 🛠 복습 미션 (1.5시간)

각 토픽을 새 네임스페이스에서 처음부터 다시 만들어보세요. **공식 문서 참고는 OK, 어제 만든 yaml은 보지 말 것.**

```bash
k create ns review && kn review
```

### 미션 1 (Day 1) — 5분 목표
- nginx Pod 만들기
- 라벨 `app=web, env=dev` 추가
- env=dev 라벨로 필터링

### 미션 2 (Day 2) — 7분 목표
- 3 replicas의 httpd Deployment
- ClusterIP Service로 노출
- 임시 Pod으로 Service 접근 테스트
- 이미지 업데이트 → 롤백

### 미션 3 (Day 3) — 7분 목표
- ConfigMap 만들기 (literal, 키 3개)
- Secret 만들기 (generic, 키 1개)
- Pod 만들고 envFrom으로 둘 다 주입
- 환경변수 들어갔는지 exec로 확인

### 미션 4 (Day 4) — 7분 목표
- ServiceAccount `worker` 생성
- Role: pods의 get, list, watch
- RoleBinding으로 SA에 연결
- `k auth can-i`로 권한 확인

### 미션 5 (Day 4) — 5분 목표
- runAsUser=1000, runAsNonRoot=true가 적용된 Pod
- requests/limits 추가 (memory 64Mi/128Mi, cpu 100m/200m)

**총 목표 시간**: 31분

각 미션 후 실제 소요 시간 기록.

---

## 📝 약점 노트 만들기 (30분)

`notes/weak-points.md` 파일을 만들고 이런 형식으로 기록:

```markdown
# 약점 노트

## 자주 까먹는 yaml 필드
- volumeMounts vs volumes 위치 헷갈림
- valueFrom.configMapKeyRef vs envFrom.configMapRef
- ...

## 시간이 오래 걸리는 작업
- SecurityContext yaml 손으로: 5분 (목표 2분)
- ...

## 헷갈리는 개념
- Role vs ClusterRole 사용 케이스
- ...

## 자주 틀리는 명령어
- ...

## 다시 읽을 공식 문서
- [ ] Security Context 페이지
- [ ] ...
```

이 노트는 Week 2 약점 보강 단계에서 핵심 자료가 됩니다.

---

## ⏰ 시간 배분 (3시간만)

| 시간 | 활동 |
|------|------|
| 1.5h | 복습 미션 5개 |
| 30m | 약점 노트 작성 |
| 1h | AI/ML 학습 |

**나머지 시간은 휴식!** 일요일에 무리하면 다음주 전체가 무너집니다.

---

## ✅ 일요일 체크

- [ ] 5개 미션 모두 완료
- [ ] 약점 노트 1개 이상 작성
- [ ] 충분한 휴식
- [ ] 내일(Day 6) Multi-container 학습 준비 OK

---

## 💡 오늘의 핵심 한 줄

> **반복이 답이다** — 새로운 것을 배우는 것보다, 어제 배운 것을 한 번 더 만지는 것이 시험 합격에 더 가깝다.
