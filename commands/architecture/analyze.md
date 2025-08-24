---
allowed-tools: Read, Grep, Glob, LS
description: 代码分析命令。深度分析代码库结构、依赖关系、设计模式，生成可视化分析报告，识别改进机会和技术债务。
argument-hint: "分析类型、目标路径或具体关注点"
---

# Analyze Command - 代码深度分析编排器

智能协调代码分析流程，通过analyzer agent生成数据驱动的洞察和可操作的改进建议。

## 执行策略

### 输入处理
- **全面分析**: 完整代码库深度分析
- **目标分析**: 特定模块或组件分析
- **问题诊断**: 性能、安全、质量问题排查
- **趋势分析**: 代码库健康度趋势跟踪

### 智能路由
```yaml
analysis_routing:
  comprehensive:  # 全面分析
    scope: 完整代码库
    duration: "10-15分钟"
    flow: analyzer (深度模式)
    deliverables:
      - 架构结构分析
      - 依赖关系图
      - 代码质量报告
      - 改进机会识别
    
  targeted:  # 目标分析
    scope: 特定模块/组件
    duration: "3-5分钟"
    flow: analyzer (聚焦模式)
    deliverables:
      - 模块详细分析
      - 局部优化建议
      - 重构机会
    
  diagnostic:  # 问题诊断
    scope: 问题定位和分析
    duration: "5-10分钟"
    flow: analyzer (诊断模式)
    deliverables:
      - 问题根因分析
      - 影响评估
      - 解决方案建议
    
  monitoring:  # 持续监控
    scope: 代码库健康度跟踪
    duration: "1-2分钟"
    flow: analyzer (快速扫描模式)
    deliverables:
      - 健康度仪表板
      - 趋势报告
      - 预警提醒
```

### 分析流程
```mermaid
graph LR
    A[/analyze] --> B{分析类型}
    B -->|comprehensive| C[全面扫描]
    B -->|targeted| D[目标扫描]
    B -->|diagnostic| E[问题诊断]
    B -->|monitoring| F[健康监控]
    
    C --> G[analyzer深度分析]
    D --> H[analyzer聚焦分析]
    E --> I[analyzer诊断分析]
    F --> J[analyzer快速扫描]
    
    G --> K[综合报告生成]
    H --> L[模块报告生成]
    I --> M[诊断报告生成]
    J --> N[监控仪表板]
    
    K --> O[改进建议]
    L --> O
    M --> P[解决方案]
    N --> Q[预警处理]
```

## 协调协议

### Agent调用
1. **主分析者**: @analyzer
   - 接收: 代码库路径、分析范围、关注点
   - 输出: 分析报告、可视化图表、改进建议

2. **质量验证**: @quality-guard
   - 接收: 分析结果
   - 输出: 质量评估、合规检查

3. **架构咨询**: @architect (可选)
   - 接收: 架构分析结果
   - 输出: 架构改进建议

### 分析维度配置
```yaml
analysis_dimensions:
  structure:
    focus: "架构结构和组织"
    metrics:
      - 模块化程度
      - 层次清晰度
      - 组件耦合度
      - 目录组织合理性
      
  quality:
    focus: "代码质量和可维护性"
    metrics:
      - 圈复杂度
      - 认知复杂度
      - 重复代码率
      - 可维护性指数
      
  dependencies:
    focus: "依赖关系和模块化"
    metrics:
      - 依赖方向
      - 循环依赖
      - 未使用依赖
      - 版本冲突
      
  security:
    focus: "安全漏洞和风险"
    metrics:
      - 已知漏洞
      - 安全模式违反
      - 敏感信息泄露
      - 权限控制缺失
      
  performance:
    focus: "性能影响和优化"
    metrics:
      - 算法复杂度
      - 内存使用模式
      - IO操作效率
      - 缓存策略
```

## 分析类型

### 全面架构分析
```yaml
comprehensive_analysis:
  phase_1_overview:
    duration: "30秒"
    actions:
      - 项目规模统计
      - 技术栈识别
      - 目录结构映射
      - 明显问题标记
      
  phase_2_structure:
    duration: "2分钟"
    actions:
      - 架构层次识别
      - 组件关系映射
      - 模块边界分析
      - 设计模式检测
      
  phase_3_quality:
    duration: "3分钟"
    actions:
      - 复杂度计算
      - 重复代码检测
      - 测试覆盖分析
      - 文档完整性评估
      
  phase_4_dependencies:
    duration: "2分钟"
    actions:
      - 依赖图构建
      - 循环依赖检测
      - 外部依赖审计
      - 版本兼容性检查
      
  phase_5_insights:
    duration: "2分钟"
    actions:
      - 改进机会识别
      - 风险评估
      - 优先级排序
      - 建议生成
```

### 目标组件分析
```yaml
targeted_analysis:
  component_focus:
    scope: "特定组件或模块"
    deep_dive:
      - 组件职责分析
      - 接口设计评估
      - 内部实现质量
      - 测试覆盖情况
      
  integration_analysis:
    scope: "组件间集成"
    focus_areas:
      - 数据流分析
      - 调用关系图
      - 异常传播路径
      - 性能瓶颈识别
      
  evolution_tracking:
    scope: "组件演进历史"
    insights:
      - 变更频率分析
      - 缺陷密度趋势
      - 维护成本评估
      - 重构时机建议
```

### 问题诊断分析
```yaml
diagnostic_analysis:
  performance_diagnosis:
    triggers:
      - "系统响应慢"
      - "内存使用高"
      - "CPU占用率高"
    analysis_steps:
      - 热点代码识别
      - 算法复杂度分析
      - 数据库查询优化
      - 缓存策略评估
      
  security_audit:
    triggers:
      - "安全漏洞报告"
      - "合规检查需求"
    analysis_steps:
      - 已知漏洞扫描
      - 代码安全模式检查
      - 敏感数据处理审计
      - 权限控制验证
      
  maintainability_assessment:
    triggers:
      - "开发效率下降"
      - "缺陷率上升"
    analysis_steps:
      - 复杂度热点图
      - 技术债务量化
      - 重构优先级排序
      - 架构改进建议
```

## 输出格式

### 综合分析报告
```yaml
comprehensive_report:
  executive_summary:
    health_score: 85  # 0-100分
    key_findings:
      - "代码质量良好，平均复杂度8.5"
      - "存在3个循环依赖需要解决"
      - "测试覆盖率65%，建议提升至80%"
      - "15%重复代码可以优化"
    
    recommendations:
      - priority: HIGH
        action: "解决循环依赖问题"
        impact: "提高模块化，降低维护成本"
        effort: "2-3天"
        
      - priority: MEDIUM
        action: "提升测试覆盖率"
        impact: "降低缺陷率，提高信心"
        effort: "1周"
        
  detailed_analysis:
    architecture:
      style: "分层架构"
      layers: ["表现层", "业务层", "数据层"]
      coupling: "中等耦合"
      cohesion: "高内聚"
      pattern_usage: ["Repository", "Factory", "Observer"]
      
    code_metrics:
      total_files: 156
      total_lines: 45678
      complexity:
        average: 8.5
        max: 24
        distribution: "80%简单，15%中等，5%复杂"
      duplication: "15%"
      test_coverage: "65%"
      
    dependency_analysis:
      external_dependencies: 23
      internal_modules: 12
      circular_dependencies: 3
      unused_dependencies: 2
      security_vulnerabilities: 1
      
    hotspots:
      complexity_hotspots:
        - file: "src/payment/service.js"
          complexity: 24
          recommendation: "拆分为多个小函数"
          
      duplication_hotspots:
        - pattern: "表单验证逻辑"
          occurrences: 8
          recommendation: "提取公共验证库"
          
    improvement_opportunities:
      high_impact_low_effort:
        - "移除未使用的依赖"
        - "修复ESLint警告"
        - "统一代码格式"
        
      high_impact_high_effort:
        - "解决循环依赖"
        - "重构复杂函数"
        - "增加集成测试"
```

### 可视化图表生成
```javascript
// 依赖关系图
const dependencyGraph = {
  nodes: [
    {id: 'user', label: 'User Module', group: 'core'},
    {id: 'auth', label: 'Auth Module', group: 'core'},
    {id: 'order', label: 'Order Module', group: 'business'},
    {id: 'payment', label: 'Payment Module', group: 'business'}
  ],
  edges: [
    {from: 'user', to: 'auth', label: 'depends on'},
    {from: 'order', to: 'user', label: 'depends on'},
    {from: 'order', to: 'payment', label: 'depends on'},
    {from: 'payment', to: 'user', label: 'depends on', color: 'red'}  // 可能的问题
  ]
};

// 复杂度热力图
const complexityHeatmap = {
  data: [
    {file: 'user/service.js', complexity: 12, loc: 340},
    {file: 'auth/manager.js', complexity: 8, loc: 210},
    {file: 'payment/service.js', complexity: 24, loc: 560},
    {file: 'order/processor.js', complexity: 15, loc: 420}
  ],
  visualization: 'bubble_chart'  // 复杂度vs代码行数
};

// 技术债务仪表板
const techDebtDashboard = {
  overall_health: 85,
  dimensions: {
    code_quality: 78,
    test_coverage: 65,
    documentation: 70,
    security: 92,
    performance: 88
  },
  trends: {
    quality_trend: 'improving',
    debt_trend: 'stable',
    coverage_trend: 'improving'
  }
};
```

### 监控仪表板
```yaml
health_dashboard:
  current_status:
    overall_health: 85
    last_updated: "2024-01-15 14:30:00"
    trend: "stable"
    
  key_metrics:
    complexity:
      current: 8.5
      target: "<10"
      trend: "↓ -0.3"
      status: "good"
      
    test_coverage:
      current: "65%"
      target: ">80%"
      trend: "↑ +5%"
      status: "improving"
      
    technical_debt:
      current: "120h"
      target: "<100h"
      trend: "↑ +15h"
      status: "attention_needed"
      
    security_score:
      current: 92
      target: ">90"
      trend: "→ 0"
      status: "excellent"
      
  alerts:
    - type: "warning"
      message: "新增循环依赖在payment模块"
      timestamp: "2024-01-15 10:15:00"
      
    - type: "info"
      message: "测试覆盖率提升5%"
      timestamp: "2024-01-14 16:20:00"
      
  recommendations:
    - priority: "high"
      action: "解决payment模块循环依赖"
      estimated_effort: "4小时"
      
    - priority: "medium"
      action: "为核心业务逻辑增加测试"
      estimated_effort: "2天"
```

## 使用示例

### 全面代码库分析
```bash
/analyze "全面分析当前项目的代码质量和架构"
# → analyzer深度分析
# → 生成综合报告、可视化图表
# → 识别改进机会和优先级
# → 完成
```

### 特定模块分析
```bash
/analyze "分析src/payment/模块的代码质量和设计"
# → analyzer聚焦分析payment模块
# → 生成模块详细报告
# → 提供重构建议
# → 完成
```

### 性能问题诊断
```bash
/analyze "诊断系统性能问题，重点关注响应时间"
# → analyzer性能诊断
# → 识别性能瓶颈
# → 生成优化建议
# → 完成
```

### 健康度监控
```bash
/analyze monitoring
# → analyzer快速扫描
# → 更新健康度仪表板
# → 生成趋势报告
# → 检查预警条件
# → 完成
```

## 分析配置

### 分析深度设置
```yaml
analysis_depth:
  quick:
    time_limit: "30秒"
    focus: "概览和明显问题"
    depth: "表面分析"
    
  standard:
    time_limit: "5分钟"
    focus: "结构、质量、依赖"
    depth: "中等深度"
    
  comprehensive:
    time_limit: "15分钟"
    focus: "全方位深度分析"
    depth: "深度分析"
    
  diagnostic:
    time_limit: "10分钟"
    focus: "特定问题诊断"
    depth: "问题导向"
```

### 报告自定义
```yaml
report_customization:
  audience:
    developer:
      focus: "技术细节、重构建议"
      format: "详细技术报告"
      
    manager:
      focus: "健康度、风险、成本"
      format: "执行摘要"
      
    architect:
      focus: "架构问题、设计改进"
      format: "架构分析报告"
      
  output_formats:
    - markdown: "文本报告"
    - html: "交互式报告"
    - json: "结构化数据"
    - dashboard: "可视化仪表板"
```

## 核心价值

通过智能化的代码分析编排：
- **数据驱动**: 基于客观度量的分析洞察
- **全面覆盖**: 结构、质量、依赖、安全全方位分析
- **可操作性**: 具体的改进建议和优先级排序
- **可视化**: 直观的图表和仪表板展示
- **持续监控**: 代码库健康度趋势跟踪