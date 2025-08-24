# 命令系统

01Agent包含10个专业化命令，详细配置见[SYSTEM-CONFIG.md](../SYSTEM-CONFIG.md)

## 命令分类

- **开发命令** (4): implement, fix, debug, refactor
- **测试命令** (3): test, validate, review
- **架构命令** (2): design, analyze  
- **支持命令** (1): init

## 使用方式

命令负责工作流编排和智能路由，通过协调专业代理完成任务。系统会根据任务复杂度自动选择最佳执行策略。

详细信息请查看：
- [系统配置](../SYSTEM-CONFIG.md) - 完整命令列表
- [使用手册](../USER-GUIDE.md) - 使用指南
- [场景指南](../SCENARIO-GUIDE.md) - 场景解决方案