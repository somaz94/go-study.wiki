# Go 제어문 정리 (if 문 & switch 문)

---

## **1️⃣ if 문 (조건문)**  
Go의 `if` 문은 조건이 `true`일 경우 해당 블록을 실행한다.  
✅ **괄호(`()`) 없이 작성하며, `{`는 반드시 같은 줄에 있어야 한다.**  

```go
x := 15

if x > 10 {  // 조건이 true일 때 실행
    fmt.Println("x는 10보다 큽니다.")
} else if x == 10 {  // 추가 조건
    fmt.Println("x는 10입니다.")
} else {  // 위의 모든 조건이 false일 경우 실행
    fmt.Println("x는 10보다 작습니다.")
}
```

**📌 실행 결과**
```
x는 10보다 큽니다.
```

✅ **Tip:**  
- `if` 문에는 반드시 `Boolean` 타입 조건을 사용해야 함.  
- C/C++처럼 `1`, `0` 같은 숫자로 참/거짓 표현 불가.  

---

### **🔹 if 문에서 변수 선언 (Optional Statement 사용)**
Go에서는 `if` 문 내부에서 변수를 선언할 수 있다.

```go
if result := x * 2; result > 20 {
    fmt.Println("결과값이 20을 초과합니다:", result)
}
```

**📌 실행 결과**
```
결과값이 20을 초과합니다: 30
```

✅ **Tip:**  
- `result` 변수는 `if` 블록 내에서만 유효.  
- `if` 블록 바깥에서 사용하면 **컴파일 에러 발생!**  

---

## **2️⃣ switch 문 (조건 분기문)**  
`switch` 문은 여러 개의 조건을 비교할 때 사용된다.  

```go
day := 3
var dayName string

switch day {
case 1:
    dayName = "월요일"
case 2:
    dayName = "화요일"
case 3, 4:
    dayName = "수요일 또는 목요일"
default:
    dayName = "기타 요일"
}

fmt.Println(dayName)
```

**📌 실행 결과**
```
수요일 또는 목요일
```

✅ **Tip:**  
- 여러 개의 `case` 값을 쉼표(`,`)로 구분하여 나열 가능.  
- `default` 문을 사용하여 모든 case에 해당하지 않을 때 처리 가능.  

---

### **🔹 switch 문에서 표현식 사용**
`switch` 문에서는 변수뿐만 아니라 **표현식(Expression)** 을 사용할 수도 있다.

```go
num := 8

switch double := num * 2; {
case double > 10:
    fmt.Println("값이 10보다 큼:", double)
case double == 10:
    fmt.Println("값이 정확히 10:", double)
default:
    fmt.Println("값이 10보다 작음:", double)
}
```

**📌 실행 결과**
```
값이 10보다 큼: 16
```

✅ **Tip:**  
- `switch` 뒤에 변수 없이 사용 가능.  
- `case` 조건에는 **표현식 사용 가능** (`double > 10` 같은 조건문).  

---

## **3️⃣ Type Switch (타입 스위치)**
변수의 **타입을 판별**하여 실행할 수도 있다.

```go
var v interface{}
v = 3.14  // float 타입

switch v.(type) {
case int:
    fmt.Println("정수형입니다.")
case float64:
    fmt.Println("실수형입니다.")
case string:
    fmt.Println("문자열입니다.")
default:
    fmt.Println("알 수 없는 타입입니다.")
}
```

**📌 실행 결과**
```
실수형입니다.
```

✅ **Tip:**  
- `switch v.(type)` 을 사용하면 `v`의 타입을 확인 가능.  
- **인터페이스 타입(`interface{}`) 변수를 활용**해야 함.  

---

## **4️⃣ fallthrough (case 문 계속 실행)**
기본적으로 `switch` 문은 **일치하는 첫 번째 `case` 문만 실행한 후 종료**되지만, `fallthrough` 키워드를 사용하면 **다음 `case` 문도 실행**할 수 있다.

```go
num := 2

switch num {
case 1:
    fmt.Println("1 이하")
    fallthrough
case 2:
    fmt.Println("2 이하")
    fallthrough
case 3:
    fmt.Println("3 이하")
    fallthrough
default:
    fmt.Println("기본값")
}
```

**📌 실행 결과**
```
2 이하
3 이하
기본값
```

✅ **Tip:**  
- `fallthrough`를 사용하면 **다음 `case` 문을 강제로 실행**함.  
- 마지막 `case` 문에서 `fallthrough`를 사용하면 **에러 발생!**  

---
