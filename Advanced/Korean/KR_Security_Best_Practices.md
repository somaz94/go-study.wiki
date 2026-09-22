### 📌 Go 애플리케이션 보안 모범 사례

---

## **1️⃣ 입력 유효성 검사 및 출력 이스케이프**  
사용자 입력을 안전하게 처리하는 방법을 알아보자.

```go
import (
    "database/sql"
    "fmt"
    "html/template"
    "net/http"
    "os/exec"
    "regexp"
    "strings"
    
    "github.com/go-playground/validator/v10"
    _ "github.com/lib/pq"
)

// 사용자 등록 요청 구조체
type RegisterRequest struct {
    Username  string `json:"username" validate:"required,alphanum,min=3,max=20"`
    Email     string `json:"email" validate:"required,email"`
    Password  string `json:"password" validate:"required,min=8,containsany=!@#$%^&*()"`
    Age       int    `json:"age" validate:"required,gte=18,lte=120"`
    ProfileID string `json:"profile_id" validate:"required,uuid"`
}

// 1. 구조체 태그를 사용한 유효성 검사
func validateStruct() {
    validate := validator.New()
    
    // 유효한 요청
    validRequest := RegisterRequest{
        Username:  "johndoe",
        Email:     "john@example.com",
        Password:  "secureP@ss123",
        Age:       25,
        ProfileID: "550e8400-e29b-41d4-a716-446655440000",
    }
    
    err := validate.Struct(validRequest)
    fmt.Println("유효한 요청:", err == nil)
    
    // 유효하지 않은 요청
    invalidRequest := RegisterRequest{
        Username:  "john doe", // 공백 포함 (alphanum 위반)
        Email:     "invalid-email",
        Password:  "short",    // 너무 짧음
        Age:       15,         // 18세 미만
        ProfileID: "invalid-uuid",
    }
    
    err = validate.Struct(invalidRequest)
    fmt.Println("유효하지 않은 요청:", err != nil)
    if err != nil {
        for _, err := range err.(validator.ValidationErrors) {
            fmt.Printf("필드: %s, 태그: %s, 값: %v\n", err.Field(), err.Tag(), err.Value())
        }
    }
}

// 2. 정규식을 사용한 유효성 검사
func validateWithRegex(input string) bool {
    // 알파벳, 숫자, 하이픈, 밑줄만 허용
    pattern := `^[a-zA-Z0-9\-_]+$`
    matched, _ := regexp.MatchString(pattern, input)
    return matched
}

// 3. SQL 인젝션 방지
func safeQueryExample(db *sql.DB, username string) {
    // 안전하지 않은 쿼리 (사용하지 말 것!)
    unsafeQuery := fmt.Sprintf("SELECT * FROM users WHERE username = '%s'", username)
    fmt.Println("안전하지 않은 쿼리:", unsafeQuery)
    
    // 안전한 쿼리 (매개변수화된 쿼리 사용)
    rows, err := db.Query("SELECT * FROM users WHERE username = $1", username)
    if err != nil {
        fmt.Println("쿼리 오류:", err)
        return
    }
    defer rows.Close()
    
    // 결과 처리
    // ...
}

// 4. XSS 방지
func renderTemplate(w http.ResponseWriter) {
    // 안전하지 않은 데이터
    unsafeData := "<script>alert('XSS 공격!');</script>"
    
    // 안전하지 않은 렌더링 (사용하지 말 것!)
    unsafeHTML := fmt.Sprintf("<div>%s</div>", unsafeData)
    fmt.Println("안전하지 않은 HTML:", unsafeHTML)
    
    // 안전한 렌더링 (html/template 사용)
    tmpl, err := template.New("example").Parse("<div>{{.}}</div>")
    if err != nil {
        fmt.Println("템플릿 파싱 오류:", err)
        return
    }
    
    // html/template은 자동으로 이스케이프 처리
    tmpl.Execute(w, unsafeData)
}

// 5. 명령어 인젝션 방지
func executeCommand(command string, args ...string) {
    // 안전하지 않은 방법 (사용하지 말 것!)
    unsafeCommand := command + " " + strings.Join(args, " ")
    fmt.Println("안전하지 않은 명령어:", unsafeCommand)
    
    // 안전한 방법 (exec.Command 사용)
    cmd := exec.Command(command, args...)
    output, err := cmd.CombinedOutput()
    if err != nil {
        fmt.Println("명령어 실행 오류:", err)
        return
    }
    
    fmt.Println("명령어 출력:", string(output))
}

func main() {
    // 유효성 검사 예제
    validateStruct()
    
    fmt.Println("\n정규식 유효성 검사:")
    fmt.Println("유효한 입력:", validateWithRegex("valid-input_123"))
    fmt.Println("유효하지 않은 입력:", validateWithRegex("invalid input!"))
    
    // 기타 예제는 실제 DB 연결 및 HTTP 요청이 필요하므로 생략
}
```

✅ **Tip:** 
- 모든 사용자 입력은 신뢰할 수 없으므로 항상 유효성을 검사해야 한다.
- 구조체 태그와 유효성 검사 라이브러리를 쓰면 검증 코드를 간단하게 작성할 수 있다.
- SQL 인젝션을 방지하기 위해 항상 매개변수화된 쿼리를 사용해야 한다.
- XSS를 방지하기 위해 `html/template` 패키지를 사용하여 출력을 이스케이프 처리해야 한다.
- 명령어 인젝션을 방지하기 위해 `exec.Command`를 사용하고 사용자 입력을 명령어와 분리해야 한다.

---

## **2️⃣ 인증 및 권한 부여**  
안전한 인증 및 권한 부여 시스템을 구현하는 방법을 알아보자.

```go
import (
    "crypto/rand"
    "crypto/subtle"
    "encoding/base64"
    "errors"
    "fmt"
    "net/http"
    "strings"
    "time"
    
    "github.com/golang-jwt/jwt/v5"
    "golang.org/x/crypto/argon2"
)

// 1. 비밀번호 해싱 (Argon2)
type PasswordConfig struct {
    Memory      uint32
    Iterations  uint32
    Parallelism uint8
    SaltLength  uint32
    KeyLength   uint32
}

func GeneratePasswordHash(password string) (string, error) {
    // 권장 설정
    config := &PasswordConfig{
        Memory:      64 * 1024, // 64MB
        Iterations:  3,
        Parallelism: 2,
        SaltLength:  16,
        KeyLength:   32,
    }
    
    // 솔트 생성
    salt := make([]byte, config.SaltLength)
    if _, err := rand.Read(salt); err != nil {
        return "", err
    }
    
    // Argon2id로 해싱
    hash := argon2.IDKey(
        []byte(password),
        salt,
        config.Iterations,
        config.Memory,
        config.Parallelism,
        config.KeyLength,
    )
    
    // 형식: $argon2id$v=19$m=65536,t=3,p=2$<salt>$<hash>
    encodedSalt := base64.RawStdEncoding.EncodeToString(salt)
    encodedHash := base64.RawStdEncoding.EncodeToString(hash)
    
    return fmt.Sprintf(
        "$argon2id$v=19$m=%d,t=%d,p=%d$%s$%s",
        config.Memory,
        config.Iterations,
        config.Parallelism,
        encodedSalt,
        encodedHash,
    ), nil
}

func VerifyPassword(password, encodedHash string) (bool, error) {
    // 해시 파싱
    parts := strings.Split(encodedHash, "$")
    if len(parts) != 6 {
        return false, errors.New("잘못된 해시 형식")
    }
    
    if parts[1] != "argon2id" {
        return false, errors.New("지원되지 않는 알고리즘")
    }
    
    // 매개변수 파싱
    var config PasswordConfig
    _, err := fmt.Sscanf(parts[3], "m=%d,t=%d,p=%d", &config.Memory, &config.Iterations, &config.Parallelism)
    if err != nil {
        return false, err
    }
    
    // 솔트 디코딩
    salt, err := base64.RawStdEncoding.DecodeString(parts[4])
    if err != nil {
        return false, err
    }
    config.SaltLength = uint32(len(salt))
    
    // 해시 디코딩
    hash, err := base64.RawStdEncoding.DecodeString(parts[5])
    if err != nil {
        return false, err
    }
    config.KeyLength = uint32(len(hash))
    
    // 비밀번호 검증
    newHash := argon2.IDKey(
        []byte(password),
        salt,
        config.Iterations,
        config.Memory,
        config.Parallelism,
        config.KeyLength,
    )
    
    // 상수 시간 비교로 타이밍 공격 방지
    return subtle.ConstantTimeCompare(hash, newHash) == 1, nil
}

// 2. JWT 인증
type Claims struct {
    UserID   int    `json:"user_id"`
    Username string `json:"username"`
    Role     string `json:"role"`
    jwt.RegisteredClaims
}

func GenerateJWT(userID int, username, role string, secret []byte) (string, error) {
    // 토큰 만료 시간 설정 (15분)
    expirationTime := time.Now().Add(15 * time.Minute)
    
    // 클레임 생성
    claims := &Claims{
        UserID:   userID,
        Username: username,
        Role:     role,
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(expirationTime),
            IssuedAt:  jwt.NewNumericDate(time.Now()),
            NotBefore: jwt.NewNumericDate(time.Now()),
            Issuer:    "my-app",
            Subject:   fmt.Sprintf("%d", userID),
            ID:        generateUUID(),
            Audience:  []string{"my-app-users"},
        },
    }
    
    // 토큰 생성
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    
    // 토큰 서명
    tokenString, err := token.SignedString(secret)
    if err != nil {
        return "", err
    }
    
    return tokenString, nil
}

func VerifyJWT(tokenString string, secret []byte) (*Claims, error) {
    // 클레임 파싱
    claims := &Claims{}
    
    // 토큰 파싱 및 검증
    token, err := jwt.ParseWithClaims(tokenString, claims, func(token *jwt.Token) (interface{}, error) {
        // 서명 알고리즘 확인
        if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
            return nil, fmt.Errorf("예상치 못한 서명 방법: %v", token.Header["alg"])
        }
        
        return secret, nil
    })
    
    if err != nil {
        return nil, err
    }
    
    if !token.Valid {
        return nil, errors.New("유효하지 않은 토큰")
    }
    
    return claims, nil
}

// 토큰 ID(jti)용 랜덤 식별자 생성
func generateUUID() string {
    b := make([]byte, 16)
    rand.Read(b)
    return fmt.Sprintf("%x-%x-%x-%x-%x", b[0:4], b[4:6], b[6:8], b[8:10], b[10:])
}

// 3. CSRF 방지
func generateCSRFToken() (string, error) {
    // 랜덤 토큰 생성
    bytes := make([]byte, 32)
    if _, err := rand.Read(bytes); err != nil {
        return "", err
    }
    
    return base64.StdEncoding.EncodeToString(bytes), nil
}

func setCSRFCookie(w http.ResponseWriter) (string, error) {
    token, err := generateCSRFToken()
    if err != nil {
        return "", err
    }
    
    // 보안 쿠키 설정
    cookie := http.Cookie{
        Name:     "csrf_token",
        Value:    token,
        Path:     "/",
        HttpOnly: true,
        Secure:   true,
        SameSite: http.SameSiteStrictMode,
        MaxAge:   3600, // 1시간
    }
    
    http.SetCookie(w, &cookie)
    return token, nil
}

func CSRFMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // GET, HEAD, OPTIONS, TRACE 요청은 CSRF 검사 제외
        if r.Method == http.MethodGet || r.Method == http.MethodHead ||
           r.Method == http.MethodOptions || r.Method == http.MethodTrace {
            next.ServeHTTP(w, r)
            return
        }
        
        // 쿠키에서 CSRF 토큰 가져오기
        cookie, err := r.Cookie("csrf_token")
        if err != nil {
            http.Error(w, "CSRF 쿠키 없음", http.StatusForbidden)
            return
        }
        
        // 요청 헤더에서 CSRF 토큰 가져오기
        requestToken := r.Header.Get("X-CSRF-Token")
        if requestToken == "" {
            http.Error(w, "CSRF 토큰 없음", http.StatusForbidden)
            return
        }
        
        // 토큰 비교 (상수 시간 비교)
        if subtle.ConstantTimeCompare([]byte(cookie.Value), []byte(requestToken)) != 1 {
            http.Error(w, "CSRF 토큰 불일치", http.StatusForbidden)
            return
        }
        
        // 토큰이 유효하면 다음 핸들러 호출
        next.ServeHTTP(w, r)
    })
}

// 4. 역할 기반 접근 제어 (RBAC)
type Permission string

const (
    PermReadUser   Permission = "read:user"
    PermCreateUser Permission = "create:user"
    PermUpdateUser Permission = "update:user"
    PermDeleteUser Permission = "delete:user"
    PermReadAdmin  Permission = "read:admin"
    PermCreateAdmin Permission = "create:admin"
)

var rolePermissions = map[string][]Permission{
    "guest": {
        PermReadUser,
    },
    "user": {
        PermReadUser,
        PermUpdateUser,
    },
    "admin": {
        PermReadUser,
        PermCreateUser,
        PermUpdateUser,
        PermDeleteUser,
        PermReadAdmin,
    },
    "superadmin": {
        PermReadUser,
        PermCreateUser,
        PermUpdateUser,
        PermDeleteUser,
        PermReadAdmin,
        PermCreateAdmin,
    },
}

func hasPermission(role string, requiredPermission Permission) bool {
    permissions, exists := rolePermissions[role]
    if !exists {
        return false
    }
    
    for _, permission := range permissions {
        if permission == requiredPermission {
            return true
        }
    }
    
    return false
}

func RequirePermission(permission Permission) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // JWT에서 사용자 역할 가져오기
            claims, ok := r.Context().Value("claims").(*Claims)
            if !ok {
                http.Error(w, "인증되지 않음", http.StatusUnauthorized)
                return
            }
            
            // 권한 확인
            if !hasPermission(claims.Role, permission) {
                http.Error(w, "권한 없음", http.StatusForbidden)
                return
            }
            
            // 권한이 있으면 다음 핸들러 호출
            next.ServeHTTP(w, r)
        })
    }
}

// 예제 핸들러
func getUserHandler(w http.ResponseWriter, r *http.Request) {
    // 사용자 정보 조회 로직
    fmt.Fprintln(w, "사용자 정보 조회 성공")
}

func createUserHandler(w http.ResponseWriter, r *http.Request) {
    // 사용자 생성 로직
    fmt.Fprintln(w, "사용자 생성 성공")
}

func main() {
    // 비밀번호 해싱 예제
    password := "secure-password123"
    hashedPassword, _ := GeneratePasswordHash(password)
    fmt.Println("해시된 비밀번호:", hashedPassword)
    
    isValid, _ := VerifyPassword(password, hashedPassword)
    fmt.Println("비밀번호 검증:", isValid)
    
    // JWT 예제
    secret := []byte("my-secret-key")
    token, _ := GenerateJWT(123, "johndoe", "admin", secret)
    fmt.Println("JWT 토큰:", token)
    
    claims, _ := VerifyJWT(token, secret)
    fmt.Printf("검증된 클레임: ID=%d, 사용자=%s, 역할=%s\n", claims.UserID, claims.Username, claims.Role)
    
    // 라우터 설정 예제
    mux := http.NewServeMux()
    
    // CSRF 미들웨어 적용
    csrfProtected := CSRFMiddleware(mux)
    
    // 권한 기반 라우트 설정
    mux.Handle("/api/users", RequirePermission(PermReadUser)(http.HandlerFunc(getUserHandler)))
    mux.Handle("/api/users/create", RequirePermission(PermCreateUser)(http.HandlerFunc(createUserHandler)))
    
    // 서버 시작
    fmt.Println("서버 시작: http://localhost:8080")
    // http.ListenAndServe(":8080", csrfProtected)
    _ = csrfProtected // 실제 서버 실행 시 위 주석을 해제
}
```

✅ **Tip:** 
- 비밀번호는 항상 해싱하여 저장하고, 최신 알고리즘(Argon2, bcrypt)을 사용해야 한다.
- JWT는 짧은 만료 시간을 설정하고, 중요한 작업에는 재인증을 요구하는 것이 좋다.
- CSRF 토큰은 모든 상태 변경 요청에 포함되어야 하며, 서버에서 검증해야 한다.
- 역할 기반 접근 제어를 구현하여 사용자 권한을 세밀하게 관리할 수 있다.
- 인증과 권한 부여는 별개의 개념으로, 둘 다 올바르게 구현해야 한다.

---

## **3️⃣ 안전한 통신**  
TLS/HTTPS 및 API 보안을 구현하는 방법을 알아보자.

```go
import (
    "crypto/tls"
    "fmt"
    "log"
    "net/http"
    "strings"
    "sync"
    "time"
)

// 1. HTTPS 서버 설정
func setupHTTPSServer() {
    // 핸들러 등록
    mux := http.NewServeMux()
    mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "안전한 HTTPS 서버에 오신 것을 환영합니다!")
    })
    
    // TLS 구성
    tlsConfig := &tls.Config{
        MinVersion: tls.VersionTLS12,
        CurvePreferences: []tls.CurveID{
            tls.CurveP256,
            tls.X25519,
        },
        PreferServerCipherSuites: true,
        CipherSuites: []uint16{
            tls.TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,
            tls.TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,
            tls.TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305,
            tls.TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305,
            tls.TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,
            tls.TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,
        },
    }
    
    // 서버 설정
    server := &http.Server{
        Addr:         ":8443",
        Handler:      mux,
        TLSConfig:    tlsConfig,
        ReadTimeout:  5 * time.Second,
        WriteTimeout: 10 * time.Second,
        IdleTimeout:  120 * time.Second,
    }
    
    // HTTPS 서버 시작
    log.Println("HTTPS 서버 시작: https://localhost:8443")
    log.Fatal(server.ListenAndServeTLS("server.crt", "server.key"))
}

// 2. 보안 헤더 미들웨어
func securityHeadersMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // 보안 관련 HTTP 헤더 설정
        
        // XSS 방지
        w.Header().Set("X-XSS-Protection", "1; mode=block")
        
        // 클릭재킹 방지
        w.Header().Set("X-Frame-Options", "DENY")
        
        // MIME 스니핑 방지
        w.Header().Set("X-Content-Type-Options", "nosniff")
        
        // HSTS (HTTP Strict Transport Security)
        w.Header().Set("Strict-Transport-Security", "max-age=31536000; includeSubDomains; preload")
        
        // 콘텐츠 보안 정책 (CSP)
        w.Header().Set("Content-Security-Policy", "default-src 'self'; script-src 'self'; object-src 'none'; img-src 'self'; style-src 'self';")
        
        // 참조자 정책
        w.Header().Set("Referrer-Policy", "strict-origin-when-cross-origin")
        
        // 권한 정책
        w.Header().Set("Permissions-Policy", "camera=(), microphone=(), geolocation=(), payment=()")
        
        // 다음 핸들러 호출
        next.ServeHTTP(w, r)
    })
}

// 3. 안전한 HTTP 클라이언트
func secureHTTPClient() *http.Client {
    // TLS 구성
    tlsConfig := &tls.Config{
        MinVersion: tls.VersionTLS12,
        CurvePreferences: []tls.CurveID{
            tls.CurveP256,
            tls.X25519,
        },
        CipherSuites: []uint16{
            tls.TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,
            tls.TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,
            tls.TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305,
            tls.TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305,
            tls.TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,
            tls.TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,
        },
    }
    
    // 전송 설정
    transport := &http.Transport{
        TLSClientConfig:    tlsConfig,
        DisableCompression: false,
        ForceAttemptHTTP2:  true,
        MaxIdleConns:       100,
        IdleConnTimeout:    90 * time.Second,
        TLSHandshakeTimeout: 10 * time.Second,
    }
    
    // HTTP 클라이언트 설정
    client := &http.Client{
        Transport: transport,
        Timeout:   30 * time.Second,
    }
    
    return client
}

// 4. API 속도 제한 미들웨어
type RateLimiter struct {
    tokens      map[string]int
    lastRequest map[string]time.Time
    rate        int           // 초당 허용 요청 수
    burst       int           // 최대 버스트 크기
    mu          sync.Mutex
}

func NewRateLimiter(rate, burst int) *RateLimiter {
    return &RateLimiter{
        tokens:      make(map[string]int),
        lastRequest: make(map[string]time.Time),
        rate:        rate,
        burst:       burst,
    }
}

func (rl *RateLimiter) Allow(ip string) bool {
    rl.mu.Lock()
    defer rl.mu.Unlock()
    
    now := time.Now()
    
    // 첫 요청이면 토큰 초기화
    if _, exists := rl.lastRequest[ip]; !exists {
        rl.tokens[ip] = rl.burst
        rl.lastRequest[ip] = now
        rl.tokens[ip]--
        return true
    }
    
    // 마지막 요청 이후 경과 시간
    elapsed := now.Sub(rl.lastRequest[ip])
    rl.lastRequest[ip] = now
    
    // 토큰 보충 (경과 시간에 비례)
    newTokens := float64(elapsed.Nanoseconds()) * float64(rl.rate) / 1e9
    rl.tokens[ip] = min(rl.burst, rl.tokens[ip]+int(newTokens))
    
    // 토큰이 있으면 요청 허용
    if rl.tokens[ip] > 0 {
        rl.tokens[ip]--
        return true
    }
    
    return false
}

func RateLimitMiddleware(limiter *RateLimiter) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // 클라이언트 IP 가져오기
            ip := r.RemoteAddr
            
            // X-Forwarded-For 헤더가 있으면 사용
            if forwardedFor := r.Header.Get("X-Forwarded-For"); forwardedFor != "" {
                ips := strings.Split(forwardedFor, ",")
                ip = strings.TrimSpace(ips[0])
            }
            
            // 속도 제한 확인
            if !limiter.Allow(ip) {
                w.Header().Set("Retry-After", "60")
                http.Error(w, "속도 제한 초과", http.StatusTooManyRequests)
                return
            }
            
            // 다음 핸들러 호출
            next.ServeHTTP(w, r)
        })
    }
}

func main() {
    // 보안 헤더 미들웨어 적용
    mux := http.NewServeMux()
    handler := securityHeadersMiddleware(mux)
    
    // 속도 제한 미들웨어 적용 (초당 10개 요청, 최대 버스트 20)
    limiter := NewRateLimiter(10, 20)
    handler = RateLimitMiddleware(limiter)(handler)
    
    // 라우트 설정
    mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "안전한 API에 오신 것을 환영합니다!")
    })
    
    // 서버 시작
    log.Println("서버 시작: http://localhost:8080")
    // http.ListenAndServe(":8080", handler)
    
    // 안전한 HTTP 클라이언트 사용 예제
    client := secureHTTPClient()
    resp, err := client.Get("https://example.com")
    if err != nil {
        log.Println("요청 오류:", err)
        return
    }
    defer resp.Body.Close()
    
    log.Println("응답 상태:", resp.Status)
}
```

✅ **Tip:** 
- HTTPS는 모든 프로덕션 환경에서 필수적이며, TLS 1.2 이상을 사용해야 한다.
- 보안 헤더는 XSS, 클릭재킹 등 다양한 공격을 방지하는 데 도움이 된다.
- 속도 제한은 DoS 공격의 영향을 줄이고 API 남용을 막는다.
- 외부 API를 호출할 때는 HTTP 클라이언트도 안전하게 구성해야 한다.
- 모든 API 엔드포인트에 적절한 인증 및 권한 부여를 적용해야 한다.