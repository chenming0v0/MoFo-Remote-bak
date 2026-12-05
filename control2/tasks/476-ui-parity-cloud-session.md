# 476 · 远控会话界面云端复验

先读 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/tasks/466-ui-parity-cloud-review.md`。以 `464-ui-parity-session.md`、对应报告和台账 E 项为索引。

- 看桌面远控窗口、控制中心一级/二级、手机横屏工具条、「操作」「键盘」和子页；核对统计文本、控制能力、退出、观看、最小化/恢复的可达路径。不要把测试背景或无输入回调的成功当媒体/平台验证。按键映射、首次远控教学及纯动效归 477。
- 原型 `js/{session,phone-session}.js` 与 `css/{remote,desktop}.css`；实现 `ui/session/`、`desktop/DesktopRemoteWindow.kt`、`phone/PhoneSessionBack.kt`、`integration/Ui{FormalRemoteMount,RemoteProjection,RemoteInputBridge}.kt`、平台远控挂载。区分远控窗口 UI 和 native 状态缺图。
