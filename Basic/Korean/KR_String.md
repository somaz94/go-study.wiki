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
- 너비와 정렬을 지정할 수 있으며, `-`는 왼쪽 정렬을 의미한다.

---

## **5️⃣ 문자열 빌더**  
많은 문자열을 연결할 때는 `strings.Builder`를 사용하는 것이 효율적이다.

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
- 문자열은 불변이므로 `+` 연산자로 연결하면 매번 새 문자열이 생성된다.
- `strings.Builder`는 내부 버퍼를 사용하여 효율적으로 문자열을 구성한다.
- 대량의 문자열 연결 작업에는 항상 `strings.Builder`를 사용하자.

---

## **6️⃣ 정규 표현식**  
Go의 `regexp` 패키지를 사용하여 정규 표현식으로 문자열을 처리할 수 있다.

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
fmt.Println(words)  // [Go 언어는 2009 에 만들어졌습니다]

// 문자열 치환
result := phoneRegex.ReplaceAllString(str, "($1) $2-$3")
fmt.Println(result)  // 연락처: (010) 1234-5678
```

✅ **Tip:** 
- `regexp.MustCompile`은 패턴이 유효하지 않으면 패닉을 발생시킨다.
- 정규 표현식은 강력하지만 복잡한 패턴은 성능에 영향을 줄 수 있다.
- 단순한 문자열 작업에는 `strings` 패키지 함수가 더 효율적이다.

---

## **7️⃣ 유니코드 처리**  
Go는 유니코드를 완벽하게 지원하며, `unicode` 패키지를 통해 문자 속성을 확인할 수 있다.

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

// 유니코드 정규화
import "golang.org/x/text/unicode/norm"

// NFC(정준 결합) 정규화
s1 := "é"  // 단일 문자 (U+00E9)
s2 := "e\u0301"  // 'e'와 결합 악센트 (U+0065 U+0301)

fmt.Println(s1 == s2)  // false (바이트 표현이 다름)
fmt.Println(norm.NFC.String(s1) == norm.NFC.String(s2))  // true (정규화 후 동일)
```

✅ **Tip:** 
- 유니코드 문자열을 처리할 때는 항상 `[]rune` 변환이나 `for range`를 사용하자.
- `utf8` 패키지는 UTF-8 인코딩된 문자열을 처리하는 함수를 제공한다.
- 문자열 비교 시 정규화가 필요할 수 있다 (특히 발음 구별 기호가 있는 문자).

---

## **8️⃣ 문자열 변환**  
문자열과 다른 타입 간의 변환은 `strconv` 패키지를 사용한다.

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
i = 123
s3 := strconv.Itoa(i)  // int → 문자열
fmt.Println(s3)  // "123"

f = 3.14159
s4 := strconv.FormatFloat(f, 'f', 2, 64)  // float64 → 문자열 (소수점 2자리)
fmt.Println(s4)  // "3.14"

// 불리언 변환
b, _ := strconv.ParseBool("true")
fmt.Println(b)  // true

s5 := strconv.FormatBool(false)
fmt.Println(s5)  // "false"

// 진법 변환
i64, _ := strconv.ParseInt("1010", 2, 64)  // 2진수 → 10진수
fmt.Println(i64)  // 10

hex := strconv.FormatInt(255, 16)  // 10진수 → 16진수
fmt.Println(hex)  // "ff"
```

✅ **Tip:** 
- 문자열 변환 시 항상 오류 처리를 해야 한다.
- `strconv` 패키지는 다양한 형식의 문자열 변환 함수를 제공한다.
- 숫자 포맷팅이 필요하면 `strconv` 대신 `fmt.Sprintf`를 사용할 수도 있다.
