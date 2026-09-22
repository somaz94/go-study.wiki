# Go RabbitMQ

## 1. 기본 연결

```go
package rabbitmq

import (
    "github.com/streadway/amqp"
    "log"
)

type RabbitMQ struct {
    conn    *amqp.Connection
    channel *amqp.Channel
    uri     string
}

func NewRabbitMQ(uri string) (*RabbitMQ, error) {
    rmq := &RabbitMQ{uri: uri}
    if err := rmq.connect(); err != nil {
        return nil, err
    }
    return rmq, nil
}

func (r *RabbitMQ) connect() error {
    conn, err := amqp.Dial(r.uri)
    if err != nil {
        return err
    }
    r.conn = conn

    channel, err := conn.Channel()
    if err != nil {
        return err
    }
    r.channel = channel

    return nil
}

func (r *RabbitMQ) Close() {
    if r.channel != nil {
        r.channel.Close()
    }
    if r.conn != nil {
        r.conn.Close()
    }
}
```

## 2. 기본 작업

```go
// 큐 선언
func (r *RabbitMQ) DeclareQueue(name string) (amqp.Queue, error) {
    return r.channel.QueueDeclare(
        name,  // 큐 이름
        true,  // 지속성
        false, // 자동 삭제
        false, // 배타적
        false, // 노웨이트
        nil,   // 인자
    )
}

// 교환기 선언
func (r *RabbitMQ) DeclareExchange(name, kind string) error {
    return r.channel.ExchangeDeclare(
        name,  // 교환기 이름
        kind,  // 교환기 종류
        true,  // 지속성
        false, // 자동 삭제
        false, // 내부용
        false, // 노웨이트
        nil,   // 인자
    )
}

// 바인딩
func (r *RabbitMQ) BindQueue(queue, exchange, routingKey string) error {
    return r.channel.QueueBind(
        queue,      // 큐 이름
        routingKey, // 라우팅 키
        exchange,   // 교환기
        false,      // 노웨이트
        nil,        // 인자
    )
}
```

## 3. 메시지 발행

```go
// 메시지 발행자
type Publisher struct {
    rmq *RabbitMQ
}

func NewPublisher(uri string) (*Publisher, error) {
    rmq, err := NewRabbitMQ(uri)
    if err != nil {
        return nil, err
    }
    return &Publisher{rmq: rmq}, nil
}

func (p *Publisher) Publish(exchange, routingKey string, msg []byte) error {
    return p.rmq.channel.Publish(
        exchange,   // 교환기
        routingKey, // 라우팅 키
        false,      // 필수
        false,      // 즉시
        amqp.Publishing{
            ContentType: "application/json",
            Body:       msg,
        },
    )
}

// 지속성 메시지 발행
func (p *Publisher) PublishPersistent(exchange, routingKey string, msg []byte) error {
    return p.rmq.channel.Publish(
        exchange,
        routingKey,
        false,
        false,
        amqp.Publishing{
            ContentType:  "application/json",
            Body:        msg,
            DeliveryMode: amqp.Persistent,
        },
    )
}
```

## 4. 메시지 소비

```go
// 메시지 소비자
type Consumer struct {
    rmq      *RabbitMQ
    queue    string
    handlers map[string]func([]byte) error
}

func NewConsumer(uri, queue string) (*Consumer, error) {
    rmq, err := NewRabbitMQ(uri)
    if err != nil {
        return nil, err
    }
    return &Consumer{
        rmq:      rmq,
        queue:    queue,
        handlers: make(map[string]func([]byte) error),
    }, nil
}

func (c *Consumer) AddHandler(routingKey string, handler func([]byte) error) {
    c.handlers[routingKey] = handler
}

func (c *Consumer) Start() error {
    msgs, err := c.rmq.channel.Consume(
        c.queue, // 큐
        "",      // 소비자
        false,   // 자동 승인
        false,   // 배타적
        false,   // 노로컬
        false,   // 노웨이트
        nil,     // 인자
    )
    if err != nil {
        return err
    }

    forever := make(chan bool)

    go func() {
        for msg := range msgs {
            if handler, ok := c.handlers[msg.RoutingKey]; ok {
                if err := handler(msg.Body); err != nil {
                    log.Printf("Error handling message: %v", err)
                    msg.Nack(false, true)
                    continue
                }
            }
            msg.Ack(false)
        }
    }()

    log.Printf(" [*] Waiting for messages. To exit press CTRL+C")
    <-forever

    return nil
}
```

## 5. 고급 기능

```go
// 메시지 우선순위
func (p *Publisher) PublishWithPriority(exchange, routingKey string, msg []byte, priority uint8) error {
    return p.rmq.channel.Publish(
        exchange,
        routingKey,
        false,
        false,
        amqp.Publishing{
            ContentType:  "application/json",
            Body:        msg,
            Priority:    priority,
            DeliveryMode: amqp.Persistent,
        },
    )
}

// 배치 발행
type BatchPublisher struct {
    *Publisher
    messages []amqp.Publishing
}

func (bp *BatchPublisher) AddMessage(msg []byte) {
    bp.messages = append(bp.messages, amqp.Publishing{
        ContentType:  "application/json",
        Body:        msg,
        DeliveryMode: amqp.Persistent,
    })
}

func (bp *BatchPublisher) PublishBatch(exchange, routingKey string) error {
    for _, msg := range bp.messages {
        if err := bp.Publish(exchange, routingKey, msg.Body); err != nil {
            return err
        }
    }
    bp.messages = nil
    return nil
}
```

## 6. 실용적인 예제

### 이벤트 기반 시스템
```go
type EventBus struct {
    publisher *Publisher
    consumer  *Consumer
    exchange  string
}

func NewEventBus(uri, exchange string) (*EventBus, error) {
    pub, err := NewPublisher(uri)
    if err != nil {
        return nil, err
    }

    cons, err := NewConsumer(uri, "events")
    if err != nil {
        return nil, err
    }

    if err := pub.rmq.DeclareExchange(exchange, "topic"); err != nil {
        return nil, err
    }

    return &EventBus{
        publisher: pub,
        consumer:  cons,
        exchange:  exchange,
    }, nil
}

func (eb *EventBus) PublishEvent(eventType string, data interface{}) error {
    msg, err := json.Marshal(data)
    if err != nil {
        return err
    }
    return eb.publisher.PublishPersistent(eb.exchange, eventType, msg)
}

func (eb *EventBus) Subscribe(eventType string, handler func([]byte) error) error {
    eb.consumer.AddHandler(eventType, handler)
    return eb.consumer.rmq.BindQueue(eb.consumer.queue, eb.exchange, eventType)
}
```

## 7. 주요 팁
- 연결 관리
- 채널 재사용
- 메시지 지속성
- 에러 처리
- 재시도 전략
- 배치 처리
- 모니터링
- 로깅
- 보안 설정
- 확장성 고려
