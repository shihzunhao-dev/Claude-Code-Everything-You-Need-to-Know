# Go Microservice — 專案 CLAUDE.md

> Go microservice 搭配 PostgreSQL、gRPC 和 Docker 的實際範例。
> 複製此檔案到你的專案根目錄並依服務自訂。

## 專案概覽

**技術棧：** Go 1.22+、PostgreSQL、gRPC + REST（grpc-gateway）、Docker、sqlc（型別安全 SQL）、Wire（依賴注入）

**架構：** 含 domain、repository、service 和 handler 層的 Clean Architecture。gRPC 作為主要傳輸協定，REST gateway 供外部客戶端使用。

## 重要規則

### Go 慣例

- 遵循 Effective Go 和 Go Code Review Comments 指南
- 使用 `errors.New` / `fmt.Errorf` 搭配 `%w` 進行 wrapping——絕不對錯誤進行字串匹配
- 不使用 `init()` 函式——在 `main()` 或建構子中明確初始化
- 不使用全域可變狀態——透過建構子傳遞依賴
- Context 必須是第一個參數，並在所有層中傳遞

### 資料庫

- 所有查詢以純 SQL 放在 `queries/` 中——sqlc 產生型別安全的 Go 程式碼
- Migration 放在 `migrations/` 中使用 golang-migrate——絕不直接修改資料庫
- 使用 `pgx.Tx` 進行多步驟操作的交易
- 所有查詢必須使用參數化佔位符（`$1`、`$2`）——絕不使用字串格式化

### 錯誤處理

- 回傳錯誤，不使用 panic——panic 僅用於真正無法恢復的情況
- 帶上 context 包裝錯誤：`fmt.Errorf("creating user: %w", err)`
- 在 `domain/errors.go` 中定義業務邏輯的 sentinel error
- 在 handler 層將 domain error 對應到 gRPC status code

```go
// Domain 層——sentinel error
var (
    ErrUserNotFound  = errors.New("user not found")
    ErrEmailTaken    = errors.New("email already registered")
)

// Handler 層——對應到 gRPC status
func toGRPCError(err error) error {
    switch {
    case errors.Is(err, domain.ErrUserNotFound):
        return status.Error(codes.NotFound, err.Error())
    case errors.Is(err, domain.ErrEmailTaken):
        return status.Error(codes.AlreadyExists, err.Error())
    default:
        return status.Error(codes.Internal, "internal error")
    }
}
```

### 程式碼風格

- 程式碼或註解中不使用 emoji
- 匯出的型別和函式必須有文件註解
- 函式保持在 50 行以下——提取輔助函式
- 所有含多個案例的邏輯使用表格驅動測試
- signal channel 優先使用 `struct{}`，不使用 `bool`

## 檔案結構

```
cmd/
  server/
    main.go              # 進入點、Wire 注入、優雅關閉
internal/
  domain/                # 業務型別和介面
    user.go              # User entity 和 repository 介面
    errors.go            # Sentinel error
  service/               # 業務邏輯
    user_service.go
    user_service_test.go
  repository/            # 資料存取（sqlc 產生 + 自訂）
    postgres/
      user_repo.go
      user_repo_test.go  # 以 testcontainer 進行整合測試
  handler/               # gRPC + REST handler
    grpc/
      user_handler.go
    rest/
      user_handler.go
  config/                # 設定載入
    config.go
proto/                   # Protobuf 定義
  user/v1/
    user.proto
queries/                 # sqlc 的 SQL 查詢
  user.sql
migrations/              # 資料庫 migration
  001_create_users.up.sql
  001_create_users.down.sql
```

## 主要模式

### Repository 介面

```go
type UserRepository interface {
    Create(ctx context.Context, user *User) error
    FindByID(ctx context.Context, id uuid.UUID) (*User, error)
    FindByEmail(ctx context.Context, email string) (*User, error)
    Update(ctx context.Context, user *User) error
    Delete(ctx context.Context, id uuid.UUID) error
}
```

### 搭配依賴注入的 Service

```go
type UserService struct {
    repo   domain.UserRepository
    hasher PasswordHasher
    logger *slog.Logger
}

func NewUserService(repo domain.UserRepository, hasher PasswordHasher, logger *slog.Logger) *UserService {
    return &UserService{repo: repo, hasher: hasher, logger: logger}
}

func (s *UserService) Create(ctx context.Context, req CreateUserRequest) (*domain.User, error) {
    existing, err := s.repo.FindByEmail(ctx, req.Email)
    if err != nil && !errors.Is(err, domain.ErrUserNotFound) {
        return nil, fmt.Errorf("checking email: %w", err)
    }
    if existing != nil {
        return nil, domain.ErrEmailTaken
    }

    hashed, err := s.hasher.Hash(req.Password)
    if err != nil {
        return nil, fmt.Errorf("hashing password: %w", err)
    }

    user := &domain.User{
        ID:       uuid.New(),
        Name:     req.Name,
        Email:    req.Email,
        Password: hashed,
    }
    if err := s.repo.Create(ctx, user); err != nil {
        return nil, fmt.Errorf("creating user: %w", err)
    }
    return user, nil
}
```

### 表格驅動測試

```go
func TestUserService_Create(t *testing.T) {
    tests := []struct {
        name    string
        req     CreateUserRequest
        setup   func(*MockUserRepo)
        wantErr error
    }{
        {
            name: "valid user",
            req:  CreateUserRequest{Name: "Alice", Email: "alice@example.com", Password: "secure123"},
            setup: func(m *MockUserRepo) {
                m.On("FindByEmail", mock.Anything, "alice@example.com").Return(nil, domain.ErrUserNotFound)
                m.On("Create", mock.Anything, mock.Anything).Return(nil)
            },
            wantErr: nil,
        },
        {
            name: "duplicate email",
            req:  CreateUserRequest{Name: "Alice", Email: "taken@example.com", Password: "secure123"},
            setup: func(m *MockUserRepo) {
                m.On("FindByEmail", mock.Anything, "taken@example.com").Return(&domain.User{}, nil)
            },
            wantErr: domain.ErrEmailTaken,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            repo := new(MockUserRepo)
            tt.setup(repo)
            svc := NewUserService(repo, &bcryptHasher{}, slog.Default())

            _, err := svc.Create(context.Background(), tt.req)

            if tt.wantErr != nil {
                assert.ErrorIs(t, err, tt.wantErr)
            } else {
                assert.NoError(t, err)
            }
        })
    }
}
```

## 環境變數

```bash
# 資料庫
DATABASE_URL=postgres://user:pass@localhost:5432/myservice?sslmode=disable

# gRPC
GRPC_PORT=50051
REST_PORT=8080

# 認證
JWT_SECRET=           # 正式環境從 vault 載入
TOKEN_EXPIRY=24h

# 可觀測性
LOG_LEVEL=info        # debug, info, warn, error
OTEL_ENDPOINT=        # OpenTelemetry collector
```

## 測試策略

```bash
/go-test             # Go 的 TDD 工作流程
/go-review           # Go 專屬程式碼審查
/go-build            # 修復 build 錯誤
```

### 測試指令

```bash
# 單元測試（快速，無外部依賴）
go test ./internal/... -short -count=1

# 整合測試（需要 Docker 執行 testcontainer）
go test ./internal/repository/... -count=1 -timeout 120s

# 含覆蓋率的所有測試
go test ./... -coverprofile=coverage.out -count=1
go tool cover -func=coverage.out  # 摘要
go tool cover -html=coverage.out  # 瀏覽器

# Race detector
go test ./... -race -count=1
```

## ECC 工作流程

```bash
# 規劃
/plan "Add rate limiting to user endpoints"

# 開發
/go-test                  # 以 Go 專屬模式進行 TDD

# 審查
/go-review                # Go 慣例、錯誤處理、並發
/security-scan            # Secrets 和漏洞

# 合併前
go vet ./...
staticcheck ./...
```

## Git 工作流程

- `feat:` 新功能，`fix:` 錯誤修復，`refactor:` 程式碼變更
- 從 `main` 建立功能分支，需要 PR
- CI：`go vet`、`staticcheck`、`go test -race`、`golangci-lint`
- 部署：在 CI 中 build Docker image，部署到 Kubernetes
