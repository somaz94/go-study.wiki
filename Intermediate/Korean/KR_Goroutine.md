### 📌 Go 고루틴(Goroutine)과 동시성 개념 정리

---

## **1️⃣ 고루틴(Goroutine)이란?**
Go에서 고루틴은 **경량 스레드**로, Go 런타임이 관리하는 가상 스레드이다.  
✅ **`go` 키워드로 함수를 호출하면 새로운 고루틴이 생성된다.**  

```go
package main

import (
    "fmt"
    "time"
)

func printNumbers() {
    for i := 1; i <= 5; i++ {
        fmt.Printf("고루틴: %d\n", i)
        time.Sleep(100 * time.Millisecond)
    }
}

func main() {
    // 고루틴으로 실행
    go printNumbers()
    
    // 메인 루틴에서 실행
    for i := 1; i <= 3; i++ {
        fmt.Printf("메인: %d\n", i)
        time.Sleep(200 * time.Millisecond)
    }
    
    // 고루틴이 완료될 시간을 주기 위해 대기
    time.Sleep(time.Second)
    fmt.Println("프로그램 종료")
}

// 실행 결과:
// 고루틴: 1
// 메인: 1
// 고루틴: 2
// 고루틴: 3
// 메인: 2
// 고루틴: 4
// 고루틴: 5
// 메인: 3
// 프로그램 종료

// 시간순으로 실행 과정을 보면:
// 1. 0ms: "고루틴: 1" 출력
// 2. 거의 동시에: "메인: 1" 출력
// 3. 100ms: "고루틴: 2" 출력 (고루틴이 100ms 대기 후)
// 4. 200ms: "고루틴: 3" 출력 (고루틴이 다시 100ms 대기 후)
// 5. 200ms: "메인: 2" 출력 (메인이 200ms 대기 후)
// 6. 300ms: "고루틴: 4" 출력
// 7. 400ms: "고루틴: 5" 출력
// 8. 400ms: "메인: 3" 출력 (메인이 다시 200ms 대기 후)

```

✅ **Tip:**
- 고루틴은 OS 스레드보다 훨씬 가볍고 효율적 (초기 스택 2KB에서 시작해 필요에 따라 늘어남).
- 하나의 OS 스레드에서 수천 개의 고루틴을 실행할 수 있음.
- Go 런타임 스케줄러가 고루틴을 OS 스레드에 자동으로 분배.
- 비동기적으로 실행되어 동시성(Concurrency) 프로그래밍을 쉽게 구현.
- 메인 함수가 종료되면 모든 고루틴도 함께 종료됨.

✅ **시간 간격 설명:**
- 고루틴: 매 반복마다 100ms 대기
- 메인 루틴: 매 반복마다 200ms 대기
- 따라서 고루틴이 메인 루틴보다 더 자주 실행됨

---

## **2️⃣ 익명 함수 고루틴**
Go에서는 **익명 함수**를 고루틴으로 실행할 수 있다.  
✅ **`go func() { ... }()` 형태로 사용한다.**  

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func main() {
    var wg sync.WaitGroup
    
    // 3개의 고루틴 추가
    wg.Add(3)
    
    // 첫 번째 익명 함수 고루틴
    go func() {
        defer wg.Done() // 완료 시 WaitGroup 카운터 감소
        for i := 0; i < 3; i++ {
            fmt.Println("고루틴 1:", i)
            time.Sleep(50 * time.Millisecond)
        }
    }()
    
    // 두 번째 익명 함수 고루틴 (파라미터 전달)
    go func(name string) {
        defer wg.Done()
        for i := 0; i < 3; i++ {
            fmt.Println(name, ":", i)
            time.Sleep(100 * time.Millisecond)
        }
    }("고루틴 2")
    
    // 세 번째 익명 함수 고루틴 (클로저 변수 사용)
    id := "고루틴 3"
    go func() {
        defer wg.Done()
        for i := 0; i < 3; i++ {
            fmt.Println(id, ":", i)
            time.Sleep(150 * time.Millisecond)
        }
    }()
    
    // 모든 고루틴이 완료될 때까지 대기
    wg.Wait()
    fmt.Println("모든 고루틴 완료")
}

// 실행 결과:
// 고루틴 1: 0
// 고루틴 2: 0
// 고루틴 3: 0
// 고루틴 1: 1
// 고루틴 2: 1
// 고루틴 1: 2
// 고루틴 3: 1
// 고루틴 2: 2
// 고루틴 3: 2
// 모든 고루틴 완료
```

✅ **시간순 실행 과정:**
1. 세 개의 고루틴이 거의 동시에 시작
2. 각각의 Sleep 시간이 다르기 때문에 실행 순서가 다름:
   - 고루틴 1: 50ms 간격
   - 고루틴 2: 100ms 간격
   - 고루틴 3: 150ms 간격
3. WaitGroup으로 모든 고루틴이 완료될 때까지 대기

✅ **Tip:**
- `sync.WaitGroup`을 사용하여 모든 고루틴이 완료될 때까지 대기 가능.
- 익명 함수에 매개변수를 전달할 때는 함수 정의 뒤에 인자를 추가.
- 클로저를 통해 외부 변수에 접근 가능하지만 데이터 경쟁(race condition)에 주의.
- `defer`와 함께 사용하여 고루틴 완료 시 정리 작업 수행 가능.

---

## **3️⃣ 다중 CPU 활용**
Go는 1.5부터 기본적으로 **모든 CPU 코어**를 사용하며, `runtime.GOMAXPROCS()`로 변경 가능하다.  
✅ **여러 CPU를 활용하여 진정한 병렬 처리(Parallelism)를 구현할 수 있다.**  

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
    "time"
)

func heavyComputation(id int, wg *sync.WaitGroup) {
    defer wg.Done()
    
    fmt.Printf("작업 %d 시작 (CPU: %d)\n", id, id%runtime.NumCPU())
    
    // CPU 집약적인 작업 시뮬레이션
    start := time.Now()
    for i := 0; i < 100000000; i++ {
        // 무거운 계산
    }
    
    elapsed := time.Since(start)
    fmt.Printf("작업 %d 완료: %v 소요\n", id, elapsed)
}

func main() {
    // 사용 가능한 CPU 코어 수 출력
    fmt.Printf("시스템의 CPU 코어 수: %d\n", runtime.NumCPU())
    
    // 모든 CPU 코어 사용 설정
    cpus := runtime.NumCPU()
    runtime.GOMAXPROCS(cpus)
    fmt.Printf("GOMAXPROCS 설정: %d\n", cpus)
    
    var wg sync.WaitGroup
    
    // CPU 코어 수만큼 작업 생성
    for i := 0; i < cpus; i++ {
        wg.Add(1)
        go heavyComputation(i, &wg)
    }
    
    // 모든 작업 완료 대기
    wg.Wait()
    fmt.Println("모든 작업 완료")
}

// 실행 결과 (8코어 시스템 기준):
// 시스템의 CPU 코어 수: 8
// GOMAXPROCS 설정: 8
// 작업 0 시작 (CPU: 0)
// 작업 1 시작 (CPU: 1)
// 작업 2 시작 (CPU: 2)
// 작업 3 시작 (CPU: 3)
// 작업 4 시작 (CPU: 4)
// 작업 5 시작 (CPU: 5)
// 작업 6 시작 (CPU: 6)
// 작업 7 시작 (CPU: 7)
// 작업 2 완료: 245.125ms 소요
// 작업 0 완료: 246.333ms 소요
// 작업 4 완료: 247.542ms 소요
// 작업 6 완료: 248.750ms 소요
// 작업 1 완료: 249.958ms 소요
// 작업 3 완료: 251.167ms 소요
// 작업 5 완료: 252.375ms 소요
// 작업 7 완료: 253.583ms 소요
// 모든 작업 완료
```

✅ **실행 과정 설명:**
1. 시스템의 모든 CPU 코어를 활용하도록 설정
2. 각 작업이 서로 다른 CPU 코어에서 동시에 실행됨
3. 실제로 병렬 처리가 이루어지므로 작업들이 거의 비슷한 시간에 완료됨
4. 완료 시간의 약간의 차이는 시스템 부하와 스케줄링에 따른 것

✅ **Tip:**
- `runtime.NumCPU()`로 시스템의 CPU 코어 수 확인 가능.
- Go 1.5부터는 기본적으로 `GOMAXPROCS`가 CPU 코어 수로 설정됨.
- 환경 변수 `GOMAXPROCS`로도 설정 가능.
- CPU 바운드 작업에서는 병렬 처리가 성능 향상에 도움.
- I/O 바운드 작업에서는 CPU 코어 수보다 많은 고루틴을 사용해도 효율적.

---

## **4️⃣ 동시성(Concurrency)과 병렬성(Parallelism)**
Go는 **동시성과 병렬성** 모두를 지원한다.  
✅ **동시성은 여러 작업을 다루는 구조, 병렬성은 여러 작업을 동시에 실행하는 것이다.**  

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
    "time"
)

func concurrent(wg *sync.WaitGroup, id int) {
    defer wg.Done()
    
    // I/O 작업 시뮬레이션 (대기 시간이 많은 작업)
    for i := 0; i < 3; i++ {
        fmt.Printf("동시성 작업 %d: 단계 %d 실행 중\n", id, i)
        time.Sleep(100 * time.Millisecond) // I/O 대기 시뮬레이션
    }
}

func parallel(wg *sync.WaitGroup, id int) {
    defer wg.Done()
    
    // CPU 집약적 작업 시뮬레이션
    fmt.Printf("병렬 작업 %d: 시작\n", id)
    sum := 0
    for i := 0; i < 100000000; i++ {
        sum += i
    }
    fmt.Printf("병렬 작업 %d: 완료 (합계: %d)\n", id, sum)
}

func main() {
    // CPU 코어 수 설정
    cpus := runtime.NumCPU()
    runtime.GOMAXPROCS(cpus)
    fmt.Printf("CPU 코어 수: %d\n\n", cpus)
    
    var wg sync.WaitGroup
    
    // 동시성 예제 (I/O 바운드 작업)
    fmt.Println("=== 동시성(Concurrency) 예제 ===")
    start := time.Now()
    
    for i := 0; i < 5; i++ {
        wg.Add(1)
        go concurrent(&wg, i)
    }
    
    wg.Wait()
    fmt.Printf("동시성 작업 완료: %v 소요\n\n", time.Since(start))
    
    // 병렬성 예제 (CPU 바운드 작업)
    fmt.Println("=== 병렬성(Parallelism) 예제 ===")
    start = time.Now()
    
    for i := 0; i < cpus; i++ {
        wg.Add(1)
        go parallel(&wg, i)
    }
    
    wg.Wait()
    fmt.Printf("병렬 작업 완료: %v 소요\n", time.Since(start))
}

// 실행 결과:
// CPU 코어 수: 8

// === 동시성(Concurrency) 예제 ===
// 동시성 작업 0: 단계 0 실행 중
// 동시성 작업 1: 단계 0 실행 중
// 동시성 작업 2: 단계 0 실행 중
// 동시성 작업 3: 단계 0 실행 중
// 동시성 작업 4: 단계 0 실행 중
// ... (중간 과정 생략) ...
// 동시성 작업 완료: 300ms 소요

// === 병렬성(Parallelism) 예제 ===
// 병렬 작업 0: 시작
// 병렬 작업 1: 시작
// 병렬 작업 2: 시작
// 병렬 작업 3: 시작
// 병렬 작업 4: 시작
// 병렬 작업 5: 시작
// 병렬 작업 6: 시작
// 병렬 작업 7: 시작
// 병렬 작업 2: 완료 (합계: 4999999950000000)
// 병렬 작업 0: 완료 (합계: 4999999950000000)
// ... (나머지 작업 완료) ...
// 병렬 작업 완료: 850ms 소요
```

✅ **실행 과정 차이점:**
1. **동시성 예제**
   - I/O 작업을 시뮬레이션 (time.Sleep 사용)
   - 여러 작업이 번갈아가면서 실행됨
   - CPU를 많이 사용하지 않음
   - 전체 작업 시간이 개별 작업의 합보다 훨씬 짧음

2. **병렬성 예제**
   - CPU 집약적 작업 수행
   - 각 작업이 서로 다른 CPU 코어에서 동시에 실행
   - CPU를 최대한 활용
   - 실제로 동시에 여러 작업이 처리됨

✅ **Tip:**
- 동시성(Concurrency): 여러 작업을 조합하여 처리하는 방식 (구조적 개념).
- 병렬성(Parallelism): 여러 작업을 실제로 동시에 실행하는 것 (실행적 개념).
- I/O 바운드 작업은 동시성으로 효율적 처리 가능.
- CPU 바운드 작업은 병렬성으로 성능 향상 가능.
- "동시성은 한 번에 많은 것을 다루는 것, 병렬성은 한 번에 많은 것을 하는 것" - Rob Pike.
- 동시성은 단일 CPU에서도 구현 가능하지만, 병렬성은 여러 CPU가 필요함.
