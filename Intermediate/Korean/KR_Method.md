### 📌 Go 메서드(Method) 개념 정리

---

## **1️⃣ 메서드(Method)란?**
Go에서 메서드는 **특정 타입에 연결된 함수**이다.  
✅ **리시버(Receiver)를 통해 함수를 특정 타입과 연결한다.**  

```go
// Circle 구조체 정의
type Circle struct {
    radius float64
}

// Circle 타입의 메서드 정의
func (c Circle) Area() float64 {
    return 3.14 * c.radius * c.radius
}

func main() {
    circle := Circle{radius: 5}
    area := circle.Area() // 메서드 호출
    fmt.Println("원의 넓이:", area) // 원의 넓이: 78.5 
}
```

✅ **Tip:**
- 메서드는 특정 타입과 연결된 함수.
- 일반 함수와 달리 특정 타입의 컨텍스트 내에서 호출됨.
- 리시버(Receiver)를 통해 타입과 함수를 연결.
- Go에서는 클래스 대신 이 방식으로 객체지향 프로그래밍을 구현.

## **1️⃣-1️⃣ 리시버(Receiver)란?**
리시버는 메서드가 속한 타입을 지정하는 매개변수이다.  
✅ **메서드의 정의에서 func 키워드와 메서드 이름 사이에 위치한다.**

```go
type Person struct {
    Name string
    Age  int
}

// (p Person)이 리시버이다
func (p Person) Introduce() string {
    return fmt.Sprintf("제 이름은 %s이고, %d살입니다.", p.Name, p.Age)
}

// (p *Person)이 포인터 리시버이다
func (p *Person) Birthday() {
    p.Age++
}
```

✅ **리시버의 특징:**
- 리시버는 메서드가 호출될 때 암시적으로 전달됨
- 리시버 변수명은 보통 타입의 첫 글자를 따서 짧게 작성 (예: `Person -> p`)
- 리시버를 통해 메서드 내에서 타입의 필드와 다른 메서드에 접근 가능
- 값 리시버와 포인터 리시버 중 선택 가능

✅ **리시버 네이밍 규칙:**
- 일관성 있게 사용 (한 타입 내에서 동일한 리시버 이름 사용)
- 1-2글자로 간단하게 작성 (this, self 같은 긴 이름 지양)
- 의미 있는 약자 사용 (예: `p` for `Person`, `c` for `Client`)

```go
type Rectangle struct {
    width, height float64
}

// 좋은 예: 간단하고 일관된 리시버 이름
func (r Rectangle) Area() float64 {
    return r.width * r.height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.width + r.height)
}

// 나쁜 예: 일관성 없고 불필요하게 긴 리시버 이름
func (this Rectangle) Scale(factor float64) Rectangle {
    return Rectangle{this.width * factor, this.height * factor}
}

func (rectangle Rectangle) Double() Rectangle {
    return Rectangle{rectangle.width * 2, rectangle.height * 2}
}
```

✅ **리시버 선택 가이드라인:**
1. 값 리시버 사용 시기:
   - 메서드가 리시버의 데이터를 수정하지 않을 때
   - 구조체가 작은 경우 (기본 타입, 작은 구조체 등)
   - 복사본이 필요한 경우

2. 포인터 리시버 사용 시기:
   - 메서드가 리시버의 데이터를 수정해야 할 때
   - 구조체가 큰 경우 (불필요한 복사 방지)
   - 일관성을 위해 (한 타입의 일부 메서드가 포인터 리시버를 필요로 할 때)

```go
// 값 리시버 예시
type Point struct {
    X, Y float64
}

func (p Point) Distance() float64 {
    return math.Sqrt(p.X*p.X + p.Y*p.Y)
}

// 포인터 리시버 예시
type Counter struct {
    count int
}

func (c *Counter) Increment() {
    c.count++
}

func main() {
    // 값 리시버 사용
    p := Point{3, 4}
    fmt.Println(p.Distance()) // 5 출력

    // 포인터 리시버 사용
    c := &Counter{0}
    c.Increment()
    fmt.Println(c.count) // 1 출력
}
```

---

## **2️⃣ Value Receiver vs. Pointer Receiver**
메서드는 **값 리시버(Value Receiver)** 또는 **포인터 리시버(Pointer Receiver)** 로 정의할 수 있다.  
✅ **값 리시버는 데이터 복사본을 사용하고, 포인터 리시버는 원본 데이터를 참조한다.**  

```go
type Counter struct {
    count int
}

// 값 리시버 메서드 - 원본 데이터 변경 안됨
func (c Counter) Increment() int {
    c.count++  // 복사본만 변경됨
    return c.count
}

// 포인터 리시버 메서드 - 원본 데이터 변경됨
func (c *Counter) IncrementByPointer() int {
    c.count++  // 원본 데이터 변경
    return c.count
}

func main() {
    counter := Counter{0}
    
    // 값 리시버 메서드 호출
    fmt.Println(counter.Increment())  // 1 출력
    fmt.Println(counter.count)        // 0 출력 (원본 변경 안됨)
    
    // 포인터 리시버 메서드 호출
    fmt.Println(counter.IncrementByPointer()) // 1 출력
    fmt.Println(counter.count)                // 1 출력 (원본 변경됨)
}
```

✅ **Tip:**
- 값 리시버: 메서드 내에서 리시버의 복사본을 사용하므로 원본 데이터 변경 불가.
- 포인터 리시버: 메서드 내에서 원본 데이터를 직접 참조하므로 변경 가능.
- 구조체가 크거나 메서드에서 구조체를 수정해야 할 경우 포인터 리시버 사용.
- 값 타입 변수로도 포인터 리시버 메서드를 호출할 수 있음 (Go가 자동으로 &counter 처리).

---

## **3️⃣ 메서드 vs. 함수**
Go에서 메서드와 함수는 **문법적으로 다르게 정의**된다.  
✅ **메서드는 특정 타입에 바인딩되지만, 함수는 독립적으로 존재한다.**  

```go
type Rectangle struct {
    width, height float64
}

// 메서드: Rectangle 타입에 바인딩됨
func (r Rectangle) Area() float64 {
    return r.width * r.height
}

// 함수: 독립적으로 존재
func CalculateArea(r Rectangle) float64 {
    return r.width * r.height
}

func main() {
    rect := Rectangle{width: 10, height: 5}
    
    // 메서드 호출
    area1 := rect.Area()
    
    // 함수 호출
    area2 := CalculateArea(rect)
    
    fmt.Println("메서드로 계산한 넓이:", area1) // 메서드로 계산한 넓이: 50
    fmt.Println("함수로 계산한 넓이:", area2) // 함수로 계산한 넓이: 50
}
```

✅ **Tip:**
- 메서드는 `func (리시버) 메서드명()` 형태로 정의.
- 함수는 `func 함수명()` 형태로 정의.
- 메서드는 객체 지향적 접근 방식을 제공.
- 함수는 절차적 프로그래밍 방식을 제공.
- 메서드는 해당 타입의 컨텍스트에서 호출됨 (`rect.Area()`).

---

## **4️⃣ 비구조체 타입의 메서드**
Go에서는 **구조체뿐만 아니라 모든 사용자 정의 타입에 메서드를 연결**할 수 있다.  
✅ **기본 타입을 확장하여 새로운 타입을 정의하고 메서드를 추가할 수 있다.**  

```go
// MyFloat 타입 정의 (float64 기반)
type MyFloat float64

// MyFloat 타입의 메서드
func (f MyFloat) Abs() float64 {
    if f < 0 {
        return float64(-f)
    }
    return float64(f)
}

// MyString 타입 정의 (string 기반)
type MyString string

// MyString 타입의 메서드
func (s MyString) Reverse() string {
    runes := []rune(string(s))
    for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
        runes[i], runes[j] = runes[j], runes[i]
    }
    return string(runes)
}

func main() {
    f := MyFloat(-12.34)
    fmt.Println("절대값:", f.Abs())  // 12.34 출력
    
    str := MyString("Hello, World!")
    fmt.Println("뒤집은 문자열:", str.Reverse())  // !dlroW ,olleH 출력
}
```

✅ **Tip:**
- 기본 타입(`int`, `string` 등)에 직접 메서드를 추가할 수 없음.
- 기본 타입을 기반으로 새로운 타입을 정의하고 그 타입에 메서드 추가 가능.
- 이를 통해 기본 타입을 확장하여 새로운 기능 추가 가능.
- 단, 새 타입과 기본 타입은 서로 다른 타입으로 취급됨.

---

## **5️⃣ 메서드 체이닝(Method Chaining)**
메서드가 **리시버 자신을 반환**하면 메서드 호출을 연결할 수 있다.  
✅ **메서드 체이닝을 쓰면 코드를 더 간결하고 읽기 쉽게 작성할 수 있다.**  

```go
type StringBuilder struct {
    buffer string
}

// 문자열 추가 메서드 (체이닝 가능)
func (sb *StringBuilder) Append(s string) *StringBuilder {
    sb.buffer += s
    return sb  // 자기 자신 반환
}

// 문자열 앞에 추가 메서드 (체이닝 가능)
func (sb *StringBuilder) Prepend(s string) *StringBuilder {
    sb.buffer = s + sb.buffer
    return sb  // 자기 자신 반환
}

// 대문자 변환 메서드 (체이닝 가능)
func (sb *StringBuilder) ToUpper() *StringBuilder {
    sb.buffer = strings.ToUpper(sb.buffer)
    return sb  // 자기 자신 반환
}

// 최종 문자열 반환 메서드
func (sb *StringBuilder) String() string {
    return sb.buffer
}

func main() {
    // 메서드 체이닝 사용
    result := new(StringBuilder).
        Append("Hello").
        Append(", ").
        Append("World").
        Prepend("Greeting: ").
        ToUpper().
        String()
    
    fmt.Println(result)  // GREETING: HELLO, WORLD 출력
}
```

✅ **Tip:**
- 메서드 체이닝을 위해 메서드는 리시버 포인터를 반환하는 것이 일반적.
- 체이닝은 코드를 더 간결하고 읽기 쉽게 만들 수 있음.
- 빌더 패턴, 플루언트 인터페이스 등의 구현에 유용함.
- 디버깅이 어려울 수 있으므로 적절히 사용해야 함.

---

## **6️⃣ 메서드 오버라이딩**
Go는 상속을 지원하지 않지만, **구조체 임베딩(Embedding)을 통해 메서드 오버라이딩과 유사한 기능**을 구현할 수 있다.  
✅ **임베딩된 타입의 메서드를 외부 타입에서 재정의할 수 있다.**  

```go
// 기본 도형 구조체
type Shape struct {
    name string
}

// Shape의 메서드
func (s Shape) Name() string {
    return s.name
}

func (s Shape) Area() float64 {
    return 0 // 기본 구현
}

// Circle 구조체 (Shape 임베딩)
type Circle struct {
    Shape  // 구조체 임베딩
    radius float64
}

// Circle의 Area 메서드 (오버라이딩)
func (c Circle) Area() float64 {
    return 3.14 * c.radius * c.radius
}

// Rectangle 구조체 (Shape 임베딩)
type Rectangle struct {
    Shape  // 구조체 임베딩
    width, height float64
}

// Rectangle의 Area 메서드 (오버라이딩)
func (r Rectangle) Area() float64 {
    return r.width * r.height
}

func main() {
    circle := Circle{
        Shape:  Shape{name: "원"},
        radius: 5,
    }
    
    rectangle := Rectangle{
        Shape:  Shape{name: "직사각형"},
        width:  10,
        height: 5,
    }
    
    // 메서드 호출
    fmt.Printf("%s의 넓이: %.2f\n", circle.Name(), circle.Area())
    fmt.Printf("%s의 넓이: %.2f\n", rectangle.Name(), rectangle.Area())
}
```

✅ **Tip:**
- 구조체 임베딩을 통해 기존 타입의 필드와 메서드를 새 타입에 포함시킬 수 있음.
- 임베딩된 타입의 메서드를 새 타입에서 재정의하여 오버라이딩과 유사한 효과 구현.
- 임베딩된 타입의 메서드는 새 타입에서 직접 호출 가능.
- 이는 Go에서 상속 대신 합성(Composition)으로 코드를 재사용하는 방식.

---

## **7️⃣ 함수 타입과 메서드**
Go에서는 **함수 타입에도 메서드를 정의**할 수 있다.  
✅ **함수를 일급 객체로 취급하여 더 유연한 프로그래밍이 가능하다.**  

```go
// 함수 타입 정의
type MathFunc func(float64, float64) float64

// 함수 타입에 메서드 추가
func (fn MathFunc) Description() string {
    return "이 함수는 두 개의 float64 인자를 받아 계산합니다."
}

// 함수 타입에 메서드 추가
func (fn MathFunc) Apply(a, b float64) float64 {
    return fn(a, b)  // 함수 자신을 호출
}

func main() {
    // 함수 타입의 변수 생성
    add := MathFunc(func(a, b float64) float64 {
        return a + b
    })
    
    multiply := MathFunc(func(a, b float64) float64 {
        return a * b
    })
    
    // 함수 타입의 메서드 호출
    fmt.Println(add.Description())
    fmt.Println("10 + 5 =", add.Apply(10, 5))
    
    fmt.Println(multiply.Description())
    fmt.Println("10 * 5 =", multiply.Apply(10, 5))
}
```

✅ **Tip:**
- 함수 타입에 메서드를 추가하여 함수를 더 강력하게 확장 가능.
- 콜백 함수, 이벤트 핸들러 등에 메타데이터나 추가 기능을 부여할 수 있음.
- 함수형 프로그래밍과 객체지향 프로그래밍의 특성을 결합한 접근 방식.

---

## **8️⃣ 메서드 표현식과 메서드 값**
Go에서는 **메서드를 일반 함수처럼 변수에 할당**하거나 **인자로 전달**할 수 있다.  
✅ **메서드 표현식과 메서드 값을 통해 메서드를 더 유연하게 사용할 수 있다.**  

```go
type Person struct {
    FirstName, LastName string
    Age int
}

func (p Person) FullName() string {
    return p.FirstName + " " + p.LastName
}

func (p *Person) SetAge(age int) {
    p.Age = age
}

func main() {
    p := Person{"John", "Doe", 30}
    
    // 메서드 값: 특정 리시버에 바인딩된 메서드
    fullName := p.FullName  // 메서드 값 (p에 바인딩됨)
    fmt.Println(fullName()) // "John Doe" 출력
    
    // 메서드 표현식: 타입에서 메서드를 추출한 함수
    getFullName := Person.FullName  // 메서드 표현식
    fmt.Println(getFullName(p))     // "John Doe" 출력 (첫 번째 인자로 리시버 전달)
    
    // 포인터 리시버 메서드의 경우
    setAge := (*Person).SetAge      // 메서드 표현식
    setAge(&p, 35)                  // 리시버와 인자 전달
    fmt.Println("나이:", p.Age)      // "나이: 35" 출력
}
```

✅ **Tip:**
- 메서드 값: 특정 리시버 인스턴스에 바인딩된 메서드 (리시버 인자 불필요).
- 메서드 표현식: 타입에서 추출한 함수로, 첫 번째 인자로 리시버를 전달해야 함.
- 메서드를 변수에 저장하거나 함수의 인자로 전달할 때 유용함.
- 콜백, 이벤트 핸들러, 함수형 프로그래밍 패턴에서 활용 가능.
