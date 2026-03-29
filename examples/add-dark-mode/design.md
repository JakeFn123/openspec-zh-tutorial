## Context
现有系统仅支持浅色主题，缺少主题状态管理与持久化能力。

## Goals / Non-Goals
**Goals:**
- 支持浅色/深色主题切换
- 持久化用户主题偏好
- 启动时自动恢复主题

**Non-Goals:**
- 本次不支持自定义主题配色
- 本次不改动品牌色策略

## Decisions
- 使用全局 ThemeProvider 管理主题状态。
- 用户偏好写入用户配置表，并在登录后拉取。
- CSS 变量承载主题色，降低组件改造成本。

## Risks / Trade-offs
- 风险: 旧组件可能存在硬编码颜色
  - Mitigation: 增加样式扫描和回归检查清单
