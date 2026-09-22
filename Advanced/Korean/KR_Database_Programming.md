### 📌 Go 데이터베이스 프로그래밍 가이드

---

## **1️⃣ 데이터베이스 프로그래밍**
Go에서 **데이터베이스 작업**을 수행하는 방법을 알아봅시다.  
✅ **`database/sql` 패키지와 다양한 ORM 라이브러리를 사용하여 데이터베이스를 효과적으로 다룰 수 있습니다.**  

```go
package main

import (
    "database/sql"
    "fmt"
    "log"
    "time"
    
    _ "github.com/go-sql-driver/mysql" // MySQL 드라이버
)

// 사용자 정보 구조체
type User struct {
    ID        int
    Username  string
    Email     string
    CreatedAt time.Time
    Active    bool
}

func main() {
    // 1. 데이터베이스 연결
    // "사용자명:비밀번호@tcp(호스트:포트)/데이터베이스명"
    db, err := sql.Open("mysql", "root:password@tcp(127.0.0.1:3306)/testdb?parseTime=true")
    if err != nil {
        log.Fatal("데이터베이스 연결 오류:", err)
    }
    defer db.Close() // 프로그램 종료 전 연결 닫기
    
    // 연결 확인
    if err := db.Ping(); err != nil {
        log.Fatal("데이터베이스 연결 확인 오류:", err)
    }
    fmt.Println("데이터베이스 연결 성공!")
    
    // 연결 설정
    db.SetMaxOpenConns(10)  // 최대 연결 수
    db.SetMaxIdleConns(5)   // 최대 유휴 연결 수
    db.SetConnMaxLifetime(time.Minute * 3) // 연결 최대 수명
    
    // 2. 테이블 생성
    createTable := `
    CREATE TABLE IF NOT EXISTS users (
        id INT AUTO_INCREMENT PRIMARY KEY,
        username VARCHAR(50) NOT NULL UNIQUE,
        email VARCHAR(100) NOT NULL,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        active BOOLEAN DEFAULT TRUE
    )
    `
    _, err = db.Exec(createTable)
    if err != nil {
        log.Fatal("테이블 생성 오류:", err)
    }
    fmt.Println("테이블 생성 완료")
    
    // 3. 데이터 삽입 (INSERT)
    // 기본 삽입
    result, err := db.Exec(
        "INSERT INTO users (username, email) VALUES (?, ?)",
        "gopher1", "gopher1@example.com",
    )
    if err != nil {
        log.Fatal("데이터 삽입 오류:", err)
    }
    
    // 삽입된 ID 가져오기
    id, _ := result.LastInsertId()
    fmt.Printf("새 사용자 ID: %d\n", id)
    
    // 여러 행 삽입을 위한 준비된 문장(Prepared Statement)
    stmt, err := db.Prepare("INSERT INTO users (username, email, active) VALUES (?, ?, ?)")
    if err != nil {
        log.Fatal("준비된 문장 생성 오류:", err)
    }
    defer stmt.Close()
    
    // 여러 행 삽입
    users := []struct {
        username string
        email    string
        active   bool
    }{
        {"gopher2", "gopher2@example.com", true},
        {"gopher3", "gopher3@example.com", false},
        {"gopher4", "gopher4@example.com", true},
    }
    
    for _, user := range users {
        _, err := stmt.Exec(user.username, user.email, user.active)
        if err != nil {
            log.Printf("사용자 %s 삽입 오류: %v\n", user.username, err)
        }
    }
    fmt.Println("여러 사용자 삽입 완료")
    
    // 4. 데이터 조회 (SELECT)
    // 단일 행 조회
    var user User
    err = db.QueryRow("SELECT id, username, email, created_at, active FROM users WHERE id = ?", id).
        Scan(&user.ID, &user.Username, &user.Email, &user.CreatedAt, &user.Active)
    if err != nil {
        log.Fatal("단일 행 조회 오류:", err)
    }
    fmt.Printf("조회된 사용자: ID=%d, 이름=%s, 이메일=%s, 생성일=%v, 활성=%v\n",
        user.ID, user.Username, user.Email, user.CreatedAt, user.Active)
    
    // 여러 행 조회
    rows, err := db.Query("SELECT id, username, email, created_at, active FROM users WHERE active = ?", true)
    if err != nil {
        log.Fatal("여러 행 조회 오류:", err)
    }
    defer rows.Close() // 반드시 닫아야 함
    
    fmt.Println("\n활성 사용자 목록:")
    for rows.Next() {
        var u User
        if err := rows.Scan(&u.ID, &u.Username, &u.Email, &u.CreatedAt, &u.Active); err != nil {
            log.Fatal("행 스캔 오류:", err)
        }
        fmt.Printf("- ID: %d, 이름: %s, 이메일: %s\n", u.ID, u.Username, u.Email)
    }
    
    // rows.Err()로 반복 중 발생한 오류 확인
    if err := rows.Err(); err != nil {
        log.Fatal("행 반복 오류:", err)
    }
    
    // 5. 데이터 수정 (UPDATE)
    result, err = db.Exec(
        "UPDATE users SET email = ? WHERE username = ?",
        "updated_gopher1@example.com", "gopher1",
    )
    if err != nil {
        log.Fatal("데이터 수정 오류:", err)
    }
    
    rowsAffected, _ := result.RowsAffected()
    fmt.Printf("\n수정된 행 수: %d\n", rowsAffected)
    
    // 6. 데이터 삭제 (DELETE)
    result, err = db.Exec("DELETE FROM users WHERE active = ?", false)
    if err != nil {
        log.Fatal("데이터 삭제 오류:", err)
    }
    
    rowsAffected, _ = result.RowsAffected()
    fmt.Printf("삭제된 행 수: %d\n", rowsAffected)
    
    // 7. 트랜잭션 사용
    tx, err := db.Begin()
    if err != nil {
        log.Fatal("트랜잭션 시작 오류:", err)
    }
    
    // 트랜잭션 내에서 여러 작업 수행
    _, err1 := tx.Exec("INSERT INTO users (username, email) VALUES (?, ?)", 
        "tx_user1", "tx_user1@example.com")
    _, err2 := tx.Exec("UPDATE users SET email = ? WHERE username = ?", 
        "tx_updated@example.com", "gopher2")
    
    // 오류 확인 후 커밋 또는 롤백
    if err1 != nil || err2 != nil {
        tx.Rollback()
        fmt.Println("트랜잭션 롤백됨")
    } else {
        tx.Commit()
        fmt.Println("트랜잭션 커밋됨")
    }
}
```

✅ **Tip:**
- `sql.Open()`은 실제로 연결을 확인하지 않으므로, `db.Ping()`으로 연결을 검증해야 합니다.
- `defer db.Close()`로 리소스 누수를 방지합니다.
- prepared statement(준비된 SQL 문)는 SQL 인젝션 공격을 방지하고 성능을 향상시킵니다.
- `rows.Close()`를 호출하지 않으면 연결이 누수될 수 있습니다.
- `rows.Next()`와 `rows.Scan()`을 사용하여 결과 집합을 반복 처리합니다.
- 트랜잭션을 사용하여 여러 작업을 원자적으로 처리할 수 있습니다.
- `parseTime=true` 매개변수로 MySQL의 시간 값을 Go의 `time.Time`으로 자동 변환할 수 있습니다.
- 연결 풀 설정(`SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`)은 성능에 중요합니다.

---

## **🔟 ORM 사용하기**
**ORM(Object-Relational Mapping)** 라이브러리를 사용하면 SQL 쿼리 없이 객체 지향적으로 데이터베이스를 다룰 수 있습니다.  
✅ **Go에서는 GORM, SQLBoiler, XORM 등 다양한 ORM 라이브러리를 사용할 수 있습니다.**  

```go
package main

import (
    "fmt"
    "log"
    "time"
    
    "gorm.io/driver/sqlite"
    "gorm.io/gorm"
    "gorm.io/gorm/logger"
)

// 모델 정의
type Product struct {
    ID        uint      `gorm:"primaryKey"`
    Code      string    `gorm:"size:20;uniqueIndex;not null"`
    Name      string    `gorm:"size:100;not null"`
    Price     float64   `gorm:"type:decimal(10,2);not null"`
    Stock     int       `gorm:"default:0"`
    CreatedAt time.Time
    UpdatedAt time.Time
    DeletedAt gorm.DeletedAt `gorm:"index"` // 소프트 삭제 지원
    
    Categories []Category `gorm:"many2many:product_categories;"`
}

type Category struct {
    ID   uint   `gorm:"primaryKey"`
    Name string `gorm:"size:50;uniqueIndex;not null"`
    
    Products []Product `gorm:"many2many:product_categories;"`
}

type Order struct {
    ID        uint      `gorm:"primaryKey"`
    OrderNo   string    `gorm:"size:30;uniqueIndex;not null"`
    UserID    uint      `gorm:"index;not null"`
    Status    string    `gorm:"size:20;default:'pending'"`
    TotalAmount float64 `gorm:"type:decimal(12,2);not null"`
    CreatedAt time.Time
    
    OrderItems []OrderItem
}

type OrderItem struct {
    ID        uint    `gorm:"primaryKey"`
    OrderID   uint    `gorm:"index;not null"`
    ProductID uint    `gorm:"index;not null"`
    Quantity  int     `gorm:"not null"`
    Price     float64 `gorm:"type:decimal(10,2);not null"`
    
    Product Product `gorm:"foreignKey:ProductID"`
}

func main() {
    // 1. 데이터베이스 연결
    db, err := gorm.Open(sqlite.Open("test.db"), &gorm.Config{
        Logger: logger.Default.LogMode(logger.Info), // SQL 로깅 활성화
    })
    if err != nil {
        log.Fatal("데이터베이스 연결 오류:", err)
    }
    
    // 2. 마이그레이션 (테이블 자동 생성)
    db.AutoMigrate(&Product{}, &Category{}, &Order{}, &OrderItem{})
    fmt.Println("마이그레이션 완료")
    
    // 3. 데이터 생성 (Create)
    // 카테고리 생성
    categories := []Category{
        {Name: "전자제품"},
        {Name: "의류"},
        {Name: "식품"},
    }
    
    for i := range categories {
        db.Create(&categories[i])
    }
    
    // 제품 생성
    product := Product{
        Code:  "P001",
        Name:  "스마트폰",
        Price: 1000000,
        Stock: 50,
        Categories: []Category{categories[0]}, // 전자제품 카테고리 연결
    }
    
    result := db.Create(&product)
    if result.Error != nil {
        log.Fatal("제품 생성 오류:", result.Error)
    }
    fmt.Printf("제품 생성됨: ID=%d, 이름=%s\n", product.ID, product.Name)
    
    // 여러 제품 한 번에 생성
    products := []Product{
        {Code: "P002", Name: "노트북", Price: 1500000, Stock: 30, Categories: []Category{categories[0]}},
        {Code: "P003", Name: "티셔츠", Price: 30000, Stock: 100, Categories: []Category{categories[1]}},
        {Code: "P004", Name: "과자", Price: 2500, Stock: 200, Categories: []Category{categories[2]}},
    }
    
    db.Create(&products)
    fmt.Println("여러 제품 생성 완료")
    
    // 4. 데이터 조회 (Read)
    // 단일 레코드 조회
    var foundProduct Product
    db.First(&foundProduct, "code = ?", "P001") // ID로 조회: db.First(&product, 1)
    fmt.Printf("\n조회된 제품: %s, 가격: %.0f원\n", foundProduct.Name, foundProduct.Price)
    
    // 여러 레코드 조회
    var allProducts []Product
    db.Find(&allProducts)
    fmt.Printf("전체 제품 수: %d\n", len(allProducts))
    
    // 조건부 조회
    var expensiveProducts []Product
    db.Where("price > ?", 50000).Find(&expensiveProducts)
    fmt.Println("\n고가 제품 목록:")
    for _, p := range expensiveProducts {
        fmt.Printf("- %s: %.0f원\n", p.Name, p.Price)
    }
    
    // 관계 조회 (Preload)
    var productWithCategories Product
    db.Preload("Categories").First(&productWithCategories, "code = ?", "P001")
    fmt.Printf("\n제품 '%s'의 카테고리:\n", productWithCategories.Name)
    for _, c := range productWithCategories.Categories {
        fmt.Printf("- %s\n", c.Name)
    }
    
    // 5. 데이터 수정 (Update)
    // 단일 필드 수정
    db.Model(&Product{}).Where("code = ?", "P001").Update("price", 1100000)
    
    // 여러 필드 수정
    db.Model(&Product{}).Where("code = ?", "P002").Updates(map[string]interface{}{
        "price": 1600000,
        "stock": 25,
    })
    
    // 구조체로 수정 (zero 값은 무시됨)
    db.Model(&foundProduct).Updates(Product{Price: 1200000, Stock: 45})
    
    // 모든 필드 수정 (zero 값 포함)
    foundProduct.Price = 1250000
    foundProduct.Stock = 40
    db.Model(&foundProduct).Select("*").Updates(foundProduct)
    
    fmt.Println("\n제품 가격 수정 완료")
    
    // 6. 데이터 삭제 (Delete)
    // 소프트 삭제 (DeletedAt 필드에 시간 기록)
    db.Delete(&Product{}, "code = ?", "P004")
    
    // 영구 삭제
    db.Unscoped().Delete(&Product{}, "code = ?", "P003")
    
    fmt.Println("제품 삭제 완료")
    
    // 7. 트랜잭션 사용
    err = db.Transaction(func(tx *gorm.DB) error {
        // 주문 생성
        order := Order{
            OrderNo:     "ORD-2023-001",
            UserID:      1,
            TotalAmount: 1250000,
            OrderItems: []OrderItem{
                {
                    ProductID: foundProduct.ID,
                    Quantity:  1,
                    Price:     foundProduct.Price,
                },
            },
        }
        
        if err := tx.Create(&order).Error; err != nil {
            return err
        }
        
        // 재고 감소
        if err := tx.Model(&Product{}).Where("id = ?", foundProduct.ID).
            Update("stock", gorm.Expr("stock - ?", 1)).Error; err != nil {
            return err
        }
        
        return nil
    })
    
    if err != nil {
        log.Fatal("트랜잭션 오류:", err)
    }
    
    fmt.Println("\n주문 생성 및 재고 업데이트 완료")
    
    // 8. 고급 쿼리
    // 집계 함수
    type Result struct {
        CategoryName string
        TotalProducts int
        AvgPrice     float64
    }
    
    var results []Result
    db.Table("categories").
        Select("categories.name as category_name, COUNT(products.id) as total_products, AVG(products.price) as avg_price").
        Joins("LEFT JOIN product_categories ON categories.id = product_categories.category_id").
        Joins("LEFT JOIN products ON product_categories.product_id = products.id").
        Where("products.deleted_at IS NULL").
        Group("categories.id").
        Find(&results)
    
    fmt.Println("\n카테고리별 통계:")
    for _, r := range results {
        fmt.Printf("- %s: 제품 수=%d, 평균가격=%.0f원\n", 
            r.CategoryName, r.TotalProducts, r.AvgPrice)
    }
}
```

✅ **Tip:**
- GORM은 Go에서 가장 인기 있는 ORM 라이브러리 중 하나입니다.
- `gorm:"tag"`를 사용하여 필드 속성을 정의할 수 있습니다.
- `AutoMigrate()`로 모델에 맞게 테이블을 자동 생성할 수 있습니다.
- `Preload()`를 사용하여 관계된 데이터를 함께 로드할 수 있습니다.
- GORM은 기본적으로 소프트 삭제를 지원합니다(`DeletedAt` 필드).
- 트랜잭션을 사용하여 여러 작업을 원자적으로 처리할 수 있습니다.
- 복잡한 쿼리는 Raw SQL이나 고급 쿼리 빌더를 사용할 수 있습니다.
- 관계 정의(`has many`, `belongs to`, `many to many` 등)를 통해 객체 간 관계를 표현할 수 있습니다.
- 콜백(`BeforeSave`, `AfterCreate` 등)을 사용하여 모델 라이프사이클에 훅을 추가할 수 있습니다.
- 대량의 데이터를 처리할 때는 배치 처리와 커서 기반 페이지네이션을 고려해야 합니다.

-------------------

<br/>

## **1️⃣1️⃣ MySQL 데이터베이스 프로그래밍**
Go에서 **MySQL 데이터베이스**를 사용하는 방법을 자세히 알아봅시다.  
✅ **`database/sql` 패키지와 MySQL 드라이버를 함께 사용하여 데이터베이스 작업을 수행할 수 있습니다.**  

```go
package main

import (
    "database/sql"
    "fmt"
    "log"
    _ "github.com/go-sql-driver/mysql" // MySQL 드라이버
)

func main() {
    // MySQL 연결 설정
    // "사용자명:비밀번호@tcp(호스트:포트)/데이터베이스명"
    db, err := sql.Open("mysql", "root:password@tcp(127.0.0.1:3306)/testdb")
    if err != nil {
        log.Fatal("데이터베이스 연결 오류:", err)
    }
    defer db.Close() // 프로그램 종료 전 연결 닫기
    
    // 연결 확인 (실제 연결 시도)
    if err := db.Ping(); err != nil {
        log.Fatal("데이터베이스 연결 확인 오류:", err)
    }
    fmt.Println("MySQL 데이터베이스 연결 성공!")
    
    // 1. 단일 행 쿼리 (QueryRow)
    var name string
    err = db.QueryRow("SELECT name FROM users WHERE id = ?", 1).Scan(&name)
    if err != nil {
        if err == sql.ErrNoRows {
            fmt.Println("해당 ID의 사용자가 없습니다.")
        } else {
            log.Fatal("쿼리 오류:", err)
        }
    } else {
        fmt.Printf("사용자 이름: %s\n", name)
    }
    
    // 2. 복수 행 쿼리 (Query)
    rows, err := db.Query("SELECT id, name, email FROM users WHERE active = ?", true)
    if err != nil {
        log.Fatal("쿼리 오류:", err)
    }
    defer rows.Close() // 반드시 닫아야 함
    
    fmt.Println("\n활성 사용자 목록:")
    for rows.Next() {
        var id int
        var name, email string
        if err := rows.Scan(&id, &name, &email); err != nil {
            log.Fatal("행 스캔 오류:", err)
        }
        fmt.Printf("ID: %d, 이름: %s, 이메일: %s\n", id, name, email)
    }
    
    // rows.Err()로 반복 중 발생한 오류 확인
    if err := rows.Err(); err != nil {
        log.Fatal("행 반복 오류:", err)
    }
    
    // 3. 데이터 삽입 (INSERT)
    result, err := db.Exec(
        "INSERT INTO users (name, email, active) VALUES (@p1, @p2, ?)",
        "홍길동", "hong@example.com", true,
    )
    if err != nil {
        log.Fatal("삽입 오류:", err)
    }
    
    // 삽입된 ID 가져오기
    lastID, err := result.LastInsertId()
    if err != nil {
        log.Fatal("LastInsertId 오류:", err)
    }
    fmt.Printf("\n새 사용자 ID: %d\n", lastID)
    
    // 영향받은 행 수 확인
    rowsAffected, err := result.RowsAffected()
    if err != nil {
        log.Fatal("RowsAffected 오류:", err)
    }
    fmt.Printf("영향받은 행 수: %d\n", rowsAffected)
    
    // 4. Prepared Statement 사용
    stmt, err := db.Prepare("INSERT INTO users (name, email, active) VALUES (@p1, @p2, ?)")
    if err != nil {
        log.Fatal("Prepared Statement 생성 오류:", err)
    }
    defer stmt.Close()
    
    // Prepared Statement 여러 번 실행
    users := []struct {
        name   string
        email  string
        active bool
    }{
        {"김철수", "kim@example.com", true},
        {"이영희", "lee@example.com", false},
        {"박지민", "park@example.com", true},
    }
    
    for _, user := range users {
        _, err := stmt.Exec(user.name, user.email, user.active)
        if err != nil {
            log.Printf("사용자 %s 삽입 오류: %v\n", user.name, err)
        } else {
            fmt.Printf("사용자 %s 삽입 성공\n", user.name)
        }
    }
    
    // 5. 트랜잭션 사용
    tx, err := db.Begin()
    if err != nil {
        log.Fatal("트랜잭션 시작 오류:", err)
    }
    
    // 트랜잭션 내에서 여러 작업 수행
    _, err1 := tx.Exec("UPDATE users SET active = ? WHERE name = ?", false, "홍길동")
    _, err2 := tx.Exec("INSERT INTO logs (user_id, action) VALUES (?, ?)", lastID, "비활성화")
    
    // 오류 확인 후 커밋 또는 롤백
    if err1 != nil || err2 != nil {
        tx.Rollback()
        fmt.Println("트랜잭션 롤백됨")
    } else {
        err = tx.Commit()
        if err != nil {
            log.Fatal("트랜잭션 커밋 오류:", err)
        }
        fmt.Println("트랜잭션 커밋됨")
    }
}
```

✅ **Tip:**
- MySQL 드라이버는 `github.com/go-sql-driver/mysql`를 사용합니다.
- `sql.Open()`은 실제 연결을 확인하지 않으므로, `db.Ping()`으로 연결을 검증해야 합니다.
- `QueryRow()`는 단일 행을 반환할 때, `Query()`는 여러 행을 반환할 때 사용합니다.
- `rows.Close()`를 호출하지 않으면 연결이 누수될 수 있습니다.
- `Prepare()`를 사용하면 SQL 인젝션을 방지하고 성능을 향상시킬 수 있습니다.
- `LastInsertId()`로 새로 삽입된 행의 ID를 가져올 수 있습니다.
- `RowsAffected()`로 영향받은 행 수를 확인할 수 있습니다.
- 트랜잭션은 `Begin()`, `Commit()`, `Rollback()`을 사용하여 관리합니다.
- `parseTime=true` 매개변수로 MySQL의 시간 값을 Go의 `time.Time`으로 자동 변환할 수 있습니다.

## **2️⃣ MS SQL Server 데이터베이스 프로그래밍**
Go에서 **Microsoft SQL Server**를 사용하는 방법을 알아봅시다.  
✅ **`database/sql` 패키지와 MSSQL 드라이버를 함께 사용하여 SQL Server 데이터베이스 작업을 수행할 수 있습니다.**  

```go
package main

import (
    "database/sql"
    "fmt"
    "log"
    _ "github.com/microsoft/go-mssqldb" // MSSQL 드라이버
)

func main() {
    // MSSQL 연결 설정
    // "server=호스트;user id=사용자명;password=비밀번호;database=데이터베이스명"
    connString := "server=localhost;user id=sa;password=yourpassword;database=testdb"
    db, err := sql.Open("mssql", connString)
    if err != nil {
        log.Fatal("데이터베이스 연결 오류:", err)
    }
    defer db.Close() // 프로그램 종료 전 연결 닫기
    
    // 연결 확인
    if err := db.Ping(); err != nil {
        log.Fatal("데이터베이스 연결 확인 오류:", err)
    }
    fmt.Println("SQL Server 데이터베이스 연결 성공!")
    
    // 1. 테이블 생성
    _, err = db.Exec(`
    IF NOT EXISTS (SELECT * FROM sysobjects WHERE name='employees' AND xtype='U')
    CREATE TABLE employees (
        id INT IDENTITY(1,1) PRIMARY KEY,
        name NVARCHAR(100) NOT NULL,
        department NVARCHAR(50) NOT NULL,
        salary MONEY NOT NULL,
        hire_date DATETIME DEFAULT GETDATE()
    )
    `)
    if err != nil {
        log.Fatal("테이블 생성 오류:", err)
    }
    fmt.Println("테이블 생성 완료")
    
    // 2. 데이터 삽입 (INSERT)
    result, err := db.Exec(
        "INSERT INTO employees (name, department, salary) VALUES (@p1, @p2, @p3)",
        "김상무", "영업부", 5000000,
    )
    if err != nil {
        log.Fatal("삽입 오류:", err)
    }
    
    // 영향받은 행 수 확인
    rowsAffected, _ := result.RowsAffected()
    fmt.Printf("영향받은 행 수: %d\n", rowsAffected)
    
    // 3. Prepared Statement 사용
    stmt, err := db.Prepare("INSERT INTO employees (name, department, salary) VALUES (@p1, @p2, @p3)")
    if err != nil {
        log.Fatal("Prepared Statement 생성 오류:", err)
    }
    defer stmt.Close()
    
    // Prepared Statement 여러 번 실행
    employees := []struct {
        name       string
        department string
        salary     float64
    }{
        {"이부장", "인사부", 4500000},
        {"박과장", "개발부", 4000000},
        {"최대리", "마케팅부", 3500000},
    }
    
    for _, emp := range employees {
        _, err := stmt.Exec(emp.name, emp.department, emp.salary)
        if err != nil {
            log.Printf("직원 %s 삽입 오류: %v\n", emp.name, err)
        } else {
            fmt.Printf("직원 %s 삽입 성공\n", emp.name)
        }
    }
    
    // 4. 단일 행 쿼리 (QueryRow)
    var name string
    var department string
    var salary float64
    err = db.QueryRow("SELECT name, department, salary FROM employees WHERE department = @p1", "개발부").
        Scan(&name, &department, &salary)
    if err != nil {
        if err == sql.ErrNoRows {
            fmt.Println("해당 부서의 직원이 없습니다.")
        } else {
            log.Fatal("쿼리 오류:", err)
        }
    } else {
        fmt.Printf("\n개발부 직원: %s, 급여: %.0f원\n", name, salary)
    }
    
    // 5. 복수 행 쿼리 (Query)
    rows, err := db.Query("SELECT id, name, department, salary FROM employees WHERE salary > @p1", 3800000)
    if err != nil {
        log.Fatal("쿼리 오류:", err)
    }
    defer rows.Close() // 반드시 닫아야 함
    
    fmt.Println("\n고액연봉 직원 목록:")
    for rows.Next() {
        var id int
        var name, department string
        var salary float64
        if err := rows.Scan(&id, &name, &department, &salary); err != nil {
            log.Fatal("행 스캔 오류:", err)
        }
        fmt.Printf("ID: %d, 이름: %s, 부서: %s, 급여: %.0f원\n", id, name, department, salary)
    }
    
    // rows.Err()로 반복 중 발생한 오류 확인
    if err := rows.Err(); err != nil {
        log.Fatal("행 반복 오류:", err)
    }
    
    // 6. 트랜잭션 사용
    tx, err := db.Begin()
    if err != nil {
        log.Fatal("트랜잭션 시작 오류:", err)
    }
    
    // 트랜잭션 내에서 여러 작업 수행
    _, err1 := tx.Exec("UPDATE employees SET salary = salary * 1.1 WHERE department = @p1", "영업부")
    _, err2 := tx.Exec("INSERT INTO employees (name, department, salary) VALUES (@p1, @p2, @p3)", 
                      "신입사원", "영업부", 3000000)
    
    // 오류 확인 후 커밋 또는 롤백
    if err1 != nil || err2 != nil {
        tx.Rollback()
        fmt.Println("트랜잭션 롤백됨")
    } else {
        err = tx.Commit()
        if err != nil {
            log.Fatal("트랜잭션 커밋 오류:", err)
        }
        fmt.Println("트랜잭션 커밋됨 - 영업부 급여 인상 및 신입사원 추가")
    }
}
```

✅ **Tip:**
- MSSQL 드라이버는 `github.com/microsoft/go-mssqldb`를 사용합니다.
- SQL Server에서는 매개변수를 `@p1`, `@p2` 형식으로 사용합니다.
- `IDENTITY` 열은 자동 증가하는 기본 키를 정의합니다.
- `NVARCHAR`는 유니코드 문자열을 저장하는 데 사용됩니다.
- `MONEY` 데이터 타입은 통화 값을 저장하는 데 적합합니다.
- `GETDATE()`는 현재 날짜와 시간을 반환하는 SQL Server 함수입니다.
- SQL Server는 트랜잭션 격리 수준을 세밀하게 제어할 수 있습니다.
- 대량의 데이터를 처리할 때는 일괄 처리(Batch Processing)를 고려하세요.
- 복잡한 쿼리는 저장 프로시저(Stored Procedure)를 사용하는 것이 좋습니다.
- 연결 문자열에 `app name`을 지정하면 SQL Server 프로파일러에서 식별하기 쉽습니다.
