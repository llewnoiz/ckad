# CKAD 자격증 대비 Kubernetes 강의

> Certified Kubernetes Application Developer (CKAD) 시험 대비를 위한 11회차 강의 자료

---

## 강의 개요

- **목표**: CKAD 자격증 취득에 필요한 Kubernetes 핵심 개념과 실무 능력 습득
- **구성**: 11회차 강의 (개념 + 실습) + 부록 (시험 전략)
- **환경**: Apple Silicon Mac + Docker Desktop + K3d
- **시험 버전**: Kubernetes v1.34 / v1.35

---

## 도메인 비중

| 도메인 | 비중 | 관련 회차 |
|--------|------|-----------|
| Application Environment, Configuration & Security | 25% | Day 3, 4 |
| Application Design & Build | 20% | Day 1, 6, 7 |
| Application Deployment | 20% | Day 2 |
| Services & Networking | 20% | Day 2, 8, 9 |
| Application Observability & Maintenance | 15% | Day 10 |

---

## 커리큘럼

### Phase 1 — 기초 학습 (Day 1~9)

| 회차 | 주제 | 핵심 내용 |
|------|------|-----------|
| Day 1 | [Pod 기초](day01/day01-pod-basics.md) | K8s 개념, Pod CRUD, dry-run 패턴, Label/Selector |
| Day 2 | [Deployment + Service](day02/day02-deployment-service.md) | Rolling Update, Rollback, Service 4종, DNS |
| Day 3 | [ConfigMap + Secret](day03/day03-configmap-secret.md) | 설정 분리, 3가지 주입 방식, 동적 업데이트 |
| Day 4 | [Security + RBAC](day04/day04-security-rbac.md) | SecurityContext, RBAC 4종, Resources, QoS |
| Day 5 | [복습 세션](day05/day05-review.md) | Day 1~4 종합 실습, 약점 파악 |
| Day 6 | [Multi-container](day06/day06-multi-container.md) | Sidecar/Ambassador/Adapter/Init 패턴 |
| Day 7 | [Volumes + Jobs](day07/day07-volumes-jobs.md) | PV/PVC, StorageClass, Job/CronJob |
| Day 8 | [Service 심화](day08/day08-service-networking.md) | kube-proxy, CoreDNS, Endpoints, Headless |
| Day 9 | [Ingress + NetworkPolicy](day09/day09-ingress-networkpolicy.md) | L7 라우팅, TLS, 트래픽 제어, Gateway API |

### Phase 2 — 심화 + 통합 (Day 10~11)

| 회차 | 주제 | 핵심 내용 |
|------|------|-----------|
| Day 10 | [Observability](day10/day10-observability.md) | Probe 3종, 디버깅 전략, Pod 상태 분석 |
| Day 11 | [Helm + CRD + 통합](day11/day11-helm-crd-review.md) | Helm Chart, CRD/Operator, 종합 실습 |

### 부록 — 시험 전략 (appendix/)

| 파일 | 내용 |
|------|------|
| [약점 파악](appendix/day12-weak-points.md) | 도메인별 자가 진단 |
| [속도 훈련](appendix/day13-weak-speed.md) | 약점 집중 + 속도 측정 |
| [문제 풀이](appendix/day14-exercises-full.md) | CKAD-exercises 1회독 |
| [모의시험 1차](appendix/day15-killer-first.md) | killer.sh 1차 응시 |
| [모의시험 리뷰](appendix/day16-killer-review.md) | 1차 해설 정독 |
| [약점 보강](appendix/day17-weak-reinforce.md) | 최종 약점 집중 |
| [모의시험 2차](appendix/day18-killer-second.md) | killer.sh 2차 응시 |
| [최종 준비](appendix/day19-final-prep.md) | 컨디션 관리 + 환경 점검 |
| [시험 당일](appendix/day20-exam-day.md) | 시험 전략 + 시간 관리 |
| [결과 대기](appendix/day21-result-buffer.md) | 합격/불합격 시나리오 |
| [재시험 버퍼](appendix/day22-retake-buffer.md) | 재시험 대비 |

---

## 폴더 구조

```
ckad/
├── README.md              ← 이 파일
├── day01/ ~ day11/        ← 강의 본편 (11회차)
├── appendix/              ← 시험 전략 부록 (Day 12~22)
└── original/              ← 원본 백업
```

---

## 각 회차 구성

모든 강의 자료는 다음 구조로 구성되어 있습니다:

1. **학습 목표** — 이 회차에서 달성할 구체적 목표
2. **개념 정리** — 이론 설명 + 내부 동작 원리 + 다이어그램
3. **실습** — 시나리오 기반 실습 (기대 결과 + 동작 원리 포함)
4. **트러블슈팅** — 의도적 실패 시나리오와 디버깅 방법
5. **미니 챌린지** — 시간 제한 종합 실습
6. **자가 점검** — 개념/명령어 체크리스트
7. **참고 문서** — 공식 문서 링크

---

## 환경 설정

### K3d 클러스터

```bash
brew install k3d
k3d cluster create ckad
kubectl get nodes
```

### kubectl alias (~/.zshrc)

```bash
alias k=kubectl
alias kn="kubectl config set-context --current --namespace"
export do="--dry-run=client -o yaml"
source <(kubectl completion zsh)
complete -o default -F __start_kubectl k
```

---

## 핵심 참고 자료

### 필수
- [CKAD-exercises (dgkanatsios)](https://github.com/dgkanatsios/CKAD-exercises)
- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- killer.sh (시험 등록 시 무료 2회 제공)

### 보충
- [Killercoda CKAD scenarios](https://killercoda.com/killer-shell-ckad)
- [Gateway API 공식 문서](https://kubernetes.io/docs/concepts/services-networking/gateway/)
