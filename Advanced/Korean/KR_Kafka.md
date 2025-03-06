# Go Kafka

## 1. 기본 설정

```go
package kafka

import (
    "github.com/Shopify/sarama"
    "log"
    "time"
)

// Kafka 클라이언트 설정
type KafkaConfig struct {
    Brokers []string
    Topic   string
    Group   string
}

func NewKafkaConfig() *sarama.Config {
    config := sarama.NewConfig()
    
    // 프로듀서 설정
    config.Producer.RequiredAcks = sarama.WaitForAll
    config.Producer.Retry.Max = 5
    config.Producer.Return.Successes = true
    
    // 컨슈머 설정
    config.Consumer.Group.Rebalance.Strategy = sarama.BalanceStrategyRoundRobin
    config.Consumer.Offsets.Initial = sarama.OffsetNewest
    
    return config
}
```

## 2. 프로듀서

```go
// 카프카 프로듀서
type Producer struct {
    producer sarama.SyncProducer
    topic    string
}

func NewProducer(brokers []string, topic string) (*Producer, error) {
    config := NewKafkaConfig()
    
    producer, err := sarama.NewSyncProducer(brokers, config)
    if err != nil {
        return nil, err
    }
    
    return &Producer{
        producer: producer,
        topic:    topic,
    }, nil
}

// 메시지 전송
func (p *Producer) SendMessage(key string, value []byte) (int32, int64, error) {
    msg := &sarama.ProducerMessage{
        Topic: p.topic,
        Key:   sarama.StringEncoder(key),
        Value: sarama.ByteEncoder(value),
    }
    
    return p.producer.SendMessage(msg)
}

// 배치 메시지 전송
func (p *Producer) SendMessages(messages []*sarama.ProducerMessage) error {
    return p.producer.SendMessages(messages)
}

func (p *Producer) Close() error {
    return p.producer.Close()
}
```

## 3. 컨슈머

```go
// 카프카 컨슈머
type Consumer struct {
    consumer sarama.ConsumerGroup
    topics   []string
    handler  func([]byte) error
}

func NewConsumer(brokers []string, groupID string, topics []string) (*Consumer, error) {
    config := NewKafkaConfig()
    
    group, err := sarama.NewConsumerGroup(brokers, groupID, config)
    if err != nil {
        return nil, err
    }
    
    return &Consumer{
        consumer: group,
        topics:   topics,
    }, nil
}

// 메시지 핸들러 설정
func (c *Consumer) SetHandler(handler func([]byte) error) {
    c.handler = handler
}

// 컨슈머 그룹 핸들러 구현
type ConsumerGroupHandler struct {
    handler func([]byte) error
}

func (h *ConsumerGroupHandler) Setup(_ sarama.ConsumerGroupSession) error   { return nil }
func (h *ConsumerGroupHandler) Cleanup(_ sarama.ConsumerGroupSession) error { return nil }

func (h *ConsumerGroupHandler) ConsumeClaim(session sarama.ConsumerGroupSession, claim sarama.ConsumerGroupClaim) error {
    for message := range claim.Messages() {
        if err := h.handler(message.Value); err != nil {
            log.Printf("Error processing message: %v", err)
            continue
        }
        session.MarkMessage(message, "")
    }
    return nil
}

// 메시지 소비 시작
func (c *Consumer) Start() error {
    handler := &ConsumerGroupHandler{handler: c.handler}
    
    for {
        err := c.consumer.Consume(context.Background(), c.topics, handler)
        if err != nil {
            return err
        }
    }
}
```

## 4. 고급 기능

```go
// 파티션 관리
type PartitionManager struct {
    client sarama.Client
}

func NewPartitionManager(brokers []string) (*PartitionManager, error) {
    config := NewKafkaConfig()
    client, err := sarama.NewClient(brokers, config)
    if err != nil {
        return nil, err
    }
    
    return &PartitionManager{client: client}, nil
}

func (pm *PartitionManager) GetPartitions(topic string) ([]int32, error) {
    return pm.client.Partitions(topic)
}

// 오프셋 관리
func (pm *PartitionManager) GetOffset(topic string, partition int32, time int64) (int64, error) {
    return pm.client.GetOffset(topic, partition, time)
}

// 압축 메시지 전송
func (p *Producer) SendCompressedMessage(key string, value []byte) error {
    config := p.producer.Config()
    config.Producer.Compression = sarama.CompressionSnappy
    
    msg := &sarama.ProducerMessage{
        Topic: p.topic,
        Key:   sarama.StringEncoder(key),
        Value: sarama.ByteEncoder(value),
    }
    
    _, _, err := p.producer.SendMessage(msg)
    return err
}
```

## 5. 트랜잭션 처리

```go
// 트랜잭션 프로듀서
type TransactionalProducer struct {
    producer sarama.AsyncProducer
    topic    string
}

func NewTransactionalProducer(brokers []string, topic string) (*TransactionalProducer, error) {
    config := NewKafkaConfig()
    config.Producer.Transaction = true
    
    producer, err := sarama.NewAsyncProducer(brokers, config)
    if err != nil {
        return nil, err
    }
    
    return &TransactionalProducer{
        producer: producer,
        topic:    topic,
    }, nil
}

func (tp *TransactionalProducer) BeginTransaction() error {
    return tp.producer.BeginTxn()
}

func (tp *TransactionalProducer) CommitTransaction() error {
    return tp.producer.CommitTxn()
}

func (tp *TransactionalProducer) AbortTransaction() error {
    return tp.producer.AbortTxn()
}
```

## 6. 실용적인 예제

### 이벤트 스트리밍 시스템
```go
type EventStream struct {
    producer *Producer
    consumer *Consumer
    topic    string
}

func NewEventStream(brokers []string, topic string) (*EventStream, error) {
    producer, err := NewProducer(brokers, topic)
    if err != nil {
        return nil, err
    }
    
    consumer, err := NewConsumer(brokers, "event-group", []string{topic})
    if err != nil {
        return nil, err
    }
    
    return &EventStream{
        producer: producer,
        consumer: consumer,
        topic:    topic,
    }, nil
}

func (es *EventStream) PublishEvent(event interface{}) error {
    data, err := json.Marshal(event)
    if err != nil {
        return err
    }
    
    _, _, err = es.producer.SendMessage(uuid.New().String(), data)
    return err
}

func (es *EventStream) Subscribe(handler func([]byte) error) error {
    es.consumer.SetHandler(handler)
    return es.consumer.Start()
}
```

## 7. 주요 팁
- 파티션 전략
- 메시지 순서
- 복제 팩터
- 압축 설정
- 배치 처리
- 재시도 로직
- 모니터링
- 로깅
- 보안 설정
- 확장성 고려
