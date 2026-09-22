### 📌 Go gRPC 프로그래밍

---

## **1️⃣ gRPC 개요**  
gRPC는 Google에서 개발한 고성능, 오픈소스 RPC(원격 프로시저 호출) 프레임워크이다.

```go
// gRPC 설치 방법
// 1. Protocol Buffers 컴파일러 설치
// 2. Go 플러그인 설치
// go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
// go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest

// 필요한 패키지 설치
// go get google.golang.org/grpc
// go get google.golang.org/protobuf

// 프로젝트 구조
// my-grpc-project/
// ├── proto/
// │   └── hello.proto
// ├── server/
// │   └── main.go
// └── client/
//     └── main.go

// hello.proto 파일
syntax = "proto3";

package hello;
option go_package = "proto/hello";

// 인사 서비스 정의
service Greeter {
  // 인사말 전송 메서드
  rpc SayHello (HelloRequest) returns (HelloReply) {}
  
  // 스트리밍 인사말 메서드
  rpc SayHelloStream (HelloRequest) returns (stream HelloReply) {}
}

// 요청 메시지
message HelloRequest {
  string name = 1;
}

// 응답 메시지
message HelloReply {
  string message = 1;
}
```

✅ **Tip:** 
- gRPC는 Protocol Buffers를 사용하여 인터페이스를 정의한다.
- `.proto` 파일에서 서비스와 메시지 형식을 정의한다.
- `protoc` 컴파일러를 사용하여 Go 코드를 생성한다.
- gRPC는 HTTP/2를 기반으로 하여 높은 성능과 양방향 스트리밍을 제공한다.

---

## **2️⃣ gRPC 서버 구현**  
gRPC 서버를 구현하는 방법을 알아보자.

```go
// server/main.go
package main

import (
    "context"
    "fmt"
    "log"
    "net"
    "time"
    
    "google.golang.org/grpc"
    pb "myproject/proto/hello" // 생성된 프로토콜 버퍼 코드
)

// 서버 구조체
type server struct {
    pb.UnimplementedGreeterServer
}

// SayHello 메서드 구현
func (s *server) SayHello(ctx context.Context, req *pb.HelloRequest) (*pb.HelloReply, error) {
    log.Printf("요청 수신: %v", req.GetName())
    return &pb.HelloReply{Message: fmt.Sprintf("안녕하세요, %s님!", req.GetName())}, nil
}

// SayHelloStream 메서드 구현
func (s *server) SayHelloStream(req *pb.HelloRequest, stream pb.Greeter_SayHelloStreamServer) error {
    log.Printf("스트리밍 요청 수신: %v", req.GetName())
    
    // 5개의 응답 전송
    for i := 0; i < 5; i++ {
        message := fmt.Sprintf("안녕하세요, %s님! (%d번째 인사)", req.GetName(), i+1)
        
        if err := stream.Send(&pb.HelloReply{Message: message}); err != nil {
            return err
        }
        
        // 1초 대기
        time.Sleep(1 * time.Second)
    }
    
    return nil
}

func main() {
    // 포트 리스닝
    lis, err := net.Listen("tcp", ":50051")
    if err != nil {
        log.Fatalf("포트 리스닝 실패: %v", err)
    }
    
    // gRPC 서버 생성
    s := grpc.NewServer()
    
    // Greeter 서비스 등록
    pb.RegisterGreeterServer(s, &server{})
    
    log.Println("gRPC 서버 시작: localhost:50051")
    
    // 서버 시작
    if err := s.Serve(lis); err != nil {
        log.Fatalf("서버 실행 실패: %v", err)
    }
}
```

✅ **Tip:** 
- gRPC 서버는 `grpc.NewServer()`로 생성한다.
- 서비스 인터페이스를 구현하는 구조체를 정의한다.
- 생성된 등록 함수를 사용하여 서비스를 서버에 등록한다.
- 서버는 TCP 리스너를 통해 클라이언트 연결을 수신한다.

---

## **3️⃣ gRPC 클라이언트 구현**  
gRPC 클라이언트를 구현하는 방법을 알아보자.

```go
// client/main.go
package main

import (
    "context"
    "io"
    "log"
    "time"
    
    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials/insecure"
    pb "myproject/proto/hello" // 생성된 프로토콜 버퍼 코드
)

func main() {
    // gRPC 서버에 연결
    conn, err := grpc.NewClient("localhost:50051", grpc.WithTransportCredentials(insecure.NewCredentials()))
    if err != nil {
        log.Fatalf("연결 실패: %v", err)
    }
    defer conn.Close()
    
    // 클라이언트 생성
    client := pb.NewGreeterClient(conn)
    
    // 컨텍스트 생성 (타임아웃 5초)
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    
    // 단일 호출 RPC
    callUnaryRPC(ctx, client)
    
    // 서버 스트리밍 RPC
    callServerStreamingRPC(ctx, client)
}

// 단일 호출 RPC
func callUnaryRPC(ctx context.Context, client pb.GreeterClient) {
    log.Println("단일 호출 RPC 실행...")
    
    // SayHello 메서드 호출
    reply, err := client.SayHello(ctx, &pb.HelloRequest{Name: "홍길동"})
    if err != nil {
        log.Fatalf("호출 실패: %v", err)
    }
    
    log.Printf("서버 응답: %s", reply.GetMessage())
}

// 서버 스트리밍 RPC
func callServerStreamingRPC(ctx context.Context, client pb.GreeterClient) {
    log.Println("서버 스트리밍 RPC 실행...")
    
    // SayHelloStream 메서드 호출
    stream, err := client.SayHelloStream(ctx, &pb.HelloRequest{Name: "김철수"})
    if err != nil {
        log.Fatalf("스트리밍 호출 실패: %v", err)
    }
    
    // 스트림에서 응답 수신
    for {
        reply, err := stream.Recv()
        if err == io.EOF {
            // 스트림 종료
            break
        }
        if err != nil {
            log.Fatalf("스트림 수신 실패: %v", err)
        }
        
        log.Printf("스트리밍 응답: %s", reply.GetMessage())
    }
    
    log.Println("스트리밍 완료")
}
```

✅ **Tip:** 
- `grpc.NewClient()`로 서버 연결을 생성한다.
- 생성된 클라이언트 스텁을 사용하여 원격 메서드를 호출한다.
- 컨텍스트를 사용하여 타임아웃 및 취소를 관리한다.
- 스트리밍 RPC에서는 `Recv()`를 반복 호출하여 응답을 수신한다.
- `io.EOF`는 스트림의 끝을 나타낸다.

---

## **4️⃣ 양방향 스트리밍**  
클라이언트와 서버 간 양방향 스트리밍을 구현하는 방법을 알아보자.

```go
// hello.proto에 추가
service Greeter {
  // ... 기존 메서드 ...
  
  // 양방향 스트리밍 메서드
  rpc Chat (stream ChatMessage) returns (stream ChatMessage) {}
}

message ChatMessage {
  string user = 1;
  string text = 2;
  int64 timestamp = 3;
}

// 서버 측 구현
func (s *server) Chat(stream pb.Greeter_ChatServer) error {
    log.Println("양방향 채팅 시작")
    
    // 클라이언트 메시지 수신 및 응답
    for {
        in, err := stream.Recv()
        if err == io.EOF {
            return nil
        }
        if err != nil {
            return err
        }
        
        log.Printf("메시지 수신: %s: %s", in.User, in.Text)
        
        // 에코 응답
        response := &pb.ChatMessage{
            User:      "서버",
            Text:      fmt.Sprintf("에코: %s", in.Text),
            Timestamp: time.Now().Unix(),
        }
        
        if err := stream.Send(response); err != nil {
            return err
        }
    }
}

// 클라이언트 측 구현
func bidirectionalStreaming(client pb.GreeterClient) {
    log.Println("양방향 스트리밍 시작...")
    
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Minute)
    defer cancel()
    
    // 양방향 스트림 설정
    stream, err := client.Chat(ctx)
    if err != nil {
        log.Fatalf("채팅 스트림 생성 실패: %v", err)
    }
    
    // 완료 신호용 채널
    waitc := make(chan struct{})
    
    // 응답 수신 고루틴
    go func() {
        for {
            in, err := stream.Recv()
            if err == io.EOF {
                // 서버가 스트림을 닫음
                close(waitc)
                return
            }
            if err != nil {
                log.Fatalf("수신 실패: %v", err)
            }
            log.Printf("서버: %s", in.Text)
        }
    }()
    
    // 메시지 전송
    messages := []string{
        "안녕하세요",
        "gRPC 양방향 스트리밍 테스트입니다",
        "잘 작동하나요?",
        "종료합니다",
    }
    
    for _, msg := range messages {
        if err := stream.Send(&pb.ChatMessage{
            User:      "클라이언트",
            Text:      msg,
            Timestamp: time.Now().Unix(),
        }); err != nil {
            log.Fatalf("전송 실패: %v", err)
        }
        time.Sleep(1 * time.Second)
    }
    
    // 스트림 종료
    stream.CloseSend()
    
    // 서버의 응답이 모두 수신될 때까지 대기
    <-waitc
    log.Println("양방향 스트리밍 완료")
}
```

✅ **Tip:** 
- 양방향 스트리밍에서는 클라이언트와 서버가 독립적으로 메시지를 주고받을 수 있다.
- 클라이언트는 `Send()`로 메시지를 전송하고 `Recv()`로 응답을 수신한다.
- 서버도 마찬가지로 `Recv()`로 메시지를 수신하고 `Send()`로 응답을 전송한다.
- 클라이언트는 `CloseSend()`를 호출하여 더 이상 메시지를 보내지 않음을 알린다.
- 고루틴을 사용하여 송신과 수신을 동시에 처리한다.

---

## **5️⃣ 인증 및 보안**  
gRPC에서 인증 및 보안을 구현하는 방법을 알아보자.

```go
import (
    "crypto/tls"
    "crypto/x509"
    "log"
    "os"
    
    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials"
)

// TLS 서버 구현
func tlsServer() {
    // 인증서와 키 로드
    cert, err := tls.LoadX509KeyPair("server.crt", "server.key")
    if err != nil {
        log.Fatalf("인증서 로드 실패: %v", err)
    }
    
    // TLS 구성
    tlsConfig := &tls.Config{
        Certificates: []tls.Certificate{cert},
        ClientAuth:   tls.RequireAndVerifyClientCert,
    }
    
    // 서버 자격 증명 생성
    creds := credentials.NewTLS(tlsConfig)
    
    // TLS 사용 gRPC 서버 생성
    s := grpc.NewServer(grpc.Creds(creds))
    
    // 서비스 등록 및 서버 시작
    // ...
}

// TLS 클라이언트 구현
func tlsClient() {
    // 서버 인증서 로드
    certPool := x509.NewCertPool()
    serverCert, err := os.ReadFile("server.crt")
    if err != nil {
        log.Fatalf("서버 인증서 로드 실패: %v", err)
    }
    
    if !certPool.AppendCertsFromPEM(serverCert) {
        log.Fatal("서버 인증서 추가 실패")
    }
    
    // 클라이언트 인증서 로드
    clientCert, err := tls.LoadX509KeyPair("client.crt", "client.key")
    if err != nil {
        log.Fatalf("클라이언트 인증서 로드 실패: %v", err)
    }
    
    // TLS 구성
    tlsConfig := &tls.Config{
        Certificates: []tls.Certificate{clientCert},
        RootCAs:      certPool,
    }
    
    // TLS 자격 증명 생성
    creds := credentials.NewTLS(tlsConfig)
    
    // TLS 사용 연결 설정
    conn, err := grpc.NewClient("localhost:50051", grpc.WithTransportCredentials(creds))
    if err != nil {
        log.Fatalf("연결 실패: %v", err)
    }
    defer conn.Close()
    
    // 클라이언트 생성 및 RPC 호출
    // ...
}
```

```go
// JWT 인증 구현
import (
    "context"
    "fmt"
    "log"
    "time"
    
    "github.com/golang-jwt/jwt"
    "google.golang.org/grpc"
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/metadata"
    "google.golang.org/grpc/status"
)

// JWT 비밀 키
var jwtSecret = []byte("my_secret_key")

// JWT 토큰 생성
func generateToken(username string) (string, error) {
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, jwt.MapClaims{
        "username": username,
        "exp":      time.Now().Add(time.Hour * 24).Unix(),
    })
    
    return token.SignedString(jwtSecret)
}

// JWT 토큰 검증
func validateToken(tokenString string) (jwt.MapClaims, error) {
    token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
        if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
            return nil, fmt.Errorf("예상치 못한 서명 방법: %v", token.Header["alg"])
        }
        return jwtSecret, nil
    })
    
    if err != nil {
        return nil, err
    }
    
    if claims, ok := token.Claims.(jwt.MapClaims); ok && token.Valid {
        return claims, nil
    }
    
    return nil, fmt.Errorf("유효하지 않은 토큰")
}

// 인증 인터셉터
func authInterceptor(ctx context.Context, req interface{}, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (interface{}, error) {
    // 메타데이터에서 토큰 추출
    md, ok := metadata.FromIncomingContext(ctx)
    if !ok {
        return nil, status.Errorf(codes.Unauthenticated, "메타데이터 없음")
    }
    
    authHeader, ok := md["authorization"]
    if !ok || len(authHeader) == 0 {
        return nil, status.Errorf(codes.Unauthenticated, "인증 헤더 없음")
    }
    
    // Bearer 토큰 형식 확인
    tokenString := authHeader[0]
    if len(tokenString) < 7 || tokenString[:7] != "Bearer " {
        return nil, status.Errorf(codes.Unauthenticated, "유효하지 않은 인증 형식")
    }
    
    // 토큰 검증
    claims, err := validateToken(tokenString[7:])
    if err != nil {
        return nil, status.Errorf(codes.Unauthenticated, "유효하지 않은 토큰: %v", err)
    }
    
    // 컨텍스트에 사용자 정보 추가
    newCtx := context.WithValue(ctx, "claims", claims)
    
    // 핸들러 호출
    return handler(newCtx, req)
}

// 서버에 인터셉터 등록
func main() {
    // 인증 인터셉터를 사용하여 서버 생성
    s := grpc.NewServer(
        grpc.UnaryInterceptor(authInterceptor),
    )
    
    // 서비스 등록 및 서버 시작
    // ...
    _ = s
}

// 클라이언트에서 토큰 사용
func authClient() {
    // 토큰 생성
    token, err := generateToken("user123")
    if err != nil {
        log.Fatalf("토큰 생성 실패: %v", err)
    }
    
    // 인증 헤더 생성
    authHeader := fmt.Sprintf("Bearer %s", token)
    
    // 인증 정보를 포함한 컨텍스트 생성
    ctx := metadata.AppendToOutgoingContext(context.Background(), "authorization", authHeader)
    
    // RPC 호출 시 컨텍스트 사용
    response, err := client.SayHello(ctx, &pb.HelloRequest{Name: "인증된 사용자"})
    if err != nil {
        log.Fatalf("RPC 호출 실패: %v", err)
    }
    
    log.Printf("응답: %s", response.GetMessage())
}
```

✅ **Tip:** 
- TLS를 사용하여 통신을 암호화하고 서버/클라이언트 인증을 구현할 수 있다.
- JWT를 사용하여 사용자 인증을 구현할 수 있다.
- 인터셉터를 사용하여 모든 RPC 호출에 인증 로직을 적용할 수 있다.
- 메타데이터를 통해 인증 토큰을 전달한다.
- 실제 환경에서는 더 강력한 보안 조치가 필요하다.

---

## **6️⃣ 에러 처리**  
gRPC에서 에러를 처리하는 방법을 알아보자.

```go
import (
    "context"
    "log"
    
    "google.golang.org/grpc"
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"
)

// 서버 측 오류 처리
func (s *server) SayHello(ctx context.Context, req *pb.HelloRequest) (*pb.HelloReply, error) {
    // 입력 검증
    if req.GetName() == "" {
        return nil, status.Errorf(codes.InvalidArgument, "이름이 비어 있습니다")
    }
    
    // 권한 검사
    if req.GetName() == "admin" {
        return nil, status.Errorf(codes.PermissionDenied, "관리자 권한이 필요합니다")
    }
    
    // 리소스 존재 여부 확인
    if req.GetName() == "unknown" {
        return nil, status.Errorf(codes.NotFound, "사용자를 찾을 수 없습니다")
    }
    
    // 내부 오류 시뮬레이션
    if req.GetName() == "error" {
        return nil, status.Errorf(codes.Internal, "내부 서버 오류")
    }
    
    // 정상 응답
    return &pb.HelloReply{Message: fmt.Sprintf("안녕하세요, %s님!", req.GetName())}, nil
}

// 클라이언트 측 오류 처리
func errorHandlingClient(client pb.GreeterClient) {
    // 다양한 시나리오 테스트
    testCases := []string{"", "admin", "unknown", "error", "정상"}
    
    for _, name := range testCases {
        log.Printf("테스트 케이스: %q", name)
        
        // RPC 호출
        resp, err := client.SayHello(context.Background(), &pb.HelloRequest{Name: name})
        
        // 오류 처리
        if err != nil {
            // gRPC 상태 코드 및 메시지 추출
            st, ok := status.FromError(err)
            if ok {
                log.Printf("오류 코드: %s", st.Code())
                log.Printf("오류 메시지: %s", st.Message())
                
                // 코드별 처리
                switch st.Code() {
                case codes.InvalidArgument:
                    log.Println("유효하지 않은 인수입니다. 이름을 입력하세요.")
                case codes.PermissionDenied:
                    log.Println("권한이 거부되었습니다. 다른 사용자로 시도하세요.")
                case codes.NotFound:
                    log.Println("사용자를 찾을 수 없습니다.")
                case codes.Internal:
                    log.Println("서버 내부 오류가 발생했습니다. 나중에 다시 시도하세요.")
                default:
                    log.Printf("처리되지 않은 오류: %v", err)
                }
            } else {
                log.Printf("gRPC 오류가 아님: %v", err)
            }
            continue
        }
        
        // 성공 응답 처리
        log.Printf("성공 응답: %s", resp.GetMessage())
    }
}

// 오류 세부 정보 추가
func detailedError() error {
    st := status.New(codes.InvalidArgument, "유효하지 않은 인수")
    
    // 세부 정보 추가
    detailedSt, err := st.WithDetails(
        &pb.ErrorDetail{
            Field:   "name",
            Message: "이름은 비어 있을 수 없습니다",
        },
        &pb.ErrorDetail{
            Field:   "age",
            Message: "나이는 0보다 커야 합니다",
        },
    )
    
    if err != nil {
        return st.Err()
    }
    
    return detailedSt.Err()
}

// 세부 정보가 있는 오류 처리
func handleDetailedError(err error) {
    st, ok := status.FromError(err)
    if !ok {
        log.Printf("gRPC 오류가 아님: %v", err)
        return
    }
    
    log.Printf("오류 코드: %s", st.Code())
    log.Printf("오류 메시지: %s", st.Message())
    
    // 세부 정보 추출
    for i, detail := range st.Details() {
        if errDetail, ok := detail.(*pb.ErrorDetail); ok {
            log.Printf("세부 정보 %d: 필드=%s, 메시지=%s", 
                i, errDetail.Field, errDetail.Message)
        }
    }
}
```

✅ **Tip:** 
- gRPC는 표준화된 에러 코드 시스템을 제공한다.
- `status` 패키지를 사용하여 에러를 생성하고 처리한다.
- 에러에 세부 정보를 첨부해 원인을 더 구체적으로 알릴 수 있다.
- 클라이언트는 `status.FromError()`를 사용하여 에러 코드와 메시지를 추출할 수 있다.
- 상황에 맞는 에러 코드와 의미 있는 에러 메시지를 함께 반환해야 한다.

---

## **7️⃣ 성능 최적화**  
gRPC 애플리케이션의 성능을 최적화하는 방법을 알아보자.

```go
import (
    "log"
    "time"
    
    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials/insecure"
    "google.golang.org/grpc/keepalive"
)

// 서버 성능 최적화
func optimizedServer() {
    // 서버 옵션 설정
    opts := []grpc.ServerOption{
        // 최대 동시 스트림 수 설정
        grpc.MaxConcurrentStreams(1000),
        
        // 초기 연결 윈도우 크기 설정 (바이트)
        grpc.InitialConnWindowSize(1 << 20), // 1MB
        
        // 초기 스트림 윈도우 크기 설정 (바이트)
        grpc.InitialWindowSize(1 << 18), // 256KB
        
        // 최대 메시지 크기 설정 (바이트)
        grpc.MaxRecvMsgSize(1 << 24), // 16MB
        grpc.MaxSendMsgSize(1 << 24), // 16MB
        
        // 연결 유지(keepalive) 설정
        grpc.KeepaliveParams(keepalive.ServerParameters{
            MaxConnectionIdle:     15 * time.Minute, // 최대 유휴 시간
            MaxConnectionAge:      30 * time.Minute, // 최대 연결 수명
            MaxConnectionAgeGrace: 5 * time.Second,  // 강제 종료 전 유예 기간
            Time:                  5 * time.Minute,  // ping 간격
            Timeout:               20 * time.Second, // ping 타임아웃
        }),
        
        // 연결 유지 정책
        grpc.KeepaliveEnforcementPolicy(keepalive.EnforcementPolicy{
            MinTime:             1 * time.Minute, // 최소 클라이언트 ping 간격
            PermitWithoutStream: true,            // 활성 스트림 없이도 keepalive 허용
        }),
    }
    
    // 최적화된 옵션으로 서버 생성
    s := grpc.NewServer(opts...)
    
    // 서비스 등록 및 서버 시작
    // ...
}

// 클라이언트 성능 최적화
func optimizedClient() {
    // 클라이언트 옵션 설정
    opts := []grpc.DialOption{
        // 전송 보안 설정 (NewClient는 이 옵션이 없으면 에러를 반환한다)
        grpc.WithTransportCredentials(insecure.NewCredentials()),

        // 초기 연결 윈도우 크기 설정
        grpc.WithInitialConnWindowSize(1 << 20), // 1MB
        
        // 초기 스트림 윈도우 크기 설정
        grpc.WithInitialWindowSize(1 << 18), // 256KB
        
        // 최대 메시지 크기 설정
        grpc.WithDefaultCallOptions(
            grpc.MaxCallRecvMsgSize(1 << 24), // 16MB
            grpc.MaxCallSendMsgSize(1 << 24), // 16MB
        ),
        
        // 연결 유지(keepalive) 설정
        grpc.WithKeepaliveParams(keepalive.ClientParameters{
            Time:                10 * time.Second, // ping 간격
            Timeout:             20 * time.Second, // ping 타임아웃
            PermitWithoutStream: true,             // 활성 스트림 없이도 keepalive 허용
        }),
    }
    
    // 최적화된 옵션으로 연결 설정
    conn, err := grpc.NewClient("localhost:50051", opts...)
    if err != nil {
        log.Fatalf("연결 실패: %v", err)
    }
    defer conn.Close()
    
    // 클라이언트 생성 및 RPC 호출
    // ...
}

// 벤치마크 함수
func benchmarkGRPC() {
    // 클라이언트 생성
    conn, err := grpc.NewClient("localhost:50051", grpc.WithTransportCredentials(insecure.NewCredentials()))
    if err != nil {
        log.Fatalf("연결 실패: %v", err)
    }
    defer conn.Close()
    
    client := pb.NewGreeterClient(conn)
    
    // 벤치마크 설정
    numRequests := 1000
    concurrency := 10
    
    // 시작 시간 기록
    start := time.Now()
    
    // 동시 요청 실행
    done := make(chan bool)
    for i := 0; i < concurrency; i++ {
        go func(workerID int) {
            for j := 0; j < numRequests/concurrency; j++ {
                // RPC 호출
                _, err := client.SayHello(context.Background(), &pb.HelloRequest{
                    Name: fmt.Sprintf("User-%d-%d", workerID, j),
                })
                
                if err != nil {
                    log.Printf("RPC 오류: %v", err)
                }
            }
            done <- true
        }(i)
    }
    
    // 모든 고루틴 완료 대기
    for i := 0; i < concurrency; i++ {
        <-done
    }
    
    // 경과 시간 계산
    elapsed := time.Since(start)
    
    // 결과 출력
    requestsPerSecond := float64(numRequests) / elapsed.Seconds()
    log.Printf("벤치마크 결과:")
    log.Printf("  총 요청: %d", numRequests)
    log.Printf("  동시성: %d", concurrency)
    log.Printf("  총 시간: %v", elapsed)
    log.Printf("  초당 요청: %.2f", requestsPerSecond)
    log.Printf("  평균 응답 시간: %.2f ms", 1000*elapsed.Seconds()/float64(numRequests))
}
```

✅ **Tip:** 
- 윈도우 크기와 메시지 크기를 조정하여 처리량을 최적화할 수 있다.
- 연결 유지(keepalive)를 설정하면 장기 연결을 더 안정적으로 유지할 수 있다.
- 동시 스트림 수를 제한하여 서버 리소스를 보호할 수 있다.
- Protocol Buffers 메시지를 최적화하여 직렬화/역직렬화 성능을 향상시킬 수 있다.
- 벤치마크로 성능을 측정하고 최적화 효과를 확인할 수 있다.
