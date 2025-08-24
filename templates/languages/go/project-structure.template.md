# Go项目结构模板

## 项目架构

### 标准Go项目结构 (推荐布局)
```
project-name/
├── cmd/                        # 主应用程序入口
│   ├── api/                    # API服务器
│   │   └── main.go
│   ├── worker/                 # 后台工作进程
│   │   └── main.go
│   └── migrate/                # 数据库迁移工具
│       └── main.go
├── internal/                   # 私有应用程序代码
│   ├── app/                    # 应用程序组装
│   │   ├── app.go
│   │   └── config.go
│   ├── handler/                # HTTP处理器
│   │   ├── user.go
│   │   ├── auth.go
│   │   └── middleware/
│   │       ├── auth.go
│   │       ├── cors.go
│   │       └── logging.go
│   ├── service/                # 业务逻辑层
│   │   ├── user.go
│   │   ├── auth.go
│   │   └── interfaces.go
│   ├── repository/             # 数据访问层
│   │   ├── user.go
│   │   ├── postgres/
│   │   │   ├── user.go
│   │   │   └── migrations/
│   │   └── redis/
│   │       └── cache.go
│   ├── model/                  # 数据模型
│   │   ├── user.go
│   │   ├── auth.go
│   │   └── errors.go
│   └── config/                 # 配置管理
│       ├── config.go
│       └── database.go
├── pkg/                        # 可公开使用的库代码
│   ├── logger/                 # 日志包
│   │   └── logger.go
│   ├── validator/              # 验证包
│   │   └── validator.go
│   ├── jwt/                    # JWT工具
│   │   └── jwt.go
│   └── database/               # 数据库工具
│       ├── postgres.go
│       └── redis.go
├── api/                        # API定义文件
│   ├── openapi.yaml           # OpenAPI规范
│   └── docs/                   # API文档
├── web/                        # Web应用资源
│   ├── static/                 # 静态文件
│   └── templates/              # 模板文件
├── scripts/                    # 构建和部署脚本
│   ├── build.sh
│   ├── deploy.sh
│   └── test.sh
├── deployments/                # 部署配置
│   ├── docker-compose.yml
│   └── kubernetes/
├── test/                       # 测试数据和工具
│   ├── fixtures/               # 测试数据
│   └── testutils/              # 测试工具
├── docs/                       # 项目文档
├── .env.example               # 环境变量示例
├── .gitignore                 # Git忽略文件
├── .golangci.yml              # Linting配置
├── go.mod                     # Go模块文件
├── go.sum                     # 依赖校验文件
├── Makefile                   # 构建任务
├── README.md                  # 项目说明
└── Dockerfile                 # Docker配置
```

## Go模块配置

### go.mod
```go
module github.com/company/project-name

go 1.21

require (
    github.com/gin-gonic/gin v1.9.1
    github.com/lib/pq v1.10.9
    github.com/redis/go-redis/v9 v9.3.0
    github.com/golang-jwt/jwt/v5 v5.1.0
    github.com/golang-migrate/migrate/v4 v4.16.2
    github.com/spf13/viper v1.17.0
    github.com/stretchr/testify v1.8.4
    github.com/swaggo/gin-swagger v1.6.0
    go.uber.org/zap v1.26.0
)

require (
    // 间接依赖项会在这里自动管理
)
```

### 主应用程序入口 (cmd/api/main.go)
```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"

    "github.com/company/project-name/internal/app"
    "github.com/company/project-name/internal/config"
    "github.com/company/project-name/pkg/logger"
)

func main() {
    // 加载配置
    cfg, err := config.Load()
    if err != nil {
        log.Fatalf("Failed to load config: %v", err)
    }

    // 初始化日志
    logger := logger.New(cfg.Logger.Level)

    // 创建应用
    app, err := app.New(cfg, logger)
    if err != nil {
        logger.Fatal("Failed to create app", zap.Error(err))
    }

    // 启动服务器
    server := &http.Server{
        Addr:    cfg.Server.Port,
        Handler: app.Handler(),
    }

    // 优雅关闭
    go func() {
        if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            logger.Fatal("Server failed to start", zap.Error(err))
        }
    }()

    logger.Info("Server started", zap.String("port", cfg.Server.Port))

    // 等待中断信号
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    logger.Info("Server shutting down...")

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        logger.Fatal("Server forced to shutdown", zap.Error(err))
    }

    logger.Info("Server exited")
}
```

## 编码规范

### 命名约定
- **包名**: 小写，单个单词 (user, auth, config)
- **结构体**: PascalCase (User, AuthRequest)
- **接口**: PascalCase，通常以-er结尾 (UserService, Validator)
- **函数/方法**: PascalCase (公开) 或 camelCase (私有)
- **常量**: PascalCase 或 UPPER_SNAKE_CASE
- **变量**: camelCase

### 项目结构最佳实践
```go
// 模型定义 (internal/model/user.go)
package model

import (
    "time"
    "github.com/google/uuid"
)

type User struct {
    ID        uuid.UUID `json:"id" db:"id"`
    Email     string    `json:"email" db:"email" validate:"required,email"`
    Username  string    `json:"username" db:"username" validate:"required,min=3,max=30"`
    Password  string    `json:"-" db:"password_hash"`
    CreatedAt time.Time `json:"created_at" db:"created_at"`
    UpdatedAt time.Time `json:"updated_at" db:"updated_at"`
}

// 服务接口定义 (internal/service/interfaces.go)
type UserService interface {
    CreateUser(ctx context.Context, req CreateUserRequest) (*User, error)
    GetUserByID(ctx context.Context, id uuid.UUID) (*User, error)
    GetUserByEmail(ctx context.Context, email string) (*User, error)
    UpdateUser(ctx context.Context, id uuid.UUID, req UpdateUserRequest) (*User, error)
    DeleteUser(ctx context.Context, id uuid.UUID) error
}

// 服务实现 (internal/service/user.go)
type userService struct {
    userRepo repository.UserRepository
    logger   *zap.Logger
}

func NewUserService(userRepo repository.UserRepository, logger *zap.Logger) UserService {
    return &userService{
        userRepo: userRepo,
        logger:   logger,
    }
}

func (s *userService) CreateUser(ctx context.Context, req CreateUserRequest) (*User, error) {
    s.logger.Info("Creating new user", zap.String("email", req.Email))
    
    // 业务逻辑实现
    user := &User{
        ID:       uuid.New(),
        Email:    req.Email,
        Username: req.Username,
        // 密码哈希等处理
    }
    
    return s.userRepo.Create(ctx, user)
}
```

## 测试策略

### 单元测试示例
```go
// internal/service/user_test.go
package service

import (
    "context"
    "testing"

    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/mock"
    "go.uber.org/zap"

    "github.com/company/project-name/internal/model"
    "github.com/company/project-name/internal/repository/mocks"
)

func TestUserService_CreateUser(t *testing.T) {
    tests := []struct {
        name          string
        request       CreateUserRequest
        mockSetup     func(*mocks.UserRepository)
        expectedError bool
    }{
        {
            name: "successful user creation",
            request: CreateUserRequest{
                Email:    "test@example.com",
                Username: "testuser",
                Password: "password123",
            },
            mockSetup: func(m *mocks.UserRepository) {
                m.On("Create", mock.Anything, mock.AnythingOfType("*model.User")).
                    Return(&model.User{}, nil)
            },
            expectedError: false,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            mockRepo := new(mocks.UserRepository)
            tt.mockSetup(mockRepo)

            service := NewUserService(mockRepo, zap.NewNop())
            
            user, err := service.CreateUser(context.Background(), tt.request)
            
            if tt.expectedError {
                assert.Error(t, err)
                assert.Nil(t, user)
            } else {
                assert.NoError(t, err)
                assert.NotNil(t, user)
            }

            mockRepo.AssertExpectations(t)
        })
    }
}
```

### Makefile构建任务
```makefile
.PHONY: build test clean lint fmt vet

# 构建变量
APP_NAME=project-name
BUILD_DIR=build
GO_VERSION=1.21

# 默认目标
all: clean fmt vet lint test build

# 构建应用
build:
	@echo "Building ${APP_NAME}..."
	@go build -o ${BUILD_DIR}/${APP_NAME} cmd/api/main.go

# 运行测试
test:
	@echo "Running tests..."
	@go test -v -race -coverprofile=coverage.out ./...
	@go tool cover -html=coverage.out -o coverage.html

# 代码格式化
fmt:
	@echo "Formatting code..."
	@go fmt ./...

# 代码检查
vet:
	@echo "Running go vet..."
	@go vet ./...

# Linting
lint:
	@echo "Running golangci-lint..."
	@golangci-lint run

# 清理构建产物
clean:
	@echo "Cleaning..."
	@rm -rf ${BUILD_DIR}
	@go clean

# 运行开发服务器
dev:
	@echo "Starting development server..."
	@air -c .air.toml

# 生成mock
generate-mocks:
	@echo "Generating mocks..."
	@go generate ./...

# 数据库迁移
migrate-up:
	@migrate -path migrations -database "postgres://user:pass@localhost/db?sslmode=disable" up

migrate-down:
	@migrate -path migrations -database "postgres://user:pass@localhost/db?sslmode=disable" down 1
```

## 部署配置

### Dockerfile
```dockerfile
# 多阶段构建
FROM golang:1.21-alpine AS builder

WORKDIR /app

# 复制依赖文件
COPY go.mod go.sum ./
RUN go mod download

# 复制源代码
COPY . .

# 构建应用
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main cmd/api/main.go

# 最终镜像
FROM alpine:3.18

RUN apk --no-cache add ca-certificates
WORKDIR /root/

# 复制构建产物
COPY --from=builder /app/main .

# 暴露端口
EXPOSE 8080

# 运行应用
CMD ["./main"]
```

### 环境配置 (.env.example)
```env
# 服务器配置
SERVER_PORT=:8080
SERVER_MODE=release

# 数据库配置
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=password
DB_NAME=project_db
DB_SSLMODE=disable

# Redis配置
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0

# JWT配置
JWT_SECRET=your-secret-key
JWT_EXPIRY=24h

# 日志配置
LOG_LEVEL=info
LOG_FORMAT=json
```

## 性能最佳实践

### 并发和性能
- 使用goroutine处理并发任务
- 实现适当的连接池
- 使用context进行超时控制
- 避免goroutine泄漏

### 内存管理
- 使用sync.Pool复用对象
- 避免不必要的内存分配
- 正确处理defer和close
- 使用pprof进行性能分析

### 生产环境优化
```go
// 性能监控
import _ "net/http/pprof"

// 在开发环境启用pprof
if cfg.Environment == "development" {
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()
}
```

---
*此模板适用于Go语言微服务和Web应用开发*