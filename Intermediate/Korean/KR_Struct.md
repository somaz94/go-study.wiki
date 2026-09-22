### 📌 Go 구조체(Struct) 개념 정리

---

## **1️⃣ 구조체(Struct)란?**
Go에서 구조체는 **서로 다른 타입의 데이터를 하나로 묶는 컨테이너**이다.  
✅ **Go의 구조체는 필드만 가지며, 메서드는 별도로 정의한다.**  

```go
// 구조체 정의
type Employee struct {
    ID        int
    Name      string
    Position  string
    Salary    float64
    HireDate  time.Time
}
```

✅ **Tip:**
- Go는 전통적인 OOP(Object-Oriented Programming, 객체 지향 프로그래밍) 언어와 달리 클래스 개념이 없음.
  - 대표적인 OOP 언어들 : Java, C++, Python, C#, Ruby, JavaScript, ...
- 구조체(Struct)가 클래스와 유사한 역할을 함.
- 구조체는 데이터(필드)만 포함하고, 행위(메서드)는 별도로 정의함.

---

## **2️⃣ 구조체 선언**
구조체는 **type 키워드**를 사용하여 정의한다.  
✅ **필드명과 타입을 명시하여 구조체의 구조를 정의한다.**  

```go
package main

import (
    "fmt"
    "time"
)

// 구조체 정의
type Product struct {
    ID        string
    Name      string
    Price     float64
    CreatedAt time.Time
    InStock   bool
}

func main() {
    // 구조체 사용 예시는 아래에서 계속...
    fmt.Println("제품 구조체 정의 완료")
    // 출력: 제품 구조체 정의 완료
}
```

✅ **Tip:**
- 구조체명이 대문자로 시작하면 외부 패키지에서 접근 가능(Public).
- 구조체명이 소문자로 시작하면 같은 패키지 내에서만 접근 가능(Private).
- 필드명도 대소문자에 따라 접근성이 결정됨.

---

## **3️⃣ 구조체 객체 생성**
구조체 타입으로부터 **객체를 생성**하는 여러 방법이 있다.  
✅ **객체 생성 시 필드값을 초기화할 수 있다.**  

```go
func main() {
    // 1. 빈 구조체 생성 후 필드 설정
    var p1 Product
    p1.ID = "P001"
    p1.Name = "노트북"
    p1.Price = 1299.99
    p1.CreatedAt = time.Now()
    p1.InStock = true
    
    // 2. 구조체 리터럴로 초기화 (모든 필드 순서대로)
    p2 := Product{"P002", "스마트폰", 899.99, time.Now(), true}
    
    // 3. 필드명을 지정하여 초기화 (순서 상관없음)
    p3 := Product{
        ID:        "P003",
        Name:      "태블릿",
        Price:     499.99,
        CreatedAt: time.Now(),
        InStock:   false,
    }
    
    // 4. new() 함수 사용 (포인터 반환)
    p4 := new(Product)
    p4.ID = "P004"
    p4.Name = "이어폰"
    
    fmt.Println("제품1:", p1.Name, "가격:", p1.Price)
    // 출력: 제품1: 노트북 가격: 1299.99
    fmt.Println("제품2:", p2.Name, "가격:", p2.Price)
    // 출력: 제품2: 스마트폰 가격: 899.99
    fmt.Println("제품3:", p3.Name, "가격:", p3.Price)
    // 출력: 제품3: 태블릿 가격: 499.99
    fmt.Println("제품4:", p4.Name) // 포인터지만 자동으로 역참조됨
    // 출력: 제품4: 이어폰
}
```

✅ **Tip:**
- 초기화되지 않은 필드는 `Zero value`를 가짐 (`int: 0`, `string: ""`, `bool: false`, `pointer: nil`).
- 구조체 포인터를 통해 필드에 접근할 때도 `.` 연산자 사용 (자동 역참조).
- 구조체는 기본적으로 mutable(가변적)하여 필드값 변경 가능.

---

## **4️⃣ 생성자(Constructor) 함수**
Go에는 생성자가 없지만, **함수를 통해 구조체를 초기화**하는 패턴을 사용한다.  
✅ **관례적으로 New + 구조체명 형태의 함수명을 사용한다.**  

```go
// 생성자 함수 정의
func NewProduct(id, name string, price float64) *Product {
    return &Product{
        ID:        id,
        Name:      name,
        Price:     price,
        CreatedAt: time.Now(),
        InStock:   true,
    }
}

// 사용 예시
func main() {
    // 생성자 함수 호출
    laptop := NewProduct("P001", "고성능 노트북", 1499.99)
    
    fmt.Println("제품명:", laptop.Name)
    // 출력: 제품명: 고성능 노트북
    fmt.Println("가격:", laptop.Price)
    // 출력: 가격: 1499.99
    fmt.Println("재고 여부:", laptop.InStock)
    // 출력: 재고 여부: true
}
```

✅ **Tip:**
- 생성자 함수는 구조체 포인터를 반환하는 것이 일반적 (메모리 효율성).
- 생성자에서 필요한 초기화 작업을 수행할 수 있음.
- 복잡한 초기화 로직이나 유효성 검사를 캡슐화할 수 있음.

---

## **5️⃣ 익명 구조체(Anonymous Struct)**
이름 없이 **즉석에서 구조체를 정의하고 사용**할 수 있다.  
✅ **일회성으로 사용되는 데이터 구조에 유용하다.**  

```go
func main() {
    // 익명 구조체 정의 및 초기화
    person := struct {
        Name    string
        Age     int
        Address string
    }{
        Name:    "홍길동",
        Age:     30,
        Address: "서울시 강남구",
    }
    
    fmt.Println("이름:", person.Name)
    // 출력: 이름: 홍길동
    fmt.Println("나이:", person.Age)
    // 출력: 나이: 30
    fmt.Println("주소:", person.Address)
    // 출력: 주소: 서울시 강남구
}
```

✅ **Tip:**
- 임시로 사용할 데이터 구조에 적합.
- JSON 변환 등 일회성 작업에 자주 사용됨.
- 코드의 다른 부분에서 재사용할 필요가 없을 때 유용.

---

## **6️⃣ 중첩 구조체(Nested Struct)**
구조체 안에 **다른 구조체를 포함**시킬 수 있다.  
✅ **복잡한 데이터 구조를 계층적으로 표현할 수 있다.**  

```go
type Address struct {
    Street  string
    City    string
    ZipCode string
    Country string
}

type Customer struct {
    ID      int
    Name    string
    Email   string
    Address Address      // 중첩 구조체
    Billing *Address     // 구조체 포인터
}

func main() {
    // 중첩 구조체 사용
    customer := Customer{
        ID:    1001,
        Name:  "김철수",
        Email: "kim@example.com",
        Address: Address{
            Street:  "테헤란로 123",
            City:    "서울",
            ZipCode: "06234",
            Country: "대한민국",
        },
        Billing: &Address{
            Street:  "강남대로 456",
            City:    "서울",
            ZipCode: "06123",
            Country: "대한민국",
        },
    }
    
    fmt.Println("고객명:", customer.Name)
    // 출력: 고객명: 김철수
    fmt.Println("도시:", customer.Address.City)
    // 출력: 도시: 서울
    fmt.Println("청구지 우편번호:", customer.Billing.ZipCode)
    // 출력: 청구지 우편번호: 06123
}
```

✅ **Tip:**
- 중첩 구조체를 통해 데이터를 논리적으로 그룹화할 수 있음.
- 중첩된 필드에 접근할 때는 점(`.`) 연산자를 연속해서 사용.
- 구조체 포인터를 사용하면 메모리를 절약할 수 있음 (값 복사 방지).

---

## **7️⃣ 구조체 임베딩(Struct Embedding)**
Go는 **구조체 임베딩**을 통해 상속과 유사한 기능을 제공한다.  
✅ **필드명 없이 타입만 선언하여 다른 구조체의 필드를 포함시킬 수 있다.**  

```go
type Person struct {
    Name    string
    Age     int
    Address string
}

type Employee struct {
    Person          // 임베디드 구조체 (상속과 유사)
    EmployeeID int
    Position   string
    Salary     float64
}

func main() {
    // 임베디드 구조체 사용
    emp := Employee{
        Person: Person{
            Name:    "박지민",
            Age:     28,
            Address: "부산시 해운대구",
        },
        EmployeeID: 10001,
        Position:   "개발자",
        Salary:     75000,
    }
    
    // 임베디드 필드에 직접 접근 가능
    fmt.Println("이름:", emp.Name)         // emp.Person.Name과 동일
    // 출력: 이름: 박지민
    fmt.Println("나이:", emp.Age)          // emp.Person.Age와 동일
    // 출력: 나이: 28
    fmt.Println("직원번호:", emp.EmployeeID)
    // 출력: 직원번호: 10001
    fmt.Println("직급:", emp.Position)
    // 출력: 직급: 개발자
    
    // 명시적으로 임베디드 구조체 접근도 가능
    fmt.Println("주소:", emp.Person.Address)
    // 출력: 주소: 부산시 해운대구
}
```

✅ **Tip:**
- 임베딩은 Go에서 상속을 대체하는 방식.
- 임베디드 구조체의 필드와 메서드를 직접 접근 가능.
- 필드명 충돌 시 외부 구조체의 필드가 우선됨.
- 명시적으로 임베디드 구조체 이름을 통해 접근할 수도 있음.

---

## **8️⃣ 구조체와 JSON**
구조체는 **JSON 데이터와 쉽게 변환**될 수 있다.  
✅ **태그(Tag)를 사용하여 JSON 필드명을 지정할 수 있다.** <br/>
✅ **만약 태그를 명시하지 않는다면, Go는 그대로 구조체 필드명을 JSON 키로 사용**

```go
type Product struct {
    ID        string    `json:"id"`
    Name      string    `json:"name"`
    Price     float64   `json:"price"`
    CreatedAt time.Time `json:"created_at"`
    InStock   bool      `json:"in_stock"`
    Tags      []string  `json:"tags,omitempty"`  // 값이 없으면 생략
    Details   string    `json:"-"`  // JSON 변환 시 제외
}

func main() {
    // 구조체 생성
    product := Product{
        ID:        "P005",
        Name:      "스마트워치",
        Price:     299.99,
        CreatedAt: time.Now(),
        InStock:   true,
        Tags:      []string{"전자기기", "웨어러블"},
        Details:   "내부용 상세 정보",
    }
    
    // 구조체를 JSON으로 변환
    jsonData, err := json.MarshalIndent(product, "", "  ")
    if err != nil {
        fmt.Println("JSON 변환 오류:", err)
        return
    }
    fmt.Println(string(jsonData))
    // 출력:
    // {
    //   "id": "P005",
    //   "name": "스마트워치",
    //   "price": 299.99,
    //   "created_at": "2023-07-15T14:30:45.123456789+09:00",
    //   "in_stock": true,
    //   "tags": ["전자기기", "웨어러블"]
    // }
    
    // JSON을 구조체로 변환
    jsonStr := `{"id":"P006","name":"블루투스 스피커","price":129.99,"in_stock":true}`
    var newProduct Product
    
    err = json.Unmarshal([]byte(jsonStr), &newProduct)
    if err != nil {
        fmt.Println("JSON 파싱 오류:", err)
        return
    }
    
    fmt.Println("파싱된 제품명:", newProduct.Name)
    // 출력: 파싱된 제품명: 블루투스 스피커
    fmt.Println("파싱된 가격:", newProduct.Price)
    // 출력: 파싱된 가격: 129.99
}
```

✅ **Tip:**
- 구조체 태그는 백틱(`)으로 둘러싸인 문자열.
- `json:"필드명"` 형식으로 JSON 필드명 지정.
- `omitempty` 옵션으로 빈 값 생략 가능.
- `-` 값을 사용하여 특정 필드 제외 가능.
- `encoding/json` 패키지의 Marshal/Unmarshal 함수로 변환.
- 슬라이스 타입(`[]string`) 필드는 JSON 배열로 변환됨.
```go
config := GitConfig{
    PRLabels: []string{"bugfix", "documentation", "enhancement"},
}
fmt.Println(config.PRLabels)  // 출력: [bugfix documentation enhancement]
```

---

## **9️⃣ 구조체 비교**
구조체는 **모든 필드가 비교 가능한 타입**이면 비교 연산자로 비교할 수 있다.  
✅ **구조체 간 동등성 비교가 가능하다.**  

```go
type Point struct {
    X int
    Y int
}

func main() {
    p1 := Point{10, 20}
    p2 := Point{10, 20}
    p3 := Point{20, 30}
    
    // 구조체 비교
    fmt.Println("p1 == p2:", p1 == p2)  // true
    // 출력: p1 == p2: true
    fmt.Println("p1 == p3:", p1 == p3)  // false
    // 출력: p1 == p3: false
    
    // 비교 불가능한 필드가 있는 구조체
    type ComplexData struct {
        Name  string
        Data  []int  // 슬라이스는 비교 불가능
    }
    
    // 아래 코드는 컴파일 에러 발생
    // c1 := ComplexData{"데이터1", []int{1, 2, 3}}
    // c2 := ComplexData{"데이터1", []int{1, 2, 3}}
    // fmt.Println(c1 == c2)  // 컴파일 에러
}
```

✅ **Tip:**
- 맵, 슬라이스, 함수 등 비교 불가능한 타입이 포함된 구조체는 == 연산자로 비교 불가.
- 비교 불가능한 필드가 있는 구조체는 `reflect.DeepEqual()` 함수 사용 가능.
- 커스텀 비교 함수를 작성하여 구조체 비교 로직 구현 가능.

```go
package main

import (
    "fmt"
    "reflect"
)

type ComplexData struct {
    Name  string
    Data  []int      // 슬라이스 (비교 불가능)
    Map   map[string]int  // 맵 (비교 불가능)
}

func main() {
    // 비교할 구조체 생성
    c1 := ComplexData{
        Name: "데이터1",
        Data: []int{1, 2, 3},
        Map: map[string]int{"a": 1, "b": 2},
    }
    
    c2 := ComplexData{
        Name: "데이터1",
        Data: []int{1, 2, 3},
        Map: map[string]int{"a": 1, "b": 2},
    }
    
    c3 := ComplexData{
        Name: "데이터1",
        Data: []int{1, 2, 4},  // 다른 값
        Map: map[string]int{"a": 1, "b": 2},
    }

    // reflect.DeepEqual을 사용한 비교
    fmt.Println("c1 == c2:", reflect.DeepEqual(c1, c2))  // true
    fmt.Println("c1 == c3:", reflect.DeepEqual(c1, c3))  // false

    // 중첩 구조체 비교
    type NestedStruct struct {
        Info    ComplexData
        Active  bool
    }

    n1 := NestedStruct{
        Info:   c1,
        Active: true,
    }

    n2 := NestedStruct{
        Info:   c2,
        Active: true,
    }

    fmt.Println("n1 == n2:", reflect.DeepEqual(n1, n2))  // true

    // 슬라이스 비교
    slice1 := []int{1, 2, 3, 4}
    slice2 := []int{1, 2, 3, 4}
    slice3 := []int{1, 2, 3, 5}

    fmt.Println("slice1 == slice2:", reflect.DeepEqual(slice1, slice2))  // true
    fmt.Println("slice1 == slice3:", reflect.DeepEqual(slice1, slice3))  // false

    // 맵 비교
    map1 := map[string]int{"a": 1, "b": 2}
    map2 := map[string]int{"b": 2, "a": 1}  // 순서가 다르지만 내용은 같음
    map3 := map[string]int{"a": 1, "b": 3}

    fmt.Println("map1 == map2:", reflect.DeepEqual(map1, map2))  // true
    fmt.Println("map1 == map3:", reflect.DeepEqual(map1, map3))  // false
}
```
- `reflect.DeepEqual()` 주요 특징
  - 비교 불가능한 타입(슬라이스, 맵 등)도 비교 가능 (함수는 둘 다 nil일 때만 같다고 판단)
  - 중첩된 구조체도 깊은 비교 수행
  - 맵의 경우 키의 순서와 관계없이 내용 비교
  - `nil` 과 빈 슬라이스/맵은 다르게 취급
  - 성능면에서는 `==` 연산자보다 느림
  - 주의사항:
    - 성능이 중요한 경우에는 커스텀 비교 함수를 작성하는 것이 좋음
    - `reflect` 패키지는 런타임에 타입을 검사하므로 컴파일 시점의 타입 안전성은 보장되지 않음

---

## **🔟 구조체 메서드**
Go에서는 **구조체에 메서드를 연결**할 수 있다.  
✅ **리시버(Receiver)를 사용하여 구조체와 메서드를 연결한다.**  

```go
type Rectangle struct {
    Width  float64
    Height float64
}

// 값 리시버 메서드
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// 포인터 리시버 메서드
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}

func main() {
    rect := Rectangle{Width: 10, Height: 5}
    
    // 메서드 호출
    area := rect.Area()
    fmt.Println("넓이:", area)  // 50
    // 출력: 넓이: 50
    
    // 포인터 리시버 메서드 호출
    rect.Scale(2)  // 자동으로 &rect로 변환됨
    fmt.Println("크기 조정 후 너비:", rect.Width)   // 20
    // 출력: 크기 조정 후 너비: 20
    fmt.Println("크기 조정 후 높이:", rect.Height)  // 10
    // 출력: 크기 조정 후 높이: 10
    fmt.Println("크기 조정 후 넓이:", rect.Area())  // 200
    // 출력: 크기 조정 후 넓이: 200
}
```

✅ **Tip:**
- 값 리시버: 구조체의 복사본을 사용하므로 원본 변경 불가.
- 포인터 리시버: 구조체의 참조를 사용하므로 원본 변경 가능.
- 일관성을 위해 한 구조체의 모든 메서드는 같은 리시버 타입 사용 권장.
- 구조체가 크거나 수정이 필요한 경우 포인터 리시버 사용 권장.