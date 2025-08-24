---
allowed-tools: Read, TodoWrite
description: 诊断和调试系统问题。深度分析异常行为，提供详细诊断报告和解决方案建议。
argument-hint: "问题描述、异常现象或调试目标"
---

# Debug Command - 专业诊断分析编排器

专注于**诊断分析**，调用debugger的三步式分析能力（验证→分析→推荐），提供深入的问题洞察和解决建议，但不执行修复。

## 核心理念

**"深入分析，不做修复"** - 专注于提供高质量的诊断分析，而非执行修复。

## 与fix命令的区别

| 特点 | /debug | /fix |
|------|--------|------|
| **目的** | 诊断分析 | 分析+修复 |
| **输出** | 分析报告 | 修复结果 |
| **执行** | 仅分析 | 包含修复 |
| **适用** | 理解问题 | 解决问题 |

## 执行策略

### 分析模式
```yaml
analysis_modes:
  quick_diagnosis:  # 快速诊断
    time: 30秒-1分钟
    flow: debugger(快速验证)
    focus: 问题确认和初步判断
    output: 基础诊断报告
    
  standard_analysis:  # 标准分析
    time: 2-5分钟
    flow: debugger(三步分析)
    focus: 完整的验证、分析、推荐
    output: 详细分析报告
    
  deep_investigation:  # 深度调查
    time: 5-15分钟
    flow: debugger(深度分析) → analyzer → architect
    focus: 复杂问题的全面调查
    output: 综合诊断报告 + 架构建议
    
  performance_profiling:  # 性能剖析
    time: 5-10分钟
    flow: debugger → analyzer
    focus: 性能瓶颈和优化机会
    output: 性能分析报告
```

### 诊断维度
```yaml
diagnostic_dimensions:
  functional:
    - 功能完整性检查
    - 业务逻辑验证
    - 数据流分析
    
  performance:
    - 响应时间分析
    - 资源使用监控
    - 瓶颈识别
    
  reliability:
    - 错误率统计
    - 稳定性评估
    - 异常模式分析
    
  security:
    - 安全漏洞扫描
    - 权限验证
    - 数据泄露风险
    
  compatibility:
    - 环境兼容性
    - 版本依赖检查
    - 配置一致性
```

### 执行流程
```mermaid
graph TB
    A[/debug 接收问题] --> B{分析深度选择}
    
    B -->|快速| C[debugger 快速验证]
    B -->|标准| D[debugger 三步分析]
    B -->|深度| E[debugger 深度分析]
    
    C --> F[问题验证结果]
    
    D --> G[验证结果]
    D --> H[根因分析]
    D --> I[解决建议]
    
    E --> J[analyzer 协助]
    E --> K[architect 评审]
    
    F --> L[基础报告]
    G --> M[标准报告]
    H --> M
    I --> M
    
    J --> N[综合报告]
    K --> N
    
    L --> O[输出分析结果]
    M --> O
    N --> O
```

## 协调协议

### 与debugger的协作
```yaml
request_to_debugger:
  analysis_request:
    mode: quick/standard/deep
    problem_description: "问题描述"
    context: "相关上下文"
    
  expected_response:
    verification: "问题验证结果"
    analysis: "根因分析"
    recommendations: "解决建议"
    confidence: "置信度评分"
```

### 辅助Agent调用（可选）
```yaml
supporting_agents:
  analyzer:
    when: "需要代码质量分析"
    purpose: "补充代码层面的分析"
    
  architect:
    when: "涉及架构问题"
    purpose: "提供架构层面的建议"
    
  quality-guard:
    when: "生产环境问题"
    purpose: "风险评估和预防措施"
```

### 诊断协议
```yaml
diagnostic_protocol:
  data_collection:
    - 日志收集和分析
    - 性能指标采集
    - 配置信息检查
    - 环境状态评估
    
  analysis_process:
    - 模式识别和匹配
    - 相关性分析
    - 时间线重构
    - 影响范围评估
    
  hypothesis_testing:
    - 假设生成和验证
    - 实验设计
    - 结果分析
    - 结论确认
```

## 诊断方法

### 问题分类
```yaml
problem_categories:
  runtime_errors:
    symptoms: 异常抛出、崩溃
    methods: 堆栈分析、内存检查
    
  performance_issues:
    symptoms: 响应慢、资源占用高
    methods: 性能分析、瓶颈定位
    
  logical_bugs:
    symptoms: 结果错误、行为异常
    methods: 数据流跟踪、状态分析
    
  integration_failures:
    symptoms: 服务调用失败、通信错误
    methods: 网络分析、协议检查
    
  configuration_problems:
    symptoms: 启动失败、功能缺失
    methods: 配置审查、环境对比
```

### 分析技术
```yaml
analysis_techniques:
  log_analysis:
    - 错误模式识别
    - 时间序列分析
    - 异常事件关联
    
  performance_profiling:
    - CPU使用分析
    - 内存使用模式
    - I/O操作监控
    
  code_analysis:
    - 静态代码检查
    - 动态行为追踪
    - 依赖关系分析
    
  system_monitoring:
    - 实时指标监控
    - 趋势分析
    - 异常检测
```

## 使用示例

### 示例1：快速验证
```bash
/debug "TypeError: Cannot read property 'id' of null"

# 执行过程：
# → debugger 快速验证
# → 确认问题存在，定位到代码位置
# → 提供空值处理建议
# → 输出基础报告
```

### 示例2：标准分析
```bash
/debug "API响应时间从200ms增加到800ms"

# 执行过程：
# → debugger 三步式分析
# [验证] 确认性能下降，影响所有API
# [分析] 发现数据库查询无索引（置信度92%）
# [推荐] 添加索引 + 查询优化
# → 输出详细分析报告
```

### 示例3：深度调查
```bash
/debug "微服务间通信偶尔失败，无明显规律"

# 执行过程：
# → debugger 深度分析
# → analyzer 协助分析代码质量
# → architect 评估架构设计
# → 发现网络超时设置和重试机制问题
# → 输出综合诊断报告 + 架构改进建议
```

### 示例4：性能剖析
```bash  
/debug performance "页面加载缓慢"

# 执行过程：
# → debugger 性能分析模式
# → analyzer 辅助分析
# → 识别前端资源加载和渲染瓶颈
# → 输出性能优化建议
```

## 输出格式

### 三步式分析报告
```yaml
analysis_report:
  # 阶段1：问题验证
  verification:
    problem_exists: true
    reproducible: "100% (5/5 attempts)"
    severity: "Critical"
    impact: "全体用户受影响"
    false_positive: false
    
  # 阶段2：根因分析  
  root_cause_analysis:
    primary_cause:
      description: "数据库连接池配置不当"
      confidence: 95%
      evidence:
        - "连接池大小仅为10"
        - "高峰期并发连接超过100"
        - "连接超时设置不合理"
        
    contributing_factors:
      - "缺少连接池监控"
      - "无自动扩缩容机制"
      
    analysis_depth: "Level 3 - 架构层分析"
    
  # 阶段3：解决建议
  recommendations:
    optimal_solution:
      description: "重新配置连接池并添加监控"
      steps:
        - "调整连接池大小至50"
        - "设置合理的超时参数"
        - "添加连接池监控告警"
      confidence: 90%
      expected_result: "彻底解决连接问题"
      
    alternative:
      description: "使用连接池代理"
      reason: "更灵活的连接管理"
      
    workaround:
      description: "临时增加连接池大小"
      limitation: "仅为短期解决方案"
      
  # 元数据
  metadata:
    analysis_time: "3分钟"
    analysis_mode: "standard"
    confidence_level: "High (>90%)"
    next_steps:
      - "如需修复，使用 /fix 命令"
      - "如需更深入分析，使用 deep 模式"
```

### 解决建议
```yaml
recommendations:
  immediate_actions:
    - 重启应用释放连接
    - 临时增加连接池大小
    - 激活紧急监控
    
  short_term_fixes:
    - 修复连接泄漏代码
    - 优化连接池配置
    - 增强错误处理
    
  long_term_improvements:
    - 实施连接池监控
    - 建立自动伸缩机制
    - 完善测试覆盖
```

### 监控建议
```yaml
monitoring_enhancements:
  metrics_to_track:
    - 连接池使用率
    - 连接创建/销毁速率
    - 数据库响应时间
    
  alerts_to_setup:
    - 连接池使用率 > 80%
    - 连接泄漏检测
    - 数据库响应时间异常
    
  dashboards_to_create:
    - 数据库连接健康度
    - 应用性能综合视图
```

## 质量保证

### 诊断准确性
- **多维验证**: 从多个角度确认诊断
- **证据收集**: 确保有足够支撑证据
- **假设验证**: 通过实验验证诊断假设
- **结果回溯**: 验证解决方案有效性

### 报告质量
- **清晰性**: 问题描述准确明了
- **可行性**: 建议具有操作性
- **优先级**: 按紧急程度排序
- **可追踪**: 提供验证和监控方法

## 核心价值

通过**专业诊断分析**，实现：
- **深入理解**: 通过三步分析彻底理解问题
- **精准定位**: 高置信度的根因分析
- **专业建议**: 提供多种解决方案供选择
- **不做修复**: 专注分析，修复交给/fix命令

> "理解问题是解决问题的前提" - Debug命令专注于深入理解