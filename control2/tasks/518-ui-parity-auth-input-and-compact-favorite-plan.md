# 518 · Auth Key 取证和窄窗收藏操作空间

[Actions 46874934212](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46874934212) 的 `e5f490122b56011a79d12943fbe6a6659926ddca` 浏览器为 120/127。六条连接案共用的 `enterText` 对 Compose Auth Key 的可编辑节点调用原生表单 `inputValue()`，在提交前报节点类型错误。紧凑收藏页则实测「取消收藏」按钮只有 `0×34` 像素。

- Auth Key 用例保留可信点击与聚焦，改用逐键输入。在语义字段验证收到同长度掩码后，真点登录并等待请求和状态回执。避免对可编辑 `div` 调用原生 `inputValue()`。
- `DesktopDevicesPage.kt:281` 的收藏设备名称和长 ID 采用弹性宽度。完整 ID 允许在窄窗内换行，右侧连接及取消收藏先取得自身空间。云端仍实际点击垃圾桶并核列表更新。
- 拆分取证失败和应用布局实差。与 [515](515-ui-parity-phone-device-vanishes-plan.md)、[516](516-ui-parity-window-restore-label-plan.md)、[517](517-ui-parity-nonempty-line-card-plan.md) 同批。先核源码和 LF，本机静态检查，云端取证。
