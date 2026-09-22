# Go 시간과 날짜 처리 정리

---

## **1️⃣ 시간 생성 및 표현**  
Go에서는 `time` 패키지를 사용하여 시간과 날짜를 처리한다.

```go
import (
    "fmt"
    "time"
)

// 현재 시간 가져오기
now := time.Now()
fmt.Println("현재 시간:", now)  // 2023-02-26 18:30:45.123456789 +0900 KST

// 특정 시간 생성
t1 := time.Date(2023, time.February, 26, 15, 30, 0, 0, time.Local)
fmt.Println("지정 시간:", t1)  // 2023-02-26 15:30:00 +0900 KST

// 시간 구성요소 접근
fmt.Println("연도:", now.Year())
fmt.Println("월:", now.Month())
fmt.Println("일:", now.Day())
fmt.Println("시:", now.Hour())
fmt.Println("분:", now.Minute())
fmt.Println("초:", now.Second())
fmt.Println("나노초:", now.Nanosecond())
fmt.Println("요일:", now.Weekday())

// Unix 타임스탬프
unixTime := now.Unix()  // 초 단위
unixNano := now.UnixNano()  // 나노초 단위
fmt.Println("Unix 시간(초):", unixTime)
fmt.Println("Unix 시간(나노초):", unixNano)

// 타임스탬프에서 시간 생성
timeFromUnix := time.Unix(unixTime, 0)
fmt.Println("Unix 시간으로부터:", timeFromUnix)
```

✅ **Tip:** 
- `time.Now()`는 현재 시간을 반환한다.
- `time.Date()`로 특정 시간을 생성할 수 있다.
- 월은 `time.January`, `time.February` 등의 상수를 사용한다.
- 시간대는 `time.Local`, `time.UTC` 등을 사용한다.

---

## **2️⃣ 시간 포맷팅**  
Go는 독특한 시간 포맷팅 방식을 사용한다.

```go
now := time.Now()

// Go의 시간 포맷 레이아웃은 2006-01-02 15:04:05 기준 시간을 사용
fmt.Println(now.Format("2006-01-02 15:04:05"))  // 2023-02-26 18:30:45
fmt.Println(now.Format("2006년 01월 02일"))       // 2023년 02월 26일
fmt.Println(now.Format("15시 04분 05초"))         // 18시 30분 45초
fmt.Println(now.Format("2006.01.02 15:04"))     // 2023.02.26 18:30
fmt.Println(now.Format("January 2, 2006"))      // February 26, 2023
fmt.Println(now.Format("Jan 2, 2006"))          // Feb 26, 2023
fmt.Println(now.Format("Monday"))               // Sunday

// 표준 시간 포맷
fmt.Println(now.Format(time.RFC3339))      // 2023-02-26T18:30:45+09:00
fmt.Println(now.Format(time.RFC1123))      // Sun, 26 Feb 2023 18:30:45 KST
fmt.Println(now.Format(time.Kitchen))      // 6:30PM
fmt.Println(now.Format(time.Stamp))        // Feb 26 18:30:45

// 문자열에서 시간 파싱
t, err := time.Parse("2006-01-02", "2023-02-26")
if err == nil {
    fmt.Println("파싱된 시간:", t)  // 2023-02-26 00:00:00 +0000 UTC
}

// 시간대 지정하여 파싱
loc, _ := time.LoadLocation("Asia/Seoul")
t, err = time.ParseInLocation("2006-01-02 15:04:05", "2023-02-26 18:30:45", loc)
if err == nil {
    fmt.Println("서울 시간:", t)  // 2023-02-26 18:30:45 +0900 KST
}
```

✅ **Tip:** 
- Go의 시간 포맷팅은 2006년 1월 2일(월요일) 15시 4분 5초를 기준으로 한다.
- 이 기준 시간은 1, 2, 3, 4, 5, 6, 7로 기억하기 쉽다 (2006-01-02 15:04:05).
- `time.Parse`는 기본적으로 UTC 시간대를 사용하므로, 로컬 시간대를 사용하려면 `time.ParseInLocation`을 사용한다.

---

## **3️⃣ 시간 연산**  
시간 간의 덧셈, 뺄셈, 비교 등의 연산을 수행할 수 있다.

```go
now := time.Now()

// 시간 더하기
future := now.Add(24 * time.Hour)  // 1일 후
fmt.Println("내일:", future)

// 시간 빼기
past := now.Add(-72 * time.Hour)  // 3일 전
fmt.Println("3일 전:", past)

// 특정 기간 더하기
future = now.AddDate(1, 2, 3)  // 1년 2개월 3일 후
fmt.Println("1년 2개월 3일 후:", future)

// 시간 차이 계산
birthday := time.Date(1990, time.January, 1, 0, 0, 0, 0, time.Local)
duration := now.Sub(birthday)
fmt.Printf("태어난 지 %.1f일 지남\n", duration.Hours()/24)

// 시간 비교
t1 := time.Date(2023, time.February, 26, 0, 0, 0, 0, time.Local)
t2 := time.Date(2023, time.February, 27, 0, 0, 0, 0, time.Local)

fmt.Println("t1 이전?", t1.Before(t2))  // true
fmt.Println("t1 이후?", t1.After(t2))   // false
fmt.Println("같은 시간?", t1.Equal(t2))  // false

// 시간 반올림
rounded := now.Round(time.Hour)  // 가장 가까운 시간으로 반올림
fmt.Println("반올림:", rounded)

truncated := now.Truncate(time.Hour)  // 시간 단위로 내림
fmt.Println("내림:", truncated)
```

✅ **Tip:** 
- `Add`는 시간 간격(Duration)을 더하거나 뺀다.
- `AddDate`는 년, 월, 일 단위로 더하거나 뺀다.
- `Sub`는 두 시간 사이의 간격을 계산한다.
- `Before`, `After`, `Equal`로 시간을 비교할 수 있다.

---

## **4️⃣ 시간 간격(Duration)**  
`time.Duration`은 시간 간격을 나타내는 타입이다.

```go
// 시간 간격 생성
d1 := 5 * time.Second
d2 := 2*time.Minute + 30*time.Second
d3 := 1*time.Hour + 30*time.Minute

fmt.Println(d1)  // 5s
fmt.Println(d2)  // 2m30s
fmt.Println(d3)  // 1h30m0s

// 시간 간격 연산
sum := d1 + d2
diff := d3 - d2
fmt.Println("합:", sum)    // 2m35s
fmt.Println("차:", diff)   // 1h27m30s

// 시간 간격 구성요소
seconds := d3.Seconds()  // 초 단위 (float64)
minutes := d3.Minutes()  // 분 단위 (float64)
hours := d3.Hours()      // 시간 단위 (float64)

fmt.Printf("%.0f초, %.1f분, %.2f시간\n", seconds, minutes, hours)
// 5400초, 90.0분, 1.50시간

// 문자열에서 시간 간격 파싱
d, err := time.ParseDuration("4h30m")
if err == nil {
    fmt.Println("파싱된 시간 간격:", d)  // 4h30m0s
    fmt.Println("시간으로:", d.Hours())  // 4.5
}

// 시간 간격 반올림
fmt.Println(d.Round(time.Hour))        // 5h0m0s
fmt.Println(d.Truncate(time.Hour))     // 4h0m0s
```

✅ **Tip:** 
- `time.Duration`은 나노초 단위의 정수(int64)로 저장된다.
- 시간 단위 상수: `time.Nanosecond`, `time.Microsecond`, `time.Millisecond`, `time.Second`, `time.Minute`, `time.Hour`
- `time.ParseDuration`으로 문자열에서 시간 간격을 파싱할 수 있다.

---

## **5️⃣ 타이머와 티커**  
일정 시간 후에 작업을 수행하거나 주기적으로 작업을 수행할 수 있다.

```go
import (
    "fmt"
    "time"
)

func main() {
    // 타이머: 일정 시간 후 한 번 실행
    timer := time.NewTimer(2 * time.Second)
    fmt.Println("타이머 시작:", time.Now())
    
    // 타이머 채널에서 값 수신 (2초 후)
    t := <-timer.C
    fmt.Println("타이머 완료:", t)
    
    // time.After: 간단한 타이머 채널
    fmt.Println("After 시작:", time.Now())
    <-time.After(1 * time.Second)
    fmt.Println("1초 경과:", time.Now())
    
    // 티커: 주기적으로 실행
    ticker := time.NewTicker(500 * time.Millisecond)
    done := make(chan bool)
    
    go func() {
        for {
            select {
            case t := <-ticker.C:
                fmt.Println("틱:", t)
            case <-done:
                return
            }
        }
    }()
    
    // 3초 후 티커 중지
    time.Sleep(3 * time.Second)
    ticker.Stop()
    done <- true
    fmt.Println("티커 중지")
    
    // time.Sleep: 간단한 일시 정지
    fmt.Println("잠자기 시작:", time.Now())
    time.Sleep(1 * time.Second)
    fmt.Println("1초 후 깨어남:", time.Now())
}
```

✅ **Tip:** 
- `time.NewTimer`는 지정된 시간 후에 채널에 현재 시간을 보낸다.
- `time.After`는 지정된 시간 후에 현재 시간을 보내는 채널을 반환한다.
- `time.NewTicker`는 주기적으로 채널에 현재 시간을 보낸다.
- `time.Sleep`은 지정된 시간 동안 현재 고루틴을 일시 중지한다.

---

## **6️⃣ 시간대 처리**  
Go에서 시간대(Timezone)를 처리하는 방법을 알아보자.

```go
import (
    "fmt"
    "time"
)

func main() {
    // 현재 로컬 시간
    now := time.Now()
    fmt.Println("로컬 시간:", now)
    
    // UTC 시간
    utc := now.UTC()
    fmt.Println("UTC 시간:", utc)
    
    // 시간대 로드
    loc, err := time.LoadLocation("America/New_York")
    if err != nil {
        fmt.Println("시간대 로드 오류:", err)
        return
    }
    
    // 특정 시간대의 시간
    nyTime := now.In(loc)
    fmt.Println("뉴욕 시간:", nyTime)
    
    // 다양한 시간대 비교
    locations := []string{
        "Asia/Seoul",
        "America/New_York",
        "Europe/London",
        "Australia/Sydney",
    }
    
    for _, locName := range locations {
        loc, err := time.LoadLocation(locName)
        if err != nil {
            fmt.Printf("%s: 로드 오류\n", locName)
            continue
        }
        
        timeInLoc := now.In(loc)
        fmt.Printf("%s: %s\n", locName, timeInLoc.Format("2006-01-02 15:04:05 -0700 MST"))
    }
    
    // 시간대 이름과 오프셋
    name, offset := now.Zone()
    fmt.Printf("시간대: %s, UTC 오프셋: %d초\n", name, offset)
}
```

✅ **Tip:** 
- `time.LoadLocation`으로 IANA 시간대 데이터베이스의 시간대를 로드할 수 있다.
- `In` 메서드로 시간을 다른 시간대로 변환할 수 있다.
- `Zone` 메서드는 시간대 이름과 UTC로부터의 오프셋(초)을 반환한다.
- 시간대 이름은 "Asia/Seoul", "America/New_York" 등의 형식을 사용한다.

---

## **7️⃣ 날짜 계산**  
날짜 관련 계산을 수행하는 방법을 알아보자.

```go
import (
    "fmt"
    "time"
)

func main() {
    now := time.Now()
    
    // 월의 첫날과 마지막 날
    firstDay := time.Date(now.Year(), now.Month(), 1, 0, 0, 0, 0, now.Location())
    lastDay := firstDay.AddDate(0, 1, -1)
    
    fmt.Printf("이번 달 첫날: %s\n", firstDay.Format("2006-01-02"))
    fmt.Printf("이번 달 마지막 날: %s\n", lastDay.Format("2006-01-02"))
    fmt.Printf("이번 달 일수: %d일\n", lastDay.Day())
    
    // 요일 계산
    weekday := now.Weekday()
    fmt.Printf("오늘은 %s입니다.\n", weekday)
    
    // 주의 첫날 (일요일)
    daysToSunday := int(weekday)
    sunday := now.AddDate(0, 0, -daysToSunday)
    fmt.Printf("이번 주 일요일: %s\n", sunday.Format("2006-01-02"))
    
    // 주의 마지막 날 (토요일)
    daysToSaturday := 6 - int(weekday)
    saturday := now.AddDate(0, 0, daysToSaturday)
    fmt.Printf("이번 주 토요일: %s\n", saturday.Format("2006-01-02"))
    
    // 분기 계산
    quarter := (int(now.Month()) - 1) / 3 + 1
    fmt.Printf("현재 %d분기입니다.\n", quarter)
    
    // 윤년 확인
    year := now.Year()
    isLeapYear := year%4 == 0 && (year%100 != 0 || year%400 == 0)
    fmt.Printf("%d년은 윤년인가요? %t\n", year, isLeapYear)
    
    // 두 날짜 사이의 일수
    birthday := time.Date(1990, time.January, 1, 0, 0, 0, 0, time.Local)
    days := int(now.Sub(birthday).Hours() / 24)
    fmt.Printf("태어난 지 %d일 지났습니다.\n", days)
    
    // 나이 계산
    age := now.Year() - birthday.Year()
    if now.YearDay() < birthday.YearDay() {
        age--
    }
    fmt.Printf("만 나이는 %d세입니다.\n", age)
}
```

✅ **Tip:** 
- 월의 첫날은 해당 월의 1일로 설정하면 된다.
- 월의 마지막 날은 다음 달 1일에서 하루를 빼면 된다.
- 요일은 `time.Weekday` 타입으로 반환되며, 일요일(0)부터 토요일(6)까지의 값을 갖는다.
- 윤년은 4로 나누어 떨어지고 100으로 나누어 떨어지지 않거나, 400으로 나누어 떨어지는 해이다.

---

## **8️⃣ 시간 측정**  
코드 실행 시간을 측정하는 방법을 알아보자.

```go
import (
    "fmt"
    "time"
)

func main() {
    // 단순 시간 측정
    start := time.Now()
    
    // 시간이 걸리는 작업 시뮬레이션
    time.Sleep(100 * time.Millisecond)
    
    elapsed := time.Since(start)
    fmt.Printf("실행 시간: %v\n", elapsed)
    
    // 함수 실행 시간 측정
    result := timeTrack(slowFunction)
    fmt.Println("함수 결과:", result)
    
    // 여러 작업 시간 비교
    benchmarkFunctions()
}

// 시간이 걸리는 함수
func slowFunction() int {
    time.Sleep(200 * time.Millisecond)
    return 42
}

// 함수 실행 시간 측정 헬퍼
func timeTrack(fn func() int) int {
    start := time.Now()
    result := fn()
    elapsed := time.Since(start)
    fmt.Printf("함수 실행 시간: %v\n", elapsed)
    return result
}

// 여러 함수의 성능 비교
func benchmarkFunctions() {
    // 벤치마크 함수 정의
    funcs := map[string]func(){
        "함수1": func() { time.Sleep(50 * time.Millisecond) },
        "함수2": func() { time.Sleep(30 * time.Millisecond) },
        "함수3": func() { time.Sleep(80 * time.Millisecond) },
    }
    
    // 각 함수 실행 시간 측정
    results := make(map[string]time.Duration)
    for name, fn := range funcs {
        start := time.Now()
        fn()
        results[name] = time.Since(start)
    }
    
    // 결과 출력
    fmt.Println("벤치마크 결과:")
    for name, duration := range results {
        fmt.Printf("- %s: %v\n", name, duration)
    }
}
```

✅ **Tip:** 
- `time.Now()`와 `time.Since()`를 사용하여 코드 실행 시간을 쉽게 측정할 수 있다.
- 벤치마크 테스트는 `testing` 패키지의 `Benchmark` 함수를 사용하는 것이 더 정확하다.
- 짧은 시간 측정 시 여러 번 반복하여 평균을 구하는 것이 더 정확한 결과를 얻을 수 있다.

---

## **9️⃣ 주기적인 작업 실행**  
일정 간격으로 작업을 실행하는 방법을 알아보자.

```go
import (
    "fmt"
    "time"
)

func main() {
    // 타이머: 일정 시간 후 한 번 실행
    timer := time.NewTimer(2 * time.Second)
    fmt.Println("타이머 시작:", time.Now().Format("15:04:05"))
    
    <-timer.C  // 타이머 채널에서 값을 받을 때까지 대기
    fmt.Println("타이머 완료:", time.Now().Format("15:04:05"))
    
    // 타이머 취소
    timer = time.NewTimer(10 * time.Second)
    go func() {
        <-timer.C
        fmt.Println("이 메시지는 출력되지 않습니다.")
    }()
    
    time.Sleep(1 * time.Second)
    stopped := timer.Stop()
    fmt.Println("타이머 취소 성공:", stopped)
    
    // time.After: 간단한 타이머
    fmt.Println("After 시작:", time.Now().Format("15:04:05"))
    <-time.After(2 * time.Second)
    fmt.Println("After 완료:", time.Now().Format("15:04:05"))
    
    // 티커: 일정 간격으로 반복 실행
    ticker := time.NewTicker(1 * time.Second)
    count := 0
    
    fmt.Println("티커 시작:", time.Now().Format("15:04:05"))
    for {
        <-ticker.C
        count++
        fmt.Printf("틱: %d (%s)\n", count, time.Now().Format("15:04:05"))
        
        if count >= 5 {
            ticker.Stop()
            break
        }
    }
    fmt.Println("티커 종료")
    
    // 고루틴과 함께 사용
    go periodicTask()
    time.Sleep(6 * time.Second)  // 메인 고루틴이 종료되지 않도록 대기
}

// 주기적인 작업 실행 함수
func periodicTask() {
    ticker := time.NewTicker(2 * time.Second)
    defer ticker.Stop()
    
    for {
        select {
        case t := <-ticker.C:
            fmt.Printf("주기적 작업 실행: %s\n", t.Format("15:04:05"))
        }
    }
}
```

✅ **Tip:** 
- `time.NewTimer`는 일정 시간 후 한 번 실행되는 타이머를 생성한다.
- `time.NewTicker`는 일정 간격으로 반복 실행되는 티커를 생성한다.
- `time.After`는 간단한 일회성 타이머로, 채널을 반환한다.
- 타이머와 티커는 사용 후 `Stop()`을 호출하여 리소스를 해제해야 한다.
- 주기적인 작업은 고루틴과 함께 사용하는 것이 일반적이다.

---

## **🔟 시간 관련 팁과 주의사항**  
시간 처리 시 알아두면 좋은 팁과 주의사항을 알아보자.

```go
import (
    "fmt"
    "time"
)

func main() {
    // 1. 시간 비교 시 Equal 사용
    t1 := time.Date(2023, 2, 26, 0, 0, 0, 0, time.UTC)
    t2 := time.Date(2023, 2, 26, 0, 0, 0, 0, time.UTC)
    
    fmt.Println("시간 동일:", t1.Equal(t2))  // true
    fmt.Println("시간 동일 (==):", t1 == t2)  // true (시간대가 같을 때)
    
    // 다른 시간대의 같은 시점
    t3 := time.Date(2023, 2, 26, 9, 0, 0, 0, time.FixedZone("KST", 9*60*60))
    fmt.Println("시간 동일:", t1.Equal(t3))  // true (시간대가 달라도 같은 시점)
    fmt.Println("시간 동일 (==):", t1 == t3)  // false (시간대가 다름)
    
    // 2. 시간 단위 상수
    fmt.Println("1초 =", time.Second)           // 1s
    fmt.Println("1분 =", time.Minute)           // 1m0s
    fmt.Println("1시간 =", time.Hour)           // 1h0m0s
    fmt.Println("1일 =", 24*time.Hour)          // 24h0m0s
    
    // 3. 시간 문자열 파싱 오류 처리
    timeStr := "2023-02-26 15:04:05"
    layout := "2006-01-02 15:04:05"
    
    parsedTime, err := time.Parse(layout, timeStr)
    if err != nil {
        fmt.Println("시간 파싱 오류:", err)
    } else {
        fmt.Println("파싱된 시간:", parsedTime)
    }
    
    // 4. 시간 반올림
    now := time.Now()
    
    // 가장 가까운 분으로 반올림
    roundedMin := now.Round(time.Minute)
    fmt.Println("분 반올림:", roundedMin.Format("15:04:05"))
    
    // 가장 가까운 시간으로 반올림
    roundedHour := now.Round(time.Hour)
    fmt.Println("시간 반올림:", roundedHour.Format("15:04:05"))
    
    // 내림 (버림)
    truncMin := now.Truncate(time.Minute)
    fmt.Println("분 버림:", truncMin.Format("15:04:05"))
    
    // 5. 시간 문자열 변환 시 주의사항
    t, _ := time.Parse("2006-01-02", "2023-02-26")
    fmt.Println("기본 시간대:", t)  // 2023-02-26 00:00:00 +0000 UTC
    
    // 로컬 시간대로 변환
    localTime := t.In(time.Local)
    fmt.Println("로컬 시간대:", localTime)
}
```

✅ **Tip:** 
- 시간 비교 시 `==` 연산자보다 `Equal()` 메서드를 사용하는 것이 안전하다.
- 시간 파싱 시 항상 에러를 확인하고 처리해야 한다.
- `Round()`는 가장 가까운 값으로 반올림, `Truncate()`는 내림(버림)을 수행한다.
- 시간 파싱 시 기본 시간대는 UTC이므로, 로컬 시각으로 해석하려면 `time.ParseInLocation`을 사용해야 한다.
- 시간 계산 시 `time` 패키지의 상수(`time.Second`, `time.Minute` 등)를 활용하자.
