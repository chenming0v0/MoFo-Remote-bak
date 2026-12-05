# 551 · 控件取证等待、设备刷新和未知延迟

`9ae649aa8e4090795b1295823627497d3a950c5e` 的 [Actions 46882461572](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46882461572) 浏览器 127/130。三个桌面用例的堆栈都落在 `design-preview/qa/evidence.mjs:66`，整棵语义 DOM 需要连续三次完全一致。一个发生于密钥字段聚焦前，两个已走完 Auth Key 登录并进入设备前的导航。

- 云端脚本把稳定性检查聚焦到可见操作节点的角色、名称、状态及整像素边界。仍需连续一致，仍在点击前重取并验证真实 Canvas 命中。保留密钥掩码、有效期、重查和 DTO 的所有断言。
- `daa4971` 的[连接区复验](../reports/468-ui-parity-cloud-device-connect-agent-46878562186.md) 显示 `PhoneShell.kt:140` 还有一个无条件清空详情的效果。完整目录判定统一留在 `PhoneUiState`。更新中暂缺设备时显示进度提示，目录稳定确认移除才回列表。防止从失效条目打开无法渲染的详情。
- 同一原稿的非空线路图证实桌面侧栏把无 RTT 的可用候选显示为 `null ms`。用原有「待测速」占位对齐卡片和弹窗。补侧栏断言，保留实际读数。
- [手机主页复验](../reports/467-ui-parity-cloud-phone-home-agent-46878562186.md) 指出两端主卡反向解析本地化副标题，「服务器中转」因缺英文 `relay` 被显示成打洞直连。主卡摘要改用候选 ID 查原始 `path`，共享回归验证中转和未知路径分支。
- 只改隔离工作树，和 [550](550-ui-parity-default-route-server-list-plan.md) 同批上云。提交前检查替换点、静态语法和 UTF-8/LF。
