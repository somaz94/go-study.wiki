
### 📌 Go 테스트 프로그래밍 가이드

---

## **1️⃣ 테스트 프로그래밍**
Go에서 **테스트 코드**를 작성하고 실행하는 방법을 알아봅시다.  
✅ **Go의 내장 테스트 프레임워크를 사용하여 단위 테스트, 벤치마크 테스트, 예제 코드를 작성할 수 있습니다.**  

```go
package calculator

import (
    "errors"
    "fmt"
    "math"
    "testing"
    "time"
)

// Calculator 패키지의 주요 함수들

// Add - 두 수를 더하는 함수
func Add(a, b int) int {
    return a + b
}

// Subtract - 두 수를 빼는 함수
func Subtract(a, b int) int {
    return a - b
}

// Multiply - 두 수를 곱하는 함수
func Multiply(a, b int) int {
    return a * b
}

// Divide - 두 수를 나누는 함수
func Divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("0으로 나눌 수 없습니다")
    }
    return a / b, nil
}

// 제곱근 계산 함수
func Sqrt(x float64) (float64, error) {
    if x < 0 {
        return 0, errors.New("음수의 제곱근은 계산할 수 없습니다")
    }
    return math.Sqrt(x), nil
}

// 1. 기본 단위 테스트
func TestAdd(t *testing.T) {
    // 테스트 케이스 정의
    testCases := []struct {
        a, b     int
        expected int
    }{
        {1, 2, 3},
        {-1, 1, 0},
        {0, 0, 0},
        {-5, -7, -12},
    }

    // 각 테스트 케이스 실행
    for _, tc := range testCases {
        t.Run(fmt.Sprintf("%d+%d=%d", tc.a, tc.b, tc.expected), func(t *testing.T) {
            result := Add(tc.a, tc.b)
            if result != tc.expected {
                t.Errorf("Add(%d, %d) = %d; 기대값: %d", tc.a, tc.b, result, tc.expected)
            }
        })
    }
}

// 2. 오류 테스트
func TestDivide(t *testing.T) {
    // 정상 케이스
    result, err := Divide(10, 2)
    if err != nil {
        t.Errorf("Divide(10, 2) 실행 중 예상치 못한 오류 발생: %v", err)
    }
    if result != 5 {
        t.Errorf("Divide(10, 2) = %d; 기대값: 5", result)
    }

    // 오류 케이스
    _, err = Divide(10, 0)
    if err == nil {
        t.Error("Divide(10, 0)는 오류를 반환해야 합니다")
    }
}

// 3. 테이블 기반 테스트
func TestCalculator(t *testing.T) {
    // 테스트 케이스 테이블
    testCases := []struct {
        name           string
        a, b           int
        expectedAdd    int
        expectedSub    int
        expectedMul    int
        expectedDiv    int
        expectedDivErr bool
    }{
        {"양수", 10, 5, 15, 5, 50, 2, false},
        {"음수 포함", -10, 5, -5, -15, -50, -2, false},
        {"0 포함", 10, 0, 10, 10, 0, 0, true},
    }

    for _, tc := range testCases {
        t.Run(tc.name, func(t *testing.T) {
            // Add 테스트
            if result := Add(tc.a, tc.b); result != tc.expectedAdd {
                t.Errorf("Add(%d, %d) = %d; 기대값: %d", tc.a, tc.b, result, tc.expectedAdd)
            }

            // Subtract 테스트
            if result := Subtract(tc.a, tc.b); result != tc.expectedSub {
                t.Errorf("Subtract(%d, %d) = %d; 기대값: %d", tc.a, tc.b, result, tc.expectedSub)
            }

            // Multiply 테스트
            if result := Multiply(tc.a, tc.b); result != tc.expectedMul {
                t.Errorf("Multiply(%d, %d) = %d; 기대값: %d", tc.a, tc.b, result, tc.expectedMul)
            }

            // Divide 테스트
            result, err := Divide(tc.a, tc.b)
            if tc.expectedDivErr {
                if err == nil {
                    t.Errorf("Divide(%d, %d)는 오류를 반환해야 합니다", tc.a, tc.b)
                }
            } else {
                if err != nil {
                    t.Errorf("Divide(%d, %d) 실행 중 예상치 못한 오류 발생: %v", tc.a, tc.b, err)
                }
                if result != tc.expectedDiv {
                    t.Errorf("Divide(%d, %d) = %d; 기대값: %d", tc.a, tc.b, result, tc.expectedDiv)
                }
            }
        })
    }
}

// 4. 벤치마크 테스트
func BenchmarkAdd(b *testing.B) {
    // b.N은 벤치마크 프레임워크가 결정
    for i := 0; i < b.N; i++ {
        Add(10, 20)
    }
}

func BenchmarkSqrt(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Sqrt(16)
    }
}

// 5. 병렬 테스트
func TestParallel(t *testing.T) {
    t.Run("group", func(t *testing.T) {
        for i := 0; i < 10; i++ {
            i := i // 각 고루틴에 대한 변수 캡처
            t.Run(fmt.Sprintf("parallel-%d", i), func(t *testing.T) {
                t.Parallel() // 이 테스트를 병렬로 실행
                time.Sleep(100 * time.Millisecond)
                result := Add(i, i)
                if result != i*2 {
                    t.Errorf("Add(%d, %d) = %d; 기대값: %d", i, i, result, i*2)
                }
            })
        }
    })
}

// 6. 예제 코드 (문서화 및 테스트 용도)
func ExampleAdd() {
    sum := Add(1, 2)
    fmt.Println(sum)
    // Output: 3
}

func ExampleDivide() {
    result, err := Divide(10, 2)
    if err != nil {
        fmt.Println("오류:", err)
        return
    }
    fmt.Println(result)
    // Output: 5
}

// 7. 설정 및 정리 함수
func TestMain(m *testing.M) {
    // 테스트 전 설정
    fmt.Println("테스트 시작 전 설정...")
    
    // 모든 테스트 실행
    exitCode := m.Run()
    
    // 테스트 후 정리
    fmt.Println("테스트 완료 후 정리...")
    
    // 종료 코드 반환
    // os.Exit(exitCode) // 실제로는 이 줄을 사용하지만, 예제에서는 생략
}

// 8. 모의 객체(Mock) 사용 예시
type DatabaseMock struct {
    SaveCalled bool
    SaveInput  int
}

func (m *DatabaseMock) Save(value int) error {
    m.SaveCalled = true
    m.SaveInput = value
    return nil
}

func ProcessAndSave(db interface{ Save(int) error }, value int) error {
    result := Add(value, 10)
    return db.Save(result)
}

func TestProcessAndSave(t *testing.T) {
    // 모의 객체 생성
    mock := &DatabaseMock{}
    
    // 테스트 대상 함수 호출
    err := ProcessAndSave(mock, 5)
    
    // 검증
    if err != nil {
        t.Errorf("예상치 못한 오류: %v", err)
    }
    if !mock.SaveCalled {
        t.Error("Save 메서드가 호출되지 않았습니다")
    }
    if mock.SaveInput != 15 {
        t.Errorf("잘못된 값이 저장됨. 받은 값: %d, 기대값: 15", mock.SaveInput)
    }
}
```

✅ **Tip:**
- 테스트 파일은 `*_test.go` 형식으로 이름을 지정합니다.
- 테스트 함수는 `Test` 접두사로 시작해야 합니다 (예: `TestAdd`).
- 벤치마크 함수는 `Benchmark` 접두사로 시작합니다 (예: `BenchmarkAdd`).
- 예제 함수는 `Example` 접두사로 시작합니다 (예: `ExampleAdd`).
- `go test` 명령으로 테스트를 실행합니다.
- `go test -v` 옵션으로 상세한 테스트 결과를 볼 수 있습니다.
- `go test -cover` 옵션으로 코드 커버리지를 확인할 수 있습니다.
- `go test -bench=.` 옵션으로 벤치마크 테스트를 실행합니다.
- `t.Run()`을 사용하여 하위 테스트를 그룹화할 수 있습니다.
- `t.Parallel()`을 사용하여 테스트를 병렬로 실행할 수 있습니다.
- 테이블 기반 테스트를 쓰면 여러 테스트 케이스를 효율적으로 관리할 수 있습니다.
- `TestMain(m *testing.M)`을 사용하여 테스트 전후 설정 및 정리 작업을 수행할 수 있습니다.
- 모의 객체(Mock)로 외부 의존성을 대체해 테스트할 수 있습니다.
- `httptest` 패키지를 사용하여 HTTP 핸들러를 테스트할 수 있습니다.
- `testify` 같은 서드파티 라이브러리를 사용하면 더 풍부한 테스트 기능을 활용할 수 있습니다.
