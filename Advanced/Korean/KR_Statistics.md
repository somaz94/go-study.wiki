# Go 통계 분석

## 1. 기본 통계 계산

```go
package statistics

import (
    "math"
    "sort"
)

// 기술 통계량 구조체
type DescriptiveStats struct {
    Mean     float64
    Median   float64
    Mode     float64
    Variance float64
    StdDev   float64
    Min      float64
    Max      float64
}

// 평균 계산
func Mean(data []float64) float64 {
    sum := 0.0
    for _, v := range data {
        sum += v
    }
    return sum / float64(len(data))
}

// 중앙값 계산
func Median(data []float64) float64 {
    sorted := make([]float64, len(data))
    copy(sorted, data)
    sort.Float64s(sorted)
    
    n := len(sorted)
    if n%2 == 0 {
        return (sorted[n/2-1] + sorted[n/2]) / 2
    }
    return sorted[n/2]
}

// 최빈값 계산
func Mode(data []float64) float64 {
    freq := make(map[float64]int)
    for _, v := range data {
        freq[v]++
    }
    
    maxFreq := 0
    mode := 0.0
    for val, count := range freq {
        if count > maxFreq {
            maxFreq = count
            mode = val
        }
    }
    return mode
}
```

## 2. 분산과 표준편차

```go
// 분산 계산
func Variance(data []float64) float64 {
    mean := Mean(data)
    sum := 0.0
    for _, v := range data {
        diff := v - mean
        sum += diff * diff
    }
    return sum / float64(len(data))
}

// 표준편차 계산
func StandardDeviation(data []float64) float64 {
    return math.Sqrt(Variance(data))
}

// 표준 점수 (Z-score) 계산
func ZScores(data []float64) []float64 {
    mean := Mean(data)
    stdDev := StandardDeviation(data)
    
    zScores := make([]float64, len(data))
    for i, v := range data {
        zScores[i] = (v - mean) / stdDev
    }
    return zScores
}
```

## 3. 상관관계 분석

```go
// 피어슨 상관계수 계산
func PearsonCorrelation(x, y []float64) float64 {
    if len(x) != len(y) {
        return math.NaN()
    }
    
    n := float64(len(x))
    meanX := Mean(x)
    meanY := Mean(y)
    
    var sumXY, sumX2, sumY2 float64
    for i := range x {
        dx := x[i] - meanX
        dy := y[i] - meanY
        sumXY += dx * dy
        sumX2 += dx * dx
        sumY2 += dy * dy
    }
    
    return sumXY / math.Sqrt(sumX2*sumY2)
}

// 공분산 계산
func Covariance(x, y []float64) float64 {
    if len(x) != len(y) {
        return math.NaN()
    }
    
    meanX := Mean(x)
    meanY := Mean(y)
    sum := 0.0
    
    for i := range x {
        sum += (x[i] - meanX) * (y[i] - meanY)
    }
    
    return sum / float64(len(x))
}
```

## 4. 확률 분포

```go
// 정규분포 확률밀도함수
func NormalPDF(x, mean, stdDev float64) float64 {
    z := (x - mean) / stdDev
    return math.Exp(-z*z/2) / (stdDev * math.Sqrt(2*math.Pi))
}

// 정규분포 누적분포함수
func NormalCDF(x, mean, stdDev float64) float64 {
    return 0.5 * (1 + math.Erf((x-mean)/(stdDev*math.Sqrt(2))))
}

// 이항분포 확률질량함수
func BinomialPMF(k, n int, p float64) float64 {
    if k < 0 || k > n {
        return 0
    }
    
    coef := Combination(n, k)
    return float64(coef) * math.Pow(p, float64(k)) * math.Pow(1-p, float64(n-k))
}
```

## 5. 가설 검정

```go
// T-검정 구조체
type TTest struct {
    Statistic float64
    PValue    float64
    DoF       int     // 자유도
}

// 단일표본 T-검정
func OneSampleTTest(data []float64, mu float64) TTest {
    n := float64(len(data))
    mean := Mean(data)
    stdDev := StandardDeviation(data)
    se := stdDev / math.Sqrt(n)
    
    t := (mean - mu) / se
    dof := len(data) - 1
    
    // p-value 계산 (양측 검정)
    pValue := 2 * (1 - StudentT(math.Abs(t), dof))
    
    return TTest{
        Statistic: t,
        PValue:    pValue,
        DoF:       dof,
    }
}

// 독립표본 T-검정
func TwoSampleTTest(data1, data2 []float64) TTest {
    n1 := float64(len(data1))
    n2 := float64(len(data2))
    
    mean1 := Mean(data1)
    mean2 := Mean(data2)
    
    var1 := Variance(data1)
    var2 := Variance(data2)
    
    // Welch's t-test
    se := math.Sqrt(var1/n1 + var2/n2)
    t := (mean1 - mean2) / se
    
    // Welch–Satterthwaite 자유도
    dof := int(math.Floor(math.Pow(var1/n1+var2/n2, 2) / 
        (math.Pow(var1/n1, 2)/(n1-1) + math.Pow(var2/n2, 2)/(n2-1))))
    
    // p-value 계산 (양측 검정)
    pValue := 2 * (1 - StudentT(math.Abs(t), dof))
    
    return TTest{
        Statistic: t,
        PValue:    pValue,
        DoF:       dof,
    }
}
```

## 6. 실용적인 예제

### 데이터 분석 파이프라인
```go
type DataAnalyzer struct {
    data []float64
    desc DescriptiveStats
}

func NewDataAnalyzer(data []float64) *DataAnalyzer {
    return &DataAnalyzer{
        data: data,
        desc: DescriptiveStats{},
    }
}

func (da *DataAnalyzer) Analyze() *DataAnalyzer {
    da.desc.Mean = Mean(da.data)
    da.desc.Median = Median(da.data)
    da.desc.Mode = Mode(da.data)
    da.desc.Variance = Variance(da.data)
    da.desc.StdDev = StandardDeviation(da.data)
    
    sorted := make([]float64, len(da.data))
    copy(sorted, da.data)
    sort.Float64s(sorted)
    da.desc.Min = sorted[0]
    da.desc.Max = sorted[len(sorted)-1]
    
    return da
}

func (da *DataAnalyzer) GetStats() DescriptiveStats {
    return da.desc
}
```

## 7. 주요 팁
- 수치 안정성 고려
- NaN 처리
- 메모리 효율성
- 병렬 처리 활용
- 정밀도 관리
- 에러 처리
- 단위 테스트
- 성능 최적화
- 재사용성
- 확장성
