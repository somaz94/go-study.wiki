### 📌 Go Context 프로그래밍

---

## **1️⃣ Context 개요**  
Go의 `context` 패키지는 API 경계와 프로세스 간에 마감 시간, 취소 신호 및 기타 요청 범위 값을 전달하기 위한 표준 방법을 제공한다.

```go
import (
    "context"
    "fmt"
    "time"
)

func main() {
    // 기본 컨텍스트 생성
    ctx := context.Background()
    
    // 컨텍스트에서 파생된 취소 가능한 컨텍스트 생성
    cancelCtx, cancel := context.WithCancel(ctx)
    
    // 함수 종료 시 취소 함수 호출
    defer cancel()
    
    // 고루틴에서 컨텍스트 사용
    go doSomething(cancelCtx)
    
    // 3초 후 취소 신호 보내기
    time.Sleep(3 * time.Second)
    cancel()
    
    // 고루틴이 종료될 때까지 대기
    time.Sleep(1 * time.Second)
}

func doSomething(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            fmt.Println("작업 취소됨:", ctx.Err())
            return
        default:
            fmt.Println("작업 진행 중...")
            time.Sleep(500 * time.Millisecond)
        }
    }
}
```

✅ **Tip:** 
- `context.Background()`는 모든 컨텍스트의 루트로 사용된다.
- `context.TODO()`는 아직 어떤 컨텍스트를 사용할지 결정하지 않았을 때 임시로 사용한다.
- 컨텍스트는 취소될 수 있으며, 취소 시 `Done()` 채널이 닫힌다.

---

## **2️⃣ 컨텍스트 타입**  
Go의 `context` 패키지는 다양한 유형의 컨텍스트를 제공한다.

```go
func main() {
    // 1. 기본 컨텍스트
    rootCtx := context.Background()
    
    // 2. 취소 가능한 컨텍스트
    cancelCtx, cancel := context.WithCancel(rootCtx)
    defer cancel() // 항상 취소 함수 호출
    
    // 3. 타임아웃 컨텍스트 (5초 후 자동 취소)
    timeoutCtx, cancel := context.WithTimeout(rootCtx, 5*time.Second)
    defer cancel()
    
    // 4. 데드라인 컨텍스트 (특정 시간에 취소)
    deadline := time.Now().Add(10 * time.Second)
    deadlineCtx, cancel := context.WithDeadline(rootCtx, deadline)
    defer cancel()
    
    // 5. 값을 가진 컨텍스트
    valueCtx := context.WithValue(rootCtx, "key", "value")
    
    // 컨텍스트 사용 예시
    go doWithTimeout(timeoutCtx)
    go doWithValue(valueCtx)
    
    time.Sleep(6 * time.Second)
}

func doWithTimeout(ctx context.Context) {
    select {
    case <-ctx.Done():
        fmt.Println("타임아웃 발생:", ctx.Err())
    case <-time.After(10 * time.Second):
        fmt.Println("작업 완료 (타임아웃 전)")
    }
}

func doWithValue(ctx context.Context) {
    // 컨텍스트에서 값 가져오기
    value := ctx.Value("key")
    fmt.Println("컨텍스트 값:", value)
}
```

✅ **Tip:** 
- `WithCancel`: 명시적으로 취소할 수 있는 컨텍스트
- `WithTimeout`: 지정된 시간 후 자동으로 취소되는 컨텍스트
- `WithDeadline`: 지정된 시간에 자동으로 취소되는 컨텍스트
- `WithValue`: 키-값 쌍을 저장하는 컨텍스트

---

## **3️⃣ HTTP 요청에서 컨텍스트 사용**  
HTTP 클라이언트와 서버에서 컨텍스트를 활용하는 방법을 알아보자.

```go
import (
    "context"
    "fmt"
    "net/http"
    "time"
)

func main() {
    // HTTP 서버 시작
    http.HandleFunc("/", handleRequest)
    go http.ListenAndServe(":8080", nil)
    
    // HTTP 클라이언트 요청 (타임아웃 적용)
    ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
    defer cancel()
    
    req, err := http.NewRequestWithContext(ctx, "GET", "http://localhost:8080", nil)
    if err != nil {
        fmt.Println("요청 생성 오류:", err)
        return
    }
    
    client := &http.Client{}
    resp, err := client.Do(req)
    if err != nil {
        fmt.Println("요청 오류:", err)
        return
    }
    defer resp.Body.Close()
    
    fmt.Println("응답 상태:", resp.Status)
    
    // 서버가 종료되지 않도록 대기
    time.Sleep(10 * time.Second)
}

func handleRequest(w http.ResponseWriter, r *http.Request) {
    // 요청의 컨텍스트 가져오기
    ctx := r.Context()
    
    // 처리 시뮬레이션 (3초 소요)
    select {
    case <-ctx.Done():
        fmt.Println("클라이언트가 연결을 종료했습니다:", ctx.Err())
        return
    case <-time.After(3 * time.Second):
        fmt.Println("처리 완료")
        fmt.Fprintf(w, "Hello, World!")
    }
}
```

✅ **Tip:** 
- `http.Request`에는 이미 컨텍스트가 포함되어 있으며, `r.Context()`로 접근할 수 있다.
- `http.NewRequestWithContext()`를 사용하여 요청에 커스텀 컨텍스트를 적용할 수 있다.
- 클라이언트가 연결을 종료하면 요청 컨텍스트가 자동으로 취소된다.

---

## **4️⃣ 데이터베이스 작업에서 컨텍스트 사용**  
데이터베이스 작업에 컨텍스트를 적용하여 타임아웃과 취소를 관리하는 방법을 알아보자.

```go
import (
    "context"
    "database/sql"
    "fmt"
    "time"
    
    _ "github.com/go-sql-driver/mysql"
)

func main() {
    // 데이터베이스 연결
    db, err := sql.Open("mysql", "user:password@tcp(127.0.0.1:3306)/dbname")
    if err != nil {
        fmt.Println("DB 연결 오류:", err)
        return
    }
    defer db.Close()
    
    // 타임아웃이 있는 컨텍스트 생성 (2초)
    ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
    defer cancel()
    
    // 컨텍스트를 사용한 쿼리 실행
    rows, err := db.QueryContext(ctx, "SELECT * FROM large_table")
    if err != nil {
        fmt.Println("쿼리 오류:", err)
        return
    }
    defer rows.Close()
    
    // 결과 처리
    for rows.Next() {
        // 데이터 처리...
        
        // 컨텍스트 취소 확인
        if ctx.Err() != nil {
            fmt.Println("컨텍스트 취소됨:", ctx.Err())
            return
        }
    }
}

// 트랜잭션에서 컨텍스트 사용
func doTransaction(db *sql.DB) error {
    // 5초 타임아웃 컨텍스트
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    
    // 트랜잭션 시작
    tx, err := db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    
    // 트랜잭션 롤백 (커밋 성공 시 무시됨)
    defer tx.Rollback()
    
    // 쿼리 실행
    _, err = tx.ExecContext(ctx, "INSERT INTO users (name) VALUES (?)", "홍길동")
    if err != nil {
        return err
    }
    
    // 컨텍스트 취소 확인
    if ctx.Err() != nil {
        return ctx.Err()
    }
    
    // 트랜잭션 커밋
    return tx.Commit()
}
```

✅ **Tip:** 
- `QueryContext`, `ExecContext`, `BeginTx` 등의 메서드를 사용하여 데이터베이스 작업에 컨텍스트를 적용할 수 있다.
- 컨텍스트가 취소되면 데이터베이스 작업도 취소된다.
- 장시간 실행되는 쿼리에 타임아웃을 설정하는 것이 좋다.

---

## **5️⃣ 컨텍스트 값 전파**  
컨텍스트를 통해 요청 범위의 값을 전파하는 방법을 알아보자.

```go
import (
    "context"
    "fmt"
)

// 컨텍스트 키 타입 (타입 안전성을 위해 사용)
type contextKey string

// 컨텍스트 키 상수
const (
    userIDKey   contextKey = "userID"
    requestIDKey contextKey = "requestID"
)

func main() {
    // 기본 컨텍스트
    ctx := context.Background()
    
    // 값 추가
    ctx = context.WithValue(ctx, userIDKey, "user123")
    ctx = context.WithValue(ctx, requestIDKey, "req456")
    
    // 함수 호출
    processRequest(ctx)
}

func processRequest(ctx context.Context) {
    // 컨텍스트에서 값 가져오기
    userID, ok := ctx.Value(userIDKey).(string)
    if !ok {
        fmt.Println("userID를 찾을 수 없음")
        return
    }
    
    requestID, ok := ctx.Value(requestIDKey).(string)
    if !ok {
        fmt.Println("requestID를 찾을 수 없음")
        return
    }
    
    fmt.Printf("처리 중: 사용자 ID=%s, 요청 ID=%s\n", userID, requestID)
    
    // 다른 함수 호출 (컨텍스트 전달)
    doSomethingElse(ctx)
}

func doSomethingElse(ctx context.Context) {
    // 컨텍스트에서 값 가져오기
    userID := ctx.Value(userIDKey)
    requestID := ctx.Value(requestIDKey)
    
    fmt.Printf("추가 작업: 사용자 ID=%v, 요청 ID=%v\n", userID, requestID)
}
```

✅ **Tip:** 
- 컨텍스트 값은 요청 범위의 데이터(사용자 ID, 요청 ID, 인증 토큰 등)를 전달하는 데 유용하다.
- 컨텍스트 키는 충돌을 방지하기 위해 사용자 정의 타입을 사용하는 것이 좋다.
- 컨텍스트 값은 인터페이스 타입이므로 타입 단언(type assertion)이 필요하다.
- 애플리케이션 로직에 필수적인 값은 컨텍스트 대신 명시적인 매개변수로 전달하는 것이 좋다.

---

## **6️⃣ 고루틴 관리에 컨텍스트 사용**  
컨텍스트를 사용하여 여러 고루틴을 효과적으로 관리하는 방법을 알아보자.

```go
import (
    "context"
    "fmt"
    "sync"
    "time"
)

func main() {
    // 취소 가능한 컨텍스트 생성
    ctx, cancel := context.WithCancel(context.Background())
    
    // 작업 완료 대기를 위한 WaitGroup
    var wg sync.WaitGroup
    
    // 여러 고루틴 시작
    for i := 1; i <= 5; i++ {
        wg.Add(1)
        go worker(ctx, i, &wg)
    }
    
    // 3초 후 모든 고루틴 취소
    time.Sleep(3 * time.Second)
    fmt.Println("모든 작업자 취소 신호 보내기...")
    cancel()
    
    // 모든 고루틴이 종료될 때까지 대기
    wg.Wait()
    fmt.Println("모든 작업자 종료됨")
}

func worker(ctx context.Context, id int, wg *sync.WaitGroup) {
    defer wg.Done()
    
    fmt.Printf("작업자 %d: 시작\n", id)
    
    for {
        select {
        case <-ctx.Done():
            fmt.Printf("작업자 %d: 취소됨\n", id)
            return
        case <-time.After(time.Duration(id) * time.Second):
            fmt.Printf("작업자 %d: 작업 완료\n", id)
        }
    }
}
```

✅ **Tip:** 
- 컨텍스트를 사용하면 여러 고루틴을 한 번에 취소할 수 있다.
- `select` 문과 `ctx.Done()` 채널을 함께 사용하여 취소 신호를 감지한다.
- `sync.WaitGroup`과 함께 사용하면 모든 고루틴이 종료될 때까지 대기할 수 있다.

---

## **7️⃣ 컨텍스트 체인과 상속**  
컨텍스트는 트리 구조로 상속되며, 부모 컨텍스트가 취소되면 모든 자식 컨텍스트도 취소된다.

```go
import (
    "context"
    "fmt"
    "time"
)

func main() {
    // 루트 컨텍스트
    rootCtx := context.Background()
    
    // 첫 번째 수준: 10초 타임아웃
    timeoutCtx, timeoutCancel := context.WithTimeout(rootCtx, 10*time.Second)
    defer timeoutCancel()
    
    // 두 번째 수준: 값 추가
    valueCtx := context.WithValue(timeoutCtx, "level", "parent")
    
    // 세 번째 수준: 취소 가능 + 값 추가
    cancelCtx, cancel := context.WithCancel(valueCtx)
    cancelCtx = context.WithValue(cancelCtx, "level", "child")
    
    // 고루틴 시작
    go func() {
        // 3초 후 취소
        time.Sleep(3 * time.Second)
        fmt.Println("취소 함수 호출...")
        cancel()
    }()
    
    // 컨텍스트 체인 테스트
    checkContext(cancelCtx)
}

func checkContext(ctx context.Context) {
    level := ctx.Value("level")
    fmt.Printf("컨텍스트 레벨: %v\n", level)
    
    select {
    case <-ctx.Done():
        fmt.Printf("컨텍스트 취소됨: %v\n", ctx.Err())
    case <-time.After(5 * time.Second):
        fmt.Println("5초 타임아웃 발생")
    }
    
    // 부모 컨텍스트도 취소되었는지 확인
    parent := ctx
    for {
        parent = getParentContext(parent)
        if parent == nil {
            break
        }
        
        select {
        case <-parent.Done():
            fmt.Println("부모 컨텍스트도 취소됨")
        default:
            fmt.Println("부모 컨텍스트는 아직 활성 상태")
        }
    }
}

// 부모 컨텍스트 가져오기 (Go 1.15 이상에서는 context.WithoutCancel() 사용 가능)
func getParentContext(ctx context.Context) context.Context {
    if ctx == nil {
        return nil
    }
    
    // 값 컨텍스트인 경우 부모 컨텍스트 가져오기
    if vc, ok := ctx.(*context.valueCtx); ok {
        return vc.Context
    }
    
    // 취소 컨텍스트인 경우 부모 컨텍스트 가져오기
    if cc, ok := ctx.(*context.cancelCtx); ok {
        return cc.Context
    }
    
    // 타임아웃 컨텍스트인 경우 부모 컨텍스트 가져오기
    if tc, ok := ctx.(*context.timerCtx); ok {
        return tc.Context
    }
    
    return nil
}
```

✅ **Tip:** 
- 컨텍스트는 트리 구조로 상속된다.
- 부모 컨텍스트가 취소되면 모든 자식 컨텍스트도 취소된다.
- 자식 컨텍스트가 취소되어도 부모 컨텍스트는 영향을 받지 않는다.
- 컨텍스트 값은 자식 컨텍스트에서 부모 컨텍스트 방향으로 검색된다.

---

## **8️⃣ 컨텍스트 모범 사례**  
컨텍스트를 효과적으로 사용하기 위한 모범 사례를 알아보자.

```go
import (
    "context"
    "fmt"
    "net/http"
    "time"
)

// 1. 함수의 첫 번째 매개변수로 컨텍스트 전달
func goodFunction(ctx context.Context, param string) error {
    // 컨텍스트 사용
    select {
    case <-ctx.Done():
        return ctx.Err()
    case <-time.After(1 * time.Second):
        fmt.Println("작업 완료:", param)
        return nil
    }
}

// 안티 패턴: 컨텍스트를 구조체에 저장
type BadService struct {
    ctx context.Context  // 안티 패턴!
}

// 좋은 패턴: 각 메서드에 컨텍스트 전달
type GoodService struct {
    // 컨텍스트 없음
}

func (s *GoodService) DoSomething(ctx context.Context) error {
    // 컨텍스트 사용
    return nil
}

// 미들웨어에서 컨텍스트 사용 예시
func loggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // 요청 컨텍스트에 값 추가
        ctx := r.Context()
        ctx = context.WithValue(ctx, "requestID", "req-123")
        
        // 수정된 컨텍스트로 요청 업데이트
        r = r.WithContext(ctx)
        
        start := time.Now()
        next.ServeHTTP(w, r)
        fmt.Printf("요청 처리 시간: %v\n", time.Since(start))
    })
}

func main() {
    // 컨텍스트 타임아웃 설정
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()  // 항상 취소 함수 호출
    
    // 좋은 예: 컨텍스트 전달
    goodFunction(ctx, "test")
    
    // 안티 패턴 예시
    badService := &BadService{ctx: ctx}  // 안티 패턴!
    
    // 좋은 패턴 예시
    goodService := &GoodService{}
    goodService.DoSomething(ctx)
    
    // HTTP 서버 예시
    http.Handle("/", loggingMiddleware(http.HandlerFunc(handler)))
}

func handler(w http.ResponseWriter, r *http.Request) {
    // 컨텍스트에서 값 가져오기
    requestID := r.Context().Value("requestID")
    fmt.Printf("요청 ID: %v\n", requestID)
    
    fmt.Fprintf(w, "Hello, World!")
}
```

✅ **Tip:** 
- 컨텍스트는 함수의 첫 번째 매개변수로 전달한다.
- 컨텍스트를 구조체에 저장하지 않는다.
- 컨텍스트를 nil로 전달하지 않는다 (대신 `context.Background()` 또는 `context.TODO()` 사용).
- 취소 함수는 항상 호출해야 한다 (일반적으로 `defer cancel()`).
- 컨텍스트 값은 요청 범위의 데이터에만 사용한다.
- 컨텍스트 키는 충돌을 방지하기 위해 비공개로 유지한다.
- 컨텍스트는 불변(immutable)이므로, 수정 시 새 컨텍스트를 생성한다.
