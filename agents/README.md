# 代理系统

01Agent包含13个专业化代理，详细配置见[SYSTEM-CONFIG.md](../SYSTEM-CONFIG.md)

## 代理分层

- **核心执行** (3): developer, debugger, refactorer
- **验证保障** (3): validator, spec-checker, tester  
- **质量控制** (2): quality-guard, reviewer
- **架构设计** (2): architect, analyzer
- **支持服务** (2): scaffolder, documenter

## 使用方式

代理由命令层自动调用，无需手动指定。系统会根据任务复杂度智能选择合适的代理组合。

详细信息请查看：
- [系统配置](../SYSTEM-CONFIG.md) - 完整代理列表
- [使用手册](../USER-GUIDE.md) - 使用指南