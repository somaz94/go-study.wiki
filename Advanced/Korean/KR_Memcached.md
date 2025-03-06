# Go Memcached

## 1. 기본 연결

```go
package memcached

import (
    "github.com/bradfitz/gomemcache/memcache"
    "time"
)

// Memcached 클라이언트 설정
type MemcachedConfig struct {
    Servers []string
    Timeout time.Duration
}

func NewMemcachedClient(config MemcachedConfig) *memcache.Client {
    client := memcache.New(config.Servers...)
    
    // 타임아웃 설정
    client.Timeout = config.Timeout
    client.MaxIdleConns = 100
    
    return client
}
```

## 2. 기본 작업

```go
// 캐시 관리자
type CacheManager struct {
    client *memcache.Client
}

func NewCacheManager(client *memcache.Client) *CacheManager {
    return &CacheManager{
        client: client,
    }
}

// 항목 설정
func (cm *CacheManager) Set(key string, value []byte, expiration int32) error {
    return cm.client.Set(&memcache.Item{
        Key:        key,
        Value:      value,
        Expiration: expiration,
    })
}

// 항목 조회
func (cm *CacheManager) Get(key string) ([]byte, error) {
    item, err := cm.client.Get(key)
    if err != nil {
        return nil, err
    }
    return item.Value, nil
}

// 항목 삭제
func (cm *CacheManager) Delete(key string) error {
    return cm.client.Delete(key)
}

// 다중 항목 조회
func (cm *CacheManager) GetMulti(keys []string) (map[string][]byte, error) {
    items, err := cm.client.GetMulti(keys)
    if err != nil {
        return nil, err
    }

    result := make(map[string][]byte)
    for k, item := range items {
        result[k] = item.Value
    }
    return result, nil
}
```

## 3. 고급 작업

```go
// 원자적 연산
type AtomicOperations struct {
    client *memcache.Client
}

func (ao *AtomicOperations) Increment(key string, delta uint64) (uint64, error) {
    return ao.client.Increment(key, delta)
}

func (ao *AtomicOperations) Decrement(key string, delta uint64) (uint64, error) {
    return ao.client.Decrement(key, delta)
}

// Compare and Set (CAS)
func (ao *AtomicOperations) CompareAndSwap(item *memcache.Item) error {
    return ao.client.CompareAndSwap(item)
}

// 배치 작업
type BatchOperation struct {
    operations []*memcache.Item
    client     *memcache.Client
}

func (bo *BatchOperation) Add(key string, value []byte, expiration int32) {
    bo.operations = append(bo.operations, &memcache.Item{
        Key:        key,
        Value:      value,
        Expiration: expiration,
    })
}

func (bo *BatchOperation) Execute() error {
    for _, item := range bo.operations {
        if err := bo.client.Set(item); err != nil {
            return err
        }
    }
    return nil
}
```

## 4. 캐시 패턴

```go
// 캐시 어사이드 패턴
type CacheAside struct {
    cache  *CacheManager
    getter func(key string) ([]byte, error)
}

func (ca *CacheAside) Get(key string, expiration int32) ([]byte, error) {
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

// 캐시 버스팅 방지
type BustPreventionCache struct {
    cache     *CacheManager
    lockTime  int32
    waitTime  time.Duration
    maxRetries int
}

func (bp *BustPreventionCache) GetWithLock(key string) ([]byte, error) {
    for i := 0; i < bp.maxRetries; i++ {
        value, err := bp.cache.Get(key)
        if err == nil {
            return value, nil
        }

        // 락 획득 시도
        lockKey := "lock:" + key
        err = bp.cache.Set(lockKey, []byte{1}, bp.lockTime)
        if err == nil {
            // 락 획득 성공
            return value, nil
        }

        // 대기 후 재시도
        time.Sleep(bp.waitTime)
    }
    return nil, fmt.Errorf("maximum retries exceeded")
}
```

## 5. 성능 최적화

```go
// 압축 처리
type CompressedCache struct {
    cache *CacheManager
}

func (cc *CompressedCache) SetCompressed(key string, value []byte, expiration int32) error {
    compressed, err := compress(value)
    if err != nil {
        return err
    }
    return cc.cache.Set(key, compressed, expiration)
}

func (cc *CompressedCache) GetCompressed(key string) ([]byte, error) {
    compressed, err := cc.cache.Get(key)
    if err != nil {
        return nil, err
    }
    return decompress(compressed)
}

// 연결 풀 관리
type ConnectionPool struct {
    clients []*memcache.Client
    current int
    mutex   sync.Mutex
}

func (cp *ConnectionPool) GetClient() *memcache.Client {
    cp.mutex.Lock()
    defer cp.mutex.Unlock()
    
    client := cp.clients[cp.current]
    cp.current = (cp.current + 1) % len(cp.clients)
    return client
}
```

## 6. 실용적인 예제

### 세션 관리자
```go
type SessionManager struct {
    cache *CacheManager
}

type Session struct {
    ID        string    `json:"id"`
    UserID    string    `json:"user_id"`
    Data      []byte    `json:"data"`
    CreatedAt time.Time `json:"created_at"`
}

func (sm *SessionManager) CreateSession(userID string, data []byte) (*Session, error) {
    session := &Session{
        ID:        generateSessionID(),
        UserID:    userID,
        Data:      data,
        CreatedAt: time.Now(),
    }

    serialized, err := json.Marshal(session)
    if err != nil {
        return nil, err
    }

    err = sm.cache.Set(session.ID, serialized, 3600) // 1시간 유효
    if err != nil {
        return nil, err
    }

    return session, nil
}

func (sm *SessionManager) GetSession(sessionID string) (*Session, error) {
    data, err := sm.cache.Get(sessionID)
    if err != nil {
        return nil, err
    }

    var session Session
    err = json.Unmarshal(data, &session)
    if err != nil {
        return nil, err
    }

    return &session, nil
}
```

## 7. 주요 팁
- 키 길이 제한
- 값 크기 제한
- 만료 시간 관리
- 연결 풀링
- 에러 처리
- 모니터링
- 로깅
- 백업 전략
- 장애 복구
- 확장성 고려 