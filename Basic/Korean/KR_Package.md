# Go 패키지(Package) 개념 정리

---

## **1️⃣ 패키지(Package)란?**
Go는 **패키지(Package)로 코드를 모듈화하고 재사용**할 수 있게 한다.  
✅ **패키지는 관련 기능을 그룹화하고 코드를 구조화하는 방법이다.**  

```go
// 패키지 선언
package main

// 표준 라이브러리 패키지 import
import "fmt"

func main() {
    fmt.Println("Hello, Go!")
}
```

✅ **Tip:**
- 모든 Go 파일은 반드시 패키지 선언으로 시작해야 함.
- 같은 디렉터리 내의 모든 Go 파일은 동일한 패키지명을 사용해야 함.

---

## **2️⃣ Main 패키지**
**main 패키지**는 실행 파일로 빌드되는 패키지이다.  
✅ **main 패키지 내의 main() 함수가 프로그램의 진입점(Entry Point)이 된다.**  

```go
package main

import "fmt"

func main() {
    fmt.Println("프로그램이 시작됩니다.")
    // 프로그램의 주요 로직
}
```

✅ **Tip:**
- main 패키지가 아닌 패키지는 라이브러리로 사용됨.
- 실행 파일을 만들려면 반드시 main 패키지와 `main()` 함수가 필요함.
- `main()` 함수는 인자를 받지 않으며 반환값도 없음.

---

## **3️⃣ 패키지 Import**
다른 패키지의 기능을 사용하기 위해 **import 문**을 사용한다.  
✅ **여러 패키지를 가져올 때는 괄호를 사용한 그룹 import를 권장한다.**  

```go
package main

import (
    "fmt"      // 표준 출력 관련 패키지
    "strings"  // 문자열 처리 패키지
    "time"     // 시간 관련 패키지
)

func main() {
    fmt.Println("현재 시간:", time.Now())
    fmt.Println("대문자 변환:", strings.ToUpper("hello"))
}
```

✅ **Tip:**
- Go 컴파일러는 패키지 종류에 따라 찾는 위치가 다름.
- 표준 패키지는 `GOROOT`에서, 외부 패키지는 `go.mod`에 적힌 모듈을 모듈 캐시에서 찾음.
- 사용하지 않는 패키지를 import하면 컴파일 에러 발생.

---

## **4️⃣ 패키지 Scope**
Go에서는 **식별자(함수, 변수, 상수, 타입 등)의 첫 글자 대소문자**로 접근 범위를 결정한다.  
✅ **대문자로 시작하면 외부에서 접근 가능(Public), 소문자로 시작하면 패키지 내부에서만 접근 가능(Private).**  

### 1. Private vs Public 구분의 목적
1. **캡슐화(Encapsulation)**
   - 내부 구현 상세를 숨기고 필요한 인터페이스만 노출
   - 코드 변경 시 영향 범위를 제한
   - 실수로 인한 버그 방지

2. **코드 안정성**
   - 외부에서 직접 접근하면 안 되는 중요한 기능을 보호
   - 의도하지 않은 수정 방지
   - API의 안정성 보장

### 2. Scope 예시
```go
// math/calculator.go
package math

// Max - 외부 패키지에서 사용 가능 (Public)
func Max(a, b int) int {
    if min(a, b) == a {  // 내부 함수 min 호출
        return b
    }
    return a
}

// min - 같은 패키지 내에서만 사용 가능 (Private)
func min(a, b int) int {
    if a < b {
        return a
    }
    return b
}

// Calculator - 외부에서 사용 가능한 구조체 (Public)
type Calculator struct {
    result int
}

// internalState - 패키지 내부에서만 사용하는 변수 (Private)
var internalState = make(map[string]int)
```

```go
// math/advanced.go (같은 패키지의 다른 파일)
package math

func Calculate() int {
    // 같은 패키지 내에서는 private 멤버 접근 가능
    value := min(5, 10)  // OK
    internalState["temp"] = value  // OK
    return value
}
```

```go
// main.go (다른 패키지)
package main

import "myapp/math"

func main() {
    // Public 멤버만 접근 가능
    result := math.Max(10, 20)  // OK
    calc := math.Calculator{}    // OK
    
    // Private 멤버는 접근 불가
    // value := math.min(5, 10)        // 컴파일 에러!
    // state := math.internalState     // 컴파일 에러!
}
```

### 3. Private 사용이 권장되는 경우
1. **내부 구현 세부사항**
   - 헬퍼 함수
   - 유틸리티 함수
   - 임시 상태 저장 변수

2. **변경 가능성이 높은 부분**
   - 최적화 대상 코드
   - 실험적 기능
   - 임시 솔루션

3. **불변 조건을 지켜야 하는 상태**
   - 외부에서 직접 바꾸면 안 되는 필드와 변수 (메서드로만 변경)
   - 초기화 순서가 중요한 내부 상태
   - 참고: 소문자 식별자는 컴파일 시점의 가시성 규칙일 뿐 보안 경계가 아님

✅ **주요 특징:**
1. **패키지 레벨 Scope**
   - Private은 파일이 아닌 패키지 레벨에서 적용
   - 같은 패키지 내 다른 파일에서는 접근 가능
   - 다른 패키지에서는 접근 불가

2. **명명 규칙**
   - 대문자 시작: Public (예: `MaxValue`, `Calculate`)
   - 소문자 시작: Private (예: `minValue`, `calculate`)
   - 약어는 일관성 있게 대문자로 (예: `ID`, `URL`)

3. **모듈화의 장점**
   - 코드 재사용성 향상
   - 유지보수 용이성
   - 테스트 용이성
   - 버전 관리 용이성

---

## **5️⃣ 패키지 init 함수와 alias**

### 1. `init()` 함수란?
- 패키지가 로드될 때 자동으로 실행되는 특별한 함수
- 패키지의 초기화 작업을 수행하는 데 사용
- 직접 호출할 수 없으며, 프로그램 시작 시 자동으로 실행

### 2. `init()` 함수 실행 순서
1. 패키지 레벨 변수 초기화
2. `init()` 함수 실행
3. `main()` 함수 실행

```go
package main

import "fmt"

var count int

// 변수 초기화
func init() {
    fmt.Println("첫 번째 init() 실행")
    count = 1
}

// 여러 개의 init() 함수 가능
func init() {
    fmt.Println("두 번째 init() 실행")
    count++
}

func main() {
    fmt.Println("main() 실행")
    fmt.Printf("count: %d\n", count)
}

// 출력:
// 첫 번째 init() 실행
// 두 번째 init() 실행
// main() 실행
// count: 2
```

### 3. `init()` 함수 사용 예시
```go
package database

import (
    "database/sql"
    "fmt"
    _ "github.com/lib/pq" // PostgreSQL 드라이버
)

var db *sql.DB

// 데이터베이스 연결 초기화
func init() {
    var err error
    // 프로그램 시작 시 DB 연결
    db, err = sql.Open("postgres", "host=localhost port=5432 user=admin password=secret")
    if err != nil {
        panic(err)
    }
    
    // 연결 테스트
    if err = db.Ping(); err != nil {
        panic(err)
    }
    fmt.Println("데이터베이스 연결 성공")
}

// 외부에서 사용할 함수
func GetUser(id int) string {
    // 이미 초기화된 db 사용
    // ...
    return "user"
}
```

### 4. 패키지 alias 사용 사례

#### 1) 이름 충돌 방지
여러 데이터베이스 드라이버를 동시에 사용할 때 alias를 활용하여 각 드라이버를 구분할 수 있다.

```go
import (
    "database/sql"                        // 표준 SQL 인터페이스
    "fmt"
    mysql "github.com/go-sql-driver/mysql"    // MySQL 드라이버를 'mysql'로 alias
    _ "github.com/lib/pq"                     // PostgreSQL 드라이버 등록 (blank import)
)

func main() {
    // MySQL 데이터베이스 연결
    mysqlConfig := mysql.Config{
        User:   "root",
        Passwd: "password",
        DBName: "testdb",
        Net:    "tcp",
        Addr:   "127.0.0.1:3306",
    }
    mysqlDB, err := sql.Open("mysql", mysqlConfig.FormatDSN())
    if err != nil {
        panic(err)
    }
    defer mysqlDB.Close()

    // PostgreSQL 데이터베이스 연결
    postgresDB, err := sql.Open("postgres", 
        "host=localhost port=5432 user=postgres password=password dbname=testdb sslmode=disable")
    if err != nil {
        panic(err)
    }
    defer postgresDB.Close()

    // 각 데이터베이스 사용 예시
    var count int
    // MySQL 쿼리
    err = mysqlDB.QueryRow("SELECT COUNT(*) FROM users").Scan(&count)
    if err != nil {
        panic(err)
    }
    fmt.Printf("MySQL users count: %d\n", count)

    // PostgreSQL 쿼리
    err = postgresDB.QueryRow("SELECT COUNT(*) FROM users").Scan(&count)
    if err != nil {
        panic(err)
    }
    fmt.Printf("PostgreSQL users count: %d\n", count)
}
```

✅ **alias 사용의 장점:**
1. **명확한 구분**
   - 각 드라이버의 출처와 용도를 명확히 구분
   - 코드 가독성 향상
   - 유지보수 용이성 증가

2. **이름 충돌 방지**
   - 서로 다른 패키지가 같은 이름을 사용할 때 구분 가능
   - 예: 두 패키지 모두 `Config` 구조체를 제공하는 경우

3. **코드 명확성**
   ```go
   // crypto/rand와 math/rand는 패키지 이름이 둘 다 rand라 alias로 구분
   import (
       crand "crypto/rand"
       mrand "math/rand"
   )

   buf := make([]byte, 16)
   crand.Read(buf)       // 보안용 난수
   n := mrand.Intn(100)  // 일반 난수
   ```

4. **패키지 버전 관리**
   ```go
   import (
       yamlv2 "gopkg.in/yaml.v2"
       yamlv3 "gopkg.in/yaml.v3"
   )
   ```

### 5. 주의사항
1. **`init()` 함수 특징**
   - 매개변수를 가질 수 없음
   - 반환값을 가질 수 없음
   - 직접 호출할 수 없음
   - 패키지당 여러 개 가능

2. **사용 시 고려사항**
   - 초기화 순서 의존성 주의
   - 과도한 사용 지양
   - 에러 처리 방안 필요
   - 테스트 용이성 고려

3. **권장 사용 사례**
   - 드라이버 등록
   - 전역 변수 초기화
   - 환경 설정 로드
   - 리소스 준비

---

## **6️⃣ 사용자 정의 패키지 생성**
개발자는 **사용자 정의 패키지**를 만들어 코드를 모듈화하고 재사용할 수 있다.  
✅ **일반적으로 하나의 디렉터리에 같은 패키지명을 가진 여러 .go 파일로 구성된다.**  

### **🔹 패키지 구조 예시**
```
myproject/
├── go.mod
├── main.go
└── utils/
    ├── math.go
    └── string.go
```

### **🔹 패키지 파일 예시**
```go
// utils/math.go
package utils

// 최대값 찾기 (외부에서 호출 가능)
func Max(a, b int) int {
    if a > b {
        return a
    }
    return b
}

// 내부 헬퍼 함수 (패키지 내부에서만 사용)
func isPositive(n int) bool {
    return n > 0
}
```

```go
// utils/string.go (같은 패키지)
package utils

// 문자열 반복 함수
func Repeat(s string, count int) string {
    result := ""
    for i := 0; i < count; i++ {
        result += s
    }
    return result
}
```

### **🔹 메인 프로그램에서 사용**
```go
// main.go
package main

import (
    "fmt"
    "myproject/utils" // 사용자 정의 패키지 import
)

func main() {
    // utils 패키지의 함수 사용
    max := utils.Max(10, 20)
    repeated := utils.Repeat("Go ", 3)
    
    fmt.Println("최대값:", max)
    fmt.Println("반복된 문자열:", repeated)
    
    // 아래 코드는 컴파일 에러 발생 (private 함수)
    // utils.isPositive(10)
}
```

✅ **Tip:**
- Go 모듈을 사용하는 경우 `go.mod` 파일에 모듈 경로가 정의되어야 함.
- 패키지 이름은 일반적으로 디렉터리 이름과 동일하게 설정.
- 하나의 패키지에 여러 `.go` 파일이 있을 수 있으며, 모두 같은 패키지명을 사용.
- 패키지 내 모든 파일은 서로의 식별자(private 포함)에 접근 가능.

---

## **7️⃣ Go Modules**
Go 1.11부터 도입된 **Go Modules**는 의존성 관리를 위한 공식 시스템이다.  
✅ **go.mod 파일을 통해 프로젝트의 모듈 경로와 의존성을 관리한다.**  

```go
// go.mod 파일 생성
// $ go mod init github.com/username/project

// go.mod 파일 예시
module github.com/username/project

go 1.16

require (
    github.com/gin-gonic/gin v1.7.4
    github.com/go-sql-driver/mysql v1.6.0
)
```

### **🔹 모듈 사용 예시**
```go
package main

import (
    "fmt"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()
    r.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{
            "message": "pong",
        })
    })
    fmt.Println("서버 시작...")
    r.Run(":8080")
}
```

✅ **Tip:**
- `go mod init` 명령으로 새 모듈 초기화.
- `go get` 명령으로 외부 패키지 설치.
- `go mod tidy` 명령으로 사용하지 않는 의존성 제거 및 필요한 의존성 추가.
- Go Modules를 사용하면 GOPATH 외부에서도 프로젝트 개발 가능.
- 버전 관리를 통해 재현 가능한 빌드 보장.

---

## **8️⃣ 표준 라이브러리 활용**
Go는 풍부한 **표준 라이브러리**를 제공하여 다양한 기능을 쉽게 구현할 수 있다.  
✅ **자주 사용되는 표준 패키지들을 알아두면 개발 효율성이 크게 향상된다.**  

```go
package main

import (
    "encoding/json"  // JSON 처리
    "fmt"           // 포맷팅된 I/O
    "io"            // I/O 기본 인터페이스
    "net/http"      // HTTP 클라이언트/서버
    "os"            // OS 기능 인터페이스
    "strings"       // 문자열 조작
    "time"          // 시간 관련 기능
)

type User struct {
    Name  string `json:"name"`
    Email string `json:"email"`
}

func main() {
    // HTTP 요청
    resp, err := http.Get("https://api.example.com/users")
    if err != nil {
        fmt.Println("HTTP 요청 오류:", err)
        os.Exit(1)
    }
    defer resp.Body.Close()
    
    // 응답 본문 읽기
    body, err := io.ReadAll(resp.Body)
    if err != nil {
        fmt.Println("응답 읽기 오류:", err)
        os.Exit(1)
    }
    
    // 대문자 변환
    upperBody := strings.ToUpper(string(body))
    fmt.Println("대문자 변환:", upperBody[:100]) // 처음 100자만 출력
    
    // JSON 파싱
    var user User
    err = json.Unmarshal(body, &user)
    if err != nil {
        fmt.Println("JSON 파싱 오류:", err)
        os.Exit(1)
    }
    
    // 현재 시간 출력
    fmt.Println("현재 시간:", time.Now().Format("2006-01-02 15:04:05"))
    fmt.Printf("사용자: %s (%s)\n", user.Name, user.Email)
}
```

✅ **Tip:**
- 표준 라이브러리는 https://pkg.go.dev/std 에서 확인 가능.
- 외부 패키지보다 표준 라이브러리 사용을 우선 고려.
- 표준 라이브러리는 안정성과 성능이 검증되어 있음.
- 자주 사용되는 표준 패키지: `fmt`, `strings`, `time`, `os`, `io`, `net/http`, `encoding/json` 등.
