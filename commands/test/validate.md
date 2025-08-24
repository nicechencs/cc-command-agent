---
allowed-tools: Read, TodoWrite
description: 执行多维度验证检查。编排规范符合性、安全性、性能等全方位质量验证流程。
argument-hint: "验证目标、验证类型或质量标准"
---

# Validate Command - 验证检查编排器

智能编排多维度验证检查，确保系统符合质量标准和规范要求。

## 验证维度

### 多层次验证框架
```yaml
validation_dimensions:
  functional:  # 功能验证
    scope: 功能完整性和正确性
    agent: @validator (功能模式)
    criteria: 需求符合度
    priority: P0
    
  technical:  # 技术验证
    scope: 代码质量和架构合规
    agent: @spec-checker + @quality-guard
    criteria: 技术标准
    priority: P0
    
  security:  # 安全验证
    scope: 安全漏洞和风险
    agent: @quality-guard (安全模式)
    criteria: 安全基线
    priority: P1
    
  performance:  # 性能验证
    scope: 性能指标和优化
    agent: @validator (性能模式)
    criteria: 性能基准
    priority: P1
    
  compliance:  # 合规验证
    scope: 标准和规范符合性
    agent: @spec-checker
    criteria: 行业标准
    priority: P2
```

### 验证决策树
```mermaid
graph TD
    A[/validate] --> B{确定验证范围}
    B -->|代码提交| C[提交验证流程]
    B -->|功能发布| D[发布验证流程]
    B -->|系统上线| E[上线验证流程]
    C --> F[代码质量 + 安全检查]
    D --> G[功能验证 + 性能检查]
    E --> H[全维度验证]
    F --> I[生成验证报告]
    G --> I
    H --> I
    I --> J[质量评分]
    J --> K{是否通过}
    K -->|通过| L[发布验证证书]
    K -->|失败| M[生成改进建议]
```

## 协调协议

### Agent协作模式
1. **验证协调器**: @validator
   - 统筹: 验证流程编排
   - 协调: 多agent协作
   - 整合: 验证结果汇总

2. **规范检查器**: @spec-checker
   - 检查: 代码规范符合性
   - 验证: 架构设计标准
   - 审核: 文档完整性

3. **质量守护者**: @quality-guard
   - 监控: 质量指标
   - 检测: 安全漏洞
   - 评估: 风险等级

### 验证执行协议
```yaml
validation_protocol:
  phase_1_preparation:
    - 验证范围确认
    - 基准数据准备
    - 环境状态检查
    
  phase_2_execution:
    - 并行验证启动
    - 实时进度监控
    - 异常快速响应
    
  phase_3_analysis:
    - 结果数据整合
    - 趋势分析
    - 风险评估
    
  phase_4_reporting:
    - 验证报告生成
    - 改进建议提供
    - 质量证书发放
```

## 质量标准

### 验证通过标准
```yaml
pass_criteria:
  functional_validation:
    requirement_coverage: ≥95%
    test_pass_rate: ≥98%
    critical_bugs: 0
    
  technical_validation:
    code_quality_score: ≥85/100
    architecture_compliance: 100%
    documentation_completeness: ≥90%
    
  security_validation:
    vulnerability_scan: PASS
    security_score: ≥80/100
    sensitive_data_protection: 100%
    
  performance_validation:
    performance_regression: <5%
    resource_usage: within_limits
    scalability_test: PASS
```

## 使用示例

### 代码提交验证
```bash
/validate "commit SHA1234"
# → 代码质量检查
# → 安全漏洞扫描
# → 规范符合性验证
# → 快速反馈结果
```

### 功能发布验证
```bash
/validate "用户认证功能"
# → 功能完整性验证
# → 性能指标检查
# → 集成兼容性验证
# → 发布就绪评估
```

### 全系统验证
```bash
/validate "生产就绪检查"
# → 全维度质量验证
# → 安全合规检查
# → 性能基准验证
# → 上线风险评估
```

### 特定标准验证
```bash
/validate "ISO27001合规性"
# → 安全标准符合性
# → 文档完整性检查
# → 流程规范验证
# → 合规证书生成
```

## 输出格式

### 验证报告
```yaml
validation_report:
  overall_status: PASS/FAIL/WARNING
  validation_id: "VAL-2024-001"
  timestamp: "2024-01-15T10:30:00Z"
  
  dimensions:
    functional:
      status: PASS
      score: 96/100
      details: "功能完整性验证通过"
      
    technical:
      status: PASS
      score: 89/100
      details: "代码质量达标，1个优化建议"
      
    security:
      status: WARNING
      score: 78/100
      details: "发现2个中等风险漏洞"
      
    performance:
      status: PASS
      score: 92/100
      details: "性能指标符合预期"
      
  recommendations:
    - "修复SQL注入风险点"
    - "优化数据库查询性能"
    - "更新第三方依赖版本"
```

### 质量证书
```yaml
quality_certificate:
  certificate_id: "QC-2024-001"
  validation_level: "PRODUCTION_READY"
  valid_until: "2024-02-15"
  
  certified_aspects:
    - "功能完整性"
    - "代码质量"
    - "安全基线"
    - "性能标准"
    
  risk_level: "LOW"
  confidence_score: 94/100
```

## 验证策略

### 智能验证优化
- **上下文感知**: 根据变更类型调整验证深度
- **风险驱动**: 基于历史数据优化验证重点
- **效率平衡**: 在质量和速度间找到最佳平衡

### 持续验证
- **增量验证**: 仅验证变更相关部分
- **趋势分析**: 追踪质量指标变化趋势
- **预测性验证**: 基于模式预测潜在问题

## 核心价值

通过多维度验证编排实现：
- **质量保障**: 全方位质量检查确保高质量交付
- **风险控制**: 提前识别和防范潜在风险
- **标准合规**: 确保符合行业和内部标准
- **持续改进**: 基于验证结果持续优化质量