### 📌 Go 리플렉션 프로그래밍

---

## **1️⃣ 리플렉션 개요**  
리플렉션은 프로그램이 실행 중에 자신의 구조를 검사하고 수정할 수 있는 능력이다. Go에서는 `reflect` 패키지를 통해 리플렉션 기능을 제공한다.

```go
import (
    "fmt"
    "reflect"
)

func main() {
    // 기본 타입에 대한 리플렉션
    i := 42
    s := "Hello, Reflection"
    f := 3.14159
    
    inspectValue(i)
    inspectValue(s)
    inspectValue(f)
    
    // 구조체에 대한 리플렉션
    type Person struct {
        Name    string `json:"name" validate:"required"`
        Age     int    `json:"age" validate:"min=0,max=130"`
        Address string `json:"address,omitempty"`
    }
    
    p := Person{Name: "홍길동", Age: 30, Address: "서울시"}
    inspectValue(p)
}

// 값 검사 함수
func inspectValue(v interface{}) {
    // reflect.ValueOf()로 값의 리플렉션 객체 얻기
    val := reflect.ValueOf(v)
    
    // reflect.TypeOf()로 타입의 리플렉션 객체 얻기
    typ := reflect.TypeOf(v)
    
    fmt.Println("=== 값 검사 ===")
    fmt.Printf("값: %v\n", v)
    fmt.Printf("타입: %s\n", typ)
    fmt.Printf("종류: %s\n", val.Kind())
    
    // 종류에 따른 추가 정보 출력
    switch val.Kind() {
    case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
        fmt.Printf("정수 값: %d\n", val.Int())
    case reflect.Float32, reflect.Float64:
        fmt.Printf("실수 값: %f\n", val.Float())
    case reflect.String:
        fmt.Printf("문자열 길이: %d\n", val.Len())
    case reflect.Struct:
        fmt.Printf("구조체 필드 수: %d\n", val.NumField())
        
        // 구조체 필드 순회
        for i := 0; i < val.NumField(); i++ {
            field := typ.Field(i)
            value := val.Field(i)
            fmt.Printf("  필드 #%d: %s (%s) = %v\n", i, field.Name, field.Type, value)
            
            // 태그 정보 출력
            if tag := field.Tag; tag != "" {
                fmt.Printf("    태그: %s\n", tag)
                fmt.Printf("    json 태그: %s\n", tag.Get("json"))
                fmt.Printf("    validate 태그: %s\n", tag.Get("validate"))
            }
        }
    }
    fmt.Println()
}
```

✅ **Tip:** 
- `reflect.ValueOf()`는 값을 감싼 `reflect.Value`를 반환한다.
- `reflect.TypeOf()`는 값의 동적 타입을 `reflect.Type`으로 반환한다.
- `Kind()`는 기본 타입 종류(int, string, struct 등)를 반환한다.
- 리플렉션은 강력하지만 성능 오버헤드가 있으므로 필요한 경우에만 사용해야 한다.

---

## **2️⃣ 리플렉션을 통한 값 수정**  
리플렉션을 사용하여 변수의 값을 동적으로 수정하는 방법을 알아보자.

```go
import (
    "fmt"
    "reflect"
)

func main() {
    // 기본 타입 수정
    var x int = 10
    fmt.Println("원래 값:", x)
    
    // 포인터를 통해 값 수정
    modifyValue(&x, 20)
    fmt.Println("수정된 값:", x)
    
    // 구조체 수정
    p := &Person{Name: "홍길동", Age: 30}
    fmt.Println("원래 구조체:", p)
    
    // 구조체 필드 수정
    modifyStruct(p, "Name", "김철수")
    modifyStruct(p, "Age", 25)
    fmt.Println("수정된 구조체:", p)
    
    // 맵 수정
    m := map[string]int{"a": 1, "b": 2}
    fmt.Println("원래 맵:", m)
    
    // 맵 값 수정
    modifyMap(m, "a", 10)
    modifyMap(m, "c", 3)  // 새 키 추가
    fmt.Println("수정된 맵:", m)
    
    // 슬라이스 수정
    s := []int{1, 2, 3}
    fmt.Println("원래 슬라이스:", s)
    
    // 슬라이스 값 수정
    modifySlice(s, 0, 10)
    fmt.Println("수정된 슬라이스:", s)
}

// 값 수정 함수
func modifyValue(v interface{}, newVal interface{}) {
    // 포인터 값 가져오기
    rv := reflect.ValueOf(v)
    
    // 포인터가 아니면 오류
    if rv.Kind() != reflect.Ptr {
        fmt.Println("오류: 포인터가 필요합니다")
        return
    }
    
    // 포인터가 가리키는 값 가져오기
    elem := rv.Elem()
    
    // 값이 설정 가능한지 확인
    if !elem.CanSet() {
        fmt.Println("오류: 값을 설정할 수 없습니다")
        return
    }
    
    // 새 값의 리플렉션 객체
    newValValue := reflect.ValueOf(newVal)
    
    // 타입 호환성 확인
    if elem.Type() != newValValue.Type() {
        fmt.Printf("오류: 타입 불일치 - 대상: %s, 새 값: %s\n", 
                  elem.Type(), newValValue.Type())
        return
    }
    
    // 값 설정
    elem.Set(newValValue)
}

// 구조체 필드 수정 함수
func modifyStruct(s interface{}, fieldName string, newVal interface{}) {
    // 포인터 값 가져오기
    rv := reflect.ValueOf(s)
    
    // 포인터가 아니면 오류
    if rv.Kind() != reflect.Ptr {
        fmt.Println("오류: 구조체 포인터가 필요합니다")
        return
    }
    
    // 포인터가 가리키는 값 가져오기
    elem := rv.Elem()
    
    // 구조체가 아니면 오류
    if elem.Kind() != reflect.Struct {
        fmt.Println("오류: 구조체가 아닙니다")
        return
    }
    
    // 필드 가져오기
    field := elem.FieldByName(fieldName)
    
    // 필드가 존재하지 않으면 오류
    if !field.IsValid() {
        fmt.Printf("오류: '%s' 필드가 존재하지 않습니다\n", fieldName)
        return
    }
    
    // 필드가 설정 가능한지 확인
    if !field.CanSet() {
        fmt.Printf("오류: '%s' 필드를 설정할 수 없습니다\n", fieldName)
        return
    }
    
    // 새 값의 리플렉션 객체
    newValValue := reflect.ValueOf(newVal)
    
    // 타입 호환성 확인
    if field.Type() != newValValue.Type() {
        fmt.Printf("오류: 타입 불일치 - 필드: %s, 새 값: %s\n", 
                  field.Type(), newValValue.Type())
        return
    }
    
    // 필드 값 설정
    field.Set(newValValue)
}

// 맵 수정 함수
func modifyMap(m interface{}, key interface{}, newVal interface{}) {
    // 맵 값 가져오기
    rv := reflect.ValueOf(m)
    
    // 맵이 아니면 오류
    if rv.Kind() != reflect.Map {
        fmt.Println("오류: 맵이 아닙니다")
        return
    }
    
    // 키와 값의 리플렉션 객체
    keyValue := reflect.ValueOf(key)
    newValValue := reflect.ValueOf(newVal)
    
    // 타입 호환성 확인
    if rv.Type().Key() != keyValue.Type() {
        fmt.Printf("오류: 키 타입 불일치 - 맵: %s, 키: %s\n", 
                  rv.Type().Key(), keyValue.Type())
        return
    }
    
    if rv.Type().Elem() != newValValue.Type() {
        fmt.Printf("오류: 값 타입 불일치 - 맵: %s, 값: %s\n", 
                  rv.Type().Elem(), newValValue.Type())
        return
    }
    
    // 맵 값 설정
    rv.SetMapIndex(keyValue, newValValue)
}

// 슬라이스 수정 함수
func modifySlice(s interface{}, index int, newVal interface{}) {
    // 슬라이스 값 가져오기
    rv := reflect.ValueOf(s)
    
    // 슬라이스가 아니면 오류
    if rv.Kind() != reflect.Slice {
        fmt.Println("오류: 슬라이스가 아닙니다")
        return
    }
    
    // 인덱스 범위 확인
    if index < 0 || index >= rv.Len() {
        fmt.Printf("오류: 인덱스 범위 초과 - 길이: %d, 인덱스: %d\n", 
                  rv.Len(), index)
        return
    }
    
    // 요소 가져오기
    elem := rv.Index(index)
    
    // 새 값의 리플렉션 객체
    newValValue := reflect.ValueOf(newVal)
    
    // 타입 호환성 확인
    if elem.Type() != newValValue.Type() {
        fmt.Printf("오류: 타입 불일치 - 요소: %s, 새 값: %s\n", 
                  elem.Type(), newValValue.Type())
        return
    }
    
    // 요소 값 설정
    elem.Set(newValValue)
}

type Person struct {
    Name string
    Age  int
}
```

✅ **Tip:** 
- 리플렉션으로 값을 수정하려면 원본 값의 포인터가 필요하다.
- `CanSet()`으로 값이 수정 가능한지 확인해야 한다.
- `Set()` 메서드로 값을 수정할 수 있다.
- 타입 호환성을 항상 확인해야 한다.
- 리플렉션으로 값을 바꾸면 직접 대입보다 느리므로 성능이 중요한 코드에서는 피해야 한다.

---

## **3️⃣ 리플렉션을 활용한 직렬화/역직렬화**  
리플렉션을 사용하여 구조체를 맵으로 변환하거나 맵을 구조체로 변환하는 방법을 알아보자.

```go
import (
    "fmt"
    "reflect"
    "strings"
)

// 구조체를 맵으로 변환
func structToMap(s interface{}) (map[string]interface{}, error) {
    result := make(map[string]interface{})
    
    // 값 가져오기
    v := reflect.ValueOf(s)
    
    // 포인터면 역참조
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
    }
    
    // 구조체가 아니면 오류
    if v.Kind() != reflect.Struct {
        return nil, fmt.Errorf("구조체 또는 구조체 포인터가 필요합니다")
    }
    
    // 타입 정보 가져오기
    t := v.Type()
    
    // 필드 순회
    for i := 0; i < v.NumField(); i++ {
        field := t.Field(i)
        value := v.Field(i)
        
        // 비공개 필드 건너뛰기
        if !field.IsExported() {
            continue
        }
        
        // 태그에서 키 이름 가져오기
        key := field.Name
        if jsonTag := field.Tag.Get("json"); jsonTag != "" {
            parts := strings.Split(jsonTag, ",")
            if parts[0] != "-" {
                key = parts[0]
            } else {
                // json:"-" 태그가 있으면 건너뛰기
                continue
            }
        }
        
        // 중첩 구조체 처리
        if value.Kind() == reflect.Struct {
            nestedMap, err := structToMap(value.Interface())
            if err != nil {
                return nil, err
            }
            result[key] = nestedMap
        } else {
            // 기본 값 저장
            result[key] = value.Interface()
        }
    }
    
    return result, nil
}

// 맵을 구조체로 변환
func mapToStruct(m map[string]interface{}, s interface{}) error {
    // 값 가져오기
    v := reflect.ValueOf(s)
    
    // 포인터가 아니면 오류
    if v.Kind() != reflect.Ptr {
        return fmt.Errorf("구조체 포인터가 필요합니다")
    }
    
    // 포인터가 가리키는 값 가져오기
    v = v.Elem()
    
    // 구조체가 아니면 오류
    if v.Kind() != reflect.Struct {
        return fmt.Errorf("구조체 포인터가 필요합니다")
    }
    
    // 타입 정보 가져오기
    t := v.Type()
    
    // 필드 순회
    for i := 0; i < v.NumField(); i++ {
        field := t.Field(i)
        fieldValue := v.Field(i)
        
        // 비공개 필드 건너뛰기
        if !field.IsExported() {
            continue
        }
        
        // 필드가 설정 가능한지 확인
        if !fieldValue.CanSet() {
            continue
        }
        
        // 태그에서 키 이름 가져오기
        key := field.Name
        if jsonTag := field.Tag.Get("json"); jsonTag != "" {
            parts := strings.Split(jsonTag, ",")
            if parts[0] != "-" {
                key = parts[0]
            } else {
                // json:"-" 태그가 있으면 건너뛰기
                continue
            }
        }
        
        // 맵에서 값 가져오기
        mapValue, ok := m[key]
        if !ok {
            // 키가 없으면 건너뛰기
            continue
        }
        
        // 맵 값의 리플렉션 객체
        mapValueValue := reflect.ValueOf(mapValue)
        
        // 중첩 구조체 처리
        if fieldValue.Kind() == reflect.Struct && mapValueValue.Kind() == reflect.Map {
            // 맵을 중첩 구조체로 변환
            nestedMap, ok := mapValue.(map[string]interface{})
            if !ok {
                return fmt.Errorf("중첩 맵이 map[string]interface{} 타입이 아닙니다")
            }
            
            if err := mapToStruct(nestedMap, fieldValue.Addr().Interface()); err != nil {
                return err
            }
        } else if fieldValue.Type().AssignableTo(mapValueValue.Type()) {
            // 타입이 할당 가능하면 직접 설정
            fieldValue.Set(mapValueValue)
        } else if fieldValue.Kind() == reflect.Int && mapValueValue.Kind() == reflect.Float64 {
            // JSON에서 숫자는 float64로 파싱되므로 특별 처리
            fieldValue.SetInt(int64(mapValueValue.Float()))
        }
    }
    
    return nil
}

func main() {
    // 구조체 정의
    type Address struct {
        Street string `json:"street"`
        City   string `json:"city"`
        ZIP    string `json:"zip"`
    }
    
    type Person struct {
        Name    string  `json:"name"`
        Age     int     `json:"age"`
        Email   string  `json:"email,omitempty"`
        Address Address `json:"address"`
        private string  // 비공개 필드
    }
    
    // 구조체 생성
    p := Person{
        Name:    "홍길동",
        Age:     30,
        Email:   "hong@example.com",
        Address: Address{Street: "강남대로", City: "서울", ZIP: "12345"},
        private: "비공개 데이터",
    }
    
    // 구조체를 맵으로 변환
    m, err := structToMap(p)
    if err != nil {
        fmt.Println("오류:", err)
        return
    }
    
    fmt.Println("구조체를 맵으로 변환:")
    for k, v := range m {
        fmt.Printf("  %s: %v\n", k, v)
    }
    
    // 맵 수정
    m["name"] = "김철수"
    m["age"] = 25
    addrMap := m["address"].(map[string]interface{})
    addrMap["city"] = "부산"
    
    // 새 구조체 생성
    var p2 Person
    
    // 맵을 구조체로 변환
    if err := mapToStruct(m, &p2); err != nil {
        fmt.Println("오류:", err)
        return
    }
    
    fmt.Println("\n맵을 구조체로 변환:")
    fmt.Printf("  이름: %s\n", p2.Name)
    fmt.Printf("  나이: %d\n", p2.Age)
    fmt.Printf("  이메일: %s\n", p2.Email)
    fmt.Printf("  주소: %s, %s %s\n", p2.Address.Street, p2.Address.City, p2.Address.ZIP)
}
```

✅ **Tip:** 
- 리플렉션을 사용하여 구조체와 맵 간의 변환을 구현할 수 있다.
- JSON 태그를 활용하여 필드 이름을 매핑할 수 있다.
- 비공개 필드는 접근할 수 없으므로 건너뛰어야 한다.
- 중첩 구조체는 재귀적으로 처리해야 한다.
- 타입 변환 시 호환성을 확인해야 한다.

---

## **4️⃣ 리플렉션을 활용한 함수 호출**  
리플렉션을 사용하여 함수를 동적으로 호출하는 방법을 알아보자.

```go
import (
    "fmt"
    "reflect"
)

// 다양한 함수 정의
func add(a, b int) int {
    return a + b
}

func concat(a, b string) string {
    return a + b
}

func greet(name string) {
    fmt.Printf("안녕하세요, %s님!\n", name)
}

func multiReturn(name string, age int) (string, int) {
    return fmt.Sprintf("%s님", name), age + 1
}

// 리플렉션을 사용한 함수 호출
func callFunc(fn interface{}, args ...interface{}) ([]reflect.Value, error) {
    // 함수 값 가져오기
    fnValue := reflect.ValueOf(fn)
    
    // 함수가 아니면 오류
    if fnValue.Kind() != reflect.Func {
        return nil, fmt.Errorf("함수가 아닙니다")
    }
    
    // 함수 타입 가져오기
    fnType := fnValue.Type()
    
    // 인수 개수 확인
    if fnType.NumIn() != len(args) {
        return nil, fmt.Errorf("인수 개수 불일치: 필요 %d개, 제공 %d개", 
                              fnType.NumIn(), len(args))
    }
    
    // 인수 값 준비
    in := make([]reflect.Value, len(args))
    for i, arg := range args {
        argValue := reflect.ValueOf(arg)
        
        // 인수 타입 확인
        if !argValue.Type().AssignableTo(fnType.In(i)) {
            return nil, fmt.Errorf("인수 #%d 타입 불일치: 필요 %s, 제공 %s", 
                                  i, fnType.In(i), argValue.Type())
        }
        
        in[i] = argValue
    }
    
    // 함수 호출
    return fnValue.Call(in), nil
}

func main() {
    // 함수 호출 예제
    fmt.Println("=== 리플렉션을 사용한 함수 호출 ===")
    
    // add 함수 호출
    result, err := callFunc(add, 10, 20)
    if err != nil {
        fmt.Println("오류:", err)
    } else {
        fmt.Printf("add(10, 20) = %v\n", result[0].Interface())
    }
    
    // concat 함수 호출
    result, err = callFunc(concat, "Hello, ", "World")
    if err != nil {
        fmt.Println("오류:", err)
    } else {
        fmt.Printf("concat(\"Hello, \", \"World\") = %v\n", result[0].Interface())
    }
    
    // greet 함수 호출 (반환 값 없음)
    result, err = callFunc(greet, "홍길동")
    if err != nil {
        fmt.Println("오류:", err)
    } else {
        fmt.Printf("greet() 반환 값 개수: %d\n", len(result))
    }
    
    // multiReturn 함수 호출 (여러 반환 값)
    result, err = callFunc(multiReturn, "홍길동", 30)
    if err != nil {
        fmt.Println("오류:", err)
    } else {
        fmt.Printf("multiReturn() 반환 값: %v, %v\n", 
                  result[0].Interface(), result[1].Interface())
    }
    
    // 오류 케이스: 잘못된 인수 타입
    _, err = callFunc(add, "10", 20)
    if err != nil {
        fmt.Println("예상된 오류:", err)
    }
    
    // 오류 케이스: 잘못된 인수 개수
    _, err = callFunc(add, 10)
    if err != nil {
        fmt.Println("예상된 오류:", err)
    }
}
```

✅ **Tip:** 
- `reflect.Value.Call()`을 사용하여 함수를 동적으로 호출할 수 있다.
- 함수 호출 전에 인수의 개수와 타입을 검증해야 한다.
- 함수 호출 결과는 `reflect.Value` 슬라이스로 반환된다.
- `Interface()` 메서드를 사용하여 리플렉션 값을 일반 인터페이스로 변환할 수 있다.
- 리플렉션으로 함수를 호출하면 직접 호출보다 느리므로 성능이 중요한 코드에서는 피해야 한다.

---

## **5️⃣ 리플렉션 활용 사례**  
리플렉션의 실제 활용 사례를 알아보자.

```go
import (
    "encoding/json"
    "fmt"
    "reflect"
    "strings"
)

// 1. 유효성 검사 구현
type Validator interface {
    Validate() error
}

// 태그 기반 유효성 검사 함수
func ValidateStruct(s interface{}) []string {
    var errors []string
    
    // 값 가져오기
    v := reflect.ValueOf(s)
    
    // 포인터면 역참조
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
    }
    
    // 구조체가 아니면 오류
    if v.Kind() != reflect.Struct {
        return []string{"구조체 또는 구조체 포인터가 필요합니다"}
    }
    
    // Validator 인터페이스 구현 확인
    if validator, ok := s.(Validator); ok {
        if err := validator.Validate(); err != nil {
            errors = append(errors, err.Error())
        }
    }
    
    // 타입 정보 가져오기
    t := v.Type()
    
    // 필드 순회
    for i := 0; i < v.NumField(); i++ {
        field := t.Field(i)
        value := v.Field(i)
        
        // 비공개 필드 건너뛰기
        if !field.IsExported() {
            continue
        }
        
        // 유효성 검사 태그 가져오기
        validateTag := field.Tag.Get("validate")
        if validateTag == "" {
            continue
        }
        
        // 태그 규칙 파싱
        rules := strings.Split(validateTag, ",")
        for _, rule := range rules {
            // 필수 필드 검사
            if rule == "required" && isEmptyValue(value) {
                errors = append(errors, fmt.Sprintf("%s 필드는 필수입니다", field.Name))
            }
            
            // 최소/최대 길이 검사
            if strings.HasPrefix(rule, "min=") || strings.HasPrefix(rule, "max=") {
                // 문자열 길이 검사
                if value.Kind() == reflect.String {
                    length := value.Len()
                    if strings.HasPrefix(rule, "min=") {
                        min := parseIntRule(rule, "min=")
                        if length < min {
                            errors = append(errors, fmt.Sprintf("%s 필드는 최소 %d자 이상이어야 합니다", field.Name, min))
                        }
                    } else {
                        max := parseIntRule(rule, "max=")
                        if length > max {
                            errors = append(errors, fmt.Sprintf("%s 필드는 최대 %d자 이하여야 합니다", field.Name, max))
                        }
                    }
                }
                
                // 숫자 범위 검사
                if value.Kind() == reflect.Int || value.Kind() == reflect.Int64 {
                    num := value.Int()
                    if strings.HasPrefix(rule, "min=") {
                        min := parseIntRule(rule, "min=")
                        if num < int64(min) {
                            errors = append(errors, fmt.Sprintf("%s 필드는 %d 이상이어야 합니다", field.Name, min))
                        }
                    } else {
                        max := parseIntRule(rule, "max=")
                        if num > int64(max) {
                            errors = append(errors, fmt.Sprintf("%s 필드는 %d 이하여야 합니다", field.Name, max))
                        }
                    }
                }
            }
        }
        
        // 중첩 구조체 검사
        if value.Kind() == reflect.Struct {
            nestedErrors := ValidateStruct(value.Interface())
            for _, err := range nestedErrors {
                errors = append(errors, fmt.Sprintf("%s.%s", field.Name, err))
            }
        }
    }
    
    return errors
}

// 값이 비어있는지 확인
func isEmptyValue(v reflect.Value) bool {
    switch v.Kind() {
    case reflect.String:
        return v.Len() == 0
    case reflect.Bool:
        return !v.Bool()
    case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
        return v.Int() == 0
    case reflect.Uint, reflect.Uint8, reflect.Uint16, reflect.Uint32, reflect.Uint64:
        return v.Uint() == 0
    case reflect.Float32, reflect.Float64:
        return v.Float() == 0
    case reflect.Interface, reflect.Ptr:
        return v.IsNil()
    case reflect.Slice, reflect.Map:
        return v.IsNil() || v.Len() == 0
    }
    return false
}

// 정수 규칙 파싱
func parseIntRule(rule, prefix string) int {
    var value int
    fmt.Sscanf(strings.TrimPrefix(rule, prefix), "%d", &value)
    return value
}

// 2. JSON 마샬링/언마샬링 구현
func customMarshal(v interface{}) ([]byte, error) {
    // 값 가져오기
    val := reflect.ValueOf(v)
    
    // 포인터면 역참조
    if val.Kind() == reflect.Ptr {
        val = val.Elem()
    }
    
    // 구조체가 아니면 기본 마샬링 사용
    if val.Kind() != reflect.Struct {
        return json.Marshal(v)
    }
    
    // 결과 맵 생성
    result := make(map[string]interface{})
    
    // 타입 정보 가져오기
    typ := val.Type()
    
    // 필드 순회
    for i := 0; i < val.NumField(); i++ {
        field := typ.Field(i)
        
        // 비공개 필드 건너뛰기
        if !field.IsExported() {
            continue
        }
        
        // JSON 태그 가져오기
        jsonTag := field.Tag.Get("json")
        if jsonTag == "-" {
            continue  // 이 필드 무시
        }
        
        // 태그 파싱
        parts := strings.Split(jsonTag, ",")
        name := field.Name
        if parts[0] != "" {
            name = parts[0]
        }
        
        // omitempty 옵션 확인
        omitEmpty := false
        for _, opt := range parts[1:] {
            if opt == "omitempty" {
                omitEmpty = true
                break
            }
        }
        
        // 필드 값 가져오기
        fieldValue := val.Field(i).Interface()
        
        // omitempty 처리
        if omitEmpty && isEmptyValue(val.Field(i)) {
            continue
        }
        
        // 결과에 추가
        result[name] = fieldValue
    }
    
    // 맵을 JSON으로 마샬링
    return json.Marshal(result)
}

// 3. 의존성 주입 구현
type Container struct {
    services map[reflect.Type]interface{}
}

func NewContainer() *Container {
    return &Container{
        services: make(map[reflect.Type]interface{}),
    }
}

// 서비스 등록
func (c *Container) Register(service interface{}) {
    t := reflect.TypeOf(service)
    c.services[t] = service
}

// 서비스 해결
func (c *Container) Resolve(target interface{}) error {
    targetValue := reflect.ValueOf(target)
    
    // 포인터 확인
    if targetValue.Kind() != reflect.Ptr {
        return fmt.Errorf("포인터가 필요합니다")
    }
    
    // 포인터가 가리키는 값
    targetElem := targetValue.Elem()
    
    // 구조체 확인
    if targetElem.Kind() != reflect.Struct {
        return fmt.Errorf("구조체 포인터가 필요합니다")
    }
    
    // 타입 정보
    targetType := targetElem.Type()
    
    // 필드 순회
    for i := 0; i < targetElem.NumField(); i++ {
        field := targetElem.Field(i)
        fieldType := targetType.Field(i)
        
        // 비공개 필드 건너뛰기
        if !field.CanSet() {
            continue
        }
        
        // 주입 태그 확인
        if _, ok := fieldType.Tag.Lookup("inject"); !ok {
            continue
        }
        
        // 필드 타입
        fieldTypeValue := field.Type()
        
        // 서비스 찾기
        service, ok := c.services[fieldTypeValue]
        if !ok {
            return fmt.Errorf("서비스를 찾을 수 없음: %s", fieldTypeValue)
        }
        
        // 서비스 주입
        serviceValue := reflect.ValueOf(service)
        if !serviceValue.Type().AssignableTo(fieldTypeValue) {
            return fmt.Errorf("타입 불일치: %s에 %s를 할당할 수 없음", 
                             fieldTypeValue, serviceValue.Type())
        }
        
        field.Set(serviceValue)
    }
    
    return nil
}

// 의존성 주입 예제용 타입 (메서드는 함수 내부에 선언할 수 없으므로 패키지 수준에 정의)
type Logger interface {
    Log(message string)
}

type ConsoleLogger struct{}

func (l *ConsoleLogger) Log(message string) {
    fmt.Println("로그:", message)
}

type UserService struct {
    Logger Logger `inject:""`
}

func (s *UserService) CreateUser(username string) {
    s.Logger.Log(fmt.Sprintf("사용자 생성: %s", username))
}

// 예제 코드
func main() {
    // 1. 유효성 검사 예제
    type User struct {
        Username string `validate:"required,min=3,max=20"`
        Email    string `validate:"required"`
        Age      int    `validate:"min=0,max=120"`
        Address  struct {
            City    string `validate:"required"`
            ZipCode string `validate:"required"`
        }
    }
    
    user := User{
        Username: "홍",
        Email:    "",
        Age:      150,
        Address: struct {
            City    string `validate:"required"`
            ZipCode string `validate:"required"`
        }{
            City:    "",
            ZipCode: "12345",
        },
    }
    
    errors := ValidateStruct(user)
    fmt.Println("=== 유효성 검사 결과 ===")
    for _, err := range errors {
        fmt.Println("-", err)
    }
    
    // 2. 의존성 주입 예제 (Logger, ConsoleLogger, UserService는 위에 정의)
    // 컨테이너 생성
    container := NewContainer()
    
    // 서비스 등록
    logger := &ConsoleLogger{}
    container.Register(logger)
    
    // 서비스 해결
    userService := &UserService{}
    err := container.Resolve(userService)
    if err != nil {
        fmt.Println("오류:", err)
    } else {
        userService.CreateUser("홍길동")
    }
}
```

✅ **Tip:** 
- 리플렉션은 유효성 검사, 직렬화, 의존성 주입 등 다양한 프레임워크에서 활용된다.
- 태그를 사용하여 메타데이터를 필드에 추가할 수 있다.
- 리플렉션은 강력하지만 복잡하고 성능 오버헤드가 있으므로 신중하게 사용해야 한다.
- 가능하면 인터페이스와 타입 단언을 사용하는 것이 리플렉션보다 효율적이다.
- 리플렉션 코드는 철저한 테스트가 필요하다.
