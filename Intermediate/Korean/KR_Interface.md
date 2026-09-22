### 📌 Go 인터페이스(Interface) 개념 정리

---

## **1️⃣ 인터페이스(Interface)란?**
Go에서 인터페이스는 **메서드의 집합**을 정의한다.  
✅ **구조체가 필드의 집합이라면, 인터페이스는 메서드의 집합이다.**  

```go
// Logger 인터페이스 정의
type Logger interface {
    Log(message string)
    LogError(message string, err error)
}
```

✅ **Tip:**
- 인터페이스는 구현해야 할 메서드의 원형(시그니처)만 정의함.
- 인터페이스 자체는 메서드를 구현하지 않음.
- 인터페이스는 다형성(Polymorphism)을 구현하는 핵심 메커니즘.
- Go의 인터페이스는 암시적(implicit)으로 구현됨.

**Java vs Go 인터페이스 차이점**
- Java는 명시적으로 `implements` 키워드를 사용하여 인터페이스 구현
- Go는 명시적으로 `implements` 키워드를 사용하지 않음
```java
// Java에서의 구현
interface Animal {
    void makeSound();
}

class Dog implements Animal {  // implements 키워드 사용
    public void makeSound() {
        System.out.println("멍멍!");
    }
}
```

```go
// Go에서의 구현
type Animal interface {
    makeSound()
}

type Dog struct {}  // implements 키워드 없음

func (d Dog) makeSound() {  // 메서드만 구현하면 자동으로 인터페이스 구현
    fmt.Println("멍멍!")
}
```

---

## **2️⃣ 인터페이스 구현**
Go에서는 **타입이 인터페이스의 모든 메서드를 구현**하면 자동으로 해당 인터페이스를 구현한 것으로 간주한다.  
✅ **명시적인 선언 없이 인터페이스 규약을 충족하는 것만으로 구현된다.**  

```go
// 인터페이스 정의
type PaymentProcessor interface {
    ProcessPayment(amount float64) bool
    GetName() string
}

// CreditCard 타입 정의
type CreditCard struct {
    ownerName string
    cardNumber string
    expiryDate string
    cvv string
}

// CreditCard 타입이 PaymentProcessor 인터페이스 구현
func (c CreditCard) ProcessPayment(amount float64) bool {
    // 신용카드 결제 처리 로직
    fmt.Printf("%s 카드로 %.2f 원 결제 처리\n", c.cardNumber, amount)
    return true
}

func (c CreditCard) GetName() string {
    return c.ownerName
}

// PayPal 타입 정의
type PayPal struct {
    email string
    password string
}

// PayPal 타입이 PaymentProcessor 인터페이스 구현
func (p PayPal) ProcessPayment(amount float64) bool {
    // PayPal 결제 처리 로직
    fmt.Printf("%s 계정으로 %.2f 원 결제 처리\n", p.email, amount)
    return true
}

func (p PayPal) GetName() string {
    return p.email
}
```

✅ **Tip:**
- Go에서는 Java나 C#과 달리 `implements` 키워드가 없음.
- 타입이 인터페이스에 정의된 모든 메서드를 구현하면 자동으로 해당 인터페이스를 구현한 것으로 간주.
- 이를 "덕 타이핑(Duck Typing)"이라고도 함 - "오리처럼 걷고 오리처럼 꽥꽥거리면 오리로 간주한다".

---

## **3️⃣ 인터페이스 사용**
인터페이스를 사용하면 **다양한 타입을 동일한 방식으로 처리**할 수 있다.  
✅ **함수가 인터페이스를 매개변수로 받으면 해당 인터페이스를 구현한 모든 타입을 처리할 수 있다.**  

```go
// 결제 처리 함수 - 인터페이스를 매개변수로 받음
func ProcessOrder(processor PaymentProcessor, amount float64) {
    fmt.Printf("주문 처리 시작: %s\n", processor.GetName())
    
    if processor.ProcessPayment(amount) {
        fmt.Println("결제 성공! 주문 완료")
    } else {
        fmt.Println("결제 실패! 주문 취소")
    }
}

func main() {
    // 서로 다른 결제 방식 생성
    card := CreditCard{
        ownerName: "홍길동",
        cardNumber: "1234-5678-9012-3456",
        expiryDate: "12/25",
        cvv: "123",
    }
    
    paypal := PayPal{
        email: "hong@example.com",
        password: "securepassword",
    }
    
    // 동일한 함수로 서로 다른 결제 방식 처리
    ProcessOrder(card, 50000.0)
    ProcessOrder(paypal, 35000.0)
}
```

✅ **Tip:**
- 인터페이스를 통해 다형성 구현 가능.
- 코드 재사용성과 유연성 증가.
- 새로운 타입을 추가해도 기존 코드 수정 불필요.
- 테스트 용이성 증가 (모의 객체(mock) 사용 가능).

---

## **4️⃣ 빈 인터페이스(Empty Interface)**
Go에서 **빈 인터페이스 `interface{}`는 메서드가 없는 인터페이스**로, 모든 타입이 구현하는 인터페이스이다.  
✅ **모든 타입을 담을 수 있는 컨테이너 역할을 한다.**  

```go
// 빈 인터페이스를 매개변수로 받는 함수
func PrintAny(v interface{}) {
    fmt.Printf("값: %v, 타입: %T\n", v, v)
}

func main() {
    // 다양한 타입의 값을 빈 인터페이스에 할당
    var anyValue interface{}
    
    anyValue = 42
    PrintAny(anyValue)  // 값: 42, 타입: int
    
    anyValue = "Hello, Go"
    PrintAny(anyValue)  // 값: Hello, Go, 타입: string
    
    anyValue = true
    PrintAny(anyValue)  // 값: true, 타입: bool
    
    anyValue = []int{1, 2, 3}
    PrintAny(anyValue)  // 값: [1 2 3], 타입: []int
    
    // 다양한 타입을 직접 함수에 전달
    PrintAny(3.14159)   // 값: 3.14159, 타입: float64
    PrintAny(struct{ name string }{"Alice"})  // 값: {Alice}, 타입: struct { name string }
}
```

✅ **Tip:**
- `interface{}`는 Go에서 제네릭 타입의 역할을 함 (Go 1.18 이전).
- 모든 타입은 0개 이상의 메서드를 구현하므로 모든 타입이 빈 인터페이스를 만족함.
- 표준 라이브러리의 `fmt.Println()`, `json.Marshal()` 등이 `interface{}`를 사용.
- Go 1.18부터는 제네릭이 도입되어 일부 사용 사례가 대체됨.

---

## **5️⃣ Type Assertion**
**Type Assertion**은 인터페이스 값의 실제 타입을 확인하고 추출하는 방법이다.  
✅ **`x.(T)` 형태로 인터페이스 값 x가 타입 T임을 단언한다.**  

### 1. Type Assertion 기본 사용
```go
func main() {
    // 인터페이스 변수 선언 및 초기화
    var i interface{} = "Hello, Go"
    
    // Type Assertion - 문자열 타입 추출
    s, ok := i.(string)
    if ok {
        fmt.Println("문자열 값:", s)  // 문자열 값: Hello, Go
    } else {
        fmt.Println("문자열 타입이 아님")
    }
}
```

### 2. Type Assertion 에러 처리
```go
func main() {
    var i interface{} = "Hello, Go"

    // 1. 안전한 방식 (권장)
    n, ok := i.(int)
    if ok {
        fmt.Println("정수 값:", n)
    } else {
        fmt.Println("타입 단언 실패!")
        fmt.Printf("n의 제로값: %d\n", n)  // n은 int의 제로값인 0
    }

    // 2. 위험한 방식 (패닉 발생)
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("패닉 발생:", r)
        }
    }()
    
    n = i.(int)  // 패닉 발생: interface conversion: interface {} is string, not int
}
```

### 3. 타입별 제로값
```go
var i interface{} = "Hello"

// 각 타입 단언 실패 시의 제로값
intVal, ok := i.(int)       // 0
strVal, ok := i.(string)    // ""
boolVal, ok := i.(bool)     // false
floatVal, ok := i.(float64) // 0.0
var ptr *int
ptrVal, ok := i.(*int)      // nil
```

### 4. 다양한 타입 단언 예시
```go
var j interface{} = 123.45

// float64로 단언 시도 (성공)
if f, ok := j.(float64); ok {
    fmt.Printf("float64 값: %.2f\n", f)
}

// int로 단언 시도 (실패)
if n, ok := j.(int); ok {
    fmt.Printf("int 값: %d\n", n)
} else {
    fmt.Printf("타입 단언 실패! (값: %d, 실제 타입: %T)\n", n, j)
}
```

✅ **에러 발생 케이스:**
1. **패닉이 발생하는 경우**:
   - ok 변수 없이 직접 단언 시도 시
   - 런타임 에러 메시지: `panic: interface conversion: interface {} is [실제 타입], not [변환하려는 타입]`

2. **제로값이 반환되는 경우**:
   - 단언 실패 시 해당 타입의 제로값 반환
   - int → 0
   - string → ""
   - bool → false
   - 포인터 → nil

3. **타입 불일치 예시**:
   ```go
   var i interface{} = 42.5
   n, ok := i.(int)      // 실패: 실제 타입이 float64라 int로 단언 불가
   f, ok := i.(float32)  // 실패: 실제 타입이 float64라 float32로 단언 불가
   d, ok := i.(float64)  // 성공: i는 실제로 float64 타입
   ```

✅ **안전한 Type Assertion을 위한 Tip:**
1. 항상 `ok` 변수를 사용하여 단언 성공 여부 확인
2. 단언 실패 시의 제로값 처리 로직 구현
3. 필요한 경우 `recover()`를 사용하여 패닉 처리
4. 가능하면 Type Switch 사용 고려 (여러 타입 처리 시)
5. 타입 단언 전에 `reflect.TypeOf()`로 실제 타입 확인 가능

---

## **6️⃣ Type Switch**
**Type Switch**는 인터페이스 값의 실제 타입에 따라 다른 코드를 실행하는 방법이다.  
✅ **여러 타입을 한 번에 검사할 수 있어 효율적이다.**  

```go
func describe(i interface{}) {
    // Type Switch를 사용한 타입 분기 처리
    switch v := i.(type) {
    case string:
        fmt.Printf("문자열: %q (길이: %d)\n", v, len(v))
    case int, int32, int64:
        fmt.Printf("정수: %d\n", v)
    case float64:
        fmt.Printf("실수: %.2f\n", v)
    case []interface{}:
        fmt.Printf("슬라이스: %v (길이: %d)\n", v, len(v))
    case map[string]interface{}:
        fmt.Printf("맵: %v (크기: %d)\n", v, len(v))
    case nil:
        fmt.Println("nil 값")
    default:
        fmt.Printf("알 수 없는 타입: %T\n", v)
    }
}

func main() {
    describe("Hello")
    describe(42)
    describe(3.14159)
    describe([]interface{}{1, "two", true})
    describe(map[string]interface{}{"name": "Alice", "age": 30})
    describe(struct{ x, y int }{10, 20})
    
    var nilValue interface{}
    describe(nilValue)
}
```

✅ **Tip:**
- Type Switch는 `i.(type)` 구문을 사용하며, 이는 switch 문 내에서만 사용 가능.
- 여러 타입을 한 번에 처리할 수 있어 여러 Type Assertion보다 간결함.
- case 문에서 여러 타입을 콤마로 구분하여 같은 코드로 처리 가능.
- default 케이스로 처리되지 않은 타입 처리 가능.

---

## **7️⃣ 인터페이스 임베딩**
Go에서는 **인터페이스가 다른 인터페이스를 포함(임베딩)** 할 수 있다.  
✅ **인터페이스 합성을 통해 더 큰 인터페이스를 만들 수 있다.**  

```go
// 기본 인터페이스 정의
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// 인터페이스 임베딩을 통한 합성
type ReadWriter interface {
    Reader  // Reader 인터페이스 임베딩
    Writer  // Writer 인터페이스 임베딩
}

// 또는 아래와 같이 정의할 수도 있음
type ReadWriter2 interface {
    Read(p []byte) (n int, err error)
    Write(p []byte) (n int, err error)
}

// 인터페이스 구현
type File struct {
    // 필드 생략
}

func (f *File) Read(p []byte) (n int, err error) {
    // 읽기 구현
    fmt.Println("파일 읽기")
    return len(p), nil
}

func (f *File) Write(p []byte) (n int, err error) {
    // 쓰기 구현
    fmt.Println("파일 쓰기:", string(p))
    return len(p), nil
}

func main() {
    // File은 ReadWriter 인터페이스 구현
    var rw ReadWriter = &File{}
    
    rw.Read(make([]byte, 10))
    rw.Write([]byte("Hello, Interface Embedding!"))
}
```

✅ **Tip:**
- 인터페이스 임베딩으로 코드 재사용성 향상.
- 작은 단위의 인터페이스를 조합하여 더 큰 인터페이스 생성 가능.
- Go 표준 라이브러리에서 자주 사용되는 패턴 (👉🏻 io.ReadWriter, io.ReadCloser 등).
- 인터페이스 분리 원칙(Interface Segregation Principle)을 따르는 설계 가능.

---

## **8️⃣ 인터페이스 값**
Go에서 **인터페이스 값**은 실제 값(value)과 타입 정보(type)를 포함한다.  
✅ **인터페이스 값은 내부적으로 (타입, 값) 쌍으로 표현된다.**  

```go
type Stringer interface {
    String() string
}

type Person struct {
    Name string
    Age  int
}

func (p Person) String() string {
    return fmt.Sprintf("%s (%d세)", p.Name, p.Age)
}

func describe(s fmt.Stringer) {
    fmt.Printf("값: %v, 타입: %T\n", s, s)
}

func main() {
    // nil 인터페이스 값
    var s Stringer
    fmt.Printf("초기 상태 - 값: %v, 타입: %T\n", s, s)  // 값: <nil>, 타입: <nil>
    
    // 인터페이스에 값 할당
    p := Person{"김철수", 30}
    s = p
    
    // 인터페이스 값 출력
    fmt.Printf("할당 후 - 값: %v, 타입: %T\n", s, s)  // 값: 김철수 (30세), 타입: main.Person
    fmt.Println("String() 호출:", s.String())      // String() 호출: 김철수 (30세)
    
    // 함수에 인터페이스 전달
    describe(s)  // 값: 김철수 (30세), 타입: main.Person
    describe(Person{"이영희", 25})  // 값: 이영희 (25세), 타입: main.Person
}
```

✅ **Tip:**
- 인터페이스 값은 nil이 될 수 있음 (타입과 값이 모두 nil인 경우).
- 타입은 있지만 값이 nil인 인터페이스는 nil이 아님.
- 인터페이스 메서드 호출 시 동적 디스패치(dynamic dispatch)가 발생.
- 인터페이스 값의 내부 구조 이해는 디버깅과 성능 최적화에 도움이 됨.
