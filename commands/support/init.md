---
allowed-tools: Read, LS, Glob
description: 项目初始化命令。智能分析项目需求，协调scaffolder agent，快速生成标准化项目结构、配置文件和开发工具链。
argument-hint: "项目类型、技术栈或项目配置要求"
---

# Init Command - 项目初始化编排器

智能化项目初始化流程，通过scaffolder agent快速搭建规范的项目基础设施，实现零配置到可运行的最短路径。

## 执行策略

### 输入处理
- **项目类型**: web应用、API服务、CLI工具、库项目、全栈应用
- **技术栈**: React、Vue、Node.js、Python、Go、Rust等
- **项目规模**: 个人项目、团队项目、企业级应用
- **特殊需求**: 微服务、Docker化、CI/CD集成

### 智能路由
```yaml
project_routing:
  frontend:  # 前端应用
    types: ['react-app', 'vue-app', 'svelte-app', 'static-site']
    flow: scaffolder (前端模式)
    features:
      - 现代构建工具 (Vite/Webpack)
      - TypeScript支持
      - UI组件库集成
      - 测试框架配置
    deliverables:
      - 项目结构
      - 构建配置
      - 开发工具链
      - 样式系统
    
  backend:  # 后端服务
    types: ['node-api', 'python-fastapi', 'go-service', 'rust-api']
    flow: scaffolder (后端模式)
    features:
      - RESTful API结构
      - 数据库集成
      - 认证中间件
      - 日志和监控
    deliverables:
      - API结构
      - 数据访问层
      - 中间件配置
      - 测试环境
    
  fullstack:  # 全栈应用
    types: ['next-app', 'nuxt-app', 'django-app', 'rails-app']
    flow: scaffolder (全栈模式)
    features:
      - 前后端集成
      - 数据库配置
      - 部署配置
      - 开发环境
    deliverables:
      - 完整应用结构
      - 数据库迁移
      - 部署脚本
      - 文档模板
    
  specialized:  # 专业化项目
    types: ['cli-tool', 'library', 'microservice', 'mobile-app']
    flow: scaffolder (专业模式)
    features:
      - 领域特定结构
      - 专业工具链
      - 发布配置
      - 测试策略
    deliverables:
      - 专业化结构
      - 构建系统
      - 发布流程
      - 质量保证
```

### 初始化流程
```mermaid
graph LR
    A[/init] --> B{项目分析}
    B -->|前端| C[前端项目配置]
    B -->|后端| D[后端服务配置]
    B -->|全栈| E[全栈应用配置]
    B -->|专业化| F[专业项目配置]
    
    C --> G[scaffolder前端生成]
    D --> H[scaffolder后端生成]
    E --> I[scaffolder全栈生成]
    F --> J[scaffolder专业生成]
    
    G --> K[项目验证]
    H --> K
    I --> K
    J --> K
    
    K --> L[初始化报告]
    L --> M[完成]
```

## 协调协议

### Agent调用
1. **主执行者**: @scaffolder
   - 接收: 项目需求配置
   - 输出: 完整项目结构 + 配置文件 + 工具链

2. **质量验证**: 内置验证机制
   - 项目结构完整性检查
   - 配置文件语法验证
   - 依赖关系一致性验证

3. **可选增强**:
   - 高级项目: 生成额外的最佳实践文件
   - 团队项目: 添加协作工具配置
   - 企业项目: 集成企业级工具链

### 项目类型检测
```yaml
type_detection:
  keywords_mapping:
    frontend:
      - 'web应用', 'frontend', 'React', 'Vue', 'SPA'
      - '前端项目', '网页应用', 'UI项目'
    
    backend:
      - 'API', 'service', '后端', 'server'
      - 'REST', 'GraphQL', '微服务'
    
    fullstack:
      - 'full-stack', '全栈', 'complete app'
      - 'Next.js', 'Nuxt', 'T3 stack'
    
    cli:
      - 'CLI', 'command line', '命令行工具'
      - 'terminal app', 'console tool'
    
    library:
      - 'library', 'package', '库', 'SDK'
      - 'component library', 'utility'
      
  technology_stack_detection:
    javascript:
      indicators: ['js', 'javascript', 'node', 'npm', 'yarn']
      frameworks: ['express', 'koa', 'fastify', 'nest']
      
    typescript:
      indicators: ['ts', 'typescript', 'tsx']
      frameworks: ['express', 'nest', 'trpc']
      
    python:
      indicators: ['python', 'py', 'django', 'flask', 'fastapi']
      frameworks: ['django', 'flask', 'fastapi', 'pyramid']
      
    go:
      indicators: ['go', 'golang', 'gin', 'echo']
      frameworks: ['gin', 'echo', 'fiber', 'chi']
      
    rust:
      indicators: ['rust', 'cargo', 'axum', 'warp']
      frameworks: ['axum', 'warp', 'rocket', 'actix']
```

## 项目模板库

### React应用模板
```yaml
react_template:
  structure:
    src:
      components:
        - common/
        - layout/
        - features/
      pages: {}
      hooks: {}
      services: {}
      utils: {}
      styles: {}
      types: {}
      App.tsx: |
        import React from 'react';
        import './App.css';
        
        function App() {
          return (
            <div className="App">
              <header className="App-header">
                <h1>Welcome to your React App</h1>
                <p>Start editing to see changes!</p>
              </header>
            </div>
          );
        }
        
        export default App;
        
  configs:
    package.json:
      name: "${project_name}"
      version: "0.1.0"
      private: true
      dependencies:
        react: "^18.2.0"
        react-dom: "^18.2.0"
        "@types/react": "^18.2.0"
        "@types/react-dom": "^18.2.0"
      devDependencies:
        vite: "^5.0.0"
        "@vitejs/plugin-react": "^4.2.0"
        typescript: "^5.0.0"
        eslint: "^8.0.0"
        prettier: "^3.0.0"
      scripts:
        dev: "vite"
        build: "vite build"
        preview: "vite preview"
        lint: "eslint src --ext ts,tsx"
        format: "prettier --write src"
        
    vite.config.ts: |
      import { defineConfig } from 'vite'
      import react from '@vitejs/plugin-react'
      
      export default defineConfig({
        plugins: [react()],
        server: {
          port: 3000,
          open: true
        },
        build: {
          outDir: 'dist'
        }
      })
      
    tsconfig.json:
      compilerOptions:
        target: "ES2020"
        module: "ESNext"
        lib: ["ES2020", "DOM", "DOM.Iterable"]
        allowJs: true
        skipLibCheck: true
        esModuleInterop: false
        allowSyntheticDefaultImports: true
        strict: true
        forceConsistentCasingInFileNames: true
        moduleResolution: "bundler"
        resolveJsonModule: true
        isolatedModules: true
        noEmit: true
        jsx: "react-jsx"
      include: ["src"]
      references: [{ "path": "./tsconfig.node.json" }]
```

### Node.js API模板
```yaml
node_api_template:
  structure:
    src:
      controllers: {}
      services: {}
      models: {}
      middleware: {}
      routes: {}
      utils: {}
      config: {}
      app.ts: |
        import express from 'express';
        import cors from 'cors';
        import helmet from 'helmet';
        import morgan from 'morgan';
        import { errorHandler } from './middleware/error.middleware';
        import routes from './routes';
        
        const app = express();
        
        // Security middleware
        app.use(helmet());
        app.use(cors());
        
        // Logging middleware
        app.use(morgan('combined'));
        
        // Body parsing middleware
        app.use(express.json());
        app.use(express.urlencoded({ extended: true }));
        
        // Routes
        app.use('/api', routes);
        
        // Error handling
        app.use(errorHandler);
        
        export default app;
        
      server.ts: |
        import app from './app';
        import { config } from './config/config';
        
        const PORT = config.port || 3000;
        
        app.listen(PORT, () => {
          console.log(`Server running on port ${PORT}`);
        });
        
  configs:
    package.json:
      name: "${project_name}"
      version: "1.0.0"
      main: "dist/server.js"
      scripts:
        dev: "ts-node-dev --respawn --transpile-only src/server.ts"
        build: "tsc"
        start: "node dist/server.js"
        test: "jest"
        lint: "eslint src --ext .ts"
        format: "prettier --write src"
      dependencies:
        express: "^4.18.0"
        cors: "^2.8.5"
        helmet: "^7.0.0"
        morgan: "^1.10.0"
        dotenv: "^16.0.0"
      devDependencies:
        "@types/express": "^4.17.0"
        "@types/cors": "^2.8.0"
        "@types/morgan": "^1.9.0"
        "@types/node": "^20.0.0"
        typescript: "^5.0.0"
        ts-node-dev: "^2.0.0"
        jest: "^29.0.0"
        "@types/jest": "^29.0.0"
        eslint: "^8.0.0"
        prettier: "^3.0.0"
        
    tsconfig.json:
      compilerOptions:
        target: "ES2020"
        module: "commonjs"
        lib: ["ES2020"]
        outDir: "./dist"
        strict: true
        esModuleInterop: true
        skipLibCheck: true
        forceConsistentCasingInFileNames: true
        resolveJsonModule: true
        declaration: true
        declarationMap: true
        sourceMap: true
      include: ["src/**/*"]
      exclude: ["node_modules", "dist", "**/*.test.ts"]
```

### Python FastAPI模板
```yaml
python_fastapi_template:
  structure:
    app:
      api:
        endpoints: {}
        deps.py: ""
      core:
        config.py: ""
        security.py: ""
      models: {}
      services: {}
      utils: {}
      main.py: |
        from fastapi import FastAPI
        from fastapi.middleware.cors import CORSMiddleware
        from app.api.endpoints import router
        from app.core.config import settings
        
        app = FastAPI(
            title=settings.PROJECT_NAME,
            version=settings.VERSION,
            description=settings.DESCRIPTION
        )
        
        app.add_middleware(
            CORSMiddleware,
            allow_origins=["*"],
            allow_credentials=True,
            allow_methods=["*"],
            allow_headers=["*"],
        )
        
        app.include_router(router, prefix="/api")
        
        @app.get("/")
        def read_root():
            return {"message": "Welcome to FastAPI!"}
            
    tests: {}
    
  configs:
    pyproject.toml: |
      [build-system]
      requires = ["hatchling"]
      build-backend = "hatchling.build"
      
      [project]
      name = "${project_name}"
      version = "0.1.0"
      description = "FastAPI application"
      dependencies = [
          "fastapi[all]>=0.100.0",
          "uvicorn[standard]>=0.20.0",
          "python-multipart>=0.0.6",
          "email-validator>=2.0.0",
          "passlib[bcrypt]>=1.7.4",
          "python-jose[cryptography]>=3.3.0",
      ]
      
      [project.optional-dependencies]
      dev = [
          "pytest>=7.0.0",
          "pytest-asyncio>=0.20.0",
          "black>=23.0.0",
          "flake8>=6.0.0",
          "mypy>=1.0.0",
          "pre-commit>=3.0.0",
      ]
      
      [tool.black]
      line-length = 88
      target-version = ['py311']
      
      [tool.mypy]
      python_version = "3.11"
      warn_return_any = true
      warn_unused_configs = true
      disallow_untyped_defs = true
      
    requirements.txt: |
      fastapi[all]>=0.100.0
      uvicorn[standard]>=0.20.0
      python-multipart>=0.0.6
      email-validator>=2.0.0
      passlib[bcrypt]>=1.7.4
      python-jose[cryptography]>=3.3.0
```

## 开发工具链配置

### 通用配置文件
```yaml
common_configs:
  gitignore:
    node_projects: |
      # Dependencies
      node_modules/
      npm-debug.log*
      yarn-debug.log*
      yarn-error.log*
      
      # Runtime
      *.pid
      *.seed
      *.pid.lock
      
      # Coverage directory used by tools like istanbul
      coverage/
      *.lcov
      
      # nyc test coverage
      .nyc_output
      
      # Build outputs
      dist/
      build/
      
      # Environment files
      .env
      .env.local
      .env.development.local
      .env.test.local
      .env.production.local
      
    python_projects: |
      # Byte-compiled / optimized / DLL files
      __pycache__/
      *.py[cod]
      *$py.class
      
      # Distribution / packaging
      .Python
      build/
      develop-eggs/
      dist/
      downloads/
      eggs/
      .eggs/
      lib/
      lib64/
      parts/
      sdist/
      var/
      wheels/
      *.egg-info/
      .installed.cfg
      *.egg
      
      # Virtual environments
      venv/
      env/
      ENV/
      
      # Environment variables
      .env
      .venv
      
  dockerfile:
    node: |
      FROM node:18-alpine AS builder
      WORKDIR /app
      COPY package*.json ./
      RUN npm ci --only=production && npm cache clean --force
      
      FROM node:18-alpine
      WORKDIR /app
      COPY --from=builder /app/node_modules ./node_modules
      COPY . .
      EXPOSE 3000
      CMD ["npm", "start"]
      
    python: |
      FROM python:3.11-slim
      WORKDIR /app
      COPY requirements.txt .
      RUN pip install --no-cache-dir -r requirements.txt
      COPY . .
      EXPOSE 8000
      CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
      
  docker_compose: |
    version: '3.8'
    services:
      app:
        build: .
        ports:
          - "3000:3000"
        environment:
          - NODE_ENV=development
        volumes:
          - .:/app
          - /app/node_modules
        depends_on:
          - db
          - redis
          
      db:
        image: postgres:15
        environment:
          POSTGRES_DB: ${DB_NAME:-myapp}
          POSTGRES_USER: ${DB_USER:-postgres}
          POSTGRES_PASSWORD: ${DB_PASSWORD:-password}
        ports:
          - "5432:5432"
        volumes:
          - postgres_data:/var/lib/postgresql/data
          
      redis:
        image: redis:7-alpine
        ports:
          - "6379:6379"
        volumes:
          - redis_data:/data
          
    volumes:
      postgres_data:
      redis_data:
```

## 使用示例

### 简单前端项目
```bash
/init "React应用，使用TypeScript和TailwindCSS"
# → 项目类型识别: React前端
# → scaffolder前端模式
# → 生成React+TS+Tailwind项目结构
# → 配置开发工具链
# → 完成初始化
```

### Node.js API服务
```bash
/init "Node.js REST API，支持PostgreSQL，包含认证和测试"
# → 项目类型识别: Node.js后端
# → scaffolder后端模式
# → 生成Express+TypeScript+PostgreSQL结构
# → 配置认证中间件和测试框架
# → 完成初始化
```

### 全栈应用
```bash
/init "Next.js全栈应用，使用Prisma ORM和PostgreSQL"
# → 项目类型识别: 全栈应用
# → scaffolder全栈模式
# → 生成Next.js+Prisma+PostgreSQL结构
# → 配置前后端集成和数据库
# → 完成初始化
```

### CLI工具项目
```bash
/init "Python CLI工具，支持子命令和配置文件"
# → 项目类型识别: CLI工具
# → scaffolder专业模式
# → 生成Click-based CLI结构
# → 配置打包和发布流程
# → 完成初始化
```

## 输出格式

### 初始化成功响应
```yaml
initialization_result:
  status: SUCCESS
  project_info:
    name: "my-awesome-app"
    type: "react-app"
    technology_stack:
      - React 18
      - TypeScript
      - Vite
      - TailwindCSS
      - Jest
      - ESLint
    
  files_created:
    total: 23
    directories: 8
    config_files: 7
    source_files: 6
    documentation: 2
    
  structure_overview: |
    my-awesome-app/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── hooks/
    │   ├── services/
    │   ├── utils/
    │   ├── styles/
    │   └── types/
    ├── public/
    ├── tests/
    ├── docs/
    └── config files
    
  next_steps:
    immediate:
      - "cd my-awesome-app"
      - "npm install"
      - "npm run dev"
    development:
      - "Start building components in src/components/"
      - "Configure API endpoints in src/services/"
      - "Add tests in tests/ directory"
    deployment:
      - "npm run build"
      - "Configure deployment settings"
      - "Setup CI/CD pipeline"
      
  useful_commands:
    development:
      start: "npm run dev"
      build: "npm run build"
      test: "npm test"
      lint: "npm run lint"
      format: "npm run format"
    docker:
      build: "docker build -t my-awesome-app ."
      run: "docker-compose up"
```

### 错误处理
```yaml
error_handling:
  invalid_project_type:
    message: "无法识别项目类型，请提供更具体的描述"
    suggestions:
      - "指定技术栈: React, Vue, Node.js, Python等"
      - "说明项目类型: 前端应用, API服务, 全栈应用等"
    examples:
      - "/init 'React前端项目'"
      - "/init 'Node.js API服务'"
      
  conflicting_requirements:
    message: "检测到冲突的技术要求"
    action: "请澄清或选择主要技术栈"
    
  missing_dependencies:
    message: "系统缺少必需的工具"
    action: "请安装以下工具: Node.js, Git, Docker"
```

## 质量标准

### 项目结构验证
```yaml
structure_validation:
  required_files:
    - package.json / pyproject.toml / Cargo.toml
    - README.md
    - .gitignore
    - 主入口文件
    
  recommended_files:
    - LICENSE
    - .env.example
    - docker-compose.yml
    - GitHub Actions / GitLab CI配置
    
  directory_structure:
    source_code: "src/ 或 app/ 目录存在"
    tests: "tests/ 或 __tests__ 目录存在"
    documentation: "docs/ 或 README.md 存在"
    configuration: "配置文件组织合理"
```

### 配置文件验证
```yaml
config_validation:
  syntax_check:
    - JSON文件语法正确
    - YAML文件结构有效
    - TOML文件格式正确
    
  dependency_consistency:
    - 版本兼容性检查
    - 依赖关系完整
    - 开发/生产依赖正确分类
    
  best_practices:
    - 使用固定版本或兼容范围
    - 包含安全更新机制
    - 配置适当的脚本命令
```

## 核心价值

通过智能的项目初始化编排：
- **快速启动**: 几分钟内从想法到可运行项目
- **最佳实践**: 内置行业标准和团队约定
- **工具链完整**: 开发、测试、构建、部署全覆盖
- **技术栈灵活**: 支持主流技术栈和框架
- **可扩展性**: 从简单项目到复杂架构的平滑过渡
- **开发者友好**: 清晰的项目结构和详细的文档指导