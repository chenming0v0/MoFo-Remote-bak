# 506 · 添加服务器、收藏页与引导首圈修订

依据 [469 认证](../reports/469-ui-parity-cloud-auth-agent-46845111085.md)、[475 桌面](../reports/475-ui-parity-cloud-desktop-agent-46845111085.md) 与 [477 引导](../reports/477-ui-parity-cloud-guide-scan-keymap-agent-46845111085.md) 的终稿。在 `codex/ui-parity-fix` 的隔离工作树内与 [503](503-ui-parity-state-copy-and-spacing-plan.md)、[504](504-ui-parity-fold-and-glass-plan.md) 同批验证。

| 场景 | 修订与证据 |
| --- | --- |
| 双端手动添加服务器 | 原型 `js/modal-auth.js:210` 取域名首段作默认备注。正式 `PhoneServerModals.kt:87`、`DesktopServerDialogs.kt:65` 与 `:108` 使用完整主机及端口，可能触及 `AccountStore.kt:79` 的 80 字限制。新增共用 UI 默认备注逻辑，用规范化域名首段、保留 IP 字面量、保留自定义和已存备注。确认行、连接、信任仍处理完整地址与指纹。云端回归含超长域名和端口。 |
| 桌面收藏页 | 给 `DesktopDevicesPage.kt:295` 的垃圾桶添加「取消收藏」名称，对齐 `js/desktop-pages.js:157`。动作仍调用现有收藏逻辑。 |
| 引导首次入场与重看 | `css/guide.css:21`、`css/motion.css:48` 从 2.4 倍、透明的聚光圈缩到锚点。`GuideOverlay.kt:344` 只在当前亮区绘固定边线。按首帧所在引导会话增加 700 ms 缩放，气泡布局、点击锚点、后续换步与退出仍沿用现有行为。验双侧实际中间帧、定态和跳过。 |

提交前查 UTF-8/LF 与补丁边界。GitHub Actions 运行应用和测试，再用同一 SHA 的图包复验。
