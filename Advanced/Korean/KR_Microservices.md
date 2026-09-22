### 📌 Go 마이크로서비스 아키텍처

---

## **1️⃣ 마이크로서비스 개요**  
마이크로서비스는 하나의 큰 애플리케이션을 작고 독립적인 서비스들로 분리하여 개발하는 아키텍처 스타일이다.

```go
// 마이크로서비스 아키텍처의 주요 특징
/*
1. 서비스 분리: 각 서비스는 특정 비즈니스 기능에 집중
2. 독립적 배포: 각 서비스는 독립적으로 배포 가능
3. 분산 데이터 관리: 각 서비스는 자체 데이터베이스를 가질 수 있음
4. API 통신: 서비스 간 통신은 API를 통해 이루어짐
5. 확장성: 필요한 서비스만 독립적으로 확장 가능
6. 장애 격리: 한 서비스의 장애가 전체 시스템에 영향을 미치지 않음
7. 기술 다양성: 각 서비스는 다른 기술 스택을 사용할 수 있음
*/

// 마이크로서비스 예제 구조
/*
사용자 서비스 (User Service)
├── 사용자 등록, 인증, 프로필 관리
├── 데이터베이스: PostgreSQL
└── API: REST

상품 서비스 (Product Service)
├── 상품 목록, 상세 정보, 재고 관리
├── 데이터베이스: MongoDB
└── API: gRPC

주문 서비스 (Order Service)
├── 주문 생성, 결제, 배송 상태 관리
├── 데이터베이스: MySQL
└── API: REST

알림 서비스 (Notification Service)
├── 이메일, SMS, 푸시 알림 발송
├── 메시지 큐: RabbitMQ
└── API: 메시지 구독

API 게이트웨이
├── 요청 라우팅, 인증, 속도 제한
└── 클라이언트 애플리케이션과의 단일 접점
*/
```

✅ **Tip:** 
- 마이크로서비스는 복잡한 대규모 애플리케이션에 적합하다.
- 각 서비스는 단일 책임 원칙을 따르는 것이 좋다.
- 서비스 간 통신은 동기식(REST, gRPC) 또는 비동기식(메시지 큐)으로 구현할 수 있다.
- 서비스 경계를 정의할 때는 비즈니스 도메인을 기준으로 하는 것이 좋다.
- 모든 애플리케이션이 마이크로서비스에 적합한 것은 아니다.

---

## **2️⃣ Go로 마이크로서비스 구현하기**  
Go는 가볍고 빠른 실행 속도, 동시성 지원 등의 특징으로 마이크로서비스 개발에 적합하다.

```go
// 사용자 서비스 예제
package main

import (
    "encoding/json"
    "log"
    "net/http"
    
    "github.com/gorilla/mux"
    "gorm.io/gorm"
)

// 사용자 모델
type User struct {
    ID       uint   `json:"id" gorm:"primaryKey"`
    Username string `json:"username" gorm:"unique"`
    Email    string `json:"email" gorm:"unique"`
    Password string `json:"-"` // JSON 응답에서 제외
}

// 사용자 서비스
type UserService struct {
    DB *gorm.DB
}

// 사용자 생성 핸들러
func (s *UserService) CreateUser(w http.ResponseWriter, r *http.Request) {
    var user User
    if err := json.NewDecoder(r.Body).Decode(&user); err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
    
    // 비밀번호 해싱 (실제 구현에서는 bcrypt 등 사용)
    // user.Password = hashPassword(user.Password)
    
    // 데이터베이스에 저장
    if err := s.DB.Create(&user).Error; err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    // 응답
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)
    json.NewEncoder(w).Encode(user)
    
    // 이벤트 발행 (다른 서비스에 알림)
    publishUserCreatedEvent(user)
}

// 사용자 조회 핸들러
func (s *UserService) GetUser(w http.ResponseWriter, r *http.Request) {
    vars := mux.Vars(r)
    id := vars["id"]
    
    var user User
    if err := s.DB.First(&user, id).Error; err != nil {
        http.Error(w, "사용자를 찾을 수 없습니다", http.StatusNotFound)
        return
    }
    
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(user)
}

// 이벤트 발행 함수 (실제 구현에서는 메시지 큐 사용)
func publishUserCreatedEvent(user User) {
    // RabbitMQ, Kafka 등을 사용하여 이벤트 발행
    log.Printf("사용자 생성 이벤트 발행: %s", user.Username)
}

func main() {
    // 데이터베이스 연결 설정
    // db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
    // if err != nil {
    //     log.Fatalf("데이터베이스 연결 실패: %v", err)
    // }
    
    // 서비스 초기화
    userService := &UserService{
        // DB: db,
    }
    
    // 라우터 설정
    r := mux.NewRouter()
    r.HandleFunc("/users", userService.CreateUser).Methods("POST")
    r.HandleFunc("/users/{id}", userService.GetUser).Methods("GET")
    
    // 서버 시작
    log.Println("사용자 서비스 시작: http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", r))
}
```

✅ **Tip:** 
- 각 마이크로서비스는 독립적인 Go 애플리케이션으로 구현한다.
- 서비스 간 통신은 HTTP/REST, gRPC, 메시지 큐 등을 사용할 수 있다.
- 각 서비스는 자체 데이터베이스를 가질 수 있으며, 필요에 따라 다른 데이터베이스 기술을 선택할 수 있다.
- 서비스 간 통신을 이벤트 기반으로 구성하면 서비스 사이의 결합이 느슨해진다.

---

## **3️⃣ API 게이트웨이 구현**  
API 게이트웨이는 클라이언트와 마이크로서비스 사이의 단일 진입점 역할을 한다.

```go
package main

import (
    "log"
    "net/http"
    "net/http/httputil"
    "net/url"
    "strings"
    "time"
    
    "github.com/gorilla/mux"
)

// 서비스 정보
type Service struct {
    Name     string
    URL      string
    Proxy    *httputil.ReverseProxy
    Attempts int
}

// API 게이트웨이
type APIGateway struct {
    services map[string]*Service
    router   *mux.Router
}

// 새 API 게이트웨이 생성
func NewAPIGateway() *APIGateway {
    return &APIGateway{
        services: make(map[string]*Service),
        router:   mux.NewRouter(),
    }
}

// 서비스 등록
func (g *APIGateway) RegisterService(name, baseURL string, paths []string) {
    serviceURL, err := url.Parse(baseURL)
    if err != nil {
        log.Fatalf("잘못된 서비스 URL: %s", baseURL)
    }
    
    // 리버스 프록시 생성
    proxy := httputil.NewSingleHostReverseProxy(serviceURL)
    
    // 오류 처리 설정
    proxy.ErrorHandler = func(w http.ResponseWriter, r *http.Request, err error) {
        log.Printf("프록시 오류: %v", err)
        
        service := g.services[name]
        service.Attempts++
        
        if service.Attempts < 3 {
            // 재시도
            log.Printf("서비스 %s에 대한 요청 재시도 (%d/3)", name, service.Attempts)
            time.Sleep(100 * time.Millisecond)
            proxy.ServeHTTP(w, r)
            return
        }
        
        // 최대 재시도 횟수 초과
        http.Error(w, "서비스를 사용할 수 없습니다", http.StatusServiceUnavailable)
    }
    
    // 서비스 등록
    g.services[name] = &Service{
        Name:     name,
        URL:      baseURL,
        Proxy:    proxy,
        Attempts: 0,
    }
    
    // 경로 등록
    for _, path := range paths {
        routePath := "/" + name + path
        g.router.HandleFunc(routePath, g.handleRequest(name)).Methods("GET", "POST", "PUT", "DELETE")
        log.Printf("경로 등록: %s -> %s", routePath, baseURL+path)
    }
}

// 요청 처리 핸들러
func (g *APIGateway) handleRequest(serviceName string) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        service := g.services[serviceName]
        
        // 요청 경로 수정
        path := strings.TrimPrefix(r.URL.Path, "/"+serviceName)
        r.URL.Path = path
        
        // 인증 확인 (실제 구현에서는 JWT 등 사용)
        // if !authenticate(r) {
        //     http.Error(w, "인증 실패", http.StatusUnauthorized)
        //     return
        // }
        
        // 요청 로깅
        log.Printf("요청: %s %s -> %s", r.Method, r.URL.Path, service.URL+path)
        
        // 재시도 카운터 초기화
        service.Attempts = 0
        
        // 프록시 요청 전달
        service.Proxy.ServeHTTP(w, r)
    }
}

// 인증 미들웨어 (실제 구현에서는 JWT 등 사용)
func authenticate(r *http.Request) bool {
    // 토큰 확인 로직
    return true
}

func main() {
    // API 게이트웨이 생성
    gateway := NewAPIGateway()
    
    // 서비스 등록
    gateway.RegisterService("users", "http://localhost:8081", []string{
        "/",
        "/{id}",
        "/register",
        "/login",
    })
    
    gateway.RegisterService("products", "http://localhost:8082", []string{
        "/",
        "/{id}",
        "/search",
        "/categories",
    })
    
    gateway.RegisterService("orders", "http://localhost:8083", []string{
        "/",
        "/{id}",
        "/user/{userId}",
        "/checkout",
    })
    
    // 서버 시작
    log.Println("API 게이트웨이 시작: http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", gateway.router))
}
```

✅ **Tip:** 
- API 게이트웨이는 요청 라우팅, 인증, 로드 밸런싱, 속도 제한 등의 기능을 제공한다.
- 리버스 프록시를 사용하여 클라이언트 요청을 적절한 마이크로서비스로 전달한다.
- 서비스 디스커버리와 함께 사용하면 동적으로 서비스를 등록하고 발견할 수 있다.
- 에러 처리와 재시도 메커니즘을 구현하여 시스템 안정성을 높일 수 있다.
- API 게이트웨이 자체가 단일 장애 지점이 될 수 있으므로 고가용성 설계가 필요하다.

---

## **4️⃣ 서비스 디스커버리 구현**  
서비스 디스커버리는 마이크로서비스의 위치를 동적으로 찾는 메커니즘이다.

```go
package main

import (
    "encoding/json"
    "fmt"
    "log"
    "net/http"
    "sync"
    "time"
)

// 서비스 인스턴스 정보
type ServiceInstance struct {
    ID        string    `json:"id"`
    Name      string    `json:"name"`
    URL       string    `json:"url"`
    Status    string    `json:"status"`
    Metadata  map[string]string `json:"metadata"`
    LastHeartbeat time.Time `json:"lastHeartbeat"`
}

// 서비스 레지스트리
type ServiceRegistry struct {
    instances map[string]map[string]*ServiceInstance  // name -> id -> instance
    mutex     sync.RWMutex
}

// 새 서비스 레지스트리 생성
func NewServiceRegistry() *ServiceRegistry {
    registry := &ServiceRegistry{
        instances: make(map[string]map[string]*ServiceInstance),
    }
    
    // 비활성 인스턴스 정리 고루틴 시작
    go registry.cleanupInactiveInstances()
    
    return registry
}

// 서비스 등록
func (r *ServiceRegistry) RegisterInstance(instance *ServiceInstance) {
    r.mutex.Lock()
    defer r.mutex.Unlock()
    
    // 서비스 맵 초기화
    if _, ok := r.instances[instance.Name]; !ok {
        r.instances[instance.Name] = make(map[string]*ServiceInstance)
    }
    
    // 인스턴스 등록
    instance.Status = "UP"
    instance.LastHeartbeat = time.Now()
    r.instances[instance.Name][instance.ID] = instance
    
    log.Printf("서비스 등록: %s (ID: %s, URL: %s)", instance.Name, instance.ID, instance.URL)
}

// 서비스 해제
func (r *ServiceRegistry) DeregisterInstance(name, id string) {
    r.mutex.Lock()
    defer r.mutex.Unlock()
    
    if instances, ok := r.instances[name]; ok {
        if _, ok := instances[id]; ok {
            delete(instances, id)
            log.Printf("서비스 해제: %s (ID: %s)", name, id)
        }
        
        // 서비스에 인스턴스가 없으면 서비스 맵 삭제
        if len(instances) == 0 {
            delete(r.instances, name)
        }
    }
}

// 하트비트 업데이트
func (r *ServiceRegistry) Heartbeat(name, id string) {
    r.mutex.Lock()
    defer r.mutex.Unlock()
    
    if instances, ok := r.instances[name]; ok {
        if instance, ok := instances[id]; ok {
            instance.LastHeartbeat = time.Now()
            instance.Status = "UP"
            log.Printf("하트비트 수신: %s (ID: %s)", name, id)
        }
    }
}

// 서비스 인스턴스 조회
func (r *ServiceRegistry) GetInstances(name string) []*ServiceInstance {
    r.mutex.RLock()
    defer r.mutex.RUnlock()
    
    var result []*ServiceInstance
    
    if instances, ok := r.instances[name]; ok {
        for _, instance := range instances {
            if instance.Status == "UP" {
                result = append(result, instance)
            }
        }
    }
    
    return result
}

// 모든 서비스 조회
func (r *ServiceRegistry) GetAllServices() map[string]int {
    r.mutex.RLock()
    defer r.mutex.RUnlock()
    
    result := make(map[string]int)
    
    for name, instances := range r.instances {
        count := 0
        for _, instance := range instances {
            if instance.Status == "UP" {
                count++
            }
        }
        result[name] = count
    }
    
    return result
}

// 비활성 인스턴스 정리
func (r *ServiceRegistry) cleanupInactiveInstances() {
    for {
        time.Sleep(30 * time.Second)
        
        r.mutex.Lock()
        
        now := time.Now()
        timeout := 60 * time.Second
        
        for name, instances := range r.instances {
            for id, instance := range instances {
                if now.Sub(instance.LastHeartbeat) > timeout {
                    log.Printf("비활성 인스턴스 제거: %s (ID: %s)", name, id)
                    delete(instances, id)
                }
            }
            
            // 서비스에 인스턴스가 없으면 서비스 맵 삭제
            if len(instances) == 0 {
                delete(r.instances, name)
            }
        }
        
        r.mutex.Unlock()
    }
}

// HTTP 핸들러
func main() {
    registry := NewServiceRegistry()
    
    // 라우터 설정
    http.HandleFunc("/register", func(w http.ResponseWriter, r *http.Request) {
        if r.Method != http.MethodPost {
            http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
            return
        }
        
        var instance ServiceInstance
        if err := json.NewDecoder(r.Body).Decode(&instance); err != nil {
            http.Error(w, err.Error(), http.StatusBadRequest)
            return
        }
        
        registry.RegisterInstance(&instance)
        
        w.WriteHeader(http.StatusCreated)
        fmt.Fprintf(w, "Service registered successfully")
    })
    
    http.HandleFunc("/deregister", func(w http.ResponseWriter, r *http.Request) {
        if r.Method != http.MethodPost {
            http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
            return
        }
        
        name := r.URL.Query().Get("name")
        id := r.URL.Query().Get("id")
        
        if name == "" || id == "" {
            http.Error(w, "Missing name or id parameter", http.StatusBadRequest)
            return
        }
        
        registry.DeregisterInstance(name, id)
        
        w.WriteHeader(http.StatusOK)
        fmt.Fprintf(w, "Service deregistered successfully")
    })
    
    http.HandleFunc("/heartbeat", func(w http.ResponseWriter, r *http.Request) {
        if r.Method != http.MethodPost {
            http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
            return
        }
        
        name := r.URL.Query().Get("name")
        id := r.URL.Query().Get("id")
        
        if name == "" || id == "" {
            http.Error(w, "Missing name or id parameter", http.StatusBadRequest)
            return
        }
        
        registry.Heartbeat(name, id)
        
        w.WriteHeader(http.StatusOK)
        fmt.Fprintf(w, "Heartbeat received")
    })
    
    http.HandleFunc("/services", func(w http.ResponseWriter, r *http.Request) {
        if r.Method != http.MethodGet {
            http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
            return
        }
        
        name := r.URL.Query().Get("name")
        
        w.Header().Set("Content-Type", "application/json")
        
        if name != "" {
            // 특정 서비스 인스턴스 조회
            instances := registry.GetInstances(name)
            json.NewEncoder(w).Encode(instances)
        } else {
            // 모든 서비스 조회
            services := registry.GetAllServices()
            json.NewEncoder(w).Encode(services)
        }
    })
    
    // 서버 시작
    log.Println("서비스 레지스트리 시작: http://localhost:8761")
    log.Fatal(http.ListenAndServe(":8761", nil))
}
```

✅ **Tip:** 
- 서비스 레지스트리는 서비스 디스커버리의 핵심 구성 요소이다.
- 각 서비스 인스턴스는 시작 시 레지스트리에 등록하고 종료 시 해제해야 한다.
- 하트비트 메커니즘을 통해 서비스 인스턴스의 상태를 모니터링할 수 있다.
- 비활성 인스턴스를 주기적으로 정리하여 레지스트리의 정확성을 유지한다.
- 실제 환경에서는 Consul, etcd, ZooKeeper 등의 도구를 사용하는 것이 좋다.

---

## **5️⃣ 서킷 브레이커 패턴**  
서킷 브레이커는 장애가 발생한 서비스에 대한 요청을 차단하여 시스템 전체의 안정성을 유지하는 패턴이다.

```go
package main

import (
    "errors"
    "fmt"
    "log"
    "net/http"
    "sync"
    "time"
)

// 서킷 브레이커 상태
const (
    StateClosed = iota  // 정상 작동
    StateOpen           // 차단 상태
    StateHalfOpen       // 테스트 상태
)

// 서킷 브레이커 구성
type CircuitBreakerConfig struct {
    Timeout          time.Duration // 차단 시간
    FailureThreshold int           // 실패 임계값
    SuccessThreshold int           // 성공 임계값 (반열림 상태에서)
}

// 서킷 브레이커
type CircuitBreaker struct {
    name              string
    state             int
    failureCount      int
    successCount      int
    lastStateChange   time.Time
    mutex             sync.RWMutex
    config            CircuitBreakerConfig
}

// 새 서킷 브레이커 생성
func NewCircuitBreaker(name string, config CircuitBreakerConfig) *CircuitBreaker {
    return &CircuitBreaker{
        name:            name,
        state:           StateClosed,
        lastStateChange: time.Now(),
        config:          config,
    }
}

// 실행 함수
func (cb *CircuitBreaker) Execute(fn func() error) error {
    cb.mutex.RLock()
    state := cb.state
    cb.mutex.RUnlock()
    
    // 열림 상태 확인
    if state == StateOpen {
        if time.Since(cb.lastStateChange) > cb.config.Timeout {
            // 타임아웃 경과, 반열림 상태로 전환
            cb.mutex.Lock()
            cb.state = StateHalfOpen
            cb.lastStateChange = time.Now()
            cb.mutex.Unlock()
            log.Printf("[%s] 서킷 브레이커: 열림 -> 반열림", cb.name)
        } else {
            // 여전히 열림 상태, 요청 차단
            return errors.New("서킷 브레이커가 열려 있습니다")
        }
    }
    
    // 함수 실행
    err := fn()
    
    cb.mutex.Lock()
    defer cb.mutex.Unlock()
    
    if err != nil {
        // 실패 처리
        cb.failureCount++
        cb.successCount = 0
        
        log.Printf("[%s] 서킷 브레이커: 실패 (count: %d)", cb.name, cb.failureCount)
        
        if (cb.state == StateClosed && cb.failureCount >= cb.config.FailureThreshold) ||
           (cb.state == StateHalfOpen) {
            // 실패 횟수가 임계값에 도달했거나 반열림 상태에서 실패, 열림 상태로 전환
            cb.state = StateOpen
            cb.lastStateChange = time.Now()
            log.Printf("[%s] 서킷 브레이커: -> 열림", cb.name)
        }
    } else {
        // 성공 처리
        cb.successCount++
        cb.failureCount = 0
        
        log.Printf("[%s] 서킷 브레이커: 성공 (count: %d)", cb.name, cb.successCount)
        
        if cb.state == StateHalfOpen && cb.successCount >= cb.config.SuccessThreshold {
            // 성공 횟수가 임계값에 도달, 닫힘 상태로 전환
            cb.state = StateClosed
            cb.lastStateChange = time.Now()
            log.Printf("[%s] 서킷 브레이커: 반열림 -> 닫힘", cb.name)
        }
    }
    
    return err
}

// 상태 조회
func (cb *CircuitBreaker) GetState() int {
    cb.mutex.RLock()
    defer cb.mutex.RUnlock()
    return cb.state
}

// 상태 문자열 반환
func (cb *CircuitBreaker) GetStateString() string {
    cb.mutex.RLock()
    defer cb.mutex.RUnlock()
    
    switch cb.state {
    case StateClosed:
        return "닫힘 (정상)"
    case StateOpen:
        return "열림 (차단)"
    case StateHalfOpen:
        return "반열림 (테스트)"
    default:
        return "알 수 없음"
    }
}

// HTTP 클라이언트 예제
func exampleHttpClient() {
    // 서킷 브레이커 생성
    cb := NewCircuitBreaker("HTTP-Client", CircuitBreakerConfig{
        Timeout:          30 * time.Second,
        FailureThreshold: 3,
        SuccessThreshold: 2,
    })
    
    // HTTP 요청 함수
    makeRequest := func(url string) error {
        return cb.Execute(func() error {
            resp, err := http.Get(url)
            if err != nil {
                return err
            }
            defer resp.Body.Close()
            
            if resp.StatusCode >= 500 {
                return fmt.Errorf("서버 오류: %d", resp.StatusCode)
            }
            
            return nil
        })
    }
    
    // 요청 실행
    urls := []string{
        "https://example.com",
        "https://nonexistent-service.example.com", // 실패할 가능성이 높은 URL
    }
    
    for i := 0; i < 10; i++ {
        url := urls[i%len(urls)]
        
        err := makeRequest(url)
        if err != nil {
            log.Printf("요청 실패: %v (상태: %s)", err, cb.GetStateString())
        } else {
            log.Printf("요청 성공 (상태: %s)", cb.GetStateString())
        }
        
        time.Sleep(1 * time.Second)
    }
}

func main() {
    exampleHttpClient()
}
```

✅ **Tip:** 
- 서킷 브레이커는 장애 전파를 방지하고 시스템 안정성을 향상시킨다.
- 세 가지 상태(닫힘, 열림, 반열림)를 통해 장애 복구를 관리한다.
- 실패 횟수가 임계값에 도달하면 서킷이 열리고 모든 요청이 즉시 실패한다.
- 타임아웃 후 반열림 상태에서 요청을 다시 통과시켜 서비스 복구 여부를 테스트한다. 이 예제는 반열림 상태의 요청을 모두 통과시키지만, 실제 구현은 보통 시험 요청 수를 제한한다.
- 실제 환경에서는 `sony/gobreaker` 등의 Go 라이브러리를 사용하는 것이 좋다.

---

## **6️⃣ 분산 추적**  
분산 추적은 마이크로서비스 환경에서 요청의 흐름을 추적하고 모니터링하는 기술이다.

```go
package main

import (
    "context"
    "fmt"
    "log"
    "net/http"
    
    "github.com/google/uuid"
)

// 추적 컨텍스트 키
type traceContextKey string

const (
    traceIDKey  traceContextKey = "trace-id"
    spanIDKey   traceContextKey = "span-id"
    parentIDKey traceContextKey = "parent-id"
)

// 추적 정보
type TraceInfo struct {
    TraceID  string
    SpanID   string
    ParentID string
}

// 새 추적 시작
func StartTrace(ctx context.Context) (context.Context, *TraceInfo) {
    traceID := uuid.New().String()
    spanID := uuid.New().String()
    
    trace := &TraceInfo{
        TraceID:  traceID,
        SpanID:   spanID,
        ParentID: "",
    }
    
    ctx = context.WithValue(ctx, traceIDKey, traceID)
    ctx = context.WithValue(ctx, spanIDKey, spanID)
    
    log.Printf("새 추적 시작: TraceID=%s, SpanID=%s", traceID, spanID)
    
    return ctx, trace
}

// 새 스팬 시작
func StartSpan(ctx context.Context) (context.Context, *TraceInfo) {
    var traceID string
    if val := ctx.Value(traceIDKey); val != nil {
        traceID = val.(string)
    } else {
        traceID = uuid.New().String()
    }
    
    parentID := ""
    if val := ctx.Value(spanIDKey); val != nil {
        parentID = val.(string)
    }
    
    spanID := uuid.New().String()
    
    trace := &TraceInfo{
        TraceID:  traceID,
        SpanID:   spanID,
        ParentID: parentID,
    }
    
    ctx = context.WithValue(ctx, traceIDKey, traceID)
    ctx = context.WithValue(ctx, spanIDKey, spanID)
    ctx = context.WithValue(ctx, parentIDKey, parentID)
    
    log.Printf("새 스팬 시작: TraceID=%s, SpanID=%s, ParentID=%s", traceID, spanID, parentID)
    
    return ctx, trace
}

// 추적 정보 가져오기
func GetTraceInfo(ctx context.Context) *TraceInfo {
    var traceID, spanID, parentID string
    
    if val := ctx.Value(traceIDKey); val != nil {
        traceID = val.(string)
    }
    
    if val := ctx.Value(spanIDKey); val != nil {
        spanID = val.(string)
    }
    
    if val := ctx.Value(parentIDKey); val != nil {
        parentID = val.(string)
    }
    
    return &TraceInfo{
        TraceID:  traceID,
        SpanID:   spanID,
        ParentID: parentID,
    }
}

// HTTP 헤더에 추적 정보 추가
func InjectTraceHeaders(req *http.Request, trace *TraceInfo) {
    req.Header.Set("X-Trace-ID", trace.TraceID)
    req.Header.Set("X-Span-ID", trace.SpanID)
    req.Header.Set("X-Parent-ID", trace.ParentID)
}

// HTTP 헤더에서 추적 정보 추출
func ExtractTraceHeaders(req *http.Request) *TraceInfo {
    return &TraceInfo{
        TraceID:  req.Header.Get("X-Trace-ID"),
        SpanID:   req.Header.Get("X-Span-ID"),
        ParentID: req.Header.Get("X-Parent-ID"),
    }
}

// 추적 미들웨어
func TracingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        var ctx context.Context
        
        // 헤더에서 추적 정보 추출
        trace := ExtractTraceHeaders(r)
        
        if trace.TraceID != "" {
            // 기존 추적 계속
            ctx = context.WithValue(r.Context(), traceIDKey, trace.TraceID)
            ctx = context.WithValue(ctx, parentIDKey, trace.SpanID)
            
            // 새 스팬 시작
            ctx, trace = StartSpan(ctx)
        } else {
            // 새 추적 시작
            ctx, trace = StartTrace(r.Context())
        }
        
        // 응답 헤더에 추적 ID 추가
        w.Header().Set("X-Trace-ID", trace.TraceID)
        
        // 로깅
        log.Printf("요청 처리: %s %s (TraceID=%s, SpanID=%s)",
                  r.Method, r.URL.Path, trace.TraceID, trace.SpanID)
        
        // 컨텍스트 업데이트된 요청으로 다음 핸들러 호출
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// 서비스 A 핸들러
func serviceAHandler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    trace := GetTraceInfo(ctx)
    
    log.Printf("서비스 A 처리 중: TraceID=%s, SpanID=%s", trace.TraceID, trace.SpanID)
    
    // 서비스 B 호출
    callServiceB(ctx)
    
    fmt.Fprintf(w, "서비스 A 응답: TraceID=%s", trace.TraceID)
}

// 서비스 B 호출
func callServiceB(ctx context.Context) {
    trace := GetTraceInfo(ctx)
    
    // 새 스팬 시작
    ctx, newTrace := StartSpan(ctx)
    
    log.Printf("서비스 B 호출 중: TraceID=%s, SpanID=%s, ParentID=%s",
              newTrace.TraceID, newTrace.SpanID, newTrace.ParentID)
    
    // 실제 구현에서는 HTTP 요청 등으로 다른 서비스 호출
    req, _ := http.NewRequestWithContext(ctx, "GET", "http://service-b/api", nil)
    InjectTraceHeaders(req, newTrace)
    
    // 요청 시뮬레이션
    log.Printf("서비스 B 응답 수신: TraceID=%s", newTrace.TraceID)
}

func main() {
    // 라우터 설정
    mux := http.NewServeMux()
    mux.HandleFunc("/api", serviceAHandler)
    
    // 미들웨어 적용
    handler := TracingMiddleware(mux)
    
    // 서버 시작
    log.Println("서비스 A 시작: http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", handler))
}
```

✅ **Tip:** 
- 분산 추적은 마이크로서비스 환경에서 요청 흐름을 시각화하고 성능 병목을 식별하는 데 도움이 된다.
- 각 요청에는 고유한 추적 ID가 할당되고, 각 서비스 호출에는 고유한 스팬 ID가 할당된다.
- 추적 정보는 컨텍스트에 담아 전파하고, 서비스 사이에서는 HTTP 헤더로 전달한다.
- 실제 환경에서는 Jaeger, Zipkin 등의 분산 추적 시스템을 사용하는 것이 좋다.
- OpenTelemetry와 같은 표준을 사용하면 다양한 추적 시스템과 통합할 수 있다.
