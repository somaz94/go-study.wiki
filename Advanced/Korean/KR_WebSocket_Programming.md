### 📌 Go WebSocket 프로그래밍

---

## **1️⃣ WebSocket 개요**  
WebSocket은 단일 TCP 연결을 통해 전이중 통신 채널을 제공하는 프로토콜이다.

```go
import (
    "fmt"
    "log"
    "net/http"
    
    "github.com/gorilla/websocket"
)

// WebSocket 업그레이더 설정
var upgrader = websocket.Upgrader{
    ReadBufferSize:  1024,
    WriteBufferSize: 1024,
    // 모든 오리진 허용 (개발용)
    CheckOrigin: func(r *http.Request) bool {
        return true
    },
}

func main() {
    // WebSocket 핸들러 등록
    http.HandleFunc("/ws", handleWebSocket)
    
    // 정적 파일 제공 (HTML, JS 등)
    http.Handle("/", http.FileServer(http.Dir("./static")))
    
    // 서버 시작
    fmt.Println("WebSocket 서버 시작: http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}

// WebSocket 연결 처리 핸들러
func handleWebSocket(w http.ResponseWriter, r *http.Request) {
    // HTTP 연결을 WebSocket으로 업그레이드
    conn, err := upgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Println("WebSocket 업그레이드 실패:", err)
        return
    }
    defer conn.Close()
    
    log.Println("클라이언트 연결됨")
    
    // 클라이언트와 메시지 교환
    for {
        // 메시지 읽기
        messageType, message, err := conn.ReadMessage()
        if err != nil {
            log.Println("읽기 오류:", err)
            break
        }
        
        log.Printf("수신: %s", message)
        
        // 메시지 처리 (에코)
        response := fmt.Sprintf("에코: %s", message)
        
        // 응답 전송
        if err := conn.WriteMessage(messageType, []byte(response)); err != nil {
            log.Println("쓰기 오류:", err)
            break
        }
    }
    
    log.Println("클라이언트 연결 종료")
}
```

✅ **Tip:** 
- WebSocket은 실시간 양방향 통신이 필요한 애플리케이션에 적합하다.
- `gorilla/websocket` 라이브러리는 Go에서 WebSocket을 구현하는 가장 인기 있는 방법이다.
- WebSocket 연결은 HTTP 핸드셰이크로 시작하여 WebSocket 프로토콜로 업그레이드된다.
- 연결이 설정되면 클라이언트와 서버는 양방향으로 메시지를 교환할 수 있다.

---

## **2️⃣ 채팅 서버 구현**  
WebSocket을 사용하여 간단한 채팅 서버를 구현해보자.

```go
import (
    "fmt"
    "log"
    "net/http"
    "sync"
    
    "github.com/gorilla/websocket"
)

// 클라이언트 구조체
type Client struct {
    ID   string
    Conn *websocket.Conn
    Send chan []byte
}

// 채팅 메시지 구조체
type Message struct {
    Type    string `json:"type"`
    Content string `json:"content"`
    Sender  string `json:"sender"`
}

// 채팅방 구조체
type ChatRoom struct {
    clients    map[*Client]bool
    broadcast  chan []byte
    register   chan *Client
    unregister chan *Client
    mutex      sync.Mutex
}

// 새 채팅방 생성
func NewChatRoom() *ChatRoom {
    return &ChatRoom{
        clients:    make(map[*Client]bool),
        broadcast:  make(chan []byte),
        register:   make(chan *Client),
        unregister: make(chan *Client),
    }
}

// 채팅방 실행
func (cr *ChatRoom) Run() {
    for {
        select {
        case client := <-cr.register:
            // 클라이언트 등록
            cr.mutex.Lock()
            cr.clients[client] = true
            cr.mutex.Unlock()
            log.Printf("클라이언트 등록: %s (현재 %d명)", client.ID, len(cr.clients))
            
        case client := <-cr.unregister:
            // 클라이언트 등록 해제
            cr.mutex.Lock()
            if _, ok := cr.clients[client]; ok {
                delete(cr.clients, client)
                close(client.Send)
            }
            cr.mutex.Unlock()
            log.Printf("클라이언트 등록 해제: %s (현재 %d명)", client.ID, len(cr.clients))
            
        case message := <-cr.broadcast:
            // 모든 클라이언트에게 메시지 브로드캐스트
            cr.mutex.Lock()
            for client := range cr.clients {
                select {
                case client.Send <- message:
                    // 메시지 전송 성공
                default:
                    // 메시지 전송 실패 시 클라이언트 제거
                    close(client.Send)
                    delete(cr.clients, client)
                }
            }
            cr.mutex.Unlock()
        }
    }
}

// 클라이언트 읽기 처리
func (c *Client) readPump(cr *ChatRoom) {
    defer func() {
        cr.unregister <- c
        c.Conn.Close()
    }()
    
    for {
        _, message, err := c.Conn.ReadMessage()
        if err != nil {
            if websocket.IsUnexpectedCloseError(err, websocket.CloseGoingAway, websocket.CloseAbnormalClosure) {
                log.Printf("읽기 오류: %v", err)
            }
            break
        }
        
        log.Printf("메시지 수신: %s", message)
        cr.broadcast <- message
    }
}

// 클라이언트 쓰기 처리
func (c *Client) writePump() {
    defer c.Conn.Close()
    
    for {
        message, ok := <-c.Send
        if !ok {
            // 채널이 닫힘
            c.Conn.WriteMessage(websocket.CloseMessage, []byte{})
            return
        }
        
        // 메시지 전송
        if err := c.Conn.WriteMessage(websocket.TextMessage, message); err != nil {
            log.Printf("쓰기 오류: %v", err)
            return
        }
    }
}

// WebSocket 핸들러
func serveWs(cr *ChatRoom, w http.ResponseWriter, r *http.Request) {
    // HTTP 연결을 WebSocket으로 업그레이드
    conn, err := upgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Println("업그레이드 오류:", err)
        return
    }
    
    // 클라이언트 ID 생성 (실제로는 인증 시스템과 연동)
    clientID := r.URL.Query().Get("id")
    if clientID == "" {
        clientID = fmt.Sprintf("user-%d", len(cr.clients)+1)
    }
    
    // 새 클라이언트 생성
    client := &Client{
        ID:   clientID,
        Conn: conn,
        Send: make(chan []byte, 256),
    }
    
    // 채팅방에 클라이언트 등록
    cr.register <- client
    
    // 고루틴으로 읽기/쓰기 처리 시작
    go client.writePump()
    go client.readPump(cr)
}

func main() {
    // 채팅방 생성 및 실행
    chatRoom := NewChatRoom()
    go chatRoom.Run()
    
    // WebSocket 핸들러 등록
    http.HandleFunc("/ws", func(w http.ResponseWriter, r *http.Request) {
        serveWs(chatRoom, w, r)
    })
    
    // 정적 파일 제공
    http.Handle("/", http.FileServer(http.Dir("./static")))
    
    // 서버 시작
    log.Println("채팅 서버 시작: http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

✅ **Tip:** 
- 채팅 서버는 클라이언트 관리, 메시지 브로드캐스팅, 연결 관리의 세 가지 주요 기능을 수행한다.
- 각 클라이언트는 읽기와 쓰기를 위한 별도의 고루틴을 가진다.
- 채널을 사용하여 클라이언트 간 메시지를 전달한다.
- 뮤텍스를 사용하여 클라이언트 맵에 대한 동시 접근을 제어한다.

---

## **3️⃣ JSON 메시지 처리**  
WebSocket을 통해 JSON 형식의 메시지를 주고받는 방법을 알아보자.

```go
import (
    "encoding/json"
    "log"
    "net/http"
    "time"
    
    "github.com/gorilla/websocket"
)

// 메시지 구조체
type Message struct {
    Type    string      `json:"type"`
    Content interface{} `json:"content"`
    Time    time.Time   `json:"time"`
}

// 클라이언트 메시지 처리
func handleWebSocketJSON(w http.ResponseWriter, r *http.Request) {
    // WebSocket 연결 설정
    conn, err := upgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Println("업그레이드 오류:", err)
        return
    }
    defer conn.Close()
    
    log.Println("JSON 클라이언트 연결됨")
    
    for {
        // JSON 메시지 읽기
        var msg Message
        err := conn.ReadJSON(&msg)
        if err != nil {
            log.Println("JSON 읽기 오류:", err)
            break
        }
        
        log.Printf("수신 메시지: %+v", msg)
        
        // 메시지 타입에 따른 처리
        switch msg.Type {
        case "chat":
            // 채팅 메시지 처리
            handleChatMessage(conn, msg)
            
        case "ping":
            // 핑 메시지 처리
            handlePingMessage(conn)
            
        default:
            // 알 수 없는 메시지 타입
            response := Message{
                Type:    "error",
                Content: "알 수 없는 메시지 타입",
                Time:    time.Now(),
            }
            if err := conn.WriteJSON(response); err != nil {
                log.Println("JSON 쓰기 오류:", err)
                break
            }
        }
    }
    
    log.Println("JSON 클라이언트 연결 종료")
}

// 채팅 메시지 처리
func handleChatMessage(conn *websocket.Conn, msg Message) {
    // 응답 메시지 생성
    response := Message{
        Type:    "chat",
        Content: msg.Content,
        Time:    time.Now(),
    }
    
    // JSON 응답 전송
    if err := conn.WriteJSON(response); err != nil {
        log.Println("JSON 쓰기 오류:", err)
    }
}

// 핑 메시지 처리
func handlePingMessage(conn *websocket.Conn) {
    // 퐁 응답 전송
    response := Message{
        Type:    "pong",
        Content: nil,
        Time:    time.Now(),
    }
    
    if err := conn.WriteJSON(response); err != nil {
        log.Println("JSON 쓰기 오류:", err)
    }
}

func main() {
    // JSON WebSocket 핸들러 등록
    http.HandleFunc("/ws/json", handleWebSocketJSON)
    
    // 서버 시작
    log.Println("JSON WebSocket 서버 시작: http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}

// 클라이언트 측 JavaScript 예제
/*
const socket = new WebSocket('ws://localhost:8080/ws/json');

socket.onopen = function(e) {
    console.log('WebSocket 연결됨');
    
    // 핑 메시지 전송
    socket.send(JSON.stringify({
        type: 'ping',
        content: null,
        time: new Date()
    }));
    
    // 채팅 메시지 전송
    socket.send(JSON.stringify({
        type: 'chat',
        content: '안녕하세요!',
        time: new Date()
    }));
};

socket.onmessage = function(event) {
    const message = JSON.parse(event.data);
    console.log('서버로부터 메시지 수신:', message);
    
    // 메시지 타입에 따른 처리
    switch(message.type) {
        case 'chat':
            console.log('채팅 메시지:', message.content);
            break;
        case 'pong':
            console.log('퐁 응답 수신');
            break;
        case 'error':
            console.error('오류:', message.content);
            break;
    }
};

socket.onclose = function(event) {
    console.log('WebSocket 연결 종료');
};

socket.onerror = function(error) {
    console.error('WebSocket 오류:', error);
};
*/
```

✅ **Tip:** 
- `ReadJSON`과 `WriteJSON` 메서드를 사용하여 JSON 메시지를 쉽게 주고받을 수 있다.
- 메시지 타입을 사용하여 다양한 종류의 메시지를 처리할 수 있다.
- 클라이언트 측에서는 `JSON.stringify`와 `JSON.parse`를 사용하여 메시지를 처리한다.
- 구조화된 메시지 형식을 사용하면 클라이언트와 서버 간의 통신을 더 쉽게 관리할 수 있다.

---

## **4️⃣ WebSocket 연결 관리**  
WebSocket 연결의 수명 주기를 관리하는 방법을 알아보자.

```go
import (
    "log"
    "net/http"
    "sync"
    "time"
    
    "github.com/gorilla/websocket"
)

// 연결 관리자
type ConnectionManager struct {
    connections map[*websocket.Conn]bool
    mutex       sync.Mutex
    
    // 연결 이벤트 채널
    connect    chan *websocket.Conn
    disconnect chan *websocket.Conn
}

// 새 연결 관리자 생성
func NewConnectionManager() *ConnectionManager {
    return &ConnectionManager{
        connections: make(map[*websocket.Conn]bool),
        connect:     make(chan *websocket.Conn),
        disconnect:  make(chan *websocket.Conn),
    }
}

// 연결 관리자 실행
func (cm *ConnectionManager) Run() {
    for {
        select {
        case conn := <-cm.connect:
            // 새 연결 추가
            cm.mutex.Lock()
            cm.connections[conn] = true
            cm.mutex.Unlock()
            log.Printf("새 연결 추가 (현재 %d개)", len(cm.connections))
            
        case conn := <-cm.disconnect:
            // 연결 제거
            cm.mutex.Lock()
            delete(cm.connections, conn)
            cm.mutex.Unlock()
            log.Printf("연결 제거 (현재 %d개)", len(cm.connections))
        }
    }
}

// 연결 추가
func (cm *ConnectionManager) Add(conn *websocket.Conn) {
    cm.connect <- conn
}

// 연결 제거
func (cm *ConnectionManager) Remove(conn *websocket.Conn) {
    cm.disconnect <- conn
}

// 모든 연결에 메시지 브로드캐스트
func (cm *ConnectionManager) Broadcast(message []byte) {
    cm.mutex.Lock()
    defer cm.mutex.Unlock()
    
    for conn := range cm.connections {
        err := conn.WriteMessage(websocket.TextMessage, message)
        if err != nil {
            log.Printf("브로드캐스트 오류: %v", err)
            // 오류가 발생한 연결은 비동기적으로 제거
            go cm.Remove(conn)
        }
    }
}

// 핑-퐁 메시지로 연결 상태 확인
func (cm *ConnectionManager) StartPingPong() {
    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()
    
    for range ticker.C {
        cm.mutex.Lock()
        for conn := range cm.connections {
            // 핑 메시지 전송
            if err := conn.WriteControl(websocket.PingMessage, []byte{}, time.Now().Add(10*time.Second)); err != nil {
                log.Printf("핑 오류: %v", err)
                // 오류가 발생한 연결은 비동기적으로 제거
                go cm.Remove(conn)
                conn.Close()
            }
        }
        cm.mutex.Unlock()
    }
}

// WebSocket 핸들러
func handleWebSocketWithManager(cm *ConnectionManager, w http.ResponseWriter, r *http.Request) {
    // WebSocket 연결 설정
    conn, err := upgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Println("업그레이드 오류:", err)
        return
    }
    
    // 연결 관리자에 추가
    cm.Add(conn)
    
    // 퐁 핸들러 설정
    conn.SetPongHandler(func(string) error {
        // 퐁 메시지 수신 시 연결 데드라인 업데이트
        conn.SetReadDeadline(time.Now().Add(60 * time.Second))
        return nil
    })
    
    // 초기 읽기 데드라인 설정
    conn.SetReadDeadline(time.Now().Add(60 * time.Second))
    
    // 메시지 읽기 루프
    for {
        _, message, err := conn.ReadMessage()
        if err != nil {
            log.Println("읽기 오류:", err)
            break
        }
        
        // 메시지 수신 시 데드라인 업데이트
        conn.SetReadDeadline(time.Now().Add(60 * time.Second))
        
        // 메시지 처리 (에코)
        log.Printf("수신: %s", message)
        
        // 모든 클라이언트에 브로드캐스트
        cm.Broadcast(message)
    }
    
    // 연결 종료 시 관리자에서 제거
    cm.Remove(conn)
    conn.Close()
}

func main() {
    // 연결 관리자 생성 및 실행
    cm := NewConnectionManager()
    go cm.Run()
    
    // 핑-퐁 메시지 시작
    go cm.StartPingPong()
    
    // WebSocket 핸들러 등록
    http.HandleFunc("/ws", func(w http.ResponseWriter, r *http.Request) {
        handleWebSocketWithManager(cm, w, r)
    })
    
    // 서버 시작
    log.Println("WebSocket 서버 시작: http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

✅ **Tip:** 
- 연결 관리자를 사용하여 모든 WebSocket 연결을 추적하고 관리할 수 있다.
- 핑-퐁 메시지를 사용하여 연결 상태를 확인하고 끊어진 연결을 감지할 수 있다.
- 읽기/쓰기 데드라인을 설정하여 비활성 연결을 관리할 수 있다.
- 뮤텍스를 사용하여 연결 맵에 대한 동시 접근을 제어한다.
- 브로드캐스트 기능을 사용하여 모든 클라이언트에 메시지를 전송할 수 있다.

---

## **5️⃣ WebSocket 보안**  
WebSocket 연결의 보안을 강화하는 방법을 알아보자.

```go
import (
    "crypto/rand"
    "encoding/base64"
    "fmt"
    "log"
    "net/http"
    "strings"
    "time"
    
    "github.com/gorilla/websocket"
)

// 보안 업그레이더 설정
var secureUpgrader = websocket.Upgrader{
    ReadBufferSize:  1024,
    WriteBufferSize: 1024,
    // 오리진 검사
    CheckOrigin: checkOrigin,
}

// 오리진 검사 함수
func checkOrigin(r *http.Request) bool {
    origin := r.Header.Get("Origin")
    
    // 허용된 오리진 목록
    allowedOrigins := []string{
        "http://localhost:8080",
        "https://example.com",
    }
    
    for _, allowed := range allowedOrigins {
        if origin == allowed {
            return true
        }
    }
    
    log.Printf("허용되지 않은 오리진: %s", origin)
    return false
}

// 토큰 생성 함수
func generateToken() (string, error) {
    b := make([]byte, 32)
    if _, err := rand.Read(b); err != nil {
        return "", err
    }
    return base64.StdEncoding.EncodeToString(b), nil
}

// 토큰 저장소
var tokens = make(map[string]time.Time)

// 토큰 검증 함수
func validateToken(token string) bool {
    if expiry, exists := tokens[token]; exists {
        // 토큰 만료 확인
        if time.Now().Before(expiry) {
            return true
        }
        // 만료된 토큰 삭제
        delete(tokens, token)
    }
    return false
}

// 토큰 발급 핸들러
func handleTokenIssue(w http.ResponseWriter, r *http.Request) {
    // 실제 구현에서는 사용자 인증 필요
    if r.Method != http.MethodPost {
        http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
        return
    }
    
    // 토큰 생성
    token, err := generateToken()
    if err != nil {
        http.Error(w, "Token generation failed", http.StatusInternalServerError)
        return
    }
    
    // 토큰 저장 (30분 유효)
    tokens[token] = time.Now().Add(30 * time.Minute)
    
    // 토큰 반환
    w.Header().Set("Content-Type", "application/json")
    fmt.Fprintf(w, `{"token": "%s"}`, token)
}

// 보안 WebSocket 핸들러
func handleSecureWebSocket(w http.ResponseWriter, r *http.Request) {
    // 토큰 검증
    token := r.URL.Query().Get("token")
    if token == "" {
        http.Error(w, "Missing token", http.StatusUnauthorized)
        return
    }
    
    if !validateToken(token) {
        http.Error(w, "Invalid or expired token", http.StatusUnauthorized)
        return
    }
    
    // WebSocket 연결 업그레이드
    conn, err := secureUpgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Println("업그레이드 오류:", err)
        return
    }
    defer conn.Close()
    
    log.Println("보안 WebSocket 연결 설정됨")
    
    // 연결 설정 후 토큰 삭제 (일회용 토큰)
    delete(tokens, token)
    
    // 메시지 처리
    for {
        messageType, message, err := conn.ReadMessage()
        if err != nil {
            log.Println("읽기 오류:", err)
            break
        }
        
        // XSS 방지를 위한 메시지 필터링
        filteredMessage := filterMessage(string(message))
        
        // 응답 전송
        if err := conn.WriteMessage(messageType, []byte(filteredMessage)); err != nil {
            log.Println("쓰기 오류:", err)
            break
        }
    }
}

// 메시지 필터링 함수 (XSS 방지)
func filterMessage(message string) string {
    // HTML 태그 제거
    message = strings.ReplaceAll(message, "<", "&lt;")
    message = strings.ReplaceAll(message, ">", "&gt;")
    
    // 스크립트 키워드 필터링
    message = strings.ReplaceAll(message, "javascript:", "")
    message = strings.ReplaceAll(message, "script", "")
    
    return message
}

func main() {
    // 토큰 발급 핸들러
    http.HandleFunc("/token", handleTokenIssue)
    
    // 보안 WebSocket 핸들러
    http.HandleFunc("/ws/secure", handleSecureWebSocket)
    
    // 서버 시작
    log.Println("보안 WebSocket 서버 시작: http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

✅ **Tip:** 
- 오리진 검사를 통해 허용된 도메인에서만 WebSocket 연결을 허용할 수 있다.
- 토큰 기반 인증을 사용하여 인증된 사용자만 WebSocket에 접근할 수 있도록 한다.
- 메시지 필터링을 통해 XSS 공격을 방지할 수 있다.
- HTTPS를 사용하여 WebSocket 통신을 암호화하는 것이 좋다 (WSS 프로토콜).
- 일회용 토큰을 사용하여 재사용 공격을 방지할 수 있다.
