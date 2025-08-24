# Rust项目结构模板

## 项目架构

### 标准Rust项目结构
```
project-name/
├── src/                          # 源代码目录
│   ├── main.rs                   # 二进制应用入口
│   ├── lib.rs                    # 库入口（如果是库项目）
│   ├── config/                   # 配置模块
│   │   ├── mod.rs
│   │   ├── settings.rs
│   │   └── database.rs
│   ├── models/                   # 数据模型
│   │   ├── mod.rs
│   │   ├── user.rs
│   │   └── error.rs
│   ├── services/                 # 业务逻辑服务
│   │   ├── mod.rs
│   │   ├── user_service.rs
│   │   └── auth_service.rs
│   ├── handlers/                 # HTTP处理器 (对于Web应用)
│   │   ├── mod.rs
│   │   ├── user_handler.rs
│   │   └── auth_handler.rs
│   ├── middleware/               # 中间件
│   │   ├── mod.rs
│   │   ├── auth.rs
│   │   └── logging.rs
│   ├── database/                 # 数据库相关
│   │   ├── mod.rs
│   │   ├── connection.rs
│   │   └── migrations/
│   ├── utils/                    # 工具函数
│   │   ├── mod.rs
│   │   ├── validation.rs
│   │   └── crypto.rs
│   └── bin/                      # 额外的二进制文件
│       └── cli.rs
├── tests/                        # 集成测试
│   ├── common/                   # 测试公共代码
│   │   └── mod.rs
│   ├── integration_tests.rs
│   └── api_tests.rs
├── benches/                      # 性能测试
│   └── benchmark.rs
├── examples/                     # 示例代码
│   ├── basic_usage.rs
│   └── advanced_usage.rs
├── docs/                         # 文档
├── migrations/                   # 数据库迁移文件
├── static/                       # 静态文件（对于Web应用）
├── templates/                    # 模板文件
├── .env.example                  # 环境变量示例
├── .gitignore                    # Git忽略文件
├── .rustfmt.toml                 # 代码格式化配置
├── clippy.toml                   # Clippy配置
├── Cargo.toml                    # 项目配置和依赖
├── Cargo.lock                    # 依赖锁定文件
├── README.md                     # 项目说明
└── Dockerfile                    # Docker配置
```

## 项目配置

### Cargo.toml
```toml
[package]
name = "project-name"
version = "0.1.0"
edition = "2021"
authors = ["Your Name <email@example.com>"]
description = "项目描述"
license = "MIT OR Apache-2.0"
repository = "https://github.com/username/project-name"
keywords = ["web", "api", "server"]
categories = ["web-programming"]

[dependencies]
# Web框架
axum = "0.7"
tokio = { version = "1.0", features = ["full"] }
tower = "0.4"
tower-http = { version = "0.5", features = ["cors", "trace"] }

# 序列化
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# 数据库
sqlx = { version = "0.7", features = ["runtime-tokio-rustls", "postgres", "uuid", "chrono"] }

# 异步运行时
tokio = { version = "1.0", features = ["macros", "rt-multi-thread"] }

# 错误处理
anyhow = "1.0"
thiserror = "1.0"

# 日志
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }

# 配置
config = "0.14"
dotenvy = "0.15"

# 认证和安全
jsonwebtoken = "9.0"
argon2 = "0.5"

# UUID和时间
uuid = { version = "1.0", features = ["v4", "serde"] }
chrono = { version = "0.4", features = ["serde"] }

# 验证
validator = { version = "0.18", features = ["derive"] }

[dev-dependencies]
# 测试
tokio-test = "0.4"
reqwest = { version = "0.11", features = ["json"] }
testcontainers = "0.15"

# 性能测试
criterion = { version = "0.5", features = ["html_reports"] }

[build-dependencies]
# 构建时依赖

[[bin]]
name = "server"
path = "src/main.rs"

[[bin]]
name = "cli"
path = "src/bin/cli.rs"

[profile.dev]
# 开发配置
debug = true
opt-level = 0

[profile.release]
# 发布配置
debug = false
opt-level = 3
lto = true
codegen-units = 1
panic = "abort"

[profile.test]
# 测试配置
debug = true
opt-level = 1

[[bench]]
name = "benchmark"
harness = false
```

## 编码规范

### 命名约定
- **模块**: snake_case (user_service, auth_handler)
- **结构体/枚举**: PascalCase (User, UserRole)
- **函数/变量**: snake_case (get_user_by_id, user_count)
- **常量**: SCREAMING_SNAKE_CASE (MAX_RETRY_COUNT, API_BASE_URL)
- **生命周期**: 简短小写 ('a, 'static)

### 项目结构最佳实践
```rust
// src/models/user.rs
use serde::{Deserialize, Serialize};
use sqlx::FromRow;
use uuid::Uuid;
use chrono::{DateTime, Utc};
use validator::Validate;

#[derive(Debug, Clone, Serialize, Deserialize, FromRow)]
pub struct User {
    pub id: Uuid,
    pub email: String,
    pub username: String,
    #[serde(skip_serializing)]
    pub password_hash: String,
    pub is_active: bool,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, Deserialize, Validate)]
pub struct CreateUserRequest {
    #[validate(email)]
    pub email: String,
    #[validate(length(min = 3, max = 50))]
    pub username: String,
    #[validate(length(min = 8))]
    pub password: String,
}

#[derive(Debug, Deserialize, Validate)]
pub struct UpdateUserRequest {
    #[validate(email)]
    pub email: Option<String>,
    #[validate(length(min = 3, max = 50))]
    pub username: Option<String>,
}

#[derive(Debug, Serialize)]
pub struct UserResponse {
    pub id: Uuid,
    pub email: String,
    pub username: String,
    pub is_active: bool,
    pub created_at: DateTime<Utc>,
}

impl From<User> for UserResponse {
    fn from(user: User) -> Self {
        Self {
            id: user.id,
            email: user.email,
            username: user.username,
            is_active: user.is_active,
            created_at: user.created_at,
        }
    }
}
```

### 服务层示例
```rust
// src/services/user_service.rs
use anyhow::Result;
use sqlx::PgPool;
use uuid::Uuid;
use tracing::{info, error};

use crate::models::user::{User, CreateUserRequest, UpdateUserRequest};
use crate::models::error::AppError;
use crate::utils::crypto::hash_password;

#[derive(Clone)]
pub struct UserService {
    db: PgPool,
}

impl UserService {
    pub fn new(db: PgPool) -> Self {
        Self { db }
    }

    pub async fn create_user(&self, request: CreateUserRequest) -> Result<User, AppError> {
        info!("Creating new user with email: {}", request.email);

        // 检查邮箱是否已存在
        if self.get_user_by_email(&request.email).await.is_ok() {
            return Err(AppError::Conflict("Email already exists".to_string()));
        }

        let password_hash = hash_password(&request.password)?;
        let user_id = Uuid::new_v4();
        let now = chrono::Utc::now();

        let user = sqlx::query_as!(
            User,
            r#"
            INSERT INTO users (id, email, username, password_hash, is_active, created_at, updated_at)
            VALUES ($1, $2, $3, $4, $5, $6, $7)
            RETURNING *
            "#,
            user_id,
            request.email,
            request.username,
            password_hash,
            true,
            now,
            now
        )
        .fetch_one(&self.db)
        .await
        .map_err(|e| {
            error!("Failed to create user: {}", e);
            AppError::DatabaseError(e.to_string())
        })?;

        info!("User created successfully with ID: {}", user.id);
        Ok(user)
    }

    pub async fn get_user_by_id(&self, id: Uuid) -> Result<User, AppError> {
        let user = sqlx::query_as!(
            User,
            "SELECT * FROM users WHERE id = $1",
            id
        )
        .fetch_one(&self.db)
        .await
        .map_err(|e| match e {
            sqlx::Error::RowNotFound => AppError::NotFound("User not found".to_string()),
            _ => AppError::DatabaseError(e.to_string()),
        })?;

        Ok(user)
    }

    pub async fn get_user_by_email(&self, email: &str) -> Result<User, AppError> {
        let user = sqlx::query_as!(
            User,
            "SELECT * FROM users WHERE email = $1",
            email
        )
        .fetch_one(&self.db)
        .await
        .map_err(|e| match e {
            sqlx::Error::RowNotFound => AppError::NotFound("User not found".to_string()),
            _ => AppError::DatabaseError(e.to_string()),
        })?;

        Ok(user)
    }

    pub async fn update_user(&self, id: Uuid, request: UpdateUserRequest) -> Result<User, AppError> {
        let mut user = self.get_user_by_id(id).await?;

        if let Some(email) = request.email {
            user.email = email;
        }
        if let Some(username) = request.username {
            user.username = username;
        }
        user.updated_at = chrono::Utc::now();

        let updated_user = sqlx::query_as!(
            User,
            r#"
            UPDATE users 
            SET email = $1, username = $2, updated_at = $3
            WHERE id = $4
            RETURNING *
            "#,
            user.email,
            user.username,
            user.updated_at,
            id
        )
        .fetch_one(&self.db)
        .await
        .map_err(|e| AppError::DatabaseError(e.to_string()))?;

        Ok(updated_user)
    }

    pub async fn delete_user(&self, id: Uuid) -> Result<(), AppError> {
        let result = sqlx::query!("DELETE FROM users WHERE id = $1", id)
            .execute(&self.db)
            .await
            .map_err(|e| AppError::DatabaseError(e.to_string()))?;

        if result.rows_affected() == 0 {
            return Err(AppError::NotFound("User not found".to_string()));
        }

        Ok(())
    }
}
```

### 错误处理
```rust
// src/models/error.rs
use axum::{
    http::StatusCode,
    response::{IntoResponse, Response},
    Json,
};
use serde_json::json;
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("Resource not found: {0}")]
    NotFound(String),
    
    #[error("Conflict: {0}")]
    Conflict(String),
    
    #[error("Validation error: {0}")]
    ValidationError(String),
    
    #[error("Database error: {0}")]
    DatabaseError(String),
    
    #[error("Authentication error: {0}")]
    AuthError(String),
    
    #[error("Internal server error: {0}")]
    InternalError(String),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, error_message) = match self {
            AppError::NotFound(msg) => (StatusCode::NOT_FOUND, msg),
            AppError::Conflict(msg) => (StatusCode::CONFLICT, msg),
            AppError::ValidationError(msg) => (StatusCode::BAD_REQUEST, msg),
            AppError::DatabaseError(msg) => (StatusCode::INTERNAL_SERVER_ERROR, msg),
            AppError::AuthError(msg) => (StatusCode::UNAUTHORIZED, msg),
            AppError::InternalError(msg) => (StatusCode::INTERNAL_SERVER_ERROR, msg),
        };

        let body = Json(json!({
            "error": error_message,
            "status": status.as_u16()
        }));

        (status, body).into_response()
    }
}
```

## 测试策略

### 单元测试
```rust
// src/services/user_service.rs (测试模块)
#[cfg(test)]
mod tests {
    use super::*;
    use sqlx::PgPool;
    use testcontainers::{clients::Cli, images::postgres::Postgres, Container};

    async fn setup_test_db() -> PgPool {
        let docker = Cli::default();
        let postgres_image = Postgres::default();
        let container = docker.run(postgres_image);
        
        let connection_string = format!(
            "postgres://postgres:postgres@localhost:{}/postgres",
            container.get_host_port_ipv4(5432)
        );
        
        let pool = PgPool::connect(&connection_string).await.unwrap();
        
        // 运行迁移
        sqlx::migrate!("./migrations").run(&pool).await.unwrap();
        
        pool
    }

    #[tokio::test]
    async fn test_create_user_success() {
        let db = setup_test_db().await;
        let service = UserService::new(db);
        
        let request = CreateUserRequest {
            email: "test@example.com".to_string(),
            username: "testuser".to_string(),
            password: "password123".to_string(),
        };
        
        let result = service.create_user(request).await;
        
        assert!(result.is_ok());
        let user = result.unwrap();
        assert_eq!(user.email, "test@example.com");
        assert_eq!(user.username, "testuser");
        assert!(user.is_active);
    }

    #[tokio::test]
    async fn test_create_user_duplicate_email() {
        let db = setup_test_db().await;
        let service = UserService::new(db);
        
        let request = CreateUserRequest {
            email: "duplicate@example.com".to_string(),
            username: "user1".to_string(),
            password: "password123".to_string(),
        };
        
        // 第一次创建应该成功
        service.create_user(request.clone()).await.unwrap();
        
        // 第二次创建应该失败
        let result = service.create_user(request).await;
        assert!(matches!(result, Err(AppError::Conflict(_))));
    }
}
```

### 集成测试
```rust
// tests/api_tests.rs
use axum::{
    body::Body,
    http::{Request, StatusCode},
};
use project_name::app::create_app;
use serde_json::json;
use tower::ServiceExt;

#[tokio::test]
async fn test_create_user_endpoint() {
    let app = create_app().await;
    
    let request = Request::builder()
        .method("POST")
        .uri("/api/users")
        .header("content-type", "application/json")
        .body(Body::from(
            json!({
                "email": "test@example.com",
                "username": "testuser",
                "password": "password123"
            })
            .to_string(),
        ))
        .unwrap();
    
    let response = app.oneshot(request).await.unwrap();
    
    assert_eq!(response.status(), StatusCode::CREATED);
}
```

## 性能优化

### Cargo配置优化
```toml
# .cargo/config.toml
[build]
rustflags = ["-C", "target-cpu=native"]

[profile.release]
codegen-units = 1
lto = true
opt-level = 3
panic = "abort"

[profile.dev]
debug = 1
opt-level = 0

[profile.dev.package."*"]
opt-level = 3
```

### 性能测试
```rust
// benches/benchmark.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion};
use project_name::services::UserService;

fn benchmark_user_operations(c: &mut Criterion) {
    let rt = tokio::runtime::Runtime::new().unwrap();
    
    c.bench_function("create_user", |b| {
        b.to_async(&rt).iter(|| async {
            // 性能测试代码
            black_box(())
        })
    });
}

criterion_group!(benches, benchmark_user_operations);
criterion_main!(benches);
```

## 部署配置

### Dockerfile
```dockerfile
# 多阶段构建
FROM rust:1.75 AS builder

WORKDIR /app
COPY Cargo.toml Cargo.lock ./
COPY src ./src

# 构建应用
RUN cargo build --release

# 运行时镜像
FROM debian:bookworm-slim

# 安装运行时依赖
RUN apt-get update && apt-get install -y \
    ca-certificates \
    libssl3 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# 复制构建产物
COPY --from=builder /app/target/release/server ./

# 创建非root用户
RUN useradd --create-home --shell /bin/bash app
USER app

EXPOSE 8080

CMD ["./server"]
```

### 环境配置
```bash
# .env.example
RUST_LOG=info
DATABASE_URL=postgres://user:password@localhost/dbname
JWT_SECRET=your-secret-key
SERVER_HOST=0.0.0.0
SERVER_PORT=8080
REDIS_URL=redis://localhost:6379
```

## 工具配置

### .rustfmt.toml
```toml
edition = "2021"
max_width = 100
hard_tabs = false
tab_spaces = 4
newline_style = "Unix"
use_small_heuristics = "Default"
reorder_imports = true
reorder_modules = true
remove_nested_parens = true
```

### clippy.toml
```toml
# Clippy配置
avoid-breaking-exported-api = false
msrv = "1.70"
```

---
*此模板适用于Rust高性能Web服务和系统应用开发*