### 📌 Go 애플리케이션과 Docker·Kubernetes

---

## **1️⃣ 개요: Go와 컨테이너**  
Go 애플리케이션을 컨테이너로 만드는 이유와 장점을 알아보자.  
✅ **Go는 의존성이 없는 단일 정적 바이너리를 만들 수 있어 아주 작은 컨테이너 이미지에 담기 좋다.**  

```go
package main

import (
    "fmt"
    "log"
    "net/http"
    "os"
)

func main() {
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "Hello from my-app")
    })

    log.Printf("my-app 시작: :%s", port)
    log.Fatal(http.ListenAndServe(":"+port, nil))
}
```

```bash
# CGO를 끄면 libc에 의존하지 않는 정적 바이너리가 만들어진다
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o my-app .

# 동적 링크 여부 확인 (Linux)
file my-app
```

✅ **Tip:**
- `CGO_ENABLED=0`으로 빌드한 바이너리는 libc 없이 실행되므로 `scratch`나 distroless 이미지에서도 동작한다.
- `GOOS`, `GOARCH`만 바꾸면 macOS에서도 Linux용 바이너리를 교차 컴파일할 수 있다.
- 포트, 로그 레벨 같은 값은 코드에 고정하지 않고 환경 변수로 받는다. 같은 이미지를 여러 환경에 배포하려면 이 방식이 편하다.
- 컨테이너 안에서는 로그를 파일이 아니라 표준 출력(stdout)과 표준 에러(stderr)로 내보낸다.

---

## **2️⃣ 멀티스테이지 Dockerfile**  
빌드 환경과 실행 환경을 나누는 멀티스테이지 빌드를 알아보자.  
✅ **빌드 단계에서는 `golang` 이미지를 쓰고, 실행 단계에는 바이너리만 복사해 이미지 크기와 공격 표면을 줄인다.**  

```dockerfile
# 1단계: 빌드
FROM golang:1.25 AS builder

WORKDIR /src

# 의존성 파일을 먼저 복사해 레이어 캐시를 활용한다
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /out/my-app ./cmd/my-app

# 2단계: 실행
FROM gcr.io/distroless/static-debian12:nonroot

COPY --from=builder /out/my-app /my-app

# nonroot 태그의 기본 사용자(UID 65532)로 실행한다
USER nonroot:nonroot

EXPOSE 8080
ENTRYPOINT ["/my-app"]
```

`scratch` 이미지를 쓸 때는 CA 인증서와 사용자를 직접 넣어야 한다.

```dockerfile
FROM golang:1.25 AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/my-app ./cmd/my-app

FROM scratch
# HTTPS 호출에 필요한 CA 인증서
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /out/my-app /my-app
# scratch에는 /etc/passwd가 없으므로 숫자 UID로 지정한다
USER 65532:65532
ENTRYPOINT ["/my-app"]
```

```text
# .dockerignore
.git
*.md
bin/
tmp/
*_test.go
Dockerfile
.dockerignore
```

✅ **Tip:**
- `scratch`에는 CA 인증서가 없으므로 외부 HTTPS API를 호출하면 `x509: certificate signed by unknown authority` 에러가 난다. distroless/static 이미지는 CA 인증서를 포함한다.
- `scratch`와 distroless에는 셸이 없어 `docker exec -it ... sh`로 접속할 수 없다. 디버깅이 필요하면 `kubectl debug`로 임시 컨테이너를 붙인다.
- `USER`로 root가 아닌 사용자를 지정해 컨테이너 탈출 시 피해를 줄인다.
- `.dockerignore`로 빌드 컨텍스트를 줄이면 빌드가 빨라지고, `.git` 같은 불필요한 파일이 이미지에 들어가지 않는다.
- 셸이 없는 이미지에서는 `ENTRYPOINT`를 exec 형식(`["/my-app"]`)으로 적는다.

---

## **3️⃣ 빌드 최적화**  
레이어 캐시, BuildKit 캐시 마운트, 링커 플래그로 빌드를 최적화하는 방법을 알아보자.  
✅ **변경이 적은 레이어를 앞에 두고 캐시 마운트를 쓰면 재빌드 시간이 크게 줄어든다.**  

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.25 AS builder

WORKDIR /src

# go.mod/go.sum이 바뀌지 않으면 이 레이어는 캐시에서 재사용된다
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .

ARG VERSION=dev
ARG COMMIT=unknown

# 모듈 캐시와 빌드 캐시를 BuildKit 캐시 마운트로 유지한다
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build \
      -trimpath \
      -ldflags "-s -w -X main.version=${VERSION} -X main.commit=${COMMIT}" \
      -o /out/my-app ./cmd/my-app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/my-app /my-app
ENTRYPOINT ["/my-app"]
```

```go
package main

import (
    "flag"
    "fmt"
    "os"
)

// 빌드 시 -ldflags "-X main.version=..."로 값이 주입된다
var (
    version = "dev"
    commit  = "unknown"
)

func main() {
    showVersion := flag.Bool("version", false, "버전 정보 출력")
    flag.Parse()

    if *showVersion {
        fmt.Printf("my-app %s (commit %s)\n", version, commit)
        os.Exit(0)
    }

    fmt.Println("my-app 실행")
}
```

```bash
docker build \
  --build-arg VERSION=v1.2.0 \
  --build-arg COMMIT=$(git rev-parse --short HEAD) \
  -t registry.example.com/my-app:v1.2.0 .
```

✅ **Tip:**
- `-ldflags "-s -w"`는 심볼 테이블과 DWARF 디버그 정보를 빼서 바이너리 크기를 줄인다. 대신 디버거로 분석하기 어려워진다.
- `-X`는 패키지 수준의 `string` 변수에만 값을 주입할 수 있다. 상수(`const`)에는 쓸 수 없다.
- `-trimpath`는 바이너리에 빌드 머신의 절대 경로가 남지 않게 한다.
- `RUN --mount=type=cache`는 BuildKit에서만 동작한다. 최신 Docker는 BuildKit이 기본값이다.
- 소스 코드보다 `go.mod`, `go.sum`을 먼저 복사해야 소스만 바뀐 경우 의존성 다운로드를 건너뛴다.

---

## **4️⃣ 헬스체크와 graceful shutdown**  
헬스체크 엔드포인트와 SIGTERM을 받았을 때 요청을 마무리하고 종료하는 방법을 알아보자.  
✅ **Kubernetes는 파드를 종료할 때 SIGTERM을 보내므로, `signal.NotifyContext`와 `http.Server.Shutdown`으로 처리 중인 요청을 끝낸 뒤 종료한다.**  

```go
package main

import (
    "context"
    "errors"
    "log"
    "net/http"
    "os"
    "os/signal"
    "sync/atomic"
    "syscall"
    "time"
)

func main() {
    ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, os.Interrupt)
    defer stop()

    var ready atomic.Bool

    mux := http.NewServeMux()

    // liveness: 프로세스가 살아 있으면 200을 반환한다
    mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("ok"))
    })

    // readiness: 트래픽을 받을 준비가 됐을 때만 200을 반환한다
    mux.HandleFunc("GET /readyz", func(w http.ResponseWriter, r *http.Request) {
        if !ready.Load() {
            http.Error(w, "not ready", http.StatusServiceUnavailable)
            return
        }
        w.Write([]byte("ready"))
    })

    mux.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte("Hello from my-app\n"))
    })

    srv := &http.Server{
        Addr:              ":8080",
        Handler:           mux,
        ReadHeaderTimeout: 5 * time.Second,
    }

    go func() {
        if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            log.Fatalf("서버 에러: %v", err)
        }
    }()

    // DB 연결 같은 초기화가 끝난 뒤 준비 상태로 바꾼다
    ready.Store(true)
    log.Println("my-app 시작: :8080")

    <-ctx.Done()
    log.Println("종료 신호 수신, graceful shutdown 시작")

    // 새 트래픽이 들어오지 않도록 먼저 readiness를 내린다
    ready.Store(false)

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
    defer cancel()

    if err := srv.Shutdown(shutdownCtx); err != nil {
        log.Printf("shutdown 에러: %v", err)
    }
    log.Println("서버 종료 완료")
}
```

✅ **Tip:**
- `GET /healthz`처럼 메서드가 붙은 패턴은 Go 1.22부터 `http.ServeMux`에서 쓸 수 있다.
- liveness는 프로세스 자체의 상태만 확인한다. DB 같은 외부 의존성을 liveness에 넣으면 DB 장애 때 모든 파드가 재시작될 수 있다.
- readiness가 실패하면 파드는 Service 엔드포인트에서 빠지지만 재시작되지는 않는다.
- `Shutdown`은 리스너를 닫고 처리 중인 요청이 끝나기를 기다린다. 전달한 컨텍스트가 만료되면 기다림을 멈추고 에러를 반환한다.
- shutdown 타임아웃은 파드의 `terminationGracePeriodSeconds`(기본 30초)보다 짧게 잡는다.
- `ENTRYPOINT`를 셸 형식으로 쓰면 셸이 PID 1이 되어 SIGTERM이 Go 프로세스에 전달되지 않을 수 있다.

---

## **5️⃣ 설정: 환경 변수·ConfigMap·Secret**  
환경 변수로 설정을 읽고, Kubernetes의 ConfigMap과 Secret으로 값을 넣는 방법을 알아보자.  
✅ **코드는 환경 변수만 읽고, 값은 ConfigMap과 Secret이 공급하도록 나누면 이미지를 바꾸지 않고 설정을 바꿀 수 있다.**  

```go
package main

import (
    "fmt"
    "log"
    "os"
    "strconv"
    "time"
)

type Config struct {
    Port        int
    LogLevel    string
    DatabaseURL string
    Timeout     time.Duration
}

func getEnv(key, fallback string) string {
    if v, ok := os.LookupEnv(key); ok {
        return v
    }
    return fallback
}

func LoadConfig() (*Config, error) {
    port, err := strconv.Atoi(getEnv("PORT", "8080"))
    if err != nil {
        return nil, fmt.Errorf("PORT 파싱 실패: %w", err)
    }

    timeout, err := time.ParseDuration(getEnv("REQUEST_TIMEOUT", "5s"))
    if err != nil {
        return nil, fmt.Errorf("REQUEST_TIMEOUT 파싱 실패: %w", err)
    }

    dbURL := os.Getenv("DATABASE_URL")
    if dbURL == "" {
        return nil, fmt.Errorf("DATABASE_URL이 설정되지 않았다")
    }

    return &Config{
        Port:        port,
        LogLevel:    getEnv("LOG_LEVEL", "info"),
        DatabaseURL: dbURL,
        Timeout:     timeout,
    }, nil
}

func main() {
    cfg, err := LoadConfig()
    if err != nil {
        log.Fatalf("설정 로드 실패: %v", err)
    }
    // 민감한 값(DatabaseURL)은 로그에 남기지 않는다
    log.Printf("port=%d logLevel=%s timeout=%s", cfg.Port, cfg.LogLevel, cfg.Timeout)
}
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-app-config
data:
  LOG_LEVEL: "info"
  REQUEST_TIMEOUT: "5s"
---
apiVersion: v1
kind: Secret
metadata:
  name: my-app-secret
type: Opaque
stringData:
  DATABASE_URL: "postgres://app:change-me@db.example.com:5432/app"
```

✅ **Tip:**
- 필수 설정이 없으면 시작 시점에 바로 에러를 내고 종료한다. 잘못된 설정으로 뜬 파드는 readiness를 통과한 뒤에야 문제가 드러난다.
- Secret은 base64 인코딩일 뿐 암호화가 아니다. 저장소에 평문 Secret을 커밋하지 말고 Sealed Secrets나 External Secrets 같은 도구를 쓴다.
- 환경 변수로 주입한 ConfigMap 값은 파드를 재시작해야 반영된다. 볼륨으로 마운트한 파일은 시간이 지나면 갱신된다.
- 설정 값을 로그에 남길 때는 비밀번호, 토큰 같은 민감한 값을 빼고 출력한다.

---

## **6️⃣ Kubernetes 매니페스트**  
Deployment와 Service로 Go 애플리케이션을 배포하는 방법을 알아보자.  
✅ **probe, 리소스 요청·제한, securityContext를 함께 설정해 안정적이고 안전하게 파드를 실행한다.**  

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 65532
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: my-app
          image: registry.example.com/my-app:v1.2.0
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: my-app-config
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: my-app-secret
                  key: DATABASE_URL
            # 컨테이너 메모리 제한에 맞춰 Go 런타임의 메모리 한도를 잡는다
            - name: GOMEMLIMIT
              valueFrom:
                resourceFieldRef:
                  resource: limits.memory
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              memory: 128Mi
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 5
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
---
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  selector:
    app: my-app
  ports:
    - name: http
      port: 80
      targetPort: http
```

```bash
kubectl apply -f deploy.yaml
kubectl rollout status deployment/my-app
kubectl port-forward svc/my-app 8080:80
curl http://localhost:8080/healthz
```

✅ **Tip:**
- Go 1.19부터 `GOMEMLIMIT`로 런타임의 메모리 한도를 지정할 수 있다. 컨테이너 제한에 가깝게 잡으면 GC가 제한에 닿기 전에 더 자주 동작한다.
- Go 1.25부터는 런타임이 컨테이너 CPU 제한을 보고 `GOMAXPROCS`를 자동으로 맞춘다. 그 이전 버전에서는 `go.uber.org/automaxprocs` 같은 라이브러리로 맞춘다.
- `readOnlyRootFilesystem: true`를 쓰면 애플리케이션이 파일을 써야 할 때 `emptyDir` 볼륨을 따로 마운트한다.
- `runAsUser`는 Dockerfile의 `USER`와 같은 UID로 맞춘다.
- probe 경로와 포트는 4장의 `/healthz`, `/readyz` 핸들러와 일치해야 한다.

---

## **7️⃣ client-go 기초**  
Go 애플리케이션 안에서 Kubernetes API를 호출하는 client-go 사용법을 알아보자.  
✅ **클러스터 안에서는 `rest.InClusterConfig`로 ServiceAccount 토큰을 읽어 API 서버에 접속한다.**  

```go
package main

import (
    "context"
    "fmt"
    "log"
    "os"
    "path/filepath"
    "time"

    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/client-go/kubernetes"
    "k8s.io/client-go/rest"
    "k8s.io/client-go/tools/clientcmd"
)

// 클러스터 안에서는 in-cluster 설정을, 밖에서는 kubeconfig를 사용한다
func buildConfig() (*rest.Config, error) {
    cfg, err := rest.InClusterConfig()
    if err == nil {
        return cfg, nil
    }

    home, err := os.UserHomeDir()
    if err != nil {
        return nil, err
    }
    return clientcmd.BuildConfigFromFlags("", filepath.Join(home, ".kube", "config"))
}

func main() {
    cfg, err := buildConfig()
    if err != nil {
        log.Fatalf("설정 생성 실패: %v", err)
    }

    clientset, err := kubernetes.NewForConfig(cfg)
    if err != nil {
        log.Fatalf("클라이언트 생성 실패: %v", err)
    }

    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    namespace := "default"
    pods, err := clientset.CoreV1().Pods(namespace).List(ctx, metav1.ListOptions{
        LabelSelector: "app=my-app",
    })
    if err != nil {
        log.Fatalf("파드 목록 조회 실패: %v", err)
    }

    for _, pod := range pods.Items {
        fmt.Printf("%s\t%s\n", pod.Name, pod.Status.Phase)
    }
}
```

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-app-pod-reader
subjects:
  - kind: ServiceAccount
    name: my-app
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

✅ **Tip:**
- `k8s.io/client-go`, `k8s.io/api`, `k8s.io/apimachinery`는 같은 마이너 버전으로 맞춘다.
- 모든 API 호출은 첫 번째 매개변수로 `context.Context`를 받으므로 타임아웃을 걸어 호출이 무한정 막히지 않게 한다.
- 파드에서 API를 호출하려면 Deployment의 `serviceAccountName`에 RBAC 권한이 있는 ServiceAccount를 지정한다. 권한이 없으면 `forbidden` 에러가 반환된다.
- 리소스 변화를 계속 지켜봐야 한다면 `List`를 반복 호출하지 말고 informer(`k8s.io/client-go/informers`)를 쓴다.

---

## **8️⃣ 정리**  
Go 애플리케이션을 컨테이너로 만들고 Kubernetes에 배포할 때 확인할 항목을 정리해 보자.  
✅ **작은 이미지, 명확한 헬스체크, graceful shutdown, 외부화된 설정이 Kubernetes에서 잘 동작하는 Go 서비스의 기본이다.**  

```text
[이미지]
- CGO_ENABLED=0 정적 바이너리
- 멀티스테이지 빌드 + distroless/static 또는 scratch
- root가 아닌 USER, exec 형식 ENTRYPOINT
- .dockerignore, go.mod/go.sum 먼저 복사, BuildKit 캐시 마운트
- -ldflags "-s -w -X main.version=..." 로 크기 축소와 버전 주입

[애플리케이션]
- /healthz(liveness), /readyz(readiness) 분리
- signal.NotifyContext + http.Server.Shutdown
- 설정은 환경 변수로 읽고 필수 값이 없으면 시작 시 종료
- 로그는 stdout/stderr

[Kubernetes]
- liveness/readiness probe
- resources requests/limits, GOMEMLIMIT
- securityContext (runAsNonRoot, readOnlyRootFilesystem, drop ALL)
- ConfigMap/Secret 분리, 최소 권한 RBAC
```

✅ **Tip:**
- 로컬에서는 `kind`나 `minikube`로 클러스터를 띄워 매니페스트를 먼저 검증한다.
- 이미지 태그는 `latest` 대신 버전이나 커밋 해시를 쓴다. 그래야 롤백 대상이 분명하다.
- 컨테이너 이미지는 `trivy` 같은 스캐너로 취약점을 확인한 뒤 배포한다.
