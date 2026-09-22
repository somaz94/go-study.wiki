### 📌 Go 의존성 주입 패턴 및 라이브러리

---

## **1️⃣ 의존성 주입 개요**  
의존성 주입의 개념과 Go에서의 구현 방법을 알아보자.

```go
package main

import (
    "fmt"
    "io"
    "os"
)

// 1. 의존성 주입 없는 코드
type UserService struct {
    // 의존성이 하드코딩됨
    repo *UserRepository
    logger *Logger
}

func NewUserService() *UserService {
    return &UserService{
        repo: NewUserRepository(), // 직접 생성
        logger: NewLogger(),       // 직접 생성
    }
}

// 2. 생성자 주입
type UserServiceWithDI struct {
    repo   UserRepositoryInterface
    logger LoggerInterface
}

func NewUserServiceWithDI(repo UserRepositoryInterface, logger LoggerInterface) *UserServiceWithDI {
    return &UserServiceWithDI{
        repo:   repo,
        logger: logger,
    }
}

// 3. 인터페이스 정의
type UserRepositoryInterface interface {
    FindByID(id int) (*User, error)
    Save(user *User) error
}

type LoggerInterface interface {
    Info(message string)
    Error(message string, err error)
}

// 4. 구현체
type User struct {
    ID   int
    Name string
}

type UserRepository struct {
    db *Database // 가상의 데이터베이스 연결
}

func (r *UserRepository) FindByID(id int) (*User, error) {
    // 데이터베이스에서 사용자 조회
    return &User{ID: id, Name: "User " + fmt.Sprint(id)}, nil
}

func (r *UserRepository) Save(user *User) error {
    // 데이터베이스에 사용자 저장
    return nil
}

type Logger struct {
    writer io.Writer
}

func NewLogger() *Logger {
    return &Logger{writer: os.Stdout}
}

func (l *Logger) Info(message string) {
    fmt.Fprintf(l.writer, "[INFO] %s\n", message)
}

func (l *Logger) Error(message string, err error) {
    fmt.Fprintf(l.writer, "[ERROR] %s: %v\n", message, err)
}

// 5. 의존성 주입 사용 예제
func main() {
    // 의존성 생성
    repo := &UserRepository{db: &Database{}}
    logger := NewLogger()
    
    // 서비스 생성 (의존성 주입)
    userService := NewUserServiceWithDI(repo, logger)
    
    // 서비스 사용
    user, err := userService.GetUser(1)
    if err != nil {
        fmt.Println("Error:", err)
        return
    }
    
    fmt.Println("User:", user.Name)
}

// 서비스 메서드
func (s *UserServiceWithDI) GetUser(id int) (*User, error) {
    s.logger.Info(fmt.Sprintf("사용자 조회: ID=%d", id))
    
    user, err := s.repo.FindByID(id)
    if err != nil {
        s.logger.Error("사용자 조회 실패", err)
        return nil, err
    }
    
    return user, nil
}

// 가상의 데이터베이스 연결
type Database struct{}
```

✅ **Tip:** 
- 의존성 주입은 코드의 결합도를 낮추고 테스트 용이성을 높인다.
- 인터페이스를 사용하여 구현체와 클라이언트 코드를 분리한다.
- 생성자 주입은 Go에서 가장 일반적인 의존성 주입 방법이다.
- 의존성 주입을 통해 모의 객체를 사용한 단위 테스트가 용이해진다.
- 의존성은 애플리케이션의 최상위 레벨에서 구성하는 것이 좋다.

---

## **2️⃣ 수동 의존성 주입**  
Go에서 수동으로 의존성 주입을 구현하는 방법을 알아보자.

```go
package main

import (
    "database/sql"
    "fmt"
    "log"
    "net/http"
    "os"
    
    _ "github.com/lib/pq"
)

// 1. 인터페이스 정의
type UserRepository interface {
    FindByID(id int) (*User, error)
    FindAll() ([]*User, error)
    Save(user *User) error
}

type UserService interface {
    GetUser(id int) (*User, error)
    GetAllUsers() ([]*User, error)
    CreateUser(user *User) error
}

// 2. 모델
type User struct {
    ID    int
    Name  string
    Email string
}

// 3. 리포지토리 구현
type PostgresUserRepository struct {
    db *sql.DB
}

func NewPostgresUserRepository(db *sql.DB) *PostgresUserRepository {
    return &PostgresUserRepository{db: db}
}

func (r *PostgresUserRepository) FindByID(id int) (*User, error) {
    var user User
    err := r.db.QueryRow("SELECT id, name, email FROM users WHERE id = $1", id).
           Scan(&user.ID, &user.Name, &user.Email)
    if err != nil {
        return nil, err
    }
    return &user, nil
}

func (r *PostgresUserRepository) FindAll() ([]*User, error) {
    rows, err := r.db.Query("SELECT id, name, email FROM users")
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    
    var users []*User
    for rows.Next() {
        var user User
        if err := rows.Scan(&user.ID, &user.Name, &user.Email); err != nil {
            return nil, err
        }
        users = append(users, &user)
    }
    
    return users, rows.Err()
}

func (r *PostgresUserRepository) Save(user *User) error {
    _, err := r.db.Exec(
        "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id",
        user.Name, user.Email)
    return err
}

// 4. 서비스 구현
type DefaultUserService struct {
    repo   UserRepository
    logger *log.Logger
}

func NewUserService(repo UserRepository, logger *log.Logger) UserService {
    return &DefaultUserService{
        repo:   repo,
        logger: logger,
    }
}

func (s *DefaultUserService) GetUser(id int) (*User, error) {
    s.logger.Printf("사용자 조회: ID=%d", id)
    return s.repo.FindByID(id)
}

func (s *DefaultUserService) GetAllUsers() ([]*User, error) {
    s.logger.Println("모든 사용자 조회")
    return s.repo.FindAll()
}

func (s *DefaultUserService) CreateUser(user *User) error {
    s.logger.Printf("사용자 생성: %s", user.Name)
    return s.repo.Save(user)
}

// 5. 핸들러
type UserHandler struct {
    service UserService
}

func NewUserHandler(service UserService) *UserHandler {
    return &UserHandler{service: service}
}

func (h *UserHandler) GetUserHandler(w http.ResponseWriter, r *http.Request) {
    // URL에서 ID 파싱 (간략화)
    id := 1 // 실제로는 r.URL.Query().Get("id") 등에서 파싱
    
    user, err := h.service.GetUser(id)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    fmt.Fprintf(w, "User: %d - %s (%s)", user.ID, user.Name, user.Email)
}

// 6. 애플리케이션 조립
func main() {
    // 로거 생성
    logger := log.New(os.Stdout, "[USER-API] ", log.LstdFlags)
    
    // 데이터베이스 연결
    db, err := sql.Open("postgres", "postgres://user:password@localhost/mydb?sslmode=disable")
    if err != nil {
        logger.Fatalf("데이터베이스 연결 실패: %v", err)
    }
    
    // 의존성 주입
    userRepo := NewPostgresUserRepository(db)
    userService := NewUserService(userRepo, logger)
    userHandler := NewUserHandler(userService)
    
    // 라우터 설정
    http.HandleFunc("/user", userHandler.GetUserHandler)
    
    // 서버 시작
    logger.Println("서버 시작: http://localhost:8080")
    logger.Fatal(http.ListenAndServe(":8080", nil))
}
```

✅ **Tip:** 
- 수동 의존성 주입은 간단한 애플리케이션에 적합하다.
- 각 계층(리포지토리, 서비스, 핸들러)은 자신이 필요로 하는 의존성만 주입받는다.
- 인터페이스를 통해 구현체를 분리하면 테스트와 교체가 용이해진다.
- 애플리케이션의 진입점(main 함수)에서 모든 의존성을 조립한다.
- 의존성 그래프가 복잡해지면 DI 컨테이너를 고려해볼 수 있다.

---

## **3️⃣ Wire - 컴파일 타임 의존성 주입**  
Google의 Wire 라이브러리를 사용한 컴파일 타임 의존성 주입을 알아보자.

```go
// wire 설치: go install github.com/google/wire/cmd/wire@latest

// wire.go
//go:build wireinject

package main

import (
    "database/sql"
    "log"
    "os"
    
    "github.com/google/wire"
)

// 프로바이더 세트 정의
var repositorySet = wire.NewSet(
    NewPostgresUserRepository,
    wire.Bind(new(UserRepository), new(*PostgresUserRepository)),
)

var serviceSet = wire.NewSet(
    NewUserService,
    wire.Bind(new(UserService), new(*DefaultUserService)),
)

var handlerSet = wire.NewSet(
    NewUserHandler,
)

// 애플리케이션 초기화 함수
func InitializeUserHandler(db *sql.DB) *UserHandler {
    wire.Build(
        repositorySet,
        serviceSet,
        handlerSet,
        wire.Value(log.New(os.Stdout, "[USER-API] ", log.LstdFlags)),
    )
    return nil // Wire가 실제 구현을 생성
}

// 생성된 wire_gen.go
/*
// Code generated by Wire. DO NOT EDIT.

//go:generate go run github.com/google/wire/cmd/wire
//go:build !wireinject

package main

import (
    "database/sql"
    "log"
    "os"
)

// InitializeUserHandler ...
func InitializeUserHandler(db *sql.DB) *UserHandler {
    logger := log.New(os.Stdout, "[USER-API] ", log.LstdFlags)
    postgresUserRepository := NewPostgresUserRepository(db)
    defaultUserService := NewUserService(postgresUserRepository, logger)
    userHandler := NewUserHandler(defaultUserService)
    return userHandler
}
*/

// main.go
func main() {
    // 데이터베이스 연결
    db, err := sql.Open("postgres", "postgres://user:password@localhost/mydb?sslmode=disable")
    if err != nil {
        log.Fatalf("데이터베이스 연결 실패: %v", err)
    }
    
    // Wire로 생성된 초기화 함수 사용
    userHandler := InitializeUserHandler(db)
    
    // 라우터 설정
    http.HandleFunc("/user", userHandler.GetUserHandler)
    
    // 서버 시작
    log.Println("서버 시작: http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

✅ **Tip:** 
- Wire는 컴파일 타임에 의존성 주입 코드를 생성하므로 런타임 오버헤드가 없다.
- `wire.Build`는 의존성 그래프를 정의하고, Wire가 이를 기반으로 초기화 코드를 생성한다.
- `wire.Bind`는 인터페이스와 구현체를 연결한다.
- `wire.NewSet`으로 관련 프로바이더를 그룹화할 수 있다.
- `go generate ./...` 또는 `wire` 명령어로 코드를 생성할 수 있다.

---

## **4️⃣ Dig - 런타임 의존성 주입**  
Uber의 Dig 라이브러리를 사용한 런타임 의존성 주입을 알아보자.

```go
// dig 설치: go get go.uber.org/dig

package main

import (
    "database/sql"
    "fmt"
    "log"
    "net/http"
    "os"
    
    _ "github.com/lib/pq"
    "go.uber.org/dig"
)

// 1. 프로바이더 함수 정의
func ProvideDB() (*sql.DB, error) {
    return sql.Open("postgres", "postgres://user:password@localhost/mydb?sslmode=disable")
}

func ProvideLogger() *log.Logger {
    return log.New(os.Stdout, "[USER-API] ", log.LstdFlags)
}

func ProvideUserRepository(db *sql.DB) UserRepository {
    return NewPostgresUserRepository(db)
}

func ProvideUserService(repo UserRepository, logger *log.Logger) UserService {
    return NewUserService(repo, logger)
}

func ProvideUserHandler(service UserService) *UserHandler {
    return NewUserHandler(service)
}

// 2. 애플리케이션 구조체
type Application struct {
    UserHandler *UserHandler
    DB          *sql.DB
}

func NewApplication(handler *UserHandler, db *sql.DB) *Application {
    return &Application{
        UserHandler: handler,
        DB:          db,
    }
}

// 3. Dig를 사용한 의존성 주입
func BuildContainer() (*dig.Container, error) {
    container := dig.New()
    
    // 프로바이더 등록
    constructors := []interface{}{
        ProvideDB,
        ProvideLogger,
        ProvideUserRepository,
        ProvideUserService,
        ProvideUserHandler,
        NewApplication,
    }
    
    for _, c := range constructors {
        if err := container.Provide(c); err != nil {
            return nil, err
        }
    }
    
    return container, nil
}

func main() {
    container, err := BuildContainer()
    if err != nil {
        log.Fatalf("컨테이너 빌드 실패: %v", err)
    }
    
    // 애플리케이션 실행
    err = container.Invoke(func(app *Application) {
        // 라우터 설정
        http.HandleFunc("/user", app.UserHandler.GetUserHandler)
        
        // 서버 시작
        log.Println("서버 시작: http://localhost:8080")
        log.Fatal(http.ListenAndServe(":8080", nil))
    })
    
    if err != nil {
        log.Fatalf("애플리케이션 실행 실패: %v", err)
    }
}
```

✅ **Tip:** 
- Dig는 런타임에 의존성 그래프를 구성하고 해결한다.
- `container.Provide`로 프로바이더 함수를 등록한다.
- `container.Invoke`로 의존성이 해결된 함수를 실행한다.
- 순환 의존성이 있으면 에러가 발생한다.
- 그룹화된 값(예: 슬라이스, 맵)을 주입할 수도 있다.

---

## **5️⃣ 테스트를 위한 의존성 주입**  
의존성 주입을 활용한 효과적인 테스트 방법을 알아보자.

```go
package main

import (
    "errors"
    "testing"
)

// 1. 모의 리포지토리
type MockUserRepository struct {
    users map[int]*User
    
    // 메서드 호출 추적
    FindByIDCalled bool
    SaveCalled     bool
}

func NewMockUserRepository() *MockUserRepository {
    return &MockUserRepository{
        users: make(map[int]*User),
    }
}

func (r *MockUserRepository) FindByID(id int) (*User, error) {
    r.FindByIDCalled = true
    
    user, exists := r.users[id]
    if !exists {
        return nil, errors.New("사용자를 찾을 수 없음")
    }
    
    return user, nil
}

func (r *MockUserRepository) FindAll() ([]*User, error) {
    var users []*User
    for _, user := range r.users {
        users = append(users, user)
    }
    return users, nil
}

func (r *MockUserRepository) Save(user *User) error {
    r.SaveCalled = true
    
    if user.ID == 0 {
        // 새 ID 할당 (실제 환경에서는 데이터베이스가 처리)
        user.ID = len(r.users) + 1
    }
    
    r.users[user.ID] = user
    return nil
}

// 2. 모의 로거
type MockLogger struct {
    InfoMessages  []string
    ErrorMessages []string
}

func NewMockLogger() *MockLogger {
    return &MockLogger{
        InfoMessages:  make([]string, 0),
        ErrorMessages: make([]string, 0),
    }
}

func (l *MockLogger) Printf(format string, v ...interface{}) {
    // 간단한 구현
}

func (l *MockLogger) Println(v ...interface{}) {
    // 간단한 구현
}

func (l *MockLogger) Fatalf(format string, v ...interface{}) {
    // 간단한 구현
}

// 3. 서비스 테스트
func TestUserService_GetUser(t *testing.T) {
    // 준비
    mockRepo := NewMockUserRepository()
    mockLogger := NewMockLogger()
    
    // 테스트 데이터 설정
    testUser := &User{ID: 1, Name: "Test User", Email: "test@example.com"}
    mockRepo.users[testUser.ID] = testUser
    
    // 테스트할 서비스 생성 (의존성 주입)
    service := NewUserService(mockRepo, mockLogger)
    
    // 실행
    user, err := service.GetUser(1)
    
    // 검증
    if err != nil {
        t.Errorf("오류가 발생하지 않아야 함: %v", err)
    }
    
    if user == nil {
        t.Fatal("사용자가 반환되어야 함")
    }
    
    if user.ID != testUser.ID || user.Name != testUser.Name || user.Email != testUser.Email {
        t.Errorf("잘못된 사용자 반환: %+v", user)
    }
    
    if !mockRepo.FindByIDCalled {
        t.Error("FindByID 메서드가 호출되지 않음")
    }
}

func TestUserService_CreateUser(t *testing.T) {
    // 준비
    mockRepo := NewMockUserRepository()
    mockLogger := NewMockLogger()
    
    // 테스트할 서비스 생성 (의존성 주입)
    service := NewUserService(mockRepo, mockLogger)
    
    // 실행
    newUser := &User{Name: "New User", Email: "new@example.com"}
    err := service.CreateUser(newUser)
    
    // 검증
    if err != nil {
        t.Errorf("오류가 발생하지 않아야 함: %v", err)
    }
    
    if newUser.ID == 0 {
        t.Error("새 사용자에게 ID가 할당되어야 함")
    }
    
    if !mockRepo.SaveCalled {
        t.Error("Save 메서드가 호출되지 않음")
    }
    
    savedUser, err := mockRepo.FindByID(newUser.ID)
    if err != nil {
        t.Errorf("저장된 사용자를 찾을 수 없음: %v", err)
    }
    
    if savedUser.Name != newUser.Name || savedUser.Email != newUser.Email {
        t.Errorf("잘못된 사용자 저장: %+v", savedUser)
    }
}
```

✅ **Tip:** 
- 의존성 주입을 통해 실제 구현체를 모의 객체로 쉽게 대체할 수 있다.
- 모의 객체는 테스트 중 메서드 호출과 인수를 추적할 수 있다.
- 테스트 환경에서는 외부 시스템(데이터베이스, API 등)에 의존하지 않는 것이 좋다.
- 각 테스트는 독립적이고 반복 가능해야 한다.
- 테스트 코드도 프로덕션 코드만큼 중요하게 관리해야 한다.


