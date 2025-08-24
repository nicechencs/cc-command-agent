---
allowed-tools: Read, TodoWrite
description: 编排智能代码审查流程。协调多角度代码评审，包括架构、质量、安全、性能等维度的专业审查。
argument-hint: "代码范围、审查类型或特定审查焦点"
---

# Review Command - 代码审查编排器

智能编排多维度代码审查，通过专业agent协作确保代码质量和最佳实践。

## 审查维度

### 多角度审查框架
```yaml
review_perspectives:
  architectural:  # 架构审查
    focus: 系统设计和架构合理性
    agent: @reviewer (架构模式) + @architect
    criteria: 设计原则和模式
    weight: 25%
    
  quality:  # 质量审查
    focus: 代码质量和可维护性
    agent: @reviewer (质量模式) + @quality-guard
    criteria: 编码标准和最佳实践
    weight: 30%
    
  security:  # 安全审查
    focus: 安全漏洞和风险防范
    agent: @quality-guard (安全模式)
    criteria: 安全编码规范
    weight: 20%
    
  performance:  # 性能审查
    focus: 性能优化和资源使用
    agent: @reviewer (性能模式)
    criteria: 性能最佳实践
    weight: 15%
    
  maintainability:  # 可维护性审查
    focus: 代码可读性和可维护性
    agent: @reviewer (维护模式)
    criteria: 代码清晰度和文档
    weight: 10%
```

### 审查决策流程
```mermaid
graph TD
    A[/review] --> B{分析代码范围}
    B -->|单文件| C[快速审查模式]
    B -->|模块级| D[标准审查模式]
    B -->|系统级| E[深度审查模式]
    C --> F[代码质量 + 基本安全]
    D --> G[多维度协作审查]
    E --> H[全方位专家审查]
    F --> I[生成审查报告]
    G --> I
    H --> I
    I --> J[评分和建议]
    J --> K{审查结果}
    K -->|通过| L[发布批准]
    K -->|需修改| M[改进建议和重审]
    K -->|拒绝| N[详细问题和解决方案]
```

## 协调协议

### 审查团队协作
1. **主审查员**: @reviewer
   - 统筹: 审查流程管理
   - 协调: 多角度审查
   - 整合: 审查意见汇总

2. **架构专家**: @architect
   - 评估: 设计决策合理性
   - 检查: 架构一致性
   - 建议: 设计改进方案

3. **质量守护**: @quality-guard
   - 监控: 代码质量指标
   - 检测: 潜在问题
   - 验证: 最佳实践遵循

### 审查执行协议
```yaml
review_protocol:
  initiation:
    - 代码范围确定
    - 审查目标设定
    - 专家团队组建
    
  execution:
    - 并行多维度审查
    - 实时协作讨论
    - 问题优先级排序
    
  consolidation:
    - 审查意见整合
    - 冲突解决
    - 最终建议形成
    
  delivery:
    - 审查报告生成
    - 改进计划制定
    - 跟踪机制建立
```

## 审查标准

### 代码质量评估标准
```yaml
quality_standards:
  code_structure:
    modularity: 模块化程度 ≥80%
    coupling: 耦合度 ≤20%
    cohesion: 内聚度 ≥80%
    complexity: 圈复杂度 ≤10
    
  coding_practices:
    naming_conventions: 100% 符合
    error_handling: 完整覆盖
    documentation: ≥80% 覆盖率
    testing: 单元测试 ≥90%
    
  security_standards:
    vulnerability_scan: 0 高危漏洞
    input_validation: 全面验证
    data_protection: 敏感数据保护
    access_control: 权限控制完整
    
  performance_criteria:
    algorithm_efficiency: O(n) 或更优
    memory_usage: 合理范围内
    resource_leaks: 0 泄漏
    scalability: 可扩展设计
```

## 使用示例

### 快速代码审查
```bash
/review "feature/user-auth.js"
# → 代码质量快速检查
# → 安全基础扫描
# → 即时反馈和建议
```

### 标准功能审查
```bash
/review "用户认证模块"
# → 架构设计审查
# → 代码质量评估
# → 安全漏洞检查
# → 性能影响分析
```

### 深度系统审查
```bash
/review "微服务架构重构"
# → 全面架构评估
# → 系统性影响分析
# → 多专家协作审查
# → 详细改进规划
```

### 特定维度审查
```bash
/review "安全专项审查"
# → 专注安全漏洞扫描
# → 安全编码规范检查
# → 威胁模型分析
# → 安全改进建议
```

## 输出格式

### 审查报告
```yaml
review_report:
  review_id: "REV-2024-001"
  timestamp: "2024-01-15T14:20:00Z"
  reviewer_team: ["@reviewer", "@architect", "@quality-guard"]
  
  overall_assessment:
    score: 85/100
    status: "APPROVED_WITH_CONDITIONS"
    confidence: 92%
    
  dimension_scores:
    architectural: 88/100
    quality: 82/100
    security: 90/100
    performance: 85/100
    maintainability: 80/100
    
  findings:
    critical_issues: 0
    major_issues: 2
    minor_issues: 5
    suggestions: 8
    
  summary: "整体代码质量良好，需要解决2个主要问题后可以合并"
```

### 详细问题清单
```yaml
issues_breakdown:
  major_issues:
    - issue_id: "MAJ-001"
      category: "Performance"
      severity: "Major"
      description: "数据库N+1查询问题"
      location: "user_service.py:45-60"
      recommendation: "使用join查询或批量加载"
      estimated_fix_time: "2 hours"
      
    - issue_id: "MAJ-002"
      category: "Security"
      severity: "Major"
      description: "SQL注入风险"
      location: "auth_controller.py:120"
      recommendation: "使用参数化查询"
      estimated_fix_time: "1 hour"
      
  minor_issues:
    - issue_id: "MIN-001"
      category: "Code Quality"
      severity: "Minor"
      description: "函数过长，建议重构"
      location: "utils.py:80-150"
      recommendation: "拆分为多个小函数"
```

### 改进计划
```yaml
improvement_plan:
  immediate_actions:
    - "修复SQL注入漏洞"
    - "优化数据库查询性能"
    
  short_term_improvements:
    - "重构过长函数"
    - "增加单元测试覆盖率"
    - "完善错误处理"
    
  long_term_enhancements:
    - "架构模式优化"
    - "性能监控集成"
    - "代码文档完善"
    
  success_metrics:
    - "代码质量分数 >90"
    - "安全漏洞 = 0"
    - "测试覆盖率 >95%"
```

## 审查策略

### 智能审查优化
- **上下文感知**: 根据代码类型调整审查重点
- **历史学习**: 基于历史问题优化检查模式
- **团队定制**: 适应团队编码风格和标准

### 持续改进机制
- **反馈循环**: 收集审查效果反馈
- **标准演进**: 持续更新审查标准
- **知识积累**: 建设审查知识库

## 核心价值

通过智能代码审查编排实现：
- **质量提升**: 多维度专业审查确保高质量代码
- **知识传递**: 通过审查过程传播最佳实践
- **风险防范**: 提前发现和解决潜在问题
- **团队成长**: 促进团队技术能力提升