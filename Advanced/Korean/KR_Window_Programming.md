
### 📌 Go Windows 서비스 프로그래밍 가이드

---

## **1️⃣ Windows 서비스 프로그래밍**
Go에서 **Windows 서비스**를 개발하는 방법을 알아보자.  
✅ **`golang.org/x/sys/windows/svc` 패키지를 사용하여 Windows 서비스를 구현할 수 있다.**  

```go
package main

import (
    "fmt"
    "io/ioutil"
    "log"
    "os"
    "path/filepath"
    "time"

    "golang.org/x/sys/windows/svc"
    "golang.org/x/sys/windows/svc/debug"
    "golang.org/x/sys/windows/svc/eventlog"
    "golang.org/x/sys/windows/svc/mgr"
)

const serviceName = "GoSampleService"

// 서비스 구조체 정의
type myService struct {
    stopChan chan bool
    logger   *log.Logger
}

// 로그 디렉토리 생성 및 로거 초기화
func setupLogger() (*log.Logger, error) {
    logDir := filepath.Join(os.Getenv("PROGRAMDATA"), "GoSampleService")
    err := os.MkdirAll(logDir, 0755)
    if err != nil {
        return nil, err
    }

    logFile, err := os.OpenFile(
        filepath.Join(logDir, "service.log"),
        os.O_CREATE|os.O_WRONLY|os.O_APPEND,
        0666,
    )
    if err != nil {
        return nil, err
    }

    return log.New(logFile, "[GoService] ", log.LstdFlags), nil
}

// svc.Handler 인터페이스 구현
func (s *myService) Execute(args []string, r <-chan svc.ChangeRequest, changes chan<- svc.Status) (ssec bool, errno uint32) {
    s.logger.Println("서비스 시작 중...")
    
    // 서비스 상태를 StartPending으로 설정
    changes <- svc.Status{State: svc.StartPending}
    
    // 실제 서비스 작업을 수행할 고루틴 시작
    s.stopChan = make(chan bool, 1)
    go s.runLoop()
    
    // 서비스 상태를 Running으로 설정하고 허용되는 제어 명령 지정
    changes <- svc.Status{
        State:   svc.Running,
        Accepts: svc.AcceptStop | svc.AcceptShutdown | svc.AcceptPauseAndContinue,
    }
    
    s.logger.Println("서비스가 실행 중입니다")

    // 서비스 제어 요청 처리 루프
    for {
        select {
        case c := <-r:
            switch c.Cmd {
            case svc.Interrogate:
                s.logger.Println("서비스 상태 조회 요청 수신")
                changes <- c.CurrentStatus
                
            case svc.Stop, svc.Shutdown:
                s.logger.Println("서비스 중지 요청 수신")
                changes <- svc.Status{State: svc.StopPending}
                s.stopChan <- true
                return
                
            case svc.Pause:
                s.logger.Println("서비스 일시 중지 요청 수신")
                changes <- svc.Status{State: svc.Paused, Accepts: svc.AcceptStop | svc.AcceptShutdown | svc.AcceptContinue}
                
            case svc.Continue:
                s.logger.Println("서비스 계속 요청 수신")
                changes <- svc.Status{State: svc.Running, Accepts: svc.AcceptStop | svc.AcceptShutdown | svc.AcceptPauseAndContinue}
                
            default:
                s.logger.Printf("알 수 없는 제어 요청 #%d 수신", c)
            }
        }
    }
}

// 서비스의 실제 작업을 수행하는 메서드
func (s *myService) runLoop() {
    s.logger.Println("서비스 작업 루프 시작")
    
    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()
    
    for {
        select {
        case <-s.stopChan:
            s.logger.Println("서비스 작업 루프 종료")
            return
            
        case t := <-ticker.C:
            // 주기적인 작업 수행
            s.performTask(t)
        }
    }
}

// 주기적으로 수행할 작업
func (s *myService) performTask(t time.Time) {
    s.logger.Printf("작업 수행 중: %s", t.Format("2006-01-02 15:04:05"))
    
    // 예시: 상태 파일 작성
    statusFile := filepath.Join(os.Getenv("PROGRAMDATA"), "GoSampleService", "status.txt")
    content := fmt.Sprintf("마지막 실행 시간: %s\n서비스 상태: 정상\n", t.Format("2006-01-02 15:04:05"))
    
    err := ioutil.WriteFile(statusFile, []byte(content), 0644)
    if err != nil {
        s.logger.Printf("상태 파일 작성 실패: %v", err)
    }
}

func main() {
    // 명령행 인수 처리
    if len(os.Args) > 1 {
        cmd := os.Args[1]
        switch cmd {
        case "install":
            installService()
            return
        case "remove":
            removeService()
            return
        case "start":
            startService()
            return
        case "stop":
            stopService()
            return
        case "debug":
            // 디버그 모드로 실행
            runService(true)
            return
        }
    }

    // 기본적으로 서비스 모드로 실행
    runService(false)
}

// 서비스 실행
func runService(isDebug bool) {
    logger, err := setupLogger()
    if err != nil {
        fmt.Printf("로거 초기화 실패: %v\n", err)
        return
    }
    
    logger.Println("서비스 초기화 중...")
    
    svcObj := &myService{logger: logger}
    
    if isDebug {
        // 디버그 모드로 실행 (콘솔에서 실행)
        logger.Println("디버그 모드로 실행 중...")
        err = debug.Run(serviceName, svcObj)
    } else {
        // 서비스 모드로 실행
        err = svc.Run(serviceName, svcObj)
    }
    
    if err != nil {
        logger.Printf("서비스 실행 실패: %v\n", err)
        return
    }
    
    logger.Println("서비스 종료")
}

// 서비스 설치
func installService() {
    // 현재 실행 파일 경로 가져오기
    exePath, err := filepath.Abs(os.Args[0])
    if err != nil {
        fmt.Printf("실행 파일 경로를 가져올 수 없음: %v\n", err)
        return
    }
    
    // 서비스 매니저 연결
    m, err := mgr.Connect()
    if err != nil {
        fmt.Printf("서비스 매니저 연결 실패: %v\n", err)
        return
    }
    defer m.Disconnect()
    
    // 서비스 생성
    s, err := m.CreateService(
        serviceName,
        exePath,
        mgr.Config{
            DisplayName: "Go Sample Service",
            Description: "Go로 작성된 샘플 Windows 서비스",
            StartType:   mgr.StartAutomatic,
        },
    )
    if err != nil {
        fmt.Printf("서비스 생성 실패: %v\n", err)
        return
    }
    defer s.Close()
    
    // 이벤트 로그 등록
    err = eventlog.InstallAsEventCreate(serviceName, eventlog.Info|eventlog.Error|eventlog.Warning)
    if err != nil {
        fmt.Printf("이벤트 로그 등록 실패: %v\n", err)
        s.Delete()
        return
    }
    
    fmt.Printf("서비스 '%s'가 성공적으로 설치되었습니다.\n", serviceName)
}

// 서비스 제거
func removeService() {
    // 서비스 매니저 연결
    m, err := mgr.Connect()
    if err != nil {
        fmt.Printf("서비스 매니저 연결 실패: %v\n", err)
        return
    }
    defer m.Disconnect()
    
    // 서비스 열기
    s, err := m.OpenService(serviceName)
    if err != nil {
        fmt.Printf("서비스 열기 실패: %v\n", err)
        return
    }
    defer s.Close()
    
    // 서비스 삭제
    err = s.Delete()
    if err != nil {
        fmt.Printf("서비스 삭제 실패: %v\n", err)
        return
    }
    
    // 이벤트 로그 제거
    err = eventlog.Remove(serviceName)
    if err != nil {
        fmt.Printf("이벤트 로그 제거 실패: %v\n", err)
        return
    }
    
    fmt.Printf("서비스 '%s'가 성공적으로 제거되었습니다.\n", serviceName)
}

// 서비스 시작
func startService() {
    // 서비스 매니저 연결
    m, err := mgr.Connect()
    if err != nil {
        fmt.Printf("서비스 매니저 연결 실패: %v\n", err)
        return
    }
    defer m.Disconnect()
    
    // 서비스 열기
    s, err := m.OpenService(serviceName)
    if err != nil {
        fmt.Printf("서비스 열기 실패: %v\n", err)
        return
    }
    defer s.Close()
    
    // 서비스 시작
    err = s.Start()
    if err != nil {
        fmt.Printf("서비스 시작 실패: %v\n", err)
        return
    }
    
    fmt.Printf("서비스 '%s'가 시작되었습니다.\n", serviceName)
}

// 서비스 중지
func stopService() {
    // 서비스 매니저 연결
    m, err := mgr.Connect()
    if err != nil {
        fmt.Printf("서비스 매니저 연결 실패: %v\n", err)
        return
    }
    defer m.Disconnect()
    
    // 서비스 열기
    s, err := m.OpenService(serviceName)
    if err != nil {
        fmt.Printf("서비스 열기 실패: %v\n", err)
        return
    }
    defer s.Close()
    
    // 서비스 중지
    err = s.Control(svc.Stop)
    if err != nil {
        fmt.Printf("서비스 중지 실패: %v\n", err)
        return
    }
    
    fmt.Printf("서비스 '%s'가 중지되었습니다.\n", serviceName)
}
```

✅ **Tip:**
- Windows 서비스는 백그라운드에서 실행되는 프로그램으로, 사용자 로그인 없이도 동작합니다.
- 서비스는 Service Control Manager(SCM)에 의해 관리되며 시작, 중지, 일시 중지, 계속 등의 제어를 받습니다.
- `golang.org/x/sys/windows/svc` 패키지를 사용하여 Go로 Windows 서비스를 구현할 수 있습니다.
- 서비스 프로그램은 `svc.Handler` 인터페이스의 `Execute()` 메서드를 구현해야 합니다.
- 서비스 설치/제거를 위해 `golang.org/x/sys/windows/svc/mgr` 패키지를 사용합니다.
- 서비스 로깅을 위해 파일 로그나 Windows 이벤트 로그(`eventlog` 패키지)를 사용할 수 있습니다.
- 디버그 모드(`debug.Run()`)를 사용하면 콘솔에서 서비스를 테스트할 수 있습니다.
- 서비스 상태 변경은 `svc.Status` 채널을 통해 SCM에 알립니다.
- 서비스 제어 요청은 `svc.ChangeRequest` 채널을 통해 수신합니다.
- 서비스 프로그램은 명령행 인수를 통해 설치, 제거, 시작, 중지 등의 관리 기능을 제공할 수 있습니다.
- 서비스 설정에서 시작 유형(자동, 수동, 사용 안 함)을 지정할 수 있습니다.
- 서비스 실행 계정을 LocalSystem, LocalService, NetworkService 또는 특정 사용자 계정으로 설정할 수 있습니다.
- 서비스 종속성을 설정하여 다른 서비스가 먼저 시작되도록 할 수 있습니다.
- 서비스 복구 옵션을 설정하여 실패 시 자동으로 재시작하도록 할 수 있습니다.
