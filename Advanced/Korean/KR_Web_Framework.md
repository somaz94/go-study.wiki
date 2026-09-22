### 📌 Go 웹 프레임워크 가이드

---

## **1️⃣3️⃣ Go 웹 프레임워크**
Go에서 **웹 프레임워크**를 사용하여 웹 애플리케이션을 개발하는 방법을 알아봅시다.  
✅ **다양한 웹 프레임워크를 활용하여 복잡한 웹 애플리케이션을 효율적으로 구축할 수 있습니다.**  

```go
package main

import (
    "github.com/gin-gonic/gin"
    "net/http"
    "time"
)

// 사용자 정보 구조체
type User struct {
    ID        uint      `json:"id"`
    Username  string    `json:"username" binding:"required"`
    Email     string    `json:"email" binding:"required,email"`
    CreatedAt time.Time `json:"created_at"`
}

// 사용자 데이터베이스 (예시용 메모리 저장소)
var users = []User{
    {ID: 1, Username: "admin", Email: "admin@example.com", CreatedAt: time.Now()},
    {ID: 2, Username: "user1", Email: "user1@example.com", CreatedAt: time.Now()},
}

func main() {
    // Gin 프레임워크 인스턴스 생성
    r := gin.Default() // 기본 미들웨어(로거, 복구)가 포함된 라우터

    // 1. 정적 파일 제공
    r.Static("/assets", "./public")
    r.StaticFile("/favicon.ico", "./public/favicon.ico")

    // 2. HTML 템플릿 로드
    r.LoadHTMLGlob("templates/**/*")

    // 3. 기본 라우트 설정
    r.GET("/", func(c *gin.Context) {
        c.HTML(http.StatusOK, "index.tmpl", gin.H{
            "title": "Go 웹 프레임워크 예제",
            "time":  time.Now().Format("2006-01-02 15:04:05"),
        })
    })

    // 4. API 그룹 라우트
    api := r.Group("/api")
    {
        // 미들웨어 적용
        api.Use(authMiddleware())

        // 사용자 API 엔드포인트
        api.GET("/users", getUsers)
        api.GET("/users/:id", getUserByID)
        api.POST("/users", createUser)
        api.PUT("/users/:id", updateUser)
        api.DELETE("/users/:id", deleteUser)
    }

    // 5. 커스텀 미들웨어 적용
    r.Use(corsMiddleware())

    // 6. 서버 실행
    r.Run(":8080") // 기본 포트 8080에서 서버 시작
}

// 사용자 목록 조회 핸들러
func getUsers(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{
        "users": users,
    })
}

// ID로 사용자 조회 핸들러
func getUserByID(c *gin.Context) {
    id := c.Param("id")
    
    // 실제 구현에서는 ID를 파싱하고 데이터베이스에서 조회
    // 예시 코드이므로 간단히 처리
    for _, user := range users {
        if user.ID == 1 { // 임시로 ID 1만 반환
            c.JSON(http.StatusOK, user)
            return
        }
    }
    
    c.JSON(http.StatusNotFound, gin.H{"error": "사용자를 찾을 수 없습니다"})
}

// 사용자 생성 핸들러
func createUser(c *gin.Context) {
    var newUser User
    
    // 요청 본문을 User 구조체로 바인딩
    if err := c.ShouldBindJSON(&newUser); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    // 새 사용자 ID 설정 및 생성 시간 기록
    newUser.ID = uint(len(users) + 1)
    newUser.CreatedAt = time.Now()
    
    // 사용자 추가 (실제로는 데이터베이스에 저장)
    users = append(users, newUser)
    
    c.JSON(http.StatusCreated, newUser)
}

// 사용자 업데이트 핸들러
func updateUser(c *gin.Context) {
    id := c.Param("id")
    var updatedUser User
    
    // 요청 본문을 User 구조체로 바인딩
    if err := c.ShouldBindJSON(&updatedUser); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    // 실제 구현에서는 ID를 파싱하고 데이터베이스에서 업데이트
    c.JSON(http.StatusOK, gin.H{
        "message": "사용자 ID " + id + " 업데이트 성공",
        "user": updatedUser,
    })
}

// 사용자 삭제 핸들러
func deleteUser(c *gin.Context) {
    id := c.Param("id")
    
    // 실제 구현에서는 ID를 파싱하고 데이터베이스에서 삭제
    c.JSON(http.StatusOK, gin.H{
        "message": "사용자 ID " + id + " 삭제 성공",
    })
}

// 인증 미들웨어
func authMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        token := c.GetHeader("Authorization")
        
        // 간단한 토큰 검증 (실제로는 JWT 등 사용)
        if token == "" {
            c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{
                "error": "인증이 필요합니다",
            })
            return
        }
        
        // 인증 성공 시 사용자 정보를 컨텍스트에 저장
        c.Set("userID", 1)
        c.Next()
    }
}

// CORS 미들웨어
func corsMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Writer.Header().Set("Access-Control-Allow-Origin", "*")
        c.Writer.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
        c.Writer.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")
        
        if c.Request.Method == "OPTIONS" {
            c.AbortWithStatus(http.StatusNoContent)
            return
        }
        
        c.Next()
    }
}
```

### 주요 Go 웹 프레임워크

Go 언어에서 사용할 수 있는 다양한 웹 프레임워크들이 있으며, 각각 특징과 장단점이 있습니다.

#### 1. Gin
- **특징**: 빠른 성능, 미들웨어 지원, 라우팅, JSON 검증
- **장점**: 매우 빠른 성능, 간결한 API, 미들웨어 생태계
- **사이트**: https://gin-gonic.com/

#### 2. Echo
- **특징**: 고성능, 확장 가능한 미니멀 웹 프레임워크
- **장점**: 최소한의 메모리 사용, 최적화된 라우터, 미들웨어 지원
- **사이트**: https://echo.labstack.com/

#### 3. Fiber
- **특징**: Express.js에서 영감을 받은 웹 프레임워크
- **장점**: 제로 메모리 할당 라우터, 빠른 성능, 익숙한 API
- **사이트**: https://gofiber.io/

#### 4. Beego
- **특징**: 풀스택 MVC 프레임워크
- **장점**: ORM, 세션 관리, 캐싱, 로깅, 설정 관리 등 포함
- **사이트**: https://beego.vip/

#### 5. Revel
- **특징**: 고수준 풀스택 웹 프레임워크
- **장점**: 핫 리로드, 템플릿 엔진, 검증, 국제화 지원
- **사이트**: https://revel.github.io/

#### 6. Buffalo
- **특징**: Rails 스타일의 풀스택 웹 개발 생태계
- **장점**: 개발 속도, 자동 리로드, 통합 테스트 지원
- **사이트**: https://gobuffalo.io/

#### 7. Gorilla
- **특징**: 모듈식 웹 툴킷
- **장점**: 독립적인 패키지들로 구성, 필요한 기능만 선택 가능
- **사이트**: https://www.gorillatoolkit.org/

#### 8. Iris
- **특징**: 빠르고 간단한 웹 프레임워크
- **장점**: 풍부한 기능, 마이크로서비스 지원, WebSocket 지원
- **사이트**: https://iris-go.com/

✅ **Tip:**
- 프로젝트 요구사항에 맞는 프레임워크를 선택하세요.
- 간단한 API는 Gin이나 Echo가 좋은 선택입니다.
- 풀스택 애플리케이션은 Beego나 Buffalo를 고려해보세요.
- 성능이 중요하다면 Gin, Fiber, Echo가 좋은 선택입니다.
- 모듈식 접근이 필요하다면 Gorilla 툴킷을 사용하세요.
- 대부분의 프레임워크는 미들웨어, 라우팅, 템플릿 렌더링을 지원합니다.
- 프레임워크의 활성 상태와 커뮤니티 지원을 확인하세요.
- 문서화가 잘 되어 있는 프레임워크를 선택하면 개발이 수월합니다.
- 마이크로서비스 아키텍처에는 경량 프레임워크가 적합합니다.
- 프레임워크 없이 표준 라이브러리만으로도 웹 서버를 구현할 수 있습니다.
