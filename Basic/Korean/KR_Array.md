# Go 배열(Array) 개념 정리

---

## **1️⃣ 배열(Array)란?**
배열은 **동일한 타입의 데이터를 연속된 메모리 공간에 저장하는 자료구조**이다.  
✅ **배열의 크기는 선언 시 고정되며, 인덱스는 `0`부터 시작한다.**  

```go
// 정수형 배열 선언
var arr [3]int  // 크기가 3인 정수형 배열 선언
arr[0] = 10
arr[1] = 20
arr[2] = 30

fmt.Println(arr[1])  // 20 출력
```

✅ **Tip:**
- 배열 크기는 [크기]타입 형태로 선언 (C, Java와 다름).
- 배열의 크기는 타입의 일부 ([3]int와 [5]int는 다른 타입으로 인식됨).

---

## **2️⃣ 배열 초기화**
배열을 선언할 때 초기값을 설정할 수 있다.

```go
// 배열 선언과 동시에 초기화
var arr1 = [3]int{10, 20, 30}
fmt.Println(arr1)

// 배열 크기 자동 할당 (초기값 개수만큼 크기 설정)
var arr2 = [...]int{5, 15, 25, 35}
fmt.Println(arr2)
```

**📌 실행 결과**
```
[10 20 30]
[5 15 25 35]
```

✅ **Tip:**
- 배열 크기를 ... 로 생략하면, 초기화된 요소 개수에 맞춰 자동 설정됨.

---

## **3️⃣ 다차원 배열**
Go는 다차원 배열(Multi-dimensional Array) 을 지원한다.

```go
// 2차원 배열 선언
var matrix [2][3]int  // 2행 3열 배열
matrix[0][0] = 1
matrix[0][1] = 2
matrix[0][2] = 3
matrix[1][0] = 4
matrix[1][1] = 5
matrix[1][2] = 6

fmt.Println(matrix)
fmt.Println(matrix[1][2])  // 6 출력
```

**📌 실행 결과**
```
[[1 2 3] [4 5 6]]
6
```

✅ **Tip:**
- 다차원 배열은 [행][열]타입 형태로 선언.
- 다차원 배열 요소는 [행][열] 인덱스로 접근.

---

## **4️⃣ 다차원 배열 초기화**
다차원 배열의 초기화는 배열 안에 다시 배열을 정의하는 형태로 한다.

```go
var matrix = [2][3]int{
    {10, 20, 30},  // 1행
    {40, 50, 60},  // 2행 (닫는 중괄호가 다음 줄이면 끝의 `,` 필수)
}

fmt.Println(matrix)
fmt.Println(matrix[0][2])  // 30 출력
```

**📌 실행 결과**
```
[[10 20 30] [40 50 60]]
30
```

✅ **Tip:**
- {} 중괄호를 사용하여 각 행을 하나의 배열처럼 표현.
- 닫는 중괄호를 다음 줄에 쓰면 마지막 행 끝의 ,는 생략할 수 없음 (생략하면 컴파일 에러).

---

## **5️⃣ 배열 순회 (Iteration)**
배열의 모든 요소를 순회하는 방법은 여러 가지가 있다.

```go
// 배열 선언 및 초기화
arr := [5]int{10, 20, 30, 40, 50}

// 1. 전통적인 for 루프
fmt.Println("전통적인 for 루프:")
for i := 0; i < len(arr); i++ {
    fmt.Printf("arr[%d] = %d\n", i, arr[i])
}

// 2. range를 사용한 for 루프
fmt.Println("\nrange를 사용한 for 루프:")
for index, value := range arr {
    fmt.Printf("arr[%d] = %d\n", index, value)
}

// 3. 인덱스만 필요한 경우
fmt.Println("\n인덱스만 사용:")
for i := range arr {
    fmt.Printf("arr[%d] = %d\n", i, arr[i])
}

// 4. 값만 필요한 경우
fmt.Println("\n값만 사용:")
for _, value := range arr {
    fmt.Printf("%d ", value)
}
```

**📌 실행 결과**
```
전통적인 for 루프:
arr[0] = 10
arr[1] = 20
arr[2] = 30
arr[3] = 40
arr[4] = 50

range를 사용한 for 루프:
arr[0] = 10
arr[1] = 20
arr[2] = 30
arr[3] = 40
arr[4] = 50

인덱스만 사용:
arr[0] = 10
arr[1] = 20
arr[2] = 30
arr[3] = 40
arr[4] = 50

값만 사용:
10 20 30 40 50
```

✅ **Tip:**
- `range`를 사용하면 인덱스와 값을 동시에 얻을 수 있음.
- 인덱스만 필요한 경우 `for i := range arr` 형태 사용.
- 값만 필요한 경우 `for _, value := range arr` 형태 사용 (언더스코어 `_`로 인덱스 무시).

---

## **6️⃣ 배열 복사**
Go에서 배열은 값 타입이므로, 배열을 다른 변수에 할당하면 전체 배열이 복사된다.

```go
// 원본 배열
original := [3]int{1, 2, 3}

// 배열 복사 (값 복사)
copied := original

// 복사본 수정
copied[0] = 99

fmt.Println("원본 배열:", original)
fmt.Println("복사된 배열:", copied)
```

**📌 실행 결과**
```
원본 배열: [1 2 3]
복사된 배열: [99 2 3]
```

동적 크기의 데이터 구조가 필요한 경우 슬라이스(Slice)를 사용한다.
```go
slice := []int{1, 2, 3} // dynamically-sized
slice = append(slice, 4) // 4를 추가

fmt.Println(slice) // [1 2 3 4]
```

✅ **Tip:**
- 배열은 값 타입이므로 함수에 전달할 때도 전체가 복사됨.
- 큰 배열을 복사하면 성능에 영향을 줄 수 있으므로 주의.
- 참조 전달이 필요한 경우 슬라이스(Slice)나 포인터를 사용해야 함.

---

## **7️⃣ 배열 비교**
같은 타입의 배열은 `==` 연산자로 비교할 수 있다.

```go
arr1 := [3]int{1, 2, 3}
arr2 := [3]int{1, 2, 3}
arr3 := [3]int{3, 2, 1}
arr4 := [4]int{1, 2, 3, 4}

fmt.Println("arr1 == arr2:", arr1 == arr2)  // true
fmt.Println("arr1 == arr3:", arr1 == arr3)  // false

// 다른 크기의 배열은 비교할 수 없음 (컴파일 에러)
// fmt.Println("arr1 == arr4:", arr1 == arr4)
```

**📌 실행 결과**
```
arr1 == arr2: true
arr1 == arr3: false
```

✅ **Tip:**
- 배열 비교는 모든 요소가 같은지 확인함.
- 크기가 다른 배열은 서로 다른 타입이므로 비교할 수 없음 (컴파일 에러).
- 슬라이스는 `==` 연산자로 비교할 수 없음 (`reflect.DeepEqual` 함수 사용 필요).

**참고**

언어 | 크기 고정 | 크기 가변
--- | --- | ---
Go | Array `[3]int` (크기 고정, 요소는 변경 가능) | Slice `[]int` (크기 가변)
Python | Tuple `(1,2,3)` (요소 변경 불가) | List `[1,2,3]` (요소 변경 가능)

---