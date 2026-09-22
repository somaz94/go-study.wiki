### 📌 Cgo - C 코드와 Go 코드 통합하기

---

## **1️⃣ Cgo 기본 개념**  
Cgo는 Go 코드에서 C 코드를 호출할 수 있게 해주는 기능이다.

```go
package main

// #include <stdio.h>
// #include <stdlib.h>
//
// void printMessage(const char* message) {
//     printf("C 함수에서 출력: %s\n", message);
// }
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // Go 문자열을 C 문자열로 변환
    message := "Hello from Go!"
    cMessage := C.CString(message)
    // C 문자열은 수동으로 메모리 해제 필요
    defer C.free(unsafe.Pointer(cMessage))
    
    // C 함수 호출
    C.printMessage(cMessage)
    
    // C 표준 함수 호출
    fmt.Println("Go에서 출력한 결과:", C.GoString(C.getenv(C.CString("PATH"))))
}
```

✅ **Tip:** 
- `import "C"` 바로 위에 주석으로 C 코드를 작성한다.
- 주석과 `import "C"` 사이에 빈 줄이 있으면 안 된다.
- C 함수와 타입은 `C.` 접두사를 붙여 사용한다.
- C 문자열은 수동으로 메모리 해제가 필요하다.

---

## **2️⃣ 데이터 타입 변환**  
Go와 C 사이의 데이터 타입 변환 방법을 알아보자.

```go
package main

// #include <stdlib.h>
// #include <string.h>
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // 1. 기본 타입 변환
    var goInt int = 42
    cInt := C.int(goInt)
    fmt.Println("Go int -> C int:", cInt) // 42
    
    var cDouble C.double = 3.14
    goFloat := float64(cDouble)
    fmt.Println("C double -> Go float64:", goFloat) // 3.14
    
    // 2. 문자열 변환
    goString := "안녕하세요"
    cString := C.CString(goString)
    defer C.free(unsafe.Pointer(cString))
    
    backToGo := C.GoString(cString)
    fmt.Println("Go -> C -> Go 문자열:", backToGo) // 안녕하세요
    
    // 3. 바이트 슬라이스 변환
    goBytes := []byte{65, 66, 67, 68, 69} // "ABCDE"
    
    // Go 바이트 슬라이스 -> C 메모리
    cBytes := C.malloc(C.size_t(len(goBytes)))
    defer C.free(cBytes)
    
    // 메모리 복사
    C.memcpy(cBytes, unsafe.Pointer(&goBytes[0]), C.size_t(len(goBytes)))
    
    // C 메모리 -> Go 바이트 슬라이스
    newGoBytes := C.GoBytes(cBytes, C.int(len(goBytes)))
    fmt.Println("Go -> C -> Go 바이트:", newGoBytes) // [65 66 67 68 69]
}
```

✅ **Tip:** 
- 기본 타입은 직접 캐스팅으로 변환 가능하다.
- 문자열은 `C.CString()`과 `C.GoString()`으로 변환한다.
- 바이트 슬라이스는 `C.malloc()`과 `C.GoBytes()`로 주고받는다.
- C에서 할당한 메모리는 반드시 `C.free()`로 해제해야 한다.

---

## **3️⃣ 구조체와 배열 사용**  
C 구조체와 배열을 Go에서 사용하는 방법을 알아보자.

```go
package main

/*
#include <stdlib.h>

typedef struct {
    int id;
    char* name;
    double score;
} Student;

Student* createStudent(int id, const char* name, double score) {
    Student* s = (Student*)malloc(sizeof(Student));
    s->id = id;
    s->name = strdup(name);  // 문자열 복사
    s->score = score;
    return s;
}

void freeStudent(Student* s) {
    if (s) {
        free(s->name);
        free(s);
    }
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // 1. C 구조체 생성 및 사용
    name := C.CString("홍길동")
    defer C.free(unsafe.Pointer(name))
    
    student := C.createStudent(101, name, 95.5)
    defer C.freeStudent(student)
    
    fmt.Printf("학생 정보: ID=%d, 이름=%s, 점수=%.1f\n",
        student.id, C.GoString(student.name), float64(student.score))
    
    // 2. Go에서 C 구조체 정의 및 사용
    type GoStudent struct {
        ID    int
        Name  string
        Score float64
    }
    
    // C 구조체를 Go 구조체로 변환
    goStudent := GoStudent{
        ID:    int(student.id),
        Name:  C.GoString(student.name),
        Score: float64(student.score),
    }
    
    fmt.Printf("Go 구조체: %+v\n", goStudent)
    
    // 3. C 배열 사용
    const arraySize = 5
    cArray := C.malloc(C.size_t(arraySize * C.sizeof_int))
    defer C.free(cArray)
    
    // Go에서 C 배열에 값 설정
    cInts := (*[arraySize]C.int)(cArray)
    for i := 0; i < arraySize; i++ {
        cInts[i] = C.int(i * 10)
    }
    
    // C 배열 값 읽기
    fmt.Println("C 배열 값:")
    for i := 0; i < arraySize; i++ {
        fmt.Printf("%d ", cInts[i])
    }
    fmt.Println()
}
```

✅ **Tip:** 
- C 구조체는 Go에서 직접 접근할 수 있다.
- 복잡한 C 구조체는 Go 구조체로 변환하여 사용하는 것이 편리하다.
- C 배열은 포인터 캐스팅을 통해 접근할 수 있다.
- 메모리 관리에 주의하고 항상 해제해야 한다.

---

## **4️⃣ 콜백 함수 사용**  
Go 함수를 C 코드에서 콜백으로 사용하는 방법을 알아보자.

```go
package main

/*
#include <stdlib.h>
#include <stdio.h>

extern void goCallback(int value);

static void callGoFunction(int value) {
    printf("C 함수에서 Go 콜백 호출: ");
    goCallback(value);
}
*/
import "C"
import "fmt"

//export goCallback
func goCallback(value C.int) {
    fmt.Printf("값: %d\n", int(value))
}

func main() {
    // C 함수를 통해 Go 콜백 호출
    C.callGoFunction(C.int(42))
}
```

✅ **Tip:** 
- Go 콜백 함수는 `//export` 주석으로 내보내야 한다.
- 콜백 함수는 C에서 호출 가능한 타입만 사용해야 한다.
- `//export`로 내보낸 Go 함수는 가비지 컬렉션 대상이 아니므로 `runtime.KeepAlive()`가 필요 없다.
- C 코드는 Go 포인터를 보관하면 안 되므로, 콜백에 상태를 전달할 때는 Go 1.17부터 제공되는 `runtime/cgo.Handle`을 사용한다.

---

## **5️⃣ 외부 C 라이브러리 사용**  
외부 C 라이브러리를 Go 코드에서 사용하는 방법을 알아보자.

```go
package main

// #cgo CFLAGS: -I/usr/include
// #cgo LDFLAGS: -L/usr/lib -lm
//
// #include <math.h>
// #include <stdio.h>
import "C"
import "fmt"

func main() {
    // C 수학 라이브러리 함수 사용
    x := 2.0
    result := C.pow(C.double(x), C.double(10))
    fmt.Printf("%.0f^10 = %.0f\n", x, float64(result)) // 2^10 = 1024
    
    // 삼각함수 사용
    angle := 3.14159 / 2 // 90도(π/2 라디안)
    sinValue := C.sin(C.double(angle))
    fmt.Printf("sin(π/2) = %.2f\n", float64(sinValue)) // sin(π/2) = 1.00
}
```

✅ **Tip:** 
- `#cgo` 지시문으로 컴파일러와 링커 플래그를 설정한다.
- `CFLAGS`는 C 컴파일러 플래그, `LDFLAGS`는 링커 플래그이다.
- 외부 라이브러리는 `-l` 플래그로 지정한다 (예: `-lm`은 수학 라이브러리).
- 헤더 파일 경로는 `-I`, 라이브러리 경로는 `-L`로 지정한다.

---

## **6️⃣ 조건부 컴파일과 플랫폼별 코드**  
다양한 운영체제와 아키텍처에 대응하는 Cgo 코드를 작성하는 방법을 알아보자.

```go
// Go 빌드 태그를 사용한 조건부 컴파일
//go:build windows

package main

/*
#include <stdio.h>

#ifdef _WIN32
    #include <windows.h>
    void platformSpecific() {
        printf("Windows 플랫폼 코드 실행\n");
    }
#elif defined(__APPLE__)
    #include <unistd.h>
    void platformSpecific() {
        printf("macOS 플랫폼 코드 실행\n");
    }
#else
    #include <unistd.h>
    void platformSpecific() {
        printf("Linux/기타 플랫폼 코드 실행\n");
    }
#endif
*/
import "C"
import (
    "fmt"
    "runtime"
)

func init() {
    fmt.Println("Windows용 Go 코드 초기화")
}

func main() {
    fmt.Printf("현재 운영체제: %s\n", runtime.GOOS)
    fmt.Printf("현재 아키텍처: %s\n", runtime.GOARCH)
    
    // 플랫폼별 C 함수 호출
    C.platformSpecific()
    
    // Go 코드에서 플랫폼별 분기
    switch runtime.GOOS {
    case "windows":
        fmt.Println("Windows에서 실행 중")
    case "darwin":
        fmt.Println("macOS에서 실행 중")
    case "linux":
        fmt.Println("Linux에서 실행 중")
    default:
        fmt.Println("기타 플랫폼에서 실행 중")
    }
}
```

✅ **Tip:** 
- C 코드에서는 전처리기 지시문(`#ifdef`, `#elif` 등)으로 플랫폼 분기를 처리한다.
- Go 코드에서는 `runtime.GOOS`와 `runtime.GOARCH`로 플랫폼을 확인할 수 있다.
- 빌드 태그(`//go:build`)를 사용하여 특정 플랫폼용 코드를 컴파일할 수 있다. `// +build`는 Go 1.17 이전 형식이다.
- 플랫폼별 코드는 별도 파일로 분리하는 것이 좋다 (예: `file_windows.go`, `file_linux.go`).

---

## **7️⃣ 성능과 안전성 고려사항**  
Cgo 사용 시 성능과 안전성에 관한 중요 고려사항을 알아보자.

```go
package main

// #include <stdlib.h>
// #include <string.h>
import "C"
import (
    "fmt"
    "runtime"
    "sync"
    "unsafe"
)

func main() {
    // 1. Cgo 호출 오버헤드
    fmt.Println("Cgo 호출 오버헤드 예제:")
    
    // Go 구현
    goStart := time.Now()
    for i := 0; i < 1000000; i++ {
        _ = len("test string")
    }
    goElapsed := time.Since(goStart)
    
    // Cgo 구현
    cgoStart := time.Now()
    for i := 0; i < 1000000; i++ {
        cStr := C.CString("test string")
        _ = C.strlen(cStr)
        C.free(unsafe.Pointer(cStr))
    }
    cgoElapsed := time.Since(cgoStart)
    
    fmt.Printf("Go 구현: %v\n", goElapsed)
    fmt.Printf("Cgo 구현: %v\n", cgoElapsed)
    fmt.Printf("Cgo는 Go보다 약 %.1f배 느림\n", float64(cgoElapsed)/float64(goElapsed))
    
    // 2. 메모리 안전성
    fmt.Println("\n메모리 안전성 예제:")
    
    // 안전하지 않은 예 (주석 처리됨)
    /*
    cStr := C.CString("안전하지 않은 예")
    // C.free(unsafe.Pointer(cStr)) 호출 누락 - 메모리 누수 발생
    */
    
    // 안전한 예
    cStr := C.CString("안전한 예")
    defer C.free(unsafe.Pointer(cStr)) // defer로 안전하게 해제
    
    // 3. 동시성 고려사항
    fmt.Println("\n동시성 고려사항 예제:")
    
    // C 라이브러리가 스레드 안전하지 않을 수 있음
    var mu sync.Mutex
    
    var wg sync.WaitGroup
    for i := 0; i < 10; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            
            // 스레드 안전하지 않은 C 함수 호출 보호
            mu.Lock()
            cStr := C.CString(fmt.Sprintf("고루틴 %d", id))
            C.printf(cStr)
            C.free(unsafe.Pointer(cStr))
            mu.Unlock()
        }(i)
    }
    
    wg.Wait()
}
```

✅ **Tip:** 
- Cgo 호출은 호출마다 고정 오버헤드가 있어 짧은 함수를 자주 호출하면 느려질 수 있다.
- 성능이 중요한 경우 Cgo 호출 횟수를 최소화해야 한다.
- C 메모리는 Go의 가비지 컬렉터가 관리하지 않으므로 수동으로 해제해야 한다.
- C 라이브러리가 스레드 안전하지 않을 수 있으므로 뮤텍스로 보호해야 한다.
- 포인터를 Go와 C 사이에서 주고받을 때 메모리 관리에 특히 주의해야 한다.

---

## **8️⃣ 실제 사용 사례**  
Cgo의 실제 사용 사례와 모범 사례를 알아보자.

```go
package main

// SQLite 데이터베이스 예제
// #cgo LDFLAGS: -lsqlite3
//
// #include <sqlite3.h>
// #include <stdlib.h>
//
// typedef struct {
//     char* errMsg;
//     int count;
// } QueryResult;
//
// static int callback(void* data, int argc, char** argv, char** colName) {
//     QueryResult* result = (QueryResult*)data;
//     result->count++;
//     return 0;
// }
//
// static QueryResult executeQuery(const char* dbPath, const char* sql) {
//     sqlite3* db;
//     QueryResult result = {NULL, 0};
//     
//     int rc = sqlite3_open(dbPath, &db);
//     if (rc) {
//         result.errMsg = strdup(sqlite3_errmsg(db));
//         sqlite3_close(db);
//         return result;
//     }
//     
//     char* errMsg = NULL;
//     rc = sqlite3_exec(db, sql, callback, &result, &errMsg);
//     if (rc != SQLITE_OK) {
//         result.errMsg = strdup(errMsg);
//         sqlite3_free(errMsg);
//     }
//     
//     sqlite3_close(db);
//     return result;
// }
import "C"
import (
    "fmt"
    "unsafe"
)

// SQLite 데이터베이스 쿼리 실행
func executeSQLite(dbPath, sql string) (int, error) {
    cDbPath := C.CString(dbPath)
    defer C.free(unsafe.Pointer(cDbPath))
    
    cSql := C.CString(sql)
    defer C.free(unsafe.Pointer(cSql))
    
    result := C.executeQuery(cDbPath, cSql)
    
    if result.errMsg != nil {
        defer C.free(unsafe.Pointer(result.errMsg))
        return 0, fmt.Errorf("SQLite 오류: %s", C.GoString(result.errMsg))
    }
    
    return int(result.count), nil
}

func main() {
    // 데이터베이스 생성 및 테이블 생성
    _, err := executeSQLite(":memory:", `
        CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, email TEXT);
        INSERT INTO users (name, email) VALUES ('홍길동', 'hong@example.com');
        INSERT INTO users (name, email) VALUES ('김철수', 'kim@example.com');
        INSERT INTO users (name, email) VALUES ('이영희', 'lee@example.com');
    `)
    
    if err != nil {
        fmt.Println("데이터베이스 초기화 오류:", err)
        return
    }
    
    // 쿼리 실행
    count, err := executeSQLite(":memory:", "SELECT * FROM users WHERE name LIKE '김%'")
    if err != nil {
        fmt.Println("쿼리 오류:", err)
        return
    }
    
    fmt.Printf("쿼리 결과: %d개의 행이 일치함\n", count)
}
```

✅ **Tip:** 
- Cgo는 Go에서 사용할 수 없는 C/C++ 라이브러리를 활용할 때 유용하다.
- 데이터베이스, 그래픽, 하드웨어 접근 등의 기존 C 라이브러리를 재사용할 수 있다.
- 성능 병목이 있는 부분만 C로 구현하고 나머지는 Go로 작성하는 것이 좋다.
- C와 Go를 오가는 지점은 최소한으로 줄이고 명확하게 정의해야 한다.
- 복잡한 Cgo 코드는 별도의 패키지로 분리하고 Go 친화적인 API를 제공하는 것이 좋다.
