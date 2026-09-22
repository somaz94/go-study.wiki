### 📌 Go 에러(Error) 처리 개념 정리

---

## **1️⃣ Go 에러 인터페이스**
Go에서 에러는 **error 인터페이스**를 통해 표현된다.  
✅ **error는 단 하나의 메서드를 가진 내장 인터페이스이다.**  

```go
// Go 내장 error 인터페이스
type error interface {
    Error() string
}
```

✅ **Tip:**
- error는 Go의 내장 인터페이스로, 별도 import 없이 사용 가능.
- `Error()` 메서드는 에러 메시지를 문자열로 반환.
- 모든 에러 타입은 이 인터페이스를 구현해야 함.
- `nil error` 는 에러가 없음을 의미함.

---

## **2️⃣ 기본 에러 처리**
Go에서는 **함수가 결과값과 에러를 함께 반환**하는 패턴을 사용한다.  
✅ **에러 발생 여부는 반환된 error 값이 nil인지 확인하여 판단한다.**  

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    // 파일 읽기 시도
    data, err := os.ReadFile("config.json")
    
    // 에러 체크
    if err != nil {
        fmt.Println("파일 읽기 오류:", err)
        return
    }
    
    // 정상 처리
    fmt.Printf("파일 내용 (%d bytes):\n%s\n", len(data), data)
}
```

✅ **Tip:**
- Go 함수는 마지막 반환값으로 error를 반환하는 관례가 있음.
- 항상 `err != nil` 체크를 통해 에러 발생 여부를 확인해야 함.
- 에러 발생 시 일반적으로 추가 작업을 중단하고 에러를 처리하거나 상위로 전파.
- 에러 메시지는 `err.Error()` 로 문자열 형태로 얻을 수 있음.

---

## **3️⃣ 에러 생성 방법**
Go에서 에러를 생성하는 **여러 방법**이 있다.  
✅ **`errors.New()` 와 `fmt.Errorf()` 가 가장 일반적인 방법이다.**  

```go
package main

import (
    "errors"
    "fmt"
)

// 1. errors.New() 사용
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("0으로 나눌 수 없습니다")
    }
    return a / b, nil
}

// 2. fmt.Errorf() 사용 (포맷팅 지원)
func calculateArea(width, height int) (int, error) {
    if width <= 0 || height <= 0 {
        return 0, fmt.Errorf("유효하지 않은 치수: 너비=%d, 높이=%d", width, height)
    }
    return width * height, nil
}

func main() {
    // divide 함수 호출
    result, err := divide(10, 0)
    if err != nil {
        fmt.Println("나눗셈 오류:", err)
    } else {
        fmt.Println("결과:", result)
    }
    
    // calculateArea 함수 호출
    area, err := calculateArea(-5, 10)
    if err != nil {
        fmt.Println("면적 계산 오류:", err)
    } else {
        fmt.Println("면적:", area)
    }
}
```

✅ **Tip:**
- `errors.New()`: 간단한 에러 메시지로 에러 생성.
- `fmt.Errorf()`: 포맷 문자열을 사용하여 변수를 포함한 에러 메시지 생성.
- Go 1.13부터 `fmt.Errorf()` 에 `%w` 포맷을 사용하여 에러를 래핑할 수 있음.
- 에러 메시지는 명확하고 구체적이어야 함.

---

## **4️⃣ 커스텀 에러 타입**
Go에서는 **사용자 정의 에러 타입**을 만들어 더 많은 정보를 포함할 수 있다.  
✅ **error 인터페이스를 구현하는 구조체를 정의하여 커스텀 에러를 만든다.**  

```go
package main

import (
    "fmt"
)

// 커스텀 에러 타입 정의
type ValidationError struct {
    Field   string
    Message string
}

// error 인터페이스 구현
func (e ValidationError) Error() string {
    return fmt.Sprintf("유효성 검사 오류: %s (%s)", e.Field, e.Message)
}

// 사용자 정보 검증 함수
func validateUser(username, email string) error {
    if len(username) < 4 {
        return ValidationError{
            Field:   "username",
            Message: "사용자 이름은 최소 4자 이상이어야 합니다",
        }
    }
    
    if len(email) < 8 || !contains(email, "@") {
        return ValidationError{
            Field:   "email",
            Message: "유효한 이메일 주소가 아닙니다",
        }
    }
    
    return nil
}

// 문자열에 특정 문자가 포함되어 있는지 확인
func contains(s, substr string) bool {
    for i := 0; i < len(s); i++ {
        if i+len(substr) <= len(s) && s[i:i+len(substr)] == substr {
            return true
        }
    }
    return false
}

func main() {
    // 유효하지 않은 사용자 정보로 테스트
    err := validateUser("tom", "invalid-email")
    
    if err != nil {
        fmt.Println(err) // 에러 메시지 출력
        
        // 타입 단언을 통해 커스텀 에러 필드에 접근
        if validationErr, ok := err.(ValidationError); ok {
            fmt.Printf("문제가 있는 필드: %s\n", validationErr.Field)
            fmt.Printf("오류 내용: %s\n", validationErr.Message)
        }
    } else {
        fmt.Println("사용자 정보가 유효합니다")
    }
}
```

✅ **Tip:**
- 커스텀 에러 타입은 `Error()` 메서드만 구현하면 됨.
- 구조체를 사용하여 에러 관련 추가 정보를 포함할 수 있음.
- 타입 단언(`Type Assertion`)을 통해 커스텀 에러 타입의 필드에 접근 가능.
- 에러 처리 시 타입에 따라 다른 로직을 적용할 수 있음.

---

## **5️⃣ 에러 타입 검사**
Go에서는 **에러의 타입을 검사**하여 다양한 에러 상황에 대응할 수 있다.  
✅ **타입 단언이나 타입 스위치를 사용하여 에러 타입을 구분한다.**  

```go
package main

import (
    "fmt"
    "os"
)

// 데이터베이스 에러
type DBError struct {
    Query   string
    Message string
}

func (e DBError) Error() string {
    return fmt.Sprintf("데이터베이스 오류: %s (쿼리: %s)", e.Message, e.Query)
}

// 네트워크 에러
type NetworkError struct {
    Endpoint string
    Message  string
}

func (e NetworkError) Error() string {
    return fmt.Sprintf("네트워크 오류: %s (엔드포인트: %s)", e.Message, e.Endpoint)
}

// 여러 에러를 발생시키는 함수
func fetchUserData(userID int) ([]byte, error) {
    // 파일 시스템 에러 (표준 라이브러리 에러)
    if userID < 0 {
        return nil, os.ErrNotExist
    }
    
    // 데이터베이스 에러 (커스텀 에러)
    if userID == 0 {
        return nil, DBError{
            Query:   "SELECT * FROM users WHERE id = 0",
            Message: "사용자 ID는 0일 수 없습니다",
        }
    }
    
    // 네트워크 에러 (커스텀 에러)
    if userID > 1000 {
        return nil, NetworkError{
            Endpoint: "api.example.com/users",
            Message:  "API 서버에 연결할 수 없습니다",
        }
    }
    
    // 정상 케이스
    return []byte("사용자 데이터"), nil
}

func main() {
    // 여러 ID로 테스트
    testIDs := []int{-1, 0, 100, 2000}
    
    for _, id := range testIDs {
        data, err := fetchUserData(id)
        
        if err != nil {
            // 타입 스위치를 사용한 에러 처리
            switch e := err.(type) {
            case DBError:
                fmt.Printf("데이터베이스 오류 발생: %v\n", e.Message)
                fmt.Printf("문제가 된 쿼리: %v\n", e.Query)
                // 데이터베이스 재연결 로직 등
                
            case NetworkError:
                fmt.Printf("네트워크 오류 발생: %v\n", e.Message)
                fmt.Printf("문제가 된 엔드포인트: %v\n", e.Endpoint)
                // 네트워크 재시도 로직 등
                
            case *os.PathError:
                fmt.Printf("파일 경로 오류: %v\n", e.Path)
                
            default:
                // 기타 에러 처리
                if err == os.ErrNotExist {
                    fmt.Println("파일이 존재하지 않습니다")
                } else {
                    fmt.Printf("알 수 없는 오류: %v\n", err)
                }
            }
            
            fmt.Println("---")
            continue
        }
        
        fmt.Printf("사용자 ID %d의 데이터: %s\n", id, data)
        fmt.Println("---")
    }
}
```

✅ **Tip:**
- 타입 스위치(`switch err.(type)`)로 여러 에러 타입을 한 번에 처리 가능.
- 특정 에러 값과 비교(`if err == os.ErrNotExist`)하여 처리할 수도 있음.
- 타입 단언(`if e, ok := err.(SomeErrorType); ok`)으로 특정 타입인지 확인 가능.
- 에러 타입에 따라 다른 복구 전략을 적용할 수 있음.

---

## **6️⃣ 에러 래핑(Wrapping)**
Go 1.13부터 **에러 래핑** 기능이 추가되어 에러 체인을 만들 수 있다.  
✅ **`fmt.Errorf()` 와 `%w` 포맷을 사용하여 에러를 래핑한다.**  

```go
package main

import (
    "errors"
    "fmt"
)

// 데이터베이스 연결 에러
func connectDatabase() error {
    return errors.New("데이터베이스 서버에 연결할 수 없습니다")
}

// 사용자 조회 함수
func fetchUser(id int) error {
    // 데이터베이스 연결
    err := connectDatabase()
    if err != nil {
        // 에러 래핑 - 컨텍스트 추가
        return fmt.Errorf("사용자 ID %d 조회 중 오류: %w", id, err)
    }
    
    return nil
}

// 사용자 프로필 로드 함수
func loadUserProfile(username string) error {
    // 사용자 ID 조회 (예시)
    userID := 123
    
    // 사용자 정보 조회
    err := fetchUser(userID)
    if err != nil {
        // 에러 래핑 - 추가 컨텍스트 제공
        return fmt.Errorf("%s 사용자의 프로필 로드 실패: %w", username, err)
    }
    
    return nil
}

func main() {
    // 프로필 로드 시도
    err := loadUserProfile("gildong")
    
    if err != nil {
        fmt.Printf("오류: %v\n\n", err)
        
        // errors.Unwrap()으로 원본 에러 추출
        prevErr := errors.Unwrap(err)
        if prevErr != nil {
            fmt.Printf("원인 오류: %v\n\n", prevErr)
            
            // 한 번 더 언래핑
            rootErr := errors.Unwrap(prevErr)
            if rootErr != nil {
                fmt.Printf("근본 원인: %v\n\n", rootErr)
            }
        }
        
        // errors.Is()로 특정 에러 확인
        dbErr := errors.New("데이터베이스 서버에 연결할 수 없습니다")
        if errors.Is(err, dbErr) {
            fmt.Println("데이터베이스 연결 문제가 발생했습니다. 네트워크를 확인하세요.")
        }
    }
}
```

✅ **Tip:**
- `fmt.Errorf("...%w", err)`로 에러를 래핑하여 컨텍스트 추가 가능.
- `errors.Unwrap(err)`로 래핑된 원본 에러 추출 가능.
- `errors.Is(err, target)`로 에러 체인에서 특정 에러가 포함되어 있는지 확인 가능.
- `errors.As(err, &target)`로 에러 체인에서 특정 타입의 에러를 추출 가능.
- 에러 래핑은 호출 스택을 따라 컨텍스트를 추가하면서 에러를 전파하는 데 유용함.

---

## **7️⃣ 패닉(Panic)과 복구(Recover)**
Go에서 **패닉(Panic)** 은 심각한 에러 상황에서 프로그램 실행을 중단시키는 메커니즘이다.  
✅ **`recover` 함수를 사용하여 패닉에서 복구할 수 있다.**  

### 1. 패닉이 발생하는 경우
1. 프로그래머가 명시적으로 `panic()` 호출
2. 런타임 에러 발생 시:
   - 배열 범위 초과 접근
   - nil 포인터 역참조
   - 고루틴 스택 오버플로우 (단, recover로 복구할 수 없는 fatal error)
   - 타입 단언 실패

### 2. 기본 예제
```go
package main

import (
    "fmt"
)

// 안전한 나눗셈 함수
func safeDivide(a, b int) (result int) {
    // defer와 recover를 사용하여 패닉 처리
    defer func() {
        if r := recover(); r != nil {
            fmt.Printf("패닉 복구: %v\n", r)
            result = 0 // 오류 시 기본값 설정
        }
    }()
    
    // 0으로 나누면 패닉 발생
    if b == 0 {
        panic("0으로 나눌 수 없습니다")
    }
    
    return a / b
}

func main() {
    fmt.Println("10 / 2 =", safeDivide(10, 2))
    fmt.Println("10 / 0 =", safeDivide(10, 0))
    fmt.Println("프로그램이 계속 실행됩니다")
}
```

### 3. 패닉 전파와 복구
```go
func level3() {
    fmt.Println("Level 3 시작")
    panic("level 3 패닉!")
    fmt.Println("Level 3 종료") // 실행되지 않음
}

func level2() {
    defer fmt.Println("Level 2 defer 실행")
    fmt.Println("Level 2 시작")
    level3()
    fmt.Println("Level 2 종료") // 실행되지 않음
}

func level1() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Printf("패닉 복구: %v\n", r)
        }
        fmt.Println("Level 1 defer 실행")
    }()
    
    fmt.Println("Level 1 시작")
    level2()
    fmt.Println("Level 1 종료") // 실행되지 않음
}

func main() {
    fmt.Println("프로그램 시작")
    level1()
    fmt.Println("프로그램 정상 종료")
}

// 출력:
// 프로그램 시작
// Level 1 시작
// Level 2 시작
// Level 3 시작
// Level 2 defer 실행
// 패닉 복구: level 3 패닉!
// Level 1 defer 실행
// 프로그램 정상 종료
```

### 4. 패닉 복구 패턴
```go
func withRecover(f func()) (err error) {
    defer func() {
        if r := recover(); r != nil {
            switch x := r.(type) {
            case string:
                err = fmt.Errorf("패닉 발생: %s", x)
            case error:
                err = x
            default:
                err = fmt.Errorf("알 수 없는 패닉: %v", r)
            }
        }
    }()
    
    f()
    return nil
}

func riskyFunction() {
    // 위험한 작업 수행
    panic("위험한 상황 발생!")
}

func main() {
    if err := withRecover(riskyFunction); err != nil {
        fmt.Println("에러 처리:", err)
    }
}
```

✅ **패닉과 복구의 주요 특징:**
1. **패닉 발생 시 실행 순서**
   - 현재 함수의 실행 중단
   - defer 함수들이 스택 순서대로 실행
   - 호출자로 패닉이 전파
   - 최상위까지 전파되면 프로그램 종료

2. **recover 함수의 특징**
   - defer 함수 내에서만 유효
   - 패닉이 없으면 nil 반환
   - 패닉 발생 시 패닉 값 반환
   - 패닉 상태를 정상 상태로 변경

3. **사용 시 주의사항**
   - 패닉은 예외적인 상황에서만 사용
   - 일반적인 에러는 error 반환으로 처리
   - recover는 적절한 범위에서 사용
   - 복구 후 적절한 에러 처리 필요

4. **활용 사례**
   - 초기화 실패 시
   - 치명적인 에러 발생 시
   - 예상치 못한 상황 처리
   - 테스트 환경에서의 에러 처리

---
