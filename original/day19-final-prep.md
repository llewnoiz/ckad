# Day 19 — 최종 정리 + 컨디션 관리

> **날짜**: 2026-04-26 (일)
> **목표**: 가벼운 정리 + 시험 환경 점검 + 컨디션 관리
> **시간**: 3시간만 (그 이상 금지)

---

## 🎯 오늘의 목적

내일이 시험. 새 토픽 학습 금지. 컨디션이 학습 효율의 50%.

---

## 📋 진행 순서

### Step 1 — 핵심 명령어 빠르게 훑기 (1시간)

머릿속으로 시뮬레이션:

```bash
# Pod
k run nginx --image=nginx $do > p.yaml

# Deployment
k create deploy web --image=nginx --replicas=3
k scale deploy web --replicas=5
k set image deploy/web nginx=nginx:1.26
k rollout status/history/undo deploy/web

# Service
k expose deploy web --port=80 --type=NodePort
k get endpoints

# ConfigMap & Secret
k create cm app --from-literal=KEY=VAL
k create secret generic db --from-literal=password=xxx

# RBAC
k create sa worker
k create role pod-reader --verb=get,list --resource=pods
k create rolebinding rb --role=pod-reader --serviceaccount=ns:worker
k auth can-i get pods --as=system:serviceaccount:ns:worker

# Job/CronJob
k create job hello --image=busybox -- echo hi
k create cronjob cron --image=busybox --schedule="*/1 * * * *" -- echo tick

# Ingress
k create ingress my-ing --rule="example.com/app=svc:80"

# Debugging
k logs <pod> -c <container> --previous
k describe pod <pod>
k get events --sort-by=.lastTimestamp
```

### Step 2 — alias 설정 다시 확인 (10분)

```bash
alias k=kubectl
alias kn="kubectl config set-context --current --namespace"
export do="--dry-run=client -o yaml"
```

### Step 3 — killer.sh 2차 약점만 다시 (1시간)

- 2차에서 틀린 문제만 골라서
- 답 보지 않고
- 시간 측정 없이 천천히

### Step 4 — 시험 환경 점검 (30분)

#### 체크리스트

- [ ] **인터넷 연결**: 안정적인 유선 또는 강력한 wifi
- [ ] **카메라**: 작동 확인 (시험 중 모니터링)
- [ ] **마이크**: 작동 확인
- [ ] **신분증**: 영문명 일치 확인 (여권 권장)
- [ ] **책상**: 깨끗이 정리 (시험 룰 준수)
  - 책, 노트, 휴대폰 치우기
  - 모니터 1개만
- [ ] **PSI Bridge 브라우저**: 미리 설치
- [ ] **시험 응시 페이지**: 미리 접속해 보기
- [ ] **시간대 확인**: 시험 시작 시각 정확히

### Step 5 — 휴식 (1시간 이상)

- 산책
- 가벼운 운동
- 좋아하는 음악
- 일찍 잠자리에 들기

---

## ⚠️ 절대 금지사항

- ❌ 새 토픽 학습
- ❌ 무리한 야간 학습
- ❌ 카페인 과다 섭취
- ❌ 늦은 시간까지 깨어 있기
- ❌ 시험 점수 미리 걱정하기

---

## 💪 멘탈 관리

```
"나는 22일 동안 매일 했다.
killer.sh도 두 번 쳤다.
약점도 보강했다.
이제 내가 알고 있는 것을 차분히 보여주면 된다."
```

---

## ✅ Day 19 체크리스트

- [ ] 핵심 명령어 머릿속 시뮬레이션 완료
- [ ] alias / `$do` 다시 확인
- [ ] 약점 가볍게 재점검
- [ ] 시험 환경 점검 체크리스트 모두 완료
- [ ] 22:00 전 취침 준비
- [ ] 충분한 수면 (7-8시간)

---

## 💡 오늘의 핵심 한 줄

> **컨디션이 실력이다** — 같은 실력이라도 컨디션 좋은 사람이 합격한다. 오늘은 푹 쉬어라.
