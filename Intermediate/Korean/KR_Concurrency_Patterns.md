### 📌 Go 동시성 패턴

---

## **1️⃣ 워커 풀 패턴**  
워커 풀은 작업을 병렬로 처리하기 위해 고정된 수의 고루틴을 사용하는 패턴이다.

```go
import (
    "fmt"
    "sync"
    "time"
)

// 작업 구조체
type Job struct {
    ID       int
    Data     string
    Duration time.Duration
}

// 결과 구조체
type Result struct {
    JobID  int
    Output string
}

func main() {
    // 작업 및 결과 채널
    jobs := make(chan Job, 100)
    results := make(chan Result, 100)
    
    // 워커 풀 시작 (5개의 워커)
    var wg sync.WaitGroup
    for w := 1; w <= 5; w++ {
        wg.Add(1)
        go worker(w, jobs, results, &wg)
    }
    
    // 작업 생성 및 전송
    go func() {
        for i := 1; i <= 20; i++ {
            job := Job{
                ID:       i,
                Data:     fmt.Sprintf("작업 데이터 %d", i),
                Duration: time.Duration(i%3+1) * time.Second,
            }
            jobs <- job
            fmt.Printf("작업 %d 전송됨\n", i)
        }
        close(jobs)  // 모든 작업이 전송되면 채널 닫기
    }()
    
    // 결과 수집을 위한 고루틴
    go func() {
        wg.Wait()    // 모든 워커가 종료될 때까지 대기
        close(results)  // 결과 채널 닫기
    }()
    
    // 결과 처리
    for result := range results {
        fmt.Printf("결과: 작업 %d - %s\n", result.JobID, result.Output)
    }
}

// 워커 함수
func worker(id int, jobs <-chan Job, results chan<- Result, wg *sync.WaitGroup) {
    defer wg.Done()
    
    for job := range jobs {
        fmt.Printf("워커 %d: 작업 %d 시작\n", id, job.ID)
        
        // 작업 처리 시뮬레이션
        time.Sleep(job.Duration)
        
        // 결과 전송
        results <- Result{
            JobID:  job.ID,
            Output: fmt.Sprintf("작업 %d 완료 (워커 %d)", job.ID, id),
        }
        
        fmt.Printf("워커 %d: 작업 %d 완료\n", id, job.ID)
    }
    
    fmt.Printf("워커 %d: 종료\n", id)
}
```

✅ **Tip:** 
- 워커 풀은 CPU 바운드 작업이나 I/O 바운드 작업을 병렬로 처리하는 데 유용하다.
- 워커 수는 일반적으로 CPU 코어 수에 맞추거나 I/O 작업의 경우 더 많이 설정한다.
- 채널을 사용하여 작업을 분배하고 결과를 수집한다.
- `sync.WaitGroup`을 사용하여 모든 워커가 종료될 때까지 대기한다.

---

## **2️⃣ 팬인/팬아웃 패턴**  
팬아웃은 여러 고루틴에 작업을 분배하고, 팬인은 여러 고루틴의 결과를 하나의 채널로 수집하는 패턴이다.

```go
import (
    "fmt"
    "math/rand"
    "sync"
    "time"
)

func main() {
    // 작업 생성
    jobs := generateJobs(10)
    
    // 팬아웃: 작업을 여러 고루틴으로 분배
    c1 := fanOut(jobs, 3)
    
    // 팬인: 여러 채널의 결과를 하나의 채널로 수집
    results := fanIn(c1...)
    
    // 결과 처리
    for result := range results {
        fmt.Println("최종 결과:", result)
    }
}

// 작업 생성 함수
func generateJobs(n int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for i := 1; i <= n; i++ {
            out <- i
            fmt.Printf("작업 생성: %d\n", i)
        }
    }()
    return out
}

// 팬아웃: 하나의 채널을 여러 고루틴으로 분배
func fanOut(in <-chan int, n int) []<-chan string {
    channels := make([]<-chan string, n)
    for i := 0; i < n; i++ {
        channels[i] = processJobs(in, i)
    }
    return channels
}

// 작업 처리 함수
func processJobs(in <-chan int, workerID int) <-chan string {
    out := make(chan string)
    go func() {
        defer close(out)
        for job := range in {
            // 작업 처리 시뮬레이션
            processingTime := time.Duration(rand.Intn(1000)) * time.Millisecond
            time.Sleep(processingTime)
            
            result := fmt.Sprintf("작업 %d (워커 %d): %dms 소요", job, workerID, processingTime.Milliseconds())
            fmt.Printf("처리 완료: %s\n", result)
            
            out <- result
        }
    }()
    return out
}

// 팬인: 여러 채널을 하나의 채널로 병합
func fanIn(channels ...<-chan string) <-chan string {
    var wg sync.WaitGroup
    out := make(chan string)
    
    // 각 입력 채널에 대한 고루틴 생성
    wg.Add(len(channels))
    for _, ch := range channels {
        go func(c <-chan string) {
            defer wg.Done()
            for msg := range c {
                out <- msg
            }
        }(ch)
    }
    
    // 모든 입력 채널이 닫히면 출력 채널도 닫기
    go func() {
        wg.Wait()
        close(out)
    }()
    
    return out
}
```

✅ **Tip:** 
- 팬아웃은 작업을 병렬로 처리하여 처리량을 높인다.
- 팬인은 여러 소스에서 결과를 수집하여 단일 스트림으로 병합한다.
- 이 패턴은 데이터 파이프라인 구축에 유용하다.
- 채널을 함수의 반환 값으로 사용하면 파이프라인 단계를 쉽게 연결할 수 있다.

---

## **3️⃣ 파이프라인 패턴**  
파이프라인은 한 단계의 출력이 다음 단계의 입력이 되는 일련의 처리 단계를 구성하는 패턴이다.

```go
import (
    "fmt"
    "math"
)

func main() {
    // 파이프라인 구성
    // 1. 숫자 생성
    numbers := generate(1, 10)
    
    // 2. 제곱 계산
    squares := square(numbers)
    
    // 3. 짝수만 필터링
    evens := filter(squares, func(n int) bool {
        return n%2 == 0
    })
    
    // 4. 결과 출력
    for n := range evens {
        fmt.Println(n)
    }
}

// 숫자 생성 단계
func generate(start, end int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for i := start; i <= end; i++ {
            out <- i
        }
    }()
    return out
}

// 제곱 계산 단계
func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            out <- n * n
        }
    }()
    return out
}

// 필터링 단계
func filter(in <-chan int, f func(int) bool) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            if f(n) {
                out <- n
            }
        }
    }()
    return out
}

// 더 복잡한 파이프라인 예제
func complexPipeline() {
    // 1. 숫자 생성
    numbers := generate(1, 100)
    
    // 2. 제곱근 계산
    roots := applyFunc(numbers, func(n int) float64 {
        return math.Sqrt(float64(n))
    })
    
    // 3. 반올림
    rounded := applyFunc(roots, func(n float64) float64 {
        return math.Round(n)
    })
    
    // 4. 정수로 변환
    integers := applyFunc(rounded, func(n float64) int {
        return int(n)
    })
    
    // 5. 소수만 필터링
    primes := filter(integers, isPrime)
    
    // 결과 처리
    for p := range primes {
        fmt.Println("소수:", p)
    }
}

// 함수 적용 단계 (제네릭 버전)
func applyFunc[T, R any](in <-chan T, f func(T) R) <-chan R {
    out := make(chan R)
    go func() {
        defer close(out)
        for x := range in {
            out <- f(x)
        }
    }()
    return out
}

// 소수 판별 함수
func isPrime(n int) bool {
    if n <= 1 {
        return false
    }
    if n <= 3 {
        return true
    }
    if n%2 == 0 || n%3 == 0 {
        return false
    }
    for i := 5; i*i <= n; i += 6 {
        if n%i == 0 || n%(i+2) == 0 {
            return false
        }
    }
    return true
}
```

✅ **Tip:** 
- 파이프라인은 복잡한 데이터 처리를 작은 단계로 나누어 관리하기 쉽게 만든다.
- 각 단계는 독립적으로 동작하며, 고루틴으로 병렬 처리된다.
- 채널을 통해 데이터가 흐르므로 메모리 효율적이다.
- Go 1.18부터는 제네릭을 사용하여 더 유연한 파이프라인을 구성할 수 있다.

---

## **4️⃣ 세마포어 패턴**  
세마포어는 동시에 실행되는 고루틴의 수를 제한하는 패턴이다.

```go
import (
    "context"
    "fmt"
    "sync"
    "time"
)

// 세마포어 구현
type Semaphore chan struct{}

// 세마포어 획득
func (s Semaphore) Acquire() {
    s <- struct{}{}
}

// 세마포어 해제
func (s Semaphore) Release() {
    <-s
}

func main() {
    // 최대 3개의 고루틴만 동시에 실행되도록 제한
    sem := make(Semaphore, 3)
    var wg sync.WaitGroup
    
    // 10개의 작업 실행
    for i := 1; i <= 10; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            
            fmt.Printf("작업 %d: 세마포어 획득 시도\n", id)
            sem.Acquire()
            defer sem.Release()
            
            fmt.Printf("작업 %d: 실행 중\n", id)
            // 작업 시뮬레이션
            time.Sleep(2 * time.Second)
            fmt.Printf("작업 %d: 완료\n", id)
        }(i)
    }
    
    wg.Wait()
    fmt.Println("모든 작업 완료")
    
    // 버퍼 채널을 사용한 간단한 세마포어
    simpleSemaphore()
}

// 버퍼 채널을 직접 사용한 세마포어 예제
func simpleSemaphore() {
    // 최대 2개의 고루틴만 동시에 실행되도록 제한
    sem := make(chan struct{}, 2)
    var wg sync.WaitGroup
    
    for i := 1; i <= 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            
            // 세마포어 획득
            sem <- struct{}{}
            defer func() { <-sem }() // 세마포어 해제
            
            fmt.Printf("간단한 작업 %d: 실행 중\n", id)
            time.Sleep(1 * time.Second)
            fmt.Printf("간단한 작업 %d: 완료\n", id)
        }(i)
    }
    
    wg.Wait()
}

// 컨텍스트와 함께 사용하는 세마포어 예제
func semaphoreWithContext() {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    
    sem := make(Semaphore, 3)
    var wg sync.WaitGroup
    
    for i := 1; i <= 10; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            
            // 세마포어 획득 시도 (컨텍스트 타임아웃 적용)
            select {
            case sem <- struct{}{}:
                defer func() { <-sem }() // 세마포어 해제
                
                fmt.Printf("컨텍스트 작업 %d: 실행 중\n", id)
                time.Sleep(2 * time.Second)
                fmt.Printf("컨텍스트 작업 %d: 완료\n", id)
                
            case <-ctx.Done():
                fmt.Printf("컨텍스트 작업 %d: 타임아웃으로 취소됨\n", id)
                return
            }
        }(i)
    }
    
    wg.Wait()
}
```

✅ **Tip:** 
- 세마포어는 동시에 실행되는 고루틴의 수를 제한하여 리소스 사용을 제어한다.
- 버퍼 채널을 사용하여 간단하게 구현할 수 있다.
- 외부 API 호출, 데이터베이스 연결 등 제한된 리소스에 접근할 때 유용하다.
- 컨텍스트와 함께 사용하면 타임아웃이나 취소 기능을 추가할 수 있다.

---

## **5️⃣ 에러 그룹 패턴**  
에러 그룹은 여러 고루틴에서 발생하는 에러를 수집하고 처리하는 패턴이다.

```go
import (
    "context"
    "fmt"
    "math/rand"
    "sync"
    "time"
    
    "golang.org/x/sync/errgroup"
)

func main() {
    // 기본 에러 그룹 사용
    basicErrorGroup()
    
    // 컨텍스트와 함께 사용
    errorGroupWithContext()
    
    // 수동 구현 예제
    manualErrorHandling()
}

// 기본 에러 그룹 사용 예제
func basicErrorGroup() {
    var g errgroup.Group
    
    // 여러 고루틴 실행
    for i := 1; i <= 5; i++ {
        id := i
        g.Go(func() error {
            return processTask(id)
        })
    }
    
    // 모든 고루틴이 완료될 때까지 대기하고 에러 확인
    if err := g.Wait(); err != nil {
        fmt.Println("에러 발생:", err)
    } else {
        fmt.Println("모든 작업 성공적으로 완료")
    }
}

// 작업 처리 함수 (랜덤하게 에러 발생)
func processTask(id int) error {
    fmt.Printf("작업 %d 시작\n", id)
    time.Sleep(time.Duration(rand.Intn(1000)) * time.Millisecond)
    
    // 20% 확률로 에러 발생
    if rand.Intn(5) == 0 {
        return fmt.Errorf("작업 %d 실패", id)
    }
    
    fmt.Printf("작업 %d 완료\n", id)
    return nil
}

// 컨텍스트와 함께 에러 그룹 사용
func errorGroupWithContext() {
    // 컨텍스트와 에러 그룹 생성
    ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
    defer cancel()
    
    g, ctx := errgroup.WithContext(ctx)
    
    // 작업 채널 생성
    tasks := make(chan int, 10)
    go func() {
        defer close(tasks)
        for i := 1; i <= 10; i++ {
            tasks <- i
        }
    }()
    
    // 워커 고루틴 시작
    for i := 0; i < 3; i++ {
        g.Go(func() error {
            for {
                select {
                case task, ok := <-tasks:
                    if !ok {
                        return nil // 채널이 닫힘
                    }
                    
                    // 작업 처리
                    if err := processTaskWithContext(ctx, task); err != nil {
                        return err
                    }
                    
                case <-ctx.Done():
                    return ctx.Err()
                }
            }
        })
    }
    
    // 결과 대기
    if err := g.Wait(); err != nil {
        fmt.Println("컨텍스트 에러 그룹:", err)
    } else {
        fmt.Println("컨텍스트 에러 그룹: 모든 작업 완료")
    }
}

// 컨텍스트를 사용하는 작업 처리 함수
func processTaskWithContext(ctx context.Context, id int) error {
    fmt.Printf("컨텍스트 작업 %d 시작\n", id)
    
    select {
    case <-time.After(time.Duration(rand.Intn(3000)) * time.Millisecond):
        // 작업 완료
        fmt.Printf("컨텍스트 작업 %d 완료\n", id)
        return nil
        
    case <-ctx.Done():
        fmt.Printf("컨텍스트 작업 %d 취소됨: %v\n", id, ctx.Err())
        return ctx.Err()
    }
}

// 수동으로 에러 처리 구현
func manualErrorHandling() {
    var wg sync.WaitGroup
    errCh := make(chan error, 5)
    
    // 작업 실행
    for i := 1; i <= 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            
            if err := processTask(id); err != nil {
                errCh <- err
            }
        }(i)
    }
    
    // 고루틴 완료 대기 및 채널 닫기
    go func() {
        wg.Wait()
        close(errCh)
    }()
    
    // 에러 수집
    var errs []error
    for err := range errCh {
        errs = append(errs, err)
    }
    
    // 에러 처리
    if len(errs) > 0 {
        fmt.Printf("수동 에러 처리: %d개의 에러 발생\n", len(errs))
        for i, err := range errs {
            fmt.Printf("에러 %d: %v\n", i+1, err)
        }
    } else {
        fmt.Println("수동 에러 처리: 모든 작업 성공")
    }
}
```

✅ **Tip:** 
- `golang.org/x/sync/errgroup` 패키지는 여러 고루틴의 에러를 처리하는 편리한 방법을 제공한다.
- 모든 고루틴이 끝나면 `Wait()` 메서드가 처음 발생한 에러를 반환한다.
- 컨텍스트와 함께 사용하면 한 고루틴에서 에러가 발생했을 때 다른 고루틴을 취소할 수 있다.
- 수동으로 구현할 경우 채널을 사용하여 에러를 수집할 수 있다.
