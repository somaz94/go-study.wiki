### 📌 Go 이메일 프로그래밍 가이드

---

## **1️⃣ 이메일 프로그래밍**
Go에서 **이메일을 송수신**하는 방법을 알아봅시다.  
✅ **`net/smtp` 패키지와 다양한 이메일 라이브러리를 사용하여 이메일 기능을 구현할 수 있습니다.**  

```go
package main

import (
    "bytes"
    "encoding/base64"
    "fmt"
    "log"
    "mime/multipart"
    "net/smtp"
    "os"
    "path/filepath"
    "strings"
    "time"
)

func main() {
    // 1. 기본 SMTP 이메일 보내기
    sendBasicEmail()
    
    // 2. HTML 형식 이메일 보내기
    sendHTMLEmail()
    
    // 3. 첨부 파일이 있는 이메일 보내기
    sendEmailWithAttachment("report.pdf")
    
    // 4. 여러 수신자에게 이메일 보내기
    sendEmailToMultipleRecipients()
}

// 기본 텍스트 이메일 보내기
func sendBasicEmail() {
    // SMTP 서버 설정
    smtpHost := "smtp.gmail.com"
    smtpPort := "587"
    
    // 인증 정보
    auth := smtp.PlainAuth(
        "",
        "your-email@gmail.com",
        "your-password-or-app-password",
        smtpHost,
    )
    
    // 발신자와 수신자
    from := "your-email@gmail.com"
    to := []string{"recipient@example.com"}
    
    // 이메일 헤더 및 본문 구성
    subject := "Subject: Go 언어로 보낸 테스트 이메일\r\n"
    mime := "MIME-version: 1.0;\r\nContent-Type: text/plain; charset=\"UTF-8\";\r\n"
    date := fmt.Sprintf("Date: %s\r\n", time.Now().Format(time.RFC1123Z))
    
    body := "안녕하세요,\r\n\r\nGo 언어를 사용하여 보낸 테스트 이메일입니다.\r\n\r\n감사합니다."
    message := []byte(subject + mime + date + "\r\n" + body)
    
    // 이메일 전송
    err := smtp.SendMail(smtpHost+":"+smtpPort, auth, from, to, message)
    if err != nil {
        log.Printf("이메일 전송 실패: %v", err)
        return
    }
    
    fmt.Println("기본 이메일이 성공적으로 전송되었습니다.")
}

// HTML 형식 이메일 보내기
func sendHTMLEmail() {
    // SMTP 서버 설정
    smtpHost := "smtp.gmail.com"
    smtpPort := "587"
    
    // 인증 정보
    auth := smtp.PlainAuth(
        "",
        "your-email@gmail.com",
        "your-password-or-app-password",
        smtpHost,
    )
    
    // 발신자와 수신자
    from := "your-email@gmail.com"
    to := []string{"recipient@example.com"}
    
    // 이메일 헤더 구성
    headers := make(map[string]string)
    headers["From"] = from
    headers["To"] = to[0]
    headers["Subject"] = "HTML 형식의 테스트 이메일"
    headers["MIME-Version"] = "1.0"
    headers["Content-Type"] = "text/html; charset=\"UTF-8\""
    headers["Date"] = time.Now().Format(time.RFC1123Z)
    
    // 헤더 문자열 생성
    var headerString string
    for key, value := range headers {
        headerString += fmt.Sprintf("%s: %s\r\n", key, value)
    }
    
    // HTML 본문
    htmlBody := `
    <html>
    <body>
        <h1>Go 언어로 보낸 HTML 이메일</h1>
        <p>안녕하세요,</p>
        <p>이것은 <b>HTML 형식</b>으로 작성된 이메일입니다.</p>
        <p>감사합니다.</p>
    </body>
    </html>
    `
    
    // 최종 메시지 구성
    message := []byte(headerString + "\r\n" + htmlBody)
    
    // 이메일 전송
    err := smtp.SendMail(smtpHost+":"+smtpPort, auth, from, to, message)
    if err != nil {
        log.Printf("HTML 이메일 전송 실패: %v", err)
        return
    }
    
    fmt.Println("HTML 이메일이 성공적으로 전송되었습니다.")
}

// 첨부 파일이 있는 이메일 보내기
func sendEmailWithAttachment(filename string) {
    // SMTP 서버 설정
    smtpHost := "smtp.gmail.com"
    smtpPort := "587"
    
    // 인증 정보
    auth := smtp.PlainAuth(
        "",
        "your-email@gmail.com",
        "your-password-or-app-password",
        smtpHost,
    )
    
    // 발신자와 수신자
    from := "your-email@gmail.com"
    to := []string{"recipient@example.com"}
    
    // 경계선 생성
    boundary := "GoBoundary"
    
    // 헤더 구성
    headers := fmt.Sprintf(
        "From: %s\r\n"+
        "To: %s\r\n"+
        "Subject: 첨부 파일이 있는 이메일\r\n"+
        "MIME-Version: 1.0\r\n"+
        "Content-Type: multipart/mixed; boundary=%s\r\n"+
        "Date: %s\r\n"+
        "\r\n",
        from, to[0], boundary, time.Now().Format(time.RFC1123Z),
    )
    
    // 멀티파트 메시지 버퍼 생성
    var body bytes.Buffer
    body.WriteString(headers)
    
    // 텍스트 파트 추가
    body.WriteString(fmt.Sprintf("--%s\r\n", boundary))
    body.WriteString("Content-Type: text/plain; charset=\"UTF-8\"\r\n")
    body.WriteString("Content-Transfer-Encoding: quoted-printable\r\n\r\n")
    body.WriteString("첨부 파일이 포함된 이메일입니다.\r\n\r\n")
    
    // 첨부 파일 추가
    fileData, err := os.ReadFile(filename)
    if err != nil {
        log.Printf("첨부 파일 읽기 실패: %v", err)
        return
    }
    
    body.WriteString(fmt.Sprintf("--%s\r\n", boundary))
    body.WriteString(fmt.Sprintf("Content-Type: application/octet-stream; name=\"%s\"\r\n", filepath.Base(filename)))
    body.WriteString("Content-Transfer-Encoding: base64\r\n")
    body.WriteString(fmt.Sprintf("Content-Disposition: attachment; filename=\"%s\"\r\n\r\n", filepath.Base(filename)))
    
    // 파일 데이터를 base64로 인코딩하여 추가
    encoded := base64.StdEncoding.EncodeToString(fileData)
    for i := 0; i < len(encoded); i += 76 {
        end := i + 76
        if end > len(encoded) {
            end = len(encoded)
        }
        body.WriteString(encoded[i:end] + "\r\n")
    }
    
    // 경계선 종료
    body.WriteString(fmt.Sprintf("--%s--\r\n", boundary))
    
    // 이메일 전송
    err = smtp.SendMail(smtpHost+":"+smtpPort, auth, from, to, body.Bytes())
    if err != nil {
        log.Printf("첨부 파일 이메일 전송 실패: %v", err)
        return
    }
    
    fmt.Println("첨부 파일이 있는 이메일이 성공적으로 전송되었습니다.")
}

// 여러 수신자에게 이메일 보내기
func sendEmailToMultipleRecipients() {
    // SMTP 서버 설정
    smtpHost := "smtp.gmail.com"
    smtpPort := "587"
    
    // 인증 정보
    auth := smtp.PlainAuth(
        "",
        "your-email@gmail.com",
        "your-password-or-app-password",
        smtpHost,
    )
    
    // 발신자
    from := "your-email@gmail.com"
    
    // 수신자 목록
    to := []string{
        "recipient1@example.com",
        "recipient2@example.com",
        "recipient3@example.com",
    }
    
    // CC 수신자
    cc := []string{
        "cc1@example.com",
        "cc2@example.com",
    }
    
    // 모든 수신자 (to + cc)
    allRecipients := append(to, cc...)
    
    // 이메일 헤더 구성
    headers := make(map[string]string)
    headers["From"] = from
    headers["To"] = strings.Join(to, ", ")
    headers["Cc"] = strings.Join(cc, ", ")
    headers["Subject"] = "여러 수신자에게 보내는 이메일"
    headers["MIME-Version"] = "1.0"
    headers["Content-Type"] = "text/plain; charset=\"UTF-8\""
    headers["Date"] = time.Now().Format(time.RFC1123Z)
    
    // 헤더 문자열 생성
    var headerString string
    for key, value := range headers {
        headerString += fmt.Sprintf("%s: %s\r\n", key, value)
    }
    
    // 본문
    body := "안녕하세요,\r\n\r\n이 이메일은 여러 수신자에게 동시에 전송되었습니다.\r\n\r\n감사합니다."
    
    // 최종 메시지 구성
    message := []byte(headerString + "\r\n" + body)
    
    // 이메일 전송
    err := smtp.SendMail(smtpHost+":"+smtpPort, auth, from, allRecipients, message)
    if err != nil {
        log.Printf("다중 수신자 이메일 전송 실패: %v", err)
        return
    }
    
    fmt.Println("여러 수신자에게 이메일이 성공적으로 전송되었습니다.")
}
```

✅ **Tip:**
- Gmail을 사용할 경우 2단계 인증을 켠 뒤 발급받은 앱 비밀번호를 사용해야 합니다.
- 대량의 이메일을 보낼 때는 서드파티 이메일 서비스(SendGrid, Mailgun 등)를 고려하세요.
- 이메일 헤더와 본문 사이에는 반드시 빈 줄(`\r\n`)이 있어야 합니다.
- 모든 줄은 CRLF(`\r\n`)로 끝나야 RFC 5322 표준을 준수합니다.
- 첨부 파일은 base64로 인코딩하여 전송합니다.
- 멀티파트 이메일을 보낼 때는 고유한 경계선(boundary)을 정의해야 합니다.
- 이메일 인코딩은 UTF-8을 사용하는 것이 국제 문자를 지원하는 데 좋습니다.
- 이메일 템플릿을 사용하면 일관된 형식의 이메일을 쉽게 보낼 수 있습니다.
- 대규모 이메일 발송 시 속도 제한과 스팸 필터를 고려해야 합니다.
- 이메일 발송 실패 시 재시도 메커니즘을 구현하는 것이 좋습니다.
