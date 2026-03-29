## Why
用户在夜间使用页面时，亮色主题会造成眩光和视觉疲劳，需要提供深色主题。

## What Changes
- 在设置页新增浅色/深色主题切换。
- 将用户主题偏好持久化到用户配置。
- 页面初始化时自动读取并应用主题。

## Capabilities
### New Capabilities
- `theme-preference`: 支持用户切换和保存主题偏好。

### Modified Capabilities
- `settings-ui`: 设置页增加主题开关并展示当前状态。

## Impact
前端设置页、主题样式系统、用户配置读写接口。
