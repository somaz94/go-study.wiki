# Go 함수 고급 개념 정리 (익명 함수, 일급 함수, 함수 타입 정의)

---

## **1️⃣ 익명 함수 (Anonymous Function)**
함수명이 없는 함수를 **익명 함수**라고 하며, **변수에 할당하거나 다른 함수의 매개변수로 직접 사용 가능**.

```go
package main

import "fmt"

func main() {
    // 익명 함수를 변수에 할당
    sum := func(nums ...int) int {
        total := 0
        for _, num := range nums {
            total += num
        }
        return total
    }

    // 익명 함수 호출
    result := sum(2, 4, 6, 8, 10)
    fmt.Println("합계:", result)
}
```

**📌 실행 결과**
```
합계: 30
```

✅ **Tip:**
- 익명 함수는 `func` 뒤에 **함수명을 명시하지 않고 정의**됨.  
- **변수에 할당된 후 `변수명(파라미터)` 형태로 호출 가능**.
- Go에서 `func(nums ...int)`와 같이 함수의 매개변수에 `...`을 붙이면, **가변 인자**를 받겠다는 의미임.

### 📌 가변 인자란?
- 매개변수의 개수가 정해져 있지 않고, **0개부터 여러 개까지** 전달 가능하다.
- `nums`는 `[]int` 타입의 **슬라이스(slice)** 로 인식된다.
- 즉, 아래 함수는 정수 여러 개를 받을 수 있는 함수다.

```go
func sum(nums ...int) int {
    total := 0
    for _, num := range nums {
        total += num
    }
    return total
}
```

---

## **2️⃣ 일급 함수 (First-Class Function)**
Go에서는 함수도 변수처럼 다룰 수 있으며, 다른 함수의 매개변수나 반환값으로 사용할 수 있음.

```go
package main

import "fmt"

func main() {
    // 익명 함수를 변수에 할당
    multiply := func(a int, b int) int {
        return a * b
    }

    // 함수를 다른 함수의 파라미터로 전달
    result1 := calculate(multiply, 3, 5)
    fmt.Println("곱셈 결과:", result1)

    // 익명 함수를 직접 전달
    result2 := calculate(func(x int, y int) int {
        return x + y
    }, 10, 20)

    fmt.Println("덧셈 결과:", result2)
}

// 함수를 파라미터로 받는 함수
func calculate(operation func(int, int) int, x int, y int) int {
    return operation(x, y)
}
```

**📌 실행 결과**
```
곱셈 결과: 15
덧셈 결과: 30
```

✅ **Tip:**
- 함수는 변수처럼 다룰 수 있으며, 다른 함수의 인자로 전달 가능.  
- `calculate` 함수는 함수를 인자로 받아 내부에서 실행함.

---

## **3️⃣ 함수 타입 정의 (Function Type with type)**
`type` 키워드를 사용하여 함수 타입을 정의할 수 있음.<br/>
정의한 함수 타입을 매개변수로 받으면 함수 시그니처를 한곳에서 관리할 수 있어 코드 가독성이 좋아짐.

```go
package main

import "fmt"

// 함수 타입 정의
type operation func(int, int) int

func main() {
    // 덧셈 연산 함수 정의
    add := func(a int, b int) int {
        return a + b
    }

    // 정의된 함수 타입을 활용하여 함수 전달
    result := execute(add, 7, 3)
    fmt.Println("결과:", result)
}

// 함수 타입을 사용한 함수 정의
func execute(op operation, x int, y int) int {
    return op(x, y)
}
```

**📌 실행 결과**
```
결과: 10
```

✅ **Tip:**
- `type`을 사용하여 함수 타입을 정의하면 코드가 간결해짐.  
- `execute` 함수는 `operation` 타입의 함수를 받아서 실행.

---

## **4️⃣ 클로저 (Closure)**
클로저는 **함수가 선언될 때의 환경을 기억하는 함수**로, 외부 변수에 접근하고 값을 유지할 수 있음.

```go
package main

import "fmt"

func main() {
    // 카운터 생성 함수 호출
    counter := createCounter(10)
    
    fmt.Println(counter())  // 11
    fmt.Println(counter())  // 12
    fmt.Println(counter())  // 13
    
    // 새로운 카운터 생성
    counter2 := createCounter(100)
    fmt.Println(counter2())  // 101
    
    // 첫 번째 카운터는 자신의 상태를 유지
    fmt.Println(counter())  // 14
}

// 클로저를 반환하는 함수
func createCounter(start int) func() int {
    // start 변수는 반환되는 클로저 함수에 의해 "캡처"됨
    return func() int {
        start++
        return start
    }
}
```

**📌 실행 결과**
```
11
12
13
101
14
```

✅ **Tip:**
- 클로저는 함수가 선언된 환경의 변수를 "캡처"하여 접근 가능.
- 각 클로저 인스턴스는 독립적인 상태를 유지함.
- 데이터 은닉과 상태 관리에 유용하게 사용됨.

---

## **5️⃣ 고차 함수 (Higher-Order Function)**
고차 함수는 **다른 함수를 매개변수로 받거나, 결과로 함수를 반환하는 함수** 를 말함.

| 기능 | 설명 | 예시 |
| --- | --- | --- |
| 함수를 인자로 받음 | 함수가 다른 함수를 매개변수로 받는 경우 | `mapFunc` |
| 함수를 반환함 | 함수가 새로운 함수를 반환하는 경우 | `makeAdder` |

**함수를 반환하는 고차 함수 예제 (`makeAdder`)**
```go
func makeAdder(base int) func(int) int {
    return func(n int) int {
        return base + n
    }
}
```

**분석**
- `makeAdder`는 고차 함수 (함수를 반환)
- 매개변수 `base` (기본값)
- 반환값 `함수 → func(int) int 타입의 함수`

**동작 흐름**
- `makeAdder(10)`을 호출하면, `base`가 10인 함수를 반환함.
- 반환된 함수는 `n`을 받아서 `base + n`을 계산하는 역할을 함.
- 즉, 반환된 함수는 `n`을 10 더하는 역할을 가진 `Adder` 함수가 됨.
```go
adder := makeAdder(10)  // adder는 func(int) int 타입 함수가 됨
fmt.Println(adder(5))   // 10 + 5 = 15 출력
```

**함수를 인자로 받는 고차 함수 예제 (`mapFunc`)**
```go
func mapFunc(numbers []int, fn func(int) int) []int {
    result := make([]int, len(numbers))
    for i, v := range numbers {
        result[i] = fn(v)
    }
    return result
}
```

**분석**
- `mapFunc`는 고차 함수 (함수를 인자로 받음)
- 매개변수 `numbers` (정수 슬라이스)
- 매개변수 `fn` (정수를 받아서 정수를 반환하는 함수)
- 반환값 `[]int` (정수 슬라이스)

**동작 흐름**
- `mapFunc`는 슬라이스(numbers)와, 각 요소를 처리할 함수(fn)를 받음.
- 반복문을 돌면서 각 요소에 `fn`을 적용하고, 그 결과를 새로운 슬라이스에 저장.
- 최종적으로 변환된 슬라이스 반환.
```go
numbers := []int{1, 2, 3, 4, 5}
squared := mapFunc(numbers, func(n int) int {
    return n * n
})
fmt.Println(squared)  // [1 4 9 16 25]
```

**고차 함수 설명**
| 타입 | 예제 | 설명 |
| --- | --- | --- |
| 함수를 반환하는 고차 함수 | makeAdder | 클로저를 만들어 "기본값 + 입력값" 계산하는 함수 반환 |
| 함수를 받는 고차 함수 | mapFunc | 각 요소에 함수를 적용해서 새로운 슬라이스 생성 |


**최종 예제 코드**
```go
package main

import "fmt"

func main() {
    // 함수를 반환하는 고차 함수 사용
    adder := makeAdder(10)
    fmt.Println(adder(5))  // 15
    
    // 함수를 인자로 받는 고차 함수 사용
    numbers := []int{1, 2, 3, 4, 5}
    result := mapFunc(numbers, func(n int) int {
        return n * n
    })
    
    fmt.Println(result)  // [1 4 9 16 25]
}

// 함수를 반환하는 고차 함수
func makeAdder(base int) func(int) int {
    return func(n int) int {
        return base + n
    }
}

// 함수를 인자로 받는 고차 함수
func mapFunc(numbers []int, fn func(int) int) []int {
    result := make([]int, len(numbers))
    for i, v := range numbers {
        result[i] = fn(v)
    }
    return result
}
```

**📌 실행 결과**
```
15
[1 4 9 16 25]
```

✅ **Tip:**
- 고차 함수는 함수형 프로그래밍의 핵심 개념.
- `makeAdder`는 함수를 반환하는 고차 함수.
- `mapFunc`는 함수를 인자로 받는 고차 함수.
- 이를 통해 코드의 재사용성과 추상화 수준을 높일 수 있음.
