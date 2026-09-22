### 📌 Go 로깅 프로그래밍 가이드

---

## **1️⃣ 로깅 프로그래밍**
Go에서 **로깅 기능**을 구현하는 방법을 알아봅시다.  
✅ **`log` 패키지를 사용하여 다양한 로깅 기능을 구현할 수 있습니다.**  

```go
package main

import (
    "fmt"
    "io"
    "log"
    "os"
    "path/filepath"
    "runtime"
    "time"
)

// 로그 레벨 상수 정의
const (
    LogLevelDebug = iota
    LogLevelInfo
    LogLevelWarning
    LogLevelError
    LogLevelFatal
)

// 커스텀 로거 구조체
type Logger struct {
    debugLogger   *log.Logger
    infoLogger    *log.Logger
    warningLogger *log.Logger
    errorLogger   *log.Logger
    fatalLogger   *log.Logger
    logLevel      int
}

func main() {
    // 1. 기본 로깅
    log.Println("기본 로거를 사용한 로깅")
    
    // 2. 로그 플래그 설정
    log.SetFlags(log.Ldate | log.Ltime | log.Lmicroseconds | log.Lshortfile)
    log.Println("플래그가 설정된 로깅")
    
    // 3. 파일 로깅
    logFile, err := setupFileLogging("application.log")
    if err != nil {
        log.Fatal("로그 파일 설정 실패:", err)
    }
    defer logFile.Close()
    log.Println("파일에 로깅됨")
    
    // 4. 멀티 타겟 로깅 (콘솔 + 파일)
    setupMultiTargetLogging("multi.log")
    log.Println("여러 대상에 로깅됨")
    
    // 5. 커스텀 로거 사용
    logger := NewLogger(LogLevelDebug)
    logger.Debug("디버그 메시지")
    logger.Info("정보 메시지")
    logger.Warning("경고 메시지")
    logger.Error("오류 메시지")
    // logger.Fatal("치명적 오류 메시지") // 프로그램 종료됨
    
    // 6. 로그 레벨 변경
    logger.SetLogLevel(LogLevelWarning)
    logger.Debug("이 메시지는 출력되지 않음") // 로그 레벨이 Warning 이상이므로 출력되지 않음
    logger.Warning("이 경고 메시지는 출력됨")
}

// 파일 로깅 설정
func setupFileLogging(filename string) (*os.File, error) {
    // 로그 디렉토리 생성
    logDir := "logs"
    if err := os.MkdirAll(logDir, 0755); err != nil {
        return nil, err
    }
    
    // 로그 파일 열기 (없으면 생성, 있으면 추가)
    logPath := filepath.Join(logDir, filename)
    logFile, err := os.OpenFile(logPath, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0666)
    if err != nil {
        return nil, err
    }
    
    // 로그 출력을 파일로 설정
    log.SetOutput(logFile)
    log.SetFlags(log.Ldate | log.Ltime | log.Lshortfile)
    log.SetPrefix("[APP] ")
    
    return logFile, nil
}

// 멀티 타겟 로깅 설정 (콘솔 + 파일)
func setupMultiTargetLogging(filename string) {
    logDir := "logs"
    if err := os.MkdirAll(logDir, 0755); err != nil {
        log.Fatal("로그 디렉토리 생성 실패:", err)
    }
    
    logPath := filepath.Join(logDir, filename)
    logFile, err := os.OpenFile(logPath, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0666)
    if err != nil {
        log.Fatal("로그 파일 열기 실패:", err)
    }
    
    // 파일과 표준 출력에 동시에 로깅하기 위한 MultiWriter 생성
    multiWriter := io.MultiWriter(os.Stdout, logFile)
    log.SetOutput(multiWriter)
    log.SetFlags(log.Ldate | log.Ltime | log.Lshortfile)
    log.SetPrefix("[MULTI] ")
}

// 새 로거 생성
func NewLogger(logLevel int) *Logger {
    // 로그 디렉토리 생성
    logDir := "logs"
    if err := os.MkdirAll(logDir, 0755); err != nil {
        log.Fatal("로그 디렉토리 생성 실패:", err)
    }
    
    // 로그 파일 열기
    now := time.Now().Format("2006-01-02")
    logFile, err := os.OpenFile(
        filepath.Join(logDir, fmt.Sprintf("%s.log", now)),
        os.O_CREATE|os.O_WRONLY|os.O_APPEND,
        0666,
    )
    if err != nil {
        log.Fatal("로그 파일 열기 실패:", err)
    }
    
    // 멀티 라이터 설정 (콘솔 + 파일)
    multiWriter := io.MultiWriter(os.Stdout, logFile)
    
    // 공통 플래그
    flags := log.Ldate | log.Ltime
    
    return &Logger{
        debugLogger:   log.New(multiWriter, "[DEBUG] ", flags),
        infoLogger:    log.New(multiWriter, "[INFO] ", flags),
        warningLogger: log.New(multiWriter, "[WARNING] ", flags),
        errorLogger:   log.New(multiWriter, "[ERROR] ", flags),
        fatalLogger:   log.New(multiWriter, "[FATAL] ", flags),
        logLevel:      logLevel,
    }
}

// 로그 레벨 설정
func (l *Logger) SetLogLevel(level int) {
    l.logLevel = level
}

// 디버그 로그
func (l *Logger) Debug(format string, v ...interface{}) {
    if l.logLevel <= LogLevelDebug {
        l.log(l.debugLogger, format, v...)
    }
}

// 정보 로그
func (l *Logger) Info(format string, v ...interface{}) {
    if l.logLevel <= LogLevelInfo {
        l.log(l.infoLogger, format, v...)
    }
}

// 경고 로그
func (l *Logger) Warning(format string, v ...interface{}) {
    if l.logLevel <= LogLevelWarning {
        l.log(l.warningLogger, format, v...)
    }
}

// 오류 로그
func (l *Logger) Error(format string, v ...interface{}) {
    if l.logLevel <= LogLevelError {
        l.log(l.errorLogger, format, v...)
    }
}

// 치명적 오류 로그 (프로그램 종료)
func (l *Logger) Fatal(format string, v ...interface{}) {
    if l.logLevel <= LogLevelFatal {
        l.log(l.fatalLogger, format, v...)
        os.Exit(1)
    }
}

// 로그 출력 헬퍼 함수
func (l *Logger) log(logger *log.Logger, format string, v ...interface{}) {
    // 호출자 정보 가져오기
    _, file, line, ok := runtime.Caller(2)
    if !ok {
        file = "???"
        line = 0
    }
    
    // 파일 경로에서 파일명만 추출
    _, fileName := filepath.Split(file)
    
    // 메시지 포맷팅
    var message string
    if len(v) == 0 {
        message = format
    } else {
        message = fmt.Sprintf(format, v...)
    }
    
    // 로그 출력 (파일명:라인 포함)
    logger.Printf("%s:%d: %s", fileName, line, message)
}
```

✅ **Tip:**
- 표준 `log` 패키지는 기본적인 로깅 기능을 제공합니다.
- `log.SetFlags()`로 로그 출력 형식을 설정할 수 있습니다.
- `log.SetPrefix()`로 로그 메시지 앞에 접두사를 추가할 수 있습니다.
- `log.SetOutput()`으로 로그 출력 대상을 변경할 수 있습니다.
- `io.MultiWriter`를 사용하면 여러 대상에 동시에 로그를 출력할 수 있습니다.
- 로그 레벨(Debug, Info, Warning, Error, Fatal)을 구현하여 상황에 맞게 로깅할 수 있습니다.
- 로그 파일은 주기적으로 로테이션하여 관리하는 것이 좋습니다.
- 프로덕션 환경에서는 구조화된 로깅을 위해 JSON 형식으로 로그를 출력하는 것이 유용합니다.
- 고성능 애플리케이션에서는 `zerolog`, `zap`, `logrus` 같은 서드파티 로깅 라이브러리를 고려하세요.
- 로그 메시지에는 항상 충분한 컨텍스트 정보를 포함하는 것이 좋습니다.
