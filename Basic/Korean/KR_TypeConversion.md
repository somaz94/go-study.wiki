# Go 타입 변환 정리

---

## **1️⃣ 기본 타입 변환**  
Go에서는 명시적인 타입 변환이 필요하며, 암시적 변환은 허용되지 않는다.

```go
// 정수형 간 변환
var i int = 42
var i8 int8 = int8(i)  // int에서 int8로 명시적 변환
var i16 int16 = int16(i)
var i32 int32 = int32(i)
var i64 int64 = int64(i)

// 부동소수점 간 변환
var f32 float32 = 3.14
var f64 float64 = float64(f32)  // float32에서 float64로 변환

// 정수와 부동소수점 간 변환
var intVal int = int(f64)       // 소수점 이하 버림 (3)
var floatVal float64 = float64(i)  // 정수에서 부동소수점으로 변환 (42.0)

fmt.Println(i8, i16, i32, i64, f32, f64, intVal, floatVal)
```

✅ **Tip:** Go에서는 타입 간 자동 변환이 없으므로 항상 명시적으로 변환해야 한다.

---

## **2️⃣ 문자열 변환**  
문자열과 다른 타입 간의 변환은 `strconv` 패키지를 주로 사용한다.

```go
import (
    "fmt"
    "strconv"
)

// 문자열 → 숫자
s1 := "42"
i, err := strconv.Atoi(s1)  // 문자열 → int
if err != nil {
    fmt.Println("변환 오류:", err)
}
fmt.Println(i)  // 42

s2 := "3.14"
f, err := strconv.ParseFloat(s2, 64)  // 문자열 → float64
if err != nil {
    fmt.Println("변환 오류:", err)
}
fmt.Println(f)  // 3.14

// 숫자 → 문자열
i = 123
s3 := strconv.Itoa(i)  // int → 문자열
fmt.Println(s3)  // "123"

f = 3.14159
s4 := strconv.FormatFloat(f, 'f', 2, 64)  // float64 → 문자열 (소수점 2자리)
fmt.Println(s4)  // "3.14"
```

✅ **Tip:** 문자열을 숫자로 변환할 때는 항상 에러를 처리해야 한다. 변환할 수 없는 형식이면 에러가 반환된다.

---

## **3️⃣ 바이트 슬라이스와 문자열 변환**  
문자열과 바이트 슬라이스([]byte) 간의 변환은 자주 사용된다.

```go
// 문자열 → 바이트 슬라이스
s := "Hello, 세계"
b := []byte(s)
fmt.Println(b)  // [72 101 108 108 111 44 32 236 132 184 234 179 132]

// 바이트 슬라이스 → 문자열
s2 := string(b)
fmt.Println(s2)  // "Hello, 세계"

// 개별 문자(rune) 처리
for i, r := range s {
    fmt.Printf("%d번째 문자: %c (유니코드: %U)\n", i, r, r)
}
```

✅ **Tip:** 문자열은 불변(immutable)이므로, 문자열을 수정하려면 바이트 슬라이스로 변환 후 다시 문자열로 변환해야 한다.

---

## **4️⃣ 타입 단언(Type Assertion)**  
인터페이스 값에서 구체적인 타입으로 변환할 때 타입 단언을 사용한다.

```go
// 인터페이스 값
var i interface{} = "Hello"

// 타입 단언 (안전하지 않은 방법)
s := i.(string)
fmt.Println(s)  // "Hello"

// 잘못된 타입 단언은 패닉 발생
// n := i.(int)  // 패닉: interface conversion: interface {} is string, not int

// 안전한 타입 단언 (값과 성공 여부 반환)
if n, ok := i.(int); ok {
    fmt.Println("정수값:", n)
} else {
    fmt.Println("정수 타입이 아님")  // 이 메시지 출력
}

// 타입 스위치
switch v := i.(type) {
case string:
    fmt.Printf("문자열: %s\n", v)
case int:
    fmt.Printf("정수: %d\n", v)
default:
    fmt.Printf("알 수 없는 타입: %T\n", v)
}
```

✅ **Tip:** 타입 단언 시 항상 두 번째 반환값(ok)을 확인하여 안전하게 처리하는 것이 좋다.

---

## **5️⃣ 사용자 정의 타입 변환**  
사용자 정의 타입 간의 변환도 명시적으로 수행해야 한다.

```go
// 사용자 정의 타입
type Celsius float64
type Fahrenheit float64

// 변환 함수
func CtoF(c Celsius) Fahrenheit {
    return Fahrenheit(c*9/5 + 32)
}

func FtoC(f Fahrenheit) Celsius {
    return Celsius((f - 32) * 5 / 9)
}

// 사용 예
var temp Celsius = 25
fmt.Printf("%.1f°C = %.1f°F\n", temp, CtoF(temp))  // 25.0°C = 77.0°F

var fTemp Fahrenheit = 98.6
fmt.Printf("%.1f°F = %.1f°C\n", fTemp, FtoC(fTemp))  // 98.6°F = 37.0°C

// 직접 타입 변환
c := Celsius(32)
f := Fahrenheit(c)  // 기본 타입이 같으면 직접 변환 가능
fmt.Println(f)  // 32 (단순 타입 변환, 온도 변환 공식 적용 안 됨)
```

✅ **Tip:** 사용자 정의 타입 간 변환은 단순 타입 캐스팅과 의미적 변환(함수 사용)을 구분해야 한다.

---

## **6️⃣ 숫자 진법 변환**  
다양한 진법 간의 숫자 변환도 가능하다.

```go
// 10진수 → 다른 진법 문자열
decimal := 42
binary := strconv.FormatInt(int64(decimal), 2)    // 2진법
octal := strconv.FormatInt(int64(decimal), 8)     // 8진법
hex := strconv.FormatInt(int64(decimal), 16)      // 16진법

fmt.Printf("10진수: %d\n", decimal)  // 42
fmt.Printf("2진수: %s\n", binary)    // 101010
fmt.Printf("8진수: %s\n", octal)     // 52
fmt.Printf("16진수: %s\n", hex)      // 2a

// 다른 진법 문자열 → 10진수
binaryStr := "101010"
octalStr := "52"
hexStr := "2a"

// ParseInt의 두 번째 인자는 진법(base)
binVal, _ := strconv.ParseInt(binaryStr, 2, 64)
octVal, _ := strconv.ParseInt(octalStr, 8, 64)
hexVal, _ := strconv.ParseInt(hexStr, 16, 64)

fmt.Printf("2진수 %s = 10진수 %d\n", binaryStr, binVal)   // 42
fmt.Printf("8진수 %s = 10진수 %d\n", octalStr, octVal)    // 42
fmt.Printf("16진수 %s = 10진수 %d\n", hexStr, hexVal)     // 42
```

✅ **Tip:** `strconv.FormatInt`와 `strconv.ParseInt`를 사용하여 다양한 진법 간 변환이 가능하다.

---

## **7️⃣ 불리언 변환**  
불리언 값과 다른 타입 간의 변환도 가능하다.

```go
// 불리언 → 문자열
b1 := true
b2 := false
s1 := strconv.FormatBool(b1)  // "true"
s2 := strconv.FormatBool(b2)  // "false"

fmt.Println(s1, s2)

// 문자열 → 불리언
s3 := "true"
s4 := "false"
s5 := "True"  // 대소문자 구분 없음
s6 := "1"     // "1"도 true로 변환

b3, _ := strconv.ParseBool(s3)  // true
b4, _ := strconv.ParseBool(s4)  // false
b5, _ := strconv.ParseBool(s5)  // true
b6, _ := strconv.ParseBool(s6)  // true

fmt.Println(b3, b4, b5, b6)

// 불리언 → 정수 (Go에는 직접적인 변환이 없음)
var i int
if b1 {
    i = 1
} else {
    i = 0
}
fmt.Println(i)  // 1
```

✅ **Tip:** Go에서는 불리언과 정수 간의 직접 변환이 없으므로 조건문을 사용해야 한다.

---

## **8️⃣ 변환 시 주의사항**  
타입 변환 시 발생할 수 있는 문제점들을 알아두자.

```go
// 1. 오버플로우
var big int64 = 1<<40
small := int8(big)  // 오버플로우 발생
fmt.Println(small)  // 0 (값 손실)

// 2. 부동소수점 → 정수 변환 시 소수점 이하 버림
f := 3.99
i := int(f)
fmt.Println(i)  // 3 (반올림 아닌 버림)

// 3. 문자열 변환 실패 처리
s := "not a number"
if _, err := strconv.Atoi(s); err != nil {
    fmt.Println("변환 실패:", err)
    // 변환 실패: strconv.Atoi: parsing "not a number": invalid syntax
}

// 4. 유니코드 문자 처리
c := '한'  // 한글 문자 (rune 타입, int32의 별칭)
fmt.Printf("문자: %c, 유니코드: %U, 값: %d\n", c, c, c)
// 문자: 한, 유니코드: U+D55C, 값: 54620

// 5. 안전한 타입 변환 함수 작성 예
func safeAtoi(s string) (int, bool) {
    i, err := strconv.Atoi(s)
    if err != nil {
        return 0, false
    }
    return i, true
}

if val, ok := safeAtoi("42"); ok {
    fmt.Println("변환 성공:", val)
} else {
    fmt.Println("변환 실패")
}
```

✅ **Tip:**
- 타입 변환 시 값의 범위를 항상 고려해야 한다.
- 문자열을 숫자로 변환할 때는 항상 에러를 처리해야 한다.
- 부동소수점에서 정수로 변환 시 소수점 이하는 버려진다.
- 필요한 경우 안전한 변환을 위한 헬퍼 함수를 작성하는 것이 좋다.
