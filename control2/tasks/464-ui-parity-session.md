# 464 · 手机与电脑远控中界面只读审计

用途：为「辰夕易达」全量对照提供本区域原始报告。唯一基准为 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 原型及 `注意事项.md`。正式实现位于 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`，起点 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`；相关文件若在读取期间变化，用 `git show <该提交>:<文件>`，不换分支。

## 范围和证据
- 桌面远控窗口：顶部信号/计时、工具条、统计、控制中心每一分页和弹窗（线路、画质、声音、输入、安全等）、菜单、最小化/后台恢复、全屏/断开/错误状态。手机：横屏工具轨与提示、「操作」各子页、「键盘」及组合键、小窗/PiP、切换线路、左侧热区、更多与重连、关闭/状态。核对自定义码率规范 `2–500 Mbps`、对数中位约 `32 Mbps`、已有的帧率/画质/网络状态以及当前会话/下次连接的区别。
- 按键映射内容、首次操控指南步骤、全局过场由 465；远控面板中对应入口的排布和可达性归本区。连接前/结果、设备页的“被控中”表现交 461/463。本区负责会话与引擎能力是否支持，必要时跨平台挂载验证，避免把未接通的 UI 当成功能已经有。
- 原型路径 `C:/Users/HEI/Desktop/MoFo-Remote(3)/js/{session.js,phone-session.js,modal-misc.js,modal-route.js,app.js}`、`css/{remote.css,components.css,shell.css,desktop.css}`、`注意事项.md`。实现路径 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/session/` 全部相关 `Remote*.kt`、`Controls.kt`、`Glyphs.kt`，同一 UI 根的 `desktop/DesktopRemoteWindow.kt`、`integration/{UiFormalRemoteMount,UiCurrentStreamResult,UiRemoteProjection,UiRemotePlatform,UiRemoteInputBridge,UiRuntime}.kt` 及 `androidApp/`、`desktopApp/` 正式平台壳、涉及相关能力的公共依赖。

## 执行与输出
- 逐层读原型 JS 渲染/状态/CSS、规则，再读 Kotlin 和正式挂载，区分连接画面实际视频与原型样例素材，区分真正有实时反馈的状态与静态挂载。历史报告只作线索。只报可见/可用差异，不报样例指标数值、字体引擎小差；没有云端媒体证据时不声称已操作或实测。
- 完全只读，不写文件、不编译/运行应用/媒体/测试、不切分支、提交、推送或取消云运行，也不派生代理。上下文压缩后重读本文件。最终消息交完整 Markdown，父代理存档。
- 每项 `| E01 | 平台 · 页面/弹窗/状态 | 一眼/细看/几乎 | 类型 | 界面/协同 | 原型表现；P/js/文件:行 | 正式表现；F/session/文件:行 |`；`P` 是原型根、`F` 是实现 `.../oreach/ui`、`R` 是实现仓库根。类型选文案、布局与间距、颜色与样式、图标、多/少了控件、交互与动效、状态缺失、功能模型不同；协同给出已有及缺失能力引用。分页分组、严重程度优先，表后列覆盖与动态验证边界。
