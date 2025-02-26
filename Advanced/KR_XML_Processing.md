### 📌 Go XML 처리 가이드

---

## **1️⃣ XML 처리**
Go에서 **XML(eXtensible Markup Language)** 데이터를 다루는 방법을 알아보자.  
✅ **`encoding/xml` 패키지를 사용하여 XML 인코딩 및 디코딩을 효과적으로 처리할 수 있다.**  

```go
package main

import (
    "encoding/xml"
    "fmt"
    "io/ioutil"
    "os"
    "strings"
)

// 도서 정보 구조체
type Book struct {
    XMLName     xml.Name `xml:"book"`
    ID          int      `xml:"id,attr"`
    Title       string   `xml:"title"`
    Author      string   `xml:"author"`
    Published   string   `xml:"published"`
    Pages       int      `xml:"pages"`
    Price       float64  `xml:"price"`
    Description string   `xml:"description,omitempty"`
    Categories  []string `xml:"categories>category"`
}

// 도서 목록 구조체
type Library struct {
    XMLName xml.Name `xml:"library"`
    Name    string   `xml:"name,attr"`
    Books   []Book   `xml:"book"`
}

func main() {
    // 1. 구조체를 XML로 인코딩 (Marshal)
    book := Book{
        ID:        1001,
        Title:     "Go 프로그래밍 마스터하기",
        Author:    "김고랭",
        Published: "2023-01-15",
        Pages:     450,
        Price:     35000.0,
        Categories: []string{
            "프로그래밍",
            "컴퓨터 과학",
            "소프트웨어 개발",
        },
    }
    
    // 기본 XML 인코딩
    xmlData, err := xml.Marshal(book)
    if err != nil {
        fmt.Println("XML 인코딩 오류:", err)
        return
    }
    fmt.Println("기본 XML:")
    fmt.Println(string(xmlData))
    
    // 들여쓰기된 XML 출력 (MarshalIndent)
    prettyXML, _ := xml.MarshalIndent(book, "", "  ")
    fmt.Println("\n들여쓰기된 XML:")
    // XML 헤더 추가
    prettyXML = append([]byte(xml.Header), prettyXML...)
    fmt.Println(string(prettyXML))
    
    // 2. XML을 구조체로 디코딩 (Unmarshal)
    xmlStr := `
    <book id="2002">
        <title>데이터 과학 입문</title>
        <author>이데이터</author>
        <published>2022-08-20</published>
        <pages>380</pages>
        <price>28000</price>
        <description>데이터 과학의 기초부터 고급 기법까지</description>
        <categories>
            <category>데이터 과학</category>
            <category>통계학</category>
            <category>머신러닝</category>
        </categories>
    </book>`
    
    var newBook Book
    err = xml.Unmarshal([]byte(xmlStr), &newBook)
    if err != nil {
        fmt.Println("XML 디코딩 오류:", err)
        return
    }
    
    fmt.Println("\n디코딩된 도서 정보:")
    fmt.Printf("ID: %d\n", newBook.ID)
    fmt.Printf("제목: %s\n", newBook.Title)
    fmt.Printf("저자: %s\n", newBook.Author)
    fmt.Printf("출판일: %s\n", newBook.Published)
    fmt.Printf("페이지 수: %d\n", newBook.Pages)
    fmt.Printf("가격: %.0f원\n", newBook.Price)
    fmt.Printf("설명: %s\n", newBook.Description)
    fmt.Printf("카테고리: %v\n", newBook.Categories)
    
    // 3. XML 파일 처리
    // 도서관 데이터 생성
    library := Library{
        Name: "디지털 도서관",
        Books: []Book{
            book,
            newBook,
            {
                ID:        3003,
                Title:     "클라우드 컴퓨팅 기초",
                Author:    "박클라우드",
                Published: "2023-03-10",
                Pages:     320,
                Price:     32000.0,
                Categories: []string{
                    "클라우드",
                    "인프라",
                    "DevOps",
                },
            },
        },
    }
    
    // XML 파일로 저장
    libraryXML, _ := xml.MarshalIndent(library, "", "  ")
    libraryXML = append([]byte(xml.Header), libraryXML...)
    
    tempFile := "library.xml"
    err = ioutil.WriteFile(tempFile, libraryXML, 0644)
    if err != nil {
        fmt.Println("파일 저장 오류:", err)
    } else {
        fmt.Printf("\n도서관 데이터가 %s 파일에 저장되었습니다.\n", tempFile)
    }
    
    // XML 파일 읽기
    fileData, err := ioutil.ReadFile(tempFile)
    if err != nil {
        fmt.Println("파일 읽기 오류:", err)
        return
    }
    
    var loadedLibrary Library
    err = xml.Unmarshal(fileData, &loadedLibrary)
    if err != nil {
        fmt.Println("XML 파일 디코딩 오류:", err)
        return
    }
    
    fmt.Printf("\n파일에서 로드된 도서관: %s\n", loadedLibrary.Name)
    fmt.Printf("도서 수: %d\n", len(loadedLibrary.Books))
    
    // 4. XML 스트림 처리
    fmt.Println("\nXML 스트림 처리:")
    
    // XML 인코더 사용
    book.Title = "스트림 테스트용 도서"
    encoder := xml.NewEncoder(os.Stdout)
    encoder.Indent("", "  ")
    fmt.Println()
    encoder.Encode(book)
    fmt.Println()
    
    // XML 디코더 사용
    xmlReader := strings.NewReader(`
    <book id="4004">
        <title>스트림 디코딩 테스트</title>
        <author>스트림 작가</author>
        <published>2023-12-01</published>
        <pages>100</pages>
        <price>15000</price>
    </book>`)
    
    var streamBook Book
    decoder := xml.NewDecoder(xmlReader)
    decoder.Decode(&streamBook)
    
    fmt.Println("\n스트림에서 디코딩된 도서:")
    fmt.Printf("ID: %d, 제목: %s, 저자: %s\n", 
        streamBook.ID, streamBook.Title, streamBook.Author)
}
```

✅ **Tip:**
- `xml:"필드명"` 태그를 사용하여 XML 요소 이름을 지정할 수 있습니다.
- `xml:"name,attr"` 형식으로 XML 속성을 정의할 수 있습니다.
- `xml.Name` 타입은 XML 요소의 이름을 저장하는 특별한 타입입니다.
- `xml.Header`를 사용하여 표준 XML 선언을 추가할 수 있습니다.
- `xml.Marshal()`은 Go 데이터를 XML 바이트로 변환합니다.
- `xml.MarshalIndent()`는 들여쓰기가 적용된 가독성 좋은 XML을 생성합니다.
- `xml.Unmarshal()`은 XML 데이터를 Go 구조체로 변환합니다.
- 중첩된 XML 요소는 `categories>category` 형식의 태그로 처리할 수 있습니다.
- `omitempty` 옵션을 사용하면 해당 필드가 비어있을 때 XML에서 생략됩니다.
- `xml.NewEncoder()`와 `xml.NewDecoder()`는 스트림 기반 XML 처리에 유용합니다.
- 대용량 XML 처리 시 스트림 기반 API를 사용하면 메모리 효율성이 높아집니다.
- XML 네임스페이스도 지원하며, `xml:"ns:name"` 형식으로 지정할 수 있습니다.
