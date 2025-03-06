# Go Redis

## 1. 기본 연결

```go
package redis

import (
    "github.com/go-redis/redis/v8"
    "context"
    "time"
)

// Redis 클라이언트 설정
type RedisConfig struct {
    Addr     string
    Password string
    DB       int
}

func NewRedisClient(config RedisConfig) (*redis.Client, error) {
    client := redis.NewClient(&redis.Options{
        Addr:         config.Addr,
        Password:     config.Password,
        DB:           config.DB,
        DialTimeout:  5 * time.Second,
        ReadTimeout:  3 * time.Second,
        WriteTimeout: 3 * time.Second,
        PoolSize:     10,
        MinIdleConns: 5,
    })

    // 연결 테스트
    ctx := context.Background()
    if err := client.Ping(ctx).Err(); err != nil {
        return nil, err
    }

    return client, nil
}
```

## 2. 기본 작업

```go
// 캐시 관리자
type CacheManager struct {
    client *redis.Client
    ctx    context.Context
}

func NewCacheManager(client *redis.Client) *CacheManager {
    return &CacheManager{
        client: client,
        ctx:    context.Background(),
    }
}

// 문자열 작업
func (cm *CacheManager) Set(key string, value interface{}, expiration time.Duration) error {
    return cm.client.Set(cm.ctx, key, value, expiration).Err()
}

func (cm *CacheManager) Get(key string) (string, error) {
    return cm.client.Get(cm.ctx, key).Result()
}

// 해시 작업
func (cm *CacheManager) HSet(key string, values ...interface{}) error {
    return cm.client.HSet(cm.ctx, key, values...).Err()
}

func (cm *CacheManager) HGet(key, field string) (string, error) {
    return cm.client.HGet(cm.ctx, key, field).Result()
}

// 리스트 작업
func (cm *CacheManager) LPush(key string, values ...interface{}) error {
    return cm.client.LPush(cm.ctx, key, values...).Err()
}

func (cm *CacheManager) LRange(key string, start, stop int64) ([]string, error) {
    return cm.client.LRange(cm.ctx, key, start, stop).Result()
}
```

## 3. 고급 작업

```go
// 파이프라인
func (cm *CacheManager) Pipeline() redis.Pipeliner {
    return cm.client.Pipeline()
}

func (cm *CacheManager) ExecutePipeline(fn func(redis.Pipeliner) error) error {
    pipe := cm.client.Pipeline()
    if err := fn(pipe); err != nil {
        return err
    }
    _, err := pipe.Exec(cm.ctx)
    return err
}

// 트랜잭션
func (cm *CacheManager) Transaction(fn func(tx *redis.Tx) error) error {
    key := "lock_key" // 실제 사용시 고유한 키 사용
    return cm.client.Watch(cm.ctx, func(tx *redis.Tx) error {
        return fn(tx)
    }, key)
}

// Pub/Sub
type PubSub struct {
    client *redis.Client
    ctx    context.Context
}

func (ps *PubSub) Publish(channel string, message interface{}) error {
    return ps.client.Publish(ps.ctx, channel, message).Err()
}

func (ps *PubSub) Subscribe(channel string) *redis.PubSub {
    return ps.client.Subscribe(ps.ctx, channel)
}
```

## 4. 캐시 패턴

```go
// 캐시 어사이드 패턴
type CacheAside struct {
    cache  *CacheManager
    getter func(key string) (interface{}, error)
}

func (ca *CacheAside) Get(key string, expiration time.Duration) (interface{}, error) {
    // 캐시에서 조회
    value, err := ca.cache.Get(key)
    if err == nil {
        return value, nil
    }

    // 캐시 미스: 원본 데이터 조회
    value, err = ca.getter(key)
    if err != nil {
        return nil, err
    }

    // 캐시 업데이트
    if err := ca.cache.Set(key, value, expiration); err != nil {
        return nil, err
    }

    return value, nil
}

// 분산 락
type DistributedLock struct {
    cache     *CacheManager
    lockKey   string
    lockValue string
    timeout   time.Duration
}

func (dl *DistributedLock) Acquire() (bool, error) {
    return dl.cache.client.SetNX(dl.cache.ctx, dl.lockKey, dl.lockValue, dl.timeout).Result()
}

func (dl *DistributedLock) Release() error {
    return dl.cache.client.Del(dl.cache.ctx, dl.lockKey).Err()
}
```

## 5. 성능 최적화

```go
// 벌크 작업
type BulkOperation struct {
    cache    *CacheManager
    pipeline redis.Pipeliner
    count    int
    maxSize  int
}

func (bo *BulkOperation) Add(fn func(redis.Pipeliner)) error {
    fn(bo.pipeline)
    bo.count++

    if bo.count >= bo.maxSize {
        return bo.Flush()
    }
    return nil
}

func (bo *BulkOperation) Flush() error {
    if bo.count == 0 {
        return nil
    }

    _, err := bo.pipeline.Exec(bo.cache.ctx)
    bo.count = 0
    return err
}

// 캐시 압축
func (cm *CacheManager) SetCompressed(key string, value interface{}, expiration time.Duration) error {
    compressed, err := compress(value)
    if err != nil {
        return err
    }
    return cm.Set(key, compressed, expiration)
}

func (cm *CacheManager) GetCompressed(key string) (interface{}, error) {
    compressed, err := cm.Get(key)
    if err != nil {
        return nil, err
    }
    return decompress(compressed)
}
```

## 6. 실용적인 예제

### 세션 관리자
```go
type SessionManager struct {
    cache *CacheManager
}

type Session struct {
    ID        string                 `json:"id"`
    UserID    string                 `json:"user_id"`
    Data      map[string]interface{} `json:"data"`
    CreatedAt time.Time             `json:"created_at"`
}

func (sm *SessionManager) CreateSession(userID string) (*Session, error) {
    session := &Session{
        ID:        generateSessionID(),
        UserID:    userID,
        Data:      make(map[string]interface{}),
        CreatedAt: time.Now(),
    }

    data, err := json.Marshal(session)
    if err != nil {
        return nil, err
    }

    err = sm.cache.Set("session:"+session.ID, data, 24*time.Hour)
    if err != nil {
        return nil, err
    }

    return session, nil
}

func (sm *SessionManager) GetSession(sessionID string) (*Session, error) {
    data, err := sm.cache.Get("session:" + sessionID)
    if err != nil {
        return nil, err
    }

    var session Session
    err = json.Unmarshal([]byte(data), &session)
    if err != nil {
        return nil, err
    }

    return &session, nil
}
```

## 7. 주요 팁
- 연결 풀 관리
- 키 네이밍 전략
- 만료 시간 설정
- 메모리 관리
- 에러 처리
- 모니터링
- 로깅
- 보안 설정
- 백업 전략
- 확장성 고려 