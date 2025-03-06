# Go 머신러닝

## 1. 기본 구조

```go
package ml

import (
    "math"
    "math/rand"
)

// 데이터셋 구조체
type Dataset struct {
    Features [][]float64
    Labels   []float64
    NumRows  int
    NumCols  int
}

// 모델 인터페이스
type Model interface {
    Fit(dataset *Dataset) error
    Predict(features []float64) float64
    Save(path string) error
    Load(path string) error
}

// 데이터셋 생성
func NewDataset(features [][]float64, labels []float64) *Dataset {
    return &Dataset{
        Features: features,
        Labels:   labels,
        NumRows:  len(features),
        NumCols:  len(features[0]),
    }
}
```

## 2. 선형 회귀

```go
// 선형 회귀 모델
type LinearRegression struct {
    Weights    []float64
    Bias       float64
    LearningRate float64
    Epochs     int
}

func NewLinearRegression(learningRate float64, epochs int) *LinearRegression {
    return &LinearRegression{
        LearningRate: learningRate,
        Epochs:       epochs,
    }
}

func (lr *LinearRegression) Fit(dataset *Dataset) error {
    // 가중치 초기화
    lr.Weights = make([]float64, dataset.NumCols)
    for i := range lr.Weights {
        lr.Weights[i] = rand.Float64()
    }
    lr.Bias = rand.Float64()
    
    // 경사 하강법
    for epoch := 0; epoch < lr.Epochs; epoch++ {
        for i := 0; i < dataset.NumRows; i++ {
            prediction := lr.predict(dataset.Features[i])
            error := prediction - dataset.Labels[i]
            
            // 가중치 업데이트
            for j := range lr.Weights {
                lr.Weights[j] -= lr.LearningRate * error * dataset.Features[i][j]
            }
            lr.Bias -= lr.LearningRate * error
        }
    }
    return nil
}

func (lr *LinearRegression) predict(features []float64) float64 {
    sum := lr.Bias
    for i := range features {
        sum += features[i] * lr.Weights[i]
    }
    return sum
}
```

## 3. 로지스틱 회귀

```go
// 로지스틱 회귀 모델
type LogisticRegression struct {
    Weights    []float64
    Bias       float64
    LearningRate float64
    Epochs     int
}

func sigmoid(x float64) float64 {
    return 1.0 / (1.0 + math.Exp(-x))
}

func (lr *LogisticRegression) Fit(dataset *Dataset) error {
    // 가중치 초기화
    lr.Weights = make([]float64, dataset.NumCols)
    for i := range lr.Weights {
        lr.Weights[i] = rand.Float64()
    }
    lr.Bias = rand.Float64()
    
    // 경사 하강법
    for epoch := 0; epoch < lr.Epochs; epoch++ {
        for i := 0; i < dataset.NumRows; i++ {
            prediction := sigmoid(lr.predict(dataset.Features[i]))
            error := prediction - dataset.Labels[i]
            
            // 가중치 업데이트
            for j := range lr.Weights {
                lr.Weights[j] -= lr.LearningRate * error * dataset.Features[i][j]
            }
            lr.Bias -= lr.LearningRate * error
        }
    }
    return nil
}
```

## 4. K-평균 군집화

```go
// K-평균 군집화 모델
type KMeans struct {
    K        int
    Centroids [][]float64
    MaxIter  int
}

func (km *KMeans) Fit(dataset *Dataset) error {
    // 중심점 초기화
    km.initializeCentroids(dataset)
    
    for iter := 0; iter < km.MaxIter; iter++ {
        // 클러스터 할당
        clusters := make([][]int, km.K)
        for i := 0; i < dataset.NumRows; i++ {
            cluster := km.assignToCluster(dataset.Features[i])
            clusters[cluster] = append(clusters[cluster], i)
        }
        
        // 중심점 업데이트
        if !km.updateCentroids(dataset, clusters) {
            break
        }
    }
    return nil
}

func (km *KMeans) initializeCentroids(dataset *Dataset) {
    km.Centroids = make([][]float64, km.K)
    for i := 0; i < km.K; i++ {
        km.Centroids[i] = dataset.Features[rand.Intn(dataset.NumRows)]
    }
}

func (km *KMeans) assignToCluster(point []float64) int {
    minDist := math.Inf(1)
    var cluster int
    
    for i := 0; i < km.K; i++ {
        dist := euclideanDistance(point, km.Centroids[i])
        if dist < minDist {
            minDist = dist
            cluster = i
        }
    }
    return cluster
}
```

## 5. 모델 평가

```go
// 평가 메트릭스
type Metrics struct {
    MSE      float64
    RMSE     float64
    MAE      float64
    R2Score  float64
}

// 회귀 모델 평가
func EvaluateRegression(actual, predicted []float64) Metrics {
    var metrics Metrics
    n := float64(len(actual))
    
    // MSE 계산
    var sumSquaredError float64
    for i := range actual {
        diff := predicted[i] - actual[i]
        sumSquaredError += diff * diff
    }
    metrics.MSE = sumSquaredError / n
    metrics.RMSE = math.Sqrt(metrics.MSE)
    
    // MAE 계산
    var sumAbsError float64
    for i := range actual {
        sumAbsError += math.Abs(predicted[i] - actual[i])
    }
    metrics.MAE = sumAbsError / n
    
    // R2 Score 계산
    meanActual := mean(actual)
    var totalSS, residualSS float64
    for i := range actual {
        totalSS += math.Pow(actual[i] - meanActual, 2)
        residualSS += math.Pow(actual[i] - predicted[i], 2)
    }
    metrics.R2Score = 1 - (residualSS / totalSS)
    
    return metrics
}
```

## 6. 실용적인 예제

### 데이터 전처리 파이프라인
```go
type Preprocessor struct {
    Scalers map[int]*StandardScaler
}

type StandardScaler struct {
    Mean   float64
    StdDev float64
}

func (p *Preprocessor) Fit(data [][]float64) {
    p.Scalers = make(map[int]*StandardScaler)
    
    for col := range data[0] {
        values := getColumn(data, col)
        scaler := &StandardScaler{
            Mean:   mean(values),
            StdDev: standardDeviation(values),
        }
        p.Scalers[col] = scaler
    }
}

func (p *Preprocessor) Transform(data [][]float64) [][]float64 {
    result := make([][]float64, len(data))
    for i := range data {
        result[i] = make([]float64, len(data[i]))
        for j := range data[i] {
            scaler := p.Scalers[j]
            result[i][j] = (data[i][j] - scaler.Mean) / scaler.StdDev
        }
    }
    return result
}
```

## 7. 주요 팁
- 데이터 전처리 중요성
- 하이퍼파라미터 튜닝
- 교차 검증 활용
- 과적합 방지
- 모델 저장/로드
- 성능 최적화
- 메모리 관리
- 병렬 처리
- 에러 처리
- 확장성 고려
