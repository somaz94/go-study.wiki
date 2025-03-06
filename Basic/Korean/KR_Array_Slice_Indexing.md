# Go 배열과 슬라이스 인덱싱

## 1. 인덱싱 기본

```go
// 배열 인덱싱
arr := [5]int{10, 20, 30, 40, 50}
fmt.Println(arr[2])    // 30 출력

// 슬라이스 인덱싱
slice := []int{10, 20, 30, 40, 50}
fmt.Println(slice[2])  // 30 출력
```

## 2. 배열과 슬라이스의 차이점

| 항목 | 배열(Array) | 슬라이스(Slice) |
|------|-------------|-----------------|
| 크기 | 고정됨 | 동적으로 변경 가능 |
| 길이 변경 | 불가능 | 가능 (append 사용) |
| 용량 변경 | 불가능 | 가능 |
| 참조 방식 | 값 자체 | 배열을 참조함 |
| 복사 방법 | 값 복사 | 참조값 복사 |

## 3. 배열 예제

```go
// 배열 선언과 초기화
arr1 := [5]int{1, 2, 3, 4, 5}
arr2 := [...]int{1, 2, 3, 4, 5} // 컴파일러가 크기 결정

// 배열 복사
arr3 := arr1 // 값 전체가 복사됨

// 다차원 배열
matrix := [3][4]int{
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12},
}
```

## 4. 슬라이스 예제

```go
// 슬라이스 선언과 초기화
slice1 := []int{1, 2, 3, 4, 5}
slice2 := make([]int, 5)    // 길이 5인 슬라이스
slice3 := make([]int, 5, 10) // 길이 5, 용량 10인 슬라이스

// 슬라이스 추가
slice1 = append(slice1, 6)   // 요소 추가

// 슬라이스 자르기
slice4 := slice1[1:4]        // 인덱스 1부터 3까지

// 슬라이스 복사
slice5 := slice1             // 참조가 복사됨
```

## 5. 주요 연산

```go
// 길이와 용량 확인
fmt.Println(len(arr1))    // 배열 길이
fmt.Println(len(slice1))  // 슬라이스 길이
fmt.Println(cap(slice1))  // 슬라이스 용량

// 슬라이스 확장
newSlice := append(slice1, 6, 7, 8)

// 슬라이스 복사
dest := make([]int, len(slice1))
copy(dest, slice1)
```

## 6. 실용적인 예제

```go
func main() {
    // 동적 크기 처리
    data := []int{}
    for i := 0; i < 10; i++ {
        data = append(data, i)
    }

    // 슬라이스 필터링
    evenNumbers := []int{}
    for _, num := range data {
        if num%2 == 0 {
            evenNumbers = append(evenNumbers, num)
        }
    }

    // 2차원 슬라이스
    grid := make([][]int, 3)
    for i := range grid {
        grid[i] = make([]int, 4)
    }
}
```

정리하면,
```go
arr[start:end] // start 포함, end 미포함
arr[:end] // 처음부터 end 미포함
arr[start:] // start부터 끝까지
arr[:] // 처음부터 끝까지
```

## 7. 주의사항
- 배열은 크기가 타입의 일부이므로 `[5]int`와 `[10]int`는 서로 다른 타입이다.
- 슬라이스를 함수에 전달할 때는 참조가 전달되므로 함수 내에서 수정하면 원본이 변경된다.
- 슬라이스의 용량을 초과하면 새로운 배열이 할당되고 데이터가 복사된다.
- 빈 슬라이스와 nil 슬라이스는 다르다 (`[]int{}` vs `[]int(nil)`).
