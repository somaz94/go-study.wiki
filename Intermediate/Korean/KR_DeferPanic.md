### 📌 Go 지연실행(defer), 패닉(panic), 복구(recover) 개념 정리

---

## **1️⃣ 지연실행 defer**
Go의 **defer** 키워드는 함수가 종료되기 직전에 특정 구문을 실행하도록 예약한다.  
✅ **리소스 해제, 파일 닫기, 뮤텍스 잠금 해제 등에 주로 사용된다.**  

### 1. defer의 기본 동작
```go
func example() {
    fmt.Println("함수 시작")
    
    // defer 문은 선언된 즉시 평가되지만, 실행은 함수가 종료될 때 수행됨
    defer fmt.Println("이 문장은 함수가 종료될 때 실행됩니다")
    
    fmt.Println("함수 실행 중")
    fmt.Println("함수 종료")
}

// 출력:
// 함수 시작
// 함수 실행 중
// 함수 종료
// 이 문장은 함수가 종료될 때 실행됩니다
```

### 2. defer의 실행 순서 (LIFO)
```go
func deferOrder() {
    fmt.Println("시작")
    
    defer fmt.Println("첫 번째 defer")    // 세 번째로 실행
    defer fmt.Println("두 번째 defer")    // 두 번째로 실행
    defer fmt.Println("세 번째 defer")    // 첫 번째로 실행
    
    fmt.Println("종료")
}

// 출력:
// 시작
// 종료
// 세 번째 defer
// 두 번째 defer
// 첫 번째 defer
```

### 3. defer와 매개변수 평가
```go
func deferParams() {
    i := 0
    
    // defer 문이 선언될 때 i의 값(0)이 평가됨
    defer fmt.Println("defer 1:", i)
    
    i++
    // defer 문이 선언될 때 i의 값(1)이 평가됨
    defer fmt.Println("defer 2:", i)
    
    i++
    fmt.Println("현재 i:", i)  // i는 2
}

// 출력:
// 현재 i: 2
// defer 2: 1
// defer 1: 0
```

### 4. 실제 사용 예시
```go
func processFile(filename string) error {
    // 파일 열기
    file, err := os.Open(filename)
    if err != nil {
        return err
    }
    // 함수 종료 시 파일을 반드시 닫음
    defer file.Close()
    
    // 데이터베이스 연결
    db, err := sql.Open("mysql", "user:password@/dbname")
    if err != nil {
        return err
    }
    // 함수 종료 시 DB 연결을 반드시 닫음
    defer db.Close()
    
    // 뮤텍스 잠금
    mu.Lock()
    // 함수 종료 시 뮤텍스를 반드시 해제
    defer mu.Unlock()
    
    // ... 실제 작업 수행 ...
    return nil
}
```

### 5. defer와 에러 처리
```go
func processData() (err error) {
    // named return value를 사용
    defer func() {
        // 에러 발생 시 정리 작업 수행
        if err != nil {
            fmt.Printf("에러 발생: %v\n", err)
            // 추가 정리 작업...
        }
    }()
    
    // ... 작업 수행 ...
    return nil
}
```

✅ **defer의 주요 특징:**
1. **실행 시점**
   - defer 문은 선언 시점에 평가됨
   - 실제 실행은 함수가 종료될 때 수행
   - return 문 실행 후, 함수가 실제로 반환되기 전에 실행

2. **실행 순서**
   - 후입선출(LIFO) 순서로 실행
   - 가장 마지막에 defer된 함수가 가장 먼저 실행
   - 스택(stack) 구조로 관리됨

3. **매개변수 평가**
   - defer 문의 매개변수는 defer 선언 시점에 평가
   - 함수 실행 시점의 값이 아닌 defer 선언 시점의 값 사용
   - 변수의 최종 값이 필요한 경우 클로저 사용

4. **주요 사용 사례**
   - 파일 핸들러 닫기
   - 데이터베이스 연결 종료
   - 뮤텍스 잠금 해제
   - 리소스 정리
   - 에러 처리 및 로깅

5. **장점**
   - 리소스 누수 방지
   - 코드의 안정성 향상
   - 실수로 인한 버그 감소
   - 코드 가독성 향상

---

## **2️⃣ 다중 defer 실행 순서**
여러 **defer** 문이 있는 경우 **스택(LIFO)** 방식으로 실행된다.  
✅ **가장 마지막에 defer된 함수가 가장 먼저 실행된다.**  

```go
package main

import "fmt"

func multipleDefers() {
    fmt.Println("함수 시작")
    
    // 첫 번째 defer
    defer fmt.Println("첫 번째 defer - 세 번째로 실행됨")
    
    // 두 번째 defer
    defer fmt.Println("두 번째 defer - 두 번째로 실행됨")
    
    // 세 번째 defer
    defer fmt.Println("세 번째 defer - 첫 번째로 실행됨")
    
    fmt.Println("defer 이후 로직 실행")
}

func main() {
    multipleDefers()
    
    /* 출력 결과:
    함수 시작
    defer 이후 로직 실행
    세 번째 defer - 첫 번째로 실행됨
    두 번째 defer - 두 번째로 실행됨
    첫 번째 defer - 세 번째로 실행됨
    */
}
```

✅ **Tip:**
- `defer` 는 스택(Stack) 구조로 관리됨.
- 리소스 해제 시 의존성 순서를 자연스럽게 처리할 수 있음.
- 중첩된 리소스(DB 트랜잭션, 파일 핸들 등)를 안전하게 정리할 때 유용함.
- 코드의 가독성을 높이고 리소스 누수를 방지함.

---

## **3️⃣ defer 값 평가 시점**
defer 문의 **인수는 defer가 선언된 시점**에 평가된다.  
✅ **defer 함수 자체는 나중에 실행되지만, 인수는 즉시 평가된다.**  

```go
package main

import "fmt"

func deferEvaluation() {
    i := 1
    
    // defer 선언 시점에 i 값(1)이 평가됨
    defer fmt.Println("defer 1:", i)
    
    i++
    
    // defer 선언 시점에 i 값(2)이 평가됨
    defer fmt.Println("defer 2:", i)
    
    i++
    fmt.Println("함수 내 마지막 i 값:", i)
}

func deferClosure() {
    i := 1
    
    // 클로저를 사용하면 실행 시점의 i 값을 사용
    defer func() { fmt.Println("defer closure:", i) }()
    
    i++
    fmt.Println("함수 내 마지막 i 값:", i)
}

func main() {
    deferEvaluation()
    fmt.Println("---")
    deferClosure()
    
    /* 출력 결과:
    함수 내 마지막 i 값: 3
    defer 2: 2
    defer 1: 1
    ---
    함수 내 마지막 i 값: 2
    defer closure: 2
    */
}
```

✅ **Tip:**
- `defer` 문의 인수는 선언 시점에 평가됨.
- 변수의 최종 값을 사용하려면 클로저(익명 함수)를 사용해야 함.
- 클로저를 사용하면 `defer` 실행 시점의 변수 값을 참조할 수 있음.
- 이 특성을 이해하지 못하면 예상치 못한 결과가 발생할 수 있음.

---

## **4️⃣ panic 함수**
Go의 **panic** 함수는 프로그램의 정상적인 실행을 중단시키는 내장 함수이다.  
✅ **복구할 수 없는 심각한 에러 상황에서 사용된다.**  

```go
package main

import (
    "fmt"
    "strconv"
)

func convertStrToInt(str string) int {
    // 문자열을 정수로 변환
    num, err := strconv.Atoi(str)
    if err != nil {
        // 변환 실패 시 panic 발생
        panic(fmt.Sprintf("숫자 변환 실패: '%s'는 유효한 정수가 아닙니다", str))
    }
    return num
}

func processUserData(data string) {
    fmt.Println("사용자 데이터 처리 시작...")
    
    // defer를 사용한 정리 작업
    defer fmt.Println("사용자 데이터 처리 종료")
    
    // 숫자 변환 시도
    age := convertStrToInt(data)
    fmt.Println("사용자 나이:", age)
}

func main() {
    // 유효한 숫자로 호출
    processUserData("25")
    
    fmt.Println("---")
    
    // 유효하지 않은 입력으로 호출 - panic 발생
    processUserData("abc")
    
    // 이 코드는 실행되지 않음
    fmt.Println("프로그램 종료")
}
```

✅ **Tip:**
- panic은 프로그램의 정상적인 흐름을 중단시킴.
- panic 발생 시 그때까지 등록된 defer 문이 모두 실행됨.
- panic은 콜 스택을 따라 상위 함수로 전파됨.
- 일반적인 에러 처리에는 error 반환을 사용하고, panic은 복구 불가능한 상황에만 사용해야 함.
- 시스템 초기화 실패, 중요한 리소스 획득 실패 등의 상황에 적합함.

---

## **5️⃣ recover 함수**
Go의 **recover** 함수는 panic 상태의 프로그램을 정상 상태로 복구한다.  
✅ **defer 함수 내에서만 효과가 있으며, panic의 값을 반환한다.**  

```go
package main

import (
    "fmt"
    "strconv"
)

func safelyConvert(str string) (n int) {
    // panic 복구를 위한 defer 함수
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("복구됨:", r)
            n = 0 // 오류 시 기본값 설정
        }
    }()
    
    // 문자열을 정수로 변환 시도
    return convertStrToInt(str)
}

func convertStrToInt(str string) int {
    num, err := strconv.Atoi(str)
    if err != nil {
        panic(fmt.Sprintf("숫자 변환 실패: '%s'", str))
    }
    return num
}

func main() {
    // 유효한 숫자
    fmt.Println("결과 1:", safelyConvert("42"))
    
    // 유효하지 않은 입력 - panic이 발생하지만 recover로 복구됨
    fmt.Println("결과 2:", safelyConvert("xyz"))
    
    // 프로그램이 계속 실행됨
    fmt.Println("프로그램이 정상적으로 계속 실행됩니다")
}
```

✅ **Tip:**
- `recover` 는 반드시 `defer` 함수 내에서 호출해야 함.
- `recover` 는 현재 `panic` 값을 반환하고, `panic` 이 없으면 `nil` 반환.
- `recover` 후에는 적절한 에러 처리나 기본값 설정 등의 조치가 필요함.
- 모든 `panic` 을 `recover` 하는 것은 권장되지 않음 - 복구 가능한 상황에만 사용.
- 라이브러리나 패키지에서는 `panic` 을 외부로 노출하지 않도록 `recover` 사용 권장.

---

## **6️⃣ defer, panic, recover 활용 패턴**
**defer, panic, recover**를 함께 사용하여 안전한 에러 처리 패턴을 구현할 수 있다.  
✅ **트랜잭션 관리, 리소스 정리, 에러 로깅 등에 유용하다.**  

```go
package main

import (
    "fmt"
    "sync"
)

// 안전한 맵 래퍼 구현
type SafeMap struct {
    data map[string]interface{}
    mu   sync.Mutex
}

// 새로운 SafeMap 생성
func NewSafeMap() *SafeMap {
    return &SafeMap{
        data: make(map[string]interface{}),
    }
}

// 트랜잭션 스타일 작업 수행
func (sm *SafeMap) DoTransaction(txFunc func() error) (err error) {
    // 뮤텍스 잠금 및 해제
    sm.mu.Lock()
    
    // 함수 종료 시 항상 뮤텍스 해제 및 패닉 복구
    defer func() {
        // 뮤텍스 해제
        sm.mu.Unlock()
        
        // 패닉 복구
        if r := recover(); r != nil {
            // 패닉을 에러로 변환
            err = fmt.Errorf("트랜잭션 패닉: %v", r)
            fmt.Println("트랜잭션 패닉 복구:", r)
        }
    }()
    
    // 트랜잭션 함수 실행
    return txFunc()
}

// 값 설정
func (sm *SafeMap) Set(key string, value interface{}) {
    sm.data[key] = value
}

// 값 조회
func (sm *SafeMap) Get(key string) interface{} {
    return sm.data[key]
}

func main() {
    sm := NewSafeMap()
    
    // 정상 트랜잭션
    err := sm.DoTransaction(func() error {
        sm.Set("name", "홍길동")
        sm.Set("age", 30)
        return nil
    })
    
    if err != nil {
        fmt.Println("트랜잭션 오류:", err)
    } else {
        fmt.Println("트랜잭션 성공")
        fmt.Println("이름:", sm.Get("name"))
        fmt.Println("나이:", sm.Get("age"))
    }
    
    fmt.Println("---")
    
    // 패닉이 발생하는 트랜잭션
    err = sm.DoTransaction(func() error {
        sm.Set("country", "Korea")
        
        // 의도적인 패닉 발생
        panic("의도적인 오류 발생!")
        
        // 이 코드는 실행되지 않음
        sm.Set("city", "Seoul")
        return nil
    })
    
    if err != nil {
        fmt.Println("트랜잭션 오류:", err)
    }
    
    // country는 설정되었지만 city는 설정되지 않음
    fmt.Println("국가:", sm.Get("country"))
    fmt.Println("도시:", sm.Get("city"))
}
```

✅ **Tip:**
- `defer`, `panic`, `recover` 를 함께 사용하여 트랜잭션 스타일의 작업 구현 가능.
- 리소스 관리(락, 파일 핸들, DB 연결 등)에 안전한 패턴 제공.
- 패닉을 에러로 변환하여 상위 호출자에게 전달 가능.
- 라이브러리 개발 시 내부 패닉을 캡슐화하여 안정적인 API 제공 가능.
- 복잡한 초기화 및 정리 로직을 단순화할 수 있음.
