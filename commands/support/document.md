---
allowed-tools: Read, Glob, Grep
description: 文档生成命令。仅在明确要求时协调documenter agent生成技术文档、API文档、用户指南等，遵循"按需生成"原则。
argument-hint: "文档类型、生成范围或具体文档需求"
---

# Document Command - 文档生成编排器

按需文档生成编排器，严格遵循"仅在明确要求时生成"原则，通过documenter agent提供高质量的技术文档生成服务。

## 核心原则

### 被动生成哲学
- **明确请求**: 仅在用户明确要求生成文档时执行
- **需求确认**: 确认文档类型和范围后再启动
- **质量优先**: 生成高质量、有用的文档
- **维护友好**: 生成易于维护和更新的文档

### 触发条件验证
```yaml
trigger_validation:
  explicit_keywords:
    - "生成文档", "创建文档", "写文档"
    - "generate documentation", "create docs"
    - "document this", "write documentation"
    
  document_type_keywords:
    api_docs: ["API文档", "接口文档", "OpenAPI", "Swagger"]
    user_guide: ["用户指南", "使用说明", "user guide", "manual"]
    tech_docs: ["技术文档", "开发文档", "technical docs"]
    readme: ["README", "项目说明", "project description"]
    architecture: ["架构文档", "设计文档", "architecture docs"]
    
  negative_indicators:
    - "don't", "不要", "无需", "skip"
    - "no documentation", "without docs"
```

## 执行策略

### 请求分析
- **意图识别**: 确认是否真的需要生成文档
- **类型识别**: 确定需要生成的文档类型
- **范围确定**: 明确文档覆盖的代码范围
- **格式偏好**: 识别期望的输出格式

### 智能路由
```yaml
documentation_routing:
  api_documentation:  # API文档生成
    trigger: "API文档", "接口文档", "OpenAPI"
    flow: documenter (API模式)
    analysis:
      - 扫描路由定义
      - 提取端点信息
      - 解析请求响应模型
      - 生成OpenAPI规范
    deliverables:
      - OpenAPI 3.0规范文件
      - Markdown API文档
      - Postman集合 (可选)
      - 交互式文档 (可选)
    
  user_documentation:  # 用户文档
    trigger: "用户指南", "使用说明", "user guide"
    flow: documenter (用户模式)
    analysis:
      - 识别主要功能
      - 提取使用示例
      - 生成步骤说明
      - 整理常见问题
    deliverables:
      - 用户指南
      - 快速开始教程
      - 功能说明
      - 故障排除指南
    
  technical_documentation:  # 技术文档
    trigger: "技术文档", "开发文档", "technical docs"
    flow: documenter (技术模式)
    analysis:
      - 代码结构分析
      - 架构组件识别
      - 设计决策提取
      - 开发指南整理
    deliverables:
      - 技术架构文档
      - 开发者指南
      - 代码规范
      - 贡献指南
    
  project_documentation:  # 项目文档
    trigger: "README", "项目说明", "project docs"
    flow: documenter (项目模式)
    analysis:
      - 项目信息提取
      - 安装步骤识别
      - 使用示例生成
      - 配置说明整理
    deliverables:
      - README.md
      - 安装指南
      - 配置文档
      - 更新日志
```

### 文档生成流程
```mermaid
graph LR
    A[/document] --> B{请求验证}
    B -->|无明确请求| C[拒绝执行]
    B -->|有明确请求| D{文档类型识别}
    
    D -->|API文档| E[代码扫描分析]
    D -->|用户文档| F[功能分析]
    D -->|技术文档| G[架构分析]
    D -->|项目文档| H[项目信息分析]
    
    E --> I[documenter API模式]
    F --> J[documenter 用户模式]
    G --> K[documenter 技术模式]
    H --> L[documenter 项目模式]
    
    I --> M[文档质量验证]
    J --> M
    K --> M
    L --> M
    
    M --> N[生成报告]
    N --> O[完成]
    
    C --> P[返回说明]
```

## 协调协议

### Agent调用
1. **前置验证**: 
   - 确认文档生成请求的明确性
   - 识别文档类型和范围
   - 验证代码库可访问性

2. **主执行者**: @documenter
   - 接收: 文档生成配置和代码分析结果
   - 输出: 指定类型和格式的文档

3. **质量保障**: 内置质量检查
   - 文档完整性验证
   - 格式规范检查
   - 链接有效性验证

### 文档类型处理器
```yaml
document_processors:
  api_processor:
    input: 代码库路径, API路由文件
    analysis:
      - FastAPI/Flask: 自动发现端点
      - Express.js: 路由文件扫描
      - Spring Boot: 注解分析
      - Go Gin: 路由注册分析
    output: OpenAPI规范 + Markdown文档
    
  code_processor:
    input: 源代码目录
    analysis:
      - 函数/类文档字符串提取
      - 类型注解分析
      - 注释结构化解析
      - 模块依赖关系
    output: 代码文档 + 架构图
    
  project_processor:
    input: 项目根目录
    analysis:
      - package.json/pyproject.toml解析
      - 脚本命令分析
      - 依赖关系识别
      - 配置文件扫描
    output: README + 项目文档
```

## 文档模板系统

### API文档模板
```yaml
api_documentation_template:
  openapi_spec:
    openapi: "3.0.3"
    info:
      title: "${project_name} API"
      version: "${version}"
      description: "${description}"
      contact:
        name: "${author}"
        email: "${email}"
      license:
        name: "${license}"
        
    servers:
      - url: "http://localhost:${port}"
        description: "Development server"
      - url: "${production_url}"
        description: "Production server"
        
    paths: "${generated_paths}"
    components: 
      schemas: "${generated_schemas}"
      securitySchemes: "${auth_schemes}"
      
  markdown_template: |
    # ${project_name} API Documentation
    
    ## Overview
    ${api_description}
    
    ## Base URL
    ```
    ${base_url}
    ```
    
    ## Authentication
    ${auth_description}
    
    ## Endpoints
    
    ${generated_endpoints}
    
    ## Data Models
    
    ${generated_models}
    
    ## Error Codes
    
    ${error_codes}
    
    ## Examples
    
    ${usage_examples}
```

### 用户指南模板
```yaml
user_guide_template:
  structure: |
    # ${project_name} User Guide
    
    ## Introduction
    ${introduction}
    
    ## Getting Started
    ${getting_started}
    
    ## Features
    ${feature_list}
    
    ## Common Tasks
    ${common_tasks}
    
    ## Troubleshooting
    ${troubleshooting}
    
    ## FAQ
    ${faq}
    
  sections:
    getting_started: |
      ### Installation
      ${installation_steps}
      
      ### Configuration
      ${configuration_steps}
      
      ### First Use
      ${first_use_guide}
      
    features: |
      ### Core Features
      ${core_features}
      
      ### Advanced Features
      ${advanced_features}
      
    troubleshooting: |
      ### Common Issues
      ${common_issues}
      
      ### Error Messages
      ${error_explanations}
      
      ### Getting Help
      ${support_resources}
```

### 技术文档模板
```yaml
technical_documentation_template:
  architecture_doc: |
    # ${project_name} Technical Documentation
    
    ## Architecture Overview
    ${architecture_overview}
    
    ## System Components
    ${component_descriptions}
    
    ## Data Flow
    ${data_flow_diagrams}
    
    ## Technology Stack
    ${tech_stack}
    
    ## Design Patterns
    ${design_patterns}
    
    ## Security Considerations
    ${security_notes}
    
    ## Performance Considerations
    ${performance_notes}
    
    ## Deployment
    ${deployment_guide}
    
  developer_guide: |
    # Developer Guide
    
    ## Development Setup
    ${dev_setup}
    
    ## Code Organization
    ${code_structure}
    
    ## Coding Standards
    ${coding_standards}
    
    ## Testing Strategy
    ${testing_guidelines}
    
    ## Building and Deployment
    ${build_deploy}
    
    ## Contributing
    ${contribution_guidelines}
```

## 文档格式支持

### 输出格式选项
```yaml
supported_formats:
  markdown:
    extension: ".md"
    use_cases: ["README", "用户指南", "技术文档"]
    features: ["GitHub兼容", "易于维护", "版本控制友好"]
    
  openapi:
    extension: ".yaml / .json"
    use_cases: ["API文档"]
    features: ["标准规范", "工具生成", "交互式文档"]
    
  html:
    extension: ".html"
    use_cases: ["静态文档站点"]
    features: ["样式丰富", "搜索功能", "导航便利"]
    
  pdf:
    extension: ".pdf"
    use_cases: ["正式文档", "离线阅读"]
    features: ["格式固定", "打印友好", "分发便利"]
    
  confluence:
    format: "confluence markup"
    use_cases: ["企业知识库"]
    features: ["团队协作", "权限控制", "搜索集成"]
```

### 格式转换支持
```yaml
format_conversion:
  markdown_to_html:
    tools: ["marked", "markdown-it"]
    features: ["语法高亮", "目录生成", "主题支持"]
    
  openapi_to_docs:
    tools: ["swagger-ui", "redoc", "stoplight"]
    features: ["交互式", "试用功能", "代码生成"]
    
  markdown_to_pdf:
    tools: ["puppeteer", "wkhtmltopdf"]
    features: ["样式保持", "分页优化", "书签生成"]
```

## 使用示例

### 生成API文档
```bash
/document "为这个Flask API项目生成OpenAPI文档"
# → 请求验证: 明确的API文档请求
# → 代码扫描: Flask路由和模型分析
# → documenter API模式
# → 生成OpenAPI 3.0规范和Markdown文档
# → 完成
```

### 生成用户指南
```bash
/document "创建用户使用手册，包含安装和配置说明"
# → 请求验证: 明确的用户文档请求
# → 功能分析: 识别主要功能和使用流程
# → documenter 用户模式
# → 生成用户指南和快速开始教程
# → 完成
```

### 生成技术文档
```bash
/document "生成开发者技术文档，包含架构设计和代码规范"
# → 请求验证: 明确的技术文档请求
# → 架构分析: 代码结构和设计模式分析
# → documenter 技术模式
# → 生成技术架构文档和开发指南
# → 完成
```

### 更新README文件
```bash
/document "更新项目README，添加新功能说明"
# → 请求验证: 明确的README更新请求
# → 项目信息分析: 新功能识别和描述
# → documenter 项目模式
# → 更新README.md文件
# → 完成
```

## 质量保证

### 文档质量检查
```yaml
quality_checks:
  completeness:
    - 所有公共API都有文档
    - 参数和返回值都有说明
    - 错误情况都有描述
    - 使用示例完整
    
  accuracy:
    - 代码示例可以运行
    - API描述与实现一致
    - 版本信息正确
    - 链接有效
    
  usability:
    - 结构清晰易导航
    - 语言简洁明了
    - 示例实用
    - 搜索友好
    
  maintainability:
    - 模块化组织
    - 版本控制友好
    - 更新机制明确
    - 自动化生成部分标记
```

### 文档测试验证
```yaml
documentation_testing:
  link_validation:
    - 内部链接检查
    - 外部链接有效性
    - 图片资源可访问
    
  code_example_testing:
    - 代码示例语法检查
    - 示例代码可执行性验证
    - API调用示例测试
    
  format_validation:
    - Markdown语法检查
    - OpenAPI规范验证
    - HTML结构验证
```

## 输出格式

### 成功生成响应
```yaml
documentation_result:
  status: SUCCESS
  generated_documents:
    - type: "api_documentation"
      format: "openapi"
      path: "docs/api/openapi.yaml"
      description: "完整的API规范文档"
      
    - type: "api_documentation"
      format: "markdown"
      path: "docs/api/README.md"
      description: "API使用指南"
      
    - type: "user_guide"
      format: "markdown"
      path: "docs/user-guide.md"
      description: "用户使用手册"
      
  statistics:
    endpoints_documented: 15
    models_documented: 8
    examples_generated: 12
    pages_created: 3
    
  validation_results:
    completeness_score: 95
    accuracy_verified: true
    links_validated: true
    examples_tested: true
    
  next_steps:
    - "Review generated documentation"
    - "Test API examples"
    - "Setup documentation hosting"
    - "Configure auto-update workflow"
```

### 拒绝执行响应
```yaml
rejection_response:
  status: SKIPPED
  reason: "No explicit documentation request detected"
  explanation: |
    The document command only generates documentation when explicitly requested.
    
    To generate documentation, please use phrases like:
    - "生成API文档"
    - "创建用户指南"
    - "generate documentation"
    - "write technical docs"
    
  examples:
    - "/document '为这个项目生成API文档'"
    - "/document '创建用户使用指南'"
    - "/document '生成开发者技术文档'"
    
  alternative_suggestions:
    - "Use /init for project setup with basic documentation"
    - "Use /review for code analysis without documentation"
```

### 错误处理
```yaml
error_handling:
  insufficient_code_analysis:
    message: "无法分析代码结构，文档生成不完整"
    action: "请确保代码库可访问且结构清晰"
    
  unsupported_framework:
    message: "暂不支持该框架的自动文档生成"
    action: "请提供手动配置或使用通用模式"
    suggestions:
      - "手动标注API端点"
      - "使用标准注释格式"
      
  format_conversion_failed:
    message: "文档格式转换失败"
    action: "使用原始格式或选择其他格式"
```

## 维护策略

### 文档同步机制
```yaml
synchronization:
  trigger_conditions:
    - 代码API变更检测
    - 版本号更新
    - 配置文件修改
    
  update_strategies:
    incremental: "只更新变更部分"
    full_regeneration: "完全重新生成"
    manual_review: "标记需要人工审查的部分"
    
  version_control:
    - 文档版本与代码版本对应
    - 变更日志自动生成
    - 历史版本保留
```

### 自动化集成
```yaml
automation_integration:
  ci_cd_hooks:
    pre_commit: "文档格式检查"
    pre_push: "文档完整性验证"
    post_merge: "自动文档更新检测"
    
  scheduled_tasks:
    - 每周链接有效性检查
    - 每月文档质量评估
    - 季度文档架构审查
```

## 核心价值

通过严格按需的文档生成编排：
- **按需服务**: 只在真正需要时生成文档，避免文档冗余
- **质量优先**: 生成高质量、有用的文档内容
- **多格式支持**: 支持各种文档格式和输出需求
- **自动化程度高**: 从代码自动提取信息，减少手工维护
- **维护友好**: 提供文档同步和更新机制
- **开发者友好**: 清晰的触发机制和明确的输出结果