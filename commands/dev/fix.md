---
allowed-tools: Read, TodoWrite
description: 修复Bug或问题。智能编排修复流程，调用debugger进行三步式分析，根据分析结果协调合适的agent执行修复。
argument-hint: "Bug描述、错误信息或问题ID"
---

# Fix Command - 智能Bug修复编排器

专注于**编排修复流程**，通过调用debugger的三步式分析能力（验证→分析→推荐），确保精准修复。

## 核心理念

**"深思后行，精准修复"** - 基于充分的分析再执行修复，而非盲目尝试。

## 执行策略

### 智能路由决策
```yaml
complexity_routing:
  simple_issues:  # 简单明显问题
    indicators:
      - 语法错误
      - 类型错误
      - 明显的空指针
    flow: developer → validator
    skip_deep_analysis: true
    time: 30秒-1分钟
    
  standard_issues:  # 标准问题
    indicators:
      - 逻辑错误
      - 功能缺陷
      - 集成问题
    flow: debugger(标准分析) → developer → validator
    time: 2-5分钟
    
  complex_issues:  # 复杂问题
    indicators:
      - 性能问题
      - 并发问题
      - 架构缺陷
      - 间歇性故障
    flow: debugger(深度分析) → architect → developer → tester → quality-guard
    time: 5-15分钟
```

### 执行流程
```mermaid
graph TB
    A[/fix 接收问题] --> B{复杂度评估}
    
    B -->|简单| C[直接修复路径]
    B -->|标准| D[标准分析路径]
    B -->|复杂| E[深度分析路径]
    
    C --> F[developer执行]
    
    D --> G[debugger标准分析]
    G --> H{分析结果}
    H -->|高置信度| I[developer修复]
    H -->|中置信度| J[需要更多分析]
    
    E --> K[debugger深度分析]
    K --> L[architect架构评审]
    L --> M[developer实施]
    
    F --> N[validator验证]
    I --> N
    M --> O[tester测试]
    O --> P[quality-guard质量检查]
    
    N --> Q[完成]
    P --> Q
```

## 协调协议

### 与debugger的协作
```yaml
request_to_debugger:
  analysis_mode:
    quick: "快速验证（30秒）"
    standard: "标准分析（2-3分钟）"
    deep: "深度分析（5-10分钟）"
    
  input:
    problem_description: "问题描述"
    error_info: "错误信息"
    context: "相关上下文"
    
  expected_output:
    verification: "问题验证结果"
    analysis: "根因分析"
    recommendations: "解决方案建议"
    confidence: "置信度评分"
```

### Agent编排策略
```yaml
agent_orchestration:
  based_on_analysis:
    high_confidence_simple:
      agents: [developer, validator]
      mode: "快速修复"
      
    high_confidence_complex:
      agents: [developer, tester, validator]
      mode: "标准修复"
      
    medium_confidence:
      agents: [developer, validator, quality-guard]
      mode: "谨慎修复"
      
    low_confidence:
      agents: [architect, developer, tester, quality-guard]
      mode: "全面评审"
      
  special_cases:
    performance_issue:
      agents: [analyzer, developer, validator]
      
    security_issue:
      agents: [quality-guard, developer, reviewer]
      
    architecture_issue:
      agents: [architect, developer, reviewer]
```

## 质量门控

### 修复前验证
```yaml
pre_fix_validation:
  required:
    - 问题可复现或有明确证据
    - debugger分析置信度 > 60%
    - 有明确的修复方案
    
  optional:
    - 影响范围评估
    - 风险评估
```

### 修复后验证
```yaml
post_fix_validation:
  mandatory:
    - 原问题已解决
    - 无新问题引入
    - 现有测试通过
    
  recommended:
    - 性能无退化
    - 代码质量达标
    - 有防护测试
```

## 使用示例

### 示例1：简单错误修复
```bash
/fix "TypeError: Cannot read property 'name' of undefined"

# 执行流程：
# → 识别为简单类型错误
# → developer直接修复（添加空值检查）
# → validator快速验证
# → 完成
```

### 示例2：标准Bug修复
```bash
/fix "用户登录后购物车数据丢失"

# 执行流程：
# → debugger标准分析（2分钟）
# → 发现session管理问题（置信度85%）
# → developer实施修复
# → validator验证功能
# → 完成
```

### 示例3：复杂性能问题
```bash
/fix "系统在高并发时响应极慢，数据库连接频繁超时"

# 执行流程：
# → debugger深度分析（5分钟）
# → 识别连接池配置和查询优化问题
# → architect评审架构影响
# → developer分阶段实施
# → tester压力测试
# → quality-guard质量把关
# → 完成
```

## 输出格式

### 修复报告
```yaml
fix_report:
  # 分析摘要（来自debugger）
  analysis_summary:
    problem_verified: true
    root_cause: "简要描述"
    confidence: 85%
    
  # 修复执行
  execution:
    approach: "采用的修复方案"
    agents_involved: [debugger, developer, validator]
    changes_made:
      - file: "path/to/file"
        change: "修改描述"
        
  # 验证结果
  validation:
    problem_solved: true
    tests_passed: true
    no_regression: true
    
  # 建议
  recommendations:
    immediate: "立即行动项"
    future: "未来改进建议"
    
  # 元数据
  metadata:
    total_time: "3分钟"
    complexity: "standard"
    confidence: "high"
```

## 智能决策树

```yaml
decision_tree:
  start: "评估问题"
  
  decisions:
    - if: "错误信息明确且简单"
      then: "快速修复路径"
      
    - if: "问题可复现但原因不明"
      then: "标准分析路径"
      
    - if: "间歇性或复杂问题"
      then: "深度分析路径"
      
    - if: "debugger置信度 < 60%"
      then: "请求更多信息或升级分析"
      
    - if: "涉及架构或安全"
      then: "专家评审路径"
```

## 最佳实践

### 高效修复原则
1. **分析优先**：先理解问题，再动手修复
2. **精准定位**：基于debugger的分析结果精准修复
3. **最小改动**：用最小的改动解决根本问题
4. **充分验证**：确保修复有效且无副作用

### 编排优化
1. **智能判断**：根据问题特征选择合适的分析深度
2. **并行执行**：可并行的任务同时进行
3. **快速失败**：发现问题立即停止，避免浪费
4. **经验学习**：记录修复模式，优化未来决策

## 与其他命令的协同

### 与/debug的关系
- `/debug`：专注于诊断分析，不执行修复
- `/fix`：包含分析+修复的完整流程
- 共享debugger的分析能力

### 与/refactor的区别
- `/fix`：修复问题，保持功能不变
- `/refactor`：改进代码结构，提升质量

## 核心价值

通过**智能编排**和**三步式分析**，实现：
- **精准修复**：基于深度分析的根因修复
- **高效执行**：智能路由，避免过度分析
- **质量保证**：多层验证，确保修复质量
- **持续改进**：积累修复经验，优化决策

> "没有分析的修复是危险的，没有执行的分析是无用的" - Fix命令平衡两者，实现最优修复