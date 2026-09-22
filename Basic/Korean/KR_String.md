# Go 문자열(String)

---

## **1️⃣ 문자열 포매팅**

### 기본 포매팅
```go
fmt.Printf("불리언: %t\n", true)          // 불리언: true
fmt.Printf("타입: %T\n", 3.14)           // 타입: float64
fmt.Printf("포인터: %p\n", &name)         // 포인터: 0xc0000841e0 (예시)

// 너비와 정렬
fmt.Printf("|%10s|%-10s|\n", "Hello", "World")  // |     Hello|World     |
fmt.Printf("|%5.2f|%5.2f|\n", 3.14159, 1.5)     // | 3.14| 1.50|
```

✅ **Tip:** 
- `%s`: 문자열, `%d`: 정수, `%f`: 부동소수점, `%t`: 불리언, `%T`: 타입
- `%v`: 기본 형식의 값, `%+v`: 필드명 포함, `%#v`: Go 문법으로 표현
- 너비와 정렬을 지정할 수 있으며, `-`는 왼쪽 정렬을 의미

#### 1. 기본 포맷 지정자
| 지정자 | 설명 | 예시 |
|--------|------|------|
| %d | 정수(decimal) | `fmt.Printf("%d", 10) → "10"` |
| %f | 실수(float) | `fmt.Printf("%.2f", 3.14) → "3.14"` |
| %s | 문자열(string) | `fmt.Printf("%s", "hello") → "hello"` |
| %t | 불리언(boolean) | `fmt.Printf("%t", true) → "true"` |
| %v | 기본 형식의 값 | `fmt.Printf("%v", person) → "{John 25}"` |
| %T | 타입 | `fmt.Printf("%T", 3.14) → "float64"` |
| %p | 포인터 주소 | `fmt.Printf("%p", &x) → "0xc0000140a8"` |

#### 2. 추가 포맷 옵션
| 옵션 | 설명 | 예시 |
|------|------|------|
| %5d | 최소 5자리, 우측 정렬 | `fmt.Printf("%5d", 10) → "   10"` |
| %-5d | 최소 5자리, 좌측 정렬 | `fmt.Printf("%-5d", 10) → "10   "` |
| %05d | 최소 5자리, 0으로 채움 | `fmt.Printf("%05d", 10) → "00010"` |
| %.2f | 소수점 2자리 | `fmt.Printf("%.2f", 3.1415) → "3.14"` |

#### 3. 사용 예시
```go
name := "Alice"
age := 25
height := 1.68

// Printf 사용
fmt.Printf("이름: %s, 나이: %d, 키: %.2f\n", name, age, height)
// 출력: 이름: Alice, 나이: 25, 키: 1.68

// Sprintf로 문자열 생성
s := fmt.Sprintf("이름: %s, 나이: %d", name, age)
fmt.Println(s)
// 출력: 이름: Alice, 나이: 25

// %v와 %T 사용
fmt.Printf("값: %v, 타입: %T\n", name, name)
// 출력: 값: Alice, 타입: string
```

#### 4. 주의사항
- 포맷 지정자의 개수와 인자의 개수가 일치해야 함
- 포맷 지정자의 타입과 인자의 타입이 일치해야 함
- %v는 모든 타입에 사용 가능한 범용 포맷 지정자

---

## **2️⃣ 문자열 빌더**  
많은 문자열을 연결할 때는 `strings.Builder`를 사용하는 것이 효율적입니다.

```go
import (
    "fmt"
    "strings"
)

// strings.Builder 사용
var builder strings.Builder

// 문자열 추가
builder.WriteString("Hello")
builder.WriteString(", ")
builder.WriteString("World")
builder.WriteRune('!')
builder.WriteByte('!')

// 결과 문자열 가져오기
result := builder.String()
fmt.Println(result)  // "Hello, World!!"

// 빌더 초기화
builder.Reset()

// 메모리 사용량 비교
s := ""
for i := 0; i < 1000; i++ {
    s += "a"  // 매번 새 문자열 생성 (비효율적)
}

builder.Reset()
for i := 0; i < 1000; i++ {
    builder.WriteByte('a')  // 기존 버퍼에 추가 (효율적)
}
```

✅ **Tip:** 
- 문자열은 불변이므로 `+` 연산자로 연결하면 매번 새 문자열이 생성됨
- `strings.Builder`는 내부 버퍼를 사용하여 효율적으로 문자열을 구성
- 대량의 문자열 연결 작업에는 항상 `strings.Builder`를 사용하는 것이 좋음

## **3️⃣ 정규 표현식**  
Go의 `regexp` 패키지를 사용하여 정규 표현식으로 문자열을 처리할 수 있습니다.

```go
import (
    "fmt"
    "regexp"
)

// 정규 표현식 컴파일
emailRegex := regexp.MustCompile(`^[a-z0-9._%+\-]+@[a-z0-9.\-]+\.[a-z]{2,4}$`)

// 문자열 매치 확인
fmt.Println(emailRegex.MatchString("user@example.com"))  // true
fmt.Println(emailRegex.MatchString("invalid-email"))     // false

// 문자열 추출
phoneRegex := regexp.MustCompile(`(\d{3})-(\d{4})-(\d{4})`)
str := "연락처: 010-1234-5678"
matches := phoneRegex.FindStringSubmatch(str)
if len(matches) > 0 {
    fmt.Println("전체 매치:", matches[0])  // 010-1234-5678
    fmt.Println("지역번호:", matches[1])   // 010
    fmt.Println("중간번호:", matches[2])   // 1234
    fmt.Println("끝번호:", matches[3])     // 5678
}

// 모든 매치 찾기
wordRegex := regexp.MustCompile(`\w+`)
text := "Go 언어는 2009년에 만들어졌습니다."
words := wordRegex.FindAllString(text, -1)
fmt.Println(words)  // [Go 2009] (RE2의 \w는 ASCII 문자만 매치)

// 문자열 치환
result := phoneRegex.ReplaceAllString(str, "($1) $2-$3")
fmt.Println(result)  // 연락처: (010) 1234-5678
```

✅ **Tip:** 
- `regexp.MustCompile`은 패턴이 유효하지 않으면 패닉을 발생시킴
- 정규 표현식은 강력하지만 복잡한 패턴은 성능에 영향을 줄 수 있음
- 단순한 문자열 작업에는 `strings` 패키지 함수가 더 효율적

## **4️⃣ 유니코드 처리**  
Go는 유니코드를 완벽하게 지원하며, `unicode` 패키지를 통해 문자 속성을 확인할 수 있습니다.

```go
import (
    "fmt"
    "unicode"
    "unicode/utf8"
)

// 문자열의 실제 문자(룬) 개수
s := "안녕하세요"
fmt.Println(len(s))                  // 15 (바이트 수)
fmt.Println(utf8.RuneCountInString(s))  // 5 (문자 수)

// 첫 번째 룬 디코딩
r, size := utf8.DecodeRuneInString(s)
fmt.Printf("첫 번째 문자: %c, 바이트 크기: %d\n", r, size)  // 첫 번째 문자: 안, 바이트 크기: 3

// 문자 속성 확인
for _, r := range "Go 2023! 한글123" {
    fmt.Printf("%c: 문자=%t, 숫자=%t, 공백=%t, 기호=%t\n",
        r,
        unicode.IsLetter(r),
        unicode.IsDigit(r),
        unicode.IsSpace(r),
        unicode.IsPunct(r))
}
```

✅ **Tip:** 
- 유니코드 문자열을 처리할 때는 항상 `[]rune` 변환이나 `for range`를 사용
- `utf8` 패키지는 UTF-8 인코딩된 문자열을 처리하는 함수를 제공
- 문자열 비교 시 정규화가 필요할 수 있음 (특히 발음 구별 기호가 있는 문자)

## **5️⃣ 문자열 변환**  
문자열과 다른 타입 간의 변환은 `strconv` 패키지를 사용합니다.

```go
import (
    "fmt"
    "strconv"
)

// 문자열 → 숫자
s1 := "42"
i, err := strconv.Atoi(s1)  // 문자열 → int
if err == nil {
    fmt.Println(i)  // 42
}

s2 := "3.14"
f, err := strconv.ParseFloat(s2, 64)  // 문자열 → float64
if err == nil {
    fmt.Println(f)  // 3.14
}

// 숫자 → 문자열
i = 42
s1 = strconv.Itoa(i)  // int → 문자열
fmt.Println(s1)  // "42"

f = 3.14
s2 = strconv.FormatFloat(f, 'f', 2, 64)  // float64 → 문자열
fmt.Println(s2)  // "3.14"
```

✅ **Tip:** 
- `strconv` 패키지는 문자열과 다른 타입 간의 변환을 제공
- 변환 실패 시 에러를 반환하므로 항상 에러 처리를 해야 함
- 성능이 중요한 경우 `fmt.Sprintf` 대신 `strconv` 함수를 사용
