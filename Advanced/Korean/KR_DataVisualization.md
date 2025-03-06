# Go 데이터 시각화

## 1. 기본 설정

```go
package visualization

import (
    "gonum.org/v1/plot"
    "gonum.org/v1/plot/plotter"
    "gonum.org/v1/plot/vg"
    "image/color"
)

// 기본 플롯 설정
type PlotConfig struct {
    Title      string
    XLabel     string
    YLabel     string
    Width      float64
    Height     float64
    OutputPath string
}

func NewPlot(config PlotConfig) (*plot.Plot, error) {
    p := plot.New()
    
    p.Title.Text = config.Title
    p.X.Label.Text = config.XLabel
    p.Y.Label.Text = config.YLabel
    
    // 그리드 설정
    p.Add(plotter.NewGrid())
    
    return p, nil
}
```

## 2. 선 그래프

```go
// 선 그래프 생성
func CreateLineGraph(x, y []float64, config PlotConfig) error {
    p, err := NewPlot(config)
    if err != nil {
        return err
    }
    
    points := make(plotter.XYs, len(x))
    for i := range points {
        points[i].X = x[i]
        points[i].Y = y[i]
    }
    
    line, err := plotter.NewLine(points)
    if err != nil {
        return err
    }
    
    line.Color = color.RGBA{R: 255, B: 0, A: 255}
    p.Add(line)
    
    // 저장
    return p.Save(vg.Length(config.Width), vg.Length(config.Height), config.OutputPath)
}

// 다중 선 그래프
func CreateMultiLineGraph(data map[string]plotter.XYs, config PlotConfig) error {
    p, err := NewPlot(config)
    if err != nil {
        return err
    }
    
    colors := []color.RGBA{
        {R: 255, B: 0, A: 255},
        {G: 255, B: 0, A: 255},
        {B: 255, R: 0, A: 255},
    }
    
    i := 0
    for name, points := range data {
        line, err := plotter.NewLine(points)
        if err != nil {
            return err
        }
        
        line.Color = colors[i%len(colors)]
        p.Add(line)
        p.Legend.Add(name, line)
        i++
    }
    
    return p.Save(vg.Length(config.Width), vg.Length(config.Height), config.OutputPath)
}
```

## 3. 산점도

```go
// 산점도 생성
func CreateScatterPlot(x, y []float64, config PlotConfig) error {
    p, err := NewPlot(config)
    if err != nil {
        return err
    }
    
    points := make(plotter.XYs, len(x))
    for i := range points {
        points[i].X = x[i]
        points[i].Y = y[i]
    }
    
    scatter, err := plotter.NewScatter(points)
    if err != nil {
        return err
    }
    
    scatter.GlyphStyle.Color = color.RGBA{R: 255, B: 0, A: 255}
    scatter.GlyphStyle.Radius = vg.Points(3)
    
    p.Add(scatter)
    
    return p.Save(vg.Length(config.Width), vg.Length(config.Height), config.OutputPath)
}
```

## 4. 히스토그램

```go
// 히스토그램 생성
func CreateHistogram(data []float64, bins int, config PlotConfig) error {
    p, err := NewPlot(config)
    if err != nil {
        return err
    }
    
    hist, err := plotter.NewHist(plotter.Values(data), bins)
    if err != nil {
        return err
    }
    
    hist.FillColor = color.RGBA{R: 196, B: 128, A: 255}
    hist.LineStyle.Width = vg.Points(1)
    hist.LineStyle.Color = color.Black
    
    p.Add(hist)
    
    return p.Save(vg.Length(config.Width), vg.Length(config.Height), config.OutputPath)
}
```

## 5. 박스 플롯

```go
// 박스 플롯 생성
func CreateBoxPlot(data []float64, config PlotConfig) error {
    p, err := NewPlot(config)
    if err != nil {
        return err
    }
    
    box, err := plotter.NewBoxPlot(vg.Points(20), 0, plotter.Values(data))
    if err != nil {
        return err
    }
    
    p.Add(box)
    
    return p.Save(vg.Length(config.Width), vg.Length(config.Height), config.OutputPath)
}
```

## 6. 실용적인 예제

### 시계열 데이터 시각화
```go
type TimeSeriesPlotter struct {
    Data      []TimePoint
    Config    PlotConfig
}

type TimePoint struct {
    Time  float64
    Value float64
}

func (tp *TimeSeriesPlotter) Plot() error {
    p, err := NewPlot(tp.Config)
    if err != nil {
        return err
    }
    
    points := make(plotter.XYs, len(tp.Data))
    for i, point := range tp.Data {
        points[i].X = point.Time
        points[i].Y = point.Value
    }
    
    // 선 그래프
    line, err := plotter.NewLine(points)
    if err != nil {
        return err
    }
    line.Color = color.RGBA{R: 255, B: 0, A: 255}
    p.Add(line)
    
    // 산점도 추가
    scatter, err := plotter.NewScatter(points)
    if err != nil {
        return err
    }
    scatter.GlyphStyle.Color = color.RGBA{B: 255, A: 255}
    scatter.GlyphStyle.Radius = vg.Points(2)
    p.Add(scatter)
    
    return p.Save(vg.Length(tp.Config.Width), vg.Length(tp.Config.Height), tp.Config.OutputPath)
}
```

### 대화형 차트 생성
```go
type InteractivePlot struct {
    Data    [][]float64
    Labels  []string
    Config  PlotConfig
}

func (ip *InteractivePlot) CreateHTML() error {
    // HTML 템플릿 생성
    tmpl := `
    <!DOCTYPE html>
    <html>
    <head>
        <script src="https://cdn.plot.ly/plotly-latest.min.js"></script>
    </head>
    <body>
        <div id="chart"></div>
        <script>
            var data = {{.Data}};
            var layout = {
                title: '{{.Title}}',
                xaxis: {title: '{{.XLabel}}'},
                yaxis: {title: '{{.YLabel}}'}
            };
            Plotly.newPlot('chart', data, layout);
        </script>
    </body>
    </html>
    `
    
    // 데이터 변환 및 저장 로직
    // ...
    
    return nil
}
```

## 7. 주요 팁
- 적절한 차트 선택
- 색상 선택
- 레이블 명확성
- 크기 조정
- 인터랙티브 기능
- 성능 최적화
- 메모리 관리
- 에러 처리
- 재사용성
- 확장성 고려
