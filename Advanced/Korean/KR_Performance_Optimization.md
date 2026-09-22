### 📌 Go 성능 최적화 기법 및 프로파일링

---

## **1️⃣ 프로파일링 기본**  
Go에서 제공하는 프로파일링 도구를 사용하여 성능 병목을 식별하는 방법을 알아보자.

```go
import (
    "log"
    "net/http"
    _ "net/http/pprof"  // pprof 패키지 임포트
    "runtime"
    "runtime/pprof"
    "os"
)

func main() {
    // CPU 프로파일링 설정
    cpuFile, err := os.Create("cpu.prof")
    if err != nil {
        log.Fatal(err)
    }
    defer cpuFile.Close()
    
    if err := pprof.StartCPUProfile(cpuFile); err != nil {
        log.Fatal(err)
    }
    defer pprof.StopCPUProfile()
    
    // 메모리 프로파일링 설정
    memFile, err := os.Create("mem.prof")
    if err != nil {
        log.Fatal(err)
    }
    defer memFile.Close()
    
    // HTTP 서버로 pprof 엔드포인트 노출
    go func() {
        log.Println("프로파일링 서버 시작: http://localhost:6060/debug/pprof/")
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()
    
    // 애플리케이션 코드 실행
    // ...
    
    // 메모리 프로파일 기록
    runtime.GC() // 가비지 컬렉션 강제 실행
    if err := pprof.WriteHeapProfile(memFile); err != nil {
        log.Fatal(err)
    }
}

// 프로파일링 명령어
/*
# CPU 프로파일 분석
go tool pprof cpu.prof
go tool pprof -http=:8080 cpu.prof  # 웹 인터페이스로 시각화

# 메모리 프로파일 분석
go tool pprof mem.prof
go tool pprof -http=:8080 mem.prof

# 실행 중인 서버 프로파일링
go tool pprof http://localhost:6060/debug/pprof/heap
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
go tool pprof http://localhost:6060/debug/pprof/block
go tool pprof http://localhost:6060/debug/pprof/mutex
*/
```

✅ **Tip:** 
- `net/http/pprof` 패키지를 임포트하면 HTTP 서버에 프로파일링 엔드포인트가 자동으로 추가된다.
- CPU 프로파일은 CPU 사용량이 많은 함수를 식별하는 데 도움이 된다.
- 메모리 프로파일은 메모리 할당이 많은 함수를 식별하는 데 도움이 된다.
- 블록 프로파일은 고루틴 블로킹이 발생하는 위치를 식별하는 데 도움이 된다. 단, `runtime.SetBlockProfileRate`로 수집을 켜야 하며 그렇지 않으면 `/debug/pprof/block`은 비어 있다.
- 뮤텍스 프로파일은 경합이 심한 뮤텍스를 식별하는 데 도움이 된다. 단, `runtime.SetMutexProfileFraction`으로 수집을 켜야 하며 그렇지 않으면 `/debug/pprof/mutex`는 비어 있다.

---

## **2️⃣ 벤치마킹**  
Go의 벤치마킹 도구를 사용하여 코드 성능을 측정하고 비교하는 방법을 알아보자.

```go
// math_test.go
package math

import (
    "testing"
)

// 테스트할 함수
func Fibonacci(n int) int {
    if n <= 1 {
        return n
    }
    return Fibonacci(n-1) + Fibonacci(n-2)
}

// 최적화된 버전
func FibonacciOptimized(n int) int {
    if n <= 1 {
        return n
    }
    
    a, b := 0, 1
    for i := 2; i <= n; i++ {
        a, b = b, a+b
    }
    return b
}

// 벤치마크 함수
func BenchmarkFibonacci(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Fibonacci(20)
    }
}

func BenchmarkFibonacciOptimized(b *testing.B) {
    for i := 0; i < b.N; i++ {
        FibonacciOptimized(20)
    }
}

// 다양한 입력에 대한 벤치마크
func BenchmarkFibonacci10(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Fibonacci(10)
    }
}

func BenchmarkFibonacciOptimized10(b *testing.B) {
    for i := 0; i < b.N; i++ {
        FibonacciOptimized(10)
    }
}

func BenchmarkFibonacci30(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Fibonacci(30)
    }
}

func BenchmarkFibonacciOptimized30(b *testing.B) {
    for i := 0; i < b.N; i++ {
        FibonacciOptimized(30)
    }
}

// 병렬 벤치마크
func BenchmarkFibonacciOptimizedParallel(b *testing.B) {
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            FibonacciOptimized(20)
        }
    })
}

// 벤치마크 명령어
/*
# 모든 벤치마크 실행
go test -bench=.

# 특정 벤치마크 실행
go test -bench=BenchmarkFibonacciOptimized

# 메모리 할당 통계 포함
go test -bench=. -benchmem

# CPU 프로파일 생성
go test -bench=. -cpuprofile=cpu.prof

# 메모리 프로파일 생성
go test -bench=. -memprofile=mem.prof

# 벤치마크 결과 비교
benchstat old.txt new.txt
*/
```

✅ **Tip:** 
- 벤치마크 함수는 `Benchmark` 접두사로 시작하고 `*testing.B` 매개변수를 받아야 한다.
- `b.N`은 벤치마크 반복 횟수로, 실행 시간이 `-benchtime`(기본 1초)에 이를 때까지 Go가 자동으로 늘린다.
- `-benchmem` 플래그를 사용하여 메모리 할당 통계를 확인할 수 있다.
- `b.RunParallel`을 사용하여 병렬 실행 성능을 측정할 수 있다.
- `benchstat` 도구를 사용하여 서로 다른 벤치마크 결과를 비교할 수 있다.

---

## **3️⃣ 메모리 최적화**  
Go 애플리케이션의 메모리 사용량을 최적화하는 방법을 알아보자.

```go
import (
    "fmt"
    "runtime"
    "sync"
)

// 메모리 통계 출력 함수
func printMemStats(msg string) {
    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    
    fmt.Printf("%s:\n", msg)
    fmt.Printf("  Alloc = %v KB\n", m.Alloc / 1024)
    fmt.Printf("  TotalAlloc = %v KB\n", m.TotalAlloc / 1024)
    fmt.Printf("  Sys = %v KB\n", m.Sys / 1024)
    fmt.Printf("  NumGC = %v\n", m.NumGC)
    fmt.Println()
}

func main() {
    printMemStats("시작")
    
    // 1. 불필요한 메모리 할당 피하기
    inefficientFunc()
    runtime.GC()
    printMemStats("비효율적 함수 실행 후")
    
    efficientFunc()
    runtime.GC()
    printMemStats("효율적 함수 실행 후")
    
    // 2. 객체 풀 사용하기
    withoutPool()
    runtime.GC()
    printMemStats("객체 풀 없이 실행 후")
    
    withPool()
    runtime.GC()
    printMemStats("객체 풀 사용 실행 후")
    
    // 3. 메모리 사전 할당
    withoutPrealloc()
    runtime.GC()
    printMemStats("사전 할당 없이 실행 후")
    
    withPrealloc()
    runtime.GC()
    printMemStats("사전 할당 사용 실행 후")
}

// 1. 불필요한 메모리 할당 피하기
func inefficientFunc() {
    // 매 반복마다 새 슬라이스 생성
    for i := 0; i < 1000; i++ {
        data := make([]byte, 1024)
        process(data)
    }
}

func efficientFunc() {
    // 슬라이스 재사용
    data := make([]byte, 1024)
    for i := 0; i < 1000; i++ {
        process(data)
    }
}

// 2. 객체 풀 사용하기
type MyObject struct {
    buffer [1024]byte
}

var objectPool = sync.Pool{
    New: func() interface{} {
        return &MyObject{}
    },
}

func withoutPool() {
    for i := 0; i < 1000; i++ {
        obj := &MyObject{} // 매번 새 객체 생성
        processObject(obj)
    }
}

func withPool() {
    for i := 0; i < 1000; i++ {
        obj := objectPool.Get().(*MyObject) // 풀에서 객체 가져오기
        processObject(obj)
        objectPool.Put(obj) // 풀에 객체 반환
    }
}

// 3. 메모리 사전 할당
func withoutPrealloc() {
    var data []int
    
    // 슬라이스가 자라면서 여러 번 재할당 발생
    for i := 0; i < 10000; i++ {
        data = append(data, i)
    }
}

func withPrealloc() {
    // 필요한 크기만큼 미리 할당
    data := make([]int, 0, 10000)
    
    for i := 0; i < 10000; i++ {
        data = append(data, i)
    }
}

// 더미 처리 함수
func process(data []byte) {
    // 데이터 처리 시뮬레이션
    for i := range data {
        data[i] = byte(i % 256)
    }
}

func processObject(obj *MyObject) {
    // 객체 처리 시뮬레이션
    for i := range obj.buffer {
        obj.buffer[i] = byte(i % 256)
    }
}
```

✅ **Tip:** 
- 불필요한 메모리 할당을 피하고 객체를 재사용하면 GC 부하를 줄일 수 있다.
- `sync.Pool`을 사용하여 임시 객체를 재사용할 수 있다.
- 슬라이스와 맵의 크기를 미리 알고 있다면 사전 할당하는 것이 좋다.
- 큰 객체는 작은 청크로 나누어 처리하면 메모리 사용량을 줄일 수 있다.
- `runtime.ReadMemStats`를 사용하여 메모리 사용량을 모니터링할 수 있다.

---

## **4️⃣ CPU 최적화**  
Go 애플리케이션의 CPU 사용량을 최적화하는 방법을 알아보자.

```go
import (
    "fmt"
    "runtime"
    "sync"
    "time"
)

func main() {
    // 1. 알고리즘 최적화
    fmt.Println("=== 알고리즘 최적화 ===")
    
    start := time.Now()
    result1 := inefficientAlgorithm(40)
    fmt.Printf("비효율적 알고리즘: %d, 소요 시간: %v\n", result1, time.Since(start))
    
    start = time.Now()
    result2 := efficientAlgorithm(40)
    fmt.Printf("효율적 알고리즘: %d, 소요 시간: %v\n", result2, time.Since(start))
    
    // 2. 병렬 처리
    fmt.Println("\n=== 병렬 처리 ===")
    
    data := generateData(10000000)
    
    start = time.Now()
    result3 := processSequential(data)
    fmt.Printf("순차 처리: %d, 소요 시간: %v\n", result3, time.Since(start))
    
    start = time.Now()
    result4 := processParallel(data)
    fmt.Printf("병렬 처리: %d, 소요 시간: %v\n", result4, time.Since(start))
    
    // 3. 캐싱
    fmt.Println("\n=== 캐싱 ===")
    
    calculator := NewCalculator()
    
    start = time.Now()
    for i := 0; i < 100; i++ {
        calculator.ComputeWithoutCache(i % 20) // 일부 값 반복
    }
    fmt.Printf("캐시 없음: 소요 시간: %v\n", time.Since(start))
    
    start = time.Now()
    for i := 0; i < 100; i++ {
        calculator.ComputeWithCache(i % 20) // 일부 값 반복
    }
    fmt.Printf("캐시 사용: 소요 시간: %v\n", time.Since(start))
}

// 1. 알고리즘 최적화
func inefficientAlgorithm(n int) int {
    if n <= 1 {
        return n
    }
    return inefficientAlgorithm(n-1) + inefficientAlgorithm(n-2)
}

func efficientAlgorithm(n int) int {
    if n <= 1 {
        return n
    }
    
    a, b := 0, 1
    for i := 2; i <= n; i++ {
        a, b = b, a+b
    }
    return b
}

// 2. 병렬 처리
func generateData(size int) []int {
    data := make([]int, size)
    for i := range data {
        data[i] = i
    }
    return data
}

func processSequential(data []int) int64 {
    var sum int64
    for _, v := range data {
        sum += int64(process(v))
    }
    return sum
}

func processParallel(data []int) int64 {
    numCPU := runtime.NumCPU()
    var wg sync.WaitGroup
    var mu sync.Mutex
    
    // 데이터를 CPU 코어 수만큼 분할
    chunkSize := (len(data) + numCPU - 1) / numCPU
    
    var totalSum int64
    
    for i := 0; i < numCPU; i++ {
        wg.Add(1)
        
        go func(start int) {
            defer wg.Done()
            
            end := start + chunkSize
            if end > len(data) {
                end = len(data)
            }
            
            var sum int64
            for j := start; j < end; j++ {
                sum += int64(process(data[j]))
            }
            
            mu.Lock()
            totalSum += sum
            mu.Unlock()
        }(i * chunkSize)
    }
    
    wg.Wait()
    return totalSum
}

func process(n int) int {
    // CPU 작업 시뮬레이션
    result := n
    for i := 0; i < 100; i++ {
        result = (result * 31) % 987654321
    }
    return result
}

// 3. 캐싱
type Calculator struct {
    cache map[int]int
    mu    sync.RWMutex
}

func NewCalculator() *Calculator {
    return &Calculator{
        cache: make(map[int]int),
    }
}

func (c *Calculator) ComputeWithoutCache(n int) int {
    // 복잡한 계산 시뮬레이션
    time.Sleep(10 * time.Millisecond)
    return n * n
}

func (c *Calculator) ComputeWithCache(n int) int {
    // 캐시 확인
    c.mu.RLock()
    if result, ok := c.cache[n]; ok {
        c.mu.RUnlock()
        return result
    }
    c.mu.RUnlock()
    
    // 캐시에 없으면 계산
    result := c.ComputeWithoutCache(n)
    
    // 결과 캐싱
    c.mu.Lock()
    c.cache[n] = result
    c.mu.Unlock()
    
    return result
}
```

✅ **Tip:** 
- 알고리즘 최적화는 성능 향상의 가장 효과적인 방법 중 하나이다.
- 병렬 처리는 CPU 코어를 효율적으로 활용하여 성능을 향상시킬 수 있다.
- 캐싱은 반복적인 계산을 피하고 성능을 크게 향상시킬 수 있다.
- 병렬 처리 시 데이터 경합을 피하기 위해 적절한 동기화 메커니즘을 사용해야 한다.
- 병렬화 오버헤드가 작업 자체보다 클 경우 순차 처리가 더 효율적일 수 있다.

---

## **5️⃣ 데이터베이스 최적화**  
Go 애플리케이션에서 데이터베이스 성능을 최적화하는 방법을 알아보자.

```go
import (
    "context"
    "database/sql"
    "fmt"
    "log"
    "time"
    
    "github.com/go-redis/redis/v8"
    _ "github.com/lib/pq"
)

func main() {
    // PostgreSQL 연결
    db, err := sql.Open("postgres", "host=localhost port=5432 user=postgres password=secret dbname=myapp sslmode=disable")
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()
    
    // 1. 연결 풀 설정
    db.SetMaxOpenConns(25)       // 최대 연결 수
    db.SetMaxIdleConns(25)       // 최대 유휴 연결 수
    db.SetConnMaxLifetime(5 * time.Minute) // 연결 최대 수명
    
    // 2. 쿼리 최적화
    fmt.Println("=== 쿼리 최적화 ===")
    
    // 비효율적인 쿼리
    start := time.Now()
    users, err := getUsers(db)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("사용자 %d명 조회 (비효율적): %v\n", len(users), time.Since(start))
    
    // 최적화된 쿼리
    start = time.Now()
    users, err = getUsersOptimized(db)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("사용자 %d명 조회 (최적화): %v\n", len(users), time.Since(start))
    
    // 3. 준비된 문장 사용
    fmt.Println("\n=== 준비된 문장 ===")
    
    // 준비된 문장 없이
    start = time.Now()
    for i := 1; i <= 100; i++ {
        _, err := getUserWithoutPrepared(db, i)
        if err != nil && err != sql.ErrNoRows {
            log.Fatal(err)
        }
    }
    fmt.Printf("준비된 문장 없이: %v\n", time.Since(start))
    
    // 준비된 문장 사용
    start = time.Now()
    for i := 1; i <= 100; i++ {
        _, err := getUserWithPrepared(db, i)
        if err != nil && err != sql.ErrNoRows {
            log.Fatal(err)
        }
    }
    fmt.Printf("준비된 문장 사용: %v\n", time.Since(start))
    
    // 4. 트랜잭션 사용
    fmt.Println("\n=== 트랜잭션 ===")
    
    // 트랜잭션 없이
    start = time.Now()
    err = insertUsersWithoutTx(db, 100)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("트랜잭션 없이: %v\n", time.Since(start))
    
    // 트랜잭션 사용
    start = time.Now()
    err = insertUsersWithTx(db, 100)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("트랜잭션 사용: %v\n", time.Since(start))
    
    // 5. 캐싱 레이어 추가
    fmt.Println("\n=== 캐싱 레이어 ===")
    
    // Redis 연결
    rdb := redis.NewClient(&redis.Options{
        Addr: "localhost:6379",
    })
    defer rdb.Close()
    
    ctx := context.Background()
    
    // 캐시 없이
    start = time.Now()
    for i := 1; i <= 10; i++ {
        _, err := getUserWithoutCache(ctx, db, rdb, i)
        if err != nil && err != sql.ErrNoRows {
            log.Fatal(err)
        }
    }
    fmt.Printf("캐시 없이: %v\n", time.Since(start))
    
    // 캐시 사용
    start = time.Now()
    for i := 1; i <= 10; i++ {
        _, err := getUserWithCache(ctx, db, rdb, i)
        if err != nil && err != sql.ErrNoRows {
            log.Fatal(err)
        }
    }
    fmt.Printf("캐시 사용: %v\n", time.Since(start))
}

// 사용자 모델
type User struct {
    ID       int
    Username string
    Email    string
    Created  time.Time
}

// 2. 쿼리 최적화
func getUsers(db *sql.DB) ([]User, error) {
    // 비효율적인 쿼리: 모든 열 선택, 정렬 없음
    rows, err := db.Query("SELECT * FROM users")
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    
    var users []User
    for rows.Next() {
        var user User
        if err := rows.Scan(&user.ID, &user.Username, &user.Email, &user.Created); err != nil {
            return nil, err
        }
        users = append(users, user)
    }
    
    return users, rows.Err()
}

func getUsersOptimized(db *sql.DB) ([]User, error) {
    // 최적화된 쿼리: 필요한 열만 선택, 인덱스 사용, LIMIT 추가
    rows, err := db.Query("SELECT id, username, email, created_at FROM users ORDER BY id LIMIT 1000")
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    
    // 슬라이스 사전 할당
    users := make([]User, 0, 1000)
    for rows.Next() {
        var user User
        if err := rows.Scan(&user.ID, &user.Username, &user.Email, &user.Created); err != nil {
            return nil, err
        }
        users = append(users, user)
    }
    
    return users, rows.Err()
}

// 3. 준비된 문장 사용
func getUserWithoutPrepared(db *sql.DB, id int) (*User, error) {
    // 매번 새 쿼리 실행
    query := fmt.Sprintf("SELECT id, username, email, created_at FROM users WHERE id = %d", id)
    row := db.QueryRow(query)
    
    var user User
    err := row.Scan(&user.ID, &user.Username, &user.Email, &user.Created)
    if err != nil {
        return nil, err
    }
    
    return &user, nil
}

func getUserWithPrepared(db *sql.DB, id int) (*User, error) {
    // 준비된 문장 사용
    stmt, err := db.Prepare("SELECT id, username, email, created_at FROM users WHERE id = $1")
    if err != nil {
        return nil, err
    }
    defer stmt.Close()
    
    var user User
    err = stmt.QueryRow(id).Scan(&user.ID, &user.Username, &user.Email, &user.Created)
    if err != nil {
        return nil, err
    }
    
    return &user, nil
}

// 4. 트랜잭션 사용
func insertUsersWithoutTx(db *sql.DB, count int) error {
    // 트랜잭션 없이 개별 쿼리 실행
    for i := 0; i < count; i++ {
        username := fmt.Sprintf("user%d", i)
        email := fmt.Sprintf("user%d@example.com", i)
        
        _, err := db.Exec("INSERT INTO users (username, email, created_at) VALUES ($1, $2, $3)",
                         username, email, time.Now())
        if err != nil {
            return err
        }
    }
    
    return nil
}

func insertUsersWithTx(db *sql.DB, count int) error {
    // 트랜잭션 시작
    tx, err := db.Begin()
    if err != nil {
        return err
    }
    
    // 함수 종료 시 트랜잭션 롤백 (커밋되지 않은 경우)
    defer tx.Rollback()
    
    // 준비된 문장 생성
    stmt, err := tx.Prepare("INSERT INTO users (username, email, created_at) VALUES ($1, $2, $3)")
    if err != nil {
        return err
    }
    defer stmt.Close()
    
    // 여러 쿼리 실행
    for i := 0; i < count; i++ {
        username := fmt.Sprintf("user%d", i)
        email := fmt.Sprintf("user%d@example.com", i)
        
        _, err := stmt.Exec(username, email, time.Now())
        if err != nil {
            return err
        }
    }
    
    // 트랜잭션 커밋
    return tx.Commit()
}

// 5. 캐싱 레이어 추가
func getUserWithoutCache(ctx context.Context, db *sql.DB, rdb *redis.Client, id int) (*User, error) {
    // 데이터베이스에서 직접 조회
    var user User
    err := db.QueryRow("SELECT id, username, email, created_at FROM users WHERE id = $1", id).
           Scan(&user.ID, &user.Username, &user.Email, &user.Created)
    if err != nil {
        return nil, err
    }
    
    return &user, nil
}

func getUserWithCache(ctx context.Context, db *sql.DB, rdb *redis.Client, id int) (*User, error) {
    // 캐시 키 생성
    cacheKey := fmt.Sprintf("user:%d", id)
    
    // 캐시에서 조회
    userData, err := rdb.Get(ctx, cacheKey).Result()
    if err == nil {
        // 캐시 히트
        var user User
        // JSON 역직렬화 등의 작업 (여기서는 생략)
        return &user, nil
    }
    
    // 캐시 미스, 데이터베이스에서 조회
    var user User
    err = db.QueryRow("SELECT id, username, email, created_at FROM users WHERE id = $1", id).
          Scan(&user.ID, &user.Username, &user.Email, &user.Created)
    if err != nil {
        return nil, err
    }
    
    // 결과를 캐시에 저장 (30초 만료)
    // JSON 직렬화 등의 작업 (여기서는 생략)
    userData = fmt.Sprintf("%d:%s:%s", user.ID, user.Username, user.Email)
    rdb.Set(ctx, cacheKey, userData, 30*time.Second)
    
    return &user, nil
}
```

✅ **Tip:** 
- 연결 풀을 적절히 설정하여 데이터베이스 연결 오버헤드를 줄일 수 있다.
- 필요한 열만 선택하고 적절한 인덱스를 사용하여 쿼리 성능을 향상시킬 수 있다.
- prepared statement를 사용하면 쿼리 파싱과 실행 계획 수립에 드는 오버헤드를 줄일 수 있다.
- 트랜잭션을 사용하여 여러 쿼리를 효율적으로 실행할 수 있다.
- 캐싱 레이어를 추가하여 데이터베이스 부하를 줄이고 응답 시간을 단축할 수 있다.