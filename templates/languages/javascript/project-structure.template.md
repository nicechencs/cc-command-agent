# JavaScript项目结构模板

## 项目架构

### 标准Node.js项目结构
```
project-name/
├── src/                    # 源代码目录
│   ├── controllers/        # 控制器
│   ├── services/          # 业务逻辑
│   ├── models/            # 数据模型
│   ├── middleware/        # 中间件
│   ├── routes/            # 路由定义
│   ├── utils/             # 工具函数
│   ├── config/            # 配置文件
│   └── app.js             # 应用入口
├── tests/                 # 测试目录
│   ├── unit/              # 单元测试
│   ├── integration/       # 集成测试
│   └── fixtures/          # 测试数据
├── docs/                  # 文档
├── scripts/               # 构建脚本
├── public/                # 静态资源（如果是Web应用）
├── .env.example           # 环境变量示例
├── .gitignore            # Git忽略文件
├── .eslintrc.js          # ESLint配置
├── .prettierrc           # Prettier配置
├── package.json          # 项目依赖和脚本
├── package-lock.json     # 锁定依赖版本
├── README.md             # 项目说明
└── Dockerfile            # Docker配置
```

## 开发工具配置

### package.json
```json
{
  "name": "项目名称",
  "version": "1.0.0",
  "description": "项目描述",
  "main": "src/app.js",
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "lint": "eslint src/",
    "lint:fix": "eslint src/ --fix",
    "format": "prettier --write ."
  },
  "dependencies": {
    "express": "^4.18.0",
    "cors": "^2.8.5",
    "helmet": "^6.0.0",
    "dotenv": "^16.0.0"
  },
  "devDependencies": {
    "jest": "^29.0.0",
    "nodemon": "^2.0.0",
    "eslint": "^8.0.0",
    "prettier": "^2.8.0",
    "supertest": "^6.3.0"
  }
}
```

### ESLint配置 (.eslintrc.js)
```javascript
module.exports = {
  env: {
    node: true,
    es2021: true,
    jest: true
  },
  extends: [
    'eslint:recommended'
  ],
  parserOptions: {
    ecmaVersion: 2021,
    sourceType: 'module'
  },
  rules: {
    'no-console': 'warn',
    'no-unused-vars': 'error',
    'prefer-const': 'error',
    'no-var': 'error'
  }
};
```

## 编码规范

### 命名约定
- **变量和函数**: camelCase (getUserById, userName)
- **常量**: UPPER_SNAKE_CASE (API_BASE_URL, MAX_RETRY_COUNT)
- **类**: PascalCase (UserService, DatabaseManager)
- **文件名**: kebab-case (user-service.js, database-config.js)

### 代码结构
- 使用ES6+语法特性
- 优先使用const，其次let，避免var
- 使用箭头函数和解构赋值
- 实现适当的错误处理
- 添加JSDoc注释

### 异步处理
```javascript
// 推荐: async/await
async function getUserData(userId) {
  try {
    const user = await userService.findById(userId);
    return user;
  } catch (error) {
    logger.error('Failed to get user data:', error);
    throw error;
  }
}
```

## 测试策略

### Jest测试配置
```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'node',
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/config/**',
    '!src/app.js'
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};
```

### 测试类型
- **单元测试**: 测试单个函数和模块
- **集成测试**: 测试API端点和数据库交互
- **端到端测试**: 完整业务流程测试

## 部署配置

### Dockerfile
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY src/ ./src/

EXPOSE 3000

USER node

CMD ["npm", "start"]
```

### 环境配置
```bash
# .env.example
NODE_ENV=development
PORT=3000
DATABASE_URL=mongodb://localhost:27017/myapp
JWT_SECRET=your-secret-key
API_BASE_URL=http://localhost:3000/api
```

## 性能最佳实践

### 内存管理
- 避免内存泄漏
- 正确关闭数据库连接
- 使用流处理大文件
- 实现适当的缓存策略

### 并发处理
- 使用集群模式
- 实现连接池
- 异步非阻塞操作
- 适当的错误恢复机制

---
*此模板适用于Node.js后端应用开发*