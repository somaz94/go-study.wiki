# Go 클로저 (Closure) 개념 정리

---

## **1️⃣ 클로저(Closure)란?**
Go에서 **클로저(Closure)** 란 **외부 변수의 상태를 유지하는 함수**를 의미한다.  
✅ **함수 내부에서 외부 변수를 참조하고 수정할 수 있음.**  

```go
func counter() func() int {
    count := 0  // 외부 변수 선언 (상태 유지)
    
    return func() int {
        count++  // 상태를 유지하며 증가
        return count
    }
}
```

---

## **2️⃣ 클로저(Closure) 예제**
아래 코드는 counter 함수를 호출할 때마다 독립적인 카운터를 유지하는 예제이다.

```go
package main
import "fmt"

func counter() func() int {  // 첫 번째 함수 선언
    count := 0  // 클로저가 유지할 변수 count 변수는 클로저에 의해 캡처됨

    return func() int { // 두 번째 함수 선언 (익명 함수)
        count++  // 외부 변수를 증가 캡처된 count 변수 접근 및 수정
        return count
    }
}

func main() {
    c1 := counter()  // 첫 번째 클로저 생성
    fmt.Println(c1())  // 1
    fmt.Println(c1())  // 2
    fmt.Println(c1())  // 3

    c2 := counter()  // 두 번째 클로저 생성 (새로운 상태)
    fmt.Println(c2())  // 1 (새로운 카운터 시작)
    fmt.Println(c2())  // 2
}
```

**📌 실행 결과**
```
1
2
3
1
2
```

✅ **클로저의 특징:**
- counter() 함수가 실행될 때 새로운 클로저 함수가 생성됨.
- c1, c2 는 서로 다른 count 변수를 유지하고 있음.
- c1()을 여러 번 호출하면 count 값이 증가하지만, c2는 `counter()`를 다시 호출해 만든 별도의 count 변수를 쓰므로 1부터 다시 시작함.

---

## **3️⃣ 클로저의 활용 예제**
클로저는 데이터 은닉과 캡슐화에 유용하게 사용된다.

```go
package main
import "fmt"

// 사용자 정의 증가값을 가진 카운터 생성
func customCounter(start, step int) func() int {
    count := start - step  // 초기값 설정 (첫 호출 시 start가 되도록)
    
    return func() int {
        count += step  // 지정된 step만큼 증가
        return count
    }
}

func main() {
    // 5부터 시작해서 10씩 증가하는 카운터
    c1 := customCounter(5, 10)
    fmt.Println(c1())  // 5
    fmt.Println(c1())  // 15
    fmt.Println(c1())  // 25
    
    // 100부터 시작해서 -25씩 감소하는 카운터
    c2 := customCounter(100, -25)
    fmt.Println(c2())  // 100
    fmt.Println(c2())  // 75
    fmt.Println(c2())  // 50
}
```

**📌 실행 결과**
```
5
15
25
100
75
50
```

✅ **Tip:**
- 클로저를 통해 외부에서 직접 접근할 수 없는 변수를 만들 수 있음.
- 함수 팩토리 패턴을 구현할 때 유용하게 사용됨.

---

## **4️⃣ 클로저를 이용한 함수 팩토리**
클로저를 활용하여 특정 기능을 하는 함수를 동적으로 생성할 수 있다.

```go
package main
import "fmt"

// 곱셈 함수 생성기
func multiplier(factor int) func(int) int {
    return func(n int) int {
        return n * factor
    }
}

func main() {
    // 2를 곱하는 함수
    double := multiplier(2)
    // 10을 곱하는 함수
    times10 := multiplier(10)
    
    fmt.Println(double(5))    // 10
    fmt.Println(double(7))    // 14
    
    fmt.Println(times10(5))   // 50
    fmt.Println(times10(7))   // 70
}
```

**📌 실행 결과**
```
10
14
50
70
```

✅ **Tip:**
- 클로저를 이용하면 특정 동작을 하는 함수를 쉽게 생성할 수 있음.
- 함수의 동작을 인자로 바꿀 수 있어 코드 재사용성이 높아짐.

---

## **5️⃣ 클로저와 고루틴(Goroutine)**
클로저를 고루틴과 함께 사용할 때는 주의가 필요하다.

```go
package main
import (
    "fmt"
    "time"
)

func main() {
    // 잘못된 방식 (모든 고루틴이 같은 i를 참조)
    fmt.Println("잘못된 방식:")
    for i := 0; i < 5; i++ {
        go func() {
            fmt.Println(i)  // 루프가 끝난 후의 i 값을 출력
        }()
    }
    time.Sleep(time.Second)
    
    fmt.Println("\n올바른 방식:")
    // 올바른 방식 (각 고루틴이 자신만의 i 복사본을 가짐)
    for i := 0; i < 5; i++ {
        go func(val int) {
            fmt.Println(val)  // 파라미터로 전달된 i 값을 출력
        }(i)
    }
    time.Sleep(time.Second)
}
```

**📌 실행 결과 (실행마다 다를 수 있음)**
```
잘못된 방식:
5
5
5
5
5

올바른 방식:
0
1
2
3
4
```

✅ **주의사항:**
- 고루틴과 클로저를 함께 사용할 때는 변수 캡처에 주의해야 함.
- 루프 변수를 직접 참조하면 예상치 못한 결과가 발생할 수 있음 (Go 1.21 이하).
- Go 1.21 이하에서는 매개변수로 값을 전달하여 각 고루틴이 독립적인 값을 사용하도록 해야 함.
- Go 1.22부터는 for 루프 변수가 반복마다 새로 만들어지므로 '잘못된 방식' 코드도 0~4를 (순서 없이) 출력함. 위 실행 결과는 Go 1.21 이하 기준임.
