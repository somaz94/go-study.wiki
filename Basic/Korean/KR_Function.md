# Go 함수 정리 (Function)

---

## **1️⃣ 함수 기본 개념**  
✅ Go에서 함수는 `func` 키워드를 사용하여 정의한다.  
✅ 함수의 **반환 타입은 매개변수 뒤에 작성**해야 한다.  

```go
func greet(name string) {
    fmt.Println("안녕하세요,", name)
}

func main() {
    greet("철수")
}
```

**📌 실행 결과**
```
안녕하세요, 철수
```

✅ **Tip:**
- 함수의 매개변수 타입은 변수 뒤에 작성 ( `name string` ).
- 반환 타입이 없는 함수는 `return` 을 생략할 수 있음.

---

## **2️⃣ Pass By Value (값 복사 전달)**
✅ Go에서 기본적으로 함수에 값을 전달하면 복사(copy)됨.<br/>
✅ 함수 내에서 값을 변경해도 원본 값은 바뀌지 않음.

```go
func updateValue(x int) {
    x = x * 2
}

func main() {
    num := 10
    updateValue(num)
    fmt.Println("변경 후:", num)  // 원본 값 변경되지 않음
}
```

**📌 실행 결과**
```
변경 후: 10
```

✅ **Tip:**
- 함수에 값을 넘기면 새로운 메모리 공간에 복사됨.
- 원본 값을 변경하려면 포인터 사용 필요!

---

## **3️⃣ Pass By Pointer (포인터 값 전달)**
✅ 변수의 주소를 전달하면 원본 값이 변경됨.<br/>
✅ 포인터(*)를 사용하여 값을 변경 가능.

```go
func updateReference(x *int) {
    *x = *x * 2  // 포인터로 값 변경
}

func main() {
    num := 10
    updateReference(&num)  // 주소 전달
    fmt.Println("변경 후:", num)
}
```

**📌 실행 결과**
```
변경 후: 20
```

✅ **Tip:**
- `&variable` → 변수의 메모리 주소 전달.
- `*pointer` → 포인터가 가리키는 값 변경.
- Go는 모든 인자를 값으로 전달함. 포인터 전달도 주소값을 복사해 넘기는 것이며, 복사된 주소로 원본을 변경함.

---

## **4️⃣ Variadic Function (가변 인자 함수)**
✅ `...`을 사용하여 가변 개수의 인자를 받을 수 있음.<br/>
✅ `range`를 사용하여 모든 인자 처리 가능.

```go
func printWords(words ...string) {
    for _, word := range words {
        fmt.Println(word)
    }
}

func main() {
    printWords("Go", "Python", "Java")
}
```

**📌 실행 결과**
```
Go
Python
Java
```

✅ **Tip:**
- words ...string → 여러 개의 문자열을 받을 수 있음.
- printWords() 호출 시 인자 개수에 제한 없음.

---

## **5️⃣ 함수 반환값 (Return Values)**
✅ 함수는 반환값이 없을 수도, 하나일 수도, 여러 개일 수도 있음.

```go
func add(a, b int) int {
    return a + b
}

func main() {
    sum := add(3, 5)
    fmt.Println("합계:", sum)
}
```

**📌 실행 결과**
```
합계: 8
```

✅ **Tip:**
- 반환 타입이 있는 함수는 return 키워드를 사용해야 함.

---

## **6️⃣ 다중 반환값 (Multiple Return Values)**
✅ Go에서는 여러 개의 값을 반환할 수 있음.<br/>
✅ 반환 타입을 `()`로 묶어서 여러 개 지정 가능.

```go
func divide(a, b int) (int, int) {
    quotient := a / b
    remainder := a % b
    return quotient, remainder
}

func main() {
    q, r := divide(10, 3)
    fmt.Println("몫:", q, "나머지:", r)
}
```

**📌 실행 결과**
```
몫: 3 나머지: 1
```

✅ **Tip:**
- return 키워드 뒤에 여러 개의 값을 ,로 구분하여 반환.
- 함수 호출 시 여러 개의 변수로 각 반환 값을 받을 수 있음.

---

## **7️⃣ Named Return Parameters (이름 있는 반환값)**
✅ 반환값에 이름을 미리 정의할 수 있음.<br/>
✅ return 문에서 값을 생략해도 자동 반환됨.

```go
func calcRectangle(width, height int) (area int, perimeter int) {
    area = width * height
    perimeter = 2 * (width + height)
    return  // 자동으로 area, perimeter 반환
}

func main() {
    a, p := calcRectangle(5, 10)
    fmt.Println("면적:", a, "둘레:", p)
}
```

**📌 실행 결과**
```
면적: 50 둘레: 30
```

✅ **Tip:**
- 함수 선언에서 반환 변수명을 정의하면, return 문에서 생략 가능.
- 코드 가독성이 증가하지만, 너무 남용하면 혼란을 초래할 수 있음.

---

## **8️⃣ 함수를 변수에 할당 (Function as Value)**
✅ Go에서는 함수를 변수에 할당하거나 다른 함수의 인자로 전달할 수 있음.

```go
func add(a, b int) int {
    return a + b
}

func main() {
    // 함수를 변수에 할당
    calculator := add
    
    // 변수를 통해 함수 호출
    result := calculator(5, 3)
    fmt.Println("결과:", result)
}
```

**📌 실행 결과**
```
결과: 8
```

✅ **Tip:**
- 함수를 변수에 할당할 때는 함수명만 사용 (괄호 없이).
- 이를 통해 함수형 프로그래밍 패턴 구현 가능.

---

## **9️⃣ 익명 함수 (Anonymous Functions)**
✅ 이름 없이 함수를 정의하고 바로 사용할 수 있음.<br/>
✅ 변수에 할당하거나 즉시 실행 가능.

```go
func main() {
    // 익명 함수 정의 및 변수에 할당
    square := func(n int) int {
        return n * n
    }
    
    // 익명 함수 호출
    fmt.Println("5의 제곱:", square(5))
    
    // 익명 함수 정의 및 즉시 실행
    result := func(a, b int) int {
        return a + b
    }(10, 20)
    
    fmt.Println("즉시 실행 결과:", result)
}
```

**📌 실행 결과**
```
5의 제곱: 25
즉시 실행 결과: 30
```

✅ **Tip:**
- 익명 함수는 클로저(closure)로 사용 가능.
- 함수 내부에서 외부 변수에 접근할 수 있음.

---

## **🔟 클로저 (Closures)**
✅ 함수가 자신이 생성된 환경의 변수를 기억하고 접근할 수 있는 기능.<br/>
✅ 함수 팩토리 패턴 등에 활용 가능.

```go
func makeCounter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

func main() {
    counter1 := makeCounter()
    counter2 := makeCounter()
    
    fmt.Println(counter1())  // 1
    fmt.Println(counter1())  // 2
    
    fmt.Println(counter2())  // 1 (별도의 count 변수를 가짐)
    
    fmt.Println(counter1())  // 3
}
```

**📌 실행 결과**
```
1
2
1
3
```

✅ **Tip:**
- 클로저는 함수가 선언될 때의 환경을 기억함.
- 각 클로저 인스턴스는 독립적인 상태를 유지.
- 데이터 은닉과 캡슐화에 유용하게 사용됨.
