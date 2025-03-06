# Go NATS

## 1. 기본 연결

```go
package nats

import (
    "github.com/nats-io/nats.go"
    "time"
)

// NATS 클라이언트 설정
type NATSConfig struct {
    URLs     []string
    Username string
    Password string
    Token    string
}

func Connect(config NATSConfig) (*nats.Conn, error) {
    opts := []nats.Option{
        nats.ReconnectWait(time.Second * 2),
        nats.MaxReconnects(-1),
        nats.DisconnectErrHandler(func(nc *nats.Conn, err error) {
            // 연결 해제 처리
        }),
        nats.ReconnectHandler(func(nc *nats.Conn) {
            // 재연결 처리
        }),
    }

    // 인증 설정
    if config.Username != "" && config.Password != "" {
        opts = append(opts, nats.UserInfo(config.Username, config.Password))
    }
    if config.Token != "" {
        opts = append(opts, nats.Token(config.Token))
    }

    return nats.Connect(nats.DefaultURL, opts...)
}
```

## 2. 발행/구독 패턴

```go
// 메시지 발행자
type Publisher struct {
    conn *nats.Conn
}

func NewPublisher(conn *nats.Conn) *Publisher {
    return &Publisher{conn: conn}
}

// 동기 발행
func (p *Publisher) Publish(subject string, data []byte) error {
    return p.conn.Publish(subject, data)
}

// 비동기 발행
func (p *Publisher) PublishAsync(subject string, data []byte) (string, error) {
    return p.conn.PublishAsync(subject, data)
}

// 구독자
type Subscriber struct {
    conn *nats.Conn
    subs []*nats.Subscription
}

func NewSubscriber(conn *nats.Conn) *Subscriber {
    return &Subscriber{
        conn: conn,
        subs: make([]*nats.Subscription, 0),
    }
}

// 동기 구독
func (s *Subscriber) Subscribe(subject string, handler nats.MsgHandler) error {
    sub, err := s.conn.Subscribe(subject, handler)
    if err != nil {
        return err
    }
    s.subs = append(s.subs, sub)
    return nil
}

// 큐 구독
func (s *Subscriber) QueueSubscribe(subject, queue string, handler nats.MsgHandler) error {
    sub, err := s.conn.QueueSubscribe(subject, queue, handler)
    if err != nil {
        return err
    }
    s.subs = append(s.subs, sub)
    return nil
}
```

## 3. 요청/응답 패턴

```go
// 서비스 핸들러
type ServiceHandler struct {
    conn *nats.Conn
}

func NewServiceHandler(conn *nats.Conn) *ServiceHandler {
    return &ServiceHandler{conn: conn}
}

// 서비스 등록
func (sh *ServiceHandler) RegisterService(subject string, handler func([]byte) []byte) error {
    _, err := sh.conn.Subscribe(subject, func(msg *nats.Msg) {
        response := handler(msg.Data)
        sh.conn.Publish(msg.Reply, response)
    })
    return err
}

// 클라이언트
type Client struct {
    conn *nats.Conn
}

func NewClient(conn *nats.Conn) *Client {
    return &Client{conn: conn}
}

// 요청 전송
func (c *Client) Request(subject string, data []byte, timeout time.Duration) ([]byte, error) {
    msg, err := c.conn.Request(subject, data, timeout)
    if err != nil {
        return nil, err
    }
    return msg.Data, nil
}
```

## 4. JetStream

```go
// JetStream 관리자
type JetStreamManager struct {
    js nats.JetStreamContext
}

func NewJetStreamManager(conn *nats.Conn) (*JetStreamManager, error) {
    js, err := conn.JetStream()
    if err != nil {
        return nil, err
    }
    return &JetStreamManager{js: js}, nil
}

// 스트림 생성
func (jsm *JetStreamManager) CreateStream(name string, subjects []string) error {
    _, err := jsm.js.AddStream(&nats.StreamConfig{
        Name:     name,
        Subjects: subjects,
        Storage:  nats.FileStorage,
    })
    return err
}

// JetStream 발행자
func (jsm *JetStreamManager) Publish(subject string, data []byte) (*nats.PubAck, error) {
    return jsm.js.Publish(subject, data)
}

// JetStream 구독자
func (jsm *JetStreamManager) Subscribe(subject string, handler func(*nats.Msg)) (*nats.Subscription, error) {
    return jsm.js.Subscribe(subject, handler)
}
```

## 5. 고급 기능

```go
// 재시도 로직
type RetryPublisher struct {
    publisher *Publisher
    maxRetries int
    backoff    time.Duration
}

func (rp *RetryPublisher) PublishWithRetry(subject string, data []byte) error {
    var err error
    for i := 0; i < rp.maxRetries; i++ {
        if err = rp.publisher.Publish(subject, data); err == nil {
            return nil
        }
        time.Sleep(rp.backoff * time.Duration(i+1))
    }
    return err
}

// 메시지 필터링
type FilteredSubscriber struct {
    subscriber *Subscriber
    filter     func([]byte) bool
}

func (fs *FilteredSubscriber) Subscribe(subject string, handler nats.MsgHandler) error {
    return fs.subscriber.Subscribe(subject, func(msg *nats.Msg) {
        if fs.filter(msg.Data) {
            handler(msg)
        }
    })
}
```

## 6. 실용적인 예제

### 이벤트 버스 구현
```go
type EventBus struct {
    publisher  *Publisher
    subscriber *Subscriber
}

type Event struct {
    Type    string      `json:"type"`
    Payload interface{} `json:"payload"`
}

func NewEventBus(conn *nats.Conn) *EventBus {
    return &EventBus{
        publisher:  NewPublisher(conn),
        subscriber: NewSubscriber(conn),
    }
}

func (eb *EventBus) PublishEvent(eventType string, payload interface{}) error {
    event := Event{
        Type:    eventType,
        Payload: payload,
    }
    
    data, err := json.Marshal(event)
    if err != nil {
        return err
    }
    
    return eb.publisher.Publish(eventType, data)
}

func (eb *EventBus) Subscribe(eventType string, handler func(interface{}) error) error {
    return eb.subscriber.Subscribe(eventType, func(msg *nats.Msg) {
        var event Event
        if err := json.Unmarshal(msg.Data, &event); err != nil {
            // 에러 처리
            return
        }
        
        if err := handler(event.Payload); err != nil {
            // 에러 처리
            return
        }
    })
}
```

## 7. 주요 팁
- 연결 관리
- 재연결 전략
- 메시지 순서
- 버퍼링
- 타임아웃 설정
- 에러 처리
- 모니터링
- 로깅
- 보안 설정
- 확장성 고려 