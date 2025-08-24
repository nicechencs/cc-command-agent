# Python项目结构模板

## 项目架构

### FastAPI/Django项目结构
```
project-name/
├── app/                        # 主应用目录
│   ├── __init__.py
│   ├── main.py                 # FastAPI应用入口
│   ├── core/                   # 核心配置和工具
│   │   ├── __init__.py
│   │   ├── config.py           # 配置管理
│   │   ├── security.py         # 安全相关
│   │   ├── database.py         # 数据库连接
│   │   └── exceptions.py       # 自定义异常
│   ├── api/                    # API路由
│   │   ├── __init__.py
│   │   ├── deps.py             # 依赖注入
│   │   ├── v1/                 # API版本1
│   │   │   ├── __init__.py
│   │   │   ├── api.py          # 路由聚合
│   │   │   └── endpoints/      # 具体端点
│   │   │       ├── __init__.py
│   │   │       ├── users.py
│   │   │       └── auth.py
│   ├── models/                 # 数据模型
│   │   ├── __init__.py
│   │   ├── base.py             # 基础模型
│   │   ├── user.py             # 用户模型
│   │   └── mixins.py           # 模型混入
│   ├── schemas/                # Pydantic模式
│   │   ├── __init__.py
│   │   ├── user.py             # 用户相关模式
│   │   ├── auth.py             # 认证相关模式
│   │   └── base.py             # 基础模式
│   ├── services/               # 业务逻辑服务
│   │   ├── __init__.py
│   │   ├── user_service.py     # 用户服务
│   │   ├── auth_service.py     # 认证服务
│   │   └── email_service.py    # 邮件服务
│   ├── crud/                   # 数据库操作
│   │   ├── __init__.py
│   │   ├── base.py             # 基础CRUD
│   │   ├── user.py             # 用户CRUD
│   │   └── auth.py             # 认证CRUD
│   └── utils/                  # 工具函数
│       ├── __init__.py
│       ├── validators.py       # 验证器
│       ├── helpers.py          # 助手函数
│       └── decorators.py       # 装饰器
├── tests/                      # 测试目录
│   ├── __init__.py
│   ├── conftest.py             # pytest配置
│   ├── test_main.py            # 主要测试
│   ├── api/                    # API测试
│   │   ├── __init__.py
│   │   └── test_users.py
│   ├── crud/                   # CRUD测试
│   │   ├── __init__.py
│   │   └── test_user.py
│   ├── services/               # 服务测试
│   │   ├── __init__.py
│   │   └── test_user_service.py
│   └── utils/                  # 工具测试
│       ├── __init__.py
│       └── test_validators.py
├── alembic/                    # 数据库迁移
│   ├── versions/               # 迁移版本
│   ├── env.py                  # 迁移环境
│   └── script.py.mako          # 迁移模板
├── docs/                       # 项目文档
├── scripts/                    # 脚本文件
│   ├── start.sh                # 启动脚本
│   ├── test.sh                 # 测试脚本
│   └── deploy.sh               # 部署脚本
├── .env.example               # 环境变量示例
├── .gitignore                 # Git忽略文件
├── .pre-commit-config.yaml    # pre-commit配置
├── pyproject.toml             # 项目配置
├── requirements.txt           # 生产依赖
├── requirements-dev.txt       # 开发依赖
├── Dockerfile                 # Docker配置
├── docker-compose.yml         # Docker Compose
└── README.md                  # 项目说明
```

## 项目配置

### pyproject.toml
```toml
[build-system]
requires = ["poetry-core>=1.0.0"]
build-backend = "poetry.core.masonry.api"

[tool.poetry]
name = "project-name"
version = "1.0.0"
description = "项目描述"
authors = ["Your Name <email@example.com>"]
readme = "README.md"
packages = [{include = "app"}]

[tool.poetry.dependencies]
python = "^3.11"
fastapi = "^0.104.0"
uvicorn = {extras = ["standard"], version = "^0.24.0"}
sqlalchemy = "^2.0.0"
alembic = "^1.12.0"
psycopg2-binary = "^2.9.0"
pydantic = {extras = ["email"], version = "^2.5.0"}
pydantic-settings = "^2.1.0"
python-jose = {extras = ["cryptography"], version = "^3.3.0"}
passlib = {extras = ["bcrypt"], version = "^1.7.0"} 
python-multipart = "^0.0.6"
redis = "^5.0.0"
celery = "^5.3.0"
requests = "^2.31.0"

[tool.poetry.group.dev.dependencies]
pytest = "^7.4.0"
pytest-asyncio = "^0.21.0"
pytest-cov = "^4.1.0"
httpx = "^0.25.0"
black = "^23.9.0"
isort = "^5.12.0"
flake8 = "^6.1.0"
mypy = "^1.6.0"
pre-commit = "^3.5.0"

[tool.black]
line-length = 88
target-version = ['py311']
include = '\.pyi?$'
extend-exclude = '''
/(
  # directories
  \.eggs
  | \.git
  | \.hg
  | \.mypy_cache
  | \.tox
  | \.venv
  | build
  | dist
)/
'''

[tool.isort]
profile = "black"
multi_line_output = 3
line_length = 88

[tool.mypy]
python_version = "3.11"
check_untyped_defs = true
disallow_any_generics = true
disallow_incomplete_defs = true
disallow_untyped_defs = true
no_implicit_optional = true
warn_redundant_casts = true
warn_unused_ignores = true

[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = "-v --cov=app --cov-report=html --cov-report=term-missing"
asyncio_mode = "auto"
```

### FastAPI应用入口 (app/main.py)
```python
from fastapi import FastAPI, Request
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware
from fastapi.responses import JSONResponse
import time
import logging

from app.api.v1.api import api_router
from app.core.config import settings
from app.core.exceptions import CustomException

# 配置日志
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s"
)
logger = logging.getLogger(__name__)

# 创建FastAPI应用
app = FastAPI(
    title=settings.PROJECT_NAME,
    version=settings.VERSION,
    description=settings.DESCRIPTION,
    openapi_url=f"{settings.API_V1_STR}/openapi.json",
    docs_url=f"{settings.API_V1_STR}/docs",
    redoc_url=f"{settings.API_V1_STR}/redoc",
)

# 中间件配置
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_HOSTS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=settings.ALLOWED_HOSTS
)

# 请求处理时间中间件
@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start_time = time.time()
    response = await call_next(request)
    process_time = time.time() - start_time
    response.headers["X-Process-Time"] = str(process_time)
    return response

# 异常处理器
@app.exception_handler(CustomException)
async def custom_exception_handler(request: Request, exc: CustomException):
    return JSONResponse(
        status_code=exc.status_code,
        content={"detail": exc.detail, "error_code": exc.error_code}
    )

# 路由配置
app.include_router(api_router, prefix=settings.API_V1_STR)

# 健康检查
@app.get("/health")
async def health_check():
    return {"status": "healthy", "timestamp": time.time()}

# 应用启动事件
@app.on_event("startup")
async def startup_event():
    logger.info(f"Starting {settings.PROJECT_NAME}")

# 应用关闭事件
@app.on_event("shutdown")
async def shutdown_event():
    logger.info(f"Shutting down {settings.PROJECT_NAME}")

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "app.main:app",
        host="0.0.0.0",
        port=8000,
        reload=True
    )
```

## 编码规范

### 命名约定
- **模块和包**: 小写下划线 (user_service, auth_utils)
- **类名**: PascalCase (UserService, AuthManager)
- **函数和变量**: snake_case (get_user_by_id, user_name)
- **常量**: UPPER_SNAKE_CASE (API_BASE_URL, MAX_RETRY_COUNT)
- **私有成员**: 前缀下划线 (_private_method, __private_attr)

### Pydantic模式示例
```python
# app/schemas/user.py
from datetime import datetime
from typing import Optional
from pydantic import BaseModel, EmailStr, Field, ConfigDict

class UserBase(BaseModel):
    email: EmailStr
    username: str = Field(..., min_length=3, max_length=50)
    full_name: Optional[str] = Field(None, max_length=100)
    is_active: bool = True

class UserCreate(UserBase):
    password: str = Field(..., min_length=8, max_length=100)

class UserUpdate(BaseModel):
    email: Optional[EmailStr] = None
    username: Optional[str] = Field(None, min_length=3, max_length=50)
    full_name: Optional[str] = Field(None, max_length=100)
    is_active: Optional[bool] = None

class UserInDBBase(UserBase):
    model_config = ConfigDict(from_attributes=True)
    
    id: int
    created_at: datetime
    updated_at: datetime

class User(UserInDBBase):
    pass

class UserInDB(UserInDBBase):
    hashed_password: str
```

### 服务层示例
```python
# app/services/user_service.py
from typing import Optional, List
from sqlalchemy.orm import Session
from fastapi import HTTPException, status

from app.crud.user import user_crud
from app.schemas.user import UserCreate, UserUpdate
from app.models.user import User
from app.core.security import get_password_hash, verify_password

class UserService:
    def __init__(self, db: Session):
        self.db = db
    
    async def create_user(self, user_create: UserCreate) -> User:
        """创建新用户"""
        # 检查邮箱是否已存在
        existing_user = await user_crud.get_by_email(self.db, user_create.email)
        if existing_user:
            raise HTTPException(
                status_code=status.HTTP_400_BAD_REQUEST,
                detail="Email already registered"
            )
        
        # 创建用户
        hashed_password = get_password_hash(user_create.password)
        user_data = user_create.model_dump()
        user_data["hashed_password"] = hashed_password
        del user_data["password"]
        
        return await user_crud.create(self.db, obj_in=user_data)
    
    async def get_user_by_id(self, user_id: int) -> Optional[User]:
        """根据ID获取用户"""
        user = await user_crud.get(self.db, id=user_id)
        if not user:
            raise HTTPException(
                status_code=status.HTTP_404_NOT_FOUND,
                detail="User not found"
            )
        return user
    
    async def authenticate_user(self, email: str, password: str) -> Optional[User]:
        """验证用户凭据"""
        user = await user_crud.get_by_email(self.db, email=email)
        if not user or not verify_password(password, user.hashed_password):
            return None
        return user
```

## 测试策略

### pytest配置 (tests/conftest.py)
```python
import pytest
import asyncio
from typing import Generator, AsyncGenerator
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from app.main import app
from app.core.database import get_db, Base
from app.core.config import settings

# 测试数据库配置
SQLALCHEMY_DATABASE_URL = "sqlite:///./test.db"
engine = create_engine(
    SQLALCHEMY_DATABASE_URL,
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

@pytest.fixture(scope="session")
def event_loop():
    """创建异步事件循环"""
    loop = asyncio.get_event_loop_policy().new_event_loop()
    yield loop
    loop.close()

@pytest.fixture
def db() -> Generator:
    """创建测试数据库会话"""
    Base.metadata.create_all(bind=engine)
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()
        Base.metadata.drop_all(bind=engine)

@pytest.fixture
def client(db) -> Generator:
    """创建测试客户端"""
    def override_get_db():
        yield db
    
    app.dependency_overrides[get_db] = override_get_db
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()

@pytest.fixture
async def async_client(db) -> AsyncGenerator:
    """创建异步测试客户端"""
    def override_get_db():
        yield db
    
    app.dependency_overrides[get_db] = override_get_db
    
    async with httpx.AsyncClient(app=app, base_url="http://test") as ac:
        yield ac
    
    app.dependency_overrides.clear()
```

### 测试示例
```python
# tests/api/test_users.py
import pytest
from httpx import AsyncClient
from fastapi import status

from app.schemas.user import UserCreate

class TestUserAPI:
    @pytest.mark.asyncio
    async def test_create_user_success(self, async_client: AsyncClient):
        """测试成功创建用户"""
        user_data = {
            "email": "test@example.com",
            "username": "testuser",
            "password": "testpassword123",
            "full_name": "Test User"
        }
        
        response = await async_client.post("/api/v1/users/", json=user_data)
        
        assert response.status_code == status.HTTP_201_CREATED
        data = response.json()
        assert data["email"] == user_data["email"]
        assert data["username"] == user_data["username"]
        assert "id" in data
        assert "hashed_password" not in data
    
    @pytest.mark.asyncio
    async def test_create_user_duplicate_email(self, async_client: AsyncClient):
        """测试重复邮箱创建用户失败"""
        user_data = {
            "email": "duplicate@example.com",
            "username": "user1",
            "password": "password123"
        }
        
        # 首次创建
        await async_client.post("/api/v1/users/", json=user_data)
        
        # 尝试重复创建
        user_data["username"] = "user2"
        response = await async_client.post("/api/v1/users/", json=user_data)
        
        assert response.status_code == status.HTTP_400_BAD_REQUEST
        assert "Email already registered" in response.json()["detail"]
```

## 部署配置

### Dockerfile
```dockerfile
FROM python:3.11-slim

# 设置环境变量
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    POETRY_NO_INTERACTION=1 \
    POETRY_VENV_IN_PROJECT=1

# 安装系统依赖
RUN apt-get update && apt-get install -y \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# 安装Poetry
RUN pip install poetry

# 设置工作目录
WORKDIR /app

# 复制依赖文件
COPY pyproject.toml poetry.lock ./

# 安装Python依赖
RUN poetry install --only=main --no-root

# 复制应用代码
COPY app/ app/
COPY alembic/ alembic/
COPY alembic.ini ./

# 创建非root用户
RUN useradd --create-home --shell /bin/bash app
USER app

# 暴露端口
EXPOSE 8000

# 启动命令
CMD ["poetry", "run", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 环境配置 (.env.example)
```env
# 应用配置
PROJECT_NAME=Project Name
VERSION=1.0.0
DESCRIPTION=Project Description
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# 数据库配置
DATABASE_URL=postgresql://user:password@localhost/dbname
DATABASE_TEST_URL=sqlite:///./test.db

# Redis配置
REDIS_URL=redis://localhost:6379/0

# 邮件配置
SMTP_TLS=True
SMTP_PORT=587
SMTP_HOST=smtp.gmail.com
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password

# 环境设置
ENVIRONMENT=development
DEBUG=True
ALLOWED_HOSTS=["localhost", "127.0.0.1"]

# 日志配置
LOG_LEVEL=INFO
LOG_FORMAT=%(asctime)s - %(name)s - %(levelname)s - %(message)s
```

## 性能最佳实践

### 异步处理
- 使用异步函数处理I/O密集型操作
- 合理使用连接池
- 实现背景任务（Celery）
- 使用缓存（Redis）优化性能

### 数据库优化
- 使用SQLAlchemy的懒加载和预加载
- 实现适当的索引策略
- 使用数据库连接池
- 分页处理大数据集

### 监控和日志
```python
# 结构化日志配置
import structlog

structlog.configure(
    processors=[
        structlog.stdlib.add_log_level,
        structlog.stdlib.add_logger_name,
        structlog.stdlib.PositionalArgumentsFormatter(),
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.StackInfoRenderer(),
        structlog.processors.format_exc_info,
        structlog.processors.JSONRenderer()
    ],
    context_class=dict,
    logger_factory=structlog.stdlib.LoggerFactory(),
    wrapper_class=structlog.stdlib.BoundLogger,
    cache_logger_on_first_use=True,
)
```

---
*此模板适用于Python FastAPI/Django现代Web应用开发*