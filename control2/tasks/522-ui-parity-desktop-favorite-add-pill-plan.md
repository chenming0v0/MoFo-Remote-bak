# 522 · 桌面收藏添加按钮底色

依据 e5f4901 桌面复验原稿 `audit-475.md:53`。原型 `js/desktop-pages.js:168`、`css/desktop.css:252` 为完整 36 px 高圆角按钮。正式 `DesktopDevicesPage.kt:260` 只给内容行画背景，内容高度约 20 px，导致底色平截。

让按钮内行填满既有 36 dp 高度，沿用外层圆角、原有加号、点击与悬停回馈。同版紧凑收藏图核底色、居中和真实入口。只在 `codex/ui-parity-fix` 实施，提交前检查 LF 与补丁。
