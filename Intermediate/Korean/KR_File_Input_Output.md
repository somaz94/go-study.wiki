### 📌 Go 파일 입출력 기본 가이드

---

## **1️⃣ 기본 파일 읽기와 쓰기**
Go에서 파일 입출력은 **`os` 패키지**를 사용하여 기본적인 파일 조작을 수행할 수 있습니다.  
✅ **`os.Open()`으로 파일을 열고, `os.Create()`로 새 파일을 생성합니다.**  

```go
package main

import (
    "fmt"
    "io"
    "os"
)

func main() {
    // 파일 읽기
    sourceFile, err := os.Open("input.txt")
    if err != nil {
        fmt.Println("파일 열기 오류:", err)
        return
    }
    defer sourceFile.Close() // 함수 종료 시 파일 닫기
    
    // 파일 쓰기
    destFile, err := os.Create("output.txt")
    if err != nil {
        fmt.Println("파일 생성 오류:", err)
        return
    }
    defer destFile.Close() // 함수 종료 시 파일 닫기
    
    // 버퍼 생성
    buffer := make([]byte, 1024)
    
    // 파일 복사 루프
    for {
        // 소스 파일에서 읽기
        bytesRead, err := sourceFile.Read(buffer)
        
        // EOF가 아닌 오류 처리
        if err != nil && err != io.EOF {
            fmt.Println("파일 읽기 오류:", err)
            return
        }
        
        // 파일의 끝에 도달하면 루프 종료
        if bytesRead == 0 {
            break
        }
        
        // 대상 파일에 쓰기
        _, err = destFile.Write(buffer[:bytesRead])
        if err != nil {
            fmt.Println("파일 쓰기 오류:", err)
            return
        }
    }
    
    fmt.Println("파일이 성공적으로 복사되었습니다.")
}
```

✅ **Tip:**
- `os.Open()`: 읽기 전용으로 파일을 엽니다.
- `os.Create()`: 쓰기 모드로 새 파일을 생성합니다 (기존 파일은 덮어씁니다).
- `defer file.Close()`: 함수가 종료될 때 파일을 자동으로 닫습니다.
- `Read()` 메서드는 읽은 바이트 수와 에러를 반환합니다.
- `io.EOF`는 파일의 끝에 도달했음을 나타내는 특별한 에러입니다.
- 버퍼를 사용하여 큰 파일도 효율적으로 처리할 수 있습니다.

---

## **2️⃣ os.ReadFile / os.WriteFile 사용하기**
Go의 **`os` 패키지**는 파일 전체를 한 번에 읽고 쓰는 함수를 제공합니다.  
✅ **작은 파일은 `ReadFile()`과 `WriteFile()` 함수로 한 번에 처리할 수 있습니다.**  

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    // 파일 전체 내용 읽기
    content, err := os.ReadFile("input.txt")
    if err != nil {
        fmt.Println("파일 읽기 오류:", err)
        return
    }
    
    fmt.Printf("읽은 데이터 크기: %d 바이트\n", len(content))
    
    // 파일에 전체 내용 쓰기 (파일 권한: 0644)
    err = os.WriteFile("output.txt", content, 0644)
    if err != nil {
        fmt.Println("파일 쓰기 오류:", err)
        return
    }
    
    fmt.Println("파일이 성공적으로 복사되었습니다.")
}
```

✅ **Tip:**
- `os.ReadFile()`: 파일 전체를 바이트 슬라이스로 읽어옵니다.
- `os.WriteFile()`: 바이트 슬라이스를 파일에 씁니다.
- 세 번째 매개변수(0644)는 파일 권한을 지정합니다 (Unix 스타일).
- 메모리에 전체 파일을 로드하므로 작은 파일에 적합합니다.
- Go 1.16 이전에는 같은 기능을 `ioutil.ReadFile()`과 `ioutil.WriteFile()`로 제공했으며, 지금 `ioutil`은 deprecated 상태입니다.

---

## **3️⃣ bufio 패키지로 효율적인 입출력**
Go의 **`bufio` 패키지**는 버퍼링된 입출력을 제공하여 효율성을 높입니다.  
✅ **텍스트 파일을 라인 단위로 처리할 때 특히 유용합니다.**  

```go
package main

import (
    "bufio"
    "fmt"
    "os"
)

func main() {
    // 파일 열기
    file, err := os.Open("input.txt")
    if err != nil {
        fmt.Println("파일 열기 오류:", err)
        return
    }
    defer file.Close()
    
    // 버퍼링된 리더 생성
    reader := bufio.NewReader(file)
    
    // 새 파일 생성
    outputFile, err := os.Create("output.txt")
    if err != nil {
        fmt.Println("파일 생성 오류:", err)
        return
    }
    defer outputFile.Close()
    
    // 버퍼링된 라이터 생성
    writer := bufio.NewWriter(outputFile)
    defer writer.Flush() // 버퍼에 남은 데이터를 모두 쓰기
    
    // 라인 단위로 읽고 쓰기
    lineCount := 0
    for {
        line, err := reader.ReadString('\n') // 개행 문자까지 읽기
        if err != nil {
            if err.Error() == "EOF" {
                // 마지막 라인이 개행 문자 없이 끝나는 경우 처리
                if len(line) > 0 {
                    lineCount++
                    fmt.Printf("라인 %d: %s\n", lineCount, line)
                    writer.WriteString(line)
                }
            } else {
                fmt.Println("읽기 오류:", err)
            }
            break
        }
        
        lineCount++
        fmt.Printf("라인 %d: %s", lineCount, line) // 이미 개행 문자 포함
        writer.WriteString(line)
    }
    
    fmt.Printf("총 %d개의 라인을 처리했습니다.\n", lineCount)
}
```

✅ **Tip:**
- `bufio.NewReader()`: 버퍼링된 리더를 생성합니다.
- `bufio.NewWriter()`: 버퍼링된 라이터를 생성합니다.
- `ReadString('\n')`: 지정된 구분자(여기서는 개행 문자)까지 읽습니다.
- `writer.Flush()`: 버퍼에 남아있는 모든 데이터를 하위 Writer에 씁니다.
- 버퍼링을 통해 시스템 호출 횟수를 줄여 I/O 성능을 향상시킵니다.
- 대용량 파일을 라인 단위로 처리할 때 메모리 효율적입니다.

---

## **4️⃣ io/fs 패키지와 파일 시스템 작업**
Go 1.16부터 도입된 **`io/fs` 패키지**는 파일 시스템 추상화를 제공합니다.  
✅ **파일 시스템 탐색과 조작을 위한 통합된 인터페이스를 제공합니다.**  

```go
package main

import (
    "fmt"
    "io/fs"
    "os"
    "path/filepath"
    "time"
)

func main() {
    // 디렉토리 생성
    err := os.MkdirAll("data/subdirectory", 0755)
    if err != nil {
        fmt.Println("디렉토리 생성 오류:", err)
        return
    }
    
    // 파일 정보 확인
    fileInfo, err := os.Stat("input.txt")
    if err != nil {
        if os.IsNotExist(err) {
            fmt.Println("파일이 존재하지 않습니다.")
        } else {
            fmt.Println("파일 정보 조회 오류:", err)
        }
        return
    }
    
    // 파일 정보 출력
    fmt.Println("파일 이름:", fileInfo.Name())
    fmt.Println("파일 크기:", fileInfo.Size(), "바이트")
    fmt.Println("수정 시간:", fileInfo.ModTime().Format(time.RFC3339))
    fmt.Println("디렉토리 여부:", fileInfo.IsDir())
    fmt.Printf("파일 권한: %v\n", fileInfo.Mode())
    
    // 디렉토리 내용 나열
    fmt.Println("\n현재 디렉토리 내용:")
    entries, err := os.ReadDir(".")
    if err != nil {
        fmt.Println("디렉토리 읽기 오류:", err)
        return
    }
    
    for _, entry := range entries {
        info, _ := entry.Info()
        fileType := "파일"
        if entry.IsDir() {
            fileType = "디렉토리"
        }
        fmt.Printf("- %s (%s, %d 바이트)\n", entry.Name(), fileType, info.Size())
    }
    
    // 파일 경로 탐색
    fmt.Println("\n모든 .txt 파일 찾기:")
    err = filepath.WalkDir(".", func(path string, d fs.DirEntry, err error) error {
        if err != nil {
            return err
        }
        if !d.IsDir() && filepath.Ext(path) == ".txt" {
            info, _ := d.Info()
            fmt.Printf("- %s (%d 바이트)\n", path, info.Size())
        }
        return nil
    })
    
    if err != nil {
        fmt.Println("파일 탐색 오류:", err)
    }
}
```

✅ **Tip:**
- `os.MkdirAll()`: 중첩된 디렉터리를 한 번에 생성합니다.
- `os.Stat()`: 파일이나 디렉터리의 정보를 조회합니다.
- `os.ReadDir()`: 디렉터리 내용을 나열합니다.
- `filepath.WalkDir()`: 디렉터리 트리를 재귀적으로 탐색합니다.
- `os.IsNotExist()`: 파일이 존재하지 않는 에러인지 확인합니다.
- `filepath.Ext()`: 파일 확장자를 추출합니다.
- 파일 시스템 작업은 운영체제에 따라 동작이 다를 수 있으므로 주의해야 합니다.

---

## **5️⃣ 고급 파일 조작 기법**
Go에서 **고급 파일 조작**은 파일 위치 이동, 임시 파일 생성, 파일 잠금 등을 포함합니다.  
✅ **다양한 파일 작업을 위한 추가 기능들을 제공합니다.**  

```go
package main

import (
    "fmt"
    "io"
    "os"
    "path/filepath"
)

func main() {
    // 파일 위치 탐색 (Seek)
    file, err := os.OpenFile("data.bin", os.O_RDWR|os.O_CREATE, 0644)
    if err != nil {
        fmt.Println("파일 열기 오류:", err)
        return
    }
    defer file.Close()
    
    // 파일에 데이터 쓰기
    data := []byte{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
    _, err = file.Write(data)
    if err != nil {
        fmt.Println("쓰기 오류:", err)
        return
    }
    
    // 파일 포인터를 시작 위치로 이동
    _, err = file.Seek(0, io.SeekStart)
    if err != nil {
        fmt.Println("Seek 오류:", err)
        return
    }
    
    // 특정 위치의 데이터 읽기
    _, err = file.Seek(5, io.SeekStart) // 6번째 바이트로 이동
    if err != nil {
        fmt.Println("Seek 오류:", err)
        return
    }
    
    buffer := make([]byte, 3)
    bytesRead, err := file.Read(buffer)
    if err != nil {
        fmt.Println("읽기 오류:", err)
        return
    }
    
    fmt.Printf("6~8번째 바이트: %v\n", buffer[:bytesRead])
    
    // 임시 파일 생성
    tempFile, err := os.CreateTemp("", "example-*.txt")
    if err != nil {
        fmt.Println("임시 파일 생성 오류:", err)
        return
    }
    defer os.Remove(tempFile.Name()) // 프로그램 종료 시 임시 파일 삭제
    defer tempFile.Close()
    
    fmt.Println("임시 파일 생성됨:", tempFile.Name())
    
    // 임시 파일에 데이터 쓰기
    _, err = tempFile.Write([]byte("임시 파일 내용"))
    if err != nil {
        fmt.Println("임시 파일 쓰기 오류:", err)
        return
    }
    
    // 파일 복사 함수 구현
    srcFile, err := os.Open("input.txt")
    if err != nil {
        fmt.Println("소스 파일 열기 오류:", err)
        return
    }
    defer srcFile.Close()
    
    // 대상 디렉토리 확인 및 생성
    destDir := "backup"
    if _, err := os.Stat(destDir); os.IsNotExist(err) {
        os.Mkdir(destDir, 0755)
    }
    
    destPath := filepath.Join(destDir, "input_copy.txt")
    destFile, err := os.Create(destPath)
    if err != nil {
        fmt.Println("대상 파일 생성 오류:", err)
        return
    }
    defer destFile.Close()
    
    // io.Copy를 사용한 효율적인 파일 복사
    bytesCopied, err := io.Copy(destFile, srcFile)
    if err != nil {
        fmt.Println("파일 복사 오류:", err)
        return
    }
    
    fmt.Printf("%s에서 %s로 %d 바이트 복사됨\n", 
        srcFile.Name(), destFile.Name(), bytesCopied)
}
```

✅ **Tip:**
- `file.Seek()`: 파일 내 위치를 이동합니다 (임의 접근).
- `os.CreateTemp()`: 임시 파일을 생성합니다.
- `os.Remove()`: 파일을 삭제합니다.
- `io.Copy()`: 효율적인 파일 복사를 수행합니다.
- `os.O_RDWR|os.O_CREATE`: 파일 열기 모드 플래그 조합 (읽기/쓰기, 없으면 생성).
- `filepath.Join()`: 플랫폼에 맞는 경로 구분자를 사용하여 경로를 결합합니다.
- 파일 작업 시 항상 에러 처리와 리소스 정리(defer)를 신경 써야 합니다.
