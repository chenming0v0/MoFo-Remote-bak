# 477 · 首次引导、扫一扫、键位及动效云端复验

先读 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/tasks/466-ui-parity-cloud-review.md`。以 `465-ui-parity-guide-scan-keymap-motion.md`、对应报告和台账 F 项为索引。

- 看真实正式根首进引导：逐图核对步骤顺序、完整文案、焦点、进度与弹窗寿命；看扫码取景、服务器码预览、确认后进入核对指纹及缺失的电脑端二维码；看远控按键映射默认层、编辑条、设置/选键/组合键。静帧不能验证时序、手势或原生摄像头权限，未覆盖逐一列明。
- 原型 `js/{guide,scan,keymap,motion,phone-session}.js` 与 `css/{guide,scan,keymap,motion,remote}.css`、原型 `注意事项.md`；实现 `ui/{guide,scan,keymap,theme}/`、`ui/phone/{PhoneGuide,PhoneScanPage}.kt`、`ui/desktop/DesktopGuide.kt`、`ui/session/RemoteOperationGuide.kt` 与 Android 扫码挂载。区分组件演示、设备状态和正式能力。
