### 📌 Go JSON 처리 가이드

---

## **1️⃣ JSON 처리**
Go에서 **JSON(JavaScript Object Notation)** 데이터를 다루는 방법을 알아봅시다.  
✅ **`encoding/json` 패키지를 사용하여 JSON 인코딩 및 디코딩을 쉽게 처리할 수 있습니다.**  

```go
package main

import (
    "encoding/json"
    "fmt"
    "os"
    "strings"
)

// 사용자 정보 구조체
type User struct {
    ID        int       `json:"id"`
    Name      string    `json:"name"`
    Email     string    `json:"email"`
    Active    bool      `json:"active"`
    CreatedAt string    `json:"created_at,omitempty"`
    Roles     []string  `json:"roles"`
    Address   *Address  `json:"address,omitempty"`
    Metadata  map[string]interface{} `json:"metadata,omitempty"`
}

// 주소 구조체
type Address struct {
    Street  string `json:"street"`
    City    string `json:"city"`
    Country string `json:"country"`
    ZipCode string `json:"zip_code"`
}

func main() {
    // 1. 구조체를 JSON으로 인코딩 (Marshal)
    user := User{
        ID:     1001,
        Name:   "고길동",
        Email:  "gildong@example.com",
        Active: true,
        Roles:  []string{"admin", "user"},
        Address: &Address{
            Street:  "디지털로 123",
            City:    "서울",
            Country: "대한민국",
            ZipCode: "12345",
        },
        Metadata: map[string]interface{}{
            "last_login": "2023-05-15",
            "visits": 42,
            "preferences": map[string]bool{
                "dark_mode": true,
                "notifications": false,
            },
        },
    }
    
    // 기본 인코딩
    jsonData, err := json.Marshal(user)
    if err != nil {
        fmt.Println("JSON 인코딩 오류:", err)
        return
    }
    fmt.Println("기본 JSON:")
    fmt.Println(string(jsonData))
    
    // 들여쓰기된 JSON 출력 (MarshalIndent)
    prettyJSON, _ := json.MarshalIndent(user, "", "  ")
    fmt.Println("\n들여쓰기된 JSON:")
    fmt.Println(string(prettyJSON))
    
    // 2. JSON을 구조체로 디코딩 (Unmarshal)
    jsonStr := `{
        "id": 2002,
        "name": "홍길순",
        "email": "gilsoon@example.com",
        "active": true,
        "roles": ["editor", "viewer"],
        "address": {
            "street": "강남대로 456",
            "city": "서울",
            "country": "대한민국",
            "zip_code": "54321"
        }
    }`
    
    var newUser User
    err = json.Unmarshal([]byte(jsonStr), &newUser)
    if err != nil {
        fmt.Println("JSON 디코딩 오류:", err)
        return
    }
    
    fmt.Println("\n디코딩된 사용자 정보:")
    fmt.Printf("ID: %d\n", newUser.ID)
    fmt.Printf("이름: %s\n", newUser.Name)
    fmt.Printf("이메일: %s\n", newUser.Email)
    fmt.Printf("활성 상태: %t\n", newUser.Active)
    fmt.Printf("역할: %v\n", newUser.Roles)
    if newUser.Address != nil {
        fmt.Printf("주소: %s, %s, %s\n", 
            newUser.Address.Street, 
            newUser.Address.City, 
            newUser.Address.Country)
    }
    
    // 3. 동적 JSON 처리 (map[string]interface{})
    jsonBlob := `{
        "name": "제품 A",
        "price": 15000,
        "in_stock": true,
        "tags": ["전자제품", "인기상품"],
        "dimensions": {
            "width": 30,
            "height": 20,
            "depth": 10
        }
    }`
    
    var result map[string]interface{}
    err = json.Unmarshal([]byte(jsonBlob), &result)
    if err != nil {
        fmt.Println("JSON 파싱 오류:", err)
        return
    }
    
    fmt.Println("\n동적 JSON 파싱 결과:")
    fmt.Printf("제품명: %s\n", result["name"])
    fmt.Printf("가격: %.0f\n", result["price"])
    fmt.Printf("재고 있음: %t\n", result["in_stock"])
    
    // 중첩된 객체와 배열 접근
    tags := result["tags"].([]interface{})
    fmt.Printf("태그: %v\n", tags)
    
    dimensions := result["dimensions"].(map[string]interface{})
    fmt.Printf("크기(WxHxD): %.0fx%.0fx%.0f\n", 
        dimensions["width"], 
        dimensions["height"], 
        dimensions["depth"])
    
    // 4. JSON 스트림 처리
    fmt.Println("\nJSON 스트림 처리:")
    
    // JSON 인코더 사용
    user.Name = "스트림테스트"
    encoder := json.NewEncoder(os.Stdout)
    encoder.SetIndent("", "  ")
    encoder.Encode(user)
    
    // JSON 디코더 사용
    jsonReader := strings.NewReader(`{"id": 3003, "name": "스트림디코딩", "email": "stream@example.com", "active": true}`)
    var streamUser User
    decoder := json.NewDecoder(jsonReader)
    decoder.Decode(&streamUser)
    
    fmt.Println("\n스트림에서 디코딩된 사용자:")
    fmt.Printf("ID: %d, 이름: %s\n", streamUser.ID, streamUser.Name)
}
```

✅ **Tip:**
- `json:"필드명"` 태그를 사용하여 JSON 필드 이름을 지정할 수 있습니다.
- `omitempty` 옵션을 사용하면 해당 필드가 비어있을 때 JSON에서 생략됩니다.
- `json.Marshal()`은 Go 데이터를 JSON 바이트로 변환합니다.
- `json.MarshalIndent()`는 들여쓰기가 적용된 가독성 좋은 JSON을 생성합니다.
- `json.Unmarshal()`은 JSON 데이터를 Go 구조체로 변환합니다.
- `map[string]interface{}`를 사용하여 구조를 모르는 JSON을 동적으로 처리할 수 있습니다.
- `json.NewEncoder()`와 `json.NewDecoder()`는 스트림 기반 JSON 처리에 유용합니다.
- 포인터 필드(`*Address`)에 `omitempty`를 붙이면 nil일 때 JSON에서 생략됩니다.
- 중첩된 구조체, 배열, 맵 등 복잡한 데이터 구조도 자동으로 처리됩니다.
- 타입 단언(type assertion)을 사용할 때는 패닉 방지를 위해 주의해야 합니다.
- 대용량 JSON 처리 시 스트림 기반 API를 사용하면 메모리 효율성이 높아집니다.
