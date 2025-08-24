---
allowed-tools: Read, TodoWrite
description: 重构代码结构和质量。智能分析重构范围和风险，委派给专业agent执行安全重构，确保功能不变性。
argument-hint: "重构目标、代码路径或质量改进需求"
---

# Refactor Command - 代码重构编排器

安全、智能的代码重构编排器，在保持功能不变的前提下提升代码质量和可维护性。

## 执行策略

### 输入处理
- **重构目标**: 解析改进目标和动机
- **代码范围**: 确定重构边界和影响范围  
- **风险评估**: 分析重构复杂度和潜在风险
- **质量基线**: 建立重构前的质量基准

### 智能路由
```yaml
refactor_complexity_routing:
  micro_refactor:  # 微重构
    time: 2分钟
    scope: 函数级别、变量命名
    flow: refactorer (快速模式)
    risk: 极低
    
  standard_refactor:  # 标准重构
    time: 8分钟
    scope: 类级别、方法结构
    flow: refactorer (标准模式) → validator → tester
    risk: 低
    
  architectural_refactor:  # 架构重构
    time: 20分钟
    scope: 模块级别、架构调整
    flow: architect → refactorer → validator → tester → quality-guard
    risk: 中等
    
  system_refactor:  # 系统重构
    time: 45分钟
    scope: 系统级别、大规模重构
    flow: architect → analyzer → refactorer → validator → tester → reviewer → quality-guard
    risk: 高
```

### 重构类型
```yaml
refactor_types:
  structural:
    - 提取方法/类
    - 合并重复代码
    - 重组类层次
    
  behavioral:
    - 简化条件表达式
    - 替换算法
    - 优化循环结构
    
  performance:
    - 优化数据结构
    - 减少计算复杂度
    - 缓存机制改进
    
  maintainability:
    - 改善命名
    - 增强可读性
    - 模块化拆分
    
  design_patterns:
    - 引入设计模式
    - 重构反模式
    - 架构模式应用
```

### 执行流程
```mermaid
graph LR
    A[/refactor] --> B{范围分析}
    B -->|微重构| C[refactorer快速模式]
    B -->|标准重构| D[refactorer标准模式]
    B -->|架构重构| E[architect设计]
    B -->|系统重构| F[全面分析]
    
    C --> G[快速验证]
    D --> H[标准验证]
    E --> I[refactorer执行]
    F --> J[architect + analyzer]
    
    I --> K[完整验证]
    J --> L[refactorer深度重构]
    
    G --> M[完成]
    H --> M
    K --> M
    L --> N[全面验证]
    N --> M
```

## 协调协议

### Agent调用
1. **重构分析**: @analyzer
   - 接收: 代码质量评估请求
   - 输出: 重构机会识别 + 风险评估

2. **架构设计**: @architect  
   - 接收: 架构级重构需求
   - 输出: 重构设计方案 + 实施策略

3. **主执行者**: @refactorer
   - 接收: 重构计划 + 目标代码
   - 输出: 重构后代码 + 变更记录

4. **验证链**:
   - @validator: 功能一致性验证
   - @tester: 回归测试执行
   - @quality-guard: 代码质量检查
   - @reviewer: 重构质量审查

### 安全协议
```yaml
safety_protocol:
  pre_refactor:
    - 代码备份创建
    - 测试用例完整性检查
    - 依赖关系分析
    - 影响范围评估
    
  during_refactor:
    - 增量式变更
    - 频繁测试验证
    - 回滚点设置
    - 进度监控
    
  post_refactor:
    - 功能一致性验证
    - 性能影响评估
    - 代码质量度量
    - 文档更新
```

## 重构策略

### 重构模式
```yaml
refactor_patterns:
  extract_method:
    condition: 方法过长、重复代码
    approach: 提取共同逻辑到新方法
    
  extract_class:
    condition: 类职责过多
    approach: 分离职责到新类
    
  replace_conditional:
    condition: 复杂条件逻辑
    approach: 多态或策略模式替换
    
  simplify_expression:
    condition: 复杂表达式
    approach: 引入解释变量
    
  optimize_loops:
    condition: 低效循环
    approach: 算法优化或数据结构改进
```

### 质量目标
```yaml
quality_targets:
  readability:
    - 代码可读性评分 > 8/10
    - 函数复杂度 < 10
    - 类职责单一性
    
  maintainability:
    - 模块耦合度降低
    - 代码重复率 < 5%
    - 测试覆盖率维持或提升
    
  performance:
    - 关键路径性能不下降
    - 内存使用优化
    - 算法时间复杂度改进
    
  reliability:
    - 错误处理完善
    - 边界条件考虑
    - 异常安全性保证
```

## 使用示例

### 微重构
```bash
/refactor "优化用户服务类的方法命名和局部变量"
# → refactorer快速重构
# → 命名规范应用
# → 快速验证
# → 完成
```

### 标准重构
```bash
/refactor "重构支付模块，提取重复代码并优化结构"
# → refactorer标准重构
# → 提取公共方法
# → validator功能验证
# → tester回归测试
# → 完成
```

### 架构重构
```bash
/refactor "重构用户认证系统，引入策略模式替换条件逻辑"
# → architect设计模式方案
# → refactorer架构重构
# → 完整验证链
# → quality-guard质量检查
# → 完成
```

### 系统重构
```bash
/refactor "重构整个订单系统，实现微服务化拆分"
# → architect系统分析
# → analyzer依赖分析
# → refactorer分步重构
# → 全面验证测试
# → reviewer架构审查
# → 完成
```

## 输出格式

### 重构报告
```yaml
refactor_report:
  summary:
    scope: "用户认证模块"
    type: "架构重构"
    duration: "15分钟"
    
  changes:
    files_modified: 8
    lines_added: 156
    lines_removed: 203
    classes_extracted: 2
    methods_refactored: 15
    
  improvements:
    cyclomatic_complexity: "从12降至6"
    code_duplication: "从15%降至3%"
    test_coverage: "从78%提升至85%"
    
  quality_metrics:
    readability_score: 8.5/10
    maintainability_index: 75
    technical_debt: "减少30%"
```

### 风险评估
```yaml
risk_assessment:
  refactor_confidence: 92%
  potential_issues:
    - 依赖注入可能需要调整
    - 某些边界条件测试待补充
    
  verification_status:
    unit_tests: "全部通过"
    integration_tests: "全部通过"
    performance_tests: "性能提升15%"
    
  rollback_plan:
    backup_location: "/backup/auth-module-20241201"
    rollback_steps: "详见回滚指南"
    estimated_rollback_time: "5分钟"
```

### 改进建议
```yaml
further_improvements:
  immediate:
    - 添加缓存层优化性能
    - 完善异常处理机制
    
  short_term:
    - 引入更多单元测试
    - 添加性能监控
    
  long_term:
    - 考虑异步处理优化
    - 评估分布式架构可能性
```

## 质量保证

### 重构验证
- **功能一致性**: 确保重构前后行为完全一致
- **性能评估**: 验证性能无回退或有改进
- **测试完整性**: 所有测试用例通过
- **代码质量**: 质量指标达到预期目标

### 安全保障
- **渐进式重构**: 小步快走，降低风险
- **持续验证**: 每个阶段都进行验证
- **回滚机制**: 随时可以安全回退
- **文档同步**: 保持文档与代码一致

### 最佳实践
- **重构前测试**: 确保有充分的测试覆盖
- **单一职责**: 每次重构专注一个目标
- **可见性**: 重构过程透明可追踪
- **知识传递**: 记录重构经验和教训

## 核心价值

通过安全智能的重构编排，实现：
- **质量提升**: 持续改进代码质量
- **风险控制**: 保证重构安全性
- **效率优化**: 提升开发和维护效率
- **技术债务**: 系统性降低技术负债