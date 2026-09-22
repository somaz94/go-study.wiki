# Go 데이터 타입, 문자열, 타입 변환 정리

---

## **1️⃣ Go 데이터 타입**  
Go는 다음과 같은 기본적인 데이터 타입을 갖고 있다.

```go
// 부울린 타입
bool

// 문자열 타입 (Immutable)
string

// 정수형 타입
int, int8, int16, int32, int64
uint, uint8, uint16, uint32, uint64, uintptr

// 실수 및 복소수 타입
float32, float64
complex64, complex128

// 기타 타입
byte  // uint8과 동일, 바이트 코드에 사용
rune  // int32과 동일, 유니코드 코드포인트에 사용
```

---

## **2️⃣ 문자열 (String)**  
문자열 리터럴은 **백틱(` `) 또는 큰따옴표(`" "`)** 로 표현할 수 있다.

```go
// Raw String Literal (백틱 사용) - 여러 줄 문자열 가능
rawLiteral := `안녕하세요\n
반갑습니다\n
Go 언어입니다`

// Interpreted String Literal (큰따옴표 사용) - 특수 문자 해석됨
interLiteral := "안녕하세요\n반갑습니다\nGo 언어입니다"

// 여러 줄 문자열을 큰따옴표로 연결하여 사용
interLiteralMulti := "안녕하세요\n" + 
                     "반갑습니다\n" +
                     "Go 언어입니다"

fmt.Println(rawLiteral)
fmt.Println()
fmt.Println(interLiteral)
fmt.Println()
fmt.Println(interLiteralMulti)
```

**📌 실행 결과**
```
안녕하세요\n
반갑습니다\n
Go 언어입니다

안녕하세요
반갑습니다
Go 언어입니다

안녕하세요
반갑습니다
Go 언어입니다
```

✅ **Tip:**  
- **백틱(` `)** : 여러 줄 문자열 가능, 특수 문자 해석 안 됨.  
- **큰따옴표(`" "`)** : 여러 줄 불가, 특수 문자(`\n`) 해석됨.

---

## **3️⃣ 데이터 타입 변환 (Type Conversion)**  
Go에서는 **타입 변환을 명시적으로 지정해야 하며, 암묵적 변환은 지원되지 않는다**.

```go
// 정수형 → 실수형 변환
var i int = 100
var f float64 = float64(i)

// 정수형 → 부호 없는 정수형 변환
var u uint = uint(i)

fmt.Println(f, u)
```

```go
// 문자열 ↔ 바이트 슬라이스 변환
str := "Hello"
bytes := []byte(str)  // 문자열 → 바이트 슬라이스
str2 := string(bytes) // 바이트 슬라이스 → 문자열

fmt.Println(bytes)  // [72 101 108 108 111]
fmt.Println(str2)   // Hello
```

✅ **주의:**  
- `int` → `uint` 변환 시 **반드시 명시적 변환(`uint(i)`)** 을 사용해야 함.
- 문자열은 **바이트 슬라이스(`[]byte`)로 변환 가능**하며, 다시 문자열로 변환할 수도 있음.

---

