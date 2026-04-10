# Day 15 — 시험 등록 + killer.sh 1차

> **날짜**: 2026-04-22 (수)
> **목표**: 시험 등록 + 첫 번째 모의시험 응시
> **시간**: 3~4시간

---

## 🎯 오늘의 목적

Phase 3 시작. 학습 단계는 끝났고, 이제 실전 시뮬레이션 단계.

---

## ⭐ Step 1 — 시험 등록 (30분)

### 등록 절차

1. [Linux Foundation 사이트](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/) 접속
2. "Register Now" 클릭
3. 옵션 선택:
   - **Exam only**: $445
   - **Exam + LFD259 course**: $645
   - **Exam + THRIVE-ONE**: $625
4. 결제 정보 입력
5. 응시 일자 선택 (4/27 권장)
6. 응시 시간대 선택 (오전 권장 — 집중력 최상)

### 주의사항

- 영문 이름이 신분증과 정확히 일치해야 함
- 등록 직후 **killer.sh 무료 2회** 활성화됨
- 등록 후 12개월 안에만 응시하면 됨
- 무료 재시험 1회 포함

### 등록 완료 후 체크

- [ ] 결제 완료
- [ ] 시험 일자 확정 (4/27)
- [ ] killer.sh 접속 확인
- [ ] 신분증 확인 (영문명 일치)

---

## ⭐ Step 2 — killer.sh 1차 응시 (2시간)

### 응시 환경 설정

1. [killer.sh](https://killer.sh) 로그인
2. 새 세션 시작
3. 환경 적응 (1분):
   - alias 설정
   - 자동완성 활성화
4. **타이머 시작**

```bash
# 첫 30초
alias k=kubectl
export do="--dry-run=client -o yaml"
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
```

### 1차 응시의 목표

- **점수가 아니라 환경 적응**
- killer.sh는 실제 시험보다 어려움 (정상)
- 못 푸는 문제 많아도 정상
- 60%만 나와도 합격 가능권

### 응시 중 전략

1. **문제 훑어보기** (5분): 어떤 유형이 있나
2. **쉬운 것부터** 풀기
3. **3분 룰**: 3분 넘기면 skip하고 다음
4. **컨텍스트 확인**: 매 문제마다 `kubectl config use-context`
5. **마지막 15분**: skip한 문제 복귀 + 검토

### 응시 후 즉시

- 점수 기록
- 어떤 유형이 어려웠는지 기록
- 시간 부족했던 부분 기록
- 헤맸던 부분 기록

**해설은 내일(Day 16) 정독!** 오늘은 응시만.

---

## 📝 1차 응시 기록

```markdown
## killer.sh 1차 응시 결과 (4/22)

### 기본 정보
- 점수: __ / __
- 풀이 완료: __ 문제
- 시간 부족 / 타임아웃: __ 문제

### 도메인별 체감 난이도
- App Env, Config & Security: ★★★☆☆
- App Design & Build: ★★★★☆
- App Deployment: ★★★☆☆
- Services & Networking: ★★★★★ ← 어려움
- Observability: ★★★☆☆

### 가장 어려웠던 문제 유형
1. ...
2. ...

### 시간 관리 평가
- 시간 안에 다 못 푼 이유: ...
- 어디서 시간 낭비했나: ...
```

---

## ⏰ 시간 배분

| 시간 | 활동 |
|------|------|
| 30m | 시험 등록 |
| 5m | killer.sh 환경 설정 |
| 2h | killer.sh 1차 응시 |
| 30m | 즉시 결과 기록 |
| 30m | 휴식 |

**해설 정독은 내일!** 오늘은 응시 후 푹 쉴 것.

---

## ✅ Day 15 체크리스트

- [ ] 시험 등록 완료
- [ ] killer.sh 무료 세션 활성화 확인
- [ ] killer.sh 1차 응시 (끝까지)
- [ ] 결과 기록
- [ ] 충분한 휴식 (정신적으로 빡센 날)

---

## 💡 오늘의 핵심 한 줄

> **점수에 일희일비 금지** — killer.sh 1차는 환경 적응이 목표. 점수는 부수적.
