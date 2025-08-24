---
allowed-tools: Read, TodoWrite
description: 实现新功能或任务。智能评估复杂度，直接委派给developer agent执行，并触发验证流程。
argument-hint: "功能描述、任务ID或需求说明"
---

# Implement Command - 功能实现编排器

直接编排功能实现，通过智能路由选择合适的处理模式。

## 执行策略

### 输入处理
- **功能描述**: 解析用户需求
- **任务ID**: 从任务列表获取详情
- **复杂度评估**: 自动判断处理深度

### 智能路由
```yaml
complexity_routing:
  low:  # 简单任务
    time: 30秒
    flow: developer (快速模式)
    validation: basic
    
  medium:  # 标准任务
    time: 3分钟
    flow: developer (标准模式) → validator → quality-guard
    validation: standard
    
  high:  # 复杂任务
    time: 10分钟
    flow: architect → developer (深度模式) → validator → spec-checker → quality-guard
    validation: comprehensive
```

### 执行流程
```mermaid
graph LR
    A[/implement] --> B{复杂度评估}
    B -->|低| C[developer快速模式]
    B -->|中| D[developer标准模式]
    B -->|高| E[architect设计 + developer深度模式]
    C --> F[基础验证]
    D --> G[标准验证链]
    E --> H[完整验证链]
    F --> I[完成]
    G --> I
    H --> I
```

## 协调协议

### Agent调用
1. **主执行者**: @developer
   - 接收: 功能需求
   - 输出: 实现代码 + 测试

2. **验证链**: 
   - @validator: 功能完整性验证
   - @spec-checker: 规范符合性检查（如有规范）
   - @quality-guard: 质量保障检查

3. **可选参与**:
   - @architect: 复杂功能需要设计
   - @tester: 需要额外测试时

### 质量门控
```yaml
quality_gates:
  pre_implementation:
    - 需求清晰度 > 80%
    - 依赖可用性检查
    
  post_implementation:
    - 功能测试通过
    - 代码质量达标
    - 无严重安全问题
```

## 使用示例

### 简单功能
```bash
/implement "添加用户登录日志"
# → developer快速实现
# → 基础验证
# → 完成
```

### 标准功能
```bash
/implement "实现用户认证系统"
# → developer标准模式
# → 完整验证链
# → 质量检查
# → 完成
```

### 复杂功能
```bash
/implement "设计并实现微服务通信框架"
# → architect设计
# → developer深度实现
# → 全面验证
# → 完成
```

## 输出格式

### 成功响应
```yaml
result:
  status: SUCCESS
  implementation:
    files_created: 3
    files_modified: 5
    tests_added: 8
    
  validation:
    functional: PASS
    quality: PASS
    security: PASS
    
  next_steps:
    - 运行测试: npm test
    - 部署准备: npm build
```

### 失败处理
```yaml
error_handling:
  validation_failure:
    action: 返回具体问题
    suggestion: 修复建议
    
  implementation_blocked:
    action: 识别阻塞原因
    escalation: 请求人工介入
```

## 核心价值

通过智能路由和分级处理，实现：
- **效率最优**: 简单任务快速完成
- **质量保证**: 完整的验证链
- **灵活适应**: 根据复杂度调整策略