### 📌 Go 채널(Channel) 개념 정리

---

## **1️⃣ 채널(Channel)이란?**
Go에서 채널은 **고루틴 간에 데이터를 주고받는 통로**이다.  
✅ **채널을 쓰면 동기화용 락(lock)을 따로 두지 않아도 데이터를 안전하게 주고받을 수 있다.**  

```go
package main

import "fmt"

func main() {
    // 정수형 채널 생성
    messages := make(chan int)
    
    // 고루틴에서 채널로 데이터 보내기
    go func() {
        fmt.Println("고루틴: 채널에 5 전송")
        messages <- 5 // 채널에 5를 보냄
    }()
    
    // 채널에서 데이터 받기
    msg := <-messages
    fmt.Println("메인: 채널에서", msg, "수신")

}


// 실행 결과:
// 고루틴: 채널에 5 전송
// 메인: 채널에서 5 수신

```

✅ **Tip:**
- 채널은 `make(chan T)` 함수로 생성 (T는 채널에서 주고받을 데이터 타입).
- 채널로 데이터 보내기: `channel <- value`.
- 채널에서 데이터 받기: `value := <-channel`.
- 버퍼 없는(unbuffered) 채널은 동기식으로 동작해, 송신자와 수신자가 모두 준비될 때까지 대기.
- 채널은 FIFO(First In First Out) 구조로 데이터가 전송된 순서대로 수신됨.

---

## **2️⃣ 버퍼 채널(Buffered Channel)**
Go에서 **버퍼 채널**은 지정된 용량만큼 데이터를 저장할 수 있는 채널이다.  
✅ **수신자가 준비되지 않아도 버퍼가 가득 차기 전까지는 송신이 가능하다.**  

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    // 버퍼 크기가 3인 문자열 채널 생성
    messages := make(chan string, 3)
    
    // 채널에 데이터 보내기 (버퍼가 가득 차기 전까지 블로킹되지 않음)
    messages <- "첫 번째 메시지"
    messages <- "두 번째 메시지"
    messages <- "세 번째 메시지"
    
    // 버퍼가 가득 찬 상태에서 추가 송신 시도
    go func() {
        fmt.Println("고루틴: 네 번째 메시지 전송 시도...")
        time.Sleep(1 * time.Second) // 잠시 대기
        messages <- "네 번째 메시지" // 버퍼가 비워질 때까지 블로킹됨
        fmt.Println("고루틴: 네 번째 메시지 전송 완료!")
    }()
    
    // 채널에서 데이터 읽기
    fmt.Println("수신:", <-messages)
    time.Sleep(2 * time.Second) // 잠시 대기
    fmt.Println("수신:", <-messages)
    fmt.Println("수신:", <-messages)
    fmt.Println("수신:", <-messages)

}


// 실행 결과:
// 수신: 첫 번째 메시지
// 고루틴: 네 번째 메시지 전송 시도...
// 수신: 두 번째 메시지
// 수신: 세 번째 메시지
// 고루틴: 네 번째 메시지 전송 완료!
// 수신: 네 번째 메시지


```

✅ **Tip:**
- 버퍼 채널은 `make(chan T, size)` 함수로 생성 (size는 버퍼 크기).
- 버퍼가 가득 차면 송신 작업이 블로킹됨.
- 버퍼가 비어있으면 수신 작업이 블로킹됨.
- `len(ch)`로 현재 버퍼에 있는 데이터 수, `cap(ch)`로 버퍼 용량 확인 가능.
- 버퍼 채널은 비동기적 통신에 유용하지만, 메모리 사용량에 주의해야 함.

---

## **3️⃣ 채널 방향(Direction)**
Go에서 **채널 방향**을 지정하여 송신 전용 또는 수신 전용 채널을 만들 수 있다.  
✅ **함수 매개변수로 채널을 전달할 때 방향을 제한하여 안전성을 높일 수 있다.**  

```go
package main

import "fmt"

// 송신 전용 채널 매개변수 (chan<-)
func send(ch chan<- string, message string) {
    fmt.Println("송신 함수: 메시지 전송 중...")
    ch <- message
}

// 수신 전용 채널 매개변수 (<-chan)
func receive(ch <-chan string) string {
    fmt.Println("수신 함수: 메시지 수신 대기 중...")
    return <-ch
}

func main() {
    // 양방향 채널 생성
    ch := make(chan string, 1)
    
    // 송신 전용으로 전달
    go send(ch, "안녕하세요!")
    
    // 수신 전용으로 전달
    message := receive(ch)
    
    fmt.Println("메인: 수신한 메시지 -", message)
    
    // 컴파일 에러 예시 (주석 해제하면 에러 발생)
    // 송신 전용 채널에서 수신 시도
    // sendCh := make(chan<- string)
    // <-sendCh // 에러: receive from send-only channel
    
    // 수신 전용 채널에 송신 시도
    // receiveCh := make(<-chan string)
    // receiveCh <- "테스트" // 에러: send to receive-only channel


}

// 실행 결과:
// 송신 함수: 메시지 전송 중...
// 수신 함수: 메시지 수신 대기 중...
// 메인: 수신한 메시지 - 안녕하세요!

```

✅ **Tip:**
- 송신 전용 채널: `chan<- T` (화살표가 채널 쪽으로).
- 수신 전용 채널: `<-chan T` (화살표가 채널에서 나오는 방향).
- 양방향 채널은 송신 또는 수신 전용 채널로 변환 가능하지만, 그 반대는 불가능.
- 채널 방향을 제한하면 의도하지 않은 채널 사용을 컴파일 시점에 방지할 수 있음.
- 함수가 채널을 어떻게 사용할지 명확하게 표현하여 코드 가독성 향상.

---

## **4️⃣ 채널 닫기(Close)**
Go에서 **채널을 닫으면** 더 이상 데이터를 보낼 수 없지만, 남아있는 데이터는 계속 수신할 수 있다.  
✅ **닫힌 채널에서 수신 시 두 번째 반환값으로 채널 상태를 확인할 수 있다.**  

```go
package main

import "fmt"

func producer(ch chan int) {
    for i := 0; i < 5; i++ {
        ch <- i
        fmt.Printf("생산자: %d 전송\n", i)
    }
    close(ch) // 채널 닫기
    fmt.Println("생산자: 채널 닫힘")
}

func main() {
    ch := make(chan int, 5)
    
    // 생산자 고루틴 시작
    go producer(ch)
    
    // 방법 1: 채널 상태 확인하며 수신
    fmt.Println("\n=== 방법 1: 채널 상태 확인 ===")
    for {
        value, ok := <-ch
        if !ok {
            fmt.Println("소비자: 채널이 닫혔습니다.")
            break
        }
        fmt.Printf("소비자: %d 수신 (채널 열림: %t)\n", value, ok)
    }
    
    // 다시 채널 생성 및 생산자 실행
    ch = make(chan int, 5)
    go producer(ch)
    
    // 방법 2: range 사용하여 수신
    fmt.Println("\n=== 방법 2: range 사용 ===")
    for value := range ch {
        fmt.Printf("소비자: %d 수신\n", value)
    }
    fmt.Println("소비자: 채널이 닫혔습니다.")
    
    // 닫힌 채널에서 수신
    ch2 := make(chan int)
    close(ch2)
    value, ok := <-ch2
    fmt.Printf("닫힌 빈 채널에서 수신: 값=%d, 열림=%t\n", value, ok)

}

// 실행 결과:
// === 방법 1: 채널 상태 확인 ===
// 생산자: 0 전송
// 소비자: 0 수신 (채널 열림: true)
// 생산자: 1 전송
// 소비자: 1 수신 (채널 열림: true)
// 생산자: 2 전송
// 소비자: 2 수신 (채널 열림: true)
// 생산자: 3 전송
// 소비자: 3 수신 (채널 열림: true)
// 생산자: 4 전송
// 소비자: 4 수신 (채널 열림: true)
// 생산자: 채널 닫힘
// 소비자: 채널이 닫혔습니다.

// === 방법 2: range 사용 ===
// 생산자: 0 전송
// 소비자: 0 수신
// 생산자: 1 전송
// 소비자: 1 수신
// 생산자: 2 전송
// 소비자: 2 수신
// 생산자: 3 전송
// 소비자: 3 수신
// 생산자: 4 전송
// 소비자: 4 수신
// 생산자: 채널 닫힘
// 소비자: 채널이 닫혔습니다.

```

✅ **Tip:**
- `close(ch)` 함수로 채널을 닫을 수 있음.
- 닫힌 채널에 데이터를 보내면 패닉(panic) 발생.
- 닫힌 채널에서 버퍼의 값을 모두 받은 뒤에는 `value, ok := <-ch`의 ok가 false가 됨.
- 닫힌 빈 채널에서 수신하면 해당 타입의 제로값과 false 반환.
- `for range` 루프는 채널이 닫힐 때까지 자동으로 값을 수신.
- 채널은 보통 송신자가 닫아야 함 (수신자가 닫으면 송신 쪽에서 패닉이 발생할 수 있음).

---

## **5️⃣ select 문**
Go의 **select 문**은 여러 채널 작업 중 준비된 것을 처리할 수 있게 해준다.  
✅ **여러 채널에서 동시에 데이터를 기다리거나 논블로킹 채널 작업을 구현할 수 있다.**  

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)
    
    // 첫 번째 채널에 데이터 보내기
    go func() {
        time.Sleep(1 * time.Second)
        ch1 <- "채널 1에서 수신"
    }()
    
    // 두 번째 채널에 데이터 보내기
    go func() {
        time.Sleep(2 * time.Second)
        ch2 <- "채널 2에서 수신"
    }()
    
    // 기본 select 사용
    fmt.Println("=== 기본 select ===")
    for i := 0; i < 2; i++ {
        select {
        case msg1 := <-ch1:
            fmt.Println(msg1)
        case msg2 := <-ch2:
            fmt.Println(msg2)
        }
    }
    
    // 타임아웃 구현
    fmt.Println("\n=== 타임아웃 구현 ===")
    ch3 := make(chan string)
    go func() {
        time.Sleep(3 * time.Second)
        ch3 <- "채널 3에서 수신"
    }()
    
    select {
    case msg := <-ch3:
        fmt.Println(msg)
    case <-time.After(1 * time.Second):
        fmt.Println("타임아웃: 1초 동안 응답 없음")
    }
    
    // 논블로킹 채널 작업
    fmt.Println("\n=== 논블로킹 채널 작업 ===")
    ch4 := make(chan string)
    
    select {
    case msg := <-ch4:
        fmt.Println("수신된 메시지:", msg)
    default:
        fmt.Println("수신할 메시지가 없음 (논블로킹)")
    }
    
    // 채널 선택 우선순위
    fmt.Println("\n=== 채널 선택 우선순위 ===")
    ch5 := make(chan string)
    ch6 := make(chan string)
    
    go func() {
        ch5 <- "채널 5 메시지"
        ch6 <- "채널 6 메시지"
    }()
    
    time.Sleep(100 * time.Millisecond)
    
    // 첫 번째 case가 항상 우선
    select {
    case msg := <-ch5:
        fmt.Println("우선 처리:", msg)
    case msg := <-ch6:
        fmt.Println("후순위 처리:", msg)
    }
}

// 실행 결과:
// === 기본 select ===
// 채널 1에서 수신
// 채널 2에서 수신

// === 타임아웃 구현 ===
// 타임아웃: 1초 동안 응답 없음

// === 논블로킹 채널 작업 ===
// 수신할 메시지가 없음 (논블로킹)

// === 채널 선택 우선순위 ===
// 우선 처리: 채널 5 메시지

```

✅ **Tip:**
- `select`는 준비된 채널 작업이 있을 때까지 블로킹됨.
- 여러 채널이 동시에 준비되면 무작위로 하나를 선택.
- `default` 케이스가 있으면 준비된 채널이 하나도 없을 때 즉시 실행 (논블로킹).
- `time.After()`와 함께 사용하여 타임아웃 구현 가능.
- 빈 `select {}`는 영원히 블로킹됨 (다른 고루틴도 모두 멈춰 있으면 데드락으로 종료).
- 채널 닫기와 함께 사용하여 종료 신호 처리 가능.
- 복잡한 동시성 패턴을 구현하는 데 매우 유용함.

---

## **6️⃣ 채널 활용 패턴**
Go 채널은 **다양한 동시성 패턴**을 구현하는 데 사용된다.  
✅ **파이프라인, 팬아웃/팬인, 작업 분배 등 다양한 패턴을 구현할 수 있다.**  

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

// 파이프라인 패턴: 생성 -> 처리 -> 소비
func pipeline() {
    // 생성 단계: 숫자 생성
    generator := func(nums ...int) <-chan int {
        out := make(chan int)
        go func() {
            defer close(out)
            for _, n := range nums {
                out <- n
            }
        }()
        return out
    }
    
    // 처리 단계: 제곱 계산
    square := func(in <-chan int) <-chan int {
        out := make(chan int)
        go func() {
            defer close(out)
            for n := range in {
                out <- n * n
            }
        }()
        return out
    }
    
    // 파이프라인 실행
    c := generator(1, 2, 3, 4, 5)
    out := square(c)
    
    // 결과 출력
    fmt.Println("=== 파이프라인 패턴 ===")
    for n := range out {
        fmt.Printf("%d ", n)
    }
    fmt.Println()
}

// 팬아웃/팬인 패턴: 작업을 여러 고루틴으로 분산 후 결과 수집
func fanOutFanIn() {
    fmt.Println("\n=== 팬아웃/팬인 패턴 ===")
    
    // 작업 생성
    jobs := make(chan int, 5)
    for i := 1; i <= 5; i++ {
        jobs <- i
    }
    close(jobs)
    
    // 결과 채널
    results := make(chan string, 5)
    
    // 팬아웃: 3개의 워커 고루틴 시작
    var wg sync.WaitGroup
    worker := func(id int) {
        defer wg.Done()
        for job := range jobs {
            time.Sleep(100 * time.Millisecond) // 작업 시뮬레이션
            results <- fmt.Sprintf("워커 %d: 작업 %d 완료", id, job)
        }
    }
    
    wg.Add(3)
    for i := 1; i <= 3; i++ {
        go worker(i)
    }
    
    // 모든 워커가 완료될 때까지 대기 후 결과 채널 닫기
    go func() {
        wg.Wait()
        close(results)
    }()
    
    // 팬인: 결과 수집
    for result := range results {
        fmt.Println(result)
    }
}

// 작업 취소 패턴: 컨텍스트 사용
func cancellation() {
    fmt.Println("\n=== 작업 취소 패턴 ===")
    
    // 취소 채널
    done := make(chan struct{})
    
    // 취소 가능한 작업
    go func() {
        for {
            select {
            case <-done:
                fmt.Println("작업 취소됨")
                return
            default:
                fmt.Println("작업 실행 중...")
                time.Sleep(500 * time.Millisecond)
            }
        }
    }()
    
    // 2초 후 작업 취소
    time.Sleep(2 * time.Second)
    close(done)
    time.Sleep(1 * time.Second) // 작업이 종료되는 것을 확인하기 위한 대기
}

func main() {
    pipeline()
    fanOutFanIn()
    cancellation()
}


// 실행 결과:
// === 파이프라인 패턴 ===
// 1 4 9 16 25

// === 팬아웃/팬인 패턴 ===
// 워커 1: 작업 1 완료
// 워커 2: 작업 2 완료
// 워커 3: 작업 3 완료
// 워커 1: 작업 4 완료
// 워커 2: 작업 5 완료

// === 작업 취소 패턴 ===
// 작업 실행 중...
// 작업 실행 중...
// 작업 실행 중...
// 작업 실행 중...
// 작업 취소됨

```

✅ **Tip:**
- 파이프라인 패턴: 데이터 처리 단계를 연결하여 효율적인 처리 흐름 구성.
- 팬아웃/팬인: 작업을 여러 고루틴으로 분산하여 병렬 처리 후 결과 수집.
- 작업 취소: done 채널을 사용하여 실행 중인 고루틴에 취소 신호 전달.
- 제한된 병렬성: 버퍼 채널을 사용하여 동시에 실행되는 고루틴 수 제한.
- 멀티플렉싱: select를 사용하여 여러 채널을 하나의 고루틴에서 처리.
- 채널은 동시성 프로그래밍의 강력한 도구이지만, 복잡한 패턴은 디버깅이 어려울 수 있음.
- 채널 사용 시 데드락과 고루틴 누수에 주의해야 함.
