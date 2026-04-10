# Day 3 — ConfigMap + Secret

> **날짜**: 2026-04-10 (금)
> **도메인**: App Env, Config & Security (25%)
> **목표**: 코드와 설정 분리 + 3가지 주입 방식 마스터

---

## 📚 개념 정리

### 1. 왜 설정을 분리하는가?

**12-Factor App 원칙**: 코드와 설정은 분리되어야 한다.

이유:
- 같은 이미지를 dev/staging/prod에서 다른 설정으로 재사용
- 민감 정보를 코드에 하드코딩하지 않기
- 설정 변경 시 이미지 재빌드 불필요

### 2. ConfigMap

비민감 설정 데이터 저장 (key-value 또는 파일)

**생성 방식 3가지**:
```bash
# 1. literal — 직접 값 입력
k create cm db-config --from-literal=DB_HOST=mysql --from-literal=DB_PORT=3306

# 2. from-file — 파일 내용을 value로
k create cm app-config --from-file=app.properties

# 3. from-env-file — env 형식 파일
k create cm env-config --from-env-file=.env
```

### 3. Secret

민감 정보 저장 (비밀번호, API 키, 인증서)

**중요한 사실**: Secret은 base64로 인코딩될 뿐 **암호화가 아닙니다**.

**Secret 타입**:

| 타입 | 용도 |
|------|------|
| `Opaque` (generic) | 일반 키-값 |
| `kubernetes.io/dockerconfigjson` | private registry 인증 |
| `kubernetes.io/tls` | TLS 인증서 |
| `kubernetes.io/service-account-token` | SA 토큰 (자동 생성) |

### 4. Pod에 주입하는 3가지 방법 ⭐

#### 방법 A — env (개별 값 주입)

```yaml
spec:
  containers:
  - name: app
    image: nginx
    env:
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: db-config
          key: DB_HOST
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

**장점**: 필요한 키만 선택 / **단점**: yaml 길어짐

#### 방법 B — envFrom (전체 주입)

```yaml
spec:
  containers:
  - name: app
    image: nginx
    envFrom:
    - configMapRef:
        name: db-config
    - secretRef:
        name: db-secret
```

**장점**: 간결, 모든 키 자동 / **단점**: 불필요한 키도 들어옴

#### 방법 C — volume mount (파일로 마운트)

```yaml
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: config-vol
      mountPath: /etc/config
  volumes:
  - name: config-vol
    configMap:
      name: db-config
```

마운트 결과:
```
/etc/config/
├── DB_HOST   (내용: mysql)
└── DB_PORT   (내용: 3306)
```

**장점**: 설정 파일 형식 그대로, 동적 업데이트 가능 (지연 후)

---

## 🛠 실습

```bash
k create ns day3 && kn day3
```

### 실습 1 — ConfigMap 3가지 생성 방식

```bash
# 1. literal
k create cm db-config \
  --from-literal=DB_HOST=mysql \
  --from-literal=DB_PORT=3306

# 2. from-file
echo "app.name=MyApp" > app.properties
echo "app.version=1.0" >> app.properties
k create cm app-config --from-file=app.properties

# 3. from-env-file
cat > .env <<EOF
LOG_LEVEL=info
TIMEOUT=30
EOF
k create cm env-config --from-env-file=.env

# 확인
k get cm
k describe cm db-config
k get cm db-config -o yaml
```

### 실습 2 — Secret

```bash
# Generic secret
k create secret generic db-secret --from-literal=password=s3cret123

# 디코딩 확인
k get secret db-secret -o jsonpath='{.data.password}' | base64 -d

# Docker registry secret
k create secret docker-registry regcred \
  --docker-server=myregistry.com \
  --docker-username=user \
  --docker-password=pass

# TLS secret
# k create secret tls my-tls --cert=cert.pem --key=key.pem
```

### 실습 3 — 방법 A (env로 주입)

```bash
k run app-env --image=nginx $do > app-env.yaml
```

`app-env.yaml` 수정:
```yaml
spec:
  containers:
  - name: nginx
    image: nginx
    env:
    - name: DATABASE_HOST
      valueFrom:
        configMapKeyRef:
          name: db-config
          key: DB_HOST
    - name: DATABASE_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

```bash
k apply -f app-env.yaml
k exec app-env -- env | grep DATABASE
# DATABASE_HOST=mysql
# DATABASE_PASSWORD=s3cret123
```

### 실습 4 — 방법 B (envFrom 전체 주입)

```bash
k run app-envfrom --image=nginx $do > app-envfrom.yaml
```

수정:
```yaml
spec:
  containers:
  - name: nginx
    image: nginx
    envFrom:
    - configMapRef:
        name: db-config
    - secretRef:
        name: db-secret
```

```bash
k apply -f app-envfrom.yaml
k exec app-envfrom -- env | grep -E "DB_|password"
```

### 실습 5 — 방법 C (volume mount)

```bash
k run app-vol --image=nginx $do > app-vol.yaml
```

수정:
```yaml
spec:
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
    - name: config
      mountPath: /etc/config
    - name: secret
      mountPath: /etc/secret
      readOnly: true
  volumes:
  - name: config
    configMap:
      name: db-config
  - name: secret
    secret:
      secretName: db-secret
```

```bash
k apply -f app-vol.yaml

# 마운트 결과 확인
k exec app-vol -- ls /etc/config
k exec app-vol -- cat /etc/config/DB_HOST
k exec app-vol -- ls /etc/secret
k exec app-vol -- cat /etc/secret/password
```

### 정리

```bash
k delete ns day3
```

---

## 🎯 미니 챌린지 (10분)

```
1. "challenge3" 네임스페이스 생성
2. ConfigMap "app-cm" 생성: APP_ENV=prod, APP_VERSION=2.0
3. Secret "app-sec" 생성: api_key=xyz123
4. Pod "myapp" 생성 (nginx 이미지):
   - APP_ENV는 env로 (개별 주입)
   - api_key는 envFrom으로 (전체 주입)
5. 컨테이너 안에서 env 명령으로 두 값 모두 확인
6. 정리
```

---

## ✅ 자가 점검

### 개념
- [ ] ConfigMap과 Secret의 차이는?
- [ ] Secret이 정말 안전한가? (NO, base64일 뿐)
- [ ] env, envFrom, volume mount의 장단점은?
- [ ] ConfigMap을 volume으로 마운트하면 디렉토리 구조는?
- [ ] 같은 ConfigMap을 여러 Pod에서 동시 사용 가능한가?

### 명령어
- [ ] `k create cm <n> --from-literal=KEY=VAL`
- [ ] `k create secret generic <n> --from-literal=password=xxx`
- [ ] `k get secret <n> -o jsonpath='{.data.key}' | base64 -d`
- [ ] env / envFrom / volumes yaml 패턴 손으로 작성

---

## 📖 참고 문서

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Configure a Pod to Use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)

## 📝 문제 풀이

- [CKAD-exercises: Configuration](https://github.com/dgkanatsios/CKAD-exercises/blob/main/b.configuration.md) — 전반부

---

## 💡 오늘의 핵심 한 줄

> **`envFrom` vs `env`** — envFrom은 전체, env는 개별. 둘 다 손에 익혀야 한다.
