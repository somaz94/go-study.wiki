### 📌 Go HTTP 클라이언트 프로그래밍 가이드

---

## **1️⃣ 기본 HTTP GET 요청**
Go의 **`net/http` 패키지**는 HTTP 클라이언트 및 서버 기능을 제공한다.  
✅ **`http.Get()` 함수로 간단하게 웹 리소스를 가져올 수 있다.**  

```go
package main

import (
    "fmt"
    "io/ioutil"
    "net/http"
    "time"
)

func main() {
    // 간단한 GET 요청
    resp, err := http.Get("https://api.github.com/users/golang")
    if err != nil {
        fmt.Println("요청 오류:", err)
        return
    }
    defer resp.Body.Close() // 응답 본문을 닫는 것 잊지 말기
    
    // 상태 코드 확인
    fmt.Println("상태 코드:", resp.StatusCode)
    fmt.Println("상태:", resp.Status)
    
    // 응답 헤더 확인
    fmt.Println("Content-Type:", resp.Header.Get("Content-Type"))
    
    // 응답 본문 읽기
    body, err := ioutil.ReadAll(resp.Body)
    if err != nil {
        fmt.Println("응답 읽기 오류:", err)
        return
    }
    
    // 응답 출력 (일부만)
    if len(body) > 500 {
        fmt.Printf("응답 본문 (처음 500바이트): %s...\n", body[:500])
    } else {
        fmt.Printf("응답 본문: %s\n", body)
    }
}
```

✅ **Tip:**
- `http.Get()`은 가장 간단한 HTTP GET 요청 방법입니다.
- `defer resp.Body.Close()`로 리소스 누수를 방지합니다.
- `resp.StatusCode`로 HTTP 상태 코드를 확인할 수 있습니다.
- `resp.Header`로 응답 헤더에 접근할 수 있습니다.
- `ioutil.ReadAll()`로 응답 본문 전체를 읽을 수 있습니다.
- 대용량 응답은 스트리밍 방식으로 처리하는 것이 좋습니다.

---

## **2️⃣ 커스텀 HTTP 요청 생성**
**커스텀 HTTP 요청**을 생성하여 헤더 추가, 타임아웃 설정 등 세밀한 제어가 가능하다.  
✅ **`http.NewRequest()`와 `http.Client`를 사용하여 요청을 커스터마이징할 수 있다.**  

```go
package main

import (
    "fmt"
    "io/ioutil"
    "net/http"
    "time"
)

func main() {
    // 요청 객체 생성
    req, err := http.NewRequest("GET", "https://api.github.com/repos/golang/go", nil)
    if err != nil {
        fmt.Println("요청 생성 오류:", err)
        return
    }
    
    // 요청 헤더 설정
    req.Header.Add("User-Agent", "Go-HTTP-Client/1.1")
    req.Header.Add("Accept", "application/json")
    
    // 커스텀 클라이언트 생성 (타임아웃 설정)
    client := &http.Client{
        Timeout: 10 * time.Second,
    }
    
    // 요청 실행
    resp, err := client.Do(req)
    if err != nil {
        fmt.Println("요청 실행 오류:", err)
        return
    }
    defer resp.Body.Close()
    
    // 응답 상태 확인
    fmt.Println("상태:", resp.Status)
    
    // 응답 헤더 확인
    for k, v := range resp.Header {
        fmt.Printf("%s: %v\n", k, v)
    }
    
    // 응답 본문 읽기
    body, err := ioutil.ReadAll(resp.Body)
    if err != nil {
        fmt.Println("응답 읽기 오류:", err)
        return
    }
    
    // 응답 출력 (일부만)
    if len(body) > 300 {
        fmt.Printf("\n응답 본문 (처음 300바이트): %s...\n", body[:300])
    } else {
        fmt.Printf("\n응답 본문: %s\n", body)
    }
}
```

✅ **Tip:**
- `http.NewRequest()`로 HTTP 메서드, URL, 요청 본문을 지정할 수 있습니다.
- `req.Header.Add()`로 요청 헤더를 추가할 수 있습니다.
- `http.Client`에 타임아웃, 쿠키 정책 등을 설정할 수 있습니다.
- `client.Do(req)`로 요청을 실행합니다.
- 헤더는 대소문자를 구분하지 않지만, 관례적으로 "User-Agent"와 같이 표기합니다.
- API 호출 시 적절한 User-Agent 설정은 좋은 관행입니다.

---

## **3️⃣ HTTP POST 요청**
**HTTP POST 요청**을 통해 서버에 데이터를 전송할 수 있다.  
✅ **폼 데이터, JSON, 파일 등 다양한 형식의 데이터를 전송할 수 있다.**  

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "io/ioutil"
    "net/http"
    "net/url"
    "strings"
)

// JSON으로 전송할 구조체
type User struct {
    Name  string `json:"name"`
    Email string `json:"email"`
}

func main() {
    // 1. 폼 데이터 POST 요청
    formData := url.Values{}
    formData.Add("username", "gopher")
    formData.Add("password", "secret123")
    
    formResp, err := http.PostForm("https://httpbin.org/post", formData)
    if err != nil {
        fmt.Println("폼 POST 오류:", err)
        return
    }
    defer formResp.Body.Close()
    
    formBody, _ := ioutil.ReadAll(formResp.Body)
    fmt.Println("폼 POST 응답:", string(formBody[:300]), "...\n")
    
    // 2. JSON 데이터 POST 요청
    user := User{
        Name:  "Gopher",
        Email: "gopher@golang.org",
    }
    
    jsonData, err := json.Marshal(user)
    if err != nil {
        fmt.Println("JSON 마샬링 오류:", err)
        return
    }
    
    jsonReq, err := http.NewRequest("POST", "https://httpbin.org/post", bytes.NewBuffer(jsonData))
    if err != nil {
        fmt.Println("JSON 요청 생성 오류:", err)
        return
    }
    
    jsonReq.Header.Set("Content-Type", "application/json")
    
    client := &http.Client{}
    jsonResp, err := client.Do(jsonReq)
    if err != nil {
        fmt.Println("JSON POST 오류:", err)
        return
    }
    defer jsonResp.Body.Close()
    
    jsonBody, _ := ioutil.ReadAll(jsonResp.Body)
    fmt.Println("JSON POST 응답:", string(jsonBody[:300]), "...\n")
    
    // 3. 일반 텍스트 POST 요청
    textData := "Hello, this is plain text data"
    textResp, err := http.Post("https://httpbin.org/post", "text/plain", 
                              strings.NewReader(textData))
    if err != nil {
        fmt.Println("텍스트 POST 오류:", err)
        return
    }
    defer textResp.Body.Close()
    
    textBody, _ := ioutil.ReadAll(textResp.Body)
    fmt.Println("텍스트 POST 응답:", string(textBody[:300]), "...\n")
    
    // 4. XML 데이터 POST 요청
    xmlData := `<?xml version="1.0" encoding="UTF-8"?>
<User>
    <Name>Gopher</Name>
    <Email>gopher@golang.org</Email>
</User>`
    
    xmlReq, err := http.NewRequest("POST", "https://httpbin.org/post", 
                                  strings.NewReader(xmlData))
    if err != nil {
        fmt.Println("XML 요청 생성 오류:", err)
        return
    }
    
    xmlReq.Header.Set("Content-Type", "application/xml")
    
    xmlResp, err := client.Do(xmlReq)
    if err != nil {
        fmt.Println("XML POST 오류:", err)
        return
    }
    defer xmlResp.Body.Close()
    
    xmlBody, _ := ioutil.ReadAll(xmlResp.Body)
    fmt.Println("XML POST 응답:", string(xmlBody[:300]), "...")
}
```

✅ **Tip:**
- `http.PostForm()`: 폼 데이터를 `application/x-www-form-urlencoded` 형식으로 전송합니다.
- `json.Marshal()`: Go 구조체를 JSON 문자열로 변환합니다.
- `bytes.NewBuffer()`: 바이트 슬라이스를 `io.Reader` 인터페이스로 변환합니다.
- `strings.NewReader()`: 문자열을 `io.Reader` 인터페이스로 변환합니다.
- `Content-Type` 헤더는 서버에게 요청 본문의 형식을 알려줍니다.
- 구조체에 `json` 태그를 사용하여 JSON 필드 이름을 지정할 수 있습니다.
- 대용량 데이터 전송 시 `io.Pipe()`를 사용하여 메모리 사용량을 줄일 수 있습니다.

---

## **4️⃣ 고급 HTTP 클라이언트 기능**
**HTTP 클라이언트**를 더 효율적으로 사용하기 위한 고급 기능들이 있다.  
✅ **쿠키 처리, 리다이렉션 제어, 프록시 설정 등을 구현할 수 있다.**  

```go
package main

import (
    "fmt"
    "io/ioutil"
    "net/http"
    "net/http/cookiejar"
    "net/url"
    "time"
)

func main() {
    // 쿠키 저장소 생성
    jar, err := cookiejar.New(nil)
    if err != nil {
        fmt.Println("쿠키 저장소 생성 오류:", err)
        return
    }
    
    // 커스텀 클라이언트 생성
    client := &http.Client{
        Jar: jar,  // 쿠키 저장소 설정
        Timeout: 30 * time.Second,  // 타임아웃 설정
        
        // 리다이렉션 정책 설정
        CheckRedirect: func(req *http.Request, via []*http.Request) error {
            // 최대 10번의 리다이렉션 허용
            if len(via) >= 10 {
                return fmt.Errorf("너무 많은 리다이렉션")
            }
            return nil
        },
    }
    
    // 요청 생성
    req, err := http.NewRequest("GET", "https://httpbin.org/cookies/set?name=gopher", nil)
    if err != nil {
        fmt.Println("요청 생성 오류:", err)
        return
    }
    
    // 요청 헤더 설정
    req.Header.Set("User-Agent", "Go-Advanced-HTTP-Client")
    
    // 요청 실행
    resp, err := client.Do(req)
    if err != nil {
        fmt.Println("요청 실행 오류:", err)
        return
    }
    defer resp.Body.Close()
    
    // 응답 확인
    fmt.Println("상태:", resp.Status)
    
    // 쿠키 확인
    fmt.Println("\n쿠키 정보:")
    for _, cookie := range jar.Cookies(req.URL) {
        fmt.Printf("- %s: %s\n", cookie.Name, cookie.Value)
    }
    
    // 응답 본문 읽기
    body, err := ioutil.ReadAll(resp.Body)
    if err != nil {
        fmt.Println("응답 읽기 오류:", err)
        return
    }
    
    fmt.Printf("\n응답 본문: %s\n", string(body))
    
    // 프록시 설정 예제
    proxyURL, _ := url.Parse("http://proxy-server:8080")
    proxyClient := &http.Client{
        Transport: &http.Transport{
            Proxy: http.ProxyURL(proxyURL),
        },
    }
    
    fmt.Println("\n프록시 클라이언트 생성 완료 (실제 요청은 실행하지 않음)")
}
```

✅ **Tip:**
- `cookiejar.New()`로 쿠키를 자동으로 관리하는 저장소를 생성할 수 있습니다.
- `CheckRedirect` 함수로 리다이렉션 동작을 제어할 수 있습니다.
- `http.Transport`를 사용하여 연결 풀링, 프록시, TLS 설정 등을 구성할 수 있습니다.
- 동일한 서버에 여러 요청을 보낼 때는 `http.Client`를 재사용하는 것이 좋습니다.
- `context.Context`를 사용하여 요청 취소와 타임아웃을 더 세밀하게 제어할 수 있습니다.
- 프로덕션 환경에서는 적절한 오류 처리와 재시도 로직을 구현하는 것이 중요합니다.

---

## **5️⃣ REST API 통신**
Go로 **REST API**와 통신하는 방법을 알아보자.  
✅ **JSON 데이터 처리와 API 클라이언트 구현 패턴을 익힐 수 있다.**  

```go
package main

import (
    "encoding/json"
    "fmt"
    "io/ioutil"
    "net/http"
    "time"
)

// API 응답 구조체
type Repository struct {
    ID          int       `json:"id"`
    Name        string    `json:"name"`
    FullName    string    `json:"full_name"`
    Description string    `json:"description"`
    Stars       int       `json:"stargazers_count"`
    Forks       int       `json:"forks_count"`
    UpdatedAt   time.Time `json:"updated_at"`
}

// API 클라이언트 구조체
type GitHubClient struct {
    client  *http.Client
    baseURL string
}

// 새 GitHub API 클라이언트 생성
func NewGitHubClient() *GitHubClient {
    return &GitHubClient{
        client:  &http.Client{Timeout: 10 * time.Second},
        baseURL: "https://api.github.com",
    }
}

// 저장소 정보 가져오기
func (c *GitHubClient) GetRepository(owner, repo string) (*Repository, error) {
    url := fmt.Sprintf("%s/repos/%s/%s", c.baseURL, owner, repo)
    
    req, err := http.NewRequest("GET", url, nil)
    if err != nil {
        return nil, err
    }
    
    req.Header.Set("Accept", "application/vnd.github.v3+json")
    req.Header.Set("User-Agent", "Go-GitHub-Client")
    
    resp, err := c.client.Do(req)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()
    
    if resp.StatusCode != http.StatusOK {
        return nil, fmt.Errorf("API 오류: %s", resp.Status)
    }
    
    body, err := ioutil.ReadAll(resp.Body)
    if err != nil {
        return nil, err
    }
    
    var repository Repository
    if err := json.Unmarshal(body, &repository); err != nil {
        return nil, err
    }
    
    return &repository, nil
}

func main() {
    // GitHub API 클라이언트 생성
    client := NewGitHubClient()
    
    // Go 저장소 정보 가져오기
    repo, err := client.GetRepository("golang", "go")
    if err != nil {
        fmt.Println("API 요청 오류:", err)
        return
    }
    
    // 결과 출력
    fmt.Println("저장소 정보:")
    fmt.Printf("이름: %s\n", repo.FullName)
    fmt.Printf("설명: %s\n", repo.Description)
    fmt.Printf("별 수: %d\n", repo.Stars)
    fmt.Printf("포크 수: %d\n", repo.Forks)
    fmt.Printf("마지막 업데이트: %s\n", repo.UpdatedAt.Format("2006-01-02 15:04:05"))
}
```

✅ **Tip:**
- 구조체와 `json` 태그를 사용하여 JSON 응답을 Go 객체로 변환할 수 있습니다.
- API 클라이언트를 별도 구조체로 캡슐화하면 코드 재사용성이 높아집니다.
- `json.Unmarshal()`로 JSON 데이터를 구조체로 변환합니다.
- 대부분의 REST API는 JSON 형식을 사용합니다.
- API 버전, 인증 토큰 등은 HTTP 헤더로 전달하는 것이 일반적입니다.
- 실제 프로젝트에서는 오류 처리와 재시도 로직을 더 견고하게 구현해야 합니다.
