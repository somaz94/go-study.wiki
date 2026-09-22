# Go Map(맵) 개념 정리

---

## **1️⃣ Map 개요**
Map은 **Key-Value** 쌍으로 이루어진 해시테이블(Hash Table) 자료구조임.  
✅ **키(Key)를 통해 값을 빠르게 찾을 수 있음.**  

```go
// 정수를 키로 하고 문자열을 값으로 가지는 맵 선언
var idMap map[int]string

// 맵 초기화
idMap = make(map[int]string)
```

✅ **Tip:**
- 맵은 참조 타입(Reference Type) 으로, `nil` 값으로 초기화됨.
- 값을 추가하려면 `make()`나 리터럴로 먼저 초기화해야 함.

---

## **2️⃣ Map 초기화 (리터럴 사용)**
Map을 리터럴 방식으로 초기화할 수도 있음.

```go
tickers := map[string]string{
    "AAPL": "Apple Inc.",
    "GOOG": "Google LLC",
    "TSLA": "Tesla, Inc.",
}
```

✅ **Tip:**
- `map[Key타입]Value타입{}` 형식으로 선언 가능.
- `{ key: value }` 형태로 여러 값을 초기화 가능.

---

## **3️⃣ Map 값 추가 & 조회**
맵에 값을 추가하거나 읽는 방법:

```go
prices := make(map[string]float64)

// 값 추가 (키가 없으면 새로운 값 추가)
prices["Apple"] = 1.99
prices["Banana"] = 0.99
prices["Cherry"] = 2.49

// 값 조회
fmt.Println(prices["Banana"]) // 0.99 출력

// 존재하지 않는 키 조회
fmt.Println(prices["Mango"]) // 0 (float64의 zero 값) 출력
```

✅ **Tip:**
- 키가 존재하면 값 갱신, 없으면 추가됨.
- 존재하지 않는 키를 조회하면 해당 타입의 zero value 반환.

---

## **4️⃣ Map 값 삭제**
맵에서 특정 키를 삭제하려면 `delete()` 함수를 사용하면 됨.

```go
delete(prices, "Apple") // Apple 키 삭제
fmt.Println(prices) // Banana, Cherry만 남음
```

✅ **Tip:**
- 삭제할 키가 없어도 에러 발생하지 않음.

---

## **5️⃣ Map 키 존재 여부 체크**
맵에서 특정 키가 존재하는지 확인하려면 두 번째 반환값을 활용하면 됨.

```go
val, exists := prices["Banana"]

if exists {
    fmt.Println("Banana 가격:", val)
} else {
    fmt.Println("해당 키 없음")
}
```

✅ **Tip:**
- `exists` 값이 `true`면 키가 존재함.
- 키가 없으면 `false`를 반환하며, `val`은 타입의 기본값(0.0)이 됨.

---

## **6️⃣ for range를 사용한 Map 순회**
Map의 모든 요소를 순회하려면 `for range` 문을 사용하면 됨.

```go
students := map[int]string{
    101: "Alice",
    102: "Bob",
    103: "Charlie",
}

// 모든 요소 출력 (순서는 랜덤)
for id, name := range students {
    fmt.Println("ID:", id, "이름:", name)
}
```

✅ **Tip:**
- Map은 순서가 보장되지 않음 (Unordered).
- `for range`를 사용하면 각 요소의 키와 값을 얻을 수 있음.

---

## **7️⃣ Map 크기 확인**
Map에 저장된 요소의 개수를 확인하려면 `len()` 함수를 사용하면 됨.

```go
fmt.Println("학생 수:", len(students)) // 3 출력
```

✅ **Tip:**
- `len()` 함수는 맵에 저장된 키-값 쌍의 개수를 반환함.

---

## **8️⃣ Map을 함수 인자로 전달**
Map은 참조 타입이므로 함수에 전달할 때 값이 복사되지 않고 참조가 전달됨.

```go
func updatePrice(prices map[string]float64, item string, price float64) {
    prices[item] = price // 원본 맵이 변경됨
}

func main() {
    prices := map[string]float64{"Apple": 1.99, "Banana": 0.99}
    
    updatePrice(prices, "Apple", 2.49)
    fmt.Println(prices) // map[Apple:2.49 Banana:0.99] 출력
}
```

✅ **Tip:**
- 맵은 참조 타입이므로 함수 내에서 변경하면 원본도 변경됨.
- 배열과 달리 맵은 항상 참조로 전달됨.

---

## **9️⃣ 중첩 Map (Nested Map)**
Map의 값으로 다른 Map을 사용할 수 있음.

```go
// 학생별 과목 점수를 저장하는 중첩 맵
studentScores := map[string]map[string]int{
    "Alice": {
        "Math":    90,
        "Science": 85,
        "English": 95,
    },
    "Bob": {
        "Math":    80,
        "Science": 90,
        "English": 85,
    },
}

// Alice의 수학 점수 출력
fmt.Println(studentScores["Alice"]["Math"]) // 90 출력

// Charlie 추가 (먼저 내부 맵 초기화 필요)
studentScores["Charlie"] = map[string]int{
    "Math":    95,
    "Science": 98,
    "English": 92,
}
```

✅ **Tip:**
- 중첩 맵을 사용할 때는 내부 맵이 초기화되었는지 확인해야 함.
- 초기화되지 않은(nil) 내부 맵에 값을 쓰면 패닉(런타임 에러) 발생. 읽기는 제로값을 반환함.

---

## **🔟 Map과 Slice 조합**
Map의 값으로 슬라이스를 사용하거나, 슬라이스의 요소로 맵을 사용할 수 있음.

```go
// 카테고리별 상품 목록
productsByCategory := map[string][]string{
    "과일": {"사과", "바나나", "체리"},
    "채소": {"당근", "브로콜리", "시금치"},
}

// 과일 목록 출력
fmt.Println("과일 목록:", productsByCategory["과일"])

// 새 과일 추가
productsByCategory["과일"] = append(productsByCategory["과일"], "망고")

// 맵의 슬라이스
users := []map[string]string{
    {"name": "Alice", "role": "Admin"},
    {"name": "Bob", "role": "User"},
}

// 첫 번째 사용자 정보 출력
fmt.Println("이름:", users[0]["name"], "역할:", users[0]["role"])
```

✅ **Tip:**
- 맵과 슬라이스를 조합하면 복잡한 데이터 구조를 표현할 수 있음.
- 맵의 슬라이스를 사용할 때는 각 맵이 초기화되었는지 확인해야 함.
