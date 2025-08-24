---
allowed-tools: Read, TodoWrite
description: 执行全面测试策略。智能编排单元测试、集成测试、性能测试等多层级测试流程。
argument-hint: "测试范围、测试类型或特定测试目标"
---

# Test Command - 测试执行编排器

智能编排多层级测试执行，确保代码质量和系统稳定性。

## 执行策略

### 测试分类路由
```yaml
test_types:
  unit:  # 单元测试
    scope: 函数/方法级别
    agent: @tester (单元模式)
    coverage: ≥90%
    duration: 快速 (<30s)
    
  integration:  # 集成测试
    scope: 模块间交互
    agent: @tester (集成模式)
    coverage: 关键路径
    duration: 中等 (<5min)
    
  e2e:  # 端到端测试
    scope: 完整用户流程
    agent: @tester (E2E模式) + @quality-guard
    coverage: 核心业务流程
    duration: 较长 (<30min)
    
  performance:  # 性能测试
    scope: 系统性能指标
    agent: @tester (性能模式) + @validator
    coverage: 关键性能点
    duration: 长期 (<2h)
```

### 智能测试策略
```mermaid
graph TD
    A[/test] --> B{分析测试范围}
    B -->|代码变更| C[增量测试策略]
    B -->|新功能| D[功能测试策略]
    B -->|回归| E[全面测试策略]
    C --> F[影响分析 + 相关测试]
    D --> G[新功能测试 + 集成验证]
    E --> H[完整测试套件]
    F --> I[执行并汇总]
    G --> I
    H --> I
    I --> J[质量评估]
    J --> K[生成测试报告]
```

## 协调协议

### Agent调用链
1. **主执行者**: @tester
   - 接收: 测试范围和策略
   - 执行: 多层级测试
   - 输出: 测试结果 + 覆盖率

2. **质量保障**: @quality-guard
   - 监控: 测试质量指标
   - 验证: 测试覆盖率达标
   - 决策: 是否需要补充测试

3. **验证支持**: @validator
   - 检查: 测试用例完整性
   - 验证: 测试数据有效性
   - 确认: 测试环境准备

### 测试执行流程
```yaml
execution_flow:
  pre_test:
    - 环境准备验证
    - 依赖检查
    - 测试数据准备
    
  test_execution:
    - 并行测试运行
    - 实时监控
    - 失败快速反馈
    
  post_test:
    - 结果聚合
    - 覆盖率计算
    - 质量评估
```

## 质量门控

### 测试质量标准
```yaml
quality_gates:
  coverage_requirements:
    unit_tests: ≥90%
    integration_tests: ≥80%
    e2e_critical_paths: 100%
    
  performance_benchmarks:
    response_time: <200ms (P95)
    throughput: >1000 RPS
    memory_usage: <512MB
    
  reliability_metrics:
    test_stability: ≥98%
    false_positive_rate: <2%
    test_duration_variance: <10%
```

## 使用示例

### 增量测试
```bash
/test "提交SHA或变更范围"
# → 分析代码变更
# → 执行相关测试
# → 快速反馈结果
```

### 功能测试
```bash
/test "用户认证模块"
# → 单元测试: auth functions
# → 集成测试: auth flows
# → E2E测试: login scenarios
```

### 性能测试
```bash
/test "性能基准测试"
# → 负载测试
# → 压力测试
# → 性能回归检查
```

### 完整回归测试
```bash
/test "全面回归"
# → 完整测试套件
# → 多环境验证
# → 详细质量报告
```

## 输出格式

### 测试结果报告
```yaml
test_results:
  summary:
    total_tests: 156
    passed: 152
    failed: 4
    skipped: 0
    duration: "2m 34s"
    
  coverage:
    lines: 92.5%
    branches: 89.2%
    functions: 95.1%
    statements: 93.8%
    
  performance:
    avg_response_time: 145ms
    p95_response_time: 298ms
    throughput: 1247 RPS
    
  quality_score: 94/100
```

### 失败分析
```yaml
failure_analysis:
  critical_failures: 1
  non_critical_failures: 3
  
  root_causes:
    - "数据库连接超时"
    - "第三方API变更"
    - "边界条件处理"
    
  recommendations:
    - "增加连接池配置"
    - "更新API适配器"
    - "强化边界测试"
```

## 测试策略优化

### 智能测试选择
- **风险评估**: 根据代码变更风险自动调整测试深度
- **历史分析**: 基于失败历史优化测试优先级
- **依赖分析**: 智能识别需要测试的相关模块

### 持续改进
- **测试效率**: 监控并优化测试执行时间
- **测试稳定性**: 识别并修复不稳定测试
- **覆盖率增长**: 持续提升测试覆盖率

## 核心价值

通过智能测试编排实现：
- **质量保证**: 多层级测试确保代码质量
- **效率优化**: 智能选择减少不必要测试
- **风险控制**: 全面覆盖关键业务路径
- **持续改进**: 基于数据优化测试策略