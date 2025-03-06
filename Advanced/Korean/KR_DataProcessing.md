# Go 데이터 처리

## 1. CSV 처리

```go
package main

import (
    "encoding/csv"
    "os"
    "log"
)

// CSV 파일 읽기
func ReadCSV(filename string) [][]string {
    file, err := os.Open(filename)
    if err != nil {
        log.Fatal(err)
    }
    defer file.Close()

    reader := csv.NewReader(file)
    records, err := reader.ReadAll()
    if err != nil {
        log.Fatal(err)
    }

    return records
}

// CSV 파일 쓰기
func WriteCSV(filename string, data [][]string) error {
    file, err := os.Create(filename)
    if err != nil {
        return err
    }
    defer file.Close()

    writer := csv.NewWriter(file)
    defer writer.Flush()

    for _, record := range data {
        if err := writer.Write(record); err != nil {
            return err
        }
    }
    return nil
}
```

## 2. JSON 처리

```go
package main

import (
    "encoding/json"
    "io/ioutil"
)

type DataRecord struct {
    ID      int     `json:"id"`
    Name    string  `json:"name"`
    Value   float64 `json:"value"`
}

// JSON 파일 읽기
func ReadJSON(filename string) ([]DataRecord, error) {
    data, err := ioutil.ReadFile(filename)
    if err != nil {
        return nil, err
    }

    var records []DataRecord
    if err := json.Unmarshal(data, &records); err != nil {
        return nil, err
    }

    return records, nil
}

// JSON 파일 쓰기
func WriteJSON(filename string, records []DataRecord) error {
    data, err := json.MarshalIndent(records, "", "    ")
    if err != nil {
        return err
    }

    return ioutil.WriteFile(filename, data, 0644)
}
```

## 3. 데이터 변환 및 필터링

```go
package main

import (
    "sort"
    "strings"
)

// 데이터 필터링
func FilterData(records []DataRecord, predicate func(DataRecord) bool) []DataRecord {
    var filtered []DataRecord
    for _, record := range records {
        if predicate(record) {
            filtered = append(filtered, record)
        }
    }
    return filtered
}

// 데이터 정렬
func SortData(records []DataRecord) {
    sort.Slice(records, func(i, j int) bool {
        return records[i].Value < records[j].Value
    })
}

// 데이터 그룹화
func GroupData(records []DataRecord) map[string][]DataRecord {
    groups := make(map[string][]DataRecord)
    for _, record := range records {
        key := strings.ToLower(record.Name)
        groups[key] = append(groups[key], record)
    }
    return groups
}
```

## 4. 병렬 처리

```go
package main

import (
    "sync"
)

// 병렬 데이터 처리
func ProcessDataParallel(records []DataRecord, processor func(DataRecord) DataRecord) []DataRecord {
    results := make([]DataRecord, len(records))
    var wg sync.WaitGroup
    
    for i, record := range records {
        wg.Add(1)
        go func(i int, record DataRecord) {
            defer wg.Done()
            results[i] = processor(record)
        }(i, record)
    }
    
    wg.Wait()
    return results
}

// 청크 단위 처리
func ProcessInChunks(records []DataRecord, chunkSize int, processor func([]DataRecord) []DataRecord) []DataRecord {
    var results []DataRecord
    for i := 0; i < len(records); i += chunkSize {
        end := i + chunkSize
        if end > len(records) {
            end = len(records)
        }
        
        chunk := records[i:end]
        processed := processor(chunk)
        results = append(results, processed...)
    }
    return results
}
```

## 5. 실용적인 예제

### 데이터 파이프라인
```go
type DataPipeline struct {
    filters  []func(DataRecord) bool
    mappers  []func(DataRecord) DataRecord
    reducers []func([]DataRecord) DataRecord
}

func NewDataPipeline() *DataPipeline {
    return &DataPipeline{}
}

func (p *DataPipeline) Filter(f func(DataRecord) bool) *DataPipeline {
    p.filters = append(p.filters, f)
    return p
}

func (p *DataPipeline) Map(m func(DataRecord) DataRecord) *DataPipeline {
    p.mappers = append(p.mappers, m)
    return p
}

func (p *DataPipeline) Reduce(r func([]DataRecord) DataRecord) *DataPipeline {
    p.reducers = append(p.reducers, r)
    return p
}

func (p *DataPipeline) Execute(data []DataRecord) []DataRecord {
    // 필터 적용
    filtered := data
    for _, filter := range p.filters {
        filtered = FilterData(filtered, filter)
    }
    
    // 매퍼 적용
    mapped := filtered
    for _, mapper := range p.mappers {
        mapped = ProcessDataParallel(mapped, mapper)
    }
    
    // 리듀서 적용
    result := mapped
    for _, reducer := range p.reducers {
        result = []DataRecord{reducer(result)}
    }
    
    return result
}
```

## 6. 주요 팁
- 메모리 효율성 고려
- 에러 처리 철저
- 고루틴 적절히 활용
- 데이터 유효성 검증
- 타입 안정성 확보
- 캐싱 전략 수립
- 로깅 구현
- 벤치마크 테스트
- 코드 재사용성
- 확장성 고려
