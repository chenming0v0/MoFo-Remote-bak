# 463 · 电脑端外壳与各业务页只读审计

用途：为「辰夕易达」全量界面对照提供本区域的原始报告。唯一基准为 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 原型及 `注意事项.md`；实现为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`，起点 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`。相关文件若在读取期间变化，用 `git show <该提交>:<文件>` 取固定版本，不换分支。

## 范围和证据
- 电脑外壳（侧栏、标题区、窗口按钮、通知铃/红点/通知弹层、主题、紧凑宽度、账号入口的外壳、更多菜单）、「全部设备」（登录前后/空列表/在线离线/筛选等）、电脑设备主页面（设备渲染尺寸、更多/右键/详情，移动设备扩展性、被控状态）、电脑协助页的桌面特有布局和文案、服务器页、设置页及设置专属弹层、手机作副屏和桌面专属菜单/弹窗。核对底部小窗入口与窗口状态的所有可达 UI，不承担远控窗口内部。
- 共用协助协议、验证码、跨服务器/批准由 460 独立计数；本区只报桌面界面差异，必要时标同款佐证。设备和默认线路的选线/连接中/失败由 461；登录/账号菜单内容/服务器详情由 462；远控窗口/控制中心由 464；首次引导及纯动效由 465。
- 读 `C:/Users/HEI/Desktop/MoFo-Remote(3)/js/{desktop-shell.js,desktop-pages.js,modal-misc.js,assist.js,app.js,core.js}`、`css/{desktop.css,components.css,tokens.css,shell.css}`、`注意事项.md`。对照 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/desktop/` 的 `Desktop{App,Shell,Components,Icons,Popovers,DevicesPage,DevicePage,AssistPage,ServersPage,SettingsPage,SystemSettings,Modals,Model}.kt`、`business/Desktop{DeviceDialogs,DeviceRevocation,LibraryDialogs,MenuAnchor}.kt` 及桌面 `desktopApp/` 壳和 `ui/integration/`。区分浏览器 preview 和实际 Windows 壳的已挂载实现。

## 执行与输出
- 逐个读原型 JS 的渲染/交互与 CSS，再查正式 Kotlin/平台适配，按登录、页内分支、深浅主题、窗口宽度归类；历史批准不作基准。只报真实可达差异，不列示例数据、评审容器或字体引擎的一两个像素。
- 只读，不写文件、不编译/运行应用/媒体/测试、不切分支、提交、推送或取消运行，不派生代理。只用静态源码/Git/gh/既有截图。上下文压缩后重读本文件。最终消息交完整 Markdown，父代理存档。
- 每项用 `| D01 | 电脑 · 页面/弹窗/状态 | 一眼/细看/几乎 | 类型 | 界面/协同 | 原型表现；P/js/文件:行、P/css/文件:行 | 正式表现；F/desktop/文件:行 |`；`P` 为原型根、`F` 为实现 `.../oreach/ui`、`R` 为实现仓库根。类型选文案、布局与间距、颜色与样式、图标、多/少了控件、交互与动效、状态缺失、功能模型不同。协同写明后端/引擎/平台缺口。按页面分组且严重优先，表后列已检查覆盖与不能静态确认的点。
