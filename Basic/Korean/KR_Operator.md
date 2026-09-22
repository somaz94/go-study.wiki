# Go 연산자 정리

---

## **1️⃣ 산술 연산자 (Arithmetic Operators)**  
Go에서 기본적인 산술 연산자를 사용할 수 있다.

```go
// 사칙연산 및 나머지 연산
a := 10
b := 3
c := (a + b) * 2 / 5
fmt.Println(c)  // 5

// 증감 연산자
i := 5
i++  // i = i + 1
i--  // i = i - 1
fmt.Println(i)  // 5
```

✅ **Tip:** `++` 및 `--` 연산자는 **단독으로만 사용 가능하며, 표현식 내에서 사용 불가**.

---

## **2️⃣ 관계 연산자 (Comparison Operators)**  
Go에서 두 값을 비교할 때 사용한다.

```go
a := 10
b := 20

fmt.Println(a == b)  // false (같은지 비교)
fmt.Println(a != b)  // true  (다른지 비교)
fmt.Println(a > b)   // false (큰지 비교)
fmt.Println(a <= b)  // true  (작거나 같은지 비교)
```

✅ **Tip:** `==`, `!=`, `>`, `<`, `>=`, `<=` 연산자는 **불리언 값(`true` 또는 `false`) 반환**.

---

## **3️⃣ 논리 연산자 (Logical Operators)**  
논리 연산자는 `&&`, `||`, `!` 을 사용한다.

```go
A := true
B := false

fmt.Println(A && B)   // false (AND)
fmt.Println(A || B)   // true  (OR)
fmt.Println(!(A && B)) // true  (NOT)
```

✅ **Tip:**  
- `&&` (AND) : 두 값이 모두 `true`일 때 `true` 반환  
- `||` (OR)  : 둘 중 하나라도 `true`이면 `true` 반환  
- `!` (NOT)  : `true` → `false`, `false` → `true`  

---

## **4️⃣ 비트 연산자 (Bitwise Operators)**  
비트 연산자는 비트 단위의 연산을 수행한다.

```go
a := 6  // 110 (Binary)
b := 3  // 011 (Binary)

fmt.Println(a & b)  // 2  (Binary AND → 010)
fmt.Println(a | b)  // 7  (Binary OR  → 111)
fmt.Println(a ^ b)  // 5  (Binary XOR → 101)
fmt.Println(a << 1) // 12 (Left Shift → 1100)
fmt.Println(b >> 1) // 1  (Right Shift → 001)
```

✅ **Tip:**  
- `&` (AND) : 둘 다 `1`일 때 `1` 반환  
- `|` (OR)  : 둘 중 하나라도 `1`이면 `1` 반환  
- `^` (XOR) : 다르면 `1`, 같으면 `0` 반환  
- `<<` (왼쪽 시프트) : 비트를 왼쪽으로 이동  
- `>>` (오른쪽 시프트) : 비트를 오른쪽으로 이동  

---

## **5️⃣ 할당 연산자 (Assignment Operators)**  
할당 연산자는 `=` 외에도 연산과 결합된 형태로 사용 가능하다.

```go
a := 10

a += 5   // a = a + 5
a -= 2   // a = a - 2
a *= 3   // a = a * 3
a /= 4   // a = a / 4
a %= 3   // a = a % 3
a <<= 2  // a = a << 2 (왼쪽 시프트)
a >>= 1  // a = a >> 1 (오른쪽 시프트)
a &= 1   // a = a & 1 (비트 AND)
a |= 2   // a = a | 2 (비트 OR)

fmt.Println(a)  // 결과 값 출력
```

✅ **Tip:** `+=`, `-=`, `*=`, `/=`, `%=` 등 연산자와 함께 사용할 수 있음.

---

## **6️⃣ 포인터 연산자 (Pointer Operators)**  
Go에서는 포인터 연산자를 사용할 수 있지만 **포인터 산술 연산(+, - 등)은 지원되지 않는다**.

```go
var num int = 42
var ptr *int = &num  // num의 주소를 할당

fmt.Println(ptr)   // 메모리 주소 출력 (예: 0xc000018030)
fmt.Println(*ptr)  // 포인터를 통해 값 출력 (Dereferencing) - 42 출력
```

✅ **Tip:**  
- `&` : 변수의 메모리 주소를 가져옴 (주소 연산자)  
- `*` : 포인터가 가리키는 주소의 값을 가져옴 (역참조 연산자)

<br/>

### **포인터 추가 설명**

#### **1. 포인터 선언 및 초기화**
```go
// 포인터 변수 선언 (nil로 초기화)
var p *int  // int 타입을 가리키는 포인터 선언
fmt.Println(p)  // <nil> 출력

// 포인터에 주소 할당
x := 10
p = &x
fmt.Println(p)   // x의 메모리 주소 출력
fmt.Println(*p)  // 10 출력
```

#### **2. 포인터를 통한 값 변경**
```go
x := 10
p := &x

*p = 20  // 포인터를 통해 x의 값을 변경
fmt.Println(x)  // 20 출력 (x의 값이 변경됨)
```

#### **3. 함수에서 포인터 사용**
```go
func changeValue(val *int) {
    *val = 100  // 포인터를 통해 원본 값 변경
}

x := 10
fmt.Println("변경 전:", x)  // 변경 전: 10
changeValue(&x)
fmt.Println("변경 후:", x)  // 변경 후: 100
```

#### **4. 구조체와 포인터**
```go
type Person struct {
    Name string
    Age  int
}

// 구조체 포인터 생성
p := &Person{Name: "홍길동", Age: 30}

// 포인터를 통한 필드 접근 (두 방법 모두 가능)
(*p).Age = 31
p.Name = "김철수"  // Go에서는 자동으로 (*p).Name으로 해석

fmt.Println(*p)  // {김철수 31} 출력
```

#### **5. new() 함수로 포인터 생성**
```go
// new() 함수는 해당 타입의 메모리를 할당하고 포인터를 반환
p := new(int)  // int 타입의 메모리 할당 및 포인터 반환
*p = 42
fmt.Println(*p)  // 42 출력
```

#### **6. nil과 포인터**
```go
// nil이란? 그리고 포인터가 nil인 이유
var p *int  // int 타입을 가리키는 포인터 선언 (초기화되지 않음)
fmt.Println(p)  // <nil> 출력

// p가 nil인 이유:
// - p는 *int 타입의 포인터지만, 아직 아무 주소도 가리키지 않음
// - 즉, p는 nil(값이 없음) 상태로 존재
// - 변수를 선언만 하고 초기화하지 않으면, Go에서는 자동으로 nil이 할당됨

// 포인터에 값 할당 후 nil이 아닌 상태
x := 10
p = &x  // x의 메모리 주소를 포인터 p에 저장
fmt.Println(p)   // x의 메모리 주소 출력 (예: 0xc0000140a0)
fmt.Println(*p)  // x의 값 (10) 출력

// nil 체크 방법
if p == nil {
    fmt.Println("포인터가 nil 상태입니다.")
} else {
    fmt.Println("포인터가 유효한 주소를 가리킵니다:", p)
}
```

✅ **주의사항:**
- Go에서는 C/C++과 달리 포인터 산술 연산(`p++`, `p+1` 등)이 허용되지 않음
- nil 포인터를 역참조하면 패닉(런타임 에러) 발생
- 포인터는 메모리 직접 접근으로 효율적이지만, 사용 시 주의 필요
- 포인터 변수를 선언하면 기본적으로 nil 상태이므로, 사용 전 nil인지 확인하는 습관을 들이면 좋음

---

