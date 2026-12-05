# 561 · 手机远控侧板底色与边框

已全文核读 558 报告并静态复现，源码固定基线 0e2f706。原型 remote.css:499 使用 rgba(34,34,38,.86) 的统一背景与单侧 1px 边缘。RemoteOperationPanel.kt:74 当前额外加纵向渐变和四边框。

修改仅限独立工作树 app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/session/RemoteOperationPanel.kt：改为已有 RemotePalette.panel，drawBehind 绘制左侧 1dp 低透明白色边缘。保留其他控制逻辑、滚动容器及动画。该静态样式由现有 operation、line、more 三组云端截图验证；无需新增镜像单元测试。先检查 diff、LF，改后检查导入与补丁。

实际视频背景的模糊与饱和取样仍是待接入项目，当前修改不将它记为解决。
