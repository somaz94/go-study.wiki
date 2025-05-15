# Go 변수, 상수, 키워드 정리

---

## **1️⃣ 변수 (Variable)**  
Go에서 변수를 선언하는 방법:

```go
var a int  // 정수형 변수 선언
var f float32 = 11.0  // 실수형 변수 선언 및 초기화
```

변수 값 변경:

```go
a = 10
f = 12.0
```

여러 개의 변수 선언:

```go
var i, j, k int  // 여러 개의 같은 타입 변수 선언
var i, j, k int = 1, 2, 3  // 여러 개의 변수 선언 및 초기화
```

타입 추론 사용:

```go
var i = 1   // 정수형 변수
var s = "Hi"  // 문자열 변수
```

**단축 변수 선언 (`:=`)**
```go
i := 1  // var 없이 := 사용 (함수 내에서만 가능)
```

✅ **주의:** `:=` 문법은 함수 내부에서만 사용 가능!

<br/>

---

## **2️⃣ `:=` vs `=` 차이점**

Go에서 **`:=` (단축 선언)** 과 **`=` (할당 연산자)** 의 차이는 다음과 같습니다.

| 연산자 | 사용 목적 | 특징 |
| --- | --- | --- |
| `:=` | **새로운 변수 선언** 및 값 할당 | 블록 내에서 처음 등장하는 변수여야 함 |
| `=` | **기존 변수의 값 변경** | 이미 선언된 변수를 재할당할 때 사용 |

📌 **즉, `:=` 는 새로운 변수를 선언할 때 사용하고, `=` 는 기존 변수를 변경할 때 사용해야 함.**

<br/>

---

## **3️⃣ 상수 (Constant)**
Go에서 상수를 선언하는 방법:

```go
const c int = 10
const s string = "Hi"
```

타입 추론 사용:

```go
const c = 10
const s = "Hi"
```

여러 개의 상수 선언:

```go
const (
    Visa   = "Visa"
    Master = "MasterCard"
    Amex   = "American Express"
)
```

**`iota` 사용 (자동 증가 값 부여)**

```go
const (
    Apple = iota  // 0
    Grape         // 1
    Orange        // 2
)
```

✅ **Tip:** `iota`는 `0`부터 시작하여 자동으로 증가하는 값.

<br/>

---

## **4️⃣ Go 키워드 (예약어)**
다음은 Go에서 예약된 키워드로, 변수명이나 상수명으로 사용할 수 없음.

```go
break     default     func      interface  select
case      defer       go        map        struct
chan      else        goto      package    switch
const     fallthrough if        range      type
continue  for         import    return     var
```

---