## ADDED Requirements

### Requirement: User Theme Preference
系统 MUST 允许用户在浅色和深色主题之间切换，并持久化保存用户选择。

#### Scenario: User switches to dark mode
- **WHEN** 用户在设置页开启深色模式
- **THEN** 系统立即应用深色主题并保存偏好

#### Scenario: Persisted theme on next login
- **WHEN** 用户再次登录系统
- **THEN** 系统自动应用上次保存的主题偏好
