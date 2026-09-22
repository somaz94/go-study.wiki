### 📌 Go 파일 입출력 프로그래밍 가이드

---

## **1️⃣ 파일 입출력 프로그래밍**
Go에서 **파일 입출력**을 처리하는 방법을 알아봅시다.  
✅ **다양한 파일 형식(CSV, JSON, XML 등)을 읽고 쓰는 기능을 구현할 수 있습니다.**  

```go
package main

import (
    "bufio"
    "encoding/csv"
    "encoding/json"
    "encoding/xml"
    "fmt"
    "io"
    "os"
    "path/filepath"
    "strings"
)

// 데이터 구조체 정의
type Product struct {
    ID       string  `json:"id" xml:"id,attr"`
    Name     string  `json:"name" xml:"name"`
    Price    float64 `json:"price" xml:"price"`
    Quantity int     `json:"quantity" xml:"quantity"`
}

func main() {
    // 1. CSV 파일 읽기
    readCSVFile("products.csv")
    
    // 2. CSV 파일 쓰기
    writeCSVFile("new_products.csv")
    
    // 3. 텍스트 파일 읽기
    readTextFile("readme.txt")
    
    // 4. 텍스트 파일 쓰기
    writeTextFile("output.txt")
    
    // 5. JSON 파일 읽기
    readJSONFile("data.json")
    
    // 6. JSON 파일 쓰기
    writeJSONFile("new_data.json")
    
    // 7. XML 파일 읽기
    readXMLFile("data.xml")
    
    // 8. XML 파일 쓰기
    writeXMLFile("new_data.xml")
    
    // 9. 디렉토리 탐색
    walkDirectory(".")
    
    // 10. 파일 복사
    copyFile("source.txt", "destination.txt")
}

// CSV 파일 읽기
func readCSVFile(filename string) {
    // 파일 열기
    file, err := os.Open(filename)
    if err != nil {
        fmt.Printf("CSV 파일 열기 실패: %v\n", err)
        return
    }
    defer file.Close()
    
    // CSV 리더 생성
    reader := csv.NewReader(file)
    
    // 헤더 읽기
    headers, err := reader.Read()
    if err != nil {
        fmt.Printf("CSV 헤더 읽기 실패: %v\n", err)
        return
    }
    
    fmt.Println("=== CSV 파일 읽기 ===")
    fmt.Printf("헤더: %v\n", headers)
    
    // 모든 레코드 읽기
    var products []Product
    for {
        record, err := reader.Read()
        if err == io.EOF {
            break
        }
        if err != nil {
            fmt.Printf("CSV 레코드 읽기 실패: %v\n", err)
            continue
        }
        
        // 데이터 처리 (예시)
        if len(record) >= 4 {
            var product Product
            product.ID = record[0]
            product.Name = record[1]
            fmt.Sscanf(record[2], "%f", &product.Price)
            fmt.Sscanf(record[3], "%d", &product.Quantity)
            products = append(products, product)
        }
    }
    
    // 결과 출력
    fmt.Printf("읽은 제품 수: %d\n", len(products))
    for i, product := range products {
        if i < 3 { // 처음 3개만 출력
            fmt.Printf("  제품 %d: %s, %s, %.2f, %d\n", 
                i+1, product.ID, product.Name, product.Price, product.Quantity)
        }
    }
    fmt.Println()
}

// CSV 파일 쓰기
func writeCSVFile(filename string) {
    // 샘플 데이터 생성
    products := []Product{
        {ID: "P001", Name: "노트북", Price: 1200000, Quantity: 5},
        {ID: "P002", Name: "스마트폰", Price: 800000, Quantity: 10},
        {ID: "P003", Name: "태블릿", Price: 600000, Quantity: 8},
        {ID: "P004", Name: "이어폰", Price: 150000, Quantity: 20},
    }
    
    // 파일 생성
    file, err := os.Create(filename)
    if err != nil {
        fmt.Printf("CSV 파일 생성 실패: %v\n", err)
        return
    }
    defer file.Close()
    
    // CSV 라이터 생성
    writer := csv.NewWriter(file)
    defer writer.Flush()
    
    // 헤더 쓰기
    headers := []string{"ID", "Name", "Price", "Quantity"}
    if err := writer.Write(headers); err != nil {
        fmt.Printf("CSV 헤더 쓰기 실패: %v\n", err)
        return
    }
    
    // 데이터 쓰기
    for _, product := range products {
        record := []string{
            product.ID,
            product.Name,
            fmt.Sprintf("%.2f", product.Price),
            fmt.Sprintf("%d", product.Quantity),
        }
        
        if err := writer.Write(record); err != nil {
            fmt.Printf("CSV 레코드 쓰기 실패: %v\n", err)
            continue
        }
    }
    
    fmt.Printf("CSV 파일 '%s'에 %d개의 제품 정보를 저장했습니다.\n\n", filename, len(products))
}

// 텍스트 파일 읽기
func readTextFile(filename string) {
    // 파일 열기
    file, err := os.Open(filename)
    if err != nil {
        fmt.Printf("텍스트 파일 열기 실패: %v\n", err)
        return
    }
    defer file.Close()
    
    fmt.Println("=== 텍스트 파일 읽기 ===")
    
    // 줄 단위로 읽기
    scanner := bufio.NewScanner(file)
    lineNum := 0
    for scanner.Scan() {
        lineNum++
        fmt.Printf("%d: %s\n", lineNum, scanner.Text())
    }
    if err := scanner.Err(); err != nil {
        fmt.Printf("텍스트 파일 읽기 실패: %v\n", err)
    }
    fmt.Println()
}

// 텍스트 파일 쓰기
func writeTextFile(filename string) {
    // 파일 생성
    file, err := os.Create(filename)
    if err != nil {
        fmt.Printf("텍스트 파일 생성 실패: %v\n", err)
        return
    }
    defer file.Close()
    
    // 버퍼링된 라이터 생성
    writer := bufio.NewWriter(file)
    defer writer.Flush()
    
    lines := []string{"첫 번째 줄", "두 번째 줄", "세 번째 줄"}
    for _, line := range lines {
        if _, err := writer.WriteString(line + "\n"); err != nil {
            fmt.Printf("텍스트 쓰기 실패: %v\n", err)
            return
        }
    }
    
    fmt.Printf("텍스트 파일 '%s'에 %d줄을 저장했습니다.\n\n", filename, len(lines))
}

// JSON 파일 읽기
func readJSONFile(filename string) {
    // 파일 전체 읽기
    data, err := os.ReadFile(filename)
    if err != nil {
        fmt.Printf("JSON 파일 읽기 실패: %v\n", err)
        return
    }
    
    // JSON 디코딩
    var products []Product
    if err := json.Unmarshal(data, &products); err != nil {
        fmt.Printf("JSON 디코딩 실패: %v\n", err)
        return
    }
    
    fmt.Println("=== JSON 파일 읽기 ===")
    for _, product := range products {
        fmt.Printf("  %s: %s (%.2f원, %d개)\n", product.ID, product.Name, product.Price, product.Quantity)
    }
    fmt.Println()
}

// JSON 파일 쓰기
func writeJSONFile(filename string) {
    products := []Product{
        {ID: "P001", Name: "노트북", Price: 1200000, Quantity: 5},
        {ID: "P002", Name: "스마트폰", Price: 800000, Quantity: 10},
    }
    
    // 들여쓰기가 적용된 JSON 인코딩
    data, err := json.MarshalIndent(products, "", "  ")
    if err != nil {
        fmt.Printf("JSON 인코딩 실패: %v\n", err)
        return
    }
    
    if err := os.WriteFile(filename, data, 0644); err != nil {
        fmt.Printf("JSON 파일 쓰기 실패: %v\n", err)
        return
    }
    
    fmt.Printf("JSON 파일 '%s'에 %d개의 제품 정보를 저장했습니다.\n\n", filename, len(products))
}

// XML 루트 요소
type ProductList struct {
    XMLName  xml.Name  `xml:"products"`
    Products []Product `xml:"product"`
}

// XML 파일 읽기
func readXMLFile(filename string) {
    data, err := os.ReadFile(filename)
    if err != nil {
        fmt.Printf("XML 파일 읽기 실패: %v\n", err)
        return
    }
    
    // XML 디코딩
    var list ProductList
    if err := xml.Unmarshal(data, &list); err != nil {
        fmt.Printf("XML 디코딩 실패: %v\n", err)
        return
    }
    
    fmt.Println("=== XML 파일 읽기 ===")
    for _, product := range list.Products {
        fmt.Printf("  %s: %s (%.2f원, %d개)\n", product.ID, product.Name, product.Price, product.Quantity)
    }
    fmt.Println()
}

// XML 파일 쓰기
func writeXMLFile(filename string) {
    list := ProductList{
        Products: []Product{
            {ID: "P001", Name: "노트북", Price: 1200000, Quantity: 5},
            {ID: "P002", Name: "스마트폰", Price: 800000, Quantity: 10},
        },
    }
    
    // 들여쓰기가 적용된 XML 인코딩
    data, err := xml.MarshalIndent(list, "", "  ")
    if err != nil {
        fmt.Printf("XML 인코딩 실패: %v\n", err)
        return
    }
    
    // XML 헤더 추가
    data = append([]byte(xml.Header), data...)
    if err := os.WriteFile(filename, data, 0644); err != nil {
        fmt.Printf("XML 파일 쓰기 실패: %v\n", err)
        return
    }
    
    fmt.Printf("XML 파일 '%s'에 %d개의 제품 정보를 저장했습니다.\n\n", filename, len(list.Products))
}

// 디렉토리 탐색
func walkDirectory(root string) {
    fmt.Println("=== 디렉토리 탐색 ===")
    
    err := filepath.Walk(root, func(path string, info os.FileInfo, err error) error {
        if err != nil {
            return err
        }
        
        // 숨김 디렉토리는 건너뛰기
        if info.IsDir() && path != root && strings.HasPrefix(info.Name(), ".") {
            return filepath.SkipDir
        }
        
        if !info.IsDir() {
            fmt.Printf("  %s (%d 바이트)\n", path, info.Size())
        }
        return nil
    })
    if err != nil {
        fmt.Printf("디렉토리 탐색 실패: %v\n", err)
    }
    fmt.Println()
}

// 파일 복사
func copyFile(src, dst string) {
    // 원본 파일 열기
    source, err := os.Open(src)
    if err != nil {
        fmt.Printf("원본 파일 열기 실패: %v\n", err)
        return
    }
    defer source.Close()
    
    // 대상 파일 생성
    destination, err := os.Create(dst)
    if err != nil {
        fmt.Printf("대상 파일 생성 실패: %v\n", err)
        return
    }
    defer destination.Close()
    
    // 내용 복사
    written, err := io.Copy(destination, source)
    if err != nil {
        fmt.Printf("파일 복사 실패: %v\n", err)
        return
    }
    
    fmt.Printf("파일 '%s'에서 '%s'로 복사 완료 (%d 바이트)\n\n", src, dst, written)
}
```

✅ **Tip:**
- CSV 파일 처리에는 `encoding/csv` 패키지를 사용합니다.
- JSON 파일 처리에는 `encoding/json` 패키지를 사용합니다.
- XML 파일 처리에는 `encoding/xml` 패키지를 사용합니다.
- 대용량 파일을 처리할 때는 버퍼링된 I/O를 사용하는 것이 효율적입니다.
- 파일 열기/생성 후에는 `defer file.Close()`를 사용하여 자원을 해제하는 것이 좋습니다.
- 파일 경로 조작에는 `path/filepath` 패키지를 사용합니다.
- 디렉터리 탐색에는 `filepath.Walk()` 함수를 사용할 수 있습니다.
- 임시 파일 생성에는 `os.CreateTemp()` 함수를 사용할 수 있습니다.
- 파일 존재 여부 확인은 `os.Stat()`과 `os.IsNotExist()` 함수를 조합하여 사용합니다.
- 파일 권한 설정에는 `os.Chmod()` 함수를 사용합니다.
- 파일 이름 변경/이동에는 `os.Rename()` 함수를 사용합니다.
- 파일 삭제에는 `os.Remove()` 함수를 사용합니다.
- 디렉터리 생성에는 `os.Mkdir()` 또는 `os.MkdirAll()` 함수를 사용합니다.
- 파일 내용을 한 번에 읽으려면 `os.ReadFile()` 함수를 사용합니다.
- 파일 내용을 한 번에 쓰려면 `os.WriteFile()` 함수를 사용합니다.
