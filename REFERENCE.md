# API 参考手册

## 命令参考

### 开发命令

#### `/implement`
**用途**: 实现新功能  
**复杂度**: 自动评估  
**执行流程**: developer → validator → tester → quality-guard

```bash
# 基础用法
/implement "功能描述"

# 示例
/implement "实现用户注册功能，包含邮箱验证"
/implement "添加购物车功能，支持商品增删改"
```

#### `/fix`
**用途**: 修复Bug（包含三步分析）  
**执行流程**: debugger分析 → developer修复 → tester验证

```bash
# 基础用法
/fix "[严重级别:] 问题描述"

# 严重级别
- critical: 立即处理，影响生产环境
- high: 高优先级，主要功能受影响
- medium: 中等优先级，部分功能受影响
- low: 低优先级，细微问题

# 示例
/fix "critical: 支付接口调用失败"
/fix "修复登录表单验证错误"
```

#### `/debug`
**用途**: 诊断问题（仅分析不修复）  
**特性**: 三步式分析（验证→分析→推荐）

```bash
# 基础用法
/debug "症状描述"

# 示例
/debug "页面加载时间超过5秒"
/debug "critical: 数据库连接频繁超时"
```

#### `/refactor`
**用途**: 代码重构和优化  
**执行流程**: refactorer → tester → quality-guard

```bash
# 基础用法
/refactor "优化目标"

# 示例
/refactor "优化数据库查询性能"
/refactor "消除重复代码，提取公共方法"
```

### 测试命令

#### `/test`
**用途**: 执行测试  
**执行者**: tester + quality-guard

```bash
# 基础用法
/test "[范围] 测试类型"

# 示例
/test "运行所有单元测试"
/test "测试支付模块的集成测试"
```

#### `/validate`
**用途**: 验证功能是否正确实现  
**执行者**: validator + spec-checker

```bash
# 基础用法
/validate "验证目标"

# 示例
/validate "验证用户登录流程"
/validate "确认所有API端点正常工作"
```

#### `/review`
**用途**: 代码审查  
**执行者**: reviewer + quality-guard

```bash
# 基础用法
/review "[模块] 审查重点"

# 示例
/review "审查认证模块的安全性"
/review "检查代码质量和最佳实践"
```

### 架构命令

#### `/design`
**用途**: 系统架构设计  
**执行者**: architect + analyzer

```bash
# 基础用法
/design "设计需求"

# 示例
/design "设计微服务架构，支持100万用户"
/design "设计高可用的消息队列系统"
```

#### `/analyze`
**用途**: 深度代码分析  
**执行者**: analyzer + quality-guard

```bash
# 基础用法
/analyze "分析目标"

# 示例
/analyze "分析技术债务和改进建议"
/analyze "分析系统性能瓶颈"
```

### 支持命令

#### `/init`
**用途**: 初始化新项目  
**执行者**: scaffolder

```bash
# 基础用法
/init "项目类型和技术栈"

# 示例
/init "创建React + TypeScript项目"
/init "初始化Node.js + Express API服务"
```

## 代理参考

### 核心执行层

#### developer
**职责**: 全栈开发实现  
**能力**: 20+编程语言，全栈开发  
**工具权限**: Read, Write, Edit, Bash

#### debugger
**职责**: 问题诊断与分析  
**特性**: 三步式分析框架  
**工具权限**: Read, Edit, MultiEdit, Bash, Grep, Glob

#### refactorer
**职责**: 代码重构与优化  
**工具权限**: Read, Edit, MultiEdit, Bash

### 验证保障层

#### validator
**职责**: 功能验证，反欺诈检测  
**工具权限**: Read, Bash, WebFetch

#### spec-checker
**职责**: 规范检查，标准遵从  
**工具权限**: Read, Grep, Glob

#### tester
**职责**: 测试执行，覆盖率分析  
**工具权限**: Read, Write, Bash

### 质量控制层

#### quality-guard
**职责**: 质量度量，安全扫描  
**检测项**: 
- 代码复杂度
- 安全漏洞
- 性能问题
- 代码坏味道
**工具权限**: Read, Grep, Bash

#### reviewer
**职责**: 代码审查，改进建议  
**工具权限**: Read, Grep

### 架构设计层

#### architect
**职责**: 系统设计，技术选型  
**工具权限**: Read, Write, WebSearch

#### analyzer
**职责**: 深度分析，模式识别  
**工具权限**: Read, Grep, Glob, LS

### 支持服务层

#### scaffolder
**职责**: 项目初始化，模板生成  
**工具权限**: Write, Bash, WebSearch

#### documenter
**职责**: 文档生成（仅按需）  
**工具权限**: Read, Write

### 治理管理层

#### repo-organizer
**职责**: 仓库组织，文件管理  
**工具权限**: Read, Write, Edit, Bash

## 协作模式

### 管道模式
连续处理，前一个代理的输出作为下一个的输入
```
Developer → Validator → Tester → QualityGuard
```

### 并行模式
多个代理同时执行，提高效率
```
Command → [Developer, Documenter, Tester]
```

### 聚合模式
多个代理的结果聚合后返回
```
[Analyzer, Reviewer, QualityGuard] → Command
```

## 质量门控

### 代码坏味道检测

系统自动检测并提示以下代码问题：

1. **僵化性**: 系统难以变更
2. **冗余性**: 重复代码
3. **循环依赖**: 模块相互依赖
4. **脆弱性**: 修改引起意外破坏
5. **晦涩性**: 代码意图不明确
6. **数据泥团**: 参数组过于频繁出现
7. **过度复杂**: 不必要的复杂设计

### 复杂度阈值

| 指标 | 警告 | 错误 |
|------|------|------|
| 圈复杂度 | 10 | 15 |
| 嵌套深度 | 4 | 6 |
| 方法长度 | 30行 | 50行 |
| 文件长度 | 300行 | 500行 |
| 参数个数 | 4 | 7 |

## 使用建议

### 选择正确的命令

- **明确需求** → `/implement`
- **具体问题** → `/fix`
- **不确定问题** → `/debug`
- **代码优化** → `/refactor`
- **功能验证** → `/validate`
- **运行测试** → `/test`
- **质量检查** → `/review`
- **系统设计** → `/design`
- **深度分析** → `/analyze`

### 提供充足上下文

```bash
# 不好的示例
/fix "按钮不工作"

# 好的示例
/fix "提交按钮点击后无响应，控制台显示404错误，影响所有用户"
```

### 使用严重级别

在紧急情况下，使用严重级别标记以获得优先处理：
- `critical`: 生产环境故障
- `high`: 主要功能受影响
- `medium`: 部分功能受影响
- `low`: 细微问题