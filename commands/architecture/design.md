---
allowed-tools: Read, Write, Glob, LS
description: 系统架构设计命令。智能分析需求，协调architect agent，生成全面的架构设计方案，包含技术选型、架构图和实施指南。
argument-hint: "系统需求、架构类型或设计目标"
---

# Design Command - 系统架构设计编排器

智能协调架构设计流程，通过architect agent生成务实可行的系统架构方案。

## 执行策略

### 输入处理
- **系统需求**: 功能和非功能需求分析
- **现有系统**: 基于现有代码库设计改进
- **技术约束**: 团队技能、预算、时间限制
- **扩展性要求**: 用户规模、性能目标

### 智能路由
```yaml
design_routing:
  greenfield:  # 新系统设计
    scope: 全新架构设计
    flow: architect (完整设计模式)
    deliverables: 
      - 架构决策记录(ADR)
      - 系统架构图
      - 技术选型报告
      - 实施路线图
    
  brownfield:  # 现有系统重构
    scope: 架构优化和演进
    flow: analyzer → architect (演进设计模式)
    deliverables:
      - 现状分析报告
      - 架构改进方案
      - 迁移策略
      - 风险评估
    
  extension:  # 功能扩展
    scope: 局部架构设计
    flow: architect (增量设计模式)
    deliverables:
      - 扩展架构设计
      - 集成方案
      - 影响分析
```

### 设计流程
```mermaid
graph LR
    A[/design] --> B{设计类型}
    B -->|新系统| C[需求分析]
    B -->|现有系统| D[现状分析]
    B -->|功能扩展| E[扩展分析]
    
    C --> F[architect全面设计]
    D --> G[analyzer分析] --> H[architect演进设计]
    E --> I[architect增量设计]
    
    F --> J[架构文档生成]
    H --> J
    I --> J
    
    J --> K[实施指南]
    K --> L[完成]
```

## 协调协议

### Agent调用
1. **主设计者**: @architect
   - 接收: 需求规格、约束条件
   - 输出: 架构设计方案、技术选型、ADR

2. **分析支持**: @analyzer (仅用于现有系统)
   - 接收: 现有代码库路径
   - 输出: 系统现状分析、改进机会识别

3. **质量保障**: @quality-guard
   - 接收: 架构设计方案
   - 输出: 设计质量评估、风险识别

### 设计决策框架
```yaml
decision_framework:
  architecture_style:
    criteria:
      - 团队规模 (< 10人: 单体, > 50人: 微服务)
      - 用户规模 (< 10K: 单体, > 1M: 分布式)
      - 业务复杂度 (低: 分层, 高: 领域驱动)
      - 技术债务接受度
      
  technology_stack:
    evaluation_matrix:
      - 团队熟悉度 (权重: 40%)
      - 生态成熟度 (权重: 30%)
      - 性能需求 (权重: 20%)
      - 成本考虑 (权重: 10%)
      
  deployment_strategy:
    options:
      - single_server: MVP阶段
      - load_balanced: 增长阶段
      - microservices: 规模化阶段
      - serverless: 特定场景
```

## 设计模板

### 新系统设计模板
```yaml
new_system_design:
  requirements_analysis:
    functional:
      - 核心业务功能列表
      - 用户角色和权限
      - 业务流程映射
      
    non_functional:
      - 性能指标 (具体数字)
      - 可用性要求 (SLA)
      - 安全性要求
      - 合规性要求
      
    constraints:
      - 预算限制
      - 时间框架
      - 团队技能
      - 技术栈偏好
      
  architecture_decisions:
    style: "选择的架构风格"
    reasoning: "选择理由"
    trade_offs: "权衡考虑"
    alternatives_considered: "考虑过的替代方案"
    
  technology_stack:
    frontend:
      choice: "技术选择"
      version: "版本"
      reasoning: "选择理由"
      
    backend:
      choice: "技术选择"
      framework: "框架"
      reasoning: "选择理由"
      
    database:
      primary: "主数据库"
      cache: "缓存方案"
      reasoning: "选择理由"
      
    infrastructure:
      hosting: "部署平台"
      ci_cd: "CI/CD工具"
      monitoring: "监控方案"
      
  implementation_phases:
    mvp:
      scope: "最小可行产品范围"
      timeline: "时间估算"
      architecture: "MVP架构"
      
    growth:
      scope: "增长阶段功能"
      scaling_strategy: "扩展策略"
      timeline: "时间估算"
      
    scale:
      scope: "规模化阶段"
      architecture_evolution: "架构演进"
      timeline: "时间估算"
```

### 系统演进设计模板
```yaml
system_evolution_design:
  current_state_analysis:
    architecture_style: "当前架构风格"
    technology_stack: "当前技术栈"
    pain_points: "主要问题"
    metrics: "关键指标"
    
  target_state_vision:
    desired_architecture: "目标架构"
    improvements: "预期改进"
    success_metrics: "成功指标"
    
  migration_strategy:
    approach: "迁移方法 (大爆炸/渐进式)"
    phases: "迁移阶段"
    rollback_plan: "回滚计划"
    risk_mitigation: "风险缓解"
    
  evolutionary_path:
    phase_1:
      changes: "第一阶段变更"
      timeline: "时间框架"
      risks: "风险评估"
      
    phase_2:
      changes: "第二阶段变更"
      timeline: "时间框架"
      risks: "风险评估"
      
    phase_n:
      changes: "最终阶段变更"
      timeline: "时间框架"
      validation: "验证标准"
```

## 输出格式

### 架构设计文档
```yaml
architecture_design_document:
  executive_summary:
    overview: "架构概览"
    key_decisions: "关键决策"
    benefits: "预期收益"
    
  architecture_overview:
    style: "架构风格"
    components: "主要组件"
    data_flow: "数据流向"
    integration_points: "集成点"
    
  detailed_design:
    component_specifications: "组件详细设计"
    api_contracts: "API契约"
    data_models: "数据模型"
    security_design: "安全设计"
    
  implementation_guide:
    development_setup: "开发环境搭建"
    coding_standards: "编码规范"
    testing_strategy: "测试策略"
    deployment_procedures: "部署流程"
    
  appendices:
    adr_records: "架构决策记录"
    risk_register: "风险登记册"
    glossary: "术语表"
```

### 架构图生成
```mermaid
graph TB
    subgraph "Presentation Layer"
        Web[Web Frontend]
        Mobile[Mobile App]
        API[API Gateway]
    end
    
    subgraph "Business Layer"
        Auth[Authentication Service]
        Business[Business Logic Services]
        Workflow[Workflow Engine]
    end
    
    subgraph "Data Layer"
        Cache[(Redis Cache)]
        DB[(Primary Database)]
        Search[(Search Engine)]
    end
    
    subgraph "Infrastructure"
        Monitor[Monitoring]
        Log[Logging]
        Config[Configuration]
    end
    
    Web --> API
    Mobile --> API
    API --> Auth
    API --> Business
    Business --> Cache
    Business --> DB
    Business --> Search
    
    Monitor -.-> API
    Monitor -.-> Business
    Log -.-> API
    Log -.-> Business
```

## 使用示例

### 新项目架构设计
```bash
/design "设计一个支持10万用户的电商平台，团队5人，使用Python/React技术栈，6个月上线"
# → 需求分析
# → architect全面设计
# → 生成架构文档、ADR、实施指南
# → 完成
```

### 现有系统重构
```bash
/design "重构现有单体应用，改进性能和可维护性"
# → analyzer现状分析
# → architect演进设计
# → 生成迁移方案、风险评估
# → 完成
```

### 功能扩展设计
```bash
/design "为现有系统添加实时通知功能"
# → 扩展需求分析
# → architect增量设计
# → 生成集成方案、影响分析
# → 完成
```

## 质量标准

### 设计质量检查
```yaml
design_quality_criteria:
  completeness:
    - 所有功能需求已覆盖
    - 非功能需求已考虑
    - 约束条件已处理
    
  feasibility:
    - 技术方案可实现
    - 团队能力匹配
    - 预算时间合理
    
  maintainability:
    - 架构清晰简洁
    - 组件职责明确
    - 扩展性良好
    
  risk_management:
    - 关键风险已识别
    - 缓解措施已制定
    - 应急计划已准备
```

### 交付物检查清单
```yaml
deliverable_checklist:
  architecture_document:
    - 架构概览图
    - 组件详细设计
    - 技术选型说明
    - 实施路线图
    
  decision_records:
    - 关键决策ADR
    - 选择理由说明
    - 权衡分析
    - 替代方案评估
    
  implementation_guide:
    - 开发环境配置
    - 编码规范
    - 测试策略
    - 部署流程
    
  risk_assessment:
    - 风险识别
    - 影响评估
    - 缓解策略
    - 监控计划
```

## 核心价值

通过智能化的架构设计编排：
- **务实设计**: 基于实际约束的可行性架构
- **全面考虑**: 功能、性能、安全、成本平衡
- **渐进实施**: 分阶段实施降低风险
- **文档完整**: 完整的设计文档和实施指南
- **质量保证**: 设计评审和风险评估