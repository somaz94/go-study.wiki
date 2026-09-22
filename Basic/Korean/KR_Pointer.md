# Go 포인터 정리

---

## **1️⃣ 포인터 기본 개념**  
Go에서 **포인터(Pointer)는** 메모리 주소를 저장하는 변수이다.

```go
// 포인터 변수 선언 (nil로 초기화)
var p *int  // int 타입을 가리키는 포인터 선언
fmt.Println(p)  // <nil> 출력

// 포인터에 주소 할당
x := 10
p = &x
fmt.Println(p)   // x의 메모리 주소 출력 (예: 0xc000018030)
fmt.Println(*p)  // 10 출력 (역참조)
```

✅ **Tip:** 
- `&` 연산자: 변수의 메모리 주소를 가져옴 (주소 연산자)
- `*` 연산자: 포인터가 가리키는 주소의 값을 가져옴 (역참조 연산자)

---

## **2️⃣ 포인터를 통한 값 변경**  
포인터를 사용하면 함수 내에서 원본 변수의 값을 직접 변경할 수 있다.

```go
func changeValue(val *int) {
    *val = 100  // 포인터를 통해 원본 값 변경
}

x := 10
fmt.Println("변경 전:", x)  // 변경 전: 10
changeValue(&x)
fmt.Println("변경 후:", x)  // 변경 후: 100
```

✅ **Tip:** 함수에 포인터를 전달하면 값의 복사 없이 원본 데이터를 직접 수정할 수 있다.

---

## **3️⃣ 구조체와 포인터**  
구조체를 포인터로 다루면 큰 구조체를 복사하지 않고 필드를 수정할 수 있다.

```go
type Person struct {
    Name string
    Age  int
}

// 구조체 포인터 생성
p := &Person{Name: "홍길동", Age: 30}

// 포인터를 통한 필드 접근 (두 방법 모두 가능)
(*p).Age = 31  // 이 시점에서 p는 {홍길동 31}을 가리킴
p.Name = "김철수"  // Go에서는 자동으로 (*p).Name으로 해석, 이제 p는 {김철수 31}을 가리킴

fmt.Println(*p)  // {김철수 31} 출력
```

✅ **Tip:** Go에서는 구조체 포인터의 필드에 접근할 때 `(*p).Name` 대신 `p.Name`과 같이 간결하게 사용할 수 있다.

---

## **4️⃣ new() 함수로 포인터 생성**  
Go에서는 `new()` 함수를 사용하여 메모리를 할당하고 포인터를 반환할 수 있다.

```go
// new() 함수는 해당 타입의 메모리를 할당하고 포인터를 반환
p := new(int)  // int 타입의 메모리 할당 및 포인터 반환 (0으로 초기화됨)
*p = 42  // 포인터가 가리키는 값을 42로 변경
fmt.Println(*p)  // 42 출력

// 구조체에도 사용 가능
person := new(Person)  // Person{Name:"", Age:0}으로 초기화된 구조체 생성 및 포인터 반환
person.Name = "이영희"  // 필드 값 변경
person.Age = 25  // 필드 값 변경
fmt.Println(*person)  // {이영희 25} 출력
```

✅ **Tip:** `new(T)`는 T 타입의 제로값으로 초기화된 메모리를 할당하고 그 주소를 반환한다.

---

## **5️⃣ 포인터 배열과 슬라이스**  
포인터의 배열이나 슬라이스를 만들 수 있다.

```go
// 포인터 배열
a, b, c := 1, 2, 3
pointers := [3]*int{&a, &b, &c}  // a, b, c의 주소를 담은 포인터 배열 생성

for i, ptr := range pointers {
    fmt.Printf("pointers[%d] = %d\n", i, *ptr)
}
// 출력:
// pointers[0] = 1
// pointers[1] = 2
// pointers[2] = 3

// 포인터 슬라이스
names := []string{"Alice", "Bob", "Charlie"}
namePointers := make([]*string, len(names))  // 문자열 포인터 슬라이스 생성

for i := range names {
    namePointers[i] = &names[i]  // 각 문자열의 주소를 슬라이스에 저장
}

// 포인터를 통해 원본 데이터 수정
*namePointers[1] = "Bobby"  // "Bob"을 "Bobby"로 변경
fmt.Println(names)  // [Alice Bobby Charlie] 출력
```

✅ **Tip:** 포인터 배열/슬라이스는 여러 변수의 주소를 효율적으로 관리할 때 유용하다.

---

## **6️⃣ nil 포인터와 안전한 사용**  
포인터는 `nil`일 수 있으므로 사용 전에 확인이 필요하다.

```go
var p *int  // nil 포인터 선언 (초기값은 nil)

// nil 체크 없이 역참조하면 패닉 발생
// fmt.Println(*p)  // 패닉: runtime error: invalid memory address or nil pointer dereference

// 안전한 사용을 위한 nil 체크
if p != nil {
    fmt.Println(*p)  // p가 nil이 아닐 경우에만 실행
} else {
    fmt.Println("포인터가 nil입니다")  // 이 경우 "포인터가 nil입니다" 출력
}

// nil 포인터 초기화
p = new(int)  // 새 int 메모리 할당 (0으로 초기화)
*p = 100  // 값을 100으로 변경
fmt.Println(*p)  // 100 출력
```

✅ **Tip:** 포인터를 사용하기 전에 항상 `nil` 체크를 하는 습관을 들이면 런타임 패닉을 방지할 수 있다.

---

## **7️⃣ 함수 포인터**  
Go에서는 함수 포인터 대신 함수 타입과 함수 값을 사용한다.

```go
// 함수 타입 정의
type MathFunc func(int, int) int

// 함수들
func Add(a, b int) int { return a + b }
func Multiply(a, b int) int { return a * b }

// 함수 값 사용
func main() {
    var operation MathFunc  // MathFunc 타입의 변수 선언 (초기값은 nil)
    
    operation = Add  // Add 함수를 operation에 할당
    fmt.Println(operation(5, 3))  // 8 출력
    
    operation = Multiply  // Multiply 함수를 operation에 할당
    fmt.Println(operation(5, 3))  // 15 출력
    
    // 함수를 매개변수로 전달
    applyAndPrint(Add, 10, 20)      // 결과: 30
    applyAndPrint(Multiply, 10, 20) // 결과: 200
}

func applyAndPrint(fn MathFunc, a, b int) {
    fmt.Printf("결과: %d\n", fn(a, b))
}
```

✅ **Tip:** Go에서는 C/C++의 함수 포인터와 달리 함수 값을 직접 변수에 할당하고 전달할 수 있다.

---

## **8️⃣ 포인터 사용 시 주의사항**  
Go에서 포인터를 사용할 때 알아두어야 할 중요한 제약사항들이 있다.

```go
// 1. 포인터 산술 연산 불가
x := 10
p := &x  // x의 주소를 p에 할당
// p++ // 컴파일 에러: invalid operation: p++ (non-numeric type *int)

// 2. 다른 타입의 포인터 간 변환 제한
var i int = 42
var f float64 = 3.14
pi := &i  // int 포인터
// pf := (*float64)(pi) // 컴파일 에러: cannot convert pi (type *int) to type *float64

// 3. unsafe를 이용한 포인터 변환 (타입 안전성 보장 없음)
import "unsafe"
pf := (*float64)(unsafe.Pointer(pi)) // unsafe 패키지 사용 시 가능 (권장되지 않음)

// 4. 로컬 변수의 주소 반환은 안전
func getPointer() *int {
    x := 42  // 로컬 변수
    return &x // Go에서는 안전함 (이스케이프 분석으로 힙에 할당)
    // 다른 언어에서는 위험할 수 있지만, Go에서는 컴파일러가 자동으로 x를 힙에 할당
}
```

✅ **Tip:**
- Go에서는 포인터 산술 연산(포인터에 정수 더하기/빼기)이 허용되지 않는다.
- 타입 안전성을 위해 다른 타입의 포인터 간 직접 변환이 제한된다.
- 로컬 변수의 주소를 반환해도 안전하다 (Go 컴파일러가 자동으로 처리).
- 포인터 관련 고급 작업은 `unsafe` 패키지를 사용할 수 있지만 권장되지 않는다.
