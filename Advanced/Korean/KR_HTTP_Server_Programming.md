### 📌 Go HTTP 서버 프로그래밍 가이드

---

## **1️⃣ HTTP 서버 프로그래밍**
Go에서 **HTTP 서버**를 구현하는 방법을 알아보자.  
✅ **`net/http` 패키지를 사용하여 간단하게 웹 서버를 구축할 수 있다.**  

```go
package main

import (
    "fmt"
    "io/ioutil"
    "log"
    "net/http"
    "path/filepath"
    "time"
)

func main() {
    // 1. 기본 HTTP 핸들러 등록
    http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "Hello, World! 현재 시간: %s", time.Now().Format("2006-01-02 15:04:05"))
    })
    
    // 쿼리 파라미터 처리 핸들러
    http.HandleFunc("/greeting", func(w http.ResponseWriter, r *http.Request) {
        name := r.URL.Query().Get("name")
        if name == "" {
            name = "Guest"
        }
        fmt.Fprintf(w, "안녕하세요, %s님!", name)
    })
    
    // POST 요청 처리 핸들러
    http.HandleFunc("/submit", func(w http.ResponseWriter, r *http.Request) {
        if r.Method != http.MethodPost {
            w.WriteHeader(http.StatusMethodNotAllowed)
            fmt.Fprintf(w, "POST 메서드만 지원합니다.")
            return
        }
        
        // POST 폼 데이터 파싱
        err := r.ParseForm()
        if err != nil {
            w.WriteHeader(http.StatusBadRequest)
            fmt.Fprintf(w, "폼 데이터 파싱 오류: %v", err)
            return
        }
        
        username := r.FormValue("username")
        email := r.FormValue("email")
        
        fmt.Fprintf(w, "제출 완료!\n사용자: %s\n이메일: %s", username, email)
    })
    
    // 2. http.Handler 인터페이스 구현
    http.Handle("/info/", &infoHandler{prefix: "서버 정보: "})
    
    // 3. 정적 파일 핸들러 구현
    http.Handle("/static/", &staticHandler{})
    
    // 4. http.FileServer를 사용한 정적 파일 서빙
    fs := http.FileServer(http.Dir("public"))
    http.Handle("/public/", http.StripPrefix("/public/", fs))
    
    // 5. 미들웨어 적용
    http.Handle("/admin/", authMiddleware(http.HandlerFunc(adminHandler)))
    
    // 서버 시작
    fmt.Println("서버가 http://localhost:8080 에서 실행 중입니다...")
    log.Fatal(http.ListenAndServe(":8080", nil))
}

// http.Handler 인터페이스 구현 예제
type infoHandler struct {
    prefix string
}

func (h *infoHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    path := r.URL.Path[len("/info/"):]
    if path == "" {
        path = "기본 정보"
    }
    fmt.Fprintf(w, "%s%s", h.prefix, path)
}

// 정적 파일 핸들러 구현
type staticHandler struct {
    http.Handler
}

func (h *staticHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    localPath := "wwwroot" + r.URL.Path[len("/static"):]
    content, err := ioutil.ReadFile(localPath)
    if err != nil {
        w.WriteHeader(http.StatusNotFound)
        fmt.Fprintf(w, "404 - 파일을 찾을 수 없습니다: %s", r.URL.Path)
        return
    }
    
    contentType := getContentType(localPath)
    w.Header().Set("Content-Type", contentType)
    w.Write(content)
}

// 파일 확장자에 따른 Content-Type 반환
func getContentType(localPath string) string {
    ext := filepath.Ext(localPath)
    switch ext {
    case ".html", ".htm":
        return "text/html; charset=utf-8"
    case ".css":
        return "text/css; charset=utf-8"
    case ".js":
        return "application/javascript"
    case ".png":
        return "image/png"
    case ".jpg", ".jpeg":
        return "image/jpeg"
    case ".gif":
        return "image/gif"
    case ".svg":
        return "image/svg+xml"
    case ".json":
        return "application/json"
    case ".pdf":
        return "application/pdf"
    default:
        return "text/plain; charset=utf-8"
    }
}

// 관리자 페이지 핸들러
func adminHandler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "관리자 페이지: %s", r.URL.Path[len("/admin/"):])
}

// 인증 미들웨어
func authMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // 간단한 인증 체크 (실제로는 더 복잡한 인증 로직 사용)
        token := r.Header.Get("Authorization")
        if token != "secret-token" {
            w.WriteHeader(http.StatusUnauthorized)
            fmt.Fprintf(w, "인증이 필요합니다")
            return
        }
        
        // 인증 성공 시 다음 핸들러 호출
        next.ServeHTTP(w, r)
    })
}
```

✅ **Tip:**
- `http.HandleFunc()`는 URL 패턴과 핸들러 함수를 연결합니다.
- `http.Handle()`은 URL 패턴과 `http.Handler` 인터페이스를 구현한 객체를 연결합니다.
- `http.Handler` 인터페이스는 `ServeHTTP(ResponseWriter, *Request)` 메서드를 구현해야 합니다.
- `http.FileServer()`는 정적 파일을 쉽게 제공할 수 있는 내장 핸들러입니다.
- `http.StripPrefix()`를 사용하여 URL 경로에서 접두사를 제거할 수 있습니다.
- `http.ResponseWriter`를 통해 HTTP 응답 헤더와 본문을 작성합니다.
- `http.Request`를 통해 요청 정보(URL, 헤더, 폼 데이터 등)에 접근할 수 있습니다.
- 미들웨어 패턴을 사용하여 인증, 로깅, 압축 등의 기능을 추가할 수 있습니다.
- `http.ListenAndServeTLS()`를 사용하여 HTTPS 서버를 구현할 수 있습니다.
- 기본적으로 Go의 HTTP 서버는 각 요청을 별도의 고루틴에서 처리하여 동시성을 지원합니다.
- 커스텀 `http.ServeMux`를 사용하여 라우팅을 더 세밀하게 제어할 수 있습니다.
